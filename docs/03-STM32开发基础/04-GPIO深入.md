# GPIO 深入

> 预计阅读：25 分钟 | 前置知识：03-STM32CubeMX入门

---

## 1. GPIO 模式

### 1.1 四种基本模式

| 模式 | 说明 | 典型应用 |
|------|------|----------|
| 输入浮空 | 无上拉/下拉，高阻态 | 外部已有上下拉 |
| 输入上拉 | 内部上拉到 VCC | 按键输入 |
| 输入下拉 | 内部下拉到 GND | 按键输入 |
| 模拟输入 | ADC/模拟信号 | 温度/电压采集 |

### 1.2 四种输出模式

| 模式 | 说明 | 典型应用 |
|------|------|----------|
| 推挽输出 | 可输出高/低电平 | LED、数字信号 |
| 开漏输出 | 只能拉低，需外接上拉 | I2C、电平转换 |
| 复用推挽 | GPIO 由外设控制 (推挽) | UART_TX、SPI |
| 复用开漏 | GPIO 由外设控制 (开漏) | I2C_SCL、I2C_SDA |

### 1.3 GPIO 速度

| 速度等级 | 频率 | 应用 |
|----------|------|------|
| 低速 | 2MHz | LED、按键 |
| 中速 | 10MHz | 一般数字信号 |
| 高速 | 50MHz | SPI、并行接口 |
| 超高速 | 100MHz (F4+) | FSMC、高速通信 |

---

## 2. GPIO 寄存器

### 2.1 STM32F1 GPIO 寄存器

| 寄存器 | 地址偏移 | 功能 |
|--------|----------|------|
| CRL | 0x00 | 端口配置低寄存器 (Pin 0-7) |
| CRH | 0x04 | 端口配置高寄存器 (Pin 8-15) |
| IDR | 0x08 | 端口输入数据寄存器 |
| ODR | 0x0C | 端口输出数据寄存器 |
| BSRR | 0x10 | 端口位设置/清除寄存器 |
| BRR | 0x14 | 端口位清除寄存器 |
| LCKR | 0x18 | 端口配置锁定寄存器 |

### 2.2 CRL/CRH 配置寄存器

```
每个引脚占用 4 位：

  CNF[1:0]  MODE[1:0]
  ┌──────┬──────┐
  │ 2位  │ 2位  │
  └──────┴──────┘

MODE[1:0]:
  00 = 输入模式 (复位状态)
  01 = 输出模式，最大速度 10MHz
  10 = 输出模式，最大速度 2MHz
  11 = 输出模式，最大速度 50MHz

CNF[1:0] (输入模式):
  00 = 模拟输入
  01 = 浮空输入
  10 = 上拉/下拉输入
  11 = 保留

CNF[1:0] (输出模式):
  00 = 通用推挽输出
  01 = 通用开漏输出
  10 = 复用推挽输出
  11 = 复用开漏输出
```

### 2.3 BSRR 寄存器

```
BSRR (32 位):

  高 16 位 [31:16] — 位清除 (写 1 清零)
  低 16 位 [15:0]  — 位设置 (写 1 置位)

  写 0 无效 (原子操作)

示例：
  GPIOA->BSRR = (1 << 5);          // 设置 PA5 = 1
  GPIOA->BSRR = (1 << (5 + 16));   // 清除 PA5 = 0
```

---

## 3. HAL 库 GPIO 操作

### 3.1 GPIO 初始化

```c
/* HAL 库 GPIO 初始化 */
void GPIO_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* 使能 GPIO 时钟 */
    __HAL_RCC_GPIOA_CLK_ENABLE();
    __HAL_RCC_GPIOB_CLK_ENABLE();

    /* 配置 PA5 为推挽输出 (LED) */
    GPIO_InitStruct.Pin = GPIO_PIN_5;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* 配置 PB0 为上拉输入 (按键) */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);

    /* 配置 PA9 为复用推挽输出 (UART TX) */
    GPIO_InitStruct.Pin = GPIO_PIN_9;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_HIGH;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

### 3.2 GPIO 读写操作

```c
/* 读取输入 */
GPIO_PinState state = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_0);
if (state == GPIO_PIN_RESET) {
    // 按键按下 (低电平)
}

/* 设置输出 */
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);    // 高电平
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);  // 低电平

/* 翻转输出 */
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);

