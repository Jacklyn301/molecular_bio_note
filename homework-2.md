---
title: homework-2

---

# homework-2
## chapter 20
### 1\. List the three enzymatic activities of _E. coli_ DNA polymerase I and state the function of each. Which activities remain in the Klenow fragment?

- Klenow fragment 它保留：
  - DNA polymerase activity
  - 3′ → 5′ proofreading activity
- 但失去：
  - 5′ → 3′ exonuclease activity (這是small part 做的)
- 所以它可以進行 DNA synthesis，卻不具有原本 Pol I 移除前方 primer 的能力

### 2\. What is the role of DNA polymerase III holoenzyme in _E. coli_? How does it differ from DNA Polymerase I?

| 特徵               | **DNA Polymerase I**                                                         | **DNA Polymerase III**                                                                               |
| ---------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **分子量 / 結構**     | 約 103 kDa，單亞基  <br>N 端有 5'→3' 外切酶  <br>C 端 (Klenow fragment) 有聚合與 3'→5' 校正活性 | 約 900 kDa，由多個亞基組成  <br>核心 $\alpha$ + $\varepsilon$ + $\theta$ + clamp loader + $\beta$ sliding clamp |
| **主要功能**         | DNA 修復、移除 RNA primer、加工 Okazaki 片段                                           | 複製叉的主要 DNA 合成酶                                                                                       |
| **特殊外切酶活性**      | 5'→3' 外切酶，移除 RNA primer                                                      | **無 5'→3' 外切酶**                                                                                      |
| **速率**           | 較慢 (~10–20 nt/s)                                                             | **非常快 (~1000 nt/s)**                                                                                 |
| **processivity** | 低 (合成幾十個核苷酸就脫落)                                                              | 高 (可合成數百萬核苷酸不脫落，靠 β clamp)                                                                           |

### 3\. Compare base excision repair (BER) and nucleotide excision repair (NER), and explain how _E. coli_ mismatch repair distinguishes the parental strand from the new strand.

| 比較項目 | BER（鹼基切除修復） | NER（核苷酸切除修復） |
| --- | --- | --- |
| 修復對象 | 單一受損鹼基 | 一段受損的 DNA 核苷酸序列 |
| 損傷類型 | 小型、不影響 DNA 結構的鹼基損傷 | 大型、會造成 DNA 結構扭曲的損傷 |
| 例子  | Deamination、oxidation、alkylation | UV-induced thymine dimers |
| 起始酵素 | **DNA glycosylase** | Damage-recognition proteins |
| 修復方式 | 移除受損鹼基，形成 AP site，再切開 DNA backbone | 在受損區域兩側切開，移除包含損傷的一小段 DNA |

- E. coli 利用 Dam methylase 在親代股的 GATC 序列上添加甲基
- DNA replication 後，新合成股暫時尚未甲基化，因此形成半甲基化 DNA
- Mismatch repair system 利用這個差異辨識新舊股，並由 MutH 切開未甲基化的新股進行修復。


### 4\. Describe two mechanisms that directly reverse DNA damage without excising nucleotides.

#### Light Repair System
- 主要修復 UV radiation 造成的 **pyrimidine dimers**，例如 thymine dimers。
- 由 **Photolyase（光裂合酶）** 負責。
- Photolyase 先辨識並結合 pyrimidine dimer，再利用 visible light（可見光）的能量，打斷兩個 pyrimidines 之間的異常共價鍵。
- 最後恢復原本正常的 DNA 結構。
    
> [!Tip]
> - 核心概念：利用光能直接解除 thymine dimer，**不需要切除 DNA 片段**。

#### O⁶-methylguanine methyltransferase（MGMT）

- 主要修復 alkylation damage，尤其是 guanine 上的 **O⁶-methylguanine**。 
- MGMT 會將受損 guanine 上的 methyl group 直接轉移到自身蛋白質中的 cysteine residue。
- 移除 methyl group 後，guanine 恢復正常，可以減少錯誤配對（例如與 thymine 配對）的發生

> [!Tip]
> - MGMT 接受 methyl group 之後會永久失去活性，接著被降解，因此一個 MGMT molecule 通常只能修復一個受損位置



### 5\. What are the three essential components of the DNA polymerization reaction?
- 1\. **DNA template**：提供複製的模板 
- 2\. **Primer with a free 3′-OH group**：提供 DNA synthesis 的起始位置與 3′-OH。
- 3\. **Deoxyribonucleoside triphosphates (dNTPs)**：提供合成 DNA 所需的 nucleotides，同時提供反應所需能量。


