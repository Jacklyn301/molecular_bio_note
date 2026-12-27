---
title: molecular_bio_3rd_exam-2

---

# molecular biology
## chapter 20
### general feture
#### Meselson–Stahl 怎麼設計實驗？
- 他們利用氮的同位素來標記 DNA。
  - 15N：重氮（heavy nitrogen）
  - 14N：輕氮（light nitrogen）
- DNA 的含氮鹼基會使用培養基中的氮，因此可以透過同位素改變 DNA 的密度。
- 實驗流程：
  - 1\. 先讓 E. coli 長期生長在含 15N 的培養基，使 DNA 全部成為 heavy DNA。
  - 2\. 把細菌轉移到含 14N 的培養基。
  - 3\. 讓細菌繼續複製 DNA。
  - 4\. 在不同世代收集 DNA。
  - 5\. 使用 CsCl density-gradient centrifugation（氯化銫密度梯度離心）分析 DNA 密度。


> [!Note]
> - 關鍵是：DNA 會依照密度停留在梯度中的不同位置。

##### 為什麼 Generation 1 是關鍵？
- 假設親代 DNA 是：

```text
Old strand (¹⁵N) ━━━━━━━━━
Old strand (¹⁵N) ━━━━━━━━━
```

- 轉移到 $^{14}N$ 培養基後，DNA 複製：

```text
Old strand (¹⁵N) ━━━━━━━━━
New strand (¹⁴N) ━━━━━━━━━
```

- 因此第一代的 DNA 全部都是 hybrid DNA。
- 這個結果直接排除了 conservative model。
- 因為 conservative model 預測第一代應該同時出現：
  - 一條完全 Heavy 的 DNA。
  - 一條完全 Light 的 DNA。
- 但實驗看到的只有一條 intermediate band！

##### Generation 2 又排除了什麼？
- 第一代的 hybrid DNA 再複製：

```text
Hybrid DNA
   
   ↓ Replication

Old (¹⁵N) + New (¹⁴N) → Hybrid
New (¹⁴N) + New (¹⁴N) → Light
```

- 所以第二代會出現：
  - 50% Hybrid DNA
  - 50% Light DNA
- 這排除了 dispersive model。
- 因為 dispersive model 預測每一代 DNA 都是新舊片段混合，應該持續出現逐漸變輕的 intermediate band，而不是分裂成兩條不同密度的 band

![image alt](https://raw.githubusercontent.com/Jacklyn301/image_bank/main/the_Meselson_Stahl_experiment_0613.jpg)

#### 連續問題
> [!Tip]
> - DNA replication 是 **semidiscontinuous**（半不連續複製），而不是完全 discontinuous（完全不連續複製）。


- 也就是一邊是leading strand，一邊是lagging strand，半個不連續
- 假設兩條新生 strand 都以不連續方式合成，那麼在 replication fork 附近，理論上應該會有相當比例的未配對單股 DNA（ssDNA）。
- 課本投影片給出的數據：

|項目|ssDNA 比例|
|---|---|
|Expected rate|  12.5%|
|Observation rate |0.01%|

- **實際觀察到的 ssDNA 比例遠低於完全不連續複製模型所預期的數值**。
- 因此，這個結果不支持兩條 strand 都大量以不連續方式合成

#### Okazaki, 1968
- 他們使用了非常經典的 pulse-chase experiment（脈衝追蹤實驗），以大腸桿菌（E. coli）作為實驗材料，利用放射性標記的 thymidine 追蹤新合成的 DNA
  - Step 1. Adding: 加入放射性 thymidine（例如 [³H]thymidine），讓細胞在短時間內將它摻入新合成的 DNA
  - Step 2. Chase: 追蹤後續變化，加入大量未標記的 thymidine，讓 DNA replication 繼續，但後續合成的 DNA 不再大量帶有放射性標記
  - Step 3. DNA extraction: 萃取 DNA，並利用 alkaline sucrose gradient centrifugation 分析 DNA 片段的大小

> [!Note]
> - 結果發現，大量放射性訊號出現在較短的 DNA chains
> - 繼續追蹤後，新標記的短 DNA chains 逐漸減少，而放射性訊號出現在較長的 DNA molecules 中
> - 這代表什麼？原本短小的 DNA chains，後來被整合進較長的 DNA molecules。

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/experimental_demonstration_of_at_least_semidiscontinuous_DNA_replication--Okazaki_and_his_colleagues_1217.png)

#### UTP
- 細胞不能讓 dUTP 隨便混進 DNA，否則 DNA 裡就會出現不該存在的 uracil（U）

##### 1. 第一層：降低 dUTP 濃度
- 細胞使用 dUTPase：

$$dUTP \rightarrow dUMP + PPi$$

- 這個酵素會把 dUTP 水解成 dUMP，降低細胞內 dUTP pool
- 這樣 DNA polymerase 就比較不容易拿到 dUTP，誤把 uracil 加進 DNA

##### 2. 第二層：移除已經誤植入 DNA 的 uracil
- 如果 dUTP 還是被 DNA polymerase 誤用，形成 DNA 中的 U，細胞就會啟動 Base Excision Repair (BER)
  - 偵測 DNA 中的 uracil，切斷 U 與 deoxyribose 之間的 N-glycosidic bond。DNA 上留下 **AP site (abasic site)**
  - AP endonuclease 切開 AP site 附近的 DNA backbone。
  - DNA polymerase 填補缺失的 nucleotide。
  - DNA ligase 封閉 DNA backbone

> [!Important]
> ##### 一句話記憶：
> - dUTPase：預防 dUTP 被誤植入 DNA。
> - Uracil-DNA glycosylase：清除已經出現在 DNA 裡的 U。
> - BER：修補被移除 U 所留下的 DNA 缺口

#### primer
- 在 wild-type cells 中，RNA primers 很難被直接偵測到，因為它們很快就會被 RNA-degrading enzymes 移除
- 因此，Okazaki等人用 RNase H、DNA polymerase I 的 nuclease activity，以及 DNase treatment，把 RNA primers 從 DNA 中分離、偵測出來。

> [!Tip]
> - 而且它直接回答了你上一題：為什麼 wild-type cells 很難偵測到 intact RNA primers
> - 底下的primer長度，10-12 nt


|Lane|Cell type|缺失的功能|
|---|---|---|
|a、e	|RNase H⁻|RNase H 缺失|
|b、f	|Pol I nuclease⁻|DNA Pol I 的 nuclease activity 缺失|
|c、g	|RNase H⁻ / nuclease⁻|兩種功能都缺失|
|d、h	|Wild-type|正常細胞|

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/finding_and_measuring_RNA_primers--Tuneko_Okazaki_and_colleagues_1217.png)


> [!Note]
> ##### 為什麼要使用兩種 mutant？
> - 因為 RNA primer 在 DNA replication 完成後，會受到不同酵素的處理。
>   - RNase H：降解 RNA-DNA hybrid 中的 RNA。
>   - DNA polymerase I 的 5′ → 3′ exonuclease activity：移除 RNA primer，並配合 DNA synthesis 填補缺口。
> - 因此，如果這兩種功能都正常，primer 很快就會消失。
> - 研究者使用 mutant，就是要讓原本不容易觀察到的 RNA primer 累積下來

#### Replicating Forks
##### Unidirectional
- 只有一個 replication fork 離開 origin，另一個方向沒有持續移動的 fork。
- 因此複製只朝一個方向進行。
- 這種模式確實存在於某些生物及特殊的 DNA replication systems 中，並不是所有 replication 都必須雙向進行。

> [!Note]
> - ColE1 plasmid 就是典型的 unidirectional DNA replication 例子
> - 它的 replication 有幾個值得注意的特點：
>   - 1\. Origin of replication: ColE1 的複製起始與 RNA 合成有關
>   - 2\. RNA II primer formation: RNA polymerase 會從 ori 附近轉錄 RNA II，形成 replication 的前驅 RNA
>   - 3\. RNase H processing: RNase H 處理 RNA II，使其產生可供 DNA polymerase I 延伸的 3′-OH end
>   - 4\. DNA synthesis: DNA polymerase I 從這個位置開始 DNA synthesis，並由單一 replication fork 沿著固定方向推進。


##### Bidirectional
- 從同一個 origin（ori）啟動兩個 replication forks：
  - Fork 1：朝一個方向移動。
  - Fork 2：朝相反方向移動。
- 兩個 replication forks 都遠離 origin，形成 θ-shaped intermediate
- 典型的 bacterial circular DNA replication。

##### Replicon
- 也就是一個因為複製點因此正在變異的DNA啦

