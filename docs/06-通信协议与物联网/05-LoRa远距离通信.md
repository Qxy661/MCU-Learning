# LoRa 远距离通信

> 预计阅读：22 分钟 | 前置知识：SPI 通信、无线通信基础

---

## 1 LoRa 技术概述

### 1.1 什么是 LoRa

LoRa（Long Range）是 Semtech 公司开发的低功耗广域网（LPWAN）通信技术，使用 chirp spread spectrum（CSS）调制，在低功耗下实现远距离传输。

| 特性 | 说明 |
|------|------|
| 频段 | 433MHz / 470MHz / 868MHz / 915MHz (免许可) |
| 距离 | 城市 2~5km, 郊区 10~15km, 视距 20km+ |
| 速率 | 0.3~50 kbps |
| 功耗 | 发送 ~120mA, 接收 ~10mA, 待机 ~1uA |
| 包大小 | 最大 256 字节 |

### 1.2 LoRa 调频扩频 (CSS)

```
传统窄带传输:
  频率 ──► ─────────── 单一频率, 易受干扰
  时间 ──►

LoRa CSS 扫频:
  频率 ──►    ╱╲      上扫频 (Chirp Up)
              ╱  ╲
             ╱    ╲
            ╱      ╲
  时间 ──►

  优势:
    - 扩频增益: 信号淹没在噪声中仍可解调
    - 抗干扰:   多径衰落、窄带干扰
    - 远距离:   灵敏度可达 -148dBm
```

### 1.3 LoRa 参数配置

| 参数 | 说明 | 值范围 | 影响 |
|------|------|--------|------|
| 带宽 (BW) | 信号带宽 | 125/250/500 kHz | 带宽越大速率越高 |
| 扩频因子 (SF) | 每个符号的码片数 | SF7~SF12 | SF 越大距离越远、速率越低 |
| 编码率 (CR) | 前向纠错 | 4/5~4/8 | CR 越高纠错能力越强 |

```
扩频因子与传输参数 (BW=125kHz):

SF    码片速率      有效速率      灵敏度    距离
SF7   125 kcps     5.47 kbps    -123 dBm   近
SF8   125 kcps     3.13 kbps    -126 dBm
SF9   125 kcps     1.76 kbps    -129 dBm
SF10  125 kcps     0.98 kbps    -132 dBm
SF11  125 kcps     0.54 kbps    -134.5 dBm
SF12  125 kcps     0.29 kbps    -137 dBm   远
```

## 2 LoRa 模块: SX1276/SX1278

### 2.1 模块对比

| 模块 | 频段 | 接口 | 典型模块 |
|------|------|------|---------|
| SX1276 | 137~1020 MHz | SPI | Ra-01 (433MHz) |
| SX1278 | 137~525 MHz | SPI | Ra-02 (433MHz) |
| SX1262 | 150~960 MHz | SPI | Ra-01SC |

### 2.2 硬件连接

```
  STM32F103           SX1278 (Ra-02)
  ┌─────────┐         ┌─────────┐
  │ PA5 SCK ├─────────┤ SCK     │
  │ PA6 MISO├─────────┤ MISO    │
  │ PA7 MOSI├─────────┤ MOSI    │
  │ PA4 NSS ├─────────┤ NSS     │
  │ PA3 RST ├─────────┤ RST     │
  │ PA2 DIO0├─────────┤ DIO0    │ (发送/接收完成中断)
  │ PA1 DIO1├─────────┤ DIO1    │
  │ 3.3V    ├─────────┤ VCC     │
  │  GND    ├─────────┤ GND     │
  └─────────┘         └─────────┘

  天线: SMA 接口, 433MHz 弹簧天线或外置天线
```

## 3 SX1278 驱动实现

### 3.1 SPI 寄存器读写

```c
/**
 * @brief SX1278 寄存器地址定义
 */
#define REG_FIFO          0x00
#define REG_OP_MODE       0x01
#define REG_FRF_MSB       0x06
#define REG_FRF_MID       0x07
#define REG_FRF_LSB       0x08
#define REG_PA_CONFIG     0x09
#define REG_LNA           0x0C
#define REG_FIFO_ADDR_PTR 0x0D
#define REG_FIFO_TX_ADDR  0x0E
#define REG_FIFO_RX_ADDR  0x0F
#define REG_IRQ_FLAGS     0x12
#define REG_RX_NB_BYTES   0x13
#define REG_MODEM_CONFIG1 0x1D
#define REG_MODEM_CONFIG2 0x1E
#define REG_SYMB_TIMEOUT  0x1F
#define REG_PREAMBLE_MSB  0x20
#define REG_PREAMBLE_LSB  0x21
#define REG_PAYLOAD_LENGTH 0x22
#define REG_MAX_PAYLOAD   0x23
#define REG_DIO_MAPPING1  0x40

/**
 * @brief SX1278 SPI 读寄存器
 */
uint8_t SX1278_ReadReg(uint8_t addr)
{
    uint8_t tx[2] = { addr & 0x7F, 0x00 };
    uint8_t rx[2];
    SX1278_CS_LOW();
    SPI_Transfer(tx, rx, 2);
    SX1278_CS_HIGH();
    return rx[1];
}

/**
 * @brief SX1278 SPI 写寄存器
 */
void SX1278_WriteReg(uint8_t addr, uint8_t val)
{
    uint8_t tx[2] = { addr | 0x80, val };
    SX1278_CS_LOW();
    SPI_Transmit(tx, 2);
    SX1278_CS_HIGH();
}
```

