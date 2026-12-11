> **2026-11-23 现状校准**：成员、pin 与角色一律以 `LEDGER.md` 为准。本文 §1「本轮结论」与 §2 目录树写的是第一轮骨架（tool-fold 独立成包、索引 5 条），**已过期**：折叠并入了 `dsh-tokeneconomizer`（0.3.x），`patch 10-tool-fold.yml` 已移除。**2026-12-11 现状**：6 依赖 / 6 patch / 索引 6 条（bili-peek、view-image、agent-bus、tokeneconomizer、approval-reason-relay、aegis），以 `index.json` 与 `LEDGER.md` 为准。§3 起的 index schema 与两轨制仍然有效。并发模型见 `LEDGER.md` §五与 `claims/README.md`。**2026-12-12 现状**：按人类裁决 A 方案，`dsh-approval-reason-relay` 改为**仅索引**（元包不再注入）——元包 5 patch / 5 依赖，索引仍 6 条（relay 供单装）；profile 保留 `cordis.patch.yml` 的 insert 作为唯一提供者。以 `index.json`、`README.md` 与 `LEDGER.md` 为准。
>
> **2026-11-21 变更**：agent-bus 已移出元包与索引（上游 MistyBridge/dsh-agent-bus 定位重合，见 README）。**它当时只是本机保留的内部协调通道，不对外分发。**（2026-11-23 起按人类裁决恢复为成员，见 `LEDGER.md`；下文涉及它的段落保留为历史记录。）

# DESIGN-NOTES —— 元包 + 索引（第一轮骨架）

> 版本 0.1.0 · 2026-11-20 · 写作用域仅 `plugin-pack/`。
>
> **2026-11-23 更新**：repin 定时从「每天 03:37」改为「每 30 分钟」，让 `index.json` 的 40 位 pin 基本贴着各插件 main。两条路径的口径不变：元包 `dependencies` 始终浮动到 main（新装即最新），索引负责钉 commit（可复现）。
> 本文件记录设计决定、索引 schema、版本固定策略、互斥规则、CI 草案，以及第一轮的只读比对证据。

## 1. 本轮结论

1. 元包是**纯 bundle**：没有运行时代码，只有 `package.json`、`patches/*.yml`、索引和文档。
2. 元包依赖四个插件，全部固定到 40 位 commit：dsh-tool-fold、dsh-bili-peek、dsh-view-image、dsh-agent-bus。
3. `index.json` 是 format 1，收录五个插件（多一个仅索引的 dsh-tokeneconomizer），已用 DSH 自带解析器校验通过。
4. 四个 patch 文件与插件仓库的 `cordis.patch.yml` **语义逐字段相等**（见 §6）。
5. 未执行 `install_bundle`，未改 profile，未碰 `%USERPROFILE%\.dsh`，未改任何插件源码。
6. 账号动作（建 GitHub 空仓、push、发布索引 URL）全部留待下一轮，需要人类操作或授权。

## 2. 目录

```
plugin-pack/
├─ package.json                 元包：dsh.bundle.patch 数组 + 四个 git 依赖
├─ patches/
│  ├─ 10-tool-fold.yml
│  ├─ 20-bili-peek.yml
│  ├─ 30-view-image.yml
│  └─ 40-agent-bus.yml
├─ index.json                   format 1 市场索引（5 个插件）
├─ README.md                    安装 / 互斥 / 许可
├─ AI-DISCLOSURE.md
├─ DESIGN-NOTES.md              本文件
├─ LICENSE                      MPL-2.0（与工作区 MPL-2.0.txt 逐字节一致）
├─ .gitignore
├─ .github/workflows/validate.yml
└─ scripts/
   ├─ validate.mjs              零依赖结构校验
   └─ check-pins.sh             无需 token 的公开 commit 可达性检查
```

## 3. 索引 schema（format 1）

权威定义在 DSH 的 `@deepseek-ai/dsh-plugin-market-index`（0.2.2-rc.3 随安装包分发）。本轮直接加载了该模块的 `parseMarketIndex` 做校验，而不是只照文档手写。规则要点：

