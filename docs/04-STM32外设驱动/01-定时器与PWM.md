# 定时器与 PWM

> 预计阅读：20 分钟 | 前置知识：STM32 GPIO、时钟树基础

---

## 1 定时器概述

STM32 的定时器（Timer）是最灵活的外设之一，可用于计时、计数、PWM 生成、输入捕获和输出比较。

### 1.1 定时器分类

| 类型 | 代表型号 | 位宽 | 通道数 | 特殊功能 |
|------|---------|------|--------|---------|
| 基本定时器 | TIM6, TIM7 | 16-bit | 0 | DAC 触发、时基 |
| 通用定时器 | TIM2~TIM5 | 16/32-bit | 4 | PWM、输入捕获、编码器 |
| 高级定时器 | TIM1, TIM8 | 16-bit | 4+互补 | 互补输出、死区插入、刹车 |

### 1.2 定时器内部结构

```mermaid
block-beta
    columns 5
    block:timer["TIMx 定时器"]
        columns 5
        PSC["预分频器\nPSC"] --> CNT["计数器\nCNT"]
        CNT --> ARR["自动重装载\nARR"]
        CCR1["捕获/比较\nCCR1"] --> CH1["通道1\nPWM/IC/OC"]
        CCR2["捕获/比较\nCCR2"] --> CH2["通道2"]
        CCR3["捕获/比较\nCCR3"] --> CH3["通道3"]
        CCR4["捕获/比较\nCCR4"] --> CH4["通道4"]
    end
    CK_PSC["时钟源\nCK_PSC"] --> PSC
    ARR --> UEV["更新事件\nUEV"]
```

**定时器时钟频率计算：**

```
CK_CNT = CK_PSC / (PSC + 1)

定时周期 = (ARR + 1) / CK_CNT
```

## 2 计数模式

### 2.1 三种基本计数模式

```
向上计数 (Up):
0 ──────────────────────────> ARR
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ → 更新事件 (溢出)
0                            ARR

向下计数 (Down):
ARR ────────────────────────> 0
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ → 更新事件 (下溢)
ARR                           0

中心对齐 (Center-Aligned):
0 ────────> ARR ←──────── 0
│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓│         → 上溢 + 下溢
```

### 2.2 选择计数模式的场景

| 模式 | 典型应用 | 说明 |
|------|---------|------|
| 向上计数 | PWM 生成、定时中断 | 最常用模式 |
| 向下计数 | 特殊 PWM 对称波形 | 较少单独使用 |
| 中心对齐 | 电机驱动 (SVPWM) | 对称 PWM，减少谐波 |

## 3 PWM 输出

### 3.1 PWM 原理

PWM（脉冲宽度调制）通过改变占空比来模拟模拟信号：

```
占空比 = CCR / (ARR + 1) × 100%

PWM 模式 1 (向上计数):
CNT:  0  1  2  3  4  5  6  7  8  9  0  1  2 ...
OC:   ████████████░░░░░░░░░░████████████░░░░
      |<-- CCR=4 -->|<-- ARR-CRR -->|
      |<-------- ARR+1=10 -------->|

高电平时间: CCR 个计数周期
低电平时间: (ARR+1-CCR) 个计数周期
```

### 3.2 PWM 频率与分辨率

```
PWM 频率 = CK_CNT / (ARR + 1)

分辨率 = 1 / (ARR + 1)

例: 72 MHz 时钟, PSC=0, ARR=999
    PWM 频率 = 72MHz / 1000 = 72 kHz
    分辨率 = 0.1%  (1000 级)
```

### 3.3 HAL 库 PWM 初始化

