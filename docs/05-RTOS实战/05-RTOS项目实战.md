# RTOS 项目实战

> 预计阅读：25 分钟 | 前置知识：FreeRTOS 任务管理、同步与通信

---

## 1 项目概述

### 1.1 项目目标

设计一个基于 FreeRTOS 的多任务传感器监控系统：

```
功能需求:
  1. 读取温湿度传感器 (DHT11/I2C)
  2. 读取光照强度 (ADC)
  3. OLED 显示实时数据
  4. 超限报警 (蜂鸣器)
  5. 串口数据上报
  6. 按键控制显示切换
```

### 1.2 系统架构

```mermaid
graph TD
    subgraph 硬件层
        DHT["DHT11\n温湿度"]
        LDR["光敏电阻\nADC"]
        OLED["OLED 0.96'\nI2C"]
        BUZZ["蜂鸣器\nGPIO"]
        KEY["按键\nGPIO"]
        UART["串口\nUART1"]
    end

    subgraph RTOS 任务层
        T_DHT["Task_DHT\n读取温湿度\n1Hz\n优先级3"]
        T_ADC["Task_ADC\n读取光照\n10Hz\n优先级3"]
        T_DISP["Task_Display\nOLED刷新\n5Hz\n优先级2"]
        T_ALARM["Task_Alarm\n超限报警\n事件驱动\n优先级4"]
        T_UART["Task_UART\n数据上报\n1Hz\n优先级1"]
        T_KEY["Task_Key\n按键扫描\n20Hz\n优先级2"]
    end

    DHT --> T_DHT
    LDR --> T_ADC
    T_DHT -->|"队列"| T_DISP
    T_ADC -->|"队列"| T_DISP
    T_DHT -->|"队列"| T_ALARM
    T_ADC -->|"队列"| T_ALARM
    T_DHT -->|"队列"| T_UART
    T_KEY -->|"通知"| T_DISP
    T_ALARM --> BUZZ
    T_DISP --> OLED
    T_UART --> UART
```

## 2 任务分解设计

### 2.1 任务清单

| 任务 | 功能 | 周期 | 优先级 | 栈大小 | IPC |
|------|------|------|--------|--------|-----|
| Task_DHT | 读取 DHT11 温湿度 | 1s | 3 | 256 | 队列发送 |
| Task_ADC | 读取光照 ADC | 100ms | 3 | 256 | 队列发送 |
| Task_Display | OLED 显示数据 | 200ms | 2 | 512 | 队列接收 |
| Task_Alarm | 超限报警 | 事件驱动 | 4 | 256 | 队列接收 |
| Task_UART | 串口数据上报 | 1s | 1 | 256 | 队列接收 |
| Task_Key | 按键扫描 | 50ms | 2 | 128 | 任务通知 |

### 2.2 数据结构设计

```c
/**
 * @brief 传感器数据结构
 */
typedef struct {
    uint32_t timestamp;      // 系统 tick
    float    temperature;    // 温度 (°C)
    float    humidity;       // 湿度 (%)
    uint16_t light;          // 光照 ADC 值 (0~4095)
    uint8_t  valid;          // 数据有效标志
} SensorData_t;

/**
 * @brief 报警条件
 */
typedef struct {
    float temp_high;         // 温度上限
    float temp_low;          // 温度下限
    float humi_high;         // 湿度上限
    float humi_low;          // 湿度下限
    uint16_t light_low;      // 光照下限
} AlarmThreshold_t;

/**
 * @brief 报警事件
 */
typedef struct {
    uint8_t type;            // 报警类型
    char    message[32];     // 报警信息
} AlarmEvent_t;

/* 全局数据 */
SensorData_t     g_sensor_data;
AlarmThreshold_t g_threshold = { 35.0, 5.0, 80.0, 20.0, 500 };
```

## 3 IPC 设计

### 3.1 队列与信号量规划

```c
/* 队列: 传感器数据 → 显示/报警/串口 */
QueueHandle_t xSensorQueue;    // 深度 5, sizeof(SensorData_t)

/* 队列: 报警事件 */
QueueHandle_t xAlarmQueue;     // 深度 3, sizeof(AlarmEvent_t)

/* 任务通知: 按键 → 显示任务 */
TaskHandle_t  xDisplayTaskHandle;

/**
 * @brief 创建所有 IPC 对象
 */
void IPC_Init(void)
{
    xSensorQueue = xQueueCreate(5, sizeof(SensorData_t));
    xAlarmQueue  = xQueueCreate(3, sizeof(AlarmEvent_t));

    configASSERT(xSensorQueue != NULL);
    configASSERT(xAlarmQueue != NULL);
}
```

