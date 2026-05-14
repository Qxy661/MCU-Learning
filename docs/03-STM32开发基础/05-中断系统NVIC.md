# 中断系统 NVIC

> 预计阅读：25 分钟 | 前置知识：04-GPIO深入

---

## 1. NVIC 概述

### 1.1 什么是 NVIC？

NVIC (Nested Vectored Interrupt Controller) 是 ARM Cortex-M 内核的中断控制器：

| 特性 | 说明 |
|------|------|
| 嵌套 | 高优先级中断可打断低优先级 |
| 向量 | 中断向量表直接指向处理函数 |
| 优先级 | 支持抢占优先级和子优先级 |
| 延迟 | 低延迟中断响应 (12 个时钟周期) |
| 灵活 | 可配置优先级分组 |

### 1.2 STM32 中断数量

| 系列 | 中断线数 | 优先级位数 | 可配置优先级数 |
|------|----------|------------|----------------|
| STM32F1 | 68 | 4 位 | 16 |
| STM32F4 | 82 | 4 位 | 16 |
| STM32F7 | 98 | 4 位 | 16 |
| STM32H7 | 150 | 4 位 | 16 |

---

## 2. 中断优先级

### 2.1 优先级分组

STM32 支持 4 位优先级，分为抢占优先级和子优先级：

| 分组 | 抢占优先级位 | 子优先级位 | 抢占级数 | 子级数 |
|------|-------------|-----------|----------|--------|
| NVIC_PRIORITYGROUP_0 | 0 位 | 4 位 | 1 | 16 |
| NVIC_PRIORITYGROUP_1 | 1 位 | 3 位 | 2 | 8 |
| NVIC_PRIORITYGROUP_2 | 2 位 | 2 位 | 4 | 4 |
| NVIC_PRIORITYGROUP_3 | 3 位 | 1 位 | 8 | 2 |
| NVIC_PRIORITYGROUP_4 | 4 位 | 0 位 | 16 | 1 |

### 2.2 优先级规则

```
规则：
  1. 抢占优先级高的可以打断抢占优先级低的
  2. 同抢占优先级的中断不能互相嵌套
  3. 同抢占优先级且同子优先级的，按硬件编号顺序响应
  4. 数值越小，优先级越高 (0 最高)

推荐配置：
  - 关键中断 (电机控制): 抢占 0, 子 0
  - 传感器采样: 抢占 1, 子 0
  - 通信 (UART/SPI): 抢占 2, 子 0
  - 定时器: 抢占 3, 子 0
  - 用户按键: 抢占 3, 子 1
```

### 2.3 HAL 库优先级配置

```c
/* 配置中断优先级分组 */
HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_4);

/* 配置具体中断的优先级 */
HAL_NVIC_SetPriority(USART1_IRQn, 2, 0);   // 抢占 2, 子 0
HAL_NVIC_SetPriority(TIM2_IRQn, 1, 0);     // 抢占 1, 子 0
HAL_NVIC_SetPriority(EXTI0_IRQn, 3, 0);    // 抢占 3, 子 0

/* 使能中断 */
HAL_NVIC_EnableIRQ(USART1_IRQn);
HAL_NVIC_EnableIRQ(TIM2_IRQn);
HAL_NVIC_EnableIRQ(EXTI0_IRQn);
```

---

## 3. 中断向量表

### 3.1 向量表结构

```
中断向量表 (起始地址 0x00000000):

偏移量   中断号   中断源
0x000    —       初始 MSP 值
0x004    —       初始 PC 值 (Reset)
0x008    -14     NMI
0x00C    -13     HardFault
0x010    -12     MemManage
0x014    -11     BusFault
0x018    -10     UsageFault
0x02C    -5      SVCall
0x034    -2      PendSV
0x038    -1      SysTick
0x03C    0       WWDG
0x040    1       PVD
...
0x064    10      TIM2
0x068    11      TIM3
...
0x0AC    37      USART1
0x0B0    38      USART2
...
```

### 3.2 启动文件分析

```assembly
; startup_stm32f103c8tx.s (部分)
__Vectors:
    DCD     __initial_sp          ; 0x00: 初始栈指针
    DCD     Reset_Handler         ; 0x04: 复位处理函数
    DCD     NMI_Handler           ; 0x08: NMI
    DCD     HardFault_Handler     ; 0x0C: 硬件错误
    DCD     MemManage_Handler     ; 0x10: 内存管理错误
    DCD     BusFault_Handler      ; 0x14: 总线错误
    DCD     UsageFault_Handler    ; 0x18: 用法错误
    DCD     0                     ; 保留
    DCD     0                     ; 保留
    DCD     0                     ; 保留
    DCD     0                     ; 保留
    DCD     SVC_Handler           ; 0x2C: 系统调用
    DCD     DebugMon_Handler      ; 0x30: 调试监视
    DCD     0                     ; 保留
    DCD     PendSV_Handler        ; 0x38: 挂起服务
    DCD     SysTick_Handler       ; 0x3C: 系统滴答
    ; STM32 外设中断...
    DCD     WWDG_IRQHandler       ; 0x40
    DCD     PVD_IRQHandler        ; 0x44
    ; ...
    DCD     TIM2_IRQHandler       ; 0x64
    DCD     TIM3_IRQHandler       ; 0x68
    ; ...
    DCD     USART1_IRQHandler     ; 0xAC
    DCD     USART2_IRQHandler     ; 0xB0
    ; ...
```

