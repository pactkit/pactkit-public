# Changelog

## [5.1.0] - 2026-12-01

### Highlights

- PactKit no longer installs bundled agent roles. This keeps native coding agents in control while preserving Spec-driven development, TDD, and the existing PDCA entry points.
- Optional `skill_preset: lean` keeps six supporting wrappers and all PDCA entries. The default remains full. The shared runtime uses eight engineering principles; specialist references are optional and driven by actual change risk.
- Global setup and update do not create project YAML. Project policy and overrides remain available where a team needs them. Ordinary coding does not activate PDCA just because a file exists.
- Native CodeGraph and secret detection remain available without adding mandatory steps. Local branch protection is opt-in; remote branch protection is unchanged.

### Upgrade

1. Install matching 5.1.x Core and adapters. Classic is bundled. Codex and OpenCode use separate PyPI packages; DSH Python uses the matching Git-tag install from its `python/` subdirectory. The DSH JavaScript plugin is a separate install. Copilot remains a compatibility host, not a 5.1 release target.
2. Preview the global change with `pactkit update --check`. Opting in to Lean on an existing host requires `pactkit update --allow-component-drift`. Edited or unowned skills are preserved; Codex prints its recovery archive location.
3. Review any project migration prompt before confirming; existing tracked or user-owned configuration is not automatically deleted. Use `pactkit adopt` only if you intentionally want to establish project configuration. Set explicit local branch protection where a team previously relied on the defaults.

## [5.0.3] - 2026-11-27

**评审第三至十八轮补丁：根目录语义、写入边界、有效配置与预览一致性收敛。全局部署边界前置校验覆盖所有写入路径（命令 Skill/后处理），预览与执行共用同一校验。核心与三适配器发行版本对齐到 5.0.3（边界 API `_mkdir_within`/`assert_global_component_boundary` 首发，依赖下限随之提升）。**

### 写入边界精化：符号链接管理的合法全局共享（round34）

- 全局部署边界守卫精化（评审 round30 #4 方向）：越界符号链接目标**在 git 工作区内→拒绝**（零项目写入不变）；目标在**非 git 的用户/宿主目录→放行**（如 `~/.claude/skills/x -> ~/.agents/skills/x` 的跨宿主共享技能，是合法全局配置管理，非项目逃逸）。组件目录自身越界、嵌套越界、部署锁越界三处同原则。
- 修复本地 5.0.3 部署被共享技能链接误拦的问题；旧边界测试的逃逸目标改为 git 项目以保留「项目逃逸拒绝」语义。

### Release Stabilization（round33，架构验收 PASS 后首修）

- 架构验收 PASS，Zero-Init 持续重构结束、转入稳定维护。本轮仅两项发布前小修补：
- **P2**：`update --if-needed` 的跳过判定——已安装 generator 版本不可验证（None）时**不满足跳过条件**（与 `_installed_adapter_version` 注释一致）；实际能否部署仍由兼容门禁裁决。跳过判定提为模块级 `_host_deployment_current` 以便直接验证。
- **P3**：Bash 相对 `cd` 回归用例改用**两个不同治理根**的 repo fixture，使「对执行目录解析」与「对治理根解析」产生不同结果，具备区分度。

### 收口与稳定（round32，CONDITIONAL PASS 三项）

- **Execution CWD 与 Governance Root 解耦**（Finding 1，P1）：修复 round31 引入的回归——`hook_entry` 区分 `execution_cwd`（原始 session cwd，解析相对 command/patch/file 路径）与 `root`（canonical 项目身份，治理/配置/Evidence）。`check_edit_tool`/`check_apply_patch_tool` 增 `execution_cwd` 参数，相对路径对执行目录解析、治理仍对项目根；Bash 相对 `cd`/`git -C` 对执行目录解析后再解析治理根。monorepo 子目录的相对 apply_patch 不再裁决错文件。
- **Config Discovery 收敛到 Git Worktree 边界**（Finding 2，P2）：`find_pactkit_yaml_layers` 的向上发现以 git worktree 为上界——独立内层 Git repo 不发现外层项目配置，monorepo 子目录仍找到仓库顶；非 git 目录保留向上。诊断与执行作用域一致。
- **Manifest 记录 Adapter 版本**（Finding 3，P2）：`write_deploy_manifest` 增 `adapter_version`（实际安装发行包版本，复用注册来源检测）；`update --if-needed` 逐 Host 消费 adapter 版本——adapter 独立升级（core 不变）不再被跳过。
- 评审建议本轮后结束持续重构、转向稳定；其余新能力暂缓。

### Root/Config 作用域横向收口（round31，API 级）

- **配置读取作用域由 API 自身表达**（Finding 1）：`load_effective_config` / `load_effective_config_with_source` 传入**显式已解析项目根**时默认 `bounded=True`（只读本项目，不向上借用外层项目）；`root=None` 才是 discovery。`config_source_facts` 对已解析根默认 bounded；发现型诊断 `effective_config_source` 显式保留向上。不再逐点 `bounded=True`，新增消费者默认落在正确作用域。
- **Hook 消费统一 Root 解析契约**（Finding 2）：`hook_entry` 不再用 payload 的原始 session cwd 直接覆盖 root，而是对其重新执行 canonical 项目解析（git 有界，与 CLI 同一契约）——monorepo 子目录治理项目根而非原始子目录；未采纳 cwd 回退自身。Root/Policy/Evidence 跨 CLI 与 Hook 同一项目身份。
- 评审 Finding 3/4/5/6 经对照当前代码核实已在 round7–30（`db204252`）修复（多 Host `--if-needed`、默认全局写入边界、drift 空集合、集成预览披露），本轮评审基于推送前旧提交 `0f5e3a0`。

### 归属/预览/卸载/兼容一致性深化（round26–30）

- **预览取 Host 实际写入计划**：新增 `preserve_writer_paths` 与 `ownership_hashes` 两个 SPI（DeployerBase 默认 + Codex 覆盖）。预览的非文件分类与归属判断不再靠 Core 布局猜测，而是取适配器实际写入器/合并账本——Codex sprint 阶段胶囊、命令引用与执行同源（round26 #2、round27 #2、round28 #2）。
- **版本兼容 fail-closed**：`packaging` 声明为运行时依赖；兼容检查用标准 PEP 440 排序（`5.0.2+build1`/`rc1` 不再冒充新补丁），从**实际注册发行包名**读版本；已注册 Adapter 版本不可验证时**阻止写入**，`--allow-adapter-skew` 可显式覆盖（round26 #3、round27 #1、round28 #1、round29 #1、round30 #3）。
- **卸载时序与边界**：先持久化撤销冲突归属（保留受管边界供重试）→清候选→最后删清单；首次删除前标记 `uninstalling`，`update --if-needed` 识别该状态不跳过修复；卸载走 Host 合并归属并清除命令账本；清单/账本删除复用受管边界校验，符号链接外泄不删外部文件（round26 #1、round27 #3、round28 #3、round29 #2、round30 #2）。
- **更新/卸载同根互斥**：新增边界保护的 `global_deploy_lock`（锁路径越界即拒绝，预览同条件），全局部署与卸载共用每根独占锁，避免并发删掉刚写的新清单（round29 #3、round30 #1）。
- Codex 适配器：sprint 阶段引用走共享归属写入器；回滚事务纳入全部 Skill/命令/脚本候选（详见 pactkit-codex CHANGELOG）。

### 卸载清 manifest + Codex 归属写入 + 预览批次停止（round25）

- `run_uninstall` 在候选清理后**清除部署 manifest**（init 的逆操作）：旧版误登记的用户 Agent 哈希不再因候选被扫掉而在重装时复活，卸载后重装仍保留用户原件（#1）。
- 批量预览遇 `would fail` 产物冲突（如目录占用 `.pactkit-version`）即停批次，沿用路径边界拒绝的停止语义，不再列实际执行到不了的后续 Host（#3）。
- Codex 适配器：普通 Skill 与命令 SKILL.md 改用 Core 共享 `preserve_or_write`（覆盖前归属判断），归属读取走冲突感知 `load_previous_hashes`，被保留的命令不登记进命令账本——实际写入与预览的 preserve-writer 分类一致（#2，详见 pactkit-codex CHANGELOG）。

### 升级归属读取冲突排除 + 预览按写入策略分类（round24）

- `load_previous_hashes` 在**读取归属时**排除仍有 `.pactkit-new` 兄弟的记录：已发布 5.0.0/5.0.1 曾把用户编辑的 Agent 原件误登记进 manifest，升级到新版后首次更新/停用清理/卸载不再据这条旧记录覆盖或删除原件（新清单过滤写在写后、太晚）。覆盖、`retire_disabled_skills`、uninstall、预览 `_proven` 共用这一冲突感知视图（#1）。
- 预览 `_diff_deploy_tree` 的归属读取改走 `load_previous_hashes`（不再直读 json），与执行同源。
- 提取 `preserve_writer_artifacts` 作为**单一枚举源**：`pactkit_owned_files` 消费它做哈希（冲突守卫统一），预览据 `preserve_writer_relpaths` 区分非文件目标的写入策略——preserve_or_write 管理的产物被目录占用时报「preserve」，直接原子写入的产物（Gate 插件/manifest/合并语义文档）被占用时报「would fail」，与实际执行一致（#2）。

### Agent 归属冲突守卫 + 预览 skew 透传 + 非文件保留（round23）

- `pactkit_owned_files` 的 **Agent 分支**补上 `.pactkit-new` 冲突守卫（与 Skills/命令/规则同判据）：用户编辑的 Agent 原件被写入器保留后，最终 manifest 不再认领其哈希，连续两次更新都不覆盖原件（Classic/OpenCode/DSH 共享此逻辑，#1）。
- **同类缺陷一并收口**：prompt-form 命令分支同样补上守卫（SPEC-4.0-09 记录的不对称即此缺陷的休眠形态，copilot 自有写入器暂不产候选）；原钉住不对称的测试改为钉住「每种布局都拒绝认领被保留原件」。
- `--allow-adapter-skew` 透传到预览**渲染**（不止筛选）：版本不匹配但已显式允许、真实路径合法的 Adapter，预览不再因 `deploy()` 默认 `allow_skew=False` 复检而报错，与实际执行一致（#2）。
- 预览 `_diff_deploy_tree` 沿用写入器的文件类型判断：目标路径被目录/特殊文件占用时输出「preserve (non-file at target path)」，不再 `read_bytes()` 触发 `IsADirectoryError` 崩溃（#3）。

### 首次安装边界 + 失败重试归属 + 预览/执行同选择（round22）

- `_git_worktree_root` 对**尚不存在**的全局目录从解析后最近一个已存在父目录判定工作区归属：`~/.config` symlink 到仓库内目录、`opencode/` 尚未创建时，首次安装不再把「git 子进程 cwd 不存在」误读为「无工作区」而在项目里创建全局目录（#1）。
- OpenCode 移除中途按目录名/文件名登记哈希的两段遍历；归属只在最终 `write_deploy_manifest` 提交时记录（`pactkit_owned_files` 的 `.pactkit-new` 守卫排除被保留的用户原件）。Gate 插件写入失败后，重试不再把用户原件误认作 PactKit 已管理文件而覆盖（#2）。
- 预览与执行共用同一份 Host 选择结果 `select_global_deploy_hosts`（复用 `global_write_roots` 候选枚举 + 执行侧 compat/global-only/`--allow-adapter-skew` 过滤）：被跳过的 Host 的越界目录不再让预览误报批次停止，`--allow-adapter-skew` 透传到预览（#3）。复用既有候选源，不新增宿主名字符串派发点（SPI firewall 棘轮保持绿）。

### 工作区归属判定 + Skill 用户保护 + 批量语义（round21）

- 全局根边界用 `_git_worktree_root` 判定解析后目标是否**属于** Git 工作区：symlink 到仓库子目录（`tools/claude/`）也拒绝，不再只看直接 `.git` 子项（#1）。
- 普通 Skill 的 CLI→script 转换经 `_deploy_skills(content_transform=)` 在归属判断前完成，用户编辑的 SKILL.md 被保留而非被后处理改写（与命令同序，#2）。
- `--format all --check` 遇越界 Host 即停（匹配执行批次语义），不再列后续 Host 的变更（#3）。
- 命令保护回归用例改用实际命中转换规则的文本，断言原件字节不变 + `.pactkit-new` 候选（#4）。
- 修复预存测试：OpenCode 插件激活标记（含 DSH `.agents/pactkit.yaml`）从判据泄漏检查中排除（激活标记由独立测试钉住同源）。

### 全局根重叠 + 用户文件保护 + DSH 版本契约（round20）

- `assert_global_component_boundary` 校验全局根**本身**不是 Git 项目工作区：`~/.claude` 整体 symlink 到项目时，创建组件前拒绝（Story B 零项目写入，#1）。
- OpenCode CLI→script 转换经 `_deploy_commands(content_transform=)` 在归属判断**之前**完成，用户编辑过的命令文件被保留而非被后处理改写（#2）。
- DSH 版本 5.0.3、依赖下限 `>=5.0.3`（`assert_global_component_boundary` 首发版本，#3）。
- 全局 `--check` 与执行共用 `extra_dirs=("plugins",)`，OpenCode 插件越界预览也报 abort（#4）。
- 真实 adapter 回归用例在未注册环境 skip（Core 派发验证用注册测试 adapter，真实 adapter 用例由安装候选包的环境执行，#5）。

### Core 派发层强制边界 + 跟随根内链接（round19）

- Core 全局派发（format=all 与单格式）在调用 adapter **之前**自行执行 `assert_global_component_boundary`，不依赖 adapter 版本——只升级 Core 时旧 adapter 的写入路径也被拦截（#3）；DSH 共享 Skill 清理前同样受校验（#2）。
- `_reject_escaping_symlinks_under` 跟随**根内** symlink（环保护）：`skills/project-sprint`→根内目录→`references`→项目 的嵌套越界被捕获，目录扫描不再漏掉经根内链接访问的越界（#1）。
- `assert_global_component_boundary(extra_dirs=)` 纳入 OpenCode `plugins/`，插件越界在其他组件写入前拒绝（#4）。
- 回归用例断言边界拒绝原因（非仅非零退出），确认调用进入 adapter 而非参数解析错误（#5）。

### 全局写入统一边界 + 版本契约对齐（round18）

- `assert_global_component_boundary`：全局部署在**任何**写入前校验组件目录自身+子树，越界即终止——覆盖 Codex 命令 Skill（atomic_write）、OpenCode 命令后处理等所有下游写入路径（Story B R1，#1）。
- 版本契约：边界 API 首发于 core 5.0.3，三适配器版本与依赖下限提升至 `>=5.0.3,<5.1.0`，杜绝与无该 API 的 core 组合触发 ImportError（#2）。
- 全局 `--check` 改用与执行相同的 `assert_global_component_boundary`，顶层组件目录自身越界（指向外部空目录）也报 abort（#3）。
- integration 首写前清单纳入项目根 `.pactkit-backups/`，Hook 备份越界在配置提升前拒绝（#4）。

### 嵌套路径终止 + 预览同校验 + 锁先于 bootstrap（round17）

- `_mkdir_within` 越界即**抛异常终止部署**（不再返回 False 让调用方继续）：嵌套 `skills/<name>/`、`scripts/` 越界 symlink 在首次创建前终止；Classic 与 Codex 全局 Skill 部署同覆盖（#1）。
- 全局 `--check` 扫描真实根组件子树越界 symlink，报告与执行一致的 abort；Hook 备份预览校验 `.pactkit-backups/` 边界，越界报 refused（#2）。
- bootstrap 写 `.version` 前若 `locks/` 越界则跳过：锁路径检查先于 bootstrap，拒绝时零写入（#3）。
- Codex 分类表补 `_mkdir_within` 行；新增真实 CLI 端到端见证。

### 边界失败即终止 + bootstrap 边界 + 迁移判定顺序（round16）

- Classic 全局部署在组件目录越界时**终止该 Host 部署**（先于任何 mkdir/写入/清理）：命令归属清单与旧 Skill 清理不再落到项目（#1）。
- `record_version`（bootstrap）写 `.version` 前校验 `.pactkit/` 真实路径：真实 CLI 先跑 bootstrap 也不会在外部目录写版本标记（#2）。
- `predict_channel_install` 在合并**前**检测原始 MCP handler，真实旧 MCP Hook 迁移的备份不再漏报（#3）。
- 新增真实 CLI 端到端见证（subprocess 走完整 bootstrap+dispatch 流程，非单元绕过）。

### 共享写入器边界 + 预览备份 + reconcile 顺序（round15）

- 共享写入器 `preserve_or_write` 校验真实落点：`~/.claude/skills/` 等父目录越界 symlink 拒绝写入（覆盖 Classic 全局 Skill/Rule/Agent，Story B，#1）。
- `predict_channel_install` 报告 MCP→shell 迁移的备份写入（`.pactkit-backups/`），预览不再只报 Hook 文件更新（#2）。
- `config reconcile --apply-safe` 在 promotion 写根级配置**之前**校验锁路径，越界即拒绝退出 1；sync refused 也退出非零，不再先写后退 0（#3）。

### 父目录边界 + 单次提交 + 锁边界 + 预览深层判定（round14）

- OpenCode 全局 gate plugin 写入前校验真实路径：`plugins/` 越界 symlink 拒绝落盘到项目（原子写只保护最终替换，父目录链接仍决定 temp/final 位置，Story B，#1）。
- `write_deploy_manifest` 增 `extra_files`：OpenCode plugin 归属与 version+digest 在**同一次** manifest 提交落盘，中断不会留下「已标记完成但 plugin 归属待补」（#2）。
- `sync_project_config` 校验 `.pactkit/locks/config-sync.lock` 真实路径，越界锁目录拒绝（即使配置无需更新，#3）。
- `predict_channel_install` 复用实际 hooks 结构校验（hooks 须 dict、PreToolUse 须 list）+ hook 合并 + ownership 判定，`{"hooks":[]}` 等会拒绝的情形预览不再误报 update（#4）。

### 全局写入边界 + 部署完成时序 + 预览判定（round13）

- 全局 manifest 写入（`write_deploy_manifest`）校验真实路径并原子写：`~/.claude/.pactkit-deployed.json` 若是指向项目文件的 symlink，拒绝跟随覆盖（Story B 全局边界，#1）。
- OpenCode 先装 gate plugin 再 stamp manifest（version+digest）：plugin 写入失败/中断时 manifest 不被标记完成，`--if-needed` 会修复而非跳过留下缺失/旧版 Gate（#2）。
- 共享层外链：`plan_migrations` 与 `sync_project_config`/`preview_project_config` 均校验共享层真实路径，越界 symlink 拒绝读取/补版本/替换（#3）。
- `integrate --check` 复用实际 gate 安装判定（`predict_channel_install`）：`enterprise.no_git` 报 skipped、损坏 JSON 报 refused，不再把跳过/拒绝误报成写入（#4）。

### 提升引擎边界 + 记录判据 + 预览补全（round12）

- 配置提升**引擎本身**（`plan_migrations`）在读源/写目标前校验项目边界：经越界 symlink 的 Host 副本是外部配置，拒绝提升成本地共享契约；覆盖 `config reconcile --apply-safe` 与 integrate 提升所有入口（#1）。
- `update --if-needed` 按各 Host **实际写出的 manifest 记录**（`pactkit_version` + `deploy_input_digest`）判断当前；OpenCode/DSH 只写 manifest（无 `.pactkit-version`）不再被反复部署（#2）。
- `integrate --check` 列出项目 gate channel（`.claude/settings.json`/`.codex/hooks.json`）与 ownership（`.pactkit/artifacts.json`）的创建/更新，首次集成写入可见（#3）。

### 契约边界 + 按 Host 跳过（round11）

- 契约准入与迁移入口加项目边界：经越界 Host 目录 symlink 找到的配置层**不是**本项目契约，判 BLOCKED，`reconcile`/`--apply-safe` 不再沿链接改写外部文件（Story C，#1）。
- `update --if-needed` 按 `global_write_roots` 的**每个**选中 Host 判断是否当前，全部当前才跳过；Classic 当前但新装 Codex 未部署不再被提前跳过（#3）。
- 预览 sync 比较 shadow 内**部署后**的源与目标（镜像实际 sync），部署已把目标改成与源相同则不再误报覆盖（#2）。

### schema 统一判定 + 预览迁移后计算（round10）

- `schema_version` 是格式级字段：准入校验**每个**适用层的声明，共享层声明不受支持版本（如 99）即使 Host 覆盖层声明 1 也 BLOCKED，跨 Host 一致；顶层文件改用 `_load_layer`（非 UTF-8 不再抛异常绕过准入）（#1）。
- 预览 sync 在 shadow **promotion+deploy 之后**用迁移后的 canonical 计算：原本相同的两份副本，canonical 被 auto-merge 删除旧 `version` 字段后仍会整份覆盖另一份，预览如实报告（#2）。
- sync 预览测试显式注册测试 Host 并断言具体路径，Core 发布环境（无 Codex/OpenCode）不再零覆盖空过（#3）。

### 准入同解析 + 清单补全（round9）

