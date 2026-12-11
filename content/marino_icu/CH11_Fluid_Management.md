---
source: "Marino's The ICU Book (5th Edition)"
specialty: "Critical Care Medicine"
weight: 11
chapter: "CH11"
title: "Fluid Management"
---

> Restoration to normal physiology and normal function of organs can never be achieved by inundation.
>
> — Francis Moore & G. Thomas Shires

人類可以數週不進食而存活，但僅僅數日不喝水就會死亡。這種對水的需求可以（從目的論的角度）解釋為什麼身體在受到壓力或損傷時，腎臟會保留水分（透過從腦下垂體後葉釋放的抗利尿激素）。當然，這是為了支持 cardiac output 並維持組織灌注。靜脈輸液治療的目的相同；然而，給予危重症病人的輸液往往過量，特別是對於血流動力學不穩定的病人，而由此產生的液體負荷過量已被充分證明會對發病率和死亡率產生負面影響。

液體負荷過量的發生頻率及其有害後果，促使 ICU 重新關注液體管理，以識別和糾正導致液體負荷過量的做法。本章節包含液體復甦的生理學、輸液治療的當前問題、組織灌注不足的指標，以及液體反應性的評估。

## Venous Return

Volume resuscitation 的目標是促進血液回流至心臟，而對靜脈回流生理學的誤解可能導致靜脈輸液的使用不當。

### Determinants of Venous Return

靜脈回流的壓力梯度通常被認為是 mean arterial pressure 與右心房壓力之間的差異，但事實並非如此。圖 11.1 的說明提供了解釋：圖中顯示一個充滿水的大水槽，以及一個從上方水箱注水的龍頭。此時，下方水槽代表靜脈系統（包含 75% 的血量），上方水箱代表循環的动脉侧。水從下方水槽流出的驅動力（ 即靜脈回流）是水位的靜水壓力，而不是上方水箱的壓力（ 即 arterial pressure）。因此，靜脈回流的驅動壓力與 arterial pressure 是不同的。

驅動靜脈回流的壓力梯度（$\Delta P_v$）是小靜脈或靜脈毛細血管到右心房的壓力下降。上游壓力即小靜脈或靜脈毛細血管的 mean systemic pressure（$P_{ms}$），相當於無血流量時的體循環壓力。靜脈回流可以表示為：

$$Venous\ Return = \frac{P_{ms} - P_{RA}}{R_v}$$

其中 $P_{ms}$ 是 mean systemic pressure，$P_{RA}$ 是右心房壓力，$R_v$ 是靜脈循環的血流阻力。由於 central venous pressure（CVP）是右心房壓力的臨床測量值，方程式可以改寫為：

$$Venous\ Return = \frac{P_{ms} - CVP}{R_v}$$

Volume resuscitation 對 $R_v$ 的影響不大，因此液體復甦的目標應該是增加（$P_{ms}$ – CVP）梯度。

> **Figure 11.1** 說明靜脈回流壓力梯度（$\Delta P_v$）如何與动脉循環壓力不同。$P_{ms}$ = mean systemic pressure，$P_{RA}$ = 右心房壓力。

### Central Venous Pressure

液體復甦的傳統目標之一是增加 CVP。然而，靜脈回流方程式的關係表明，增加 CVP（即右心房壓力）會阻礙靜脈回流。圖（圖 11.2）中的線條是透過獨立改變右心房壓力（$P_{RA}$）（即不改變血容量）並記錄血流量（靜脈回流）的變化來繪製的。請注意，$P_{RA}$ 高於零的漸進增加與靜脈回流的持續下降相關：$P_{RA}$ 增加 1 mm Hg，靜脈回流平均減少 14%。當靜脈回流最終停止時，$P_{RA}$ 相當於 $P_{ms}$，此時沒有靜脈回流的壓力梯度。請注意，血管內容積的變化（即低血容量和高血容量）與 $P_{ms}$ 的同向變化相關，表明 $P_{ms}$ 與容積相關。

> **Figure 11.2** 顯示右心房壓力對靜脈回流影響的圖表。正常曲線以實線表示。當靜脈回流為零時，右心房壓力（$P_{RA}$）相當於 mean systemic pressure（$P_{ms}$）。

### Mean Systemic Pressure

