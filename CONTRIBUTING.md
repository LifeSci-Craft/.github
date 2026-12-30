# LifeSci-Craft 协作与发布规范

本文件是 `LifeSci-Craft` 组织下所有公开仓库的统一规范，覆盖分支与 PR、Commit、README、CHANGELOG、Release、打包与元数据。

## 1. 分支与发版流程

- **功能性代码增减**（运行逻辑、构建脚本、测试、打包行为）：走 `建分支 -> 推分支 -> 开 PR -> CI 通过 -> 合并`。改动中只要包含代码或脚本，整体按 PR 处理。
- **纯文本改动**（仅修改 `README.md`、`CHANGELOG.md`、`docs/` 等文字）：可直接提交到 `main`。
- **发版顺序**：`分支 -> PR -> 合并 -> 在合并后的 main 上打 tag 发 Release`。不要在未合并分支上发 Release，也不要先发 Release 再合并。
- **合并方式**：默认保留历史（merge commit）。若改用 Squash 合并，须按第 2 节手动填写英文 conventional commit 标题，保留中文 PR 标题用于网页展示。
- **无实质更新不发新版**：仅在运行时行为、配置、命令或兼容性有变化时递增版本并发 Release；纯测试、纯文档、纯 CI、纯内部重构不改版本号。

## 2. PR、Commit 与提交身份

- **PR 标题**：统一使用 `<type>: 中文摘要`（英文 conventional 前缀 + 中文摘要），例如：
  - `fix: 修复并发唤醒竞态（v1.2.4）`
  - `docs: 补充安装说明`
  - `refactor: 清理冗余防御代码`
  - 发版 PR：`chore(release): vX.Y.Z`
- **PR 正文**：一律使用中文（代码标识符、命令、文件名、字段名、程序输出与报错保持英文），禁止单句摘要式 PR。固定包含以下三段与检查清单：

```markdown
## 改了什么

说明改动内容；涉及行为变化时写清「以前是 X，现在是 Y」。

## 为什么

说明问题与影响范围，关联的 issue 用 `#编号` 引用。

## 如何验证

列出实跑命令与结果；未跑的项写明原因，不要写「应该没问题」。

## 检查项

