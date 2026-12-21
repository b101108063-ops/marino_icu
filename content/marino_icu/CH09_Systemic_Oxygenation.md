---
source: "Marino's The ICU Book (5th Edition)"
specialty: "Critical Care Medicine"
weight: 9
chapter: "CH09"
title: "Systemic Oxygenation"
format: "精讀筆記"
---

## Chapter 9: Systemic Oxygenation（精讀筆記）

> 本頁是依原書第 9 章整理的中文精讀筆記，不是原文翻譯；圖表編號（Figure/Table 9.x）供對照原書使用。

**本章主軸**：ICU 的處置以「促進組織氧合」為核心，但臨床上**量不到組織 O₂**，只能用全身 O₂ 運輸指標（DO₂、VO₂、O₂ extraction）與 lactate 間接推估。本章是重症照護的核心知識：血中 O₂ 的計算、O₂ 運輸與 extraction、靜脈血氧（SvO₂、ScvO₂、StO₂），以及 Marino 對「lactate = 缺氧」的重新詮釋。

## 導讀摘要

- **CaO₂ = 1.34 × Hb × SaO₂ + 0.003 × PaO₂**；正常約 20 mL/dL，溶解 O₂ 只占約 1.5%
- **貧血對 CaO₂ 的影響遠大於低血氧**：Hb 減半 → CaO₂ 減半；PaO₂ 減半 → CaO₂ 只降約 20%
- 血中 O₂ 約 70% 在**靜脈**，無法用於有氧代謝
- **DO₂ = CO × CaO₂ × 10**（正常 900–1,100 mL/min）；**VO₂ = CO × (CaO₂ − CvO₂) × 10**（正常 200–270 mL/min）
- 計算的 VO₂ 誤差 ±18%（變化 < 18% 不算有意義）；直接量（metabolic cart）誤差 ±5%
- **O₂ER = VO₂ / DO₂ ≈ SaO₂ − SvO₂ ≈ 1 − SvO₂**；正常 0.2–0.3
- DO₂ 下降時 extraction 代償增加、VO₂ 不變；**extraction 達 50%** 時 VO₂ 開始 delivery-dependent = O₂ 受限代謝門檻
- **SvO₂**：正常 65–75%；**< 65%** DO₂ 下降；**≤ 50%** 組織氧合受威脅；**> 80%** O₂ 利用障礙（多為 sepsis）；變化 > 5% 才有意義
- **ScvO₂**：重症病人比 SvO₂ 高約 7%（休克可達 18%）；看趨勢；休克目標 70%
- **StO₂（NIRS）** 主要反映靜脈血氧；正常與異常值難定義
- **Lactate** 與死亡率相關，但**不代表缺氧**：大多數高 lactate 來自**有氧產生**（sepsis 抑制 PDH、壓力、thiamine 缺乏）
- Lactate 是**氧化燃料**：熱量與 glucose 相當，壓力下可供心肌約 60%、腦約 25–30% 能量
- Marino：細胞內本來就是低 O₂ 環境，多重器官衰竭更可能是**發炎性傷害**而非缺氧

| 關鍵數值 | 內容 |
|---|---|
| 動脈 / 靜脈 PO₂ | 90 / 40 mm Hg |
| 動脈 / 靜脈 SO₂ | 98% / 73% |
| CaO₂ / CvO₂ | 20 / 15 mL/dL |
| 血中 O₂ 總量 | 動脈 250 mL、靜脈 555 mL |
| P50 | ~27 mm Hg |
| O₂ 溶解係數 | 0.003 mL/dL/mm Hg |
| CO | 5–6 L/min（2.4–4.0 L/min/m²） |
| DO₂ | 900–1,100 mL/min（520–600 mL/min/m²） |
| VO₂ | 200–270 mL/min（110–160 mL/min/m²） |
| O₂ER | 0.2–0.3 |
| SaO₂ − SvO₂ | 正常 20–30%；≥ 50% 受威脅；< 20% 利用障礙 |
| SvO₂ | 正常 65–75%；≤ 50% 受威脅；> 80% 利用障礙 |
| 每日 lactate 產量 | ~20 mmol/kg |

