# dsh-plugins —— DSH 插件整合包

> **English:** A DeepSeek Harness plugin bundle + format-1 market index: install all at once, or pin each plugin to a commit.

> **状态：0.1.0 —— 元包 5 个插件可用（relay 改为仅索引、单装获取）；aegis 仍是预览。** 这个仓库同时是「一次装齐」的元包和「按需单装」的市场索引（format 1）。插件源码不在这里：每个插件仍然是独立仓库、独立版本、独立许可证。
>
> 六个插件仓库与元包仓库已上线（ZJ929-max）：bili-peek、view-image、agent-bus、tokeneconomizer、approval-reason-relay、aegis。工具折叠已并入 `dsh-tokeneconomizer`，独立仓库 `dsh-lazy-tools` 暂停更新。元包对前四个跟 main；approval-reason-relay 与 aegis 钉 40 位 commit。索引侧统一按 40 位 commit 固定，供需要可复现版本的人单装。

## 它是什么，不是什么

- **是**一个纯 bundle：`package.json` 用 `dsh.bundle.patch` 指向 `patches/*.yml`，每个文件照抄对应插件的 `cordis.patch.yml` insert 行，保留原 `id` 与 `name`。
- **是**一份 format 1 市场索引：`index.json` 列出每个插件的版本、仓库，以及固定到 40 位 commit 的 git 源。
- **不是**插件代码的合并，不修改任何插件源码，不代替插件的独立发布。
- 元包不发布 npm；安装跟 main 最新；索引侧钉 commit。

## 安装：元包（一次装齐）

agent 调用 `plugin_manager` 需要 danger-full-access；相对本地路径会被拒绝，本地目录必须是绝对路径。

```
plugin_manager {
  action: "install_bundle",
  target: "github:ZJ929-max/dsh-plugins"
}
```

或者 clone 后按绝对目录安装：

```bash
git clone https://github.com/ZJ929-max/dsh-plugins.git
git -C dsh-plugins checkout <40 位 commit>
```

```
plugin_manager { action: "install_bundle", target: "C:\\absolute\\path\\to\\dsh-plugins" }
```

元包的 `dependencies` 会把五个插件装进 profile 的 node_modules；真正让它们挂载的是 `patches/*.yml` 里的 insert 行。依赖本身不是独立的 bundle 层。

> **前置条件（2026-11-20 实测）**：pnpm 默认禁止「依赖里的 git 子依赖」，会报 `ERR_PNPM_EXOTIC_SUBDEP`。元包依赖五个 git 插件，所以 profile 根目录的 `pnpm-workspace.yaml` 要加一行：`blockExoticSubdeps: false`；或安装时用 `dsh plugin --profile <name> install --config.blockExoticSubdeps=false`。**单插件安装（索引路径）不需要这行**。

装完应出现这些能力：`bili_search` / `bili_video` / `bili_comments`、`view_image`、`agent_bus_post` / `agent_bus_inbox` / `agent_bus_status`、`tokeneconomizer`（折叠已并入它：`{action:"fold"}` 看清单、`{action:"unfold", name:"…"}` 取回）、`dsh-aegis`（插件权限门 Broker + CLI）。

> `dsh-approval-reason-relay` **不在元包内**（2026-12-12 按人类裁决改为 index-only）：它仍保留在索引里，需要时按单插件安装；元包不再注入它。
>
> `dsh-aegis` 目前只加载 Broker/CLI；它不会自动把其它插件塞进 Native Cell。逐个插件纳管需要单独配置 Cell 路由，属于后续阶段。

## 互斥规则（必读）

元包 insert 的 `id` 和单插件 insert 的 `id` **完全相同**：`bili-peek` / `view-image` / `agent-bus` / `tokeneconomizer` / `aegis-bootstrap`。（`approval-reason-relay` 只走索引单装，元包不再 insert。）

安装前自检：确认 profile 的 `dsh.profile.bundles` 里没有这五个 id 的单独来源，`package.json` 里也没有同名单插件依赖。规则是「同一 plugin id 只允许一个来源注入」。

**不要把元包和任何单插件同时安装或启用。** 同一个 id 被两个 bundle insert 时，DSH 不会报错、也不会去重；loader 以 id 为键，后应用的那层生效——结果是静默覆盖，看起来像「插件没装上」。

- 从单插件换到元包：先移除单插件的安装项（或把它从 profile 的 `dsh.profile.bundles` 里去掉），确认它不再提供对应 id，再安装元包。
- 从元包换到单插件：先移除元包，再安装单插件。
- 只装索引里的单插件、或只装元包，二选一。

## 安装：索引（按需单装）

`index.json` 是 format 1 市场索引。用法：

1. 先让 profile 挂上 DSH 自带的 `plugin-market` 行（可选 bundle，默认不挂；它提供 Discover 与索引读取）。
2. 在 Discover / 设置里添加索引 URL，或在 profile patch 里写：

```yaml
- id: plugin-market
  config:
    indexes:
      - https://raw.githubusercontent.com/ZJ929-max/dsh-plugins/main/index.json
```

3. 索引里每个版本都固定到 40 位 commit；客户端安装参数形如 `git+https://github.com/ZJ929-max/<插件仓库>.git#<40 位 commit>`（具体值以 `index.json` 为准）。

注意：

- `indexes` 只接受 `http(s)`；本地文件路径无效。
- `raw.githubusercontent.com` 有缓存延迟；刚更新的索引可能几分钟后才可见，急用可换 GitHub Pages。
- 索引 URL 在仓库创建前不存在；上线前请勿把这条 URL 配进 profile。

