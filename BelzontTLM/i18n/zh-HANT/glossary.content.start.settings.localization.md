---
key: K45::XTM.vuio[glossary.content.start.settings.localization]
---
## 內建翻譯

XTM 載入英語作為每個受支援遊戲地區設定的基本語言。目前套件還包含葡萄牙語（巴西）與韓語 CSV 翻譯。

當翻譯後的鍵遺失或為空時，會使用英文 CSV 值。

## CSV 檔案

主要 **i18n.csv** 包含語言欄。只有當語言在主檔中沒有欄時，才使用單獨的語言檔，例如 **ko-KR.csv**。

CSV 檔案以製表符分隔，且需要標題列。請保持大括號等佔位符格式不變。當 CSV 值需要換行或製表符時，請使用文字序列 \n 與 \t。

## Markdown 術語表主體

長術語表條目在 **i18n/en-US** 下每個鍵使用一個 Markdown 檔案。其他語言可在自己的語言資料夾下覆寫個別條目。遺失的翻譯 Markdown 檔會自動保留英文正文。

每個 Markdown 檔需要包含 **key:** 或 **entry:** 的 frontmatter，後面跟著組裝好的在地化鍵。

Markdown 正文在 CSV 條目之後載入，因此 Markdown 檔會覆寫具有相同鍵的 CSV 值。

## 測試翻譯

使用 **Go To Translations 資料夾** 開啟已安裝的 XTM i18n 目錄。編輯檔案後，使用 **重新載入翻譯** 刪除並重建所有 XTM 在地化來源，而無需重新啟動遊戲。

![論壇、儲存庫與日誌資料夾捷徑旁有翻譯資料夾與重新載入按鈕的選項頁](coui://xtm.k45/UI/images/xtm-settings-localization-support.jpg)

若已開啟的文字在視覺上沒有刷新，請在重新載入後關閉並重新開啟該面板。
