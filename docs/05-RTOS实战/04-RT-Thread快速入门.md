# RT-Thread 快速入门

> 预计阅读：20 分钟 | 前置知识：RTOS 概念、STM32 CubeMX

---

## 1 RT-Thread 概述

### 1.1 为什么选择 RT-Thread

RT-Thread 是国产开源 RTOS，拥有完整的生态系统：

| 特性 | 说明 |
|------|------|
| 内核 | Nano 版仅 3KB ROM, 1.2KB RAM |
| 组件 | 文件系统、网络协议栈、GUI、USB |
| 软件包 | 350+ 社区软件包 |
| 工具 | ENV 配置工具、Studio IDE |
| 社区 | 国内活跃，中文文档齐全 |
| 许可证 | Apache 2.0 |

### 1.2 RT-Thread 版本

| 版本 | 大小 | 适用场景 |
|------|------|---------|
| Nano | ~3KB | 资源受限的 MCU |
| Standard | ~20KB | 需要完整组件的项目 |
| Smart | ~100KB | 需要 POSIX 兼容、进程隔离 |

## 2 RT-Thread Nano 集成

### 2.1 CubeMX 集成步骤

```
1. 安装 RT-Thread Nano 软件包:
   Help → Manage Embedded Software Packages → 添加本地包

2. CubeMX 配置:
   - Middleware → RTOS → RT-Thread
   - Kernel: 内核配置
   - Pin: Kconfig 引脚配置

3. 配置参数:
   - Tick Rate: 1000 Hz
   - Main Thread Stack: 512 bytes
   - Max Priority: 8

4. 生成代码
```

### 2.2 基本代码结构

```c
#include <rtthread.h>

/**
 * @brief 主线程入口 (CubeMX 生成)
 */
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();

    /* RT-Thread 自动启动调度器 */
    return 0;
}

/**
 * @brief 线程入口函数格式
 */
void thread_entry(void *parameter)
{
    while (1)
    {
        /* 线程工作 */
        rt_thread_mdelay(500);  // 延时 500ms
    }
}
```

## 3 线程管理

### 3.1 动态创建线程

```c
/**
 * @brief 创建 LED 闪烁线程
 */
rt_thread_t led_thread;

void led_thread_entry(void *param)
{
    while (1)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        rt_thread_mdelay(500);
    }
}

int led_thread_init(void)
{
    led_thread = rt_thread_create(
        "led",              // 线程名
        led_thread_entry,   // 入口函数
        RT_NULL,            // 参数
        256,                // 栈大小 (字节)
        10,                 // 优先级 (0最高)
        10                  // 时间片 (tick)
    );

    if (led_thread != RT_NULL)
    {
        rt_thread_startup(led_thread);
    }

    return 0;
}
/* INIT_APP_EXPORT(led_thread_init); */  // 自动初始化
```

### 3.2 静态创建线程

```c
static struct rt_thread led_thread;
static rt_uint8_t led_thread_stack[256];

void led_thread_entry(void *param)
{
    while (1)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        rt_thread_mdelay(500);
    }
}

int led_static_init(void)
{
    rt_thread_init(
        &led_thread,
        "led",
        led_thread_entry,
        RT_NULL,
        &led_thread_stack[0],
        sizeof(led_thread_stack),
        10,     // 优先级
        10      // 时间片
    );

    rt_thread_startup(&led_thread);
    return 0;
}
```

### 3.3 线程状态管理

```c
/* 挂起线程 */
rt_thread_suspend(led_thread);

/* 恢复线程 */
rt_thread_resume(led_thread);

/* 删除线程 */
rt_thread_delete(led_thread);

/* 让出 CPU */
rt_thread_yield();

/* 线程延时 */
rt_thread_mdelay(100);       // 毫秒延时
rt_thread_delay(100);        // tick 延时
rt_thread_delay_until(&tick, 100);  // 绝对延时
```

## 4 线程间通信 (IPC)

### 4.1 信号量

```c
static rt_sem_t sensor_sem;

/**
 * @brief 创建信号量
 */
void sem_init(void)
{
    sensor_sem = rt_sem_create("sensor", 0, RT_IPC_FLAG_FIFO);
}

/* 释放信号量 (通知) */
void sensor_data_ready(void)
{
    rt_sem_release(sensor_sem);
}

/* 等待信号量 */
void process_thread(void *param)
{
    while (1)
    {
        if (rt_sem_take(sensor_sem, RT_WAITING_FOREVER) == RT_EOK)
        {
            /* 处理传感器数据 */
            ProcessSensorData();
        }
    }
}
```

