# EmberShell-Themes

EmberShell（ServerBox 鸿蒙移植版）主题商店资源托管仓库。当前托管「远山墨」主题及其配套的 UI 图标包、文件图标包，目录结构镜像官方主题商店的 `store/` 布局，便于应用在线源直接按相对路径读取。

## 托管清单

| 项目 | 标识（id） | 名称 | 版本 | 位置 |
|---|---|---|---|---|
| 主题 | `serverbox.yanshan` | 远山墨 | 1.0.0 | `store/themes/serverbox.yanshan.toml`、`store/themes/serverbox.yanshan/`、`store/packages/serverbox_yanshan/` |
| UI 图标包 | `serverbox.yanshan-ui` | 远山墨 UI | 1.0.0 | `store/packages/serverbox_yanshan_ui/` |
| 文件图标包 | `serverbox.yanshan-files` | 远山墨 | 1.0.0 | `store/icons/serverbox_yanshan_files/` |

补充说明：

- `store/themes/` 为官方约定源目录（listing + `manifest.toml` + 资源）；`store/packages/`、`store/icons/` 保留移植版应用内置 rawfile 中的展平目录名，便于应用侧按包安装。
- 两侧 `background.webp` 内容一致（SHA-256 前缀 `73d74fdf`）。
- 未纳入 `manifest.txt`、`manifest.toml.txt` 这类重复副本，其余文件与移植版内置 store 逐字节一致。

## 目录结构

```
store/
├── repo.toml                                  # 仓库元信息（schema = 1）
├── themes/
│   ├── serverbox.yanshan.toml                 # 远山墨 listing（版本 / sha256 / size）
│   └── serverbox.yanshan/                     # 远山墨主题源目录（214 个文件）
│       ├── manifest.toml
│       ├── background.webp
│       ├── splash_logo.svg
│       ├── file_icons.json
│       ├── icons/                             # 174 枚 UI 图标（Phosphor，含底栏 8 枚 Fill 选中态）
│       └── file_icons/                        # 36 枚文件图标（Material Icon Theme 墨色重映射）
├── packages/
│   ├── serverbox_yanshan/                     # 远山墨主题包（与 themes/serverbox.yanshan 同构）
│   ├── serverbox_yanshan_ui/                  # 远山墨 UI 图标包（178 个文件）
│   │   ├── manifest.toml                      # id = serverbox.yanshan-ui, kind = icons-ui, schema 4
│   │   ├── icons.json
│   │   ├── icons/                             # 174 枚 SVG
│   │   ├── LICENSE-PHOSPHOR.txt
│   │   └── NOTICE.md
│   └── ...
└── icons/
    └── serverbox_yanshan_files/               # 远山墨文件图标包（40 个文件）
        ├── manifest.toml                      # id = serverbox.yanshan-files, kind = icons, schema 4
        ├── icons.json
        ├── icons/                             # 36 枚 SVG
        ├── LICENSE-MATERIAL-ICON-THEME.txt
        └── NOTICE.md
```

## 访问地址

以默认分支 `main` 为准，`store/` 为二级根目录：

- 原始文件（raw）：
  `https://raw.githubusercontent.com/nanxu2019/EmberShell-Themes/main/store/themes/serverbox.yanshan.toml`
  `https://raw.githubusercontent.com/nanxu2019/EmberShell-Themes/main/store/themes/serverbox.yanshan/manifest.toml`
  `https://raw.githubusercontent.com/nanxu2019/EmberShell-Themes/main/store/packages/serverbox_yanshan_ui/manifest.toml`
  `https://raw.githubusercontent.com/nanxu2019/EmberShell-Themes/main/store/icons/serverbox_yanshan_files/manifest.toml`
- jsDelivr CDN：
  `https://cdn.jsdelivr.net/gh/nanxu2019/EmberShell-Themes@main/store/themes/serverbox.yanshan.toml`
- 资金/背景等二进制资源（`background.webp`）同样通过上述 base 路径按相对路径拼接。

> 说明：移植版应用当前在线源仍指向 `lollipopkit/flutter_server_box`，本次仅完成资源托管，未改动应用代码（`entry/src/main/ets/service/ThemeOnlineStore.ets` 的 `fileHosts` / `rawHost` / `apiBase`）。

## 来源与授权

- 主题「远山墨」：移植版内置主题，原位于 `entry/src/main/resources/rawfile/store/`（`themes/serverbox.yanshan.toml`、`themes/serverbox.yanshan/`、`packages/serverbox_yanshan/`），许可证标注为 MIT。
- UI 图标包「远山墨 UI」：图标来自 **Phosphor Icons**（`@phosphor-icons/core@2.1.1`，MIT，Copyright (c) 2023 Phosphor Icons），共 166 枚 Light + 8 枚 Fill 选中态 SVG，原文见 `store/packages/serverbox_yanshan_ui/LICENSE-PHOSPHOR.txt`，逐文件映射见同目录 `icons.json`。
- 文件图标包「远山墨」：基于 **Material Icon Theme**（`material-icon-theme@5.41.0`，MIT，Copyright (c) 2025 Material Extensions），仅做品牌色到墨色的重映射并移除渐变，软链接 `file_link.svg` 取自 Phosphor `link-simple-light`；原文见 `store/icons/serverbox_yanshan_files/LICENSE-MATERIAL-ICON-THEME.txt`，逐文件映射见同目录 `icons.json`。
- 详细来源与授权说明见移植版仓库 `docs/远山墨-图标来源与授权.md`。

任何分发、二次修改或截图宣传均须保留上述两份 MIT 版权与许可声明。

## 维护约定

- 更新主题版本：替换 `store/themes/serverbox.yanshan/`（及 `store/packages/serverbox_yanshan/`）内容，并同步更新 `store/themes/serverbox.yanshan.toml` 中 `[[version]]` 的 `version`、`sha256`、`size`。
- `store/repo.toml` 仅保留 `schema = 1` 与仓库名，不写入单个主题的版本信息。
- 新增主题按 `themes/<id>.toml` + `themes/<id>/` 的约定追加，或按上游规则在作者自有仓库发布。
