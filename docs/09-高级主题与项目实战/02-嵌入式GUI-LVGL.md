# 嵌入式 GUI - LVGL

> 预计阅读：25 分钟 | 前置知识：C 语言基础、显示驱动基本概念

---

## 1. LVGL 概述

### 1.1 什么是 LVGL

LVGL (Light and Versatile Graphics Library) 是一个开源的嵌入式图形库，专为 MCU 级别的设备设计，支持丰富的 UI 控件和动画效果。

```mermaid
graph TD
    subgraph LVGL 特性
        OPEN[开源免费<br>MIT 许可证]
        SMALL[体积小<br>~100KB Flash]
        RICH[控件丰富<br>30+ 控件]
        STYLE[样式系统<br>类 CSS]
        ANIM[动画引擎<br>60fps]
        INPUT[多输入<br>触摸/按键/编码器]
    end
```

### 1.2 LVGL 资源需求

| 资源 | 最低要求 | 推荐配置 |
|------|----------|----------|
| Flash | 64KB | 256KB+ |
| RAM | 16KB | 64KB+ |
| CPU | 16MHz | 100MHz+ |
| 显示 | 任意分辨率 | 320x240+ |
| 色深 | 1-bit (单色) | 16-bit (RGB565) |

### 1.3 支持的平台

| 平台 | 支持状态 | 说明 |
|------|----------|------|
| STM32 | 完全支持 | 官方示例丰富 |
| ESP32 | 完全支持 | 官方移植 |
| GD32 | 社区支持 | 移植简单 |
| Arduino | 完全支持 | 简化接口 |
| Linux | 完全支持 | 模拟器可用 |

---

## 2. LVGL 架构

### 2.1 系统架构

```mermaid
graph TD
    subgraph LVGL 架构
        APP[应用层<br>UI 逻辑]
        OBJ[对象系统<br>Widget]
        STYLE[样式系统<br>Style]
        DRAW[绘图引擎<br>Draw]
        DISP[显示驱动<br>Display Driver]
        INPUT[输入驱动<br>Input Device]
        TICK[定时器<br>Tick]

        APP --> OBJ
        APP --> STYLE
        OBJ --> DRAW
        STYLE --> DRAW
        DRAW --> DISP
        INPUT --> OBJ
        TICK --> OBJ
    end
```

### 2.2 核心概念

| 概念 | 说明 |
|------|------|
| Object | UI 对象，所有控件的基类 |
| Widget | 具体控件 (按钮、标签、图表等) |
| Style | 样式，控制颜色、边框、阴影等 |
| Screen | 屏幕，顶层容器 |
| Display | 显示设备抽象 |
| Input Device | 输入设备抽象 |
| Animation | 动画系统 |
| Event | 事件系统 |

---

## 3. LVGL 控件

### 3.1 常用控件

```mermaid
graph TD
    subgraph LVGL 控件
        subgraph 基础控件
            LABEL[label<br>标签]
            BTN[btn<br>按钮]
            IMG[img<br>图片]
            LINE[line<br>线条]
        end

        subgraph 容器控件
            CONT[cont<br>容器]
            PAGE[page<br>页面]
            TABVIEW[tabview<br>标签页]
            WIN[win<br>窗口]
        end

        subgraph 数据控件
            BAR[bar<br>进度条]
            SLIDER[slider<br>滑块]
            CHART[chart<br>图表]
            GAUGE[gauge<br>仪表]
        end

        subgraph 输入控件
            CB[checkbox<br>复选框]
            DDROPDOWN[dropdown<br>下拉列表]
            ROLLER[roller<br>滚轮]
            KB[keyboard<br>键盘]
        end
    end
```

### 3.2 控件使用示例

```c
// 创建标签
lv_obj_t *label = lv_label_create(lv_scr_act(), NULL);
lv_label_set_text(label, "Hello LVGL!");
lv_obj_set_pos(label, 10, 10);

// 创建按钮
lv_obj_t *btn = lv_btn_create(lv_scr_act(), NULL);
lv_obj_set_size(btn, 120, 40);
lv_obj_set_pos(btn, 10, 50);
lv_obj_set_event_cb(btn, btn_event_cb);

// 按钮上添加标签
lv_obj_t *btn_label = lv_label_create(btn, NULL);
lv_label_set_text(btn_label, "Click Me");

// 按钮事件回调
void btn_event_cb(lv_obj_t *btn, lv_event_t event) {
    if (event == LV_EVENT_CLICKED) {
        printf("Button clicked!\n");
    }
}
```

