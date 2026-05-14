# PCB 设计入门

> 预计阅读：30 分钟 | 前置知识：电子电路基础

---

## 1. PCB 设计流程

### 1.1 完整设计流程

```mermaid
graph TD
    A[需求分析] --> B[原理图设计]
    B --> C[元器件选型]
    C --> D[PCB 布局]
    D --> E[PCB 布线]
    E --> F[DRC 检查]
    F --> G[生成 Gerber]
    G --> H[投板生产]
    H --> I[焊接组装]
    I --> J[测试调试]
```

### 1.2 设计工具对比

| 工具 | 价格 | 适用 | 特点 |
|------|------|------|------|
| KiCad | 免费 | 个人/开源项目 | 开源，功能强大 |
| Altium Designer | 昂贵 | 专业公司 | 功能最全 |
| 立创 EDA | 免费 | 国内个人 | 中文友好，LCSC 集成 |
| Eagle | 中等 | Maker 社区 | Arduino 官方使用 |
| OrCAD | 昂贵 | 大型企业 | 仿真强大 |

---

## 2. KiCad 基础

### 2.1 KiCad 工作流程

```mermaid
graph LR
    subgraph KiCad 工作流
        SCH[原理图编辑器<br>Eeschema] --> NET[生成网表]
        NET --> PCB[PCB 编辑器<br>Pcbnew]
        PCB --> GERBER[生成 Gerber]
    end
```

### 2.2 安装 KiCad

1. 访问 https://www.kicad.org/
2. 下载对应操作系统的安装包
3. 安装时选择所有组件
4. 首次启动后配置库路径

### 2.3 新建项目

```
File → New Project → 输入项目名 → 保存

项目结构：
my_board/
├── my_board.kicad_pro    # 项目文件
├── my_board.kicad_sch    # 原理图
├── my_board.kicad_pcb    # PCB
└── my_board.kicad_sym    # 自定义符号库 (可选)
```

---

## 3. 原理图设计

### 3.1 原理图设计步骤

```mermaid
graph TD
    A[放置元件] --> B[连线]
    B --> C[添加电源符号]
    C --> D[添加网络标签]
    D --> E[标注元件值]
    E --> F[ERC 检查]
    F --> G[生成网表]
```

### 3.2 STM32 最小系统原理图要素

```
STM32F103C8T6 最小系统原理图：

                    ┌─────────────────────┐
                    │    STM32F103C8T6    │
    8MHz 晶振 ──────│ OSC_IN    PA0 (GPIO)│──── LED + 限流电阻
    负载电容 ────────│ OSC_OUT   PA1 (GPIO)│──── 按键
                    │                     │
    3.3V 电源 ──────│ VDD       PA9 (TX) │──── UART TX
    去耦电容 ────────│ VSS       PA10(RX) │──── UART RX
                    │                     │
    复位电路 ────────│ NRST      PA13(SWDIO)│─── SWD 调试
                    │           PA14(SWCLK)│─── SWD 调试
                    │                     │
    BOOT0 ──────────│ BOOT0     PB0 (ADC) │──── 电池电压检测
                    └─────────────────────┘

电源部分：
  USB 5V → AMS1117-3.3 → 3.3V
  100nF 去耦电容 × 4 (VDD, VDDA)
  10μF 滤波电容 × 1
```

### 3.3 常用元件符号

| 符号 | 元件 | 库名称 |
|------|------|--------|
| STM32F103C8 | MCU | MCU_ST_STM32F1 |
| AMS1117-3.3 | 稳压器 | Regulator_Linear |
| 8MHz 晶振 | 晶振 | Crystal |
| 100nF | 电容 | Device:C |
| 10kΩ | 电阻 | Device:R |
| LED | 发光二极管 | Device:LED |

---

## 4. PCB 布局

### 4.1 布局原则

```mermaid
graph TD
    subgraph PCB 布局原则
        A[先放置核心器件<br>MCU/连接器]
        B[按功能分区<br>电源/数字/模拟]
        C[信号流向<br>输入→处理→输出]
        D[高频器件就近<br>去耦电容靠近电源]
    end
```

### 4.2 布局分区

```
PCB 布局分区示例 (两层板)：

┌─────────────────────────────────────────────┐
│                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────┐  │
│  │  电源区   │    │  数字区   │    │ 接口 │  │
│  │ AMS1117  │    │ STM32    │    │ USB  │  │
│  │ 滤波电容  │    │ 晶振     │    │ UART │  │
│  └──────────┘    │ 去耦电容  │    │ SWD  │  │
│                  └──────────┘    └──────┘  │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │           扩展区 (传感器/LED)         │   │
│  └──────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 5. PCB 布线

### 5.1 设计规则

| 参数 | 一般值 | 说明 |
|------|--------|------|
| 线宽 (信号) | 0.25mm (10mil) | 普通信号线 |
| 线宽 (电源) | 0.5-1.0mm | 电源线根据电流决定 |
| 线间距 | 0.2mm (8mil) | 最小间距 |
| 过孔直径 | 0.3-0.5mm | 过孔大小 |
| 过孔孔径 | 0.2-0.3mm | 过孔钻孔 |
| 铜箔厚度 | 35μm (1oz) | 标准铜厚 |

### 5.2 电流与线宽关系

```
线宽与电流经验公式 (1oz 铜，温升 10°C)：

I = 0.048 × W^0.44 × T^0.725

其中：
  I — 电流 (A)
  W — 线宽 (mil)
  T — 铜厚 (oz)