#### Rolling Circle Replication
- Rolling Circle Replication（滾環複製） 跟前面討論的 $\theta$ replication 不太一樣。
- 它不是單純在 replication origin 開一個 bubble，而是先把 circular DNA 的其中一條 strand 切開，接著讓 DNA polymerase 沿著環狀模板一路複製
- 假設原本有一個 circular double-stranded DNA：

##### Step 1. Nicking
- Initiator protein 在其中一條 DNA strand 上製造單股切口（nick）。
- 切開後會產生：
  - 一個 free 3′-OH
  - 一個 free 5′-phosphate

##### Step 2. DNA synthesis
- DNA polymerase 從 free 3′-OH 開始延伸，以未被切開的 circular strand 作為 template。

> [!Important]
> - [ ] **記得，所有的複製都是從3'-OH開始的**

##### Step 3. Strand displacement

- 隨著 DNA polymerase 沿著 circular template 移動，原本被切開的那條 strand 會逐漸被排擠出去（displaced strand）。

##### Step 4. Continued synthesis
- DNA polymerase 可以繞著環狀模板繼續複製，甚至繞過一圈以上，產生包含多個 genome copies 的長 DNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/schematic_representation_of_rolling_circle_replication_that_produces_single-stranded_circular_progeny_DNAs_1217.png)

#### E. coli DNA Polymerases
##### Pol I
- 移除 RNA primers：5′ → 3′ exonuclease。
- DNA synthesis：5′ → 3′ polymerase activity (小片段為主 !!)
- Proofreading：3′ → 5′ exonuclease。
- 參與 Okazaki fragment processing。
##### Pol II
- 具有 3′ → 5′ proofreading activity。
- 參與 DNA repair。
- 在 DNA replication stress 時參與 replication restart。
##### Pol III
- 負責細菌染色體 DNA 的**主要複製工作**。
- 高 processivity。
- 具有 3′ → 5′ proofreading activity。
- 由多個 subunits 組成 **holoenzyme**。

#### Action of DNA polymerase I
- Pol I 是第一個找到的DNAP
- 功能如下: 
  - 5′ → 3′ exonuclease：從前方拆除 nucleotide
  - DNA polymerase activity：從後方補上 nucleotide

> [!Note]
> - **nick translation** 是 DNA Pol I 移除 RNA primer 時，同時把 DNA 往前補上的過程 (一邊做一邊吃)

- DNA Pol I 經過 proteolytic cleavage，可以分成兩個部分：
  - Large fragment (Klenow fragment): Polymerase + 3′ → 5′ exonuclease
  - Small fragment: 5′ → 3′ exonuclease
- Klenow fragment 是分子生物學中很有名的實驗工具。因為它保留：
  - DNA polymerase activity
  - 3′ → 5′ proofreading activity
- 但失去：
  - 5′ → 3′ exonuclease activity (這是small part 做的)
- 所以它可以進行 DNA synthesis，卻不具有原本 Pol I 移除前方 primer 的能力

<iframe src="https://Jacklyn301.github.io/2_molecular_model/1L3T_Crystal%20Structure%20of%20Bacillus%20DNA%20Polymerase%20I%20Fragment%20product%20complex%20with%2010%20base%20pairs%20of%20duplex%20DNA%20following%20addition%20of%20a%20single%20dTTP%20residue.html" width="100%" height="600px"></iframe>

### Holoenzyme
- 主要可以分成幾個部分：
  - Core enzyme: $\alpha$ 、 $\varepsilon$ 、 $\theta$ ，DNA synthesis + proofreading
  - Sliding clamp: $\beta$ ，提高 processivity
Clamp loader: $\delta$ 、 $\delta^\prime$ 、 $\chi$ 、 $\psi$ ，將 $\beta$ clamp 裝到 DNA 上
  - $\tau$ subunit: 連結兩個 core polymerases，並協調 replication

#### 核心打字頭 (?)

| 亞基  | 名稱  | 功能  |
| --- | --- | --- |
| $\alpha$ (DnaE) | 聚合酶亞基 | 負責 5'→3' DNA 合成 |
| $\varepsilon$ (DnaQ) | 3'→5' 外切酶 | 校正錯誤核苷酸 |
| $\theta$ (HolE) | 穩定 $\varepsilon$ 亞基 | 增強校正效率 |

##### 效率推手

-   $\beta$ sliding clamp是一個環狀二聚體，負責固定住DNA，使其不會脫落
-   這導致高過程性 (processivity)，使其可以連續合成上百萬個核甘酸，速度還特別快 😏

##### 誰裝 \\beta subunit?

| 亞基  | 名稱  | 功能  |
| --- | --- | --- |
| $\gamma 、 \delta 、 \delta\text{'} 、 \chi 、 \psi$ | ATPase 活性 | 打開 β clamp，裝上 DNA |
| $\tau$ | 連接核心酶與 helicase | 協調前導鏈與後隨鏈合成 |

![image alt](https://raw.githubusercontent.com/Jacklyn301/image_bank/main/DNA_polymerase_III%20(replisome)_structure_in_E.coli.png)

#### 比較 pol I 跟 pol III

- **DNA polymerase III holoenzyme** 是原核生物（例如 _E. coli_）DNA replication 的主要複製酵素，負責快速且高準確度地合成新 DNA strand
- 主要功能：
  - 1\. **DNA synthesis**：以 parental DNA strand 為 template，沿著 5′ → 3′ 方向合成新 DNA
  - 2\. **Leading strand synthesis**：連續合成 leading strand
  - 3\. **Lagging strand synthesis**：不連續合成 Okazaki fragments
  - 4. **Proofreading**：透過 3′ → 5′ exonuclease activity 移除錯誤配對的 nucleotide，提高複製準確度


| 特徵  | **DNA Polymerase I** | **DNA Polymerase III** |
| --- | --- | --- |
| **分子量 / 結構** | 約 103 kDa，單亞基  <br>N 端有 5'→3' 外切酶  <br>C 端 (Klenow fragment) 有聚合與 3'→5' 校正活性 | 約 900 kDa，由多個亞基組成  <br>核心 $\alpha$ + $\varepsilon$ + $\theta$ + clamp loader + $\beta$ sliding clamp |
| **主要功能** | DNA 修復、移除 RNA primer、加工 Okazaki 片段 | 複製叉的主要 DNA 合成酶 |
| **聚合方向** | 5'→3' | 5'→3' (用 $\alpha$ subunit) |
| **校正活性** | 3'→5' 外切酶 (proofreading) | 3'→5' 外切酶 (proofreading，用  $\varepsilon$ subunit) |
| **特殊外切酶活性** | 5'→3' 外切酶，移除 RNA primer 或受損 DNA | **無 5'→3' 外切酶** |
| **速率** | 較慢 (~10–20 nt/s) | 非常快 (~1000 nt/s) |
| **processivity** | 低 (合成幾十個核苷酸就脫落) | 高 (可合成數百萬核苷酸不脫落，靠 β clamp) |
| **突變是否致命** | 只有在 5'→3' 外切酶出現問題才有致命可能 | 會致命 |

#### proofreading component
- DNA Pol III core 有 3′ → 5′ exonuclease activity，可以移除錯誤配對的 nucleotide。
- 但問題是：這個 exonuclease activity 究竟來自哪個 subunit？
- 研究者懷疑是 ε-subunit，因此分別測試：
  - Purified ε-subunit
  - Pol III core enzyme
- 並比較它們處理正常 DNA 與 mismatch DNA 的能力

##### 藍色與橘色：Perfectly paired DNA
- 幾乎沒有 degradation
  - Blue：Pol III core
  - Orange：ε-subunit
- 兩條線幾乎維持水平，表示 exonuclease 不太會移除正常配對的 DNA。
##### 綠色與紅色：DNA with mismatches
- 明顯 degradation
  - Green：Pol III core
  - Red：ε-subunit
- 隨著時間增加，DNA 中的 radioactivity 逐漸下降。

> [!Tip]
> - 代表兩者都能移除含有 mismatch 的 DNA nucleotides

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/exonuclease_activity_of_epsilon-subunit_and_pol_III_core_with_substrates_that_are_perfectly_base-paired_or_that_have_mismatches_1217.png)

### eukaryotic polymerase
- **Pol α：負責起始，Priming**
  - Pol α 與 primase 組成 complex，先合成 RNA primer，再延伸一小段 DNA。
- **Pol δ：負責 lagging strand elongation**
  - 延伸 Okazaki fragments，並參與其後續 processing
- **Pol ε：負責 leading strand elongation**
  - 主要負責 leading strand 的連續 DNA synthesis

#### DnaB helicase

- 研究者準備了兩段 DNA：
  - 一條長的 circular ssDNA：未標記。
  - 一條短的 linear ssDNA：在 5′ end 使用 $^{32}P$ 標記。
- 短 DNA 與 circular ssDNA 上的互補序列配對，形成一段 double-stranded DNA region
- 如果 helicase 能夠解開這段 double-stranded region，短 DNA 就會被釋放。

> [!Note]
> - 結果: Short labeled DNA 被釋放，形成 free short DNA band。
> - Product band 出現 = DNA unwinding

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/DNA_helicase_Principle_of_assay--LeBowitz_and_McMacken_1217.png)


