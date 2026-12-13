# 📖 日文單字複習庫（JLPT N3・N2 行動學習中心）

線上直開網址：**https://arakat.github.io/jp-study/**

## 包含內容
- **完整單字複習庫**（44 詞，含 NanamiNeural 真人發音、例句逐詞點擊解析、助詞用法說明、閃卡、漸進式 SRS、助詞填空專項測驗）：`https://arakat.github.io/jp-study/vocab.html`
- **每日 20 詞輕量包**（通勤秒開）：`https://arakat.github.io/jp-study/daily/day01.html`
- **每日 NHK 風格主題精讀短文**（點字跳播、變速跟讀）：`https://arakat.github.io/jp-study/nhk/`

## 日後更新方式
1. 在 Google 雲端硬碟 `JLPT日語學習/日文單字複習庫/` 用 `add_word_with_local_llm.py` 新增單字（呼叫本機免費 Qwen4）並自動重建 HTML。
2. 執行 `python3 publish_jp_site.py --push` 即可一鍵同步更新至 GitHub Pages（本機不留暫存檔）。
