# Remove Checkerboard | 去除棋盘格背景

<!-- techdou-show:begin -->

[简体中文](README.md)

![Remove Checkerboard project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Remove baked-in checkerboards, white backgrounds, or other light solid backgrounds and export PNGs with a real alpha channel. The script detects the background of each image, so a batch can contain mixed background types.

## Install dependencies

~~~bash
# Core dependencies for the corner and none engines
pip install pillow numpy scipy

# Default rembg engine
pip install rembg onnxruntime

# Optional BiRefNet engine, requires an NVIDIA GPU
pip install torch torchvision transformers einops kornia
~~~

Optional `opencv-python` speeds up morphology and flood-fill operations. The script uses Pillow when OpenCV is unavailable. The first `rembg` run downloads a model of about 176 MB into `~/.u2net/`.

## Quick start

Run these examples from the repository root. They show a single image, a batch of images, a single image with the default engine selected explicitly, and a sprite pack with a uniform background.

~~~bash
python scripts/remove_checkerboard.py input.png -o ./output --feather 4
python scripts/remove_checkerboard.py ./images -o ./output --feather 4
python scripts/remove_checkerboard.py input.png --engine rembg --feather 4
python scripts/remove_checkerboard.py ./sprites -o ./out --engine corner --feather 4
~~~

Batch mode skips generated files whose stems end in `_nobg`. It rejects inputs with colliding stems, such as `card.png` and `card.jpg`, before writing outputs.

## Engines

| Engine | When to use it | GPU requirement |
| --- | --- | --- |
| `rembg` (default) | General cutouts, including light subjects close to the background color | CPU supported |
| `birefnet` | Model-based edge refinement. The first successful load downloads about 900 MB | NVIDIA CUDA |
| `corner` | Uniform asset packs whose corner colors represent the background. Runs without downloading a model | None |
| `none` | Quick offline preview using basic background removal | None |

`corner` falls back to the standard pipeline when its sampled corners hit the subject and the samples contain more than two colors. It skips images that already have an alpha channel. Use `rembg` when subject colors are close to the background.

BiRefNet involves executing code from the model repository. Use `--trust-remote-code --birefnet-revision <reviewed-40-character-commit-SHA>` with `--engine birefnet` only after review and explicit authorization of that revision. By default, remote code loading is blocked and the script takes the non-model fallback path. See the [engine guide](references/engine-guide.md).

## Verify the result

Open the exported PNG and check the transparency, the integrity of the subject, and the edges for leftover checkerboard pixels. `--feather 4` is the recommended edge setting. At `0`, edges are sharper. At `8`, fine strokes can become soft. See [tuning](references/tuning.md) and the [detection algorithm](references/algorithm.md) for more detail.

## Project files

- [SKILL.md](SKILL.md) covers agent usage, engines, and dependencies.
- [scripts/remove_checkerboard.py](scripts/remove_checkerboard.py) is the processing entry point.
- [scripts/test_remove_checkerboard.py](scripts/test_remove_checkerboard.py) tests detection, batch collisions, and the BiRefNet authorization fallback.

~~~bash
python scripts/test_remove_checkerboard.py
python -m pytest scripts/test_remove_checkerboard.py -v
~~~

## License

[MIT](LICENSE).
