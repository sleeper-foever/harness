# local-backup — 本机自定义配置备份

本目录备份了本机 DeepSeek Harness 安装中**区别于上游源码**的所有本地定制（插件配置与本地源码改动），供换机、重装或回滚时恢复。仅包含配置与源码，不包含二进制运行时数据。

## 目录结构

```
local-backup/
├── README.md                    本文件
├── settings.yaml                ~/.dsh/settings.yaml 用户设置（主题、宠物位置等）
├── skin-center-active.json      ~/.dsh/skin-center-active.json 当前皮肤中心配置
├── web-profile/                 Web profile（插件环境声明，来自 ~/.dsh/profiles/web/）
│   ├── cordis.yml               profile 根配置（空列表，以 patch 组合）
│   ├── cordis.patch.yml         插件启停 patch 层（如 ui-theme-firefly、wallpaper）
│   ├── package.json             插件依赖声明（dshmarket、dsh-theme-firefly 等）
│   ├── pnpm-workspace.yaml      workspace 声明
│   ├── pnpm-lock.yaml           依赖锁文件（可复现安装）
│   └── .dsh-market/state.json   dsh-market 状态（地区、禁用插件）
├── agent-preset-liangshen/      自定义 agent preset（来自 ~/.dsh/.agent-presets/liangshen/）
│   ├── preset.yml
│   ├── agent.cordis.yml         含 Windows 平台 bash 回退等定制
│   ├── custom-bash.mjs          Windows 兼容的 bash 工具实现
│   ├── tool-bootstrap.mjs       首请求最小工具面引导逻辑
│   └── NOTICE
└── pets/                        宠物配置（dsh-market.com 下载 + 自制）
    ├── miku/
    │   ├── pet.json
    │   ├── dsh-market.provenance.json   来源记录（含安装源 URL）
    │   └── idle.webp
    ├── yingbao/                 自制宠物（用户二次元插画，frames2d idle 浮动动画）
    │   ├── pet.json
    │   ├── frames/idle/*.webp   4 帧呼吸浮动动画
    │   └── previews/idle.webp
    └── whale-girl-refined/      此前启用的宠物
        ├── pet.json
        ├── dsh-market.provenance.json
        └── spritesheet.webp
```

## 插件清单（web-profile/package.json dependencies）

- `dshmarket` — github:dsh-market/dsh-market
- `dsh-theme-firefly` — ^0.1.2
- `dsh-wallpaper` / `dsh-wallpaper-engine` / `dsh-wallpaper-engine-repo`
- `@dshthemes/ui`、`@linxin666/dsh-web-ui-all`、`@huanlin/dsh-plugin-session-delete`

## 恢复方法

1. 把 `web-profile/` 下各文件复制回 `~/.dsh/profiles/web/`；
2. 在 `~/.dsh/profiles/web/` 执行 `pnpm install`（依赖由 package.json + pnpm-lock.yaml 复现，node_modules 不入库）；
3. 把 `agent-preset-liangshen/` 复制回 `~/.dsh/.agent-presets/liangshen/`；
4. 把 `pets/` 复制回 `~/.dsh/pets/`，`settings.yaml`、`skin-center-active.json` 复制回 `~/.dsh/`。

## 有意排除的内容（不要入库）

- `~/.dsh/profiles/web/node_modules/` — 机器相关的大体积依赖，用 `pnpm install` 重建；
- `~/.dsh/.credentials.yaml` — **凭据文件，绝不能提交**；
- `~/.dsh/sessions/`、`~/.dsh/storages/`、`~/.dsh/task-board/` — 会话与运行时数据；
- `~/.dsh/.anonymous-user-id` — 匿名身份；
- `pets/miku/thumb/` 动画帧（约 13M）— 二进制媒体，可按 `dsh-market.provenance.json` 中的来源重新下载；
- `plugin-package/dsh-wallpaper-engine` — package.json 中该 link 目标在磁盘上已不存在（失效链接）。

## 本地源码改动

本分支相对上游 `origin/master` 仅包含一处源码改动：
`scripts/verify-package-readme-model-experience.ts` 中新增的 `packages/client/ui-whale` 契约条目。
注意：该包目前并不存在，属于本地实验遗留，若运行 `doc-sync` 门禁会报
"sentence allowlist entry does not name a scanned package"；如需使用请先补建该包，否则建议删除此条目。
