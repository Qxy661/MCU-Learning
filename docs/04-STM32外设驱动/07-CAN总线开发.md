# CAN 总线开发

> 预计阅读：22 分钟 | 前置知识：STM32 GPIO、中断基础

---

## 1 CAN 协议基础

### 1.1 CAN 概述

CAN（Controller Area Network）是 Bosch 公司开发的多主串行通信协议，最初为汽车电子设计，现广泛用于工业控制和无人机系统。

### 1.2 CAN 总线拓扑

```mermaid
graph LR
    subgraph CAN 总线
        N1["节点1\n飞控"]
        N2["节点2\nESC电调"]
        N3["节点3\nGPS"]
        N4["节点4\n电池管理"]
        TERM1["120Ω终端"]
        TERM2["120Ω终端"]
    end

    N1 --- BUS["CAN_H + CAN_L\n差分双绞线"]
    N2 --- BUS
    N3 --- BUS
    N4 --- BUS
    TERM1 --- BUS
    TERM2 --- BUS
```

### 1.3 CAN 特性

| 特性 | 说明 |
|------|------|
| 物理层 | 差分信号 (CAN_H / CAN_L)，抗干扰强 |
| 速率 | 最高 1 Mbit/s (经典CAN)，5 Mbit/s (CAN FD) |
| 距离 | 40m@1Mbps, 1000m@50kbps |
| 拓扑 | 多主总线，任何节点可主动发送 |
| 仲裁 | 非破坏性仲裁，优先级高的帧优先传输 |
| 错误检测 | CRC、帧检查、应答、位填充、格式检查 |

### 1.4 CAN 帧格式

```
标准帧 (11-bit ID):
┌─────┬─────────────────┬───┬───┬─────────┬───┬───┬───┐
│ SOF │ 11-bit ID │ RTR │ IDE │ r0 │ DLC │ DATA(0~8) │ CRC │ ACK │ EOF │
│  1  │    11      │  1  │  0  │  1 │  4  │  0~64bit  │ 15  │  2  │  7  │
└─────┴─────────────────┴───┴───┴────┴─────┴───────────┴─────┴─────┴─────┘

扩展帧 (29-bit ID):
┌─────┬──────────┬───┬───┬──────────┬───┬───┬─────────┬───┬───┬───┐
│ SOF │ 11-bit ID│ SRR│ IDE│ 18-bit ID│ RTR│ r1│ DLC │ DATA│ CRC│ACK│EOF│
└─────┴──────────┴───┴───┴──────────┴───┴───┴─────────┴───┴───┴───┘
```

### 1.5 CAN 帧类型

| 类型 | RTR | 说明 |
|------|-----|------|
| 数据帧 | 0 | 传输数据 (0~8 字节) |
| 远程帧 | 1 | 请求对方发送数据 |
| 错误帧 | - | 检测到错误时自动发送 |
| 过载帧 | - | 请求延迟发送 |

## 2 STM32 bxCAN 外设

### 2.1 bxCAN 特性

| 特性 | STM32F103 | STM32F407 |
|------|-----------|-----------|
| CAN 接口 | 1 个 (CAN1) | 2 个 (CAN1 + CAN2) |
| 波特率 | 最高 1 Mbps | 最高 1 Mbps |
| 发送邮箱 | 3 个 | 3 个 (每个 CAN) |
| 接收 FIFO | 2 个 (各 3 级) | 2 个 (各 3 级) |
| 过滤器组 | 14 个 (与 CAN2 共享) | 28 个 (CAN1 用 14, CAN2 用 14) |

### 2.2 CAN 位时序

