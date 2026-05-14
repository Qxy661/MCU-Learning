# GPIO 与 LED 控制

> 预计阅读：25 分钟 | 前置知识：01-8051架构概述

---

## 1. 8051 GPIO 端口结构

### 1.1 端口概述

8051 有 4 个 8 位双向 I/O 端口，共 32 个引脚：

| 端口 | SFR 地址 | 位地址范围 | 特点 |
|------|----------|------------|------|
| P0 | 0x80 | 0x80-0x87 | 开漏输出，需外接上拉电阻 |
| P1 | 0x90 | 0x90-0x97 | 准双向口，内部上拉 |
| P2 | 0xA0 | 0xA0-0xA7 | 准双向口，外部存储器高地址 |
| P3 | 0xB0 | 0xB0-0xB7 | 准双向口，带第二功能 |

### 1.2 准双向口结构

P1/P2/P3 的内部结构：

```
        VCC
         │
         R (弱上拉，约 100kΩ)
         │
         ├──── 内部总线 (锁存器)
         │
    ┌────┴────┐
    │ 场效应管 │
    │ (驱动管) │
    └────┬────┘
         │
        引脚

读引脚前必须先写 1：
  1. 写 1 → 场效应管截止 → 引脚由外部信号决定
  0. 写 0 → 场效应管导通 → 引脚被拉低
```

### 1.3 P0 口结构

```
        VCC (外部)
         │
         R (需外接 10kΩ 上拉)
         │
         ├──── 内部总线
         │
    ┌────┴────┐
    │ 开漏输出 │  ← 没有内部上拉！
    │         │
    └────┬────┘
         │
        引脚

P0 口特点：
  - 开漏输出，必须外接上拉电阻才能输出高电平
  - 访问外部存储器时用作地址/数据总线
  - 作为普通 I/O 时需要外接上拉
```

---

## 2. GPIO 操作模式

### 2.1 输出模式

```c
/* 设置 P1.0 为输出 */
sbit LED = P1^0;

LED = 1;    // 输出高电平
LED = 0;    // 输出低电平

/* 整个端口操作 */
P1 = 0xFF;  // 全部输出高电平
P1 = 0x00;  // 全部输出低电平
P1 = 0x55;  // P1.0,2,4,6 低；P1.1,3,5,7 高
```

### 2.2 输入模式

```c
/* 读取引脚前必须先写 1 */
sbit BUTTON = P1^0;

P1_0 = 1;              // 先写 1，配置为输入
if (BUTTON == 0) {     // 读取引脚电平
    // 按键按下 (低电平)
}
```

### 2.3 端口模式配置

```c
/* 配置 P1 口：高 4 位输出，低 4 位输入 */
P1 = 0x0F;  // 高 4 位写 0 (输出低电平)
             // 低 4 位写 1 (配置为输入)

/* 读取低 4 位 */
uint8_t input = P1 & 0x0F;

/* 输出到高 4 位 */
P1 = (P1 & 0x0F) | (output_data << 4);
```

---

## 3. LED 控制

### 3.1 LED 驱动电路

**低电平驱动 (Active Low)**：

```
       VCC (5V)
        │
        R (220Ω)    ← I = (5-2)/220 ≈ 13.6mA
        │
        LED (阳极→阴极)
        │
       P1.0

P1.0 = 0 → LED 亮
P1.0 = 1 → LED 灭
```

**高电平驱动 (Active High)**：

```
       P1.0
        │
        R (220Ω)
        │
        LED (阳极→阴极)
        │
       GND

P1.0 = 1 → LED 亮
P1.0 = 0 → LED 灭
```

### 3.2 限流电阻计算

```
R = (VCC - VF) / IF

VCC = 5V (8051 工作电压)
VF  = 2.0V (红色 LED 正向压降)
IF  = 15mA (LED 额定电流)

R = (5 - 2.0) / 0.015 = 200Ω
选取标准值：220Ω
实际电流：I = (5 - 2.0) / 220 ≈ 13.6mA (安全范围内)
```

### 3.3 多 LED 控制

