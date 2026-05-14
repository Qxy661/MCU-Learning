# FreeRTOS 任务管理

> 预计阅读：20 分钟 | 前置知识：RTOS 概念、STM32 HAL 基础

---

## 1 FreeRTOS 集成

### 1.1 CubeMX 配置

```
1. Pinout & Configuration:
   - SYS → Debug: Serial Wire
   - SYS → Timebase Source: TIM1 (避免与 FreeRTOS 冲突)
   - Middleware → FREERTOS → Interface: CMSIS_V2

2. Task and Queues:
   - 添加任务: Task_LED, Task_Sensor, Task_Comm
   - 配置栈大小、优先级

3. 生成代码
```

### 1.2 FreeRTOS 配置 (FreeRTOSConfig.h)

```c
/* 关键配置项 */
#define configUSE_PREEMPTION            1       // 抢占式调度
#define configCPU_CLOCK_HZ              72000000
#define configTICK_RATE_HZ              1000    // 1ms tick
#define configMAX_PRIORITIES            8       // 8级优先级
#define configMINIMAL_STACK_SIZE        128     // 最小栈 128 words
#define configTOTAL_HEAP_SIZE           (10*1024) // 10KB 堆
#define configMAX_TASK_NAME_LEN         16
#define configUSE_MUTEXES               1       // 使能互斥锁
#define configUSE_COUNTING_SEMAPHORES   1       // 使能计数信号量
#define configUSE_QUEUE_SETS            0
#define configUSE_TASK_NOTIFICATIONS    1       // 使能任务通知
#define configCHECK_FOR_STACK_OVERFLOW  2       // 栈溢出检测
```

## 2 任务创建

### 2.1 动态创建任务

```c
/**
 * @brief 创建 LED 闪烁任务
 */
TaskHandle_t xTaskLED_Handle;

void Task_LED(void *pvParameters)
{
    (void)pvParameters;  // 避免编译警告

    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        vTaskDelay(pdMS_TO_TICKS(500));  // 延时 500ms
    }
}

/* 在 main() 中创建任务 */
void AppTaskCreate(void)
{
    BaseType_t ret = xTaskCreate(
        Task_LED,              // 任务函数
        "LED_Task",            // 任务名称
        128,                   // 栈大小 (words)
        NULL,                  // 任务参数
        2,                     // 优先级
        &xTaskLED_Handle       // 任务句柄
    );

    if (ret != pdPASS) {
        printf("Failed to create LED task!\r\n");
    }

    vTaskStartScheduler();  // 启动调度器
}
```

### 2.2 静态创建任务

```c
/* 静态分配: 不使用堆, 适合安全关键系统 */
StaticTask_t xTaskLED_Buffer;
StackType_t  xTaskLED_Stack[128];

void AppTaskCreateStatic(void)
{
    TaskHandle_t handle = xTaskCreateStatic(
        Task_LED,
        "LED_Task",
        128,
        NULL,
        2,
        xTaskLED_Stack,
        &xTaskLED_Buffer
    );

    configASSERT(handle != NULL);
    vTaskStartScheduler();
}
```

### 2.3 任务参数传递

```c
/**
 * @brief 通过参数创建多个相似任务
 */
typedef struct {
    GPIO_TypeDef *port;
    uint16_t      pin;
    uint32_t      delay_ms;
} LED_Config_t;

LED_Config_t led1_cfg = { GPIOC, GPIO_PIN_13, 500 };
LED_Config_t led2_cfg = { GPIOA, GPIO_PIN_5,  300 };

void Task_LED_Param(void *pvParameters)
{
    LED_Config_t *cfg = (LED_Config_t *)pvParameters;

    for (;;)
    {
        HAL_GPIO_TogglePin(cfg->port, cfg->pin);
        vTaskDelay(pdMS_TO_TICKS(cfg->delay_ms));
    }
}

/* 创建两个 LED 任务 */
xTaskCreate(Task_LED_Param, "LED1", 128, &led1_cfg, 2, NULL);
xTaskCreate(Task_LED_Param, "LED2", 128, &led2_cfg, 2, NULL);
```

## 3 任务状态管理

### 3.1 挂起与恢复