```
位时间 = 1 / 波特率

一个位时间 = SYNC_SEG + BS1 + BS2

SYNC_SEG: 固定 1 个时间量子 (tq)
BS1:      1~16 tq (采样点位置)
BS2:      1~8 tq

例: 500kbps, APB1=36MHz
    tq = (BRP+1) / APB1 = (3+1) / 36MHz = 111.1ns
    位时间 = 1/500kbps = 2000ns = 18 tq
    SYNC=1, BS1=15, BS2=2 → 1+15+2=18 tq

    CAN_BTR = (1<<24) | (14<<16) | (1<<20) | 3
              ↑BS2=2     ↑BS1=15    ↑SJW=2    ↑BRP=3
```

## 3 CAN HAL 配置

### 3.1 CAN 初始化

```c
CAN_HandleTypeDef hcan;

/**
 * @brief CAN1 初始化: 500kbps, 回环测试模式
 * PB8=CAN_RX, PB9=CAN_TX
 */
void CAN1_Init(void)
{
    hcan.Instance                  = CAN1;
    hcan.Init.Prescaler            = 4;
    hcan.Init.Mode                 = CAN_MODE_LOOPBACK;  // 先用回环测试
    hcan.Init.SyncJumpWidth        = CAN_SJW_2TQ;
    hcan.Init.TimeSeg1             = CAN_BS1_15TQ;
    hcan.Init.TimeSeg2             = CAN_BS2_2TQ;
    hcan.Init.TimeTriggeredMode    = DISABLE;
    hcan.Init.AutoBusOff           = ENABLE;
    hcan.Init.AutoWakeUp           = DISABLE;
    hcan.Init.AutoRetransmission   = ENABLE;
    hcan.Init.ReceiveFifoLocked    = DISABLE;
    hcan.Init.TransmitFifoPriority = DISABLE;
    HAL_CAN_Init(&hcan);

    /* 配置过滤器: 接收所有帧 */
    CAN_FilterTypeDef filter;
    filter.FilterBank           = 0;
    filter.FilterMode           = CAN_FILTERMODE_IDMASK;
    filter.FilterScale          = CAN_FILTERSCALE_32BIT;
    filter.FilterIdHigh         = 0;
    filter.FilterIdLow          = 0;
    filter.FilterMaskIdHigh     = 0;
    filter.FilterMaskIdLow      = 0;
    filter.FilterFIFOAssignment = CAN_FILTER_FIFO0;
    filter.FilterActivation     = ENABLE;
    HAL_CAN_ConfigFilter(&hcan, &filter);

    /* 启动 CAN */
    HAL_CAN_Start(&hcan);

    /* 使能接收中断 */
    HAL_CAN_ActivateNotification(&hcan, CAN_IT_RX_FIFO0_MSG_PENDING);
}
```

### 3.2 CAN 发送

```c
/**
 * @brief 发送 CAN 数据帧
 * @param id:   CAN ID
 * @param data: 数据指针
 * @param len:  数据长度 (0~8)
 */
HAL_StatusTypeDef CAN_Send(uint32_t id, uint8_t *data, uint8_t len)
{
    CAN_TxHeaderTypeDef header;
    uint32_t mailbox;

    header.StdId = id;
    header.ExtId = 0;
    header.RTR   = CAN_RTR_DATA;
    header.IDE   = CAN_ID_STD;
    header.DLC   = len;

    /* 等待空闲邮箱 */
    while (HAL_CAN_GetTxMailboxesFreeLevel(&hcan) == 0);

    return HAL_CAN_AddTxMessage(&hcan, &header, data, &mailbox);
}

/* 使用示例: 发送 IMU 数据 */
void SendIMUData(float roll, float pitch, float yaw)
{
    uint8_t data[8];
    int16_t r = (int16_t)(roll * 100);
    int16_t p = (int16_t)(pitch * 100);
    int16_t y = (int16_t)(yaw * 100);

    data[0] = r >> 8;   data[1] = r & 0xFF;
    data[2] = p >> 8;   data[3] = p & 0xFF;
    data[4] = y >> 8;   data[5] = y & 0xFF;
    data[6] = 0;        data[7] = 0;

    CAN_Send(0x100, data, 8);
}
```

