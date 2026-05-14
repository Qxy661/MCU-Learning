# 串口通信 UART

> 预计阅读：25 分钟 | 前置知识：03-定时器与中断

---

## 1. 串口通信基础

### 1.1 异步串行通信

UART (Universal Asynchronous Receiver/Transmitter) 是最常用的串行通信方式：

```
UART 数据帧格式：

  空闲  起始  D0  D1  D2  D3  D4  D5  D6  D7  校验  停止  空闲
  ────┐  ┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐ ┌──┐ ┌──┐┌───
      └──┘  └┘ └┘ └┘ └┘ └┘ └┘ └┘ └┘ └┘ └┘ └─┘ └──┘
      ↑    ↑                                    ↑    ↑
    起始位 LSB                                校验位 停止位
    (低)                                     (可选)  (高)
```

### 1.2 关键参数

| 参数 | 说明 | 常见值 |
|------|------|--------|
| 波特率 (Baud Rate) | 每秒传输的位数 | 9600, 115200 |
| 数据位 | 每帧的数据位数 | 8 位 |
| 停止位 | 帧结束标志 | 1 位 |
| 校验位 | 错误检测 | 无、奇校验、偶校验 |

### 1.3 波特率计算

```
8051 波特率公式 (模式 1，使用 Timer1)：

  波特率 = (2^SMOD / 32) × (定时器1溢出率)

  定时器1溢出率 = f_osc / (12 × (256 - TH1))

  简化公式：
  波特率 = (2^SMOD × f_osc) / (384 × (256 - TH1))

  其中：
    SMOD = PCON.7 (波特率倍增位)
    f_osc = 晶振频率
    TH1 = Timer1 初值
```

### 1.4 常用波特率初值表

| 晶振频率 | 波特率 | SMOD | TH1 初值 | 误差 |
|----------|--------|------|----------|------|
| 12MHz | 9600 | 1 | 0xFD | -3.5% |
| 11.0592MHz | 9600 | 0 | 0xFD | 0% |
| 11.0592MHz | 19200 | 0 | 0xFA | 0% |
| 11.0592MHz | 115200 | 0 | 0xFF | 0% |

> **推荐使用 11.0592MHz 晶振**，因为常用波特率的误差为 0%。

---

## 2. 8051 串口寄存器

### 2.1 SCON 寄存器

```
SCON (0x98) 位定义：

  位    名称    说明
  ┌─┬─┬─┬─┬─┬─┬─┬─┐
  │S│S│S│R│T│R│T│R│
  │M│M│M│E│I│B│I│I│
  │0│1│2│N││8│8││
  └─┴─┴─┴─┴─┴─┴─┴─┘

SM0:SM1 = 串口模式选择
  00: 模式 0 (同步移位)
  01: 模式 1 (8位UART，可变波特率) ← 最常用
  10: 模式 2 (9位UART，固定波特率)
  11: 模式 3 (9位UART，可变波特率)

SM2 = 多机通信使能
REN = 允许接收 (1=允许)
TB8 = 发送第9位 (模式2/3)
RB8 = 接收第9位 (模式2/3)
TI  = 发送中断标志 (需软件清零)
RI  = 接收中断标志 (需软件清零)
```

### 2.2 SBUF 寄存器

```c
/* SBUF (0x99) — 串口数据缓冲 */
// 物理上是两个寄存器：发送缓冲和接收缓冲
// 写 SBUF → 写入发送缓冲
// 读 SBUF → 读取接收缓冲

SBUF = 'A';           // 发送字符 'A'
unsigned char ch = SBUF;  // 读取接收到的数据
```

### 2.3 PCON 寄存器

```
PCON (0x87) 位定义：

  位7   SMOD = 波特率倍增位
        0: 波特率不倍增
        1: 波特率倍增 (×2)

  其他位与电源管理相关
```

---

## 3. 串口编程

### 3.1 串口初始化

```c
#include <reg52.h>

/* 串口初始化 (模式 1，9600 波特率 @ 11.0592MHz) */
void uart_init(void) {
    /* 配置 Timer1 为模式 2 (8 位自动重装) */
    TMOD = 0x20;    // Timer1: 模式 2
    TH1 = 0xFD;     // 9600 波特率 @ 11.0592MHz
    TL1 = 0xFD;
    TR1 = 1;         // 启动 Timer1

    /* 配置串口模式 1 */
    SCON = 0x50;     // 模式 1, REN=1 (允许接收)

    /* 波特率不倍增 */
    PCON = 0x00;     // SMOD = 0

    /* 使能串口中断 (可选) */
    ES = 1;          // 串口中断使能
    EA = 1;          // 总中断使能
}
```