常见对应关系：
  0.25mm (10mil) → 约 0.3A
  0.5mm  (20mil) → 约 0.6A
  1.0mm  (40mil) → 约 1.2A
  2.0mm  (80mil) → 约 2.0A
```

### 5.3 布线技巧

| 技巧 | 说明 |
|------|------|
| 避免直角 | 使用 45° 或圆弧走线 |
| 地平面 | 底层尽量铺铜做地平面 |
| 短走线 | 关键信号线尽量短 |
| 差分线 | USB 等差分信号等长等间距 |
| 避免孤岛 | 铜皮不要有孤立区域 |

---

## 6. 设计规则检查 (DRC)

### 6.1 DRC 检查项

```mermaid
graph TD
    DRC[DRC 检查] --> CLEAR[间距检查<br>线间距 >= 最小值]
    DRC --> WIDTH[线宽检查<br>线宽 >= 最小值]
    DRC --> VIA[过孔检查<br>过孔尺寸合法]
    DRC --> CONN[连接检查<br>所有网络已连接]
    DRC --> EDGE[板边检查<br>元件不超出板边]
```

### 6.2 常见 DRC 错误

| 错误 | 原因 | 解决 |
|------|------|------|
| Clearance violation | 两根线太近 | 调整走线或加大间距 |
| Unconnected pad | 焊盘未连接 | 补充走线 |
| Silkscreen overlap | 丝印重叠 | 调整丝印位置 |
| Trace too thin | 线宽不足 | 加粗线宽 |

---

## 7. 生成 Gerber 文件

### 7.1 Gerber 文件内容

| 文件 | 层 | 说明 |
|------|-----|------|
| .gtl | Top Copper | 顶层铜箔 |
| .gbl | Bottom Copper | 底层铜箔 |
| .gts | Top Solder Mask | 顶层阻焊 |
| .gbs | Bottom Solder Mask | 底层阻焊 |
| .gto | Top Silkscreen | 顶层丝印 |
| .gbo | Bottom Silkscreen | 底层丝印 |
| .gko | Board Outline | 板框 |
| .drl | Drill | 钻孔文件 |

### 7.2 KiCad 导出步骤

```
File → Fabrication Outputs → Gerber

选择层：
  ☑ F.Cu (Front Copper)
  ☑ B.Cu (Back Copper)
  ☑ F.SilkS (Front Silkscreen)
  ☑ F.Mask (Front Solder Mask)
  ☑ Edge.Cuts (Board Outline)

输出目录：fabrication/
生成文件 → 检查 → 打包发送
```

---

## 8. 投板生产

### 8.1 国内 PCB 厂商

| 厂商 | 特点 | 价格 |
|------|------|------|
| 嘉立创 (JLCPCB) | 最便宜，5元/5片 | 5元起 |
| 华秋 PCB | 品质好，支持 HDI | 30元起 |
| 捷配 PCB | 速度快 | 20元起 |

### 8.2 下单流程

```mermaid
graph LR
    A[上传 Gerber] --> B[选择参数]
    B --> C[确认订单]
    C --> D[付款]
    D --> E[生产 2-3 天]
    E --> F[发货]
    F --> G[收到 PCB]
```

**参数选择**：
- 板材：FR-4
- 层数：2 层
- 板厚：1.6mm
- 铜厚：1oz
- 颜色：绿色 (最便宜)
- 数量：5 片

---

## 关键资源

- [KiCad 官网](https://www.kicad.org/) — 免费 PCB 设计工具
- [KiCad 文档](https://docs.kicad.org/) — 官方文档
- [LCSC (立创商城)](https://www.lcsc.com/) — 元器件采购
- [JLCPCB (嘉立创)](https://jlcpcb.com/) — PCB 打样
- [立创 EDA](https://lceda.cn/) — 国产 PCB 工具

## 延伸阅读

- [01-Bootloader 开发](./01-Bootloader开发.md) — 固件升级机制
- [03-低功耗设计](./03-低功耗设计.md) — 低功耗技术
- [05-综合项目-智能小车](./05-综合项目-智能小车.md) — 小车 PCB 设计

## 思考题

1. 为什么去耦电容要尽量靠近 MCU 的电源引脚？放远了会有什么问题？

2. 两层板和四层板各有什么优缺点？在什么情况下应该使用四层板？

3. USB 走线为什么需要控制阻抗 (90Ω 差分)？不控制会怎样？

<details>
<summary>参考答案</summary>

1. 去耦电容的作用是为芯片提供瞬态电流，消除电源噪声。放远了会增加走线电感，导致高频时电容阻抗增大，失去去耦效果。经验法则：100nF 电容距离电源引脚不超过 5mm。每个电源引脚旁放一个 100nF，VDDA 旁放一个 100nF + 1μF。

2. 两层板优点：便宜、制造简单。缺点：难以处理高速信号、EMI 问题大。四层板优点：有完整地平面、信号完整性好、EMI 低。缺点：价格贵 2-3 倍。当信号频率 >50MHz、有高速 ADC/DAC、或 EMI 要求严格时应使用四层板。简单 MCU 项目两层板足够。

3. USB 是高速差分信号 (480Mbps for USB2.0)，需要 90Ω 差分阻抗匹配。阻抗不匹配会导致信号反射，产生振铃和误码。PCB 走线的阻抗由线宽、线间距、铜厚、介质厚度决定，需要通过阻抗计算工具确定参数。

</details>
