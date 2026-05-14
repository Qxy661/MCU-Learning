# RISC-V 指令集架构

> 预计阅读：25 分钟 | 前置知识：计算机组成原理基础

---

## 1. RISC-V 概述

### 1.1 什么是 RISC-V

RISC-V (读作 "RISC-Five") 是一个开源的精简指令集计算机 (RISC) 架构，2010 年诞生于加州大学伯克利分校。与 ARM 和 x86 不同，RISC-V 是完全开放的，任何人可以免费使用、修改和制造芯片。

```mermaid
graph LR
    subgraph 指令集架构对比
        subgraph 闭源架构
            ARM[ARM<br>授权收费]
            X86[x86<br>Intel/AMD 垄断]
        end
        subgraph 开源架构
            RISCV[RISC-V<br>完全开放]
        end
    end

    style ARM fill:#ffcdd2
    style X86 fill:#ffcdd2
    style RISCV fill:#c8e6c9
```

### 1.2 RISC-V 的优势

| 优势 | 说明 |
|------|------|
| 开源免费 | 无需授权费，降低芯片设计成本 |
| 模块化设计 | 基础指令集 + 可选扩展，灵活组合 |
| 简洁优雅 | 指令数量少，易于学习和实现 |
| 硅片面积小 | 基础实现仅需约 15K 门电路 |
| 生态完善 | GCC/LLVM/Linux/FreeRTOS 等全面支持 |
| 中国主导 | 中国 RISC-V 芯片出货量全球领先 |

### 1.3 RISC-V 发展历程

```
2010  伯克利大学启动 RISC-V 项目
2014  RISC-V 基金会成立
2017  第一款 RISC-V 芯片量产 (SiFive FE310)
2018  中国 RISC-V 产业联盟成立
2019  阿里平头哥发布玄铁 910
2021  CH32V003 发布，单价低于 0.1 美元
2023  RISC-V 芯片全球出货量超 100 亿颗
2025  RISC-V 在 IoT/MCU 领域占据主流地位
```

---

## 2. RISC-V 指令集体系

### 2.1 基础指令集

RISC-V 采用模块化设计，基础指令集必须实现，扩展指令集按需选择：

```mermaid
graph TD
    subgraph RISC-V 指令集模块
        BASE[基础指令集<br>必须实现]
        EXT[扩展指令集<br>可选]

        BASE --> RV32I[RV32I<br>32位整数]
        BASE --> RV32E[RV32E<br>嵌入式 16 寄存器]
        BASE --> RV64I[RV64I<br>64位整数]
        BASE --> RV128I[RV128I<br>128位整数]

        EXT --> M[M 扩展<br>乘除法]
        EXT --> A[A 扩展<br>原子操作]
        EXT --> F[F 扩展<br>单精度浮点]
        EXT --> D[D 扩展<br>双精度浮点]
        EXT --> C[C 扩展<br>压缩指令]
        EXT --> V[V 扩展<br>向量/SIMD]
    end

    style BASE fill:#fff3e0
    style EXT fill:#e1f5fe
```

### 2.2 指令集详解

| 指令集 | 全称 | 功能 | 寄存器 | 典型应用 |
|--------|------|------|--------|----------|
| RV32I | Integer | 基础整数运算 | 32 个 | 所有 RISC-V 处理器 |
| RV32E | Embedded | 嵌入式精简版 | 16 个 | 超低功耗 MCU |
| RV64I | Integer 64-bit | 64 位整数运算 | 32 个 | 应用处理器 |
| M | Multiply | 硬件乘除法 | - | 数学计算密集型 |
| A | Atomic | 原子操作 | - | 多核同步 |
| F | Float | 单精度浮点 | 32 个 FPR | 信号处理 |
| Double | Double | 双精度浮点 | 32 个 FPR | 科学计算 |
| C | Compressed | 16 位压缩指令 | - | 代码体积优化 |
| V | Vector | 向量/SIMD | 32 个 VPR | AI/ML 加速 |

**常见组合**：
- **RV32IMAC**：嵌入式 MCU 常用 (CH32V、GD32)
- **RV32IMFC**：带浮点的 MCU
- **RV64GC**：应用处理器 (Linux 运行)

### 2.3 RV32I 基础指令格式

RISC-V 指令固定为 32 位 (RV32I)，有 6 种编码格式：

