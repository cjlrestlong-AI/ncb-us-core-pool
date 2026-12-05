# Nora-AI 美股核心交易池篩選器

一個開箱即用、免 API Key 的美股核心交易池篩選工具。每日自動從官方與公開來源更新全市場 NYSE / NASDAQ 股票與 ETF 數據，協助快速篩出高流動性、避開複雜公司行動、同時不錯殺年輕投資人熱門標的的美股清單。

## 線上使用

開啟 GitHub Pages 網址即可直接使用（無需登入、無需填寫 API Key）：
`https://cjlrestlong-ai.github.io/nora-ai-us-core-pool/`

## 核心特色

1. **真實全市場數據，每日自動更新**
   - 透過 GitHub Actions（`.github/workflows/update-data.yml`）於每個美股交易日收盤後自動執行 `scripts/build_data.py`（純 Python 標準庫）。
   - 整合 **Nasdaq Trader 證券目錄**、**Nasdaq Screener API**、**Nasdaq 30 日真實歷史行情**、**Nasdaq 拆股日曆**、**SEC EDGAR 8-K**、**StockAnalysis IPO 日與 ETF AUM**。
   - 網頁內亦提供自動即時股價更新（免 Key 刷新當前頁面即時股價）。

2. **三層篩選引擎（避雷 × 不錯殺）**
   - **① 硬性剔除（預設開啟，可調）**：非主板、OTC 場外代號、SPAC（含 SEC SIC 6770）、PTP 合夥企業（IRS 1446(f) 10% 預扣稅）、權證／Unit／Rights／特別股／債券、近 24 個月或即將反向拆股、SEC 8-K 破產／退市預警、Nasdaq 財務異常、槓桿／反向／VIX ETF 與 ETN、虛擬資產個股與 ETF（獨立歸入專區）。
   - **② 量化門檻（即時可調）**：提供「Nora-AI 成長版」與「藍籌保守版」兩套方案，所有門檻可在側欄微調並即時重算。
   - **③ 熱門豁免（不錯殺年輕人熱門股）**：日均成交額達熱門門檻（預設 ≥ 1 億美元）或列於 `data/hot_list.json` 的標的，若只差市值／股價／上市月數／均量等軟門檻，會降為「待覆核」而非直接剔除；但硬性風險仍嚴格攔截。

3. **清晰易用的操作體驗**
   - 點擊任何標的展開詳情抽屜：查看真實 30 日 K 線蠟燭圖＋成交量、逐條規則檢查、一鍵直達 Yahoo / Nasdaq / SEC EDGAR / StockAnalysis。
   - 支援標記「我的持倉」（觸發准出時顯示 `no buy、可賣出`）、本機備註、一鍵複製代號、匯出 4 頁簽 Excel。

## 自訂熱門股清單

直接編輯 `data/hot_list.json` 即可增減熱門股與 ETF，下一次排程或手動觸發 Actions 後生效。

## 本機開發

```bash
# 重新建置數據
python3 scripts/build_data.py

# 啟動本機靜態伺服器
python3 -m http.server 8080
```
