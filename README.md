<div align="center">

# 媒体平台 · 客户端

仿抖音的 Flutter 短视频客户端，对接自建的微服务后端。

![Flutter](https://img.shields.io/badge/Flutter-2-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%3E%3D2.7%20%3C3.0-0175C2?logo=dart&logoColor=white)
![GetX](https://img.shields.io/badge/GetX-4-8A2BE2)

</div>

> [!NOTE]
> 这是 2022 至 2023 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 来源说明

界面基于 [DingMouRen/flutter_tiktok](https://github.com/DingMouRen/flutter_tiktok)，感谢原作者。本仓库在它的基础上加入了网络请求、数据模型，以及登录注册、视频流、发布、点赞、评论和关注等功能的后端对接。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [media-platform](https://github.com/GnaixEuy/media-platform) | 后端 v1：Spring Cloud 微服务，配套现有客户端 |
| [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2) | 后端 v2：重构版，配套管理端 |
| [media-admin](https://github.com/GnaixEuy/media-admin) | 管理端：Vue 2 + Element UI |
| **media-user-client**（本仓库） | 客户端：Flutter，对接后端 v1 |

## 功能

| 模块 | 数据来源 |
| --- | --- |
| 注册、登录 | 后端 |
| 首页推荐、关注视频流 | 后端 |
| 点赞、评论、关注 | 后端 |
| 拍摄或选择视频，上传并发布 | 后端生成上传地址，文件直传腾讯云 COS |
| 个人资料和作品列表 | 后端 |
| 同城、朋友、消息、直播、搜索榜单 | 本地示例数据 |

## 技术栈

Flutter 2、GetX、Dio、video_player、chewie、camera、image_picker

## 运行项目

> [!IMPORTANT]
> 代码没有迁移到空安全，不能用 Dart 3（Flutter 3.10 及以上）编译，需要安装 Flutter 2.x。下面的步骤根据代码和配置整理，没有重新验证。

1. 按 [media-platform](https://github.com/GnaixEuy/media-platform) 的说明启动后端 v1

2. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/media-user-client.git && cd media-user-client
   ```

3. 打开 `lib/net/http_constant.dart`，把 `baseUrl` 改成后端网关的地址，例如 `http://你的电脑局域网 IP:16666`

4. 安装依赖并运行

   ```bash
   flutter pub get
   ```

   ```bash
   flutter run
   ```

仓库里有 Android、iOS 和 Web 工程，Android 最低支持 5.0（API 21）。

## 项目结构

```text
lib
├── common        # 全局数据、路由、本地存储键名
├── commonWidget  # 通用组件
├── controller    # GetX 控制器
├── enum / event  # 枚举和事件
├── generated     # JSON 转换代码
├── model         # 数据模型、请求和响应
├── net           # 接口和网络请求
├── page          # 页面和页面组件
├── util          # 工具类
└── main.dart     # 入口
```

## 已知问题

- 关注视频流的请求路径和后端不一致，会返回 404
- 只支持后端 v1，不支持 [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2)

## 版权说明

- 原项目没有提供开源许可证，使用或分发代码前请先联系原作者
- `assets` 里的示例视频和图片仅用于学习演示，版权归原作者所有。如有侵权，请提 Issue 联系删除
