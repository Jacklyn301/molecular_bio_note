---
title: molecular_bio_3rd_exam-1

---

# molecular bio--懶人版...吧? 🙂
## chapter 17
### prokaryote
#### tRNA charging
- tRNA charging 需要耗能，產生的是焦磷酸鹽 ppi

$$AA + ATP + tRNA\xrightarrow{aa-tRNA\ synthetase}AMP+Ppi$$

- 細菌至少要20種synthetases (廢話)
- 起始因子會幫忙結合兩個核糖體單元

$$30S + 50S\xrightarrow{initiation\ factors}70S$$

- ATP 先帶著胺基酸，形成COOP鍵結，釋放焦磷酸鹽，又稱為aminoacyl-AMP
- 然後aminoacyl-AMP 跟 tRNA 交換AA，完成

> [!Tip]
> - 所以第一個接觸amino acid 的人其實是ATP (或是AMP) 才對

#### ribosome
- large: 共有34個protein，L1~L34，有23S 跟 5S rRNA
- small: 共有21個蛋白質，1S~21S，裡面有16S rRNA

#### 實驗介紹

- 透過養殖時利用重元素 (包含氮原子、碳原子、氫原子) 來養，之後轉移到輕元素
- 結果發現原本0 Generation時，應該是86S 的ribisome，在幾代之後，產生78S的ribosome，也就是中間體ribosome

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/experimental_plan_to_demonstrate_ribosomal_subunit_exchange--Meselson_and_colleagues_1215.png)

> [!Note]
> - 這代表次單元可以交換

- 如果去做梯度離心，看到的fraction的，有**86S (H+H)、78S(H+L)、70S (L+L)** 三種峰值

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/demonstration_of_ribosomal_subunit_exchange--Meselson_and_coworkers_1215.png)

#### initiation factor
- 透過離子洗出了影響ribosome結合的蛋白質
  - 鹽濃度較低時會產生IF-1跟 IF-2
  - 較高時洗出IF-3
- 而且IF-3洗出時，70S的ribosome 大幅下降
- 同時，次單元 (50S、30S) 比例大幅上升

> [!Tip]
> Q: 難道 IF-3 是主角?? 🤔
> A: 原來，IF-1促進解離，**IF-3促進結合的穩固**，速率限制步驟是IL-1

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/role_of_IF-3_and_IF-1_in_ribosome_dissociation_1215.png)

#### Formation of the 30S initiation complex
- 原核生物的甲硫胺酸是有被修飾過的 (加上甲醯基)，也就是 **N-formyl-methionyl-tRNA**
- 不過這個甲醯基通常之後會被去除
- tRNA 泳動的速度不同，因此可以分離出來。例如: 
  - $tRNA^{Met}_m$ : AUG
  - $tRNA^{Met}_f$ : AUG (>90%), GUG, UUG

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/discovery_of_N-formyl-methionine--Lipmann_and_colleagues_1215.png)

#### mRNA的二級結構
> [!Tip]
> - **RNA 摺疊形成的 stem-loop，可以控制 ribosome 能不能接觸到特定的 translation initiation site**

- 這是噬菌體 RNA 的局部 secondary structure 示意。你可以看到不同的 hairpin structures，旁邊標示了幾個重要位置：
  - **Coat initiation**：coat protein gene 的 translation initiation site。
  - **Coat stop**：coat protein gene 的 stop codon。
  - **Replicase initiation**：replicase gene 的 translation initiation site。
  - **A protein stop**：A protein gene 的終止位置。
- 這些位置在 RNA 上彼此靠近，因此 RNA 的局部摺疊可能同時影響不同基因的翻譯

##### 上方狀態：Start codon 被埋住
- RNA 摺疊成特定結構，replicase initiation site 被藏在 RNA 的結構中。
- 這時 ribosome 不容易接近該位置，因此 replicase translation 受到抑制。

##### 下方狀態：Start codon 暴露
- 當 RNA 的結構發生重新排列，原本被埋住的 GUA 變得可以接近。
- 這時 ribosome 就有機會辨識 initiation region，啟動 replicase translation。
- 這種利用 RNA conformation 改變來控制 translation 的方式，可以稱為 **RNA structural switch**

> [!Tip]
> - MS2 phage RNA 結構:  先做前面，慢慢打開，然後再做後面

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/potential_secondary_structure_in_MS2_phage_RNA_and_its_effect_on_translation_1215.png)

#### S-D sequence
- AUG 前端有 shine-dalgarno sequence (S-D sequence)

$$5'-AGGAGGU-3'$$

- match 小次單元 16S rRNA 的序列
- 如果少了序列其中四個核甘酸，會失去可以轉譯的功能

#### 如何知道tRNA可以bind的?
- 氮纖維素膜可以讓小分子 (無結合在ribosome的分子) 通過
- 因此，保留於ribisome的labeled aa，就會在膜上面

> [!Note]
> - IF-3 促進**核糖體+mRNA**
> - IF-2 促進**核糖體+tRNA**
> - IF-1 = 輔助因子??

#### IF-2 (也就是tRNA結合上去)，要用到GTP嗎?
- 無論是可以水解的GTP，還是無法水解的GDPCP，都可以促進該過程的發生
- 但是，GTP 只有在同時加入 IF-2 跟 50S 的時候才會水解
- 在無法水解時 (GDPCP)，IF-2無法脫離結合好的核糖體


<iframe src="https://Jacklyn301.github.io/2_molecular_model/4B48_Bacterial%20translation%20initiation%20factor%20IF2%20(1-363)%2C%20complex%20with%20GTP.html" width="100%" height="600px"></iframe>

> [!Important]
> - **水解GTP對於IF-2的脫離是必須的**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/summary_of_bacterial_translation_initiation_1215.png)


### Eukaryotic
#### 第一個AUG
- 通常起始密碼子 AUG 周圍的長相是這樣: 

$$5’-ACCAUGG-3’$$

- 這也被稱為 **Kozak Sequence**
- 不過，即使 ribosome 遇到 AUG，也不代表它一定會在那裡起始。若該 AUG 周圍的 context 不理想，部分 ribosome 可能繼續往下游掃描
- 還有，如果上游產生的序列**過早就終止**，核糖體依然能繼續掃描

#### AUG附近的二級結構
- 下圖中，loop不可以離 cap 太近 (eIFs接不上去)，但是loop也不可以太堅固 (自由能太低，太穩定)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/effect_of_secondary_structure_in_an_mRNA_leader_on_translation_efficiency--experiment_made_by_Kozak_1215.png)

#### 實驗開始
- 原本 yeast initiator tRNA 的 anticodon 是：

$$3'-UAC-5'$$

- 它可以與 mRNA 上的 AUG 配對。
- 研究者將 anticodon 改成：

$$3'-UCC-5'$$

- 因此，這個突變 tRNA 可以辨識：

$$5'-AGG-3'$$

