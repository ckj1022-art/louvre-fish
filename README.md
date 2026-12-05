# 羅浮宮奇幻魚特展

小朋友畫的 327 幅奇幻魚，掛在一座仿巴黎羅浮宮的 3D 等角模型展場裡，可以拖曳、縮放、切換白天和夜晚，點畫作看大圖。

展場設計：Ray Chen／陳耿睿

---

## 資料夾裡有什麼（共 92 個檔案，可以一次上傳）

| 檔案 | 說明 |
|---|---|
| `index.html` | 整個展場網頁（3D 場景、作品資料、介面都在這一個檔案裡） |
| `atlas/a0.jpg`～`a5.jpg` | 掛在牆上的作品縮圖（6 張） |
| `pack/p00.jpg`～`p81.jpg` | 作品大圖，每 4 幅拼成一張（82 張），點畫作時才會載入那一張 |
| `.nojekyll` | 讓 GitHub Pages 照原樣放上網（電腦上可能是隱藏檔，找不到可略過） |
| `老師查詢說明.md` | 給老師看的：怎麼找到自己班上的作品 |

網頁用到的 three.js 和字型是從網路上的公用伺服器載入，所以要連上網路才看得到。

---

## 放上 GitHub Pages（免費網址）

1. 登入 GitHub，右上角 **＋ → New repository**。
2. Repository name 填 `louvre-fish-gallery`（只能用英文、數字和 `-`），選 **Public**，按 **Create repository**。
3. 在新倉庫頁面點 **uploading an existing file**。
4. 打開解壓縮後的 `louvre-fish-gallery` 資料夾，**把裡面的東西全選**（`index.html`、`README.md`、`老師查詢說明.md`、`atlas` 資料夾、`pack` 資料夾），一起拖進網頁的上傳框。
   - 要拖「資料夾裡面的東西」，不要拖外層的 `louvre-fish-gallery` 資料夾本身。
   - 建議用 Chrome 或 Edge，拖資料夾比較不會出問題。
5. 等檔案都出現在清單裡（總共 92 個），按下方綠色 **Commit changes**。
6. 到倉庫的 **Settings → Pages**：Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**。
7. 等 1～3 分鐘，頁面上方會出現網址：`https://你的帳號.github.io/louvre-fish-gallery/`

上傳後，在倉庫首頁應該看得到 `index.html` 和 `atlas`、`pack` 兩個資料夾在同一層。如果 `index.html` 被包在另一個資料夾裡，網址打開會是 404，要把檔案移到最外層。

### 之後要更新

把新的 `index.html`（或新增的圖片）再上傳一次、覆蓋舊檔即可，大約 1 分鐘後生效。手機看到舊版時，重新整理一次。

---

## 隱私說明

- 網頁上不顯示任何作者姓名，作品依來源分在 A～Y 區和綜合區。
- 作品圖片上原本寫的小朋友名字，已在處理圖片時遮掉。
- 哪位老師是哪一區的對照資料，請自己保存，不要上傳到 GitHub。

---

## 創作聲明

本展的 327 幅奇幻魚，都是小朋友親手畫的作品，著作權屬於原作者。每幅作品的魚名與介紹，是依畫面內容寫的趣味短文，僅供欣賞。展場配置參考巴黎羅浮宮，建築、人物與擺設皆為示意。

Design by Ray Chen／陳耿睿