```c
TaskHandle_t xTaskSensor_Handle;

/* 挂起任务 */
void SuspendSensorTask(void)
{
    vTaskSuspend(xTaskSensor_Handle);
    printf("Sensor task suspended\r\n");
}

/* 恢复任务 */
void ResumeSensorTask(void)
{
    vTaskResume(xTaskSensor_Handle);
    printf("Sensor task resumed\r\n");
}

/* 从中断中恢复任务 */
void EXTI0_IRQHandler(void)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    vTaskResumeFromISR(xTaskSensor_Handle);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

### 3.2 任务删除

```c
void Task_Temporal(void *pvParameters)
{
    /* 执行一次性任务 */
    DoOneTimeWork();

    /* 任务完成后删除自己 */
    vTaskDelete(NULL);  // NULL 表示删除自己
}

/* 删除其他任务 */
void KillTask(TaskHandle_t xTask)
{
    if (xTask != NULL) {
        vTaskDelete(xTask);
    }
}
```

### 3.3 任务信息查询

```c
/**
 * @brief 打印所有任务状态
 * 需要 configUSE_TRACE_FACILITY = 1
 */
void PrintTaskStatus(void)
{
    char buf[512];
    vTaskList(buf);  // 生成任务列表
    printf("Name          State  Prio  Stack  Num\r\n");
    printf("----------------------------------------\r\n");
    printf("%s\r\n", buf);
}

/**
 * @brief 监控任务栈使用
 * @return 栈历史最小剩余值 (words)
 */
UBaseType_t CheckStackUsage(TaskHandle_t xTask)
{
    UBaseType_t min_free = uxTaskGetStackHighWaterMark(xTask);
    printf("Stack min free: %d words\r\n", min_free);
    return min_free;
}
```

## 4 任务优先级

### 4.1 优先级配置

```c
/* 优先级定义 */
#define PRIORITY_IDLE     (tskIDLE_PRIORITY)
#define PRIORITY_LOW      (PRIORITY_IDLE + 1)   // 1
#define PRIORITY_MEDIUM   (PRIORITY_IDLE + 2)   // 2
#define PRIORITY_HIGH     (PRIORITY_IDLE + 3)   // 3
#define PRIORITY_CRITICAL (PRIORITY_IDLE + 4)   // 4

/* 动态修改优先级 */
void ChangeTaskPriority(TaskHandle_t xTask, UBaseType_t newPriority)
{
    vTaskPrioritySet(xTask, newPriority);
}

/* 获取当前任务优先级 */
UBaseType_t GetCurrentPriority(void)
{
    return uxTaskPriorityGet(NULL);
}
```

### 4.2 优先级反转示例

```
优先级反转问题:

时间 →
高优先级任务:   ──等待──██████████ (被阻塞)
中优先级任务:   ████████████ (抢占了低优先级)
低优先级任务:   ██──被中优先级抢占──██ (持有资源)

问题: 高优先级任务等待低优先级任务释放资源,
      但低优先级任务被中优先级任务抢占, 导致高优先级任务等待更久

解决方案: 使用互斥锁 (Mutex), 它支持优先级继承
```

## 5 延时函数

### 5.1 延时方式对比

| 函数 | 行为 | CPU 占用 |
|------|------|---------|
| `vTaskDelay(n)` | 相对延时，释放 CPU | 无 |
| `vTaskDelayUntil(&tick, n)` | 绝对延时，周期精确 | 无 |
| `HAL_Delay(n)` | 轮询等待，阻塞 CPU | 100% |
| `for` 循环 | 空转等待 | 100% |

```c
/**
 * @brief 精确周期任务 (使用 vTaskDelayUntil)
 * 保证任务执行周期恒定, 不受任务执行时间影响
 */
void Task_100Hz(void *pvParameters)
{
    TickType_t xLastWakeTime = xTaskGetTickCount();

    for (;;)
    {
        /* 周期性工作 */
        ReadSensors();
        ProcessData();

        /* 精确 10ms 周期延时 */
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(10));
    }
}
```

## 6 多任务完整示例

### 6.1 三任务系统

```c
/**
 * @brief 完整的多任务系统示例
 * 任务1: LED 闪烁 (1Hz, 优先级 1)
 * 任务2: 传感器读取 (100Hz, 优先级 3)
 * 任务3: 数据显示 (10Hz, 优先级 2)
 */