## 4 任务实现

### 4.1 DHT11 读取任务

```c
/**
 * @brief DHT11 温湿度读取任务
 * 1秒读取一次, 数据发送到传感器队列
 */
void Task_DHT11(void *pvParameters)
{
    (void)pvParameters;
    SensorData_t data;
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
    {
        /* 读取 DHT11 */
        if (DHT11_Read(&data.temperature, &data.humidity) == DHT11_OK)
        {
            data.timestamp = xTaskGetTickCount();
            data.valid = 1;

            /* 更新全局数据 (用互斥锁保护) */
            taskENTER_CRITICAL();
            g_sensor_data.temperature = data.temperature;
            g_sensor_data.humidity    = data.humidity;
            taskEXIT_CRITICAL();

            /* 发送到队列 */
            xQueueSend(xSensorQueue, &data, 0);
        }
        else
        {
            data.valid = 0;
            printf("DHT11 read error!\r\n");
        }

        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(1000));
    }
}
```

### 4.2 ADC 光照读取任务

```c
/**
 * @brief ADC 光照读取任务
 * 100ms 读取一次, 16次平均
 */
void Task_ADC(void *pvParameters)
{
    (void)pvParameters;
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
{
        uint32_t sum = 0;
        for (int i = 0; i < 16; i++) {
            sum += ADC_Read();
        }
        uint16_t light = sum / 16;

        /* 更新全局数据 */
        taskENTER_CRITICAL();
        g_sensor_data.light = light;
        taskEXIT_CRITICAL();

        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(100));
    }
}
```

### 4.3 OLED 显示任务

```c
/**
 * @brief OLED 显示任务
 * 从队列接收数据, 支持按键切换页面
 */
typedef enum {
    PAGE_REALTIME,   // 实时数据页
    PAGE_ALARM,      // 报警设置页
    PAGE_MAX
} DisplayPage_t;

void Task_Display(void *pvParameters)
{
    (void)pvParameters;
    SensorData_t data;
    DisplayPage_t current_page = PAGE_REALTIME;
    xDisplayTaskHandle = xTaskGetCurrentTaskHandle();

    for (;;)
    {
        /* 检查按键通知 */
        uint32_t notify = ulTaskNotifyTake(pdTRUE, 0);
        if (notify > 0) {
            current_page = (current_page + 1) % PAGE_MAX;
            OLED_Clear();
        }

        /* 从队列获取数据 (非阻塞) */
        if (xQueueReceive(xSensorQueue, &data, 0) == pdPASS)
        {
            /* 更新显示 */
            switch (current_page)
            {
            case PAGE_REALTIME:
                OLED_Printf(0, 0, "Temp: %.1f C  ", data.temperature);
                OLED_Printf(0, 2, "Humi: %.1f %%  ", data.humidity);
                OLED_Printf(0, 4, "Light: %d    ", data.light);
                break;

            case PAGE_ALARM:
                OLED_Printf(0, 0, "Alarm Thresholds:");
                OLED_Printf(0, 2, "T: %.0f~%.0f C", g_threshold.temp_low, g_threshold.temp_high);
                OLED_Printf(0, 4, "H: %.0f~%.0f %%", g_threshold.humi_low, g_threshold.humi_high);
                break;
            }

            /* 状态栏 */
            OLED_Printf(0, 6, "Uptime: %lu s", xTaskGetTickCount() / 1000);
        }

        vTaskDelay(pdMS_TO_TICKS(200));
    }
}
```

### 4.4 报警任务

```c
/**
 * @brief 报警任务
 * 检查传感器数据, 超限时触发报警
 */
void Task_Alarm(void *pvParameters)
{
    (void)pvParameters;
    SensorData_t data;
    AlarmEvent_t alarm;
    uint32_t last_alarm_tick = 0;

    for (;;)
    {
        if (xQueueReceive(xSensorQueue, &data, portMAX_DELAY) == pdPASS)
        {
            /* 温度报警 */
            if (data.temperature > g_threshold.temp_high) {
                snprintf(alarm.message, sizeof(alarm.message),
                         "TEMP HIGH: %.1fC", data.temperature);
                alarm.type = 1;

                /* 限制报警频率: 至少 5 秒间隔 */
                if (xTaskGetTickCount() - last_alarm_tick > pdMS_TO_TICKS(5000))
                {
                    xQueueSend(xAlarmQueue, &alarm, 0);
                    last_alarm_tick = xTaskGetTickCount();
                }
            }

            /* 湿度报警 */
            if (data.humidity > g_threshold.humi_high) {
                snprintf(alarm.message, sizeof(alarm.message),
                         "HUMI HIGH: %.1f%%", data.humidity);
                alarm.type = 2;
                xQueueSend(xAlarmQueue, &alarm, 0);
            }

            /* 光照报警 */
            if (data.light < g_threshold.light_low && data.valid) {
                snprintf(alarm.message, sizeof(alarm.message),
                         "LIGHT LOW: %d", data.light);
                alarm.type = 3;
                xQueueSend(xAlarmQueue, &alarm, 0);
            }
        }
    }
}
```