### 3.2 发送函数

```c
/* 发送单个字节 (查询方式) */
void uart_send_byte(unsigned char dat) {
    SBUF = dat;           // 写入发送缓冲
    while (!TI);          // 等待发送完成
    TI = 0;               // 清除发送标志
}

/* 发送字符串 */
void uart_send_string(char *str) {
    while (*str) {
        uart_send_byte(*str++);
    }
}

/* 发送十六进制数 */
void uart_send_hex(unsigned char dat) {
    unsigned char high = dat >> 4;
    unsigned char low = dat & 0x0F;

    uart_send_byte(high < 10 ? high + '0' : high - 10 + 'A');
    uart_send_byte(low < 10 ? low + '0' : low - 10 + 'A');
}
```

### 3.3 接收函数

```c
/* 接收单个字节 (查询方式) */
unsigned char uart_receive_byte(void) {
    while (!RI);          // 等待接收完成
    RI = 0;               // 清除接收标志
    return SBUF;          // 返回接收到的数据
}

/* 接收字符串 (以 '\r' 或 '\n' 结束) */
unsigned char uart_receive_string(char *buf, unsigned char max_len) {
    unsigned char i = 0;
    char ch;

    while (i < max_len - 1) {
        ch = uart_receive_byte();
        if (ch == '\r' || ch == '\n') {
            break;
        }
        buf[i++] = ch;
    }
    buf[i] = '\0';  // 字符串结束符
    return i;
}
```

### 3.4 中断方式收发

```c
/* 接收缓冲区 */
#define RX_BUF_SIZE 64
unsigned char rx_buffer[RX_BUF_SIZE];
unsigned char rx_index = 0;
volatile bit rx_complete = 0;

/* 串口中断服务程序 */
void uart_isr(void) interrupt 4 {
    if (RI) {                // 接收中断
        RI = 0;              // 清除标志
        unsigned char ch = SBUF;

        if (ch == '\r' || ch == '\n') {
            rx_buffer[rx_index] = '\0';
            rx_complete = 1;
            rx_index = 0;
        } else {
            if (rx_index < RX_BUF_SIZE - 1) {
                rx_buffer[rx_index++] = ch;
            }
        }
    }

    if (TI) {                // 发送中断
        TI = 0;              // 清除标志
    }
}
```

---

## 4. printf 重定向

### 4.1 使用 Keil C51 的 printf

```c
#include <reg52.h>
#include <stdio.h>

/* 重定向 putchar 到串口 */
char putchar(char c) {
    if (c == '\n') {
        SBUF = '\r';
        while (!TI);
        TI = 0;
    }
    SBUF = c;
    while (!TI);
    TI = 0;
    return c;
}

/* 使用 printf */
void main(void) {
    uart_init();

    printf("Hello, 8051!\n");
    printf("Counter: %d\n", 42);
    printf("Hex: 0x%02X\n", 0xAB);

    while (1);
}
```

### 4.2 格式化输出示例

```c
/* 常用格式说明符 */
printf("%d\n", 123);          // 十进制：123
printf("%u\n", 123);          // 无符号：123
printf("%x\n", 255);          // 十六进制小写：ff
printf("%X\n", 255);          // 十六进制大写：FF
printf("%02X\n", 0x0A);       // 补零：0A
printf("%c\n", 'A');          // 字符：A
printf("%s\n", "Hello");      // 字符串：Hello
printf("%5d\n", 42);          // 右对齐：   42
printf("%-5d\n", 42);         // 左对齐：42
printf("%.2f\n", 3.14159);    // 浮点数：3.14 (需要数学库)
```

---

## 5. 串口命令解析器

### 5.1 设计思路

```mermaid
graph TD
    A[串口接收中断] --> B{字符类型}
    B -->|普通字符| C[存入缓冲区]
    B -->|回车/换行| D[解析命令]
    D --> E{命令匹配}
    E -->|LED ON| F[打开 LED]
    E -->|LED OFF| G[关闭 LED]
    E -->|STATUS| H[查询状态]
    E -->|HELP| I[显示帮助]
    E -->|未知| J[错误提示]
```

