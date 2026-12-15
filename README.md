# Kivy (Linux Improvements)

Kivy improved version for Linux with all the fixes (including Wayland/Sway DPI and fractional `dp`/`sp` scaling, and dynamic scale resize/`glViewport` updates).

## Install Latest Wheel

Pre-built Linux wheels are published in the [`latest-wheels`](https://github.com/T-Dynamos/kivy/releases/tag/latest-wheels) release.

Install directly with `pip` (Python 3.14, x86_64):

```bash
pip install --force-reinstall https://github.com/T-Dynamos/kivy/releases/download/latest-wheels/kivy-3.0.0.dev0-cp314-cp314-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl
```

Or download and install with `gh`:

```bash
gh release download latest-wheels -R T-Dynamos/kivy -p "*.whl"
pip install --force-reinstall kivy-3.0.0.dev0-cp314-cp314-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl
```
