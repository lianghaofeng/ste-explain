# ste-explain

[![test](https://github.com/lianghaofeng/ste-explain/actions/workflows/test.yml/badge.svg)](https://github.com/lianghaofeng/ste-explain/actions/workflows/test.yml)

本插件约束 Claude 按 ASD-STE100 的结构规则撰写中文技术解释，适用于代码、diff、CI 结果与排查结论。ASD-STE100（Simplified Technical English）是航空维修手册使用的受控语言规范。核心规则包含一句一事、限制句长、一词一义、保留原文不确定程度，并在部件较多时附 Mermaid 图。默认取 Karpathy 于 2026 年 10 月提出的「80% of the way to ASD-STE100」档位。

## 1. 安装

### 1.1 在 claude.ai 添加

1. 打开 claude.ai 的 Customize > Plugins，选择 Add > Add marketplace，填入 `lianghaofeng/ste-explain`。
2. 在该 marketplace 中安装 ste-explain 插件。
3. 打开该 marketplace 的 Sync automatically，后续更新会自动同步到你的账号。

使用同一账号登录的 Claude Code 会在启动时同步插件。会话中出现 `Plugins changed. Run /reload-plugins to activate.` 提示时，运行 `/reload-plugins` 即可生效。

### 1.2 仅使用 Claude Code 命令行

```
/plugin marketplace add lianghaofeng/ste-explain
/plugin install ste-explain@ste-explain
```

### 1.3 依赖

脚本仅使用 Python 3 标准库。

### 1.4 自检

在仓库的 `skills/ste-explain/` 目录下运行：

```bash
python3 -m unittest scripts/test_ste_check.py
```

## 2. 用法

显式触发：

```
/ste-explain 解释这段 diff 改了什么
用 STE 解释这轮 CI 为什么失败
把这段改写成 80% STE
严格 STE：写这个脚本的操作步骤
```

若需将其设为日常默认，可在项目 `CLAUDE.md` 中添加一条规则：解释类回复按 `ste-explain` 的 80% 规则编写。

默认仅输出改写后的文本。当用户要求「看改动」时，输出包含「规则 / 改前 / 改后」的三列表格。

## 3. 规则一览

| 类别 | 内容 |
| --- | --- |
| 80% 基础规则（11 条） | 一句一事；单句不超过 45 字；主动语态；使用动词、不用名词化；一词一义；使用数字和场景、不使用比喻；顺序用清单、比较用表格；一段一主题且重点句放段首；术语首次出现定义；使用技术评审会可接受的正式用词；成文交付物使用书面语 |
| 100% 追加规则（6 条） | 每条指令单独成句并使用祈使句；不省略主语；不使用缩略语；安全类先写后果；每句对应一条事实，推断单独标注；条件在前、动作在后 |
| 优先守则（高于规则） | 保留不确定程度；不新增原因与机制；代码与报错原文不改；事实与推断分开标注；清楚即止；已合规文本保持原样 |
| 配图规则 | 三个以上相互作用的部件或存在状态变化时附 Mermaid 图，一图一事，箭头标注动词 |

完整规则表与取舍理由见 `skills/ste-explain/references/rules.md`，前后对照示例见 `references/examples.md`。

## 4. 脚本

`skills/ste-explain/scripts/ste_check.py` 负责三项确定性检查：

| 检查项 | 规则 | 输出格式 |
| --- | --- | --- |
| 句长 | 单个句号内字数超过上限（默认 45；CJK 字符计 1，ASCII 串计 1） | `文件:行号 [句长] 68 字，上限 45：<前 30 字>` |
| 同义词轮换 | 同一文档内同一组词出现两个以上，词组定义见 `references/synonyms.txt` | `文件 [同义词] 检查 / 校验 同组出现 2 个词：检查 第 12、30 行；校验 第 18 行` |
| 反面词 | 口语词、空洞强调词与直译造词，词表见 `references/banned-words.txt`，每条附替换建议 | `文件:行号 [反面词] 至关重要 → 重要` |

```bash
python3 scripts/ste_check.py 文件.md               # 仅输出提示，退出码为 0
python3 scripts/ste_check.py --strict 文件.md      # 命中时返回退出码 1，适用于提交钩子
python3 scripts/ste_check.py --json 文件.md        # 结构化输出
python3 scripts/ste_check.py --banned 行话表.txt 文件.md   # 叠加项目自定义反面词表，可重复传入
python3 scripts/ste_check.py --rules banned 文件.md       # 仅运行反面词检查，可选 length、synonym、banned
echo "文本" | python3 scripts/ste_check.py        # 从标准输入读取待检查文本
```

围栏代码块、行内代码、链接目标、引用块与 HTML 注释不参与检查。文档中如需成段引用反面词或长句示例，可用 `<!-- ste_check:off -->` 与 `<!-- ste_check:on -->` 标记忽略区间，单行忽略使用 `<!-- ste_check:skip -->`。

## 5. 范围边界

- 不包含 ASD 官方词典。该词典为英文，且官方禁止转载。
- 不涵盖 Karpathy 分级中的交互式 HTML 页面与讲解视频。
- 不用于创意与宣传文案。

## 6. 来源

- Karpathy，2026-10-02：https://x.com/karpathy/status/2105819303471976479
- danyuchn/asd-ste100-skill：https://github.com/danyuchn/asd-ste100-skill ，优先守则中「保留不确定程度」「不新增事实」的出处
- prithivrajmu/asd-ste100：https://github.com/prithivrajmu/asd-ste100 ，80% 规则化写法与配图约束的出处
- ASD-STE100 官方站：https://www.asd-ste100.org/

## 7. 许可证

MIT，见 LICENSE。