### 5.2 完整代码

```c
#include <reg52.h>
#include <string.h>
#include <stdio.h>

sbit LED = P1^0;

/* 接收缓冲区 */
#define CMD_BUF_SIZE 32
char cmd_buffer[CMD_BUF_SIZE];
unsigned char cmd_index = 0;
volatile bit cmd_ready = 0;

/* 串口初始化 */
void uart_init(void) {
    TMOD = 0x20;
    TH1 = 0xFD;
    TL1 = 0xFD;
    TR1 = 1;
    SCON = 0x50;
    PCON = 0x00;
    ES = 1;
    EA = 1;
}

/* 发送字节 */
void uart_send(char c) {
    SBUF = c;
    while (!TI);
    TI = 0;
}

/* 重定向 putchar */
char putchar(char c) {
    if (c == '\n') {
        uart_send('\r');
    }
    uart_send(c);
    return c;
}

/* 串口中断 */
void uart_isr(void) interrupt 4 {
    char ch;
    if (RI) {
        RI = 0;
        ch = SBUF;

        if (ch == '\r' || ch == '\n') {
            if (cmd_index > 0) {
                cmd_buffer[cmd_index] = '\0';
                cmd_ready = 1;
                cmd_index = 0;
            }
        } else {
            if (cmd_index < CMD_BUF_SIZE - 1) {
                cmd_buffer[cmd_index++] = ch;
            }
        }
    }
    if (TI) {
        TI = 0;
    }
}

/* 命令处理 */
void process_command(void) {
    if (strcmp(cmd_buffer, "LED ON") == 0) {
        LED = 0;
        printf("LED is ON\n");
    }
    else if (strcmp(cmd_buffer, "LED OFF") == 0) {
        LED = 1;
        printf("LED is OFF\n");
    }
    else if (strcmp(cmd_buffer, "STATUS") == 0) {
        printf("LED: %s\n", LED ? "OFF" : "ON");
    }
    else if (strcmp(cmd_buffer, "HELP") == 0) {
        printf("Available commands:\n");
        printf("  LED ON   - Turn on LED\n");
        printf("  LED OFF  - Turn off LED\n");
        printf("  STATUS   - Show status\n");
        printf("  HELP     - Show this help\n");
    }
    else {
        printf("Unknown command: %s\n", cmd_buffer);
        printf("Type HELP for available commands\n");
    }
}

/* 主函数 */
void main(void) {
    uart_init();
    LED = 1;  // LED 初始关闭

    printf("=== 8051 Command Parser ===\n");
    printf("Type HELP for commands\n\n");
    printf("> ");

    while (1) {
        if (cmd_ready) {
            cmd_ready = 0;
            process_command();
            printf("> ");
        }
    }
}
```

---

## 6. 串口通信协议设计

### 6.1 自定义协议帧

```
协议帧格式：
┌──────┬──────┬──────┬──────────┬──────┐
│ 帧头  │ 长度  │ 命令  │  数据     │ 校验  │
│ 0xAA │ N    │ CMD  │ Data[0..N]│ SUM  │
└──────┴──────┴──────┴──────────┴──────┘

帧头：固定 0xAA
长度：数据域长度
命令：功能码
数据：可变长度
校验：累加和校验
```

### 6.2 协议解析代码

```c
/* 协议状态机 */
typedef enum {
    STATE_HEADER,
    STATE_LENGTH,
    STATE_COMMAND,
    STATE_DATA,
    STATE_CHECKSUM
} parse_state_t;

parse_state_t parse_state = STATE_HEADER;
unsigned char frame_len = 0;
unsigned char frame_cmd = 0;
unsigned char frame_data[32];
unsigned char frame_index = 0;
unsigned char frame_checksum = 0;

void parse_byte(unsigned char ch) {
    switch (parse_state) {
        case STATE_HEADER:
            if (ch == 0xAA) {
                parse_state = STATE_LENGTH;
                frame_checksum = 0;
            }
            break;

        case STATE_LENGTH:
            frame_len = ch;
            frame_index = 0;
            frame_checksum += ch;
            parse_state = STATE_COMMAND;
            break;

        case STATE_COMMAND:
            frame_cmd = ch;
            frame_checksum += ch;
            if (frame_len > 0) {
                parse_state = STATE_DATA;
            } else {
                parse_state = STATE_CHECKSUM;
            }
            break;

        case STATE_DATA:
            frame_data[frame_index++] = ch;
            frame_checksum += ch;
            if (frame_index >= frame_len) {
                parse_state = STATE_CHECKSUM;
            }
            break;

        case STATE_CHECKSUM:
            if (ch == frame_checksum) {
                process_frame(frame_cmd, frame_data, frame_len);
            }
            parse_state = STATE_HEADER;
            break;
    }
}
```