/* 锁定 GPIO 配置 (防止误修改) */
HAL_GPIO_LockPin(GPIOA, GPIO_PIN_5);
```

### 3.3 HAL 库 GPIO 定义

```c
/* GPIO 引脚定义 */
#define GPIO_PIN_0   ((uint16_t)0x0001)
#define GPIO_PIN_1   ((uint16_t)0x0002)
#define GPIO_PIN_2   ((uint16_t)0x0004)
#define GPIO_PIN_3   ((uint16_t)0x0008)
#define GPIO_PIN_4   ((uint16_t)0x0010)
#define GPIO_PIN_5   ((uint16_t)0x0020)
#define GPIO_PIN_6   ((uint16_t)0x0040)
#define GPIO_PIN_7   ((uint16_t)0x0080)
#define GPIO_PIN_8   ((uint16_t)0x0100)
#define GPIO_PIN_9   ((uint16_t)0x0200)
#define GPIO_PIN_10  ((uint16_t)0x0400)
#define GPIO_PIN_11  ((uint16_t)0x0800)
#define GPIO_PIN_12  ((uint16_t)0x1000)
#define GPIO_PIN_13  ((uint16_t)0x2000)
#define GPIO_PIN_14  ((uint16_t)0x4000)
#define GPIO_PIN_15  ((uint16_t)0x8000)
#define GPIO_PIN_All ((uint16_t)0xFFFF)
```

---

## 4. 寄存器级 GPIO 操作

### 4.1 STM32F1 寄存器操作

```c
/* 使能 GPIOA 时钟 */
RCC->APB2ENR |= RCC_APB2ENR_IOPAEN;

/* 配置 PA5 为 50MHz 推挽输出 */
GPIOA->CRL &= ~(0x0F << 20);    // 清除 PA5 配置位
GPIOA->CRL |=  (0x03 << 20);    // MODE5 = 11 (50MHz), CNF5 = 00 (推挽)

/* 配置 PB0 为上拉输入 */
GPIOB->CRL &= ~(0x0F << 0);     // 清除 PB0 配置位
GPIOB->CRL |=  (0x08 << 0);     // MODE0 = 00 (输入), CNF0 = 10 (上拉/下拉)
GPIOB->ODR |=  (1 << 0);        // PB0 上拉

/* 输出操作 */
GPIOA->BSRR = (1 << 5);         // 设置 PA5 = 1
GPIOA->BSRR = (1 << 21);        // 清除 PA5 = 0
GPIOA->ODR ^= (1 << 5);         // 翻转 PA5

/* 输入读取 */
uint8_t btn = (GPIOB->IDR >> 0) & 0x01;  // 读取 PB0
```

### 4.2 STM32F4 GPIO 寄存器

```c
/* STM32F4 使用 MODER/OTYPER/OSPEEDR/PUPDR */

/* 配置 PA5 为推挽输出 */
GPIOA->MODER &= ~(0x03 << 10);  // 清除 MODER5
GPIOA->MODER |=  (0x01 << 10);  // MODER5 = 01 (输出)
GPIOA->OTYPER &= ~(1 << 5);     // OTYPER5 = 0 (推挽)
GPIOA->OSPEEDR &= ~(0x03 << 10);
GPIOA->OSPEEDR |=  (0x02 << 10); // 50MHz
GPIOA->PUPDR &= ~(0x03 << 10);  // 无上下拉

/* 输出操作 */
GPIOA->BSRR = (1 << 5);         // 设置
GPIOA->BSRR = (1 << 21);        // 清除
```

---

## 5. 外部中断 (EXTI)

### 5.1 EXTI 概述

| 特性 | 说明 |
|------|------|
| 中断线数 | 16 (EXTI0-EXTI15) |
| 触发方式 | 上升沿、下降沿、双边沿、低电平 |
| 唤醒功能 | 可从低功耗模式唤醒 |
| 事件触发 | 可触发 DMA 或其他外设 |

### 5.2 HAL 库外部中断配置

```c
/* CubeMX 配置外部中断 */
void EXTI_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* 配置 PB0 为外部中断 */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_IT_FALLING;  // 下降沿触发
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);

    /* 使能 EXTI0 中断 */
    HAL_NVIC_SetPriority(EXTI0_IRQn, 2, 0);
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);
}

/* 中断回调函数 */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == GPIO_PIN_0) {
        // 处理 PB0 中断
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    }
}

/* 中断服务函数 */
void EXTI0_IRQHandler(void) {
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);
}
```

### 5.3 寄存器级外部中断

```c
/* 配置 EXTI0 (PB0 下降沿触发) */
RCC->APB2ENR |= RCC_APB2ENR_AFIOEN;    // 使能 AFIO 时钟
AFIO->EXTICR[0] &= ~AFIO_EXTICR1_EXTI0; // 选择 PB0
AFIO->EXTICR[0] |= AFIO_EXTICR1_EXTI0_PB0;

