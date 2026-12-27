# 光桥 AirScan Studio

把一块屏幕变成光传输发射器：发送端显示 Cimbar 彩色图标矩阵码或动态二维码，接收端用摄像头 / 屏幕录制读取，在设备间离线传输文件。全部逻辑打包进一个 HTML，纯本地运行。

**在线体验（GitHub Pages）**：<https://yeahzelin.github.io/airscan-studio/>

## 功能

- **三引擎**：Cimbar 矩阵码（libcimbar WASM）、喷泉二维码（丢帧免重传）、顺序二维码；默认使用 Bm 720×1024 竖幅
- **按内容自动选码**：少量数据自动切换到顺序二维码 / 喷泉二维码 / Cimbar Bu，较大文件使用 Bm 竖幅，提高识别成功率
- **接收端自动识别**：默认同时扫描 Cimbar 与二维码，自动识别顺序码、喷泉码及 Cimbar 各码型；也可手动限定引擎
- **低分辨率适配**：一键切换 Cimbar `Bu` 小画幅 736×637@8 FPS、单码大字喷泉码或低速顺序码
- **多后置镜头切换**：自动识别并切换后置主摄 / 超广角 / 长焦（取决于浏览器暴露的镜头）；摄像头视频流使用浏览器默认设置，优先保证手机端流畅度
- **设备预检**：检查安全上下文、WASM、WebGL、Worker、摄像头与屏幕录制 API；用真实编码器生成码图，模拟 360p–1080p 回灌解码，并支持摄像头实拍检测
- **单文件离线 + PWA**：HTML、WASM、二维码库全部内联；Chrome / Edge 可「安装」为桌面应用

## 快速上手

1. 打开在线页面，或下载 `index.html` 后用 Chrome / Edge 打开。直接双击本地文件也可运行；摄像头 / 屏幕录制建议使用 HTTPS 或 `localhost`。
2. 发送端选择引擎并选中文件，另一台设备打开页面切到接收端，对准屏幕或共享屏幕画面。
3. 首次使用可先点「设备预检」，按建议选择码型与帧率。

## 致谢与许可

- 改编自 [topcss/AirScan-QR](https://github.com/topcss/AirScan-QR)（MIT，原作者 Jack / topcss）的 v1.0 与 v1.1，已在 `LICENSE` 中保留原版权声明；本项目为独立改编仓库，并非 GitHub Fork。
- Cimbar 编解码使用 [sz3/libcimbar](https://github.com/sz3/libcimbar)（MPL-2.0）的 WASM 构建产物；二维码识别使用 [jsQR](https://github.com/cozmo/jsQR)（Apache-2.0）；二维码生成使用 [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（MIT）。
- 本项目以 MIT 许可发布，完整条款与第三方声明见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