---

### 一、血中的 O₂

#### 正常值（Table 9.1，37°C、Hb 15 g/dL）

| | 動脈 | 靜脈 |
|---|---|---|
| PO₂ | 90 mm Hg | 40 mm Hg |
| SO₂ | 98% | 73% |
| Hb 結合 O₂ | 19.7 mL/dL | 14.7 mL/dL |
| 溶解 O₂ | 0.27 mL/dL | 0.1 mL/dL |
| **O₂ content** | **20 mL/dL** | **15 mL/dL** |
| 血量（總 5 L） | 1.25 L（25%） | 3.75 L（75%） |
| O₂ 總量 | 250 mL | 555 mL |

#### 氧合血紅素解離曲線（Figure 9.1）

- SO₂ = 氧合 Hb / 總 Hb（oximetry 量，見 Ch7）；主要取決於 **PO₂ 與 Hb 對 O₂ 的親和力**
- **S 形曲線的好處**：
  1. 動脈 PaO₂ 在**上方平坦段** → PaO₂ 降到 60 mm Hg，SO₂ 也只小幅下降
  2. 靜脈 PO₂（約 40）在**陡峭段** → 有利於肺微血管攝取 O₂
- **P50**（SO₂ 50% 時的 PO₂）正常約 **27 mm Hg**
  - **右移**（P50 ↑）→ 組織較易釋放 O₂
  - **左移**（P50 ↓）→ 不易釋放；例：ACD 保存 3 週的血因 **2,3-DPG 耗竭**，P50 可降到 15
- 曲線移動在肺與組織的效果相反（左移妨礙組織釋放、但有利於肺攝取），對整體 O₂ 交換的意義不明確

#### O₂ content

**Hb 結合 O₂**
> HbO₂ = 1.34 × Hb × SO₂（mL/dL；SO₂ 用小數）

**溶解 O₂**
- 血漿約 93% 是水，O₂ 不易溶 → 需要 Hb 攜帶
- 溶解度與體溫成反比；37°C 時每 1 mm Hg PO₂ 溶解 0.003 mL/dL
> 溶解 O₂ = 0.003 × PO₂（mL/dL）

**動脈 O₂ content**
> CaO₂ = (1.34 × Hb × SaO₂) + (0.003 × PaO₂)

- 正常值代入：19.7 + 0.27 ≈ **20 mL/dL（200 mL/L）**，溶解 O₂ 只占約 **1.5%**

**貧血 vs 低血氧（Figure 9.2）**

| 變化 | CaO₂ |
|---|---|
| Hb 減半（15 → 7.5） | 20 → 10 mL/dL（**−50%**） |
| PaO₂ 減半（90 → 45；SaO₂ 98% → 78%） | 20 → 16 mL/dL（**−20%**） |

→ **貧血對動脈氧合的影響遠大於低血氧**。

**靜脈 O₂ content**
> CvO₂ = (1.34 × Hb × SvO₂) + (0.003 × PvO₂)

- Mixed venous（右心或肺動脈）正常約 **15 mL/dL**，溶解 O₂ < 1%
- CaO₂ − CvO₂ = 5 mL/dL（50 mL/L）→ 每公升血液被組織取走 50 mL O₂
- CO 5 L/min × 50 = **250 mL/min** = 成人靜息 O₂ 消耗 → 血液氧合能反映組織 O₂ 利用

**簡化公式**：溶解 O₂ 太少，常省略 → **O₂ content = 1.34 × Hb × SO₂**

#### 血中 O₂ 的分布

- 動脈 O₂ content 雖較高，但動脈只占 25% 血量
- 血中 O₂ 總量（250 + 555 = 805 mL）中，約 **70% 在靜脈**，無法用於有氧代謝

---

### 二、O₂ 運輸

#### 正常值（Table 9.2）