$P_{ms}$ 不易測量，這也許可以解釋為什麼關於 $P_{ms}$ 測量的報告相對較少。最初的研究涉及實驗動物，確定了正常的 $P_{ms}$ 為 7–8 mm Hg。人體研究主要涉及術後 ICU 病人（部分正在接受 vasopressor），報告的 $P_{ms}$ 值在 14–20 mm Hg 範圍內。以下是測量 $P_{ms}$ 的兩種方法的簡要描述。

#### Stop-Flow Method

測量 $P_{ms}$ 的最簡單方法需要一個留置的橈动脉導管和一個帶有快速充氣系統的充氣臂套。將套囊放在上臂上，並在 0.3 秒內充氣至比橈动脉導管記錄的收縮壓高 50 mm Hg 的壓力。這會造成無流量條件，在 30 秒的平衡時間後，橈动脉壓力相當於 $P_{ms}$。然後釋放套囊，並重複測量共三次：壓力不應超過 5% 的變異。

#### Inflation-Hold Method

此方法僅限於依賴呼吸器的病人，這些病人有規律的心律且深度鎮靜或沒有自發呼吸，同時需要 CVP 監測和快速測量 cardiac output 的方法。基本原理是透過「充氣-保持」操作（將充氣量保持在肺部的 end-inspiration）增加胸內壓力，這將增加 CVP 並減少 cardiac output（靜脈回流的替代指標）。進行一系列遞增壓力（例如 10、15、20 cm H₂O）的充氣-保持操作，每個充氣-保持維持 12 秒。在操作的最後 3 秒記錄 cardiac output 和 CVP，並使用每個壓力下的結果繪製靜脈回流曲線；將曲線外推至 x 軸即可識別 $P_{ms}$。

### Response to Fluids

臨床研究一致表明，$P_{ms}$ 在液體挑戰（通常為 250–500 mL）後會增加，但僅僅增加 $P_{ms}$ 並不能識別對液體的有益反應（如果 CVP 有類似的增加的話）。相反，「有液體反應性」的病人可透過液體挑戰後（$P_{ms}$ – CVP）梯度的增加來識別，如靜脈回流方程式所預測的。

## Problems With Fluid Resuscitation

本節強調導致醫源性液體負荷過量問題的一些觀點和做法。

### Plasma Volume

液體復甦的目標是血漿容積，但很少考慮實際的血漿容積，或觸發液體復甦的相對較小的虧損。表 11.1 顯示了血漿和間質液 compartment 的大小，使用了平均體型成年男性和女性的估計容積。

**Table 11.1** 平均體型成年人的代表性液體容積

| Compartment | 男性（75 kg） | 女性（60 kg） |
|---|---|---|
| 細胞外液 | 16 L | 10 L |
| 間質液 | 13 L | 8 L |
| 血漿 | 3 L | 2 L |
| 臨床上重要的容積虧損* | 450 mL | 300 mL |

\*血漿容積減少 15%。

低血容量通常在容積虧損達到血容量 15% 之前是臨床上無症狀的，而這正是通常觸發液體復甦的時機。如表 11.1 所示，這對應於平均體型男性 450 mL 和女性 300 mL 的血漿容積虧損。因此，液體復甦可以僅因數百毫升的容積虧損而開始，不考慮這一點可能導致過度輸液。

#### Measuring the Plasma Volume

雖然很少使用，但有一種臨床上經過驗證的測量血量的方法，使用碘-131 標記的白蛋白指示劑稀釋技術測量血漿容積，然後基於 hematocrit 計算紅細胞和血量。專用分析儀在大約一小時內提供結果，其中包括測量值與正常或預期容積的比較。在膿毒症休克病人中使用此方法提供了血漿和血容量大幅增加的證據，證實了危重症病人液體負荷過量的普遍性，並為指導液體管理提供了有用的資訊。這種方法也已用於急性心臟衰竭的管理，其中血漿容積的測量用於指導利尿劑治療。

### Distribution of Crystalloid Fluids

液體復甦促進水腫形成的傾向主要由於輸注的晶體液的分布。標準靜脈液體是電解質（主要是氯化鈉）溶液，均勻分布在細胞外液中，而血漿佔細胞外液的 20%，因此 20% 的輸注晶體液分布於血漿中，其餘 80% 分布於間質液中。換句話說，晶體液的主要作用是擴張間質液容積，而不是血漿容積，這促進了水腫的形成。

