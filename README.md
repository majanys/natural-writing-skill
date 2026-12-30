# natural-writing · 去 AI 味

A skill for AI assistants that edits Chinese, English and Swedish text so it sounds like the person sending it.

一个给 AI 助手用的写作技能，支持中文、英文和瑞典语。

## 中文说明

市面上很多“去 AI 味”工具只做换词。这个技能先找缺失的事实：哪一段没有数字、人名、场景或观点，就先问作者，再改句子。它不会替你编故事。

**适合：** 邮件、求职信、LinkedIn、小红书、公众号、视频口播稿、长文。

**安装：**

- Claude：下载本仓库，把 `skills/natural-writing` 文件夹压缩成 zip，在 Claude 的技能设置里上传。
- Claude Code：把 `skills/natural-writing` 文件夹复制到 `~/.claude/skills/`。
- 其他工具：把 `SKILL.md` 的内容作为写作指令粘贴进去。

**使用：** 直接说“帮我去 AI 味”，后面贴上文字。附上两三段你自己写的东西，效果会更像你。

**做不到的事：** 不保证通过 AI 检测，也不帮人隐瞒使用了 AI。

## English

Many "humanizer" prompts only swap words. This one looks for missing facts first. If a paragraph has no number, name, scene or opinion, it asks the author before touching the style, and it does not invent anything.

**Install**

- Claude: download this repository, zip the `skills/natural-writing` folder and upload it in Claude's skill settings.
- Claude Code: copy `skills/natural-writing` into `~/.claude/skills/`.
- Other tools: paste the contents of `SKILL.md` as writing instructions.

**Use:** say "make this sound less like AI" and paste your text. Two or three samples of your own writing help it match your voice.

**What it won't do:** promise to beat AI detectors, or help anyone hide that they used AI.

## Source and credits · 来源

Adapted from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) by WikiProject AI Cleanup (Wikipedia text is CC BY-SA 4.0). This is an independent project, not affiliated with Wikipedia. The Chinese and Swedish rules are our own additions. Drafted with the help of Claude.

改编自维基百科的 AI 写作特征页面。中文和瑞典语规则为自行整理。本项目由 Claude 协助起草，与维基百科无隶属关系。

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
