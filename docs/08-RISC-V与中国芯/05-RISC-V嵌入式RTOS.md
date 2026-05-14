# RISC-V 嵌入式 RTOS

> 预计阅读：25 分钟 | 前置知识：RTOS 基础、RISC-V 架构基础

---

## 1. RISC-V 与 RTOS

### 1.1 为什么 RISC-V 需要 RTOS

RISC-V MCU 越来越强大，复杂应用需要 RTOS 进行任务管理和资源调度。同时，RISC-V 的开源特性使得 RTOS 的移植和优化更加灵活。

```mermaid
graph TD
    subgraph RISC-V RTOS 生态
        subgraph 主流 RTOS
            FREERTOS[FreeRTOS<br>全球最流行]
            RTT[RT-Thread<br>中国最流行]
            ZEPHYR[Zephyr<br>Linux 基金会]
            TOCK[Tock OS<br>Rust 安全 OS]
        end

        subgraph RISC-V 芯片
            CH32[CH32V 系列]
            GD32[GD32VF 系列]
            ESP32[ESP32-C3/H2]
            BL602[BL602/BL808]
        end

        FREERTOS --> CH32
        FREERTOS --> ESP32
        RTT --> CH32
        RTT --> GD32
        ZEPHYR --> ESP32
        ZEPHYR --> GD32
        TOCK --> ESP32
    end
```

### 1.2 RTOS 选型对比

| RTOS | 语言 | 内核大小 | RISC-V 支持 | 中国生态 | 适用场景 |
|------|------|----------|-------------|----------|----------|
| FreeRTOS | C | ~6KB | 完善 | 一般 | 通用嵌入式 |
| RT-Thread | C | ~3KB (Nano) | 完善 | 非常强 | 国产芯片首选 |
| Zephyr | C | ~10KB | 完善 | 成长中 | IoT/可穿戴 |
| Tock OS | Rust | ~10KB | 支持 | 弱 | 安全关键 |
| LiteOS | C | ~3KB | 支持 | 中 | 华为生态 |
| NuttX | C | ~10KB | 支持 | 弱 | POSIX 兼容 |

---

## 2. FreeRTOS on RISC-V

### 2.1 FreeRTOS RISC-V 移植

FreeRTOS 对 RISC-V 有官方支持，包括 RV32I、RV32IM、RV32IMAC 等架构。

```mermaid
graph TD
    subgraph FreeRTOS RISC-V 移植层
        APP[应用层]
        KERNEL[FreeRTOS 内核]
        PORT[移植层 Port]
        CLINT[CLINT 中断控制器]
        RISCV_HW[RISC-V 硬件]

        APP --> KERNEL
        KERNEL --> PORT
        PORT --> CLINT
        CLINT --> RISCV_HW
    end
```

**移植关键文件**：
```
FreeRTOS/Source/portable/GCC/RISC-V/
├── portASM.S          # 汇编移植代码
├── port.c             # C 移植代码
└── portmacro.h        # 移植宏定义
```

### 2.2 FreeRTOS 在 ESP32-C3 上的应用

ESP-IDF 已经内置了 FreeRTOS 对 RISC-V 的支持：

```c
// ESP32-C3 FreeRTOS 示例
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"

static const char *TAG = "freertos_riscv";

// 任务 1：LED 闪烁
void task_led(void *pvParameters) {
    gpio_set_direction(GPIO_NUM_2, GPIO_MODE_OUTPUT);
    while (1) {
        gpio_set_level(GPIO_NUM_2, 1);
        vTaskDelay(pdMS_TO_TICKS(500));
        gpio_set_level(GPIO_NUM_2, 0);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

// 任务 2：串口打印
void task_print(void *pvParameters) {
    int count = 0;
    while (1) {
        ESP_LOGI(TAG, "RISC-V FreeRTOS count: %d", count++);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

void app_main(void) {
    xTaskCreate(task_led, "led", 2048, NULL, 5, NULL);
    xTaskCreate(task_print, "print", 2048, NULL, 3, NULL);
}
```

---

## 3. RT-Thread on RISC-V

### 3.1 RT-Thread 对 RISC-V 的支持

RT-Thread 是中国最流行的 RTOS，对国产 RISC-V 芯片有最好的支持。

```mermaid
graph TD
    subgraph RT-Thread RISC-V 支持
        RTT[RT-Thread]
        RTT_STD[标准版<br>完整功能]
        RTT_NANO[Nano 版<br>极简内核]
        RTT_SMART[Smart 版<br>微内核]

        RTT --> RTT_STD
        RTT --> RTT_NANO
        RTT --> RTT_SMART

        RTT_STD --> GD32VF[GD32VF103 BSP]
        RTT_STD --> CH32V[CH32V BSP]
        RTT_STD --> BL602_BSP[BL602 BSP]
        RTT_STD --> K210[K210 BSP]

        RTT_NANO --> MINI[最小系统<br>1.2KB RAM]
    end
```

