# 翻译指南

1. 首先选择你要翻译的章节，然后在 [Issues](https://github.com/aliyun-apsarax-translators/aria/issues) 页面创建一个 issue 声明认领自己要翻译的章节。这样做的目的：
    - 避免大家同时翻译相同的内容；
    - 一般情况下我们尊重个人的翻译进度和时间安排，但是如果一个 issue 长期没有交付翻译内容导致整体进度阻塞，那么团队有权利谨慎地收回该章节的翻译机会给其他更多的人。
2. 完成翻译：
    1. 点击“fork”按钮将该仓库 fork 到自己的个人空间 (如 https://github.com/Jinjiang/aria)。
    2. 在自己的个人空间编辑 `aria/aria.html` 文件，找到你要翻译的章节，直接在这个 HTML 文件中进行翻译。
        - 已经编辑该仓库的团队成员也可以选择直接在该仓库创建一个分支来进行翻译，但切记不要直接在 `gh-pages` 分支上修改。
    3. 提交之后，创建一个 pull request 到这个仓库的 `gh-pages` 分支。
    4. 至少 1 人 review 并 approve 之后，以 merge 的方式完成合并。
3. 注意事项和必要辅助信息：
    - 切记不要将翻译的 pull request 创建到 `w3c/aria` 仓库，而要创建到这里，即 `aliyun-apsarax-translators/aria`。
    - 分支 `1.1` 是保留下来的英文原版，方便大家对照翻译 (文件链接：https://github.com/aliyun-apsarax-translators/aria/blob/1.1/aria/aria.html)
    - 认领的章节颗粒度可以自行把握，可以是一个很小的小节，也可以是比较大的一级标题，或一个章节范围。但一旦认领之后，请务必保证自己可以及时翻译完毕。