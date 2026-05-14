# STM32CubeMX 入门

> 预计阅读：25 分钟 | 前置知识：02-开发环境搭建

---

## 1. CubeMX 概述

### 1.1 什么是 CubeMX？

STM32CubeMX 是 ST 官方提供的图形化配置工具，用于：

| 功能 | 说明 |
|------|------|
| 引脚配置 | 可视化配置 GPIO、复用功能 |
| 时钟配置 | 图形化时钟树配置 |
| 外设配置 | UART、SPI、I2C、ADC 等参数配置 |
| 中间件配置 | FreeRTOS、LwIP、USB 等 |
| 代码生成 | 自动生成初始化代码 |

### 1.2 CubeMX 工作流程

```mermaid
graph LR
    A[选择芯片] --> B[配置引脚]
    B --> C[配置时钟]
    C --> D[配置外设]
    D --> E[配置中间件]
    E --> F[生成代码]
    F --> G[编写业务逻辑]
    G --> H[编译下载]
```

### 1.3 安装 CubeMX

```
独立安装：
  https://www.st.com/en/development-tools/stm32cubemx.html
  下载后双击安装

STM32CubeIDE 内置：
  CubeIDE 已集成 CubeMX，无需单独安装

固件包管理：
  Help → Manage embedded software packages
  下载对应系列的固件包 (如 STM32F1)
```

---

## 2. 创建新项目

### 2.1 选择芯片

```
步骤：
  1. 打开 CubeMX
  2. 点击 "ACCESS TO MCU SELECTOR"
  3. 搜索芯片型号 (如 STM32F103C8)
  4. 选择芯片，点击 "Start Project"

也可以选择开发板：
  - 点击 "ACCESS TO BOARD SELECTOR"
  - 选择对应的 NUCLEO 或 Discovery 板
```

### 2.2 引脚配置界面

```
引脚视图：
  ┌─────────────────────────────┐
  │  芯片引脚图                   │
  │  点击引脚 → 选择功能          │
  │  绿色 = 已配置               │
  │  黄色 = 冲突                 │
  │  灰色 = 未使用               │
  └─────────────────────────────┘

配置选项：
  GPIO_Output  — GPIO 输出
  GPIO_Input   — GPIO 输入
  GPIO_EXTI    — 外部中断
  USART1_TX    — 串口发送
  SPI1_SCK     — SPI 时钟
  I2C1_SCL     — I2C 时钟
  ADC1_IN0     — ADC 输入
```

### 2.3 GPIO 配置

```c
/* CubeMX 生成的 GPIO 配置代码 */
static void MX_GPIO_Init(void) {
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
}
```

---

## 3. 时钟配置

### 3.1 时钟树界面

```
时钟树配置：
  ┌─────────────────────────────────────────┐
  │  HSE (外部高速晶振) → PLL → SYSCLK      │
  │  LSE (外部低速晶振) → RTC               │
  │  HSI (内部高速振荡器) → 备份时钟源        │
  │  LSI (内部低速振荡器) → 看门狗           │
  │                                         │
  │  SYSCLK → AHB 预分频 → HCLK            │
  │         → APB1 预分频 → PCLK1           │
  │         → APB2 预分频 → PCLK2           │
  └─────────────────────────────────────────┘
```

### 3.2 STM32F103 时钟配置

```
目标：72MHz 系统时钟

配置步骤：
  1. 使能 HSE (外部 8MHz 晶振)
  2. 配置 PLL：
     PLL 源 = HSE
     PLL 倍频 = 9
     PLL 输出 = 8MHz × 9 = 72MHz
  3. 系统时钟源 = PLL
  4. AHB 预分频 = 1 → HCLK = 72MHz
  5. APB1 预分频 = 2 → PCLK1 = 36MHz (最大)
  6. APB2 预分频 = 1 → PCLK2 = 72MHz
```

### 3.3 CubeMX 生成的时钟配置代码

```c
void SystemClock_Config(void) {
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

    /* 配置 HSE 和 PLL */
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
    RCC_OscInitStruct.HSEState = RCC_HSE_ON;
    RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
    RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
    RCC_OscInitStruct.PLL.PLLMUL = RCC_PLL_MUL9;
    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK) {
        Error_Handler();
    }

    /* 配置系统时钟和总线时钟 */
    RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK |
                                   RCC_CLOCKTYPE_SYSCLK |
                                   RCC_CLOCKTYPE_PCLK1 |
                                   RCC_CLOCKTYPE_PCLK2;
    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
    RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK) {
        Error_Handler();
    }
}
```

---

## 4. 外设配置

### 4.1 UART 配置