- 准入复用 `_load_layer`：`_declared_schema_version` 对每个适用层用与有效配置相同的读取/编码/**结构**校验——语法合法但结构无效（YAML 列表/标量）的共享层判 corrupt，跨 Host 一致 BLOCKED（#1）。
- Core 单测不再依赖已安装 Copilot：注册提供文件清单的测试 Adapter 验证 SPI；真实 Copilot 嵌套链接用例移到 Copilot 仓（候选 Core+Adapter 配对）（#2）。
- 通用首写前清单纳入 Core 自己的 CI 文件 `.github/workflows/pactkit.yml`（目录在内、仅文件越界也在 promotion 前拒绝）（#4）。
- 预览 sync 镜像实际语义：仅报告与 canonical 内容**不同**的副本，相同内容不再误报覆盖（#3）。

### 准入全层可读 + 实际文件清单（round8）

- 契约准入检查**全部适用配置层**：`_declared_schema_version` 不再找到首个可读版本就提前返回，而是遍历所有层收集 unreadable；任一适用层（含共享层）损坏即 `BLOCKED`，不再被合法 Host 覆盖层掩盖成 CURRENT（Story D，#1）。
- `DeployerBase.project_write_targets` SPI：Core 首写前校验消费 adapter 的**实际事务清单**（Copilot 覆写为 `_transaction_paths`），逐文件 resolve 穿透嵌套 symlink（`.github/skills`→项目内共享目录→托管 Skill→项目外），在 promotion 前拒绝（#3）。
- 预览文件对比排除为 GHE 检测建的临时 `.git`（不再误报创建 `.git/config`）；`--sync-config-copies` 的其他 Host 覆盖纳入预览清单（#2）。

### 同一份变更清单（round7）

- `validate_integration_write_boundary` 成为执行与预览共用的首写前校验：命名目标 + 集成 Host 配置目录的越界子目录 symlink 扫描（覆盖 adapter skills/prompts/agents，无需 host 字面量）+ `--sync-config-copies` 时所有其他 Host 副本（#1/#3）。在**原项目**上、promotion 前运行；预览亦先校验原项目再复制 shadow。
- 预览 git 子进程剥离 `GIT_*` 环境：继承的 `GIT_DIR` 曾使 `git init`（cwd=shadow）落到真实仓库并补写模板（#2）。
- `adopt` 改用 workspace 根解析：从新仓库子目录执行采纳 Git 根（与 preflight 指向一致），不再把 `pactkit.yaml` 写进子目录（#4）。
- legacy drift 区分「字段缺失」与「记录为空」：`commands: []` 表示曾部署零条，恢复默认属漂移需授权；缺失字段才跳过（#5）。

### 读取/写入点归属落实（round6）

- `resolve_project_root` 的 marker 发现加 Git worktree 边界：`workflow start` 等需标记命令不再从独立内层未采纳 repo 向上借用外层已采纳项目（与 preflight 同一边界）；非 Git 无显式 Workspace 仍失败（#1）。
- `load_effective_config` 支持 `bounded=True` 并穿过 `config_source_facts`；`generate-id` 用 bounded 读取，Story ID 不再带外层 `developer` 前缀（#1）。
- 写入边界覆盖适配器真实落盘：Core `backup_existing` 通用备份边界守卫（`.codex/.pactkit-backups` 等）；清单纳入宿主备份目录；Copilot 复用 `_transaction_paths` 在首写前校验 `.github/skills|prompts|agents`；Codex 项目校验补备份目录（#2）。
- 预览 GHE 保真：从**原项目**读 origin remote 并在 shadow 重建最小 git 仓库（裸 `.git/config` 拷贝被 git 判为「not a git repository」，linked worktree 的 `.git` 是文件）（#3）。
- 旧安装全局组件漂移门禁：仅**无 `deploy_input_digest` 的 legacy manifest** 的不可解释差异、且无目标全局部署（`-t` 除外）需 `--check` 预览 + `--allow-component-drift` 授权后才应用；现代可解释差异与格式排除子集仍公告但不硬拦（#4 / Story B R2）。

### 副作用入口接线（round5）

- 契约检查 `inspect_project_contract` 改用 bounded 层查找（`find_pactkit_yaml_layers(bounded=True)`）：治理资格是项目**自身**的契约，外层已 Adopt 不再让未采纳内层 Git 仓库被误判 CURRENT、通过 Act 准入（#1）。
- 写入边界覆盖**实际落盘路径**：清单纳入 `.github/workflows`/`.gitlab-ci.yml`，`_deploy_ci` 写前校验真实 CI 路径；`_run_deploy_command` 在 config promotion **之前**校验边界——越界拒绝时项目与外部目录保持原样（#2）。
- `integrate -C . --check` 不再崩溃：intent 传绝对根（`Path('.').name` 为空曾使 copytree 撞已存在临时目录）；预览 shadow 保留 `.git/config` 以保真 GitHub Enterprise 检测（#3）。
- 三适配器发行版本 bump 5.0.2；publish workflow 改为**带依赖**安装适配器，由依赖解析器强制 core 下限（`--no-deps` 曾绕过验证）（#4）。

### 根目录与配置（round4 #2/#3）

- `resolve_workspace_root` 先确定 Git worktree 边界，再在边界内选最近 PactKit marker：独立内层 Git 仓库 / submodule 不再借用外层已采纳项目的 YAML；monorepo 子目录与嵌套已采纳项目语义保留。
- `resolve_integration_config` 复用规范合并管线（`_merge_layer` 深合并 + `_compose_effective_config` 的 defaults→baseline→project 与 tighten-only），仅把查找范围限定在目标项目根；修复浅 `dict.update()` 丢失 `ci.provider` 与 baseline 的问题。Classic/Codex/OpenCode/Copilot 集成统一走此入口；Copilot 不再用单份 YAML 覆盖合并结果。

### 写入边界（round4 #1）

- 新增 Core 单一写入边界谓词（`deploy_shared.project_write_target_or_none` / `validate_project_write_boundary`），hook channel 安装与项目工件写入共用：`.codex/`、`.claude/` 等宿主目录若为越界 symlink，在第一次写入前拒绝（配置、说明、备份、归属记录全覆盖）。
- `deploy(project_only=True)` 派发前由 Core 统一校验允许写入的真实路径；`write_initial_config_layers`、classic 说明写入、Codex 项目文件生成各自前置守卫。

### 预览一致性（round4 #5）

- 集成预览保留 `.pactkit/artifacts.json` 归属库，受管说明文件的 ownership 校验与 apply 一致；预览先校验真实根的写入边界。
- 全局预览的 retire 判定镜像 `retire_disabled_skills`：按 skill 目录整体判断（恰好注册工件且全部 proven 才退役），含用户文件的目录完整保留。

### 适配器版本组合（round4 #4）

- `resolve_integration_config` 首发于 core 5.0.2；codex/opencode/copilot 依赖下限提升至 `>=5.0.2,<5.1.0`，杜绝与已发布 5.0.0/5.0.1 组合时的 `ImportError`。Codex/OpenCode 将该导入移入 `project_only` 分支，全局部署不再依赖集成 API。

## [5.0.0] - 2026-11-26

**Zero-Init：策略全局、上下文本地、状态按需、资产按需。全局 Host 部署与项目集成彻底分离，未采纳仓库可直接 Plan，治理执行确定性准入。**

### 全局部署 / 项目集成（Story B）

- `init/update/upgrade` 仅安装机器全局 Host 资产（`global_only`），不读写任何项目文件；全局输入来自 `~/.pactkit/deploy.yaml` → Baseline → 默认（tighten-only）。
- `integrate -C ROOT --format HOST` 是显式项目集成（`project_only`），只写项目工件，绝不重装全局 Host 组件；适配器兼容检查前置。
- `-t` 自定义目标路径边界校验：拒 HOME 根、拒与 Git 项目工作区重叠（含 symlink 逃逸）。
- 全局 `--check` 预览按宿主渲染，与 apply 写入集一致；`--if-needed` 须输入摘要匹配，legacy 组件选择漂移逐宿主公告。
- 四适配器（codex/opencode/dsh/copilot）支持 `global_only`/`project_only`，无支持者 fail-closed 跳过。

### Zero-Init Plan（Story A）

- 未采纳仓库显式 `/project-plan` 经共享 Workspace Preflight 直接创建合法 Spec/Story，无需 Adopt/YAML/五空目录/`.pactkit/.version`；有界 write plan 逐项授权。
- scaffold/board 共用 canonical workspace root；`create_spec --standalone`；HLD/Context 条件化。
- CodeGraph 默认 preferred：缺 binary 安装需确认，拒绝可 degraded 直接读取并记录缺口。

### 共享 Preflight / CodeGraph（Story C）

- 单一共享只读 `project-preflight --workflow <name> --json`：canonical Root、Contract、Admission、Capability、write plan 四事实分离。
- CodeGraph 状态机（binary_missing/index_missing/index_stale/index_corrupt/ready），显式 `sync --init/--rebuild`，`DO_NOT_TRACK`/`CODEGRAPH_NO_DAEMON`。
- 按需目录：CURRENT 与目录完整解耦，资产懒创建。

### 确定性契约准入（Story D）

- 治理执行（Act/Check/Done、Story 转移、受控 Board mutator、Workflow/WorkUnit、Evidence、Done）须 CURRENT 契约；拒绝先于副作用（无锁/`.version`/状态写入）。
- continuation.start/checkpoint/resume 契约复检；伪造 run/跨 root/跨 host 旁路拒绝；未准入工作不得事后洗白为治理完成。
- 普通独立文件编辑不被新增全局拦截（诚实边界：PactKit 非文件系统 Sandbox）。

### 评审返工

- 外部评审指出验收须走用户真实路径：integrate 真实全局不变、Plan 模板真实入口、preview/apply 一致、canonical root 共享均已修复并以真实 CLI/部署路径测试验证。

## [4.4.2] - 2026-11-24

**评审驱动加固：写入可信边界、契约回执证据链、统一规则装配、可执行 Spec 与证据化完成判定。**

### 写入与宿主保护

- Codex `apply_patch` 接入保护检查；core 写入意图行为守卫（READ/preview 零写入快照泛化）。
- 排他锁统一到 `exclusive_file_lock`；Story/验证记录/索引读改写加锁。
- 全局 `AGENTS.md` 受管区块合并保留用户内容；旧版升级迁移消除双份规则（byte-exact 确认，用户改动保留）。
- OpenCode 命令转换仅限 PactKit 管理文件，不改用户自建命令。
- `_rules/README.md` 纳入部署声明面，关闭跨 adapter 部署面⊄声明面类。

### 查询与契约证据

- 默认查询真正只读：移除 stale→auto-sync 写锁，过期诚实报告（人读面 stderr 提示 + `pactkit sync` 引导）。
- 契约回执可信：`observe` 按完整 nodeid 核对 junit testcase（marker 筛掉/未收集拒签），进程 exit0 才签 passed。
- `contract-resign` 变更收集：显式第一父 diff / root 空树 / NUL+quotepath（合并/首次/中文路径正确）。
- Done/Release 共用重签路径；候选 Core wheel 跨仓安装/升级验收 + 真实升级场景（零凭据）。

### 统一规则装配与可执行 Spec

- Core 统一命令规则选择（`_get_command_rules`），Codex honor `command_rules` 覆盖；条件正文按 enabled 过滤消悬空引用。
- Plan 交付可执行方案：风险深度引导、关键步骤四字段（入口/对应AC/验证/预期）、`## Key Acceptance Evidence` 声明段。
- spec-lint W015 与 done-verify 共享 KA 解析，区分无声明（历史延续）与格式无效（FAIL）。

### 证据化完成判定

- 关键 AC 完成结论追溯实际运行证据：`measure_test_run` 实跑绑定 nodeid/结果/工作树指纹/运行环境。
- `done_verify.check_key_acceptance_evidence`：跳过/筛掉/失败/运行中改动/环境或 pytest 选项变化/证据损坏（含根结构）→ FAIL 留 Verifying；无声明历史 Spec 延续既有判定。
- 多 AC 按 nodeid 深合并保留各自版本；`done-verify --check-only` 只读入口（Check 复用判定，不写 Story/文件）。

### 自动化与验收

- DSH Node 测试入 CI + `index.js` 宿主注册/拦截见证（本地 stub 绕过未发布 peer dep）。
- Adapter Conformance Suite 增 C016–C019（只读 review/覆盖禁用/新风险/假绿+升级）。
- 核心 CI 迁 GitHub 托管 runner。

### Migration

行为变化，无需修改调用方：

- 默认 `pactkit query` 索引过期时不再自动刷新，改为 stderr 提示 + 退出 0；需刷新跑 `pactkit sync`。
- 声明关键验收的 Spec（`## Key Acceptance Evidence`）须由实际运行证据完成；跳过/过期/损坏证据留 Verifying。无声明的历史 Spec 不受影响。
- `done-verify --check-only` 为只读 Check 入口，不推进 Story 状态。

## [4.4.1] - 2026-11-13

**写入可信边界补丁：配置同步不再静默、文件权限保留、查询截断可机器识别、`-C` 上下文统一、死代码索引状态显式。**

### Migration

行为变化，无需修改调用方：

- `atomic_write` 覆盖既有文件时保留原 mode；新建文件仍遵循 umask。依赖固定 `0644` 重建的脚本需显式 `chmod`。
- `sync_project_config` 新增 `source-tree`、`locked` 状态；命令前的配置自动同步失败现在会向 stderr 告警。
- `garden --dead-code --write` 在 CodeGraph 索引非 `ok` 时拒绝写入并以非零退出。
- `query --explore/--context/--node` 文本结果新增 `text_length` / `text_truncated`；超过预算时 `ProviderDecision.truncated` 为 true。
- `-C` 下的 `generate-id` / `marker` / `query` 统一读取目标项目根与配置。

### Fixed

- 配置自动同步不再把 `0600` 的 `pactkit.yaml` 改成 `0644`：`atomic_write` 在覆盖既有文件时保留原 mode，并在替换前 `fsync`。
- 源码树即使已带落后版本戳也不会被自动同步写入；`stamp_config()` 显式路径行为不变。
- quoted `pactkit_version` 原位替换，不再追加第二个 YAML key；重复键与 flow mapping 返回 `refused` 且文件逐字节不变。
- 配置同步的读-改-写过程加排他锁，超时返回 `locked`，并发更新不再被旧快照覆盖。
- `query` 的文本结果超过 4000 字符时标记 `truncated`，人类输出报告字符数而非包装行数。
- `-C` 指定项目时 `generate-id` / `marker` / `query` 使用目标项目根与配置，不再读取当前目录。
- `garden --dead-code` 区分索引 `ok` / `unavailable` / `invalid` / `stale` / `unknown`；非 `ok` 不写 triage，未完成外部验证的 internal candidate 显式标注。

## [4.4.0] - 2026-11-06

**项目内默认工作流、配置随版本自动同步、CLI 分发表重构与死代码 triage。**

### Added

- **配置随版本自动同步**（`STORY-slim-202611063f2bf6369619`）：任意项目命令前，
  若共享 `pactkit.yaml` 的 `pactkit_version` 落后于安装版本，只增不改地补齐
  缺失的非 optional 键并更新版本戳；legacy 配置仅补版本戳；不碰 `enforcement`、
  宿主层与 PactKit 自身源码树；`PACTKIT_NO_CONFIG_SYNC=1` 可关闭。
- **`pactkit garden --dead-code`**：零入边候选按 public-surface / external-used /
  tests-only / dynamic-dispatch / internal-candidate 分类，报告显式禁止批量删除。
- **codegraph 查询增强**：`--explore/--context/--node/--search/--files` 与
  `--depth 1..6`（默认 5）、`status --json`、结果预算与截断提示。
- **Clarify 策略单一来源**与 greenfield 强制触发（`--explore` 三分法指引）。

### Changed

- **项目内默认走工作流**（`STORY-slim-202611069febef29475a`）：有共享
  `pactkit.yaml` 时，code/specs/board/config 变更默认走
  clarify → plan → act → check → done；普通问答与 review 不进入 PDCA，
  非 PactKit 项目仍为 opt-in。
- **CLI 分发表重构**：`_main` 从 3,480 行降为 137 行 bootstrap；argparse 拆为
  67 个按命令 builder，处理器集中在 `commands/handlers.py`；help 金标字节不变。
- 适配器工作流：adapter 版本窗口对齐 core 4.4.0（`>=4.4.0,<4.5.0`）。

### Fixed

- `pactkit query` 纯文本结果的截断提示；`--node` 帮助缺失。
- 门禁工具名拼写与未知名工具不再绕过（`#22`）；skill 形命令 frontmatter name（`#23`）。
- 重构后 host-dispatch 分类、canonical IR 采样、C006 与 inventory 跟随新位置。
- 架构图 HLD 节点与 13 条 missing spec / 8 条 orphaned spec 的历史账。

## [4.3.0] - 2026-10-20

**漂移 run 的审计终态；义务判定与门禁降级修复；CI cwd 引用安全。**

### Added

- **`pactkit workflow supersede <run-id>`（ADR-0013）**：在审计、权限与证据约束下，
  把发生 `artifact_drift` 的非健康 run 标记为 `superseded` 终态并释放 Story 绑定，
  使新的完整验证可以启动。新旧两个 run store（`.pactkit/workflow-runs/` 与
  `.pactkit/continuations/runs/`）共用一个终态写入器 + 两个 schema 适配器。
  - 新增最小权限授权 scope `work-unit`；无有效窗口拒绝且零写入。
  - 执行前重算 drift 与证据覆盖率；不完整覆盖需显式 `--accept-incomplete`，
    空指纹清单 fail closed；generic 可 revalidate 的漂移会被拒绝并指回
    `revalidate-artifacts`。
  - append-only：保留 run 文件与历史，写入 `status=superseded`、`superseded_by`、
    原因、前后指纹、覆盖率、actor 与 authorization，并追加 `run_superseded` 事件。
  - 可选 `--successor` 建立双向链接；幂等，不同 payload 冲突失败。
  - 消费方把 `superseded` 当作终态：`finish_guard` 返回 `superseded`（exit 2），
    `bind_story` / `_find` / `_generic_act_resolution` 不再视为活跃或 ambiguous；
    两个引擎都拒绝再次修改已 superseded 的 run。

### Fixed

- **done-verify 义务判定**：表格行不再把 Action 列的动词绑到 File 列路径；示例语境
  优先于整行回退；否定式删除映射为 `keep` 而非 `delete`；路径 token 不再自供动词；
  `Batch` 只匹配延后形态；`『』` 与多引号按外层片段逐个绑定；无 heading-MUST 时
  仍执行义务检查；git 不可观测与空基线改为披露而非 PASS。
- **commit gate**：无 plan 时先读声明问题（`ci.test_cmd` 空值不再被泛化消息掩盖）；
  resolved cwd 与未 resolve root 不再因 `relative_to` 抛错而静默放行。
- **deployer**：GitLab test job 遵守 `ci.cwd`；部分 `custom` 声明不再以 traceback
  逃出部署。
- **coverage gate**：pytest stderr 末行在持久化前经 `secrets_gate.redact_command`
  脱敏。
- **CI 渲染器**：`ci.cwd` 在 GitLab 中以 shell 参数引用、在 GitHub 中以 YAML 安全
  标量输出；简单值保持原有渲染。

## [4.2.0] - 2026-10-19

**判定与交付解耦；任务定义单一源；Done 的证据跨语言且说得出自己的边界；测试套件本地 −121s。**

- **判定分级（ADR-0011）**：`done-verify` 的判定只治理**完成声明**——`FAIL`（必要证据缺失）
  保持 `verifying`；`WARN`（启发式/降级检查）不阻断完成但 MUST 逐条披露；两者都不阻断
  commit（commit 由自身门禁治理）。三入口（Done 提示词 / `done-verify` / commit gate）
  此前对 WARN 给出三个不同答案，现按同一条规则回答。
- **任务定义单一源（ADR-0012）**：`ci.install_cmd` / `lint_command` / `test_cmd` / `cwd`
  成为唯一事实源；声明接管（shell 语义、根内限定），未声明走语言预设，**未识别栈
  fail-closed**（不再回落 Python）；CI 生成物按栈渲染（非 Python 不再披 setup-python/venv
  外壳）；Node 预设 `npx jest` → `npm test`（与本地同源）。
- **Done 证据跨语言**：声明路径的见证语义分档——`.py` 保持「声明即必须存在」，非 `.py`
  采用 witness-if-exists（存在即见证，缺席只披露）；非 Python 变更产出 `R4 coverage`
  WARN，不再被静默读成「no source changes to verify」。4.1.3 的 JS/ESM `test-map`
  能力由此到达 Done 层。
- **声明 vs 提及**：路径的义务被识别为四类——必须创建（存在）/ 必须删除（不存在）/
  不得创建（**本轮是否新增**）/ 不得修改（相对基线），各有各的验收含义；示例、假设、
  反例不作声明；无法可靠区分的转**显式未决项**。语料复算：`.py` 误报 3 → 0，
  候选集合无新增。
- **coverage-gate 修复**：探针失败不再被渲染成 `coverage: 0`——无可解析报告 ⇒ 测量失败
  （`files: []`、`overall` 仍 `block`、原因指向仪器）；未测量文件 `coverage: null`；
  有效零与两个阈值两侧照常判定。
- **测试耗时**：`--collect-only` 由每文件一进程改为分批（75.75s → 13.35s）；关联测试在
  方法作用域内复用一次解析（~55s → 23.21s）。本地全套 427.93s → 306.84s；CI Test 步骤
  单次对照 −30.4%。**未减少任何验证覆盖**。
- **Copilot 恢复发版**：`pactkit-copilot` 自本版起**与 core 同步发版**，并补上
  release-acceptance workflow——此前它是唯一「tag 一推、test 一绿就发」的 adapter，
  现在与 core/codex/opencode 一样，必须等同一 commit 的验收通过才发。**宿主类别没变**
  ——仍不在默认安装里（`pactkit[all]` 不拉它、无 `pactkit[copilot]` extra）、批量部署
  仍跳过它；`pactkit init --format copilot` 照常部署。发版恢复改变的是「发出去什么」
  与「发之前验过什么」，不是「承诺什么」。

### 升级（MUST 读）

**装了 adapter 的必须与 core 同一条命令升级。** adapter 的 pin 由
`pactkit>=4.1.0,<4.2.0` 移到 `>=4.2.0,<4.3.0`，`doctor.check_adapter_compat` 另要求
major.minor 相等——单跑 `pip install -U pactkit` 会把 adapter 留在 4.1.x，随后的部署
被 skew guard 拒绝（报的是环境缺陷，不是能力缺失）：

```bash
pip install -U "pactkit[codex,opencode]"     # 按你实际装的 extra 写
```

**未识别栈现在 fail-closed（ADR-0012）。** 此前 `ci` 遇到不认识的栈会回落 Python
预设并照常生成，现在**拒绝并指出栈名**。声明过非 Python 栈、又依赖旧回落行为的项目，
升级后第一次 `pactkit ci` 会从"生成成功"变成"明确拒绝"——这是有意的：生成一份
用错工具链的 CI 比拒绝生成更贵。


## [4.1.3] - 2026-10-14

**`pactkit test-map` 认识 JS/ESM；merge-semantics 文档有了通用写入器；验证输入指纹不再被工具缓存误判。**

- **test-map（#21）**：node profile 此前只认 `.ts` + `__tests__/{module}.test.ts`，`.js` 源与
  `tests/*.test.js` 全部落空，CLI 还把空映射报成 exit 0。现在接受 `.js/.mjs/.cjs/.jsx/.ts/.tsx`，
  候选有界（源目录、其 `__tests__/`、根 `tests/`、`__tests__/` 下的 `<module>.test|spec.<ext>`），
  显式给出的测试文件映射自身，`tests/` 下的 helper 不因位置被当成测试目标；结果三态
  `mapped / no-match / unavailable`（不可读 ≠ 不匹配），空映射的理由显式声明它不是「没有测试」
  的证明；CLI 新增 `--json`，退出码 0/1/2。新增 `docs/guides/test-mapping.md`。
- **`upsert_managed_block`（`pactkit.managed_docs`）**：merge-semantics 文档（`CLAUDE.md` 与项目级
  `AGENTS.md`）的通用写入器——只更新 `<!-- pactkit:start/end -->` 区块；无标记的旧文件按**字节**
  保留并追加；标记重复/残缺或区块被手改则保留并报诊断（ownership 门禁 + `pactkit ownership
  adopt` 出口）；内容未变不重写；写前备份。首次追加即建立 ownership，模板升级不再要求手工
  adopt。classic 与 codex 共用同一实现。
- **`AGENTS.md` 声明为 `managed_block` 工件**（`PROJECT_DEPLOY_ARTIFACTS`），ownership 记录落
  `.pactkit/artifacts.json`。
- **commit-gate**：`.codegraph/`（机器本地工具缓存）移出验证输入指纹——doctor 的 codegraph 探针
  会碰其 ctime 而内容不变，此前使含该测试的验证运行恒判漂移。
- **context 交接**：checkpoint 三态（已验证 / 不可读 / 不存在）不再把读取失败折叠成「没有」；
  无 checkpoint 时只保留 caller handover；新格式 Story ID 不再被正则截断（此前所有新格式 Story
  的 checkpoint 都读不到）。
- **canonical IR**：EXECUTE 探针补上新词汇（`run <checks>` 的直接宾语）；一条已静默失效的负对照
  恢复见证力。
- **提示词刷新（PROMPT-01..06）**：角色与命令统一按 scoped evidence 报告（PASS/PARTIAL/FAIL/
  UNAVAILABLE + 未验证项），Act 按结论所需事实决定读取深度，Debug 去掉固定假设与概率的伪精确，
  架构决策去掉重复率硬门槛，委派与交接自包含且不继承授权。

验证：CI `tests/unit` 7727 passed / 114 skipped；`pactkit test-map` 的 JS/ESM 验收与变异证据见
issue #21；`verification inputs` 的四形态实现与证据见 issue #17。

## [4.1.2] - 2026-10-10

**验证必须「完整」，不只是「没有失败」；验证回执必须绑定执行它的那个环境。**

这一版把两件此前同形的事分开：**没跑**，与**跑了但没验证到**。Story 做完最后一个
task 此前直接进 `Done`，`done-verify` 的 WARN 只是「打印后继续」——两者都让「没有
失败」冒充了「验证过」。现在 In Progress 与 Done 之间多一个 `Verifying`：做完最后
一个 task 只进入 `Verifying`，`done-verify` 全项 PASS 是唯一的常规出口，WARN 一律
算 **INCOMPLETE**（非零退出），空结果集不算通过，手动搬 board 绕不过去。

另一半在 commit-gate 的回执上。此前它记的是一个绿/红标签；现在它记**这次执行**：
运行前后的项目输入指纹、Git 身份（HEAD / symbolic-ref / index / dirty）、单调时钟
与墙钟的差值（>1s 标记 untrusted，暂停或时钟调整可见）、结构化的通过/失败/跳过计数
与跳过位置、与上一次**可比**运行的跳过数变化、以及声明式环境变量的存在性。验证记录
同时带上**产出它的环境**（已安装发行版、运行时路径变量、测试工具链身份），复用只在
环境相同时成立。

第三条是 CI：新增 **opt-in** 的 `ci.push_paths_ignore`，让生成的工作流在 push 时忽略
指定路径；`pull_request` 不过滤——doc-only PR 的必需检查不能因此消失。

### 行为变更范围

- **变（生命周期）**：Story 完成最后一个 task 后进入 `Verifying` 而非 `Done`；
  `done-verify` 的 WARN 从「打印后继续」改为 **INCOMPLETE 且非零退出**；空检查集不算
  通过；手动移动 board 不能绕过验证。
- **变（commit-gate 新增两条阻断）**：运行期间 Git 身份（HEAD / ref / index / dirty）
  变化或不可读；声明式环境变量存在性变化或不可读。运行期间**目录内容**变化照旧阻断。
- **变（复用更严）**：项目一旦在 `.env.example` / `.env.sample` / `.env.template`
  里声明了变量名，缺少该字段的旧记录**不可复用**；验证记录与运行时环境绑定，环境变了
  同样不复用。两条都让升级后的第一次提交重跑一次测试。
- **新增（opt-in）**：`ci.push_paths_ignore`。不配置时生成的工作流逐字节不变。
- **变（部署产物）**：`prompts/` 的改动**进入三个宿主的部署产物**——Done 流程重排与
  board 段头在 classic / codex / opencode 各自落地。实测（同一 adapter 分别对着 PyPI
  4.1.1 与本版部署）：classic 与 codex 各 6 个产物变化、opencode 5 个，其中各有 2 个是
  版本内嵌（`.pactkit-deployed.json` 与宿主顶层 prompt），其余为 prompt 内容——分别是
  `skills/.pactkit-command-manifest.json`、`skills/pactkit-scaffold/SKILL.md`、
  `skills/project-done/SKILL.md`、`skills/project-init/SKILL.md`（opencode 为
  `commands/project-done.md`、`commands/project-init.md`、`skills/pactkit-scaffold/SKILL.md`）。
  其余产物逐字节不变。
- **不变**：`--format copilot` 的部署路径不变。
- **兼容**：adapter pin 是 `pactkit>=4.1.0,<4.2.0`，`doctor.check_adapter_compat` 比对
  major.minor——**adapter 无需跟发**。但两个 adapter 仓库的
  `tests/fixtures/host_body_golden.json` 钉的是**精确 core 版本字符串**，必须在 core
  发布**之后**用 `tests/scripts/refresh_host_body_golden.py` 重生成；顺序反过来
  （golden 先写 4.1.2 而 PyPI 最新仍是 4.1.1）会照样红。**这次的重生成不是只改版本
  字段**——codex 4 个、opencode 3 个产物有真实内容变化，按脚本的要求把原因记进提交信息。

### 迁移（MUST 读）

- **升级后第一次提交会重跑测试**：复用判定要求环境一致，旧记录没有该字段。
- **若你的测试会改动 Git 状态**（`git add` / `git commit` / 切换 HEAD），commit-gate
  现在会阻断并打印 `[FAIL] Git HEAD, index or dirty state changed …`。这是有意的：
  那种情况下测试结果不对应当前文件。把这类操作移出被测进程即可。
- **跳过数变化现在会 WARN**：与上一次可比的运行相比跳过数变化时提示，不阻断。
- 声明了环境变量却未设置时，gate 打印 `[WARN] declared environment variables missing
  or empty: …`——模板常含可选项，所以是 WARN 不是 FAIL。

### 修正

- `done-verify` 此前在**空结果集**下返回 0（「没有任何检查失败」被读成通过），
  WARN 也不影响退出码。两者都改为非零。
- commit-gate 的「无机器可读计数」文案此前写成「non-Python runners report exit status
  only」——Python runner 同样可能没有计数通道，现改为指向 per-runner 结果，并在回执里
  用 `null` 表示未知计数，而不是编造 0。
- 新增 [验证执行完整性指南](docs/guides/verification-execution-integrity.md)：管道会吞
  退出码（`pytest … | tail`、`gh run watch --exit-status`），指南给出 bash/zsh 两种
  保留原状态的写法。

## [4.1.1] - 2026-10-04

**`--format all` 不再部署已退役的宿主；显式指名不受影响。**

Copilot 退出支持范围是 4.1.0 定下的裁定，这一版把它落到**批量部署路径**上：
默认批量部署跳过 `compatibility_hosts` 里的宿主，并在输出里明说跳过了谁——
**静默跳过与「本来就没有」同形**，所以这一条是可见性要求，不是措辞偏好。

判据切在批量路径，是因为两条通道的语义不同：`all` 的承诺是「部署本安装能部署的
一切」，退役宿主不再属于这个承诺；`--format copilot` 是用户的直接请求，**照常部署**。
`pactkit-copilot` 4.1.0 仍可安装可用，只是不再更新。

宿主名单此前**内联**写在 manifest 构建器里，现抽为
`deploy_manifest.PRIMARY_HOSTS` / `COMPATIBILITY_HOSTS`——裁定只有一处落笔，
manifest 记录它、部署路径读它，而不是各自复述名字。

### 行为变更范围

- **变**：`pactkit init` / `pactkit update` 不带 `--format`（即 `all`）时不再部署
  Copilot。已部署的 Copilot 产物**不会被删除**，只是不再被批量路径更新。
- **不变**：`--format copilot` 的部署路径逐字节不变；`prompts/` 未改动，各宿主
  部署产物内容不变（两个 golden 的重生成仅因版本号内嵌在 `.pactkit-deployed.json`
  与各宿主 prompt 里）。
- **兼容**：adapter 的 pin 是 `pactkit>=4.1.0,<4.2.0`，且 `doctor.check_adapter_compat`
  比对 major.minor——4.1.1 与 4.1.0 的 adapter 是允许的组合，**adapter 无需跟发**。

### 修正

- CHANGELOG 的 4.1.0 段此前标为 `未发布`，而 4.1.0 已于 2026-10-02 发布。一个已
  发布的版本在 CHANGELOG 里自称未发布，属于「过期工件冒充当前事实」的同族缺陷，
  随本版一并修正。
- 退役声明在代码注释与文档里三处写「Copilot still deploys」——批量路径变更后只对
  显式路径成立，已改正。

## [4.1.0] - 2026-10-02

> 本节内容与
> `docs/architecture/governance/migration-support-scope-4.1.md` 同源，那份更详细。
>
> 日期取自 PyPI 上传时间（2026-10-02T15:30Z）。此前的 `未发布` 是发布时漏填，
> 于 4.1.1 一并修正——一个已发布的版本在 CHANGELOG 里自称未发布，属于
> 「过期工件冒充当前事实」的同族缺陷。

**增强旧项目兼容诊断与安全迁移能力；有歧义的项目策略需要明确裁定。**

这一版**不承诺**两件事，且是刻意的：不承诺所有老项目自动迁移（有多份副本而无法
裁决的项目，PactKit 不会替你选一份）；不承诺行为完全不变（见下）。判据是
**支持范围内有证据，范围外有明确提示，任何情况下不静默改变项目策略**。

### 升级编排（MUST 读）

**四包共享 major.minor，lockstep 发布。** 两条独立的锁表达同一件事：adapter 钉
`pactkit>=4.1.0,<4.2.0`，且 `doctor.check_adapter_compat` 要求
`_major_minor(adapter) == _major_minor(core)`。core 4.1.0 与 4.0.0 的 adapter 是
明确不允许的组合，部署会被 skew guard 拒绝。

**升级 CLI 会立即影响旧 hook，但不会自动完成项目迁移。** 旧项目的 Git wrapper
执行的是 `PATH` 上的 `pactkit`，所以升级 pip/pipx 后下一次 `git push` 就跑新版本；
但配置形态、hook 链、`.gitignore` 都不会被自动改写——项目侧要跑
`pactkit commit-gate --install --migrate` 才换链。

**升级前核对三样，不能只看版本号**：版本（`pactkit version`）、安装来源
（`pip show` / `direct_url.json`）、产物完整 sha256。本机历史上存在多个不同构建
都报同一个版本号的情况。

**⚠️ 反向风险**：本机 CLI 落后于项目要求时，`pactkit update` 会用**旧模板**重写
受管文件（实测 2026-09-28：core 3.0.4 的 CLI 对 4.0.0 的项目跑 update，静默改回
tracked 的 `.github/workflows/pactkit.yml`）。

### Fixed

- **Copilot 适配器的 `-C` 目标失效**：`pactkit -C <别的项目> update --format
  copilot` 会把 44 个生成物写进**调用方 cwd**。根因是分派器对「签名里没有
  `project_root`」的 deployer 静默丢弃该参数，而 copilot 的部署根是项目相对的
  `.github/`，于是退回 `Path.cwd()`。现在**明确拒绝**而不是丢弃；三个 adapter 都
  接收 `project_root`/`no_redetect`，并用项目根做每一次项目相对读写。
- **`doctor` 的逐键分歧重复输出**：同一批键在文本里出现两次（加载期警告 + 逐条
  列表），真实老结构项目上 17 行。文本收敛为一次摘要，**详情移入
  `doctor --json` 的 `config_source.divergence`**（此前 JSON 里根本没有这些，
  所以只删文本就是丢证据）。

### Added

- **项目形态盘点**：`init`/`update`/`upgrade` 与 `commit-gate --install` 会先打印
  一张逐入口表——同一形态在不同宿主信号下读到什么——并明确"本次不会替你改配置"。
  只读、只报、不阻断。
- **配置三层事实**（发现 / 选择 / 解析）：`doctor --json` 的 `config_source` 给出
  候选、选定层、解析状态与比较完整性；`multiple`（多份副本无共享层）与
  "没有配置"是**两个不同的状态**。

### 迁移支持范围

可兼容读取的范围、多份副本时的选择规则、`update` 的保护范围、以及**未覆盖项**，
见 `docs/architecture/governance/migration-support-scope-4.1.md`。要点：

- 无共享层 + **恰好一份**宿主副本 ⇒ 兼容读（身份
  `legacy-single-host-no-shared-v1`，**5.0.0 到期**）；**两份以上 ⇒ 一份都不选**，
  有效值全部来自默认；
- 宿主信号来自**环境变量**，CI 与 git hook **会继承启动者的环境**——从 AI 终端里
  起的 `git commit` 带着 `CLAUDECODE=1`，读的是 `.claude/` 那份；
- `update` 只在三种情况覆盖已存在文件（不存在 / 逐字节相同 / 清单证明未改动），
  其余一律视为用户所有。

### 未验证

Python 3.10 已在 3.10.16 上实测（7721 passed / 0 failed），但**多版本矩阵只覆盖
3.10 与 3.14**；PyPI 索引安装路径与 extras 留作发布后验收。

## [4.0.0] - 2026-09-26

**Kernelization + Repository Coherence。** 自 3.1.0 起的契约边界变更，全部由
**行为变更**驱动——v4 的裁定是 major 由行为变更决定，不由包拓扑决定。即使不拆包，
4.0 仍改变 spec lifecycle / story 状态机 / evidence contract / prompt 生成模型 /
truth hierarchy / 迁移行为 / artifact 元数据 / garden 语义。

### 升级编排（MUST 读）

**四包共享 major.minor，lockstep 发布。** 两条独立的锁表达同一件事：adapter 钉
`pactkit>=4.0.0,<4.1.0`，且 `doctor.check_adapter_compat` 要求
`_major_minor(adapter) == _major_minor(core)`。

**core 4.0.0 与 3.x 的 adapter 是明确不允许的组合**——部署会被 skew guard 拒绝：

    ✗ Adapter pactkit-codex 3.1.0 incompatible with core 4.0.0 (major/minor mismatch)

这是刻意选择的更轻失败模式：import 正常、注册正常，只有**部署**被明确拦下，可用
`--allow-adapter-skew` 显式放行。**请把四包一起升到 4.0.0**：

    pip install -U "pactkit==4.0.0" "pactkit-opencode==4.0.0" \
                  "pactkit-codex==4.0.0" "pactkit-copilot==4.0.0"

### Removed

- **core 不再为任何外部宿主声明任何东西**（SPEC-4.0-22 Step 7）。profile、能力、
  pre-tool 面、部署声明、安全事实、线格式，全部由各自 adapter 自带并经
  entry-point discovery 注册。core 只保留它随包发布的 `classic`。
- **`resolve_pactkit_yaml_dir` 的目录存在性回退**（Step 8）。写入路径不再由
  「哪个目录碰巧存在」决定——实测 `mkdir .opencode && pactkit init --format classic`
  会把 **classic 的**配置写进 `.opencode/pactkit.yaml`。规则改为：**读取可以发现
  已有层；写入必须知道自己正在为哪个 format 写。**
- adapter 的**内联 `pactkit.yaml` 模板**（Step 8 R-②-1）。它们写出的
  `stack: unknown` 不在 core 的 `VALID_STACKS` 里，且没有 `schema_version`——
  adapter 在写 core 校验器会拒绝的值，而没有人读回来看。

### Changed

- **所有宿主的 `pactkit.yaml` 由同一个 canonical format-aware generator 产生。**
  adapter 只声明**位置**（`profile.pactkit_yaml_path`）与**是否需要**，不再发明格式。
- **opencode 现在真的生成 `.opencode/pactkit.yaml`。** 此前它被声明、被搜索、
  从不被生产者创建，却能被别的宿主创建——「声明 + 搜索 + 不生产」会让后续判断把
  一个不存在的状态当成正常候选。
- `register_adapter` 的重注册保留 `input_translation`。它是第五个声明成员，此前
  漏了 carry-forward：重注册会**静默撤回**线格式声明，`translate_host_payload`
  随即认不出该宿主，整条通道 fail-open。

### Notes

- 四宿主在 **fresh init** 下生成的配置逐字节相同。**已存在任意 `pactkit.yaml` 的
  项目不自动增殖宿主副本**——它继续复用现有层（已知行为，非缺陷）。
- 本段 CHANGELOG 在 `v4.0.0` tag 之后补写，因此**不包含在 tag 指向的那棵树里**。

## [3.1.0] - 2026-09-25

**外部宿主的归属从 core 移到 adapter。** SPEC-4.0-22 Step 7：core 不再为
opencode / codex / copilot 声明任何东西——profile、能力、pre-tool 面、部署
声明、安全事实、线格式，全部由各自 adapter 自带并经 entry-point discovery
注册。core 只保留它自己随包发布的 `classic`。

**这是契约边界变更，不是内部重构**，所以是 minor 而不是 patch：宿主从
「core 预置」变成「adapter 装上才出现」，过渡期的 API 与状态整体删除。

**这不是 PactKit 4.0 的最终发布**——4.0 的 lifecycle closure 还在后面。

### 升级编排（MUST 读）

**adapter 与 core 必须共享 major.minor，四包在稳定态 lockstep 发布。**

两条独立的锁表达同一件事：

- 每个 adapter 钉 `pactkit>=X,<Y`；
- `doctor.check_adapter_compat` 要求
  `_major_minor(adapter) == _major_minor(core)`。

所以**必须先升 adapter 到 3.1.0，再升 core 到 3.1.0**。反过来（core 先升）
的实测后果是 pip 把 core **静默降级**回 3.0.4：

    Attempting uninstall: pactkit
      Uninstalling pactkit-3.1.0
    Successfully installed pactkit-3.0.4

而旧的 adapter 3.0.x 装到 core 3.1.0 上会在 import 期就失败——它们仍在类体里
读 core 的 profile 表，而那张表已经不存在了。

**兼容前提：adapter >= 3.1.0。** 过渡窗口里（adapter 3.1.0 + core 3.0.4）
import 正常、注册正常，部署由 skew guard 明确拒绝，可用
`--allow-adapter-skew` 显式放行——这是刻意选择的更轻的失败模式。

### Removed

- **core 侧的外部宿主声明** —— `FORMAT_PROFILES` 的三条外部宿主条目，
  以及 `_CORE_CAPABILITIES` / `_CORE_PRETOOL_SURFACES` /
  `_CORE_DEPLOYMENT_CLAIMS` / `_CORE_SECURITY` 的外部宿主行。四张表收窄为
  `_BUILTIN_*`，只承载 core 自带宿主。
- **`SOURCE_CORE_TRANSITIONAL`** 与 **`transitional_hosts()`** —— 过渡集合
  已空，读数与来源标签一并删除。宿主现在只有一条到达路径：adapter 注册。
- **`host_payloads.OPENCODE_INPUT`** 及其 import 时注册。它让 core 持有宿主
  专属线格式；删除 seed 后，这一行在**没跑过 discovery 的进程里**抛
  `UnknownAdapterError`，而门禁按 R3 自锁保护**放行**——即静默 fail-open。
  线格式现在属于 `pactkit_opencode.declarations.INPUT_TRANSLATION`。

### Changed

- **`_seed_from_core` → `_seed_builtin`，且拒绝非 `core_bundled` 行。**
  `FORMAT_PROFILES` 里出现一个没有 `core_bundled` 标记的宿主会在 import 期
  报错，而不是悄悄成为第二处宿主声明。
- **CLI 在构建 `argparse` 的 `choices` 之前先触发 discovery。**
  `VALID_FORMATS` 是活视图，但 `choices` 只快照一次；没有这一步，
  `pactkit init --format codex` 会被拒（实测）。
- **配置发现顺序改为显式策略。** `_LiveYamlCandidates._CORE_ORDER` →
  `_PREFERRED_ORDER`，并写明它是 core 对「宿主无法被识别时读哪份配置」的
  优先级策略，不是对宿主的声明——所以它随 Step 7 保留，而宿主数据全部离开。
- **`host_dispatch_ratchet` 改为 site-driven。** 旧判据问「这个字符串是不是
  宿主名」，宿主名集来自 `FORMAT_PROFILES`；Step 7 把那张表收窄后，集合悄悄
  塌成 `{classic}`，计数从 5 假降到 2——**代码一行没改**。新判据问「这个比较
  的主语是不是 host identity」，不需要任何宿主名单。detector 只发现，
  classification 层负责裁定；未裁定的点 fail-closed 计入主指标。
  分类由两档增至三档：`host-dispatch` / `domain-value` /
  `not-host-knowledge`。**主指标仍为 5，domain-value 仍为 2**——Step 7 没有
  减少任何真实分派点。

## [3.0.4] - 2026-09-24

**为 adapter 解锁的 core 依赖发布。** 本版把宿主描述数据从 core 的硬编码表
迁进可注册的 `AdapterRegistration`，并落地三个 adapter 自带声明所需的
类型与 API。

**这不是 PactKit 4.0 的最终发布**——4.0 的 lifecycle closure 还在后面。
本版的定位是让 adapter 能站起来，不是宣布内核化完成。

### 升级编排（MUST 读）

**新 adapter + 旧 core 是不兼容组合，不是运行时回归。**

三个 adapter 钉 `pactkit>=3.0.1,<3.1.0`，所以升级到新 adapter 时 pip 会
同时把 core 升到本版；**只升 core 不升 adapter 是安全的**。反过来，手工把
新 adapter 装到 core 3.0.3 上会得到
`ModuleNotFoundError: No module named 'pactkit.capability'`，注册表退化成
只剩 classic——这是安装组合的问题，不是缺陷，重装 core 即可恢复。

### Added

- **`pactkit.capability`** —— 四级能力解析与多维保证模型（SPEC-4.0-04）。
- **`AdapterRegistration` 与声明类型** —— `InputTranslation`、`DeploymentClaim`、
  `SecurityDeclaration`、`SecurityFacts`。宿主描述（能力、pre-tool 面、部署
  声明、安全事实）现在由 adapter 自带，`complete_registration` 负责采集
  （SPEC-4.0-22 Phase B / Step 6）。
- **Adapter SPI 公开面冻结** + 宿主分派棘轮（SPEC-4.0-03）。

### Changed

- **未登记的宿主不再伪造一整套 Degraded 能力。** unknown host 如实报
  `unknown_host`，而不是给出一张看起来像测量结果的能力表。
- **需要 tamper_guard 授权的写操作，在安全事实声明不完整时不再放行。**
  三态模型区分 `missing`（宿主没说话 → 我们不知道）与 `empty`（宿主说了它
  没有 → 这是一次测量）。`missing` 归为授权未决，fail closed 并点名不完整
  的类别；补齐声明后回到正常的细粒度裁决（普通编辑放行、绕过仍拦）。
- **doctor 的宿主枚举只来自 registry**，路径从 profile 派生。
- **路径值改派生** —— 禁写路径模式由 7 条增至 12 条，覆盖全部已登记宿主的
  config 目录。

### Fixed

- `--overlay` 只接受 complexity schema，不支持的输入显式失败。
- `blast_radius` 的 resolver 只认 exact path；shorthand 需显式开启，歧义不
  任选。四种空结果拆开：`resolved` / `not_found` / `out_of_scope` /
  `truncated`。
- analyzer 能表达「读不了」——四份复制的契约收敛为一份。
- `query` 的空结果不再被当成 absence 的证明。
- `done-verify` 不再把 blockquote 里的路径当成磁盘路径。
- `report` / `visualize` 的扫描器按 ownership metadata 排除 PactKit 部署产物。
- Story 生命周期成为契约——状态机由数据定义，归档不再冒充完成。

## [3.0.3] - 2026-09-21

**证据链路的三个边界修复。** 3.0.2 引入的「测量与记录」链路有三处会给出
错误结论，其中一处会**销毁已有记录**。升级即可，无需迁移动作。

### Fixed

- **已提交的越界改动会从范围检查里消失。** 范围完整性只比对 `git diff HEAD`
  （工作区状态），committed diff 那半没有实现——于是**提交一次，越界文件就
  从测量范围里消失**，`completion_ready` 从 `false` 翻成 `true`。多次提交的
  Story、提交后的 Check、会话恢复后的检查都会得到错误结论。

  现在起点绑定在 Act 的 preflight receipt 上（代码触点，不靠人记），检查
  起点到工作区的完整变化。起点是**粘性**的：重跑 preflight 不会前移。找不到
  可信起点时如实报 `not-measured`，而不是报「无越界」。

- **「未测量」能生成 green 记录。** `pactkit evidence-measure --record` 调
  `record_verification()` 时不传 `outcome`，取了默认值 `"green"`——一个测试
  都没跑也记成「回归通过」。更深一层：判定函数只比对内容指纹，从不检查记录里
  有没有回归证据，所以那条记录会发放 `reuse` 许可，**下游据此真的跳过回归**。

  现在 `outcome` 必填、测量走独立入口、复用要求 `outcome == "green"`；失败的
  记录路由到全量重验而不是最轻的分类路径。

- **不同证据写入同一 Story 记录会互相覆盖。** 写入整文件替换：写完负向控制
  再写回归记录，前者消失；反之亦然。记录现在按证据类型分节
  （`regression` / `measurement`），各自绑定自己测得时的代码状态。

- **升级路径上的记录不会被销毁。** 上一版之前写出的记录是**扁平**形状（回归
  字段在顶层、测量块叫 `evidence`）——只认新形状的合并逻辑会让这类记录在
  一次写入后静默丢失一半。合并现在同时认两种形状。

### Notes

- 升级：`pip install -U pactkit && pactkit update`。
- 三个 adapter（opencode / codex / copilot）同步发布 3.0.3。

## [3.0.2] - 2026-09-21

**两条 CRITICAL 门禁修复。** 如果你用 PactKit 发过版，或者照着拦截文案
尝试过人工旁路，这一版值得升级。

### Fixed

- **发布门禁可以在一个测试都没跑的情况下报 PASS。** Pre-Tag Gate 的
  "Run tests" 那行指向的是 `pactkit regression`——它是个**分类器**，
  在 SKIP / IMPACT 两条路径上都 exit 0。于是紧跟其后的
  "If either fails" 永远不会因为测试而触发。现在该行指向真正的测试运行器，
  并显式标注 `pactkit regression` 只做分类。

- **人工旁路文案给出的形式做不到。** 拦截消息曾建议
  `PACTKIT_ALLOW_SECRET=1 <command>` 这类内联前缀。实测：旁路判据读的是
  **钩子进程自己的**环境变量，而 PreToolUse 钩子在命令执行**之前**由宿主
  以会话环境启动——内联变量只作用于子进程，**结构性到不了**。照文案做会
  被继续拦下，命令一次都没跑起来。

  现在全部出口经由单一渲染器 `bypass_message.human_channel()` 产出，按
  「面」分别说清：PreToolUse 面（内联做不到，请在会话外终端执行、或会话
  启动前 export）与 git hook 面（终端里 `VAR=1 git <cmd>` **可以**，git
  会把它传给自己的 hook）。两个面机制不同，不再一概而论。

- **`pactkit doctor` 的两个表面会对同一棵树给出相反结论。** text 模式
  exit 1、JSON 模式 exit 0。现在两处共用同一个 verdict 来源。

- **`done-verify` 把通配符当成声明文件。** `_real_path` 只挡花括号是它自己
  规则的不完整实现，现在通配符同样被拒。

- **audit 的「有测试吗」判定靠猜文件名**，产生 40 个假阴性与一批垃圾任务。
  现在改用图证据（调用边 ∪ 导入边 ∪ 命名约定）三级阶梯，40 个假阴性清零。

### Added

- **`pactkit evidence-measure`**：把「范围完整性」与「变异验证（negative
  control）」从散文变成可执行的测量。negative control 同时控住三件事——
  变异前基线必须绿、每个文件跑完必须还原、只把退出码 1 算抓到——缺任何
  一件都会产出 false pass。
- **R8/R9 两条 MUST 接上 `delivery_evidence`**，从散文变成 code touchpoint。

### Notes

- 升级无需任何动作：`pip install -U pactkit && pactkit update`。
- `pactkit snapshot` 在有图的项目上行为不变；无图时会明确说明「没有可快照
  的图」而不是报一个 ✅（MMD 机器图已退役，无图是正常状态）。

## [3.0.1] - 2026-09-19

分发收口 + 门禁修复。plugin/marketplace 通道整体退役，分发只剩 pip；
OpenCode 补上 pre-tool 门禁通道。**如果你是插件用户，请先读「迁移」一节。**

### 迁移 (Upgrading to 3.0.1)

- **plugin / marketplace 分发通道已移除。** `pactkit init --format plugin`
  与 `--format marketplace` 不再存在。如果你是通过 Claude Code 的
  `/plugin marketplace add pactkit/claude-code-plugin` 安装的，那个仓库
  已归档、不会再更新——卸载后改用 pip：

  ```bash
  claude plugin uninstall pactkit    # 在 Claude Code 中
  pip install pactkit && pactkit init
  ```

- 四个宿主现在各自只有一条通道：Claude Code 由核心包自带，OpenCode /
  Codex / Copilot 各装自己的 adapter（`pactkit[opencode]`、
  `pactkit[codex]`、`pactkit-copilot`）。
- 已有 pip 安装无需其他动作，`pactkit update` 照常。

### Removed

- **plugin/marketplace 生成链路**：`--format plugin|marketplace`、
  `PluginDeployer`、`_deploy_plugin`、`_deploy_marketplace`、
  `plugin_manifest.py` 全部删除。
- **`_legacy_prefix` / `_legacy_opencode` 参数线**：它们只服务于 plugin
  模式，穿在 `_deploy_skills` / `_deploy_agents` / `_deploy_commands` 上，
  一并移除——每个核心部署函数从此少一条分支。

### Added

- **OpenCode pre-tool 门禁通道**：门禁插件全局部署，靠激活标记按项目生效、
  fail-closed。负载翻译下沉到 Python，core 的绕过回归用例现在覆盖所有宿主通道。
- **组织基线 GPG 分离签名**：来源可信 + fail-closed。
- `pactkit secrets-baseline` 支持外科式刷新。

### Fixed

- **门禁矩阵两层契约**：按「层 × 门」陈述事实，部分覆盖必须在通知里说出来
  ——不能把「覆盖一半」读成「检查过了」。
- **未知可写工具的兜底改为拒绝**，不再半判：拿不到完整参数时给出确定结论
  比不判更糟，因为它把没检查读成了检查通过。
- **OpenCode `edit` 的 `replaceAll` 未映射**：门禁按单次替换模拟，真实编辑
  改了全部匹配时弱化判定被绕过（OpenCode 放行、原生拦下）。
- **Check 剧本自锁解除**：`TOOL RESTRICTION` 按路径区分，用例产物不再被挤到
  story 被标 done 之后。
- **`secrets_baseline` 同行多条目互相覆盖**，且会自我掩蔽（破坏后重跑报
  already current，实测据此误报通过）。
- 项目级 agent 指令不再 `@import` 一个未生成的文件（三个 adapter 模板 +
  core 两个文件）；该文件自 2026-08-22 起就没有任何东西在写。
- 配置副本同步改到 deploy 之后；矩阵通知的「adapter 装了没」判据用错了源，
  copilot 被误报未安装。

### Changed (有意的行为变更)

- `board.py` 的 legacy 簇收口：497 → 224 行。
- `cli.py` 的 99 个静态分析误报归零——结构性收窄，零抑制。

## [3.0.0] - 2026-09-18

架构瘦身收口：Git hook 层与凭据引擎换成上游组件，代码关系统一到
Codegraph，配置读取按终端分层。**升级前请读「迁移」一节——这是主版本
变更，旧 hook 需要显式迁移。**

### 迁移 (Upgrading to 3.0.0)

- **新增标准依赖**：`pre-commit`（唯一 Git hook 调度器）与
  `detect-secrets`（凭据引擎）随基础安装发布。`pip install --upgrade
  pactkit` 即得；`detect-secrets-hook` 经 PactKit 转发，**不需要**在 PATH 上。
- **旧 PactKit Git hook 需显式迁移**（不自动切换）：每项目
  `pactkit commit-gate --install --check` 先只读预检，再
  `--install --migrate`。可确认未被修改的旧 wrapper 备份
  （`.pre-pactkit-migration`）后由 pre-commit 替换；用户改过的 hook
  一律不碰，迁移停下并列出冲突。
- **`.pre-commit-config.yaml` 不再写机器本地绝对路径**：entry 只写 PATH
  上的 `pactkit`，因此同一份配置对每个开发者、Linux CI 都成立。迁移会把
  旧版写下的绝对路径改写为共享形态；`pactkit doctor` 会点名仍存在的。
- **回滚**：`pip install pactkit==2.27.0`（适配器同一条命令钉同窗口）+
  `pactkit update`；要一并撤掉 Git hook，
  `pactkit commit-gate --uninstall-chain` 只删 PactKit 条目与 shim，
  不碰你自己的检查与 baseline。

### Changed (有意的行为变更)

- **配置按终端分层读**（owner 2026-09-18）：仓库根 `pactkit.yaml` 是
  **共享层**——所有宿主，以及没有宿主信号的进程（裸终端、CI、宿主无关的
  Git hook）读它；`.claude/`、`.codex/` 等宿主副本**按键覆盖**共享层。
  此前是固定优先级列表（opencode > codex > copilot > classic），意味着
  "读哪份"不由用户决定：在自己终端里改的配置可能完全不被读到。无宿主
  信号时只读共享层，不再叠一层任意的宿主副本；真正歧义（无共享层 + 多份
  分歧的宿主副本）会在 stderr 明确报出。`pactkit schema config` 打印
  host / layers / 每个键的来源。
- **副本不再自动抹平**：分层之后 `sync_config_copies` 会把各终端的差异
  覆盖掉，因此不再随 `init`/`update` 自动执行，改为显式
  `pactkit update --sync-config-copies`。
- **spec_edit 授权 token 移除——Spec 编辑的人工通道收窄**（astra 二轮评估
  P6，owner 决策 2026-09-17）：`pactkit gate authorize spec_edit` 此前是
  agent 可自行调用的钥匙，与 L1 契约「L1 规则不可在对话中豁免，sanctioned
  channel 是人工 `!` 通道」矛盾。现在 spec_edit 移出可授权 scope（签发与
  校验一并移除，伪造/遗留 token 不再生效），拦截文案只指人工通道
  （`!` 前缀 + `PACTKIT_ALLOW_SPEC_EDIT=1`）或仓库 owner 关闸。
  Plan 阶段自由写 Spec 不受影响；Act 中途合法修改需用户执行一条命令。

### Added

- **Codegraph 是代码事实的唯一源，MMD 是渲染视图**：`pactkit sync` 建索引，
  `pactkit visualize` 从索引渲染 `docs/architecture/graphs/*.mmd`；audit
  洞察改由同一索引取数。自研扫描器永久退役——没有索引时 `visualize`
  明确失败，不回退。
- **首次运行检查**：安装/升级后每个项目第一次调用 pactkit 时，跑一次只读
  的项目级检查（配置漂移 / 图视图 / 门禁链），每条发现给出精确的下一步
  命令；报告走 stderr，只报告不改文件。
- **pre-push 能力边界写入 doctor 与支持矩阵**：多 refspec 的 push 只有
  **第一个** ref 到达策略；删除远端 ref 完全不触发 pre-push。这是
  pre-commit 自身行为，不另造第二个调度器；受保护分支的删除防护依赖
  服务端规则。

### Fixed

- **卸载不再误删用户配置**：旧实现按文本行删 hook，"正在跳过"标志只有
  `repos:`/`- repo:` 能清除——排在我们最后一个 hook 之后的顶层键
  （`fail_fast:` 等）会被一起吃掉；更糟的是把 YAML 解析失败当成空配置
  然后删掉配置文件。现在解析失败即停，结构删 + 行级编辑 + 重新解析验证。
- **首次安装部分失败的回滚补全**：旧回滚只恢复被移除的旧 wrapper；项目
  原本没有 hook 时，装完 pre-commit、装 pre-push 失败会留下一个新建的
  shim（配置已被回滚删除），此后每次提交都失败。现在同时移除本次新建的
  hook 文件。
- **合并路径补上 baseline 关联**：`generate_config` 会写
  `args: [--baseline, .secrets.baseline]`，但"合并进已有配置"这条路径手写
  自己的凭据块丢了这行——baseline 留在磁盘上却不再被使用，已审阅过的
  测试数据重新挡住提交。两条路径现在共用同一份 hook 定义。
- **发布门禁不再可能选中日常验收**：同一 commit 现在同时有日常（单版本）
  与发布（四版本）两条验收，按 SHA 取第一条 = 取"API 先列出哪条"；改为
  匹配本 tag 的 push 事件 + SHA。

## [2.27.0] - 2026-09-17

> 安全加固版本：六轮对抗评审修复 34 条门禁缺陷 + 项目契约生命周期
> （adopt / reconcile / project-preflight）。包含行为变更，升级前请阅读 Migration。

### Migration (2.26.1 → 2.27.0)

- **spec_guard：内容漂移从「解锁」改为「锁定」**。live receipt 的哈希与 Spec
  不符意味着 Spec 被改过——这正是该门禁存在的理由，此前却作为"receipt 失效"
  解锁编辑，且改动本身又解锁 Edit 面（spec_guard 退化为一次性减速带）。已授权
  修改不受影响（`pactkit gate authorize spec_edit` / env / 关闸）。
- **secrets_gate 与 auth_gate 的审计和提示不再回显命令文本**。清洗只覆盖已知的
  凭据形态，同一条命令里任何未命中的凭据会随之进入审计记录。现在只记录命中的
  形态名。
- **tamper_guard 保护面扩大**：`.pactkit/**` 整个状态目录（含 preflight
  receipt）、`.claude/settings.local.json`（宿主把 settings 的 env 注入 hook
  进程且会话内热加载——一次 Write 即可植入 `PACTKIT_ALLOW_*` 关掉全部门禁）、
  全部四份 `pactkit.yaml` 候选（`.opencode/` 与 `.github/` 优先级更高却曾被
  排除在保护外）、更多写动词（`touch`/`ln`/`install`/`rsync`）。需要 agent
  编辑这些文件的团队用 `PACTKIT_ALLOW_CONFIG_EDIT=1` 人工通道或关闭该门禁。
- **core↔adapter 钉版同步升至 2.27.0**：`pactkit[opencode]`/`pactkit[codex]`
  要求 adapter ≥2.27.0。core 与三个 adapter 需一起升级（发布顺序：core 先发，
  adapter 紧随）。

### Added

- **项目契约生命周期**（PR #13）：`pactkit adopt`（最小本地契约，仅在四份配置
  候选全部缺席时创建）、`pactkit reconcile`（确定性安全迁移：行级插入
  `schema_version` 保留注释与未知键、写前回读验证、`utils.atomic_write` 落盘）、
  `pactkit project-preflight`（UNADOPTED / RECONCILE / CURRENT / BLOCKED 四态，
  过新或非法 schema 给出可行动的阻断信息）。项目采用保持纯本地——无项目注册表、
  无全局扫描、无跨项目变更。CLI 子命令 52 → 55。
- **支持矩阵** `docs/guides/support-matrix.md`：宿主 × 门禁 × Python × OS。
  宿主表从 `gate_matrix.gate_coverage()` 派生并有守卫测试钉住——OpenCode /
  Copilot 只有 git-hook 层，四个 pre-tool 门禁（auth/secrets/tamper/spec）
  在该层不存在；macOS 未被 CI 覆盖、Windows 分支零覆盖，均如实写明。

### Fixed — 六轮对抗评审（34 条）

评审覆盖了全部六个门禁的输入解析；每条均带对照组端到端复现后修复。

- **push_gate**：带引号 refspec（`git push origin 'main'`）与强推标记
  （`+main`）曾放行受保护分支并写入"not protected"假保证；`$VAR`/反斜杠
  refspec 现判为不可解析（WARN + DEGRADED，不再产出确定性放行）；git
  pre-push hook 改用 git 交给 hook 的 stdin refspec（此前硬编码当前分支，
  feature 分支上 `push origin HEAD:main` 曾真实放行）；`git -C` 现决定被检查
  的仓库（"检查 A、提交 B"）。
- **commit_gate**：`git -c core.hooksPath=/dev/null commit` 曾交棒给不会运行的
  hook 使 RED 代码零验证落地（含大小写变体 `core.hookspath` 与
  `GIT_CONFIG_COUNT/KEY_n/VALUE_n` 环境注入）；分派改为锚定命令位置
  （`printf ... '{"note":"git commit"}' > .codex/hooks.json` 曾因字符串共现
  跳过 tamper 并交棒）；命令替换（`git commit -m "$(rm ...)"`）补检；审计写
  失败不再把 BLOCK 翻成崩溃（exit 1 对宿主是非阻塞）；畸形 stdin 从静默放行
  改为留 WARN。
- **tamper_guard**：复合命令分段回归（`cd .git/hooks && rm -f pre-commit` 曾
  放行，`cd` 相对路径写受保护文件同样已覆盖）；`pactkit.yaml` 弱化即拦截
  （关 gate 标志 / 开 allow_direct_push / 删 protected_branches，普通编辑与
  已是 false 的值不误拦不自锁）；settings env 旁路通道（见 Migration）；
  `rm -rf .pactkit && touch .pactkit` 曾把状态目录替换成普通文件使所有
  凭据命令崩溃放行；符号链接 spec 与 `DOCS/SPECS` 大小写拼写（Edit + Bash
  两个面）；Edit 模拟尊重 `replace_all`；Bash 面只读操作（备份/统计 spec）
  不再误拦。
- **secrets_gate**：补齐自身动机案例与常见形态——`curl -u/--user`、
  `Authorization: Bearer/Basic`、`sk-proj-`/`sk-ant-`、AWS secret key、URL
  userinfo、sshpass/docker login/redis-cli/openssl 内联口令；私钥清洗从只吞
  BEGIN 行改为整段（此前密钥正文原样进入 `.pactkit/events/`——防泄露门禁
  自己在制造持久化泄露）；含空格口令整段清洗；误拦收敛（`rg -n 'pwd='`
  不再命中）。
- **auth_gate**：`gh -R owner/repo pr create` 等子命令前置全局旗标此前不
  命中；审计不再回显命令（同 secrets_gate）。
- **基础设施**：`config._atomic_write_text` 并发写崩溃（与 utils 侧已修的
  同源副本，统一到单一 `temp_sibling` 实现）；`enforcement._status_path`
  gate 名路径逃逸守卫；YAML 解析的 TypeError/RecursionError 不再逃出 hook
  且不再锁死修复；`pactkit clean` 对符号链接不再崩溃且不跟随。

### Docs

- README 计数改为从注册表**派生**并由守卫测试钉住（防漂移测试此前从错误的
  注册表派生、认证了过时数字；commands/skills/rules 11/10/8 → 12/25/21）；
  Copilot 列为第四宿主；新增 Troubleshooting 与受限/CI 环境段；
  SECURITY.md 支持版本表必须覆盖当前发布版本（守卫钉住）；
  CONTRIBUTING/CODE_OF_CONDUCT 的 404 仓库链接修正（贡献 clone 指向源码仓
  pactkit-src，安全通告与 issue 指向 pactkit-public）。

## [2.26.1] - 2026-09-15

### Fixed
- **deploy 不再因扫描根下的不可读目录崩溃**——`Path.exists()` 只吞 ENOENT/ENOTDIR/ELOOP，EACCES 会直接抛出；GitHub Ubuntu runner 的 `/tmp` 含 root 属主 0750 的 `systemd-private-*` 目录，中性 cwd 下 `deploy → cleaners.detect_stacks` 的子目录 marker 检查抛 `PermissionError`（pactkit-opencode 2.26.0 Release Acceptance 8 项失败、publish 被拒）。`cleaners.detect_stacks` 与 `utils.stack_test_plans/_issues` 的全部 marker 检查改为 OSError 安全版（一律视为无 marker）。


## [2.26.0] - 2026-09-15

> 产品重定位版本：PactKit 收敛为**轻量开发赋能脚手架**——无管理员、无集中控制、
> 无自建服务。包含大量语义变更，升级前请阅读下方 Migration。

### Migration (2.25.2 → 2.26.0)

- **自建 MCP server 已退役**：`pactkit mcp` 变为兼容说明入口（解释退役 + 迁移方向，
  非零退出）；Codex 的 gate 通道从 MCP 工具迁移到原生 hooks（已有配置自动迁移，
  用户/未知条目按证据保留）；新部署默认**零 MCP 注入**（不再写任何 server 注册或
  安装推荐）。
- **配置入口统一**：`load_effective_config` 是唯一配置解析入口（候选优先级 + 基线
  合并 + tighten-only 方向约束，ADR-0007）；直接读单份 pactkit.yaml 的路径已收口。
- **验证决策是结构化数据**（ADR-0004）：Done 的回归路由消费
  `pactkit regression --check-record --json` 的 `decision.verdict`
  （reuse/supplement/re-verify/no-baseline），不再解析文本前缀。
- **规则语料为 CI 不变量**（ADR-0005）：改规则必带 `tests/fixtures/rules_corpus/`
  语料案例（14 fixture）；RULES_VERSION 升至 2026-09.2。

### Added
- **轻量脚手架重定位落地**（STORY-slim-20260911b2bbd79889e0，三轮复审 18 findings
  修复）：候选清理限定受管范围（排除备份存储）；统一有效配置与门禁语义；能力展示/
  上手/卸载输出与实际行为一致；三宿主 prompt 正文摘要 golden（85/83/71 artefacts，
  删改必被检出）；真 wheel 组合验收（组合验收按零凭据拆分移交 adapter 仓）。
- **提交路径收敛**（STORY-slim-20260915eaf18678ce23）：worktree/`core.hooksPath` 下
  经 `git rev-parse --git-path hooks` 解析真实 hooks 路径——一次提交一个测试执行者
  （此前 worktree 恒双跑全套）；被改测试文件直接映射自身（`test_X.py` 不再去找
  `test_test_X.py`）；映射为空走快速层并显式建议全量（非 Python 栈无按文件选择
  能力，保持全量并说明）；main/develop 全量安全网保留但原因可见、可配置
  （`enforcement.main_branch_full_suite`）；coverage-gate 接受 `--tests` 选择集
  （Done 剧本已接线，不再二次全量）；gate 计划先行（strategy/原因/命令/范围在测试
  前可见）+ 流式输出 + 每步耗时入 enforcement 记录 `details`；暂存区为准
  （未暂存改动显式报告为排除项）。
- **验证事实与治理开销收敛**（STORY-slim-20260915ac3e5c24fdd3）：验证记录以内容
  指纹为主键（跨 Story/无 Story 可复用）；无新鲜无歧义 preflight receipt 时盖章为
  **无归属**（`_unattributed.json` + 指纹仍登记）——"最近 receipt 猜 Story"的错归属
  结构上不再可能；PreCompact 只写轻量标记（一次压缩一次 context 生成，内容相同不
  重写）；spec guard 的 receipt 锁定改为哈希匹配 + 7 天新鲜双条件（无哈希/过期/内容
  漂移即解锁并输出依据）；`telemetry.enabled` 开关（默认开，关闭不影响门禁契约）。
- **PDCA 工程指导按缺口加载**（STORY-slim-202609144d0b3cb593aa）：复用四判断
  （可用性/适用性/决策/证据）与恢复语义集中于共享 capsule；Act 1.5 缺口驱动——
  删除"Spec 无关注点则静默跳过"、`pactkit risk --json` 消费完整 decisions、1–3 篇
  为初始建议而非上限（无缺口 0 篇有效，确认的风险超三篇仍读）；Plan 关键词降为
  候选信号（提及≠义务）；Check 增独立复用审查；Done 路由不被指南筛选覆盖。附 63 份
  逐会话真实宿主试验记录（`docs/acceptance/r8-trial/`）。
- **结构化验证决策接口**（STORY-slim-2026090699752886f924，ADR-0004/0006）：验证
  证据由 code touchpoint 盖章；Done Step 0 按结构化 verdict 路由。
- **固定语料规则评估**（ADR-0005）：`pactkit rules-eval` 对 14-fixture 语料给
  precision/recall，改规则必带语料案例；安全设计 W013/W014 落地。
- **codegraph 集成**（ADR-0008）：语义代码查询统一走 `pactkit query` CLI 路由
  （`--explore/--chain/--callers/--impact --json --explain`），freshness 与 fail-closed
  由路由器强制。
- **生成式 reference 目录 + 漂移门**（STORY-slim-2026082727cc4ab535e7）；
  **Codex 并列插件清单**让 Codex 真正拿到 skills（STORY-slim-20260827fb6291b717eb）。

### Fixed
- **worktree 提交不再双跑全套测试**（PreToolUse 与共享 git pre-commit 的去重判定
  此前恒失效，注释自认 "at worst double-runs"）。
- **gate -qq 误报**（STORY-202609025bc9246b6a54）：repo `addopts=-q` 叠加导致
  flaky 真红被误报 no tests collected——junitxml 权威计数通道修复。
- **流式 pytest 输出保住超时上限**：Popen 化后读循环补 threading.Timer 看门狗，
  无输出挂起在期限内触发 GateUnavailable（复现测试当场卡死实证）。
- **done-verify 不再把 Spec 散文里的模板占位符当声明测试文件**；
  `spec-guard` 解锁原因行不再被吞；`pactkit risk` 输出对齐软预算语义
  （`(initial read, max 3)`，空结果提示复核 uncovered risk）。
- **审计记录不落凭据**（2026-08-30 发现的续修）：命令派生文本入库前 redacted。

### Changed
- **行为变更（有意）**：Spec 编辑锁定从"有 receipt 即锁"改为指纹失效制；验证记录
  无归属时不再猜 Story；PreCompact 不再全量刷新 context（SessionStart 单次生成）。
- `pactkit doctor` 决策可追溯性降为 WARN（否决才阻断）；Codex 默认不再注入
  config.toml。
- Constitution/prompt 预算基线 107317→109200（逐项理由见
  `tests/unit/test_story063_prompt_slimming.py` 注释链）。


## [2.25.2] - 2026-09-02

### Fixed
- **commit-gate counts survive repo `addopts` interference** — the gate parsed pass/fail counts from pytest's terminal summary line, but a repo's `addopts = "-q"` stacks with the gate's own `-q` into `-qq`, where pytest 9 prints no final summary at all: every run parsed as all-zero, and a genuinely red (flaky) run was misreported as "no tests collected" (live incident 2026-09-02, harness-backend; STORY-slim-202609025bc9246b6a54). Counts now come from a `--junitxml` side channel (pinned `junit_family=xunit2`) that verbosity cannot suppress, with the terminal parse as fallback. Repo `addopts` are otherwise fully honored — required run flags such as `--asyncio-mode=auto` keep applying, addopts are never cleared — and a repo that disables the junitxml plugin degrades to terminal parsing instead of locking commits. Failure messages now report the exit code's actual meaning (`no tests ran` for exit 5, usage/collection error for exit 4, `counts unparseable` with an addopts hint otherwise), and the gate runs `-rsfE` so `FAILED`/`ERROR` short-summary lines — which survive `-qq` — reach the block message.

## [2.25.1] - 2026-09-01

### Fixed
- **`pactkit gate authorize <scope>` parses as documented** — 2.25.0's parser accepted only the bare positional form (`pactkit gate <scope>`), so the form printed by every block message and the L1 Override Protocol failed with "unrecognized arguments"; both forms now parse (HOTFIX-slim-20260830bbb5bc219d35).
- **Cross-repo commands are judged by the repo they operate on** — `cd <other-repo> && git push` was evaluated against the session cwd's enforcement config; `hook_entry` now resolves the last `cd` target before the git command and evaluates gates against that repository (HOTFIX-slim-20260830bbb5bc219d35).
- **commit-gate no longer misfires on docs/meta-only commits** — three defects that blocked a zero-code design-baseline commit three times and forced test-writing before allowing it (HOTFIX-slim-20260901469666ef23a8): `.gitignore`/`.claude/**`/`.codex/**` are now doc-only (repo/agent metadata carries no runtime code and no longer disqualifies the change set from the skip path); the full-suite target falls back from `tests/unit/` to `tests/` when only a flat layout exists, and a zero-collected run reports "no tests collected" instead of implying failures (still RED — the TDD contract is unchanged); "No module named pytest" from the venv-less fallback interpreter raises `GateUnavailable` → WARN + allow, matching the missing-binary path (R3 self-lock protection).

## [2.25.0] - 2026-08-30

### Added
- **Protected-branch push gate** — `git push` to a protected branch (default `main`/`master`) is intercepted across all three channels (PreToolUse, codex hooks.json, git pre-push) and blocked with an actionable message: the sanctioned path (feature branch + PR), the human bypass (`PACTKIT_ALLOW_DIRECT_PUSH=1` via the `!` prefix), and the repo-owner config (`enforcement.allow_direct_push`). Direct commits on protected branches block by default instead of merely running the full suite; `--no-verify` is no longer a free PreToolUse bypass (the agent can type it; only the env var proves a human channel). Every block and bypass is audited under `push_gate`.
- **Tamper guard** — agent modification of enforcement artifacts is blocked: `.git/hooks/**`, `.pactkit/enforcement/**`, `.codex/hooks.json` fully; `.claude/settings.json` only when the edit removes a gate registration. Bypass: `PACTKIT_ALLOW_CONFIG_EDIT=1` or `enforcement.tamper_guard: false`.
- **L1 Hard-Rule Override Protocol** — core rules now state that L1 rules are never waivable in conversation: a conflicting user instruction is refused (not obeyed), and editing rules/hooks/gate config to comply is itself L1 tampering. Sanctioned channels: do it the sanctioned way, the human runs the command via `!`, or the repo owner changes the config.
- **Stack-aware commit-gate test commands** — the gate runs the detected stack's real suite (`npm test` / `go test ./...` / `mvn|gradle test`) instead of forcing pytest onto Node/Go/Java repos; `pactkit doctor` probes report stack-specific availability. Python keeps the venv-aware pytest path verbatim (monorepos included).
- **Session context hooks** — `pactkit gate --hook session-start` regenerates `.pactkit/context.md` and prints it (SessionStart injects stdout as context; fires post-compaction too), `--hook pre-compact` refreshes state as a side effect and never blocks compaction. Cold-start orientation is deterministic instead of prompt-hoped.
- **Spec tampering guard** — during Act, editing a spec with an active preflight receipt is blocked ("Spec is Law", L1); Plan-phase spec writing is unaffected (no receipt exists yet). Bypass: `PACTKIT_ALLOW_SPEC_EDIT=1` or `pactkit gate authorize spec_edit`.
- **Authorization gate** — external-effect commands (`gh pr create`, `gh release create|delete|upload`, `gh repo create|delete`, `npm`/`pnpm`/`yarn`/`cargo publish`, `twine upload`, `docker push`) block until the user authorizes: ask first, then `pactkit gate authorize <scope>` opens a short-TTL audited window; the strict human channel is `PACTKIT_AUTHORIZED=1` via `!`. Read-only variants never match. Honest threat model: prevents forgetting, not malice — all uses leave records.
- **Secrets gate** — Bash commands containing literal credential material (AWS `AKIA…`, `ghp_`/`github_pat_`, `glpat-`, `xox?-`, `sk-…`, private keys, `password=`/`pwd=`/`passwd=` with a literal value) block by default; env-var indirection (`password=$DB_PASS`) is exempt as the sanctioned pattern. Bypass: `PACTKIT_ALLOW_SECRET=1` or `enforcement.secrets_gate: false`.
- **`pactkit gate` command** — one entry for session hooks and `authorize <scope> [--ttl-minutes N]` (token lives in the tamper-guard-protected `.pactkit/enforcement/`).
- **Gate telemetry** — gate blocks, authorizations, and Skill invocations feed the run-event stream (`gate_blocked` / `authorization_asked` / `authorization_granted` / `command_invoked`) so `pactkit stats` reflects real direct-PDCA usage, not only the workflow engine: per-gate block counts, per-command invocation counts, and the authorization pair at project scope. Telemetry is best-effort and never blocks a gate verdict.
- **`enforcement` config section** — `protected_branches` (default `[main, master]`), `allow_direct_push` (false), `tamper_guard` (true), `spec_guard` (true), `auth_gate` (true), `secrets_gate` (true), `auth_ttl_minutes` (30). Missing/malformed values fall back to safe defaults.

### Fixed
- **Git hooks no longer lock out machines without pactkit** — generated pre-commit/pre-push scripts probe `command -v pactkit` and WARN + allow when the binary is missing (was: exit 127 blocking every commit for teammates/CI in non-Python teams).
- **Audit records no longer persist credentials** — command-derived text is redacted (`[REDACTED:{pattern}]`) before any persistence (enforcement reasons, event details, stderr); `pactkit clean` scrubs legacy records once. Found in the 2026-08-30 fleet inspection: a blocked `PGPASSWORD=…` command had written the literal password into the on-disk audit record.

### Changed
- **Behavior change (intentional)**: direct commits on `main`/`master` that previously "just ran more tests" now block by default — set `enforcement.allow_direct_push: true` (PactKit's own repo does) or use the bypass env var.
- `pactkit stats` output gains a project-scoped `Gate telemetry` section (JSON: `gate_telemetry`).
- Constitution baseline: core protocol word budget 735→900 (L1 Override Protocol + authorize channel).

## [2.24.2] - 2026-08-27

### Fixed
- **`--format all` installs the codex hooks channel** — the default `pactkit update`/`pactkit init` path deploys codex files but 2.24.1 only installed `.codex/hooks.json` for an explicit `--format codex`; "all" now installs both native channels (Claude settings.json + codex hooks.json).

## [2.24.1] - 2026-08-27

### Fixed
- **Enforcement probes resolve the project venv's pytest** — 2.24.0's static probes checked `importlib` in the *current* interpreter, so a pipx-installed CLI (whose venv has no pytest) reported commit-gate and coverage-gate as `unavailable` even though the gates themselves run the project venv's pytest perfectly. Probes now resolve the interpreter the same way the gates do (`pytest_command`).

## [2.24.0] - 2026-08-27

### Added
- **Run event streams (append-only)** — every workflow-state mutation appends a typed event (`step_entered`, `checkpoint_written`, `evidence_invalidated`, `blocker_raised/cleared`, `run_completed`, `run_archived`) beside its checkpoint, written inside the same lock. The checkpoint JSON stays the projection; the event log holds the history the overwrite-style checkpoint cannot. Crash-tolerant: a torn trailing line is skipped and counted, never corrupts earlier lines.
- **`pactkit stats`** — per-run friction metrics (duration, blocker dwell by kind, step rework, authorization decisions) with `--format json` for dashboards; pre-2.24 runs degrade to `events: unavailable` instead of failing. `/project-done` now records a friction snapshot per story. `pactkit continuation events <story>` inspects a run's stream.
- **Gate enforcement completeness reporting** — every gate declares `full / degraded / unavailable` instead of degrading silently through a WARN line: commit-gate and coverage-gate record their observed status, `pactkit doctor --json` exposes an `enforcement` section (plus orphaned specs, config drift, graph provider, deploy parity, codex capabilities), and human doctor output gains per-gate summary lines. Self-lock degradation is now queryable, not silent.
- **Codex native hooks thin registration** — `pactkit init --format codex` merges a PreToolUse→`pactkit commit-gate --hook` entry into the project's `.codex/hooks.json` (Codex's hooks engine is deliberately Claude-wire-compatible: tool_name `Bash`, exit 2 + stderr block — verified against 0.149.1; hooks.json discovery requires ≥0.114.0). User entries are preserved verbatim, unmergeable structures are left byte-identical, `config.toml` is never touched, deployment output carries the one-time trust-confirmation notice, and the git pre-commit fallback stays active until trust is confirmed. `pactkit doctor` probes the local Codex version and reports engine/deployment/trust state.
- **Authorization audit trail** — `authorization_asked`/`authorization_granted` events fire automatically at authorization-blocker transitions (asked carries the sanitized question), and `pactkit continuation deny <story> --reason` records the state machine's first machine-expressible "no": an `authorization_denied` audit event plus a blocked-checkpoint rewrite (`denied: <reason>`), with double-deny and non-authorization denials rejected. `pactkit stats` reports per-run decision counts.
- **outcome_unknown crash recovery** — commit-gate opens an attempt fence (with pid) *before* running; the terminal record closes it. A crash between the two leaves a machine-observable open fence: `resume` blocks with an actionable reason (live pid → "still active, wait"; dead pid → "re-run the gate") — no time-window guessing. Re-running the gate closes the fence and restores normal decisions. Projects without fences behave exactly as before.
- **Command manifest v2 (reference digests)** — the ownership ledger for codex command skills records the sha256 of every deployed reference file (`record_deployed_reference`/`read_command_references`); stale-reference cleanup consumes these proofs, restoring the whole-directory retirement of disabled commands that core's 5311c56 ownership narrowing had inadvertently broken. v1 manifests read compatibly; corrupt manifests degrade to empty proofs.

### Fixed
- **pactkit-codex 2.23.0 ownership regression** (never published) — `skills/*/references/**` files dropped out of the deployed manifest's files table after the ownership narrowing, so stale references could never be retired; the command manifest v2 reference ledger (above) repairs deletion proofs without re-render comparisons (the codex render pipeline depends on deploy-time `enabled_commands`, making content replay structurally unusable as ownership evidence).
- **`pactkit continuation events` path traversal** — story IDs are validated before the event-stream path is built (QA follow-up).
- **hooks.json merge safety** — invalid user structures (`hooks` non-dict, `PreToolUse` non-list) are left byte-identical with an explicit report instead of being rewritten; merges run under a best-effort inter-process lock that proceeds unlocked on timeout (deployment never hangs).
- **Blocker dwell undercount** — consecutive re-raises within one blocker episode no longer restart the dwell measurement; the episode is anchored at its first raise.

### Changed
- **`hook_entry` dual-host normalization** — legacy codex array-form commands are joined before matching, and the payload `cwd` overrides the CLI-resolved project root on both hosts.
- **Golden CLI surface** — pins the new `stats` subcommand, `continuation deny`/`events` actions, and `doctor --json`.

## [2.23.0] - 2026-08-27

### Added
- **Spec preflight + native sessions** — `/project-act` Phase 0.7 deterministically inlines the Spec's referenced implementation inputs and constraints (with receipts) before any source edit; prose basenames resolving to table-declared paths no longer double-add; oversized prose references downgrade to WARN instead of aborting; native session execution restored.
- **Progressive PDCA rule loading** — the 16 on-demand rules load on trigger instead of always; every rule now states its specific trigger and evidence (doctor no longer prints generic "when referenced" boilerplate); the on-demand set is enumerated per-format in pactkit.yaml `rules:`.
- **Unified deployment ownership safety** — the manifest-hash ownership proof (previously rules/guides only) now covers skills, command prompts, agents, CLAUDE.md and rollback: deletions require manifest proof, user-modified files are preserved as `.pactkit-new` candidates, Ctrl-C rolls back atomically, and bare adapter calls fail safe.
- **Machine-checked prompt-to-CLI consistency** — every `pactkit <subcommand>` reference in prompts/ must be a registered CLI subcommand (drift fails CI instead of failing an AI mid-session); mid-story task additions get a governed `add_task` path that reopens a done story.
- **Legacy-engine usage counter** — machine-local counter (`~/.pactkit/legacy-engine-usage.json`) on the three explicit legacy entry points; `pactkit doctor` surfaces the invocation count that gates the frozen legacy package's deletion decision.

### Fixed
- **Gates fail closed** — pip-audit verdicts parsed correctly (vulnerabilities no longer read as pass), word-boundary requirement/test identity matching (R1 no longer satisfied by R10), coverage probe failures and "block" verdicts actually block, commit-gate git-collection failure is an error rather than a doc-only skip, config path arguments no longer silently swallowed.
- **No bricked runs** — a vanished artifact fails with `artifact_vanished` instead of bricking the run forever; corrupt unrelated run files are skipped with a warning while matching runs still fail closed; Windows engine mutations no longer crash on the fcntl import; cross-run story binding serialized.
- **pactkit.yaml multi-copy sync** — syncs from the copy readers actually load (user edits to the loaded copy were silently destroyed on every update) and writes atomically.
- **Superseded-constitution warning** — machines still carrying the pre-slim-112 constitution alongside the Runtime Kernel get an explicit retirement warning instead of two conflicting governance layers silently co-loading.
- **Prompts off the legacy surface** — /project-act and /project-plan no longer instruct agents to invoke the deprecated `continuation`/checkpoint commands (self-inflicted counter noise would keep the legacy deletion gate open forever); handover notes use the maintained `pactkit context --continuation` mechanism.
- **Publish workflow unblocked** — the release test job installs `.[visualize,lint]` instead of `.[all]` (adapter extras are unresolvable before adapters publish — core-first order); five stale test deselects removed after their flakiness was fixed.

### Changed
- **Shared deploy-arg builder + golden-pinned CLI surface** — init/update/upgrade share one argument builder; the full argparse surface is pinned byte-for-byte by a golden help-snapshot test; dead `generators/adapter.py` removed; doctor's project deploy directories derive from FORMAT_PROFILES.

### Removed
- **Preflight guard** (the PreToolUse mutation-enforcement hook): freshness-only
  checking, one-shot binding, and warn-by-default gave it near-zero enforcement
  value while producing hook noise during Act sessions. The Spec preflight
  LOADER (deterministic input inlining + receipts) is kept in full. The
  `pactkit preflight-guard` subcommand and `spec-preflight --activate` are gone;
  Act playbooks updated. (HOTFIX 2026-08-26)

### Deprecated
- Legacy workflow engine (`pactkit workflow` / `work-unit` / explicit `continuation`
  subcommands) moved to the frozen `pactkit.legacy` package — deletion candidate.
  Removal is gated on one release cycle of zero explicit invocations; run
  `pactkit doctor` to see your machine's invocation count. Public import paths
  (`pactkit.workflow_engine`, `pactkit.host_continuation`) keep working via
  compatibility shims. Default PDCA execution paths are unaffected.

All notable changes to PactKit will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/).

## [Withdrawn] - 2.21.0 / 2.22.0 - 2026-08-27

- **v2.21.0 and v2.22.0 were withdrawn from PyPI.** Both were published on
  2026-08-24 and deliberately removed shortly afterwards due to serious
  defects: workflow runs could brick mid-flight, gates failed open (including
  an inverted pip-audit verdict), and the preflight guard hook produced noise
  during Act sessions. All of these are fixed in [Unreleased] and will ship in
  2.23.0.
- `pactkit-codex` 2.21.0 was withdrawn alongside. `pactkit-opencode` and
  `pactkit-copilot` never published 2.21/2.22 — all adapter packages remain at
  2.20.0 on PyPI.
- **Guidance:** pin `pactkit==2.20.0` until 2.23.0 is available. Git tags
  v2.21.0/v2.22.0 and their GitHub Releases remain as historical record.

## [2.22.0] - 2026-08-24

### Added
- **Unified WorkUnit scope derivation for non-standard directory layouts** — WorkUnit read/write scope is no longer a hardcoded `src/**`|`tests/**` whitelist. A `resolve_scope` SSoT unions each unit's frozen template floor with project-declared `write_scope` roots (`source_roots`/`test_roots`/`docs_roots`) and the Spec's `Touches`, so projects with `frontend/src/`, `backend/`, `directus-extensions/` layouts no longer block `project-act`/`project-hotfix`. Union (not intersection): the Spec (Tier-1) is never clipped by mutable config. `spec_linter` rejects pathological `Touches` (`**`, absolute, `..`); runtime path-escape stays in `_safe_repo_path`.

### Fixed
- **Completed runs survive legitimate cross-workflow projection evolution** — after Plan → Act, `project-check`/`project-done` start and `pactkit work-unit status <plan-run>` no longer crash with `invalid_workflow_state`. `_completed_run_for_story` scans sibling journals leniently (existence lookups don't re-validate projection fingerprints), and `finalize-workflow` regenerates `context.md` to the post-completion canonical. Execution reads (`_read`) stay strict, so genuine tampering is still detected.

## [2.21.0] - 2026-08-24

### Added
- **Core-owned lifecycle WorkUnits for every project command** — all 12 `project-*` entry points now run through a versioned Core scheduler with bounded leases, deterministic EvidenceReceipts, durable ExecutionAttempts, command-specific validators, and journaled completion. Plan, Act, Check, Done, Sprint, Init, Hotfix, Design, Clarify, Debug, Release, and PR share one completion authority instead of relying on model prose.
- **Official Codex App Server execution bridge** — `pactkit-codex-work-unit` starts and resumes persisted App Server threads, requests schema-constrained results, retries malformed or out-of-scope receipts without losing workflow state, and supports cross-process `thread/resume`.
- **Resumable Codex capability contract** — deployment manifests and `pactkit doctor` now report the verified `resumable` guarantee independently of weaker project-local hosts, while retaining per-host capability details.

### Changed
- **Act completion is Core-governed** — RED must fail, GREEN must pass, regression/lint/coverage must be accepted, and canonical Story tasks plus the Board projection are completed by an idempotent `validated → governance → completed` finalizer with crash recovery and tamper detection.
- **Explicit side-effect authorization** — commit, push, pull request, tag, publish, release, and Sprint orchestration pause as `await_user` before a model turn unless the exact operation was authorized.
- **Distributed IDs** — removed the sequential `next-id` command; `pactkit generate-id` creates time-prefixed, collision-resistant Story, Hotfix, and Bug IDs without a shared counter.

### Fixed
- **Premature Codex termination** — an agent response can no longer mark a workflow complete; only Core's finish guard and journaled finalizer can return `done`. Artifact drift, lease expiry, malformed model output, and process restarts fail closed into a recoverable retry.
- **Cross-host deployment parity** — all managed command facades consume the same lifecycle contract, OpenCode no longer receives Claude-only skill paths, and Sprint has a serialized Plan → Act → Check → Done fallback where native orchestration is unavailable.

## [2.20.0] - 2026-08-22

### Added
- **Verified resumable Act checkpoints** (STORY-slim-146) — PactKit now persists Story-scoped continuation state with validated Spec, Board, test, regression, and lint evidence. `pactkit continuation status/verify/resume/checkpoint` supports safe cross-process recovery, stale-state detection, terminal completion, fresh-cycle archival, secret/path sanitization, and Story-level locking. All 13 runtime skills and the Classic, OpenCode, Codex, and Copilot deployments share the recovery contract.

### Fixed
- **Adapter-safe command rendering and deployment gates** (STORY-slim-145) — operation-aware prompt rendering preserves PactKit CLI semantics across adapters, rejects lossy command transformations, checks generated prompt integrity before writing, and blocks incompatible Core/adapter versions unless skew is explicitly acknowledged.

## [2.19.0] - 2026-08-17

### Added
- **Spec Dependency Surface** (STORY-slim-143) — every scaffolded Spec now carries a machine-readable `## Dependency Surface` table (`Depends on` / `Provides` / `Touches` / `Conflict risk`). Story dependencies and file-level conflict surface are no longer implicit in the architect's head — they're data.
- **`pactkit spec-graph`** (STORY-slim-143) — deterministic story dependency DAG from all Specs: topological **execution waves** (wave N depends only on waves < N; same-wave stories are parallelizable), a **file-overlap conflict matrix** (same-wave overlaps flagged unsafe-parallel), cycle detection with non-zero exit, and Mermaid output to `docs/architecture/graphs/story_graph.mmd`. Stdlib only (`graphlib`, `fnmatch`), zero new dependencies.
- **Spec linter rules E010/W011** (STORY-slim-143) — dangling `Depends on` references (story ID with no Spec file) are now an Act-blocking ERROR; missing Dependency Surface is a WARNING. Reuses spec_linter's section-parsing helpers (newly public: `strip_code_blocks` / `section_text`).
- **Sprint Wave Mode** (STORY-slim-144) — `/project-sprint` with empty arguments scans the backlog, consumes `pactkit spec-graph --json` (new flag), and runs conflict-free same-wave stories as parallel worktree subagents (cap `sprint.max_parallel`, default 3). Stories with same-wave conflicts or undeclared Touches are serialized safe-by-default. Wave gate: wave N+1 starts only after wave N is fully merged green; fail-fast with no auto-retry; resume by re-running (idempotent). Single-story mode with arguments is byte-for-byte unchanged.
- **Plan playbook Dependency Surface step** (STORY-slim-143) — `/project-plan` Phase 3.2a now fills the table from Phase 1 trace findings, so every new Spec ships scheduling data.

## [2.18.0] - 2026-08-17

### Added
- **Deployment manifest content hashes** (STORY-slim-141) — `write_deploy_manifest` now records a per-file sha256 under a `files` field (skills/commands-as-skills/agents/managed rules/guides; merge-semantics files like `CLAUDE.md` and user configs are structurally excluded). `pactkit doctor` deepens the parity check from component-name lists to content level: hash mismatch or missing-on-disk becomes an explicit `Content drift:` report, so "version stamp says new, content is old" deployments can no longer pass silently. Pre-2.18 manifests degrade to a warning; unreadable files and corrupted `files` fields degrade per SEC-7 and never crash doctor. Manifest keys are POSIX-normalized for cross-platform consistency.
- **Adapter version skew warning in doctor** (STORY-slim-142) — doctor now reads adapter package metadata (`pactkit-opencode` etc.) and warns when an installed adapter lags behind core, with a `pipx inject` upgrade hint. The manifest's version field is core-stamped and could never reveal adapter skew.

### Fixed
- **`deploy(format="all", target=...)` no longer deploys adapters** (STORY-slim-142) — adapter deployers cannot honor `-t` and previously always wrote into real home dirs, which let test-suite or preview `init` calls silently overwrite live deployments (root cause of repeated `~/.config/opencode` stale-content incidents). With an explicit target, adapters are skipped with a printed notice; `target=None` behavior is unchanged.

## [2.17.0] - 2026-08-13

### Added
- **`pactkit done-verify`** (STORY-slim-136) — Mechanical archive-honesty gate for `/project-done`. Verifies requirement→test evidence chains, checkbox↔case-file consistency (with code-span stripping), zero-production-caller components (WARN), and Spec/Board/archive status consistency. Any FAIL blocks archiving and commit (exit 1). Wired into project-done Phase 3 as a mandatory step.
- **`pactkit commit-gate`** (STORY-slim-138, STORY-slim-140) — Pre-commit test gate with skip≠pass transparency (passed/failed/skipped reported separately; skips always listed). Two channels sharing one pipeline: Claude Code PreToolUse hook (auto-installed into `.claude/settings.json` by init/update) and git pre-commit (auto-installed for non-Claude formats). Self-lock protection: gate-internal failures always allow with a loud WARN. Direct commits on main/master/develop force the full unit suite.
- **`pactkit deps check/install`** (STORY-slim-137) — External dependency registry (node/codegraph/gh) with platform-aware guided install. `pactkit init` CLI only reports (CI/air-gap safe); `/project-init` Phase 1.5 asks before installing. `enterprise.no_external` refuses installs.
- **`pactkit schema config`** (STORY-slim-135) — Discoverability report for every pactkit.yaml key: default, effective value, and source file.
- **Deployment parity check in `pactkit doctor`** (STORY-slim-139) — Every deploy writes `.pactkit-deployed.json`; doctor compares per-format manifests against the registry and FormatProfile capability matrix, turning silent deployment drift into explicit `Deployed drift:` reports.

### Changed
- **Schema-driven pactkit.yaml** (STORY-slim-135) — `CONFIG_SCHEMA` is now the single source for defaults, validation, deep-merge behavior, and rendering. Fresh `pactkit init` writes a minimal yaml (stack + developer only) instead of a 94-line default wall; absent keys resolve through defaults. Multi-copy sync keeps `.claude`/`.codex`/`.github`/`.opencode` copies identical (canonical = `.claude` first); doctor reports copy drift.
- **Skill deployment single source** (STORY-slim-139) — `SKILL_MANIFEST` + public `get_skill_manifest()` contract; codex/copilot adapters consume it (restoring pactkit-garden/audit/report which a stale hardcoded list had silently dropped), opencode already conformant.
- **Rule map migration** — `COMMAND_RULES_MAP` keys migrated to the merged `pactkit` rule file; inline embedding no longer duplicates globally-loaded constitution content per command.

### Fixed
- **Codex adapter never touches an existing `config.toml`** — after two wipe incidents (custom TOML writer stringified arrays; parse-failure path rewrote managed-only content), the policy is now create-if-absent only. Existing files stay byte-identical.
- **OpenCode global instructions** — the merge logic no longer strips `rules/pactkit.md` from the always-load layer.
- **`install_git_hook` idempotency** — re-running no longer clobbers chained third-party pre-commit hooks.
- **Config copy precedence incident** — canonical selection uses explicit preference order, not key-count heuristics (an inflated default-wall copy could otherwise overwrite hand-curated config).

## [2.16.1] - 2026-07-23

### Fixed
- **Bedrock VS Code plugin model compatibility** (STORY-slim-134) — Removed `model:` field from all `/project-*` command frontmatter. Claude Code was resolving `model: sonnet/opus` to Anthropic's latest model ID (e.g., `us.anthropic.claude-sonnet-4-5-20250929-v1:0`), bypassing `ANTHROPIC_DEFAULT_SONNET_MODEL` env var in VS Code plugin environments. Commands now inherit the session default model set by the user's provider env vars.

## [2.16.0] - 2026-07-13

### Added
- **`/project-debug` command** (STORY-slim-133) — Hypothesis-driven troubleshooting skill. Structured loop: Symptom → Hypothesize (≤3) → Verify (executable commands) → Narrow → Root Cause. Enforces evidence-gated file access (no aimless reading) and convergence guarantees (escalates to `/project-plan` if stuck after 3 iterations). Uses sonnet model with structured protocol.

## [2.15.2] - 2026-07-02

### Changed
- **Codegraph commands decoupled from prompts** (STORY-slim-132) — Replaced hardcoded codegraph CLI command lists with runtime `codegraph --help` discovery. PactKit no longer needs updates when codegraph changes its command signatures.

### Fixed
- **Act Phase 0.6 board move command** (HOTFIX-slim-132) — Added explicit `board.py move_story` command template to prevent AI from guessing wrong subcommand syntax.
- **Prompt deployer** (HOTFIX-slim-131) — Insert @ references after YAML frontmatter so model: field is parsed correctly.
- **Skill frontmatter** (HOTFIX-slim-130) — Move @ references below YAML frontmatter in project-* skills.

### Refactored
- **Prompt rules** — Moved large rules from @inject to on-demand Read to reduce initial context size.

## [2.15.1] - 2026-06-10

### Added
- **Engineering Concerns guide system** (STORY-slim-128) — On-demand NFR guide loading via trigger index. Plan Phase 2 scans requirement keywords and includes NFR decisions in Spec; Act Phase 1.5 loads matched guides (1-3 max). Initial 13 concerns: concurrency, async, configuration, observability, module-design, database, caching, api-integration, event-driven, resilience, memory-management, code-review-first, component-reuse.
- **6 additional engineering guides** (STORY-slim-129) — error-recovery (retry/backoff/idempotency), data-consistency (transactions/saga/optimistic lock), backwards-compatibility (API versioning/non-breaking migration), performance-antipatterns (N+1/unbounded queries/indexing), graceful-shutdown (SIGTERM/drain/cleanup order), testing-strategy (boundary/mock vs real/isolation). Total: 19 guides.

### Fixed
- **Spec linter** — Accept heading format for Security Scope `SEC-*` entries.
- **CI** — Remove obsolete `.opencode/pactkit.yaml` test.

## [2.15.0] - 2026-06-04

### Added
- **`lint` optional dependency group** — `pip install pactkit[lint]` now includes `ruff>=0.4`. The `all` extra also includes `lint`. Users no longer need to install ruff separately for the lint gate to work.
- **External tools documentation** — README and pactkit.dev installation pages now document recommended external tools (gh, codegraph) with install commands and fallback behavior.

### Fixed
- **CI: tree-sitter tests skip when not installed** — `test_story_slim032`, `test_story_slim033`, `test_story_slim034` now use `pytest.importorskip("tree_sitter")` so they skip gracefully in CI environments without the `visualize` extra.

## [2.14.2] - 2026-06-01

### Added
- **Managed-block update for project CLAUDE.md** (STORY-slim-127) — `pactkit update` now uses `<!-- pactkit:start -->` / `<!-- pactkit:end -->` markers. User content outside the managed block is preserved across updates. Supports four migration paths: fresh install, existing markers, legacy PactKit template, and user-modified files.
- **Codegraph sync enforcement via code** (STORY-slim-126) — `pactkit visualize --lazy` and `pactkit sync` now run `codegraph sync` automatically when `.codegraph/` exists. Removed prompt-based instructions that relied on AI compliance.
- **Codegraph priority in generated CLAUDE.md** — When `.codegraph/` exists, the generated project CLAUDE.md includes a "Code Intelligence" section instructing AI to prefer codegraph over grep/find.

### Changed
- **MCP strategy trimmed to Context7 + Memory** — Removed Playwright, Chrome DevTools, Draw.io, and shadcn from MCP rules and recommendations. These remain as conditional no-ops in command prompts but are no longer actively promoted.
- **Config backfill removed** — `pactkit update` no longer backfills default sections into `pactkit.yaml`. Absent keys now mean "accept default", keeping config files minimal.

### Fixed
- **Stale rule warnings** — Removed obsolete rule names from `.opencode/pactkit.yaml` that caused "Unknown rule" warnings on every `pactkit update`.

## [2.14.1] - 2026-05-28

### Fixed
- **Codegraph sync missing from project-done and project-hotfix** (HOTFIX-slim-127) — STORY-slim-124 added `codegraph sync` to project-act but missed project-done (Phase 2) and project-hotfix. Workflows bypassing project-act left the codegraph index stale. Fixed in source templates (`commands.py`, `workflows.py`); next `pactkit init` deploy propagates the fix to all users.

## [2.14.0] - 2026-05-26

### Added
- **Codegraph integration** (STORY-slim-124) — `pactkit query` now reads from `.codegraph/codegraph.db` (generated by `@colbymchenry/codegraph`) when `visualize.graph_provider: codegraph` is configured. Provides 2.6x more edges than pactkit's own suffix-match resolution (6580 vs 2483 in real projects), with qualified names, line numbers, and type-aware resolution.
- **Auto-init codegraph** — When `graph_provider: codegraph` is set and `.codegraph/codegraph.db` is missing, `pactkit query` auto-runs `codegraph init -i` if the CLI is on PATH. Plan/Act phases also auto-setup codegraph when detected.
- **Graph Query Protocol dual-mode** — PDCA commands now support two modes: Codegraph Mode (`pactkit query` + codegraph CLI + MCP tools) and Grep Mode (default fallback on `.mmd` files).

### Removed
- **`_write_sqlite_db()`** — Pactkit no longer generates its own `call_graph.db`. The upstream codegraph tool produces a superior graph with tree-sitter + import-aware resolution.
- **`visualize.sqlite_output` config** — Replaced by `visualize.graph_provider: codegraph`. Existing configs should migrate.

### Changed
- **`pactkit query`** — Now reads `.codegraph/codegraph.db` (codegraph schema with hash IDs, JOIN edges+nodes) instead of pactkit's own `call_graph.db`.
- **PDCA prompts updated** — All references to `call_graph.db` / "SQLite Mode" removed from Plan, Act, Check, Done, Hotfix, and Trace skills. Impact analysis uses `pactkit query --callers` (codegraph) or grep `.mmd` (default).

## [2.13.0] - 2026-05-25

### Added
- **Call graph SQLite output** (STORY-slim-121) — `pactkit visualize --mode call` now optionally writes `call_graph.db` alongside the existing `.mmd` file. Enable via `visualize.sqlite_output: true` in `pactkit.yaml`. Atomic write (tmp+rename), zero new dependencies (`sqlite3` stdlib).
- **`pactkit query` CLI** (STORY-slim-121) — New subcommand for structured call graph queries: `--callers <func>` (fan-in), `--callees <func>` (fan-out), `--chain <func> [--down]` (transitive upstream/downstream via recursive CTE). Reads from `call_graph.db`; exits with helpful message when db is missing.
- **Graph Query Protocol upgrade** (STORY-slim-121) — `SKILL_VISUALIZE_MD` now routes to `pactkit query` as primary path when `call_graph.db` exists, with grep as fallback for mmd-only projects.
- **Enhanced Python call graph coverage** (STORY-slim-119) — `_extract_calls` now captures non-self attribute calls (`engine.run()`), function references in list/tuple/keyword/assign contexts, and nested functions via `ast.walk` + parent map. Edge count on medium-large projects: 1,360 → 3,764 (+177%).
- **Test and script scanning in call graph** (STORY-slim-120) — `visualize --mode call` now scans `tests/`, `scripts/`, and `alembic/` directories in addition to `src/`. Locality-based `_resolve_callee` prefers same-file/same-package candidates when multiple matches exist.
- **`pactkit interface-summary` CLI** (STORY-slim-113) — AST-based interface extraction that physically outputs only signatures, types, and docstrings. Enforces "Code Enforces, Prompt Instructs" for Act Phase 1 layered loading — AI receives truncated content by design.
- **Journey Sync in Act Phase 4** (STORY-slim-114) — Conditional step that updates `docs/e2e/journey.md` when a Story modifies journey-relevant steps. Closes the create→consume→update lifecycle gap.
- **Journey Segment in Plan Phase 3.2a** (STORY-slim-114) — Conditional Spec annotation that links Stories to journey steps, enabling Act Phase 4 auto-detection.

## [2.12.0] - 2026-05-06

### Changed
- **Rules architecture refactor** (STORY-slim-112) — Merged 6 global core rules into single `pactkit.md`; on-demand rules renumbered 01-06 and moved to `~/.claude/skills/_rules/`. Reduces context window usage by ~60% per conversation.
- **Auto-deploy on version mismatch** — After `pipx upgrade pactkit`, the next CLI command auto-syncs deployed files without requiring explicit `pactkit init`.

### Fixed
- **Hardcoded paths in deployer** — `_build_command_rules_header()` now uses `FormatProfile.rules_dir` / `skills_dir` instead of hardcoded `~/.claude/` paths.
- **Stale filename references** — Updated cross-references in visualize.py, commands.py, lazy_visualize.py, and test files to match new rule filenames.

## [2.11.0] - 2026-04-25

### Added
- **Lateral Scan** (STORY-slim-106) — Plan Phase 1 now scans for duplicate patterns before writing Specs. If overlap > 30% with existing implementations, Spec must include `R0: Extract shared abstraction` or declare tech debt accepted. Removed dead hooks code from rules.
- **DEFERRED comment mechanism** (STORY-slim-105) — When skipping a SHOULD requirement, code must include `# DEFERRED(SHOULD): R{N} — reason` comment. Coverage table output added to Check phase for tracking deferred items.

### Fixed
- **Residual pactkit.yaml version operations** (HOTFIX-slim-107) — Removed `update_version()` function and CLI subcommand from board.py, plus all stale references in prompts, agents, and skills docs. Version is now exclusively managed in pyproject.toml + __init__.py with deploy marker at ~/.claude/.pactkit-version.
- **CI tree-sitter deps** — Install tree-sitter optional dependencies in CI workflow to prevent import failures.

## [2.10.6] - 2026-04-22

### Fixed
- **L3 SHOULD semantics** (STORY-slim-104) — Signal Strength Convention L3 Recommended changed from "Violation = warning, non-blocking" to "Default required — skip only with stated reason" (RFC 2119). Added clarification bullet that SHOULD is not optional. Prevents AI from systematically deferring SHOULD tasks.

## [2.10.5] - 2026-04-21

### Added
- **Solution Design Protocol** (STORY-slim-101) — New rule `12-solution-design.md` requires capability delta assessment before implementation. Prevents framework blindness, project blindness, and hardcoded coupling. Includes Implementation Constraints (no magic values, OCP, SRP, dependency direction). Integrated into Plan Phase 1 and Act Phase 1.

### Changed
- **Global version tracking** (STORY-slim-102) — Version tracking moved from project-level `pactkit.yaml` to global `~/.claude/.pactkit-version` marker. Eliminates cross-project desync when PactKit is upgraded. `auto_merge_config_file()` now removes stale `version` field from existing project yamls.

## [2.10.4] - 2026-04-20

### Added
- **Hotfix Impact Check** (STORY-slim-100) — `/project-hotfix` now includes Phase 0.5 that reads existing `.mmd` call graph files before fixing. Warns when target function has 3+ callers. Advisory (L3), non-blocking, gracefully skips when no graphs exist.

## [2.10.3] - 2026-04-20

### Fixed
- **Protected parent dirs in `pactkit clean`** — `rglob("dist")` was matching `node_modules/*/dist`, destroying npm dependency internals. Added `_inside_protected()` guard for `node_modules/` and `.git/`; explicit path patterns (e.g., `node_modules/.cache`) now use direct matching instead of rglob.

## [2.10.2] - 2026-04-20

### Added
- **PDCA Nudge Protocol** (STORY-slim-098) — AI proactively recommends PDCA commands when free conversation yields actionable conclusions. Trigger matrix maps signals to commands; suppression rules prevent noise.

### Fixed
- **Shared Protocols Context.md reference** (STORY-slim-099) — Added missing `Act Phase 4` to the Context.md Canonical Format "Referenced by" line. Ensures context.md reflects Act progress for session continuity.
- **Semantic version comparison** (HOTFIX-slim-099) — Version mismatch warning now uses tuple comparison instead of string equality, giving correct upgrade/downgrade direction.

## [2.10.1] - 2026-04-16

### Added
- **Dual-dimension Harness Audit** (STORY-slim-097) — Audit now scores two dimensions: Config (project + global `~/.claude/` config, 50pts) and Code (tests, lint, complexity, git hygiene, 50pts). Score went from 52 to 97/100 for PactKit itself. JSON output includes `dimensions` breakdown field.
- **Unified HTML Report Dashboard** (STORY-slim-094) — Single `report.html` with tab switching, D3 force-directed graph, harness score ring, layer bars, and hotspot panel. Self-contained offline HTML with inline D3.js.

### Fixed
- **Focus call graph empty output** (STORY-slim-095) — Fixed focus resolution to use `LANG_PROFILES[stack].source_dirs` instead of hardcoded `src/` prefix. Added subdirectory and single-root-module fallback.
- **Report --all tab overload** (HOTFIX-slim-096) — Filtered unified dashboard to core PDCA graphs only (code_graph, class_graph, call_graph, system_design). Reduced from 9 tabs to 4.
- **Mermaid `<br/>` tag rendering** (HOTFIX-slim-096) — Strip Mermaid `<br/>` tags from node labels before HTML escape, preventing `&lt;br/&gt;` raw text in SVG.

## [2.9.13] - 2026-04-15

### Fixed
- **Slim core dependencies** (STORY-slim-088) — Moved adapter packages (`pactkit-opencode`, `pactkit-codex`) and tree-sitter bindings to `[project.optional-dependencies]`. Core `pip install pactkit` now only requires `pyyaml`. Install extras with `pip install pactkit[all]`, `pactkit[visualize]`, `pactkit[opencode]`, or `pactkit[codex]`.
- **Spec-lint CLI fallback** (STORY-slim-088) — Playbooks now include `python3 -m pactkit spec-lint` fallback for environments where `pactkit` is not on `$PATH`, preventing P.A.C.T. violation (AI "manual lint" replacing deterministic code validation).
- **Board add_story signature** (STORY-slim-088) — Plan playbook Phase 3.3 now shows complete `add_story` invocation with required ID, title, and tasks arguments.

## [2.9.12] - 2026-04-01

### Added
- **Copilot deployer adapter** (STORY-slim-083) — `pactkit-copilot` adapter package registered via entry_points. `pactkit update --format copilot` deploys skills, commands, agents, and `copilot-instructions.md` to `.github/`.
- **OCP-compliant rules header dispatch** (STORY-slim-083 R6) — `_build_command_rules_header()` dispatches on `profile.rules_import_style` (`@import`/`inline`/`instructions`) instead of hardcoded profile name checks. New adapters get correct rule injection automatically.
- **Multi-stack auto-detection** (STORY-slim-080) — `pactkit init` auto-detects multiple stacks and writes `stack: [python, typescript]` list syntax to `pactkit.yaml`. `pactkit visualize` supports stack list.
- **Two-tier module graph** (STORY-slim-081) — `visualize --mode module` generates dimension-based subgraphs (Code/PDCA/Service/Frontend Topology).
- **Prompt template sync** (STORY-slim-082) — Canonical prompt templates rendered consistently across all deployer formats.

### Fixed
- **OpenCode `rules_import_style`** — Corrected from `"instructions"` to `"inline"` to match actual behavior (commands inline rule content).

## [2.9.11] - 2026-04-01

### Fixed
- **Rules template variables** — `_deploy_rules()` now renders `{PROJECT_CONFIG_DIR}` and other template variables via `_render_prompt()`. Previously rules were deployed with raw template strings, causing unresolved `{PROJECT_CONFIG_DIR}` in Codex/OpenCode deployments.

## [2.9.10] - 2026-04-01

### Fixed
- **Skill script `__future__` import** — `load_script()` now hoists `from __future__ import annotations` above `_SHARED_HEADER`, fixing SyntaxError in deployed `spec_linter.py`. Added `# === SCRIPT BODY ===` marker to `spec_linter.py`.
- **Lessons table auto-repair** — `append_lesson()` now calls `_repair_table_structure()` before appending, fixing: missing header, wrong header format, data rows before header, stray text in table area.