### 4.5 串口上报任务

```c
/**
 * @brief 串口数据上报任务
 * JSON 格式, 1秒一次
 */
void Task_UART(void *pvParameters)
{
    (void)pvParameters;
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
    {
        /* 读取全局数据 */
        taskENTER_CRITICAL();
        SensorData_t data = g_sensor_data;
        taskEXIT_CRITICAL();

        /* JSON 格式上报 */
        printf("{\"t\":%.1f,\"h\":%.1f,\"l\":%d,\"ts\":%lu}\r\n",
               data.temperature, data.humidity, data.light, data.timestamp);

        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(1000));
    }
}
```

### 4.6 按键扫描任务

```c
/**
 * @brief 按键扫描任务
 * 检测按键按下, 通知显示任务切换页面
 */
void Task_Key(void *pvParameters)
{
    (void)pvParameters;
    uint8_t key_state = 0;
    uint8_t last_state = 0;

    for (;;)
    {
        key_state = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);

        /* 下降沿检测 (按下) */
        if (key_state == GPIO_PIN_SET && last_state == GPIO_PIN_RESET)
        {
            vTaskDelay(pdMS_TO_TICKS(20));  // 消抖
            if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET)
            {
                /* 通知显示任务切换页面 */
                xTaskNotifyGive(xDisplayTaskHandle);
            }
        }
        last_state = key_state;

        vTaskDelay(pdMS_TO_TICKS(50));
    }
}
```

## 5 主函数

```c
/**
 * @brief 系统入口
 */
int main(void)
{
    HAL_Init();
    SystemClock_Config();

    /* 外设初始化 */
    MX_GPIO_Init();
    MX_USART1_UART_Init();
    MX_I2C1_Init();
    MX_ADC1_Init();
    OLED_Init();
    DHT11_Init();

    /* IPC 初始化 */
    IPC_Init();

    /* 创建任务 */
    xTaskCreate(Task_DHT11,   "DHT11",   256, NULL, 3, NULL);
    xTaskCreate(Task_ADC,     "ADC",     256, NULL, 3, NULL);
    xTaskCreate(Task_Display, "Display", 512, NULL, 2, &xDisplayTaskHandle);
    xTaskCreate(Task_Alarm,   "Alarm",   256, NULL, 4, NULL);
    xTaskCreate(Task_UART,    "UART",    256, NULL, 1, NULL);
    xTaskCreate(Task_Key,     "Key",     128, NULL, 2, NULL);

    /* 启动调度器 */
    vTaskStartScheduler();

    /* 不应到达这里 */
    while (1) {}
}
```

## 6 无人机飞控任务架构

```mermaid
graph TD
    subgraph 飞控 RTOS 任务架构
        SCHED["FreeRTOS 调度器"]

        T_IMU["IMU 采集任务\n1kHz\n优先级: 6 (最高)\n栈: 256 words"]
        T_PID["PID 控制任务\n1kHz\n优先级: 5\n栈: 256 words"]
        T_GPS["GPS 解析任务\n10Hz\n优先级: 3\n栈: 512 words"]
        T_RC["遥控接收任务\n50Hz\n优先级: 4\n栈: 256 words"]
        T_TELEM["遥测发送任务\n5Hz\n优先级: 2\n栈: 256 words"]
        T_LOG["数据记录任务\n10Hz\n优先级: 1\n栈: 256 words"]
        T_FAIL["故障检测任务\n10Hz\n优先级: 5\n栈: 256 words"]
    end

    SCHED --> T_IMU
    SCHED --> T_PID
    SCHED --> T_GPS
    SCHED --> T_RC
    SCHED --> T_TELEM
    SCHED --> T_LOG
    SCHED --> T_FAIL

    T_IMU -->|"队列: 姿态数据"| T_PID
    T_RC -->|"队列: 遥控输入"| T_PID
    T_PID -->|"队列: 电机输出"| T_LOG
    T_GPS -->|"信号量: GPS 就绪"| T_PID
    T_FAIL -->|"通知: 故障检测"| T_PID
```