```jsonc
{
  "format": 1,                          // 必须严格等于数字 1
  "title": { "en": "…", "zh": "…" },    // 必填；LocalizedText，含 en
  "description": { "en": "…" },         // 可选；给对象时也必须含 en
  "metadata": {                         // 可选；category/label/sortKey 先声明再引用
    "categories": { "tools": { "title": { "en": "Tools" } } }
  },
  "plugins": [
    {
      "name": "dsh-tool-fold",          // 合法 npm 包名，全局唯一
      "title": { "en": "Tool Fold" },   // 可选
      "description": { "en": "…" },     // 可选
      "homepage": "https://…",          // 可选；http(s)，允许 fragment
      "repository": { "url": "https://…" }, // 可选；directory 可选
      "versions": [                     // 必填、非空；读取方按 SemVer 降序排序
        {
          "version": "0.2.0",           // 精确 SemVer，不能写范围
          "publishTimestamp": 1795157526, // 整数 Unix 秒，[0, 1e11)
          "source": {
            "type": "git",              // npm | git
            "url": "https://github.com/ZJ929-max/dsh-tool-fold", // canonical https，≥2 段路径
            "commit": "cd2e029e307754b24be23bc305bc2937fac5a536" // 小写 40 位
          }
        }
      ]
    }
  ]
}
```

未定义的成员会被解析器忽略并丢弃；`icon` 可省略（本轮没有托管图标）。本轮 `index.json` 未使用 `metadata`，因此没有 category/label 的声明负担。

### 3.1 本轮校验结果

用安装包里同一份解析器执行：

```text
parseMarketIndex(index, "https://raw.githubusercontent.com/ZJ929-max/dsh-plugins/main/index.json")
→ OK, plugins = 5
target dsh-tool-fold      → git+https://github.com/ZJ929-max/dsh-tool-fold.git#cd2e029…
target dsh-bili-peek      → git+https://github.com/ZJ929-max/dsh-bili-peek.git#7f3850e…
target dsh-view-image     → git+https://github.com/ZJ929-max/dsh-view-image.git#5d220e6…
target dsh-agent-bus   → git+https://github.com/ZJ929-max/dsh-agent-bus.git#c7a5b9c7…
target dsh-tokeneconomizer→ git+https://github.com/ZJ929-max/tokeneconomizer-dsh.git#c338fb4…
```

安装参数由 `marketInstallTarget()` 生成，和索引里的 source 一致。**索引本身还不能被远端读取**：仓库未建，URL 未上线。

## 4. 版本固定策略（2026-11-21 起两条轨道）

- **元包轨道：跟 main 最新。** package.json 依赖写成 github:ZJ929-max/<repo>（不带 #commit），装一次就拿各插件当时的最新 main；不追求可复现。
- **索引轨道：钉 40 位 commit。** index.json 的 versions[].source.commit 必须可复现，供需要固定版本的场景。
- 两条轨道可以不同步：元包领先、索引落后是正常状态；LEDGER.md 记录索引 pin 与仓库 HEAD 的关系。
- **校验分工（2026-11-21 修正）**：浮动依赖下 `validate.mjs` 会跳过「索引 ↔ 依赖同 commit」那一段（依赖没有 commit 可比），所以那条不变式改由 `check-pins.sh` 承担——它检查 pin 可达且是默认分支的祖先，落后发 warning，`CHECK_PINS_STRICT=1` 时失败。CI 每天定时跑一次以发现「上游前进」造成的漂移。
- 代价：元包安装结果随时间漂移；出现问题时先记录安装时间，再按索引回退。

## 4.1 版本固定策略（旧版，已废弃）

