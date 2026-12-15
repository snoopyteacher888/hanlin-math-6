# 數學六上學習樂園（翰林版）

四德學輔班學習樂園的六年級數學。學生回家用來「玩著複習」，每個單元只練最常錯的重點（依翰林版六上評量類題整理）。

網址：https://snoopyteacher888.github.io/hanlin-math-6/

## 🎡 樂園地圖（打開就是一張樂園平面圖）
- 每個單元是一個區域（色塊），點進去看這區的關卡和住在這裡的小動物（一區一隻，13 種動物輪流）。
- **玩完一關得到幾顆星，就得到幾份糧食**，只能餵這一區的小動物。按「餵牠吃」一次吃 1 份，吃 10 份就吃飽了（開心）。
- 每過一天飽足度 −5，大約兩天後又會肚子餓，要回來玩關卡再餵。
- 紀錄存在這台裝置（全班一起養）。設定（手機版／網頁版、注音、自動念題目、音效）在右上角 ⚙️。
- 動物圖放 `images/animals/aXX-hungry|eating|happy|food.webp`；還沒有圖時顯示灰色剪影。給畫圖 AI 的說明在 `docs/codex-animals.md`。
- 立體地圖（底圖 `images/park/bg.webp`、13 個設施 `images/park/t01～t13.webp`）：給畫圖 AI 的說明在 `docs/codex-park-map.md`。沒有圖時用色塊地圖。
- 程式：`js/parkcore.js`（區域、糧食、餵食、每天變餓的規則，有測試 `node tests/park.test.js`）、`js/park.js`（地圖和區域面板）。

## 程式在哪裡改
三、五、六年級的數學網站用**同一套程式**，只有 `js/site.js`（年級）和這個 README 不一樣。
- 遊戲、題目、樣式都在 [`nani-math-3`](https://github.com/snoopyteacher888/nani-math-3) 修改。
- 六年級的題目在 `js/questions56.js` 的 `G6`。
- 改好後在 `nani-math-3` 執行 `bash tools/sync.sh`，再到這個 repo commit。
- 遊戲玩法、注音、手機版／網頁版、說明頁的說明，請看 `nani-math-3` 的 README。

六年級預設不加注音（地圖上可以打開）；紀錄只存在這台裝置的瀏覽器。
