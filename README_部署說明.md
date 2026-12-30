# 圖影轉PDF.HTML報告 C3.0 — PWA 部署說明

## C3.0 改了什麼

所有功能共用一張「工作桌」：加入檔案 → 點縮圖選取 → 按功能 → 「✓ 完成」自動放回原位（可復原）。
標註、圖片工具、影片、PDF 工具都是疊在工作桌上的圖層，不再跳頁，也不用重新選檔。

## 檔案清單（全部放同一層，共 9 個）

| 檔案 | 用途 | 可否改名 |
|---|---|---|
| `index.html` | 主程式（工作桌、標註、影片、輸出） | **不可** |
| `imgkit.html` | 圖片工具（內嵌在主程式裡） | **不可** |
| `viewer.html` | PDF 工具（內嵌在主程式裡） | **不可** |
| `sw.js` | 離線快取 | **不可**，檔名一律小寫 |
| `manifest.webmanifest` | App 名稱、圖示、分享目標、檔案處理器 | **不可** |
| `icon-192.png`、`icon-512.png`、`icon-maskable-512.png` | 圖示 | 不建議 |
| `README_部署說明.md` | 本檔 | — |

---

## 部署步驟

1. 進入 GitHub repo `yuns7581/cy-pdf`
2. **Add file → Upload files**，把有更新的檔案**一次拖進去、同一次 Commit**（index、imgkit、viewer 版次要一致）
3. 等 1–2 分鐘，開 `https://yuns7581.github.io/cy-pdf/`，標題列右邊應顯示新版次

---

## 安裝到手機

1. 用 **Chrome 或 Brave** 開 `https://yuns7581.github.io/cy-pdf/`
2. 標題列右邊會跳出「安裝」按鈕，按下去
3. 沒跳出來的話：瀏覽器選單 → **加到主畫面／安裝應用程式**
4. 裝完之後主畫面會有一個圖示，開啟時沒有網址列，就是一個獨立 App

安裝後**第一次開啟需要有網路**（下載並快取），之後完全離線可用。

---

## 更新流程

改版時這 3 處版次要一起改：

| 位置 | 內容 |
|---|---|
| `index.html` `<title>` | `圖影轉PDF.HTML報告 C3.x` |
| `index.html` 標題列 `.ver` | `C3.x`（內嵌工具網址、網頁報告的版次都由這裡帶出） |
| `sw.js` | `const VER = 'C3.x'` |

`sw.js` 的 `VER` 沒改，內嵌的圖片工具、PDF 工具會繼續用舊快取。

### 從其他 App 送檔案進來
- **Android**：安裝後在檔案管理員長按檔案 →「分享」→ 現場工具箱。PWA 無法掛進「使用應用程式開啟」（那需要原生 App），分享選單是唯一可行的路。
- **Windows 11／桌面**：安裝後 PDF 的「開啟方式」會出現現場工具箱，第一次使用時瀏覽器會要求確認。
- 修改 manifest 後 Android 要重新產生 WebAPK：**移除主畫面圖示 → 重新安裝**，否則分享選單不會出現。

### 內嵌工具的快取
`imgkit.html`、`viewer.html` 以 `?v=版次` 的網址載入，同一版次直接讀快取（訊號差也能立即開），換版次才重新下載。

### 只有一種情況要手動清快取
如果那台裝置在 C1.2 或更早就開過這個網址，SW 快取裡可能卡著舊檔：
F12 → Application → Service Workers → **Unregister** → Storage → **Clear site data** → 重新整理。
C1.3 之後不會再發生這個問題。

---

## 已知限制

- **iOS Safari**：可以「加入主畫面」並離線使用，但沒有安裝提示、沒有 `beforeinstallprompt`，且 Safari 會在長期未使用後清掉快取資料。標註工具的 IndexedDB 專案資料在 iOS 上不保證長期保留，重要案件請用「匯出 JSON」另存。
- **Brave**：Shields 預設不影響同源的 Service Worker，可正常運作。
- **file:// 直接開啟**：仍然可以用（會自動略過 SW 註冊），只是沒有離線快取和安裝功能，且未來若要加 Web Bluetooth，必須走 HTTPS 這條路。
- **這個網址是公開的**。工具本身不會上傳任何檔案（全程在裝置本機處理），但網址本身任何人都能開。裡面沒有客戶資料，只有程式碼，所以沒有合規問題；但別把含診所資料的匯出檔傳到這個 repo。

---

## 資安要點

- 公開 repo 是**唯讀**給外人：知道網址的人只能看、只能 fork，**不能改、不能刪**你的內容。寫入權限只有登入你 GitHub 帳號的人，以及你手動加入的協作者。
- 唯一的實質風險是**帳號被盜**。務必開啟兩階段驗證（GitHub → Settings → Password and authentication → 建議用 Passkey 或 TOTP App）。
- 定期檢查 Settings → Collaborators（應該是空的）與 Settings → Developer settings → Personal access tokens（沒在用就全部撤銷）。
- 即使被誤刪，Git 保留完整歷史，可以從任一 commit 還原。真正不可逆的只有「刪掉整個 repo」。
- repo 內**永遠不要放**：客戶名單、勘查照片、報價、API 金鑰、任何個資。這個 repo 只放程式碼。
- C1.4 起 `index.html` 帶有 `noindex,nofollow,noarchive`，搜尋引擎不會收錄這個網址，也不會留快照。網址本身仍然是公開的，知道的人照樣打得開——這是「不被搜到」，不是「加密保護」。