| 參數 | 絕對值 | 依 BSA 校正 |
|---|---|---|
| Cardiac output | 5–6 L/min | 2.4–4.0 L/min/m² |
| **DO₂** | 900–1,100 mL/min | 520–600 mL/min/m² |
| **VO₂** | 200–270 mL/min | 110–160 mL/min/m² |
| **O₂ER** | 0.2–0.3 | — |

（一般成人 BSA 約 1.7 m²；BSA 計算見 Equation 8.3）

#### O₂ delivery（DO₂）

> **DO₂ = CO × CaO₂ × 10 = CO × (1.34 × Hb × SaO₂) × 10**（mL/min；×10 把 mL/dL 換成 mL/L）

- 需要三個數值：**CO、Hb、SaO₂**；依體型校正時用 cardiac index

#### O₂ uptake（VO₂）

- O₂ 不儲存在組織 → VO₂ 也等於**組織 O₂ 消耗**

> **VO₂ = CO × (CaO₂ − CvO₂) × 10 = CO × 1.34 × Hb × (SaO₂ − SvO₂) × 10**

- 即 Fick 公式的變形（**reverse Fick**）
- 需要四個數值：DO₂ 的三個 + **mixed venous SvO₂**（需要 PAC）

**計算值的變異（Table 9.3）**

| 測量 | 變異 |
|---|---|
| Thermodilution CO | ±10% |
| Hb | ±2% |
| SO₂ | ±2% |
| O₂ content | ±4% |
| CaO₂ − CvO₂ | ±8% |
| **計算的 VO₂** | **±18%** |
| **量測的 VO₂** | **±5%** |

→ 計算的 VO₂ **變化至少 18%** 才算有意義。

**計算 vs 量測 VO₂**
- 計算值**不含肺部 VO₂**：正常 < 5%，肺部發炎時可達 20%
- 量測：metabolic cart（indirect calorimetry，見 Ch48）接在近端氣道，量吸入/呼出 O₂ 濃度與 minute ventilation
> VO₂ = VE × (FiO₂ − FeO₂)
- 誤差小（±5%），但需要特殊設備與人員

#### O₂ extraction ratio（O₂ER）

> **O₂ER = VO₂ / DO₂ = (SaO₂ − SvO₂) / SaO₂**

- SaO₂ 接近 100% 時：**O₂ER ≈ SaO₂ − SvO₂ ≈ 1 − SvO₂**
- 正常 VO₂ 約為 DO₂ 的 25% → **O₂ER 約 0.25（0.2–0.3）**：正常情況只有 1/4 送到微血管的 O₂ 被組織取用

---

### 三、O₂ extraction 的調控

> **VO₂ = DO₂ × O₂ER**

- DO₂ 下降時，**O₂ER 等比例增加** → VO₂ 維持不變
- O₂ER 無法完全代償時 → VO₂ 開始下降 = **O₂ 受限（anaerobic）代謝**開始

#### Figure 9.3：DO₂ 與 VO₂ 的關係

- SaO₂ 通常 > 90%，可用 (SaO₂ − SvO₂) 代表 extraction
- DO₂ 往下降：
  - 起初 VO₂ 不變（SaO₂ − SvO₂ 代償上升）
  - (SaO₂ − SvO₂) 從 25% 升到 **50%** 時，VO₂ 開始下降
  - 之後 VO₂ 隨 DO₂ 下降 = **delivery-dependent** = O₂ 受限代謝的門檻
- → **(SaO₂ − SvO₂) 可用來評估 DO₂ 與 VO₂ 的平衡，並辨識組織氧合何時受威脅**

#### (SaO₂ − SvO₂) 的判讀（SaO₂ > 90%、代謝率正常時）

| SaO₂ − SvO₂ | 意義 |
|---|---|
| **20–30%** | 正常 |
| **> 30%** | **DO₂ 下降**（低血氧、貧血或 CO 下降） |
| **≥ 50%** | **組織氧合受威脅或已受損**（動物實驗證實） |
| **< 20%** | **組織 O₂ 利用障礙**，多為 **sepsis**（又稱「周邊分流」，表現類似周邊動靜脈分流） |

