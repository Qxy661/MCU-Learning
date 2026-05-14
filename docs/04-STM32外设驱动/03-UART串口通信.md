# UART 串口通信

> 预计阅读：20 分钟 | 前置知识：STM32 GPIO 复用、中断基础

---

## 1 UART/USART 基础

### 1.1 UART 与 USART 的区别

| 特性 | UART | USART |
|------|------|-------|
| 全称 | Universal Asynchronous Receiver/Transmitter | Universal Synchronous/Asynchronous Receiver/Transmitter |
| 同步模式 | 不支持 | 支持（有时钟线 CK） |
| 异步模式 | 支持 | 支持 |
| 典型引脚 | TX, RX | TX, RX, CK（同步时） |
| 应用场景 | 纯异步通信 | 需要同步时钟的场景 |

### 1.2 UART 帧格式

```
空闲状态: ──────────────────── 高电平 ─────────────────

起始位 数据位 (LSB first)  校验位 停止位
  ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬──────────
──┘ │D0│D1│D2│D3│D4│D5│D6│D7│ P │  │
     └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘
     |<------- 8-bit 数据 ------->|

波特率 = 1 / 位时间
例: 115200 bps → 每位时间 ≈ 8.68 us
```

### 1.3 波特率配置

```
USARTDIV = fCK / (16 × BaudRate)    // 过采样 16
USARTDIV = fCK / (8 × BaudRate)     // 过采样 8

例: fCK = 72MHz, BaudRate = 115200
    USARTDIV = 72000000 / (16 × 115200) = 39.0625
    BRR = 39 << 4 | (0.0625 × 16) = 0x271
```

## 2 HAL 库 UART 配置

### 2.1 基本初始化

```c
UART_HandleTypeDef huart1;

/**
 * @brief USART1 初始化: PA9=TX, PA10=RX, 115200-8-N-1
 */
void UART1_Init(void)
{
    huart1.Instance          = USART1;
    huart1.Init.BaudRate     = 115200;
    huart1.Init.WordLength   = UART_WORDLENGTH_8B;
    huart1.Init.StopBits     = UART_STOPBITS_1;
    huart1.Init.Parity       = UART_PARITY_NONE;
    huart1.Init.Mode         = UART_MODE_TX_RX;
    huart1.Init.HwFlowCtl    = UART_HWCONTROL_NONE;
    huart1.Init.OverSampling = UART_OVERSAMPLING_16;
    HAL_UART_Init(&huart1);
}
```

### 2.2 阻塞式收发

```c
/**
 * @brief 阻塞方式发送字符串
 * @param str: 以 null 结尾的字符串
 */
void UART_SendString(const char *str)
{
    HAL_UART_Transmit(&huart1, (uint8_t *)str, strlen(str), HAL_MAX_DELAY);
}

/**
 * @brief 阻塞方式接收固定长度数据
 * @param buf: 接收缓冲区
 * @param len: 期望接收的字节数
 * @return HAL 状态
 */
HAL_StatusTypeDef UART_ReceiveFixed(uint8_t *buf, uint16_t len)
{
    return HAL_UART_Receive(&huart1, buf, len, 5000);  // 5s 超时
}
```

### 2.3 中断式收发

```c
#define RX_BUF_SIZE 256
uint8_t rx_byte;                      // 单字节接收缓冲
uint8_t rx_buffer[RX_BUF_SIZE];       // 环形接收缓冲区
volatile uint16_t rx_head = 0;        // 写入位置
volatile uint16_t rx_tail = 0;        // 读取位置

/**
 * @brief 启动中断接收 (每收 1 字节触发中断)
 */
void UART_StartReceiveIT(void)
{
    HAL_UART_Receive_IT(&huart1, &rx_byte, 1);
}

/**
 * @brief 接收完成回调 (中断上下文)
 */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        /* 将收到的字节存入环形缓冲区 */
        uint16_t next = (rx_head + 1) % RX_BUF_SIZE;
        if (next != rx_tail) {  // 缓冲区未满
            rx_buffer[rx_head] = rx_byte;
            rx_head = next;
        }

        /* 继续接收下一字节 */
        HAL_UART_Receive_IT(&huart1, &rx_byte, 1);
    }
}

/**
 * @brief 从环形缓冲区读取一个字节
 * @param data: 输出字节
 * @return 1=成功, 0=缓冲区空
 */
uint8_t UART_ReadByte(uint8_t *data)
{
    if (rx_head == rx_tail) return 0;
    *data = rx_buffer[rx_tail];
    rx_tail = (rx_tail + 1) % RX_BUF_SIZE;
    return 1;
}

/**
 * @brief 检查缓冲区中待读取的字节数
 */
uint16_t UART_Available(void)
{
    return (rx_head - rx_tail + RX_BUF_SIZE) % RX_BUF_SIZE;
}
```

