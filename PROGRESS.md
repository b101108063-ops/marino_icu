# Marino's The ICU Book 5e — 精讀筆記改寫進度

最後更新：2026-12-22

## 補充：Little ICU Book 3e（2026）更新（2026-12-22）

來源是 *Marino's The Little ICU Book* 第 3 版（Galvagno & Sing，2026）。它是另一本精簡版，不是 *The ICU Book* 6e，所以 5e 章節保留原編號，新內容用 **S 編號**。

- **新增 5 章**：S01 Airway、S02 Bedside Echo、S03 ECMO、S04 TBI、S05 Bradyarrhythmias
- **更新現有章節**：CH04、05、06、11、13、15、16、17、18、21、24、29、32、35、39、41、44、47、51、53、54（另在 CH19、CH45、CH46 加互相參照）
- **已查證的現行指引／公告**（網頁來源寫在各章）：
  - Andexanet alfa 美國停售：FDA 2025-12-18（CH47）
  - AHA 2025 ACLS 與 post-cardiac arrest care（CH21）
  - Surviving Sepsis Campaign 2026（CH04、CH17）
  - Bezlotoxumab 停產（CH41）
  - SIR 2019 影像導引處置抗凝指引（CH05）
  - BTS 2023 pleural disease（CH29）
  - AHA 2025 bradycardia：atropine 1 mg（S05）
  - SOFA-2，JAMA 2025（CH54）
- **已查證（2026-12-22）**：CH53 atropine challenge、S01 頸部超音波數值、S02 fractional shortening、S03 sweep gas、S05 pacing 模式；出處寫在各章註解
- **待人工核對**：
  - CH05：ASRA 2025 間隔為二手整理交叉比對；apixaban 拔管後給藥時間與 IV heparin 只有單一來源
  - CH51：非休克 CIRCI 的 hydrocortisone 沒有指引劑量（60 mg/day 為專家提議）

## 🎉 專案完成（2026-12-14）

53 章 + Ch54 Appendices 已全部改寫為精讀筆記並部署，Hugo build 0 WARN。

- 改寫批次：PR #11–#17（53 章）、PR #18（Ch54 Appendices + CH29/CH41 raw HTML 修正）
- 原書錯誤：各章以 `> 註：` 標出並更正（例：CH01 IO 部位 femur/tibia、CH03 Table 3.3/3.6、CH13 血小板濃度換算、CH54 多個換算表）
- **待人工核對**：標「筆記補充，非原書內容」的段落是依記憶補充，未逐一查證原始文獻，例如：
  - CH03：鈣磷沉澱用 0.1 N HCl
  - CH13：platelet refractoriness 主要為 HLA 抗體
  - CH54：MetLife 理想體重表更正值、PEF 依公式重算、CAM-ICU 新版判讀、50 mSv 為職業上限
  - 先前各批：REVISE、POINTER、APROCCHSS、MHAUS dantrolene、2024 ARDS global definition、EXTRIP 等
- 之後若有新版（6e）或指引更新，依下方寫作規範逐章更新

## 目標

把 `content/marino_icu/` 的 53 章，全部改成**依原書整理、自己用中文寫的精讀筆記**，不是逐句翻譯，原因是網站公開，逐句翻譯會牽涉版權問題。每章都要涵蓋原書整章範圍。

## 進度總覽

- ✅ 已完成：**53 / 53 章**
- ⬜ 待做：**0 章**（Ch54 Appendices 已收錄，PR #18）

## 章節狀態