## [2.9.9] - 2026-04-01

### Added
- **GitHub Copilot adapter support** — New `copilot` FormatProfile in `profiles.py`. `pactkit init --format copilot` deploys to project `.github/` directory.
- **Dynamic `--format` CLI choices** — `init`, `update`, `upgrade` commands now derive `--format` choices from `VALID_FORMATS` instead of hardcoded list. Adding a new format profile auto-exposes it in CLI.

### Fixed
- **Excluded command stripping** — `strip_excluded_command_references()` in `DeployerBase` now strips `/project-sprint` references from all rendered prompts for formats that exclude it (Copilot, Codex, OpenCode).

## [2.9.4] - 2026-03-31

### Fixed
- **Init playbook DIP violation** (STORY-slim-074) — Eliminated `DETECTED_ENV` runtime IDE detection; all hardcoded paths replaced with template variables (`{FORMAT_NAME}`, `{PROJECT_CONFIG_DIR}`, etc.). Adding a new IDE format now requires zero playbook changes.
- **Full DIP audit** — Fixed hardcoded IDE paths in doctor skill, core-protocol rule, and done command.
- **tree-sitter promoted to core dependency** — No longer optional; CI install updated to include `tree-sitter-go`, `tree-sitter-java`, `tree-sitter-typescript`.
- **`--focus` scan optimization** — `_scan_files` now scans only the focused subdirectory, not the full project root. `pactkit visualize --focus` without `--mode` now correctly passes focus through.
- **SCAN_EXCLUDES expanded** — From 13 to 30+ entries covering Go (`vendor`), Java (`target`, `.gradle`, `.mvn`), Node (`.next`, `.nuxt`, `.turbo`), IDE (`.idea`, `.vscode`), VCS (`.svn`, `.hg`), and more.
- **Codex pactkit.yaml candidates** — 3 functions in `visualize.py` now include `.codex/pactkit.yaml` in search paths.
- **Topology markers** — `_TOPOLOGY_MARKERS` and `PdcaParser.markers` now include all 3 IDE format directories.

