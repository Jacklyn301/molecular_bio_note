---
title: homework-1

---

# homework-1
## CHAPTER 17

### 1\. Explain the role of three initiation factors in prokaryotic translation.
- IF2 主要負責幫忙促進 binding of $fMet-tRNA^f_{Met}$
- IF3 結合在 30S subunit, 避免 ribosomal subunits 的再次結合
- IF-3 is the most important factor to mediate the mRNA molecule binding to 16S rRNAin 30S ribosome subunit.
- furthermore, IF-1 and IF-2 一起幫助initiation factor的形成。

### 2\. Explain what the Shine-Dalgarno sequence and the Kozak sequence are and compare their roles.

#### Shine-Dalgarno sequence
- Shine–Dalgarno (SD) sequence is a purine‑rich ribosomal binding site that base‑pairs with the 3′ end of 16S rRNA in **prokarotic cell**
- correctly position the ribosome at the start codon, for instance: 

$$5'-AGGAGGU-3'$$

#### Kozak sequence
- is a consensus sequence surrounding initiation codon in **enkaryotic cell**, for instance:

$$5’-CCRCCAUGG-3’$$

| Feature     | Shine-Dalgarno (S-D) sequence                       | Kozak sequence                                                          |
| ----------- | --------------------------------------------------- | ----------------------------------------------------------------------- |
| Organism    | Prokaryotes                                         | Eukaryotes                                                              |
| Location    | Upstream of the start codon (AUG)                   | Surrounds the start codon (AUG)                                         |
| Recognition | Base-pairs with the 3′ end of 16S rRNA              | Recognized by the scanning 40S ribosomal subunit and initiation factors |
| Main role   | Positions the ribosome correctly at the start codon | Helps the ribosome recognize the correct start codon                    |
| Mechanism   | Direct RNA–RNA base pairing                         | Sequence context influences start codon recognition                     |
| Function    | Facilitates accurate translation initiation         | Regulates the efficiency of translation initiation                      |
|             |                                                     |                                                                         |


### 3\. Draw a diagram of the steps in translation initiation in eukaryotes, showing the effects of each class of initiation factor.

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/diagram%20of%20the%20steps%20in%20translation%20initiation%20in%20eukaryotes.jpg)

### 4\. What is the subunit structure of eIF4F? Explain their roles of each subunit.
- eIF4F is a protein complex composed of **three subunits**:

| Subunit | Function | Simple explanation |
| --- | --- | --- |
| **eIF4E** | Binds to the 5′ cap of mRNA | Recognizes and grabs the 5′ cap. |
| **eIF4G** | Acts as a scaffold protein | Connects eIF4E, eIF4A, and other initiation factors to assemble the initiation complex. |
| **eIF4A** | RNA helicase | Unwinds secondary structures in the 5′ UTR, allowing the ribosome to scan the mRNA more easily. |


### 5\. How do 40S ribosomal subunits recognize an AUG start codon? Which component plays a critical role?

- roughly 3 roles: 

| Component | What does it do? |
| --- | --- |
| Kozak sequence | Helps identify the correct AUG context. |
| Met-tRNAᵢ | Directly recognizes AUG by base pairing. |
| 40S subunit | Scans the mRNA and accommodates the initiator tRNA. |

> [!Tip]
> - The 40S ribosomal subunit scans the mRNA and recognizes the AUG start codon in a favorable Kozak sequence context. 
> - The initiator Met-tRNAᵢ plays a critical role by pairing its anticodon with the AUG codon.


  

## CHAPTER 18

### 1\. Compare the difference between Wobble base pairing with Watson-Crick base pairing. What is the importance of wobble in translation?

- Wobble 有兩個重要意義：
- **(1) Reduces the number of required tRNA species**
  - 由於一個 tRNA 可以辨識多個不同的 codons，因此細胞不需要為每一種 codon 都準備一種獨立的 tRNA。
- **(2) Allows efficient translation**
  - 透過 flexible base pairing，一種 tRNA 可以辨識多個 synonymous codons，讓 translation 更有效率。


![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/standard-W-C_base_pair_and_Wobble_base_pairs_1217.png)

### 2\. Diagram the translation elongation process in prokaryotes. Explain the roles of three elongation factors.

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/diagram%20the%20translation%20elongation%20process%20in%20prokaryotes.jpg)