### 3.3 CAN 接收 (中断)

```c
/**
 * @brief CAN 接收回调 (FIFO0 有新消息)
 */
volatile CAN_RxHeaderTypeDef rx_header;
volatile uint8_t rx_data[8];

void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan)
{
    if (HAL_CAN_GetRxMessage(hcan, CAN_RX_FIFO0, &rx_header, (uint8_t *)rx_data) == HAL_OK)
    {
        /* 根据 ID 分发处理 */
        switch (rx_header.StdId)
        {
        case 0x100:  // IMU 数据
            ProcessIMU(rx_data, rx_header.DLC);
            break;
        case 0x200:  // 电池状态
            ProcessBattery(rx_data, rx_header.DLC);
            break;
        case 0x300:  // GPS 坐标
            ProcessGPS(rx_data, rx_header.DLC);
            break;
        default:
            break;
        }
    }
}
```

## 4 CAN 过滤器详解

### 4.1 过滤器模式

| 模式 | 说明 | 应用 |
|------|------|------|
| 掩码模式 | ID & Mask == Filter & Mask | 接收 ID 范围 |
| 列表模式 | ID 必须精确匹配 | 接收特定 ID |

### 4.2 过滤器配置示例

```c
/**
 * @brief 配置过滤器: 仅接收 ID 0x100~0x107
 */
void CAN_Filter_IDRange(void)
{
    CAN_FilterTypeDef filter;

    /* 掩码模式: 低3位不关心 → 接收 0x100~0x107 */
    filter.FilterIdHigh     = (0x100 << 5);    // ID = 0x100
    filter.FilterIdLow      = 0;
    filter.FilterMaskIdHigh = (0x7F8 << 5);    // 掩码: 低3位忽略
    filter.FilterMaskIdLow  = 0;
    filter.FilterMode       = CAN_FILTERMODE_IDMASK;
    filter.FilterScale      = CAN_FILTERSCALE_32BIT;

    HAL_CAN_ConfigFilter(&hcan, &filter);
}

/**
 * @brief 配置过滤器: 仅接收 ID 0x100 和 0x200
 */
void CAN_Filter_ListMode(void)
{
    CAN_FilterTypeDef filter;

    filter.FilterMode  = CAN_FILTERMODE_IDLIST;
    filter.FilterScale = CAN_FILTERSCALE_16BIT;  // 16-bit 模式

    filter.FilterIdHigh = (0x200 << 5);  // 第2个 ID
    filter.FilterIdLow  = (0x100 << 5);  // 第1个 ID
    filter.FilterMaskIdHigh = 0;
    filter.FilterMaskIdLow  = 0;

    HAL_CAN_ConfigFilter(&hcan, &filter);
}
```

## 5 两块 STM32 CAN 通信

### 5.1 硬件连接

```
  板A (发送端)              板B (接收端)
  ┌─────────┐              ┌─────────┐
  │  STM32  │              │  STM32  │
  │  CAN1   │              │  CAN1   │
  │  TX─PB9 ├──────┬───────┤ PB9─TX  │
  │  RX─PB8 ├──────┼───────┤ PB8─RX  │
  └─────────┘      │       └─────────┘
                120Ω (可选)
                  │
                 GND

  注意: CAN_H 接 CAN_H, CAN_L 接 CAN_L
  近距离测试可不接终端电阻
```

### 5.2 完整通信代码

