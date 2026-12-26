<div align="center">
  <img src="https://raw.githubusercontent.com/CampusRelay/.github/main/profile/assets/banner.svg" alt="CampusRelay — Campus Collaboration Platform" width="100%" />
</div>

<h1 align="center">CampusRelay</h1>

<p align="center">
  <strong>校园通知与协作平台</strong><br />
  把学校、班级、教室设备与消息通知连成一条可靠的链路
</p>

<p align="center">
  <a href="https://github.com/CampusRelay/CampusRelayServer/actions/workflows/ci.yml"><img src="https://github.com/CampusRelay/CampusRelayServer/actions/workflows/ci.yml/badge.svg" alt="Backend CI" /></a>
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.14" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&amp;logo=vuedotjs&amp;logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt=".NET 8" />
  <img src="https://img.shields.io/badge/License-GPL--3.0-4B5563?style=flat-square" alt="GPL-3.0" />
  <a href="https://github.com/CampusRelay/.github/blob/main/JOIN_US.md"><img src="https://img.shields.io/badge/JOIN_US-CampusRelay-2ea44f?style=flat-square" alt="Join CampusRelay" /></a>
</p>

<p align="center">
  <a href="https://cr.orlyn.top"><strong>管理端</strong></a> ·
  <a href="https://download.orlyn.top"><strong>客户端下载</strong></a> ·
  <a href="https://docs.orlyn.top"><strong>文档中心</strong></a> ·
  <a href="https://cr.orlyn.top/changelog"><strong>更新日志</strong></a>
</p>

---

## 关于 CampusRelay

CampusRelay 是一套面向学校的校园通知与协作平台。它以 **学校 → 班级 → 教室设备** 为组织主线，覆盖身份与角色、注册与审核、设备接入、消息下发与送达回执，让通知可靠地抵达每一间教室的屏幕。

平台由服务端、网页端、Windows 教室客户端、文档中心与组织仓库组成。

## 项目一览

