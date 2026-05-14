# Modbus 协议详解

> 预计阅读：22 分钟 | 前置知识：UART 串口通信、CRC 校验基础

---

## 1 Modbus 概述

### 1.1 什么是 Modbus

Modbus 是 Modicon（现 Schneider Electric）于 1979 年开发的工业通信协议，是全球最常用的工业串行通信协议之一。

| 特性 | 说明 |
|------|------|
| 架构 | 主从 (Master/Slave) |
| 物理层 | RS-232, RS-485, TCP/IP |
| 传输模式 | RTU (二进制), ASCII (文本), TCP |
| 最大从机数 | 247 (RS-485) |
| 数据模型 | 线圈、离散输入、输入寄存器、保持寄存器 |

### 1.2 Modbus 数据模型

| 数据类型 | 地址范围 | 读/写 | 说明 |
|---------|---------|-------|------|
| 线圈 (Coil) | 00001~09999 | 读/写 | 1-bit, 开关量输出 |
| 离散输入 (Discrete Input) | 10001~19999 | 只读 | 1-bit, 开关量输入 |
| 输入寄存器 (Input Register) | 30001~39999 | 只读 | 16-bit, 模拟量输入 |
| 保持寄存器 (Holding Register) | 40001~49999 | 读/写 | 16-bit, 参数/数据 |

### 1.3 三种传输模式

| 模式 | 帧格式 | 校验 | 特点 |
|------|--------|------|------|
| RTU | 二进制 | CRC-16 | 效率最高，最常用 |
| ASCII | 十六进制文本 | LRC | 可读性好，调试方便 |
| TCP | 二进制 (TCP/IP) | 无 (TCP保证) | 以太网传输 |

## 2 Modbus RTU 协议

### 2.1 RTU 帧格式

```mermaid
graph LR
    subgraph Modbus RTU 帧
        A["从机地址\n1字节"] --> B["功能码\n1字节"]
        B --> C["数据\nN字节"]
        C --> D["CRC校验\n2字节"]
    end
```

```
帧结构:
┌──────┬──────┬──────────┬──────────┐
│ Addr │ Func │  Data    │   CRC    │
│ 1B   │ 1B   │  0~252B  │   2B     │
└──────┴──────┴──────────┴──────────┘

帧间隔: ≥ 3.5 个字符时间 (标识帧开始/结束)
例: 9600bps → 3.5 × 11bit / 9600 ≈ 4ms
```

### 2.2 常用功能码

| 功能码 | 名称 | 数据类型 | 说明 |
|--------|------|---------|------|
| 0x01 | 读线圈 | Coil | 读取 1~2000 个线圈 |
| 0x02 | 读离散输入 | Discrete Input | 读取 1~2000 个离散输入 |
| 0x03 | 读保持寄存器 | Holding Register | 读取 1~125 个寄存器 |
| 0x04 | 读输入寄存器 | Input Register | 读取 1~125 个寄存器 |
| 0x05 | 写单个线圈 | Coil | 写入 1 个线圈 |
| 0x06 | 写单个寄存器 | Holding Register | 写入 1 个寄存器 |
| 0x0F | 写多个线圈 | Coil | 写入多个线圈 |
| 0x10 | 写多个寄存器 | Holding Register | 写入多个寄存器 |

### 2.3 通信示例

```
主机读取从机1的保持寄存器 0x0000 起始 2 个:

主机请求:
  01 03 00 00 00 02 C5 CB
  │  │  │     │     │
  │  │  │     │     └─ CRC-16
  │  │  │     └─ 读取数量: 2
  │  │  └─ 起始地址: 0x0000
  │  └─ 功能码: 03 (读保持寄存器)
  └─ 从机地址: 1

从机响应:
  01 03 04 00 64 00 C8 FA 30
  │  │  │  │           │
  │  │  │  │           └─ CRC-16
  │  │  │  └─ 数据: 0x0064=100, 0x00C8=200
  │  │  └─ 字节数: 4
  │  └─ 功能码: 03
  └─ 从机地址: 1
```

## 3 CRC-16 计算

### 3.1 CRC-16/MODBUS 算法

