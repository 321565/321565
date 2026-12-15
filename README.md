# 321565

我喜欢把「哪里不对」追到具体的一行、一张表、一个文件。下面这些小工具都能在本地用。

I like tools that point to the exact row, file or line of HTML worth checking. You can run all of these locally.

### [Refund Lens](https://github.com/321565/refund-lens) · 退款对账

一笔订单收了 120，分两次退了 70 和 60.50。多退的 10.50 是怎么来的？点开示例里的 `SO-1041`，就能看到原表的两行记录。

When one order has several refunds, it’s easy to miss an overpayment. Pick an order to see the numbers side by side, then export the ones you want to check.

[试试示例数据 · Try the sample](https://321565.github.io/refund-lens/)　·　JavaScript

### [Site Trace](https://github.com/321565/site-trace) · 网站发布前检查

文件名是 `Cover.svg`，网页里却写成了 `cover.svg`。自己电脑上看着没问题，上线才发现图丢了。这个工具会告诉你该改哪一行。

Check a static site before publishing. The report shows missing files, links that jump to the wrong folder, and headings that no longer match their links.

[打开交互报告 · Explore the report](https://321565.github.io/site-trace/)　·　Python

### [Workshop Check](https://github.com/321565/workshop-check) · Steam 创意工坊更新对比

昨晚还能玩的模组，今天更新后多了哪些文件？保留一份检查记录，下次更新就能对比。遇到需要留意的文件，还能查到它属于哪个模组。

Compare two snapshots of your Workshop folder. See which mod added or changed a file and what caught the checker’s attention. It won’t remove anything or guarantee a mod is safe.

[打开演示报告](https://321565.github.io/workshop-check/) · [Explore the report in English](https://321565.github.io/workshop-check/#en)　·　Python

### [Entry Review](https://github.com/321565/entry-review) · 报名表复核

两个人共用一个邮箱报名，按邮箱去重就会少算一个人。这个工具按报名编号核对，遇到同一笔报名写着两种付款状态，会把两行都留给你查。

Two runners can share one email. Compare registration exports by form and entry ID, then trace any conflicting payment labels back to the original rows.

[查看示例和运行说明 · Try the CSV example](https://github.com/321565/entry-review#readme)　·　Python

### [Hook Replay](https://github.com/321565/hook-replay) · 订单通知回放

快递已经发出，系统才收到“已打包”的通知。在示例里连跑两次，你能看到为什么订单没有退回旧状态，哪些通知需要人工核对。

An order has shipped, but a delayed update says it’s still being packed. Replay the same eight events twice and see why the second run changes nothing.

[逐条看处理结果 · Follow the eight events](https://github.com/321565/hook-replay#readme)　·　Python · SQLite

---

这些是个人项目，开发时用到了 AI。示例数据都是虚构的。  
Personal projects built with AI assistance. All sample data is fictional.
