# 票易合 v0.4.0 正式版

## 中文说明

本次版本在原有发票 PDF 合并与排版功能基础上，增加了多项实用功能，改进了票据识别、打印和排版体验。

### 新增功能

- **行程单专用排版**：新增「首张为行程单（仅取上半部分）」选项。启用后，仅对第一份 PDF 取上半部分进行排版，避免行程单内容缩小；后续发票保持原有处理逻辑。
- **单张发票旋转**：支持对台账中的单张发票进行 90° 顺时针、90° 逆时针、180° 旋转及恢复原方向。
- **应用内打印**：无需先保存并打开合并后的 PDF，可直接从应用调用系统打印对话框。
- **本地 OCR 回退**：支持通过 RapidOCR 和 ONNX Runtime 对图片票据及扫描件 PDF 进行离线识别。

### 功能改进

- 优化 PDF 合并、预览和打印流程。
- 改进 OCR 识别结果的置信度判断和异常降级处理。
- 优化 Windows 打包流程及运行时配置文件管理。
- 改进 macOS 打包流程，增加安装包体积检查。
- 补充项目规范文档、测试脚本和使用说明。

### 平台支持

- Windows 64 位
- macOS Intel（x64）
- macOS Apple Silicon（arm64）

### 发行说明

本版本为个人维护的功能扩展版本，基于原项目 Fork 开发。

---

## English Release Notes

# Invoice Tool v0.4.0

This release extends the original PDF invoice merging and layout application with improvements to invoice recognition, printing, and document processing.

### New Features

- **Itinerary layout mode**: Optionally use only the upper half of the first PDF page for itinerary documents, while keeping subsequent invoices unchanged.
- **Per-invoice rotation**: Rotate individual invoices clockwise, counter-clockwise, or 180 degrees, with the ability to restore the original orientation.
- **In-app printing**: Print merged documents directly through the system print dialog.
- **Local OCR fallback**: Offline invoice recognition for image files and scanned PDFs using RapidOCR and ONNX Runtime.

### Improvements

- Improved PDF merging, preview, and printing workflows.
- Enhanced OCR confidence checks and failure handling.
- Improved Windows packaging and runtime configuration management.
- Added macOS package size checks and build optimizations.
- Expanded specifications, test scripts, and documentation.

### Supported Platforms

- Windows 64-bit
- macOS Intel (x64)
- macOS Apple Silicon (arm64)

This is an independently maintained feature-enhanced fork of the original project.