- 可以看到：
  - 前面幾組沒有明顯生長。
  - 最後一組（UCC + AGG）出現明顯的 colony growth。

> [!Tip]
> - 這代表只有當 initiator tRNA 的 anticodon 與 his4 gene 的起始密碼子相匹配時，才能有效啟動 His4 蛋白質的合成

#### eIF功能
- eIF-2: 把起始AA結合到核糖體上面，同時需要GTP的作用
- eIF-2B: 幫助GTP水解，活化eIF-2
- eIF-4: cap的結合蛋白，由 eIF-4E, eIF-4A, and eIF-4G 組成
- eIF-5: 促進兩個單元結合
- eIF-6: 避免大次單元和未配對的小次單元結合

> [!Tip]
> - 60S: 大次單元
> - 48S: 配對並改造過的小次單元
> - 40S: 未配對的小次單元

#### 實驗中可看到: 
- 加入cap的competitor，24kd 蛋白消失
- 加入GDP competitor，50kd 蛋白消失
  - 24kd: cap-binding protein
  - 50kd: GDP-binding protein

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/identifying_a_cap-binding_protein_by_chemical_crosslinking_experiment_made_by_Sonenberg_and_colleagues_1215.png)

> [!Important]
> - cap-binding protein 可以促進有帽子的mRNA去轉譯，但是對沒有帽子的mRNA無效果

#### 介紹下呵呵
- **elF-4E**: cap-binding protein
- **elF-4A**: RNA 解旋酶
- **eIF-4G**: 接在poly-A binding protein 跟 eIF-4E 之間，喔還有，接在eIF-3，也就是那個接著小次單元的蛋白質
- eIF-4B + eIF-4A + ATP水解 = 幫助糾結成一團的mRNA 解旋


<iframe src="https://Jacklyn301.github.io/molecular_model/5T46_Crystal%20structure%20of%20the%20human%20eIF4E-eIF4G%20complex.html" width="100%" height="600px"></iframe>


<iframe src="https://Jacklyn301.github.io/2_molecular_model/2VSO_Crystal%20Structure%20of%20a%20Translation%20Initiation%20Complex.html" width="100%" height="600px"></iframe>

> [!Tip]
> - 實驗中可以發現，當三個東西存在時: eIF-4A 越多，解旋的RNA越多，雙股的RNA越少
> - eIF4B requires ATP

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/adapter_role_of_eIF4G_in_recruiting_the_40S_ribosomal_particle_in_four_different_situations_1215.png)


#### 足印分析

- 研究者想回答：真核生物的 translation initiation complex 是否真的會沿著 mRNA scanning，最後停在 AUG 附近
   - 先想像一條 mRNA：
   - 5′ 端有 cap。
   - 中間有 AUG。
   - 研究者在 RNA 的下游加入一段 DNA primer。
   - 利用 reverse transcriptase（逆轉錄酶）從 primer 開始合成 DNA。
- 如果沒有 ribosome 結合，reverse transcriptase 可以沿著 RNA 往前走。
- 但如果 ribosome 或其他大型複合體停在 RNA 上，reverse transcriptase 會受到阻擋，無法繼續延伸
- 因此會產生一段較短的 DNA product
- 這個被阻擋的位置就形成了所謂的 toeprint
- 下圖展現了 eIF-1 and eIF-1A 對穩定 scanning complex 形成的影響

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/principle_of_toeprint_assay_1215.png)

#### 結果如下: eIF-1 and eIF-1A
- 下面標示兩種主要產物：
  - Complex I，+21 至 +24，初始、不穩定的 40S–mRNA complex
  - Complex II，+15 至 +17，另一種較穩定的 40S–mRNA complex
- 然後作者開始...
  - 4\. 再加入 50–70% A.S. fraction，出現強烈 Complex II
  - 5\. 再加入 eIF-1，Complex I 與較弱的 Complex II
  - 6\. 再加入 eIF-1A，主要出現 Complex I
  - 7\. 同時加入 eIF-1、eIF-1A，強烈 Complex II
  - 8\. eIF-1、eIF-1A 延遲 5 分鐘加入，出現 Complex II

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/results_of_toeprint_assay--Pestova_and_colleagues_1215.png)

### control of life-span of mRNA
- 細菌的mRNA壽命短，因此通常沒有甚麼轉譯的調控
- 除了剛剛說的，mRNA的二級結構可以阻擋，或是核糖體蛋白 (例如 L1 跟 L11) 做的負回饋調控

#### aptamer
- Shine-Dalgarno (SD) sequence 的可接近性（accessibility）如何控制 bacterial translation initiation
- aptamer 是一種小型 RNA
- 當TPP很多時，他會結合在aptamer，導致原本mRNA的構象變化
- 這種二級結構產生的話，SD就會被蓋住
  - Weak translation: SD 被 RNA secondary structure 包住，30S subunit 不容易接近
  - Strong translation: SD 暴露出來，30S subunit 可以辨識並結合

##### 也就是說...
- TPP 濃度低，Gene expression ON
  - Aptamer 沒有結合 TPP。
  - RNA 採取另一種構形。
  - SD sequence 保持暴露
  - 30S ribosome 可以結合。
  - 翻譯 thiamine biosynthesis enzyme。
- TPP 濃度高，Gene expression OFF
  - TPP 結合 aptamer。
  - RNA 發生 conformational change。
  - SD sequence 被 stem-loop 遮蔽。
  - 30S ribosome 無法有效結合。
  - Thiamine biosynthesis enzyme 減少。

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_activation_of_rpoS_mRNA_translation_by_an_sRNA_1215.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/5KPY_Structure%20of%20a%205-hydroxytryptophan%20aptamer.html" width="100%" height="600px"></iframe>

#### ribisome 的負回饋
- ribosomal protein 不只負責組裝 ribosome，當它自己製造得太多時，還會反過來抑制自身 mRNA 的翻譯
- 當 ribosomal protein 過量時：
  - 1\. Free L1 或 L11 增加
  - 2\. 它們結合自身 mRNA 上的 regulatory region，形成stem-loop
  - 3\. 影響 ribosome 對 mRNA 的辨識或 translation initiation
  - 4\. 自身蛋白質的合成下降


![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/L1_bind_to_its_stem-loop_near_initiation_codon_for_the_L1_cistron_1215.png)

#### eIF-2
- eIF-2 有三個 subunits：
  - $\alpha$
  - $\beta$
  - $\gamma$
- 其中 $\alpha$ subunit 被 phosphorylation 後，會抑制 eIF-2B 的功能。
- 還記得 eIF-2B 嗎？它是 guanine nucleotide exchange factor（GEF），負責將 eIF-2 上的 GDP 換成 GTP
- 當 eIF-2 $\alpha$ 被 phosphorylated：
  - 1\. Phosphorylated eIF-2 會與 eIF-2B 形成緊密結合。
  - 2\. 抑制 eIF-2B 的 nucleotide exchange activity (下不來)

