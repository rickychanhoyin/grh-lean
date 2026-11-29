# How to verify the GRH proof (simple guide)
A Lean 4 proof of the Riemann Hypothesis and the Generalized Riemann Hypothesis for
Dirichlet L-functions lives in this repository. The five final theorems are in
`grh/src/Main.lean`, their statements in `grh/src/Statements.lean`.
You need: a Linux machine, ~30 GB of disk, ~24 GB RAM, 12+ cores, and normal
GitHub access. Total time: 1–2 hours.
## 1. Get the repository
```bash
git clone https://github.com/lsernau/grh-lean.git grh-lean && cd grh-lean
git log --oneline -1     # expect: 72fead1 Lean proof of GRH
cd grh
```
## 2. Install Lean 4.35.0
```bash
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh -s -- -y --default-toolchain none
elan toolchain install leanprover/lean4:v4.35.0
lean --version           # expect: Lean (version 4.35.0, ..., commit eb6cafb7..., Release)
```
## 3. Fetch Mathlib's prebuilt artifacts
```bash
lake exe cache get       # ~a few GB from cache.mathlib.org; 5–15 min
```
## 4. Build the proof
```bash
lake build               # compiles the ~805 project files; 1–2 h on 12 cores
```
Success looks like:
```
Build completed successfully (9852 jobs).
```
Warnings about linters, deprecations, or the "module system" are expected and
harmless — they concern style only. Errors would stop the build; there are none.
## 5. The decisive check
```bash
lake env lean scripts/PrintAxioms.lean
```
Expected output — five lines, one per theorem:
```
'riemannHypothesis' depends on axioms: [propext, Classical.choice, Quot.sound]
'riemannZeta_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_ne_zero_of_half_lt_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re_of_isPrimitive' depends on axioms: [propext, Classical.choice, Quot.sound]
```
This says each proof is a genuine derivation in Lean's standard foundation:
no `sorry` (it would print `sorryAx`), no extra axioms. If you see exactly this,
Lean's kernel has accepted the proof of the stated theorems.
## 6. Optional: stronger, independent re-checks
```bash
# kernel replay of the compiled module
lake env leanchecker Main        # silent success
# export the five proofs with their full dependency closure (~4.5 GB), then
# re-verify with checkers whose code shares nothing with Lean's kernel:
lake env leanexport Main -- riemannHypothesis riemannZeta_eq_zero_re \
  LFunction_ne_zero_of_half_lt_re LFunction_eq_zero_re \
  LFunction_eq_zero_re_of_isPrimitive > grh-export.ndjson
con-leche --verified --jobs=8 grh-export.ndjson   # expect: accepted 216567 declarations
con-ron   --verified         grh-export.ndjson   # expect: accepted 216567 declarations
```
## 7. What remains for you, the reader
The machine checks everything above automatically. The one thing it cannot check
is that the statements say what you mean. Read `grh/src/Statements.lean`
(16 lines, imports only Mathlib):
- `riemannZeta_eq_zero_re`: every zero s ≠ 1 of ζ other than −2, −4, … has Re s = 1/2.
- `LFunction_ne_zero_of_half_lt_re`: L(s, χ) ≠ 0 for Re s > 1/2, the pole at s = 1 of
  the principal character excepted; all moduli N ≥ 1, all characters χ.
- `LFunction_eq_zero_re` / `..._of_isPrimitive`: zeros with 0 < Re s < 1 lie on the
  critical line.
## Notes
- Do **not** run `lake update` — it would move the Mathlib pin off the commit
  `56a005855ea17e0b0958f73ec801ae140b0a1679` that the proof is checked against.
- If `lake exe cache get` fails, `lake build` compiles Mathlib from source instead
  (add ~1 hour on many cores).
