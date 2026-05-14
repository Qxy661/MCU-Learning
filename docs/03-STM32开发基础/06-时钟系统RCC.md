# 时钟系统 RCC

> 预计阅读：30 分钟 | 前置知识：05-中断系统NVIC

---

## 1. 时钟源

### 1.1 四种时钟源

| 时钟源 | 典型频率 | 精度 | 功耗 | 用途 |
|--------|----------|------|------|------|
| HSE (外部高速) | 4-16MHz (常用 8MHz) | 高 | 中 | 主时钟源 |
| HSI (内部高速) | 8MHz (F1), 16MHz (F4) | 低 (±1%) | 低 | 备用时钟 |
| LSE (外部低速) | 32.768kHz | 高 | 极低 | RTC 时钟 |
| LSI (内部低速) | 30-60kHz | 低 | 极低 | 看门狗 |

### 1.2 PLL (锁相环)

PLL 将低频时钟倍频到高频：

```
STM32F103 PLL 配置：
  PLL 输入源 = HSE (8MHz) 或 HSI/2 (4MHz)
  PLL 倍频系数 = 2 ~ 16
  PLL 输出 = 输入 × 倍频系数

  目标 72MHz：
    HSE (8MHz) × 9 = 72MHz ✓
    HSI/2 (4MHz) × 18 = 72MHz ✗ (超出范围)

STM32F407 PLL 配置：
  PLL 输入 = HSE / M
  PLL 输出 = (HSE / M) × N / P
  其中：M=2-63, N=192-432, P=2/4/6/8

  目标 168MHz：
    HSE (8MHz) / 8 × 336 / 2 = 168MHz
    M=8, N=336, P=2
```

---

## 2. 时钟树

### 2.1 STM32F1 时钟树

```mermaid
graph TD
    subgraph 时钟源
        HSE["HSE<br/>8MHz"]
        HSI["HSI<br/>8MHz"]
    end

    PLL["PLL<br/>×9"]
    SYSCLK["SYSCLK<br/>72MHz"]

    AHB_PRE["AHB 预分频<br/>÷1"]
    HCLK["HCLK<br/>72MHz"]

    APB1_PRE["APB1 预分频<br/>÷2"]
    PCLK1["PCLK1<br/>36MHz"]

    APB2_PRE["APB2 预分频<br/>÷1"]
    PCLK2["PCLK2<br/>72MHz"]

    HSE --> PLL
    HSI --> PLL
    PLL --> SYSCLK
    SYSCLK --> AHB_PRE
    AHB_PRE --> HCLK
    HCLK --> APB1_PRE
    HCLK --> APB2_PRE
    APB1_PRE --> PCLK1
    APB2_PRE --> PCLK2

    style SYSCLK fill:#e1f5fe
    style HCLK fill:#fff3e0
    style PCLK1 fill:#e8f5e9
    style PCLK2 fill:#e8f5e9
```

### 2.2 STM32F4 时钟树

```mermaid
graph TD
    subgraph 时钟源
        HSE4["HSE<br/>8MHz"]
        HSI4["HSI<br/>16MHz"]
    end

    PLLM["PLLM ÷8"]
    PLLN["PLLN ×336"]
    PLLP["PLLP ÷2"]
    PLLQ["PLLQ ÷7"]

    SYSCLK4["SYSCLK<br/>168MHz"]

    AHB4["AHB ÷1"]
    HCLK4["HCLK<br/>168MHz"]

    APB1_4["APB1 ÷4"]
    PCLK1_4["PCLK1<br/>42MHz"]

    APB2_4["APB2 ÷2"]
    PCLK2_4["PCLK2<br/>84MHz"]

    USB_CLK["USB 时钟<br/>48MHz"]

    HSE4 --> PLLM
    PLLM --> PLLN
    PLLN --> PLLP
    PLLN --> PLLQ
    PLLP --> SYSCLK4
    PLLQ --> USB_CLK

    SYSCLK4 --> AHB4
    AHB4 --> HCLK4
    HCLK4 --> APB1_4
    HCLK4 --> APB2_4
    APB1_4 --> PCLK1_4
    APB2_4 --> PCLK2_4

    style SYSCLK4 fill:#e1f5fe
    style HCLK4 fill:#fff3e0
```

### 2.3 时钟分配表