```c
/**
 * @brief CRC-16/MODBUS 查表法
 * 多项式: 0xA001 (反转的 0x8005)
 */
static const uint16_t crc16_table[256] = {
    0x0000, 0xC0C1, 0xC181, 0x0140, 0xC301, 0x03C0, 0x0280, 0xC241,
    0xC601, 0x06C0, 0x0780, 0xC741, 0x0500, 0xC5C1, 0xC481, 0x0440,
    0xCC01, 0x0CC0, 0x0D80, 0xCD41, 0x0F00, 0xCFC1, 0xCE81, 0x0E40,
    0x0A00, 0xCAC1, 0xCB81, 0x0B40, 0xC901, 0x09C0, 0x0880, 0xC841,
    // ... (完整 256 项)
};

/**
 * @brief 计算 Modbus CRC-16
 * @param data: 数据指针
 * @param len:  数据长度
 * @return CRC-16 值
 */
uint16_t Modbus_CRC16(const uint8_t *data, uint16_t len)
{
    uint16_t crc = 0xFFFF;  // 初始值

    for (uint16_t i = 0; i < len; i++)
    {
        uint8_t index = (crc ^ data[i]) & 0xFF;
        crc = (crc >> 8) ^ crc16_table[index];
    }

    return crc;  // 低字节在前, 高字节在后
}

/**
 * @brief 逐字节计算 CRC (不查表, 适合小系统)
 */
uint16_t Modbus_CRC16_Calc(const uint8_t *data, uint16_t len)
{
    uint16_t crc = 0xFFFF;

    for (uint16_t i = 0; i < len; i++)
    {
        crc ^= data[i];
        for (uint8_t j = 0; j < 8; j++)
        {
            if (crc & 0x0001)
                crc = (crc >> 1) ^ 0xA001;
            else
                crc >>= 1;
        }
    }

    return crc;
}
```

## 4 Modbus RTU 从机实现

### 4.1 从机数据模型

```c
/**
 * @brief Modbus 从机寄存器映射
 */
#define COIL_NUM        16
#define DISCRETE_NUM    16
#define INPUT_REG_NUM   8
#define HOLDING_REG_NUM 16

typedef struct {
    uint8_t  coils[COIL_NUM];              // 线圈 (0/1)
    uint8_t  discrete_inputs[DISCRETE_NUM]; // 离散输入 (只读)
    uint16_t input_regs[INPUT_REG_NUM];    // 输入寄存器 (只读)
    uint16_t holding_regs[HOLDING_REG_NUM]; // 保持寄存器 (读/写)
} ModbusData_t;

ModbusData_t mb_data;

/**
 * @brief 初始化 Modbus 数据
 */
void Modbus_DataInit(void)
{
    memset(&mb_data, 0, sizeof(mb_data));

    /* 默认参数 */
    mb_data.holding_regs[0] = 1;      // 设备地址
    mb_data.holding_regs[1] = 9600;   // 波特率 / 100
    mb_data.holding_regs[2] = 100;    // 温度报警值 × 10
    mb_data.holding_regs[3] = 800;    // 湿度报警值 × 10
}
```

### 4.2 帧解析与处理

```c
/**
 * @brief Modbus 从机帧处理
 * @param rx_buf: 接收缓冲区
 * @param rx_len: 接收长度
 * @param tx_buf: 发送缓冲区
 * @return 发送长度 (0 表示不响应)
 */
uint16_t Modbus_ProcessFrame(const uint8_t *rx_buf, uint16_t rx_len,
                              uint8_t *tx_buf)
{
    /* 最小帧长度检查 */
    if (rx_len < 4) return 0;

    /* 从机地址检查 */
    uint8_t slave_addr = rx_buf[0];
    uint8_t my_addr = mb_data.holding_regs[0] & 0xFF;
    if (slave_addr != my_addr && slave_addr != 0)  // 0 = 广播
        return 0;

    /* CRC 校验 */
    uint16_t crc = Modbus_CRC16(rx_buf, rx_len - 2);
    uint16_t rx_crc = (rx_buf[rx_len - 1] << 8) | rx_buf[rx_len - 2];
    if (crc != rx_crc) return 0;

    /* 解析功能码 */
    uint8_t func = rx_buf[1];
    uint16_t tx_len = 0;

    switch (func)
    {
    case 0x03:  // 读保持寄存器
        tx_len = Modbus_ReadHoldingRegs(rx_buf, tx_buf);
        break;
    case 0x06:  // 写单个寄存器
        tx_len = Modbus_WriteSingleReg(rx_buf, tx_buf);
        break;
    case 0x10:  // 写多个寄存器
        tx_len = Modbus_WriteMultipleRegs(rx_buf, tx_buf);
        break;
    default:
        /* 异常响应: 不支持的功能码 */
        tx_len = Modbus_ExceptionResponse(slave_addr, func, 0x01, tx_buf);
        break;
    }

    return tx_len;
}
```

