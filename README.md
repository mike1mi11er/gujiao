# 故交 · Gujiao

私人关系管理交互原型。用语音、文字或截图记录联系人，见面前回顾上次交流和待办。

<img src="screens/login.png" width="245" alt="登录"> <img src="screens/preview.png" width="245" alt="主页"> <img src="screens/add.png" width="245" alt="导入菜单">

## 运行

下载仓库并解压，用 Edge 或 Chrome 打开 index.html，选择访客体验。输入「今晚见谁」或点击加号导入图片、TXT 或单人 VCF。核对字段后保存。

## 数据与限制

- 本机登录仅演示界面。联系人保存在页面内存中，刷新即清空。
- 查询和字段提取使用本地规则。图片通过内嵌 Tesseract.js 和中英文模型本地识别。
- 语音输入需麦克风权限，浏览器可能通过在线服务转写。拍照取决于设备支持。
- Inter 和 Noto Sans SC 的授权说明嵌入 HTML。Tesseract.js 和核心库授权见 licenses。
