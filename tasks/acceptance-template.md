# 任务验收模板

Codex 可用本模板对普通任务验收。跨模块任务安排独立复核，涉及数据、权限、安全、线上运行的高风险任务由用户或其指定验收者确认。小任务简要记录通过条件、验证证据和结论即可。

验收对照原始要求、实际改动和验证证据，按需查阅项目文档。远程交付检查本次指定提交，仅本地任务检查实际改动，只读任务检查证据及允许动作。

## 1. 基本信息

```text
项目名称：{{project_name}}
任务名称：{{task_title}}
目标分支：{{target_branch}}
远程仓库：{{repository}}
提交 Hash：{{commit_hash}}
Push 状态：已推送 / 未推送 / 不适用
验收时间：{{accepted_at}}
验收人：{{reviewer}}
```

## 1.1 正式任务与交付身份（适用时）

```text
Task Contract ID：{{task_contract_id}}
Task Contract Version：{{task_contract_version}}
Task Contract Hash：{{task_contract_hash}}
Task Contract Locator：{{task_contract_locator}}
Task Mode：{{investigation | implementation | validation | mixed}}
Contract Resolution：FOUND_EXACT / NOT_FOUND / AMBIGUOUS / HASH_MISMATCH
验收版本：{{指定提交或本地改动标识}}
```

正式任务先恢复原始约定并校验 Hash。共享复核时，必须能从复核者可访问的位置恢复完整原文。原文缺失、有歧义或校验不一致时，记录为受阻，等待原文恢复或新版本确认。远程交付需核对仓库、目标分支和本次指定提交。

## 1.2 独立复核（适用时）

```text
复核者和方式：{{reviewer_and_method}}
是否符合 Contract 允许范围：是 / 否 / 不适用
是否存在未经授权的 Subagent 写入：是 / 否
是否存在多个 Agent 并行修改共享源码：是 / 否
Codex 主代理是否检查最终 diff：是 / 否 / 无法确认
Codex 主代理是否执行最终验证：是 / 否 / 无法确认
复核发现及处理：{{findings_and_actions}}
高风险任务是否经用户或指定验收者确认：是 / 否 / 不适用
```

## 2. 远程协作基线核对

```text
是否基于远程最新代码开发：是 / 否 / 无法确认
是否已提交本轮修改：是 / 否 / 不适用
是否已推送到远程仓库：是 / 否 / 不适用
远程分支是否包含本轮提交：是 / 否 / 无法确认
```

需要远程交付时，确认目标分支包含本轮指定提交。只读或明确约定仅本地交付的任务，推送项填“不适用”。

## 3. 项目文档基线核对

```text
是否存在 AGENTS.md：是 / 否 / 不适用
是否存在 PROJECT_BASELINE.md：是 / 否 / 不适用
是否读取了任务相关 docs/ 文档：是 / 否 / 不适用 / 无法确认
AGENTS.md 是否仍反映项目长期边界：是 / 否 / 无法确认
PROJECT_BASELINE.md 是否仍反映当前阶段状态：是 / 否 / 无法确认
```

问题说明：

```text
{{project_document_baseline_issue}}
```

## 4. 规约一致性核对

```text
是否违反 constitution.md：是 / 否 / 无法确认
是否违反 runtime.md：是 / 否 / 无法确认
是否违反 AGENTS.md：是 / 否 / 无法确认
是否违反 PROJECT_BASELINE.md：是 / 否 / 无法确认
是否存在任务 Prompt 与长期规约冲突但未说明：是 / 否 / 无法确认
```

问题说明：

```text
{{regulation_issue_detail}}
```

## 5. 任务目标核对

逐条核对本轮任务目标。

```text
AC-01：{{稳定验收项 ID}}
requirement：{{合同原文或精确引用}}
result：PASS / FAIL / PARTIAL
evidence：{{Remote Commit 中的文件、测试或运行证据}}

AC-02：{{稳定验收项 ID}}
requirement：{{合同原文或精确引用}}
result：PASS / FAIL / PARTIAL
evidence：{{证据}}

AC-N：按合同实际数量继续，不得机械限制为三项。
```

`task_mode=investigation` 时改验收：检查是否未写入文件、未提交/推送、未越过读取范围，且返回证据覆盖每个 AC；不把“未推送”判为失败。

## 6. 修改范围核对

检查 Codex 是否只修改了允许范围内的文件。

```text
允许范围内修改：是 / 否 / 无法确认
发现无关修改：是 / 否 / 无法确认
发现大范围格式化：是 / 否 / 无法确认
发现无关依赖升级：是 / 否 / 无法确认
无关修改说明：{{scope_issue_detail}}
```