> **Example:** 使用表 11.1 中的液體容積可以證明晶體液形成水腫的傾向。75 kg 成年男性的血漿容積為 3 升，容積虧損為 450 mL（血漿容積的 15%）。要用晶體液（例如乳酸林格氏液）替補這個容積虧損，需要 450/0.2 = 2.25 升，而 1.8 升（2.25 × 0.8）的液體將加入到間質液容積中。因此，替補約半升的血漿會使間質液增加近兩升。

#### Aggravating Factors

晶體液促進水腫形成的趨勢會因危重症病人中常見的兩種情況而加劇：低白蛋白血症和毛細血管通透性增加。

- **低白蛋白血症：** 白蛋白負責血漿中 80% 的膠體滲透壓（將水保持在血管內 compartpartment 的滲透力），因此低白蛋白血症會促進水從血漿向間質液的移動。

- **毛細血管通透性增加：** 這是嚴重發炎狀況的特徵，如膿毒症休克和急性呼吸窘迫症候群。這兩種加重因素常同時存在，大大增加了晶體液復甦的負面後果。

#### Adding Colloid Fluids

膠體液如 5% 白蛋白在擴張血漿容積方面比晶體液有效得多，並且提出了結合膠體和晶體液來減少輸注液體積的方案。

### Assessment of Intravascular Volume

液體管理中的另一個主要問題是準確評估血管內容積的能力有限。臨床上評估血管內容積的方法存在缺陷，被稱為「錯誤的喜劇」。以下是其的一些缺點。

#### Vital Signs

生命徵象在評估血管內容積方面是不可靠的，特別是在危重症病人中。以下是一些相關觀察：

1. **心搏過速：** 在大多數急性失血的病例中，臥位心搏過速並不會出現，即使容積虧損高達 25%。事實上，急性失血後心搏過緩可能比心搏過速更常見。

2. **低血壓：** 臥位低血壓直到血容量虧損 >30% 才會出現。

3. **姿態性心率：** 心率的姿態性增加（≥30 bpm）是低血容量最敏感的指標，在容積虧損達到 15% 時出現。然而，姿態性心率增加在 ICU 中的價值有限，因為許多病人無法站立進行測量。

#### Central Venous Pressure

Central venous pressure（CVP）在液體復甦中傳統上扮演雙重角色，既是血管內容積的指標，也是容積復甦的目標。然而，這兩種做法都不合理：

1. **CVP 不是血管內容積的可靠指標。** CVP 與循環血量之間沒有明確的關係，已被相關性研究證實。

2. **CVP 不應該是容積復甦的目標，** 因為增加 CVP 會阻礙靜脈回流。

CVP 與血量之間的差相關可歸因於兩個混淆因素：
- 右心室順應性對 CVP 的影響；即心室順應性下降會增加 CVP。
- 機械通氣期間的正胸內壓力，會傳遞到上腔靜脈並增加 CVP。

總之，CVP 不應被用來決定液體管理的決策。

#### Inferior Vena Cava Diameter

使用超聲測量下腔靜脈直徑的呼吸變異來評估血管內容積和液體反應性的方法曾短暫流行，但被證明是不可靠的。

## Markers of Tissue Hypoperfusion

有兩個可用於指導液體復甦的組織灌注不足的生理指標：central venous O₂ saturation（$ScvO_2$）和動靜脈 PCO₂ 差異（PCO₂ gap）。這兩種測量都需要中心靜脈導管。

### Central Venous O₂ Saturation

靜脈 O₂ saturation（$SvO_2$）反映了 O₂ 輸送（$DO_2$）和 O₂ 消耗（$VO_2$）之間的關係。這可以用以下方程式解釋：

$$VO_2 = DO_2 \times (SaO_2 - SvO_2)$$

$(SaO_2 - SvO_2)$ 這個術語表達了全身微循環中血紅蛋白去飽和的程度，也稱為「O₂ extraction」。根據 $VO_2$ 的控制系統，$SvO_2$ 會隨 O₂ 輸送的變化而朝同一方向變化，因此 $SvO_2$ 下降可用作為 O₂ 輸送減少的證據。$SvO_2$ 最好在肺动脉的「混合靜脈」血中測量，但更易於獲取的「中心靜脈」O₂ saturation（$ScvO_2$）在上腔靜脈中是流行的測量方式。

