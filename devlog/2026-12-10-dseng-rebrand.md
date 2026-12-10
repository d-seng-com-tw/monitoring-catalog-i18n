# 2026-12-10 產品型錄／使用手冊品牌改為智聖科技（D-SENG）

延續 air-chiuchau `docs/devlog/2026-12-09-catalog-pages-domain.md`。GitHub Pages 已改由 `d-seng-com-tw.github.io` 提供，
但頁面內的圖片仍是久朝（CHIU CHAU / C.C.FAN）的 logo 與公司資料，產品型錄的官網連結也不一致。

> devlog 放在 repo 根目錄 `devlog/`，不放 `docs/devlog/`：本 repo 的 `docs/` 是 GitHub Pages 的網站來源，放進去會被公開。

## 系統架構圖換 logo

- **檔案**：`docs/assets/images/35988382-579b-45ba-ae9d-77d29178d0c3.svg`（產品型錄四語系共用）
- **決策**：機箱面板上的舊 logo（22 個 `<path>`：CHIU、CHAU、兩個三角形、C.C.FAN）換成一個 `<g id="d-seng-logo">`。
  - 智聖 logo 由 `docs/assets/brand/d-seng-logo-horizontal.png` 用 potrace 轉成向量路徑（Docker `alpine` + `potrace`），放大不會糊。
  - 填色用原圖唯一的顏色 `#929292`，藍、金兩色統一成灰；S 中間的白色曲線保留。
  - 放在原 logo 的中心點，寬 300（原 logo 約 165，新 logo 比例較扁，同寬時文字太小）。
- **沒動的地方**：機箱、配線、元件等其餘線稿。
- **替代方案**：保留品牌藍金雙色——和整張灰色線稿不搭，不採用。

## 使用手冊封面

- **檔案**：`docs/assets/images/ce13f776-26b4-4cf6-8a77-1d9748c98e4e.jpg`（使用手冊四語系共用，1415×2000）
- **決策**：
  - 頁首標題「久朝智能風機監測系統使用手冊」→「智聖科技智能風機監測系統使用手冊」（與 `docs/_config.yml` 的 title 一致）。
  - 頁首右上 logo 換成白色智聖 logo（右緣對齊原 logo）；機箱面板 logo 換成線稿灰 `#929292`，比例同系統架構圖。
  - 移除 QR code 與「掃描QR code獲取產品資訊」按鈕。
  - Copyright 改為 `Copyright © 2026 D-SENG. All rights reserved. Version 2.0`（Version 2.0 維持粗體）；QR code 拿掉後空出一塊，移到繪圖與頁尾中間。
  - 頁尾公司資料改為智聖：

    | 欄位 | 原（久朝） | 新（智聖） |
    |---|---|---|
    | 公司 | 久朝企業有限公司 | 智聖科技股份有限公司 |
    | 統一編號 | 22947803 | 61934675 |
    | 電話 | 03-479-0666 | 03-5550718 |
    | 傳真 | 03-409-1333 | 03-5550918 |
    | 地址 | 桃園市龍潭區中興路54巷71號 | 新竹縣竹北市環北路一段269巷68號3F |
    | 信箱 | service@chiuchau.com、chiu.chau@msa.hinet.net | service@d-seng.com.tw |

  - 文字一律用 Noto Sans TC，字級依原文字寬度校準（頁首 36px 粗體、Copyright 25px、頁尾 24px），顏色取樣自原圖。
- **資料來源**：公司全名、電話、傳真、地址、信箱取自官網 https://d-seng.com.tw/ （首頁、關於我們、聯絡我們）。
  官網沒有公開統一編號；61934675 是使用者提供的經濟部商工登記網址中的編號，該網站拒絕自動讀取（HTTP 403），由使用者確認後填入。
- **沒動的地方**：頁首第二行 `Model AIR | air.chiuchau.com`（使用者指示只改標題）。

## 產品型錄官網連結

- **檔案**：`docs/product-catalog/{zh-tw,zh-cn,en,de}/index.md`
- **決策**：顯示文字改為 `https://d-seng.com.tw`，點擊開新分頁：
  `[https://d-seng.com.tw](https://d-seng.com.tw/){:target="_blank" rel="noopener noreferrer"}`（kramdown IAL，GitHub Pages 支援）。
  `rel="noopener noreferrer"` 避免新分頁透過 `window.opener` 操作原分頁。zh-cn 原本只是純文字，一併改為連結。
- **驗證**：本機 `jekyll serve` 四語系輸出皆為 `<a href="https://d-seng.com.tw/" target="_blank" rel="noopener noreferrer">https://d-seng.com.tw</a>`。

## 本機開發與 .gitignore

- 本機沒有 Ruby，以 Docker 執行：
  `docker run -d --name mc-i18n-jekyll -p 4000:4000 -p 35729:35729 -v "<repo>\docs:/srv/jekyll" jekyll/jekyll:4 jekyll serve --host 0.0.0.0 --livereload --force_polling`
  → http://localhost:4000/monitoring-catalog-i18n/
- `.gitignore` 新增 `docs/_site/`、`docs/.jekyll-cache/`、`docs/.jekyll-metadata`：建置產物在 `jekyll serve` 下 `site.url` 會變成 localhost，
  且 GitHub Pages 自己從 `docs/` 建置，`_site/` 進版控只會產生無意義的 diff。

## 尚未處理

- 使用手冊封面第二行仍為 `Model AIR | air.chiuchau.com`。
- 產品型錄四語系「技術支援平台」連結仍指向 `air.chiuchau.com/support`。