---

## chapter 21
### 1\. What is the _Tetrahymena_ specie-specific telomere sequence? And what is the TRF1 and TRF2 proteins binding sites?
- _Tetrahymena_ 的 telomere repeat sequence 是：

$$\boxed{5'-TTGGGG-3'}$$

- 也就是由 **TTGGGG** 這 6 個 nucleotides 組成的 tandem repeats
- 而人類的 TRF1 和 TRF2 都會直接結合 telomeric double-stranded DNA。

| Protein | Binding site | 主要功能 |
| --- | --- | --- |
| **TRF1** | Double-stranded TTAGGG repeats | 調控 telomere length，避免 telomere 過度延長 |
| **TRF2** | Double-stranded TTAGGG repeats | 促進 T-loop formation，保護 chromosome ends，避免被誤認為 DNA double-strand breaks |

### 2\. What is the β clamp, and how do the γ complex and ATP make it work on the lagging strand?

#### β clamp 是什麼？
- β clamp 是由兩個 β subunits 組成的環狀蛋白質，像一個 DNA 甜甜圈
- 它環繞 DNA，讓 DNA polymerase III 不容易從 DNA 上脫落
- 因此它的功能是 **increasing DNA polymerase processivity（提高 DNA 合成的持續性）**

![image alt](https://raw.githubusercontent.com/Jacklyn301/image_bank/main/structure_of_sliding_clamp_in_replisome_0521.png)

- $\gamma$ complex 是 **clamp loader（夾鉗裝載複合體）**，負責把 β clamp 裝到 DNA 上。
  - 1\. **ATP binding**：γ complex 結合 ATP，產生構形變化
  - 2\. **Clamp opening**：γ complex 打開 β clamp 的環狀結構
  - 3\. **Clamp loading**：將打開的 β clamp 放到 primer-template junction，也就是新 RNA primer 與 DNA template 的交界處
  - 4\. **ATP hydrolysis**：ATP 水解促使 clamp loader 改變構形並釋放 β clamp
  - 5\. **DNA synthesis**：DNA polymerase III 與 β clamp 結合，開始延伸 Okazaki fragment

### 3\. What is the minimal length of _E. coli_ oriC from deletion mapping, and what does DnaA bind?
- The minimal size of OriC sequence is **245-bp long**
- 有四個拷貝的9-mer: 

$$5’-TTATCCACA-3’$$

- **被DnaA結合**


### 4\. Explain how bacterial replication terminates and the daughter chromosomes are separated.
#### 複製叉相遇
- Tus-Ter system 會形成一個 **replication fork trap**：
  - Replication fork 從允許的方向接近 Ter site 時，可以通過。
  - 從相反方向接近時，Tus-Ter complex 會阻止 DnaB helicase 前進，使 replication fork 停止。
- 因此，兩個 replication forks 最後會在 termination region 相遇，完成 DNA replication

> [!Tip]
> - TerA-TerF 會結合在 22bp的 terminator site 上面

- E. coli 的 chromosome 是 circular DNA，複製完成後，兩條 daughter chromosomes 可能像兩個互相套住的圓環
- 這種結構稱為 **Catenanes**
- **Topoisomerase IV 進行 decatenation**
  - Topoisomerase IV 是 bacterial type II topoisomerase。
  - 它會暫時切開一段 double-stranded DNA。
  - 讓另一段 double-stranded DNA 穿過切口。
  - 再重新接合 DNA。
- 藉由這個 strand-passage mechanism，將互相連接的 daughter chromosomes 分開

![image](https://cdn.prod.website-files.com/63dc099d352018653241b1a7/63fe9d93692391ac6f0a6150_image3.png)


### 5\. Which pairing of processivity factor and organism are correct? (Multiple Choice)

-  A. PCNA dimer, _E. coli_
-  B. β clamp trimer, yeast
-  C. β clamp dimer, _E. coli_; 
-  D. PCNA trimer, eukaryotes
-  E. γ complex, eukaryotes only

| 選項  | 判斷  | 原因  |
| --- | --- | --- |
| A. PCNA dimer, _E. coli_ | ❌   | PCNA 是 eukaryotic sliding clamp，不是 _E. coli_ 的主要 processivity factor。 |
| B. β clamp trimer, yeast | ❌   | β clamp 是細菌的 sliding clamp，而且是 **dimer**。 |
| C. β clamp dimer, _E. coli_ | ✅  | _E. coli_ 的 β clamp 由兩個相同 subunits 組成。 |
| D. PCNA trimer, eukaryotes | ✅  | PCNA 是 eukaryotic sliding clamp，由三個相同 subunits 組成。 |
| E. γ complex, eukaryotes only | ❌   | γ complex 是細菌的 clamp loader，不是 eukaryotes only。 |



---

## chapter 22
### 1\. What is the Chi (χ) sequence recognized by RecBCD? And what is the “RuvC” preferential cutting site?
- $\chi$ sequence 的樣子通常為: 

$$5’-GCTGGTG-3’$$

- RuvC偏好在 Holliday Junction 上面製造 nick，從而產生recombination

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_for_the_interaction_between_RuvC_and_a_Holliday_junction_1220.png)


### 2\. Explain what RecA does in presynapsis, synapsis, and postsynapsis. Why is ATP hydrolysis needed?

#### Presynapsis
- DNA 發生斷裂後，經過 resection 產生 **single-stranded DNA**。
- RecA 會結合 ssDNA，形成 **RecA-ssDNA nucleoprotein filament**。
- 這個 filament 讓 ssDNA 準備好尋找 homologous DNA sequence。
    

#### Synapsis
- RecA-ssDNA filament 搜尋 homologous double-stranded DNA 
- 找到相同或高度相似的 DNA sequence 後，RecA 促進 homologous pairing。
- 接著發生 **strand invasion**：原本的 ssDNA 進入 homologous dsDNA，並與其中一條互補股配對
- 原本的 DNA strand 被排擠，形成 D-loop（displacement loop）
    

#### Postsynapsis
- RecA 促進 DNA strand exchange 的延伸。
- 原本配對的 DNA strand 被逐漸取代，形成新的 homologous DNA pairing。
- 後續由其他蛋白質參與 Holliday junction processing、DNA synthesis 和 resolution，完成 homologous recombination。

> [!Tip]
> **為什麼需要 ATP hydrolysis**
> - ATP binding 有助於形成活性 filament，而 ATP hydrolysis 則參與 filament turnover ，促進 RecA 從 DNA 上解離，使後續 DNA processing 得以進行

### 3\. List the four essential steps shared by homologous recombination mechanisms.
- 所有的都要有這四步: 
  - 1\. 兩個 homologous DNA pair
  - 2\. 打斷兩條 homologous strand
  - 3\. 重新生成 phosphodiester bonds ，組合兩條 homologous strands;
  - 4\. 打斷另外兩股，並接合起他們，形成另一個 phosphodiester bonds

### 4\. Which enzyme is required for double-strand break (DSB) in eukaryotic homologous recombination and how does it work?
- 在 meiosis 中，酵母利用 **Spo11** 主動製造 double-strand breaks
- Spo11 是 topoisomerase VI-related protein，利用 active-site tyrosine 攻擊 DNA phosphodiester backbone。
  - DNA 兩條 strands 都被切開。
  - 每一個 DNA end 的 5′ 端都會與 Spo11 形成 covalent linkage。
  - 產生 Spo11-bound DSB。
- 接下來要解決一個問題：
- Spo11 還黏在 DNA 的 5′ ends 上，DNA 要怎麼進行 homologous recombination？
- 酵母會利用：
  - Mre11
  - Rad50
  - Xrs2
- 這三個蛋白組成 MRX complex，協助 DSB end processing

### 5. Which of the following statement is **True**?

- A. Telomeres is synthesis by a RNA-dependent DNA polymerase called telomerase
- B. Telomeres contain short repetitive sequences with a high AT-rich content
- C. Telomerase coupling a guide RNA template to create terminal repeat sequences
- D. Telomerase can bind to Tus monomers to terminate _E. coli_ replication
- E. The end of telomeres contain closed circle structure to form a “T-loop”

| 選項  | 判斷  | 原因  |
| --- | --- | --- |
| A   | **True** | Telomerase 是 RNA-dependent DNA polymerase，利用 RNA template 合成 telomeric DNA。 |
| B   | False | Telomere 是短的重複序列，但通常是 **G-rich**，不是 AT-rich。 |
| C   | **True** | Telomerase 利用自身攜帶的 RNA template 合成 telomere repeat sequences。 |
| D   | False | Tus 是細菌 E. coli replication termination 的蛋白質，與 telomerase 無關。 |
| E   | **True** | Telomere 的末端可以形成 T-loop，讓 3′ single-stranded overhang 侵入雙股 telomeric DNA，形成環狀結構。 |


  

## chapter 24

### 1\. What are the sequence of CpG islands (HTF islands), and how can they be used to find genes? 
- CpG islands 是 DNA 上富含 **Cytosine-phosphate-Guanine（CpG）** dinucleotides 的區域。
  - GC-rich：具有較高的 G+C content
  - CpG-rich：CpG dinucleotide 的出現頻率高於一般基因組 DNA
  - 通常長度約為數百至數千個 base pairs
  - 常出現在 genes 的 **promoter regions**，尤其是 housekeeping genes 的 promoters
- 透過尋找這些區域，可以協助定位可能的基因及其啟動子。此外，CpG islands 的 methylation 狀態也能用來研究基因表現調控。


> [!Tip]
> - 除此之外，**癌症不一定要透過 DNA sequence mutation 才能讓某個 gene 失去功能，也可以透過 epigenetic modification 將 gene 關閉** 🐱



### 2\. Compare YAC and BAC vectors in terms of structure, insert capacity, and stability.

#### **YAC vs. BAC**

| 比較項目 | YAC（Yeast Artificial Chromosome） | BAC（Bacterial Artificial Chromosome） |
| --- | --- | --- |
| 宿主（Host） | Yeast（酵母菌） | _E. coli_（大腸桿菌） |
| 結構（Structure） | 具有 ARS（replication origin）、CEN（centromere）、TEL（telomeres） | 具有 F-factor origin、replication control elements |
| Insert capacity | 約 0.7-10Mb | 約 150-300 kb |
| 穩定性（Stability） | 較低，容易發生 chimerism（嵌合）及重組 | 較高，較不容易發生重組或 DNA rearrangement |


### 3\. What is the largest repeat units in Chromosome 22?
- 最大的repeat unit 是 **Alu（SINE）**
- Alu 大約 280 bp，屬於 Short Interspersed Nuclear Elements（SINEs）[^1]

[^1]: https://www.nature.com/articles/990031

| Repeat type | 數量  | Genome coverage |
| --- | --- | --- |
| **Alu** | 20,188 | 16.80% |
| LINE1 | 8,043 | 9.73% |
| MIR | 8,426 | 3.18% |
| LINE2 | 6,381 | 3.81% |
| MER | 3,757 | 2.28% |


### 4\. What is the first sequenced genome? And which organism has the smallest sequenced bacterial genome?
- 第一個被定序的就是Sanger的病毒，也就是 

$$Phage\ \phi X174$$ 

- 其基因組很小，大約5375 bp，1977 年定序完畢
- 而基因組最小的生物是*Mycoplasma genitalium*
  - 屬於 Mollicutes class，No Cell wall
  - 基因組非常小，約 **580 kb**，在 1995 年定序完畢

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Mycoplasma_genitalium_bacteria_SEM.jpg)

