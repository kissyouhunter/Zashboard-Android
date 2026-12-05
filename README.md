# Zashboard & MetaCubeX Android

![GitHub Release](https://img.shields.io/github/v/release/kissyouhunter/Zashboard-Android)
![GitHub Downloads](https://img.shields.io/github/downloads/kissyouhunter/Zashboard-Android/total)

基于 [Capacitor](https://capacitorjs.com/) 和 GitHub Actions 自动构建的 Android 客户端，将 **Zashboard** 与 **MetaCubeX (metacubexd)** 两款 Mihomo / Clash 面板打包为独立的原生 APK，方便在 Android 设备上直接管理代理核心。

## ✨ 特性

- **双面板独立打包**：单次构建同时产出 Zashboard 与 MetaCubeX 两个独立 APK，互不冲突，可同时安装。
- **自动同步上游**：每次构建直接拉取上游最新 Release 产物，并自动读取上游 `package.json` 版本号生成 `versionName` 与递增 `versionCode`。
- **支持 HTTP / HTTPS**：已开启 `usesCleartextTraffic` 与混合内容支持，局域网内通过 HTTP 直连 Mihomo/Clash 控制端口无需额外配置。
- **原生应用图标**：自动提取上游 PWA 图标并生成完整的 Android 自适应图标（Adaptive Icon）。
- **固定签名平滑升级**：Release APK 使用统一密钥库签名，后续版本可直接覆盖安装，保留本地配置与连接记录。

## 📦 应用信息

| 应用名称 | 包名 (Application ID) | 上游项目 | 产物命名 |
| :--- | :--- | :--- | :--- |
| **Zashboard** | `com.zashboard.app` | [Zephyruso/zashboard](https://github.com/Zephyruso/zashboard) | `zashboard-v<version>-release.apk` |
| **MetaCubeX** | `com.metacubex.app` | [MetaCubeX/metacubexd](https://github.com/MetaCubeX/metacubexd) | `metacubex-v<version>-release.apk` |

## 📥 下载与安装

1. 前往本仓库的 [Releases 页面](https://github.com/kissyouhunter/Zashboard-Android/releases/latest) 下载对应 APK。
2. 在 Android 设备上安装（已有旧版本直接覆盖安装即可，无需卸载）。

## ⚙️ 使用说明

打开应用后，填写你的 Mihomo / Clash 外部控制（External Controller）地址即可连接：

- **服务器地址**：`http://<YOUR_IP>:9090` 或 `https://<YOUR_IP>:9443`
- **Secret**：如服务端配置了 `secret`，填入对应密钥；未配置则留空。

## 🛠️ Fork 自行构建

如果你想 Fork 本仓库并使用自己的签名证书构建，请在仓库的 **Settings → Secrets and variables → Actions** 中添加以下 Secrets：

| Secret 名称 | 说明 |
| :--- | :--- |
| `KEYSTORE_FILE` | Keystore 文件的 Base64 编码字符串 |
| `KEYSTORE_PASSWORD` | Keystore 密码 |
| `KEY_ALIAS` | 密钥别名（Alias） |
| `KEY_PASSWORD` | 密钥密码 |

### 生成签名与 Base64 编码

```bash
# 1. 生成 keystore（按提示输入密码和信息）
keytool -genkey -v -keystore release.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000

# 2. 将 keystore 转为单行 Base64，输出内容填入 KEYSTORE_FILE
base64 -w 0 release.keystore
