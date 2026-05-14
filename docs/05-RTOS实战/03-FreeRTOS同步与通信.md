# FreeRTOS 同步与通信

> 预计阅读：22 分钟 | 前置知识：FreeRTOS 任务管理、C 语言结构体

---

## 1 队列 (Queue)

### 1.1 队列概述

队列是 FreeRTOS 中最常用的 IPC 机制，用于任务间安全地传递数据。

```
生产者任务 ──► [数据] ──► 队列 ──► [数据] ──► 消费者任务
                 ┌───┬───┬───┬───┐
                 │ D3│ D2│ D1│ D0│  ← 环形缓冲区
                 └───┴───┴───┴───┘
                 写入→          ←读取
```

### 1.2 队列创建与使用

```c
/* 创建队列: 深度 10, 每个元素 4 字节 */
QueueHandle_t xSensorQueue;

void InitQueues(void)
{
    xSensorQueue = xQueueCreate(10, sizeof(SensorData_t));
    configASSERT(xSensorQueue != NULL);
}

/* 生产者: 发送数据到队列 */
void Task_Sensor(void *pvParameters)
{
    SensorData_t data;
    for (;;)
    {
        data.temperature = ReadTemperature();
        data.humidity    = ReadHumidity();
        data.timestamp   = xTaskGetTickCount();

        /* 发送到队列, 超时 100ms */
        if (xQueueSend(xSensorQueue, &data, pdMS_TO_TICKS(100)) != pdPASS)
        {
            printf("Queue full!\r\n");
        }
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

/* 消费者: 从队列接收数据 */
void Task_Display(void *pvParameters)
{
    SensorData_t data;
    for (;;)
    {
        /* 阻塞等待数据, 直到有数据或超时 */
        if (xQueueReceive(xSensorQueue, &data, pdMS_TO_TICKS(500)) == pdPASS)
        {
            LCD_Printf("T=%.1f H=%.1f", data.temperature, data.humidity);
        }
        else
        {
            LCD_Printf("No data timeout!");
        }
    }
}
```

### 1.3 队列 API 速查

| 函数 | 说明 | 可在中断中调用 |
|------|------|---------------|
| `xQueueCreate()` | 创建队列 | 否 |
| `xQueueSend()` | 发送到队列尾 | 否 |
| `xQueueSendToFront()` | 发送到队列头 | 否 |
| `xQueueSendFromISR()` | 中断中发送 | 是 |
| `xQueueReceive()` | 接收并移除 | 否 |
| `xQueuePeek()` | 查看但不移除 | 否 |
| `xQueueReceiveFromISR()` | 中断中接收 | 是 |
| `uxQueueMessagesWaiting()` | 查询消息数 | 否 |
| `xQueueReset()` | 重置队列 | 否 |

### 1.4 队列传输结构体

```c
/**
 * @brief 传感器数据结构体 (通过队列传输)
 */
typedef struct {
    uint32_t timestamp;
    float    temperature;
    float    humidity;
    float    pressure;
    uint8_t  sensor_id;
} SensorData_t;

/**
 * @brief 命令结构体 (用于任务控制)
 */
typedef struct {
    uint8_t  cmd_type;     // 命令类型
    uint16_t param1;       // 参数1
    uint16_t param2;       // 参数2
} Command_t;

QueueHandle_t xCmdQueue;
xcmdQueue = xQueueCreate(5, sizeof(Command_t));
```

## 2 信号量 (Semaphore)

### 2.1 信号量类型

| 类型 | 计数值 | 典型应用 |
|------|--------|---------|
| 二值信号量 | 0 或 1 | 任务同步 (事件通知) |
| 计数信号量 | 0~N | 资源管理 (如缓冲区数量) |
| 互斥锁 (Mutex) | 0 或 1 | 共享资源保护 |

### 2.2 二值信号量 — 任务同步

```c
SemaphoreHandle_t xBinarySemaphore;

/**
 * @brief 中断触发 → 通知任务处理
 */
void EXTI0_IRQHandler(void)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    /* 释放信号量, 通知等待的任务 */
    xSemaphoreGiveFromISR(xBinarySemaphore, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

/**
 * @brief 等待信号量的任务
 */
void Task_ButtonHandler(void *pvParameters)
{
    xBinarySemaphore = xSemaphoreCreateBinary();

    for (;;)
    {
        /* 阻塞等待信号量 */
        if (xSemaphoreTake(xBinarySemaphore, portMAX_DELAY) == pdTRUE)
        {
            /* 按钮按下, 执行处理 */
            HandleButtonPress();
        }
    }
}
```

### 2.3 计数信号量 — 资源管理

