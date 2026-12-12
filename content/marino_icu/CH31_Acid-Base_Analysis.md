---
source: "Marino's The ICU Book (5th Edition)"
specialty: "Critical Care Medicine"
weight: 31
chapter: "CH31"
title: "Acid-Base Analysis"
format: "精讀筆記"
---

## Chapter 31: Acid-Base Analysis（精讀筆記）

> 本頁是依原書第 31 章整理的中文精讀筆記，不是原文翻譯；圖表編號（Figure/Table 31.x）供對照原書使用。

**本章主軸**：用 pH、PaCO₂、HCO₃ 三個數字，按固定規則一步步判讀酸鹼問題：先找**原發性異常**，再用**預期代償公式**找**次發性異常**，最後對 metabolic acidosis 用 **anion gap、delta gap、osmolal gap** 縮小病因範圍。章末 Marino 也提醒，這套傳統 PaCO₂/HCO₃ 模式雖然好用，但理論上有缺陷（Stewart 的 physicochemical approach 更嚴謹）。

## 導讀摘要

- pH 與 [H⁺] 是**對數關係**、不是線性：acidotic 範圍內的 [H⁺] 變化約是 alkalotic 範圍的 2.5 倍
- H⁺ 濃度以 nEq/L 計，比 Na⁺、Cl⁻ 低約百萬倍，像「微量元素」，但影響極大
- 核心關係：**[H⁺] = 24 × (PCO₂ / HCO₃)**，PCO₂/HCO₃ 比值決定所有原發異常與代償方向
- **代償只會「限制」[H⁺] 變化，不會「矯正」** → pH 正常但 PaCO₂ 異常 = mixed disorder
- 判讀三階段：① 用 PaCO₂ 與 pH 的變化方向找原發異常 ② 用代償公式找次發異常 ③ metabolic acidosis 用各種 gap 找病因
- ICU 病人多有 hypoalbuminemia → **一定要算 corrected AG**，否則會漏掉 lactate 等未測陰離子
- High AG acidosis 中：**delta gap < 1** → 合併 normal AG acidosis；**delta gap > 1** → 合併 metabolic alkalosis
- 找不到原因的 high AG acidosis → 查 **osmolal gap**，並想到 **D-lactate、5-oxoproline**

| 關鍵數值 | 內容 |
|---|---|
| 動脈血正常值 | pH 7.36–7.44；PaCO₂ 36–44 mm Hg；HCO₃ 22–26 mEq/L |
| pH 7.40 | [H⁺] = 40 nEq/L |
| Metabolic acidosis 代償 | ΔPaCO₂ = 1.2 × ΔHCO₃（30–120 分鐘內出現） |
| Metabolic alkalosis 代償 | ΔPaCO₂ = 0.7 × ΔHCO₃ |
| Acute respiratory acidosis | ΔHCO₃ = 0.1 × ΔPaCO₂ |
| Acute respiratory alkalosis | ΔHCO₃ = 0.2 × ΔPaCO₂ |
| Chronic respiratory（酸、鹼皆同） | ΔHCO₃ = 0.4 × ΔPaCO₂（腎臟代償需 2–3 天） |
| Anion gap | Na − (Cl + HCO₃)，參考值約 8–12 mEq/L（依各實驗室） |
| Corrected AG | AG + 2.5 × (4.5 − albumin g/dL) |
| Delta gap | (AG − 12) / (24 − HCO₃) |
| 計算血漿滲透壓 | 2 × Na + glucose/18 + BUN/2.8（正常約 290） |
| 正常 osmolal gap | < 10 mosm/kg H₂O |

---

### 一、基本概念

#### pH 與 [H⁺]（Figure 31.1）

- pH = −log[H⁺]
- 兩者不是線性：pH 從 7.40 往酸側移動時 [H⁺] 增加得多，往鹼側移動時減少得少 → **同樣的 pH 變化，在不同位置代表的意義不同**
- [H⁺] 單位是 nEq/L（10⁻⁹ Eq/L）；正常 pH 範圍（7.36–7.44）對應的 [H⁺] 差距不到 10 nEq/L，可見調控多精細

