# 红果独立版 TV 端更新通道

这是 `com.hongguo.android`（红果独立版 TV 端）的专用更新仓库，更新源不是 N3urda 的 TV 版，也不是 `com.hongguotv.nativeapp`。

## 对应原始 APK

- 文件：`红果独立版tv端.apk`
- 包名：`com.hongguo.android`
- 原始版本：`0.9.3-tv5-glide-settings` / versionCode 64 / minSdk 21
- 原始 SHA-256：`9b8d3ee332ce5cd5220de57cbc09d2c667449f0fd23e8ddcbcdf08f3806d5a20`

## 本版修改

- 登录成功后凭证来源固定为 APP，后续启动只验证 App 账号接口，不再反复用容易过期的官网会话。
- 固定发布签名；后续同签名覆盖更新保留登录数据。
- 内置更新源改为本仓库；APK 内检查、下载、校验后交给系统确认安装。
- 保留原包全部资源、HEIC/Glide、`FORCE_TV=true`、在线预约筛选和其余 DEX。
- 版本名统一为 `0.9.3-tv5-persist.1+mod1`，确保更新下载后版本名校验通过。

## 安装

旧版和本版签名不同，第一次需要卸载旧 `com.hongguo.android`，安装本版后扫码登录一次；之后的同签名更新不需要重新登录。本包 minSdk 21，Android 6 电视可安装。

## 发布/更新

当前 release：`v0.9.3-tv5-persist.1`。清单 `update.json` 的 `versionCode` 为 64，因此已安装本版的用户不会重复提示同版本；后续版本递增 `versionCode` 后，内置更新器会自动发现。

补丁包包含已修改的 `classes5.dex`、`AndroidManifest.xml` 和对应 smali 文件，方便原版更新时移植。