```
配置步骤：
  1. 在引脚图中点击 USART1_TX (PA9) 和 USART1_RX (PA10)
  2. 在 Connectivity → USART1 中配置：
     - Mode: Asynchronous
     - Baud Rate: 115200
     - Word Length: 8 Bits
     - Stop Bits: 1
     - Parity: None
  3. 使能中断 (可选)
  4. 配置 DMA (可选)
```

### 4.2 SPI 配置

```
配置步骤：
  1. 在引脚图中配置 SPI1 引脚：
     - SPI1_SCK  → PA5
     - SPI1_MISO → PA6
     - SPI1_MOSI → PA7
  2. 在 Connectivity → SPI1 中配置：
     - Mode: Full-Duplex Master
     - Prescaler: 2
     - CPOL: Low
     - CPHA: 1 Edge
     - Data Size: 8 Bits
  3. 配置 NSS 引脚 (手动控制)
```

### 4.3 I2C 配置

```
配置步骤：
  1. 在引脚图中配置 I2C1 引脚：
     - I2C1_SCL → PB6
     - I2C1_SDA → PB7
  2. 在 Connectivity → I2C1 中配置：
     - Mode: I2C
     - Speed: Standard Mode (100kHz) 或 Fast Mode (400kHz)
     - Own Address: 0 (主机模式)
  3. 使能中断和 DMA (可选)
```

### 4.4 定时器配置

```
配置步骤：
  1. 在 Timers → TIM2 中配置：
     - Clock Source: Internal Clock
     - Channel 1: PWM Generation CH1
     - Prescaler: 72-1 (1MHz 时钟)
     - Counter Period: 1000-1 (1kHz PWM)
     - Pulse: 500 (50% 占空比)
  2. 配置 PWM 引脚
  3. 使能中断 (可选)
```

---

## 5. 代码生成设置

### 5.1 项目设置

```
Project Manager 标签：

Project Settings:
  - Project Name: my_project
  - Location: E:\STM32Projects
  - Toolchain: STM32CubeIDE 或 MDK-ARM

Code Generator:
  - Generate peripheral initialization as a pair of .c/.h files
  - Keep user code when re-generating
  - Delete previously generated code when not re-generating
```

### 5.2 生成代码结构

```
my_project/
├── Core/
│   ├── Inc/                — 头文件
│   │   ├── main.h
│   │   ├── stm32f1xx_hal_conf.h
│   │   └── stm32f1xx_it.h
│   └── Src/                — 源文件
│       ├── main.c
│       ├── stm32f1xx_hal_msp.c
│       ├── stm32f1xx_it.c
│       └── system_stm32f1xx.c
├── Drivers/                — HAL 库
│   ├── CMSIS/
│   └── STM32F1xx_HAL_Driver/
└── my_project.ioc          — CubeMX 配置文件
```

### 5.3 用户代码区域

```c
/* main.c 中的用户代码区域 */

/* USER CODE BEGIN 0 */
// 全局变量定义
/* USER CODE END 0 */

int main(void) {
    /* USER CODE BEGIN 1 */
    // main 函数开头的代码
    /* USER CODE END 1 */

    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();

    /* USER CODE BEGIN 2 */
    // 外设初始化后的代码
    /* USER CODE END 2 */

    while (1) {
        /* USER CODE BEGIN 3 */
        // 主循环代码
        /* USER CODE END 3 */
    }
}
```

> **重要**：用户代码必须写在 `USER CODE BEGIN` 和 `USER CODE END` 之间，否则重新生成代码时会被覆盖。

---

## 6. 引脚冲突解决

### 6.1 常见冲突

| 冲突 | 原因 | 解决方案 |
|------|------|----------|
| USART1_TX 和 SPI1_SCK | 都使用 PA9 | 使用其他 UART 或 SPI |
| I2C1_SCL 和 TIM3_CH1 | 都使用 PB6 | 使用其他 I2C 或定时器 |
| ADC1_IN0 和 DAC_OUT1 | 都使用 PA0 | 选择其中一个功能 |

### 6.2 引脚复用表

```
STM32F103C8 引脚复用 (部分)：

PA0: ADC1_IN0, USART2_CTS, TIM2_CH1, TIM5_CH1
PA1: ADC1_IN1, USART2_RTS, TIM2_CH2, TIM5_CH2
PA2: ADC1_IN2, USART2_TX, TIM2_CH3, TIM5_CH3
PA3: ADC1_IN3, USART2_RX, TIM2_CH4, TIM5_CH4
PA4: ADC1_IN4, SPI1_NSS, USART2_CK
PA5: ADC1_IN5, SPI1_SCK
PA6: ADC1_IN6, SPI1_MISO, TIM3_CH1
PA7: ADC1_IN7, SPI1_MOSI, TIM3_CH2
PA8: USART1_CK, TIM1_CH1
PA9: USART1_TX, TIM1_CH2
PA10: USART1_RX, TIM1_CH3
PA11: USB_DM, CAN1_RX
PA12: USB_DP, CAN1_TX
PA13: SWDIO
PA14: SWCLK
PA15: SPI3_NSS, TIM2_CH1
```