## 3 UART + DMA 传输

### 3.1 DMA 传输流程

```mermaid
sequenceDiagram
    participant CPU as CPU
    participant UART as USART1
    participant DMA as DMA2_CH4
    participant MEM as 内存缓冲区

    CPU->>DMA: 配置 DMA (源/目标/长度)
    CPU->>UART: 使能 UART DMA 请求
    UART->>DMA: TX 缓冲区空 → DMA 请求
    DMA->>MEM: 从内存读取数据
    DMA->>UART: 写入 UART DR
    Note over DMA: 循环直到传输完成
    DMA->>CPU: 传输完成中断
```

### 3.2 DMA 发送

```c
uint8_t tx_buffer[] = "Hello DMA UART!\r\n";

/**
 * @brief DMA 方式发送数据
 * 不阻塞 CPU, 发送完成通过中断通知
 */
void UART_SendDMA(uint8_t *data, uint16_t len)
{
    HAL_UART_Transmit_DMA(&huart1, data, len);
}

/**
 * @brief 发送完成回调
 */
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        /* 发送完成, 可以释放缓冲区或准备下一帧数据 */
    }
}
```

### 3.3 DMA + IDLE 穿透接收

```c
#define DMA_RX_BUF_SIZE 512
uint8_t dma_rx_buf[DMA_RX_BUF_SIZE];
volatile uint16_t rx_frame_len = 0;   // 帧长度
volatile uint8_t  rx_frame_flag = 0;  // 帧接收完成标志

/**
 * @brief 启动 DMA 接收 + IDLE 穿透
 * IDLE 中断: 当总线空闲时 (一帧数据传输完成) 触发
 */
void UART_DMA_IDLE_Start(void)
{
    /* 使能 IDLE 中断 */
    __HAL_UART_ENABLE_IT(&huart1, UART_IT_IDLE);

    /* 启动 DMA 接收, 空闲时自动停止 */
    HAL_UART_Receive_DMA(&huart1, dma_rx_buf, DMA_RX_BUF_SIZE);
}

/**
 * @brief USART1 中断处理 (需在 stm32f1xx_it.c 中调用)
 */
void USART1_IRQHandler_Custom(void)
{
    if (__HAL_UART_GET_FLAG(&huart1, UART_FLAG_IDLE))
    {
        __HAL_UART_CLEAR_IDLEFLAG(&huart1);

        /* 计算本次接收的字节数 */
        uint16_t dma_remain = __HAL_DMA_GET_COUNTER(huart1.hdmarx);
        rx_frame_len = DMA_RX_BUF_SIZE - dma_remain;
        rx_frame_flag = 1;

        /* 重启 DMA 接收 */
        HAL_UART_AbortReceive(&huart1);
        HAL_UART_Receive_DMA(&huart1, dma_rx_buf, DMA_RX_BUF_SIZE);
    }
}
```

## 4 Printf 重定向

### 4.1 重定向到 UART

```c
#include <stdio.h>

/**
 * @brief 重定向 fputc 到 USART1
 * 使用后可直接调用 printf() 输出到串口
 */
int fputc(int ch, FILE *f)
{
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
    return ch;
}

int fgetc(FILE *f)
{
    uint8_t ch;
    HAL_UART_Receive(&huart1, &ch, 1, HAL_MAX_DELAY);
    return (int)ch;
}

/* 使用示例 */
void PrintSystemInfo(void)
{
    printf("=== 系统信息 ===\r\n");
    printf("芯片型号: STM32F103C8T6\r\n");
    printf("主频: %d MHz\r\n", SystemCoreClock / 1000000);
    printf("编译日期: %s %s\r\n", __DATE__, __TIME__);
}
```