#### Using the ScvO₂

以下是解讀 $ScvO_2$ 的一些一般準則：

1. $ScvO_2$ 通常約為 70–75%，儘管偶爾測量值低至 65% 或高達 80%。

2. $ScvO_2$ <65% 是 O₂ 輸送減少的證據。然而，它不一定是組織灌注不足的證據，因為貧血和低氧血症是 O₂ 輸送減少的其他可能原因。

3. $ScvO_2$ 降至 ≤50% 表明組織氧合可能受到威脅甚至受損。在這種情況下，應立即採取糾正措施（例如液體復甦或紅細胞輸血），並應測量血漿乳酸水平。

4. 在膿毒症休克病人中，$ScvO_2$ 可能高於預期，可能達到 80% 以上。這通常歸因於高流速引起的外周分流，但最可能的原因是 O₂ 組織利用的缺陷。在這種情況下，PCO₂ gap 可以幫助揭示組織灌注不足。

**Table 11.2** 組織灌注不足的指標

| 指標 | 正常 | 組織灌注不足 | 組織 O₂ 受威脅 |
|---|---|---|---|
| $ScvO_2$ | 65–75% | <65% | ≤50% |
| PCO₂ Gap | 2–5 mm Hg（0.3–0.7 kPa） | >6 mm Hg（>0.8 kPa） | — |

### The PCO₂ Gap

PCO₂ gap 是指靜脈和动脉血之間 PCO₂ 的差異，這是血流量的函數。這可以用 Fick 原理來解釋，以推導 CO₂ 產生速率（$VCO_2$）：

$$VCO_2 = CO \times (CvCO_2 - CaCO_2)$$

其中 CO 是 cardiac output，$(CvCO_2 - CaCO_2)$ 是靜脈和动脉血之間 CO₂ 含量的差異。CO₂ 含量可以表示為 PCO₂ 和解離常數（$k$）的乘積，因此：

$$VCO_2 = CO \times k \times (PvCO_2 - PaCO_2)$$

然後重新排列各項得：

$$\frac{PvCO_2 - PaCO_2}{VCO_2 / CO \times k}$$

這個方程式表明，動靜脈 PCO₂ 差異（PCO₂ gap）與 cardiac output 成反比，因此 cardiac output 減少會增加 PCO₂ gap。

PCO₂ gap 因此反映了組織中 CO₂ 的清除情況。二氧化碳是代謝的主要產物，必須在靜脈血中持續清除。組織灌注受損導致 CO₂ 在組織中積累，而且因為 CO₂ 具有高度彌散性，這導致靜脈 PCO₂ 增加（以及 PCO₂ gap 增加）。

#### Using the PCO₂ Gap

PCO₂ gap 是組織灌注不足的特異性指標，已被建議作為循環休克病人液體復甦的目標，包括膿毒症休克。以下是相關要點的摘要：

1. 上腔靜脈的靜脈 PCO₂ 用於 PCO₂ gap。

2. 正常的 PCO₂ gap 為 2–5 mm Hg（0.3–0.7 kPa）。

3. PCO₂ gap >6 mm Hg（>0.8 kPa）是組織灌注不足的證據。

4. PCO₂ gap 不提供關於組織氧合是否足夠的資訊，正常的 PCO₂ gap 不能排除組織氧合受損。

5. Haldane 效應（即缺氧增加 CO₂ 與血紅蛋白的結合）改變了靜脈血中 PCO₂ 與 CO₂ 含量之間的關係，這可能影響 PCO₂ gap 的可靠性。然而，這的臨床意義尚不清楚。

#### Comment

PCO₂ gap 相對於 $ScvO_2$ 有兩個優勢：（1）它對檢測組織灌注不足更特異，（2）其可靠性不受膿毒症休克的影響。由於這些優勢，PCO₂ gap 應被優先用於監測組織灌注，特別是在膿毒症休克或貧血病人中。然而，由於 PCO₂ gap 無法檢測組織氧合受損，結合這兩種測量可能是危重症病人的最佳方法。

## Fluid Responsiveness

在血流動力學不穩定的病人中，積極的液體復甦是常見的，但只有約 50% 的血流動力學不穩定病人對液體顯示有益反應（即 cardiac stroke output 增加）。因此，評估病人的液體反應性應該對醫源性液體負荷過量產生重大影響。需要強調的是，液體反應性並不暗示低血容量，因為正常血容量甚至高血容量的病人也可以有液體反應性。

