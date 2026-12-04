# 異境：未知之門｜美術素材

《異境：未知之門》（Unknown Door）是 2～8 人的手機多人恐怖桌遊。這個倉庫只放遊戲網頁用到的**美術圖檔**，透過 GitHub Pages 提供給遊戲讀取。

- 🎮 遊戲網址：<https://unknown-door.web.app>
- 🖼 圖檔網址根目錄：<https://seanhhhhh.github.io/unknown-door/>

> 遊戲程式與設計文件不在這裡；這裡只有壓縮後的圖。

---

## 內容總覽

共 398 張 WebP 圖，約 13 MB。

| 資料夾 | 內容 | 數量 | 尺寸 |
|---|---|---|---|
| `characters/` | 調查者立繪（12 個職業 × 男／女面） | 24 | 720 × 1080 |
| `characters/thumb/` | 調查者縮圖 | 24 | 160 × 240 |
| `items/` | 道具卡圖 | 80 | 720 × 1080 |
| `items/thumb/` | 道具卡縮圖 | 80 | 160 × 240 |
| `omens/` | 預兆卡圖 | 38 | 720 × 1080 |
| `omens/thumb/` | 預兆卡縮圖 | 38 | 160 × 240 |
| `monsters/` | 怪物（每隻 3 種版本，見下方） | 114 | 見下方 |
| `manifest.json` | 全部檔案的清單（編號 → 路徑） | 1 | — |

### 依場景分

| 代碼 | 場景 | 道具 | 預兆 | 怪物 |
|---|---|---|---|---|
| （無前綴） | 通用（所有場景共用） | 20 | 8 | 8 |
| `AM` | 荒廢洋館 The Forsaken Manor | 12 | 6 | 6 |
| `AH` | 廢棄醫院 The Hollow Hospital | 12 | 6 | 6 |
| `EH` | 無盡旅館 The Endless Hotel | 12 | 6 | 6 |
| `MS` | 午夜校園 The School After Midnight | 12 | 6 | 6 |
| `AP` | 廢棄遊樂園 The Last Carnival | 12 | 6 | 6 |

事件卡與房間板塊沒有插圖，遊戲中以文字與版面呈現。

---

## 命名規則

檔名就是遊戲裡的編號，全部小寫副檔名 `.webp`。

| 類別 | 格式 | 例子 |
|---|---|---|
| 調查者 | `C<職業兩位數>-<M／F>` | `C01-M.webp`、`C07-F.webp` |
| 通用道具 | `I<兩位數>` | `I01.webp` |
| 場景道具 | `<場景>-I<兩位數>` | `AM-I03.webp` |
| 通用預兆 | `P<兩位數>` | `P01.webp` |
| 場景預兆 | `<場景>-P<兩位數>` | `EH-P02.webp` |
| 通用怪物 | `M<兩位數>` | `M01.webp` |
| 場景怪物 | `<場景>-M<兩位數>` | `AH-M04.webp` |

### 怪物的三種版本

| 檔名 | 用途 | 尺寸 |
|---|---|---|
| `M01.webp` | 完整圖（資料卡、介紹畫面） | 720 × 1080 |
| `M01_portrait.webp` | 頭像（戰鬥、清單） | 512 × 512 |
| `M01_token.webp` | 地圖棋子 | 256 × 256 |

---

## 怎麼使用

### 直接用網址
```
https://seanhhhhh.github.io/unknown-door/characters/thumb/C01-F.webp
https://seanhhhhh.github.io/unknown-door/items/AM-I03.webp
https://seanhhhhh.github.io/unknown-door/monsters/M01_token.webp
```

### 透過 manifest.json
`manifest.json` 依類別列出每個編號有哪些版本：

```json
{
  "characters": { "C01-F": { "full": "characters/C01-F.webp", "thumb": "characters/thumb/C01-F.webp" } },
  "items":      { "AH-I01": { "full": "items/AH-I01.webp", "thumb": "items/thumb/AH-I01.webp" } },
  "omens":      { "P01":    { "full": "omens/P01.webp", "thumb": "omens/thumb/P01.webp" } },
  "monsters":   { "AH-M01": { "full": "monsters/AH-M01.webp", "portrait": "monsters/AH-M01_portrait.webp", "token": "monsters/AH-M01_token.webp" } }
}
```

路徑都是相對於圖檔網址根目錄。遊戲程式裡的設定是：

```js
// public/js/config.js
export const ART_BASE = 'https://seanhhhhh.github.io/unknown-door/';
// 例：`${ART_BASE}characters/thumb/${charId}.webp`
```

---

## 圖檔規格

- 格式：WebP，品質 80（有透明背景的圖保留透明）。
- 卡圖與立繪：720 × 1080（2:3 直式）；縮圖：160 × 240。
- 原始 PNG 總計約 666 MB，壓縮後約 13 MB。
- 原圖保留在作者的雲端硬碟，不放在這個倉庫。

## 更新方式（作者用）

1. 原圖改好後，在遊戲專案執行 `python tools/build_art.py`（加 `--force` 可全部重壓）。
2. 新圖會輸出到專案的 `art/` 資料夾，也就是這個倉庫本身。
3. 在該資料夾 commit 並 push，GitHub Pages 約 1～2 分鐘後更新。
4. 新增圖檔後遊戲不用改程式，只要編號和檔名一致即可。

`.nojekyll` 用來讓 GitHub Pages 直接提供檔案、不經過 Jekyll 處理。

---

## 版權

本倉庫所有圖像為《異境：未知之門》專用素材，**保留所有權利**。僅供遊戲本身讀取使用；未經作者同意，請勿轉載、修改或用於其他作品。