### 4.2 MicroPrintf (轻量级)

```c
/**
 * @brief 轻量级 printf, 不依赖 stdio.h
 * 仅支持 %d, %x, %s, %c, %u, %f
 */
void micro_printf(const char *fmt, ...)
{
    char buf[128];
    va_list args;
    va_start(args, fmt);
    vsnprintf(buf, sizeof(buf), fmt, args);
    va_end(args);
    HAL_UART_Transmit(&huart1, (uint8_t *)buf, strlen(buf), HAL_MAX_DELAY);
}
```

## 5 命令解析器

### 5.1 基于文本的命令解析

```c
/**
 * @brief 简单的串口命令解析器
 * 协议格式: #CMD,ARG1,ARG2,...\n
 * 例: #LED,ON\n  #MOTOR,50\n
 */
typedef struct {
    char cmd[16];
    int  args[4];
    int  arg_count;
} Command_t;

uint8_t ParseCommand(const char *frame, Command_t *cmd)
{
    char buf[64];
    strncpy(buf, frame, sizeof(buf) - 1);

    /* 检查帧头 */
    if (buf[0] != '#') return 0;

    /* 解析命令名 */
    char *token = strtok(&buf[1], ",\n\r");
    if (!token) return 0;
    strncpy(cmd->cmd, token, sizeof(cmd->cmd) - 1);

    /* 解析参数 */
    cmd->arg_count = 0;
    while ((token = strtok(NULL, ",\n\r")) && cmd->arg_count < 4) {
        cmd->args[cmd->arg_count++] = atoi(token);
    }
    return 1;
}

/**
 * @brief 处理接收到的命令
 */
void ProcessCommand(const Command_t *cmd)
{
    if (strcmp(cmd->cmd, "LED") == 0) {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13,
            cmd->args[0] ? GPIO_PIN_SET : GPIO_PIN_RESET);
        printf("OK: LED %s\r\n", cmd->args[0] ? "ON" : "OFF");
    }
    else if (strcmp(cmd->cmd, "MOTOR") == 0) {
        ESC_SetThrottle(&esc, cmd->args[0], cmd->args[1]);
        printf("OK: MOTOR[%d] = %d\r\n", cmd->args[0], cmd->args[1]);
    }
    else if (strcmp(cmd->cmd, "STATUS") == 0) {
        printf("OK: VBAT=%.2fV TEMP=%.1fC\r\n",
               battery_voltage, temperature);
    }
    else {
        printf("ERR: Unknown cmd '%s'\r\n", cmd->cmd);
    }
}
```

## 6 无人机中的 UART 应用

```mermaid
graph TD
    subgraph 飞控 UART 分配
        UART1["USART1<br/>MAVLink 遥测<br/>→ 地面站"]
        UART2["USART2<br/>GPS 模块<br/>NMEA 协议"]
        UART3["USART3<br/>数传电台<br/>→ 远程遥控"]
        UART4["UART4<br/>SBUS 接收机<br/>100kbaud 倒序"]
        UART5["UART5<br/>OSD 显示<br/>→ 图传叠加"]
    end

    GCS["地面站\nQGroundControl"] <-->|MAVLink| UART1
    GPS["GPS Module\nu-blox"] <-->|NMEA/UBX| UART2
    Radio["数传电台\n900MHz"] <-->|透传| UART3
    RC["遥控接收机\nSBUS"] -->|SBUS协议| UART4
    OSD["OSD芯片\nMAX7456"] <-->|SPI-like| UART5
```

### 6.1 MAVLink 简化发送