### 4.2 互斥锁

```c
static rt_mutex_t uart_mutex;

void mutex_init(void)
{
    uart_mutex = rt_mutex_create("uart", RT_IPC_FLAG_PRIO);
}

void uart_send_safe(const char *data)
{
    rt_mutex_take(uart_mutex, RT_WAITING_FOREVER);

    /* 安全地使用 UART */
    HAL_UART_Transmit(&huart1, (uint8_t *)data, strlen(data), 100);

    rt_mutex_release(uart_mutex);
}
```

### 4.3 邮箱

```c
static rt_mailbox_t sensor_mb;

#define MB_POOL_SIZE 8

void mailbox_init(void)
{
    sensor_mb = rt_mb_create("sensor", MB_POOL_SIZE, RT_IPC_FLAG_FIFO);
}

/* 发送邮箱 (传递数据值) */
void send_sensor_value(rt_uint32_t value)
{
    rt_mb_send(sensor_mb, value);
}

/* 接收邮箱 */
void display_thread(void *param)
{
    rt_uint32_t value;
    while (1)
    {
        if (rt_mb_recv(sensor_mb, &value, RT_WAITING_FOREVER) == RT_EOK)
        {
            printf("Sensor value: %lu\r\n", value);
        }
    }
}
```

### 4.4 消息队列

```c
static rt_mq_t data_mq;

typedef struct {
    rt_uint32_t timestamp;
    rt_int16_t  temperature;
    rt_int16_t  humidity;
} SensorMsg_t;

void mq_init(void)
{
    data_mq = rt_mq_create("data",
                           sizeof(SensorMsg_t),
                           10,           // 最大消息数
                           RT_IPC_FLAG_FIFO);
}

/* 发送消息 */
void sensor_thread(void *param)
{
    SensorMsg_t msg;
    while (1)
    {
        msg.timestamp   = rt_tick_get();
        msg.temperature = ReadTemperature();
        msg.humidity    = ReadHumidity();

        rt_mq_send(data_mq, &msg, sizeof(msg));
        rt_thread_mdelay(100);
    }
}

/* 接收消息 */
void display_thread(void *param)
{
    SensorMsg_t msg;
    while (1)
    {
        if (rt_mq_recv(data_mq, &msg, sizeof(msg), RT_WAITING_FOREVER) == RT_EOK)
        {
            printf("[%lu] T=%d H=%d\r\n",
                   msg.timestamp, msg.temperature, msg.humidity);
        }
    }
}
```

## 5 FinSH Shell

### 5.1 FinSH 概述

FinSH 是 RT-Thread 内置的命令行 shell，通过 UART 与用户交互。

```
 \ | /
- RT -     Thread Operating System
 / | \     5.0.0 build May 14 2026
 2006 - 2026 Copyright by RT-Thread
msh />
```

### 5.2 自定义命令

```c
/**
 * @brief 自定义 FinSH 命令: 读取传感器
 */
static void cmd_sensor(int argc, char **argv)
{
    float temp = ReadTemperature();
    float humi = ReadHumidity();
    rt_kprintf("Temperature: %.1f C\r\n", temp);
    rt_kprintf("Humidity:    %.1f %%\r\n", humi);
}
MSH_CMD_EXPORT(cmd_sensor, read sensor data);

/**
 * @brief 自定义命令: LED 控制
 * 用法: led on / led off
 */
static void cmd_led(int argc, char **argv)
{
    if (argc < 2) {
        rt_kprintf("Usage: led <on|off>\r\n");
        return;
    }

    if (rt_strcmp(argv[1], "on") == 0) {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
        rt_kprintf("LED ON\r\n");
    } else if (rt_strcmp(argv[1], "off") == 0) {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
        rt_kprintf("LED OFF\r\n");
    }
}
MSH_CMD_EXPORT(cmd_led, control LED [on|off]);

/**
 * @brief 自定义命令: 系统信息
 */
static void cmd_sysinfo(int argc, char **argv)
{
    rt_kprintf("RT-Thread Version: %s\r\n", RT_VERSION);
    rt_kprintf("Tick Rate: %d Hz\r\n", RT_TICK_PER_SECOND);
    rt_kprintf("CPU Usage: %d%%\r\n", rt_cpu_usage_get());
}
MSH_CMD_EXPORT(cmd_sysinfo, show system information);
```