## 为什么 agent-bus 又回来了

2026-11-21 曾以「上游已有成熟实现、重合就不重复造」为由把 agent-bus 移出，但当时那条依据**未获人类确认**。2026-11-23 复核后推翻：npm 上的 `dsh-agent-bus` 只有 0.1.0 与 0.1.1（均发布于 2026-08-20，此后停更），其声明的仓库 `github.com/MistyBridge/dsh-agent-bus` 现在返回 **404**；而本仓 `ZJ929-max/dsh-agent-bus` 仍在更新（已到 1.3.0）。

结论：这不是「重合」，是**先行者停更且源码不可达、后行者还在跑**。按人类裁决重新纳入。

包名仍被上游占用（npm `dsh-agent-bus` 属 MistyBridge）→ 本包**不发布 npm**，索引只按 git commit 安装；若将来要发布，必须先改成唯一名字。

## 版本固定

| 插件 | 版本 | 仓库 | commit |
|---|---|---|---|
| dsh-bili-peek | 0.1.0 | ZJ929-max/dsh-bili-peek | `7f3850eae70129f71872d9c38da691b1e5919eda` |
| dsh-view-image | 0.1.0 | ZJ929-max/dsh-view-image | `5d220e6ca4a83a73c251887eb511a86c0360a4db` |
| dsh-agent-bus | 1.3.0 | ZJ929-max/dsh-agent-bus | `55d2e4636ee0ff3489d19b2ae3832cca7c9a80f0` |
| dsh-tokeneconomizer | 0.3.0 | ZJ929-max/tokeneconomizer-dsh | `84e274c8f1a27f2c3fd33d4bbd898e08997dd42e`（索引固定；元包跟 main 最新） |

升级分两条路：**元包**的依赖写 `github:ZJ929-max/<repo>`（跟 main 最新），装一次就是当时最新；**索引**继续按 40 位 commit 固定，升级时改 `index.json` 的 `versions[].source.commit`。元包不追求可复现，索引追求可复现。

## 许可证与 AI 披露

- 本仓库（元包 + 索引 + 文档）是 **MPL-2.0**，见 `LICENSE`。
- 六个插件的许可证**不统一**（2026-12-11 逐仓核对）：
  - MPL-2.0 且带 `AI-DISCLOSURE.md`：`dsh-bili-peek`、`dsh-view-image`、`dsh-agent-bus`、`dsh-tokeneconomizer`
  - MIT 且**暂无** `AI-DISCLOSURE.md`：`dsh-aegis`、`dsh-approval-reason-relay`（属已知差距，补上之前按现状描述）
- 本仓库不复制、不改变它们的许可证。
- 本仓库内容由 AI agent 起草、经人类审阅；详见 `AI-DISCLOSURE.md`。

## 目录

```
package.json          元包声明：dsh.bundle.patch + 跟 main 的依赖
patches/*.yml         五个插件的 insert 行（照抄，保留原 id；relay 只在索引）
index.json            format 1 市场索引
DESIGN-NOTES.md       索引 schema、版本策略、互斥规则、CI、验收证据
AI-DISCLOSURE.md      AI 参与范围与未验证项
.github/workflows/    CI 草案：结构校验 + 公开 commit 可达性
scripts/              零依赖校验器与 git pin 检查
docs/plugin-pack/     协调账本（LEDGER.md；索引 pin 与仓库 HEAD 的 SSOT，只读复算 GitHub）
```

## 协作与发布（谁在动这个仓库）

多位会话协同维护时，事实与判断分开，谁也不靠转述：

- **事实层**：`docs/plugin-pack/LEDGER.md` + `index.json` 是 SSOT。任何人 clone 后都能复算，单方说法不算数。
- **机器校验**：`scripts/validate.mjs` 查结构与三方一致；`scripts/check-pins.sh` 查每个索引 pin 是否可达、是否是默认分支的**祖先**，落后则发 `::warning::`。`CHECK_PINS_STRICT=1` 把落后升级为失败（用于发版前把关）。CI 每 30 分钟跑一次、并在每次 push 后立即跑一次，专门抓「上游仓库前进、本仓库没动」的漂移（GitHub 会节流定时任务，实际多为小时级；push 触发补上了这个空窗）。
- **调度**：范围声明写在 `claims/<标记>.json`（一人一文件、单写者、git 自动合并）；身份看总线的名字，不看职衔。push 被拒就是有人先到，rebase 后重试即可。
- **发布**：当前由协调会话执行；目标是移交 CI（同一套校验 + 自动重钉），让人只保留「成员增删」的裁决权。
- **授权**：跨会话转述的「人类同意」一律按未授权处理；要引用就先给 seq，接收方回读原话（流程见 skill `authorization-receipt`）。

## 已知限制

- 端到端安装已在一次性 profile 实测通过（见 `DESIGN-NOTES.md` §8.5）：索引单装零配置；元包需 `blockExoticSubdeps: false` 前置。
- `view-image` 的 patch 里 `codecDir` 是插件作者机器上的默认目录；其他机器可在 profile patch 覆盖，或把解码器放进 `PATH`。
- `dsh-tokeneconomizer`（随元包，跟 main）：**裁剪与折叠默认都只提议**——`foldMode` 默认 `propose` 只写候选清单、不调用 `tools.restrict`，`apply` 才在会话边界施加限制；被调用过一次的工具从下一次会话起永久免折；`scripts/fold-restore.mjs` 是不经过工具表的逃生阀。事实注入依赖仓库身份，换远端/换路径会重新学习。