```c
/* 定时器句柄初始化 */
TIM_HandleTypeDef htim3;

void PWM_Init(void)
{
    TIM_OC_InitTypeDef sConfigOC = {0};

    htim3.Instance = TIM3;
    htim3.Init.Prescaler         = 72 - 1;      // 72MHz / 72 = 1MHz
    htim3.Init.CounterMode       = TIM_COUNTERMODE_UP;
    htim3.Init.Period            = 20000 - 1;    // 1MHz / 20000 = 50Hz (舵机标准)
    htim3.Init.ClockDivision     = TIM_CLOCKDIVISION_DIV1;
    htim3.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
    HAL_TIM_PWM_Init(&htim3);

    sConfigOC.OCMode     = TIM_OCMODE_PWM1;
    sConfigOC.Pulse      = 1500;   // 初始脉宽 1500us (舵机中位)
    sConfigOC.OCPolarity  = TIM_OCPOLARITY_HIGH;
    sConfigOC.OCFastMode  = TIM_OCFAST_DISABLE;
    HAL_TIM_PWM_ConfigChannel(&htim3, &sConfigOC, TIM_CHANNEL_1);
}

/**
 * @brief 设置舵机角度 (0~180度)
 * @param angle: 目标角度
 *
 * 舵机脉宽范围: 500us ~ 2500us 对应 0° ~ 180°
 */
void Servo_SetAngle(uint16_t angle)
{
    /* 角度映射到脉宽: 500 + (angle / 180) * 2000 */
    uint16_t pulse = 500 + (uint16_t)((uint32_t)angle * 2000 / 180);
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, pulse);
}
```

### 3.4 寄存器级 PWM 配置

```c
/**
 * @brief 寄存器方式配置 TIM3 CH1 PWM
 * 假设已开启 TIM3 时钟和 GPIO 时钟
 */
void PWM_Init_Register(void)
{
    /* GPIO: PA6 复用推挽输出 */
    GPIOA->CRL &= ~(0xF << 24);   // 清除 PA6 配置
    GPIOA->CRL |=  (0xB << 24);   // 复用推挽, 50MHz

    /* 预分频: 72MHz / 72 = 1MHz */
    TIM3->PSC = 72 - 1;

    /* 自动重装载: 1MHz / 20000 = 50Hz */
    TIM3->ARR = 20000 - 1;

    /* 通道1: PWM模式1, 预装载使能 */
    TIM3->CCMR1 &= ~TIM_CCMR1_OC1M;
    TIM3->CCMR1 |=  (6 << 4);         // PWM mode 1
    TIM3->CCMR1 |=  TIM_CCMR1_OC1PE;  // 预装载

    /* 初始占空比: 1500us (舵机中位) */
    TIM3->CCR1 = 1500;

    /* 使能通道1输出、使能计数器 */
    TIM3->CCER |= TIM_CCER_CC1E;
    TIM3->CR1  |= TIM_CR1_ARPE | TIM_CR1_CEN;
}
```

## 4 输入捕获

### 4.1 输入捕获原理

输入捕获用于测量外部信号的频率和脉宽：

```
信号输入:  ──┐     ┌──────────┐     ┌──
             └─────┘          └─────┘

捕获事件:  ↑                 ↑
           CCR1=1000         CCR1=5000
           (第一次捕获)       (第二次捕获)

脉宽/周期 = (5000 - 1000) / CK_CNT
```

### 4.2 输入捕获代码

```c
/**
 * @brief 输入捕获测量 PWM 频率
 * 使用 TIM2 CH1 (PA0)
 */
volatile uint32_t capture_value = 0;
volatile uint8_t  capture_flag  = 0;

void HAL_TIM_IC_CaptureCallback(TIM_HandleTypeDef *htim)
{
    static uint32_t last_capture = 0;

    if (htim->Channel == HAL_TIM_ACTIVE_CHANNEL_1)
    {
        uint32_t current = HAL_TIM_ReadCapturedValue(htim, TIM_CHANNEL_1);

        if (current > last_capture)
            capture_value = current - last_capture;
        else
            capture_value = (0xFFFF - last_capture) + current + 1;

        last_capture = current;
        capture_flag = 1;
    }
}

/* 启动输入捕获 */
HAL_TIM_IC_Start_IT(&htim2, TIM_CHANNEL_1);

/* 计算频率 */
float frequency = (float)SystemCoreClock / ((htim2.Init.Prescaler + 1) * capture_value);
```

