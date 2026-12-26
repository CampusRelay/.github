# CampusRelay · 组织配置

本仓库存放 [CampusRelay](https://github.com/CampusRelay) 组织的公开配置与组织主页（<https://github.com/CampusRelay>）。

```text
.github/
├── README.md              # 本文件：说明仓库用途
├── JOIN_US.md             # 招贤纳士：开放方向、加入流程与 FAQ
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── join-us.yml    # 加入申请表单
└── profile/
    ├── README.md          # 组织主页，渲染在 https://github.com/CampusRelay
    └── assets/
        ├── banner.svg     # 主页横幅
        └── avatar.png     # 组织头像源文件
```

## 修改组织主页

编辑 `profile/README.md`，推送到 `main` 后刷新组织页面即可看到更新。GitHub 会读取默认分支上的 `profile/README.md` 作为组织主页。

## 招贤纳士

招募页是 `JOIN_US.md`，组织主页顶部的 `JOIN US` 徽章与「招贤纳士」区块都指向它。申请入口使用 `.github/ISSUE_TEMPLATE/join-us.yml` 表单，提交后会自动带上 `join-us` 标签：

- 申请表单：<https://github.com/CampusRelay/.github/issues/new?template=join-us.yml>
- 标签列表：<https://github.com/CampusRelay/.github/labels>

修改招募方向、时间要求或报酬说明时，请同时更新 `JOIN_US.md` 与 `profile/README.md` 中的摘要，避免两处说法不一致。

## 品牌资源

- 横幅：`profile/assets/banner.svg`，宽高比 32:9，适用于 GitHub 主页顶部。
- 头像：`profile/assets/avatar.png`（512×512）。GitHub 不支持通过 API 修改组织头像，需要在 **Organization settings → Profile → Avatar** 手动上传。

## 组织入口

- 管理端：<https://cr.orlyn.top>
- 客户端下载：<https://download.orlyn.top>
- 文档中心：<https://docs.orlyn.top>
- 更新日志：<https://cr.orlyn.top/changelog>

## 相关仓库

- [CampusRelayServer](https://github.com/CampusRelay/CampusRelayServer) — 后端 API（v1.2.2）
- [CampusRelayWeb](https://github.com/CampusRelay/CampusRelayWeb) — 网页管理端（v1.2.2）
- [CampusRelayClient](https://github.com/CampusRelay/CampusRelayClient) — Windows 教室客户端（v1.2.3）
- [CampusRelayDocs](https://github.com/CampusRelay/CampusRelayDocs) — 文档中心
