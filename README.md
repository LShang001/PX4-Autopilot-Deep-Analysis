# PX4 Autopilot 源码深度分析

> 📅 分析日期: 2026-06-16
> 🔗 源码仓库: https://github.com/PX4/PX4-Autopilot

---

## 📁 文件清单

| 文件 | 内容 |
|------|------|
| [01_项目概览.md](./01_项目概览.md) | 仓库基本信息、许可、构建系统概览 |
| [02_目录结构详解.md](./02_目录结构详解.md) | 完整目录树 + 33个子模块说明 |
| [03_开发平台分析.md](./03_开发平台分析.md) | NuttX RTOS / ARM / Linux 平台体系 |
| [04_编译与烧录.md](./04_编译与烧录.md) | Makefile→CMake→Ninja 全流程 |
| [05_代码统计.md](./05_代码统计.md) | 14,172文件 / 100万行代码量化分析 |

---

## 🚀 快速开始

```bash
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
cd PX4-Autopilot
make px4_sitl gz_x500          # SITL 仿真
make px4_fmu-v5_default upload # 编译并烧录 Pixhawk 4
```
