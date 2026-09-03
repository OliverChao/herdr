# 修复 rebase 冲突：workspace 导航按键迁移

## 背景

在对 `herdr_dev` 分支做交互式 rebase（onto `94f6d9c0`）时，重放提交
`b04b4882 feat: add navigating keymaps for workspaces` 出现冲突。

该提交的作用：在 Navigate 模式下为 workspace 选择新增按键
（`j`/`k` 以及 `ctrl+p`/`ctrl+n`），改动落在 `src/app/input/navigate.rs`。

冲突原因：新 base 中已包含提交
`207be3c7 refactor: render the shell in the client`，它**删除**了
`src/app/input/navigate.rs`，并把整个 Navigate 输入处理迁移到了客户端侧的
`src/client/shell/input.rs`。因此 git 报告为 `deleted by us` —— 旧文件已不存在，
原始补丁无处落地。

## 解决思路

没有去恢复这个已废弃的旧文件，而是把功能移植到它的新家（客户端拥有 Navigate 输入，
符合仓库 AGENTS.md 中 runtime/client 边界的演进方向）。

### 1. `src/client/shell/input.rs`

在 `route_navigate_key` 中新增：

- `ctrl+p` / `ctrl+n` → 上/下移动 workspace 选择。
- 原始 `j` / `k` → 下/上移动 workspace 选择，且放在 pane 聚焦查找**之前**，
  这样即便 `navigate_pane_down`/`up` 默认仍绑定为 `j`/`k`，workspace 选择仍然优先
  （与原始提交意图一致，并加了注释说明该优先级）。
- 两者都复用已有的 `move_navigate_workspace(delta)` 辅助方法，保持与客户端
  基于稳定 ID 的 workspace 选择模型一致。

### 2. `src/client/shell/tests/agents_worktrees_notifications.rs`

新增测试 `navigate_j_k_and_ctrl_pn_move_workspace_selection`，
等价于原始提交携带的测试，适配到 client-shell 的 API
（`handle_input_bytes`、`navigate_workspace_id`）。

### 3. 删除废弃文件

用 `git rm` 移除了 `src/app/input/navigate.rs`。

## 验证

- `cargo build` —— 通过。
- Navigate 相关测试：13 个全部通过。
- 完整 `client::shell` 测试套件：151 个全部通过。
- `git rebase --continue` 顺利重放了剩余 3 个提交，工作树干净，最终树可编译。

## 备注

未运行完整的 `just check`。此次冲突是在代码库已迁移到的 runtime/client 边界层面
（客户端拥有 Navigate 输入）解决的。