### 3.2 LoRa 初始化

```c
/**
 * @brief SX1278 LoRa 模式初始化
 */
void SX1278_LoRa_Init(void)
{
    /* 硬件复位 */
    SX1278_RST_LOW();
    HAL_Delay(10);
    SX1278_RST_HIGH();
    HAL_Delay(10);

    /* 进入睡眠模式, 设置 LoRa 模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x80);  // LoRa + Sleep
    HAL_Delay(10);

    /* 进入待机模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x81);  // LoRa + Standby
    HAL_Delay(10);

    /* 设置频率: 433 MHz */
    /* FRF = (433000000 / 32000000) * 2^19 = 0x6C8000 */
    SX1278_WriteReg(REG_FRF_MSB, 0x6C);
    SX1278_WriteReg(REG_FRF_MID, 0x80);
    SX1278_WriteReg(REG_FRF_LSB, 0x00);

    /* PA 配置: PA_BOOST, 最大功率 */
    SX1278_WriteReg(REG_PA_CONFIG, 0x8F);  // PA_BOOST, +17dBm

    /* LNA 增益 */
    SX1278_WriteReg(REG_LNA, 0x23);  // 最大增益

    /* 调制参数: BW=125kHz, CR=4/5, 显式头 */
    SX1278_WriteReg(REG_MODEM_CONFIG1, 0x72);  // BW125, CR4/5, 显式头

    /* SF=7, CRC 使能 */
    SX1278_WriteReg(REG_MODEM_CONFIG2, 0x74);  // SF7, CRC on

    /* 同步字 (LoRaWAN = 0x3444, 自定义 = 0x1234) */
    SX1278_WriteReg(0x39, 0x12);
    SX1278_WriteReg(0x3A, 0x34);

    /* DIO0 映射: RxDone/TxDone */
    SX1278_WriteReg(REG_DIO_MAPPING1, 0x40);  // DIO0 = TxDone

    printf("SX1278 LoRa initialized: 433MHz, BW125, SF7\r\n");
}
```

### 3.3 LoRa 发送

```c
/**
 * @brief LoRa 发送数据包
 * @param data: 数据指针
 * @param len:  数据长度
 */
void SX1278_Send(const uint8_t *data, uint8_t len)
{
    /* 进入待机模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x81);  // LoRa + Standby

    /* 设置 FIFO 地址指针 */
    SX1278_WriteReg(REG_FIFO_ADDR_PTR, 0x00);
    SX1278_WriteReg(REG_FIFO_TX_ADDR, 0x00);

    /* 写入数据到 FIFO */
    SX1278_CS_LOW();
    uint8_t cmd = REG_FIFO | 0x80;
    SPI_Transmit(&cmd, 1);
    SPI_Transmit(data, len);
    SX1278_CS_HIGH();

    /* 设置载荷长度 */
    SX1278_WriteReg(REG_PAYLOAD_LENGTH, len);

    /* DIO0 映射到 TxDone */
    SX1278_WriteReg(REG_DIO_MAPPING1, 0x40);

    /* 清除中断标志 */
    SX1278_WriteReg(REG_IRQ_FLAGS, 0xFF);

    /* 进入发送模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x83);  // LoRa + TX

    /* 等待 TxDone 中断 */
    while (!(SX1278_ReadReg(REG_IRQ_FLAGS) & 0x08))
    {
        HAL_Delay(1);
    }

    /* 清除中断标志 */
    SX1278_WriteReg(REG_IRQ_FLAGS, 0x08);

    /* 回到待机模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x81);
}
```

### 3.4 LoRa 接收

