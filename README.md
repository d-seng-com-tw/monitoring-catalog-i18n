# monitoring-catalog-i18n

智聖科技智能風機監測系統的產品型錄與使用手冊（zh-TW、zh-CN、en、de），以 GitHub Pages 發布：
https://d-seng-com-tw.github.io/monitoring-catalog-i18n/

- 網站來源：`docs/`（Jekyll）
- 決策紀錄：`devlog/`（不放在 `docs/`，避免被發布到網站）

## 本機開發

本機沒有 Ruby 時用 Docker 執行：

```bash
docker run -d --name mc-i18n-jekyll -p 4000:4000 -p 35729:35729 \
  -v "$PWD/docs:/srv/jekyll" jekyll/jekyll:4 \
  jekyll serve --host 0.0.0.0 --livereload --force_polling
```

開 http://localhost:4000/monitoring-catalog-i18n/ ，修改 `docs/` 會自動重建並刷新。停止：`docker rm -f mc-i18n-jekyll`

## 版本紀錄

### v2.0 (2026-12-10)

**修改：產品型錄／使用手冊品牌由久朝改為智聖科技（D-SENG）**

- 系統架構圖（`docs/assets/images/35988382-…svg`，型錄四語系共用）：機箱面板舊 logo 換成智聖 logo，向量路徑、線稿色 `#929292`
- 使用手冊封面（`docs/assets/images/ce13f776-…jpg`，手冊四語系共用）：
  - 標題改「智聖科技智能風機監測系統使用手冊」；頁首與面板 logo 換成智聖（白色／線稿灰）
  - 移除 QR code；Copyright 改 `© 2026 D-SENG. All rights reserved. Version 2.0`
  - 頁尾改為智聖科技股份有限公司、統一編號 61934675、電話 03-5550718、傳真 03-5550918、竹北地址、service@d-seng.com.tw
- 產品型錄四語系：官網連結顯示 `https://d-seng.com.tw`、開新分頁（`target="_blank" rel="noopener noreferrer"`）；zh-cn 原為純文字，改為連結
- 新增 `docs/assets/brand/`（智聖 logo 原檔）；`.gitignore` 忽略 `docs/_site/`、`docs/.jekyll-cache/`、`docs/.jekyll-metadata`
- 尚未處理：封面第二行 `Model AIR | air.chiuchau.com`、型錄「技術支援平台」連結 `air.chiuchau.com/support`

決策見 `devlog/2026-12-10-dseng-rebrand.md`