| 章 | 標題 | 狀態 | 備註 / PR |
|---|---|---|---|
| 01 | Vascular Access Primer | ✅ | PR #17 |
| 02 | Central Venous Access | ✅ | PR #5 |
| 03 | The Indwelling Vascular Catheter | ✅ | PR #17 |
| 04 | Alimentary Prophylaxis | ✅ | PR #14 |
| 05 | Venous Thromboprophylaxis | ✅ | PR #14 |
| 06 | Analgesia and Sedation in the ICU | ✅ | PR #8 |
| 07 | Oximetry and Capnography | ✅ | PR #7 |
| 08 | The Pulmonary Artery Catheter | ✅ | PR #7 |
| 09 | Systemic Oxygenation | ✅ | PR #6 |
| 10 | Intravenous Fluids | ✅ | PR #6 |
| 11 | Fluid Management | ✅ | PR #5 |
| 12 | Anemia and Red Blood Cell Transfusions | ✅ | PR #5 |
| 13 | Platelets and Plasma | ✅ | PR #17 |
| 14 | Approaches to Clinical Shock | ✅ | PR #14 |
| 15 | Hemorrhagic Shock | ✅ | PR #14 |
| 16 | Cardiogenic Shock | ✅ | PR #8 |
| 17 | Inflammatory Shock Syndromes | ✅ | PR #9 |
| 18 | Acute Heart Failure(s) | ✅ | PR #4 |
| 19 | Tachyarrhythmias | ✅ | PR #9 |
| 20 | Acute Coronary Syndromes | ✅ | PR #4 |
| 21 | Cardiac Arrest | ✅ | PR #15 |
| 22 | Acute Pulmonary Embolism | ✅ | PR #4 |
| 23 | Asthma and COPD in the ICU | ✅ | PR #4 |
| 24 | Acute Respiratory Distress Syndrome | ✅ | PR #15 |
| 25 | Oxygen Inhalation | ✅ | PR #3 |
| 26 | Noninvasive Ventilation | ✅ | PR #15 |
| 27 | Conventional Mechanical Ventilation | ✅ | PR #5 |
| 28 | The Ventilator-Dependent Patient | ✅ | PR #15 |
| 29 | Ventilator-Associated Pneumonia | ✅ | PR #4 |
| 30 | Discontinuing Mechanical Ventilation | ✅ | PR #4 |
| 31 | Acid-Base Analysis | ✅ | PR #11 |
| 32 | Lactic Acidosis and Ketoacidosis | ✅ | PR #2 |
| 33 | Metabolic Alkalosis | ✅ | PR #16 |
| 34 | Acute Kidney Injury | ✅ | PR #3 |
| 35 | Sodium | ✅ | PR #11 |
| 36 | Potassium | ✅ | PR #11 |
| 37 | Magnesium | ✅ | PR #11 |
| 38 | Calcium and Phosphorus | ✅ | PR #11 |
| 39 | Liver Failure | ✅ | PR #5 |
| 40 | Acute Pancreatitis | ✅ | PR #16 |
| 41 | Abdominal Infections in the ICU | ✅ | PR #5 |
| 42 | Urinary Tract Infections in the ICU | ✅ | PR #5 |
| 43 | Thermoregulatory Disorders | ✅ | PR #12 |
| 44 | Fever in the ICU | ✅ | PR #12 |
| 45 | Disorders of Consciousness | ✅ | PR #12 |
| 46 | Disorders of Movement | ✅ | PR #3 |
| 47 | Acute Stroke in the ICU | ✅ | PR #13 |
| 48 | Nutritional Requirements | ✅ | PR #13 |
| 49 | Enteral Nutrition | ✅ | PR #13 |
| 50 | Parenteral Nutrition | ✅ | PR #3 |
| 51 | Adrenal and Thyroid Dysfunction | ✅ | PR #16 |
| 52 | Pharmaceutical Drug Overdoses | ✅ | PR #13 |
| 53 | Nonpharmaceutical Poisons | ✅ | PR #16 |
| 54 | Appendices | ✅ | PR #18 |

「原約 X%」是改寫前，舊內容相對原書的份量，用字數粗估。

## 剩餘工作順序

1. ~~**第 1 組**（筆記太薄，12 章）~~：✅ 全部完成（PR #11、#12、#13）
2. ~~**第 2 組**（中等份量，12 章）~~：✅ 全部完成（PR #14、#15、#16）
3. ~~**第 4 組**（份量 50–65%，但仍是舊格式，3 章）~~：✅ 全部完成（PR #17）
4. ~~視需要補 Ch54 Appendices~~：✅ 已收錄（PR #18）；並修正 CH29、CH41 的 raw HTML（`<br>`）

## 寫作規範

- **Front matter**：`source: "Marino's The ICU Book (5th Edition)"`、`specialty`、`weight`、`chapter: "CHxx"`、`title`（用 5e 目錄的英文章名）、`format: "精讀筆記"`。若改過檔名或網址，要加 `aliases` 轉址舊網址。
- **開頭**：一行說明「依原書整理的中文精讀筆記，不是原文翻譯」，接著寫「本章主軸」。
- **結構**：導讀摘要（條列）→ 關鍵數值表 → 依原書章節分節整理 → A Final Word → 延伸閱讀。
- **語言**：繁體中文，醫學名詞保留英文。
- **不可以**：逐句翻譯、照抄原書段落、照抄完整參考文獻清單。
- **延伸閱讀**：只列原書確實引用的指引或綜論。寫之前要對照 PDF 的 References 確認，不確定就只寫「完整文獻清單請見原書第 X 章」。
- **原書錯誤**：表格與內文不一致、明顯印錯、資訊已過時（例如 ranitidine 下市、HES 規範收緊），就用 `>` 引用框加註說明，不要照抄錯誤數值。

## 工作流程

- 原書章節 PDF 放在本機 `~/Downloads/Marino The ICU Book 5e chapters/`，檔名格式為 `ChXX 標題.pdf`。可用 `pdftotext` 擷取內文，References 之前的部分是正文。
- 每批 2–7 章，各開一個 branch（`notes/<組別>-batchN`），PR 的 base 設為 `main`。
- 劑量、閾值等數值寫完後，逐項對照 PDF 檢查。
- merge 進 main 後，GitHub Actions（`.github/workflows/hugo.yml`）會自動部署到 GitHub Pages。

## 已完成的結構修正（PR #1）

- 合併了誤標章名的重複檔案（舊 CH22 Severe Sepsis、CH29 Hemodynamic Monitoring）
- 改正 CH12、18、26、28 的檔名與標題，所有標題對齊 5e 目錄
- 補齊 front matter，source 從 4th 改為 5th Edition
- 移除根目錄的舊 CH11–20、已 commit 的 `public/`、`.hugo_build.lock`、`layouts/tintinalli/`，並新增 `.gitignore`

## 版面（2026-12 改版）

- 樣式集中在 `assets/css/site.css`；共用外框在 `layouts/_default/baseof.html`
- 首頁分組在 `data/groups.yaml`，依 `weight` 起訖；分組是瀏覽用，不是原書的 Section
- 引用區塊依開頭文字自動套樣式：`本頁…` 來源說明、`**更新` 黃底、`⚠️` 紅底、`x = …` 公式、其他為一般註解
- 第一欄標題為「關鍵…」的表格會套關鍵數值樣式
- 含「（精讀筆記）」的 h2 不顯示，因為頁面標題已有章名