## 5 输出比较

### 5.1 输出比较模式

| 模式 | 行为 | 应用 |
|------|------|------|
| 冻结 | CNT=CCR 时无动作 | 基准定时 |
| 匹配置位 | CNT=CCR 时输出高 | 精确延时触发 |
| 匹配清零 | CNT=CCR 时输出低 | 脉冲生成 |
| 翻转 | CNT=CCR 时翻转输出 | 方波生成 |
| PWM1/2 | CNT 与 CCR 比较控制输出 | PWM 波形 |

```c
/* 输出比较：生成精确延时脉冲 */
void OC_DelayPulse(uint32_t delay_ticks)
{
    uint32_t target = __HAL_TIM_GET_COUNTER(&htim2) + delay_ticks;
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, target);
    HAL_TIM_OC_Start(&htim2, TIM_CHANNEL_1);
}
```

## 6 PWM 应用实例

### 6.1 LED 亮度渐变

```c
/**
 * @brief 呼吸灯效果
 * PWM 频率 1kHz, 分辨率 100 级
 */
void Breathing_LED(void)
{
    /* 渐亮 */
    for (uint16_t i = 0; i <= 100; i++) {
        __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, i * 10);
        HAL_Delay(20);
    }
    /* 渐暗 */
    for (uint16_t i = 100; i > 0; i--) {
        __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, i * 10);
        HAL_Delay(20);
    }
}
```

### 6.2 多通道 PWM 电机控制

```c
/**
 * @brief 四通道 ESC 电调控制
 * 标准 ESC 信号: 50Hz, 脉宽 1000~2000us
 */
typedef struct {
    TIM_HandleTypeDef *htim;
    uint32_t channel[4];
    uint16_t throttle[4];   // 1000~2000
} ESC_Controller_t;

void ESC_Init(ESC_Controller_t *esc)
{
    /* 初始化四通道 PWM, 50Hz */
    for (int i = 0; i < 4; i++) {
        __HAL_TIM_SET_COMPARE(esc->htim, esc->channel[i], 1000);
        HAL_TIM_PWM_Start(esc->htim, esc->channel[i]);
    }
}

/**
 * @brief 设置油门值
 * @param motor: 电机编号 0~3
 * @param us:    脉宽 1000~2000 us
 */
void ESC_SetThrottle(ESC_Controller_t *esc, uint8_t motor, uint16_t us)
{
    if (us < 1000) us = 1000;
    if (us > 2000) us = 2000;
    esc->throttle[motor] = us;
    __HAL_TIM_SET_COMPARE(esc->htim, esc->channel[motor], us);
}
```

## 7 无人机中的定时器应用

```mermaid
graph LR
    subgraph 定时器在飞控中的角色
        TIM1["TIM1 高级定时器<br/>互补PWM<br/>驱动无刷电机"]
        TIM2["TIM2 通用定时器<br/>输入捕获<br/>接收RC遥控信号"]
        TIM3["TIM3 通用定时器<br/>4路PWM<br/>ESC油门控制"]
        TIM4["TIM4 通用定时器<br/>定时中断<br/>1kHz控制环"]
        TIM5["TIM5 通用定时器<br/>编码器模式<br/>测量电机转速"]
    end
    FlightCtrl["飞控主循环"] --> TIM4
    TIM4 --> PID["PID 控制器"]
    PID --> TIM1
    PID --> TIM3
    TIM2 --> RC["遥控器解析"]
    RC --> FlightCtrl
```

### 7.1 飞控控制环定时

