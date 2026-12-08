# plugin-data

OneDragon Anyone 的**插件数据仓索引**。一个静态页，列出所有数据仓，并告诉不同的人该往哪走。

- 在线：<https://onedragon-anyone.github.io/plugin-data/>
- 本仓不收录插件，也不托管插件包。插件配置与审核记录在各自的数据仓里，插件包在作者仓库的 Release 里。

## 数据仓

| 数据仓 | 系列 | 状态 | 市场站点 |
| --- | --- | --- | --- |
| [zzz-plugin-data](https://github.com/OneDragon-Anyone/zzz-plugin-data) | 绝区零 | 在线 | <https://zzz-plugin-data.onedragon-anyone.top/> |
| [ZZZ-OneDragon-Plugins](https://github.com/OneDragon-Anyone/ZZZ-OneDragon-Plugins) | 绝区零 | 已归档（历史遗留） | — |

## 目录

```
├── index.html                 # 全部内容：页面 + 样式 + 脚本，单文件无外部依赖
└── .github/workflows/
    ├── deploy-pages.yml       # 推 main 即部署到 GitHub Pages
    ├── proof-html.yml         # HTML 检查
    └── auto-assign.yml        # issue / PR 自动指派
```

## 加一个数据仓

1. 从现成的数据仓复制骨架（`market/`、`.github/workflows/`、`docs/`），改 `market/policy.json` 里的站点品牌与客户端信息。
2. 配好域名、部署路径、工具仓版本等 workflow 变量，跑通一次构建。
3. 回到本仓，在 `index.html` 里那段 `REGISTRY` 的 `repos` 数组加一条对象，同步 `updated` 与统计数字。
4. 提 PR。合并后 Pages 自动重新部署，新卡片就出现了。

## 本地预览

页面是纯静态单文件，双击 `index.html` 即可，不需要构建、不需要服务器。

## 相关仓库

- [plugin-market](https://github.com/OneDragon-Anyone/plugin-market) — 市场前端与审核、校验、构建工作流
- [plugin-tools](https://github.com/OneDragon-Anyone/plugin-tools) — 校验与打包脚本
- [plugin-template](https://github.com/OneDragon-Anyone/plugin-template) — 插件模板仓