EXTI->IMR |= EXTI_IMR_MR0;              // 使能 EXTI0 中断
EXTI->FTSR |= EXTI_FTSR_TR0;            // 下降沿触发
EXTI->PR = EXTI_PR_PR0;                  // 清除中断标志

NVIC_EnableIRQ(EXTI0_IRQn);
NVIC_SetPriority(EXTI0_IRQn, 2);

/* 中断服务函数 */
void EXTI0_IRQHandler(void) {
    if (EXTI->PR & EXTI_PR_PR0) {
        EXTI->PR = EXTI_PR_PR0;  // 清除标志 (写 1 清除)
        // 处理中断
    }
}
```

---

## 6. GPIO 配置流程

```mermaid
graph TD
    A[确定 GPIO 用途] --> B{输入还是输出?}
    B -->|输入| C{需要上下拉?}
    B -->|输出| D{推挽还是开漏?}

    C -->|是| E[配置上拉或下拉]
    C -->|否| F[配置浮空输入]
    C -->|模拟| G[配置模拟输入]

    D -->|推挽| H[配置推挽输出]
    D -->|开漏| I[配置开漏输出]
    D -->|外设控制| J[配置复用功能]

    E --> K[配置速度等级]
    F --> K
    H --> K
    I --> K
    J --> K

    K --> L[使能 GPIO 时钟]
    L --> M[写入寄存器]

    style A fill:#e1f5fe
    style B fill:#fff3e0
    style L fill:#e8f5e9
```

---

## 7. 实践：按键中断 + LED

### 7.1 完整代码

```c
/* main.c */
#include "stm32f1xx_hal.h"

void SystemClock_Config(void);
static void MX_GPIO_Init(void);

int main(void) {
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();

    while (1) {
        /* 主循环空闲，LED 由中断控制 */
        HAL_PWR_EnterSLEEPMode(PWR_MAINREGULATOR_ON, PWR_SLEEPENTRY_WFI);
    }
}

static void MX_GPIO_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    __HAL_RCC_GPIOA_CLK_ENABLE();
    __HAL_RCC_GPIOB_CLK_ENABLE();
    __HAL_RCC_AFIO_CLK_ENABLE();

    /* PA5 推挽输出 (LED) */
    GPIO_InitStruct.Pin = GPIO_PIN_5;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* PB0 下降沿中断 (按键) */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_IT_FALLING;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);

    HAL_NVIC_SetPriority(EXTI0_IRQn, 2, 0);
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);
}

/* 中断回调 */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == GPIO_PIN_0) {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    }
}

/* 中断服务函数 */
void EXTI0_IRQHandler(void) {
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);
}
```

---

## 关键资源

- [STM32 GPIO 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) — GPIO 章节
- [STM32F4 GPIO 参考](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) — F4 GPIO 章节

## 延伸阅读

- [05-中断系统NVIC](./05-中断系统NVIC.md) — 中断系统详解
- [06-时钟系统RCC](./06-时钟系统RCC.md) — 时钟配置

## 思考题

1. STM32 的 GPIO 为什么有 4 种速度等级？选择不合适的速度会有什么影响？

2. 开漏输出和推挽输出的主要区别是什么？为什么 I2C 总线必须使用开漏输出？

3. 如何配置一个 GPIO 引脚既能读取外部信号，又能输出信号？需要什么特殊配置？

<details>
<summary>参考答案</summary>

1. 4 种速度等级控制输出驱动器的压摆率（信号变化速度）。速度越高，EMI（电磁干扰）越大，功耗越高。选择过高的速度：增加 EMI 和功耗。选择过低的速度：信号上升/下降沿变慢，在高频通信中可能导致时序不满足。建议：LED 用低速，UART/SPI 用高速或超高速。

2. 推挽输出可以主动输出高电平和低电平（通过 PMOS 和 NMOS）。开漏输出只能主动拉低（通过 NMOS），高电平需要外部上拉电阻。I2C 使用开漏的原因：(1) 多设备共享总线，开漏可以实现线与功能；(2) 支持不同电压域的设备通信；(3) 避免总线冲突时的电流倒灌。

3. 配置为浮空输入模式，同时使能输出功能。在输入模式下，ODR 寄存器仍然可以写入，控制内部上拉/下拉。在输出模式下，IDR 寄存器仍然可以读取引脚电平。实际应用中，通常配置为输出模式，同时读取 IDR 来获取引脚状态。例如：GPIOA->ODR |= (1<<5); 可以配置上拉，uint8_t val = (GPIOA->IDR >> 5) & 1; 可以读取引脚。

</details>