## 7. 代码质量核对

检查内容：

```text
是否存在重复代码：是 / 否 / 无法确认
是否存在过度设计：是 / 否 / 无法确认
是否存在魔法值：是 / 否 / 无法确认
是否破坏项目现有风格：是 / 否 / 无法确认
是否引入无关依赖：是 / 否 / 无法确认
是否可以用明显更少代码完成：是 / 否 / 无法确认
是否存在明显安全风险：是 / 否 / 无法确认
```

问题说明：

```text
{{quality_issue_detail}}
```

## 8. 构建与测试核对

```text
后端编译：通过 / 未通过 / 未执行 / 不适用
前端构建：通过 / 未通过 / 未执行 / 不适用
单元测试：通过 / 未通过 / 未执行 / 不适用
接口测试：通过 / 未通过 / 未执行 / 不适用
Docker 配置校验：通过 / 未通过 / 未执行 / 不适用
其他验证：{{other_validation}}
```

未执行的项目必须说明原因：

```text
{{validation_skip_reason}}
```

## 9. Docker 相关核对

仅当本轮涉及 Docker、部署、镜像、Compose 或运行脚本时填写。

```text
是否优先使用 Docker Compose：是 / 否 / 不适用
配置、数据、日志是否外置：是 / 否 / 不适用
可外挂的业务内容是否优先外挂：是 / 否 / 不适用
是否存在无必要重新构建镜像：是 / 否 / 不适用
是否修改 Dockerfile：是 / 否 / 不适用
是否说明重新构建镜像的原因：是 / 否 / 不适用
```

问题说明：

```text
{{docker_issue_detail}}
```

## 10. 功能验收

说明功能是否满足预期。

```text
功能完整性：通过 / 未通过 / 部分通过 / 不适用
异常状态处理：通过 / 未通过 / 部分通过 / 不适用
权限与数据范围：通过 / 未通过 / 部分通过 / 不适用
前后端字段一致性：通过 / 未通过 / 部分通过 / 不适用
文档同步：通过 / 未通过 / 部分通过 / 不适用
```

## 11. PROJECT_BASELINE.md 动态维护核对

验收者判断本轮是否改变项目当前状态。通过后由 Codex 按验收结论处理 `PROJECT_BASELINE.md`，记录新的已验收事实和后续需要的信息。

```text
本轮是否改变当前阶段目标：是 / 否 / 无法确认
本轮是否产生新的已验收事实：是 / 否 / 无法确认
本轮是否产生新的架构/接口/部署/数据决策：是 / 否 / 无法确认
本轮是否改变风险、限制或下一轮输入：是 / 否 / 无法确认
PROJECT_BASELINE.md 是否需要更新：是 / 否 / 无法确认
PROJECT_BASELINE.md 是否已经更新并提交：是 / 否 / 不适用 / 无法确认
是否需要将稳定事实沉淀到 docs/：是 / 否 / 无法确认
```

如果需要更新，必须明确写出更新要求：

```text
PROJECT_BASELINE.md 更新要求：
1. {{baseline_update_1}}
2. {{baseline_update_2}}
3. {{baseline_update_3}}

需要沉淀到 docs/ 的内容：
1. {{docs_update_1}}
2. {{docs_update_2}}
```

## 12. 风险评估

记录当前仍存在的风险。

```text
风险 1：{{risk_1}}
影响：{{risk_1_impact}}
建议：{{risk_1_suggestion}}

风险 2：{{risk_2}}
影响：{{risk_2_impact}}
建议：{{risk_2_suggestion}}
```

## 13. 验收结论

```text
验收结论：通过 / 需修改 / 受阻
原因：{{acceptance_result_reason}}
后续动作：{{next_action}}
```

如果验收通过且需要更新基线，记录更新方式和对应交付版本。

旧验收桥任务的结果字段以 [旧版验收模板](https://github.com/281947181/ai-cooperation-regulation/blob/5b29987ca3712f2cf0a5d58b00f77fee823f3fad/tasks/acceptance-template.md) 为准。

## 14. 退回修改要求

如果退回，必须明确：

```text
1. 必须修改的问题：{{required_fix}}
2. 不允许修改的范围：{{denied_change_scope}}
3. 重新提交后的验证要求：{{revalidation_required}}
4. 是否允许继续沿用当前方案：{{allow_current_solution}}
5. 是否必须重新提交并推送远程：是 / 否
6. 是否必须同步修正 PROJECT_BASELINE.md：是 / 否
```