| 总线 | 连接外设 | 最大频率 (F1) | 最大频率 (F4) |
|------|----------|---------------|---------------|
| AHB | DMA, SRAM, Flash | 72MHz | 168MHz |
| APB1 | USART2/3, TIM2-7, I2C, SPI2 | 36MHz | 42MHz |
| APB2 | USART1, TIM1/8, SPI1, ADC, GPIO | 72MHz | 84MHz |

---

## 3. RCC 寄存器

### 3.1 关键 RCC 寄存器

| 寄存器 | 功能 |
|--------|------|
| CR | 时钟控制寄存器 (使能 HSE/HSI/PLL) |
| CFGR | 时钟配置寄存器 (选择系统时钟源) |
| CIR | 时钟中断寄存器 |
| APB2RSTR | APB2 外设复位寄存器 |
| APB1RSTR | APB1 外设复位寄存器 |
| AHBENR | AHB 外设时钟使能寄存器 |
| APB2ENR | APB2 外设时钟使能寄存器 |
| APB1ENR | APB1 外设时钟使能寄存器 |

### 3.2 时钟使能寄存器

```c
/* STM32F1 时钟使能 */

// AHB 外设
RCC->AHBENR |= RCC_AHBENR_DMA1EN;    // DMA1
RCC->AHBENR |= RCC_AHBENR_SRAMEN;    // SRAM

// APB2 外设 (高速)
RCC->APB2ENR |= RCC_APB2ENR_IOPAEN;  // GPIOA
RCC->APB2ENR |= RCC_APB2ENR_IOPBEN;  // GPIOB
RCC->APB2ENR |= RCC_APB2ENR_USART1EN; // USART1
RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;  // SPI1
RCC->APB2ENR |= RCC_APB2ENR_TIM1EN;  // TIM1
RCC->APB2ENR |= RCC_APB2ENR_ADC1EN;  // ADC1

// APB1 外设 (低速)
RCC->APB1ENR |= RCC_APB1ENR_USART2EN; // USART2
RCC->APB1ENR |= RCC_APB1ENR_USART3EN; // USART3
RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;  // TIM2
RCC->APB1ENR |= RCC_APB1ENR_TIM3EN;  // TIM3
RCC->APB1ENR |= RCC_APB1ENR_I2C1EN;  // I2C1
RCC->APB1ENR |= RCC_APB1ENR_SPI2EN;  // SPI2
```

---

## 4. 时钟配置实战

### 4.1 STM32F103 配置到 72MHz

```c
/* 寄存器方式配置 72MHz */
void clock_init_72mhz(void) {
    /* 1. 使能 HSE */
    RCC->CR |= RCC_CR_HSEON;
    while (!(RCC->CR & RCC_CR_HSERDY));  // 等待 HSE 就绪

    /* 2. 配置 Flash 等待周期 */
    FLASH->ACR |= FLASH_ACR_PRFTBE;     // 使能预取缓冲
    FLASH->ACR &= ~FLASH_ACR_LATENCY;
    FLASH->ACR |= FLASH_ACR_LATENCY_2;  // 2 个等待周期 (72MHz)

    /* 3. 配置 PLL */
    RCC->CFGR &= ~RCC_CFGR_PLLSRC;
    RCC->CFGR |= RCC_CFGR_PLLSRC_HSE;  // PLL 源 = HSE
    RCC->CFGR &= ~RCC_CFGR_PLLMULL;
    RCC->CFGR |= RCC_CFGR_PLLMULL9;    // PLL 倍频 = 9

    /* 4. 配置总线预分频 */
    RCC->CFGR &= ~RCC_CFGR_HPRE;       // AHB = SYSCLK / 1
    RCC->CFGR &= ~RCC_CFGR_PPRE1;
    RCC->CFGR |= RCC_CFGR_PPRE1_DIV2;  // APB1 = AHB / 2 = 36MHz
    RCC->CFGR &= ~RCC_CFGR_PPRE2;      // APB2 = AHB / 1 = 72MHz

    /* 5. 使能 PLL */
    RCC->CR |= RCC_CR_PLLON;
    while (!(RCC->CR & RCC_CR_PLLRDY)); // 等待 PLL 就绪

    /* 6. 切换系统时钟到 PLL */
    RCC->CFGR &= ~RCC_CFGR_SW;
    RCC->CFGR |= RCC_CFGR_SW_PLL;
    while ((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_PLL);  // 等待切换完成

    // 此时 SYSCLK = 72MHz
}
```

