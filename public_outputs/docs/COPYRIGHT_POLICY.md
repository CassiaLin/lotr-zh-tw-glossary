# 版權邊界與公開發布規範 / Copyright & Public Release Policy

[繁體中文](#繁體中文) | [English](#english)

---

<a id="繁體中文"></a>
## 繁體中文

> **聲明**：本文件為專案內部自律規範與實務整理，並非正式法律意見。若有商業使用或進一步法律疑慮，請諮詢專業智慧財產權律師。

### 1. 專案定位
- 本專案為**非官方、非商業**之個人語言學與奇幻文學翻譯研究專案，旨在建立一套具內部一致性、符合台灣繁體中文語感與古典史詩風格的《魔戒》（*The Lord of the Rings*）專有名詞對應系統（Glossary）與翻譯風格指南。
- 本專案與 J.R.R. Tolkien Estate、HarperCollins、Middle-earth Enterprises、New Line Cinema 或任何商業出版社無關。

### 2. 跨國版權現況基準
由於本專案預計於 **GitHub** 公開發布詞彙表與規則文件，須同時兼顧「台灣本地」與「GitHub 伺服器所在地（美國）」的法律環境：

| 區域 | 著作權保護期限 | 《魔戒》原著（1954–1955 / 1965）狀態 |
|---|---|---|
| **台灣、中國大陸、紐西蘭等** | 作者終身＋死後 50 年 | 托爾金逝世於 1973 年，其生前獨立發表之原著本文與附錄 A–F 已於 **2024 年 1 月 1 日進入公版**。 |
| **美國（GitHub 伺服器所在地）** | 1978 年前作品最長 95 年 | 尚未進入公版（預計約 2050 年起陸續屆滿）；須遵守美國著作權法與 DMCA 規範。 |
| **英國、歐盟、日本、加拿大等** | 作者終身＋死後 70 年 | 尚未進入公版（預計 2044 年起屆滿）。 |

#### 特別注意：未進入任何地區公版之內容
即使在台灣，以下內容仍受獨立著作權保護，**不屬於公版範圍**：
1. 托爾金逝世後由其子 Christopher Tolkien 整理編輯出版之遺作（如《精靈寶鑽》、《未完的傳說》、《中土世界歷史》等）。
2. 後世修訂版（例如 2004 年 50 週年版）中由學者新增之序言、校勘說明（*Note on the Text* / *Note on the 50th Anniversary Edition*）與重新編纂之書末總索引（Christina Scull & Wayne G. Hammond 編纂）。
3. 各商業出版社發行之繁體／簡體中文譯本及其譯註、導讀。
4. 電影劇照、官方地圖繪製圖檔、插畫與註冊商標（Logo）。

### 3. 公開發布（GitHub）的允許範圍與四大紅線
在美國著作權法實務下（參見 37 CFR § 202.1(a)），單純的人名、地名、短詞與標題本身通常不受著作權保護；個人原創之中文譯名、音譯規則與自撰評論則屬整理者自身創作。為確保公開倉庫（Repository）符合各國版權規範，本專案嚴格遵守以下邊界：

#### ✅ 允許公開的內容（置於 `public_outputs/`）
1. **純詞彙英中對照表**：僅包含單獨之英文專有名詞（人名、地名、種族、器物、稱號等）與本專案原創／審定之繁體中文譯名。
2. **自主分類架構**：依本專案自行設計之分類維度（角色、地名、種族、器物、音譯表等）重新編排。
3. **原創翻譯原則與自撰註解**：本專案自行撰寫之音譯音節表、意譯策略、語域指南與選譯理由。
4. **機器可讀之純詞彙格式**：由本專案自建詞表匯出之 `glossary.yaml`、`glossary.json`、`GLOSSARY.md`。

#### ❌ 嚴禁公開的四大紅線
1. **零原著語句與全文**：不得將任何《魔戒》英文原著段落、完整例句、詩歌歌謠全文、附錄原文或 `.epub` 電子書檔案放進公開倉庫。
2. **零 2004 年學者索引內容**：不得複製、翻譯或洩漏 50 週年版書末索引中之「登場事件摘要」、「學者簡短說明」、「頁碼」與「特有編排／交叉參照結構」。
3. **零商業譯本照搬**：台灣讀者普遍耳熟能詳之通用慣用譯名（如佛羅多、甘道夫、夏爾、魔多等）可依慣例沿用，但嚴禁整份複製貼上任何市售商業譯本之完整譯名表、譯註或譯文句子。
4. **零官方圖像與商標**：不得收錄原書地圖圖檔、插畫、封面、電影劇照或 Tolkien Estate 註冊商標。

### 4. 本地工作區與公開倉庫隔離機制
為防止誤將受保護檔案推送至 GitHub，本專案透過 `.gitignore` 進行實體隔離：
- **本地私密區（已列入 `.gitignore`，永不提交至 Git）**：`_source_materials/`（含原始 `.epub`、抽取檔、抽取腳本與未定案草稿）、`work/`、`output/`、`.env`。
- **公開發佈區（可安全提交至 GitHub）**：根目錄 `README.md`、`.gitignore`，以及 `public_outputs/`（含 `docs/` 與純詞彙繁中對應表 `glossary/`）。

### 5. 發布前檢查清單（Pre-Push Checklist）
- [ ] `git status` 中沒有任何 `_source_materials/`、`.epub`、`.acsm`、`work/`、`output/` 檔案。
- [ ] 詞彙表中沒有夾帶原著完整句子、詩歌全文或例句摘錄。
- [ ] 詞彙表註解均為自行撰寫，不含 2004 年學者索引之頁碼、事件摘要或商業譯本譯註。
- [ ] 倉庫 README 已清楚標示為「非官方、非商業之繁體中文術語研究專案」。

---

<a id="english"></a>
## English

> **Disclaimer**: This document outlines internal self-governance guidelines and practical copyright boundaries for this project. It does not constitute formal legal advice. For commercial use or specific legal questions, please consult a qualified intellectual property attorney.

### 1. Project Scope
- This is an **unofficial, non-commercial** personal linguistics and literary translation research project aimed at building a consistent Traditional Chinese (Taiwan) proper-noun correspondence system (Glossary) and style guide for *The Lord of the Rings* with a classical epic register.
- This project is not affiliated with, endorsed by, or associated with the J.R.R. Tolkien Estate, HarperCollins, Middle-earth Enterprises, New Line Cinema, or any commercial publisher.

### 2. Cross-Jurisdictional Copyright Baseline
Because this project intends to publish its glossary and translation guidelines on **GitHub**, it must respect both local Taiwanese law and the legal framework of GitHub's hosting jurisdiction (the United States):

| Jurisdiction | Copyright Term | Status of *The Lord of the Rings* (1954–1955 / 1965) |
|---|---|---|
| **Taiwan, China, New Zealand, etc.** | Life + 50 years | J.R.R. Tolkien passed away in 1973; the main text and Appendices A–F published during his lifetime entered the **public domain on January 1, 2024**. |
| **United States (GitHub hosting)** | Up to 95 years for pre-1978 works | Still under copyright (expiring progressively around 2050); subject to U.S. Copyright Law and DMCA. |
| **UK, EU, Japan, Canada, etc.** | Life + 70 years | Still under copyright (expiring starting 2044). |

#### Materials NOT in the Public Domain Anywhere
Even in Life + 50 jurisdictions such as Taiwan, the following materials remain independently copyrighted and are **strictly excluded** from public domain status:
1. Posthumous works edited and published by Christopher Tolkien (e.g., *The Silmarillion*, *Unfinished Tales*, *The History of Middle-earth*).
2. Later scholarly additions in revised editions (such as the 2004 50th Anniversary Edition), including *Note on the Text*, *Note on the 50th Anniversary Edition*, and the newly compiled back-of-book Index by Christina Scull & Wayne G. Hammond.
3. Commercial Traditional/Simplified Chinese translations, their translator notes, and editorial introductions.
4. Film stills, official map artwork, book illustrations, covers, and registered trademarks/logos.

### 3. Public Release Boundaries (GitHub) & Four Strict Red Lines
Under U.S. copyright practice (cf. 37 CFR § 202.1(a)), individual names, titles, words, and short phrases are generally not copyrightable on their own, while original Chinese renderings, transliteration rules, and independently authored commentary constitute original work by the contributor. To ensure full compliance across jurisdictions, this project enforces the following boundaries:

#### ✅ Permitted in Public Releases (`public_outputs/`)
1. **Standalone Term-to-Term Glossaries**: Individual English proper nouns (names, places, peoples, artifacts, titles) paired with this project's original or curated Traditional Chinese renderings.
2. **Independent Taxonomy**: Entries organized strictly under this project's own classification scheme (characters, places, peoples, artifacts, phonetic tables, etc.).
3. **Original Guidelines & Commentary**: Self-authored transliteration tables, semantic translation principles, register guidelines, and rationale notes.
4. **Machine-Readable Pure Glossaries**: `glossary.yaml`, `glossary.json`, and `GLOSSARY.md` exported solely from this project's self-maintained term data.

#### ❌ Four Strict Red Lines (Never Publish)
1. **No Original Text Passages or Full Works**: Never include English prose excerpts, full sentences, complete poems/songs, appendix prose, or `.epub` source files in the public repository.
2. **No 2004 Scholarly Index Content**: Never copy, translate, or reproduce the event summaries, editorial glosses, page citations, or distinctive organizational/cross-reference structure of the 2004 50th Anniversary Edition Index.
3. **No Bulk Copying of Commercial Translations**: Widely established Taiwanese common renderings (e.g., 佛羅多, 甘道夫, 夏爾, 魔多) may be retained by convention, but never copy-paste any commercial edition's complete glossary, translator notes, or translated prose.
4. **No Official Artwork or Trademarks**: Never include official map images, illustrations, book covers, movie stills, or Tolkien Estate trademarks.

### 4. Local Workspace vs. Public Repository Isolation
Physical separation is enforced via `.gitignore` to prevent accidental commits:
- **Local Private Area (`.gitignore`d, never committed)**: `_source_materials/` (original `.epub`, extracted files, local extraction scripts, and working drafts), `work/`, `output/`, `.env`.
- **Public Release Area (safe for GitHub)**: Root `README.md`, `.gitignore`, and `public_outputs/` (`docs/` and standalone `glossary/` files).

### 5. Pre-Push Checklist
- [ ] `git status` contains zero `_source_materials/`, `.epub`, `.acsm`, `work/`, or `output/` files.
- [ ] Glossaries contain zero original prose sentences, poems, or textual excerpts.
- [ ] All commentary and notes are independently written, containing no page numbers, summaries, or structures from the 2004 scholarly index or commercial translations.
- [ ] The repository README clearly states that this is an unofficial, non-commercial Traditional Chinese terminology research project.