### 6.1 飞控任务优先级设计原则

| 原则 | 说明 |
|------|------|
| IMU 最高 | 传感器采样不能丢失，否则姿态估计发散 |
| PID 次高 | 控制回路必须实时，延迟会导致不稳定 |
| 故障检测同级 | 需要及时检测故障并触发保护 |
| 遥控中等 | 遥控输入需要及时响应，但可以容忍少量延迟 |
| GPS 较低 | GPS 更新慢 (10Hz)，解析可以延迟 |
| 遥测/日志最低 | 非实时任务，可以被其他任务抢占 |

## 7 调试技巧

### 7.1 栈使用监控

```c
/**
 * @brief 定期打印各任务栈使用情况
 */
void Debug_PrintStackUsage(void)
{
    TaskStatus_t task_status[10];
    uint32_t total_runtime;
    uint8_t num_tasks = uxTaskGetSystemState(task_status, 10, &total_runtime);

    printf("\r\n=== Task Stack Usage ===\r\n");
    printf("%-12s %-8s %-8s\r\n", "Task", "Stack", "MinFree");
    printf("------------------------------\r\n");

    for (uint8_t i = 0; i < num_tasks; i++) {
        printf("%-12s %-8d %-8d\r\n",
               task_status[i].pcTaskName,
               task_status[i].usStackHighWaterMark,
               task_status[i].usStackHighWaterMark * 4);  // bytes
    }
}
```

### 7.2 CPU 使用率监控

```c
/* FreeRTOSConfig.h 中启用:
   #define configGENERATE_RUN_TIME_STATS 1
   #define configUSE_TRACE_FACILITY 1
*/

void Debug_PrintCPUUsage(void)
{
    char buf[512];
    vTaskGetRunTimeStats(buf);
    printf("\r\n=== CPU Usage ===\r\n");
    printf("%s\r\n", buf);
}
```

---

## 关键资源

- [FreeRTOS 项目示例](https://github.com/FreeRTOS/FreeRTOS)
- [STM32 FreeRTOS 模板](https://github.com/STMicroelectronics/STM32CubeF1)
- [DHT11 驱动库](https://github.com/AidenDeng/dht11)

## 延伸阅读

- [05-01 RTOS 入门概念](01-RTOS入门概念.md) — RTOS 基础
- [05-02 FreeRTOS 任务管理](02-FreeRTOS任务管理.md) — 任务 API
- [05-03 FreeRTOS 同步与通信](03-FreeRTOS同步与通信.md) — IPC 机制
- [04-05 I2C 协议与传感器](../04-STM32外设驱动/05-I2C协议与传感器.md) — 传感器驱动

## 思考题

1. 在传感器监控系统中，为什么 Task_DHT11 和 Task_ADC 的优先级比 Task_Display 高？如果反过来会有什么问题？
2. 报警任务使用 5 秒间隔限制报警频率，这是为了什么？如果不做限制会怎样？
3. 如果要增加一个 SD 卡数据记录任务，应该如何设计它的优先级和 IPC 机制？

<details>
<summary>参考答案</summary>

1. 传感器读取任务优先级高是因为：（1）传感器数据有实时性要求，DHT11 的时序严格，读取过程不能被打断太久；（2）数据产生速率固定，错过读取窗口会丢失数据。显示任务优先级较低是因为 OLED 刷新不紧急，延迟几毫秒用户无感知。如果反转，高优先级的显示任务可能在传感器读取过程中抢占 CPU，导致 DHT11 时序错误。

2. 5 秒间隔限制是为了：（1）避免报警队列溢出，如果每次检测都报警，队列很快满；（2）避免蜂鸣器持续响，用户体验差；（3）减少 CPU 和 I/O 开销。不做限制会导致：队列满时丢失报警事件、蜂鸣器持续鸣叫、串口输出大量重复信息。

3. SD 卡记录任务设计：优先级设为 1（最低），因为数据记录非实时，可以延迟。IPC 使用队列接收传感器数据，队列深度可设为 10-20（SD 卡写入较慢，需要较大缓冲）。栈大小 512 words（FATFS 需要较多栈空间）。使用 DMA 方式写入 SD 卡以减少 CPU 占用。

</details>
