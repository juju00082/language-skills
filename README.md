# language-skills

Agent skills for self-study language practice. Each skill is a folder with a `SKILL.md` file that an AI assistant can load and follow.

The default (`SKILL.md`) is in English. Explanations are meant to follow **whatever language the learner writes in**; example sentences stay in Korean or Japanese. A Chinese original of each skill is kept beside it as `SKILL.zh-CN.md`.

## Skills

| Folder | What it does |
| --- | --- |
| [topik-3-korean](topik-3-korean/SKILL.md) | A 24-week TOPIK II plan toward level 3 (PBT total 120/300). For learners who already read Hangul. Three to four sessions a week, 1–2 hours each: reading, then listening, then writing and timed full mocks. Not a speaking course. |
| [japanese-n1-reading](japanese-n1-reading/SKILL.md) | Every-other-day N2–N1 reading. Uses a real article (news / editorial / essay / business-economics, in rotation), then multiple-choice questions, vocabulary/grammar, and a 2–3 sentence Japanese response. Designed to be started by a scheduled routine. Never invents a fake article. |

Chinese versions: [topik-3-korean/SKILL.zh-CN.md](topik-3-korean/SKILL.zh-CN.md), [japanese-n1-reading/SKILL.zh-CN.md](japanese-n1-reading/SKILL.zh-CN.md).

## How to install and use

These follow the usual Agent Skill layout: one folder per skill, with `SKILL.md` at the top of that folder.

1. Clone or download this repository.
2. Copy the skill folder you want (`topik-3-korean` or `japanese-n1-reading`) into your assistant's **skills directory**. The exact path depends on the product; check that product's documentation for "skills" or `SKILL.md`.
3. Start a new chat and ask to begin a TOPIK study session or an N1 reading lesson. The assistant should pick up the skill from its description. If it does not, point it at the folder or attach `SKILL.md`.
4. Most tools load `SKILL.md` (the English file) by default. To use the Chinese text instead, point the assistant at `SKILL.zh-CN.md` or ask it to follow that file.

Progress logging is optional. The skills can write a short recap in the chat, or save the same structure in a notes app such as Notion if you ask them to.

### Notes

- For `topik-3-korean` listening, use official audio from the [TOPIK past-paper page](https://www.topik.go.kr/TWSTDY/TWSTDY0090.do). Model-generated text is not exam audio.
- For `japanese-n1-reading`, if the source article will not open, the skill should pick another piece or wait — not invent a story.
- Both skills wait for the learner to answer before giving keys or model answers.

### Study methods (inspired by Hanabira)

Some review habits — a due queue rated easy / medium / hard, sentence mining (save the word with its source sentence), level tags, short grammar-point cards, and a rough known-word coverage estimate — follow ideas used on [Hanabira](https://hanabira.org). The skills borrow *methods* only and do not copy Hanabira's lesson text. Hanabira's code is MIT-licensed; its in-house content is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (credit [hanabira.org](https://hanabira.org) if you use that content). Core study tools on the site are free; some tools for your own videos or text need a paid Supporter plan.

## License

[MIT](LICENSE). Copyright (c) 2026 juju00082.

---

## 中文说明

这是两个可供 AI 助手加载的语言学习 skill。默认的 `SKILL.md` 是英文，讲解应跟着学习者使用的语言走；韩语/日语例句保持原文。每个目录里的 `SKILL.zh-CN.md` 是中文原稿。

- **topik-3-korean**：24 周 TOPIK II 备考，目标 3 级（PBT 总分 120/300）。已会한글。每周 3–4 次、每次 1–2 小时，分阅读、听力、写作和模考，不练口语。
- **japanese-n1-reading**：隔日一次的 N2–N1 阅读。必须用真实文章（新闻 / 社论 / 随笔 / 商务经济轮换），再做选择题、词汇语法和 2–3 句日语回答。也可由定时任务启动。

**用法：** 把对应文件夹复制到你所用助手的 skills 目录（具体路径因产品而异，请查看该产品关于 skill / `SKILL.md` 的说明），然后在对话里请助手开始相应练习。多数工具会读取 `SKILL.md`；若要使用中文版，请指向 `SKILL.zh-CN.md`。

进度记录是可选的，可以只留在对话里，也可以写入 Notion 等笔记应用。听力请配合 [官网既出问题](https://www.topik.go.kr/TWSTDY/TWSTDY0090.do) 的音频。

部分复习方法（到期队列、整句摘录、等级标记、语法卡片、已知词覆盖率）参考了 [Hanabira](https://hanabira.org) 的做法，只借鉴方法，不复制其课文。许可为 MIT。
