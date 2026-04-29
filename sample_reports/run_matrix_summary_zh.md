# Candidate200 Internal Dry-Run 运行矩阵摘要

生成日期：2026-04-28

这是一份公开安全摘要，用于说明私有项目中 candidate200 internal dry-run
的运行准备结构。它不是公开排行榜，也不是正式 benchmark 结论。

## 核心口径

- 200 道候选题全部进入运行矩阵。
- Direct 和 Stepwise 两种协议都进入矩阵。
- Stepwise 要求 Stage 1 产物持久化，Stage 2 必须消费 Stage 1。
- 当前阶段只公开摘要，不公开模型输出、原始日志、图片或 API transcript。

## 汇总

| 指标 | 数量 |
| --- | ---: |
| task slots | 200 |
| protocol/backend cells | 800 |
| planned stage/call units | 1200 |

## 后端准备状态摘要

| 后端 | ready | adapter_required | normalization_required |
| --- | ---: | ---: | ---: |
| show-o | 400 | 0 | 0 |
| show-o2 | 200 | 200 | 0 |

## 读法

`ready` 表示当前 runner/adapter 已可进入小批量执行。

`adapter_required` 表示该任务仍应保留在评测设计中，但当前运行绑定还不完整，
需要后续补充 adapter 或记录为 execution-blocked。

`normalization_required` 表示旧格式任务不能直接冒充当前 v1.1 两阶段协议。