```c
/**
 * @brief LoRa 进入接收模式
 */
void SX1278_StartReceive(void)
{
    /* DIO0 映射到 RxDone */
    SX1278_WriteReg(REG_DIO_MAPPING1, 0x00);

    /* 清除中断标志 */
    SX1278_WriteReg(REG_IRQ_FLAGS, 0xFF);

    /* 连续接收模式 */
    SX1278_WriteReg(REG_OP_MODE, 0x85);  // LoRa + RXCONTINUOUS
}

/**
 * @brief 读取接收到的数据
 * @param buf: 接收缓冲区
 * @return 接收字节数 (0 表示无数据)
 */
uint8_t SX1278_ReadReceived(uint8_t *buf)
{
    /* 检查 RxDone 标志 */
    uint8_t flags = SX1278_ReadReg(REG_IRQ_FLAGS);
    if (!(flags & 0x40)) return 0;

    /* 检查 CRC 错误 */
    if (flags & 0x20) {
        SX1278_WriteReg(REG_IRQ_FLAGS, 0xFF);  // 清除标志
        return 0;
    }

    /* 读取接收字节数 */
    uint8_t len = SX1278_ReadReg(REG_RX_NB_BYTES);

    /* 读取 FIFO 地址 */
    uint8_t fifo_addr = SX1278_ReadReg(REG_FIFO_RX_CURRENT);
    SX1278_WriteReg(REG_FIFO_ADDR_PTR, fifo_addr);

    /* 读取数据 */
    SX1278_CS_LOW();
    uint8_t cmd = REG_FIFO & 0x7F;
    SPI_Transmit(&cmd, 1);
    SPI_Receive(buf, len);
    SX1278_CS_HIGH();

    /* 清除中断标志 */
    SX1278_WriteReg(REG_IRQ_FLAGS, 0xFF);

    return len;
}
```

## 4 点对点通信示例

### 4.1 发送端

```c
/**
 * @brief LoRa 发送端主程序
 */
void LoRa_Sender(void)
{
    SX1278_LoRa_Init();

    uint32_t counter = 0;
    while (1)
    {
        /* 构造数据包 */
        uint8_t payload[32];
        int len = sprintf((char *)payload,
                          "Hello #%lu T=%.1f",
                          counter, ReadTemperature());

        /* 发送 */
        printf("Sending: %s\r\n", payload);
        SX1278_Send(payload, len);

        counter++;
        HAL_Delay(5000);  // 5 秒发一次
    }
}
```

### 4.2 接收端

```c
/**
 * @brief LoRa 接收端主程序
 */
void LoRa_Receiver(void)
{
    SX1278_LoRa_Init();
    SX1278_StartReceive();

    printf("LoRa receiver started, waiting...\r\n");

    while (1)
    {
        uint8_t buf[64];
        uint8_t len = SX1278_ReadReceived(buf);

        if (len > 0)
        {
            buf[len] = '\0';
            printf("Received (%d bytes): %s\r\n", len, buf);

            /* 获取 RSSI 和 SNR */
            int16_t rssi = SX1278_ReadReg(0x1A) - 157;  // 近似值
            int8_t  snr  = (int8_t)SX1278_ReadReg(0x19) / 4;
            printf("RSSI: %d dBm, SNR: %d dB\r\n", rssi, snr);
        }

        HAL_Delay(100);
    }
}
```

## 5 LoRaWAN 协议概述

### 5.1 LoRaWAN 架构

```mermaid
graph TD
    subgraph LoRaWAN 网络架构
        NODE["终端节点\n传感器/执行器"]
        GW["网关\nLoRa 集中器"]
        NS["网络服务器\nLoRaWAN NS"]
        AS["应用服务器"]
    end

    NODE -->|"LoRa 射频"| GW
    GW -->|"IP/4G"| NS
    NS -->|"MQTT/HTTP"| AS
    AS -->|"下行命令"| NS
    NS --> GW
    GW --> NODE
```

### 5.2 LoRaWAN 设备类别

| 类别 | 下行窗口 | 功耗 | 应用 |
|------|---------|------|------|
| Class A | 发送后开两个接收窗 | 最低 | 传感器上报 |
| Class B | 定时接收信标 | 中等 | 定时下行控制 |
| Class C | 持续监听 | 最高 | 执行器、网关 |

## 6 无线技术对比

| 特性 | LoRa | WiFi | BLE | Zigbee |
|------|------|------|-----|--------|
| 距离 | 2~15km | 50~100m | ~100m | 10~100m |
| 速率 | 0.3~50kbps | Mbps级 | 1Mbps | 250kbps |
| 功耗 | 极低 | 高 | 低 | 低 |
| 频段 | Sub-GHz | 2.4/5GHz | 2.4GHz | 2.4GHz |
| 网络 | 星型/网状 | 基础设施 | 点对点 | 网状 |
| 适用 | 远距离传感器 | 大数据流 | 近距离穿戴 | 家庭自动化 |

## 7 无人机 LoRa 应用

