# Disable Android Developer Verification

**Languages:** [English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

---

## English

A small utility that disables the **developer verification** introduced in Android 17, so that developer-oriented testing and debugging can proceed on a device you control. Two package-name variants are provided; they contain the same minimal logic and differ only in the application package, which is selected to match the relevant system component.

### Packages

| File | Package name | App label | Size | MD5 |
|---|---|---|---:|---|
| bins/disable-adv-verifier.apk | `com.google.android.verifier` | DisableADV | 8,619 B | `56290cb0f7ba65e55436cb8b2d002309` |
| bins/disable-assc-safetycore.apk | `com.google.android.safetycore` | DisableASSC | 8,619 B | `57e8a0c50f590709569d4c38f25cb575` |

### Install

```bash
adb install bins/disable-adv-verifier.apk
# or
adb install bins/disable-assc-safetycore.apk
```

Open the app once to apply the setting on your own device. No source code is shipped; the application is a minimal, single-activity package.

### Compatibility limitations

- This tool **does not work on devices shipped with Android 17 preinstalled**.
- It may only apply to the ADV component that was automatically installed on devices running an earlier Android version.
- Manual uninstallation of the relevant component may be required.

### Repository layout

```
bins/   Two package-name variants (verifier / safetycore)
```

### License and terms

Licensed under the MIT License — see [LICENSE](LICENSE). Terms: [DISCLAIMER.md](DISCLAIMER.md). This tool is intended for lawful use on your own device and for testing only. Disabling a platform protection changes the device's security posture; understand the consequences before proceeding.

---

## 简体中文

一个用于禁用 Android 17 新增**开发者验证**的小工具，方便在你自己控制的设备上进行开发者测试与调试。提供两个包名变体，逻辑相同、仅应用包名不同，以便匹配对应的系统组件。

### 安装包

| 文件 | 包名 | 应用名 | 大小 | MD5 |
|---|---|---|---:|---|
| bins/disable-adv-verifier.apk | `com.google.android.verifier` | DisableADV | 8,619 B | `56290cb0f7ba65e55436cb8b2d002309` |
| bins/disable-assc-safetycore.apk | `com.google.android.safetycore` | DisableASSC | 8,619 B | `57e8a0c50f590709569d4c38f25cb575` |

### 安装

```bash
adb install bins/disable-adv-verifier.apk
# 或
adb install bins/disable-assc-safetycore.apk
```

在自己的设备上打开一次即可应用设置。本项目不附源码，应用为最小的单 Activity 包。

### 适用性限制

- 本工具在**预装 Android 17 的设备上不可用**。
- 它可能只适用于较低版本设备上被自动安装的 ADV 程序。
- 相关组件可能需要手动卸载。

### 仓库结构

```
bins/   两个包名变体（verifier / safetycore）
```

### 许可证与条款

采用 MIT 许可证，见 [LICENSE](LICENSE)；使用条款见 [DISCLAIMER.md](DISCLAIMER.md)。本工具仅供在你自己的设备上合法使用及测试。禁用平台保护会改变设备的安全状态，请在了解后果后再操作。

---

## 繁體中文

一個用於停用 Android 17 新增**開發者驗證**的小工具，方便在你自己控制的裝置上進行開發者測試與除錯。提供兩個套件名稱變體，邏輯相同、僅應用程式套件不同，以便對應相關的系統元件。

### 安裝檔

| 檔案 | 套件名稱 | 應用程式名稱 | 大小 | MD5 |
|---|---|---|---:|---|
| bins/disable-adv-verifier.apk | `com.google.android.verifier` | DisableADV | 8,619 B | `56290cb0f7ba65e55436cb8b2d002309` |
| bins/disable-assc-safetycore.apk | `com.google.android.safetycore` | DisableASSC | 8,619 B | `57e8a0c50f590709569d4c38f25cb575` |

### 安裝

```bash
adb install bins/disable-adv-verifier.apk
# 或
adb install bins/disable-assc-safetycore.apk
```

在自己的裝置上開啟一次即可套用設定。本計畫不附原始碼，應用程式為最小的單一 Activity 套件。

### 適用性限制

- 本工具在**預裝 Android 17 的裝置上不可用**。
- 它可能只適用於較低版本裝置上被自動安裝的 ADV 程式。
- 相關元件可能需要手動解除安裝。

### 倉庫結構

```
bins/   兩個套件名稱變體（verifier / safetycore）
```

### 授權條款與條件

採用 MIT 授權條款，見 [LICENSE](LICENSE)；使用條款見 [DISCLAIMER.md](DISCLAIMER.md)。本工具僅供在你自己的裝置上合法使用及測試。停用平台保護會改變裝置的安全狀態，請在了解後果後再操作。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