```c
/**
 * @brief MAVLink 心跳包 (简化版)
 * MAVLink v1: STX(0xFE) + LEN + SEQ + SYS + COMP + MSGID + PAYLOAD + CRC
 */
void MAVLink_SendHeartbeat(void)
{
    uint8_t heartbeat[] = {
        0xFE,       // STX (MAVLink v1)
        0x09,       // Payload length
        0x00,       // Packet sequence
        0x01,       // System ID
        0x01,       // Component ID
        0x00,       // Message ID (HEARTBEAT = 0)
        // Payload (9 bytes):
        0x02,       // type: MAV_TYPE_QUADROTOR
        0x00,       // autopilot: MAV_AUTOPILOT_GENERIC
        0x00,       // base_mode
        0x00, 0x00, 0x00, 0x00,  // custom_mode
        0x00,       // system_status: MAV_STATE_STANDBY
        0x03,       // mavlink_version
        // CRC (需计算)
        0x00, 0x00
    };

    /* 计算 CRC-16/MCRF4XX (这里简化, 实际需用 mavlink_crc_calculate) */
    // ...

    HAL_UART_Transmit_DMA(&huart1, heartbeat, sizeof(heartbeat));
}
```

## 7 寄存器级 UART 配置

```c
/**
 * @brief 寄存器方式配置 USART1: 115200-8-N-1
 */
void USART1_Init_Register(void)
{
    /* 开启时钟 */
    RCC->APB2ENR |= RCC_APB2ENR_USART1EN | RCC_APB2ENR_IOPAEN;

    /* PA9: 复用推挽输出 (TX) */
    GPIOA->CRH &= ~(0xF << 4);
    GPIOA->CRH |=  (0xB << 4);   // 复用推挽 50MHz

    /* PA10: 浮空输入 (RX) */
    GPIOA->CRH &= ~(0xF << 8);
    GPIOA->CRH |=  (0x4 << 8);   // 浮空输入

    /* 波特率: 72MHz / (16 × 115200) = 39.0625 */
    USART1->BRR = (39 << 4) | 1;  // mantissa=39, fraction=1

    /* 配置: 8数据位, 无校验, 1停止位, 使能TX/RX, 使能接收中断 */
    USART1->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_RXNEIE;
    USART1->CR2 = 0;              // 1 停止位

    /* 使能 USART */
    USART1->CR1 |= USART_CR1_UE;

    /* NVIC 使能中断 */
    NVIC_EnableIRQ(USART1_IRQn);
    NVIC_SetPriority(USART1_IRQn, 5);
}
```

---

## 关键资源

- [STM32 UART 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [MAVLink 协议官网](https://mavlink.io/)
- [SBUS 协议解析](https://github.com/bolderflight/sbus)

## 延伸阅读

- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — DMA 与 UART 联合
- [06-01 Modbus 协议详解](../06-通信协议与物联网/01-Modbus协议详解.md) — Modbus RTU 基于 UART
- [06-03 WiFi 联网开发](../06-通信协议与物联网/03-WiFi联网开发.md) — ESP8266 AT 指令通过 UART

## 思考题

1. 在 72 MHz 系统时钟下，要配置 9600 波特率，BRR 寄存器应设置为多少？
2. UART DMA + IDLE 中断接收相比普通中断接收有什么优势？适合什么场景？
3. 为什么 SBUS 协议使用 100000 波特率、偶校验、2 停止位这种非标准配置？

<details>
<summary>参考答案</summary>

1. USARTDIV = 72000000 / (16 × 9600) = 468.75。Mantissa = 468 = 0x1D4，Fraction = 0.75 × 12 = 12 = 0xC。BRR = (468 << 4) | 12 = 0x1D4C。

2. 普通中断每收 1 字节就触发一次中断，115200 波特率下每秒约 11520 次中断，CPU 开销大。DMA + IDLE 方式由 DMA 自动搬运数据，只在一帧数据接收完毕（总线空闲）时触发一次 IDLE 中断，CPU 只需处理一次。适合接收长度不定的协议帧（如 MAVLink、Modbus RTU），可大幅降低 CPU 负载。

3. SBUS 协议是 Frsky 等厂商定义的遥控信号传输协议，使用 100000 波特率可兼容更多硬件，偶校验用于简单的错误检测，2 停止位保证帧间隔。这种"非标准"配置实际上在 RC 领域已成为事实标准，大多数飞控和接收机都支持。

</details>
