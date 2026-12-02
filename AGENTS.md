# BrainTumor-Thesis 项目规则

- 使用 XeLaTeX 编译论文。
- 论文主入口为 `main.tex`。
- 模板核心文件为 `zjgsuthesis.cls` 和 `zjgsuthesis-numeric.bst`。
- 不得编造参考文献、实验数据、模型结果或研究结论。
- 写作阶段允许使用统一临时引用键 `\cite{TODO_CITE}`，不要求该键在 `references.bib` 中存在。
- 写作阶段允许使用统一图片临时引用键 `\ref{TODO_FIG}`，用于暂存尚未确定的图片编号或图片来源。
- 临时引用只表示待人工核验的文献或图片，不代表已经确定具体来源。正文完成后由作者在 Zotero 或其他文献管理工具中确认文献，并将临时引用替换为正式引用键。
- 最终定稿前，正文中的 `TODO_CITE` 和 `TODO_FIG` 必须全部完成替换，`references.bib` 中的正式条目必须经过人工核验。
- 正文内容放在 `chapters/`，研究笔记放在 `research/`，实验记录放在 `experiments/`。
- 修改后先检查 LaTeX 编译错误、未定义引用和页边界溢出。
- 编译生成文件放在 `build/`。


- 分割方法为 SegMamba。
- 目标检测方法为 DEIM。

- 每章使用独立目录，章节主文件负责组织小节文件。
