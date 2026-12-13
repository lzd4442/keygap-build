# Keygap 构建产物

本仓库只放编译产物，源码见 `projects/keygap`。

- `keygap-debug.apk` — Debug 构建，Android Debug 证书签名，可直接安装
- `keygap-release-unsigned.apk` — Release 构建（R8 已收缩），未签名

包名 `io.keygap.app`，minSdk 26 / targetSdk 35，零权限（无 INTERNET）。
