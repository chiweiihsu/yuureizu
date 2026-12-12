# Learning Japanese with Yonesan

## 資料夾結構
- `index.html`：網站主程式（自動讀取 `songs/list.json` 與各首歌的 `.json`）
- `songs/list.json`：23 首歌的總歌單目錄
- `songs/*.json`：每首歌獨立的歌詞、振假名、中文翻譯與時間軸資料

## 日常更新流程
1. 新增歌曲：在 `songs/` 建立對應檔名（如 `songs/shunrai.json`），並將 `songs/list.json` 內該曲目的 `"status"` 改為 `"ready"`。
2. 校對時間軸：在公開網站開啟「校對時間軸」調整完秒數 → 點「複製 JSON（貼回 GitHub）」→ 在 GitHub 編輯對應的 `songs/*.json` 並 Commit，約 30–60 秒全站自動更新。