### 3.2 RT-Thread Nano 在 CH32V003 上的应用

RT-Thread Nano 仅需 1.2KB RAM，可以在 CH32V003 (2KB SRAM) 上运行：

```c
// RT-Thread Nano on CH32V003
#include <rtthread.h>
#include <rthw.h>

#define LED_PIN  0  // PC0

// LED 线程
static void led_thread_entry(void *parameter) {
    while (1) {
        GPIOC->OUTDR ^= (1 << LED_PIN);
        rt_thread_mdelay(500);
    }
}

// 按键线程
static void key_thread_entry(void *parameter) {
    while (1) {
        if ((GPIOD->INDR & (1 << 2)) == 0) {
            rt_thread_mdelay(20);  // 消抖
            if ((GPIOD->INDR & (1 << 2)) == 0) {
                rt_kprintf("Key pressed!\n");
                while ((GPIOD->INDR & (1 << 2)) == 0);
            }
        }
        rt_thread_mdelay(10);
    }
}

int main(void) {
    // 配置 GPIO
    RCC->APB2PCENR |= RCC_APB2Periph_GPIOC | RCC_APB2Periph_GPIOD;
    GPIOC->CFGLR = (GPIOC->CFGLR & ~0xF) | 0x3;  // PC0 推挽输出
    GPIOD->CFGLR = (GPIOD->CFGLR & ~(0xF << 8)) | (0x8 << 8);  // PD2 上拉输入
    GPIOD->OUTDR |= (1 << 2);

    // 创建线程
    rt_thread_t led = rt_thread_create("led", led_thread_entry,
                                       RT_NULL, 256, 10, 10);
    if (led) rt_thread_startup(led);

    rt_thread_t key = rt_thread_create("key", key_thread_entry,
                                       RT_NULL, 256, 11, 10);
    if (key) rt_thread_startup(key);

    return 0;
}
```

### 3.3 RT-Thread 移植到 RISC-V 的关键步骤

```mermaid
graph TD
    A[准备 RISC-V 工程] --> B[添加 RT-Thread Nano 源码]
    B --> C[实现 port 文件]
    C --> D[配置中断向量]
    D --> E[实现 tick 定时器]
    E --> F[实现串口驱动]
    F --> G[编写应用代码]
    G --> H[编译测试]
```

**关键移植文件**：

```c
// context_switch.S - 上下文切换 (RISC-V)
.global rt_hw_context_switch
.global rt_hw_context_switch_to

rt_hw_context_switch:
    // 保存当前上下文到 from 栈
    addi sp, sp, -32*4
    sw ra,  0*4(sp)
    sw t0,  1*4(sp)
    sw t1,  2*4(sp)
    sw t2,  3*4(sp)
    sw a0,  4*4(sp)
    sw a1,  5*4(sp)
    // ... 保存所有寄存器
    sw x1, 31*4(sp)

    // 切换栈指针
    sw sp, 0(a0)        // *from = sp
    lw sp, 0(a1)        // sp = *to

    // 恢复 to 上下文
    lw ra,  0*4(sp)
    lw t0,  1*4(sp)
    // ... 恢复所有寄存器
    addi sp, sp, 32*4
    ret
```

---

## 4. Zephyr on RISC-V

### 4.1 Zephyr 简介

Zephyr 是 Linux 基金会支持的实时操作系统，特别适合 IoT 和可穿戴设备。

**Zephyr 特点**：
- 高度可配置 (Kconfig 系统)
- 支持多种架构 (ARM, RISC-V, x86, xtensa)
- 内置网络协议栈 (TCP/IP, MQTT, CoAP)
- 蓝牙 5.0 支持
- 安全特性 (内存保护、安全启动)

### 4.2 Zephyr RISC-V 支持

| 芯片 | 支持状态 | 说明 |
|------|----------|------|
| ESP32-C3 | 官方支持 | WiFi + BLE |
| GD32VF103 | 社区支持 | 基础功能 |
| SiFive HiFive1 | 官方支持 | 开发板支持 |
| QEMU RISC-V | 官方支持 | 模拟器 |

---

## 5. Tock OS (Rust-based)

### 5.1 Tock OS 概述

Tock OS 是用 Rust 编写的嵌入式操作系统，专注于安全性和可靠性。

```mermaid
graph TD
    subgraph Tock OS 架构
        APP1[用户 App 1]
        APP2[用户 App 2]
        APP3[用户 App 3]

        KERN[内核 Kernel]
        CAP[Capabilities<br>权限系统]
        DRIVER[硬件驱动]

        APP1 --> KERN
        APP2 --> KERN
        APP3 --> KERN
        KERN --> CAP
        CAP --> DRIVER
    end
```

