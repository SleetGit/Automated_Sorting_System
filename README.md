# STM32 与 K230 水果自动分拣系统

K230 识别传送带上的苹果、草莓和西瓜。STM32F103C8T6 结合目标位置和触摸屏上选定的类别，控制传送带与机械臂，并把分拣计数送回屏幕。

[视觉脚本](K230/demo-camera.py) · [串口解析](K230_uart_dma/K230_uart_dma.c) · [分拣主循环](user_main/user_main.c) · [硬件设计](PCB/)

<p align="center">
  <img src="DWIN_Project/PSD/model.jpg" width="460" alt="传送带、摄像头、机械臂及 DWIN 触摸屏组成的分拣装置">
</p>

## 从识别到抓取

1. **识别水果**　[K230 脚本](K230/demo-camera.py) 从 `/sdcard/yolo11m_det_640.kmodel` 读取模型。请将[模型文件](K230/yolo11m_det_640.kmodel)放到 K230 的 SD 卡根目录。STM32 固件不包含模型。
2. **判断位置**　STM32 通过 USART2 接收检测框，计算中心点。当前分拣区域是 `300 < x < 475`、`0 < y < 480`，边界由 [K230_uart_dma.c](K230_uart_dma/K230_uart_dma.c) 中的 `TARGET_AREA_*` 定义。
3. **执行分拣**　系统启动后，只有选中的水果进入分拣区域时，[`run()`](user_main/user_main.c) 才会计数、停下传送带并调用 `bot_arm_Action_group()`。

## 串口通信

| 接口 | 设备 | 数据 |
| --- | --- | --- |
| USART1 | 调试终端 | [`printf` 重定向](uart/driver_uart.c) |
| USART2 | K230，115200 波特 | 目标数量、检测框、类别和置信度 |
| USART3 | DWIN 触摸屏 | [控制指令与显示数据](DWIN_uart/DWIN_uart.c) |

K230 通过串口逐行发送检测结果。下例表示识别到一个苹果，置信度为 0.95。

```text
D:1;B:330,120,60,80;C:0;S:0.9500;
```

`D` 是目标数。每个目标的 `B` 依次表示 x、y、宽、高，`C` 表示类别（0 苹果、1 草莓、2 西瓜），`S` 表示置信度。没有检测到目标时，脚本不发送数据。

## 触摸屏与电路板

| 主界面 | 实时数据 | 参数设置 |
| --- | --- | --- |
| ![主界面](DWIN_Project/PSD/home.png) | ![实时数据](DWIN_Project/PSD/data.png) | ![参数设置](DWIN_Project/PSD/set.png) |

| 主控板 3D 视图 | 原理图 |
| --- | --- |
| [![主控板](PCB/3D_PCB.png)](PCB/3D_PCB.png) | [![原理图](PCB/SCH_Schematic.png)](PCB/SCH_Schematic.png) |

## 工程目录

| 模块 | 文件与用途 |
| --- | --- |
| 主控 | [Core](Core/) 与 [Drivers](Drivers/) 包含 CubeMX 初始化代码、HAL 和 CMSIS |
| 视觉 | [K230](K230/) 包含脚本、模型和数据集，[K230_uart_dma](K230_uart_dma/) 负责串口 DMA 接收与解析 |
| 执行机构 | [bot_arm](bot_arm/) 编排动作，[PCA9685](PCA9685/) 通过 I²C 驱动舵机，[l298n](l298n/) 控制传送带 |
| 人机交互 | [DWIN_Project](DWIN_Project/) 是屏幕工程，[DWIN_uart](DWIN_uart/) 处理通信 |
| 电路 | [PCB](PCB/) 包含立创 EDA 专业版工程和原理图 |

## 构建固件

需要 CMake 4.0 或更高版本，以及 Arm GNU 工具链（`arm-none-eabi-gcc`、`g++` 和 `objcopy` 的交叉编译版本）。在仓库根目录运行以下命令。

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

单配置生成器会在 `build/` 下生成 `Automated_Sorting_System.elf`、`Automated_Sorting_System.hex` 和 `Automated_Sorting_System.bin`。外设配置见 [Automated_Sorting_System.ioc](Automated_Sorting_System.ioc)，构建规则见 [CMakeLists.txt](CMakeLists.txt)。

> **跨平台构建**　仓库中的文件名以大写 `K230` 开头，CMake 和部分 `#include` 使用小写 `k230`。在区分大小写的文件系统上，请先统一源文件和头文件引用的大小写。

可使用 CLion 打开 CMake 工程，调试器可选 DAP-Link 或 ST-Link。接线时请核对实际硬件与 CubeMX 中的 GPIO、定时器、I²C 和串口配置。

作者 [sleet](https://github.com/SleetGit) · 欢迎提交 Issue 或 Pull Request。