## [2.9.3] - 2026-03-31

### Added
- **Multi-language call chain fix** (STORY-slim-069) — Dispatch hint comment parsing (`pactkit-trace: dispatches_to`) and inheritance edge linking extended from Python-only to Go (struct embedding), Java (extends/implements), and TypeScript (class extends) tree-sitter analyzers.
- **CLI visualize args exposed** (HOTFIX-slim-070) — `--entry`, `--focus`, `--reverse`, `--depth`, `--max-nodes` now reachable from `pactkit visualize` CLI.

### Fixed
- **4 call chain断链** (STORY-slim-068) — dict.update scan collision, dynamic dispatch hints, abstract method orphan nodes, cross-package stub edges.
- **CI install command** — Fallback from `.[multilang]` to `.[dev]` in generated pactkit.yml.

## [2.9.2] - 2026-03-30

### Fixed
- **FormatProfile.excluded_commands** — `project-sprint` excluded for OpenCode/Codex (requires subagent team, Claude Code only). Doctor `check_config_drift` now respects format-level exclusions.
- **Redundant pactkit.yaml component lists** — Removed explicit agents/commands/skills/rules lists from `.opencode/pactkit.yaml` (absence = deploy all).
- **Orphaned spec cleanup** — Removed 7 pre-developer-prefix spec files that were already archived under old IDs.

