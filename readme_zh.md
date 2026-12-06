# Makey75 V3

[English](readme.md) | [中文](readme_zh.md)

Makey75 V3 是一款 83 键自制机械键盘，使用 Waveshare RP2040-Tiny 作为主控，支持 QMK 固件与 VIA 动态改键。项目提供 PCB 生产文件、定位板图纸、外壳 3D 打印文件、固件及物料成本参考，并包含带 Touch ID 开孔和不带 Touch ID 开孔的两种上壳方案。

> 本项目涉及 PCB 焊接、3D 打印和键盘组装，适合具备一定动手能力的制作者。Touch ID 版本需要自行准备并移植相应部件。

## 成品展示

![Makey75 V3 键盘成品](assets/makey75-v3-keyboard.png)

<p align="center">
  <img src="assets/makey75-v3-demo.webp" alt="Makey75 V3 演示" width="420">
</p>

## 项目视频

在哔哩哔哩观看 [Makey75 V3 项目介绍](https://www.bilibili.com/video/BV1ynuo6tEYG)。

## 主要特性

- 83 键布局
- 7 x 12 键盘矩阵
- Waveshare RP2040-Tiny 主控
- 凯华热插拔轴座
- QMK 固件
- VIA 动态改键，支持 4 个动态层
- 可选 Touch ID / 无 Touch ID 外壳
- 提供 Gerber、嘉立创EDA PCB 工程、BOM 和定位板图纸

## 发布文件

可直接使用的生产和刷写文件位于 [`release`](release/) 目录：

```text
release/
├── 3d_print/                         # 外壳与 Touch ID 结构 STL
│   ├── case_bottom.stl               # 键盘底壳
│   ├── case_top_with_touchid.stl   	# 键盘上盖（预留touchid安装区/装饰块安装区。不可装轴体。）
│   ├── case_top_without_touchid.stl  # 键盘上盖（不预留touchid安装区/装饰块安装区。可装轴体。）
│   ├── touchid_bottom.stl						# touchid模块底壳
│   ├── touchid_top.stl								# touchid模块上盖
│   ├── touchid_decoration.stl				# touchid区域装饰块底座
│   └── touchid_decoration_example.stl # touchid区域装饰块示例
├── firmware/
│   ├── Makey75_V3_VIA.uf2            # QMK/VIA 固件
│   └── Makey75_V3_VIA.json           # VIA 键盘定义
├── pcb/
│   ├── bom/                           # 键盘 PCB 与 Hub BOM
│   ├── gerber/makey75_v3.zip          # USB Hub（PCB2）Gerber
│   └── jialichuang_eda/makey75_v3.epro2 	# 嘉立创EDA项目文件
├── plate/makey_75_plate.dwg           # 定位板图纸
└── 物料成本.md                         # 复刻成本参考
```

根目录中的 [`release.zip`](release.zip) 是发布文件归档。使用前建议对照 [`release`](release/) 目录确认归档版本是否包含所需文件。

## 制作流程

1. 83 键键盘主板尚未提供预导出的 Gerber。请在嘉立创 EDA 专业版中打开 [项目文件](release/pcb/jialichuang_eda/makey75_v3.epro2)，选中 `PCB1`，通过「文件 → 导出 → PCB 制板文件（Gerber）」导出主板 Gerber，再用新导出的 ZIP 下单。现有的 [`makey75_v3.zip`](release/pcb/gerber/makey75_v3.zip) 仅适用于 USB Hub（`PCB2`），请勿用它下单键盘主板。
2. 根据 [`release/pcb/bom`](release/pcb/bom/) 中的 BOM 采购并焊接元件。
3. 使用 [`release/plate/makey_75_plate.dwg`](release/plate/makey_75_plate.dwg) 加工定位板。若需要夹心棉，也可以把该图纸发给夹心棉定制商家，他们会帮你开出卫星轴区域。我定的fr4定位板是35一张，夹心棉是20一张。
4. 从 [`release/3d_print`](release/3d_print/) 选择对应上壳并打印全部所需结构件。不使用 Touch ID 时选择 `case_top_without_touchid.stl`；使用 Touch ID 时选择 `case_top_with_touchid.stl`，并按需要打印 Touch ID 相关结构件。
5. 安装 RP2040-Tiny、轴体、卫星轴、定位板和外壳，完成接线与整机组装。
6. 按下文步骤刷入固件，并使用 VIA 测试全部按键。

具体采购项目和价格见 [`release/物料成本.md`](release/%E7%89%A9%E6%96%99%E6%88%90%E6%9C%AC.md)。清单中的价格仅供参考，会随加工方式、数量、地区和时间变化；当前记录不含轴体与键帽。

## 刷写固件

固件适用于：

- Waveshare RP2040-Tiny
- Makey75 V3 83 键 PCB
- 7 x 12 键盘矩阵
- VIA 动态改键

刷写步骤：

1. 拔下 RP2040-Tiny 的 USB 线。
2. 按住 **BOOT** 按钮并重新插入 USB。
3. 电脑出现名为 `RPI-RP2` 的磁盘后松开 **BOOT**。
4. 将 [`Makey75_V3_VIA.uf2`](release/firmware/Makey75_V3_VIA.uf2) 复制到 `RPI-RP2`。
5. 复制完成后设备会自动重启，并显示为 `Makey75_V3` 键盘。

USB 设备信息：

```text
名称：Makey75_V3
VID：0x5348
PID：0x7576
```

## 使用 VIA

1. 使用 Chrome 或 Edge 打开 [VIA 网页端](https://usevia.app)。
2. 打开 VIA 设置，启用 **Design** 页面，并保持“使用 V2 版本配置”关闭。
3. 在 **Design** 页面加载 [`Makey75_V3_VIA.json`](release/firmware/Makey75_V3_VIA.json)。
4. 进入 **Configure** 页面，授权并连接 `Makey75_V3`。
5. 修改键位。配置会直接保存到键盘，无需重新刷写固件。

如果 VIA 无法识别键盘，请依次检查浏览器是否支持 WebHID、JSON 是否已正确加载，以及系统授权窗口中是否选择了 `Makey75_V3`。

## 默认功能

- 左下角物理 `F19` 键默认为 `MO(1)`，按住时进入第 1 功能层。
- `F19 + Esc` 进入 RP2040 bootloader，可用于后续重刷。
- VIA 提供 4 个动态层。

## 源文件

- [`config.yaml`](config.yaml)：带 PCB 网络定义的 Ergogen 配置
- [`layout.yaml`](layout.yaml)：便于阅读和调整的键盘布局配置
- [`footprints`](footprints/)：项目使用的自定义封装脚本
- [`output/pcbs/main.kicad_pcb`](output/pcbs/main.kicad_pcb)：生成的 KiCad PCB
- [`output/outlines`](output/outlines/)：板框 SVG 与 DXF

重新生成项目前，请先确认本地 Ergogen、KiCad 及相关脚本环境。已有输出可通过 [`scripts/preview.sh`](scripts/preview.sh) 进行预览处理。

## 注意事项

- 下单生产前请自行检查 PCB、Gerber、定位板尺寸和外壳公差。
- 首次通电前检查短路、二极管方向、轴座焊点和主控接线。
- 3D 打印件可能需要根据材料收缩率和打印机精度调整参数。
- Touch ID 相关部件的拆装可能造成硬件损坏，请自行评估风险。

## 致谢

本项目使用了 [QMK Firmware](https://qmk.fm/) 与 [VIA](https://www.caniusevia.com/) 生态。

touchid拆解以及组装，参考视频 https://www.youtube.com/watch?v=hz9Ek6fxX48