> [!Tip]
> - 結果就是eIF2B一直下不來 🙂

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/repression_of_translation_by_phosphorylation_of_eIF2-alpha_1215.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/6I3M_eIF2B-eIF2%20complex%2C%20phosphorylated%20on%20eIF2%20alpha%20serine%2052.html" width="100%" height="600px"></iframe>

#### eIF-4E-binding protein（4E-BP）是什麼？
- 4E-BP 是可以結合 eIF-4E 的 regulatory protein。它的作用是控制 eIF-4E 能不能加入 eIF-4F complex

##### A. 4E-BP (也就是此處的PHAS-1) 未磷酸化，Translation ↓
- 4E-BP 結合 eIF-4E。
- 阻止 eIF-4E 與 eIF-4G 結合。
- eIF-4F complex 無法正常形成。
- Cap-dependent translation 下降。

##### B. 4E-BP 被磷酸化，Translation ↑
- Phosphorylated 4E-BP 對 eIF-4E 的結合能力降低。
- eIF-4E 得以與 eIF-4G 結合。
- eIF-4F complex 形成。
- Cap-dependent translation 增加。
  - 這裡常常會考到 mTORC1 pathway：

$$mTORC1 \rightarrow 4E\text{-}BP\ phosphorylation$$


- 因此 mTORC1 活化通常會促進 cap-dependent translation

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_molecular_model/main/stimulation_of_translation_by_phosphorylation_of_PHAS-I_1215.png)

<iframe src="https://Jacklyn301.github.io/2_molecular_model/3HXG_Crystal%20structure%20of%20Schistsome%20eIF4E%20complexed%20with%20m7GpppA%20and%204E-BP.html" width="100%" height="600px"></iframe>

#### post-transcription
- 某些 RNA-binding proteins（RBPs）會結合特定 mRNA 的 UTR，改變它的 translation efficiency

##### ferritin
- 關鍵角色有兩個：
  - IRE (Iron Response Element)：位於 ferritin mRNA 的 5′ UTR，是一段特殊的 RNA secondary structure。
  - IRP (Iron Regulatory Protein)：能辨識並結合 IRE 的 RNA-binding protein。
- 細胞缺鐵：Translation OFF
  - 1\. IRP 結合 ferritin mRNA 5′ UTR 的 IRE
  - 2\. IRP 阻礙 translation initiation complex 的有效形成
  - 3\. Ribosome 不容易啟動翻譯
  - 4\. Ferritin protein synthesis 下降
- 當細胞鐵充足：Translation ON
  - 1\. Iron availability 增加
  - 2\. IRP 不再有效結合 ferritin mRNA 上的 IRE
  - 3\. 5′ UTR 的 IRE 不再阻礙 ribosome recruitment
  - 4\. Translation initiation 可以進行
  - 5\. Ferritin synthesis 增加，儲存多餘的 iron
  
> [!Note]
> - 所以，**在IRE上面動手腳，會使轉譯調節失去對鐵的反應能力** 🐱

---

##  chapter 18
#### 轉譯有方向
- 研究者讓正在合成 hemoglobin 的細胞短暫接觸 radioactive amino acid（圖中是 $^3H$  標記）
- 接著在不同時間點取樣，分析 globin chain 被切割後，不同 peptide fragments 裡面有多少放射性標記。
- 圖上的資訊：
  - Y-axis：Relative amount of \(^3H\)，各 peptide 中的放射性標記量。
  - X-axis：Peptide number，代表不同的 peptide fragments。
  - 不同顏色：標記時間不同
- $\alpha$ -globin：
  - 4 min（紅色）：右側 peptide 的放射性訊號比較高，左側幾乎沒有。
  - 7、8、16 min：標記逐漸出現在更多 peptide fragments。
  - 60 min：各個 peptide 的標記量趨於接近。
$\beta$ -globin 也有類似趨勢：
  - 4 min：標記主要出現在右側。
  - 7 min：訊號逐漸向左側擴展。
  - 60 min：分布趨於均勻

> [!Tip]
> - 這表示新加入的 radioactive amino acids，最初集中在 polypeptide chain 的特定一端，之後才逐漸分布到整條蛋白質的不同位置 🐱

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/determining_the_direction_of_translation_1217.png)

#### 搖擺效應
- AAA 跟 AAG 都可以 bind，只是AAA biind的更好 (lysine)
- 而如果是AGA 或是 GAA，則不會bind: 
- 這就是 **wobble-effect**

![image alt](https://raw.githubusercontent.com/Jacklyn301/image_bank/main/codon-chart-of-amino-acid_0605.jpeg)

- 大部分的解法通常都是W-C那一套
- 但有些就不是，這就是為甚麼搖擺效應存在
- 例如 G-U 或是 I-A

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/standard-W-C_base_pair_and_Wobble_base_pairs_1217.png)

> [!Tip]
> - 從細菌到人類，**基本密碼都相同，這可能可以反映 "LUCA" 的觀點**
> - 當然，一些原生動物或是粒線體呈現出 non-universal 的特性
> - 通常是在 stop codon、 Arg、Leu 上面出現區別 🐱

### The Elongation Mechanism
- 核心其實只有三件事：
  - 1\. A-site recruitment：把新的 aminoacyl-tRNA 送進 A site
  - 2\. Peptide bond formation：把新 amino acid 接到 growing polypeptide chain
  - 3\. Translocation：ribosome 往 mRNA 的下一個 codon 移動

#### EF-Tu
- 新的 aminoacyl-tRNA 必須進入 ribosome 的 A site。
- 在細菌中，這個工作由 EF-Tu（Elongation Factor Tu） 負責。
- EF-Tu 會與 GTP 和 aminoacyl-tRNA 結合，形成 ternary complex：**EF-Tu-GTP-aminoacyl-tRNA**
- 過程：
  - 1\. EF-Tu-GTP 攜帶 aminoacyl-tRNA。
  - 2\. 將它送到 ribosome 的 A site。
  - 3\. 如果 codon–anticodon pairing 正確，會促進 GTP hydrolysis。
  - 4\. EF-Tu-GDP 離開，aminoacyl-tRNA 完成 accommodation，進入 A site。

> [!Tip]
> - 總之就是讓 tRNA 接上 codon 😗

<iframe src="https://Jacklyn301.github.io/2_molecular_model/1B23_E.%20coli%20cysteinyl-tRNA%20and%20T.%20aquaticus%20elongation%20factor%20EF-TU-GTP%20ternary%20complex.html" width="100%" height="600px"></iframe>

- EF-Tu 會與 GTP 和 aminoacyl-tRNA 結合，形成 ternary complex：**EF-Tu-GTP-aa-tRNA**
- 它的任務是將 aminoacyl-tRNA 帶到 ribosomal A site。
  - 這時候 GTP 是以 GTP-bound state 存在，尚未水解