/* === 任务1: LED === */
void Task_LED(void *pvParameters)
{
    (void)pvParameters;
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

/* === 任务2: 传感器 === */
TaskHandle_t xTaskSensor_Handle;
SensorData_t sensor_data;

void Task_Sensor(void *pvParameters)
{
    (void)pvParameters;
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
    {
        /* 读取传感器 */
        sensor_data.temperature = ReadTemperature();
        sensor_data.humidity    = ReadHumidity();
        sensor_data.timestamp   = xTaskGetTickCount();

        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(10)); // 100Hz
    }
}

/* === 任务3: 显示 === */
void Task_Display(void *pvParameters)
{
    (void)pvParameters;
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
    {
        /* 显示传感器数据 */
        LCD_Printf("Temp: %.1f C", sensor_data.temperature);
        LCD_Printf("Humi: %.1f %%", sensor_data.humidity);

        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(100)); // 10Hz
    }
}

/* === 主函数 === */
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();

    xTaskCreate(Task_LED,      "LED",     128, NULL, 1, NULL);
    xTaskCreate(Task_Sensor,   "Sensor",  256, NULL, 3, &xTaskSensor_Handle);
    xTaskCreate(Task_Display,  "Display", 256, NULL, 2, NULL);

    vTaskStartScheduler();

    /* 不应到达这里 */
    while (1) {}
}
```

## 7 栈溢出检测

```c
/**
 * @brief 栈溢出钩子函数
 * 需要 configCHECK_FOR_STACK_OVERFLOW = 2
 */
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName)
{
    (void)xTask;
    printf("STACK OVERFLOW in task: %s\r\n", pcTaskName);

    /* 紧急处理: 关闭电机等 */
    Emergency_Stop();

    /* 进入死循环, 等待看门狗复位 */
    while (1) {}
}

/**
 * @brief 堆内存分配失败钩子
 */
void vApplicationMallocFailedHook(void)
{
    printf("MALLOC FAILED!\r\n");
    while (1) {}
}
```

---

## 关键资源

- [FreeRTOS 任务创建 API](https://www.freertos.org/a00125.html)
- [FreeRTOS 任务通知](https://www.freertos.org/RTOS-task-notifications.html)
- [STM32CubeMX FreeRTOS 集成](https://github.com/STMicroelectronics/STM32CubeF1)

## 延伸阅读

- [05-01 RTOS 入门概念](01-RTOS入门概念.md) — RTOS 基础概念
- [05-03 FreeRTOS 同步与通信](03-FreeRTOS同步与通信.md) — IPC 机制
- [05-05 RTOS 项目实战](05-RTOS项目实战.md) — 完整项目设计

## 思考题

1. 为什么 FreeRTOS 建议使用 `vTaskDelayUntil()` 而不是 `vTaskDelay()` 来实现周期性任务？
2. 在 CubeMX 中，为什么建议将 Timebase Source 从 SysTick 改为 TIM？如果不改会有什么问题？
3. 如果创建了 5 个任务，每个任务栈 256 words，加上 FreeRTOS 内核，大约需要多少 RAM？

<details>
<summary>参考答案</summary>

1. `vTaskDelay(n)` 是相对延时，从调用时刻开始计时。如果任务本身执行时间不确定，总的周期会变化。`vTaskDelayUntil(&tick, n)` 是绝对延时，基于上一次唤醒时刻，保证周期恒定。例如任务执行需要 2ms，调用 `vTaskDelayUntil(&tick, 10)` 后，无论任务执行多久，每 10ms 唤醒一次。

2. FreeRTOS 使用 SysTick 作为 tick 时钟源。如果 HAL 库也使用 SysTick 作为 Timebase（默认），两者会冲突，导致 HAL_Delay 不准或系统异常。改用 TIM1 作为 HAL 的 Timebase 后，SysTick 完全归 FreeRTOS 使用，互不干扰。

3. 5 个任务 × 256 words × 4 bytes/word = 5120 bytes (5KB)。加上 FreeRTOS 内核数据结构（TCB 约 90 bytes/任务 × 5 = 450 bytes）、堆管理元数据、IPC 对象等，总计约 6-7KB。加上 FreeRTOSConfig.h 中 configTOTAL_HEAP_SIZE 配置的堆空间，整个 FreeRTOS 系统大约需要 16-17KB RAM。

</details>