## [2.9.1] - 2026-03-30

### Added
- **Topology-aware trace** (STORY-slim-066) — ApiCallParser (tree-sitter-typescript) and AgentParser (LangGraph/YAML/MCP) for multi-topology code tracing. Plan/Act phases now include topology gate.

### Fixed
- **Monorepo subdirectory detection** — TopologyParser.detect() now scans immediate subdirectories, fixing false negatives for monorepo layouts (e.g., `web/package.json`).
- **Doctor false drift warnings** — `check_config_drift()` now searches global deploy directories (`~/.claude/`, `~/.config/opencode/`, `~/.codex/`) instead of only project-local paths.
- **Canonical lessons.md header** — Init Phase 5 now enforces `| Date | Lesson | Context |` table header, preventing AI-invented column names like `| Source |`.

## [2.9.0] - 2026-03-28

### Added
- **`pactkit init` deploys all IDEs by default** — `--format all` is now the CLI default, deploying Claude Code + OpenCode + Codex configs in one shot. No need to specify `--format` per IDE. Packaging modes (plugin, marketplace) excluded from "all".

### Fixed
- **Entry_point deployer circular import** — Lazy-load entry_point deployers to fix `ValueError` when running `pactkit init` via pipx. Module-level `ep.load()` caused circular import between deployer.py and adapter packages.

