# AppLibrary

个人项目 iOS / iPadOS 自签分发软件源，兼容全能签 / 轻松签 / AltStore / SideStore。

> [!IMPORTANT]
> **注意**：本仓库仅用于分发个人项目的脱敏未签名安装包（不含任何源码）。安装包及展示信息**不包含、不提供、也不分发任何受版权保护的音频或影音内容**；实际播放资源均来自用户个人 NAS 曲库，相关版权归原作者及版权方所有。

## 订阅源地址

```text
https://raw.githubusercontent.com/PANGPANGDigital/AppLibrary/main/apps.json
```

## 收录应用

| 应用 | Bundle ID | 当前版本 | 最低系统 |
| :--- | :--- | :---: | :---: |
| **ClefMusic**（飞牛 fnOS 音乐播放器） | `com.ClefMusic.app` | `0.3.11` | iOS / iPadOS 26.0+ |

## 安装与更新说明

- 在全能签 / 轻松签 / AltStore 中添加上方订阅源地址即可自动检测更新。
- 首次从 Xcode 开发签名版本切换到 P12 自签版本时，因签名证书不同需先卸载旧版一次；后续使用同一套 P12 与相同 Bundle ID 即可直接覆盖更新。
