# 批次浮水印工具

純前端的批次浮水印工具，可在瀏覽器中為多張圖片加入文字或圖片浮水印，並下載處理結果。工具不需要帳號、不連線至 WordPress，也不會將圖片或設定傳送到伺服器。

## 功能

- 批次上傳 JPG、PNG、WebP、GIF 等圖片
- 文字與圖片浮水印
- 調整字型、大小、顏色、透明度、旋轉、位置與平鋪效果
- 調整輸出尺寸、格式與品質
- 即時預覽、原始／輸出檔案大小（隨格式、品質、尺寸與浮水印設定更新）
- 預設 WebP 輸出；單張直接下載圖片，多張 ZIP 批次下載
- 14 種字型選擇，包括 Google Fonts 繁體中文黑體、宋體、文楷、圓體
- WUMETAX Lab 淺色工作台、即時統計卡片、桌面側邊與手機底部導覽
- 桌面預覽隨捲動固定在右側，較矮視窗可捲動預覽面板；手機採單欄排列，支援系統「減少動態效果」設定
- 瀏覽器、Apple 與 Android 圖標
- 將浮水印設定儲存在目前瀏覽器的 localStorage

## 使用方式

1. 開啟 `index.html`，或使用 GitHub Pages 發布此儲存庫。
2. 上傳一張或多張圖片。
3. 在「浮水印設定」中調整文字或上傳浮水印圖片。
4. 點擊「儲存設定」，下次在同一瀏覽器開啟工具時即可載入設定。
5. 點擊「開始批次處理」，完成後單張可直接下載圖片，多張則下載 ZIP 檔。修改設定或移除圖片後，請重新處理再下載。

## 字型與即時大小

- Google 繁中字型：Noto Sans TC（思源黑體）、Noto Serif TC（思源宋體）、LXGW WenKai TC（霞鶩文楷）、Chiron GoRound TC（昭源環方）、Huninn（粉圓）。
- Google 英文字型：Inter、Montserrat、Playfair Display、Roboto Mono。另提供五種系統字型。
- Google 浮水印字型按選擇載入，預覽與輸出會等待字型就緒；連線失敗時會顯示提示並使用系統替代字型。Google Fonts 的連線只用於載入字型，不會傳送圖片或浮水印文字。
- 檔案大小依目前預覽圖片的完整輸出尺寸實際編碼計算，使用相同的格式與品質，並以 KB／MB 四捨五入顯示；快速調整會合併更新，避免同時執行多次編碼。
- 批次處理完成後會顯示全部圖片的輸出總大小；ZIP 打包後的大小可能略有差異。
- ZIP 套件只在下載多張圖片時載入；同名圖片會加上流水號，避免被覆蓋。

## 本機儲存與隱私

- 浮水印設定只保存在使用者目前的瀏覽器與裝置中，鍵名為 `watermark-tool.preset.v1`。
- 圖片處理完全在瀏覽器完成；原圖與輸出檔不會上傳。
- 清除瀏覽器的網站資料、使用無痕模式，或換用裝置／瀏覽器後，儲存的設定不會保留。
- 如果浮水印圖片很大，瀏覽器可能因 localStorage 容量不足而無法儲存；請使用較小的圖片或只儲存文字設定。

## 專案檔案

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 完整的前端工具頁面 |
| `logo.png` | 網站 Logo |
| `_redirects` | 部署平台的重新導向設定 |
| `favicon.ico`、`favicon-*.png` | 瀏覽器圖標 |
| `apple-touch-icon.png`、`android-chrome-*.png` | 行動裝置圖標 |
| `site.webmanifest` | 網站名稱、圖標與主題設定 |

## 自訂 Logo

將透明背景的 PNG 命名為 `logo.png`，放在儲存庫根目錄（與 `index.html` 同層）。建議高度為 32–40px。

## 部署

這是靜態網站，不需後端服務。可直接以 GitHub Pages、Netlify、Cloudflare Pages 或任何靜態檔案主機部署。部署後請確保 `index.html` 可作為入口頁面存取。

## 網址與搜尋

正式入口 https://watermark.wumetax.com/ 。Cloudflare Pages 使用根目錄靜態部署，_redirects 將舊路徑永久轉回首頁。其他主機需要設定相同 301。首頁 canonical、WebApplication、Open Graph 與 sitemap.xml 指向相同網址。部署後檢查根網址 200、舊網址 301、robots.txt 與 sitemap.xml，並在 Search Console 檢查首頁。

## 開發

此專案沒有建置步驟與相依套件。修改 `index.html` 後，以現代瀏覽器直接開啟檔案測試即可。