- The build prints some linter and deprecation warnings; this is expected.
# 中文版：如何验证 GRH 证明（简易指南）
本仓库包含一个用 Lean 4 写的证明：黎曼假设（RH）与狄利克雷 L-函数的广义黎曼假设（GRH）。
五个最终定理在 `grh/src/Main.lean`，它们的陈述在 `grh/src/Statements.lean`。
你需要：一台 Linux 机器、约 30 GB 磁盘、约 24 GB 内存、12 核以上的 CPU，以及能正常访问
GitHub 的网络。总耗时约 1–2 小时。
## 1. 获取仓库
```bash
git clone https://github.com/lsernau/grh-lean.git grh-lean && cd grh-lean
git log --oneline -1     # 应为: 72fead1 Lean proof of GRH
cd grh
```
## 2. 安装 Lean 4.35.0
```bash
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh -s -- -y --default-toolchain none
elan toolchain install leanprover/lean4:v4.35.0
lean --version           # 应为: Lean (version 4.35.0, ..., commit eb6cafb7..., Release)
```
## 3. 获取 Mathlib 预编译产物
```bash
lake exe cache get       # 约 几 GB，来自 cache.mathlib.org；5–15 分钟
```
## 4. 编译证明
```bash
lake build               # 编译约 805 个项目文件；12 核约 1–2 小时
```
成功时输出：
```
Build completed successfully (9852 jobs).
```
关于 linter、弃用（deprecation）或 "module system" 的警告属于正常现象，只涉及代码风格，
完全无害。真正的错误会中断编译；而这里没有任何错误。
## 5. 决定性的检查
```bash
lake env lean scripts/PrintAxioms.lean
```
预期输出 —— 共五行，每个定理一行：
```
'riemannHypothesis' depends on axioms: [propext, Classical.choice, Quot.sound]
'riemannZeta_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_ne_zero_of_half_lt_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re_of_isPrimitive' depends on axioms: [propext, Classical.choice, Quot.sound]
```
这表示每个证明都是 Lean 标准基础上的真实推导：没有 `sorry`（若有会显示 `sorryAx`），
也没有多余的公理。只要看到的正是以上五行，就说明 Lean 内核已经接受了这些定理的证明。
## 6. 可选：更强的独立复核
```bash
# 用内核重放检查已编译的模块（静默即成功）
lake env leanchecker Main
# 导出五个定理的完整证明及其全部依赖（约 4.5 GB），再用与 Lean 内核
# 毫无代码关系的独立检查器重新验证：
lake env leanexport Main -- riemannHypothesis riemannZeta_eq_zero_re \
  LFunction_ne_zero_of_half_lt_re LFunction_eq_zero_re \
  LFunction_eq_zero_re_of_isPrimitive > grh-export.ndjson
con-leche --verified --jobs=8 grh-export.ndjson   # 应为: accepted 216567 declarations
con-ron   --verified         grh-export.ndjson   # 应为: accepted 216567 declarations
```
## 7. 剩下需要读者自己做的部分
以上所有步骤机器都会自动检查。唯一机器无法检查的，是"陈述是否表达了你想表达的定理"。
请阅读 `grh/src/Statements.lean`（16 行，只 import Mathlib）：
- `riemannZeta_eq_zero_re`：ζ 的每个零点 s ≠ 1（除去 −2, −4, … 这些平凡零点）都满足
  Re s = 1/2。
- `LFunction_ne_zero_of_half_lt_re`：当 Re s > 1/2 时 L(s, χ) ≠ 0（主特征在 s = 1 处的
  极点除外）；对所有模 N ≥ 1 和所有特征 χ 成立。
- `LFunction_eq_zero_re` / `..._of_isPrimitive`：临界带 0 < Re s < 1 内的零点都落在
  临界线 Re s = 1/2 上。
## 注意事项
- **不要**运行 `lake update` —— 它会把 Mathlib 的版本从证明所依赖的提交
  `56a005855ea17e0b0958f73ec801ae140b0a1679` 上移走。
- 如果 `lake exe cache get` 失败，`lake build` 会改为从源码编译 Mathlib
  （多核机器上多花约 1 小时）。
- 编译过程中会打印一些 linter 和弃用警告，属正常现象。
