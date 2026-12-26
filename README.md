# 椒盐 AI 评论

把一条新闻、一张截图，或者刚买的耳机丢给 AI，问问椒盐会怎么说。

这是一个写中文评论的 Skill。它会从仓库收录的「不要糖醋放椒盐」频道原帖中选出几条相似的例子，参考椒盐关注的细节、判断问题的方式和说话的语气，写一条新的评论。

## 试试看

```text
$jiaoyan-comment 评价一下椒盐用 AI 把自己做成了一个 Skill 这件事
```

**AI 生成示例**

> 我在想以后我和这个 Skill 对同一件事情的看法不一样
>
> 群友会不会觉得我这个是盗版的（

也可以带上自己的感觉，或者告诉它事情有了后续。

```text
$jiaoyan-comment 新耳机盒能显示歌词，宣传片里旁边的手机也亮着，显示的是同一句。评价一下这个设计。
```

```text
$jiaoyan-comment 上次吐槽那个公交站牌不显示末班车，今天去看已经修好了，倒计时也准了。挺开心的，写一句。
```

## 文案来源

**样本里的原帖文案全部由椒盐（Moriafly）本人撰写**，最初发布于 Telegram 频道[「不要糖醋放椒盐」](https://t.me/saltplayerupdate)。

从 2024 至 2026 年的 90 条帖子中整理了 92 段样本。每段都附有日期和原帖链接，节选也有标注。样本文件的引用块里是椒盐的原文，旁边的阅读提示用于说明这段话的写法。

[新闻与事件](references/events.md) · [产品体验](references/products.md) · [界面设计](references/design.md) · [系统与商店](references/platforms.md) · [AI](references/ai.md) · [软件与音频](references/software.md) · [生活日常](references/life.md)

[写作指令](SKILL.md)和样本阅读提示由 AI 辅助整理。Skill 在写作时参考这些样本，无需微调模型。生成的评论是 AI 拟稿，不代表椒盐本人的实际经历或观点。引用椒盐的原话时，请以链接中的原帖为准。

## 安装

以 Codex 为例，在终端运行以下命令，将仓库放到个人技能目录。

```sh
git clone https://github.com/Moriafly/jiaoyan-comment.git "$HOME/.codex/skills/jiaoyan-comment"
```

在新会话里输入 `$jiaoyan-comment`，后面跟上你要评论的内容。Skill 只生成文案，不会自动发布。

## 许可证

Copyright © 2024–2026 Moriafly

本仓库采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)，与 [SaltPlayerSource](https://github.com/Moriafly/SaltPlayerSource/blob/main/LICENSE) 使用相同的许可条款。
