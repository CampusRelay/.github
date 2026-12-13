<div align="center">
  <img src="https://raw.githubusercontent.com/CampusRelay/.github/main/profile/assets/banner.svg" alt="CampusRelay — Campus Collaboration Platform" width="100%" />
</div>

<h1 align="center">CampusRelay</h1>

<p align="center">
  <strong>校园协作管理平台</strong><br />
  把学校、班级、教室设备与消息通知连成一条可靠的链路
</p>

<p align="center">
  <a href="https://github.com/CampusRelay/CampusRelayServer/actions/workflows/ci.yml"><img src="https://github.com/CampusRelay/CampusRelayServer/actions/workflows/ci.yml/badge.svg" alt="Backend CI" /></a>
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.14" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&amp;logo=vuedotjs&amp;logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/License-GPL--3.0-4B5563?style=flat-square" alt="GPL-3.0" />
  <a href="https://github.com/CampusRelay/.github/blob/main/JOIN_US.md"><img src="https://img.shields.io/badge/JOIN_US-CampusRelay-2ea44f?style=flat-square" alt="Join CampusRelay" /></a>
</p>

---

## 关于 CampusRelay

CampusRelay 是一套面向学校的校园协作平台。它以 **学校 → 班级 → 教室设备** 为组织主线，覆盖身份与角色、入校与入班审批、设备绑定、消息下发与送达回执，让通知可靠地抵达每一间教室的屏幕。

平台由三个仓库组成：负责数据与业务的后端 API、面向管理员和教师的管理端，以及规划中的教室客户端。

## 项目一览

| 仓库 | 定位 | 技术栈 | 状态 |
| :--- | :--- | :--- | :--- |
| [**CampusRelayServer**](https://github.com/CampusRelay/CampusRelayServer) | 后端 API：认证、学校与班级、设备、消息投递 | Python 3.14 · FastAPI · SQLAlchemy · PostgreSQL 16 | ✅ 生产运行 |
| [**CampusRelayWeb**](https://github.com/CampusRelay/CampusRelayWeb) | Web 管理端：总览、学校 / 班级 / 设备 / 消息管理 | Vue 3 · TypeScript · Vite | 🧪 界面原型 |
| [**CampusRelayClient**](https://github.com/CampusRelay/CampusRelayClient) | 教室客户端：设备接入、消息展示与回执 | 待定 | 📝 规划中 |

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
        C["教室客户端<br/>规划中"]
    end

    subgraph Backend["服务端"]
        A["CampusRelay API<br/>FastAPI + SQLAlchemy"]
        DB[("PostgreSQL 16")]
    end

    W -->|"REST · Cookie 会话"| A
    C -.->|"WebSocket · REST"| A
    A --> DB
```

## 核心能力

**身份与组织**
- 用户名 / 密码登录，基于服务端会话与 HttpOnly Cookie 的鉴权
- 一个账号可归属多所学校，并在登录后切换当前学校
- 平台管理员、学校管理员、教师、学生、家长等角色分层

**学校与班级**
- 学校信息维护与学校加入码（生成、轮换、撤销）
- 教师注册申请、班级创建申请与平台审核
- 班级成员管理，学生 / 家长的入班申请与审批

**设备与消息**
- 教室设备注册、绑定与解绑
- 设备 WebSocket 长连接，维护在线通道
- 按班级下发消息，记录投递状态并接收设备回执

**工程与运维**
- Alembic 管理数据库迁移，PostgreSQL 16 承载数据
- GitHub Actions 执行静态检查、测试、迁移前备份与自动部署
- 本机与公网双层健康检查，健康检查失败时自动回滚代码

## 从哪里开始

| 我想…… | 入口 |
| :--- | :--- |
| 本地运行后端 API | [CampusRelayServer · 本地开发](https://github.com/CampusRelay/CampusRelayServer#本地开发windows-powershell) |
| 启动 Web 管理端 | [CampusRelayWeb · 快速开始](https://github.com/CampusRelay/CampusRelayWeb#快速开始) |
| 查看接口文档 | 本地启动后访问 `/docs`（Swagger UI） |
| 了解部署方式 | [CampusRelayServer · 生产部署架构](https://github.com/CampusRelay/CampusRelayServer#生产部署架构) |
| 想加入我们 | [招贤纳士 · 开放方向与申请方式](https://github.com/CampusRelay/.github/blob/main/JOIN_US.md) |

## 开发约定

- Server 的 `main` 为受保护分支，改动通过 Pull Request 合入，且要求 `Static checks` 与 `PostgreSQL tests` 全部通过；其他仓库也建议先开 PR 再合并。
- 提交信息建议使用 Conventional Commits 风格：`feat`、`fix`、`docs`、`chore`、`perf`、`ci`。
- 三个代码仓库均以 **GPL-3.0** 许可发布，使用前请阅读各仓库的 `LICENSE`。
- 安全问题请勿公开提交 Issue，请通过组织管理员私下联系。

## 路线图

- [x] 后端核心 API、数据库迁移与自动化部署
- [x] Web 管理端总览与学校管理界面原型
- [ ] Web 管理端接入真实 API（班级 / 设备 / 消息）
- [ ] 教室客户端首个可用版本
- [ ] 消息模板、批量下发与投递统计
- [ ] 权限审计与操作日志

---

<p align="center">
  <sub>CampusRelay · 让校园里的每一条通知都有回响</sub>
</p>