## [2.8.0] - 2026-03-27

### Added
- **3-IDE default install** — `pip install pactkit` now installs all three IDE adapters (Claude Code + OpenCode + Codex) out of the box.

### Fixed
- **OpenCode command architecture** — Reverted OpenCode from skills-only back to `commands/` + `skills/` dual architecture. OpenCode auto-discovers commands from `commands/*.md` (invoked via `/project-plan`), while embedded skills in `skills/` are loaded by AI agent on demand. `opencode.json` command entries now only contain model routing (no `template` field — it was incorrectly treated as file path, but is actually inline text).
- **Spec version confusion** — `/project-plan` Phase 3.2a no longer reads version from `pactkit.yaml` (PactKit toolkit version). Now explicitly reads from project's package manifest (`pyproject.toml`, `package.json`, `Cargo.toml`).
- **OpenCode path isolation** — All deployed OpenCode files reference `~/.config/opencode/` paths, CLI commands replaced with `python3 ~/.config/opencode/skills/*/scripts/*.py` invocations.
- **pactkit.yaml simplification** — Removed redundant component lists (agents/commands/skills/rules) from yaml template. Absence = deploy all from `VALID_*` sets. `pactkit doctor` drift check skips absent keys.

### Changed
- **Cross-IDE command architecture**:
  - Claude Code: skills-only (`skills/project-*/SKILL.md`), prefix `/`
  - OpenCode: commands + skills (`commands/project-*.md` + `skills/pactkit-*/SKILL.md`), prefix `/`
  - Codex: skills-only (`skills/project-*/SKILL.md`), prefix `$`