- SaO₂：pulse oximetry 連續監測（ICU 必備）
- SvO₂：肺動脈 mixed venous 血，需要 PAC；特殊 PAC 可連續測（venous oximetry，見 Ch7、Figure 7.5）

#### SvO₂

- SaO₂ 接近 100% 時可單用 SvO₂（O₂ER ≈ 1 − SvO₂）：**extraction 上升 → SvO₂ 下降**

| SvO₂ | 意義 |
|---|---|
| **65–75%** | 正常 |
| 自發變化 | 平均約 5% → **變化 > 5% 才有意義** |
| **< 65%** | DO₂ 下降（低血氧、貧血、CO 下降） |
| **≤ 50%** | 組織氧合受威脅或受損 |
| **≥ 80%** | 代謝組織 **O₂ 利用障礙**，多為 sepsis |

#### ScvO₂（central venous）

- PAC 使用減少後，焦點轉到 **SVC 的 ScvO₂**
1. 健康人 ScvO₂ < SvO₂；但**重症病人 ScvO₂ 比 SvO₂ 平均高約 7%**，**休克時可差到 18%**
   - ScvO₂ 受**腦部靜脈血**影響大；休克時周邊血管收縮、腦血流相對保留 → ScvO₂ 偏高
2. 雖有差距，**變化方向通常一致**；**趨勢比單一數值可靠**；有意義變化同樣是 > 5%
3. 正常值定義不清，但 **ScvO₂ 70%** 是循環休克血行動力學處置的建議目標之一
- CVC 與 PICC 都有可連續監測 ScvO₂ 的 oximetry 款

#### StO₂（tissue O₂ saturation，NIRS）

- **Near-infrared spectroscopy**：皮膚上的光學探頭量下方組織微循環中 Hb 的 SO₂
- 名稱有誤導性：量的大多是**血液**，而微循環血液多在小靜脈 → **主要反映靜脈血氧**（肌肉中也受 myoglobin 影響）
- 成人用於監測**大腦皮質**與**骨骼肌**
- 循環休克時骨骼肌 StO₂ 變化與 DO₂ 變化密切相關 → 可能作為**非侵襲追蹤 DO₂** 的方法
- 主要限制：健康人與休克病人變異都很大，**無法定義正常與異常值**（光子在組織中散射，程度因人、因病而異）

---

### 四、Lactate

- **血漿 lactate > 2 mmol/L** 被視為最可靠的組織氧合不足指標，也是循環休克診斷要件之一
- 但傳統觀念正在改變

#### Lactate 與存活（Figure 9.4）

- **初始 lactate** 越高，院內死亡率越高
- **Lactate clearance**（恢復正常所需時間）越長，死亡率越高
- → lactate 監測很重要；但**這不代表 lactate 是組織缺氧的指標**

#### 循環論證

- 「lactate 與存活相關 → lactate 代表缺氧」的推論，建立在「O₂ 缺乏是重症細胞死亡的普遍原因」這個觀念上
- 而這個觀念本身又主要來自「lactate 與存活相關」→ **循環論證**

#### 反證

- 細胞內（尤其 mitochondria）PO₂ 難以量測 → **沒有證據**顯示重症細胞死亡是缺氧造成的
- 反面證據：
  - 動物實驗用 **¹⁸F-fluoromisonidazole**（細胞缺氧的正子標記）：septic shock 時各主要器官**都沒有細胞缺氧**
  - 人體骨骼肌 PO₂：**septic shock 時組織 PO₂ 反而上升**
- 正常骨骼肌細胞內 PO₂ 平均約 5 mm Hg（可 < 1），心肌細胞 0.2–2.4 mm Hg → **細胞本來就在極低 PO₂ 下運作**
- 低 O₂ 環境其實有好處：**降低氧化性細胞傷害**
- → 細胞缺氧可能不是重症細胞死亡的普遍原因，**有氧 lactate 生成可能比想像中常見**

#### 有氧 lactate 生成（Figure 9.5）

