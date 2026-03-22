# OpenClaw 記憶與向量資料庫 (RAG) 設定指南

本文件整理了 OpenClaw 如何管理長期/短期記憶，以及如何配置向量資料庫 (Retrieval-Augmented Generation, RAG) 的完整流程。

---

## 1. 記憶管理機制概覽

OpenClaw 將記憶分為兩大類：

| 記憶類型 | 儲存方式 | 作用 |
| :--- | :--- | :--- |
| **短期記憶 (Short-term)** | 階段性對話歷史 (`compaction.ts`) | 維持當前對話的連貫性，會自動進行摘要壓縮以符合 Token 限制。 |
| **長期記憶 (Long-term)** | Markdown 檔案 (`MEMORY.md` 與 `memory/*.md`) | 通過向量搜尋 (RAG) 讓 Agent 能夠檢索過去的知識、筆記或專案背景。 |

### 長期記憶加載順序
程式啟動後，會依以下順序讀取 Markdown 內容作為系統上下文 (Context)：
1.  `AGENTS.md` (Agent 身份定義)
2.  `SOUL.md` (Agent 性格定義)
3.  `TOOLS.md` (工具說明)
4.  `MEMORY.md` (核心長期記憶)
5.  `memory/*.md` (分散的記憶片段)

---

## 2. 向量資料庫與 RAG 技術設定

OpenClaw 預設啟用向量搜尋功能，讓對話能夠「聯想」相關的 Markdown 內容。

### 後端模式 (Backends)
*   **Built-in (預設推薦)**：內建 SQLite + `sqlite-vec` 擴充，適合大多數個人用戶。
*   **QMD (Quick Markdown)**：高效能的外部索引工具，適合處理極大量文檔。

### 嵌入模型提供者 (Embedding Providers)
您可以選擇不同的方式來產生向量 (Embeddings)：

#### A. 雲端服務 (OpenAI / Gemini / Voyage / Mistral)
這是最穩定的選擇。
```bash
# 設定提供者
openclaw config set agents.defaults.memorySearch.provider openai
# 設定 API Key
openclaw configure --section model
```

#### B. 完全本地化 (Offline / Privacy)
使用本地 CPU/GPU 運算向量。
1.  安裝依賴：`npm install node-llama-cpp`
2.  設定提供者：
    ```bash
    openclaw config set agents.defaults.memorySearch.provider local
    ```
    *系統會自動下載輕量級模型（如 nomic-embed-text）。*

#### C. 使用第三方本地 API (如 LM Studio)
如果您在內網已啟動 LM Studio，可以將 OpenClaw 指向它：
```bash
# 設定為 openai 相容模式
openclaw config set agents.defaults.memorySearch.provider openai
# 設定 LM Studio 的 IP 與連接埠 (需加上 /v1)
openclaw config set agents.defaults.memorySearch.remote.baseUrl http://192.168.1.109:1234/v1
# 指定模型名稱
openclaw config set agents.defaults.memorySearch.model text-embedding-qwen3-embedding-0.6b
# (可選) 填寫佔位 API Key
openclaw config set agents.defaults.memorySearch.remote.apiKey sk-lm-studio
```

---

## 3. 維護與故障排除指令

### 檢查記憶狀態
```bash
openclaw memory status --deep
```
**關鍵指標解讀：**
*   `Indexed: 14/14 files`：所有檔案已索引。
*   `Dirty: no`：資料庫已是最新的。
*   `Vector: ready`：SQLite 向量擴充載入正常。
*   `Embedding cache`：看到數字增加代表向量化服務運行中。

### 強制重新索引
如果您修改了 `MEMORY.md` 但搜索不到最新內容，請執行：
```bash
openclaw memory index --force
```

### 搜尋測試
您可以直接從 CLI 測試向量檢索是否靈敏：
```bash
openclaw memory search "您的關鍵字"
```

---

## 4. 故障排除與實戰試錯經驗

在設定過程中，如果遇到問題，可以參考以下整理的常見情境：

### ❌ 問題 1：指令錯誤 (Unknown command 'sync')
*   **錯誤現象**：執行 `openclaw memory sync --force` 顯示錯誤。
*   **修正**：OpenClaw 的同步/重做索引指令是 **`index`**。
*   **正確指令**：
    ```bash
    openclaw memory index --force
    ```

### ❌ 問題 2：後端模式衝突 (Backend mode mismatch)
*   **錯誤現象**：設定了 OpenAI `baseUrl` 但 `memory status` 卻顯示 `Provider: qmd`。
*   **原因**：系統全域設定了 `memory.backend: qmd`，這會覆蓋掉 `builtin` 的設定。
*   **修正**：切換回內建模式：
    ```bash
    openclaw config set memory.backend builtin
    ```

### ❌ 問題 3：批次處理失敗 (Batch: disabled)
*   **現象**：在狀態中看到 `Batch: disabled (failures 0/2)`。
*   **說明**：這通常發生在 LM Studio 或 Ollama 等本地 API 對 OpenAI 批次介面相容性不完全時。
*   **影響**：**無大礙**。OpenClaw 會自動退回到「單次請求」模式處理。只要 `Embedding cache` 數字有在增加，代表功能依然正常。

### ❌ 問題 4：狀態顯示 0/14 files 但緩存卻有增加
*   **現象**：`Indexed: 0/14 files` 但 `Embedding cache: 6 entries`。
*   **說明**：這代表背景正在處理中，但檔案尚未完全同步完成。
*   **追蹤方式**：加入 `--verbose` 參數查看實時進度：
    ```bash
    openclaw memory index --verbose
    ```

---

*文件版本：2026-03-22*
*由 Antigravity AI 整理產出*
