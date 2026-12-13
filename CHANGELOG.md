# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式，并采用语义化版本号。
This project follows [Keep a Changelog](https://keepachangelog.com/en/) and Semantic Versioning.

## [0.1.0] - 2026-12-13 (Asia/Shanghai)

### Added / 新增
- 初始课题档案：无中微子双贝塔衰变（0νββ）与马约拉纳中微子质量探测——轻子数破坏、地下超低本底实验 GERDA / MAJORANA DEMONSTRATOR / CUORE / KamLAND-Zen / LEGEND（物理学候选轨道）。
- Initial dossier: neutrinoless double-beta decay (0νββ) and the Majorana-neutrino mass search — lepton-number violation and the underground ultra-low-background experiments GERDA / MAJORANA DEMONSTRATOR / CUORE / KamLAND-Zen / LEGEND (Physics candidate track).
- 中英双语 README.md / README.en.md，逐条对齐。
- Bilingual README.md / README.en.md, section-by-section aligned.
- Lean 4 开放命题占位 stub（Topic.lean，`sorry` 为未完成开放目标）。
- Lean 4 open-goal placeholder stub (Topic.lean; `sorry` denotes an unfinished open goal).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### Note / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
- "Likely laureate" is a selection judgment based on public visibility and influence, not a prediction of the award, and not original research; the cloud runtime has no Lean toolchain or Mathlib cache, lake build is not guaranteed to pass, and `sorry` does not mean the proof is complete.
