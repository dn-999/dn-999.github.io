# Final Project A + B — GitHub Pages

兩個作品是獨立網站，各自有自己的 `index.html`，不需要安裝套件或建置工具。

## 作品

- [Final A：生態模擬](final-a/README.md) — [開啟網頁](final-a/index.html)
- [Final B：電梯模擬](final-b/README.md) — [開啟網頁](final-b/index.html)

## 發佈成兩個 GitHub Pages 網站

1. 在 GitHub 建立兩個 repository，例如 `final-project-a`、`final-project-b`。
2. 把 `final-a` 資料夾裡的檔案放到 A repository 根目錄；把 `final-b` 裡的檔案放到 B repository 根目錄。每個 repository 根目錄都要有自己的 `index.html`。
3. 在各 repository 開啟 **Settings → Pages**，選 **Deploy from a branch**、`main`、`/ (root)`，按 Save。
4. 等 Pages 部署完成後，GitHub 會顯示該作品網址。A、B 網站各有一個獨立網址。

也可以把 `final-a` 和 `final-b` 一起放在同一個 repository，並在 Pages 啟用後透過 `/final-a/`、`/final-b/` 路徑查看。

## 規格解讀

- A 的生產者與消費者各自向周圍八格或原地隨機移動；棋盤邊界不環繞。生產者每四個時間單位嘗試繁殖，消費者連續四個時間單位沒吃到生產者就死亡。
- B 每個時間單位隨機出現 0–2 人，總人數上限 150。電梯每兩個時間單位移動一層，容量 10。1F 呼叫按 `(載客數 + 3) × (樓層 + 1)` 選車；其他樓層呼叫選最近且仍有空位的車。停靠至少 2 個時間單位。
- B 的總等待時間是已搭上電梯乘客的候梯時間總和；平均候梯是總等待時間除以已搭乘人次。電梯使用量按課程投影片的 `(人數 + 3) × 樓層` 概念，在接載時累加。

