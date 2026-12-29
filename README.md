# 選股分析器（網頁版）

網址：https://zhihao870102.github.io/stock-analyzer/

依 Graham、Fisher、Lynch 三本書的規則管理台股持股：持股總覽、角色配置、ETF 成分股穿透、風險檢查、找股票、買房與領息目標規劃。

- 和 Claude 版（https://claude.ai/artifact/SAoSMMbFtHtNqkz2vcKbi3）是同一份 `index.html`；不在 Claude 裡開啟時自動切換成網頁版。
- 股價、財報透過 twstock 連接器的公開入口 `/api/fetch` 即時抓取，這個入口只接受來自 `https://zhihao870102.github.io` 的網頁。
- 持股資料只存在你的瀏覽器（localStorage）；換裝置請用「現金與設定 → 備份與還原」。
- 綜合報告、配置討論、主動型 ETF 判讀等「請 Claude 分析」的功能只有 Claude 版能用。
- 本工具僅供參考，不構成投資建議。