- [ ] 改动有对应测试（或说明不必加的原因）
- [ ] 用户可见变化已写入 `CHANGELOG.md`
- [ ] 文档与配置变更已同步 `README.md` 与 `README_en.md`
- [ ] 打包器或白名单变化已同步 docstring 与产物自检
```

- **Commit message**：统一使用英文 conventional-commit 风格（`feat:` / `fix:` / `docs:` / `refactor:` / `test:` / `chore:`）；发版提交统一 `chore(release): vX.Y.Z`，不再混用 `release: vX.Y.Z`。
- **PR 模板一致性**：仓库本地 `PULL_REQUEST_TEMPLATE.md` 的检查项必须与实际文件结构一致（例如同时存在 `README.md` 与 `README_en.md` 时不得漏列）；增删文档时同步校验模板。
- **无工具署名**：PR 正文、Commit、README、CHANGELOG 不追加 AI 工具署名脚注。
- **提交身份**：跨设备统一使用 `Pau1am <41251296+Pau1am@users.noreply.github.com>`（避免 `Pau1AM` 等大小写分叉）。
- **凭据安全**：绝不将 Token / PAT 写入代码、文档、提交记录、日志、URL 或 `.git/config`。

## 3. 版本号、Release 与打包标准

- **语义化版本**：新仓库与新发版统一三段式 `vX.Y.Z`（首次发布从 `v1.0.0` 起）。历史两段 tag（如早期数据包或站点的 `v1.0`）不重写，后续新版本改用三段。
- **Release 格式**：
  - Tag 与标题统一为 `vX.Y.Z`（不重复项目名，不拼接长摘要）。
  - 正文使用中文，直接复用对应版本 `CHANGELOG.md` 条目并附最小验证结果。
  - MCDR 插件资产文件名统一为 `<Name>-vX.Y.Z.mcdr`（PascalCase + `v` 前缀，例如 `IdleGuard-v1.2.4.mcdr`、`ModUpdateChecker-v1.6.3.mcdr`、`ServerLogFilter-v1.4.5.mcdr`）。
  - 资产更新必须递增版本号，不覆盖复用旧文件名。上传前刷新构建输出，上传后下载回验 `sha256`，并核对包内容与仓库 `git show` 一致。
- **打包白名单与产物检查**（增删清单须说明体积影响）：
  - `README.md`、`README_en.md`、`docs/`、`CHANGELOG.md` 一律不打入 `.mcdr` 等发布产物（`CHANGELOG.md` 仅保留在仓库根目录与 GitHub Releases）。
  - 打包产物中的 `.py` 注释与 docstring 全部清空（使用 `tokenize` + `ast` 并保留空行对齐行号，禁用正则剥注释）。
  - 修改打包脚本（`pack.py` / `tools/build.py`）白名单或压缩行为时，必须同步更新脚本顶部 docstring 与产物自检（`check_artifact.py`）。
- **换行符与许可证**：
  - 所有代码仓统一配置 `.gitattributes`（源码 `eol=lf`，`*.mcdr` / `*.jar` / `*.zip` / `*.png` 设 `binary`）；打包前确保磁盘文本文件为 LF。
  - 原创开源仓使用纯标准 `LICENSE` 文本（不附额外说明段落，避免 GitHub 识别为 `NOASSERTION`）。上游无许可证的移植仓不擅自挂 MIT，改为在 README 顶部明示。

## 4. README 规范

- **双语与语言切换条**：公开项目默认提供 `README.md`（简体中文）与 `README_en.md`（英文）；纯中文站点和私有存档可豁免英文版。语言切换条固定放在 H1 标题正下方：
  - `README.md`：`**简体中文** | [English](README_en.md)`
  - `README_en.md`：`[简体中文](README.md) | **English**`
- **徽章与速览表**：
  - 有 CI 的公开仓库必须在顶部放 CI 徽章，其次为版本兼容、运行环境与 License 徽章。
  - 徽章与兼容性说明只宣称实际验证过的版本；最低版本若仅做了静态底线检查而非完整运行时测试，须在正文括号中明确区分。
  - MCDR 插件统一附 4 行速览表（插件 ID / 命令 / 最低版本与实测版本 / License）；章节超过 4 个时添加目录。
- **核心结构**：只写核心功能、安装、命令、配置（可附简短「注意」与「贡献者 / License」）。不写 FAQ、背景故事、设计原理、排查历程、性能跑分或「欢迎贡献」。语气平实短句、尽量不用破折号；配置项使用默认 JSON + 三列表格（选项 / 默认值 / 说明，长表可用 `<details>` 折叠）。
- **开发者文档路径**：全仓统一为 `docs/DEVELOPMENT.md`。
- **安装与重载命令**：
  - 安装步骤的下载文件名统一使用通配符 `<Name>-v*.mcdr`，不写死当前版本号。
  - MCDR 重载命令：单插件用 `!!MCDR plugin reload <plugin_id>`，全部变更插件用 `!!MCDR reload plugin`，不要混拼成 `!!MCDR reload plugin <id>`。
- **About 简介与数字联动**：公开仓库的 GitHub `description` 统一双语 `English | 中文`（纯中文站点与私有存档除外）。增删功能或规则时，必须同批核对并同步仓库 `description`、`README.md`、`README_en.md` 与组织首页 `profile/README.md` 中的数量与描述。

## 5. CHANGELOG 规范

- 所有发版仓库根目录必有 `CHANGELOG.md`，**只保留最新 1 个版本条目**并链向 GitHub Releases（完整历史留在 Releases）。
- 版本标题统一为 `## vX.Y.Z - YYYY-MM-DD`。
- 小节顺序固定如下，无内容的小节省略：
  1. `新增`
  2. `变更`
  3. `修复`
  4. `性能与优化`
  5. `打包与工程`
  6. `验证`
- 每条只写「改了什么 + 对用户或管理员的影响」，短时间连续修改合并为一条，删去过程叙事与排查教训。
- **专有名词与社区术语先查再用**：撰写 `README`、`CHANGELOG`、PR 正文或 Release 时，遇到不确定的中文翻译或英文专业用语，先搜索核实（优先参考官方中文 Wiki、主流社区或 Mod / 插件文档），采用最多人使用且最易理解的通用说法，避免生造直译词或含糊拼接词。

## 6. 元数据、模板与质量底线

- **模板集中**：通用 `PULL_REQUEST_TEMPLATE.md` 与 `ISSUE_TEMPLATE/bug_report.yml` 维护在 `LifeSci-Craft/.github` 作为组织默认模板，各仓仅在有专属检查项时覆写本地模板。
- **MCDR 插件元数据**：`mcdreforged.plugin.json` 必填字段如下：
  - `id`、`version`、`name`
  - 双语 `description`（`zh_cn` / `en_us`）
  - `author`、`link`
  - `links`（`homepage` / `source` / `issues`）
  - `license`、`dependencies`
- **验证节奏**：日常改动只跑直接相关的最小验证；仅在全量代码审查或发布新版本时跑全量测试与跨版本矩阵（最低支持版本 + 中间版本 + 最新版本，及低于最低版本的拒绝检查）。汇报时写清「跑了什么、没跑什么」。
- **代码与性能**：只保留针对真实可达失败状态的守卫，不堆砌不可达分支的防御代码；性能对比采用同时间窗交替配对测量（A/B/A/B），报告逐对胜负而非顺序跑分平均值。
