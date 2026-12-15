# WoW Logs 戰鬥分析

個人使用的 Warcraft Logs 戰鬥分析工具。貼上公開 report 網址，生成開荒檢討卡：
通用統計（把數、最久一把、最好進度、死亡統計、承傷技能排名）＋ Boss 專屬規則卡（M8 烏拉特克優先）。

## 使用方式

1. 到 https://www.warcraftlogs.com 登入，帳戶設定 → API Clients → 建立新 client，
   redirect URI 填本頁完整網址（必須完全一致，PKCE flow 需要）。
2. 開啟本頁，填 Client ID（公開資料），按「用 Warcraft Logs 帳戶登入授權」。
   本工具用 PKCE flow，不需要、也不儲存 client secret。
3. 貼上公開 report 網址（例如 https://www.warcraftlogs.com/reports/xxxx），按「開始分析」。
   可選填指定把數，留空分析全部。

## 注意

- 只支援公開 report（public API）。私人 report 需要 user 授權流程，暫未支援。
- M8 專屬卡（分傷人數、搬蛋、P2 拉線）需要用實際 log 校準技能 gameID 後才會自動判定，
  校準前會標示「待校準」。
- 本站為靜態頁面，經 GitHub Pages 發佈；頁面同 code 公開，但分析要用你自己帳戶授權。
- 切勿將 client secret 貼到對話或 commit 入 repo；PKCE 唔需要 secret。

## 開發

單一 `index.html`，無 build step。API：Warcraft Logs API v2 GraphQL
（`https://www.warcraftlogs.com/api/v2/user`，OAuth PKCE）。
