# 山歌字典・客語歌曲創作工作台

免安裝套件的原生 HTML、CSS 與 JavaScript 靜態網站，可直接在瀏覽器開啟 `index.html`，或用任何靜態網站服務託管。

## 操作方式

1. 在拼音字典搜尋客語漢字、拼音、華語／台語對照、英文近似音、詞義或例句；再用分類按鈕篩選，按「清除」或「重設搜尋與分類」回到完整詞庫。
2. 在詞卡按「帶入創作」，選中的詞會顯示於工作台，可按 × 移除。搜尋無結果時，可按推薦關鍵字。
3. 選擇主題、曲風和情緒，調整速度與編曲，按「生成靈感」；「隨機抽一組靈感」會隨機挑選設定並產生歌名、段落草稿與發音小抄。
4. 分別複製曲風提示詞與歌詞提示詞。安全來源使用 Clipboard API；本機或不支援環境會改用 `document.execCommand('copy')` 備援。成功後按鈕顯示「已複製」約兩秒。

## 專案檔案

- `index.html`：語意化頁面結構，使用相對路徑載入資源。
- `styles.css`：暖米色紙感介面、桌機分欄及手機單欄 RWD。
- `data.js`：16 筆詞條、6 種創作主題、6 種曲風與 6 種情緒。新增資料請沿用現有欄位。
- `app.js`：搜尋、篩選、帶入／移除詞彙、靈感生成、提示詞組裝、複製及狀態提示。
- `.gitignore`：略過套件、建置輸出、系統檔與本機秘密設定。
- `Dockerfile`：以 Nginx 提供靜態網站，供 Render Docker Web Service 使用。
- `.dockerignore`：減少 Docker 建置內容。

## 資料與 AI 協作紀錄

詞庫和歌詞草稿為創作示例，拼音採四縣腔風格提示，跨語言羅馬字及近似音未宣稱為標準轉寫。客語各腔調和聲調有差異；正式教學或公開出版前，請交由母語者與可靠辭典逐詞校訂。AI 協作先整理功能與資料欄位，再以原生前端實作可編輯的詞庫、範本與提示詞；頁面不呼叫外部 AI API、不蒐集資料，也不需金鑰。生成內容是起稿靈感，使用者可自行修訂。

## GitHub 與 Render 部署

1. 在 GitHub 建立 repository，將專案檔案（包含 `Dockerfile`）commit 並 push。
2. **Render Static Site（建議）**：選 **New → Static Site**，連結 repository 與分支；Build Command 留空，Publish Directory 設為 `.`。
3. **Render Docker Web Service**：若建立的是 Docker 類型的 Web Service，確認 Root Directory 指向含有 `Dockerfile` 的專案根目錄，Runtime 選 Docker。Render 會自動建置 Dockerfile；不需填 Build／Start Command，容器在 80 埠提供網站。
4. 部署完成後，將 `index.html` 頁尾的 GitHub Repository 與 Render 連結換成實際網址，再推送更新。

所有頁面資源以相對路徑引用，適合 repository 子路徑託管。Google Fonts 只影響字型，網路不可用時會退回系統字型。
