# X 内容研究与写作 Skills

| Skill | 用途 | 独立下载 |
| --- | --- | --- |
| x-collect | 将主题、链接或用户笔记整理为带来源编号和证据类型的素材 | [x-collect.zip](dist/x-collect.zip) |
| x-filter | 评估选题并传递排序、可用证据和待补证项 | [x-filter.zip](dist/x-filter.zip) |
| x-create | 根据选题和素材写短帖、Thread 或回复，保留逐帖正文 | [x-create.zip](dist/x-create.zip) |

## 安装

解压所需 ZIP，将其中同名目录放到 Codex 的 `~/.codex/skills/` 下。已经安装过同名 Skill 时，可先备份原目录。更新已有安装可只替换 `SKILL.md`，继续使用本机的个人画像和反馈状态。

三个 Skill 可分别调用。组合使用时，把 `MATERIALS_JSON` 交给 `x-filter`，再把 `FILTER_JSON` 与同一交接编号的素材交给 `x-create`。`x-create` 的可选反馈脚本只依赖 Python 标准库。

## 来源

基于 [kangarooking/x-skills](https://github.com/kangarooking/x-skills/tree/95f4c6e4221f785fbf13b4a365eb44771605c431)，按 [Apache License 2.0](LICENSE) 分发。三个 Skill 增加了 Codex 兼容说明与可追溯的结构化交接。每份 ZIP 均附上游许可证。
