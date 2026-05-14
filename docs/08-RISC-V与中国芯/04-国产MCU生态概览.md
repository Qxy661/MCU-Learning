# 国产 MCU 生态概览

> 预计阅读：20 分钟 | 前置知识：MCU 基本概念

---

## 1. 中国 MCU 市场格局

### 1.1 市场规模

中国是全球最大的 MCU 消费市场，占全球约 30% 的份额。近年来，国产 MCU 厂商快速崛起，在多个领域实现了对进口芯片的替代。

```mermaid
graph TD
    subgraph 中国 MCU 市场格局
        subgraph 国际厂商
            ST[ST 意法半导体<br>STM32 系列]
            TI[TI 德州仪器]
            NXP[NXP 恩智浦]
            MICROCHIP[Microchip<br>PIC/AVR/SAM]
        end

        subgraph 国产厂商
            GD[兆易创新<br>GD32 系列]
            WCH[沁恒微电子<br>CH32 系列]
            AT[雅特力<br>AT32 系列]
            HK[华大半导体<br>HK32 系列]
            MM[灵动微电子<br>MM32 系列]
            CW[芯旺微电子<br>CW32 系列]
            GD_RISC[兆易创新<br>GD32VF 系列]
        end

        ST --> GD
        ST --> AT
        ST --> MM
    end
```

### 1.2 国产 MCU 对比总览

| 厂商 | 代表型号 | 内核 | 主频 | 特点 | 价格区间 |
|------|----------|------|------|------|----------|
| 兆易创新 | GD32F103 | Cortex-M3 | 108MHz | STM32 兼容，生态成熟 | 3-15 元 |
| 沁恒微电子 | CH32V003 | RISC-V | 48MHz | 超低成本，<1 元 | 0.5-1 元 |
| 雅特力 | AT32F403A | Cortex-M4 | 240MHz | 高性能，STM32 兼容 | 5-20 元 |
| 华大半导体 | HK32F030 | Cortex-M0 | 72MHz | 低功耗，车规级 | 2-8 元 |
| 灵动微电子 | MM32F103 | Cortex-M3 | 120MHz | STM32 兼容，性价比高 | 3-12 元 |
| 芯旺微电子 | CW32F030 | RISC-V | 64MHz | 自主内核，低功耗 | 2-6 元 |
| 极海半导体 | APM32F103 | Cortex-M3 | 96MHz | STM32 兼容，车规级 | 3-10 元 |
| 中微半导体 | CMS32L051 | Cortex-M0+ | 64MHz | 超低功耗 | 2-5 元 |

---

## 2. 主要厂商详解

### 2.1 兆易创新 (GigaDevice)

兆易创新是国产 MCU 的领军企业，GD32 系列是国内用量最大的国产 MCU。

```mermaid
graph LR
    subgraph GD32 产品线
        GD32F1[GD32F103<br>主流型<br>对标 STM32F103]
        GD32F3[GD32F303<br>增强型<br>对标 STM32F303]
        GD32F4[GD32F450<br>高性能<br>对标 STM32F407]
        GD32E[GD32E230<br>电机型<br>专用电机控制]
        GD32L[GD32L233<br>低功耗型<br>对标 STM32L0]
        GD32V[GD32VF103<br>RISC-V<br>自主内核]
    end
```

**关键数据**：
- 2024 年 MCU 出货量超 10 亿颗
- 市场份额国产 MCU 第一
- 客户覆盖消费电子、工业控制、汽车电子

### 2.2 沁恒微电子 (WCH)

沁恒以 RISC-V 芯片著称，CH32V003 是全球最便宜的 32 位 MCU。

| 产品 | 内核 | 主频 | 特点 |
|------|------|------|------|
| CH32V003 | RISC-V4C | 48MHz | 超低成本，<1 元 |
| CH32V103 | RISC-V4A | 80MHz | USB，CAN |
| CH32V203 | RISC-V4C | 144MHz | 高性能，以太网 |
| CH32V307 | RISC-V4F | 144MHz | 旗舰级，双 USB |
| CH32X035 | RISC-V4C | 48MHz | USB PD 控制器 |

### 2.3 雅特力 (Artery/AT32)

雅特力专注于高性能 MCU，AT32F403A 主频高达 240MHz。

**关键优势**：
- 主频高 (240MHz)，适合计算密集型应用
- 外设与 STM32 高度兼容
- 内置 CAN FD，适合汽车电子
- 价格比 STM32 低 30-50%

### 2.4 灵动微电子 (MindMotion)

MM32 系列是国内出货量第二的国产 MCU。

**产品特点**：
- MM32F103 完全对标 STM32F103
- 提供兼容的固件库
- 价格比 GD32 更低
- 生态持续完善中

---

## 3. RT-Thread 与国产 MCU

### 3.1 RT-Thread 概述

RT-Thread 是中国最流行的开源实时操作系统，在国产 MCU 上有极好的支持。

```mermaid
graph TD
    subgraph RT-Thread 生态
        RTT[RT-Thread<br>实时操作系统]
        RTT_STD[RT-Thread 标准版<br>完整功能]
        RTT_NANO[RT-Thread Nano<br>极简内核]
        RTT_SMART[RT-Thread Smart<br>混合微内核]

        RTT --> RTT_STD
        RTT --> RTT_NANO
        RTT --> RTT_SMART

        RTT_STD --> GD32_SUPP[GD32 BSP]
        RTT_STD --> CH32_SUPP[CH32 BSP]
        RTT_STD --> AT32_SUPP[AT32 BSP]
        RTT_STD --> MM32_SUPP[MM32 BSP]
    end
```

### 3.2 RT-Thread 对国产 MCU 的支持