#### 酸鹼異常分類（Table 31.1）

| 原發異常 | 原發變化 | 代償反應 |
|---|---|---|
| Respiratory acidosis | ↑ PCO₂ | ↑ HCO₃ |
| Respiratory alkalosis | ↓ PCO₂ | ↓ HCO₃ |
| Metabolic acidosis | ↓ HCO₃ | ↓ PCO₂ |
| Metabolic alkalosis | ↑ HCO₃ | ↑ PCO₂ |

- 由 PCO₂ 啟動的叫 respiratory；由 HCO₃ 啟動的叫 metabolic
- 代償是讓比值的「另一邊」**同方向**改變，以減少 [H⁺] 變化
- ⚠️ 重點：**代償只限制變化，不會把 pH 拉回正常**

---

### 二、代償反應的預期值（Figure 31.2）

#### 對 metabolic 異常：呼吸代償

- 由頸動脈體（carotid body）的 peripheral chemoreceptors 調控 minute ventilation

**Metabolic acidosis**

- 增加 minute ventilation → PaCO₂ 下降，30–120 分鐘出現
- 預期 PaCO₂ = 40 − 1.2 × (24 − HCO₃)
- 算例：HCO₃ 14 → 預期 PaCO₂ = 40 − 12 = **28**
  - 實測 > 28 → 合併 respiratory acidosis
  - 實測 < 28 → 合併 respiratory alkalosis

**Metabolic alkalosis**

- 降低 minute ventilation → PaCO₂ 上升；反應比 acidosis 弱（chemoreceptor 平常活性不高，「開」比「關」容易）
- 預期 PaCO₂ = 40 + 0.7 × (HCO₃ − 24)
- 算例：HCO₃ 40 → 預期 PaCO₂ ≈ **51**

#### 對 respiratory 異常：腎臟代償

- 近端腎小管 HCO₃ 再吸收與 PaCO₂ **同方向**改變
- 需 **2–3 天**才完成 → 所以 respiratory 異常要分 acute 與 chronic

| 狀況 | 公式 | 以 PaCO₂ 變化 20 mm Hg 為例 |
|---|---|---|
| Acute resp. acidosis | ΔHCO₃ = 0.1 × ΔPaCO₂ | HCO₃ 只變 2 |
| Acute resp. alkalosis | ΔHCO₃ = 0.2 × ΔPaCO₂ | HCO₃ 只變 4 |
| Chronic resp. acidosis / alkalosis | ΔHCO₃ = 0.4 × ΔPaCO₂ | HCO₃ 變 8（如 PaCO₂ 60 → 預期 HCO₃ 32） |

> 💡 急性呼吸性異常時 HCO₃ 幾乎不動；如果 HCO₃ 已經明顯改變，代表時間夠久（慢性）或另有代謝性問題。

---

### 三、三階段判讀法

#### Stage I：找原發異常

**Rule 1**：PaCO₂ 與 pH 都異常時，看方向

| 方向 | 判讀 |
|---|---|
| 同方向（都升或都降） | 原發 **metabolic** |
| 反方向 | 原發 **respiratory** |

- 例：pH 7.23、PaCO₂ 23 → 同向下降、pH 低 → primary metabolic acidosis

**Rule 2**：PaCO₂ 異常但 pH 正常 → **mixed metabolic + respiratory**

- PaCO₂ 的方向決定呼吸性異常的種類，代謝性異常則是相反方向
- 例：pH 7.41、PaCO₂ 60 → respiratory acidosis + metabolic alkalosis
- 依據：代償不會讓 pH 回到正常

#### Stage II：找次發異常（Stage I 已判定 mixed 就不必做）

**Rule 3**：原發 metabolic → 算預期 PaCO₂

- 實測 **高於**預期 → 次發 respiratory acidosis
- 實測 **低於**預期 → 次發 respiratory alkalosis
- 例：pH 7.28、PaCO₂ 23、HCO₃ 14 → 預期 PaCO₂ 28，實測 23 → **metabolic acidosis + respiratory alkalosis**

