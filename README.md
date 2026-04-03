# HeartFloat

一个 Android 心率悬浮窗应用，支持连接蓝牙心率手环，实时显示心率数据，并提供局域网 HTTP 推送功能，方便 OBS 直播使用。

## 功能特性

- 🔴 **蓝牙心率连接**：支持连接 BLE 心率手环设备
- 🪟 **悬浮窗显示**：实时显示心率 BPM 数据
- 🎨 **样式自定义**：可自定义文字大小、颜色、位置、字体
- 🌐 **HTTP 推送**：支持局域网 HTTP 服务，方便集成到直播软件
- 📺 **OBS 直播接口**：提供 /live 直播样式，爱心根据 BPM 动态跳动

## 技术栈

- **语言**：Kotlin
- **最低 SDK**：Android 8.0 (API 26)
- **目标 SDK**：Android 15 (API 35)
- **Gradle**：8.10.2
- **HTTP 服务器**：NanoHTTPD 2.3.1
- **蓝牙通信**：Android BLE API

## 构建

### 调试版本
```bash
./gradlew assembleDebug
```

### 正式版本
```bash
./gradlew assembleRelease
```

APK 输出位置：`app/build/outputs/apk/`

## 使用说明

1. 打开应用，搜索并连接心率手环
2. 连接成功后，点击"开启悬浮窗"显示心率
3. 在设置中可以自定义显示样式
4. 开启 HTTP 推送后，可在局域网内通过 IP:端口 访问心率数据

## API 接口

- `/` - 主页面，显示心率数据
- `/live` - 直播样式页面，爱心跳动根据 BPM 动态调整

## 开源协议

MIT License