<iframe src="https://jacklyn301.github.io/molecular_model/7T20_E.%20coli%20DnaB%20bound%20to%20ssDNA%20and%20AMPPNP.html" width="100%" height="600px"></iframe>

#### Helicase
- 這裡比較三種蛋白質：
  - DnaB：DNA helicase
  - DnaG：Primase
  - SSB：Single-stranded DNA-binding protein
- 研究者測試不同蛋白質組合，觀察是否產生 free short DNA product
- 先看 Lane 3

> [!Tip] 
> - DnaB + SSB，有 product band。

- 表示 DnaB 本身就有 helicase activity，不需要 DnaG 才能解開 DNA。
- 再看 Lane 4、5

> [!Tip]
> - DnaB + DnaG，± SSB，兩組都有 product band。

- 而且和 Lane 3 比較，加入 DnaG 的條件下，helicase activity 有受到刺激
- 這是實驗想強調的重點之一：**DnaG 可以 stimulate DnaB helicase activity**
- 同時，SSB可以避免DNA他們降解跟重新聚合，也可以催化反應，促進DnaB活化

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/lanes_4_and_5_demonstrate_that_the_other_proteins_DnaG_stimulate_this_activity--LeBowitz_and_McMacken_1217.png)

### Topoisomerases
- 先想像一條 circular double-stranded DNA。
- 當 DnaB helicase 在 replication fork 解開 DNA：
  - 兩條 DNA strands 必須分離。
  - 原本的 DNA helix 被持續 unwinding。
  - 但 DNA 是封閉的 circular molecule，不能自由旋轉來釋放扭轉壓力
- 結果就是：Replication fork 前方會累積 positive supercoiling

> [!Tip]
> - DNA 必須有某種 swivel mechanism，讓 unwinding 所產生的 torsional strain 得以釋放。

#### 分類
- Topoisomerase I: 暫時切開一條 DNA strand，通常不需要ATP

<iframe src="https://Jacklyn301.github.io/molecular_model/1EJ9_Crystal%20Structure%20of%20Human%20Topoisomerase%20I%20DNA%20Complex.html" width="100%" height="600px"></iframe>

- Topoisomerase II: 暫時切開兩條 DNA strands，讓另一段 duplex 通過，通常需要ATP

<iframe src="https://Jacklyn301.github.io/molecular_model/8YON_structure%20of%20phage%20T6%20full-length%20topoisomerase%20II%20bound%20with%20DNA.html" width="100%" height="600px"></iframe>

> [!Note]
> - DNA gyrase，細菌的 Type II topoisomerase

#### Antibiotics
- **Coumermycin 和 Novobiocin** 都屬於 aminocoumarin antibiotics，主要透過抑制 **DNA gyrase 的 GyrB subunit**，干擾 ATP-dependent DNA topology regulation
- 它們會結合 GyrB 的 ATP-binding pocket，與 ATP 競爭結合位置。
- 結果：
  - 1\. ATP 無法正常結合 GyrB
  - 2\. GyrB 的 ATPase cycle 受到抑制
  - 3\. DNA gyrase 無法有效進行 ATP-dependent strand passage
  - 4\. DNA supercoiling regulation 受到干擾

### DNA Damage and Repair
- alkylating agents 會直接把 alkyl group（烷基）共價接到 DNA 的鹼基上，改變 DNA 的化學結構與配對性質
- DNA bases 上有許多含有 lone pair electrons 的 nitrogen 和 oxygen atoms，可以作為反應位置。
- Guanine 常見的 alkylation sites 包括：
  - N7-guanine
  - O6-guanine
- 其中 O6-methylguanine 特別重要，因為它會改變 base-pairing behavior

> [!Note]
> - 當 guanine 的 O6 position 被 methylated：O6-methylguanine (O6-meG)，它可能錯誤地與 thymine (T) 配對
> - 原本的 G:C base pair，經過 DNA replication 後可能形成 A:T mutation。這會**造成 G:C → A:T transition mutation**

#### Photoreactivation
- 細胞利用可見光的能量，直接修復 UV radiation 造成的 DNA damage。核心酵素是 Photolyase

> [!Tip]
> - 簡單說：DNA 被 UV 光弄壞，細胞再利用光把它修回來 !!

- 1\. Photolyase recognition: Photolyase 辨識並結合 DNA 中的 pyrimidine dimer
- 2\. Light absorption: Photolyase 吸收 blue light / near-UV light
- 3\. Electron transfer: 光能使酵素內的 FAD cofactor 進入活化狀態，並提供電子轉移反應所需的能量
- 4\. Dimer cleavage: 電子轉移促使 cyclobutane ring 斷裂，恢復原本的 pyrimidine bases
- 5\. Enzyme release: DNA 恢復正常結構，photolyase 離開。

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_photoreactivation_1217.png)

#### MGMT (O6-methylguanine-DNA methyltransferase) 出場

- 它和 Photolyase 一樣，都屬於 Direct reversal repair。也就是不需要切除整個 nucleotide，而是直接把 DNA 上的異常化學基團移除

> [!Note] 
> - 也被稱為Suicide enzyme，一試就死

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/mechanism_of_O6-methylguanine_methyltransferase_1217.png)

### Eukaryotic BER
- （BER，鹼基切除修復）是細胞用來修復 DNA 中「受損或化學結構異常的單一鹼基」的一種 DNA repair pathway
- 它的核心概念是：把有問題的 base 拆掉，保留原本的 DNA backbone，再重新填入正確的 nucleotide

> [!Tip]
> - 這和剛剛討論的 MGMT 很不一樣。MGMT 僅有移除 alkyl group，而 BER 是把受損的 base 整個移除 🐱

- DNA glycosylase 會辨識並移除受損的 nitrogenous base。
- 它切斷的是 base 與 deoxyribose 之間的 N-glycosidic bond。
- 結果：形成 **AP site**（abasic site）

#### Pol $\beta$ 為什麼容易出錯？
- DNA polymerases 通常有兩種重要功能：
  - Polymerase activity：合成 DNA。
  - 3′ → 5′ exonuclease：移除錯誤配對的 nucleotide（proofreading）
- Pol $\beta$ 具有前者，但沒有後者。因此，需要APE1 幫助 $\beta$ 處理 AP site

#### 8-oxoG（8-oxoguanine）修復中很有趣的雙重防線
- 8-oxoG 是 guanine 遭受氧化損傷後形成的產物，常見原因是 reactive oxygen species（ROS）。正常情況下：
  - G（guanine）與 C（cytosine）配對。
- 但 8-oxoG 有個麻煩的特性：
  - 它可以與 C 配對。
  - 它也可能與 A（adenine）配對。
- 因此，8-oxoG **可能造成 G:C → T:A 的 transversion mutation**。

##### Pathway 1：移除錯誤配對的 A
- 假設 8-oxoG 已經形成，而且在 DNA replication 過程中錯誤地與 A 配對
  - Step 1. Specialized adenine DNA glycosylase 識別 A:8-oxoG mismatch
  - Step 2. 移除錯誤配對的 adenine，形成 AP site
  - Step 3. BER machinery 填補缺口，重新放入正確的 nucleotide，通常是 C

##### Pathway 2：移除 8-oxoG 本身
- 另一種情況是：8-oxoG 仍然與原本正確的 C 配對
  - Step 1. 8-oxoG DNA glycosylase 識別受損的 8-oxoG
  - Step 2. Glycosylase 移除 8-oxoG，形成 AP site
  - Step 3. BER machinery 處理 AP site，並以正常 G 取代受損的 8-oxoG

#### Excision Repair in Prokaryotes
- Nucleotide Excision Repair（核苷酸切除修復） 是一種 DNA repair pathway，主要負責修復會造成 DNA helix distortion 的 bulky DNA lesions
- 常見的修復對象：
  - UV-induced pyrimidine dimers：例如 cyclobutane pyrimidine dimers（CPDs）。
  - 6-4 photoproducts（6-4PPs）：另一種 UV-induced DNA lesion。
  - Bulky chemical adducts：大型化學基團與 DNA 鹼基形成的加合物。