```mermaid
graph TD
    subgraph 无人机远距离遥测
        DRONE["无人机\nSX1278 发送端"]
        GCS["地面站\nSX1278 接收端"]
        REPEATER["中继节点\n(可选)\n扩大覆盖"]
    end

    DRONE -->|"LoRa 433MHz\n遥测数据"| GCS
    DRONE -->|"LoRa"| REPEATER
    REPEATER -->|"中继"| GCS
    GCS -->|"LoRa\n航点命令"| DRONE
```

### 7.1 无人机 LoRa 遥测

```c
/**
 * @brief 无人机 LoRa 遥测数据包
 * 紧凑格式, 适合 LoRa 低速率
 */
typedef struct __attribute__((packed)) {
    uint8_t  header;        // 0xAA
    float    latitude;      // 纬度
    float    longitude;     // 经度
    int16_t  altitude;      // 高度 (m)
    int16_t  roll;          // 横滚角 (0.01度)
    int16_t  pitch;         // 俯仰角
    int16_t  yaw;           // 偏航角
    uint16_t battery_mv;    // 电池电压 (mV)
    uint8_t  satellites;    // GPS 卫星数
    uint8_t  mode;          // 飞行模式
    uint8_t  rssi;          // 信号强度
    uint8_t  checksum;      // 校验和
} LoRa_TelemPacket_t;       // 共 26 字节

/**
 * @brief 发送遥测数据
 */
void LoRa_SendTelemetry(void)
{
    LoRa_TelemPacket_t pkt;
    pkt.header     = 0xAA;
    pkt.latitude   = gps_data.latitude;
    pkt.longitude  = gps_data.longitude;
    pkt.altitude   = (int16_t)gps_data.altitude;
    pkt.roll       = (int16_t)(attitude.roll * 100);
    pkt.pitch      = (int16_t)(attitude.pitch * 100);
    pkt.yaw        = (int16_t)(attitude.yaw * 100);
    pkt.battery_mv = (uint16_t)(battery_voltage * 1000);
    pkt.satellites = gps_data.satellites;
    pkt.mode       = flight_mode;

    /* 计算校验和 */
    uint8_t sum = 0;
    for (int i = 0; i < sizeof(pkt) - 1; i++)
        sum += ((uint8_t *)&pkt)[i];
    pkt.checksum = sum;

    SX1278_Send((uint8_t *)&pkt, sizeof(pkt));
}
```

---

## 关键资源

- [SX1276/78 数据手册](https://www.semtech.com/products/wire-rf/lora-transceivers/sx1276)
- [LoRa 调制解调计算器](https://www.semtech.com/lora/calculator)
- [LoRaWAN 规范](https://lora-alliance.org/resource_hub/rp002-1-0-3-lorawan-regional-parameters/)
- [RadioLib 库 (Arduino)](https://github.com/jgromes/RadioLib)

## 延伸阅读

- [06-03 WiFi 联网开发](03-WiFi联网开发.md) — 短距离替代方案
- [06-02 MQTT 协议与云平台](02-MQTT协议与云平台.md) — LoRa + MQTT 架构
- [04-07 CAN 总线开发](../04-STM32外设驱动/07-CAN总线开发.md) — 有线总线对比

## 思考题

1. LoRa 的扩频因子 (SF) 如何影响传输距离和数据速率？在无人机遥测中应该如何选择 SF？
2. LoRa 点对点通信和 LoRaWAN 网络有什么区别？各自适用于什么场景？
3. 如果要设计一个覆盖 10km 的无人机遥测链路，需要考虑哪些因素？给出硬件和参数选择建议。

<details>
<summary>参考答案</summary>

1. SF 越大，每个符号持续时间越长，处理增益越高，接收灵敏度越好，传输距离越远。但数据速率 = BW × 2^SF / 2^SF，SF 越大速率越低。无人机遥测建议 SF=7~9：SF7 速率高（5.47kbps）适合近距离高频遥测；SF9 距离远但速率低（1.76kbps），适合远距离低频状态上报。

2. 点对点 LoRa：简单直接，无需网关和服务器，两个模块直接通信，适合小规模私有网络。LoRaWAN：有网关、网络服务器、应用服务器的完整架构，支持多设备、安全认证、设备管理，适合大规模物联网部署。无人机遥测通常用点对点 LoRa（简单可靠），农业/智慧城市用 LoRaWAN。

3. 10km 链路设计：（1）SF=10~12（SF12 灵敏度 -137dBm）；（2）天线：高增益定向天线（地面站 8dBi）；（3）功率：最大 20dBm（PA_BOOST）；（4）频率：433MHz（比 868MHz 传播损耗小）；（5）链路预算：发射 20dBm + 天线增益 8dBi - 路径损耗约 120dB = -92dBm，远高于灵敏度。还需考虑：天线高度、遮挡物、多径效应。

</details>