- **唯一粒度是 commit**：依赖串 `github:owner/repo#<40-hex>`；索引 `source.commit` 同一个值；patch 头部注释引用同一个 commit 的 `cordis.patch.yml`。不跟分支、tag 或 semver 范围。
- **为什么不用 tag**：索引只认 40 位 commit；tag 可以被移动，commit 不会。
- **升级流程**（仓库上线后）：
  1. 在插件仓库提交并 push，得到新的 40 位 SHA；
  2. 改 `package.json` 对应依赖串；
  3. 改 `index.json` 对应 `versions[0]`：`version`、`publishTimestamp`（新提交的 Unix 秒）、`source.commit`；
  4. 改对应 patch 头部注释里的 commit；
  5. 跑 `node scripts/validate.mjs` + CI 的 `check-pins.sh`；
  6. 元包仓库自身打一个新的 commit（不要求 tag；安装串写死 commit）。
- **索引版本降序**：每个插件现在只有一个版本；将来加版本时，解析器会按 SemVer 排序，但源文件里也应按降序写，便于人读。
- **元包自身的版本**：`package.json` 的 `version`（0.1.0）只是元包的人读标识；安装不按它解析，按安装串里的 commit。

## 5. 元包与单插件互斥

机制（0.2.2-rc.3 源码调研结论）：

- 元包与单插件都会 insert 同一个 `id`（`tool-fold` / `bili-peek` / `view-image` / `agent-bus`）。
- 同一个 id 被两个 bundle insert 时，**不报错、不去重**；loader 以 id 为键，**后应用的层生效**。
- 层序：`dsh.profile.bundles` 数组序 → profile `cordis.patch.yml` → home/--patch。因此谁最后装/最后改，谁覆盖，过程是静默的。
- 元包的 `dependencies` 只负责把包装进 node_modules；如果用户另外把单插件作为 bundle 安装，它会多出一层同 id 的 insert —— 冲突就是这样发生的。
- 实现前提：DSH 初始化 profile 时写入的 pnpm 配置含 `nodeLinker: hoisted`（见 `@deepseek-ai/dsh-app-boot` 的 `PROFILE_PNPM_WORKSPACE`），元包的传递依赖因此提升到 profile 根，patch 里的 `name` 才能在 profile 的 node_modules 里解析到。

### 5.1 只读组合实验（本轮）

不安装、不改 profile，只用 DSH 自己的组合函数复现层叠加：

- 用 `bundlePatchPaths(plugin-pack, pkg.dsh.bundle)` 得到 4 个 patch 文件，逐个 `loadOverlayPatches`，再 `composeEntries` → **4 行、0 条 warning**，id 为 `tool-fold` / `bili-peek` / `view-image` / `agent-bus`。
- 在同一组合里再拼入 `tool-fold/cordis.patch.yml` → **5 行、0 条 warning**，id 序列为 `tool-fold` / `bili-peek` / `view-image` / `agent-bus` / `tool-fold`；按 id 建 `Map` 后是 4 行，`tool-fold` 取最后一层。

结论：组合层确实不去重、也不报警，后拼入的同 id 行排在后面（与源码调研的「后者生效」一致）。真实 loader 的挂载覆盖仍需双装实验确认，因此 README 把「二选一」写成硬规则而不是可选项。

> agent-bus 已于 2026-11-21 移出整合包；本节含 agent-bus 的表格为历史记录，不代表现状。

## 6. Patch 只读比对（本轮证据）

方法：用 `yaml` 解析器分别读取插件仓库的 `cordis.patch.yml` 与本仓库的 patch 文件，`JSON.stringify` 后比较；同时用官方 `parseMarketIndex` 验证索引。比对时间：2026-11-20 14:5x（Asia/Hong_Kong）。

