# Coding Discipline — Rust 附加纪律

本文件是 `docs/agents/coding-discipline.md` 的 Rust 项目附加纪律，仅适用于 Rust 项目（以仓库存在 `Cargo.toml` 为准）。通用纪律继续生效；本文件与通用纪律冲突时，Rust 特定事项以本文件为准。

## 工具链三件套

1. 提交前必须依次通过：`cargo fmt --check`、`cargo clippy -- -D warnings`、`cargo test`。
2. clippy 警告当错误处理（`-D warnings`）。禁止用 `#[allow(clippy::...)]` 压警告；确需压制时，必须附注释说明理由，并留 issue 跟进。
3. 禁止 `#[allow(unused)]` / `#[allow(dead_code)]` 长期滞留；实验代码用 `#[cfg(test)]` 或 feature gate 隔离，不留死代码。

## unsafe 纪律

1. 禁止新增 `unsafe` 块，除非有 ADR 记录，且能给出安全不变量（safety invariant）证明。
2. 每个 `unsafe` 块必须有 `// SAFETY:` 注释，说明该处为何满足安全条件。
3. `unsafe` 代码必须单独文件/模块隔离，禁止散落在业务逻辑中。

## 磁盘与缓存

1. 多 worktree/多分支场景共享 `CARGO_TARGET_DIR`（如 `~/.cargo-shared-target/<project>`），避免每个 worktree 各存一份 `target/`。
2. 每个 workspace 的 `target/` 超过阈值（如 10GB）必须清理：全清用 `cargo clean`，优先用 `cargo-sweep` 按时间清理旧构建产物。
3. `~/.cargo/registry/`（crate 源码缓存）与 `~/.cargo/git/` 定期清理（`cargo cache -a` 或手动删旧版本）。
4. CI/容器环境使用 `sccache` 或 BuildKit cache mount 复用下载与构建缓存，禁止每个构建重新拉全量 registry；禁止把缓存层打进镜像。
5. release profile 禁止默认开 `debug = true`（带符号的 release 二进制可能大数倍），除非有明确调试需求并记录理由。
6. 磁盘使用超过 85% 时，先清理 cargo 缓存与旧 target，再考虑其他手段。

## 依赖与供应链

1. 新增依赖前运行 `cargo deny check`（licenses、advisories、bans 三层）。
2. `Cargo.lock` 的提交策略跟随 crate 类型：library 不提交 lock，binary/application 必须提交 lock。
3. 锁定 MSRV（`rust-version` 字段）；新增依赖必须兼容 MSRV；CI 必须覆盖 MSRV 和 stable 两个通道。

## 错误处理

1. 库代码的公开 API 路径禁止 `panic!` / `unwrap()` / `expect()`；`unwrap` 只允许出现在测试和确定不变的场景（如 `OnceLock` 初始化后），且要有注释。
2. 错误类型统一：库用 `thiserror`，应用用 `anyhow`；禁止手写字符串错误。
3. `Result` 不允许用 `let _ = ...` 静默吞掉。

## 测试

1. 每个公开 API（`pub fn` / `pub struct`）必须有 doc test 或单元测试。
2. `cargo test` 并行运行必须稳定：测试不依赖执行顺序、不共享可变全局状态（与通用纪律的 flake 条款一致）。
3. 涉及线程/async 的测试必须用标准设施（`tokio::test`、`tokio::time::pause` 等），禁止裸 `sleep` 等待。

## 性能基准

1. 性能改动必须有 `criterion` 基准的前后对比数据（与通用纪律「没有耗时对比不得宣称优化完成」一致）。
2. 基准测试文件放 `benches/`，禁止混进单元测试。
3. 禁止在热路径上无条件 `clone()`——先证明是瓶颈再优化，且优化要有数据。

## Feature 与编译

1. `default features` 变更视为破坏性变更，必须做版本判断（minor/major）并写 CHANGELOG。
2. 禁止在 `lib.rs` 使用 `#![feature(...)]`（nightly 特性），除非仓库明确声明 nightly-only。