```c
SemaphoreHandle_t xCountingSemaphore;

/**
 * @brief 管理 N 个相同的资源 (如 DMA 缓冲区)
 */
void InitResourcePool(void)
{
    /* 创建计数信号量: 最大 4, 初始 4 */
    xCountingSemaphore = xSemaphoreCreateCounting(4, 4);
}

void Task_Producer(void *pvParameters)
{
    for (;;)
    {
        /* 获取资源 (减少计数) */
        if (xSemaphoreTake(xCountingSemaphore, pdMS_TO_TICKS(100)) == pdTRUE)
        {
            /* 使用资源 */
            UseBuffer();
        }
        else
        {
            printf("No free buffer!\r\n");
        }
    }
}

void Task_Consumer(void *pvParameters)
{
    for (;;)
    {
        ProcessBuffer();

        /* 释放资源 (增加计数) */
        xSemaphoreGive(xCountingSemaphore);
    }
}
```

### 2.4 互斥锁 — 共享资源保护

```c
SemaphoreHandle_t xMutex;

/**
 * @brief 保护共享 UART 资源
 */
void InitMutex(void)
{
    xMutex = xSemaphoreCreateMutex();
}

void Task_A(void *pvParameters)
{
    for (;;)
    {
        /* 获取互斥锁 */
        if (xSemaphoreTake(xMutex, pdMS_TO_TICKS(1000)) == pdTRUE)
        {
            /* 独占访问 UART */
            printf("Task A: data = %d\r\n", GetData());
            HAL_Delay(10);

            /* 释放互斥锁 */
            xSemaphoreGive(xMutex);
        }
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

void Task_B(void *pvParameters)
{
    for (;;)
    {
        if (xSemaphoreTake(xMutex, pdMS_TO_TICKS(1000)) == pdTRUE)
        {
            printf("Task B: status = %d\r\n", GetStatus());
            HAL_Delay(5);

            xSemaphoreGive(xMutex);
        }
        vTaskDelay(pdMS_TO_TICKS(150));
    }
}
```

## 3 软件定时器

### 3.1 定时器创建与使用

```c
TimerHandle_t xHeartbeatTimer;
TimerHandle_t xLedTimer;

/**
 * @brief 定时器回调函数 (在定时器任务中执行, 非中断!)
 */
void HeartbeatTimerCallback(TimerHandle_t xTimer)
{
    /* 每秒发送一次心跳 */
    SendHeartbeat();
}

void LedTimerCallback(TimerHandle_t xTimer)
{
    HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
}

/**
 * @brief 创建并启动软件定时器
 */
void InitTimers(void)
{
    /* 心跳定时器: 周期 1000ms, 自动重载 */
    xHeartbeatTimer = xTimerCreate(
        "Heartbeat",
        pdMS_TO_TICKS(1000),
        pdTRUE,              // 自动重载
        NULL,
        HeartbeatTimerCallback
    );
    xTimerStart(xHeartbeatTimer, 0);

    /* LED 定时器: 周期 250ms */
    xLedTimer = xTimerCreate(
        "LED_Blink",
        pdMS_TO_TICKS(250),
        pdTRUE,
        (void *)1,           // 传入 ID
        LedTimerCallback
    );
    xTimerStart(xLedTimer, 0);
}

/* 动态修改定时器周期 */
void ChangeBlinkRate(uint32_t new_period_ms)
{
    xTimerChangePeriod(xLedTimer, pdMS_TO_TICKS(new_period_ms), 0);
}
```

## 4 任务通知 (Task Notification)

### 4.1 任务通知概述

任务通知是轻量级的 IPC 机制，每个任务有一个 32-bit 通知值，比队列和信号量更快、更省内存。

```
性能对比:
  队列发送/接收:  ~1.2 us (有额外内存开销)
  信号量:         ~0.8 us
  任务通知:       ~0.3 us (最快!)
```

### 4.2 任务通知用法

```c
TaskHandle_t xTaskToNotify;

/**
 * @brief 用作二值信号量 (事件通知)
 */
void Task_WaitEvent(void *pvParameters)
{
    xTaskToNotify = xTaskGetCurrentTaskHandle();

    for (;;)
    {
        /* 等待通知 (阻塞) */
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);  // pdTRUE: 清零模式
        printf("Event received!\r\n");
    }
}

/* 从中断中发送通知 */
void USART1_IRQHandler(void)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    vTaskNotifyGiveFromISR(xTaskToNotify, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

/**
 * @brief 用作计数器 (累加模式)
 */
void Task_Counter(void *pvParameters)
{
    for (;;)
    {
        uint32_t count = ulTaskNotifyTake(pdFALSE, portMAX_DELAY);
        printf("Event count: %lu\r\n", count);
    }
}

/**
 * @brief 传递具体数值
 */
void Task_ReceiveValue(void *pvParameters)
{
    uint32_t received_value;
    for (;;)
    {
        xTaskNotifyWait(0, 0xFFFFFFFF, &received_value, portMAX_DELAY);
        printf("Received value: %lu\r\n", received_value);
    }
}

/* 发送数值到任务 */
void SendValueToTask(uint32_t value)
{
    xTaskNotify(xTaskToNotify, value, eSetValueWithOverwrite);
}
```