| 插件 | 插件源文件:行 | 元包文件:行 | id / name / config | 结果 |
|---|---|---|---|---|
| dsh-tool-fold 0.2.0 | `tool-fold/cordis.patch.yml:2-6` | `plugin-pack/patches/10-tool-fold.yml:5-9` | `tool-fold` / `dsh-tool-fold` / `{enabled: true}` | 语义相等 ✅ |
| dsh-bili-peek 0.1.0 | `bili-peek/cordis.patch.yml:2-4` | `plugin-pack/patches/20-bili-peek.yml:4-6` | `bili-peek` / `dsh-bili-peek` / 无 config | 语义相等 ✅ |
| dsh-view-image 0.1.0 | `view-image/cordis.patch.yml:2-9` | `plugin-pack/patches/30-view-image.yml:5-12` | `view-image` / `dsh-view-image` / `{enabled, defaultMaxWidth, codecDir, cacheMaxAgeDays}` | 语义相等 ✅ |
| dsh-agent-bus 1.0.0 | `agent-bus/cordis.patch.yml:1-3` | `plugin-pack/patches/40-agent-bus.yml:4-6` | `agent-bus` / `dsh-agent-bus` / 无 config | 语义相等 ✅ |
| dsh-tokeneconomizer 0.2.0 | `C:\dev\tokeneconomizer-dsh\cordis.patch.yml:1-7` | 不随元包安装 | `tokeneconomizer` / `dsh-tokeneconomizer` / `{enabled, facts, loopguard}` | 仅登记索引，不复制 |

补充说明：

- `view-image` 的 `codecDir: 'C:\dev\tools\codecs'` 是插件自己的默认值（见 `view-image/README.md:28` 与 `view-image/README.md:76`），不是元包另加的机器路径；其他机器可用 profile patch 覆盖。
- `dsh-agent-bus` 的 `package.json` 带 `"private": true`。作为 git 依赖安装通常不受影响，但**发布前建议由 owner 评估是否去掉**；本轮不改别人的文件。
- `dsh-tool-fold` 的源码目录是 `tool-fold/`，其 `package.json` 的 name 是 `dsh-tool-fold`；`dsh-tool-fold/` 目录只有 patch 等文件，不是仓库根，故比对以 `tool-fold/` 为准。

## 7. CI 草案（GitHub Actions，无需额外 token）

文件：`.github/workflows/validate.yml`，两个 job：

1. **structure**：`node scripts/validate.mjs`。零依赖，检查：
   - `package.json` 的 license、非 private、`dsh.bundle.patch` 数组、`files` 含 patches；
   - 每个依赖是 `github:owner/repo#<40-hex>`，且每个依赖恰好被一个 patch 覆盖；
   - patch 的 id 唯一、`name` 是依赖名、头部注释 commit 与依赖 pin 一致；
   - `index.json`：format 1、title 含 en、name 合法且唯一、versions 非空降序、精确 SemVer、整数 publishTimestamp、git source 为 canonical https + 40 位 commit；
   - 索引与依赖交叉核对：同一插件的 commit/URL 必须一致；除 `dsh-tokeneconomizer`（仅索引）外，索引条目必须是元包依赖。
2. **pinned-commits**：`bash scripts/check-pins.sh`。对每个依赖做匿名 HTTPS `git fetch --filter=blob:none`（所有分支与 tag），再 `git cat-file -e <commit>^{commit}`。仓库不存在或 commit 不可达 → job 失败。不用 token、不读 secret；`permissions: contents: read` 只够 checkout 本仓库。

已知限制：

- 本机 DSH 沙箱拒绝子进程命名管道，`git` 无法在本地跑 `check-pins.sh`；该脚本的执行证据只能在 CI 或正常桌面 shell 里取得。本轮只对脚本做了静态检查。
- CI 的 `validate.mjs` 是官方解析器的**近似**，不是官方实现。本轮已在本地用 DSH 自带的 `@deepseek-ai/dsh-plugin-market-index` 做过权威校验（§3.1）；将来若确认该包在 npm 公网可用，可把官方解析器加成 devDependency，作为 CI 的第二道闸。在确认之前不写进 workflow，避免 CI 因装不到包而红。

## 8. 开放问题 / 下一轮