```c
/* === 发送端 (板A) === */
void Sender_Main(void)
{
    CAN1_Init();
    hcan.Init.Mode = CAN_MODE_NORMAL;
    HAL_CAN_Init(&hcan);

    uint8_t counter = 0;
    while (1)
    {
        uint8_t data[2] = {counter, counter * 2};
        CAN_Send(0x123, data, 2);
        printf("Sent: ID=0x123 data=[%d, %d]\r\n", data[0], data[1]);
        counter++;
        HAL_Delay(500);
    }
}

/* === 接收端 (板B) === */
void Receiver_Main(void)
{
    CAN1_Init();
    hcan.Init.Mode = CAN_MODE_NORMAL;
    HAL_CAN_Init(&hcan);

    /* 仅接收 ID 0x123 */
    CAN_FilterTypeDef filter = {0};
    filter.FilterIdHigh     = (0x123 << 5);
    filter.FilterMaskIdHigh = (0x7FF << 5);  // 精确匹配
    filter.FilterMode       = CAN_FILTERMODE_IDMASK;
    filter.FilterScale      = CAN_FILTERSCALE_32BIT;
    filter.FilterFIFOAssignment = CAN_FILTER_FIFO0;
    filter.FilterActivation = ENABLE;
    HAL_CAN_ConfigFilter(&hcan, &filter);

    printf("Waiting for CAN messages...\r\n");
    while (1)
    {
        /* 中断回调中处理接收 */
        __WFI();  // 等待中断
    }
}
```

## 6 无人机中的 CAN 应用

### 6.1 DroneCAN/UAVCAN

```mermaid
graph TD
    subgraph DroneCAN 无人机总线
        FC["飞控\n主节点"]
        ESC1["ESC 电调1\nCAN_ID=1"]
        ESC2["ESC 电调2\nCAN_ID=2"]
        ESC3["ESC 电调3\nCAN_ID=3"]
        ESC4["ESC 电调4\nCAN_ID=4"]
        GPS["GPS 模块\nCAN_ID=10"]
        MAG["磁力计\nCAN_ID=11"]
        BARO["气压计\nCAN_ID=12"]
        PM["电源管理\nCAN_ID=20"]
    end

    FC <-->|CAN 总线| ESC1
    FC <-->|CAN 总线| ESC2
    FC <-->|CAN 总线| ESC3
    FC <-->|CAN 总线| ESC4
    FC <-->|CAN 总线| GPS
    FC <-->|CAN 总线| MAG
    FC <-->|CAN 总线| BARO
    FC <-->|CAN 总线| PM
```

### 6.2 DroneCAN 简化帧格式

```c
/**
 * @brief DroneCAN 电调控制帧
 * 使用扩展帧 (29-bit ID)
 */
typedef struct {
    uint8_t  node_id;      // 节点 ID (1~127)
    uint16_t msg_type;     // 消息类型
    uint8_t  priority;     // 优先级 (0~31)
    uint8_t  transfer_id;  // 传输 ID
} DroneCAN_Header_t;

/**
 * @brief 发送电调 RPM 命令
 */
void DroneCAN_SendRPMCommand(uint8_t esc_id, int16_t rpm)
{
    CAN_TxHeaderTypeDef header;
    uint32_t mailbox;
    uint8_t data[8];

    /* 构造扩展 ID: priority(5) | msg_type(16) | node_id(8) */
    header.ExtId = (0x0C << 24)          // priority = 12
                 | (0x0002 << 8)         // msg_type = ESC_COMMAND
                 | esc_id;               // 目标节点
    header.IDE = CAN_ID_EXT;
    header.RTR = CAN_RTR_DATA;
    header.DLC = 4;

    data[0] = rpm & 0xFF;
    data[1] = (rpm >> 8) & 0xFF;
    data[2] = 0;  // 预留
    data[3] = 0;

    HAL_CAN_AddTxMessage(&hcan, &header, data, &mailbox);
}
```

## 7 寄存器级 CAN 配置

