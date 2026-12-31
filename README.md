# AI Chat Android

一个使用 Kotlin、Jetpack Compose 和 OkHttp 编写的 Android 原生 AI 聊天示例。

## 功能
- OpenAI-compatible Chat Completions API
- 自定义 API Base URL、模型名称和 API Key
- 多轮对话
- 请求状态与基础错误提示
- 清空当前对话

## 打开项目
1. 安装 Android Studio。
2. 选择 **Open**，打开本项目文件夹。
3. 等待 Gradle Sync 完成。
4. 连接 Android 手机并开启开发者选项中的 USB 调试，或启动模拟器。
5. 点击 Run。

## API 配置
默认 Base URL 为 `https://api.openai.com/v1`，模型名称只是示例。
请使用你所接入服务提供的准确 API 地址、模型名称和密钥。服务必须兼容
`POST /chat/completions` 的 OpenAI Chat Completions 格式。

## 安全说明
这是用于学习和个人测试的客户端示例。API Key 目前只保存在应用运行期间的内存中，
但会直接从手机发送到你填写的 API 服务。不要把真实密钥写入源码、截图或 GitHub。
公开发布给其他用户前，建议改用自己的后端代理和适当的身份验证、限流机制。

## 当前限制
- 尚未持久化聊天记录。
- 尚未实现流式输出、Markdown 渲染和多会话管理。
- 只支持兼容 Chat Completions 的服务，不保证适用于所有 API。