- 葡萄糖代謝兩條路：
  - **Glycolysis**（細胞質）：有無 O₂ 都能進行
  - **Oxidative phosphorylation**（mitochondria）：需要 O₂
- 傳統：有 O₂ → pyruvate 經 **PDH** 進 mitochondria；沒 O₂ → pyruvate 經 **LDH** 還原成 lactate
- 但事實上**有氧下也一直產生 lactate**：每日約 **20 mmol/kg**；pyruvate → lactate 的平衡**強烈偏向 lactate**

**有氧高乳酸血症的來源（Table 9.5）**

| 疾病狀況 | 藥物與毒物 |
|---|---|
| 嚴重氣喘、ketoacidosis、肝功能異常、癲癇、**sepsis**、**壓力**、**thiamine 缺乏**、腫瘤 | β-agonists、catecholamines、cyanide、metformin、propofol、propylene glycol、salicylates、toxic alcohols |

**Sepsis**
- 高乳酸血症被視為 sepsis 的普遍表現，兩個來源：
  1. **抑制 PDH**（主要）：細菌產物（如 endotoxin）與促發炎 cytokines → pyruvate 進不了 mitochondria → lactate 增加，**不是細胞缺氧**；也解釋了 sepsis 細胞傷害被歸因於 **mitochondria 利用 O₂ 障礙**
  2. **Catecholamine 加速 glycolysis**（與 PDH 抑制合併時更明顯）
- Sepsis 是美國院內死亡主因 → **有氧高乳酸血症在重症病人中可能遠比想像中常見**

**生理壓力**
- 壓力使細胞表面 glucose transporter 增加 → glucose 攝取增加
- 加上 catecholamine 刺激 → 有氧 glycolysis 速率增加約 **40–50%** → lactate 增加

**Thiamine 缺乏**
- PDH 需要 **thiamine pyrophosphate（TPP）** 作為輔因子
- 缺乏時 pyruvate 被導向 lactate → 有氧高乳酸血症
- 在重症病人中**常見且常被忽略**（見 Ch48）

#### 結論

- 重症病人 lactate 上升**可能大多是有氧來源**；缺氧造成的 lactate 堆積反而是例外
- 近期綜論也指出：lactate 上升通常代表 O₂ 限制以外的原因

#### Lactate 是氧化燃料

- 不是無氧代謝的廢物，而是**代謝壓力時的替代燃料**

| 基質 | 分子量 | kcal/mol | kcal/g |
|---|---|---|---|
| Glucose | 180 | 673 | 3.74 |
| Lactate | 90 | 326 | 3.62 |
| Lactate × 2 | 180 | 652 | 3.62 |

- 每克熱量相當；1 分子 glucose 產生 2 分子 lactate → 完全氧化的能量相當
- 壓力狀態（如 sepsis）下：
  - lactate 可提供**心肌約 60%** 能量，且有證據顯示可改善休克時心臟表現
  - 可提供**腦約 25–30%** 能量
- → 有助於在致命狀況下維持心、腦的存活

---

### 五、A Final Word：細胞缺氧是常見死因嗎？

- 量不到組織 O₂，「組織氧合不足造成多重器官衰竭與死亡」的看法主要來自 **lactate 與死亡率相關**的研究
- 但這個解讀建立在「lactate 上升 = 無氧代謝」的假設上，而這很可能不成立
- 動物研究：細胞內 PO₂ 可低到約 1 mm Hg，**PO₂ ≤ 0.5 mm Hg 時仍能有氧產生 ATP** → 細胞內本來就是低 O₂ 環境，有氧代謝就是為此設計
- → 低 PO₂ 造成細胞傷害似乎不太可能；多重器官衰竭的元兇更可能是**發炎性細胞傷害**（尤其 sepsis）
- 細胞內為什麼要保持低 O₂？和我們用真空包裝、保鮮膜保存食物的道理一樣：**O₂ 會破壞有機物**，包括所有重要的細胞成分（見 Ch25）

---

### 延伸閱讀

完整文獻清單請見原書第 9 章。
