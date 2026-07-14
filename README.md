
# mefrbc-javaLaunder

基于 JavaFX 的 ME Frp 5.0 启动器，严格遵循官方 API 规范，使用 `mefrbc.exe` 核心启动隧道。

## 特性

- ✅ 完整的人机验证流程（内嵌 JavaFX WebView）
- ✅ 严格遵循 API 规范（User-Agent、captchaToken）
- ✅ 直接调用 mefrbc.exe 启动/停止隧道
- ✅ 自动生成 frpc.toml 配置
- ✅ 跨平台（Windows / macOS / Linux，WebView 在非 Windows 下使用 WebKit）

## 前提条件

- JDK 17+
- Maven 3.6+
- ME Frp 官方核心 `mefrbc.exe`（放置在项目根目录）

## 快速开始

1. 克隆或下载本项目
2. 将 `mefrbc.exe` 复制到项目根目录
3. 修改 `src/main/java/com/mefrpc/launcher/core/ApiClient.java` 中的 `USER_AGENT` 中的邮箱为你的联系方式
4. 编译并运行：