| Elongation factor |  explanation |
| --- |  --- |
| **EF-Tu** | 把正確的 aminoacyl-tRNA 送到 ribosome 的 A site。 |
| **EF-Ts** | 幫助 EF-Tu 把 GDP 換成 GTP，讓它可以再次工作。 |
| **EF-G** |  利用 GTP 提供能量，讓 ribosome 沿著 mRNA 前進一個 codon。 |


### 3\. What are the initial recognition and proofreading steps in protein synthesis?
- it gets rid of ternary complexes bearing the wrong aa-tRNA before GTP hydrolysis occurs

- 首先，EF-Tu-GTP-aa-tRNA（TC）接近 ribosome。
##### Step 1： $k_1$

$$Rib+TC \xrightarrow{k_1} Rib\cdot TC$$

- Ternary complex 與 ribosome 結合。

##### Step 2： $k_{-1}$

$$Rib\cdot TC \xrightarrow{k_{-1}} Rib+TC$$

- 如果 codon–anticodon recognition 不理想，TC 可能直接解離

### 4\. What are the roles of RF-1, RF-2 and RF-3? 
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

### 5\. Diagram the mechanism by which prokaryotes deal with premature termination codons and non-stop mRNAs.

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/diagram_Premature_termination.jpg)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/diagram_tmRNA_mediated_release.jpg)

  

## CHAPTER 19

### 1\. Explain the second genetic code. Outline the important parts of tRNA that control the second genetic code.
- 指的是 tRNA 上特定的 nucleotide sequences 和 structural features，能夠被 aminoacyl-tRNA synthetase（aaRS）辨識，決定應該將哪一種 amino acid 接到 tRNA 上。例如：
  - $tRNA^{Phe}$ 應該接上 Phenylalanine 
  - $tRNA^{Met}$ 應該接上 Methionine。
- 負責這件事的就是 aminoacyl-tRNA synthetase

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/two_views_of_the_cloverleaf_structure_of_tRNA_1217.png)

- Acceptor stem，上方，接受 amino acid，連接 3′ CCA
- D loop，左側，含有 **dihydrouridine**，參與 tRNA recognition
- Anticodon loop，下方，含有 anticodon，辨識 mRNA codon
- TΨC loop，右側，含有 **ribothymidine (T)、pseudouridine (Ψ)、cytidine (C)**，參與 ribosome interaction
- Variable loop，兩側之間，長度因 tRNA 種類而異，參與結構與辨識


### 2\. Which component plays the catalytic center of peptidyl transferase?

- 多個 ribosomal proteins 位於 peptidyltransferase center 附近，如 L2、L4、L10e、L3
- 但是，**peptidyltransferase reaction 的主要催化中心是 rRNA**，而不是蛋白質，可[參考原文](https://www.science.org/doi/10.1126/science.289.5481.920)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/The%20closest%20approach%20of%20polypeptides%20to%20the%20peptidyl%20transferase%20active%20site%20marked%20by%20the%20Yarus%20inhibitor.png)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/catalytic_apparatus_of_the_peptidyltransferase_active_site_1217.png)

- 23S rRNA 的 A2451、U2585、U2506 等核苷酸參與構成催化中心，但目前不能簡單說某一個核苷酸的某個基團就是唯一的催化基團。
- 其中最常被討論的是 A2451


### 3\. What is the double sieve mechanism of aminoacyl-tRNA synthetase?
##### Activation site
- 以 IleRS（isoleucyl-tRNA synthetase）為例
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

### 4\. Outline the evidence for the importance of the 2'-OH of A2451 of the 23S rRNA in transpeptidation.

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/diagram_evidence%20for%20the%20importance%20of%20the%202-OH%20of%20A2451.jpg)

### 5\. Explain how the following antibiotics interfere with translation. Streptomycin. Puromycin. Tetracyclin. 

| Antibiotic | Target | Mechanism | Effect |
| --- | --- | --- | --- |
| **Streptomycin** | 30S ribosomal subunit（16S rRNA） | 干擾 ribosome 對 codon 的正確辨識，造成 misreading of mRNA。也會干擾 translation initiation。 | 產生錯誤的蛋白質（incorrect proteins），並抑制正常蛋白質合成。 |
| **Puromycin** | A site of ribosome | 結構類似 aminoacyl-tRNA，可以進入 A site，並接受 growing polypeptide chain。 | 造成 premature termination，釋放尚未完成的 polypeptide chain。 |
| **Tetracycline** | 30S ribosomal subunit | 阻止 aminoacyl-tRNA 進入 ribosome 的 A site。 | 無法加入新的 amino acid，導致 elongation 停止。 |