### 4.3 读保持寄存器 (0x03)

```c
/**
 * @brief 处理 0x03 功能码: 读保持寄存器
 */
uint16_t Modbus_ReadHoldingRegs(const uint8_t *rx, uint8_t *tx)
{
    uint16_t start_addr = (rx[2] << 8) | rx[3];
    uint16_t reg_count  = (rx[4] << 8) | rx[5];

    /* 范围检查 */
    if (start_addr + reg_count > HOLDING_REG_NUM || reg_count == 0 ||
        reg_count > 125)
    {
        return Modbus_ExceptionResponse(rx[0], 0x03, 0x02, tx);
    }

    /* 构造响应 */
    tx[0] = rx[0];              // 从机地址
    tx[1] = 0x03;               // 功能码
    tx[2] = reg_count * 2;      // 字节数

    for (uint16_t i = 0; i < reg_count; i++)
    {
        tx[3 + i * 2]     = mb_data.holding_regs[start_addr + i] >> 8;
        tx[3 + i * 2 + 1] = mb_data.holding_regs[start_addr + i] & 0xFF;
    }

    /* 添加 CRC */
    uint16_t frame_len = 3 + reg_count * 2;
    uint16_t crc = Modbus_CRC16(tx, frame_len);
    tx[frame_len]     = crc & 0xFF;
    tx[frame_len + 1] = crc >> 8;

    return frame_len + 2;
}
```

### 4.4 写单个寄存器 (0x06)

```c
/**
 * @brief 处理 0x06 功能码: 写单个保持寄存器
 */
uint16_t Modbus_WriteSingleReg(const uint8_t *rx, uint8_t *tx)
{
    uint16_t reg_addr = (rx[2] << 8) | rx[3];
    uint16_t reg_val  = (rx[4] << 8) | rx[5];

    /* 范围检查 */
    if (reg_addr >= HOLDING_REG_NUM)
    {
        return Modbus_ExceptionResponse(rx[0], 0x06, 0x02, tx);
    }

    /* 写入寄存器 */
    mb_data.holding_regs[reg_addr] = reg_val;

    /* 原样返回请求帧 (确认) */
    memcpy(tx, rx, 8);
    return 8;
}
```

### 4.5 异常响应

```c
/**
 * @brief Modbus 异常响应
 * @param addr: 从机地址
 * @param func: 功能码 (最高位置1)
 * @param code: 异常码
 * @param tx:   发送缓冲区
 * @return 帧长度
 */
uint16_t Modbus_ExceptionResponse(uint8_t addr, uint8_t func,
                                   uint8_t code, uint8_t *tx)
{
    tx[0] = addr;
    tx[1] = func | 0x80;  // 功能码最高位置1
    tx[2] = code;

    uint16_t crc = Modbus_CRC16(tx, 3);
    tx[3] = crc & 0xFF;
    tx[4] = crc >> 8;

    return 5;
}

/* 异常码定义 */
#define MB_EXCEPTION_ILLEGAL_FUNC     0x01  // 非法功能码
#define MB_EXCEPTION_ILLEGAL_ADDR     0x02  // 非法数据地址
#define MB_EXCEPTION_ILLEGAL_VALUE    0x03  // 非法数据值
#define MB_EXCEPTION_SLAVE_FAILURE    0x04  // 从机设备故障
```