| 仓库 | 定位 | 技术栈 | 状态 |
| :--- | :--- | :--- | :--- |
| [**CampusRelayServer**](https://github.com/CampusRelay/CampusRelayServer) | 后端 API：认证、学校与班级、设备接入、消息投递、审计 | Python 3.14 · FastAPI · SQLAlchemy · PostgreSQL 16 | ✅ 生产运行 · v1.2.2 |
| [**CampusRelayWeb**](https://github.com/CampusRelay/CampusRelayWeb) | 网页管理端：总览、学校 / 班级 / 设备 / 消息 / 成员 / 日志 | Vue 3 · TypeScript · Vite | ✅ 已上线 · v1.2.2 |
| [**CampusRelayClient**](https://github.com/CampusRelay/CampusRelayClient) | 教室客户端：设备接入、消息展示、回执与自动更新 | .NET 8 · WPF · Windows x64 | ✅ 已发布 · v1.2.3 |
| [**CampusRelayDocs**](https://github.com/CampusRelay/CampusRelayDocs) | 文档中心：教程、使用指南、在线编辑后台 | Next.js · Fumadocs · React | ✅ 已上线 |
| [**CampusRelay/.github**](https://github.com/CampusRelay/.github) | 组织主页、招募与公开配置 | Markdown · GitHub Actions | ✅ 本仓库 |

## 招贤纳士

我们正在寻找愿意一起把校园通知做好的伙伴——后端、前端、教室客户端、设计、测试、文档、运维都在招。项目目前由一名维护者发起，你会是比较早期的贡献者。

- 每周能稳定投入几个小时，愿意持续一段时间；
- 愿意沟通、接受代码评审；
- 不要求名校、大厂或开源经历。

[**查看开放方向与加入方式 →**](https://github.com/CampusRelay/.github/blob/main/JOIN_US.md)　·　[**直接提交申请**](https://github.com/CampusRelay/.github/issues/new?template=join-us.yml)

> 这是一个开源志愿项目，目前没有薪酬；我们更看重持续投入和彼此合拍。

## 架构

```mermaid
flowchart LR
    subgraph Clients["接入端"]
        W["Web 管理端<br/>Vue 3 + Vite"]
        C["教室客户端<br/>.NET 8 / WPF"]
    end

    subgraph Backend["服务端"]
        A["CampusRelay API<br/>FastAPI + SQLAlchemy"]
        DB[("PostgreSQL 16")]
    end

    D["文档中心<br/>docs.orlyn.top"]
    DL["下载站<br/>download.orlyn.top"]

    W -->|"HTTPS · Cookie 会话"| A
    C -->|"device_secret · WebSocket / REST"| A
    D -.->|"使用指南"| W
    DL -.->|"自动更新"| C
    A --> DB
```

## 核心能力

**身份与组织**
- 用户名 / 密码登录，基于服务端会话与 HttpOnly Cookie 的鉴权；支持多所学校切换
- 最高管理员、服务器管理员、学校管理员（owner/admin）、教师、学生角色分层
- 学校注册申请与审核、教师注册、学校注册码（`schools.code`）；不再使用独立的学校加入码/家长角色
- 学校成员管理、班级成员与入班申请管理、操作审计日志

**学校与班级**
- 学校信息维护与学校注册码
- 班级创建、编辑、停用、软删除；每班仅允许一台有效绑定设备
- 同名班级匹配忽略大小写；删除班级会解除设备绑定并停止投递

**设备与消息**
- 学校管理员及有效学校成员可生成一次性设备安装码：6 位字母数字混合、不区分大小写、15 分钟有效、仅可使用一次
- 设备注册换取 `device_secret`，设备 REST 接口与 WebSocket 统一使用设备密钥认证
- 普通 / 重要 / 紧急三级通知；WebSocket 长连接、心跳与重连
- 消息送达回执与客户端确认；超过 45 天的消息记录自动清理
- 客户端诊断日志上报、设备在线状态与操作审计

**工程与运维**
- Alembic 管理数据库迁移，PostgreSQL 16 承载数据
- GitHub Actions 执行静态检查、测试、部署与回滚保护
- 三端各自维护 GitHub Release，网页端汇总「更新日志」
- 下载站自动同步最新客户端 Release；文档中心提供教师端与教室端指南

## 从哪里开始

| 我想…… | 入口 |
| :--- | :--- |
| 进入网页管理端 | <https://cr.orlyn.top> |
| 下载教室客户端 | <https://download.orlyn.top> |
| 阅读使用教程 | <https://docs.orlyn.top> |
| 查看更新日志 | <https://cr.orlyn.top/changelog> |
| 本地运行后端 API | [CampusRelayServer · 本地开发](https://github.com/CampusRelay/CampusRelayServer#本地开发windows-powershell) |
| 启动网页管理端 | [CampusRelayWeb · 快速开始](https://github.com/CampusRelay/CampusRelayWeb#快速开始) |
| 查看接口文档 | 本地启动后端后访问 `/docs`（Swagger UI） |
| 了解部署方式 | [CampusRelayServer · 生产部署架构](https://github.com/CampusRelay/CampusRelayServer#生产部署架构) |
| 想加入我们 | [招贤纳士 · 开放方向与申请方式](https://github.com/CampusRelay/.github/blob/main/JOIN_US.md) |

## 开发约定

- Server 的 `main` 为受保护分支，改动通过 Pull Request 合入，且要求 `Static checks` 与 `PostgreSQL tests` 全部通过；其他仓库也建议先开 PR 再合并。
- 提交信息建议使用 Conventional Commits 风格：`feat`、`fix`、`docs`、`chore`、`perf`、`ci`。
- 代码仓库均以 **GPL-3.0** 许可发布，使用前请阅读各仓库的 `LICENSE`。
- 安全问题请勿公开提交 Issue，请通过组织管理员私下联系。

## 路线图

- [x] 后端核心 API、数据库迁移与自动化部署
- [x] Web 管理端完整接入真实 API（学校 / 班级 / 设备 / 消息 / 成员）
- [x] Windows 教室客户端首个稳定版本与自动更新
- [x] 一次性设备安装码、device_secret 设备认证与教学通知确认
- [x] 文档中心上线、下载站自动同步最新客户端
- [ ] 客户端代码签名与安装器
- [ ] 多 worker 部署的在线状态共享存储
- [ ] 消息模板、批量下发与投递统计

---

<p align="center">
  <sub>CampusRelay · 让校园里的每一条通知都有回响</sub>
</p>
