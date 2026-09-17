---
key: K45::XTM.vuio[glossary.content.start.settings.localization]
---
## 内置翻译

XTM 为每个受支持的游戏区域设置加载英语作为基础语言。当前包还包含葡萄牙语（巴西）与韩语 CSV 翻译。

当翻译键缺失或为空时，使用英文 CSV 值。

## CSV 文件

主文件 **i18n.csv** 包含各语言列。仅当某种语言在主文件中没有列时，才会使用单独的语言文件（如 **ko-KR.csv**）。

CSV 文件以制表符分隔，并需要表头行。请保持花括号等格式占位符不变。当 CSV 值需要换行或制表符时，使用字面量序列 \n 与 \t。

## Markdown 术语表正文

较长的术语表条目在 **i18n/en-US** 下每个键对应一个 Markdown 文件。其他语言可在各自语言文件夹下覆盖单个条目。缺失的翻译 Markdown 文件会自动保留英文正文。

每个 Markdown 文件需要包含 **key:** 或 **entry:** 后接组装好的本地化键的 frontmatter。

Markdown 正文在 CSV 条目之后加载，因此同键的 Markdown 文件会覆盖 CSV 值。

## 测试翻译

使用**打开翻译文件夹**打开已安装的 XTM i18n 目录。编辑文件后，使用**重新加载翻译**可移除并重建所有 XTM 本地化源，无需重启游戏。

![选项页：翻译文件夹与重新加载按钮，旁为论坛、仓库与日志文件夹快捷方式](coui://xtm.k45/UI/images/xtm-settings-localization-support.jpg)

若已打开的文本视觉上未刷新，请在重新加载后关闭并重新打开该面板。