```c
#include <reg52.h>

/* 定义 LED 引脚 */
sbit LED1 = P1^0;
sbit LED2 = P1^1;
sbit LED3 = P1^2;
sbit LED4 = P1^3;

/* 延时函数 */
void delay_ms(unsigned int ms) {
    unsigned int i, j;
    for (i = 0; i < ms; i++) {
        for (j = 0; j < 120; j++);
    }
}

/* 流水灯效果 */
void running_led(void) {
    uint8_t i;
    uint8_t pattern = 0xFE;  // 初始：P1.0 亮

    for (i = 0; i < 8; i++) {
        P1 = pattern;
        delay_ms(200);
        pattern = (pattern << 1) | 0x01;  // 左移，低电平点亮
    }
}

/* 呼吸灯效果 (模拟 PWM) */
void breathing_led(void) {
    unsigned int on_time, off_time;

    /* 渐亮 */
    for (on_time = 1; on_time < 100; on_time++) {
        LED1 = 0;
        delay_ms(on_time);
        LED1 = 1;
        delay_ms(100 - on_time);
    }

    /* 渐灭 */
    for (on_time = 100; on_time > 1; on_time--) {
        LED1 = 0;
        delay_ms(on_time);
        LED1 = 1;
        delay_ms(100 - on_time);
    }
}

void main(void) {
    while (1) {
        running_led();
    }
}
```

---

## 4. 按键输入

### 4.1 按键电路

**独立按键 (Active Low)**：

```
       VCC (5V)
        │
        R (10kΩ)    ← 上拉电阻
        │
        ├──── P1.0
        │
       按键
        │
       GND

未按下：P1.0 = 1 (高电平)
按下：  P1.0 = 0 (低电平)
```

### 4.2 按键消抖

按键按下时会产生机械抖动，持续约 5-20ms：

```
理想波形：
  ____|‾‾‾‾‾‾‾|____

实际波形 (有抖动)：
  ____|‾|_|‾|_|‾‾‾‾‾‾‾|_|‾|____
       ↑ 抖动区域 (5-20ms)
```

**软件消抖方法**：

```c
/* 方法 1：延时消抖 */
sbit BUTTON = P1^0;

uint8_t read_button(void) {
    if (BUTTON == 0) {           // 检测到低电平
        delay_ms(10);            // 延时 10ms
        if (BUTTON == 0) {       // 再次确认
            while (!BUTTON);     // 等待释放
            delay_ms(10);        // 释放消抖
            return 1;            // 确认按下
        }
    }
    return 0;
}

/* 方法 2：状态机消抖 (推荐) */
typedef enum {
    BTN_IDLE,
    BTN_PRESSED,
    BTN_DEBOUNCE,
    BTN_RELEASED
} button_state_t;

button_state_t btn_state = BTN_IDLE;
uint8_t btn_counter = 0;

void button_scan(void) {
    switch (btn_state) {
        case BTN_IDLE:
            if (BUTTON == 0) {
                btn_state = BTN_DEBOUNCE;
                btn_counter = 0;
            }
            break;

        case BTN_DEBOUNCE:
            if (BUTTON == 0) {
                btn_counter++;
                if (btn_counter >= 3) {  // 连续 3 次扫描确认
                    btn_state = BTN_PRESSED;
                }
            } else {
                btn_state = BTN_IDLE;  // 抖动，回到空闲
            }
            break;

        case BTN_PRESSED:
            if (BUTTON == 1) {
                btn_state = BTN_RELEASED;
            }
            break;

        case BTN_RELEASED:
            // 处理按键释放事件
            btn_state = BTN_IDLE;
            break;
    }
}
```

### 4.3 按键控制 LED