> [!Warning]
> - 不要把 GTP binding 和 GTP hydrolysis 當成同一件事 !!
> - **GTP binding**：讓 EF-Tu 採取適合攜帶 tRNA 的構形
> - **GTP hydrolysis**：在正確 codon recognition 後，促進 EF-Tu 的構形轉換與離開
>   - GTP: 可以帶著走
>   - GTP-hydrolysis: 停車停到正確位置 🌚

#### 補充: EF-Ts
- **EF-Ts是幫忙重新給EF-Tu充電好**
- 也就是 regenerates an EF-Tu-GTP

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/effects_of_EF-T_and_GTP_on_Phe-tRNA_binding_to_ribosomes_and_on_poly-Phe_synthesis_1217.png)

- 下圖可以看到，Tu 加上去，binding有變強，但不多，主要是因為這沒有重新讓Tu充電，一用即廢 🤣

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/table_for_Requirement_for_Both_EF-Ts_and_EF-Tu_to_Bind_Phe-tRNA_to_Ribosomes_Carrying_Pre_bound_N-acetyl-Phe-tRNA.png)

#### 充電步驟
##### 1\. EF-Tu 先消耗 GTP
- 在 translation elongation 時：
  - 1\. EF-Tu-GTP 攜帶 aminoacyl-tRNA 到 ribosome 的 A site
  - 2\. 正確的 codon-anticodon pairing 發生後，EF-Tu hydrolyzes GTP
  - 3\. EF-Tu 變成 EF-Tu-GDP，離開 ribosome
- 但 GDP-bound EF-Tu 不能直接繼續執行下一輪工作。

##### 2\. EF-Ts 幫 EF-Tu 換掉 GDP
- EF-Ts 會與 EF-Tu-GDP 結合：
  - 促使 EF-Tu 的 nucleotide-binding pocket 發生構形改變。
  - 降低 EF-Tu 對 GDP 的親和力。
  - 讓 GDP 釋放。
- 接著，細胞質中濃度較高的 GTP 與 EF-Tu 結合。
- EF-Ts 隨後解離，EF-Tu-GTP 就重新形成了！

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_of_binding_aminoacyl-tRNAs_to_the_ribosome_A_site_1217.png)

#### Peptide bond formation Peptidyltransferase

- 現在 A site 和 P site 都有 tRNA：
  - P site：帶著第一個 amino acid（fMet）的 initiator tRNA。
  - A site：帶著第二個 amino acid 的 aminoacyl-tRNA
- 接下來由 Peptidyltransferase activity 催化 peptide bond formation

> [!Important]
> - 這裡有個很重要的細節：Growing polypeptide chain 會從 P-site tRNA 轉移到 A-site tRNA 上
> - 也就是長的跳到短的 !! 😏

#### EF-G
- Peptide bond 形成後，還不能直接接下一個 aminoacyl-tRNA。
- Ribosome 必須沿著 mRNA 往前移動一個 codon。
- 這個過程叫做 Translocation，由 EF-G（Elongation Factor G）協助。
- EF-G-GTP 結合 ribosome 後，透過 GTP hydrolysis 推動 translocation：
  - A-site peptidyl-tRNA → P site
  - P-site deacylated tRNA → E site
  - E-site tRNA 最後離開 ribosome
  - A site 空出來，等待下一個 aminoacyl-tRNA

> [!Tip]
> - 注意：EF-G 並不是直接把 peptide 從 A site 推到 P site，而是**協助整個 ribosome–tRNA complex 相對於 mRNA 移動** 🐱


#### 口訣
> [!Important]
> - [ ] **APE (猿猴)，就是前中後**
>   - [ ] A site(aminoacylsite)
>   - [ ] P site(peptidylsite)
>   - [ ] E site(exit site):

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/overall_model_of_elongation_in_translation_1217.png)

#### Puromycin
- Puromycin 是一個假冒 aminoacyl-tRNA 的分子
- 混進 ribosome 的 A site，騙過 peptidyltransferase
- 然後把整條 polypeptide 騙出核糖體。
- 實驗中，他們透過加入puromycin，看看還有多少tRNA 還接在核糖體上面
- 最後發現，加了puromycin，fMet直接下來

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/puromycin_structure_and_activity_1217.png)

> [!Tip]
> - ...這個抗生素的操作真的很缺德 🙂💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/chemical-structure-of-Puromycin-1217.webp)

#### 其他缺德抗生素
- **chloramphenicol**: 抑制轉肽酶移動polypeptide
- **streptomysin**: 直接無法轉錄起始
- **trtracycline**: 新的tRNA接不上A site

#### 動力學校對
> [!Tip]
> - **為什麼 ribosome 能盡量避免錯誤的 aminoacyl-tRNA 被加入 growing polypeptide？**

- 首先，EF-Tu-GTP-aa-tRNA（TC）接近 ribosome。
##### Step 1：k1

$$Rib+TC \xrightarrow{k_1} Rib\cdot TC$$

- Ternary complex 與 ribosome 結合。

##### Step 2： $k_{-1}$

$$Rib\cdot TC \xrightarrow{k_{-1}} Rib+TC$$

- 如果 codon–anticodon recognition 不理想，TC 可能直接解離

##### Step 3：k2

$$Rib\cdot TC \xrightarrow{k_2} Rib\cdot EF\text{-}Tu\cdot GDP\cdot aa\text{-}tRNA$$

- 如果辨識通過，EF-Tu 發生 GTP hydrolysis，進入下一階段。
- 這個階段的重點：ribosome 先篩選 tRNA 是否能正確辨識 codon
- 不過，GTP hydrolysis 之後，並不代表 tRNA 一定會留下來！
- 此時有兩條可能路徑：

##### Pathway A：k3，成功 accommodation
- 正確 tRNA 被接受
  - aa-tRNA 完成 accommodation，進入 A site。
  - EF-Tu-GDP 離開。
  - Ribosome 保留 peptidyl-tRNA，接下來可以形成 peptide bond。
##### Pathway B：k4，tRNA 被排除
- 錯誤 tRNA 被淘汰
  - aa-tRNA 在完成 accommodation 前解離。
  - EF-Tu-GDP 留在 ribosome 上
  - 接著透過 k5，EF-Tu-GDP 也從 ribosome 解離。
  - Ribosome 可以重新接受下一個 ternary complex

> [!Tip]
> - 核糖體: Tu，我沒有說你可以跑掉 🙂


| 比較  | 意義  |
| --- | --- |
| $k_{-1} \gg k_1$ | 錯誤 ternary complex 容易在初始結合階段解離 |
| $k_4 \gg k_3$ | 錯誤 aa-tRNA 在第二階段更容易被排除，而非被接受 |

