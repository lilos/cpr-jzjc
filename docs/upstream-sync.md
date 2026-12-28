# 同步上游时保留本地改动

本仓库为 [lilos/cpr-jzjc](https://github.com/lilos/cpr-jzjc)（`origin`），上游为 [Victor-Tau/cpr-jzjc](https://github.com/Victor-Tau/cpr-jzjc)（`upstream`）。两边主分支均为 `main`。

## 比较基线

| 节点 | 含义 |
| --- | --- |
| `ff08985` | 上次合入的上游 v3.7.2，CPR 3.70.0、RPC v9 |
| `9456659` | 最初的降智分组人数上限，仅覆盖定时计划 |
| `d1e2ec0` | 本地 v3.7.2，将上限接入上游的共享检测设置 |
| `6c5a25e` | 本地 [v3.7.3](releases/v3.7.3.md)，增加原地复测自动恢复，扩大人数上限的适用范围 |

**本地标签 `v3.7.2` 已包含定制代码。** 用 `git diff ff08985 6c5a25e` 可复现本次发布相对上游的完整差异。仅比较两个本地版本会漏掉人数查询、配置字段等改动。旧分支 `feat/degraded-group-cap` 只包含最初实现，后续同步从本仓库 `main` 继续。

## 合并后必须保留的行为

### 1. 直接在当前分组复测

在「参数配置 → 检测进程 → 降智处理」中，「检测前移入待测试分组」和「未降智时自动移回」可独立开关。手动、定时、被动、日志触发共用这套设置。

| 条件 | 预期行为 |
| --- | --- |
| 关闭检测前移组，开启自动移回 | 必须选择降智目标分组。直接在当前分组检测，不需要配置待测试组 |
| 提交时仅在降智目标组，移回前仍仅在该组 | 任务完成且明确未降智（`completed`、`no_match`）才移回，可选正常分组或历史原分组 |
| 提交时在正常组、未分组或同时属于多个组 | 未降智时保持原状。检测期间才加入降智组也不取得自动移回资格 |
| 检测失败、取消、证据不足，或分组被外部修改 | 不自动覆盖当前分组。重试旧任务时仍需防止覆盖较新任务的隔离结果 |
| 选择移回原分组，但没有可信历史记录 | 停止移回并提示，不回退到正常组。已记录的空列表表示原来未分组，可以恢复 |
| 开启检测前移组 | 保留上游流程，移入并核验待测试组后再检测，移回前再次检查分组 |

选择移回正常分组时至少选一个组，不能与降智目标组或已启用的待测试组重叠。保留上游的多正常组、原分组快照、旧任务兼容和账户身份校验。

### 2. 降智分组最大账户数

共享配置 `targetGroupMaxAccounts` 为 0–100000 的整数。旧配置缺失或值为 0 表示不限，0 序列化时省略。上游已统一计划参数，无需为各计划单独增加字段。

| 移入降智目标组的入口 | 是否检查上限 |
| --- | --- |
| 手动点击检测，判定降智后系统自动移入 | 检查 |
| 定时、被动、日志触发检测后自动移入 | 检查 |
| 自动移组重试，或其他自动移组的目的地包含降智目标组 | 检查 |
| 用户直接点击「移入降智」，单个或批量 | 豁免。手动移入的账户仍计入总人数 |

- 人数来自 CPR 的 `GET /api/admin/account-groups` 分页响应中的 `memberCount`，包含全部成员。分组选项接口 `/options` 不提供这里需要的计数。读取失败时停止移组。
- 仅新增成员消耗名额。已在组内的账户不重复占位。达到上限时，检测后的自动移入标记为 `skipped`，报告注明现有人数和上限，账户留在当前组。若检测前就要移入同一个已满的组，准备失败并停止检测。
- 排队任务及重试指向当前降智组时读取最新上限。降智目标组 ID 已变更、任务仍指向旧组时，沿用任务快照中的上限。
- 人数查询与宿主写入是两次调用。外部并发移组可能改变人数，插件无法提供宿主级原子限额。

## 冲突定位

| 文件 | 合并时核对 |
| --- | --- |
| [backend/src/domain.rs](../backend/src/domain.rs) | `DetectionConfig` 默认值和范围、`Config::validate`、`Job.started_in_degraded_group`、`should_restore_group`、`action_message` 的跳过原因 |
| [backend/src/host.rs](../backend/src/host.rs) | `group_member_count` 的分页、重复 ID 和缺失人数校验。升级 CPR 时核实接口和字段 |
| [backend/src/manager.rs](../backend/src/manager.rs) | `submit_from` 保存资格和原分组，`move_group_before` 复核成员关系，`automatic_group_limit` 及 `prepare_test_group` 检查上限，`prepare_downgrade` 清理新字段 |
| [frontend/src/components/Settings.vue](../frontend/src/components/Settings.vue) | 分组设置下的上限输入框、独立开关、`restoreError` 校验。关闭检测前移组不能清空自动移回 |
| [frontend/src/types.ts](../frontend/src/types.ts)、[App.vue](../frontend/src/App.vue) | 可选配置字段、所有任务的报告快照、原地检测确认提示和手动移组豁免提示 |
| [scripts/protocol_smoke.py](../scripts/protocol_smoke.py) | 宿主人数模拟、四种检测来源、单个和批量手动移组、原地移回及旧配置回归 |
| [使用指南](usage.md)、[README](../README.md)、[更新日志](../CHANGELOG.md)、[发行说明](releases/v3.7.3.md) | 保留本仓库下载链接、发布历史和设置说明。更新上游兼容范围时核对实际 SDK 与宿主要求 |

**不要直接把上限检查放进共用的 `write_groups`。** 手动移组的 `move_account_group`、`move_accounts` 也会调用它。合并时按操作入口区分自动和手动，不能用检测来源是否为 `manual` 判断。

## 下次同步步骤

在仓库根目录执行。先确认工作区干净、本地 `main` 已包含需要保留的提交。用 `--no-tags` 避免同名版本标签混淆。

```bash
git status -sb
git switch main
git fetch --no-tags upstream main
base=$(git merge-base main upstream/main)
git show -s --oneline "$base"
git diff --stat "$base" main
git log --oneline "$base"..upstream/main
git diff --stat "$base" upstream/main
```

先看本地和上游是否修改了同一功能，再在临时分支合并。以下示例使用上游短提交号命名分支。

```bash
sync_branch="sync/upstream-$(git rev-parse --short upstream/main)"
git switch -c "$sync_branch"
git merge --no-ff --no-commit upstream/main
git diff --name-only --diff-filter=U
```

逐个处理冲突，用 `git add <已解决的文件>` 暂存。即使没有文本冲突，也要核对上面的行为表。用 `git diff --cached upstream/main` 检查合并结果相对新版上游仍有哪些定制。若 Git 提示已经是最新版本，无需创建合并提交。

### 回归检查

工具链与依赖见[开发与构建](development.md)。先构建后端，确保协议测试使用这次合并生成的二进制。

```bash
git diff --cached --check
cargo fmt --manifest-path backend/Cargo.toml --check
cargo test --manifest-path backend/Cargo.toml --locked
cargo build --manifest-path backend/Cargo.toml --locked
python3 scripts/protocol_smoke.py -k in_place -k degraded_group_cap -k degraded_cap \
  -k restore_all_sources -k original_all_sources -k saved_v13 -k config_import_preview -k downgrade
pnpm --dir frontend install --frozen-lockfile
pnpm --dir frontend run build
```

手动核对界面：关闭检测前移组，单独启用自动移回，保存并重新打开设置。开启降智自动移组后应能看到上限输入框。满员时手动检测触发的自动移组应跳过，直接手动移组应提示豁免并允许继续。

验证后更新本文的比较基线，暂存文档并提交合并，再将本地 `main` 快进到已验证的分支。以下命令沿用上面的终端变量。

```bash
git add docs/upstream-sync.md
git commit -m "Merge upstream/main and preserve local group handling"
git switch main
git merge --ff-only "$sync_branch"
git diff --stat upstream/main...main
```

### 如果需要发布

同步代码与发布是两个步骤。发布时检查 `origin` 已有标签，选择未使用的版本。同步更新 `plugin.json`、`frontend/package.json`、`backend/Cargo.toml` 和 `backend/Cargo.lock` 中本插件的版本，并新增 `docs/releases/vX.Y.Z.md`。保留上游的依赖更新，避免整份覆盖锁文件。

按当前 [GitHub Actions 工作流](../.github/workflows/build.yml)，推送 `main` 运行构建和回归，推送匹配版本的 `vX.Y.Z` 标签才会发布 x86_64 和 ARM64 安装包及校验文件。发布目标为 `origin`，不要覆盖已有标签。
