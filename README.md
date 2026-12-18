# cleanyourtv 云端编译发布

电视助手（安卓版）的 cleanyourtv 更新源。本仓库不放源码，只有一个 GitHub Actions 工作流：自动跟踪 [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) 的官方版本，在云端用官方源码编译，并发布到本仓库的 Releases。

## 它是怎么工作的

1. 每天 4 次（UTC 01:17、07:17、13:17、19:17）定时检查官方最新 release，也会在推送工作流改动时运行。
2. 发现一个还没编译过的官方版本：检出对应 tag → JDK 17 + Android SDK 34 → `./gradlew assembleRelease` → 校验签名 → 发布 GitHub Release。
3. 已经编译过的版本会自动跳过；正在编译时不会并发重复编译。

## 固定下载地址（始终指向最新已编译版本）

- APK：<https://github.com/qiyan92/cleanyourtv-builds/releases/latest/download/cleanyourtv.apk>
- 版本号：<https://github.com/qiyan92/cleanyourtv-builds/releases/latest/download/cleanyourtv-version.txt>
- 校验：<https://github.com/qiyan92/cleanyourtv-builds/releases/latest/download/cleanyourtv.apk.sha256>

手机版「电视助手」已默认填好 APK 和版本号这两个地址：连上电视 →「桌面」页 → 检查更新。每个版本也会在 Releases 里留一份带版本号的 APK 和源码 tag 说明。

## 手动触发

仓库 → Actions → **Build cleanyourtv (cloud)** → **Run workflow**，可以留空（取官方最新版本）或填一个具体版本号（如 `3.8.0`，对应官方 tag `v3.8.0`）。

> GitHub 规则：公开仓库连续 60 天没有任何仓库活动时，会自动停用定时工作流。如果哪天发现不再自动编译，到 Actions 页点一下 **Run workflow**（或重新启用该工作流）即可恢复。

## 签名

使用仓库里的 `.github/cyt-debug.keystore`（Android Debug 签名，和电视助手内置的 cleanyourtv v3.7.0 同一把密钥），工作流会强制用它给 release 包签名并用 `apksigner` 校验。证书 SHA-256：

```
3827aa46e94c167519c9efad8cb0d5cdf6bf2d46c0bda9f663393a3fc41991b9
```

换了签名会导致电视上无法覆盖安装，请不要替换这把密钥。
