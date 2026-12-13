# 元提示词架构师 · Meta Prompt Architect

把需求写成可以直接使用的提示词，或对照旧稿和失败样例修复具体问题。

An agent skill for writing, reviewing, and repairing prompts while preserving existing interfaces and testing observable behavior.

## 怎么用

| 你想要的结果 | 可以这样说 | 默认交付 |
|---|---|---|
| 新建提示词（A） | 给我写一个生成管理层周报的提示词 | 可复制的提示词和影响使用的假设 |
| 优化已有提示词（B） | 改好这段提示词，保留原来的变量和输出字段 | 改写版和关键变化，有失败样例时附复测预期 |
| 只有正文 | 只给提示词 | 纯提示词正文，不附报告或围栏 |
| 只读审计 | 只审计，不改写 | 按影响排序的问题、依据和修复方向 |
| 完整报告 | 完整模式 B，给我全量对照和回归用例 | 诊断、改写、逐项对照、静态评分、用例与风险 |

“请只返回 JSON”可以约束本次回答。“让目标模型只返回 JSON”则约束提示词的执行结果。两者可以同时指定。需要沿用模板时，直接贴出变量名、字段名和一个有效样例。

## 示例

**从需求创建**

```text
用 $meta-prompt-architect 写一个单轮提示词，根据每周素材生成给管理层的中文周报。
只写风险、决定和下一步，正文最多 600 字。缺少数据时不要补造。
```

**修复失败样例并保留接口**

```text
用 $meta-prompt-architect 优化「从 {{record}} 里提取到账金额，没找到就填 0」。
输入“应收 12 元，到账待核”被填成了 0。保留变量名。
目标模型只返回 JSON 对象，唯一键 amount_fen，单位为分，未知为 null。
请给出改写版，以及明确零元与未知金额两个用例。
```

**只检查一个问题**

```text
用 $meta-prompt-architect 只看这段提示词的格式冲突，不要改写，也不用打分。
「只输出 JSON。最后另写一段解释。」
```

## 安装到 Codex

要安装远端仓库中的版本，请在终端使用 Git。

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/gnipbao/meta-prompt-architect.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/meta-prompt-architect"
```

然后新建 Codex 会话，确认 Skill 列表中出现 `meta-prompt-architect`。目标目录已存在时，先检查其中的本地修改，避免更新时覆盖本地版本。

也可把仓库克隆到其他目录，再将完整文件夹放入所用 Agent 支持的 Skill 目录。必须一并保留 `references/` 与 `examples/`，不能只复制 `SKILL.md`。其他 Agent 的加载方式以其实际支持为准。

## 规则与验证

- [主文件](SKILL.md)规定任务选择、澄清条件和交付格式。日常使用不要求额外的打分报告。
- [构建蓝图](references/prompt-blueprint.md)提供消息分层、变量、数据边界、事实依据和工具失败处理示例。
- [审核量表](references/review-rubric.md)说明六项硬门、五维评分、证据等级和完整报告。静态检查无法证明运行稳定或事实正确。
- [回归用例](examples/retest-prompts.md)给出模拟请求和检查条件。要验证实际运行，请在获准的目标环境中测试，保留脱敏输出，区分设计预期、静态走查和实际结果。

## 贡献

欢迎提交 Issue 或 Pull Request。报告行为问题时，请提供脱敏后的输入、期望行为、实际输出及所用模型或运行环境。不要上传密钥、私人资料或原始私有会话。涉及规则修改时，请同时给出一个原成功用例和一个针对修改的边界用例。

## 许可

[MIT](LICENSE) © 2026 [gnipbao](https://github.com/gnipbao)