---

## 4. 样式系统

### 4.1 样式属性

```c
// 创建样式
static lv_style_t style;
lv_style_init(&style);

// 设置背景
lv_style_set_bg_color(&style, LV_STATE_DEFAULT, LV_COLOR_BLUE);
lv_style_set_bg_opa(&style, LV_STATE_DEFAULT, LV_OPA_COVER);

// 设置边框
lv_style_set_border_color(&style, LV_STATE_DEFAULT, LV_COLOR_WHITE);
lv_style_set_border_width(&style, LV_STATE_DEFAULT, 2);

// 设置圆角
lv_style_set_radius(&style, LV_STATE_DEFAULT, 10);

// 设置文字
lv_style_set_text_color(&style, LV_STATE_DEFAULT, LV_COLOR_WHITE);
lv_style_set_text_font(&style, LV_STATE_DEFAULT, &lv_font_montserrat_16);

// 应用样式
lv_obj_add_style(btn, LV_BTN_PART_MAIN, &style);
```

### 4.2 样式状态

| 状态 | 说明 |
|------|------|
| `LV_STATE_DEFAULT` | 默认状态 |
| `LV_STATE_CHECKED` | 选中状态 |
| `LV_STATE_PRESSED` | 按下状态 |
| `LV_STATE_DISABLED` | 禁用状态 |
| `LV_STATE_FOCUSED` | 聚焦状态 |

---

## 5. 在 STM32 上使用 LVGL

### 5.1 移植步骤

```mermaid
graph TD
    A[准备显示驱动] --> B[实现 disp_flush 回调]
    B --> C[实现 touch_read 回调]
    C --> D[配置 lv_conf.h]
    D --> E[初始化 LVGL]
    E --> F[创建 UI]
    F --> G[主循环调用 lv_task_handler]
```

### 5.2 显示驱动移植

```c
// display_driver.c
#include "lvgl.h"
#include "lcd_driver.h"  // 你的 LCD 驱动

// 显示刷新回调
void disp_flush(lv_disp_drv_t *disp_drv,
                const lv_area_t *area,
                lv_color_t *color_p) {
    // 将颜色数据写入 LCD
    lcd_set_window(area->x1, area->y1, area->x2, area->y2);

    for (int y = area->y1; y <= area->y2; y++) {
        for (int x = area->x1; x <= area->x2; x++) {
            lcd_write_pixel(color_p->full);
            color_p++;
        }
    }

    // 通知 LVGL 刷新完成
    lv_disp_flush_ready(disp_drv);
}

// 初始化显示驱动
void lv_port_disp_init(void) {
    // 初始化 LCD 硬件
    lcd_init();

    // 初始化 LVGL 显示缓冲区
    static lv_color_t buf1[LV_HOR_RES_MAX * 10];  // 10 行缓冲
    static lv_disp_buf_t disp_buf;
    lv_disp_buf_init(&disp_buf, buf1, NULL,
                     LV_HOR_RES_MAX * 10);

    // 注册显示驱动
    lv_disp_drv_t disp_drv;
    lv_disp_drv_init(&disp_drv);
    disp_drv.flush_cb = disp_flush;
    disp_drv.buffer = &disp_buf;
    lv_disp_drv_register(&disp_drv);
}
```

### 5.3 触摸屏驱动移植

```c
// touch_driver.c
#include "lvgl.h"
#include "touch_driver.h"

// 触摸读取回调
bool touch_read(lv_indev_drv_t *indev_drv, lv_indev_data_t *data) {
    uint16_t x, y;
    bool pressed = touch_get_coordinates(&x, &y);

    if (pressed) {
        data->point.x = x;
        data->point.y = y;
        data->state = LV_INDEV_STATE_PRESSED;
    } else {
        data->state = LV_INDEV_STATE_RELEASED;
    }

    return false;  // 无缓冲数据
}

// 初始化触摸输入
void lv_port_indev_init(void) {
    // 初始化触摸硬件
    touch_init();

    // 注册输入设备
    lv_indev_drv_t indev_drv;
    lv_indev_drv_init(&indev_drv);
    indev_drv.type = LV_INDEV_TYPE_POINTER;
    indev_drv.read_cb = touch_read;
    lv_indev_drv_register(&indev_drv);
}
```

### 5.4 主循环