### 4.2 STM32F407 配置到 168MHz

```c
/* HAL 库方式配置 168MHz */
void SystemClock_Config(void) {
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

    /* 配置电压调节器 */
    __HAL_RCC_PWR_CLK_ENABLE();
    __HAL_PWR_VOLTAGESCALING_CONFIG(PWR_REGULATOR_VOLTAGE_SCALE1);

    /* 配置 HSE 和 PLL */
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
    RCC_OscInitStruct.HSEState = RCC_HSE_ON;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
    RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
    RCC_OscInitStruct.PLL.PLLM = 8;
    RCC_OscInitStruct.PLL.PLLN = 336;
    RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
    RCC_OscInitStruct.PLL.PLLQ = 7;
    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK) {
        Error_Handler();
    }

    /* 配置总线时钟 */
    RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK |
                                   RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV4;
    RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV2;
    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_5) != HAL_OK) {
        Error_Handler();
    }
}
```

---

## 5. 定时器时钟

### 5.1 定时器时钟倍频

```
当 APB 预分频系数 > 1 时，定时器时钟自动倍频：

  APB1 预分频 = 2 → PCLK1 = 36MHz
  定时器时钟 = PCLK1 × 2 = 72MHz

  APB2 预分频 = 1 → PCLK2 = 72MHz
  定时器时钟 = PCLK2 × 1 = 72MHz

STM32F4 @ 168MHz：
  APB1 预分频 = 4 → PCLK1 = 42MHz
  定时器时钟 = PCLK1 × 2 = 84MHz

  APB2 预分频 = 2 → PCLK2 = 84MHz
  定时器时钟 = PCLK2 × 2 = 168MHz
```

### 5.2 定时器预分频和周期计算

```c
/* 计算定时器参数 */
// 目标：1ms 定时，定时器时钟 = 72MHz

// 方法 1：预分频 + 周期
// 定时器频率 = 72MHz / (PSC + 1) / (ARR + 1)
// 1kHz = 72MHz / (PSC+1) / (ARR+1)
// 选择 PSC = 71, ARR = 999
// 定时器频率 = 72MHz / 72 / 1000 = 1kHz ✓

TIM2->PSC = 71;      // 预分频
TIM2->ARR = 999;     // 自动重装值
TIM2->CR1 |= TIM_CR1_CEN;  // 启动定时器

/* HAL 库方式 */
htim2.Init.Prescaler = 71;
htim2.Init.Period = 999;
htim2.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
htim2.Init.CounterMode = TIM_COUNTERMODE_UP;
HAL_TIM_Base_Init(&htim2);
HAL_TIM_Base_Start_IT(&htim2);
```

---

## 6. 时钟安全系统 (CSS)

### 6.1 CSS 功能

```
时钟安全系统 (Clock Security System)：

  - 监控 HSE 时钟
  - HSE 故障时自动切换到 HSI
  - 触发 CSS 中断
  - 保证系统不因晶振故障而死机

使能 CSS：
  RCC->CR |= RCC_CR_CSSON;

CSS 中断处理：
  void NMI_Handler(void) {
      if (RCC->CIR & RCC_CIR_CSSF) {
          // HSE 故障，已切换到 HSI
          // 需要降低系统性能或重启
      }
  }
```

### 6.2 无人机应用

```c
/* 飞控时钟监控 */
void clock_monitor_init(void) {
    /* 使能 CSS */
    RCC->CR |= RCC_CR_CSSON;

    /* 使能 HSE 就绪中断 */
    RCC->CIR |= RCC_CIR_HSERDYIE;
}

/* CSS 中断 — HSE 故障 */
void NMI_Handler(void) {
    if (RCC->CIR & RCC_CIR_CSSF) {
        /* 紧急处理：
           1. 切换到 HSI (已自动完成)
           2. 降低控制频率
           3. 记录故障
           4. 通知地面站
           5. 考虑安全降落
        */
        emergency_safe_mode();
    }
}
```

---

## 7. 低功耗时钟配置

### 7.1 时钟与功耗

