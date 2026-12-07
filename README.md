# 高職競賽資料庫

依據《高職競賽.xlsx》建立的靜態互動網站，適合部署至 GitHub Pages。

## 本機預覽
請在此資料夾執行：
```bash
python -m http.server 8000
```
瀏覽器開啟 http://localhost:8000

也可以使用 VS Code Live Server。請勿只用 `file://` 直接開啟，因為瀏覽器可能會阻擋 JSON 資料載入。

## GitHub Pages 部署
1. 將本資料夾內的所有檔案與 `.github` 資料夾上傳到 GitHub repository 根目錄。
2. 進入 repository 的 Settings → Pages。
3. 在 Build and deployment 選擇 `Deploy from a branch`。
4. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
5. 等待 GitHub Pages 部署完成。

也可使用隨附的 GitHub Actions workflow 自動部署（Settings → Pages 的 Source 選 GitHub Actions）。

## 資料原則
- `data/competitions.json` 由使用者提供的《高職競賽.xlsx》轉換而來。
- 不自行補造競賽、不更改原始分級、不推定空白欄位。
- 網站顯示原始「分級狀態」、「競賽層級」、「智慧商務相關性」及查證備註。

## 智慧商務相關性欄位說明
- 「相關」：依競賽主題初步判斷為與智慧商務相關。
- 「視作品而定」：需依參賽作品主題與內容判斷。
- 此欄位沿用 Excel 原始標示，屬初步判斷，並非正式系所認定標準。
- Excel 未提供電話或電子郵件等聯絡資料，因此詳細視窗不提供虛構的聯絡方式按鈕；以關閉按鈕關閉視窗。
