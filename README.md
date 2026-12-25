# AI 模擬面試官（LINE + n8n）

在 LINE 上傳履歷，AI 就能依照你的背景提問，練習面試。

![流程圖](images/workflow.png)

## 功能
- 上傳履歷後切成段落，存進向量資料庫，對話時依履歷提問
- 可上傳個性檔或背景知識，設定面試官的風格
- 需要時查詢公司的公開資料
- 每天自動刪除超過 30 天的履歷，使用者也能隨時下指令刪除自己的資料

## 檔案
- `workflows/ai-interview-coach.json`：主流程，64 個節點
- `workflows/resume-import.json`：較早的履歷匯入流程，9 個節點

## 怎麼用
1. 在 n8n 匯入 JSON。
2. 換上你自己的 LINE、Google Gemini、Supabase、Firecrawl 憑證。
3. 填入 `YOUR_DATA_TABLE_ID`、`YOUR_FOLDER_ID` 和 webhook 路徑。

檔案裡的憑證名稱、資料表編號和網址路徑都已移除。

使用工具：n8n、LINE Messaging API、Google Gemini、Supabase、Firecrawl。
