# Titan Board Mini 本地开发须知（AGENTS.md）

本文件记录当前工作区及本机已验证的开发环境与硬件调试信息，供后续 Agent 会话直接复用，无需重复探测环境。

## 1. 开发板与仓库概览

- **开发板**：RT-Thread Titan Board Mini（HW V1.0）
- **主控芯片**：Renesas `R7KA8P1KFLC`（Cortex-M85 1GHz 主核 + Cortex-M33 250MHz 副核 + Arm Ethos-U55 NPU；1MB MRAM + 2MB SRAM + 外部 SDRAM/OSPI）
- **目录结构**：
  - `project/`：各示例工程（每个工程首次编译前需运行 `./mklinks.sh` 建立共享目录软链接）
  - `FSPConfiguration/`：Renesas FSP v6.4.0 生成代码与 `configuration.xml`
  - `libraries/`：通用外设 HAL 驱动
  - `rt-thread/`：RT-Thread 源码
  - `docs/`：硬件资料（原理图 `Titan_Mini_schematic_v1.0.pdf`、芯片手册 `Titan_Mini_user_manual.pdf`）

## 2. 本机已就绪的开发环境（Arch Linux）

- **开发方式偏好**：纯命令行开发，**不使用 VS Code**（无需生成或维护 `.vscode/` 配置）。
- **交叉编译工具链**：
  - `arm-none-eabi-gcc 16.2.0`、`arm-none-eabi-newlib 4.6.0`、`arm-none-eabi-gdb 17.2`（位于 `/usr/bin`）
  - **策略**：优先使用本机 GCC 16 编译（已实测 `Titan_Mini_blink_led` 正常编译链接通过），**不要擅自安装 GCC 13**；仅在遇到个别复杂例程明确因 GCC 16 报错时再与用户确认。
- **构建工具**：
  - `scons 4.11.1` + `kconfiglib 14.1.0`（通过 `uv tool install --with kconfiglib scons` 安装在 `~/.local/bin/scons`）
- **烧录与在线调试（主用方案）**：
  - **调试器**：`CherryUSB MicroKeenV3 CMSIS-DAP`（高速 CMSIS-DAP v2），开发板通过 Type-C 独立供电
  - **工具**：`pyocd 0.46.1`（安装在 `~/.local/bin/pyocd`），已安装 `Renesas.RA_DFP 6.6.0`（支持 target `r7ka8p1kf`）
  - **执行注意**：`pyocd` 加载 Pack 需访问 `~/.local/share/cmsis-pack-manager/`，在受限沙箱中无法读取该目录；执行 `pyocd flash` / `pyocd gdbserver` / `pyocd pack` 时需具备宿主访问权限。
  - **已知无害日志**：`pyocd` 运行时后台线程可能打印 `Exception in thread load-svd`（瑞萨 SVD 解析小异常），不影响擦写、烧录与 GDB 调试，可忽略。
- **串口工具**：`/usr/bin/picocom`
- **J-Link 避坑记录**：
  - 本机虽装有 `J-Link V9.98` 软件，但手头探头为老旧 `J-Link V9.60`（2021 固件，S/N `69603596`），**硬件/固件不支持 Cortex-M85**（连 `R7KA8P1KF_CPU0` 会报 `Specific core setup failed`，且禁止对其升级固件以防变砖）。请始终使用 **CMSIS-DAP + pyOCD**。

## 3. 硬件接口与踩坑备忘

- **板载无内置调试器**，SWD 接 `J6`（10-pin 1.27mm Cortex Debug 接口）：
  - `Pin 1`：`+3V3`
  - `Pin 2`：`SWDIO / TMS`
  - `Pin 3 / 5 / 9`：`GND`
  - `Pin 4`：`SWCLK / TCK`
  - `Pin 10`：`RESET#`
- **控制台串口（注意区分 UART1 与 UART2）**：
  - **M85（Core0）默认控制台为 `uart1`**（`RT_CONSOLE_DEVICE_NAME "uart1"`）：引出在 40-pin 树莓派排针 `U18`（`Pin 8 = TXD1 / P707`，`Pin 10 = RXD1 / P706`，`Pin 6/9 = GND`），`115200 8N1`。
  - **M33（Core1）控制台为 `uart2`**：引出在独立 3-pin 排针 `H1`（`TXD2 / P801`，`RXD2 / P802`，`GND`）。