---

## 7. 实践项目：UART + GPIO

### 7.1 项目需求

```
功能：
  1. PA5 连接 LED，500ms 闪烁
  2. PB0 连接按键，按下切换 LED
  3. USART1 (115200) 输出按键计数
  4. 每秒输出一次 "Hello STM32!"
```

### 7.2 CubeMX 配置步骤

```
1. 选择芯片 STM32F103C8
2. 配置 RCC：
   - HSE: Crystal/Ceramic Resonator
3. 配置 SYS：
   - Debug: Serial Wire
4. 配置 GPIO：
   - PA5: GPIO_Output, Label=LED
   - PB0: GPIO_Input, Label=BTN, Pull-Up
5. 配置 USART1：
   - Mode: Asynchronous
   - Baud Rate: 115200
6. 配置时钟：
   - HSE = 8MHz
   - PLL × 9 = 72MHz
7. 生成代码
```

### 7.3 用户代码

```c
/* main.c */
/* USER CODE BEGIN Includes */
#include <stdio.h>
#include <string.h>
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
uint32_t btn_count = 0;
uint8_t btn_last_state = 1;
uint32_t last_tick = 0;
/* USER CODE END PV */

/* 重定向 printf 到 UART */
/* USER CODE BEGIN 0 */
int fputc(int ch, FILE *f) {
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
    return ch;
}
/* USER CODE END 0 */

int main(void) {
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_USART1_UART_Init();

    /* USER CODE BEGIN 2 */
    printf("=== STM32 UART + GPIO Demo ===\r\n");
    printf("Press button to count...\r\n");
    /* USER CODE END 2 */

    while (1) {
        /* USER CODE BEGIN 3 */

        /* LED 闪烁 */
        HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
        HAL_Delay(500);

        /* 按键检测 */
        uint8_t btn_state = HAL_GPIO_ReadPin(BTN_GPIO_Port, BTN_Pin);
        if (btn_state == GPIO_PIN_RESET && btn_last_state == GPIO_PIN_SET) {
            btn_count++;
            printf("Button pressed! Count: %lu\r\n", btn_count);
        }
        btn_last_state = btn_state;

        /* 每秒输出 */
        if (HAL_GetTick() - last_tick >= 1000) {
            last_tick = HAL_GetTick();
            printf("Hello STM32! Tick: %lu\r\n", HAL_GetTick());
        }

        /* USER CODE END 3 */
    }
}
```

---

## 关键资源

- [STM32CubeMX 下载](https://www.st.com/en/development-tools/stm32cubemx.html) — 官方配置工具
- [STM32CubeMX 用户手册](https://www.st.com/resource/en/user_manual/um1718-description-of-stm32l4l5stm32cube-mcu-package-stmicroelectronics.pdf) — 官方文档
- [HAL 库参考](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf) — HAL 驱动文档

## 延伸阅读

- [04-GPIO深入](./04-GPIO深入.md) — GPIO 详细配置
- [05-中断系统NVIC](./05-中断系统NVIC.md) — 中断配置

## 思考题

1. CubeMX 生成的代码中，为什么用户代码要写在 `USER CODE BEGIN/END` 之间？如果不遵守会怎样？

2. 如果需要将 STM32F103 的系统时钟配置为 72MHz，PLL 的倍频系数应该是多少？如果 HSE 是 12MHz 而不是 8MHz，倍频系数又应该是多少？

3. CubeMX 生成的 HAL 库代码和直接操作寄存器各有什么优缺点？

<details>
<summary>参考答案</summary>

1. CubeMX 重新生成代码时，只会保留 `USER CODE BEGIN/END` 之间的内容，其他区域会被覆盖。如果不遵守，用户的代码会在下次生成时丢失。这是 CubeMX 的设计原则：工具管理的代码和用户代码分离。

2. 8MHz HSE 时：PLL 倍频 = 9，72MHz = 8MHz × 9。12MHz HSE 时：PLL 倍频 = 6，72MHz = 12MHz × 6。也可以选择 PLL 倍频 = 6，72MHz = 12MHz × 6。注意 PLL 输入需要在 4-16MHz 范围内，所以 12MHz 不能直接用 2 倍频（24MHz 超出范围）。

3. HAL 库优点：可移植性强、代码规范、减少错误、有技术支持。缺点：代码冗长、执行效率低、占用 Flash/RAM 多。寄存器操作优点：代码精简、执行效率高、完全控制。缺点：可移植性差、容易出错、需要深入理解硬件。建议：学习阶段用 HAL 库快速上手，理解原理后用寄存器优化关键代码。

</details>