```c
/**
 * @brief 配置 TIM4 产生 1kHz 中断 (1ms 控制周期)
 */
void FlightCtrl_Timer_Init(void)
{
    htim4.Instance = TIM4;
    htim4.Init.Prescaler         = 72 - 1;   // 1 MHz
    htim4.Init.Period            = 1000 - 1;  // 1 kHz
    htim4.Init.CounterMode       = TIM_COUNTERMODE_UP;
    htim4.Init.ClockDivision     = TIM_CLOCKDIVISION_DIV1;
    HAL_TIM_Base_Init(&htim4);

    HAL_TIM_Base_Start_IT(&htim4);
}

/* 1kHz 中断回调 — 执行姿态控制 */
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM4)
    {
        /* 1. 读取 IMU 数据 */
        IMU_Read(&imu_data);

        /* 2. 姿态解算 */
        Attitude_Update(&attitude, &imu_data);

        /* 3. PID 计算 */
        PID_Calculate(&pid_roll,  attitude.roll,  target.roll);
        PID_Calculate(&pid_pitch, attitude.pitch, target.pitch);
        PID_Calculate(&pid_yaw,   attitude.yaw,   target.yaw);

        /* 4. 混控输出到电机 */
        Motor_MixAndOutput(pid_roll.output, pid_pitch.output, pid_yaw.output);
    }
}
```

## 8 定时器配置速查表

| 参数 | 公式 | 说明 |
|------|------|------|
| 定时时间 | T = (PSC+1)(ARR+1) / f_TIM | f_TIM 为定时器输入时钟 |
| PWM 频率 | f = f_TIM / ((PSC+1)(ARR+1)) | ARR 决定分辨率 |
| 占空比 | D = CCR / (ARR+1) x 100% | CCR 决定高电平比例 |
| 死区时间 | DT = DTG / f_TIM | 仅高级定时器 |

---

## 关键资源

- [STM32F4 参考手册 - 定时器章节](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [STM32 HAL PWM 官方例程](https://github.com/STMicroelectronics/STM32CubeF4/tree/master/Projects)
- [Servo Motor Control with STM32](https://github.com/STMicroelectronics/STM32CubeF4/tree/master/Projects/STM32F4-Discovery)

## 延伸阅读

- [04-02 ADC 模数转换](02-ADC模数转换.md) — ADC 触发可由定时器启动
- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — PWM DMA 传输
- [05-05 RTOS 项目实战](../05-RTOS实战/05-RTOS项目实战.md) — 飞控定时任务设计

## 思考题

1. 在 72 MHz 主频下，如何配置 TIM3 产生 1 kHz、分辨率 1000 级的 PWM 信号？给出 PSC 和 ARR 的值。
2. 为什么电机驱动通常使用中心对齐模式而不是向上计数模式？
3. 输入捕获测量脉宽时，如何处理定时器溢出的情况？

<details>
<summary>参考答案</summary>

1. 目标：f = 72MHz / ((PSC+1)(ARR+1)) = 1kHz，ARR+1 = 1000（分辨率）。解得 PSC+1 = 72，即 PSC=71，ARR=999。此时 CK_CNT = 1MHz，PWM 频率 = 1MHz/1000 = 1kHz，分辨率为 0.1%。

2. 中心对齐模式产生的 PWM 波形关于中心对称，上下计数各产生一次更新事件，对于三相电机驱动（SVPWM）可以减少电流谐波，降低电机噪声和发热。同时，中心对齐模式下 ADC 采样可以安排在计数器到达峰值时，此时电流纹波最小。

3. 处理定时器溢出的方法：（1）使用 32 位定时器（如 TIM2）避免溢出；（2）在溢出中断中维护一个溢出计数器，计算时考虑溢出次数：真实计数值 = 溢出次数 × (ARR+1) + 当前 CCR - 上次 CCR；（3）使用 HAL 库的 `__HAL_TIM_SET_CAPTUREPOLARITY` 切换边沿捕获，配合溢出标志判断。

</details>