```
R 类型 (寄存器-寄存器运算)：
┌─────────┬─────┬─────┬─────┬─────┬─────────┐
│ funct7  │ rs2 │ rs1 │funct3│ rd │ opcode  │
│  7 bit  │5 bit│5 bit│3 bit │5 bit│ 7 bit  │
└─────────┴─────┴─────┴─────┴─────┴─────────┘

I 类型 (立即数运算/加载)：
┌──────────────┬─────┬─────┬─────┬─────────┐
│   imm[11:0]  │ rs1 │funct3│ rd │ opcode  │
│    12 bit    │5 bit│3 bit │5 bit│ 7 bit  │
└──────────────┴─────┴─────┴─────┴─────────┘

S 类型 (存储)：
┌───────┬─────┬─────┬─────┬───────┬─────────┐
│imm[11:5]│ rs2 │ rs1 │funct3│imm[4:0]│ opcode │
│  7 bit │5 bit│5 bit│3 bit │ 5 bit │ 7 bit │
└───────┴─────┴─────┴─────┴───────┴─────────┘
```

### 2.4 常用指令示例

```assembly
# RV32I 常用指令
add  x1, x2, x3      # x1 = x2 + x3
addi x1, x2, 100      # x1 = x2 + 100
sub  x1, x2, x3       # x1 = x2 - x3
and  x1, x2, x3       # x1 = x2 & x3
or   x1, x2, x3       # x1 = x2 | x3
lw   x1, 0(x2)        # x1 = Memory[x2 + 0]
sw   x1, 0(x2)        # Memory[x2 + 0] = x1
beq  x1, x2, label    # if (x1 == x2) goto label
jal  x1, label        # x1 = PC+4; goto label

# M 扩展 (乘除法)
mul  x1, x2, x3       # x1 = x2 * x3 (低32位)
div  x1, x2, x3       # x1 = x2 / x3
rem  x1, x2, x3       # x1 = x2 % x3

# C 扩展 (压缩指令，16位)
c.add  x1, x2         # x1 += x2
c.li   x1, 5          # x1 = 5
c.beqz x1, label      # if (x1 == 0) goto label
```

---

## 3. 特权级模式

### 3.1 特权级层次

RISC-V 定义了三个特权级，从低到高：

```mermaid
graph TD
    subgraph RISC-V 特权级
        U[User 模式<br>用户程序<br>特权级 0]
        S[Supervisor 模式<br>操作系统<br>特权级 1]
        M[Machine 模式<br>固件/BIOS<br>特权级 3]

        U --> S
        S --> M
    end

    style U fill:#e1f5fe
    style S fill:#fff3e0
    style M fill:#fce4ec
```

| 特权级 | 编码 | 用途 | 典型运行 |
|--------|------|------|----------|
| Machine (M) | 3 | 最高特权，管理所有资源 | Bootloader, RTOS |
| Supervisor (S) | 1 | 操作系统内核 | Linux 内核 |
| User (U) | 0 | 用户应用程序 | 用户程序 |

### 3.2 嵌入式 MCU 的特权级使用

大多数 RISC-V MCU 只实现 Machine 模式：

```
┌─────────────────────────────────────────┐
│           RISC-V MCU 特权级             │
├─────────────────────────────────────────┤
│                                         │
│  Machine 模式 (M-Mode)                  │
│  ┌─────────────────────────────────┐    │
│  │  固件 / RTOS 内核               │    │
│  │  - 中断处理                     │    │
│  │  - 外设驱动                     │    │
│  │  - 应用代码                     │    │
│  └─────────────────────────────────┘    │
│                                         │
│  可选: User 模式 (U-Mode)               │
│  ┌─────────────────────────────────┐    │
│  │  用户应用程序 (需要 MPU)         │    │
│  └─────────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

---

## 4. RISC-V vs ARM 对比

### 4.1 架构对比

| 特性 | RISC-V | ARM Cortex-M | 说明 |
|------|--------|-------------|------|
| 指令集 | 开源 | 授权 | RISC-V 无授权费 |
| 指令数量 | ~100 (RV32I) | ~200+ | RISC-V 更简洁 |
| 指令长度 | 16/32 位混合 | 16/32 位混合 | 类似 |
| 寄存器 | 32 个通用 | 13 个通用 | RISC-V 更多 |
| 中断 | CLINT/PLIC | NVIC | ARM NVIC 更成熟 |
| 调试 | JTAG/DMI | SWD/JTAG | 类似 |
| 生态 | 快速成长 | 非常成熟 | ARM 生态更完善 |
| 中国支持 | 非常强 | 一般 | RISC-V 国产化优势 |

### 4.2 性能对比 (同级别 MCU)

| 芯片 | 架构 | 主频 | Flash | SRAM | CoreMark |
|------|------|------|-------|------|----------|
| CH32V003 | RISC-V 48MHz | 48MHz | 16KB | 2KB | ~120 |
| STM32F030 | Cortex-M0 48MHz | 48MHz | 16KB | 4KB | ~130 |
| CH32V307 | RISC-V 144MHz | 144MHz | 256KB | 64KB | ~450 |
| STM32F103 | Cortex-M3 72MHz | 72MHz | 64KB | 20KB | ~220 |
| GD32VF103 | RISC-V 108MHz | 108MHz | 128KB | 32KB | ~340 |

---

## 5. 中国 RISC-V 生态

### 5.1 中国 RISC-V 产业格局

```mermaid
graph TD
    subgraph 中国 RISC-V 生态
        subgraph 芯片厂商
            WCH[沁恒微电子<br>CH32V 系列]
            GD[兆易创新<br>GD32VF 系列]
            ALI[阿里平头哥<br>玄铁内核]
            BOUMI[博流智能<br>BL602/BL808]
            ESP[乐鑫科技<br>ESP32-C3/H2]
        end

        subgraph 内核 IP
            TIE[玄铁 C906/C910]
            NUCLEI[芯来科技<br>N200/N300]
            SIENGINE[赛昉科技<br>StarFive]
        end

        subgraph 软件生态
            RTT[RT-Thread]
            RTOS[FreeRTOS]
            LINUX[Linux]
            ARRTINO[Arduino]
        end

        WCH --> NUCLEI
        GD --> NUCLEI
        ALI --> TIE
    end
