# Children English Comics Platform

面向儿童英语内容创作者，将公开视频理解、英语启蒙改写、两格漫画生成与教学材料生成串联为可审核的 AI 内容生产流程。

## 当前阶段

项目处于 PoC 技术可行性验证阶段，当前目标是跑通：

```text
YouTube 视频
→ 视频内容理解
→ 两格英语漫画剧本
→ 漫画生成
→ 教学材料生成
```

## 目录

- `docs/plans/`：项目定义与实施计划。
- `docs/poc/`：PoC 验证方案和结果记录模板。
- `poc/prompts/`：各链路节点的提示词版本。
- `poc/scripts/`：API 验证脚本。
- `poc/cases/inputs/`：测试样本说明。
- `poc/cases/outputs/`：本地生成物，默认不提交。
- `poc/results/`：结构化测试结果与结论。
- `tests/`：PoC 脚本的基础测试。

## 密钥安全

复制 `.env.example` 为 `.env` 后在本地填写 API Key。`.env` 已加入忽略规则，禁止提交真实密钥。
