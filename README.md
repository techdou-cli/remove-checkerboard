# Remove Checkerboard | 去除棋盘格背景

<!-- techdou-show:begin -->

[English](README.en.md)

![Remove Checkerboard 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

把画进图片的假棋盘格、白底或浅色纯底变成透明背景，导出带 Alpha 通道的 PNG。脚本会逐张识别背景，同一批可以混用不同背景的图片。

## 安装依赖

~~~bash
# 基础依赖，供 corner 和 none 引擎使用
pip install pillow numpy scipy

# 默认 rembg 引擎
pip install rembg onnxruntime

# 可选的 BiRefNet 引擎，需要 NVIDIA 显卡
pip install torch torchvision transformers einops kornia
~~~

可选安装 `opencv-python` 加速形态处理和邻接填充，缺少时会用 Pillow。`rembg` 首次使用会下载约 176 MB 的模型，存到 `~/.u2net/`。

## 快速开始

在仓库根目录执行。以下示例依次处理单张图、批量图片、指定默认引擎的单张图，以及背景均匀的素材包。

~~~bash
python scripts/remove_checkerboard.py input.png -o ./output --feather 4
python scripts/remove_checkerboard.py ./images -o ./output --feather 4
python scripts/remove_checkerboard.py input.png --engine rembg --feather 4
python scripts/remove_checkerboard.py ./sprites -o ./out --engine corner --feather 4
~~~

批处理会跳过文件名以 `_nobg` 结尾的产物。如果输入只有扩展名不同，比如 `card.png` 和 `card.jpg`，程序会在写文件前报错。

## 引擎对比

| 引擎 | 适用情况 | GPU 要求 |
| --- | --- | --- |
| `rembg`（默认） | 通用抠图，主体和背景颜色接近时优先用它 | 支持 CPU |
| `birefnet` | 需要模型细化边缘，首次成功加载会下载约 900 MB 的模型 | NVIDIA CUDA |
| `corner` | 角落颜色一致的素材包，通过取样去底，可直接运行而无需下载模型 | 无 |
| `none` | 离线快速预览，用基础算法去底 | 无 |

`corner` 取样点碰到主体且颜色超过两种时会回退到常规流程。已经带真实透明通道的图片会跳过此引擎。白色或浅色主体接近背景时，优先用 `rembg`，避免吃掉主体。

BiRefNet 涉及执行模型仓库代码。只有得到明确授权并完成版本审查后，才把 `--trust-remote-code --birefnet-revision <reviewed-40-character-commit-SHA>` 与 `--engine birefnet` 一起使用。默认会阻止远程代码加载并使用无模型回退路径。详见[引擎指南](references/engine-guide.md)。

## 检查结果

打开导出的 PNG，确认背景确实透明、主体没有被挖空，边缘没有棋盘格残留。`--feather 4` 是推荐的边缘羽化设置。调到 `0` 时边缘更硬，调到 `8` 时细线可能发虚。更多例子见[参数调整](references/tuning.md)和[背景检测原理](references/algorithm.md)。

## 项目文件

- [SKILL.md](SKILL.md) 说明 Agent 的使用条件、引擎和依赖。
- [scripts/remove_checkerboard.py](scripts/remove_checkerboard.py) 是处理入口。
- [scripts/test_remove_checkerboard.py](scripts/test_remove_checkerboard.py) 覆盖背景检测、批次冲突和 BiRefNet 授权回退。

~~~bash
python scripts/test_remove_checkerboard.py
python -m pytest scripts/test_remove_checkerboard.py -v
~~~

## 许可证

[MIT](LICENSE)。