```c
#include <reg52.h>

sbit LED    = P1^0;
sbit BUTTON = P2^0;

void delay_ms(unsigned int ms) {
    unsigned int i, j;
    for (i = 0; i < ms; i++) {
        for (j = 0; j < 120; j++);
    }
}

void main(void) {
    uint8_t led_state = 0;

    P2_0 = 1;  // 配置 P2.0 为输入

    while (1) {
        if (BUTTON == 0) {       // 检测按键
            delay_ms(10);        // 消抖
            if (BUTTON == 0) {   // 确认按下
                led_state = !led_state;  // 切换 LED 状态
                LED = !led_state;        // 更新 LED
                while (!BUTTON);         // 等待释放
                delay_ms(10);            // 释放消抖
            }
        }
    }
}
```

---

## 5. 综合项目：交通灯控制器

### 5.1 设计需求

```
交通灯状态机：
  绿灯 5 秒 → 黄灯 2 秒 → 红灯 5 秒 → 循环

硬件连接：
  P1.0 → 红色 LED (通过 220Ω 电阻)
  P1.1 → 黄色 LED
  P1.2 → 绿色 LED
  P2.0 → 按键 (手动切换)
```

### 5.2 电路图

```
       VCC (5V)
        │
   ┌────┼────┬────┐
   │    │    │    │
  220Ω 220Ω 220Ω 10kΩ
   │    │    │    │
  红LED 黄LED 绿LED ├──── P2.0
   │    │    │    │    │
  P1.0 P1.1 P1.2  按键  GND
                         │
                        GND
```

### 5.3 完整代码

```c
#include <reg52.h>

/* LED 定义 (低电平点亮) */
sbit RED    = P1^0;
sbit YELLOW = P1^1;
sbit GREEN  = P1^2;

/* 按键 */
sbit BUTTON = P2^0;

/* 交通灯状态 */
typedef enum {
    LIGHT_GREEN,
    LIGHT_YELLOW,
    LIGHT_RED
} light_state_t;

light_state_t current_state = LIGHT_GREEN;

/* 延时函数 */
void delay_ms(unsigned int ms) {
    unsigned int i, j;
    for (i = 0; i < ms; i++) {
        for (j = 0; j < 120; j++);
    }
}

/* 关闭所有 LED */
void all_led_off(void) {
    RED = 1;
    YELLOW = 1;
    GREEN = 1;
}

/* 设置交通灯状态 */
void set_light(light_state_t state) {
    all_led_off();
    switch (state) {
        case LIGHT_GREEN:
            GREEN = 0;
            break;
        case LIGHT_YELLOW:
            YELLOW = 0;
            break;
        case LIGHT_RED:
            RED = 0;
            break;
    }
}

/* 带按键检测的延时 */
uint8_t delay_with_button(unsigned int ms) {
    unsigned int i, j;
    for (i = 0; i < ms; i++) {
        for (j = 0; j < 120; j++);
        if (BUTTON == 0) {
            delay_ms(10);
            if (BUTTON == 0) {
                while (!BUTTON);
                return 1;  // 按键被按下
            }
        }
    }
    return 0;
}

/* 状态转换 */
void next_state(void) {
    switch (current_state) {
        case LIGHT_GREEN:
            current_state = LIGHT_YELLOW;
            break;
        case LIGHT_YELLOW:
            current_state = LIGHT_RED;
            break;
        case LIGHT_RED:
            current_state = LIGHT_GREEN;
            break;
    }
}

/* 主函数 */
void main(void) {
    P2_0 = 1;  // 配置按键引脚为输入

    while (1) {
        set_light(current_state);

        /* 绿灯 5 秒，黄灯 2 秒，红灯 5 秒 */
        unsigned int duration;
        switch (current_state) {
            case LIGHT_GREEN:  duration = 5000; break;
            case LIGHT_YELLOW: duration = 2000; break;
            case LIGHT_RED:    duration = 5000; break;
        }

        /* 延时并检测按键 */
        if (delay_with_button(duration / 10)) {
            next_state();  // 按键手动切换
        } else {
            next_state();  // 自动切换
        }
    }
}
```

### 5.4 状态机流程图