**Rule 4**：原發 respiratory → 同時算 acute 與 chronic 的預期 HCO₃

| 原發 | 實測 HCO₃ | 判讀 |
|---|---|---|
| — | 介於 acute 與 chronic 預期值之間 | Partially compensated |
| Respiratory acidosis | 低於 acute 預期值 | 合併 metabolic acidosis |
| Respiratory acidosis | 高於 chronic 預期值 | 合併 metabolic alkalosis |
| Respiratory alkalosis | 高於 acute 預期值 | 合併 metabolic alkalosis |
| Respiratory alkalosis | 低於 chronic 預期值 | 合併 metabolic acidosis |

- 例：PaCO₂ 26、pH 7.50、HCO₃ 14 → 反向、鹼性 → primary respiratory alkalosis；ΔPaCO₂ = 14 → acute 預期 HCO₃ 21、chronic 預期 18 → 實測 14 更低 → **合併 metabolic acidosis**

#### Stage III：metabolic acidosis 用 gaps 找原因（見下節）

---

### 四、Anion Gap（AG）

#### 原理

- 電中性：Na + 未測陽離子（UC）= Cl + HCO₃ + 未測陰離子（UA）
- 移項：**AG = Na − (Cl + HCO₃) = UA − UC**
- 參考值常寫 8–12 mEq/L，但各實驗室儀器不同，應以自家公布的範圍為準

#### Albumin 的影響（Table 31.2）

- **Albumin 是最主要的未測陰離子**，每 g/dL 約貢獻 2.5 mEq/L
- ICU 病人高達 ~90% 有 hypoalbuminemia → AG 被低估，可能**掩蓋 lactate 等酸的堆積**
- **Corrected AG = AG + 2.5 × (4.5 − albumin)**
- 例：AG 10、albumin 2 → corrected AG = 10 + 6.25 ≈ **16**，從「正常」變成「上升」，診斷方向完全不同

#### 依 AG 分類病因（Table 31.3 整理）

| High AG | Normal AG（hyperchloremic） |
|---|---|
| L-lactic acid | Diarrhea |
| D-lactic acid | Isotonic saline 輸注 |
| Ketoacids | 早期腎功能不全 |
| Ethylene glycol（oxalic acid） | Renal tubular acidosis |
| Methanol（formic acid） | Acetazolamide |
| Salicylate 中毒 | Ureteroenterostomy |
| Pyroglutamic acid（5-oxoproline） | |
| 晚期腎衰竭 | |

> 註：原書 Table 31.3 的版面排列讓 pyroglutamic acid、salicylate、advanced renal failure 看起來落在 normal AG 欄；依原書內文，這三者都屬於 **high AG**，此處依內文整理。

**High AG：機轉是非揮發性酸堆積**

- 常見：lactic acidosis、DKA、晚期腎衰竭（遠端腎小管 H⁺ 分泌喪失）
- 中毒：methanol、ethylene glycol、salicylate
- 兩個容易漏掉的原因：
  1. **D-lactic acidosis**：short bowel syndrome 病人腸道細菌發酵醣類產生 D-lactate；常有神經症狀（混亂、躁動、ataxia、nystagmus）。一般檢驗只測 L-lactate，**要特別申請 D-lactate**。Propylene glycol 中毒也可能部分來自 D-lactate
  2. **5-oxoproline（pyroglutamic acid）**：與**長期服用 acetaminophen** 有關（屬 glutathione 合成路徑），血中 acetaminophen 濃度通常在治療範圍；因一般驗不到，真實發生率不明

**Normal AG：機轉是 HCO₃ 原發性流失**

- ICU 最常見：**大量 isotonic saline**（見 Ch10）、diarrhea、早期腎功能不全（近端小管 HCO₃ 再吸收缺陷）
- HCO₃ 下降由 Cl⁻ 上升來平衡 → 所以叫 **hyperchloremic** metabolic acidosis
- High AG 時是酸解離後的陰離子補上 HCO₃ 的缺口，所以沒有 hyperchloremia

---

### 五、Delta Gap（gap-gap）

> Delta gap = (AG − 12) / (24 − HCO₃) = AG 增加量 / HCO₃ 減少量