## [2.7.0] - 2026-03-27

### Added
- **Commands → Skills Migration** (STORY-slim-063) — 11 PDCA commands now deploy as `skills/{name}/SKILL.md` subdirectories instead of flat `commands/{name}.md` files for Claude Code format. `VALID_SKILLS` expanded from 10 to 21 entries (10 embedded + 11 commands).
- **Legacy Command Cleanup** — `_cleanup_legacy_commands()` auto-removes old `project-*.md` from `commands/` on upgrade, preserving non-PactKit files.
- **Codex FormatProfile** (STORY-slim-060) — Re-added `codex` profile to core for thin adapter pattern support (`pactkit-codex` package).

### Fixed
- **board.py update_task** (HOTFIX-slim-061) — `update_task` now recognizes bullet-format Done entries (`- **STORY-xxx**:`), not just heading format.
- **visualize --lazy focus** (HOTFIX-slim-062) — Removed hardcoded `--focus cli` refresh; added stem matching for focus target resolution.

### Changed
- **Deploy summary** — Output now shows unified `Skills (embedded + commands)` count instead of separate Commands/Skills lines.
- **Cross-format isolation** — OpenCode and Codex profiles unaffected; commands still deploy as flat `.md` files for non-classic formats.

## [2.6.1] - 2026-03-26

### Fixed
- **OpenCode backward compatibility** — `pactkit-opencode` added as core dependency so `pip install pactkit` automatically includes OpenCode deployment support. Users upgrading from 2.5.0 no longer lose `--format opencode`.
- **Version sync** — `pactkit-opencode` version aligned to 2.6.0 to match core versioning.

## [2.6.0] - 2026-03-26

### Added
- **DeployerProtocol & DeployerBase** (STORY-slim-057) — Extracted deployer interface (`typing.Protocol`) and shared base class with registry pattern (`register_deployer()`, `get_deployer()`), enabling adapter-based plugin architecture.
- **pactkit-opencode Adapter Package** (STORY-slim-058) — Extracted all 8 OpenCode-specific functions into standalone `pactkit-opencode` package with `entry_points`-based auto-registration. `pip install pactkit-opencode` activates OpenCode format automatically.
- **Entry Point Auto-Discovery** — `_load_entry_point_deployers()` scans `pactkit.deployers` entry_point group at import time for zero-config adapter registration.

### Removed
- **Codex Profile** (STORY-slim-059) — Removed dead `codex` FormatProfile, YAML candidates, and all codex references from source. VALID_FORMATS auto-shrinks via `FORMAT_PROFILES.keys()`.
- **OpenCode Functions from Core** — 8 OpenCode-specific functions (~300 lines) moved to `pactkit-opencode` adapter. `deployer.py` reduced from 1754 to 1448 lines (-17%).

### Changed
- **deployer.py Dispatch** — `deploy()` now dispatches via `_DEPLOYER_REGISTRY` instead of if/elif chain. New formats only need to call `register_deployer()`.
- **Architecture Principles** — Updated rule templates to reflect adapter pattern (class-based deployers, no codex references).

## [2.5.0] - 2026-03-26

### Added
- **E2E CLI Coverage 100%** (STORY-slim-056) — 60 subprocess-based E2E tests covering all 25 CLI subcommands, including parametrized `--help` consistency check, error path validation, and Unicode project path support.
- **`__main__.py`** — `python -m pactkit` now works as an alternative to the `pactkit` entry point.

### Fixed
- **Mermaid Quote Injection** (STORY-slim-053 R1) — File/function names containing `"` no longer break `.mmd` graph rendering; escaped via `#quot;` HTML entity at 4 label sites.
- **O(N×E) Callee Resolution** (STORY-slim-053 R2) — `_resolve_callee()` now uses a pre-built `suffix_index` dict for O(1) lookup instead of linear scan.
- **Module Index Collision** (STORY-slim-053 R3) — `module_index` changed from `dict[str, Path]` to `dict[str, list[Path]]` with `_best_match()` same-package preference, fixing silent node loss for same-name files in different directories.
- **Focus Substring False Positives** (STORY-slim-053 R4) — `--focus auth.py` no longer matches `oauth.py`; changed to exact path-tail matching with `_extract_node_id()` set lookup.
- **BFS O(N²) Pop** (STORY-slim-053 R5) — All 4 BFS sites now use `collections.deque.popleft()` instead of `list.pop(0)`.
- **`_rewrite_yaml` Non-Atomic Write** (STORY-slim-054 R1) — `config.py` now uses tmp+rename pattern, preventing `pactkit.yaml` corruption on crash/disk-full.
- **`_deploy_ci` Dict Mutation** (STORY-slim-054 R2) — Changed `.pop("_ghe_override")` to `.get()`, preventing caller dict mutation across multi-call scenarios.
- **`atomic_write` .tmp Residual** (STORY-slim-054 R3) — Added try/except cleanup so `.tmp` files are removed on `os.replace()` failure.
- **Visualize Non-Atomic .mmd Writes** (STORY-slim-055 R1) — All 4 `.mmd` output sites now use `_atomic_mmd_write()` (tmp+rename).
- **Deployer Bare `read_text()`** (STORY-slim-055 R2) — 3 sites in `deployer.py` now specify `encoding='utf-8'` for Windows compatibility.
- **Large File OOM** (STORY-slim-055 R3) — Added `MAX_FILE_BYTES=1MB` guard to `PythonAnalyzer` and `_build_class_graph()`, skipping auto-generated mega-files.
- **Sprint Redundant Operations** (STORY-slim-050) — Eliminated duplicate visualize/clean/context runs in sprint orchestration.
- **Skill Script Robustness** (STORY-slim-051, 052) — Hardened board.py, scaffold.py, spec_linter.py, visualize.py with encoding, error handling, and call-chain fixes.

## [2.4.1] - 2026-03-26

### Fixed
- **CI Template Override** (HOTFIX-slim-051) — `_build_github_workflow()` now reads `ci.install_cmd` from `pactkit.yaml` before falling back to `CI_PROFILES` default, preventing `pactkit update` from reverting custom install commands.
- **Board ITEM_ID_RE** (HOTFIX-slim-052) — Regex now supports developer-prefixed IDs (`HOTFIX-slim-052`, `STORY-alice-001`), matching the pattern already used by `backfill.py` and `doctor.py`.

### Added
- **Board `move_story` Command** (HOTFIX-slim-052) — New `board.py move_story <ID> <target>` CLI subcommand moves stories between Backlog/In Progress/Done sections regardless of checkbox state.
- **Automated PyPI Publish** — New `publish.yml` GitHub Actions workflow triggers on `v*` tags; runs full test matrix (Python 3.10-3.13) then publishes via PyPI trusted publisher (OIDC).

### Changed
- **Closed-Source Migration** — Source repo moved to `pactkit/pactkit-src` (private); public entry point at `pactkit/pactkit-public` (README, issues, install guide). PyPI distribution unchanged.

## [2.4.0] - 2026-03-25

### Added
- **Multi-Architecture Topology System** (STORY-slim-039~048) — 10 stories implementing a complete topology analysis framework:
  - **TopologyParser ABC** — Abstract base class with `detect()` + `parse()` and zero-config auto-detection via `_TOPOLOGY_MARKERS`
  - **PdcaParser** — Refactored Epic 1 logic into TopologyParser; added PDCA sequence edges (Plan→Act→Check→Done dashed arrows)
  - **ServiceParser** — Parses `docker-compose.yml`, `openapi.yaml`, `*.proto`; extracts service→api→service dependency graph with MQ topic support
  - **FrontendParser** — Parses Next.js (App/Pages Router), Vue Router routes; extracts page→component→hook→store dependency chain
  - **Cross-topology Impact** — `reverse_reach()` works across all topologies; `regression_workflow_impact()` detects service/hook/store changes
  - **Unified Layered Graph** — `build_unified_graph()` merges code + topology dimensions with bridge edges; `to_mermaid()` renders dimension-based subgraphs
  - **MAX_WORKFLOW_NODES=500** — Performance ceiling for unified graph node count

### Fixed
- **detect_topology() DRY fix** — Now delegates to parser's own `detect()` method first, falling back to `_TOPOLOGY_MARKERS` for unregistered topologies only. Fixes empty workflow graph on pactkit's own project.
- **pyproject.toml metadata** — Moved `authors/keywords/classifiers` from `[project.optional-dependencies]` back to `[project]` (caused CI hatchling validation failure)
- **CI multilang deps** — Both CI workflows now install `[multilang]` extras for tree-sitter test coverage
- **Spec/PRD consistency** (HOTFIX-slim-049) — Fixed 040 AC1 wording, 042 markers, PRD database/reads_db removal, PRD roadmap checkboxes

## [2.3.6] - 2026-03-24

### Fixed
- **Issue Sync Substring Matching** (STORY-slim-027 R1) — `issue_sync.py` now uses word-boundary regex instead of `in` substring check, preventing `STORY-1` from matching `STORY-10`.
- **E007 Per-Subsection GWT Check** (R3) — Spec linter E007 now validates Given/When/Then keywords per AC subsection instead of flat-scanning the entire Acceptance Criteria section. Uses raw text (with code fences) to avoid false positives on specs wrapping Gherkin in ` ```gherkin ` blocks.
- **W008 Scaffold Placeholder Detection** (R4) — New warning W008 fires when `## Background` or `## Target Call Chain` still contains default scaffold placeholder text.
- **Schema-Linter Alignment** (R2/R10) — `## Security Scope` moved from OPTIONAL to REQUIRED in `schemas.py` to match E009 enforcement; `## Non-Goals` added to OPTIONAL.
- **RFC Pattern Consistency** (R11) — Spec linter fallback RFC pattern now derived from `SPEC_RFC_KEYWORDS` tuple instead of a separate hardcoded regex.
- **Scaffold Skill Path** (R8) — `scaffold.py` usage hint now uses resolved `root` path instead of hardcoded `~/.claude/skills/`.

### Changed
- **Design Prompt** (R5) — Phase 3 now includes `pactkit sec-scope` step after filling each Spec.
- **Act Prompt** (R6/R7) — Phase 0.6 adds "Move to In Progress" board step; Phase 3 adds lint gate before regression.

## [2.3.5] - 2026-03-23

### Fixed
- **W007 RFC 2119 Detection** — W007 now detects all RFC 2119 keywords (MUST, SHOULD, MAY, SHALL, REQUIRED, RECOMMENDED, OPTIONAL) using canonical `SPEC_RFC_KEYWORDS` from schemas.py, instead of hardcoding only SHOULD.

## [2.3.4] - 2026-03-23

### Added
- **Spec Lint W007 — Req-AC Coverage** (STORY-slim-024) — New warning rule fires when `### R{N}:` requirements are not referenced by any `### AC{M}:` body. Helps catch SHOULD requirements that get overlooked. Message includes `(SHOULD)` indicator for unreferenced SHOULD requirements.

### Fixed
- **E2E Config Fields** — `api_spec` and `compose_file` now included in `generate_default_yaml()` output (were commented out, breaking roundtrip tests).
- **Test Fixtures** — Updated test fixtures to include `e2e` section after HOTFIX-slim-025 added new fields.

## [2.3.3] - 2026-03-23

### Added
- **Auto Version Sync** (STORY-slim-023) — `pactkit update --if-needed` compares `pactkit.yaml` version vs installed `__version__`. If match, skips redeploy; if mismatch, proceeds with full deploy. Core Protocol prompt updated to run this at session start for zero-friction upgrades.

### Fixed
- **Guard Version Mismatch Detection** (HOTFIX-slim-024) — `pactkit guard` now checks version mismatch and prints warning with suggestion to run `pactkit update`. Also adds `e2e` to `_BACKFILL_KEYS` so new config section is auto-added during update.

## [2.3.2] - 2026-03-23

### Added
- **E2E Testing Framework** (STORY-slim-022) — Config-driven E2E strategy in `pactkit.yaml` (`e2e.type`: none/cli/frontend/backend/fullstack). `/project-check` Phase 4 rewritten from hardcoded Strategy A/B to config-driven table. `env_file` field (default `.env.test`) for test credential isolation. Non-blocking by default (`e2e.blocking: false`).

### Fixed
- **Visualize CLI --mode** (HOTFIX-slim-023) — `pactkit visualize --mode class/call` previously failed with "unrecognized arguments". Added `--mode` parameter and wired non-lazy mode to execute graphs directly.
- **Board Archive Section Headers** (HOTFIX-slim-021) — `archive_stories()` now preserves `## 🔄 In Progress` and `## ✅ Done` section headers when archiving removes all stories from a section.

## [2.3.1] - 2026-03-23

### Fixed
- **Plan Phase 3.2 Stall** (STORY-slim-019) — Split monolithic Spec-writing phase into 4 sub-steps (3.2a Skeleton, 3.2b Acceptance Criteria, 3.2c Security Scope, 3.2d Spec Lint) with output checkpoints between each, eliminating AI buffering stall on large Spec generation.
- **Explore Subagent Stall** (STORY-slim-020) — Added Bounded Delegation template to Plan Phase 1 (target/scope/limit/output constraints for Explore subagents), reduced `code-explorer` maxTurns from 50 to 15, and added scope-limiting instructions to prevent unbounded codebase exploration.
- **CI Workflow** — Reverted `actions/checkout` and `actions/setup-python` from v6 back to v4/v5 for CI stability after Dependabot upgrades caused failures.

## [2.3.0] - 2026-03-22

### Added
- **Deterministic CLI Subcommands** (STORY-slim-014) — Migrated 7 Done-phase operations from prompt-delegated to Python CLI: `clean`, `regression`, `context`, `sec-scope`, `guard`, `next-id`, `visualize --lazy`.
- **Doctor, Backfill-Release, Issue-Sync CLI** (STORY-slim-015) — `pactkit doctor` diagnoses project health (HLD drift, board structure, config completeness). `pactkit backfill-release` replaces `Release: TBD` in completed specs. `pactkit issue-sync` handles GitHub issue lifecycle for BUG/HOTFIX items.
- **Test-Map and Lint CLI** (STORY-slim-016) — `pactkit test-map` maps changed source files to test files via `LANG_PROFILES.test_map_pattern`. `pactkit lint` runs stack-aware lint with auto-fix and blocking modes from `pactkit.yaml`.
- **Lesson-Append, Invariants-Refresh, Coverage-Gate CLI** (STORY-slim-017) — `pactkit lesson-append` checks specificity (file/function reference) and dedup (Jaccard < 0.5) before appending. `pactkit invariants-refresh` updates test count invariant. `pactkit coverage-gate` enforces 3-tier coverage thresholds (80/50/block).
- **Systemic Cross-Flow Guards** (STORY-slim-018) — 4 guard test suites: R1 prompt-CLI cross-reference validation, R2 canonical `LANG_PROFILE_REQUIRED_KEYS` SSoT in `schemas.py`, R3 Spec Status lifecycle (`spec-status` CLI + W006 lint rule), R4 declarative cross-flow coverage matrix (12 subcommands × prompt keys).
- **Spec Status CLI** — `pactkit spec-status <spec> <status>` programmatically updates `| Status |` field in spec files. W006 lint rule flags invalid status values.

### Fixed
- **Cross-Flow Integrity** (BUG-slim-003 through BUG-slim-006) — 4 rounds of systematic audits fixed 25+ gaps: dead CLI subcommands with zero prompt references, argparser flags without `deploy()` parity, `visualize --lazy` not calling actual function, double `python3` prefix in HOTFIX_PROMPT, unused LANG_PROFILES keys removed.
- **SSoT Violations** — `backfill.py` imports `BOARD_SECTION_DONE` from schemas (was hardcoded regex). `lessons.py` uses `LESSONS_ROW_FORMAT` from schemas. 5 test files import `LANG_PROFILE_REQUIRED_KEYS` instead of hardcoding key sets.
- **Prompt Cognitive Overload** (STORY-slim-013) — Reduced redundancy across PDCA command prompts.
- **Rules-Commands Collision** (BUG-slim-002) — Resolved instruction conflicts between rules and command playbooks.
- **Draw Skill Stuck** — Added concrete templates to `pactkit-draw` to prevent empty-output behavior.

### Changed
- `SPEC_VALID_STATUSES` and `LANG_PROFILE_REQUIRED_KEYS` canonicalized in `schemas.py` as single source of truth.
- Sprint board required sections enforced: `## 📋 Backlog`, `## 🔄 In Progress`, `## ✅ Done`.
- BUG-017/BUG-029 spec Status fields corrected to valid values per `SPEC_VALID_STATUSES`.

## [2.2.0] - 2026-03-20