```mermaid

flowchart TD
    A["Rib + TC<br/>Ternary complex approaches ribosome"]
    B["Rib · TC<br/>Initial binding"]
    C["Rib · EF-Tu · GDP · aa-tRNA<br/>GTP hydrolysis"]
    D["Rib · pep-tRNA<br/>Peptide formation<br/>+ EF-Tu · GDP"]
    E["aa-tRNA released<br/>+ Rib · EF-Tu · GDP"]
    F["Rib + EF-Tu · GDF<br/>EF-Tu recycling"]

    A -->|"k₁ · association"| B
    B -->|"k₋₁ · dissociation"| A
    B -->|"k₂ · GTP hydrolysis"| C

    C -->|"k₃ · correct aa-tRNA<br/>accepted"| D
    C -->|"k₄ · incorrect aa-tRNA<br/>rejected"| E

    E -->|"k₅ · EF-Tu dissociation"| F

    subgraph IR["Initial Recognition"]
        A
        B
    end

    subgraph PW["Proofreading"]
        C
        D
        E
        F
    end

    classDef initial fill:#dceefb,stroke:#3685b5,color:#173c56
    classDef proof fill:#fce8d5,stroke:#d58a42,color:#593713
    classDef reject fill:#f8dada,stroke:#c65b5b,color:#6b2525
    class A,B initial
    class C,D,F proof
    class E reject

```

### 轉肽酶到底是甚麼?
- 可以發現一件事情，所謂的轉肽酶，並不是真的有單一一個酵素。
- 事實上，轉肽酶活性就位於 50S 大次單元上
- puromycin 在活性上面，可以直接去找50S，並且搶先接上去肽鏈
- 所以說，50S可以結合肽鏈，puro也可以結合50S !!
- 在細菌的 ribosome 中：
  - 50S large subunit 含有 23S rRNA 和 5S rRNA。
  - 23S rRNA 負責 peptidyltransferase activity。
  - 5S rRNA 也參與 large subunit 的結構與功能，但不是 peptide bond formation 的主要催化核心。
- 23S rRNA 的特定區域形成 peptidyl transferase center (PTC)，負責催化 peptide bond formation。
- 因此，ribosome 不只是由 rRNA 和 protein 組成的結構，它本身也具有 RNA 的催化功能。
- 這種具有催化能力的 RNA 稱為 Ribozyme
- 這種能力甚至都不需要有GTP，無論有沒有，都可以促使polypeptide接上puro，從而導致RNA脫離

> [!Tip]
> - 下圖中， $+ urea$ 是以負離子分開核糖體跟RNA，因此RNA脫離

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/puromycin_assay_for_peptide_bond_formation_1217.png)

#### 酵素活性
- 光是給protein denature並不會因此消除活性
- **真正的活性來是在23S rRNA，以及保留L2跟L3就可以了**
  - 下圖中: 有訊號代表仍有 peptidyltransferase activity。
  - 沒有訊號代表活性消失或大幅下降
- 其中: 
   - SDS: Denature proteins，破壞蛋白質結構
   - Proteinase K (PK): Digest proteins
  - Phenol: 抽提出蛋白質，使蛋白質與 RNA 分離

> [!Note]
> - Lane 7 和 Lane 8：即使 Thermus aquaticus 的 50S ribosomal proteins 經過處理，仍然保有 peptidyltransferase activity
> - 它們甚至可以去除所有50S的蛋白質，但是活性依然有
> - 這表示催化活性不一定需要完整的 ribosomal proteins
> - 但是，Lane 4中，硬抽出rRNA，活性就消失了 💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/effects_of_protein-removing_reagents_on_peptidyltransferase_activities_of_E.coli_and_Thermus_aquaticus_ribosomes--Noller_and_collaborators_1217.png)

### Translocation 又是怎麼被證明的?
#### RNase protection assay
- 先記住一件事：
  - 沒有被 ribosome 包覆的 mRNA：容易被 RNase degradation 
  - 被 ribosome 包覆的 mRNA：受到 steric protection，不容易被 RNase 切除。
- 這個實驗利用 RNase 從 mRNA 的 **3′ end 開始消化**，觀察最後哪些 RNA sequences 被 ribosome 保護下來

| 狀態  | RNase 消化後保留下來的序列 |
| --- | --- |
| Pretranslocation | AUGGCU//UUU |
| Posttranslocation | AUGGCU//UUUACU |

- 可以看到 posttranslocation 多保留：

$$\boxed{ACU}$$

- 也就是：

$$3\ nucleotides = 1\ codon$$

- 這表示 ribosome 的位置改變後，原本暴露在外、會被 RNase 消化的 RNA 區域，現在受到 ribosome 的保護。
- **這個長度差異就是 translocation 發生的 footprint evidence**

> [!Important]
> - 如果是translocation (EF-G + GTP) 過，那麼RNase (3'開始吃)在切除的時候，應該會因為核糖體保護，而多一個trinucleotide ! 🤔

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/evidience_of_three-nucleotide_movement_of_mRNA_during_translocation_1215.png)

#### GTP 水解的真相
> [!Tip]
> - 所以為甚麼EF-G需要GTP?

- GTP水解並不是為了讓translocation可以發生，而是為了讓EF-G可以脫離核糖體
- 事實上，GTP 水解是translocation 後的事情

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/dependence_of_translocation_on_EF-G_and_GTP_1217.png)

#### 用圖表告訴你不就知道了
##### 實驗1
- EF-G + GTP 能大幅促進 tRNA release
- 不可水解的 GTP analog（GDPCP）也有部分效果，但不如 GTP
- EF-G + GTP: tRNA release 從 0.8 增加到 12.6 pmol
  - 代表 EF-G 和 GTP 一起存在時，能大幅促進 tRNA release
  - 這也支持 EF-G 是 translocation 的重要 elongation factor


##### EF-G + GDPCP
- GDPCP 是不可水解的 GTP analog（nonhydrolyzable GTP analog）
- 它可以與 GTP-binding proteins 結合，但不能像 GTP 一樣正常水解
- 結果：
  - EF-G + GTP：12.6 pmol
  - EF-G + GDPCP：7.5 pmol
- GDPCP 仍然有部分促進效果，但比 GTP 弱

> [!Note]
> - EF-G + GTP + fusidic acid: tRNA release 仍可發生，但 EF-G release 受到阻礙

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/table_for_roles_of_EF-G_and_GTP_in_translocation_1217.png)

#### 小補充 🐱
- **IF-2，EF-Tu、EF-G**，隸屬於一組G-protein，因此，他們可以接觸GTP
- 負責讓它們的GTP變成GDP的，叫做GAP蛋白  (GTPase activator protein)
- 而guaning nucleotide exchange protein 可以讓他們重新充好電 (例如EF-Ts、eIF-2B)


![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/generalized_G_protein_cycle_1217.png)

### Termination
#### 終止密碼子
- 來自觀察無義突變時的現象，分別為: 
  - Amber: UAG
  - Ochre: UAA
  - Opal: UGA

#### Amber
- 研究人員研究 T4 bacteriophage 的兩個基因：
  - **rIIA**
  - **rIIB**
  - A 先 B 後
