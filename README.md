# SDAutoBackup

專為攝影工作流程設計的 macOS SD 卡自動備份工具。插卡後自動按 EXIF 拍攝日期將 JPG 與 RAW 分類歸檔，採用 SHA-256 原子寫入校驗防止檔案損毀，並於背景以分片續傳方式同步至 Google Drive。

## 核心功能

- **白名單插卡自動備份**：按卷宗 UUID 識別已登記的記憶卡，支援開機自動啟動、頂部狀態列背景監控、任務期間防休眠及無錯自動安全退卡。
- **本機無損分類與防呆機制**：自動建立 `YYYY/YYYY-MM-DD/JPG|RAW|VIDEO` 目錄結構；插卡時先作毫秒級預檢，自動略過已於本機刪除的廢片（若整張卡曾備份的檔案全數遺失，則彈窗詢問是否重新備份）；內置清理孤立 RAW 及本機 SSD 剩餘空間預檢。
- **Google Drive 背景同步**：預設僅上載 JPG，RAW 保留於本機並支援按單日手動補傳；具備分片續傳、斷線自動重試及計量網絡（手機熱點）自動暫停功能。
- **活動標籤同步命名**：可直接於軟件內為拍攝日期加上活動標籤，同步更新本機資料夾、SQLite 資料庫路徑及 Google Drive 目錄名稱。

## 系統要求與支援格式

- **系統版本**：macOS 12.0 Monterey 或以上（Apple Silicon / Intel 通用版）
- **支援格式**：主流相機 RAW（CR2、CR3、ARW、NEF、NRW、RAF、DNG、ORF、RW2、PEF、SRW 及系統原生支援的其他 RAW 格式）、JPEG；相機影片僅作本機備份，不會上載至雲端。

## 下載與安裝

請前往 [**Releases 頁面**](https://github.com/Nick404null/SDAutoBackup/releases/latest) 下載最新版本 `.dmg` 安裝檔。

1. 雙擊開啟 `SDAutoBackup-1.0.0.dmg`，將 `SDAutoBackup.app` 拖曳至「應用程式 (Applications)」資料夾。
2. 由於本版本採用個人簽名（未經 Apple 公證），首次開啟前請打開「終端機 (Terminal)」，貼上並執行以下指令以解除 macOS 隔離標記：
   ```bash
   xattr -cr /Applications/SDAutoBackup.app
前往「應用程式」雙擊開啟 SDAutoBackup，並按系統提示允許「可移除卷宗」及系統通知權限。

## 私隱與免責聲明
-零資料收集：本軟件不設任何遠端統計或追蹤伺服器，所有備份紀錄、白名單與檔案指紋僅保存於本機 SQLite 資料庫。

-最小雲端權限：Google Drive 登入採用 OAuth 2.0 PKCE 流程，憑證加密保存於 macOS 鑰匙圈（Keychain）。本軟件僅申請非敏感的 drive.file 權限，只存取由本軟件建立的專屬目錄，不會讀取或修改雲端內其他既有檔案。

-免責聲明：本軟件按「現狀（AS-IS）」提供，不附帶任何明示或暗示保證。在格式化（Format）或清除記憶卡前，請務必自行核實本機及雲端備份完整無誤；開發者不對任何資料遺失承擔責任。

商標聲明：本軟件為獨立開發的第三方工具，與 Google LLC 及 Apple Inc. 並無從屬、贊助或官方合作關係。Google Drive™ 為 Google LLC 之商標；macOS® 為 Apple Inc. 之註冊商標。
