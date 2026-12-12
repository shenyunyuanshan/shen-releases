# Shen 神韵 · Android

[下载最新正式版](https://github.com/shenyunyuanshan/shen-releases/releases/latest) · [历史版本](https://github.com/shenyunyuanshan/shen-releases/releases)

Shen 是一款 Android 题库与作业管理应用，支持导入题库、按章节练习、错题复习和模拟考试。支持 Android 6.0 及以上。

## 安装与更新

在发布页的 Assets 中选择以 `.apk` 结尾的安装包，下载后打开并按系统提示确认安装。已有同签名版本可直接更新，建议先在设置中导出备份。如果出现签名冲突，请保留旧应用和数据，先核对安装包来源。

启动 Shen 后，应用会检查新版。也可前往「设置 → 应用更新 → 检查更新」。如果网络暂时无法连接更新服务，请使用上方下载链接。

## 发布校验

正式包的应用 ID 为 `app.shen.study`，签名证书 SHA-256 为 `AC73C338BF4CA67227A79DE72FC4230A832E0B1DC4D559F2D7582BF70003DF25`。每个版本的 APK 文件校验值见对应发布页。

维护者将新签名包作为 `Shen.apk` 提交至 main，可同时添加 `notes/版本号.md`。发布工作流检查应用 ID、正式签名和递增的构建号，从 APK 读取版本信息，生成带构建号的发布标签，并校验公开下载的文件。