```c
// main.c
#include "lvgl.h"

// 定时器中断 (1ms)
void SysTick_Handler(void) {
    lv_tick_inc(1);  // LVGL 心跳
}

int main(void) {
    HAL_Init();
    SystemClock_Config();

    // 初始化 LVGL
    lv_init();
    lv_port_disp_init();
    lv_port_indev_init();

    // 创建 UI
    create_ui();

    // 主循环
    while (1) {
        lv_task_handler();  // LVGL 任务处理
        HAL_Delay(5);
    }
}
```

---

## 6. 实战：仪表盘 UI

### 6.1 仪表盘设计

```c
// dashboard.c
#include "lvgl.h"

static lv_obj_t *temp_label;
static lv_obj_t *humi_label;
static lv_obj_t *chart;
static lv_chart_series_t *ser;

void create_dashboard(void) {
    // 标题
    lv_obj_t *title = lv_label_create(lv_scr_act(), NULL);
    lv_label_set_text(title, "UAV Sensor Dashboard");
    lv_obj_set_pos(title, 10, 5);

    // 温度标签
    temp_label = lv_label_create(lv_scr_act(), NULL);
    lv_label_set_text(temp_label, "Temp: -- C");
    lv_obj_set_pos(temp_label, 10, 30);

    // 湿度标签
    humi_label = lv_label_create(lv_scr_act(), NULL);
    lv_label_set_text(humi_label, "Humi: -- %");
    lv_obj_set_pos(humi_label, 10, 50);

    // 图表
    chart = lv_chart_create(lv_scr_act(), NULL);
    lv_obj_set_size(chart, 200, 100);
    lv_obj_set_pos(chart, 10, 80);
    lv_chart_set_type(chart, LV_CHART_TYPE_LINE);
    lv_chart_set_range(chart, 0, 100);
    lv_chart_set_point_count(chart, 50);
    ser = lv_chart_add_series(chart, LV_COLOR_RED);
}

// 更新数据 (定时调用)
void update_dashboard(float temp, float humi) {
    char buf[32];

    snprintf(buf, sizeof(buf), "Temp: %.1f C", temp);
    lv_label_set_text(temp_label, buf);

    snprintf(buf, sizeof(buf), "Humi: %.1f %%", humi);
    lv_label_set_text(humi_label, buf);

    // 更新图表
    lv_chart_set_next(chart, ser, (lv_coord_t)temp);
}
```

---

## 关键资源

- [LVGL 官网](https://lvgl.io/) — 官方网站
- [LVGL 文档](https://docs.lvgl.io/) — 官方文档
- [LVGL GitHub](https://github.com/lvgl/lvgl) — 源码仓库
- [LVGL 在线模拟器](https://sim.lvgl.io/) — 浏览器模拟器
- [SquareLine Studio](https://squareline.io/) — 可视化 UI 设计工具

## 延伸阅读

- [01-Bootloader 开发](./01-Bootloader开发.md) — 固件升级机制
- [03-低功耗设计](./03-低功耗设计.md) — 低功耗技术
- [06-综合项目-无人机飞控](./06-综合项目-无人机飞控.md) — 飞控完整项目

## 思考题

1. LVGL 的双缓冲和单缓冲模式有什么区别？在什么场景下应该使用双缓冲？

2. 如何优化 LVGL 在低主频 MCU (如 STM32F103 72MHz) 上的刷新性能？

3. 设计一个无人机遥控器的 UI，需要包含哪些控件和信息？

<details>
<summary>参考答案</summary>

1. 单缓冲：直接在显示缓冲区绘制，可能出现撕裂。双缓冲：在后台缓冲区绘制，完成后一次性切换到前台，避免撕裂但需要更多 RAM。当显示刷新率高 (>30fps) 或有大量动画时应使用双缓冲。RAM 紧张时使用单缓冲 + 局部刷新。

2. 优化方法：(1) 减少刷新区域，只更新变化的部分；(2) 使用 DMA 传输显示数据；(3) 降低色深 (RGB565 而非 RGB888)；(4) 使用部分缓冲 (1/10 屏幕大小)；(5) 减少控件数量和嵌套层级；(6) 关闭不必要的样式特性 (阴影、渐变)。

3. 遥控器 UI 应包含：(1) 油门/方向摇杆可视化；(2) 飞行模式指示；(3) 电池电量条；(4) 信号强度指示；(5) GPS 坐标显示；(6) 高度/速度数据；(7) 地图 (可选)；(8) 设置菜单。

</details>
