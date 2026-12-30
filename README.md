# 《魔戒》台灣繁體中文翻譯對應系統 / The Lord of the Rings (zh-TW) Terminology System

[繁體中文](#繁體中文) | [English](#english)

---

<a id="繁體中文"></a>
## 繁體中文

> **非官方、非商業專案**：本倉庫為個人語言學與奇幻文學翻譯研究專案，與 J.R.R. Tolkien Estate、HarperCollins、Middle-earth Enterprises 或任何商業出版社無關。

### 1. 專案緣起
《魔戒》（*The Lord of the Rings*）原著於台灣已進入公版領域，但市面各中譯本在專有名詞、音譯／意譯取向與文風上各有分歧。本專案希望先從最基礎的**台灣繁體中文專有名詞對應系統**著手，建立一套一致、透明、且尊重台灣讀者與影視觀眾既有習慣的公開詞彙表。

### 2. 專案階段目標

#### 目標 1：建立台灣繁中專有名詞字彙表（進行中）
- **1 對 1 為主、1 對多為輔（至多 3 個）**：
  - **高度共識詞（1 對 1 鎖定）**：台灣繁中讀者、電影與影集觀眾已普遍習慣、幾乎無爭議之專有名詞，直接採單一譯名鎖定，不刻意硬湊多個選項。
  - **爭議／分歧詞（1 對 2～3 排序）**：僅針對各譯版與社群確有明顯分歧的詞條，依台灣繁中圈大致熟悉度由高到低列出 **2 個、至多 3 個**候選譯名（排除冷門版本與機翻），供檢視、比較與後續拍板。
- **產出格式**：同時維護人讀版 Markdown（`.md`）與機器可讀結構化資料（`.yaml`／`.json`），方便社群討論與後續自動化工具串接。

#### 後續目標（待目標 1 完成後再展開）
- **目標 2**：訂定翻譯風格指南（語氣分層、古典史詩尺度、詩歌處理等）。
- **目標 3**：建立本地端個人使用之 AI 輔助翻譯與雙語閱讀管線（不公開任何原著文本）。

### 3. 版權邊界與公開規範
為同時符合台灣本地與 GitHub 伺服器所在地（美國）的著作權規範，本專案嚴格遵守以下紅線：
- **零原著語句與全文**：不收錄任何英文原著句子、段落、詩歌或電子書檔案。
- **零 2004 年學者索引內容**：不複製或洩漏 50 週年版書末索引之事件摘要、註解、頁碼與特有編排。
- **零商業譯本照搬**：不整份複製任何市售商業譯本之譯名表或譯註。
- **零官方圖像與商標**：不收錄原書地圖、插畫、劇照或官方 Logo。

完整規範請參閱：[public_outputs/docs/COPYRIGHT_POLICY.md](public_outputs/docs/COPYRIGHT_POLICY.md)

### 4. 目錄結構
```text
.
├── README.md                                        # 專案總覽（本文件）
├── .gitignore                                       # 隔離 _source_materials/ 等本地私密區
└── public_outputs/                                  # 公開產出區（純詞彙對照與自撰文件）
    ├── docs/
    │   └── COPYRIGHT_POLICY.md                      # 版權邊界與公開發布規範（繁中／英雙語）
    └── glossary/
        ├── 01_tw_canonical_locked.md                # 第一批：台灣繁中高度共識詞彙（人讀版）
        ├── 01_tw_canonical_locked.yaml              # 第一批：台灣繁中高度共識詞彙（資料版）
        ├── 02_disputed_terms_ranked.md              # 第二批：爭議／分歧詞彙排行表（人讀版）
        └── 02_disputed_terms_ranked.yaml            # 第二批：爭議／分歧詞彙排行表（資料版）
```

---

<a id="english"></a>
## English

> **Unofficial & Non-Commercial Project**: This repository is a personal linguistics and literary translation research project. It is not affiliated with, endorsed by, or associated with the J.R.R. Tolkien Estate, HarperCollins, Middle-earth Enterprises, or any commercial publisher.

### 1. Overview
While the original text of *The Lord of the Rings* has entered the public domain in Taiwan, existing Chinese editions diverge noticeably in proper-noun conventions, transliteration vs. semantic translation choices, and prose style. This project starts from the foundation: building a clean, consistent, and transparent **Traditional Chinese (Taiwan, `zh-TW`) terminology correspondence system** that respects established Taiwanese reader and film-audience conventions while systematically cataloging disputed terms.

### 2. Project Milestones

#### Milestone 1: Traditional Chinese (`zh-TW`) Terminology Glossary (In Progress)
- **One-to-One by Default; One-to-Many Only Where Disputed (Max 3 Candidates)**:
  - **High-Consensus Terms (1-to-1 Locked)**: Terms widely established across Taiwanese readers, film trilogies, and series are locked directly to a single canonical rendering without padding unnecessary alternatives.
  - **Disputed / Divergent Terms (1-to-2 or 1-to-3 Ranked)**: Strictly for terms with genuine divergence across editions or community discussions, listing **2 (and at most 3)** candidate renderings ordered by approximate familiarity in Taiwan (`zh-TW`), excluding obscure or machine-translated variants.
- **Output Formats**: Maintained in both human-readable Markdown (`.md`) and machine-readable structured data (`.yaml` / `.json`) for community review and downstream tooling.

#### Future Milestones (To Be Scoped After Milestone 1)
- **Milestone 2**: Translation style guide (register hierarchy, classical epic tone, poetry conventions).
- **Milestone 3**: Local-only personal AI-assisted translation and bilingual reading pipeline (zero original book text published).

### 3. Copyright Boundaries & Public Release Policy
To respect copyright laws both locally in Taiwan and in GitHub's hosting jurisdiction (the United States), this project enforces four strict red lines:
- **No Original Text Passages**: Zero English sentences, excerpts, poems, or ebook source files.
- **No 2004 Scholarly Index Content**: Zero event summaries, editorial glosses, page numbers, or organizational structures from the 2004 50th Anniversary Edition Index.
- **No Bulk Copying of Commercial Translations**: Never copy-paste any commercial edition's glossary or translator notes.
- **No Official Artwork or Trademarks**: Zero official maps, illustrations, film stills, or logos.

See full policy: [public_outputs/docs/COPYRIGHT_POLICY.md](public_outputs/docs/COPYRIGHT_POLICY.md)

### 4. Repository Structure
```text
.
├── README.md                                        # Project overview (this file)
├── .gitignore                                       # Isolates _source_materials/ and local files
└── public_outputs/                                  # Public deliverables (standalone glossaries & docs)
    ├── docs/
    │   └── COPYRIGHT_POLICY.md                      # Copyright & public release policy (zh-TW / EN)
    └── glossary/
        ├── 01_tw_canonical_locked.md                # Batch 1: High-consensus zh-TW terms (Markdown)
        ├── 01_tw_canonical_locked.yaml              # Batch 1: High-consensus zh-TW terms (YAML)
        ├── 02_disputed_terms_ranked.md              # Batch 2: Ranked disputed terms (Markdown)
        └── 02_disputed_terms_ranked.yaml            # Batch 2: Ranked disputed terms (YAML)
```