---

## 4. EXTI 外部中断

### 4.1 EXTI 线路映射

```mermaid
graph TD
    subgraph GPIO 端口
        PA0
        PB0
        PC0
        PD0
    end

    subgraph EXTI 线路
        EXTI0["EXTI0"]
        EXTI1["EXTI1"]
        EXTI15["EXTI15"]
    end

    AFIO["AFIO<br/>EXTICR 寄存器"]

    PA0 --> AFIO
    PB0 --> AFIO
    PC0 --> AFIO
    PD0 --> AFIO
    AFIO -->|选择一个| EXTI0
    AFIO -->|选择一个| EXTI1
    AFIO -->|选择一个| EXTI15

    style AFIO fill:#fff3e0
```

> **注意**：每个 EXTI 线路同时只能映射到一个 GPIO 端口。例如 EXTI0 可以映射到 PA0 或 PB0，但不能同时映射两个。

### 4.2 EXTI 配置寄存器

```
EXTI 寄存器：

IMR  — 中断屏蔽寄存器 (1=使能, 0=屏蔽)
EMR  — 事件屏蔽寄存器
RTSR — 上升沿触发选择寄存器
FTSR — 下降沿触发选择寄存器
SWIER — 软件中断事件寄存器
PR   — 挂起寄存器 (写 1 清除)
```

### 4.3 完整 EXTI 配置

```c
/* 配置 PB0 为下降沿中断 */
void EXTI0_Config(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* 使能时钟 */
    __HAL_RCC_GPIOB_CLK_ENABLE();
    __HAL_RCC_AFIO_CLK_ENABLE();

    /* 配置 PB0 为上拉输入 */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_IT_FALLING;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);

    /* 配置 AFIO 映射 (CubeMX 自动完成) */
    __HAL_AFIO_REMAP_EXTI0_PB0();  // 或手动配置 AFIO->EXTICR[0]

    /* 配置 NVIC */
    HAL_NVIC_SetPriority(EXTI0_IRQn, 2, 0);
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);
}
```

---

## 5. 中断处理流程

### 5.1 中断响应流程

```mermaid
graph TD
    A[中断触发] --> B[硬件自动保存现场]
    B --> C[查找向量表]
    C --> D[跳转到中断服务函数]
    D --> E[执行用户代码]
    E --> F[清除中断标志]
    F --> G[硬件自动恢复现场]
    G --> H[返回主程序]

    style A fill:#e1f5fe
    style B fill:#fff3e0
    style E fill:#e8f5e9
    style G fill:#fce4ec
```

### 5.2 硬件自动保存的寄存器

```
中断发生时，硬件自动压栈：
  ┌─────────────┐
  │     xPSR     │  ← 程序状态寄存器
  │      PC      │  ← 返回地址
  │      LR      │  ← 链接寄存器
  │     R12      │
  │     R3       │
  │     R2       │
  │     R1       │
  │  参数/R0     │
  └─────────────┘
  共 8 个寄存器，32 字节
```

### 5.3 中断延迟

```
中断延迟 = 信号触发到第一条指令执行的时间

Cortex-M3/M4 中断延迟：
  固定延迟 = 12 个时钟周期
  + 向量表读取 = 1-2 个周期
  + 流水线填充 = 1-2 个周期
  总计 ≈ 12-16 个周期

@ 72MHz: 中断延迟 ≈ 167-222 ns
@ 168MHz: 中断延迟 ≈ 71-95 ns
```

---

## 6. 中断编程实践

### 6.1 HAL 库中断框架

```c
/* 1. 中断服务函数 (stm32f1xx_it.c) */
void USART1_IRQHandler(void) {
    HAL_UART_IRQHandler(&huart1);  // 调用 HAL 库处理函数
}

/* 2. HAL 库内部处理 */
// HAL_UART_IRQHandler() 会：
//   - 检查中断标志
//   - 调用相应的回调函数
//   - 清除中断标志

/* 3. 用户回调函数 (main.c) */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    if (huart->Instance == USART1) {
        // 处理接收完成
        process_data(rx_buffer);
        HAL_UART_Receive_IT(&huart1, rx_buffer, 1);  // 重新使能接收
    }
}
```