## 5 完整从机主循环

```c
#define MB_RX_BUF_SIZE 256
uint8_t  mb_rx_buf[MB_RX_BUF_SIZE];
uint16_t mb_rx_len = 0;
uint8_t  mb_rx_flag = 0;

/**
 * @brief Modbus 从机主循环
 */
void Modbus_Slave_Task(void)
{
    /* 初始化 UART: 9600-8-N-1 (RS-485) */
    UART_Init(9600);
    Modbus_DataInit();

    printf("Modbus Slave started, Addr=%d\r\n", mb_data.holding_regs[0]);

    while (1)
    {
        /* 等待接收帧 (IDLE 中断触发) */
        if (mb_rx_flag)
        {
            mb_rx_flag = 0;

            /* 处理帧 */
            uint8_t tx_buf[256];
            uint16_t tx_len = Modbus_ProcessFrame(mb_buf, mb_rx_len, tx_buf);

            if (tx_len > 0)
            {
                /* 发送响应 */
                RS485_DE_HIGH();  // 使能发送
                HAL_UART_Transmit(&huart1, tx_buf, tx_len, 100);
                RS485_DE_LOW();   // 切换为接收
            }
        }
    }
}
```

## 6 工业应用：传感器数据采集

```mermaid
graph TD
    subgraph Modbus RS-485 网络
        MASTER["Modbus 主机\nSTM32 / PLC"]
        SLAVE1["从机1: 温湿度\nAddr=1\n0x03: 温度/湿度"]
        SLAVE2["从机2: 光照\nAddr=2\n0x03: 光照强度"]
        SLAVE3["从机3: 电机\nAddr=3\n0x06: 启停/转速"]
    end

    MASTER <-->|"RS-485\n9600bps"| SLAVE1
    MASTER <-->|"RS-485"| SLAVE2
    MASTER <-->|"RS-485"| SLAVE3
```

---

## 关键资源

- [Modbus 协议规范](https://modbus.org/specs/Modbus_Application_Protocol_V1_1b3.pdf)
- [Modbus CRC 计算工具](https://www.lammertbies.nl/comm/info/crc-calculation.html)
- [libmodbus 开源库](https://github.com/stephane/libmodbus)

## 延伸阅读

- [04-03 UART 串口通信](../04-STM32外设驱动/03-UART串口通信.md) — Modbus 底层通信
- [06-02 MQTT 协议与云平台](02-MQTT协议与云平台.md) — 云端数据上传
- [06-03 WiFi 联网开发](03-WiFi联网开发.md) — Modbus TCP 实现

## 思考题

1. Modbus RTU 帧之间需要至少 3.5 个字符时间的间隔，这个要求在软件中如何实现？在高波特率下有什么问题？
2. 为什么 Modbus RTU 使用 CRC-16 校验而不是简单的校验和？CRC-16 能检测哪些类型的错误？
3. 在一个 RS-485 总线上挂接 10 个从机，主机轮询所有从机的周期是多少？如何优化轮询策略？

<details>
<summary>参考答案</summary>

1. 3.5 个字符时间间隔用于标识帧边界。在软件中通常使用 UART IDLE 中断检测总线空闲。9600bps 时约 4ms，可以轻松检测。高波特率（如 115200）时仅约 0.3ms，需要更精确的定时器。有些实现使用固定超时（如 10ms）代替 3.5 字符时间，简化实现但降低效率。

2. CRC-16 能检测：（1）所有单比特错误；（2）所有双比特错误；（3）所有奇数个比特错误；（4）所有突发长度 ≤16 的错误。校验和只能检测简单的错误，无法检测字节交换等错误。在工业环境中，电磁干扰可能导致多位错误，CRC-16 提供更可靠的错误检测。

3. 假设每个从机通信需要：请求 8 字节 + 响应 7 字节 = 15 字节，9600bps 约 15.6ms，加上 3.5 字符间隔约 4ms，每个从机约 20ms。10 个从机轮询周期约 200ms。优化策略：（1）只轮询活跃从机；（2）对不重要的从机降低轮询频率；（3）使用事件驱动，从机主动上报异常；（4）提高波特率。

</details>
