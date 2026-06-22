# 双母鸽产蛋记录 - 安卓单机版 APK 构建

本工程通过 GitHub Actions 自动打包 `app-debug.apk`，**无需本地安装 Android Studio**。

## 一、上传到 GitHub

1. 在 GitHub 新建一个仓库，例如 `pigeon-egg-apk`。
2. 把本目录 `android-apk` 下所有文件推上去：

```bash
cd android-apk
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin https://github.com/你的用户名/pigeon-egg-apk.git
git push -u origin main
```

## 二、自动构建

- 推送代码后，GitHub Actions 会自动触发 `构建安卓 APK` 工作流。
- 也可以在 GitHub 仓库 **Actions** 页面手动点 `Run workflow` 触发。
- 构建过程约 3~6 分钟。

## 三、下载 APK

1. 打开 GitHub 仓库 → **Actions** → 选最新一次成功的运行记录。
2. 页面底部 **Artifacts** 区域下载 `PigeonEgg-debug-apk`。
3. 解压得到 `app-debug.apk`。
4. 把 APK 发到安卓手机，点击安装即可使用。

> 首次安装时手机会提示“未知来源”，允许安装即可。

## 四、本地构建（可选）

若你已安装 Android Studio：

```powershell
gradle assembleDebug
```

输出位置：`app/build/outputs/apk/debug/app-debug.apk`
