# Keygap 构建产物

本仓库只放编译产物，源码见 `projects/keygap`（STEP5 版）和 `projects/keygap-deepseek`（DeepSeek 版）。

Keygap 是一个 100% 本地、无网络权限的 Android 密码管理器。仓库里有两套独立实现，各对应一个 tag：

| Tag | 源码来源 | 说明 |
|---|---|---|
| `v1.0.0` | STEP5 | 首个构建版本 |
| `v1.0.0-deepseek` | **DeepSeek** | 同一项目的另一套实现，源码由 DeepSeek 生成 |

两版包名都是 `io.keygap.app`，**安装时会互相覆盖**，别同时装。

## 文件

- `keygap-debug.apk` / `keygap-deepseek-debug.apk` — Debug 构建，Android Debug 证书签名，可直接安装
- `keygap-release-unsigned.apk` / `keygap-deepseek-release-unsigned.apk` — Release 构建（R8 已收缩），未签名

## 共同参数

| 项 | 值 |
|---|---|
| 包名 | `io.keygap.app` |
| versionCode / versionName | 1 / 1.0.0 |
| minSdk / targetSdk | 26 / 35 |
| 权限 | 只有 AGP 自动生成的 `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`，**无 INTERNET** |
| 原生库 | 四个 ABI 齐全（arm64-v8a / armeabi-v7a / x86 / x86_64），含 argon2 与 conscrypt |

## 单元测试

两版都跑过 `:core:storage:testDebugUnitTest`，各 6 个用例全过（KeygapFormatTest，验证 .keyg 容器字节布局与编解码）。

## 还没做的验证

Argon2 派生时延、64 MiB native 分配、剪贴板 30 秒自动清空、后台 2 分钟自动锁定 —— 只能在真机上测，构建机跑不了。