- 它們可能改變 DNA 的局部結構，使 DNA polymerase 無法正常讀取 DNA template，也可能干擾 transcription
  - 1\. Damage recognition: 識別 DNA 結構異常或損傷
  - 2\. DNA unwinding: 在 lesion 周圍打開 DNA，形成局部 single-stranded DNA
  - 3\. Dual incision: 在 lesion 的兩側切開 DNA backbone
  - 4\. Oligonucleotide excision: 移除包含 lesion 的一段 oligonucleotide
  - 5\. DNA resynthesis: DNA polymerase 以未受損的互補股為 template，填補缺口
  - 6\. DNA ligation: DNA ligase 封閉最後的 nick

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Nucleotide%20excision%20repair%20in%20E.%20coli_1217.png)

> [!Important]
> 重點: **一次切掉一大段，不是BER !!!**

#### 問題：Mismatch repair 怎麼知道哪一股才是錯的？
- 假設 DNA replication 時，DNA polymerase 不小心放錯 nucleotide，如: 

```text
G — T
Mismatch！
```

- 這時候細胞面臨一個問題：
  - 上面的 G 可能是正確的。
  - 下面的 T 可能是錯誤加入的。
- 但如果細胞不知道哪一股是 parental strand，哪一股是 newly synthesized strand，就可能修錯方向
- 例如把原本正確的 G 改掉，反而把 mutation 固定下來
- 所以 E. coli 必須有辦法辨認兩股 DNA 的新舊
- E. coli 的 mismatch repair（MMR） 裡面最精巧的設計之一....

> [!Note]
> - DNA methylation 在這裡不只是調控 gene expression，它還能充當一種 strand discrimination signal（股鏈辨識訊號）
> - 也就是告訴細胞：「這兩股 DNA 如果有 mismatch，先不要動親代股，去檢查新合成的那一股。」

- 在 E. coli，主要負責這件事的是 Dam methyltransferase（DNA adenine methyltransferase）
- 它會在特定序列：

$$5′-GATC-3′$$

- 中的 adenine 加上 methyl group，形成：

$$N6-methyladenine (m^6A)$$

#### MutS、MutL、MutH：真正執行 mismatch repair 的蛋白質

- E. coli 的 methyl-directed mismatch repair 主要涉及三個蛋白質
  - MutS: Recognizes mismatch
  - MutL: 協調 MutS 與 MutH 的作用
  - MutH: 識別 hemimethylated GATC，切割未 methylated 的新股
- Step 1. MutS Recognizes DNA mismatch，例如 G:T
- Step 2. MutL 與 MutS 結合，協調後續修復反應
- Step 3. MutH 識別附近 hemimethylated GATC site，並切割 unmethylated daughter strand
- Step 4. UvrD helicase + exonucleases 移除包含 mismatch 的新股 DNA 片段
- Step 5. DNA polymerase III + DNA ligase，DNA polymerase III 重新合成正確序列，DNA ligase 封閉 nick

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Mismatch%20repair%20in%20E.%20coli.png)

#### SOS response
- 簡單說，當 DNA 損傷嚴重到 replication fork 卡住時，E. coli 可以啟動一套緊急應變系統，讓 DNA polymerase 直接跨越損傷繼續複製。
- 代價是：容易引入 mutation。
- 這不是把 DNA 修好，而是先讓 replication 撐下去
- 涉及兩個重要蛋白質：
  - LexA：transcriptional repressor
  - RecA：DNA damage sensor
- UV damage 造成 replication fork stall，可能產生大量 exposed ssDNA。
- RecA 會結合這些 ssDNA，形成 nucleoprotein filament。
- 這個結合 ssDNA 的 RecA filament 可以促進 LexA 的自我切割，因此 RecA 在這裡具有 coprotease activity。
  - 注意：RecA 並不是直接拿剪刀去切 LexA，**而是促進 LexA 自我切割**（autocleavage）。

> [!Note]
> - LexA 被切割後，無法繼續有效抑制 SOS genes。
> - **SOS genes ON !!**

#### SOS 觸發了...
- umuDC operon 會產生：
  - UmuD
  - UmuC
- 這兩個蛋白質參與 error-prone translesion synthesis。
- 但有一個關鍵細節，在 SOS response 中，RecA 也會促進 UmuD 的 autocleavage，形成 UmuD'，而且...

$$DNA\ polymerase\ V = UmuD^\prime2C$$

- 他們就變成了及時的polymerase !!!!
- 這時候 DNA polymerase V 可以執行 Translesion synthesis（TLS）
- 也就是讓 DNA polymerase 在 damaged DNA template 上進行 DNA synthesis

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Error-prone%20(SOS)%20bypass_1217.png)

---

## chapter 21
### The Initiation Mechanism
- DNA replicarion開始，就是代表primer合成，不同的動物、病毒，都是用不同方式在合成primer的

#### Coliphages 是什麼？
- Coliphages 指的是感染 Escherichia coli（E. coli）的 bacteriophages，也就是大腸桿菌噬菌體。
- 其中有些 coliphages 的 genome 很小，編碼的 replication proteins 有限，因此必須大量利用宿主細胞的 machinery。
- 研究者可以利用這些 phages 作為一種 biological model：
  - 1\. 選擇 genome 結構簡單的 phage。
  - 2\. 研究它如何利用 E. coli 的 replication proteins。
  - 3\. 透過突變 host genes 或 phage genes，觀察 DNA replication 是否受到影響。
  - 4\. 進一步辨識哪些 host proteins 參與 DNA replication
- 這樣就能反過來理解 E. coli 本身的 DNA replication machinery

#### 起始點
- 一般來說: 
  - OriC: in E.coli;
  - OriP: in plasmid;
  - Oriλ: in λ phage; 
  - OriS: in F plasmid
- Saccharomyces cerevisiae（酵母菌）的 replication origin，ARS1
- Primosome = Helicase + Primase 及其相關蛋白質，協助建立 DNA replication 所需的 primer

#### oriC（origin of chromosomal replication）
- 這張圖不只是列出一段 DNA sequence，而是在比較不同 Enterobacteriaceae 細菌的 oriC，找出其中保守的序列元素（conserved sequence elements）

##### AT-rich 13-mer repeats：DNA unwinding element
- 這是圖中藍色標示的區域。
- E. coli oriC 有一段富含 A、T 的區域，其中包含三個 AT-rich 13-mer repeats。

> [!Note]
> - 為什麼這裡特別容易被打開？因為：
>   - A:T base pair 有 2 個 hydrogen bonds。
>   - G:C base pair 有 3 個 hydrogen bonds。
> - 因此 AT-rich region 通常比較容易發生局部 strand separation。
> - 當 DnaA 在附近聚集並促進 DNA opening 時，這段 DNA 比較容易形成 open complex。


##### GATC sites
- 底線標示的 GATC。
- 這些是 Dam methylation sites (對就是上次提到的dam)
- Dam methyltransferase 會 methylate GATC sequence 中的 adenine，形成 N6-methyladenine $m^6A$ 。
- 這和我們剛剛討論的 E. coli mismatch repair 有關，但在 oriC 還有另一個用途：Regulation of replication initiation

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/sequences_of_oriC%2Cand_comparison_with_other_sequence_in_other_bacteria_1220.png)

##### 245 bp
- 研究者逐步刪除 oriC 不同區域，再觀察 DNA replication 是否仍然能正常 initiation。
  - 如果刪掉某個區域後，replication initiation 失敗，就表示該區域可能含有必要的 regulatory elements。
  - 最後找出一段最小約 **245 bp 的 DNA sequence**，仍然足以支持 replication initiation。

##### 5′-TTATCCACA-3′
- 這是一個 9-bp sequence motif，稱為 DnaA box
- 課本指出 oriC 中有四個 copies，而且具有兩種不同的 orientation。
- 為什麼 orientation 很重要？因為 DNA 是有方向性的：
  - 5′ → 3′
  - 3′ → 5′
- DnaA boxes 不一定全部朝同一個方向排列。這種排列方式會影響 DnaA 在 DNA 上的組裝與 oligomerization。
- DnaA 結合這些 sites 後，能促進 initiator complex 的形成，進而幫助 DNA opening

##### 5′-GATCTCTTATTAG-3′

- 這是三個 13-bp repeats，位於 oriC 的左端。
- 它們的主要功能是形成 DNA unwinding region，也就是 initiation open complex 中 DNA strands 分離的區域。
- 為什麼是 AT-rich？因為 A:T base pair 只有兩個 hydrogen bonds，而 G:C 有三個，因此 AT-rich DNA 通常比較容易局部 unwinding
  - DnaA 先結合 DnaA boxes，促進 oriC 局部 opening。
  - DnaB helicase 隨後在 DnaC 協助下被載入已打開的 DNA 區域。
  - DnaB 開始進行 ATP-dependent DNA unwinding。

