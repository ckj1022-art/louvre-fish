# 羅浮宮奇幻魚特展

小朋友畫的 320 幅奇幻魚，掛在一座仿巴黎羅浮宮的 3D 等角模型展場裡，可以拖曳、縮放、切換白天和夜晚，點畫作看大圖。

展場設計：Ray Chen／陳耿睿

---

## 資料夾裡有什麼

| 檔案 | 說明 |
|---|---|
| `index.html` | 整個展場網頁（3D 場景、作品資料、介面都在這一個檔案裡） |
| `atlas/a0.jpg`～`a4.jpg` | 掛在牆上的作品縮圖（5 張大圖拼在一起，載入比較快） |
| `full/*.jpg` | 每一幅作品的大圖，共 320 張，點畫作時才會載入 |
| `.nojekyll` | 告訴 GitHub Pages 不要另外處理這些檔案，照原樣放上網 |
| `老師查詢說明.md` | 給老師看的：怎麼快速找到自己那一區的作品 |

網頁用到的 three.js 和字型是從網路上的公用伺服器（cdnjs、jsdelivr、Google Fonts）載入，所以要連上網路才看得到。

---

## 放上 GitHub Pages（免費網址）

### 方法一：用網頁上傳（不用裝軟體）

1. 登入 GitHub，右上角 **＋ → New repository**。
2. Repository name 填 `louvre-fish-gallery`（可以自己取，只能用英文、數字和 `-`），選 **Public**，按 **Create repository**。
3. 在新的倉庫頁面點 **uploading an existing file**。
4. **分批上傳**：GitHub 網頁一次最多 100 個檔案，所以分幾次：
   - 第 1 次：把 `index.html`、`README.md`、`老師查詢說明.md`、`.nojekyll` 和整個 `atlas` 資料夾一起拖進去，按 **Commit changes**。
     （`.nojekyll` 在電腦上可能是隱藏檔；Mac 在 Finder 按 `Cmd + Shift + .` 就看得到。真的找不到也沒關係，可以略過。）
   - 第 2～5 次：打開 `full` 資料夾，**每次選大約 80 張**，連同 `full` 資料夾拖進去（或拖整個 `full` 資料夾也可以，但超過 100 個檔案時 GitHub 會要你分批）。每批都按 **Commit changes**。
   - 檔案要放在 `full/` 這個資料夾底下，名稱不能改。
5. 到倉庫的 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**
6. 等 1～3 分鐘，頁面上方會出現網址，長這樣：
   `https://你的帳號.github.io/louvre-fish-gallery/`

### 方法二：用 GitHub Desktop（檔案多時比較快）

1. 安裝 GitHub Desktop 並登入。
2. **File → New repository**，名稱填 `louvre-fish-gallery`，建立後點 **Show in Finder / Explorer**。
3. 把這個資料夾裡的所有檔案（包含 `atlas`、`full`）複製進去。
4. 回到 GitHub Desktop，左下角填一句說明（例如「上傳展覽」），按 **Commit to main**，再按 **Publish repository**（記得取消勾選 *Keep this code private*）。
5. 照方法一的第 5、6 步開啟 Pages。

### 之後要更新

只要把新的 `index.html`（或新增的圖片）再上傳一次、覆蓋舊檔，GitHub Pages 大約 1 分鐘後就會更新。手機如果還是看到舊版，重新整理一次即可。

---

## 給每位老師的直接連結

在網址後面加上 `#area=分區代號`，打開時就會直接跳出那一區的作品清單：

```
https://你的帳號.github.io/louvre-fish-gallery/#area=D
https://你的帳號.github.io/louvre-fish-gallery/#area=綜合
```

分區代號是 A～X 和「綜合」。在網頁裡打開某一區的清單時，最上面也有這一區的連結，可以直接按「複製」。

---

## 隱私說明

- 網頁上不顯示任何作者姓名，只用分區代號（A～X 區、綜合區）。
- 作品圖片上原本寫的小朋友名字，已在處理圖片時遮掉。
- **「分區對照表」（哪位老師是哪一區）請自己保存，不要上傳到 GitHub**，因為公開倉庫的內容任何人都看得到。

---

## 創作聲明

本展的 320 幅奇幻魚，都是小朋友親手畫的作品，著作權屬於原作者。每幅作品的魚名與介紹，是依畫面內容寫的趣味短文，僅供欣賞。展場配置參考巴黎羅浮宮，建築、人物與擺設皆為示意。

Design by Ray Chen／陳耿睿