### 5.2 Tock OS 特点

| 特性 | 说明 |
|------|------|
| 语言 | Rust (内存安全) |
| 内核/应用隔离 | MPU 硬件隔离 |
| 权限系统 | Capabilities 机制 |
| 低功耗 | 为传感器节点优化 |
| RISC-V 支持 | RV32I 架构 |

---

## 6. RTOS 选型指南

### 6.1 按场景选型

```mermaid
graph TD
    START[需要 RTOS] --> Q1{项目类型?}
    Q1 -->|通用嵌入式| FREERTOS[FreeRTOS]
    Q1 -->|国产芯片| RTT[RT-Thread]
    Q1 -->|IoT/网络| ZEPHYR[Zephyr]
    Q1 -->|安全关键| TOCK[Tock OS]

    FREERTOS --> Q2{需要网络?}
    Q2 -->|是| FREERTOS_PLUS[FreeRTOS+TCP]
    Q2 -->|否| FREERTOS_BASE[FreeRTOS 基础]

    RTT --> Q3{芯片 SRAM?}
    Q3 -->|<4KB| RTT_NANO[RT-Thread Nano]
    Q3 -->|>=16KB| RTT_STD[RT-Thread 标准版]
```

### 6.2 RISC-V RTOS 资源需求

| RTOS | 最小 RAM | 最小 Flash | 典型配置 |
|------|----------|------------|----------|
| FreeRTOS | 1KB | 6KB | 4KB RAM, 32KB Flash |
| RT-Thread Nano | 1.2KB | 3KB | 2KB RAM, 16KB Flash |
| RT-Thread 标准版 | 8KB | 32KB | 64KB RAM, 128KB Flash |
| Zephyr | 8KB | 32KB | 64KB RAM, 256KB Flash |
| Tock OS | 16KB | 64KB | 32KB RAM, 128KB Flash |

---

## 关键资源

- [FreeRTOS RISC-V 移植](https://github.com/FreeRTOS/FreeRTOS/tree/main/Source/portable/GCC/RISC-V) — 官方移植
- [RT-Thread 官网](https://www.rt-thread.io/) — 国产 RTOS
- [RT-Thread RISC-V BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/gd32) — GD32 BSP
- [Zephyr RISC-V](https://docs.zephyrproject.org/latest/boards/riscv/index.html) — Zephyr RISC-V 支持
- [Tock OS](https://www.tockos.org/) — Rust 安全 RTOS

## 延伸阅读

- [01-RISC-V 指令集架构](./01-RISC-V指令集架构.md) — RISC-V 基础
- [02-CH32V003 入门开发](./02-CH32V003入门开发.md) — CH32V003 实战
- [../05-RTOS实战/01-RTOS入门概念](../05-RTOS实战/01-RTOS入门概念.md) — RTOS 基础概念
- [../05-RTOS实战/02-FreeRTOS 任务管理](../05-RTOS实战/02-FreeRTOS任务管理.md) — FreeRTOS 深入

## 思考题

1. RT-Thread Nano 和 FreeRTOS 哪个更适合 CH32V003 这种只有 2KB SRAM 的芯片？为什么？

2. Tock OS 使用 Rust 语言有什么优势？在嵌入式领域，Rust 相比 C 的主要挑战是什么？

3. 在 RISC-V 芯片上运行 RTOS 时，中断上下文切换与 ARM Cortex-M 有什么不同？

<details>
<summary>参考答案</summary>

1. RT-Thread Nano 更适合。原因：(1) 最小只需 1.2KB RAM，比 FreeRTOS (约 1KB) 差不多，但 Nano 版本更精简；(2) RT-Thread 中文文档和社区支持更好；(3) CH32V003 官方提供了 RT-Thread Nano 移植示例；(4) Nano 版本支持基本的线程、定时器、信号量，满足简单应用。FreeRTOS 也可以，但移植工作量稍大。

2. Rust 优势：(1) 编译时内存安全检查，避免空指针、缓冲区溢出；(2) 无数据竞争（并发安全）；(3) 零成本抽象。挑战：(1) 学习曲线陡峭；(2) 嵌入式生态不如 C 成熟；(3) 编译器支持的芯片较少；(4) 现有 C 库的绑定需要额外工作。

3. ARM Cortex-M 硬件自动保存部分寄存器（R0-R3, R12, LR, PC, xPSR）到栈，上下文切换只需保存剩余寄存器。RISC-V 没有硬件自动保存，所有寄存器都需要软件保存，上下文切换代码更多。但 RISC-V 的 32 个通用寄存器比 ARM 的 16 个更多，函数调用时栈帧更小。ARM 的 NVIC 支持尾链优化，连续中断无需进出栈，RISC-V 的 PLIC 没有这个优化。

</details>