### Added
- **Context-Aware Rule Loading** (STORY-slim-011) — `COMMAND_RULES_MAP` maps each of 11 commands to only the rules it needs, reducing per-command token usage by 20-83%. Classic format uses `@import` injection; OpenCode format embeds rule content inline. Credential safety rule (`09`) is force-injected into every command regardless of configuration.
- **Stack-Aware CI Pipeline Generation** (STORY-slim-012) — `CI_PROFILES` in `workflows.py` supports Python, Node.js, Go, and Java stacks with correct setup actions, install commands, and test runners. New `pactkit.yaml` CI config fields: `runner`, `language_version`, `github_host`, `actions_ref`.
- **GitHub Enterprise (GHE) Support** — Explicit `ci.github_host` configuration for GHE Server environments, with `ci.actions_ref` prefix replacement for custom action mirrors. Auto-detection fallback via `_detect_ghe()`.
- **OpenCode CI Parity** — `_deploy_opencode()` now calls `_deploy_ci()`, ensuring CI pipeline files are generated regardless of deployment format.
- **CI Status Feedback** — `/project-done` Phase 4 now includes optional CI status check via `gh run list` after push (non-blocking).
- **GitLab CI Stack-Aware** — GitLab CI templates now use correct Docker images and commands per stack (e.g., `node:20` + `npm ci` for Node projects).

### Changed
- `_deploy_ci()` refactored from hardcoded Python-only templates to parameterized builders (`_build_github_workflow()`, `_build_gitlab_ci()`).
- `generate_default_yaml()` now outputs commented CI configuration fields (`runner`, `language_version`, `github_host`, `actions_ref`) for user discoverability.
- CLAUDE.md no longer contains global rule `@import` directives — rules are now injected at command level.
- OpenCode `opencode.json` instructions reduced to only `09-credential-safety.md` — other rules injected per-command.

## [2.1.1] - 2026-03-18

### Added
- **Lazy Rule Loading** (STORY-slim-009) — Rules split into always-load core (`01-core-protocol`, `02-hierarchy-of-truth`, `09-credential-safety`) and on-demand `@reference` layer (6 files loaded by AI via Read tool when needed). Reduces per-turn system prompt overhead by 62% (7200 → 2800 tokens).
- `RULES_CORE_FILES`, `RULES_ONDEMAND_FILES`, `RULES_INSTRUCTIONS_CORE` constants in `rules.py` for layered rule management.
- AGENTS.md now contains `@rules/xxx.md` reference index with lazy-loading instructions — mirrors Claude Code's `@import` behavior in OpenCode's architecture.

### Changed
- `_update_global_opencode_json()` writes individual core rule paths instead of `rules/*.md` glob. Preserves user's existing instructions via merge strategy.
- `_deploy_agents_md_inline()` generates on-demand `@reference` index from `RULES_ONDEMAND_FILES`.

### Fixed
- `_update_global_opencode_json()` no longer overwrites user's existing `instructions` entries (merge instead of replace).

## [2.1.0] - 2026-03-17

### Added
- **FormatProfile Abstraction** (STORY-slim-005) — Frozen dataclass registry (`profiles.py`) replaces scattered if-else format branching. Adding a new tool format requires only one registry entry. `VALID_FORMATS` and `PACTKIT_YAML_CANDIDATES` auto-generated from `FORMAT_PROFILES`.
- **Prompt Template Variables** (STORY-slim-006) — 48 hardcoded env-specific paths replaced with 11 named placeholders (`{SKILLS_ROOT}`, `{BOARD_CMD}`, `{PACTKIT_YAML}`, etc.) resolved at deploy time by `_render_prompt(template, profile)`.
- **Document Schema Registry** (STORY-slim-007) — New `schemas.py` centralizes all document structure rules (Spec sections, Board headers, context.md sections, lessons.md format). New CLI command `pactkit schema [type]` for rule discovery.
- **Deploy Chain Parity** (STORY-slim-008) — `_deploy_opencode()` now reads `pactkit.yaml` for selective deployment, calls `auto_merge_config_file()`, `_cleanup_legacy()`, generates project-level `AGENTS.md`, prints MCP recommendations. `_generate_config_if_missing(format=)` is format-aware.
- **Architecture Principles Rule** — New `08-architecture-principles.md` codifies 8 principles (SOLID, DRY, 12-Factor, Defense-in-Depth) derived from project practice. `CLAUDE_MD_TEMPLATE` auto-generated from `RULES_FILES`.
- **Codex CLI Pre-Research** (STORY-slim-001) — Tool integration checklist (11 dimensions, 60+ checks) and Codex capability matrix completed. Integration specs (STORY-slim-002/003/004) ready.
- **Daily Retro Skill** — Personal growth feedback loop with 6 dimensions (engineering, architecture, new skills, thinking patterns, process, career). Triggered by cross-day context.md detection.
- **Docker Containers** — Isolated `claude-code` and `opencode` containers for clean deployment verification.

### Fixed
- **BUG-slim-001**: `/project-init` no longer creates `.claude/` directory in OpenCode environment. Environment detection moved before `pactkit init` call. Playbook paths now use `$SKILLS_PATH` variable.
- **Config Priority**: `.opencode/` now takes precedence over `.claude/` in `pactkit.yaml` resolution (newer environment preferred).
- **Scaffold Developer Prefix**: `create_spec`, `git_start`, `create_e2e` auto-inject developer prefix from `pactkit.yaml`.

### Changed
- `opencode_format` boolean parameter removed from `_deploy_agents()`, `_deploy_commands()`, `_deploy_skills()` — replaced by `profile: FormatProfile`.
- `OPENCODE_SKILLS_PREFIX` constant removed — use `get_profile("opencode").skills_path_var`.
- `CLAUDE_ONLY_FIELDS` hardcoded set replaced by `profile.excluded_agent_fields` (extensible per format).
- `TRACE_PROMPT` converted from f-string to regular string for template variable compatibility.
- Spec scaffold template now uses `TBD` as Release placeholder (enforced by spec-lint E008 at Act time).

## [2.0.2] - 2026-03-16

## [1.6.9] - 2026-03-13

### Fixed
- **scaffold.py create_spec() Template Mismatch** — Generated specs failed spec-lint validation (E001, E004, E008); updated template to use `| Field | Value |` metadata table format, `### R1:` requirement subsections, and `{VERSION}` placeholder instead of literal TBD; added 4 new tests in `test_scaffold.py` (BUG-033)

## [1.6.8] - 2026-03-06

### Fixed
- **Stale Docstring in deployer.py** — `_generate_claude_local_md_if_missing()` docstring and template comment claimed "never modified by PactKit" but STORY-064 introduced `_upsert_venv_managed_block()` which modifies the file; updated to accurately describe managed block behavior (BUG-031)
- **Missing E2E CLI Test for spec-lint** — Added 4 E2E subprocess tests (`TestSpecLintCommand`) to `test_cli_e2e.py` covering single-file pass/fail, `--all`, and no-args cases; spec-lint was the only CLI subcommand without E2E coverage (BUG-032)

## [1.6.7] - 2026-03-05

### Added
- **Sprint Stage A Model Consistency** — Split Stage A into A1-Plan (`system-architect`, model: opus) and A2-Act (`senior-developer`, model: sonnet) so model selection rule is enforced; Phase 0 reads `agent_models` from `.claude/pactkit.yaml` with opus/sonnet defaults and fallback to sonnet if model unavailable (STORY-065)
- **Persist Venv Config in CLAUDE.local.md** — `_upsert_venv_managed_block()` in `deployer.py` writes venv instructions into a `<!-- pactkit:venv:start/end -->` managed block in `CLAUDE.local.md` so virtual environment config survives `pactkit update` even when auto-detection fails (STORY-064)

### Fixed
- **Spec Linter Path Broken in External Projects** — Playbook prompts used hardcoded `python3 src/pactkit/skills/spec_linter.py` which only exists inside the pactkit dev repo; replaced with `pactkit spec-lint` installed CLI entry point; added `pactkit spec-lint` subcommand to `cli.py` supporting single-file and `--all` modes (BUG-030)

## [1.6.6] - 2026-03-05

### Fixed
- **project-init CLI Hang on Greenfield Projects** — Replaced blocking "ask the user to specify" stack detection fallback with config-first resolution: reads `stack` from `pactkit.yaml` first, file-based detection only when no config exists, safe fallback to `stack: auto` with warning instead of blocking user input mid-flow (BUG-029)

## [1.6.5] - 2026-03-04

### Fixed
- **Ghost DEV_REF Residual** — Removed unresolvable `DEV_REF_FRONTEND`/`DEV_REF_BACKEND` name references from Check playbook (`commands.py:245`) and Review skill (`workflows.py:373-374`); replaced with inline stack-aware prose; added 17 regression guard tests covering all command playbooks and workflow prompts (BUG-028)

## [1.6.4] - 2026-03-04

### Changed
- **PDCA Playbook Prompt Slimming** — Extracted shared protocols (Lazy Visualize, Test Mapping, Context.md Format) to `rules.py`, eliminating 4-place duplication; rewrote Sprint to Protocol-Only (70% reduction); removed MCP tool signature teaching from Plan/Act/Check/Done; resolved ghost DEV_REF/TEST_REF references; added Spec Lint to Design phase. Total prompt size: 73,511 → 56,939 chars (22.5% reduction) (STORY-063)

### Added
- **Shared Protocols Rule** — New `07-shared-protocols.md` rule module containing Lazy Visualize Protocol, Test Mapping Protocol, and Context.md Canonical Format; deployed to `~/.claude/rules/` and referenced by CLAUDE.md

## [1.6.3] - 2026-03-03

### Fixed
- **Sprint Board Story Heading Tolerance** — `board.py` regex now matches both `###` and `####` story headings for backward compatibility; new `create_board()` scaffold function ensures standardized board generation (BUG-027)
- **PyPI Logo Display** — README logo now uses absolute GitHub raw URL for PyPI rendering

## [1.6.2] - 2026-03-03

### Added
- **MCP Recommendations** — After `pactkit init` and `pactkit update`, displays 6 recommended MCP servers (Context7, Memory, Playwright, Draw.io, shadcn, Chrome DevTools) with purposes and config hint; helps users discover optional integrations (STORY-062)
- **Subagent Model Selection Guidance** — Core protocol now includes model selection guidance (haiku for simple tasks, sonnet for general, opus for complex); balances cost and capability in multi-agent workflows

## [1.6.1] - 2026-03-03

### Fixed
- **Init Hang Prevention** — Phase 0.5 Git Guard now prints warning instead of blocking prompt; enterprise flags (`--no-git`, `--no-external`, `--non-interactive`) wired end-to-end from CLI to deploy(); `visualize.py` scan truncated at 500 files with `--focus` escape hatch (STORY-060)

### Changed
- **Prompt Token Optimization** — Removed 10 redundant `<thinking>` block instructions from PDCA playbooks (4 in commands.py, 6 in workflows.py); Claude's native extended thinking makes explicit instructions unnecessary, saving ~50-100 tokens per invocation (STORY-061)

## [1.6.0] - 2026-02-28

### Added
- **Security Check Scope Filtering** — Plan generates a Security Scope section in Specs; Check phase skips non-applicable SEC-* checks based on the scope table, reducing false positives for prompt-only changes (STORY-056)

### Fixed
- **Routing Table Accuracy** — Split single "Embedded Skills" table into two: command-invoked (trace, release) and agent-only (draw, status, doctor, review, analyze); corrects 5 incorrect "Embedded In" claims (STORY-058)
- **Playbook Implicit Instructions** — Removed unverifiable Step 1.5 (Fast-Suite Shortcut) that referenced unobservable state; added explicit [High]/[Medium] signal labels to Clarify Gate ambiguity detection (STORY-057)
- **Version Sync on Init/Update** — `pactkit.yaml` version field now auto-syncs to `__version__` on every `pactkit init` and `pactkit update` (BUG-026)

### Changed
- **Lesson Scoring Simplified** — Replaced 5-dimension scoring with 2-check gate for lesson quality evaluation in Done phase
- **CI Dependencies** — Bump actions/checkout from 4 to 6, actions/setup-python from 5 to 6

## [1.5.0] - 2026-02-27

### Added
- **PDCA Quality Gates** — Security checklist, lesson scoring threshold, and implementation steps table in Specs; `check.security_checklist` and `done.lesson_quality_threshold` config fields (STORY-055)
- **Deployment Completeness Audit** — E2E tests verify exact counts and names of deployed files using `VALID_*` set equality assertions (STORY-054)
- **Impact-Based Regression** — `visualize impact --entry <func>` traces callers via call graph for targeted test selection; `regression.strategy` and `regression.max_impact_tests` config (STORY-053)
- **Conditional GitHub Release** — `release.github_release` config enables/disables `gh release create` in release workflow (STORY-052)
- **PDCA Workflow Streamlining** — Split overloaded Done command into focused Done + Release + PR commands; `/project-release` re-promoted from skill to command (STORY-051)
- **Doc-Only Regression Shortcut** — Skip full test suite when only non-source files changed; `LANG_PROFILES[stack].source_dirs` classification (STORY-050)
- **Community Standards** — CODE_OF_CONDUCT.md, SECURITY.md, dependabot.yml with content-assertion tests (STORY-049)
- **Worktree Isolation for Sprint** — `isolation="worktree"` for subagent Sprint; merge/copy recovery instructions for Stage A/C (STORY-048)

### Fixed
- **Stale project-release reference** — Updated stale-ref tests after re-promoting `/project-release` from skill to command (BUG-025)

## [1.4.0] - 2026-02-26

### Added
- **Spec Linter (Non-AI Structural Gate)** — `spec_linter.py` enforces 8 ERROR rules (metadata completeness, AC structure, Given/When/Then, no TBD release) and 4 WARN rules before any Act phase; Plan phase runs self-check after Spec generation; `pactkit spec-lint --all` for batch validation (STORY-042)
- **Active Clarify Gate** — Plan Phase 0.7 auto-detects ambiguous requirements using AMBIGUITY_SIGNALS checklist and generates structured questions (Scope/Users/Constraints/Scale/Edge Cases/Non-Goals); Greenfield projects force-trigger clarification; new `/project-clarify` standalone command (STORY-043)
- **Pre-Act Consistency Check** — Act Phase 0.6 advisory check cross-references Spec requirements with Board tasks and AC items with Test Case coverage; non-blocking with alignment matrix output; `pactkit-analyze` skill added (STORY-044)
- **Auto-PR Enhancement** — Done Phase 4.2 generates structured PR body from Spec/Board/test results with Summary, Changes, Acceptance Criteria checklist, and Test Results sections; user confirmation gate; gh CLI fallback (STORY-045)
- **Multi-Agent Compatibility Layer** — `generators/adapter.py` transforms Claude Code playbooks to Cursor (.mdc), GitHub Copilot (single file), and generic (.ai/) formats; `pactkit init/update --agent {claude,cursor,copilot,generic,all}` deploys to agent-specific directories (STORY-046)
- **Enterprise Configuration Flags** — `EnterpriseConfig` dataclass in `pactkit.yaml` supports `no_git`, `no_external`, `non_interactive`, `debug` fields; CLI flags `--no-git`, `--no-external`, `--non-interactive` override yaml config for air-gapped/CI environments (STORY-047)

### Fixed
- **Spec Linter code-block false positive** — Section parser now strips fenced code blocks before heading detection; `## Section` inside ``` examples no longer shadows real sections

## [1.3.1] - 2026-02-25

### Fixed
- **Dynamic version in CLAUDE.md** — CLAUDE_MD_TEMPLATE now uses `__version__` instead of hardcoded "v23.0"; Docker validation confirms correct version display (BUG-018)
- **project-init CLI invocation** — `/project-init` now invokes `pactkit init` CLI for complete config generation instead of partial inline logic (BUG-017)

## [1.3.0] - 2026-02-24

### Added
- **Conditional CI/CD Pipeline Generation** — `ci.provider` config (github/gitlab/none) generates workflow files; disabled by default (STORY-025)
- **Conditional Issue Tracker Integration** — `issue_tracker.provider` config enables GitHub Issue creation in Plan and closure in Done; standalone Sprint Board preserved (STORY-026)
- **Safe Opt-in Hook Templates** — 3 hook templates (pre-commit lint, post-test coverage, pre-push check); command-type only, report-only (exit 0), disabled by default (STORY-027)
- **Context-Aware Rule Scoping** — `rule_scopes` config maps rule IDs to glob patterns; deployer prepends `includeFiles` frontmatter (STORY-028)
- **Enhanced Doctor Diagnostics** — Stale graph detection (7+ days), orphaned/missing spec detection, config drift detection, severity levels (INFO/WARN/ERROR) (STORY-029)
- **Smart Lint Integration** — `lint_blocking` and `auto_fix` config options for Done command; non-blocking warnings by default (STORY-030)
- **TDD Bailout Decision Tree** — Distinguish project-internal modules from third-party packages in autonomous Sprint mode (STORY-022)
- **Test Quality Gate** — QA check detects tautological and over-mocked tests that pass but verify nothing (STORY-023)
- **Native Agent Enhancement** — Smart model defaults (`inherit`), opt-in hooks, Memory MCP integration in agent frontmatter (STORY-024)
- **Use-case validation for marketplace deployment** — Validated 4 deployment personas (solo dev, team lead, open-source maintainer, enterprise) (STORY-031)
- **Marketplace integration testing** — End-to-end deployment verification for marketplace format with correct path rewriting (STORY-032)
- **Config auto-backfill for missing sections** — `auto_merge_config_file` handles both list-type and non-list sections; `_rewrite_yaml` writes all sections (STORY-033)
- **Auto-refresh pactkit.yaml in Plan Init Guard** — Plan Phase 0.5 checks config completeness and runs `pactkit update` before proceeding (STORY-034)
- **README and docs directory documentation** — Complete project structure section, pactkit.yaml configuration reference, all 9 skills listed (STORY-035)

### Fixed
- **Read-only agent hooks removed** — Prompt hooks on qa-engineer, security-auditor, system-medic, code-explorer caused latency and infinite loop risk; tools/disallowedTools already enforce read-only constraint
- **Visualize excludes deployed directories** — `visualize` now excludes PactKit-deployed directories from graph generation to avoid pollution in marketplace mode (BUG-006)
- **Stale command references in prompt templates** — Comprehensive scan fixed 6 demoted command references across agents.py and skills.py (BUG-007, BUG-008)
- **Project-level config backfill** — `pactkit update` now backfills both global and project-level configs (BUG-009)
- **Config serialization data loss** — `_rewrite_yaml`, `generate_default_yaml`, and `_BACKFILL_KEYS` now stay in sync; `agent_models` and `rule_scopes` were validated but never serialized (BUG-010)
- **Stale command references in agent protocols** — Final sweep fixed 7 remaining demoted command references in agent protocol headers and skill Usage lines (BUG-011)
- **Call graph noise filter** — `_extract_calls` skips builtins and non-self attribute calls; `_build_call_graph` only emits edges where callees resolve to `func_registry` (BUG-012)
- **Single-source config consolidation** — Config now reads exclusively from `$CWD/.claude/pactkit.yaml`; removed dual-config architecture (BUG-013)
- **Version hygiene** — Unified 28 stale spec Release fields, 14 prompt template version labels, and 4 missing CHANGELOG entries; eliminated phantom versions 1.1.5 and 1.2.1 that were never released (BUG-014)

## [1.1.4] - 2026-02-24

### Added
- **CI lint gate** — Done and Act commands now run `lint_command` from `LANG_PROFILES` before commit, catching lint errors that CI would reject (STORY-015)
- **Language matching rule** — Core protocol now respects user's language in all PDCA output; project CLAUDE.md cleaned up to be instruction-focused (STORY-016)
- **Project CLAUDE.md generation** — `project-init` now scaffolds a project-level `.claude/CLAUDE.md` with architecture section, dev commands, and context.md reference (STORY-017)
- **Architecture docs staleness prevention** — Done command now verifies `system_design.mmd` component counts, refreshes `rules.md` test count, and checks release snapshots exist (STORY-018)

### Fixed
- **project-init stack detection** — Remove non-standard `language` field from pactkit.yaml schema; constrain `stack` to valid values (`python|node|go|java`)
- **Version tests use dynamic assertions** — Release tests now read canonical version from `pyproject.toml` instead of hardcoding, preventing CI failures on every version bump

## [1.1.3] - 2026-02-24

### Fixed
- **Multi-import graph edges** — `_build_file_graph` now processes all aliases in `import a, b, c` statements and deduplicates edges (BUG-003)
- **Dead code in deployer** — Remove unused `set(enabled_rules)` no-op in `_deploy_rules` (BUG-004)
- **Archive guard for taskless stories** — `archive_stories` now requires at least one `[x]` task before archiving, aligning with `_classify_story` logic (BUG-005)

## [1.1.2] - 2026-02-14

### Fixed
- **Scripted skill paths** — Use absolute paths in SKILL.md prompts for scripted skills; the LLM runs bash from project cwd, not the skill base directory (BUG-001)
- **Plugin mode paths** — Deploy-time path rewriting for plugin/marketplace modes; templates stay canonical, deployer rewrites `~/.claude/skills` to `${CLAUDE_PLUGIN_ROOT}/skills` at write time (BUG-002)

### Added
- **Draw.io MCP Integration** — `pactkit-draw` instant preview via `@drawio/mcp` when MCP server is available (STORY-013)

### Changed
- **Commands → Skills migration** — Demoted 6 commands (trace, draw, status, doctor, review, release) to prompt-only skills; reduces command count from 14 to 8 (STORY-011)
- Lint fixes for CI compliance

## [1.1.1] - 2026-02-13

### Fixed
- Remove downloads badge — PyPI stats not yet indexed
- Remove unused import in test_pdca_slim

### Changed
- Add governance rules and ignore playwright-mcp artifacts
- Sync pactkit.dev, GitHub metadata, and plugin to PDCA Slim architecture (STORY-012)

## [1.1.0] - 2026-02-13

### Added
- **Config Auto-Merge** — `pactkit init` now auto-appends new components to existing `pactkit.yaml`. Users can opt out via an `exclude` section. (STORY-009)
- **`/project-status`** — Cold-start project orientation command. Read-only report of sprint board, git state, and health indicators. (STORY-007)
- **Session Context Protocol** — `context.md` auto-generated by Done/Plan/Init commands for cross-session state awareness. (STORY-006)
- **Plugin & Marketplace Distribution** — `pactkit init --format plugin` and `--format marketplace` for self-contained distribution. (STORY-005)

### Changed
- **Constitution Sharpening** — Removed pseudo-advantages that overlap with LLM native behavior (55% token reduction). Strengthened Hierarchy of Truth and TDD rules. (STORY-008)

## [1.0.0] - 2026-02-01

### Added
- Initial public release on PyPI
- 9 specialized agents, 13 commands, 3 skills, 6 constitution rules
- PDCA+ lifecycle: Plan, Act, Check, Done, Trace, Draw, Doctor, Sprint, Review, Hotfix, Release, Design
- `pactkit.yaml` config schema with load/validate/generate (STORY-001)
- Selective deployment filtered by config (STORY-002)
- Init Guard for project-plan and project-doctor (STORY-003)
- GitHub/PyPI visibility optimization (STORY-004)