```c
/**
 * @brief 寄存器方式配置 CAN1: 500kbps
 */
void CAN1_Init_Register(void)
{
    /* 开启 CAN1 时钟 */
    RCC->APB1ENR |= RCC_APB1ENR_CAN1EN;

    /* 配置 GPIO: PB8=RX(上拉输入), PB9=TX(复用推挽) */
    // ... GPIO 配置略 ...

    /* 进入初始化模式 */
    CAN1->MCR = CAN_MCR_INRQ;
    while (!(CAN1->MSR & CAN_MSR_INAK));

    /* 位时序: APB1=36MHz, 500kbps */
    /* tq = (3+1)/36MHz = 111ns, 位时间 = 18tq */
    CAN1->BTR = (1 << 24)    // BS2 = 2 TQ
              | (14 << 16)    // BS1 = 15 TQ
              | (1 << 24)     // SJW = 2 TQ
              | 3;            // BRP = 3

    /* 退出初始化模式 */
    CAN1->MCR &= ~CAN_MCR_INRQ;
    while (CAN1->MSR & CAN_MSR_INAK);

    /* 过滤器0: 接收所有标准帧 */
    CAN1->FMR  |= CAN_FMR_FINIT;           // 过滤器初始化模式
    CAN1->FA1R &= ~CAN_FA1R_FACT0;         // 禁用过滤器0
    CAN1->FM1R &= ~CAN_FM1R_FBM0;          // 掩码模式
    CAN1->FS1R |= CAN_FS1R_FSC0;           // 32-bit
    CAN1->sFilterRegister[0].FR1 = 0;       // ID
    CAN1->sFilterRegister[0].FR2 = 0;       // Mask
    CAN1->FA1R |= CAN_FA1R_FACT0;           // 使能过滤器0
    CAN1->FMR  &= ~CAN_FMR_FINIT;          // 退出过滤器初始化

    /* 使能接收中断 */
    CAN1->IER |= CAN_IER_FMPIE0;
    NVIC_EnableIRQ(USB_HP_CAN1_TX_IRQn);
    NVIC_EnableIRQ(USB_LP_CAN1_RX0_IRQn);
}
```

---

## 关键资源

- [STM32 bxCAN 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [DroneCAN 协议官网](https://dronecan.github.io/)
- [CAN 协议规范 (Bosch)](https://www.bosch-semiconductors.com/media/ip_modules/pdf_2/can_2-0_spec.pdf)

## 延伸阅读

- [04-03 UART 串口通信](03-UART串口通信.md) — UART vs CAN 对比
- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — CAN DMA 传输
- [06-01 Modbus 协议详解](../06-通信协议与物联网/01-Modbus协议详解.md) — 工业总线对比

## 思考题

1. CAN 总线的非破坏性仲裁机制是如何工作的？为什么优先级高的帧不会被破坏？
2. 为什么 CAN 总线两端需要 120Ω 终端电阻？不接会有什么问题？
3. 在无人机系统中，CAN 总线相比 I2C/SPI 有什么优势？为什么 DroneCAN 选择 CAN 而不是其他总线？

<details>
<summary>参考答案</summary>

1. CAN 使用线与（Wired-AND）机制：显性位（0）会覆盖隐性位（1）。发送节点同时监听总线，当发送隐性位但检测到显性位时，说明有更高优先级的帧在发送，自动退出仲裁。由于退出仲裁的节点只是停止发送，不会破坏已经在总线上传输的数据，所以称为"非破坏性"仲裁。

2. 终端电阻用于匹配传输线特性阻抗（120Ω），消除信号反射。CAN_H 和 CAN_L 之间的差分阻抗约为 120Ω，终端电阻吸收信号能量，防止反射造成误码。不接终端电阻时，短距离可能正常工作，但长距离或高速率时信号反射严重，导致通信不稳定甚至完全失败。

3. CAN 总线的优势：（1）差分信号抗干扰强，适合电机噪声环境；（2）多主架构，任何节点可主动发送，无需主从轮询；（3）错误检测和自动重传机制可靠；（4）总线拓扑布线简单，扩展方便。DroneCAN 选择 CAN 是因为无人机环境电磁干扰大、节点多、需要高可靠性，CAN 的特性完美匹配这些需求。

</details>
