# Candidate200 Internal Dry-Run Progress Snapshot

生成日期：2026-04-28

这是一份公开安全摘要，用于说明私有项目的内部 dry-run 进展口径。它不是
leaderboard，不是正式 benchmark 结论，也不做模型排名。

## 状态口径

- 已执行：已有模型输出或 cell-level evidence。
- 已评分：已有内部评分记录。
- 失败未评分：真实执行失败或输出合同失败，不修补输出。
- runtime_binding_required：当前 runner/adapter/checkpoint 不能满足任务合同。
- judge pending：已有图像或 placeholder，但本批未调用 judge。
- paused：当前阶段暂停扩展，只保留历史吸收证据。

## 当前公开摘要

- GPT U2G QA expansion：114 条已吸收。
- Show-o / Show-o2 非 VFD U2G QA：180 条已吸收。
- Show-o / Show-o2 run-matrix：601/800 cells 有 cell-level evidence。
- comparability groups：12 个 backend/family group 中，11 个已有内部数值分，
  1 个为 runtime_binding_required。

## 重要边界

这些数字只用于内部实验设计和工程排查，不代表公开模型排名。

Visual factor diagnosis 在当前阶段已暂停扩展：保留已吸收证据，不继续评测、
不重跑、不补分。

