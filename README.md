# 回測 SOP

交易策略的回測、檢查、改良與重新設計流程，給 Claude 使用。只有方法，不含策略、行情資料和 EA。

## 安裝（只要做一次）

**Claude 桌面版**
1. 打開外掛（Plugins）頁面，選 Add marketplace，貼上這個專案的網址。
2. 安裝 `backtest-sop`。
3. 打開這個市集的 Sync automatically，之後會自動更新。想馬上更新就按 Check for updates。

**Claude Code 終端機版**

    /plugin marketplace add thelc0129/backtest-sop
    /plugin install backtest-sop@backtest-sop-market

自動更新預設是關的：輸入 `/plugin`，到 Marketplaces 分頁選 `backtest-sop-market`，打開自動更新。

## 使用

在你放策略的資料夾開 Claude，說「回測SOP」。

你的規矩會存在那個資料夾的 `backtest-sop-data/my-rules.md`，更新不會動到它。

## 以前用 zip 安裝過

先備份你填過的 `my-rules.md`，放到工作資料夾的 `backtest-sop-data/` 裡，再移除舊的 skill，免得新舊兩份同時存在。