### The Fluid Challenge

確定液體反應性的標準方法是給予液體 bolus，通常是在 10–15 分鐘內輸注 500 mL 晶體液。輸注速率比輸注容量更重要。

#### The Response

對液體挑戰的 positive response 定義為 stroke volume 增加 >10%。這種反應在 bolus 後幾分鐘內達到峰值，並在 10 分鐘後消退，這對於使用肺动脉導管的熱稀釋技術來說太短暫而無法測量。此時偏好的兩種連續 cardiac output 監測方法是：

- **Pulse Contour Analysis：** 動脉壓力波形可用於測量 stroke volume。陰影的「曲線摩下面積」（AUC）代表波形的收縮部分。stroke volume 與 AUC 直接相關，與心臟後負荷成反比。此方法需要动脉導管、合適的动脉壓力波形和規律的心律。

- **Esophageal Doppler Method：** 連續 cardiac output 監測也可以用放置在遠端食道的 Doppler 探頭進行，以測量降胸主动脉的血流速度。然後將主动脉速度波的摩下面積乘以主动脉橫截面積來得出 stroke volume。

> **Figure 11.5** 上面板顯示了測量 stroke volume（SV）的 pulse contour 方法，其中曲線摩下面積（AUC）代表動脉壓力波形的收縮部分。面板下方展示了機械通氣期間發生的呼吸變異引起的 stroke volume 變化，並顯示了如何量化此 stroke volume variation（SVV）。

### No Fluid Challenge

使用液體 bolus 來評估液體反應性可能適得其反，因為會增加液體負荷過量的問題。對於評估液體反應性，以下「無液體」方法則不存在這種擔憂。

#### Stroke Volume Variation

在控制性機械通氣期間，正壓肺部充氣伴隨著 cardiac stroke output 的增加。這是因為正的胸內壓力能夠減少左心室後負荷的能力解釋的，這種效應在機械通氣期間產生週期性的 stroke volume 變化。這個 stroke volume variation（SVV）可以量化，臨床研究表明 SVV ≥15% 可在 80% 的病例中識別液體反應性。SVV 監測僅限於沒有呼吸努力和沒有心律不整的病人。

#### Passive Leg Raising

將腿部抬高至水平面上方 45° 會將約 300 mL 的血液從下肢移向心臟，從而作為一個「內建」的液體挑戰。這種被動抬腿（PLR）操作已被證明可通過增加 mean systemic pressure 來促進靜脈回流。隨後的 stroke volume 增加是快速的，並可能在幾分鐘內消退。PLR 後 stroke volume 增加 ≥10% 對於識別對液體 bolus 的 positive response 具有 85% 的敏感性和 92% 的特異性。在腹內壓增加的病人中，false negative 結果是常見的。

> **Figure 11.6** 被動抬腿測試液體反應性。

PLR 測試在有自發呼吸的病人身上進行（是否使用呼吸器均可），並使用連續 cardiac output 監測方法來評估反應。僅血壓監測不足以評估反應。測試應按以下步驟進行：

1. 測試開始時，病人應處於半臥位（頭部抬高 30–45°），因為從臥位開始會消除從內臟循環動員的血液的貢獻。

2. 在測量 stroke volume 基線後，使用病床將病人移動到軀幹水平且腿部抬高至 30–45° 的位置。

3. 如果有 positive response（即 stroke volume 增加 ≥10%）並在幾分鐘後持續，則應將病人移回半臥位，且反應應消退。

#### Comment

需要連續 cardiac output 監測來評估液體反應性會帶來幾個缺點，包括設備成本、訓練有素的人員或橈动脉導管的需要，加上規律的心律，以及（對於 stroke volume variation 監測）需要很少或沒有自發呼吸努力的病人。

### Considerations

確定液體反應性的目標是減少醫源性液體負荷過量的風險，但似乎可以通過更低成本和更簡單的方法來實現，例如以下列出的一些：

1. 當需要積極的液體復甦時（例如用於初始低血壓管理），使用膠體和晶體液的組合而不是單獨使用晶體液將減少液體需求量。

2. 如果在初始液體復甦期沒有臨床反應，則應立即減少液體方案。

3. 如果口服或腸道攝入充足，則避免每日維持液體。