```mermaid
stateDiagram-v2
    [*] --> GREEN: 上电
    GREEN --> YELLOW: 5秒后 / 按键
    YELLOW --> RED: 2秒后 / 按键
    RED --> GREEN: 5秒后 / 按键

    state GREEN {
        [*] --> G_ON
        G_ON: P1.2=0 (绿灯亮)
    }
    state YELLOW {
        [*] --> Y_ON
        Y_ON: P1.1=0 (黄灯亮)
    }
    state RED {
        [*] --> R_ON
        R_ON: P1.0=0 (红灯亮)
    }
```

---

## 6. 蜂鸣器驱动

### 6.1 有源蜂鸣器

```c
/* 有源蜂鸣器 — 给电就响 */
sbit BUZZER = P1^5;

void beep(unsigned int duration_ms) {
    BUZZER = 0;     // 低电平触发
    delay_ms(duration_ms);
    BUZZER = 1;     // 关闭
}
```

### 6.2 无源蜂鸣器 — PWM 驱动

```c
/* 无源蜂鸣器 — 需要 PWM 信号 */
sbit BUZZER = P1^5;

void beep_freq(unsigned int freq, unsigned int duration_ms) {
    unsigned int period = 1000000 / freq;  // 周期 (us)
    unsigned int half_period = period / 2;
    unsigned int cycles = (unsigned long)freq * duration_ms / 1000;

    while (cycles--) {
        BUZZER = 0;
        delay_us(half_period);
        BUZZER = 1;
        delay_us(half_period);
    }
}

/* 音符频率 */
#define NOTE_DO   262
#define NOTE_RE   294
#define NOTE_MI   330
#define NOTE_FA   349
#define NOTE_SOL  392
#define NOTE_LA   440
#define NOTE_SI   494

void play_melody(void) {
    beep_freq(NOTE_DO, 500);
    beep_freq(NOTE_RE, 500);
    beep_freq(NOTE_MI, 500);
    beep_freq(NOTE_FA, 500);
    beep_freq(NOTE_SOL, 500);
}
```

---

## 关键资源

- [STC89C52 数据手册](http://www.stcmicro.com/datasheet/STC89C52RC.pdf) — 官方数据手册
- [8051 GPIO 教程](https://www.8051projects.net/) — GPIO 详解
- [Keil C51 参考](https://www.keil.com/support/man/docs/c51/) — C51 编程参考

## 延伸阅读

- [03-定时器与中断](./03-定时器与中断.md) — 用定时器实现精确延时
- [04-串口通信UART](./04-串口通信UART.md) — 串口控制 LED
- [../03-STM32开发基础/04-GPIO深入.md](../03-STM32开发基础/04-GPIO深入.md) — 对比 STM32 GPIO

## 思考题

1. 为什么 8051 的准双向口在读取引脚前需要先写 1？如果不写 1 会怎样？

2. P0 口和 P1 口的驱动能力有什么区别？在什么情况下需要外接上拉电阻？

3. 如果要同时驱动 8 个 LED，使用 P1 口直接驱动和使用 74HC595 移位寄存器扩展各有什么优缺点？

<details>
<summary>参考答案</summary>

1. 准双向口内部有一个弱上拉场效应管。如果之前写 0，场效应管导通，引脚被拉低。此时读引脚读到的永远是 0，即使外部信号是高电平。先写 1 让场效应管截止，引脚处于高阻态，才能正确读取外部信号。这也是为什么 P1/P2/P3 称为"准双向"而非"真双向"的原因。

2. P0 是开漏输出，驱动能力强（可灌入约 20mA），但输出高电平时需要外接上拉电阻（约 10kΩ）；P1/P2/P3 是准双向口，内部有弱上拉（约 100kΩ），驱动能力弱（高电平输出电流约 0.25mA），一般只能驱动 LED（低电平点亮）。当 P1 作为输入或需要更强驱动时，也可外接上拉电阻。

3. P1 直接驱动：简单，但占用 8 个 IO 口，且总驱动电流受端口限制。74HC595 扩展：只需 3 个 IO（串行数据、时钟、锁存），可级联扩展更多输出，但需要额外器件和软件驱动。推荐使用 74HC595，因为：(1) 节省 IO 资源；(2) 驱动能力更强（每路可输出 20mA）；(3) 可级联扩展。

</details>