#### Mechanism of E. coli OriC Priming
##### HU protein 
- 是 DnaA 在 oriC 啟動 DNA replication 時的重要協助者之一
- 它本身不是 initiator protein，而是一種 DNA-binding protein
- 能夠改變 DNA 的構形，幫助 DnaA 完成 DNA opening


<iframe src="https://Jacklyn301.github.io/2_molecular_model/1P71_Anabaena%20HU-DNA%20corcrystal%20structure%20(TR3).html" width="100%" height="600px"></iframe>

- dnaA幫助dnaB打開雙股
- 所以
  - DnaB = helicase, 
  - DnaG = primase,
  - DnaA = 位置確定者

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Priming%20at%20oriC_1220.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/9ECO_E.%20coli%20DnaB%20bound%20to%20three%20DnaG%20C-terminal%20domains%2C%20ssDNA%2C%20ADP%20and%20AlF4.html" width="100%" height="600px"></iframe>

#### The Origin of Replication in SV40
- 同剛剛的實驗，SV40病毒的最短必須序列是64bp
- 而且也在TATA box (early) 附近，非常巧合 !包含四個GAGGC序列、15bp的回文序列、17bp的AT序列 (打開雙股用的)
- 他用的是宿主的 polymerase alpha，大概長這樣: 

```text

---72bp------72bp---GC-GC-GC-GC-GC-TATA-ORI---
```

#### Two-dimensional gel electrophoresis（2D gel）分析
- 二維凝膠電泳。
- 它本質上就是：讓同一批 DNA 經過兩次不同方向的電泳分離，利用兩個維度的 migration information，把不同 DNA structures 區分開來。
- 研究者想知道一段 DNA 在 replication 過程中，究竟形成什麼樣的結構。例如：
  - DNA 只有一個 restriction fragment？
  - DNA 裡面有 replication bubble？
  - Replication fork 從一端進入？
  - Replication fork 從兩端進入？
- 這些不同的 DNA 結構，在一般 agarose gel 上可能不容易區分。
- 因此使用 two-dimensional gel electrophoresis（2D gel）

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Theoretical%20behaviors%20of%20various%20types%20of%20replication%20intermediates%20on%20two-dimensional%20gel%20electrophoresis_1220.png)

- 實驗邏輯
  - 1\. 先假設 replication origin 位於 ARS1。
  - 2\. 選擇不同 restriction enzymes（BglII、PvuI），從不同位置切割 circular plasmid
  - 3\. DNA 在細胞內進行 replication，因此會產生不同形狀的 replication intermediates
  - 4\. 使用 2D gel electrophoresis 分析這些 intermediates
  - 5\. 比較實際出現的 arc 與理論預測是否一致。
- 實際結果
  - 圖 (a) 下方的訊號呈現一條 straight curve。
  - 這與 double-Y intermediates 的預期 migration pattern 相符。
  - 因此支持原點位於 ARS1 內、鄰近 BglII site 的模型
- 研究者選擇另一個 restriction site，讓它與假設中的 replication origin 在環狀 plasmid 上幾乎相對。
- 如果 origin 位於這個位置，replication bubble 就會出現
- 實際結果
  - 圖 (b) 出現 rising arc，而且在接近末端時有一段 discontinuity。
- 這正是 caption 描述的現象：

> [!Tip]
> - a bubble-shaped RI that converts to a nearly linear Y as one of the replication forks passes a PvuI site.

- 因此這組結果也支持 ARS1 內存在 replication origin

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Locating_the_origin_of_replication_in_ARS1_1220.png)

### 結構分析
#### ARS1
- 四個區域共同構成 ARS1 的 functional organization。
- 其中要特別注意：
  - A element：是 ARS 保守序列（ACS，QTTTAYRRTTTQ）所在的核心區域，對 ARS1 功能非常重要。15 bp 長
  - B1 element：協助 ORC（Origin Recognition Complex）結合。
  - B2 element：與 DNA unwinding 及 MCM helicase loading 有關。
  - B3 element：可作為 transcription factor Abf1 的 binding site，影響 bending

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/linker_scanning_analysis_of_ARS1_1220.png)

#### 實驗開始
- 這個實驗想確認 α、ε、β 三個 subunits 之間的 physical interactions，特別是 α 和 β 是否能直接形成 complex
- 首先，三個蛋白質可以組成 αε core enzyme + β sliding clamp
- 其中 α 和 ε 組成 core enzyme，而 β 是負責 tethering polymerase to DNA 的 sliding clamp

> [!Tip]
> - 實驗原理：Gel filtration chromatography

- 利用蛋白質的 hydrodynamic size 分離：
  - 大型 protein complex：較不容易進入 beads 的孔洞，因此比較早 elute。
  - 小型 free protein：可以進入較多孔洞，因此比較晚 elute。
- 因此，如果兩個 subunits 結合形成 complex，它們就可能出現在相同的 fractions。
- 接著研究者收集不同 fractions，再用 SDS-PAGE 分析裡面有哪些蛋白質

##### (d) αβ
- 這組特別重要，因為研究者只混合 α 和 β，沒有加入 ε。
  - 結果：α 和 β 出現在相同的 fractions。
  - 這支持：α 和 β 可以直接形成 complex，不需要 ε 作為中介。
- 這也是這張圖標題強調的結果：

> [!Note]
> - The Pol III subunits α and β bind to each other.

##### (e) εβ
- 最後一組只混合 ε 和 β。
  - β 出現在較早的 fractions。
  - ε 出現在另一組較晚的 fractions。
- 兩者沒有明顯共同的 elution profile。
- 因此在這個實驗條件下，沒有觀察到穩定的 εβ complex

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_Pol_III_subunits_alpha_and_beta_bind_to_each_other_1220.png)

#### γ complex（gamma complex）
- 是 E. coli DNA polymerase III 的 clamp loader complex，主要工作是把 β sliding clamp 裝到 DNA 上

> [!Tip]
> - β clamp 是一個封閉的環，DNA 又是長長的雙股結構，怎麼讓 β clamp 套到 DNA 上
> - 答案就是 γ complex。

- 它利用 ATP 提供能量，暫時打開 β clamp，讓它可以被裝載到 primer-template junction
- 典型的 γ complex 組成為 三個 γ subunits，加上 δ、δ′、χ、ψ 各一個
- lagging strand 上每一個新的 Okazaki fragment 都需要新的 β clamp
- 因此 γ complex 必須不斷重複執行 clamp loading
- 這也是為什麼 clamp loader 對 lagging strand replication 特別重要

<iframe src="https://Jacklyn301.github.io/molecular_model/9OYI_Structure%20of%20the%20E.%20coli%20clamp%20loader%20DnaX-complex%20loading%20beta-clamp%20onto%2010-nt%20gapped%20DNA%20with%20open%20clamp%20and%20unsettled%20DNA.html" width="100%" height="600px"></iframe>

#### tau
> [!Tip]
> - τ（tau）和 γ（gamma）其實是同一個基因 dnaX 產生的兩種不同長度的蛋白質，但它們在 DNA replication machinery 裡負責的工作不完全相同

- 在 E. coli 中，dnaX gene 可以透過不同的翻譯產物產生：
  - τ subunit：較長的蛋白質。
  - γ subunit：較短的蛋白質，由 programmed ribosomal frameshifting 產生。
- γ 保留了 τ 的 N-terminal ATPase/clamp-loader 相關區域，但缺少 τ 的 C-terminal domains[^1]

[^1]: https://pmc.ncbi.nlm.nih.gov/articles/PMC6511741/

#### beta 循環
- 一旦跟alpha接上去後，beta clamp失去跟 gamma結合的能力，跟alpha走在一起
- 然而，當一個岡崎片段完成後，beta clamp又會滑回去複製叉附近找gamma complex，進行下一輪的複製

##### Step 1. Clamp loading
- DnaG 合成 RNA primer。
- γ complex（clamp loader）辨識 primer-template junction。
- 利用 ATP 打開 β clamp，將它裝載到 DNA 上。

##### Step 2. Polymerase binding
- DNA Pol III 的 α subunit 與 β clamp 結合。
- β clamp 像一個環，將 polymerase tether 在 DNA 上。

##### Step 3. Okazaki fragment synthesis
- α subunit 沿著 template 合成 DNA，直到完成這個 Okazaki fragment。

##### Step 4. Polymerase recycling
- 完成 fragment 後：
  - DNA Pol III 與舊 β clamp 分離。
  - Polymerase 被重新安排到下一個 RNA primer。
  - Clamp loader 為新的 primer-template junction 裝載另一個 β clamp。

##### Step 5. Repeat!
- 開始下一個 Okazaki fragment。

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_simultaneous_synthesis_of_both_DNA_strands_1220.png)

