# doc-quality-reviewer

一套專為**繁體中文政府標案企劃書、技術報告與研究報告**設計的 AI Agent 文件品質審查技能（Agent Skill）。

透過標準化的 `SKILL.md` 規範，讓 AI 在審查正式文件時不再流於表面潤飾，而是系統性地揪出**前後數據矛盾、合規紅線、章節缺漏與錯別字**，並自動產出**嚴重程度分級表、可直接替換的改寫範例**，以及可離線分享的 **Word (`.docx`) 與 HTML (`.html`) 雙格式審查報告**。

---

## 核心特色

* **四大實務審查維度**
  1. **前後邏輯與數據一致性**：跨章節核對摘要、正文、經費表與結論的數字、百分比、日期與專有名詞。
  2. **結構完整性**：檢視計畫目標、執行方法、期程里程碑、風險控管與預期效益是否齊全。
  3. **合規標準**：比對政府標案評選配分、契約交付項目、法規依據與履約責任紅線。
  4. **錯別字與語句精準度**：揪出錯別字、標點誤用，以及「盡量」、「大概」等模糊承諾。
* **三級優先順序管理**：自動依 **高 (Critical / 必改) -> 中 (Major / 建議修改) -> 低 (Minor / 潤飾)** 排序，方便團隊優先修正致命扣分項。
* **拒絕空泛建議**：針對中高嚴重度問題，直接提供「原文 vs. 改寫建議」對照段落。
* **雙格式實體交付**：審查完成後自動生成可離線瀏覽的 `.html` 檢視報告與可直接發給團隊修訂的 `.docx` Word 報告。

---

## 安裝方式

本專案採用通用的 `SKILL.md` 標準，支援多種主流 AI Agent 與 IDE 工具。只需將本專案中的 `SKILL.md` 放到對應的技能目錄即可啟用：

| 支援工具 / 平台 | 建議放置路徑 |
| :--- | :--- |
| **Google Antigravity** | `.agent/skills/doc-quality-reviewer/SKILL.md` |
| **Claude Code** | `.claude/skills/doc-quality-reviewer/SKILL.md` |
| **Gemini CLI** | `~/.gemini/skills/doc-quality-reviewer/SKILL.md`（或專案對應 skills 目錄） |
| **Cursor / 其他支援 Skill 之工具** | 依該工具之自訂規則／技能路徑匯入 `SKILL.md` |

> **環境需求提醒**：若需讓 Agent 自動執行腳本產出 `.docx` Word 檔案，請確認你的本機 Python 環境已安裝 `python-docx`（執行 `pip install python-docx` 即可）。

---

## 使用範例

安裝完成後，在對話中附上你的企劃書或報告書檔案，直接下達指令即可觸發：

```text
請幫我用 doc-quality-reviewer 審查這份政府標案企劃書，特別留意經費表與摘要數字有沒有對起來，最後幫我輸出 Word 和 HTML 審查報告。
```

若有特定例外條件或招標評選重點，也可直接在指令中補充：

```text
請檢查這份技術報告的結構與邏輯一致性，附錄的原始數據表先不用看，專有名詞請保留原文不要更動。
```

---

## 專案結構

```text
doc-quality-reviewer/
├── SKILL.md                  # 核心技能定義檔（單檔即可安裝使用）
├── README.md                 # 專案說明與安裝指南
├── LICENSE                   # MIT 授權條款
└── examples/
    ├── sample-input.md       # 模擬標案企劃書草稿（含常見數據與語句瑕疵）
    └── sample-output.md      # 實際審查產出之分級建議表與改寫範例
```

---

## 授權條款

本專案採用 [MIT License](LICENSE) 開源授權，歡迎自由使用、修改與二次開發。
