# Mini Social (Flutter)

一个以帖子为核心、轻社交能力的 Flutter Demo。支持本地运行，后端对接可选。适合作为学习/小型项目的基础模板。

## 功能概览
- 帖子流：卡片列表、默认欢迎帖、下拉刷新
- 发帖：标题 + 正文，支持多张图片（相册或图片 URL）
- 帖子详情：展示标题/正文/图片，点击作者可查看资料并加入群聊
- 群聊：本地新建群（名称+规则），帖子可选择关联的群，加入时展示群规则
- 会话列表：加入/新建的群会显示在“会话”，并与聊天页联动
- 聊天：文本发送；支持本地图片选择后直接展示（离线预览）
- 我的页面：访客登录、头像（相册/URL）、昵称、简介、常用网址、社交链接（多项）
- 本地持久化：群聊与个人资料使用 shared_preferences 持久化（重启不丢）

## 目录结构
- `lib/pages/`：页面（会话、帖子、详情、聊天、个人）
- `lib/services/`：本地会话/资料存储、聊天/接口服务（可选）
- `lib/models/`：数据模型（Post/Conversation/Message）
- `lib/utils/`：工具（ULID、群ID规则等）

## 运行与打包
前置：Flutter 3.22+、JDK 17、Android SDK（compileSdk 34/35）

1) 安装依赖
```
flutter pub get
```

2) 运行调试
```
flutter run
```

3) 打包 APK（Release）
```
flutter build apk
```
如需更详细日志：`flutter build apk -v`

4) 生成轻量压缩包（已排除 build/.dart_tool 等）
仓库根目录下的 `app1_lightweight.tar.gz` 即本项目打包产物。

## Android 注意事项
- Gradle/AGP：使用 Gradle 8.12、AGP 8.9.1、Kotlin 2.1.0，需 JDK 17
- 权限：如需从相册选图，Android 13+ 使用系统选择器，低版本会自动处理读存储权限

## iOS 注意事项
在 `ios/Runner/Info.plist` 添加：
- `NSPhotoLibraryUsageDescription`：用于相册选图

## GitHub 提交建议
- 建议保留以下内容入库：`lib/`、`android/`、`ios/`、`pubspec.yaml`、`README.md`、`.gitignore`
- 避免提交：`build/`、`.dart_tool/`、`**/build/`、`android/.gradle/`、`ios/Pods/` 等
- 如需最小化仓库，可直接上传 `app1_lightweight.tar.gz` 到 Release 中

## 已知限制
- 本地图片发送仅在本机预览，未做上传/同步（对接后端后可补齐）
- 作者资料仅本地“我的”可编辑，其他用户资料为占位
- 群聊人数上限（15人）仅前端提示，未做后端强校验

## 后续路线（建议）
- 后端接入与协议统一：上传图片（预签名）、帖子/用户查询与鉴权
- 完善资料展示：帖子/聊天中使用“我的”资料（头像/昵称）
- 详情交互：图片大图预览、长按保存/转发
- 本地持久化升级：会话列表和草稿持久化
- 多语言与深色模式优化

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