### The Termination Mechanism
> [!Tip]
> - 兩個 replication forks 從 oriC 出發，沿著環狀 chromosome 相反方向前進，最後要在哪裡停止？

- Replication 從 oriC 啟動後：
  - 一個 replication fork 順時針移動。
  - 另一個 replication fork 逆時針移動。
  - 兩個 forks 最終會在 chromosome 相對側的 termination region 相遇。
- 這個區域包含多個 Ter sites（termination sites），也被稱為Tus

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_termination_region_of_the_E.coli_genome_1220.png)

#### Catenanes
- 兩條 daughter chromosomes 明明已經複製完成，卻像兩個互相套住的環，無法分開。這種結構就叫 Catenanes（DNA 連環結構），兩個完整的 circular DNA molecules 在拓樸上互相連結。
- Topo IV 是 bacterial Type II topoisomerase。
- 它的工作原理是：
  - 1\. DNA cleavage：暫時切開其中一條 double-stranded DNA duplex 的兩條 strands
  - 2\. Strand passage：讓另一條完整的 DNA duplex 穿過這個暫時形成的缺口
  - 3\. DNA religation：重新接合被切開的 DNA
  - 4\. 重複這個過程，直到兩個 daughter chromosomes 分離。
- 這個過程需要 ATP
- 最重要的是：Topo IV 不會永久切斷 DNA，而是暫時切開，再重新接合


#### in eukaryote
- 所謂的端粒是以telomerase "直接" 加上去的，並非用半保留複製，就如同poly-A一樣，不需要模板.... 額，或是說，telomerase本身就有模板了XD
- telomerase主要負責合成G-rich的區域，這個區域沒有3-OH，他幫忙
- 那另外一股就是由DNA polymerase (RNA-primed) 補上
- G-rich sequence叫做: 

$$TTGGGG (repeat)$$

- telomerase的模板是RNA

#### Tetrahymena（四膜蟲）
- 研究 telomere 與 telomerase 歷史上非常重要的 model organism。
- 它是一種單細胞真核生物，屬於 Ciliophora（纖毛蟲門），具有纖毛，可以利用纖毛移動及攝食
- Tetrahymena 有兩種不同功能的 nucleus...
  - Macronucleus（大核）: 負責一般細胞活動與基因表現
  - Micronucleus（小核）: 負責生殖過程中的遺傳資訊傳遞
- 原本大型 chromosome 被切成很多小型 linear DNA molecules 之後，每個 DNA fragment 都會產生新的 chromosome ends。
- 而每個 linear DNA molecule 的末端都需要：
  - Telomeric DNA repeats
  - Telomere-binding proteins
  - Telomerase activity
- 因此 Tetrahymena 的 macronucleus 具有大量 telomeres。

> [!Note]
> - 這也是它成為 telomere research 經典 model organism 的原因之一

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Tetrahymena-pyriformis-Foissner-Grell-Kahl_1220.jpg)

##### 為什麼大核的 chromosome 會被切成很多片??
- 當 Tetrahymena 進行 sexual reproduction（conjugation）時，會產生新的 macronucleus。
- 這個過程中，新形成的大核會進行 genome rearrangement：
  - 1\. 原本 micronucleus 中的染色體 DNA 被複製
  - 2\. 大量不需要保留在大核的 DNA sequences 被移除
  - 3\. 染色體發生 fragmentation
  - 4\. DNA fragments 形成許多較小的 linear chromosomes
  - 5\. 這些 DNA molecules 被大量複製，供大核進行基因表現
- 所以課本說的 chromosome fragmentation，是一種受調控的 genome remodeling，而不是 DNA damage。


#### Telomere loop
- T-loop，端粒環，是線性染色體末端的一種特殊 DNA 結構
- 一般線性染色體的末端具有：
  - Double-stranded telomeric DNA：雙股端粒重複序列。
  - 3′ G-rich overhang：突出來的單股 DNA，通常富含 guanine。
- 在 T-loop 結構中：
  - 1\. 雙股 telomeric DNA 向內彎曲，形成一個 loop
  - 2\. 末端的 3′ overhang 向內侵入較前方的 double-stranded telomeric DNA。
  - 3\. 形成一個局部的 displacement loop，稱為 D-loop。
- 所以 T-loop 裡面其實包含一個 D-loop

##### 為什麼要形成這個 loop？
> [!Important]
> - 這是最重要的功能：保護 chromosome ends。

- 細胞具有 DNA damage response machinery，會辨識 DNA double-strand breaks（DSBs）。
- 問題是，正常 chromosome ends 本身就有自由的 DNA termini。
- 如果細胞把 telomeres 當成 DNA damage，就可能啟動：
  - ATM / ATR signaling
  - DNA damage response
  - Non-homologous end joining（NHEJ）
  - Chromosome end-to-end fusion
- 這些反應可能造成染色體融合與基因組不穩定。
- T-loop 可以將 chromosome end 隱藏起來，降低它被辨識成 DNA damage 的機會(有錯不給看反正不會怎樣 😗)

#### 結合的蛋白
##### TRF1
- TRF1：結合 double-stranded telomeric DNA
  - 結合 double-stranded telomeric DNA。
  - 辨識 telomeric repeat sequences。
  - 參與調節 telomere length。
  - 有助於 telomere structure 的組織與維持。
- 在人類，telomeric repeat 是 TTAGGG。

##### TRF2
- 同樣結合 double-stranded telomeric DNA，但它有一個非常重要的功能：
  - 促進 T-loop formation。
  - 保護 chromosome ends。
  - 抑制 ATM-mediated DNA damage response。
  - 避免 chromosome end-to-end fusion。

> [!Important]
> - suppressing inappropriate DNA damage signaling! :3

- SSB（Single-stranded DNA-binding protein） 是比較廣泛的名稱，指能結合 ssDNA 的蛋白質。
- 在 telomere 的情境中，特別要注意：
  - Telomere 有 G-rich 3′ single-stranded overhang。
  - 這段 ssDNA 需要受到保護。
  - SSB-like proteins 可以結合這段 ssDNA。
- 但這裡有一個物種差異：在人類，負責結合 telomeric ssDNA 的是 POT1，它屬於 Shelterin complex

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_shelterin-telomere_complex_1220.png)

---

## chapter 22
### Introduction of Recombination Mechanism
- Homologous recombination: 同源重組，高度相似的 DNA 序列，透過同源序列配對、交換 DNA
- Site-specific recombination: 位點特異性重組，特定短 DNA 序列，Recombination enzyme 在指定位置切接 DNA
- Transposition recombination，轉位重組，Transposable element 的末端序列或相關訊號，DNA 片段移動到新的位置
- Illegitimate recombination，非同源／非法重組，不需要長段同源序列，不依賴高度序列相似性，可能造成 DNA rearrangement

#### inter vs intra
- intermolecular crossover: 指的是兩個不同的 DNA molecules 之間發生 homologous recombination。
  - 兩條 homologous chromosomes 之間的 crossing-over。
  - 不同 DNA molecules 之間的 homologous exchange。
  - 某些 plasmids 之間的 recombination。
- intramolecular crossover: 指的是同一條 DNA molecule 上，兩個 homologous regions 之間發生 recombination。

##### A. Direct repeats（同方向）
- Before:

```text
─── A ───── X ───── A ───
```

- After:

```text

─── A ───   +       circular X
```

- 通常會造成中間片段的 deletion，並可能形成一個 circular DNA molecule。

##### B. Inverted repeats（反方向）
- Before:

```text
─── A → ───── X ───── ← A ───
```

- After:

```text
─── A → ─── reversed X ─── ← A ───
```

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Examples_of_recombination_1226.png)

> [!Tip]
> - 先配對
> - 然後斷掉兩個DNA各自一邊的 strand
> - 重新建立磷酸二酯鍵，接合它們
> - 然後對另外兩股也做同樣的事情

### different model
#### The Holliday Model
- 是 homologous recombination 裡非常重要的結構。你可以把它想成：兩個 homologous DNA duplex 發生 strand exchange 後，形成的四股 DNA 交叉連接點
  - **Step 1. Nick formation**: 兩個 homologous DNA molecules 的相對應位置發生單股切割（nicks）
  - **Step 2. Strand exchange**: 被切開的 DNA strands 與另一條 DNA 的互補 strands 配對，形成交叉連接
  - **Step 3. Branch migration**: Holliday junction 沿著 DNA 移動，使 heteroduplex DNA region 擴大或縮小
  - **Step 4. Resolution**: Holliday junction 被 resolvase 切割並重新連接，產生不同的 recombinant products

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/structure_of_Holliday_junction_1226.png)