### 5. Compare the clone-by-clone strategy of the public Human Genome Project with Celera's shotgun strategy.
#### Clone-by-clone strategy
- 1\. 將 human genomic DNA 切成大型 DNA fragments
- 2\. 插入 **BAC（Bacterial Artificial Chromosome）vectors**
- 3\. 將 BAC 放入 _E. coli_，利用細菌增殖大量複製這些 DNA fragments
- 4\. 建立 overlapping BAC clones 的 physical map，找出它們在 chromosome 上的位置
- 5\. 逐個 BAC clone 打碎成較小片段，進行 shotgun sequencing
- 6\. 組裝每個 BAC 的 sequence，再依照 BAC map 將它們拼成完整 genome

> [!Important]
> - **先定位大型片段，再逐個定序**

#### Whole-genome shotgun strategy
- 1\. 直接將整個 human genomic DNA 隨機切成大量 DNA fragments
- 2\. 建立不同大小的 DNA libraries，例如 plasmid libraries
- 3\. 對大量 fragments 進行 sequencing，取得 short reads
- 4\. 利用電腦分析 overlapping sequences，將 reads 組裝成 contigs
- 5\. 利用 **paired-end sequencing** 提供的兩端位置資訊，協助排列 contigs、建立 scaffolds
- 6\. 最後組裝成較完整的 genome sequence

> [!Important]
> - **先全部打碎、定序，再利用電腦拼回去**