- 這兩個基因分別負責不同的功能，正常表現時可以產生 A、B activities
- 其中一種 mutation 特別有趣。它會使原本應該繼續翻譯的 coding sequence 提早出現 stop signal
- 結果蛋白質無法正常合成，造成 A activity 消失
- 這種突變被命名為 **Amber mutation**
- 接著研究人員發現一件很神奇的事：如果把帶有 amber mutation 的 phage 放進特定的 **amber suppressor strain**，原本失去的蛋白質功能竟然可以恢復！

> [!Tip]
> - 原來，amber supressor strain 中有一種特殊的tRNA，其終止密碼子對應到的不是 none，而是酪胺酸，因此可以繼續轉譯下去 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/amber_mutation_in_a_fused_gene--Benzer_and_Champe_1217.png)

#### release factor
- RF-1、RF-2：負責辨識 stop codon
  - RF-1: UAA、UAG
  - RF-2: UAA、UGA 
  - RF-3: 不直接辨識 stop codon
- RF-3 是一種 GTP-binding protein，與 RF-1、RF-2 的工作不同
- 它主要負責協助 termination 後的 release factors 從 ribosome 解離
  - RF-3 結合 GTP
  - 與 ribosome interaction
  - GTP hydrolysis 及構形變化促進 termination complex 的 turnover
  - 幫助 RF-1 或 RF-2 離開 ribosome，讓 ribosome 能進入後續 recycling

> [!Important]
> - 原核生物有RF-1、RF-2，而**真核生物只有eRF-1，辨識所有終止密碼子**

<iframe src="https://Jacklyn301.github.io/2_molecular_model/3J5Y_Structure%20of%20the%20mammalian%20ribosomal%20pre-termination%20complex%20associated%20with%20eRF1-eRF3-GDPNP.html" width="100%" height="600px"></iframe>

### 當要救命時...
- 有幾種情況: 
  - Premature termination：翻譯太早結束，蛋白質還沒做完就被迫下班
  - Non-stop mRNA：翻譯一直進行，卻找不到 stop codon，ribosome 卡在 mRNA 尾端

#### Premature termination
##### NMD
- NMD 是一種 mRNA quality-control mechanism。
- 它的目的不是救回翻譯，而是辨識含有 premature termination codon（PTC）的 mRNA，促使它被降解 (第一時間讓你連轉譯都做不了 🙂🙂)


##### NAS
- 當基因發生 nonsense mutation，產生 premature stop codon 時，這個突變除了改變 coding sequence，也可能影響 RNA splicing，例如：
  - 1\. 原本 exon 中發生 nonsense mutation
  - 2\. 突變可能改變 splicing regulatory sequences，或產生新的 splice site
  - 3\. Splicing pattern 改變
  - 4\. 某些含有突變的 exon 可能被跳過（exon skipping）
  - 5\. 最後產生不同的 mRNA transcript

##### Non-stop mRNA
- 細菌有一套非常特別的系統：tmRNA（transfer-messenger RNA）
- 它同時具有 tRNA-like 和 mRNA-like 的功能
- tmRNA 通常與蛋白質 SmpB 合作
  - 1\. Ribosome 卡在 non-stop mRNA 的 3′ end
  - 2\. tmRNA-SmpB complex 進入 ribosome
  - 3\. tmRNA 提供一個 alanine，接到原本的 polypeptide 上
  - 4\. Ribosome 從原本的 mRNA 切換到 tmRNA 上的 reading frame
  - 5\. 繼續翻譯 tmRNA 編碼的短 peptide tag
  - 6\. 最後遇到 tmRNA 上的 stop codon，正常終止
  - 7\. 被加上 tag 的異常 polypeptide 會被細胞的 proteolytic machinery 辨識降解

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/mechanism_of_tmRNA-mediated_release_of_non-stop_mRNA_and_polypeptide_1217.png)

- 這個過程叫做 Trans-translation
- tmRNA 的工作不只是讓 ribosome 脫困，也會替不完整的蛋白質貼上 degradation tag


<iframe src="https://Jacklyn301.github.io/2_molecular_model/5ZEY_M.%20smegmatis%20Trans-translation%20state%2070S%20ribosome.html" width="100%" height="600px"></iframe>

|方法|解釋|
|---|---|
|Suppressor tRNA|讓 ribosome read through premature stop codon|
|NAS|改變 splicing pattern|
|NMD|降解含有 premature stop codon 的 mRNA|
|tmRNA|救援卡在 non-stop mRNA 上的 ribosome|

---


## chapter 19
### structure of ribosome

|🐱	|30S Small subunit|50S Large subunit|
|---|---|----|
|特徵|Head、Base、Platform、Cleft|Central protuberance、Stalk、Ridge、Valley、Body|
|Bacterial rRNA|16S|23S、5S|
|結合關係|Platform|Valley|


<iframe src="https://Jacklyn301.github.io/molecular_model/4V6F-1_the%20overview%20of%203%20tRNA%20pair%20with%20mRNA%20codon.html" width="100%" height="600px"></iframe>

#### binding sites
> [!Tip]
> - **are composed primary of rRNA** 😏

- 意思是：ribosome 上供 tRNA 結合的位置，主要是由 rRNA 構成，而不是 ribosomal proteins。
- 這裡有兩個層次：
  - rRNA 提供與 tRNA 接觸的主要結構表面。
  - Ribosomal proteins 協助維持 ribosome 的整體結構與穩定性
- 這也呼應我們之前討論的 peptidyltransferase

> [!Note]
> - 23S rRNA 不只是 structural component，還參與催化 peptide bond formation

- 除此之外，A、P sites 的 anticodons 會靠近彼此
- 在 30S small subunit：
  - mRNA 透過 codon 與 tRNA anticodon 配對。
  - A-site tRNA 和 P-site tRNA 分別辨識相鄰的 codons
- 在 50S large subunit：
  - tRNA 的 acceptor ends（接受 amino acid 的末端）進入 peptidyltransferase center。
  - 讓兩個 amino acids 能夠進行 peptide bond formation

### 30S subunit
#### Secondary Structure of 16S rRNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Secondary-structure-of-16S-rRNA_1217.webp)

- 16S rRNA 約有 1,542 nucleotides（以 E. coli 為例），可以依照結構分成四個主要 domains：

| Domain | 大致 nucleotide 區域 | 主要功能 |
| --- | --- | --- |
| 5′ domain | 1–556 | 參與 30S 結構與 subunit interactions |
| Central domain | 567–915 | 參與 ribosome 結構與 tRNA interactions |
| 3′ major domain | 926–1392 | 參與 decoding center 的形成 |
| 3′ minor domain | 1393–1542 | 包含重要的 decoding 與 initiation 相關結構 |

- 圖片中藍綠色的區域，3′ terminus 含有一段：

$$5'-ACCUCCUUA-3'$$

- 其中的核心區域可以與 mRNA 上的 **Shine-Dalgarno (SD) sequence** 互補配對，也作為小次單元的一個Scaffold效果
  - mRNA SD sequence: AGGAGGU
  - 16S rRNA RR site: ACCACCU
  - 😏😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/refs/heads/main/crystal_structure_of_small_subunit_of_ribosome_and_2D_structure_of_16S_rRNA_1217.jfif)

