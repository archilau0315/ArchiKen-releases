# ArchiKen Releases · 筑审通安装包分发

本仓库只存放 **桌面客户端安装包**，源代码私有。此仓库不包含任何源码。
This repository hosts **desktop installers only**. Source code is private.

## 下载 / Download

前往 Releases 页面下载最新版 / Go to the Releases page:

- `ArchiKen-Setup-0.2.4.exe` — Windows 10/11 x64，约 191 MB
- `latest.yml` — 自动更新元数据 / auto-update metadata

系统要求 / Requirements：Windows 10 / 11 64 位，建议 8 GB 以上内存。

## 说明 / Notes

- 安装包暂未做代码签名，Windows SmartScreen 可能提示“未知发布者”：点“更多信息 → 仍要运行”。
  The installer is not code-signed yet; on SmartScreen choose "More info → Run anyway".
- 启动后会自动检查新版本 / The app checks for updates on launch.
- 反馈与授权：kbitai_ai@126.com

## 校验 / Verify

```powershell
Get-FileHash .\ArchiKen-Setup-0.2.4.exe -Algorithm SHA256
```

## 许可 / License

ArchiKen 为专有软件，版权所有 © 2026 kbitai.com.cn，保留所有权利。
安装目录 `resources\` 下随附 `LICENSE.txt`（许可协议）与 `THIRD-PARTY-LICENSES.txt`（第三方开源组件声明）。
在线版：https://www.kbitai.com.cn/aitools/archiken/licenses.html

ArchiKen is proprietary software, © 2026 kbitai.com.cn. `LICENSE.txt` and `THIRD-PARTY-LICENSES.txt` are bundled under the installation `resources` folder.