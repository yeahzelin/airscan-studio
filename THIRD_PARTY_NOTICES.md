# 第三方组件与许可声明

本项目原创部分由 yeahzelin 以 MIT 许可发布（见 [LICENSE](LICENSE)）。以下第三方组件按各自许可证再分发，许可证全文副本位于 `licenses/` 目录。

## 1. AirScan-QR（MIT）

- 来源：<https://github.com/topcss/AirScan-QR>
- 版权声明：MIT License © Jack / topcss
- 使用方式：本项目参考并改编了其 v1.0（顺序二维码、喷泉二维码）与 v1.1（libcimbar 集成）的协议设计、界面思路与部分实现代码。
- 说明：核查时上游仓库根目录没有独立 `LICENSE` 文件，但其 README 末尾明确写明 “MIT License © Jack/topcss”（v1.0 / v1.1，HEAD `dc9ab8e`）。本项目的 [LICENSE](LICENSE) 已保留上述版权声明与 MIT 许可条款。

## 2. libcimbar（MPL-2.0）

- 来源：<https://github.com/sz3/libcimbar>
- 涉及文件：`cimbar_js.js`、`cimbar_js.wasm`（已内联进 `index.html`，为来自 AirScan-QR v1.1 的未修改构建产物）
- 许可证：Mozilla Public License Version 2.0（MPL-2.0），全文见 [licenses/MPL-2.0.txt](licenses/MPL-2.0.txt)
- 说明：MPL-2.0 仅适用于上述文件，本项目原创代码仍按 MIT 发布。上述文件的源码可从上游仓库 <https://github.com/sz3/libcimbar> 获取；如需重新构建，请使用上游源码及构建脚本。

## 3. jsQR 1.4.0（Apache-2.0）

- 来源：<https://github.com/cozmo/jsQR>
- 涉及文件：内联的 `jsQR.min.js`（jsDelivr 提供的 1.4.0 压缩版）
- 许可证：Apache License 2.0，全文见 [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt)

## 4. qrcode-generator 1.4.4（MIT）

- 来源：<https://github.com/kazuhikoarase/qrcode-generator>
- 版权声明：Copyright (c) 2009 Kazuhiko Arase
- 涉及文件：内联的 `qrcode.js`
- 许可证：MIT，全文见 [licenses/qrcode-generator-MIT.txt](licenses/qrcode-generator-MIT.txt)

## 5. 其他

- 页面 UI、样式、图标与文档为原创；图标在运行时程序化生成，未使用外部图片素材。
- “QR Code” 是 DENSO WAVE INCORPORATED 的注册商标。
