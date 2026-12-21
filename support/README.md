# Test Bench Support Documentation / 测试台技术支持文档

This directory organizes installation, commissioning, troubleshooting, and repair documents by test bench series.

本目录按测试台系列分类管理安装、调试、故障排查与维修文档。

## Folder Structure / 目录结构

| Directory | Test Bench Series | Description | Documentation |
| --- | --- | --- | --- |
| [`type-d/`](./type-d/) | **Type-D** (e.g. `YC-1893D`) | Complete set of 21 PDF repair guides, power supply requirements, and consolidated manuals. | [中文手册](./type-d/README.md) · [English Guide](./type-d/README_EN.md) |
| [`type-g/`](./type-g/) | **Type-G** | Reserved for future Type-G test bench documentation. | [README](./type-g/README.md) |

## Adding New Documents / 添加新文档

- Place **Type-D** documents inside [`type-d/`](./type-d/).
- Place **Type-G** documents inside [`type-g/`](./type-g/).
- When adding documents for a new test bench series, create a matching lowercase folder (e.g., `type-x/`) and add an entry to the table above.
- Keep `README.md` (and `README_EN.md` if bilingual) inside each series folder so relative links stay self-contained.