---

## 7. 无人机应用：GPS 数据解析

```c
/* GPS NMEA 语句解析 (简化版) */
/* $GPGGA,hhmmss.ss,llll.ll,a,yyyyy.yy,a,x,xx,x.x,x.x,M,x.x,M,x.x,xxxx*hh */

typedef struct {
    float latitude;
    float longitude;
    float altitude;
    unsigned char satellites;
    unsigned char fix_valid;
} gps_data_t;

gps_data_t gps;

/* 解析 GPGGA 语句 */
void parse_gpgga(char *sentence) {
    char *token;
    char *rest = sentence;

    // 跳过 "$GPGGA,"
    token = strtok_r(rest, ",", &rest);

    // 时间 (跳过)
    token = strtok_r(NULL, ",", &rest);

    // 纬度
    token = strtok_r(NULL, ",", &rest);
    if (token) gps.latitude = atof(token);

    // N/S (跳过)
    token = strtok_r(NULL, ",", &rest);

    // 经度
    token = strtok_r(NULL, ",", &rest);
    if (token) gps.longitude = atof(token);

    // E/W (跳过)
    token = strtok_r(NULL, ",", &rest);

    // 定位状态
    token = strtok_r(NULL, ",", &rest);
    if (token) gps.fix_valid = (token[0] > '0');

    // 卫星数
    token = strtok_r(NULL, ",", &rest);
    if (token) gps.satellites = atoi(token);

    // 跳过 HDOP
    token = strtok_r(NULL, ",", &rest);

    // 海拔高度
    token = strtok_r(NULL, ",", &rest);
    if (token) gps.altitude = atof(token);
}
```

---

## 关键资源

- [8051 串口教程](https://www.8051projects.net/serial-communication/) — 串口详解
- [NMEA 协议参考](https://gpsd.gitlab.io/gpsd/NMEA.html) — GPS 协议
- [串口调试工具](https://www.putty.org/) — PuTTY 串口终端

## 延伸阅读

- [05-51单片机综合项目](./05-51单片机综合项目.md) — 综合项目实践
- [../03-STM32开发基础/04-GPIO深入.md](../03-STM32开发基础/04-GPIO深入.md) — STM32 UART 对比
- [../03-STM32外设驱动/03-UART串口通信.md](../04-STM32外设驱动/03-UART串口通信.md) — STM32 串口详解

## 思考题

1. 为什么推荐使用 11.0592MHz 晶振而不是 12MHz？计算 12MHz 晶振下 9600 波特率的实际误差。

2. 串口接收中断中，为什么不能使用 `printf`？如果需要在中断中输出调试信息应该怎么做？

3. 设计一个简单的串口通信协议，用于飞控向地面站发送传感器数据。需要考虑哪些因素？

<details>
<summary>参考答案</summary>

1. 11.0592MHz 可以精确产生常用波特率，因为 11059200 / (32 × 12) = 28800，28800 / 3 = 9600。12MHz 时，TH1 = 256 - 12000000/(32×12×9600) = 256 - 3.255 ≈ 253 = 0xFD，实际波特率 = 12000000/(32×12×(256-253)) = 10416.67，误差 = (10416.67-9600)/9600 ≈ 8.5%，超出可接受范围 (通常要求 <2%)。

2. 中断服务程序应该尽可能短小，不能使用阻塞函数。`printf` 内部会调用 `putchar`，而 `putchar` 中的 `while(!TI)` 是阻塞等待，会导致中断长时间占用 CPU，影响其他中断响应。替代方案：(1) 在中断中设置标志位，主循环中处理；(2) 使用环形缓冲区，中断写入，主循环读取并发送。

3. 需要考虑：(1) 帧头/帧尾或长度字段，用于帧同步；(2) 校验和或 CRC，用于错误检测；(3) 数据类型和字节序；(4) 通信速率和实时性；(5) 重传机制；(6) 命令/应答模式或单向广播。

</details>
