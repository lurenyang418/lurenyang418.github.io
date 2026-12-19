+++
title = "macOS 安卓环境搭建"
date = "2026-12-19 13:23:00+08:00"
[taxonomies]
tags = ["macOS", "android", "安卓"]
+++

```zsh
# android-cli 已经在逐步取代 android-commandlinetools 的部分功能
mise use -g java android-cli
cat >> ~/.zshrc << 'EOF'
# android
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH="$ANDROID_HOME/platform-tools:$PATH"
EOF

source ~/.zshrc
# 分别下载 构建工具和安卓 SDK(比如 34 对应安卓14)
# sdkmanager 废弃, 使用 android sdk 操作
# platform-tools 包含了 adb
android sdk install "build-tools;34.0.0" "platforms;android-34" "platform-tools"
```
