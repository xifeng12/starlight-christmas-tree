---
task_id: TASK-20261228-001
target_repo: xifeng12/starlight-christmas-tree
target_ref: codex/fireworks-2027
base_ref: codex/fireworks-2027
base_commit: 9eb6040beb23ac96663d42eacdd11816bc098be3
result_path: tasks/TASK-20261228-001/RESULT.md
phase: 4
---

# 一掌新年 · 2027｜第四阶段 P0-B · 平缓短看定向修复

**当前授权 · 2026-12-28**　用户已同意修复[第四阶段复核 9eb6040b](https://github.com/xifeng12/starlight-christmas-tree/blob/9eb6040beb23ac96663d42eacdd11816bc098be3/tasks/TASK-20261228-001/RESULT.md)发现的短看越界，取代“等待修复授权”的停点。本地 Codex 只负责这处修复、定向验证、提交推送及回写。用户同步测普通真人模式 A1/A2，无需等待用户数据即可交回修复候选。第四阶段整体仍为 PARTIAL。

沿用 [Issue #6](https://github.com/xifeng12/starlight-christmas-tree/issues/6)、原分支及 [RESULT.md](RESULT.md)。本文件是本轮唯一执行依据。[第四阶段原任务](https://github.com/xifeng12/starlight-christmas-tree/blob/9eb6040beb23ac96663d42eacdd11816bc098be3/tasks/TASK-20261228-001/TASK.md)保留原验收标准与历史范围，已通过且未受影响的项目直接沿用。

## 修复目标

在[实现 ff1d12e6](https://github.com/xifeng12/starlight-christmas-tree/blob/ff1d12e6d940009ebc31e6c7d828edb725088dce/fireworks_2027.html)的 `fireworks_2027.html` 中，平缓模式选 5–14 张时，两个短看入口已关闭后段，但[平缓绘制](https://github.com/xifeng12/starlight-christmas-tree/blob/ff1d12e6d940009ebc31e6c7d828edb725088dce/fireworks_2027.html#L844-L877)仍读取整场照片起点，[结束缓冲](https://github.com/xifeng12/starlight-christmas-tree/blob/ff1d12e6d940009ebc31e6c7d828edb725088dce/fireworks_2027.html#L1982-L1984)内年份淡出并显示首图，重播也会出现。原失败证据已具备，不要求先重跑旧版。

- 让「只看点火到年份的 5 秒」和「只看前 10 秒」在平缓模式下始终只演各自前段。年份形成后保持清晰至结束，包含缓冲、结束停帧及重播。不得短暂露图、进入后段或因照片排程淡成空场。
- 保留短看原时长、倒数和无声行为，不靠清空选片、禁用入口、覆盖末帧或改动整场拍表规避。完整平缓演出仍按原时刻淡入照片。保持普通演出、手势识别、点火反馈、画质与时钟不变。只改必要路径，不扩展功能。

## 一轮定向验证

用修复后的实际浏览器页面，勾选「平缓演出」，使用同一批 6 张容易识别的非私人编号图。若返回首页按既有逻辑清空照片，下一次先重选同批图，确保每条验证都有照片。

| 操作 | 观察与判定 |
| --- | --- |
| 分别点击两个短看入口，每种结束后点一次「再看一次」 | 看年份形成至结束的连续画面，尤其是约 5.4 / 10.4 秒和最终停帧。首播与重播均保留 2027，不能出现任何照片或后段。用同一次播放的帧观察或绘制记录排除一闪而过，不能只看结束截图或内部开关。 |
| 选完整平缓自动预览作对照 | 观察第 10 秒前后，首图应按原时刻开始淡入，约 10.4 秒可见正确首图。验证到此即可，无需录完整场。 |

若有失败，只修复并复验相关路径。前三阶段、第四阶段其他通过项不重测，不遍历照片数、不重拍整场、不另建验收框架。仅当实际修改影响其他已验收路径时说明依赖并补最小验证。不得重启或占用用户正在实测的相机、浏览器会话或服务。

## 用户同步实测与交回

用户在普通真人模式记录版本和同条件实数。A1 连续 10 次到主花至少 9 次成功、0 次误点火。A2 同组抽 3 次有效释放，首次可辨张开到首次光反馈逐次 ≤250 毫秒，另记主花启动时差。仅修平缓短看且不影响真人路径时，沿用 ff1d12e6 上的适用数据，不因提交号变化要求重测。本地 Codex 不代测、不把模拟或定性结论换算为成绩。实数未到就保留待补，不自行宣布第四阶段通过。

核对远端最新任务、复核记录、分支增量和本地未提交工作，保护已有改动，单写入者，不强推。仅本地验证，不使用 GitHub Actions 或托管 CI，不占用 7890。临时产物放工作目录并清理，不上传私人素材，不覆盖旧样片。

在 `codex/fireworks-2027` 提交推送，原 RESULT.md 置顶追加实现版本、改动范围、两种短看首播及重播和整场对照的实际观察、证据与未决项，保留历史。区分本地修复结果与用户 A1/A2，按 PASS / FAIL / INCONCLUSIVE / BLOCKED 如实记录。同步 Issue #6 的版本、回执与状态。**交回第四阶段修复候选后停止，等待复核。不进入 P1/P2，不合并、部署、发布或关闭 Issue。**
