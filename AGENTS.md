# 給協作 AI（Claude、Codex）的說明

## 網站結構
- 單一檔案 `index.html`，純 HTML／CSS／JavaScript，沒有建置步驟；推到 `main` 分支後由 GitHub Pages 自動發布。
- `.nojekyll` 讓 GitHub Pages 直接發布檔案，不要刪。
- 頁面切換用網址的 `#` 片段：`#home`、`#works`、`#work-<id>`，頁尾聯絡區是 `#contact`。
- 右上角有亮暗切換鈕，選擇記在 localStorage 的 `yy-theme`（和 `plan/` 共用，同網域）；沒選過就跟著系統。深色配色寫在 `:root[data-theme=dark]` 和 `@media (prefers-color-scheme:dark)` 兩處，要一起改。
- 頁尾有「網站更新」日期（`<time datetime="…">`），改網站內容時記得一起更新；`sitemap.xml` 的 `<lastmod>` 也改成同一天。
- 分享預覽與搜尋：`<head>` 裡有 canonical、Open Graph（`og:*`）和 JSON-LD。改 `<title>` 或 description 時，`og:title`、`og:description` 和 JSON-LD 的 `name` 一起改。預覽圖是 `images/og-cover.jpg`（1200×630 的 JPG，LINE 和 Facebook 不一定吃 WebP），換大頭照或頭銜時要重做；`og:image` 要寫完整網址。
- 根目錄的 `robots.txt` 指向 `sitemap.xml`，`sitemap.xml` 只列首頁（`#` 片段不算獨立網址）。`plan/`、`insect/`、`vowel-harmony/` 靠各自頁面的 noindex 不被收錄，不要在 `robots.txt` 用 Disallow 擋，擋了搜尋引擎反而讀不到 noindex。
- 返回鍵位置：`history.scrollRestoration` 設成 `manual`，每筆瀏覽紀錄在 `history.state.id` 有一個編號，捲動位置和離開時點的連結記在 `positions[編號]`，離開頁面時存進 sessionStorage 的 `yy-scroll`。`route(moveFocus, restore, from)` 在按返回、前進或重新整理時捲回原位並把焦點放回那個連結；點連結開新頁時照舊回到頁首或區段。改 `route()` 之後，從首頁中段點進作品再按返回，確認位置還在。

## 新增作品
作品資料集中在 `index.html` 裡的 `<script type="application/json" id="works-data">`，是一個陣列，一件作品一筆，新的放最前面：

```json
{
  "id": "英文小寫加連字號，不可重複",
  "title": "作品名稱",
  "cat": "教學網站｜師資培訓｜教案設計｜喜劇｜表演｜教學現場｜採訪與創作｜研究與設計",
  "date": "2026-11",
  "cover": "封面圖片路徑，沒有就留空字串",
  "summary": "一兩句說明，顯示在作品卡片上",
  "role": "羊羊負責的部分",
  "for": "對象或合作單位",
  "body": [["h", "小標題"], ["p", "段落"], ["ul", ["條列一", "條列二"]]],
  "link": {"text": "連結文字", "url": "https://..."}
}
```

- `cat` 使用既有分類。新增分類時也加進 `const CAT` 陣列，這裡決定篩選按鈕的順序。
- 有封面時，以 `coverInfo` 物件記錄 `alt`、`caption`、`width`、`height`。段落中可放 `["photo", {"src":"images/…","alt":"…","caption":"…","width":1200,"height":800}]`。
- 備課流程可用 `["steps", [["步驟名稱","說明"], …]]`。段落的出處可用 `["source", {"text":"…","url":"https://…"}]`。若使用來源網站提供的連結預覽，在該張 `photo` 加上 `href` 與 `linkText`，連回可放大或觀看的原件。
- YouTube 影片使用 `video` 物件，填入原頻道的影片 `id`、`title`、`caption`，需要指定起點可加秒數 `start`。內文也支援 `["video", {…}]`。播放器按下播放後才載入，另有原站觀看連結。
- 個人現場錄影節選可用 `["clip", {"src":"media/….mp4","poster":"images/….webp","width":608,"height":342,"title":"…","caption":"…"}]`。無聲片段請在圖說標出，並描述畫面中的動作。
- 沒有外部連結時 `link` 寫 `null`。
- 圖片放在 `images/` 資料夾，用相對路徑引用（例如 `images/chem-site.jpg`），先壓到寬 1600px 以內。

## 人生計劃 `plan/`
- `plan/index.html` 是羊羊私人用的專案推進板，同樣是單一檔案、沒有建置步驟。資料結構與注意事項寫在檔案開頭的註解。
- 這個檔案是公開的：不要把任何私人專案、待辦、回顧內容寫進程式碼，預設資料只能放通用的新手範例。
- 使用者的資料存在瀏覽器 localStorage（鍵 `yy-lifeplan-v1`），選用的同步存在使用者自己帳號的秘密 Gist；改資料格式時要讓舊資料還能讀（`normalize()`）。
- 作品集首頁不要連到 `plan/`。

## 昆蟲對戰室 `insect/`
- `insect/index.html` 是昆蟲卡對戰遊戲的原型（虛實整合：實體卡＋QR＋網站），同樣是單一檔案、沒有建置步驟。資料結構寫在檔案開頭的註解。
- 卡片本身要能在沒有網站的情況下玩（有些家長不希望孩子太早接觸 3C），網站只是加分。紙本規則在 `viewRules()`，要和卡面上的能力文字一致。
- 每張卡的 `code`（4 碼）印在實體卡的 QR 和卡號上，QR 內容是 `https://yangyang-shengming.github.io/insect/#c=<code>`。code 和這個網址都不能改、不能刪、不能重複使用；退休的卡也要留在資料裡。
- 印在卡上的東西（名字、圖、拿手拳、能力、大小、速度、四個標籤）改了就要重印；對戰數值（血量、能量、電腦對手的習慣）只在網站裡，可以隨時調。
- 玩家紀錄只存在瀏覽器 localStorage（鍵 `yy-insect-v1`），改格式時要更新 `normalize()`，讓舊資料還能讀。
- 新手教學是一場固定劇本的練習賽，步驟寫在 `TUT`（每步有說明文字、要框起來的按鈕、允許的動作、什麼事件會進到下一步）；改對戰畫面的按鈕時，要一起確認教學還走得完。
- 配樂和音效都是 Web Audio 即時合成，沒有音檔；旋律是原創的，寫在 `TRACKS`。不要放網路上抓的音樂。
- 設定頁的網址是 `#options`，不要用 `#settings`（Claude 的 artifact 網址會保留這個名字）。
- 昆蟲知識和數值在正式印刷前要查證。原型頁面設了 noindex，作品集首頁還沒有連過去；要放進作品集前先問羊羊。

## 內容原則
- 只放羊羊確認可以公開的作品與文字；不確定的先問。
- 公開聯絡區依羊羊 2026-11-24 的設定列出姓名、Email 和 LINE ID。個人電話及撥號連結請勿放入網站。
- 不放可辨識學生正臉的照片，除非已取得同意。
- 改完在手機寬度（390px）和筆電寬度（1366px）各看一次，確認沒有水平捲軸、主控台沒有錯誤。