## 6 软件包管理

### 6.1 常用软件包

| 软件包 | 功能 | 说明 |
|--------|------|------|
| NetUtils | 网络工具 | ping, ifconfig, NTP |
| cJSON | JSON 解析 | 轻量级 JSON 库 |
| EasyFlash | Flash 存储 | KV 数据存储 |
| MultiButton | 按键驱动 | 多功能按键 |
| PID | PID 控制器 | 通用 PID 算法 |

### 6.2 添加软件包示例

```c
/* 通过 ENV 工具添加 cJSON 软件包 */
/* pkgs --upgrade
   menuconfig → RT-Thread online packages → cJSON */

#include <cjson/cJSON.h>

void parse_json(const char *json_str)
{
    cJSON *root = cJSON_Parse(json_str);
    if (root == NULL) {
        rt_kprintf("JSON parse error!\r\n");
        return;
    }

    cJSON *temp = cJSON_GetObjectItem(root, "temperature");
    cJSON *humi = cJSON_GetObjectItem(root, "humidity");

    if (temp && humi) {
        rt_kprintf("Temperature: %.1f\r\n", temp->valuedouble);
        rt_kprintf("Humidity: %.1f\r\n", humi->valuedouble);
    }

    cJSON_Delete(root);
}
```

## 7 RT-Thread vs FreeRTOS 对比

| 特性 | RT-Thread | FreeRTOS |
|------|-----------|---------|
| 内核大小 | Nano ~3KB | ~6KB |
| 组件生态 | 丰富 (FS/Net/GUI) | 需第三方 |
| Shell | 内置 FinSH | 无 |
| 软件包管理 | ENV 工具 | 无 |
| 社区 | 国内为主 | 全球 |
| 学习曲线 | 中等 | 较低 |
| 商业支持 | 有 | 有 (AWS) |

---

## 关键资源

- [RT-Thread 官网](https://www.rt-thread.org/)
- [RT-Thread Nano CubeMX 集成](https://www.rt-thread.org/document/site/application-note/setup/rtthread-nano/an0039-nano/)
- [RT-Thread 编程指南](https://www.rt-thread.org/document/site/programming-manual/thread/thread/)

## 延伸阅读

- [05-01 RTOS 入门概念](01-RTOS入门概念.md) — RTOS 基础
- [05-02 FreeRTOS 任务管理](02-FreeRTOS任务管理.md) — FreeRTOS 对比学习
- [05-05 RTOS 项目实战](05-RTOS项目实战.md) — 项目实战应用

## 思考题

1. RT-Thread 的 FinSH shell 在调试中有什么优势？相比 printf 调试有什么不同？
2. RT-Thread 的自动初始化机制 (`INIT_APP_EXPORT`) 是如何工作的？有什么好处？
3. 在资源受限的 STM32F103 上，RT-Thread Nano 和 FreeRTOS 哪个更合适？从 RAM/ROM 占用角度分析。

<details>
<summary>参考答案</summary>

1. FinSH 的优势：（1）运行时交互，可以动态执行命令、查看变量、调用函数；（2）支持 Tab 补全和历史命令；（3）可以动态开关调试输出，不需要重新编译；（4）可以添加自定义命令，方便测试和调试。printf 调试需要修改代码重新编译，不够灵活。

2. RT-Thread 使用 GCC 的 section 属性将初始化函数指针放入特定的内存段。启动时遍历该段，依次调用所有注册的初始化函数。好处：（1）不需要在 main() 中手动调用初始化函数；（3）模块解耦，添加/删除模块不需要修改 main()；（3）支持按优先级排序初始化顺序。

3. RT-Thread Nano 最小配置约 3KB ROM + 1.2KB RAM，FreeRTOS 约 6KB ROM + 几 KB RAM（取决于堆配置）。在 STM32F103 (64KB Flash, 20KB RAM) 上，RT-Thread Nano 更省资源。但 FreeRTOS 的任务通知机制更快。如果只需要基本内核，RT-Thread Nano 更合适；如果需要丰富的第三方库支持，FreeRTOS 生态更好。

</details>
