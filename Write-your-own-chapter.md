# 想自己写小说正文，从哪里开始？

书童 Pagekin 是桌面小说写作软件。假如你已经想好了开头那句「她把车票折了两次」，先看这句话现在放在哪里。下面依据 1.5.6 的功能说明，按章节状态选入口。

| 你手里有什么 | 可以怎么做 | 先核对什么 |
| --- | --- | --- |
| 只有章纲，正文还是待写 | 想从空白页直接动笔，可关注[空白正文编辑需求](https://github.com/EthanYoQ/Pagekin/issues/1459)。目前没有从该版说明核实到直接入口。先在自己的编辑器保留文字。 | 不要为了找编辑框去删蓝图。 |
| 已在外部写完一部稿子 | 在独立练习作品里选「我的原稿」，查看分章预览。已写好的章节按定稿导入。 | 先看章数和第二章开头。这里介绍的是整稿导入，不能据此假定会安全填入已有作品的某个空章。 |
| 页面里已有草稿 | 可以直接改正文，把第一句换成自己的写法。 | 草稿的「删除这一稿…」不进回收站。 |
| 已经定稿 | 选「重新打开修改」，在复制出来的稿件里改。再次定稿前先读影响清单。 | 旧定稿留在版本历史里。 |

## 用练习稿试一次

打开[分章样稿与两张预览图](https://github.com/EthanYoQ/Pagekin/tree/master/docs/examples/grayglass-import)。样稿是英文，截图来自 1.5.3。正文相同，标题只有章名时预览为一章，标题含编号时为两章。用两章那份在练习作品里核对第二章标题 Locker Nine，然后再决定是否导入。不要把练习稿混进正在连载的书。

改写时可以做一次小测试。原句「她把车票折了两次」，改成「她把车票撕成两半」。如果下章还要凭完整的票上船，先决定是保留折票，还是补写她如何登船。这是改稿示例。想看实际操作，可看[中文审稿演示](https://www.orz.md/ai-novel-writer/demo/?utm_source=github&utm_medium=wiki&utm_campaign=wiki_manual)。

[核对 1.5.6 导入和版本历史说明](https://github.com/EthanYoQ/Pagekin/blob/v1.5.6/docs/guide/features.zh.md)

## English

Pagekin is a desktop app for novelists. Where you can edit depends on what you already have.

- **Outline only.** The [request for starting with a blank chapter](https://github.com/EthanYoQ/Pagekin/issues/1459) describes this case. The 1.5.6 guide does not confirm a direct blank editor here. Keep your prose separately.
- **A manuscript in another editor.** Try [the two sample files](https://github.com/EthanYoQ/Pagekin/tree/master/docs/examples/grayglass-import) in a practice project. Check the chapter count before importing. Manuscript import creates finalized chapters. Do not assume it will fill one empty slot in a live novel.
- **An existing draft.** Edit the words directly. Deleting a draft skips the trash.
- **A finalized chapter.** Choose Reopen to edit. Check downstream effects before finalizing the replacement. The previous final remains in version history.

Try replacing “She folded the ticket twice” with “She tore the ticket in half.” If the next chapter requires an intact ticket, which scene would you change? See [the English continuity walkthrough](https://www.orz.md/en/ai-novel-writer/chapter-continuity/?utm_source=github&utm_medium=wiki&utm_campaign=wiki_manual).
