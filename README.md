# 沉沉淀淀又一天

> 我现在想沉淀出属于我的 Skill，我应该怎么做？

你不用先写一份流程。给 AI 看你能分享的规范、挑几段以前的对话，或者只聊聊上次怎么把一件活儿做完。它会先找出值得做的事，问你想从哪件开始，再陪你做出一份可以试用的 Skill。

**[下载完整 Skill](https://raw.githubusercontent.com/olafifi/why/v4/skill.zip)**　·　**[复制普通聊天版](https://github.com/olafifi/why/blob/v4/prompt.txt)**　·　[查看全部规则](https://github.com/olafifi/why/tree/v4/describe-a-decision)

## 选一种开始

| 你手头有的东西 | 可以直接这么说 |
| --- | --- |
| 一批项目规范 | 帮我看看这些规范里有几件工作值得做成 Skill。哪几份资料说的是同一件事？给我看依据，等我选。 |
| 几段和 AI 的对话 | 看我挑出来的这些记录。换了件事，我还在反复提醒 AI 什么？ |
| 不发资料，目标也没想好 | 你来问我。先聊平时反复做的活儿，或者步骤多、每次做法又差不多的事。一次问一个问题。 |
| 我已经知道想做什么 | 我想做一份交接检查的 Skill，需要我告诉你什么？ |

**只想先试一次。** 打开[普通聊天版](https://raw.githubusercontent.com/olafifi/why/v4/prompt.txt)，把全文复制给你常用的 AI。已经有目标就把目标加在最后。这个版本能在对话里引导你，完整的安装包还带有制作、迭代和复盘说明。

**工具支持 SKILL.md。** [下载压缩包](https://raw.githubusercontent.com/olafifi/why/v4/skill.zip)，按工具的方式导入整个 `describe-a-decision` 目录，保留里面的子目录。如果你用的工具支持从 GitHub 安装，可以把下面这段话发给它。

```text
请从 https://github.com/olafifi/why/tree/v4/describe-a-decision 安装这份完整的 Skill。已有同名版本时，先告诉我差异，别直接覆盖。装好后，告诉我可以怎样开始沉淀一份自己的 Skill。
```

也可以在支持点名调用的工具里说「用 $describe-a-decision 帮我看看，哪些工作值得做成 Skill？」

不同工具能读取的记录不同。可以选取本工具能看到的工作记录，或从其他工具导出、粘贴脱敏片段。请只提供你有权让当前工具处理的材料。没有文件权限、没有记录、或者不想给资料，都可以口述。

## 选好一件事以后

比如交接。两份文档分别写了交接清单和接收确认，仍然可能只需要一份「交接检查」。AI 会问你还没写清楚的一步。

> AI 问「清单发出去了，就算交接完了吗？」
>
> 你说「得等接手的人确认。没回我，就先标成待确认。」

下一次就可以这样试。「清单周三发出，接手人还没回复。这次交接到哪一步了？」结果应该是「待确认」。拿到一份 `SKILL.md` 和一段能直接贴进聊天的指令后，用自己的例子再试。已有同类 Skill 时，可以只补一条。一次性的选择不必写进规则。

## 平时留个习惯

每次刚做完一件事，在原对话里接着问一句。

> 换一件同类工作，刚才哪几步你还得照做？只为这次改的先挑出去。值得留下的，先跟我确认。

需要时，也可以[盘点已有 Skill 或复盘交付](describe-a-decision/references/daily-review.md)，或者[给自己的 Skill 加上按使用次数回顾的步骤](describe-a-decision/references/write-skill.md)。安装和单次使用都不会开启定时任务。定期复盘需要你另外提出，确认时间、范围和可访问的资料，且工具本身支持。

## 版本与核对

v4 增加从多份规范中发现工作的办法，支持跨工具提供记录和纯口述，不再默认邀请开启定时复盘。同名升级前请先备份自己改过的内容。

完整安装包 `skill.zip` 共 11,486 字节，包含主文件、两份参考说明和工具配置。SHA-256 为 `e527426a9ef50ebb1ab2bf767255c2fa989cbf7bbf061f7dfda382800063dbdf`。

历史版本　[v3.3](https://github.com/olafifi/why/tree/v3.3)　·　[v3.2](https://github.com/olafifi/why/tree/v3.2)　·　[v3.1](https://github.com/olafifi/why/tree/v3.1)　·　[v3](https://github.com/olafifi/why/tree/v3)　·　[v2](https://github.com/olafifi/why/tree/v2)　·　[v1](https://github.com/olafifi/why/tree/v1)