### 6.2 中断安全注意事项

```c
/* 错误示例：在中断中使用 printf */
void TIM2_IRQHandler(void) {
    printf("Timer interrupt!\n");  // 错误！printf 是阻塞函数
}

/* 正确示例：设置标志，主循环处理 */
volatile uint8_t timer_flag = 0;

void TIM2_IRQHandler(void) {
    timer_flag = 1;  // 仅设置标志
}

int main(void) {
    while (1) {
        if (timer_flag) {
            timer_flag = 0;
            printf("Timer interrupt!\n");  // 主循环中处理
        }
    }
}
```

### 6.3 中断中的共享变量

```c
/* 共享变量必须声明为 volatile */
volatile uint32_t g_timestamp = 0;

/* 多字节读写需要原子操作 */
volatile uint64_t g_large_counter = 0;

void TIM2_IRQHandler(void) {
    g_timestamp = HAL_GetTick();
    g_large_counter++;  // 32 位 MCU 上 32 位操作是原子的
                        // 64 位操作不是原子的，需要保护
}
```

---

## 7. 优先级配置实例

### 7.1 无人机飞控中断分配

```c
/* 飞控系统中断优先级配置 */
void flight_controller_nvic_config(void) {
    /* 最高优先级：电机控制 (1ms 周期) */
    HAL_NVIC_SetPriority(TIM1_UP_IRQn, 0, 0);

    /* 高优先级：传感器采样 (1kHz) */
    HAL_NVIC_SetPriority(TIM2_IRQn, 1, 0);

    /* 中优先级：姿态解算 (400Hz) */
    HAL_NVIC_SetPriority(TIM3_IRQn, 2, 0);

    /* 低优先级：通信 (UART) */
    HAL_NVIC_SetPriority(USART1_IRQn, 3, 0);  // GPS
    HAL_NVIC_SetPriority(USART2_IRQn, 3, 1);  // 遥控器
    HAL_NVIC_SetPriority(USART3_IRQn, 3, 2);  // 数传

    /* 最低优先级：用户按键 */
    HAL_NVIC_SetPriority(EXTI0_IRQn, 4, 0);
}
```

### 7.2 中断嵌套示例

```
时间线：
  t0: TIM2 中断触发 (优先级 1)
  t1: TIM2 ISR 开始执行
  t2: USART1 中断触发 (优先级 3) → 被阻塞
  t3: TIM1 中断触发 (优先级 0) → 打断 TIM2
  t4: TIM1 ISR 执行
  t5: TIM1 ISR 完成 → 返回 TIM2
  t6: TIM2 ISR 继续执行
  t7: TIM2 ISR 完成 → 检查被阻塞的 USART1
  t8: USART1 ISR 执行
  t9: USART1 ISR 完成 → 返回主程序
```

---

## 关键资源

- [ARM Cortex-M 中断文档](https://developer.arm.com/documentation/dui0552/latest/) — NVIC 详解
- [STM32 中断参考](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) — 中断章节

## 延伸阅读

- [06-时钟系统RCC](./06-时钟系统RCC.md) — 时钟与中断的关系
- [../04-STM32外设驱动/01-定时器与PWM.md](../04-STM32外设驱动/01-定时器与PWM.md) — 定时器中断

## 思考题

1. 为什么 ARM Cortex-M 的中断延迟是固定的？这与其他架构 (如 Cortex-A) 有什么区别？

2. 在 FreeRTOS 中，为什么建议将 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 设置为 5？这意味着什么？

3. 如果两个中断同时触发，优先级相同且子优先级也相同，哪个会先执行？

<details>
<summary>参考答案</summary>

1. Cortex-M 使用硬件自动保存/恢复现场 (8 个寄存器压栈)，无需软件干预，所以延迟固定。Cortex-A 需要软件保存现场 (可能需要保存几十个寄存器)，延迟不固定。Cortex-M 的设计目标是实时嵌入式应用，固定延迟保证了确定性。

2. `configMAX_SYSCALL_INTERRUPT_PRIORITY = 5` 意味着优先级数值 >= 5 的中断不能调用 FreeRTOS API (如 xSemaphoreGive, xQueueSend)。优先级 0-4 的中断可以打断 FreeRTOS 临界区，适用于需要极低延迟的硬件中断 (如电机控制)。这样既保证了实时性，又避免了优先级反转问题。

3. 当优先级和子优先级都相同时，按中断向量表中的硬件编号顺序响应。编号越小的中断先执行。例如 TIM2 (IRQ 10) 和 TIM3 (IRQ 11) 优先级相同时，TIM2 先执行。

</details>