#### The Meselson-Radding Model
- Meselson-Radding model 是另一個解釋 homologous recombination 如何發生的經典模型。它和 Holliday model 都會形成 Holliday junction，但兩者在最初的 DNA cleavage 和 strand exchange 步驟有明顯差異
- Meselson 和 Radding 提出的模型，採用不同的起始方式：**只有其中一條 DNA molecule 先發生 single-strand nick**
  - **Step 1. Single-strand nick**: 其中一條 homologous DNA duplex 發生 nick，產生可供 DNA synthesis 使用的 3′-OH end
  - **Step 2. DNA strand displacement**: DNA polymerase 從 3′-OH 開始延伸，同時使原本的另一條 strand 被置換出來
  - **Step 3. Strand invasion**: 被置換出來的 strand 參與與另一條 homologous DNA duplex 的配對，形成 heteroduplex DNA
  - **Step 4. Holliday junction formation**: 透過後續的 strand exchange 和 DNA ligation，形成 Holliday junction
  - **Step 5. Branch migration and resolution**: Holliday junction 可以移動，最後經過 resolution 產生 recombinant DNA

#### The RecBCD Pathway Overview
- RecBCD 是一個 ATP-dependent helicase-nuclease complex，負責處理 DNA double-strand break，並協助啟動 homologous recombination
- 會在 $\chi$ 序列上面切出單股斷裂，也就是說，當 RecBCD 遇到 Chi site 時，會發生功能轉換：
  - 改變 nuclease activity。
  - 降低對特定 DNA strand 的降解。
  - 促進產生 3′ single-stranded DNA tail
- RecBCD 會協助將 RecA 載入產生的 3′ ssDNA tail。
- RecA 接著：
  - 1\. 搜尋 homologous DNA sequence。
  - 2\. 進行 strand invasion。
  - 3\. 形成 D-loop。
  - 4\. 啟動後續 homologous recombination。
- 這樣 DNA 就可以利用 homologous DNA 作為 template 進行修復

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/The_RecBCD_pathway_of_homologous_recombination_1226.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/6SJB_Cryo-EM%20structure%20of%20the%20RecBCD%20Chi%20recognised%20complex.html" width="100%" height="600px"></iframe>

#### migration
##### 1. RuvA：辨識並固定 Holliday junction
- RuvA 是 Holliday junction recognition protein。
- 它主要負責：
  - Recognizes Holliday junction。
  - 結合四臂 DNA junction 的中心區域。
  - 將 DNA strands 組織在適合 branch migration 的構型。
  - 招募並協助 RuvB 定位。
- 可以把 RuvA 想成 junction organizer。
- 它不是主要負責消耗 ATP、推動 DNA 的 motor

##### 2. RuvB：ATP-dependent branch migration motor
- RuvB 是 ATP-dependent DNA helicase/motor。
- 它會在 Holliday junction 的兩側組裝成 ATPase ring，與 DNA 互動。
- 主要功能：
  - 1\. Binding and hydrolysis of ATP
  - 2\. 利用 ATP hydrolysis 提供能量
  - 3\. 推動 DNA duplex through the RuvB motor
  - 4\. 使 Holliday junction 沿著 DNA 移動

> [!Note]
> - **這個過程就是 branch migration** 🐱

<iframe src="https://Jacklyn301.github.io/2_molecular_model/7X7Q_CryoEM%20structure%20of%20RuvA-RuvB-Holliday%20junction%20complex.html" width="100%" height="600px"></iframe>

#### SSB protein
- SSB 和 RecA 都需要與 ssDNA 互動，所以它們必須協調 loading。
- 在 E. coli 中：
  - RecBCD 可以協助 RecA loading。
  - RecFOR pathway 可以協助 RecA 取代 ssDNA 上的 SSB。
  - RecO、RecR 等 mediator proteins 可以協助 RecA 在 SSB-coated ssDNA 上形成 filament
- 也就是說，SSB 不是單純把 DNA 封死，而是保護 ssDNA，同時需要讓 RecA 能夠接手

#### RecA
> [!Tip]
> - SSB負責保護ssDNA，RecA負責**找出同源序列在哪裡，並且對齊**

- RecA 會沿著 single-stranded DNA polymerize，形成 RecA-ssDNA nucleoprotein filament
- 接下來 RecA-ssDNA filament 會與 double-stranded DNA 接觸，嘗試辨識其中是否存在 homologous sequence
- 其中辨識的最低限度**大概是約30~150bp左右**
- 找到 homologous sequence 之後，RecA 會促進 incoming ssDNA 與目標 dsDNA 的其中一條 strand 配對
- 原本的另一條 strand 被排開
- 這會形成：

$$D-loop\ (Displacement loop)$$

- 也就是：
  - Incoming ssDNA 與 homologous strand 配對。
  - 原本的 complementary strand 被 displacement。
  - 形成三股 DNA 相關的結構

> [!Tip]
> - 記得，RecA需要ATP把自己從單股上分開來

<iframe src="https://Jacklyn301.github.io/2_molecular_model/7JY7_Structure%20of%20a%2012%20base%20pair%20RecA-D%20loop%20complex.html" width="100%" height="600px"></iframe>

#### RecBCD protein: a closer look
##### ATPase activity
- RecB 和 RecD 都具有 ATPase activity。

$$ATP + H_2O \rightarrow ADP + P_i$$

- ATP hydrolysis 提供能量，讓 RecBCD 能夠沿著 DNA 移動並進行 unwinding

##### Nuclease activity
- RecBCD 同時具有 nuclease activity，可以切割被 unwound 的 DNA strands。
- 不過這個活性主要與 RecB subunit 的 nuclease domain 有關。
- 當 RecBCD 遇到 $\chi$ sequence：

$$5'-GCTGGTGG-3'$$


- 它會改變 nuclease activity：
  - 對其中一條 DNA strand 的降解受到抑制。
  - 促進產生 3′ ssDNA tail。
  - 有利於後續 RecA loading

##### DNA helicase
- RecBCD 是一個 bipolar helicase complex。
  - RecB 沿著一條 DNA strand 移動。
  - RecD 沿著另一條 DNA strand 移動。
  - 兩者協同使 double-stranded DNA unwinding

#### 實驗開始
- Ponticelli et al. (1985), Cell，研究主題是：**Chi-dependent DNA strand cleavage by recBC enzyme.**
- 它不是單純測試 RecBCD 能不能解旋 DNA，而是設計了一個 nicking assay，直接觀察 RecBCD 是否會在 Chi site 附近切割 DNA
- 研究者準備了一段約 1.58 kb 的 DNA fragment：
  - 一組 DNA 含有 Chi site（Chi +）。
  - 另一組 DNA 不含 Chi site（Chi −）。
  - Chi site 距離 DdeI restriction end 約 80 bp。
  - 研究者在 DdeI end 的 3′ 端加上 radioactive $^{32}P$ label

> [!Tip]
> - 如果 RecBCD 在 Chi site 附近 nick DNA，距離標記端約 80 bp 的那一小段 DNA 就會被釋放出來

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/chi-specific_nicking_of_DNA_by_RecBCD_1226.png)

#### Kowalczykowski
- 他做的實驗不太一樣，是看出 joint 形成的速度多快 (跑電泳，看看joint的DNA的比例)
  - 紅色: RecA + RecBCD + SSB，快速形成 joint molecules
  - 藍色: RecA + SSB，沒有 RecBCD，其中一條 DNA heat-denatured，仍然快速形成 joint molecules
  - 綠色: 除 RecA 外的所有成分先混合，最後才加入 RecA，Joint formation 較慢

> [!Important]
> - 藍色線條是怎麼一回事?? 🤔

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/RecBCD-dependence_of_strand_exchange_between_two_duplex_DNAs--Kowalczykowski_and_coworkers_1226.png)

- 先想 RecBCD 原本負責什麼：
  - Unwind double-stranded DNA。
  - Process DNA ends。
  - 產生可供 RecA 使用的 ssDNA。
- 但是研究者在藍色組中，直接將其中一條 DNA heat-denature
- Heat denaturation 會破壞 DNA strands 之間的 hydrogen bonding，使兩條 strands 分離。
- 因此，研究者等於繞過了 RecBCD 原本提供的一部分功能：**不需要 RecBCD 先幫忙 unwinding，就已經有 ssDNA 可以提供給 RecA**
- 接下來 RecA 就能促進 homologous pairing 和 strand exchange。
- 這就是藍線能夠上升的原因

#### 蛋白質-核酸交互作用
- RuvB要有RuvA才可以接上去，兩的都不接普通的DS，RuvA直接跟holliday junction有交互作用
- 可以看到，只有加入RuvB的情況下，只出現junction條紋，代表單純RuvB，無法和junction有交互作用

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/detecting_a_RuvA%E2%80%93RuvB%E2%80%93Holliday_junction_complex--Parsons_and_West_1226.png)

