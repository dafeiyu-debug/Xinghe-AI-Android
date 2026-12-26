# 星核 AI · Android 离线助手

原生 Kotlin Android 聊天 UI + llama.cpp JNI，本地 GGUF 模型推理，不需要网络权限或云端 API。

## 构建 APK

需要 JDK 17、Android SDK 35、NDK 27、CMake 3.22.1、Gradle 8.9。

```bash
bash scripts/fetch-llama.sh
gradle assembleDebug
```

输出：`app/build/outputs/apk/debug/app-debug.apk`。

也可以把工程上传到 GitHub 仓库，进入 Actions → Build Android APK → Run workflow，成功后下载 `XingheAI-debug-apk` 构建产物。

## 使用

安装 APK，点击“导入 GGUF”，选择手机本地已下载的 GGUF 模型文件。推荐尝试 Qwen2.5-1.5B-Instruct 的 Q4_K_M GGUF（约 1GB），或 Qwen2.5-3B-Instruct 的 Q4_K_M（约 2GB）。建议至少 6GB RAM，3B 模型建议 8GB 以上。请自行确认模型来源、授权和文件格式。

## 注意

- 第一次导入会复制模型到应用私有目录，需要足够空闲存储空间。
- 当前为基础原型：单轮生成非流式输出；历史聊天记录在本机 SharedPreferences 中保存，当前未加密。
- 提示词采用 ChatML 格式，适配 Qwen2.5 Instruct 一类模型；其他模型可能需要修改模板。
- 只支持 arm64-v8a Android 8.0+；模型仅 CPU 推理，速度取决于硬件。
- GitHub Actions 构建脚本尚未在当前环境执行验证；如果上游 llama.cpp API 或构建依赖有变化，可能需要调整。
- 生产发布前应补充隐私保护、模型校验、流式推理、内存保护、性能测试及正式签名。