| 芯片 | RT-Thread 支持 | BSP 状态 | 说明 |
|------|---------------|----------|------|
| GD32F103 | 完全支持 | 官方 BSP | 最成熟 |
| GD32VF103 | 完全支持 | 官方 BSP | RISC-V 支持好 |
| CH32V003 | 社区支持 | 第三方 | 可用 RT-Thread Nano |
| CH32V307 | 完全支持 | 官方 BSP | 功能完整 |
| AT32F403A | 完全支持 | 官方 BSP | 高性能支持 |
| MM32F103 | 完全支持 | 官方 BSP | 社区活跃 |

### 3.3 在 GD32 上使用 RT-Thread

```c
// RT-Thread GD32 示例
#include <rtthread.h>
#include <rtdevice.h>
#include <board.h>

#define LED_PIN    GET_PIN(A, 0)

// LED 闪烁线程
void led_thread_entry(void *parameter) {
    rt_pin_mode(LED_PIN, PIN_MODE_OUTPUT);
    while (1) {
        rt_pin_write(LED_PIN, PIN_HIGH);
        rt_thread_mdelay(500);
        rt_pin_write(LED_PIN, PIN_LOW);
        rt_thread_mdelay(500);
    }
}

int main(void) {
    rt_thread_t tid = rt_thread_create("led", led_thread_entry,
                                       RT_NULL, 512, 10, 10);
    if (tid != RT_NULL) {
        rt_thread_startup(tid);
    }
    return 0;
}
```

---

## 4. 行业趋势

### 4.1 国产替代趋势

```mermaid
graph TD
    subgraph 国产替代进程
        A[2018-2019<br>起步阶段] --> B[2020-2021<br>快速增长]
        B --> C[2022-2023<br>全面替代]
        C --> D[2024-2026<br>高端突破]

        A --> |消费电子| B
        B --> |工业控制| C
        C --> |汽车电子| D
        D --> |航空航天| E[未来]
    end
```

### 4.2 供应链安全

| 领域 | 国产化率 (2025) | 目标 (2030) | 主要替代厂商 |
|------|----------------|-------------|-------------|
| 消费电子 | 60% | 80% | GD32, AT32 |
| 工业控制 | 35% | 60% | GD32, MM32 |
| 汽车电子 | 15% | 40% | APM32, GD32 |
| 航空航天 | 5% | 20% | 定制化方案 |

---

## 5. 无人机应用：国产 MCU 在飞控中的应用

### 5.1 无人机飞控 MCU 选型

| MCU | 适用场景 | 优势 | 劣势 |
|-----|----------|------|------|
| STM32F405 | 主流飞控 | 生态成熟，社区大 | 价格较高 |
| GD32F450 | 国产替代 | 高主频，价格低 | 生态稍弱 |
| AT32F403A | 高性能飞控 | 240MHz，CAN FD | 社区较小 |
| CH32V307 | RISC-V 飞控 | 自主架构，双 USB | 实时性待验证 |

### 5.2 国产飞控方案

```mermaid
graph TD
    subgraph 国产飞控方案
        FC[飞控系统]
        GD_FC[GD32F450 飞控<br>对标 STM32F405]
        AT_FC[AT32F403A 飞控<br>高性能方案]
        CH_FC[CH32V307 飞控<br>RISC-V 方案]

        FC --> GD_FC
        FC --> AT_FC
        FC --> CH_FC
    end
```

---

## 关键资源

- [兆易创新](https://www.gigadevice.com/) — GD32 官网
- [沁恒微电子](https://www.wch.cn/) — CH32 官网
- [雅特力](https://www.arterychip.com/) — AT32 官网
- [灵动微电子](https://www.mindmotion.com.cn/) — MM32 官网
- [RT-Thread](https://www.rt-thread.io/) — 国产 RTOS
- [芯来科技](https://www.nucleisys.com/) — RISC-V 内核 IP

## 延伸阅读

- [01-RISC-V 指令集架构](./01-RISC-V指令集架构.md) — RISC-V 架构基础
- [02-CH32V003 入门开发](./02-CH32V003入门开发.md) — 超低成本 RISC-V
- [03-GD32 开发指南](./03-GD32开发指南.md) — GD32 开发详解
- [05-RISC-V 嵌入式 RTOS](./05-RISC-V嵌入式RTOS.md) — RTOS 与 RISC-V

## 思考题

1. 国产 MCU 最大的挑战是什么？技术层面和生态层面各有什么困难？

2. 在无人机飞控项目中，你会选择 GD32F450 还是 STM32F405？列出你的决策依据。

3. RT-Thread 为什么能在中国 MCU 生态中占据主导地位？它与 FreeRTOS 的定位有什么不同？

<details>
<summary>参考答案</summary>

1. 技术挑战：(1) 高端 MCU (Cortex-M7 级别) 产品较少；(2) 车规级认证周期长；(3) 模拟外设精度 (ADC/DAC) 与国际大厂有差距。生态挑战：(1) 开发工具和文档不如 STM32 完善；(2) 社区规模小，问题解决慢；(3) 第三方库和中间件支持不足；(4) 大学教材仍以 STM32 为主。

2. 选择取决于项目需求：如果追求供货安全和成本控制，选 GD32F450；如果追求生态成熟度和社区支持，选 STM32F405。对于量产产品，GD32 性价比更高；对于研发原型，STM32 工具链更完善。建议：先用 STM32 开发，验证功能后再移植到 GD32。

3. RT-Thread 优势：(1) 中文文档和社区，国内开发者友好；(2) 官方 BSP 直接支持国产芯片；(3) 组件丰富 (文件系统、网络、GUI)；(4) Nano 版本极小，适合 MCU。与 FreeRTOS 的区别：FreeRTOS 只是内核，RT-Thread 是完整 OS；RT-Thread 国产芯片支持更好；FreeRTOS 全球生态更大。

</details>