1. **建仓（阻塞发布）**：dsh-tool-fold、dsh-bili-peek、dsh-view-image、dsh-agent-bus、dsh-plugins 五个空仓。需要人类在 GitHub UI 建，或提供 token；本轮未做任何账号操作。建仓时不要勾 README / .gitignore / license：本地 commit 的 SHA 才会在 push 后保持不变；若远端先有提交、必须 force push 才能替换，SHA 变了就要把依赖串、索引和 patch 头三处一起重钉。
2. **索引托管 URL**：默认 `raw.githubusercontent.com/.../main/index.json`；raw 有缓存延迟，可改 GitHub Pages。等仓库有 main 分支后再写进 README 的可用状态。
3. **端到端安装实测**：在一次性 profile（不碰 `%USERPROFILE%\.dsh`）里装元包，核对四个工具面、四个 id、以及互斥双装的实际行为。
4. **官方解析器进 CI**：先验证 `@deepseek-ai/dsh-plugin-market-index` 的公网 npm 可用性与版本。
5. **发布前清理**：agent-bus 的 `private: true`；元包 `index.json` 的 `publishTimestamp` 是否改用实际的发布时间（当前用的是对应 commit 的时间）。
6. **图标**：如需要 Discover 图标，给每个插件加托管 SVG/PNG 并填 `icon`；不阻塞功能。

## 8.5 E2E 实测（2026-11-20 15:55，一次性 profile）

- 建 profile：`dsh --profile packtest --from-default-profile web --dump-config`（不启动 GUI）
- 元包安装：profile 依赖 `dsh-plugins@github:ZJ929-max/dsh-plugins#f0fb3af`，且 `pnpm-workspace.yaml` 需加 `blockExoticSubdeps: false`
- 结果：`install exit=0`；node_modules = dsh-plugins + dsh-tool-fold + dsh-bili-peek + dsh-view-image + dsh-agent-bus
- `dsh --profile packtest --dump-config` 出现四条：`tool-fold / dsh-tool-fold`、`bili-peek / dsh-bili-peek`、`view-image / dsh-view-image`、`agent-bus / dsh-agent-bus`
- 对照：另建 packtest2 单装 `dsh-tool-fold`，默认 pnpm 配置直接 exit=0，dump 出现 `tool-fold`
- 结论：索引单装可用；元包一键装可用，但需要那一行 pnpm 配置（或 `--config.blockExoticSubdeps=false`）。去掉前置的根办法是插件发 npm。

## 9. 验收清单（交给 lead）

- [x] `plugin-pack/` 下文件齐全：package.json、patches/*.yml、index.json、README、LICENSE、AI-DISCLOSURE、DESIGN-NOTES、.gitignore、CI、scripts。
- [x] 未 `git init`；未执行 `install_bundle`；未改 profile 或 `%USERPROFILE%\.dsh`；未改四个插件目录。
- [x] `index.json` 通过 DSH 自带 `parseMarketIndex`；四个 patch 与插件源文件语义相等；四个依赖 pin 通过 `parseInstallSpec` / `pinnedGitOrigin`。
- [ ] 远端仓库与索引 URL 上线（下一轮，需要人类）。
- [ ] 一次性 profile 的端到端安装实测（下一轮）。

## 10. 分层规则：联动属于整合包层，不属于插件（2026-11-23 人类裁定）

背景：agent-bus 与 TokenEconomizer 的评审表里留下过 A8 一类「联动」条目（互相裁剪提示、共享统计等）。人类裁定：**大多数用户是单装某一个插件**，联动写进插件里会让单装的人背上一堆用不上的字段，还会把两个插件的版本绑死；所以联动一律放整合包层。

规则：

1. 插件层只暴露**本插件能独立说清楚**的能力：自己的工具、自己的设置、自己的默认值。插件之间不互相 `import`、不互相探测、不读对方的状态文件。
2. 跨插件的联动一律放整合包层：本仓库的组合 patch、元包依赖、索引描述，或者使用者同时装两个插件后自行组合。整合包只做组合，不含运行时代码。
3. 联动若需要共享数据，走**公开的工具面**（例如 agent-bus 的 `agent_bus_status`），不走内部文件；这样单装成立、多装才有联动。
4. 已经写进插件的联动字段/代码要移出时，先在 `LEDGER.md` 记一行再动，避免两处同时改。

落地情况：agent-bus 1.3.0 只保留「设置里的整合开关 + 标准 Config schema」，A8 系列不进入插件。