4. 注意每日液體攝入和排出，並立即糾正正的每日液體平衡（必要時使用利尿劑）。這將防止「液體 creep」，這是醫源性液體負荷過量的常見且常被忽視的來源。

## A Final Word

### Getting Rid of Fluid

人體在液體禁絕時的反應是保存鹽和水，這是一種強健的保護反應，具有多個組成部分（例如腎素-血管緊張素-醛固酮系統的激活、ADH 的釋放）。在另一端，我們抵禦液體過剩的能力似乎顯得薄弱。例如，排除 2 升等滲鹽水的輸注可能需要超過 2 天。這種差異可能反映了以低基線水平運作的液體控制系統，其中激活系統的影響將遠大於抑制它的影響。對液體的反應遲鈍也可能是一個分布問題，因為大多數輸注的晶體液量分布於血管空間之外（在那裡它不太可能觸發任何類型的補償反應）。無論原因如何，我們處理液體過剩的明顯薄弱能力強調了靜脈輸液保守方法的价值。

---

## References

1. Messmer AS, Zingg C, Müller M, et al. Fluid overload and mortality in adult critical care patients – A systematic review and meta-analysis of observational studies. Crit Care Med 2020; 48:1862–1870.

2. Vincent J-L. Fluid management in the critically ill. Kidney Int 2019; 96:52–57.

3. Magder S. Volume and its relationship to cardiac output and venous return. Crit Care 2016; 20:271.

4. Persichini R, Lai C, Teboul J-L, et al. Venous return and mean systemic filling pressure: physiology and clinical applications. Crit Care 2022; 26:150.

5. Vos JJ, Kalmar AF, Scheeren TWL. Bedside assessment and clinical utility of mean systemic filling pressure in acute care. J Emerg Crit Care Med 2020; 4:25.

6. Arshed S, Pinsky MR. Applied physiology of fluid resuscitation in critical illness. Crit Care Clin 2018; 34:267–277.

7. Dellinger RP, Levy MM, Carlet JM, et al. Surviving Sepsis Campaign: international guidelines for management of severe sepsis and septic shock. Intensive Care Med 2008; 34:1760.

8. Guyton AC, Lindsey AW, Abernathy JB, Richardson T. Venous return at various right atrial pressures and the normal venous return curve. Am J Physiol 1957; 189:609–617.

9. Maas JJ, Pinsky MR, Geerts BF, et al. Estimation of mean systemic filling pressure in postoperative cardiac surgery patients with three methods. Intensive Care Med 2012; 38:1452–1460.

10. Cecconi M, Aya HD, Geisen M, et al. Changes in the mean systemic filling pressure during a fluid challenge in postsurgical intensive care patients. Intensive Care Med 2013; 39:1299–1303.

11. ATLS Advanced Trauma Life Support Student Course Manual, 10th ed. Chicago: American College of Surgeons, 2018; 49.

12. Ertl A, Diedrich A, Raj SR. Techniques used for the determination of blood volume. Am J Med Sci 2007; 334:32–36.

13. Yu M, Pei K, Moran S, et al. A prospective randomized trial using blood volume analysis in addition to pulmonary artery catheter, compared with pulmonary artery catheter alone to guide shock resuscitation in critically ill surgical patients. Shock 2011; 35:220–228.

14. Strobeck JE, Feldschuh J, Miller WL. Heart failure outcomes with volume-guided management. JACC Heart Failure 2018; 6:940–948.

15. Imm A, Carlson RW. Fluid resuscitation in circulatory shock. Crit Care Clin 1993; 9:313–333.

16. Guyton AC, Hall JE. Textbook of Medical Physiology. 10th ed. Philadelphia: W.B. Saunders, Co., 2000; 169–170.

17. Marik PE. Assessment of intravascular volume: A comedy of errors. Crit Care Med 2001; 29:1635–36.

18. McGee S, Abernathy WB, Simel DL. The rational clinical examination. Is this patient hypovolemic? JAMA 1999; 281:1022–1029.

19. Sinert R, Spektor M. Clinical assessment of hypovolemia. Ann Emerg Med 2005; 45:327–329.

20. Oohashi S, Endoh H. Does central venous pressure or pulmonary capillary wedge pressure reflect the status of circulating blood volume in patients after extended transthoracic esophagectomy? J Anesth 2005; 19:21–25.

