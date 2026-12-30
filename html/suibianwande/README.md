# 随便玩 · 浏览器小工具

无需安装，打开下面的 HTML 文件即可使用。工具在浏览器本地运行，不会把文件或文本上传。

- [工具首页](index.html)：快速进入所有工具。
- [DevKit](devkit.html)：JSON、正则、文本 Diff、编码、时间戳、颜色等开发工具。
- [Markdown 编辑器](markdown.html)：边写边预览，支持本地打开、自动保存、下载和打印。
- [PDF 工具箱](pdf.html)：本地 PDF 阅读、文件队列、打印，以及文本/图片打印为 PDF。
- [图片工作台](image.html)：本地图片缩放、压缩和 JPEG / WebP / PNG 格式转换。
- [日常效率工具](daily.html)：加密随机密码、WCAG 颜色对比度检查、专注计时器。
- [CSV / TSV 工作台](data.html)：本地表格预览、筛选、排序，并导出 CSV 或 JSON。
- [计算与单位工作台](calc.html)：表达式计算、单位换算、比例分摊和计算历史。
- [本地任务看板](board.html)：待办、进行中、已完成列，支持拖拽、优先级、搜索和 JSON 导出。
- [临时记录本](notepad.html)：多份草稿、行字统计、文本打开导出和专注模式。
- [日期与日程工作台](date.html)：日期差值、工作日推算、倒计日和星期/周数查询。
- [世界时钟与时区换算](timezone.html)：多时区实时显示和指定时间换算。
- [IPv4 / CIDR 工作台](network.html)：网络地址、掩码、可用主机范围和批量 IP 检查。
- [Cron 表达式工作台](cron.html)：5 字段表达式解析、字段解释和未来执行时间预览。
- [二维码工作台](qrcode.html)：文本、链接、Wi-Fi 和联系人名片二维码，本地生成并下载 PNG。
- [简易图示工作台](diagram.html)：本地底图标注、连线、矩形、文字标签和 PNG 导出。
- [二维码 / 条形码扫描](scanner.html)：摄像头或图片识别二维码、EAN、Code 128 等格式（依赖浏览器支持）。
- [正则表达式实验室](regexlab.html)：实时匹配高亮、捕获分组、替代预览和常用模板。
- [本地文件检视器](fileviewer.html)：文本、图片、音视频预览与二进制十六进制摘要。

PDF 阅读使用浏览器内置阅读器；文本和图片转 PDF 使用浏览器打印对话框中的“保存为 PDF”。本工具箱不上传文件，也不提供 PDF 合并或拆分页编辑。

图片处理使用浏览器 Canvas；密码生成使用 Web Crypto，生成结果不会保存在页面中。
CSV 导出默认对可能被电子表格执行的公式添加安全前缀；JSON 导出保留字段原值。

二维码编码器 `vendor/qrcode-utf8.js` 来自 `qrcode-generator`，遵循 MIT 许可，许可文本见 `vendor/LICENSE-qrcode-generator.txt`。
