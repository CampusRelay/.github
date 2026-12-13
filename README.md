# CampusRelay · 组织配置

本仓库存放 [CampusRelay](https://github.com/CampusRelay) 组织的公开配置。

```text
.github/
├── README.md              # 本文件：说明仓库用途
└── profile/
    ├── README.md          # 组织主页，渲染在 https://github.com/CampusRelay
    └── assets/
        ├── banner.svg     # 主页横幅
        └── avatar.png     # 组织头像源文件
```

## 修改组织主页

编辑 `profile/README.md`，推送到 `main` 后刷新组织页面即可看到更新。GitHub 会读取默认分支上的 `profile/README.md` 作为组织主页。

## 品牌资源

- 横幅：`profile/assets/banner.svg`，宽高比 32:9，适用于 GitHub 主页顶部。
- 头像：`profile/assets/avatar.png`（512×512）。GitHub 不支持通过 API 修改组织头像，需要在
  **Organization settings → Profile → Avatar** 手动上传。

## 相关仓库

- [CampusRelayServer](https://github.com/CampusRelay/CampusRelayServer) — 后端 API
- [CampusRelayWeb](https://github.com/CampusRelay/CampusRelayWeb) — Web 管理端
- [CampusRelayClient](https://github.com/CampusRelay/CampusRelayClient) — 教室客户端（规划中）