### 4.3 通知模式对比

| 模式 | 函数 | 行为 |
|------|------|------|
| Give/Take | `vTaskNotifyGive()` / `ulTaskNotifyTake()` | 类似二值/计数信号量 |
| 直接值 | `xTaskNotify()` / `xTaskNotifyWait()` | 传递 32-bit 数值 |
| 位设置 | `xTaskNotify()` with `eSetBits` | 设置特定位 (事件标志) |

## 5 事件标志组 (Event Group)

```c
EventGroupHandle_t xEventGroup;

#define EVT_SENSOR_READY  (1 << 0)
#define EVT_GPS_READY     (1 << 1)
#define EVT_ALL_READY     (EVT_SENSOR_READY | EVT_GPS_READY)

/**
 * @brief 等待多个事件同时发生
 */
void Task_Fusion(void *pvParameters)
{
    for (;;)
    {
        /* 等待所有事件 (AND) */
        EventBits_t bits = xEventGroupWaitBits(
            xEventGroup,
            EVT_ALL_READY,
            pdTRUE,         // 清除匹配的位
            pdTRUE,         // 等待所有位 (AND)
            portMAX_DELAY
        );

        /* 传感器和 GPS 都就绪, 执行融合 */
        SensorFusion_Execute();
    }
}

/* 设置事件位 */
void Task_Sensor(void *pvParameters)
{
    for (;;)
    {
        ReadSensorData();
        xEventGroupSetBits(xEventGroup, EVT_SENSOR_READY);
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

## 6 IPC 机制选择指南

```mermaid
flowchart TD
    START["需要任务间通信?"] --> Q1{传递数据?}
    Q1 -->|是| Q2{数据量?}
    Q2 -->|少量定长| QUEUE["使用队列\nxQueueSend/Receive"]
    Q2 -->|大数据指针| PTR["队列传指针\n注意生命周期"]
    Q1 -->|否| Q3{同步/通知?}
    Q3 -->|事件通知| SEM["二值信号量\n或任务通知"]
    Q3 -->|资源计数| CNT["计数信号量\nxSemaphoreCreateCounting"]
    Q3 -->|互斥访问| MUTEX["互斥锁\n优先级继承"]
    Q3 -->|多事件组合| EVT["事件标志组\nxEventGroupWaitBits"]
```

---

## 关键资源

- [FreeRTOS 队列 API](https://www.freertos.org/a00118.html)
- [FreeRTOS 信号量](https://www.freertos.org/Inter-Process-Communication.html)
- [FreeRTOS 任务通知](https://www.freertos.org/RTOS-task-notifications.html)

## 延伸阅读

- [05-02 FreeRTOS 任务管理](02-FreeRTOS任务管理.md) — 任务创建与调度
- [05-04 RT-Thread 快速入门](04-RT-Thread快速入门.md) — RT-Thread IPC 对比
- [05-05 RTOS 项目实战](05-RTOS项目实战.md) — IPC 在项目中的应用

## 思考题

1. 为什么互斥锁 (Mutex) 支持优先级继承，而二值信号量不支持？在什么场景下优先级继承是必要的？
2. 任务通知比队列快，但不能替代队列。为什么？任务通知有什么限制？
3. 在生产者-消费者模型中，如果队列满时生产者继续发送，会发生什么？如何处理这种情况？

<details>
<summary>参考答案</summary>

1. 互斥锁用于保护共享资源，可能发生优先级反转：高优先级任务等待低优先级任务释放锁，而低优先级任务被中优先级任务抢占。优先级继承临时提升低优先级任务的优先级，使其尽快完成并释放锁。二值信号量用于任务同步（事件通知），不涉及资源共享，不需要优先级继承。

2. 任务通知的限制：（1）每个任务只有一个 32-bit 通知值，只能通知一个任务；（2）不能传递任意长度的数据；（3）如果通知已发出但任务还未等待，通知会被覆盖（取决于模式）。队列可以有多个消费者、传递任意大小数据、有深度缓冲。

3. 队列满时，`xQueueSend()` 会阻塞（如果指定了超时），直到队列有空间或超时。如果不设置超时（portMAX_DELAY），任务会一直阻塞。处理方式：（1）检查返回值 pdPASS/pdFAIL；（2）增大队列深度；（3）降低生产速率；（4）使用覆盖模式 `xQueueOverwrite()`（仅限深度为 1 的队列）。

</details>