#### 蛋白質跟RNA
> [!Tip]
> - S12 能不能直接結合 16S rRNA？還是必須先有其他 ribosomal proteins 協助組裝，S12 才能穩定結合？ 

- 這其實是在研究 ribosome assembly 的 protein–RNA interaction。
  - 藍色：A-260，Absorbance at 260 nm，主要反映含有 nucleic acid 的物質，例如 16S rRNA 及其複合體
  - 紅色：Radioactivity (cpm)。放射性標記的 S12 蛋白質訊號，用來追蹤 S12 出現在哪些 fractions。
- X 軸是 fraction number，代表樣品經過分離後收集到的不同組分。
- 判讀原則：
  - 如果紅色 S12 訊號與藍色 16S rRNA complex 的 peak 出現在相同 fraction，表示兩者可能形成複合體，一起被分離出來
  - 如果紅色訊號出現在不同位置，則可能代表游離的 S12

> [!Important]
> - 從下圖可以看出，S17跟S12有關係 !! 🐱

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/effect_of_30S__ribisomal_protein_on_12S_binding_to_16S_rRNA-protein_complexes_1219.png)

#### 鏈黴素
- 30S 負責檢查 mRNA codon 與 tRNA anticodon 是否正確配對。
- 正常情況：
  - 1\. Aminoacyl-tRNA 進入 A site。
  - 2\. Codon–anticodon pairing 被檢查。
  - 3\. 正確配對的 tRNA 被接受。
  - 4\. 錯誤配對的 tRNA 通常會被排除。
- Streptomycin 結合後，會干擾 decoding center 的構形與辨識過程，使 ribosome 更容易接受錯誤配對的 tRNA。
- 這會造成：

```
Misreading of mRNA → incorporation of incorrect amino acids → abnormal proteins
```
- 也就是降低 translational fidelity（翻譯正確性）
- Streptomycin 與 bacterial 30S ribosomal subunit 的結合位置
- Streptomycin 會結合 30S subunit 上由 16S rRNA 與 S12 共同構成的區域，干擾 translation fidelity 
  - H1、H18、H27、H28、H44: 16S rRNA 的不同 helices
  - S12: 30S ribosomal protein S12
  - 紅色網狀結構: Streptomycin 的 electron density

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/interaction_of_streptomycin_with_the_30S_ribosomal_subunit_1217.png)

- S12 不只是 streptomycin 附近的一顆蛋白質，它還負責穩定 16S rRNA 的 H27 helix

```mermaid
flowchart LR
 WT([正常構形])-->A1(S12 穩定 H27，908–915)-->A3(H27 維持適當的三維結構)-->A4(Streptomycin 能與 30S binding site 正常作用)
 
 Mu([構形改變])-->B1(S12 amino acid 改變)-->B2(Streptomycin binding environment 改變)-->B3(Streptomycin resistance)
```

- 抗藥性可以來自藥物結合位置以外的結構變化。
- S12 的突變影響 H27，而 H27 又參與 streptomycin binding environment。
- 所以即使 mutation 不直接發生在 streptomycin 接觸的 RNA nucleotide 上，也可能造成 resistance。
- 這就是 protein–RNA structural interaction 的重要性

> [!Tip]
> - 特別留意兩個結構：
>   - H27（黃色）：16S rRNA 的 helix 27，是 streptomycin activity 的重要區域。
>   - S12（棕色）：位於 A site 附近的重要 ribosomal protein。
> - 圖說再次強調 H27 和 S12，表示這兩者都參與 streptomycin binding environment

> [!Important]
> - S12跟H27，負責做校對

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/another_stereo_view_of_streptomycin_and_its_nearest_neighbors_1217.png)

### 大次單元
#### 課本中有張圖我想說說
- 這張圖要讓我們注意：即使把 RNA 從結構中移除，仍然可以看到多個 ribosomal proteins 位於 peptidyltransferase center 附近

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/The%20closest%20approach%20of%20polypeptides%20to%20the%20peptidyl%20transferase%20active%20site%20marked%20by%20the%20Yarus%20inhibitor.png)


- 不過，這張圖本身並沒有證明這些蛋白質具有直接催化 peptide bond formation 的能力
  - 引入一個重要概念：Ribozyme vs. RNP enzyme
  - Ribosome 是 ribonucleoprotein complex（RNP complex），由 RNA 和 protein 組成
  - 但是，**peptidyltransferase reaction 的主要催化中心是 rRNA**，而不是蛋白質，可[參考原文](https://www.science.org/doi/10.1126/science.289.5481.920)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/catalytic_apparatus_of_the_peptidyltransferase_active_site_1217.png)

- 23S rRNA 的 A2451、U2585、U2506 等核苷酸參與構成催化中心，但目前不能簡單說某一個核苷酸的某個基團就是唯一的催化基團。
- 其中最常被討論的是 A2451 的 N3 原子
- Peptide bond formation：

$$\text{A-site amino group}+\text{P-site peptidyl-tRNA}$$

- A-site 的 amino group 攻擊 P-site peptide 的 carbonyl carbon：

$$NH_2 \rightarrow C=O$$

- 最後形成新的 peptide bond，並將 growing polypeptide 轉移到 A-site tRNA 上

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/formation_of_new_peptide_bond_in_ribisome_including_A2486_etc_1217.png)\

- P-site tRNA 的 2′-OH 可以參與 proton transfer，協助 A-site amino group 進行親核攻擊（nucleophilic attack）
- tRNA 的 3′ 端有一個 conserved CCA sequence，amino acid 會接在最後一個 adenosine，也就是 A76 上

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/positions_of_the_tRNAs_in_the_A_and_P_sites_during_the_peptidyltransferase_reaction_1217.png)

#### 實驗來了
- 在 lanes 2–6：
  - 隨著 puromycin 反應時間增加，可以看到 fMet-Lys-puro 的產物訊號。
  - 表示正常 A76 的 tRNA 可以進行這個 peptide transfer reaction。
- lanes 8–12：
  - fMet-Lys 仍然存在。
  - 但是幾乎看不到 fMet-Lys-puro 的生成。

> [!Tip]
> - 這表示即使已經形成 fMet-Lys-tRNA，缺少 2′-OH 仍然會嚴重影響後續 peptide transfer

- lanes 14–18：
  - 同樣幾乎沒有 fMet-Lys-puro 的生成。
  - 表示單純用 fluorine 取代 hydroxyl group，無法恢復正常的反應

> [!Note]
> ##### 對照組
> - lanes 20–24：
>   - 可以看到 fMet-puro
>   - 這是因為原本的 fMet-tRNA 可以直接將 fMet 轉移到 puromycin
>   - 這組可以幫助確認 puromycin 本身具有接受 peptide 的能力

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/peptidyltransferase_activities_with_modified_tRNAs_1217.png)