- **按键与 Boot 模式**：
  - `SW2`：`RESET#` 复位键
  - `SW1`：`USER/BOOT`（`P201/MD`），按住 `SW1` 再按 `SW2` 可进入瑞萨 SCI/USB Boot 模式（用于 `rfp-cli` 救砖/免调试器烧录）
- **双核 MRAM 分区**：
  - 单核 M85：`0x02000000`（长度 `1MB`）
  - 双核 RPMSG 示例：M85（`Titan_Mini_rpmsg_master`）在 `0x02000000`（`0xC0000`），M33（`Titan_Mini_rpmsg_remote`）在 `0x020C0000`，需先编译烧录 M33，再编译烧录 M85。

## 4. 常用命令速查

### 编译工程
```bash
cd project/<工程名>
chmod +x mklinks.sh && [ -e rt-thread ] || ./mklinks.sh
RTT_CC=gcc RTT_EXEC_PATH=/usr/bin scons -j$(nproc)
```

### 烧录固件（CMSIS-DAP + pyOCD）
```bash
pyocd flash -t r7ka8p1kf -f 4000k rtthread.hex
```

### 在线调试（pyOCD + GDB）
```bash
# 终端 1：启动 GDB Server
pyocd gdbserver -t r7ka8p1kf -f 4000k

# 终端 2：连接调试
arm-none-eabi-gdb rtthread.elf -ex "target remote :3333" -ex "monitor reset halt"
```

### 查看串口控制台（UART1）
```bash
picocom -b 115200 /dev/ttyUSB0
```

## 5. NPU / 神经网络开发环境（Arm Ethos-U55）

- **板端运行时（仓库已内置）**：
  - 底层驱动：`FSPConfiguration/ra/fsp/src/rm_ethosu/`、`FSPConfiguration/ra/npu/ethos-u-core-driver/`（支持 `ethosu_invoke_v3` 直调）
  - 推理框架：`FSPConfiguration/ra/npu/tflite-micro/`（含 `flatbuffers`、`gemmlowp`、`ruy`）
  - 示例工程：`project/Titan_Mini_npu_ai_face_detection/`（YOLO-Fastest INT8 人脸检测；注：该例程 NPU 核心与模型代码在 GCC 16 下 0 报错，仅 `src/hal_entry.c` 中 `d2_handle_obj_get`/`d2_renderbuffer_get` 缺少前置声明会触发 GCC 14+ 的 `-Wimplicit-function-declaration` 报错，补声明即可）
- **PC 端模型编译与转换工具（已就绪并实测通过）**：
  - **Ethos-U 编译器**：`~/.local/bin/vela`（`ethos-u-vela 5.3.0`，目标配置 `--accelerator-config ethos-u55-256`）
  - **模型转换与量化独立环境（Python 3.11）**：`/home/netube/.local/share/titan-mini-npu-venv`
    - 已装核心包：`tensorflow 2.19.0`、`onnx 1.19.1`、`onnx2tf 1.29.24`、`onnxruntime 1.23.0`、`ethos-u-vela 5.3.0`、`opencv-python 4.11`、`pillow 13.0`、`numpy 1.26.4`
    - 激活方式：`source /home/netube/.local/share/titan-mini-npu-venv/bin/activate`
    - 执行注意：受限沙箱无法读取 `~/.local/share/titan-mini-npu-venv`，运行该环境脚本需宿主访问权限。
  - **C 数组导出**：`/usr/bin/xxd`

### NPU 模型部署速查（ONNX / TFLite → Ethos-U55）
```bash
source /home/netube/.local/share/titan-mini-npu-venv/bin/activate

# 1. ONNX 转 INT8 量化 TFLite（示例）
onnx2tf -i model.onnx -o saved_model_out -oiqt

# 2. 使用 Vela 编译为 Ethos-U55-256 指令流
vela --accelerator-config ethos-u55-256 --output-dir vela_out model_int8.tflite

# 3. 导出为 C 头文件数组（TFLite Micro 路线）
xxd -i vela_out/model_int8_vela.tflite > model_data.h
```

