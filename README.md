# Remove Checkerboard | 去除棋盘格背景

<!-- techdou-show:begin -->

![Remove Checkerboard — 去掉假棋盘格和浅色背景](.github/readme/techdou-show.webp)

识别图片里已经画进去的棋盘格或浅色纯底，去除背景后输出带透明通道的 PNG，也支持批量处理。

**可以这样问**

> 把这批图标里的假棋盘格背景去掉，分别导出成透明 PNG。

<!-- techdou-show:end -->


[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

A portable Agent Skill that removes backgrounds from images to produce **real transparent PNGs**. Auto-detects and handles two background types:

1. **Fake checkerboard**: AI generators (ChatGPT, Gemini, DALL·E) sometimes render the *visual symbol* of transparency (gray-white grid) as actual pixels instead of a real alpha channel.
2. **Solid/white background**: flat white or light-colored backgrounds that need to become transparent.

The script **auto-detects** which type — you don't choose.

### Quick start

```bash
# Default engine (rembg) - CPU works out of the box
python scripts/remove_checkerboard.py input.png -o ./output --feather 4

# Batch a folder (mixed checkerboard + white-bg images is fine)
python scripts/remove_checkerboard.py ./images -o ./output --feather 4

# AI asset pack batch (zero-model, instant; auto-falls back if unsuitable)
python scripts/remove_checkerboard.py ./sprites -o ./out --engine corner --feather 4
```

Batch mode skips `*_nobg` files and rejects inputs with the same stem. BiRefNet needs an NVIDIA GPU; its repository code is not trusted by default. Use `--trust-remote-code --birefnet-revision <reviewed-40-character-commit-SHA>` only when you explicitly choose to run that reviewed revision.

### Engines

| Engine | Quality | GPU | Speed | When |
|---|---|---|---|---|
| `rembg` (default) | Good | Not required | ~0.3s/img | General use; light subjects near bg color |
| `birefnet` | Best | Required | ~0.5s/img | Best edges when GPU available |
| `corner` | Subject-dependent | Not required | ~0.1s/img | Batch AI asset packs, uniform fake-transparent bg |
| `none` | Basic | Not required | ~0.1s/img | Offline preview, no models |

### When to trigger

- "Remove the checkered background"
- "Make white background transparent"
- "Extract subject from image"
- "去背景" / "去白底" / "棋盘格背景" / "假透明" / "抠图"
- AI-generated images where transparency looks broken

### Project structure

```text
remove-checkerboard/
├── SKILL.md                            Routing rules and detection logic
├── scripts/
│   ├── remove_checkerboard.py          Core: auto-detect + remove background
│   └── test_remove_checkerboard.py     Unit tests
└── references/
    ├── algorithm.md                    Detection algorithm explanation
    ├── engine-guide.md                 BiRefNet vs rembg engine comparison
    └── tuning.md                       Feather / threshold tuning guide
```

---

<a id="中文"></a>
## 中文

可移植 Agent Skill，从图片中去除背景，生成**真正的透明 PNG**。自动识别处理两类背景：

1. **假棋盘格**：AI 生成器（ChatGPT、Gemini、DALL·E）有时会把透明的视觉符号（灰白网格）渲染成真实像素，而不是真正的 alpha 通道。
2. **纯色/白底**：需要变透明的纯白或浅色背景。

脚本**自动识别**类型——无需手动选择。

### 快速开始

```bash
# 默认：rembg 引擎 + 羽化 4
python scripts/remove_checkerboard.py input.png -o ./output --feather 4

# 批量处理（跳过已有的 *_nobg 产物；同名不同扩展名会报错）
python scripts/remove_checkerboard.py ./images -o ./output --feather 4

# 仅 CPU（rembg，无需 GPU）
python scripts/remove_checkerboard.py input.png --engine rembg --feather 4
```

### 引擎对比

| 引擎 | 质量 | GPU | 速度 |
|---|---|---|---|
| `birefnet` | 最佳 | 必需 | 较慢 |
| `rembg`（默认） | 良好 | 不需要 | 较快 |

仅在明确同意执行已审查的 BiRefNet 仓库代码时，为 `--engine birefnet` 同时加上 `--trust-remote-code` 和 `--birefnet-revision`（完整 40 位 commit SHA）。

### 触发场景

- "去除棋盘格背景"
- "把白底变成透明"
- "从图片中抠出主体"
- AI 生成图片透明度看起来坏了

---

## License | 协议

MIT
