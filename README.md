# 中壢高商 高三科系講座 大學端報名頁

© 中壢高商實習處就業組

- 大學端報名（發文給科大用）：https://clvscpractice1513.github.io/lecture-signup/

## 架構

| 部分 | 位置 |
|---|---|
| 報名頁 | 本 repository（GitHub Pages） |
| 資料 | 就業組公務帳號「科系講座主控表」→「大學端報名」工作表 |
| 後端 | 主控表的 Apps Script「公開版」部署（`config.js` 的 `API_URL`） |

這一頁放在 GitHub，是為了避開「瀏覽器同時登入多個 Google 帳號時，Apps Script 網頁打不開」的問題。學生報名、簽到、管理頁仍在主控表的 Apps Script 校內版。

## 每年要改的地方

不用改這個 repository。學年度、截止日、受邀學校、可選時段都在主控表「設定」與「時段」工作表修改，這一頁會自動讀取。

只有在 Apps Script 換了新的「公開版」部署網址時，才需要改 `config.js` 的 `API_URL`（一般用「管理部署作業 → 編輯 → 新版本」更新，網址不會變）。