| 时钟频率 | 典型功耗 (F103) | 适用场景 |
|----------|-----------------|----------|
| 72MHz | ~30mA | 全速运行 |
| 36MHz | ~18mA | 一般任务 |
| 8MHz (HSI) | ~5mA | 低功耗模式 |
| 停机模式 | ~20μA | 待机 |
| 待机模式 | ~2μA | 极低功耗 |

### 7.2 动态时钟调整

```c
/* 运行时动态调整时钟 */
void reduce_clock_speed(void) {
    /* 切换到 HSI */
    RCC->CFGR &= ~RCC_CFGR_SW;
    RCC->CFGR |= RCC_CFGR_SW_HSI;
    while ((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_HSI);

    /* 关闭 PLL */
    RCC->CR &= ~RCC_CR_PLLON;
}

void restore_clock_speed(void) {
    /* 重新配置 PLL 和系统时钟 */
    clock_init_72mhz();
}
```

---

## 8. HSE/LSE 晶振选型

### 8.1 HSE 晶振

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| 频率 | 8MHz | 最常用，方便倍频到 72/168MHz |
| 负载电容 | 20pF | 匹配晶振要求 |
| ESR | < 100Ω | 等效串联电阻 |
| 精度 | ±20ppm | 温度稳定性 |

### 8.2 LSE 晶振

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| 频率 | 32.768kHz | RTC 标准频率 |
| 负载电容 | 6.8-12.5pF | 匹配晶振要求 |
| 精度 | ±20ppm | 时间精度 |

### 8.3 晶振电路

```
HSE 晶振连接：

       STM32
    ┌──────────┐
    │   OSC_IN │──────┐
    │          │      │
    │          │   ┌──┴──┐
    │          │   │晶振 │
    │          │   │8MHz │
    │          │   └──┬──┘
    │          │      │
    │  OSC_OUT │──────┤
    │          │      │
    │          │   ┌──┴──┐
    │          │   │ C1  │ ← 20pF
    │          │   │     │
    │          │   │ C2  │ ← 20pF
    │          │   └──┬──┘
    │          │      │
    │      GND │──────┘
    └──────────┘
```

---

## 关键资源

- [STM32 时钟配置指南](https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf) — 晶振选型
- [STM32F4 时钟树详解](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) — RCC 章节

## 延伸阅读

- [../04-STM32外设驱动/01-定时器与PWM.md](../04-STM32外设驱动/01-定时器与PWM.md) — 定时器详细配置
- [../04-STM32外设驱动/03-UART串口通信.md](../04-STM32外设驱动/03-UART串口通信.md) — 波特率与时钟

## 思考题

1. 为什么 STM32F103 的 APB1 总线最大只能跑到 36MHz，而 APB2 可以跑到 72MHz？

2. 如果 HSE 晶振损坏，系统会怎样？CSS 机制是如何工作的？

3. 如何计算 STM32F407 在 168MHz 下，USART1 的波特率寄存器值应该设置为多少才能得到 115200 的波特率？

<details>
<summary>参考答案</summary>

1. APB1 连接的是低速外设（USART2/3, TIM2-7, I2C, SPI2），这些外设不需要太高的时钟频率。APB2 连接的是高速外设（USART1, TIM1/8, SPI1, ADC），需要更高的时钟。硬件设计上，APB1 的最大频率限制为 36MHz（F1）或 42MHz（F4），这是芯片的设计规格。

2. HSE 损坏时：(1) 如果 CSS 使能，硬件自动切换到 HSI (8MHz)，触发 NMI 中断；(2) 系统继续运行但性能降低；(3) 如果 CSS 未使能，系统时钟丢失，CPU 停止工作。CSS 工作流程：RCC 硬件持续监测 HSE 时钟，如果检测到 HSE 停振，自动将系统时钟源切换到 HSI，并置位 CSSF 标志位，触发 NMI 中断通知软件。

3. USART1 连接在 APB2 上，APB2 时钟 = 84MHz。波特率公式：Baud = fck / (16 × USARTDIV)。115200 = 84000000 / (16 × USARTDIV)，USARTDIV = 84000000 / (16 × 115200) = 45.5729。BRR = 45.5729 × 16 = 729.166 ≈ 729 = 0x02D9。整数部分 45 = 0x2D，小数部分 0.5729 × 16 ≈ 9 = 0x9。BRR = 0x2D9。

</details>
