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

### v2.1 (2026-12-10)

**修改：補上提案內容、Agen Orlando 622 規格與新介面擷圖（參考台積電先進封測三廠）**

- 產品型錄四語系依世界先進提案補上：為何選擇智聖、設備壽命與 ART、甜蜜點節能、四個步驟、6,400 Hz 與案例 A 實測、四級警戒、原廠團隊服務、未來延伸；感測器規格改為 **Agen Orlando 622**（Wi-Fi）；參考案例規格（SAF-A-49 × 7）
- 使用手冊四語系：簡介、安全須知、產品概述（新增 3.4 為什麼要量到 6,400 Hz）、感測器與網路安裝、軟體操作指南（含四級警戒、振動標準、資料供給狀態）改寫；目錄拿掉頁碼、補上第 8 章，並改成可點擊跳到各章（固定錨點 `#intro`、`#safety`…`#support`，四語系相同）
- 暫不提 LoRa：型錄、手冊與架構圖只寫 Wi-Fi 架構
- 新增 `docs/assets/images/ui/`：dev-air 新介面擷圖 31 張與四語系架構圖 `system-architecture-{zh-tw,zh-cn,en,de}.svg`；擷圖只換 logo，廠區、客戶與單位名稱保留資料庫值
- 型錄四語系標題下方主視覺由實體風機照片改為台積電先進封測三廠 3D 虛擬廠房擷圖 `ui/twin-3d-hero.jpg`（漫步模式第一人稱、平視側面：左側進風管與風機殼、右側馬達）
- 型錄與使用手冊的虛擬廠房補上「漫步」「聲學地圖」「開始導覽」三個畫面（`ui/twin-walk.jpg`、`ui/twin-acoustic.jpg`、`ui/twin-tour.jpg`）；手冊新增 6.3.1～6.3.3 操作說明
- 型錄四級警戒段落與手冊 6.11 補上 LINE 通知群組推播截圖 `ui/line-notify.png`（頭像換智聖標誌）
- 新增 `docs/assets/images/proposal/`：提案中的感測器、軸承磨損與案例 A 頻譜圖
- 使用手冊封面第二行改為 `Model AIR | d-seng.com.tw`；移除型錄 `air.chiuchau.com` 相關連結與碳排段落
- 不再使用的舊圖（38 個，含久朝 logo 的舊介面擷圖與舊架構線稿）移到 repo 根目錄 `old-images/`（共 39 個，含原型錄主視覺照片），不在 `docs/` 內、不會被發布

決策見 `devlog/2026-12-10-new-spec-ui-screenshots.md`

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