21. Kuntscher MV, Germann G, Hartmann B. Correlations between cardiac output, stroke volume, central venous pressure, intra-abdominal pressure and total circulating blood volume in resuscitation of major burns. Resuscitation 2006; 70:37–43.

22. Orso D, Paoli I, Piani T, et al. Accuracy of ultrasonographic measurements of inferior vena cava to determine fluid responsiveness: A systematic review and meta-analysis. J Intensive Care Med 2020; 35:354–363.

23. Janotka M, Ostadal P. Biochemical markers for clinical monitoring of tissue perfusion. Molec Cell Biochem 2021; 476:1313–1326.

24. Tánczos NM, Demeter K, Erces G, et al. Central venous oxygen saturation and carbon dioxide gap as resuscitation targets in hemorrhagic shock. Acta Anesthesiol Scand 2014; 58:611–619.

25. Dueck MH, Kilmek M, Appenrodt S, et al. Trends but not individual values of central venous oxygen saturation agree with mixed venous oxygen saturation during varying hemodynamic conditions. Anesthesiology 2005; 103:249–257.

26. Vallet B, Robin E, Lebuffe G. Venous oxygen saturation as a physiologic transfusion trigger. Crit Care 2010; 14:213.

27. Scheeren TWL, Wicke JN, Teboul J-L. Understanding the carbon dioxide gaps. Curr Opin Crit Care 2018; 24:181–189.

28. van Beest PA, Lont MC, Holman ND, et al. Central venous-arterial PCO₂ difference as a tool in resuscitation of septic patients. Intensive Care Med 2013; 39:1034–1039.

29. Monnet X, Teboul JL. Assessment of fluid responsiveness: recent advances. Curr Opin Crit Care 2018; 24:190–195.

30. Cecconi M, Parsons A, Rhodes A. What is a fluid challenge? Curr Opin Crit Care 2011; 17:290–295.

31. Marik PE, Weinmann M. Optimizing fluid therapy in shock. Curr Opin Crit Care 2019; 25:246–251.

32. Aya HD, Ster IC, Retcher N, et al. Pharmacodynamic analysis of a fluid challenge. Crit Care Med 2016; 44:890–891.

33. Vakily A, Parsaei P, Movahhedi MM, Sahmeddini M. A system for continuous estimating and monitoring cardiac output via arterial waveform analysis. J Biomed Phys Eng 2017; 7:181–190.

34. Argueta E, Berdine G, Pena C, Nugent K. FloTrac® monitoring system: what are its uses in critically ill medical patients. Am J Med Sci 2015; 349:352–356.

35. Cholley BP, Singer M. Esophageal Doppler: noninvasive cardiac output monitor. Echocardiography 2003; 20:763–769.

36. Fung C, Kan K, Scaggs JD. Current commonly used dynamic parameters and monitoring systems for perioperative goal-directed fluid therapy: A review. Yale J Biol Med 2023; 96:107–123.

37. Marik PE, Cavallazzi R, Vasu T, Hirani A. Dynamic changes in arterial waveform derived variables and fluid responsiveness in mechanically ventilated patients: a systematic review of the literature. Crit Care Med 2009; 37:2641–2647.

38. Monnet X, Teboul JL. Passive leg raising: five rules, not a drop of fluid! Crit Care 2015; 19:18.

39. Guérin L, Teboul J-L, Persichini R, et al. Effects of passive leg raising and volume expansion on mean systemic pressure and venous return in shock in humans. Crit Care 2015; 19:411.

40. Cherpanath TGV, Hirsch A, Geerts BF, et al. Predicting fluid responsiveness by passive leg raising: A systematic review and meta-analysis of 23 clinical trials. Crit Care Med 2016; 44:981–991.

41. Beurton A, Teboul J-L, Girotto V, et al. Intra-abdominal hypertension is responsible for false negatives to the passive leg raising test. Crit Care Med 2019; 47:e639–e647.

42. Nasa P, Wise R, Elbers PWG, et al. Intravenous fluid therapy in perioperative and critical care setting – Knowledge test and practice: an international cross-sectional survey. J Crit Care 2022; 71:154122.

43. Drummer C, Gerzer H, Heer M, et al. Effects of an acute saline infusion on fluid and electrolyte metabolism in humans. Am J Physiol 1992; 262:F744–F754.