- 單純 high AG acidosis：理論上 **= 1**（實際上不同酸的分佈與清除不同，會略有差異）

| Delta gap | 意義（前提：已有 high AG acidosis） |
|---|---|
| < 1 | HCO₃ 掉得比 AG 升得多 → **合併 normal AG（hyperchloremic）acidosis** |
| ≈ 1 | 單純 high AG acidosis |
| > 1 | HCO₃ 掉得比 AG 升得少 → **合併 metabolic alkalosis** |

**DKA 的應用**

- DKA 一開始 delta gap ≈ 1
- 大量 saline 輸注後疊加 hyperchloremic acidosis → delta gap < 1
- 只看 HCO₃ 會誤以為 DKA 沒改善；**AG 回到正常才是 ketoacidosis 緩解的指標**（與 Ch32 呼應）

**合併 metabolic alkalosis**

- ICU 很常見（例如利尿劑），delta gap > 1 時要想到

---

### 六、Osmolal Gap

- 計算血漿滲透壓：**2 × Na + glucose/18 + BUN/2.8**（Na 乘 2 是把 Cl 算進去；18 與 2.8 是 glucose、urea 分子量除以 10）
- 正常值帶入（Na 140、glucose 90、BUN 14）約 **290 mosm/kg H₂O**
- **Osmolal gap = 實測 − 計算**，正常 **< 10**

#### 找「隱藏溶質」

- 有公式以外的溶質時，實測值上升、計算值不變 → gap 變大
- 可用來篩檢不明毒物
- High AG acidosis 但 lactate、ketoacid 都不是元凶時，osmolal gap 上升提示未測的酸：D-lactic acid、oxalic acid（ethylene glycol）、formic acid（methanol）、salicylate、pyroglutamic acid

---

### 七、A Final Word：對「簡單」保持懷疑

傳統酸鹼判讀一百多年來都建立在 CO₂ + H₂O ⇌ H₂CO₃ ⇌ H⁺ + HCO₃⁻ 這一條反應，以及 PaCO₂/HCO₃ 比值上。它好用，但 Marino 指出兩個根本問題：

1. 血漿中的 CO₂ 大部分就是以 HCO₃ 形式存在，所以很難把 HCO₃ 當成與 PaCO₂ 互相獨立的變數
2. HCO₃ 在生理 pH 範圍**不是有效 buffer**（見 Ch32）；血漿 [H⁺] 其實取決於血漿蛋白的陰離子電荷，與 HCO₃ 沒有直接關係

→ Peter Stewart 提出的 **physicochemical（strong ion）approach** 理論上更站得住腳，有興趣可讀原書引用的 Stewart 原著。

> 💡 臨床實用角度：床邊判讀仍以本章的三階段法最快；但遇到大量輸液、低白蛋白、複雜電解質異常時，記得傳統方法有其盲點。

---

### 延伸閱讀（原書引用的綜論，節選）

- Achanti A, Szerlip HM. Acid-base disorders in the critically ill patient. *Clin J Am Soc Nephrol* 2023; 18:102–112.
- Adrogué HJ, Madias NE. Secondary responses to altered acid-base status: the rules of engagement. *J Am Soc Nephrol* 2010; 21:920–923.
- Fenves AZ, Emmett M. Approach to patients with high anion gap metabolic acidoses: core curriculum 2021. *Am J Kidney Dis* 2021; 78:590–600.
- Figge J, et al. Anion gap and hypoalbuminemia. *Crit Care Med* 1998; 26:1807–1810.
- Rastegar A. Use of the ΔAG/ΔHCO₃ ratio in the diagnosis of mixed acid-base disorders. *J Am Soc Nephrol* 2007; 18:2429–2431.
- Emmett M. Acetaminophen toxicity and 5-oxoproline (pyroglutamic acid). *Clin J Am Soc Nephrol* 2014; 9:191–200.
- Stewart PA. Modern quantitative acid-base chemistry. *Can J Physiol Pharmacol* 1983; 61:1444–1461.

完整文獻清單請見原書第 31 章。