```

### 5.2 代表性 RISC-V 芯片

| 芯片 | 厂商 | 内核 | 主频 | 特点 | 价格 |
|------|------|------|------|------|------|
| CH32V003 | 沁恒 | RISC-V4C | 48MHz | 超低成本 | <1 元 |
| CH32V307 | 沁恒 | RISC-V4F | 144MHz | 带以太网/USB | ~8 元 |
| GD32VF103 | 兆易 | N200 | 108MHz | STM32 兼容引脚 | ~6 元 |
| BL602 | 博流 | RISC-V 32-bit | 144MHz | WiFi + BLE | ~5 元 |
| ESP32-C3 | 乐鑫 | RISC-V 32-bit | 160MHz | WiFi + BLE | ~6 元 |

---

## 关键资源

- [RISC-V 官网](https://riscv.org/) — RISC-V 基金会
- [RISC-V 规范](https://riscv.org/technical/specifications/) — 官方指令集规范
- [RISC-V 中文社区](https://www.riscv-mcu.com/) — 中文技术社区
- [芯来科技](https://www.nucleisys.com/) — RISC-V 内核 IP
- [平头哥半导体](https://www.t-head.cn/) — 阿里 RISC-V 芯片

## 延伸阅读

- [02-CH32V003 入门开发](./02-CH32V003入门开发.md) — 超低成本 RISC-V MCU
- [03-GD32 开发指南](./03-GD32开发指南.md) — STM32 兼容国产芯片
- [04-国产 MCU 生态概览](./04-国产MCU生态概览.md) — 中国芯全景

## 思考题

1. RISC-V 的模块化设计相比 ARM 的固定指令集有什么优势？举一个实际场景说明。

2. 为什么中国芯片厂商如此热衷于 RISC-V？这与国际形势有什么关系？

3. RISC-V 的 C 扩展 (压缩指令) 能减少多少代码体积？这对嵌入式 MCU 有什么意义？

<details>
<summary>参考答案</summary>

1. RISC-V 模块化允许芯片设计者只实现需要的扩展，减少硅片面积和功耗。例如，一个简单的温度传感器节点只需要 RV32IC（基础整数 + 压缩指令），不需要浮点和乘除法硬件。而 ARM Cortex-M4 固定包含 DSP 和浮点单元，即使不需要也会占用面积。这种灵活性使 RISC-V 特别适合定制化芯片。

2. 原因：(1) 开源免费，无需向 ARM/Intel 支付授权费；(2) 自主可控，不受美国出口管制影响；(3) 中国在 RISC-V 基金会中有重要话语权；(4) 国产替代政策支持；(5) 物联网/IoT 领域 RISC-V 已经具备竞争力。国际形势下，ARM 可能限制授权，RISC-V 成为中国的战略选择。

3. C 扩展通常能减少 25%-30% 的代码体积。对于 Flash 只有 16KB 的 MCU (如 CH32V003)，这意味着可以放入更多功能代码，或使用更小的 Flash 降低成本。压缩指令解码器面积增加很小，但带来的代码密度提升非常显著。

</details>
