# 小伴桌宠 · 下载

一只跟你打字、握鼠标的 Windows 桌面小猫。

**[查看最新公开版本](https://github.com/GXLEMOATIONAL/deskcat-releases/releases/latest)**

本仓库只用于公开下载。发行页提供 Windows x64 便携版、版本更新说明和 `SHA256SUMS.txt`，不公开小伴的开发源码或提交历史。

## 使用

适用于 Windows 10 / 11（64 位）。下载 `DeskCat-*-win-x64.exe` 后直接运行，无需安装或登录。升级时，先从托盘退出旧版，再把新版放进旧版所在目录运行，以沿用「小伴数据」。

v1.2.3 和 v1.2.4 的应用内更新仍使用原发行地址；公开用户请从本页手动下载。

## 校验文件

用 PowerShell 执行 `Get-FileHash -Algorithm SHA256` 并传入下载的 EXE 文件路径，将结果与同一发行页的 `SHA256SUMS.txt` 比对。

## 第三方许可

便携版附带第三方许可文本。随包的输入组件对应 [uiohook-napi 1.5.5 官方上游源码包](https://registry.npmjs.org/uiohook-napi/-/uiohook-napi-1.5.5.tgz)，其中包括绑定构建文件、头文件和 LGPL 许可的 libuiohook 源码。组件可编译为 Windows x64 原生模块，并在解包后的 `resources/app.asar.unpacked/node_modules/uiohook-napi` 中替换。