#### RuvC protein
> [!Tip]
> - 簡單，RuvC負責把Junction剪掉 :3 

- RuvC結合在junction上面，並且把它們變成DS
- 所以可以看到下圖，隨著加入的RuvC越多，DS (dna duplex) 就越多

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/RuvC_can_resolve_a_synthetic_Holliday_junction_1226.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/6S16_T.%20thermophilus%20RuvC%20in%20complex%20with%20Holliday%20junction%20substrate.html" width="100%" height="600px"></iframe>

> [!Note]
> - RuvAB 和 RuvC **不只是各自處理 Holliday junction**，它們在功能上也有協調，並且有研究支持兩者之間存在 protein-protein interaction
> - **三個會一起工作，並且遷移到正確的地方並cut**

#### RuvA結合，RuvB遷移，RuvC切開，那切哪裡?
- RuvC 不會隨機切四條 DNA strands，而是辨識 Holliday junction 的中心結構，選擇其中一組相對的 strands 進行 cleavage
- 更精確地說，常見的 consensus cleavage site 是：

$$5'-(A/T)TT \downarrow (G/C)-3'$$

### Homologous Recombination in Eukaryotes
- 減數分裂多數時候跟著互換一起
- 這個機制跟homologous recombination 非常相似
- 最常用來研究真核減數分裂的模式生物就是酵母菌
- 不過互換起始的方式不同於細菌

#### DSB 出現了
- 細菌的recombination會先產生nick，但是人類就是DSB了
- 但是 ! **DSB一樣可以產生holliday junction，只是兩個holliday junction**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_meiotic_recombination_in_yeast_1226.png)

### 實驗開始
> [!Tip]
> - Yeast cells 在 recombination initiation site 被誘導後，DNA 是否真的發生 double-strand break (DSB)

- 研究者使用一個 plasmid，裡面插入約 15 kb 的 yeast DNA。這段 DNA 含有 recombination initiation site
  - Yellow: 15-kb yeast DNA insert
  - Red: CEN4
  - Blue: ARS1
  - Green: TRP1、URA3 等 plasmid loci
  - L、R: Southern blot probes 的位置
- 研究者將 plasmid-bearing yeast cells 進行 induction，並在不同時間收集 DNA
- linear monomer: 一個 plasmid 發生 DSB 後形成的線性 DNA

> [!Important]
> - **4 小時左右出現 Linear monomers !**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/detecting_a_double-stranded_DNA_break_in_a_plasmid_bearing_a_recombination_initiation_site_1226.png)

#### Isolation of DSB-associated protein in mutant yeasts
> [!Tip]
> - 造成 DSB 的 Spo11，是否真的與被切開的 DNA ends 保持連結？
> - 核心背景：在 yeast meiosis 中，**Spo11 是負責製造 DSB 的 protein**。它的作用方式很特別，並不是切完 DNA 就立刻離開，而是會與 DNA ends 形成 covalent linkage

- 在正常情況下：
  - 1\. Spo11 製造 DSB
  - 2\. Spo11 covalently attached to 5′ DNA ends
  - 3\. MRX complex 參與移除 Spo11
  - 4\. DNA ends 進行 resection
  - 5\. 產生 3′ ssDNA tails，進入 homologous recombination
- 但是在 rad50S mutant 中，DSB processing 出現缺陷。
- 結果：
  - DSB 仍然可以形成。
  - DSB 後續處理受到阻礙。
  - DSB 無法正常進入後續 repair pathway。
  - 因此 DSB intermediates 大量累積。

> [!Important]
> - 關鍵: rad50S 是一種特定的 Rad50 mutant allele，不是直接把整個 RAD50 gene 刪除

##### spo11-Δ mutant：DSB 根本沒有被啟動
- 這個就比較直接了。
- Spo11 是 meiotic DSB initiator。如果把 SPO11 gene deletion，就沒有正常的 Spo11-mediated DSB initiation

#### Model for the participation of Spo11
- 在 meiosis 中，酵母利用 Spo11 主動製造 double-strand breaks
- Spo11 是 topoisomerase VI-related protein，利用 active-site tyrosine 攻擊 DNA phosphodiester backbone。結果：
  - DNA 兩條 strands 都被切開。
  - 每一個 DNA end 的 5′ 端都會與 Spo11 形成 covalent linkage。
  - 產生 Spo11-bound DSB
- 接下來要解決一個問題：

> [!Tip]
> - Spo11 還黏在 DNA 的 5′ ends 上，DNA 要怎麼進行 homologous recombination？

- 酵母會利用：
  - Mre11
  - Rad50
  - Xrs2
- 這三個蛋白組成 MRX complex，另外還有 Sae2，協助 DSB end processing
- 這一段切下來後的短的核甘酸大概是12-37 nt長

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_the_participation_of_Spo11_in_DSB_formation_1226.png)

#### DSB End Resection
- Spo11 造成 DSB，接著 **MRX complex (Mre11-Rad50-Xrs2)** 和 Sae2 協助移除 Spo11
- resection: MRX complex 不只是移除 Spo11，也參與 early end resection。
Mre11 具有兩種 nuclease activities：
  - **Endonuclease**: 內部切割 DNA，在 Spo11 attachment site 附近切割
  - **3′ → 5′ exonuclease**: 從 DNA end 往內降解，具有 DNA end processing 功能
- 它會在被 Spo11 連接的 5′ strand 附近切開，讓 Spo11-linked oligonucleotide 得以釋放
- 接著，Mre11-associated processing 與其他 nuclease machinery 協同，產生 resected DNA ends
- 3′ ssDNA 會先被特定的 DNA-binding proteins 結合，之後 recombinase 取代或重新組織這些蛋白，形成 invasion-competent filament。

> [!Note]
> - **最後結合時，形成兩個holliday conjunction**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_DSB_end_resection_prior_to_release_of_Spo11-oligonucleotides_1226.png)

### Gene Conversion
- Gene conversion（基因轉換）是 homologous recombination 過程中，兩條 homologous DNA 原本不相同的 allele，最後其中一方的序列被修正成另一方的序列的現象
- 原本：
  - Homolog A：allele A
  - Homolog B：allele a
- 經過 recombination-associated repair，兩者可能變成：
  - Homolog A：A
  - Homolog B：A
- 這就是 gene conversion。

> [!Important]
> - 注意：這不是兩條 chromosome 互相交換整段 DNA，而是**其中一條的 sequence information 被修正**
> - 當然，**這種現象也可能發生在非allele的基因上面 !!**

#### heteroduplex

- 它通常與 heteroduplex DNA formation 和 mismatch repair 有關。
- 例如在 meiotic recombination 中：
  - Step 1. Strand invasion: Rad51 / Dmc1 促進一條 3′ ssDNA 侵入 homologous duplex
  - Step 2. Heteroduplex formation: 兩條來自不同 homologous chromosomes 的 DNA strands 配對。
- 假設兩個 homologues 在某個位置有 **SNP: 1A, 2G**，當它們形成 heteroduplex 時，可能產生 **mismatch (A跟G不可以match)**
- 細胞的 mismatch repair machinery 辨識並修復這個 mismatch，例如把1A變成1C
- 結果其中一條 DNA 的序列資訊**被轉換成另一條的資訊**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_gene_conversion_in_sporulating_Neurospora_1226.png)

#### Gene Conversion Without Mismatch Repair
##### invading strand 的部分 DNA 被移除（resection）
- 這裡有個需要注意的地方：它不是說 Rad51/Dmc1 把整條 invading strand 拆掉，而是局部 DNA sequence 被移除或加工。
- 這會讓後續 DNA synthesis 有機會重新複製一段 donor DNA 上的 sequence information

##### DNA repair synthesis
- 原本 donor 和 recipient 有不同的 sequence，但 repair synthesis 使 recipient 複製 donor 的資訊

##### Branch migration and resolution
- 在 recombination intermediate 中，會有四條 DNA strands 參與：
  - 兩條來自 donor DNA。
  - 兩條來自 recipient DNA。
- Branch migration 會改變 heteroduplex region 的範圍，也就是改變 strands 互相配對的位置
- Resolution 則會切開 Holliday junction，讓 DNA molecules 分離
- 但這兩個過程本身不會把 DNA sequence information 重新複製或交換。

> [!Tip]
> ##### 換句話說：
> - DNA synthesis：可以改變 DNA sequence information。
> - Branch migration：改變 DNA strands 的配對關係。
> - Resolution：決定 DNA molecules 最後如何分離。
