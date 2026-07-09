# my-senior-architect-review

一个 Codex skill，用于在需求、架构方向、接口合同、数据模型、权限边界、工作流重构和长期演进决策进入计划或实现之前，先做一次资深架构师挑战评审。

它的核心不是“多给一个观点”，而是坚持不迎合：不把用户偏好、模型惯性或礼貌性附和伪装成架构判断。

## 适用场景

- 新需求、架构变更、技术路线选择。
- API 合同、数据模型、权限边界、状态流转。
- 可靠性、可观测性、部署形态、回滚策略。
- 跨模块、跨服务、跨仓库或难回退的长期演进决策。

## 核心机制

这个 skill 结合三层判断：

- 第一性原理：先还原真实问题，而不是默认接受提案。
- 系统边界：检查所有权、信任边界、数据流、权限、一致性、部署和回滚。
- Toulmin-lite：用轻量论证链检查主张、证据、推理桥梁、例外/反驳和结论强度。

## 输出结论

评审必须明确给出四类结论之一：

- `支持`
- `有条件支持`
- `不建议`
- `需要澄清`

如果证据链薄弱，不能给出强结论；必须降级为 `需要澄清` 或 `有条件支持`。

## 安装

把本仓库放入 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/tianyuegithub/my-senior-architect-review.git ~/.codex/skills/my-senior-architect-review
```

然后在对话中使用：

```text
$my-senior-architect-review
```

## 介绍手册

配套介绍页面：  
https://tianyuegithub.github.io/senior-architect-review-guide/

## 作者

田越 [@tianyuegithub](https://github.com/tianyuegithub)

## License

MIT