### Transfer RNA
#### Common Secondary Structure of tRNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/two_views_of_the_cloverleaf_structure_of_tRNA_1217.png)

- Acceptor stem，上方，接受 amino acid，連接 3′ CCA
- D loop，左側，含有 **dihydrouridine**，參與 tRNA recognition
- Anticodon loop，下方，含有 anticodon，辨識 mRNA codon
- TΨC loop，右側，含有 **ribothymidine (T)、pseudouridine (Ψ)、cytidine (C)**，參與 ribosome interaction
- Variable loop，兩側之間，長度因 tRNA 種類而異，參與結構與辨識
  - 位於 anticodon loop 和 TΨC loop 之間。
  - 長度會因 tRNA 種類而不同。
  - 某些 tRNA 的 variable loop 特別長，可用來區分 tRNA 類型
  - [可看這裡](https://www.researchgate.net/publication/341480973_Comparison_of_two_complete_mitochondrial_genomes_from_Perlodidae_Plecoptera_Perloidea_and_the_family-level_phylogenetic_implications_of_Perloidea)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/some_modified_nucleosides_in_tRNA_1217.png)

#### 第一套vs第二套
- First genetic code

$$Codon \rightarrow Amino\ acid$$

- mRNA 上的 codon 決定 polypeptide 要加入哪一種 amino acid
- 但這裡有一個問題：誰確保這個 tRNA 上面接的是正確的 amino acid？
- Ribosome 主要檢查 codon 和 anticodon 的配對，並不會重新檢查 tRNA 攜帶的 amino acid 是不是正確的

> [!Tip]
> - 這就需要第二套 genetic code。

- Second genetic code

$$tRNA\ identity \rightarrow Amino\ acid$$

- 第二套遺傳密碼指的是：tRNA 上的特定結構與 nucleotide sequence，決定它應該被哪一種 aminoacyl-tRNA synthetase 辨識，以及接上哪一種 amino acid

> [!Note]
> ##### 要先區分兩件事
> - **Acceptor stem 的變化**：可能改變 aminoacyl-tRNA synthetase 對 tRNA 的辨識，進而改變接上的 amino acid
> - **Anticodon 的變化**：主要改變 tRNA 辨識哪一個 mRNA codon，但不一定改變它攜帶的 amino acid

#### aa-tRNA synthetase
- anticodon: 腳部的洞口是用來作為anticodon的塞區
- variable loop: 接觸大部分的酵素
- 酵素頭部: 這裡就是所謂的cleft，抓著ATP、tRNA

<iframe src="https://Jacklyn301.github.io/molecular_model/1G59_Glutamyl-tRNA%20synthetase%20complex%20with%20tRNA(Glu).html" width="100%" height="600px"></iframe>

#### 不只有一種酵素??
- 比較 Class I 與 Class II aminoacyl-tRNA synthetases（aaRS） 的兩種不同結構與催化方式

|關鍵|Class I	  | Class II|
|---|---|---|
|Approach|D-loop side	| Variable-arm side|
|Acceptor stem |Minor groove | Major groove|
|Attachment	  |2′-OH|  3′-OH|


- 最重要的差異有兩個：
  - 1\. 從 tRNA 的哪一側接近
  - 2\. A76 的哪個 hydroxyl group 接上 amino acid
- 兩類 synthetases 都需要辨識 tRNA 的 acceptor stem 和 anticodon，但它們與 tRNA 接觸的方向不同
- 可以把它想成：
  - Class I：從 tRNA 的一側接近。
  - Class II：從相反的一側接近。
- 這種不同的接近方式，也會影響 catalytic site 如何接觸 A76。

##### 最重要的差異：2′-OH vs 3′-OH

- tRNA 的 3′ terminal sequence 是：5'-CCA-3'
- 最後一個 A 就是 A76。
  - 2′-OH：位於 ribose 的 2′ carbon，Class I synthetase 將 amino acid 接到 A76 的 2′-OH
  - 3′-OH：位於 ribose 的 3′ carbon，Class II synthetase 將 amino acid 接到 A76 的 3′-OH。
- 兩者都是 hydroxyl groups，但位置不同

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Models%20of%20(a)%20a%20class%20I%20complex--E.%20coli%20Gln-RS-tRNA%2C%20and%20(b)%20a%20class%20II%20complex_1217.png)

> [!Note]
> - 它讓我們知道：
>   - Aminoacyl-tRNA synthetase 不只是辨識 tRNA，還必須精確定位 A76 上的 hydroxyl group，才能完成 aminoacylation。
>   - 而且這個差異還會連到後續 translation

#### Aminoacyl-tRNA synthetase 的 proofreading / editing mechanism（校對與編輯機制）

> [!Tip]
> - 如果 aminoacyl-tRNA synthetase 把錯誤的 amino acid 接到 tRNA 上，細胞怎麼辦？
> - 答案是：aaRS 本身可以具有兩個不同的 catalytic sites，分別負責活化與校對

##### Activation site
- aminoacyl-tRNA synthetase 必須選擇正確的 amino acid，圖中以 IleRS（isoleucyl-tRNA synthetase）為例
- 它要選擇的是 Isoleucine（Ile），但有些 amino acids 結構非常相似：
  - Valine（Val）：比 Ile 少一個 CH2。
  - Alanine（Ala）：比 Val 更小。
  - Glycine（Gly）：更小。
  - Phenylalanine（Phe）、Tyrosine（Tyr）：體積較大。
- Activation site 有一個特定大小的 pocket：
  - 太大的 amino acids（Tyr、Phe）無法進入。
  - Val、Ala、Gly 等較小的 amino acids 可能進入。
  - Ile 是正確的 substrate

> [!Tip]
> - 因此只有較小的才可以通過，並活化

##### Editing site

- 但是，Activation site 無法完全排除結構相似、但體積較小的錯誤 amino acids。
- 例如：Valine 和 Isoleucine 很相似。因此 Valine 可能被錯誤活化
- 這時候就需要 editing site。圖中指出：
  - 較小的 aminoacyl-AMP 可以進入 editing site。
  - Val-AMP、Ala-AMP、Gly-AMP 等錯誤產物可以被接受並水解。
  - 正確的 Ile 不會被這個 editing pathway 錯誤移除

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_double_sieve_of_isoleucine-tRNA_synthetase_1217.png)

#### 再舉深入一點
- 1\. Amino acid + ATP → Aminoacyl-AMP + PPi
- 2\. Aminoacyl-AMP + tRNA → Aminoacyl-tRNA + AMP
- 以 Isoleucine 為例：

$$Isoleucine + ATP \rightarrow Ile-AMP \rightarrow Ile-tRNA$$

- Editing：
  - Pre-transfer editing：Ile-AMP 形成後、接上 tRNA 前，錯誤產物被水解。
  - Post-transfer editing：錯誤 amino acid 已經接上 tRNA，再被移除。

