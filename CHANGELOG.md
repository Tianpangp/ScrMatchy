# 版本更新记录 · Changelog

## 1.0.1

### 简体中文

- 修复手动校准开始时白场亮度读数不稳定的问题。遇到部分颜色超出目标屏范围时，可用的 ICC 仍会保留。
- 缩短「导出诊断包」等按钮的文字。空间不足时，按钮会换行，完整显示操作名称。
- 补齐英文界面的校准提示和诊断报告文案。

### English

- Fixed inconsistent brightness readings at the start of manual calibration. A usable ICC profile is retained when some colors fall outside the target display’s range.
- Shortened labels such as “Export diagnostics.” Buttons wrap when space is limited so their full labels stay visible.
- Completed English translations for calibration messages and diagnostic reports.

## [1.0.0](https://github.com/Tianpangp/ScrMatchy/releases/tag/1.0.0)

### 简体中文

- 首个桌面版本，提供 Apple 芯片 Mac 和 Windows x64 下载。
- 支持自动和手动校准、复用已保存的基准，以及应用和恢复 ICC。

### English

- First desktop release for Apple silicon Macs and Windows x64.
- Supports automatic and manual calibration, reusing a saved reference display, and applying or restoring ICC profiles.
