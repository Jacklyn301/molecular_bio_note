---
title: molecular_bio_2nd_exam-2

---

# molecular bio 2nd
## RNA splicing
### 讓我們回到 19XX 年... 🙂
#### size of nuclear RNA ≠ cytoplasmic RNA
- 我們目前知道這是因為剪切，所以細胞核裡面沒有修飾後的RNA自然跟細胞質中的不太一樣
- 很多更高級的eukaryote，會編碼mRNA跟tRNA，也有編碼rRNA的
- 只是在真核生物中，這些東西還包含一些以前被認為是垃圾的片段，也就是intron
- intron 跟 intron中間的區域，就是exon
- exons是最後在成熟的mRNA裡面會保留的東西
- mRNA裡面含有的exon數量 vary differently，目前發現的，有些似乎很少或是沒有intron (zero)，有些有好幾百個intron

> [!Note]
> - tRNA 通常沒有多少 intron，最多就一個

#### R-looping 實驗
- 研究者將成熟的RNA，跟原始DNA進行雜交，看看會發生甚麼事情
- 由於成熟 mRNA 已經沒有 introns
  - Exon sequences 可以和 DNA 上互補的區域配對
  - Introns 沒有出現在成熟 mRNA 中，因此無法形成 RNA-DNA hybrid
  - 原本的 DNA intron sequences 會以未配對的 loops 形式凸出來

> [!Note]
> - 在圖 b 中: 
>    - **紅色區域為 RNA hybrid**: 成熟 RNA 與 DNA 互補序列形成的 hybrid
>    - **黑色為 DNA**: DNA 上沒有與 RNA 配對的部分會形成 loop

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/R-looping_experiments_reveal_introns_in_adenovirus_1121.png)

#### 啥叫做splicing
- 通常分為好幾步: 
  - 初級轉錄物的產生: 這些mRNA precursor 依然包含 intron
  - 我們會稱呼這些在細胞核裡面的RNA門，集體統稱為hnRNAs
  - 接下來就是mRNA的成熟，成熟的其中一步就包含檢intron，這也被稱為RNA splicing 

#### Splicing signals
- Spliceosome 並不是隨便找一段 RNA 就剪
- 它必須辨認 **pre-mRNA 上特定的 sequence signals**，才能正確判斷 intron 的起點、終點與剪接位置
- 在典型的 nuclear pre-mRNA 中，有幾個重要的 consensus sequences...

##### 大致長相

$$exon\quad |\quad GU-intron-AG\quad |\quad exon$$

- GU: intron 開始的地方
- AG: intron 結束的地方

##### Branchpoint
- Intron 中間還有一個重要位置，叫做 branchpoint
- 它通常包含一個重要的 Adenosine（A）

##### 為什麼 mutation 會出問題？
- 想像原本的 GU 突變掉了
- 細胞可能認不出 intron 的起點，結果...
  - 剪錯位置
  - 把 exon 一起剪掉
  - intron 沒有被正常移除
- 這就是 abnormal splicing

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/RNA_sequencing_signaling_1121.jfif)

#### 先轉錄後再切
##### Panel (a): Intron 還存在於 RNA 中
- 可以看到一段尚未完成剪接的 RNA 結構
- 這時候...
  - Exon 已經被轉錄出來
  - Intron 也已經被轉錄出來
  - RNA 尚未完成 splicing
- 也就是說，細胞一開始產生的是完整的 pre-mRNA，而不是直接產生沒有 intron 的 mature mRNA。
##### Panel (b):  Intron 被剪接後
- 特別標示了 Intron loop
- 這個結構代表 intron 在 splicing 過程中形成的 lariat structure (套索結構)
  - Branchpoint A 的 2′-OH 攻擊 5′ splice site。
  - Intron 的 5′ end 與 branchpoint A 形成特殊的 2′-5′ phosphodiester bond
  - Intron 形成 lariat
  - 接著兩側 exon ligation，intron lariat 被釋放

> [!Tip]
> - 我們能觀察到包含 intron sequence 的 RNA，以及形成 lariat 的剪接中間產物
> - 這表示 intron 並不是在 DNA transcription 階段就被跳過，而是先成為 RNA transcript 的一部分，之後才透過 splicing reaction 移除

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/R-looping_experiment_in_which_the_mouse_globin_mRNA_precursor_was_hybridized_to_a_cloned_mouse_beta-globin_gene_1121.png)

#### 不只是剪切
- Splicing 不只是移除 introns，它還能透過招募 Exon Junction Complex（EJC），促進後續 gene expression，尤其是 translation
- ELJ黏起來，當永遠的跟屁蟲的概念? 🙂
  - Spliceosome 完成 exon ligation 後，EJC 被沉積在 mRNA 上
  - EJC 可以與其他 mRNA-binding proteins 互動，例如與 mRNA export、translation regulation 有關的因子
  - EJC 參與 mRNA 從 nucleus 輸送到 cytoplasm，也能影響後續 translation
  - 其中一個重要機制是 EJC 與 translation initiation machinery 的互動，可以提高某些 mRNA 的 translation efficiency

### 機制說明時間
#### 實驗試試看

- 研究者將 RNA substrate 在不同 incubation times（0、15、30、60、120、180 min）下進行反應，再利用 electrophoresis 分析不同 RNA products。
- 各 band 代表：


|RNA species|中文解釋|
|----|---|
|Pre|尚未剪接的原始 pre-mRNA|
|Intron-exon 2|第一次 transesterification 後形成的 lariat intermediate，intron 仍與 exon 2 相連|
|Intron|完成剪接後釋放的 intron lariat|
|Spliced exons + intron 2|第一個 intron 已移除，但第二個 intron 尚未剪除的 RNA|
|Spliced exons|完成剪接的 exon products|

- 右圖中，Graph 顯示各 RNA species 在不同 incubation times 中所占的比例（% of total）
  - **Intron-exon 2**（紫色）： 早期出現，之後逐漸減少，代表它是暫時性的 splicing intermediate，會隨後續反應而被消耗。
  - **Intron**（綠色）： 隨反應時間增加而累積，代表 intron lariat 被釋放。
  - **Spliced exons + intron 2**（紅色）： 隨時間增加，表示第一個 intron 已經完成剪接，但第二個 intron 仍保留。
  - **Spliced exons**（藍色）： 隨時間逐漸增加，代表後續剪接反應完成，形成成熟的 exon product。

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Time%20_course_of_intermediate_and_liberated_intron_appearance_1121.png)

- 此實驗顯示 **RNA splicing 是一個分階段進行的反應，而非一次完成**
  - 第一次 transesterification：Branchpoint A 的 2′-OH 攻擊 5′ splice site，形成 intron lariat intermediate
  - 第二次 transesterification：Exon 1 的 3′-OH 攻擊 3′ splice site，使相鄰 exons ligation，並釋放 intron lariat
  - 若 RNA 含有多個 introns，則不同 introns 可以依序完成剪接，產生部分剪接及完全剪接的 RNA products

> [!Tip]
> - 透過不同 RNA intermediates 在時間上的出現與消失，可以推測 RNA splicing 的反應順序，並證明剪接過程包含可辨認的中間產物。

#### another experiment
> [!Tip]
> - Spliceosome 怎麼知道應該使用哪一個 AG 作為 3′ splice site？🤔

- Langford 和 Gallwitz 在 1983 年研究的是 yeast actin gene intron，他們透過改造 intron 的 DNA sequence，觀察 RNA 最後如何被剪接
- 先認識圖中的顏色...
  - 🔵：Exon 1
  - 🔴：Conserved intron sequence
  - 🟡：Exon 2
  - 🩷：人工插入的 DNA sequence

##### Mutant #1：刪除紅色區域
> [!Note]
> - [ ] spliced
> - [x] not spliced
> - [ ] Aberrantly spliced


- RNA 無法正常進行 splicing
- 因此，紅色區域對 yeast actin intron 的正常剪接是必要的
- 光有兩端的 splice-site sequences，並不足以保證正常剪接

> [!Tip]
> - 備註: 其實這個紅色的區域，就包含**specific A** !!!

##### Mutant #2：在紅色區域下游插入新序列

> [!Note]
> - [ ] spliced
> - [ ] not spliced
> - [x] Aberrantly spliced

- 這次研究者沒有刪除紅色區域，而是在它下游、原本 3′ splice site 前面插入一段新的 DNA sequence。插入片段中含有一個新的 AG。
- 結果非常有意思：
  - Splicing 仍然能發生。
  - 但 spliceosome 沒有使用原本正常的 3′ splice site。
  - 它改用插入片段中的 AG 作為新的剪接位置。
  - 也就是切錯位置啦 🤣🤣
- 這表示紅色 conserved sequence 仍然具有功能，而且可以協助選擇它下游的 AG

##### Mutant #3：把紅色區域移到 exon 2

> [!Note]
> - [ ] spliced
> - [ ] not spliced
> - [x] Aberrantly spliced

- 研究者把紅色 conserved sequence 從原本的 intron 位置移到下游的 exon 2 裡面。結果...
  - Splicing 仍然發生。
  - 原本的正常 3′ splice site 不再是最終使用的位置。
  - RNA 改用移動後的 conserved sequence 下游第一個 AG。
- 也就是說，即使紅色序列被移到原本的 exon 區域，它仍然能影響下游 AG 的選擇。

> [!Note]
> - 進一步研究下來，這個specific A保守序列，通常為: 
> 
> $$ -UACUAAC- $$

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/demonstration_of_a_critical_signal_within_a_yeast_intron--experiment_made_by_Langford_and_Gallwitz_1122.png)

#### Spliceosome
- Spliceosome 是一個由 snRNPs 和其他 proteins 組成的動態分子機器，負責辨認 pre-mRNA 的 splice sites，移除 intron，並把 exons 接起來
- 核心由五種 snRNPs（small nuclear ribonucleoproteins）組成：

|snRNP|主要工作|
|---|---|
|U1|辨認 5′ splice site|
|U2|辨認 branchpoint sequence|
|U4|暫時抑制 U6 的活性|
|U5|協助排列兩側 exons，讓它們接合|
|U6|參與形成催化中心，執行 splicing reactions|

- 酵母的spliceosome 大概40S，哺乳動物大概 60S

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/recognition_of_a_typical_mammalian_pre-mRNA_intron_by_RNAs_and_proteins_1122.png)

##### Spliceosome 如何組裝
- **辨認 5′ splice site**
   - U1 snRNA 透過 base pairing 辨認 pre-mRNA 上的 5′ splice site
   - 典型 intron 以 GU 開始
   - 這一步相當於先找到 intron 的入口
- **辨認 branchpoint**
   - U2 snRNP 會辨認 branchpoint sequence
   - 它與 branchpoint 附近的 RNA 配對，但會讓關鍵的 branchpoint A 保持突出 (bulged out)
   - 因為這個 A 的 2′-OH 必須能夠參與第一個 transesterification reaction
- **形成 pre-catalytic spliceosome**
   - U4、U6、U5 會以 **tri-snRNP** 的形式加入
   - 此時 spliceosome 已經包含五種主要 snRNPs，但還沒有進入真正的催化狀態 
- **兩次 Transesterification**
   - Branchpoint A 的 2′-OH 攻擊 5′ splice site，Exon 1 與 intron 分離
   - 同時 Intron 的 5′ end 與 branchpoint A 形成 2′-5′ phosphodiester bond
   - 產生 lariat intermediate
   - 接下來，Exon 1 新產生的 3′-OH 攻擊 3′ splice site。
   - Exon 1 和 Exon 2 接合，Intron lariat 被釋放，產生 spliced mRNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/regulation_of_pre-mRNA_splicing_1122.jfif)



<iframe src="https://Jacklyn301.github.io/molecular_model/6AHD_The%20Cryo-EM%20Structure%20of%20Human%20Pre-catalytic%20Spliceosome%20(B%20complex)%20at%203.8%20angstrom%20resolution.html" width="100%" height="600px"></iframe>

#### 選擇性剪切 and U1 snRNP
> [!Tip]
> - 同一個 gene，如何透過選擇不同的 5′ splice sites，產生不同長度的 mRNA? 🤔

- 我們可以看到下圖的三個例子，三種 mRNA **都使用黃色區域前方的同一個 3′ splice site**
- 但是，它們各使用了三種不同的 5′ splice sites
  - 🔴 9S: 使用紅色區域的左端作為 5′ splice site
  - 🟠 12S: 使用橘色區域的左端作為 5′ splice site
  - 🔵 13S: 使用藍色區域的左端作為 5′ splice site
- 三種 mRNA 都會接到黃色區域，但因為選擇的 5′ splice site 不同，所以被保留在成熟 mRNA 中的上游 exon 長度也不同

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/splicing_scheme_of_adenovirus_E1A_gene_and_RNase_protection_assay_to_detect_each_spliced_product_1122.png)

##### 遺傳抑制實驗
> [!Tip]
> - 如果破壞 mRNA 和 U1 snRNA 之間的互補配對，splicing 就會出問題嗎？如果再把 U1 snRNA 改成能重新配對的版本，能不能救回 splicing？ 😗

- Yuan Zhuang and Alan Weiner 就嘗試做了這個實驗
- 這種實驗叫做 compensatory mutation experiment，非常適合用來證明兩條 RNA 之間的 base pairing 是否具有功能上的重要性
- 以 12S splice-site mutation 跟 hr440 mRNA 為例: 
  - **Wild-type mRNA precursor**: 有正常的 5′ splice-site sequence
  - **Wild-type U1 snRNA**: 與它形成互補配對
  - **Mutant hr440**: mRNA 的 splice-site sequence 發生 mutation，造成部分鹼基不再匹配
  - **Mutant U1 snRNA (U14u)**: 研究者再改變 U1 snRNA 的序列，使它重新與 hr440 mRNA 配對

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/alignment_of_wild-type_and_mutant_5-prime-splice_sites_with_wild-type_and_mutant_U1_snRNAs--experiment_made_by_Yuan-Zhuang_and_Alan_Weiner_1122.png)

- 結果分析利用跑膠呈現，參考如下: 

|Lane|實驗條件|目的|
|---|---|---|
|2|**Mock**|實驗背景／對照|
|3|**E1Awt**|Wild-type splicing control|
|4|**hr440**|觀察 12S splice-site mutation 的影響|
|5|**hr440 + U1-4u**|測試12S的補償性 U1 mutation 能否救回剪接|
|6|**pm1114**|觀察 13S splice-site mutation 的影響|
|7|**pm1114 + U1-6a**|測試13S的補償性 U1 mutation|

- 最值得比較的是: 
  - Lane 4 vs. Lane 5
  - Lane 6 vs. Lane 7
- 當 mRNA splice site 發生 mutation，正常的 U1 配對受到破壞，splicing products 會改變
- 但當研究者再改變 U1 snRNA，使它恢復與 mutant mRNA 的互補配對，原本受到影響的 splicing pattern 就能獲得恢復 (對比一下lane 3 的 wild-type，可以看到12S and 13S 的產物，尤其是 Lane 5 的恢復，特別明顯 😏)
- **裡面唯一一個看起來比較遜的，就是lane 7，有救比沒救還差** 🤣🤣💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/results_of_RNase_protection_assay_to_test_U1suRNP_splice_ability--experiment_made_by_Zhuang_and_Weiner_1122.png)

> [!Important]
> - U1 snRNA 能夠辨認 5′ splice site，**不代表 spliceosome 就一定能完成 splicing**
> - U1 snRNA 會跟那個 `5′-AG | GUAAGU-3′` 區域的序列互補，但是只有他一個傢伙是不可能完成所有工作的 🙂
> - 這也能間接說明為什麼並不是完全能rescue

#### U6 snRNP
- U6 snRNA 會透過互補鹼基配對，與 intron 的 5′ splice-site 附近區域結合
- intron 的 `UGU` 會和U6 snRNA的 `ACA` 配對

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_interaction_between_a_yeast_5-prime-splice_site_and_U6_snRNA_1122.png)

- 我們知道在形成套索結構時，Branch-point A 的 2′-OH 攻擊 5′ splice site，形成 2′–5′ phosphodiester bond
- U6 和 intron 5′ end 的配對不是 lariat 形成後才出現的結果，相反的，**它在第一步反應發生之前就已經建立**
- 除此之外，U2 和 U6 snRNA 會透過 RNA–RNA base pairing 形成重要的 interaction network
- U2–U6 interaction 不只是兩條 RNA 黏在一起而已，它**參與建立 spliceosome 的 catalytic center**，通常來說: 
  - U6 和 intron 5′ end 配對
  - U6 和 U2 snRNA 配對
  - 兩者共同參與組織 RNA-based catalytic center

> [!Tip]
> - 在微觀上，**pre-mRNA、U6、U2就是纏在一起的** 😏
> - 而在哺乳動物身上，U2 跟 U6 會形成兩個helix: 
>   - **helix I**: 最主要負責splicing的區域
>   - **helix II**: 5'-U2 + 3'-U6，哺乳動物中的splicing輔助區域

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/overall_structure_of_the_RNA_elements_in_the_Chlamydomonas_C-star_complex_1122.webp)

<iframe src="https://Jacklyn301.github.io/molecular_model/8XI2_Cryo-EM%20structure%20of%20the%20Chlamydomonas%20C-star%20complex.html" width="100%" height="600px"></iframe>


#### what about U2??
> [!Tip]
> - Q: U2 既然可以跟pre-mRNA配對，那具體來說結合誰啊? 
> - A: 答案很簡單明瞭: 就是**specific A !!**

- Christine Guthrie 姊姊們做了相關實驗證明這一點 🐱

##### 我們先看圖 (b) 的 wild-type
- Branchpoint sequence (intron):  `5′-UACUAACA-3′`
- U2 snRNA (注意方向相反): `3′-AUGAUGU-5′`
- 它們透過反平行互補配對，但這裡有個重點: 

> [!Important]
> - 圖中間的 **branchpoint A 不參與配對，而是突出來，形成 bulged adenosine** 😲

- 為什麼 A 要突出來？因為這個 A 就是稍後執行第一個 transesterification reaction 的關鍵核苷酸
- 它的 2′-OH 會攻擊 5′ splice site，形成 **2'-5' phosphodiester bond**，最後產生 intron lariat
- 所以 U2 和 branchpoint 序列配對時，並不是要把整段 RNA 完全配對，而是刻意讓 branchpoint A 保持 bulged-out conformation

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/overall_structure_of_the_U2_snRNA%E2%80%93BPS_RNA_and_a_comparison_with_A-form_RNA--Berglund%2C_J.A.%2C_Rosbash%2C_M.%2C_%26_Schultz%2C_S.C._(2001)_1122.png)


##### 第一組：A256 mutation
- 原本 branchpoint 序列的某個位置發生 mutation:
  - Intron: A256 mutation
  - U2: 維持 wild-type
> [!Note]
> - 這會破壞原本的 base pairing

- 接著研究者也改變 U2: 
  - Intron: 保留 A256 mutation
  - U2: 引入 U37 suppressor mutation
> [!Note]
> - 能重新建立互補配對 (**rescue !!**)

##### 第二組：A257 mutation
- 同樣的設計...
  - Intron: A257 mutation
  - U2: wild-type
- 實驗完後，接下來...
  - Intron: A257 mutation
  - U2: U36 suppressor mutation
> [!Note]
> - 再透過 compensatory mutation 恢復 base pairing
> - 又又又一次rescue 成功 **(👉ﾟヮﾟ)👉**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/base_pairing_between_yeast_U2_and_yeast_branchpoint_sequences--experiment_made_by_Christine_Guthrie_1122.png)

#### U5 snRNP
> [!Tip]
> - U5 就像是 spliceosome 裡的「exon alignment assistant」，負責把兩側 exon 的末端對好

- U5 會協助兩側 exon 的末端靠近，讓第二次 transesterification reaction 能順利進行

##### 實驗整理
- 下圖呈現**第一次 transesterification 已經完成，準備進行第二次反應**的狀態
  - Exon 1（藍色）已經與 intron 分離，末端具有自由的 3′-OH。
  - Intron 已經形成 lariat。
  - Exon 2（黃色）仍然連接在 intron 的 3′ 端。
- 第二次反應需要 Exon 1 的 3′-OH 攻擊 Exon 2 前方的 3′ splice site，完成 exon ligation
- 圖中的紅色粗體 U 是研究者刻意引入的 4-thiouridine（4-thioU）。
- 它是一種經過修飾的 uridine，可以在適當的 UV 照射條件下，與附近的分子形成共價交聯 (欸嘿是不是很熟悉阿 😗😗)
- 因此研究者在特定位置將 RNA nucleotide 替換成 4-thioU，並且讓 RNA substrate 進入 spliceosome

##### 結果...
- 圖中 intron 5′ 端附近的 4-thioU，與 U6 snRNA 形成 cross-link
  - 這表示 U6 位於 5′ splice-site 附近
- 圖中 U5 與 exon 末端附近的 4-thioU 形成 cross-links， U5 接觸的位置包含...
  - Exon 1 的末端附近
  - Exon 2 的起始端附近
- 這支持 U5 能夠透過直接和這兩個 exon 互動，協助兩個 exon ends 保持在適當的位置

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/U5_and_U6_interactions_with_the_splicing_substrates_revealed_by_4-thioU_cross-linking--experiment_made_by_Sontheimer_and_Steitz_1123.png)

#### U4 snRNP
> [!Tip]
> - U4 會跟U6產生base pair，暫時抑制 U6，避免 U6 太早進入催化構形。等 spliceosome 的其他部分組裝完成後，U4 才會離開，讓 U6 重新排列並參與催化中心的形成

- 我們剛剛已經知道，U6 是 spliceosome 裡非常重要的 catalytic RNA，它會與 U2 snRNA 形成 RNA-RNA interactions，組成催化中心的重要結構，參與兩次 transesterification reactions
- 但問題來了...
  - U6 如果太早與其他 RNA 配對、形成活性構形，會干擾 spliceosome 的正確組裝
  - 因此細胞需要一種方式，讓 U6 在適當時機才進入催化狀態，在適當時機到來之前，先睡覺 🙂
- U4 snRNA 會與 U6 snRNA 形成 **extensive base pairing**
- 這個 U4/U6 duplex 有兩個重要效果...
  - 限制 U6 的 RNA 結構與構形
  - 暫時阻止 U6 與 U2 形成催化中心所需的 RNA interaction

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/U4-snRNP_regulate_spliceosome_structure_and_U6_activity_by_forming_base_pairing_with_U6_to_stop_it_from_interacting_with_U2_1123.jfif)

#### 小小整理 🐱
![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/process_of_spliceosome_assembly_1123.jpg)

|snRNP|圖中的位置與互動|
|----|---|
|U1|初期結合接近 5′ exon 的 splice site|
|U2|結合 branchpoint，讓 A bulge out|
|U4|與 U6 配對，暫時抑制 U6|
|U5|接觸並排列 exon ends|
|U6|後期取代 U1，並與 U2 形成催化中心|

> [!Important]
> ##### 必考在這裡 !! 🐱
> - [ ] 和 5' 或是 3' 要剪切位點的共有序列完全互補: **U1、U5、U6**
> - [ ] 和 branchpoint 的共有序列形成鹼基配對: U2、U6
> - [ ] 維持spliceosome結構: U4

#### 當你開始試著背cycle... 🫠
- 1️⃣ U1 snRNP 接在5'ss，也就是靠近5'的 exon 切點附近
- 2️⃣ 消耗一ATP，U2 snRNP 接在branchpoint 的 A
- 3️⃣ 三姊妹: U5、U6、U4 到來，U4 snRNP 鎖著 U6
- 4️⃣ U1 先離開，同時解鎖 U6，U4 工作完畢
- 5️⃣ U2 + U6 互補，切割活性中心
- 6️⃣ 消耗ATP，U2 使 intron 形成套索結構 (截斷 5'ss)
- 7️⃣ U5 連接兩個 exons，任務完成

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/the_process_of_spliceosome_cycle_1123.png)

#### Sm doughnut 到底是什麼？
- 它是由七種 Sm proteins 組成的環狀結構: SmB/B′、SmD1、SmD2、SmD3、SmE、SmF、SmG
- 這七個蛋白質組成一個 heptameric ring，讓 U1 snRNA 穿過中央的孔洞
- 他有穩定**U1 snRNA** 的功能，避免snRNA被酵素分解
- 當然，它不只是讓 U1 snRNA 活下來，還幫助它成為能夠進入 nucleus、參與 spliceosome assembly 的成熟 snRNP

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/structure_of_U1_snRNP_and_Sm_protein_ring_1123.png)

### Commitment, Splice Site Selection, and Alternative Splicing
- Spliceosome 在決定如何剪接 pre-mRNA 時，需要先辨認哪些區域應該被保留、哪些區域應該被移除
- 這個辨認過程可以有兩種策略...

#### Exon definition: 以 exon 為辨識單位
- 假如說你的基因長這樣...

```text
Intron 1 hen 長... | 短 Exon | Intron 2 hen 長...
🙂🙂
```

- 此時...
  - U2AF 與上游 intron 的 3′ splice site 互動
  - U1 snRNP 與下游 intron 的 5′ splice site 互動
    
> [!Tip]
> - 也就是跨越一個 exon 建立辨識複合體

#### Intron definition: 以 intron 為辨識單位
- 如果基因長成...

```text
Exon 1 | 短的 Intron | Exon 2
🐱🐱
```

- 這時，splicing factors 會跨越 intron 進行互動: 
  - U1 snRNP 辨認 intron 的 5′ splice site
  - U2AF 辨認 intron 的 3′ splice-site region
  - U2 被招募到 branchpoint

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/model_of_intron_definition_and_exon_definition_in_RNA_splicing.jfif)

#### 比較下 😗


|  選項  | Exon definition | Intron definition |
| --- | --- | --- |
| 辨識單位 | Exon | Intron |
| 跨越哪個區域？ | Exon | Intron |
| 主要互動 | 上游 3′SS 與下游 5′SS | 同一 intron 的 5′SS 與 3′SS |
| 常見情境 | 脊椎動物較長的 introns | 較短的 introns，例如許多酵母 introns |

#### 當 spliceosome 手殘 (或是故意) 切錯... 🙂
##### Exon skipping
- 在 exon definition 模式下，splicing machinery 會跨越一個 exon，辨認它兩側的 splice sites
- 底下圖中黃色 exon 的辨認失敗，沒有順利找到切點，因此最後只剩藍色 ── 紅色的 mature mRNA

##### Intron retention
- splicing machinery 會跨越同一個 intron，辨認它兩端的 splice sites
- 但是在底下圖中...
  - 藍色 exon 與黃色 exon 之間的 intron: 成功辨認並移除
  - 黃色 exon 與紅色 exon 之間的 intron: 辨認失敗
- 因此最後的mature mRNA 的紅色跟黃色之間多了一段intron沒切掉

##### cryptic splice site (aka 未知的切點跑出來)
- 原本 spliceosome 應該辨認正確的 exon 邊界，黃色 exon 兩側都有正常的 splice-site signals，讓它能夠被正確辨認
- 現在黃色 exon 附近有一個額外的候選剪接位置 🫠
- 這個位置可能是...
  - 本來就存在，但通常不被使用的 cryptic site
  - 因為 mutation 改變了序列，使它被 spliceosome 辨認 (WTF)
    
> [!Important]
> - 因此，Spliceosome 使用了錯誤的位置 💀

- 原本應該使用正常 splice site，卻改用 cryptic splice site
- 結果就是**剪接邊界發生偏移**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/analysis_of_exon_vs._intron_definition_1123.png)

#### 甚麼是 Commitment? 🤔
> [!Tip]
> - **splicing commitment (剪接承諾)** 指的是Splicing machinery 已經辨認並選定特定的 splice sites，使這段 pre-mRNA 朝特定的剪切路徑前進

- 簡單說，就是 spliceosome 不只是碰到 RNA、試著辨認，而是逐漸確定: 「這裡就是我要剪接的位置。😎」

#### 實驗again
- Xiang-Dong Fu 在 1993 年做了一個實驗[^1]，想看看一些所謂的蛋白，可不可以促進commitment

> [!Tip]
> - 一個 SR protein 能不能單獨讓 pre-mRNA 進入 splicing pathway？
> - 不同的 pre-mRNA 是否需要不同的 SR proteins？😗🤔

- 作者研究了 SC35、其他 SR proteins，以及 human $\beta$ -globin pre-mRNA 來做實驗
- 當時已知 SR proteins 參與早期 spliceosome assembly，也會影響剪切位點的選擇
- 但有一個更細的問題... **SR protein 是否能在沒有其他 SR proteins 共同參與的情況下，單獨促使 pre-mRNA 形成 committed complex?**

[^1]: https://doi.org/10.1038/365082a0

##### part 1
- 作者設計了兩個步驟
  - 先讓 labeled pre-mRNA 在有或沒有 SC35 的條件下進行 preincubation
  - 再加入 nuclear extract，以及不同種類的 competitor RNA，反應 2 小時
- Competitor RNA 分成幾種：

| Competitor | 意義  |
| --- | --- |
| −   | 沒有加入 competitor |
| C1、C2 | 非特異性 RNA control |
| 5′SS | 含有 5′ splice-site sequence 的 RNA |
| 3′SS | 含有 3′ splice-site sequence 的 RNA |
| 5′SS + 3′SS | 同時含有兩種 splice-site sequences 的 RNA |

> [!Important]
> - Splicing 需要許多 factors，例如 U1 snRNP、U2AF、U2 snRNP 等
> 如果我們額外加入大量含有 splice-site sequence 的 RNA，它們會**競爭性地結合相關 splicing factors**
> - 但是如果已經有commitment，這些競爭性的RNA 不會影響 $\beta$ -globin pre-mRNA 的剪切
> - 這是一個篩選，去除那些沒有commitment 的 RNA !! 😏

- **Lane 2、3** 加入 nonspecific RNAs，但是mRNA 仍然可以產生，這表示不是隨便加入 RNA 就會抑制 splicing
- **lane 4** 由於加入含有 5′ splice-site sequence 的 competitor 後，mRNA band 幾乎消失
- 這代表 5′SS competitor 能有效干擾 β-globin pre-mRNA 的 splicing
- 接下來，**Lane 6、7、8 是重點...**
  - 這三組在加入 nuclear extract 和 competitor 之前，先進行了 SC35 preincubation
  - 結果，**即使加入5′SS、3′SS、還是 5′SS + 3′SS competitor，仍然可以觀察到 mRNA**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/commitment_of_the_human_beta-globin_pre-mRNA--experiment_made_by_Xiang-Dong_Fu_1123.png)

#### Branchpoint Bridging Protein 是什麼
- Abovich and Rosbash 在研究酵母時，發現一個在 commitment complex 常見的蛋白質: **BBP (Branchpoint Bridging Protein)**，原名 Msl5p
- 也是在這時發現了，intron 其實兩端可以連在一起，這也被稱為 cross-intron bridging

> [!Note]
> - U1 snRNP 在 intron 的 5′ 端，BBP 辨認 branchpoint，Mud2p 參與 intron 3′ 端的辨認
> - BBP 透過蛋白質互動，**協助把 intron 兩端連接起來**

- 他們用的是**Yeast two-hybrid assay**，利用兩個 fusion proteins 測試蛋白質之間是否互相作用
- 如果兩個蛋白質互相作用，兩個 domain 就會被帶到一起，啟動 lacZ reporter
- lacZ 表現後，X-gal 會產生藍色反應 🔵

| Activating-domain fusion | DNA-binding-domain fusion | result |
| --- | --- | --- |
| Mud2p | BBP | **Positive** |
| Prp40p | BBP | **Positive** |
| Prp8p | Prp40p | **Positive** |

- 而 Mud2p 與 Prp40p 沒有顯示出直接互動 (negative)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/yeast_two-hybrid_assays_for_interactions_between_BBP_and_other_proteins--experiment_made_by_Abovich_and_Rosbash_1123.png)

#### 那這跟 commitment 啥關係? 
- 如果只有 U1 認出 5′SS，並不代表整個 intron 已經被完整辨認。但是如果...
  - U1 snRNP 辨認 5′SS
  - BBP 辨認 branchpoint
  - BBP 與 Prp40p (U1 的亞基) 互動
  - BBP 與 Mud2p 互動
- 這些互動就能協助建立跨越 intron 的辨認複合體
- spliceosome 不只是分別找到幾個 RNA signals，而是開始把它們組織成一個具有正確空間與分子關係的功能單元

```mermaid
flowchart LR
  BBP([BBP])<-->|愛上|Mud2p([Mud2p])
  BBP<-->|愛上|Prp40p([Prp40p<br>U1])
  Prp40p<-->|愛上|Prp8p([U5<br>Prp8p])
  
  BBP-.->bp(branchpoint)
  Mud2p-.->3ss(3'SS)
  Prp40p-.->5ss(5'SS)
  
  subgraph pre-mRNA
   bp
   3ss
   5ss
  end
```

#### RNAP 也跟 spliceosome 有關??
- 以前課本常常畫成: 

```text
DNA → RNA (RNA polymerase) → RNA processing (spliceosome)
```

- 看起來像是兩個獨立步驟
- 但實際上在真核細胞裡，**轉錄 (transcription) 跟剪接 (splicing) 幾乎是同步進行的**
- 關鍵在於: **Rpb1的CTD尾巴**，各位還記得嗎? 就是序列上呈現出: 

```text
YSPTSPS YSPTSPS YSPTSPS YSPTSPS ...
😗😗
```

- 這傢伙不只呈現出轉錄的起始跟延伸，他也是轉錄過程中，重要的「分子施工鷹架」
- 上面會附著一堆RNA processing蛋白，例如...
  - capping enzyme
  - spliceosome相關蛋白
  - cleavage factors
  - polyA machinery
- 都可能被招募到CTD

> [!Note]
> - 當然，CTD 似乎跟促進 "exon definition" 的剪切有關係，而對 intron definition 似乎沒有影響

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_participation_of_CTD_in_exon_definition--experiment_made_by_Zeng_and_Berget_1124.png)


#### 可變基因剪切
- 最經典的例子就是抗體 😏
- Leroy Hood 等人就在 1980 年代做過這種實驗[^2]

[^2]: [doi: 10.1016/0092-8674(80)90617-0](https://doi.org/10.1016/0092-8674\(80\)90617-0)

- 作者研究的是 immunoglobulin $\mu$ heavy chain，也就是抗體的 $\mu$ chain
- 同一個 $\mu$ gene 可以產生兩種 mRNA...
  - $\mu m$ mRNA：編碼 membrane-bound μ heavy chain，讓 B cell 表面具有 membrane-bound immunoglobulin
  - $\mu s$ mRNA：編碼 secreted μ heavy chain，形成可分泌的抗體
- 論文中， $\mu$ gene 包含以下幾個東西: 

| Exon | 功能  |
| --- | --- |
| S   | Signal peptide，負責引導新生蛋白進入 ER |
| V   | Variable region，抗體可變區 |
| Cμ1 | Constant domain 1 |
| Cμ2 | Constant domain 2 |
| Cμ3 | Constant domain 3 |
| Cμ4 | Constant domain 4 |
| 黃色區域 | Secreted μ chain 的特異性 C-terminal coding region |
| 綠色區域 | Membrane anchor coding region |
| 紅色區域 | 3′ untranslated region（UTR） |

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/alternative_splicing_pattern_in_the_mouse_immunoglobulin-mu_heavy-chain_gene--experiment_made_by_Leroy_Hood_1124.png)

- 結果發現: 
  - **Secreted μ mRNA**: 保留黃色 secreted terminus 🟡
  - **Membrane-bound μ mRNA**: 保留綠色 membrane-anchor exon 🟢


| 選項 | Secreted μ | Membrane-bound μ |
| --- | --- | --- |
| Cμ1–Cμ4 | 保留  | 保留  |
| Secreted terminus 🟡 | 保留  | 不作為成熟 mRNA 的 coding region |
| Membrane anchor 🟢 | 不包含 | 包含  |
| Poly(A) site | 上游  | 下游  |
| 最終產物 | 可分泌抗體 | 膜結合型 immunoglobulin |

#### 當果蠅性別會影響時
> [!Tip]
> - 果蠅如何透過一連串 sex-specific alternative splicing，讓同一組基因在雌雄個體中產生不同的蛋白質? 

- 最重要的不是某個基因只存在於雌性或雄性，而是：

> Both sexes have the same genes, but they process their pre-mRNAs differently. (同個基因，但是剪切不同) 😗

- 整個調控級聯可以先記成: 

$$\boxed{Sxl \rightarrow tra \rightarrow dsx}$$

- 其中 Sxl 是最上游的性別調控因子，Tra 是中間的 splicing regulator，而 dsx 是下游決定性別特徵的重要 transcription factor

##### 第一層：Sxl（Sex-lethal）
- Sxl pre-mRNA 有 8 個 exon
  - 雌性會產生 functional Sxl protein: `1-2-4-5-6-7-8` (exon 3 被切掉)
  - 雄性則使用 default splicing: `1─2─3─4─5─6─7─8`

> [!Note]
> - Exon 3 含有 premature stop codon
> - **雄性最終沒有產生功能性 Sxl protein** 🫠

##### 第二層：tra（transformer）
- tra pre-mRNA 有四個 exon，轉錄受到 Sxl protein 調控
  - 雌性果蠅中，Sxl protein 會促進 tra 的 female-specific splicing: `1-3-4` (exon 2 被切掉)
  - 雄性沒有 functional Sxl，因此 tra 使用 default splicing: `1-2-3-4`

> [!Note]
> - Exon 2 含有 premature stop codon
> - **雄性最終沒有產生功能性 Tra protein** 🫠

##### 第三層：dsx（doublesex）
- dsx pre-mRNA 在雌雄都有表現，但最後產生不同的 mRNA isoforms，受到 Tra protein 影響
  - 雌性具有 functional Tra，Tra 會與 Tra-2 協同作用，促進 dsx 的 female-specific splicing: `1-2-3-4`
  - 雄性缺乏 functional Tra，因此 dsx 使用 default splicing: `1-2-3-5-6`

> [!Note]
> - `1-2-3-4`，轉譯出 **DsxF**，也就是 female-specific Doublesex protein ♀️
> - `1-2-3-5-6`，轉譯出 **DsxM**，也就是 male-specific Doublesex protein ♂️

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/alternative_splicing_cascade_in_Drosophila_sex_determination--including_Sxl%2C_tra%2C_and_dsx_gene--experiment_made_by_Leroy_Hood_1124.png)

#### 當commitment遇到果蠅
> [!Tip] 
> - Tra、Tra2 和特定 SR proteins 合作，形成能讓 dsx pre-mRNA 進入 female-specific splicing pathway 的 commitment complex 😏

- Ming Tian 和 Tom Maniatis 發現，只有 Tra 和 Tra2 還不夠形成穩定的 commitment complex[^3]

[^3]: [doi: 10.1016/0092-8674(93)90298-5](https://doi.org/10.1016/0092-8674\(93\)90298-5)

- 研究者使用一個 in vitro commitment assay，概念流程如下: 
  - **Preincubation**: 將標記的 dsx pre-mRNA 與 Tra、Tra2，以及特定 SR protein 一起預先孵育
  - **加入 competitor RNA**: 加入大量未標記、含有 repeat element 的 competitor RNA，試圖捕捉游離的 Tra、Tra2 和其他 RNA-binding factors
  - **加入完整 nuclear extract**: 提供後續 spliceosome assembly 和 splicing 所需的成分
  - **分析 splicing products**: 如果原本標記的 pre-mRNA 仍然能完成 female-specific splicing，表示它在 preincubation 階段已形成穩定、能抵抗 competitor 的 commitment complex

> [!Note]
> - (這跟那Xiang-Dong Fu 做的實驗有87分像阿哈哈 💀🤣)

- 可以發現，rSC35 跟 rSRp55 可以有效促進 dsxCC formation
- 而 rSRp20 和 rSF2/ASF 在這個 assay 中表現很弱或沒有明顯活性
- 除此之外，**換成人類 SR proteins** (lane 15-20)，部分 protein 也有和 Tra、Tra2 合作，促進 commitment 的效果

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/commitment_assay_for_female-specific_splicing_of_dsx_pre-mRNA--experiment_made_by_Ming_Tian_and_Tom_Maniatis_1124.png)

### 干擾splicing
- 有時更高等的真核生物，可以透過蛋白質調控剪切
- 有時，在同一條DNA上，光是轉錄時用了不一樣的promoter，即使方向相同，最後剪切出的mature mRNA也會不同
- 這些不同，甚至包含 "exon 內部出現的criptic切點"，以及 retained intron被留在mRNA中

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/alternative_splicing_patterns%2C_coupled_with_alternative_promoters_and_polyadenylation_sites_1124.png)

#### hnRNP
> [!Tip]
> - **hnRNP = heterogeneous nuclear ribonucleoprotein (異質性核核糖核蛋白)**
> - 如果 SR proteins 像是幫忙決定「哪些 splice sites 應該被選中」的調控者，那麼 hnRNP proteins 主要辨認 RNA 上的特定序列，調節 splice-site selection，**有時抑制某些 splice sites 的使用**
>   - SR protein: 「你們要被切 !!」😎
>   - hnRNP: 「先不要切。」 🙂

- 舉hnRNP A1 為例，他一共有三種抑制方式: 
  - **ESS**: A1 偵測並結合到 exon 上的 ESS 序列，進而招募更多 A1，直到它們覆蓋外顯子 (螞蟻嗎? 🙂)
  - **intronic silencing elements**: A1 偵測並結合到 intron 上的 ISE 位點 (接近 branchpoint)，這讓 U2 snRNP 黏不上去，spliceosome 無法形成
  - **looping**: 兩個 A1 結合在左右兩個 intron 的 ISE 上，A1 蛋白間產生相互作用，使中間的 exon 形成一個 loop，抑制剪切

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/three_models_for_hnRNP_A1_silencing_of_splicing--including_ESS-binding_ISE-binding_and_exon_looping_1124.png)

---

## Capping and Polyadenylation
### what is Capping

> 科學家原本只是想搞清楚「病毒 mRNA 為什麼能被宿主翻譯」，結果意外發現 mRNA 頭上有個奇怪的化學結構... 🤔

- 當時 1970 年代研究很多病毒，尤其是 Vaccinia virus (天花疫苗病毒)
- 幾組實驗室同時發現...**真核細胞與某些病毒mRNA的5'端都有特殊結構**
- 代表人物包括：
  -  Aaron Shatkin
  -  Yasuhiro Furuichi
- 他們利用放射性標記，例如 $^3H$ -methyl，去追蹤核酸上的磷酸與甲基
- 反應完後，把RNA酵素切開分析
- 圖中的AdoMet，就是 **S-adenosylmethionine (SAM)**，細胞最重要的甲基供體
- 可以看到主峰正好跑到 $m^7G$ 的位置，代表**用SAM轉移出去的甲基，最後出現在m⁷G上**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/identification_of_the_capping_substance(X)_as_7-methylguanosine--experiment_made_by_Miura_and_Furuichi_1124.png)

- 研究者把樣品再進一步處理
- 如果甲基真的在 $m^7G$ 上面，那分離後放射訊號應該跟 $m^7G$ 標準品重疊

#### 所以 m⁷G 是...
- 一般核酸連接方式: 

```text
3' → 5'
```

- 例如: 

```text
A-p-U-p-G-p-C
```

- 都是 3'-5' phosphodiester bond
- 但cap是 m7G(5')ppp(5')N，也就是 5' → 5' 連接

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/reovirus_cap_structure(cap%201)%2C_highlighting_the_charges_1124.png)

#### cap 的出生過程

```mermaid
flowchart TB
RNA([RNA<br>pppXpY])-->|RNA<br>triphosphotase<br>去除gamma磷酸|ppXpY([ppXpY])-->|guanylyl<br>transferase<br>+GTP|GpppXpY([GpppXpY])-->|methyl<br>transferase<br>+ Me|1M([m⁷GpppXpY])-->|methyl<br>transferase<br>+ Me|2M([m⁷GpppXmpY])

GTP((GTP))-.->GpppXpY
GpppXpY-.->PPi((PPi))

Ado1((Ado-<br>Met))-.->1M
Ado2((Ado-<br>Met))-.->2M

```

#### 帽子的功能有很多種，四大重點: 

> [!Important]
> - [ ] 避免 pre-mRNA 被 nuclease 分解
> - [ ] 讓轉譯變得更有效
> - [ ] 幫助成熟的 mRNA 出核
> - [ ] 幫助 RNA splicing，尤其是針對第一個 intron 

- 帽子通常在轉錄早期，mRNA 不到 30 nt 長的時候，就加上去了 😎

#### 沒有帽子的下場?
- 從底下 a 圖可以看到，縱軸是 Total labeled RNA，代表**總 Reovirus RNA 分布**
- 可以看到三組，**capped (green), blocked (blue), or uncapped (red)** 曲線幾乎疊在一起
- 並且標示三個峰值，這代 表RNA 片段的大小，也就是 **large (l), medium (m), and small (s)**
- 這表示: **RNA 本身都有正常合成出來**，所以問題不是 RNA 沒做出來

> [!Note]
> - 此處的 blocked，就是cap不是原本的 $m^7$ GpppG，而是**沒有甲基化，但是連結還是 5'→5' 的 GpppG**


- 這三種RNA之後打進爪蟾的卵母細胞中，給裡面的 nuclease 分解看看，結果，這三個RNA裡面，死最嚴重，碎片最多的就是 uncapped 的 (那紅箭頭像是股市一樣一飛沖天 🤣)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_cap_on_reovirus_RNA_stability_in_Xenopus_oocyte--experiment_made_by_Furuichi_1124.png)

#### 當碰上轉譯
> [!Tip]
> - CAP 與 Poly-A 可增進轉譯的效力 😏

- CAP 跟 Poly-A 之間，增加轉譯的能力，是有**協同作用 (synergism)** 的
- 單純只有加 Poly-A 跟 CAP (下圖)，其實能增加轉譯，只是效果不高
- 但是當有了雙方的幫忙時，轉譯提升的能力突然多了幾百倍 (核糖體成精?? 💀)
- 當時 Daniel Gallie 做實驗時，看基因表現量的方式，利用的是螢火蟲的冷光酶 (Luciferase)，經過加 poly-A、Cap (或是不加)，打入菸草裡面 (菸草發光?? 🙂)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/synergism_between_poly-A_and_Cap_during_translation_of_Luciferase_mRNA_in_tobacco_protoplasts--experiment_made_by_Daniel_Gallie_1124.png)

> [!Tip]
> ##### mRNA 怎麼變成甜甜圈了？ 🍩
> - eIF4E 是專門認 cap 的蛋白
> - 同時，PABP (poly-A-binding protein)，負責抱住 Poly-A tail
> - eIF4G 是個 scaffold protein，同時可以抓住 eIF4E 跟 PABP
> - 因此這讓 mRNA 形成套索結構，也就是 Closed-loop mRNA model
> - 如果 mRNA 變甜甜圈，核醣體可以轉譯一圈再回到起點 (ribosome recycling)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/cap-poly-A_interaction_with_PABP-elF-4G-elF-4E_trigger_looping_of_mature_mRNA_that_enhance_translation_efficiency_1124.png)

<iframe src="https://Jacklyn301.github.io/molecular_model/5T46_Crystal%20structure%20of%20the%20human%20eIF4E-eIF4G%20complex.html" width="100%" height="600px"></iframe>

#### Transport of RNA
- Hamm and Mattaj 又拿了非洲爪蟾，把他的U1 snRNA 基因置於人類的 U6 snRNA promoter，也就是: 

```text
--|U6-snRNA-pro (human)|---|U1 snRNA gene (xenopus)|--
🙂🙂
```
- 他們這樣做，是為了讓 RNAP III 可以轉錄該基因 (原本的 U1 snRNA 是由 RNAP II 轉錄)
- 同時，他們還加了 $\alpha$ -amanitin，讓RNAP II被抑制
- 因此，他們就是比較了兩個狀況: 
  - 有 cap，promoter 接觸 RNAP II 的 U1
  - 沒 cap，promoter 接觸 RNAP III 的 U1
- 結果，沒cap的那一組，U1 snRNA 全部都留在細胞核裡面

> [!Important]
> - 5'-cap 可以協助 mRNA 出核 😏
> - 利用 cap-binding protein 招募 transcription-export complex，送出核孔複合體

<iframe src="https://Jacklyn301.github.io/molecular_model/9F67_Trypanosoma%20brucei%20nuclear%20cap-binding%20complex%20(CBC)%20bound%20to%20cap4.html" width="100%" height="600px"></iframe>

### polyadenylation
- James Darnell 等人在1973年，利用癌細胞 (HeLa cell) 純化 poly-A tail
- 他們將這個預測**長度約為 200 nt 的 AMP**，稱為 "poly-A tail"
- 它們用兩種enzyme: 
  - RNase A (切C跟U)
  - RNase T1 (切G)
- 把hnRNA (核內RNA) 跟 mRNA (核外RNA) 切碎成 **"poly-A + 一堆碎片"** 然後做離心看沉降係數
- 圖中7S的長區段，被研究者推測大概就是200 nt左右

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/size_of_poly-A_is_about_7S--experiment_made_by_Sheiness_and_Darnell_1125.png)

- poly-A 並不是由 RNAP 合成出來的，因為基因裡面並未有200 nt長的 "poly-T 結構"
- 事實上，poly-A 是在 mRNA 合成後，由 **poly-A polymerase (PAP)** 形成的
- 在 mammalian mRNA 中，最典型的 polyadenylation signal 是：

$$\boxed{5'-AAUAAA-3'}$$

- 它通常位於 cleavage site 上游約 10–30 nucleotides

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/polyadenylation_complex_recognize_AAUAAA_signal_and_cleavage_the_mRNA_1125.png)

- **CPSF**
  - Cleavage and Polyadenylation Specificity Factor
  - 其中 CPSF30 和 WDR33 等 subunits 參與 AAUAAA 訊號辨識
- **CST**
  - Cleavage Stimulation Factor
  - 其中 CstF64 可以辨認 cleavage area 下游的 GU-rich region
- 這兩個 complex 協同作用，協助定位 cleavage area

##### Cleavage 發生在哪裡? 
- 假設 pre-mRNA 有以下排列：

```text
5′ ─── AAUAAA ─── 10–30 nt ─── CA ↓ ─── GU-rich region ─── 3′
                                    ↑
                               Cleavage site
😗😗                               
```

- 常見的 cleavage site 位於 CA dinucleotide 附近，切割後...
  - 上游 RNA: 保留作為 mature mRNA，接著加上 poly-A tail
  - 下游 RNA: 通常由 XRN2 exonuclease 降解。
    

> [!Tip]
> - **Polyadenylation 和 transcription termination 是互相耦合的**
> - 下游 RNA 被切開後，RNAP II 仍可能繼續轉錄一段距離，之後 XRN2 從新產生的 5′ end 開始降解下游 RNA，並有助於促進 RNAP termination
> - 這稱為 **torpedo model** 😏


| 區域  | 位置  | 功能  |
| --- | --- | --- |
| Poly-A signal (PAS) | Cleavage site 上游 | 招募 CPSF |
| Cleavage area | 通常在 PAS 下游約 10–30 nt | RNA 被切開的位置 |
| Downstream sequence element | Cleavage area 下游，常富含 GU/U | 招募 CST |



#### poly-A 功能東西必考，務必記得...

> [!Important]
> - [ ] 保護 pre-mRNA 避免其降解
> - [ ] 增加轉譯的效率
> - [ ] 促進 polysome (多核糖體) 的生成
> - [ ] 幫助剪切，尤其是最後一個 intron 的 splicing
> - [ ] 幫助 mRNA 的運輸

#### 增加穩定度
- Michel Revel 等人透過在非洲爪蟾的卵母細胞中注射 "有poly-A" 跟 "沒有poly-A" 的球蛋白 mRNA，看看情況
- 結果發現，六個小時過後，沒有 poly-A 的 mRNA 無法再支持轉譯 (產生的球蛋白減少)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/time_course_of_translation_of_poly-A-plus_(blue)_and_poly-A-miuns_(red)_globin_mRNA--experiment_made_by_Michel_Revel_1125.png)

#### 增加轉譯
- 真核生物裡面有一個蛋白叫做 poly-A-binding protein I (PAB I)，如果大家還記得那個 mRNA 變成甜甜圈的假說，那應該還記得這傢伙
- 它被認為是促進轉譯的參與角色之一
- Munroe and Jacobson 透過 poly-A 跟 cap 的有無，分別測量了四種情況的基因表現量，結果發現，**poly-A + cap 增加最多轉譯**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_polyadenylation_and_capping_on_translatability_of_mRNAs--experiment_made_by_Munroe_and_Jacobson_1125.png)

#### polysome 增加
- Munroe and Jacobson 利用 $^{32}P$ 標記有 poly-A 的 mRNA 🔵，用 $^3 H$ 標記沒有 poly-A 的 mRNA 🔴，並且跟兔子的 reticulocyte (未脫核的紅血球) 混合，並做蔗糖梯度離心
- 離心出來的mRNA 上面是掛著核糖體的，圖中，越左側的峰值，代表掛的核糖體越多
- 箭頭右側的區域，是只有掛一顆，甚至沒有核糖體的區域。可以發現 🔴 的最高峰值就落在這裡 (that is，多數沒有 poly-A 的 mRNA 上面都沒有掛核糖體)
- 相較於 🔴 ，🔵 相對來說，掛的核糖體更多，峰值更偏向左側，也代表 polysome 的比例更高

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_polyadenylation_on_recruitment_of_mRNA_to_polysomes--experiment_made_by_Munroe_and_Jacobson_1125.png)



#### poly-A 形成的 mechanism
- 在剛剛的圖中有看到，在轉錄幾乎快完成之後，會在 GU-rich region 上游一點點的地方切一刀
- 此時，切點上游的地方是我們要保留的，下游會進一步被分解 (XRN2 exonuclease)
- 上游保留的mRNA會在3' 加上 poly-A tail

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/overview_of_the_polyadenylation_process--including_cleavage_of_mRNA_degradation_and_polyadenylation_1125.png)

#### 來看看實驗
> [!Tip]
> - Q: RNA polymerase II 到底是在遇到 poly(A) signal 時就停止轉錄，還是會繼續往下走？
> - A: **它會繼續轉錄，甚至越過 poly-A cleavage site**

- Erhard Hofer and James Darnell 利用 DMSO-stimulated Friend erythroleukemia cells
- 這是一種可以經由 DMSO 刺激而進行血球分化的細胞模型，globin gene 的表現會增加
- 實驗流程: 
  - 從細胞中分離 nuclei
  - 加入 radioactive $[^{32}P]UTP$ 
  - 已經在 DNA 上工作的 RNAP 繼續延伸 nascent RNA
  - 分離並取得被標記的 RNA
  - 將 RNA 分別與 DNA fragments A–F 雜交
  - 測量各個 DNA fragment 能夠捕捉到多少標記 RNA

> [!Note]
> ##### 所謂的 hybrid
> - 研究者將整段 DNA 分成 A–F 六個 fragments
> - 這樣就能問: **哪些區域有正在延伸的 RNA polymerase?**

- 可以發現，**B–F 這些區域都有相當程度的 nascent RNA transcription activity**
- 尤其 **E、F 很重要，因為它們位於 poly-A site 下游 !**

> [!Tip]
> - 結論: Poly-A site 下游仍有 transcription activity 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/transcription_beyond_the_polyadenylation_site--experiment_made_by_Hofer_and_Darnell_1125.png)

### 加尾的切割: a closer look
#### AAUAAA 的重要性
> [!Tip]
> - Polyadenylation signal 的六個 nucleotide，到底有多嚴格？如果把其中一個 nucleotide 換掉，polyadenylation efficiency 會下降多少？

- Marvin Wickens[^4] 製備不同版本的 polyadenylation signal，使用多個突變體 (在原本的AAUAAA上面做單一核甘酸替換)

[^4]: [doi: 10.1016/0968-0004(90)90054-F](https://doi.org/10.1016/0968-0004\(90\)90054-F)

- 接著使用 RNA processing assay，觀察這些 RNA substrate 能不能正常進行 cleavage 和 polyadenylation

$$\text{Mutate PAS} \longrightarrow \text{Measure polyadenylation efficiency}$$

- 如果某個 mutation 讓效率大幅下降，就表示該位置對 polyadenylation 很重要
- 可以發現，**不同位置的 nucleotide substitution，對 polyadenylation 的影響並不相同**
  - 例如 AUUAAA 仍然具有很高的效率
  - 某些其他 substitutions 會讓效率大幅降低
- 這也解釋了為什麼 mammalian PAS 不只有 AAUAAA，還有 AUUAAA 這類 functional variants

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/summary_of_data_on_369_vertebrate_polyadenylation_signals--experiment_made_by_Marvin_Wickens_1125.png)

##### 上面那一串是甚麼
- 圖中列出...

$$A^{98}A^{86}U^{98}A^{98}A^{95}A^{96}$$

- 這些數字表示各個位置對應 nucleotide 的高度保守程度: 
  - 第一個位置：98% 是 A
  - 第二個位置：86% 是 A
  - 第三個位置：98% 是 U
  - 第四個位置：98% 是 A
  - 第五個位置：95% 是 A
  - 第六個位置：96% 是 A

#### 改變poly-A signal 的情況
- Fitzgerald and Shenk 利用 SV40 病毒的基因做了幾個突變或是修改的地方: 
  - **Mutant 1471**: 在原本 AAUAAA 的下游 240 bp 的地方，多了一個 AAUAAA 序列，該序列接近 map unit 0.19
  - **Mutant 1474**: 保留下游編輯的 AAUAAA，但是刪除原本的 poly-A signal
  - **Mutant 1475**: 原本樣，AAUAAA 信號在接近 map unit 0.14 的地方
- 重點在1~4 lane 的地方，證明了 AAUAAA 的刪除，會讓該區無法poly-A 化

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/importance_of_the_AAUAAA_sequence_to_polyadenylation--experiment_made_by_Fitzgerald_and_Shenk_1125.png)

#### Cleavage and Polyadenylation of a Pre-mRNA
> [!Tip]
> - CTD 對切割重不重要? 🤔

- Hirose and Manley 以 $^{32}P$ 標記腺病毒 L3 前體 mRNA，以及IIa、IIo 聚合酶 (有無磷酸化)、還有相關的因子 (CPSF、CstF、CFI、CFII、PAP) 等等一起反應
- 可以發現，**隨著IIa、IIo濃度增加，它們都能切割成對應的 5' 跟 3' 片段**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_RNA_polymerases_IIA_and_IIO_on_pre-polyadenylation_mRNA_cleavage_in_vitro--experiment_made_by_Hirose_and_Manley_1125.png)

- 接下來，他們想看看，單純加入有 CTD 的融合蛋白，是否有用，並且區分成 "有磷酸化的 CTD" 跟 "沒有磷酸化的 CTD"
- 同時，再做一個實驗，比較如果加入 IIB 類型的 RNAP，會發生甚麼事
- 結果發現，磷酸化的 CTD，比沒有磷酸化的更能促進切割
- 同時，無論濃度多少，切割掉 CTD 的IIB，無法促進切割

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_the_Rpb1_CTD_on_pre-polyadenylation_mRNA_cleavage_in_vitro--experiment_made_by_Hirose_and_Manley_1125.png)

#### CPSF
- Keller 把 PAP 跟 CPSF ，還有短的寡核甘酸混合進行反應 (其中對照組無任何蛋白質)
  - wild type: poly-A signal 為 **AAUAAA**
  - mutant: poly-A signal 為 **AAGAAA**
- 可以發現，隨著 CPSF 濃度升高，**CPSF 可以跟 wild type 形成 complex**
- SDS-page電泳呈現出來，主條帶出現在 35kD 跟 160kD 處

> [!Note]
> - CPSF **可以結合，而且只結合 AAUAAA** 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/CPSF_binds_to_the_AAUAAA--Gel_mobility_shift_assay_and_SDS-PAGE--experiment_made_by_Keller_and_colleagues_1125.png)

#### 整個precleveage complex
- **CPSF: Cleavage and Polyadenylation Specificity Factor**
  - 整個反應的核心
  - CPSF先坐上去 AAUAAA，**可以把它想成 🎯 定位員**
  - CPSF73是真正的內切核酸酶 (endonuclease)，**也就是 ✂️ 剪刀本人**
- **CstF: Cleavage stimulation factor**
  - 負責看下游 GU-rich sequence
  - 和 CPSF 一起夾住 RNA，幫助定位
- **CFI: Cleavage Factor I**
  - 辨認 UGUA motif
  - 影響 Alternative Polyadenylation (APA)
  - 也就是**同一條 pre-mRNA 可以選不同的位置加尾巴**
- **CFII: Cleavage Factor II**
  - 參與 cleavage reaction
  - 並且跟**轉錄終止**有關
- **PAP: poly-A polymerase**
  - 幫忙加尾巴
  - PAP 不需要模板，完全是自己加的，所以屬於 **template-independent polymerase**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/a_model_for_the_precleavage_complex--adapted_from_Wahle%2C_E._and_W._Keller_1125.png)

<iframe src="https://Jacklyn301.github.io/molecular_model/6URO_Cryo-EM%20structure%20of%20human%20CPSF160-WDR33-CPSF30-PAS%20RNA-CstF77%20complex.html" width="100%" height="650px"></iframe>

#### PABP
- PABP，也就是 **Poly-A-binding protein**
- 一開始 PAP 加得很慢...

```text
AAAA...
🙂💀
```

- 之後 PABP 黏上來，PABP 會刺激 PAP 加快合成，於是尾巴迅速長大...

```text
AAAAAAAAAAAAAAAAAAAAAAAAAA...
😏
```

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_polyadenylation--including_CPSF(blue)_CstF(brown)_CFI_and_II(gray)_PAP(red)_and_PABII(yellow)_1126.png)

#### 小整理 🐱

| 蛋白  | 工作  |
| --- | --- |
| CPSF | 找 AAUAAA |
| CPSF73 | 真正剪 RNA |
| CstF | 找 GU-rich sequence |
| CFI | 找 UGUA，決定剪哪裡 |
| CFII | 協助切割、終止轉錄 |
| PAP | 加 poly(A) |
| PABP | 幫 PAP 衝速度 |

### 細胞質的狀況
#### mRNA 的 poly-A turnover
- 細胞核裡，poly-A 是以「合成」為主
- 細胞質裡，則進入另一套動態平衡，deadenylase會把尾巴慢慢啃短
- 主要是這些 deadenylase: 
  - **CCR4-CAF1 complex**
  - **PAN2-PAN3 complex**
- 在細胞質裡面，poly-A turnover 現象會發生
- 會出現...

```text
去腺苷化
(deadenylation)

AAAAAA → AAAA → AA
```

- 然後又有細胞質 PAP 重新補長

```text
AA → AAAAAAAA
```

> [!Tip]
> ##### 🍜 吃麵大賽
> - **外送員(PAP)**: 一直加麵 🙂🙂
> - **客人(RNase)**: 一直吃麵 😗😗

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/roles_of_PABP1_in_regulating_mRNA-specific_mRNA_turnover_1126.png)

- 當 poly-A tail 短到一定程度時，PABP (細胞質那個 PABPC) 開始坐不穩了
- 原本 mRNA 產生的甜甜圈就會消失
- 最後導致 decapping (把 5' cap 拔掉)
- 接著...
  - XRN1 從 5'→3' 開吃
  - exosome 從 3'→5' 開吃
- mRNA 就被判死刑了 💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/shortening_of_cytoplasmic_poly-A--experiment_made_by_Sheiness_and_Damell_1126.png)

- 圖的邏輯
  - 藍線 = 5S rRNA marker (約 190 nt，已知)
  - 綠線 = Nuclear RNA
  - 紅線 = Cytoplasmic RNA
- 而 x 軸標的是 gel slice，越往左，代表 poly-A 越長

> [!Note]
> - **紅線相對於綠線往右偏移**，代表 mRNA 一進細胞質後，poly-A 就開始被 deadenylase 慢慢修剪 🐱

#### 實驗又來了
> [!Tip]
> - **progesterone 如何促進特定 mRNA 的 cytoplasmic polyadenylation（細胞質多聚腺苷酸化）**

- 研究者使用 *Xenopus* oocytes，注入兩種帶有 radioactive label 的 synthetic RNA
  - **D7**：來自 *Xenopus* mRNA 的 3′ fragment，正常情況下會發生 maturation-specific polyadenylation
  - **SV40**：來自 SV40 mRNA 的 3′ fragment，**不會發生**這種 progesterone-stimulated polyadenylation。
- 接著用 progesterone 刺激 oocyte maturation，觀察 RNA 的 poly-A tail 是否變長
- 看 D7 的 lanes 1–5...
  - **Lane 1(−P)**：沒有 progesterone，主要是較短的 RNA
  - **Lane 2(+P)**：加入 progesterone 後，出現明顯往上移動的 RNA band
    

> [!Note]
> - 這表示 D7 RNA 在 progesterone stimulation 後，發生了poly-A tail elongation

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/maturation-specific_polyadenylation_of_two_RNAs_with_or_without_the_stiumlation_of_progesterone--experiment_made_by_Wickens_and_colleagues_1126.png)

#### cytoplasmic polyadenylation element (CPE)
- **它是一段位於 mRNA 3′ UTR 的 cis-regulatory RNA sequence，能夠調控 cytoplasmic polyadenylation**
- 典型的 CPE 是一段富含 uridine 的 RNA sequence，常見 consensus motif 為：

$$\boxed{5'-UUUUUAU-3'}$$

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/CPEB_bind_to_CPE_and_promote_maturation_specific_polyadenylation_mRNA_in_cytosol_1126.jfif)

- 當 Wickens 等人又用 mRNA 做實驗時，他們做了兩種mRNA: 
  - A: 有 CPE 跟 AAUAAA 的 mRNA
  - B: 只有 AAUAAA 的 mRNA
- 然後透過有無加入 progesterone，觀察 poly-A tail 有沒有增長
- 可以發現，A 響應 progesterone 的刺激，而 B 沒有影響

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/demonstration_that_UUUUUAU_confers_maturation_specific_polyadenylation--experiment_made_by_Wickens_and_colleagues_1126.png)

### Coordination of mRNA Processing Events
> [!Tip]
> CTD 到底全程在幹嘛? 🤔

- 目前假說認為是這樣的...
  - RNAP 先合成 nascent RNA 時，剛開始的 CTD 磷酸化，會招募 capping complex，也就是說，一合成RNA時，就已經開始加帽
  - 接下來，RNA 在延伸時，CTD 磷酸化的變化 (serine 5 to serine 2)，會招募剪切複合體，這主要是define exon 為主，切除intron
  - 磷酸化最後，招募 polyadenylation complex，切斷RNA，並且加上尾巴
- 這些控制，被認為都是跟CTD的磷酸化變化有關 !!

<iframe src="https://Jacklyn301.github.io/note_of_selflearning/RNAP%20II-CTD%20phosphorylation--RNA%20processing.html" width="100%" height="880px"></iframe>

#### 當 RNAP 其實是個瞎子...
- AAUAAA 所引發的 cleavage/polyadenylation machinery 參與了 Pol II 的終止(termination)
- RNA 被剪開對於終止本身非常重要，因為剪切後，RNA 還有一段掛在 Pol II 上
- 這段殘餘 RNA 沒有 5' cap 保護

##### Torpedo model (魚雷模型) 🔫

- 5'→3'外切酶**Xrn2** (酵母叫 Rat1)，開始從新產生的 5'端一路吃，像是魚雷一樣追著跑
- 一直到最後追上，轉錄終止
- 所以要記得，**the mature 3’-end of mRNA ≠ the termination site of hnRNA**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/torpedo_model_for_transcription_termination_in_the_human_beta-globin_gene_1126.png)

#### 實驗開始
##### type a
- 研究者比較兩種構築: 
  - **pGCYC1**: 正常的 wild-type CYC1 gene，具有正常的 polyadenylation site
  - **pGcyc1-512**: 缺失 CYC1 polyadenylation site 的 mutant
- 觀察結果: 
  - Wild-type 的 CYC1 transcript 有明顯訊號
  - Mutant 的 CYC1 transcript 訊號明顯降低 
  - ACT1 作為 control，兩組訊號相近。
- 這表示 polyadenylation site 被移除後，CYC1 mRNA 的累積量下降

##### type b
- **設計 run-on assay**: 研究者將 yeast CYC1 gene 放在強力的 GAL1/10 promoter 下游，然後把基因區域分成六個 DNA 片段，供後續 hybridization 使用
- 其中，Poly-A site 位於 fragment 2 與 fragment 3 的交界附近
  - 如果 RNAP II 在 poly-A site 附近正常終止，那麼越過這個位置的下游片段，就不應該持續出現大量 run-on signal
  - 反過來，如果 polymerase 沒有正常終止，就可能繼續轉錄下游DNA
- 結果發現: 
  - **Wild-type pGCYC1**: fragment 1、2、3 有訊號，fragment 4、5、6 沒有明顯訊號。也就是說，wild-type CYC1 有正常的轉錄終止
  - **Mutant pGcyc1-512**: 六個 fragments 全部有訊號，即使遠離原本的 poly-A site，仍然可以偵測到 nascent transcription
    

> [!Tip]
> - 這表示缺少 polyadenylation site 後，RNA polymerase II 會繼續往下游轉錄，出現 **transcriptional readthrough**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/linkage_between_polyadenylation_and_termination_of_transcription--experiment_made_by_Proudfoot_and_colleagues_1126.png)

---

## Other RNA processing
### Trans-Splicing
> [!Tip]
> - **Cis-splicing**：同一條 pre-mRNA 上的 exon 被接在一起
> - **Trans-splicing**：來自不同 RNA 分子的 RNA segments，被接合成同一條成熟 RNA

- 反是剪切第一次是在錐蟲 (trypanosomes) 身上發現的
- 在錐蟲身上的蛋白中，研究員嘗試將5'的序列進行定序，發現蛋白質跟實際基因並不匹配
- 它們都有一段剪切前導序列 (SL) ，而且這個基因是獨立編碼，而不是存在在某個大基因裡面
- 但是，所有mRNA都有SL，甚至位於不同染色體的mRNA，也有SL序列
- 這在 Trypanosoma 特別重要，因為它們的基因常以 polycistronic transcription 方式轉錄，trans-splicing 參與產生個別成熟 mRNA

#### Y-shape 中間體
- **Y-shaped intermediate 不是單純為了教學方便畫出來的假想結構**。它是 trans-splicing 反應機制中提出、並且有實驗研究支持的 RNA intermediate

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/detailed_trans-splicing_scheme_for_a_trypanosome_mRNA_1127.png)

##### 實驗開始
- 研究對象是 Trypanosoma brucei，研究者想知道：成熟 mRNA 的 5′ spliced leader（SL）究竟如何接到另一條 pre-mRNA 上？
- 他們做了幾件事：
- **① S1 nuclease analysis**
  - 偵測到一段約 100 nt 的 SL RNA-derived fragment
- **② Northern blot**
  - 這段 100 nt RNA 並沒有以 free RNA 的形式存在於細胞中
  - 這很重要，代表它可能被連接在其他 RNA 上
- **③ Debranching enzyme treatment**
  - 研究者使用 **debranching enzyme** 處理 RNA，結果釋放出一段約 100 nt 的 RNA
  - 這個結果支持原本的 RNA 透過 branch structure 連接在一起，而且連接方式涉及特殊的 2′–5′ phosphodiester bond

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/treating_hypothetical_splicing_intermediates_with_debranching_enzyme_1127.png)

- 1988 年，Ralph、Huang 和 Van der Ploeg 發表另一篇研究
- 他們利用 denaturing two-dimensional PAGE，實際分離出約 180–300 nt 的 Y-shaped branched RNA molecules
- 這些 RNA 包含：
  - 約 105 nt 的 medRNA-derived intron
  - 與它透過 2′–5′ bond 連接的另一段 RNA

> [!Note]
> - 因此，**Y-shaped intermediate 有實際的 biochemical evidence 支持，不只是根據反應機制推導出來的圖**


### RNA Editing
> [!Tip]
> - 更直接地改寫 RNA 的 nucleotide sequence

#### Kinetoplast 是什麼
- 圖中的是 *Leishmania tarentolae* 的 **kinetoplast**，也就是動基體
- 它是 kinetoplastid protozoa 粒線體內非常特殊的 DNA 結構
  - **Maxicircles**：較大的環狀 DNA，包含粒線體蛋白質編碼基因，例如 COX I
  - **Minicircles**：較小的環狀 DNA，主要攜帶 guide RNA（gRNA）的基因
- 這些環狀 DNA 彼此互相連接（catenated），形成非常密集的 DNA network
- 圖片上方那些看起來像一團糾結毛線的東西，就是 kinetoplast DNA network

#### COX II 的 DNA 和 RNA 序列為什麼不一樣
- RNA 中有 4 個 U，無法在原始 DNA sequence 中找到對應的 T
- 正常 transcription 是...

$$DNA \longrightarrow RNA$$ 

- DNA 的 T 對應 RNA 的 U，這只是正常的 transcription
- 但這裡不同：**成熟的 COX II mRNA 比原始 DNA template 多出 4 個 U residues**
- 因此，這不是 DNA 序列直接決定的結果，而是 transcription 之後，RNA 又經歷了 nucleotide insertion
- 這也被稱為 **U-insertion RNA editing**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/kinetoplast_minicircles_and_maxicircles_from_Leishmania_tarentolae_and_comparison_of_the_sequence_of_part_of_the_COXII_gene_of_a_trypanosome_with_its_mRNA_product_1127.png)

> [!Note]
> - *Leishmania tarentolae* 的 **COX II gene 原始序列存在一個框移問題**。透過插入 4 個 U，mRNA 的閱讀框得以恢復，讓它可以產生正確的 COX II protein
> - Shaw et al.（1989）研究發現，COX II mRNA 的四個 U insertion 能修正原本的 −1 reading-frame shift，並取得了該編輯過後的轉錄體可能被翻譯成蛋白質的初步證據

#### edit direction
> [!Tip]
> - **Trypanosoma 的 mitochondrial RNA editing，到底是從 mRNA 的哪一端開始？** 🤔
> - 答案是 3′ → 5′ RNA editing

- 研究對象是 *Trypanosoma brucei* 的 mitochondrial COIII transcript
- 研究者設計兩組 primer: 
  - **5′ primer**：辨認 COIII mRNA 5′ 端的序列
  - **3′ primer**：辨認 COIII mRNA 3′ 端的序列
- 每一端又各有兩種版本：

| Primer | 意義  |
| --- | --- |
| E   | 編輯過的序列 primer |
| U   | 未編輯過的序列 primer |

- 也就是說，primer 能不能成功 anneal，取決於 RNA 的那一端是否已經完成 editing
- 結果 lane 1~4 的 **Wild-type cells**...

| Lane | 5′ primer | 3′ primer | 結果  |
| --- | --- | --- | --- |
| 1   | E   | E   | 有 band |
| 2   | E   | U   | 無 band |
| 3   | U   | E   | **有 band** |
| 4   | U   | U   | 無 band |

- 根據lane 3，5′ end 尚未完成 editing， 3′ end 已經完成 editing
- 換句話說，RNA 可以處於「3′ 已編輯、5′ 尚未編輯」的中間型態

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/PCR_analysis_of_direction_of_editing--experiment_made_by_Stuart_and_colleagues_1127.png)

#### guide RNA
> [!Tip]
> - **誰決定要插入 U**? guide RNA 😏

- 基本流程如下: 

```mermaid
timeline
    title Guide RNA-directed RNA Editing

    section Initial recognition
      (a) Hybridization : gRNA-I 與 pre-mRNA 配對
                        : 建立互補的 RNA duplex

    section First editing cycle
      (b) Editing : Editosome 執行 RNA editing
                  : 在 mRNA 中加入 U residues
                  : 形成第一段 edited region

    section Next guide RNA
      (c) Hybridization : gRNA-II 與新形成的 edited region 配對
                        : 提供下一階段的 editing information

    section Second editing cycle
      (d) Editing : Editosome 再次執行 RNA editing
                  : 延伸 edited region

    section Progressive editing
      (e) Repeat : 重複 gRNA hybridization 與 editing
                  : 逐步完成整段 RNA editing
                  : 產生 mature edited mRNA

```

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_the_role_of_gRNAs_in_editing_1127.png)

> [!Note]
> - gRNA 不只是告訴 editosome「這裡要編輯」，它還提供了決定插入幾個 U 的 sequence information

### Post-Transcriptional Control
> [!Tip]
> - **細胞不只可以控制 "製造多少 mRNA"，還可以控制 "已經製造出來的 mRNA 能活多久"**

- **Casein** 是乳汁中的主要蛋白質之一。乳腺細胞需要大量表現 casein genes，才能製造 casein proteins
- 而後來發現，泌乳素可以影響 Casein mRNA 的壽命
- **① Transcription rate**
  - 增加 2–4 倍
  - Casein mRNA 的 transcription rate 在加入 prolactin 後 **1 小時內**增加，而且至少維持 24 小時
- **② mRNA stability**
  - 增加 17–25 倍
  - Casein mRNA 的 half-life 大幅延長，表示 mRNA 被降解的速度明顯下降

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_Prolactin_on_Half-Life_of_Casein_mRNA--Guyette%2C_W.A.%2C_R.J._Matusik%2C_and_J.M._Rosen_1127.png)

#### 3’-UTR 有影響嗎?
- transieffin receptor 是一種運輸鐵離子的蛋白
- Joe Harford 等人發現，降低鐵的含量 (chelation，螯合)，會增加 transferrin receptor mRNA 的濃度
- 反之，加入鐵 (+hemin or iron salts) 會降低該mRNA的濃度
- mRNA half-life 的變化，可以從45 min 延長至數小時

#### 鐵反映元件
- IRE 在**transferrin receptor (TfR) 基因的3'-UTR區域**
- Lukas Kühn 當時已經知道 TfR 有 5'-NTR (2280-nt) 跟 3'-NTR (2600 base)
- Dianne Owen 跟他決定刪除其中 3'-UTR 約2300 bp 的區域，以及以削減promoter 為對照，看看會發生甚麼
  - 可以發現，在削減TfR 啟動子 (藍色) 的情況下，細胞膜上面的 TfR 濃度依然會受到螯合劑影響
  - 但是在削減 3'-UTR (綠色) 的情況下，無論有沒有加入螯合劑，細胞表面的受體濃度都相同

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effect_of_the_3'-UTR_on_the_iron-responsiveness_of_cell_surface_concentration_of_TfR--experiment_made_by_Owen_and_K%C3%BChn_1127.png)

#### 所以 IRE 到底長怎樣? 
- 他是 RNA 上的一段特殊 **stem-loop structure (莖環結構)**，負責感應細胞內的 iron availability，進而調節鐵代謝相關蛋白質的表現
- 下圖把兩種不同 mRNA 上的 IRE 放在一起比較...
  - 左邊：Ferritin H chain mRNA 的 **5′-UTR**
  - 右邊：Transferrin receptor（TfR）mRNA 的 **3′-UTR**
- **Iron regulatory proteins (IRP1 和 IRP2)** 可以辨識並結合 IRE stem-loop，調控 mRNA 的 translation 或 stability，也就是: 
  - RP 結合 TfR mRNA 3′-UTR 的 IREs
  - 保護 mRNA，降低其被 degradation 的機會
  - TfR mRNA stability ↑
  - TfR expression ↑

> [!Tip]
> - 下面這兩個莖環都可以結合IRP 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/comparison_of_stem_loop_structures_in_the_3'-UTR_of_the_human_TfR_mRNA_with_the_IRE_in_the_5'-UTR_of_the_human_ferritin_mRNA_1127.png)

<iframe src="https://Jacklyn301.github.io/molecular_model/3SN2_Crystal%20structure%20analysis%20of%20iron%20regulatory%20protein%201%20in%20complex%20with%20transferrin%20receptor%20IRE%20B%20RNA.html" width="100%" height="650px"></iframe>

#### 實驗又來了
- Harford 等人做了一個1059 nt 長的短 RNA 轉錄本，該 RNA 上面有五種 IRE
- 同時，在四個lane中，選擇加入某些競爭型RNA，他們會跟細胞萃取液的蛋白質競爭結合
- 在**一般情況下，轉錄本跟萃取物中的蛋白質會結合，因此形成條紋**
- 除非，該蛋白質被競爭型RNA搶先結合，這樣就不會產生條紋。不同泳道的競爭型RNA如下: 
  - lane 1: 沒有競爭型RNA
  - lane 2: 加入TfR mRNA 競爭型 RNA
  - lane 3: 加入 ferritin mRNA 競爭型 RNA
  - lane 4: 加入 $\beta$ -globin mRNA 競爭型 RNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/gel_mobility_shift_assay_for_IRE-binding_proteins--experiment_made_by_Harford_and_colleagues_1127.png)

#### 納入突變的影響
> [!Tip]
> - **TfR mRNA 的鐵依賴性穩定性，除了 IRE 之外，還需要 3′-UTR 的其他序列嗎？**

- Harford 等人又做了一個實驗，這次是看看突變後的3'-UTR 會不會受到鐵濃度的影響
- **先看實驗條件: H 和 D**

| 條件  | IRP–IRE binding | TfR mRNA |
| --- | --- | --- |
| H = **hemin**，鐵充足 | 減少  | 容易降解，含量下降 📉 |
| D = **desferrioxamine**，缺鐵 | 增加  | 受到保護，含量上升 📈 |

- 並且準備三種 3'-UTR

|編號|特徵|說明|
|---|---|---|
|**TRS-1**|保留 B、C、D 區域|從原本 678-nt 的 3′-UTR 中，移除兩個 IRE 和 central loop，留下 250-nt synthetic element|
|**TRS-3**|從 TRS-1 再移除其餘三個 IREs|測試完全沒有 IRE 的情況下，還能不能對鐵濃度產生反應|
|**TRS-4**|從 TRS-1 移除三個 C residues，ΔC|測試這三個 C 是否參與 3′-UTR 的 turnover regulation|

- 結果如下: 

| Construct | H   | D   | % regulation |
| --- | --- | --- | --- |
| TRS-1 | 較弱  | 較強  | 100% |
| TRS-3 | 強   | 強   | 2%  |
| TRS-4 | 弱   | 弱   | 12% |
| None | 無對應訊號 | 無對應訊號 | 不適用 |

> [!Tip]
> - **TRS-3: 移除 IRE 後，調控幾乎消失**
> - **TRS-4: 刪除三個 C 後，調控能力大幅下降** 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/effects_of_deletions_in_the_IRE_region_of_the_TfR_3'-UTR_on_iron_responsiveness--experiment_made_by_Harford_and_colleagues_1127.png)

#### 總結
> [!Tip]
> - **IRP1 本身就可以是一種 aconitase**，aconitase 就是你在檸檬酸循環上面聽到的那個

- Aconitase 是 TCA cycle 裡面的酵素，負責催化：

$$\text{Citrate} \rightleftharpoons \text{Isocitrate}$$

- 它需要一個含鐵硫的輔因子：

$$[4Fe-4S]\text{ cluster}$$

- 這個 iron-sulfur cluster 不只是裝飾品，而是 aconitase 執行酵素功能的重要結構
- 在鐵很多的時候...
  - IRP1 結合 $[4Fe-4S]$ cluster，形成具有 aconitase activity 的蛋白質
  - 執行 citrate ↔ isocitrate 的轉換
  - 不再具有有效的 IRE 結合活性
- 鐵不足的時候...
  - $[4Fe-4S]$ cluster 缺失，IRP1 轉變為 RNA-binding form (apoprotein)
  - Aconitase activity 消失，可以結合 IRE
  - **參與 iron-dependent post-transcriptional regulation**

> [!Note]
> - 所以IRE1結合上去時，可以避免RNase降解mRNA
> - 但是當鐵充足時，aconitase就會失去原本bind IRE的活性，去作為酵素進行代謝，導致RNase更容易接觸mRNA

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_destabilization_of_TfR_mRNA_by_iron_1127.png)

### RNA interference
- 這個經典案例來自 Petunia (矮牽牛) 的花色研究
  - 紫色區域：anthocyanin pigment 正常累積
  - 白色區域：anthocyanin 合成途徑的相關基因表現受到抑制
- 研究者原本希望透過增加花色相關基因的表現，讓花朵顏色更深
- 結果卻出現部分花瓣失去色素的現象 (oops 💀)
- 這種現象稱為 **cosuppression**[^5]

[^5]: [10.1126/science.268.5211.686](https://www.science.org/doi/abs/10.1126/science.268.5211.686)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/discovery_of_RNA-based_gene_silencing_in_petunia_1127.webp)

#### cosuppression
- 研究者發現，導入額外的 pigment-related gene，竟然可能同時抑制
  - 外源導入的 transgene
  - 植物原本的 endogenous homologous gene
- 也就是說，外來基因不只是沒有成功增加表現量，還讓原本的基因一起被 silenced 😭

#### C. elegans 實驗研究
- Fire and colleagues 等人注射針對某種基因 (具體來說是mex-3 mRNA) 反股 (antisense) 的dsRNA 進去線蟲的卵巢裡面
- 然後讓這些發育的胚胎住在這裡，看看反股的dsRNA是否有interference

|圖中選項|意義|
|---|---|
|a|沒有加入 *in sidu* 雜交的probe，對照組|
|b|卵巢沒有打入RNA的胚胎|
|c|注入單股RNA|
|d|注入雙股RNA|

- 可以看到**注入雙股RNA的 d 組，即使加入probe，也看不到 mex-3 mRNA 的存在了**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/double-stranded_RNA-induced_RNA_interference_causes_destruction_of_a_specific_mRNA--experiment_made_by_Fire_and_colleagues_1128.png)

#### Mechanism of RNAi
> [!Tip]
> - **Double-stranded RNA (dsRNA) 如何被細胞內的 machinery 切割成約 21–23 nt 的 small RNA?**

- Zamore 等人他們想知道...
  - dsRNA 是否會在 cell lysate 中被切成短 RNA？
  - 切割產物是否來自 dsRNA 的兩條 strands？
  - 這個過程是否需要 target mRNA？
  - 單股 antisense RNA 是否也會被切成相同的小 RNA？

| 名稱  | 意義  |
| --- | --- |
| dsPp-luc | *Photinus pyralis* luciferase 的 dsRNA |
| dsRr-luc | *Renilla reniformis* luciferase 的 dsRNA |
| 7mG-asR-luc | 具 7-methylguanosine cap 的 antisense Rr-luc RNA |
| Lysate | 細胞萃取液，提供 RNA processing machinery |
| mRNA | 與相應 luciferase RNA 互補的 target mRNA |

- 研究者使用不同方式標記 RNA。
  - **s**：只標記 sense strand
  - **a**：只標記 antisense strand
  - **a/s**：兩條 strands 都標記

##### lane 1 and 2
- Lane 1 沒有 lysate，沒有明顯的 21-nt product
- Lane 2 加入 lysate 後，出現約 21-nt 的 RNA products
- 這表示 dsRNA 的 processing 需要 lysate 中的 cellular factors

##### lane 3 and 4
- 加入或不加入 target mRNA，都能看到短 RNA products
- 因此，dsRNA processing 本身不需要 target mRNA

##### lane 4, 5, 6, 7
- 研究者分別標記 sense 與 antisense strands...
  - Lane 4–5：sense strand 被標記
  - Lane 6–7：antisense strand 被標記
- 兩組都出現約 21-nt 的 products
- 這支持 **dsRNA 的兩條 strands 都會被加工成短 RNA**

> [!Note]
> ##### 結論
> - dsRNA is degraded into short pieces (21-23 nt)

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/generation_of_21%E2%80%9323-nt_RNA_fragments_in_an_RNAi_competent_Drosophila_embryo_extract--experiment_made_by_Zamore_and_collaborators_1128.png)

#### again 實驗
> [!Tip] 
> - 如果 dsRNA 真的能引導 target degradation，那麼改變 dsRNA 的位置，理論上也應該改變 mRNA 被切割的位置

- 研究者在 Rr-luc mRNA 的 **5′ cap 上進行 radioactive labeling**，再把 mRNA 與不同 dsRNA 一起加入 embryo extract
- 之後在**不同時間點取樣**，將 RNA fragments 進行 electrophoresis，最後用 autoradiography 偵測。

> [!Tip]
> - 為什麼要標記 5′ cap？因為這樣只有保留原始 5′ 端的 RNA fragments 能被偵測到 😏

- gel 上的 bands 代表的是保留 5′ label 的 RNA degradation products，所以3' 的單股會被水解掉
- 而且要注意，**band 越往下，代表 RNA fragment 越短。**所以這張 gel 可以讓研究者估算 cleavage 發生的位置
- 可以發現，似乎這個切點只會覆蓋在 "dsRNA 覆蓋的位置"，例如，由於 C 靠近5'，因此他產生了最短的片段，也就是說，**這張圖呈現出的是 "我的mRNA覆蓋在哪裡，我就會切哪裡"
**

> [!Note]
> - 底下箭頭代表的是甚麼呢? 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/the_trigger_dsRNA_dictates_the_boundaries_of_cleavage_of_mRNA_in_RNAi--experiment_made_by_Zamore_and_collaborators.png)

#### 再放大...
- 提高剛剛那張圖的解析，再做一次電泳...
  - 他們總共 mapping 了 16 個 cleavage sites。 
  - 其中 14 個呈現約 21–23 nt 的間距，所以可能酵素就是每 21–23 nt 切一刀
  - 有一個弱 cleavage site (箭頭指的)，正對應前一個 Figure 裡箭頭標示的那個 
  - 論文指出，這個弱位點與下一個 cleavage site 相距 **32 nt**，而不是典型的 21–23 nt
- 該箭頭例外的切割位點，位於一段連續七個 uracil residues 的序列之中
- 而且，**定位的 16 個 cleavage sites 中，有 14 個位於 uracil 上**

> [!Note]
> - 連續的U讓酵素不知道要在哪個固定位點下刀 🙂💀
> - 「奇怪，這個不符合一般切割間距的例外位點，竟然也落在一段 U-rich sequence 裡。難道 RNA sequence 本身也會影響切割位置？」🤔🤔
> - 作者發現 RNAi-associated cleavage 並不是完全隨機地發生在 RNA sequence 上，而是**呈現出對特定 nucleotide context 的偏好**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/cleavages_of_target_mRNA_in_RNAi_occur_at_21%E2%80%9323-nt_intervals--experiment_made_by_Zamore_and_collaborators_1128.png)

### 所以我說那個機制呢?
#### siRNA pathway
##### dsRNA
- single RNA strand 經過 **RdRP (RNA-dependent RNA polymerase)** 形成 long dsRNA
- RdRP 的工作是: 

$$RNA \xrightarrow{\text{RdRP}} dsRNA$$

- 它以 RNA 作為 template，合成互補的 RNA strand
- 因此原本的 ssRNA 會變成 dsRNA
- 當然，細胞可以透過 endocytosis 將外來的 dsRNA 送入細胞內

##### Dicer processing
- Dicer 本身就是一種 RNase III-family endonuclease
- 它會辨識 dsRNA，並將其切割成短的 RNA duplex，通常約 21～23 nt

$$long\ dsRNA \xrightarrow{\text{Dicer}} siRNA\ duplex$$

- Dicer 的結構具有兩個 RNase III catalytic domains，能夠協調切割 dsRNA 的兩條 strands
- 切割後的 siRNA duplex 通常具有：
  - 約 **21～23 bp** 的雙股 RNA
  - 兩端各自帶有短的 **3′ overhang**，典型為 2 nt
 

#### miRNA pathway
> [!Tip]
> - siRNA 的典型起點是 long dsRNA；miRNA 則是**細胞自己的 genome 編碼**出來的 regulatory RNA

##### RNA polymerase II 轉錄 pri-miRNA
- RNAP II 會轉錄 miRNA gene，產生 **pri-miRNA (primary microRNA)**
- pri-miRNA 是一條較長的 RNA，裡面含有可以形成 **hairpin structure** 的區域 (也就是圖中粉紅色那條有莖環結構的 RNA)

##### Microprocessor complex
- 接下來，pri-miRNA 在 nucleus 中接受加工。主要參與者有...

| Protein | 功能  |
| --- | --- |
| Drosha | RNase III endonuclease，負責切割 pri-miRNA |
| DGCR8 | 辨識 pri-miRNA 的 hairpin 結構，協助 Drosha 定位 |

- 兩者組成 **Microprocessor complex**
- Drosha 會在 hairpin 結構附近進行切割，將較長的 pri-miRNA 加工成較短的 **pre-miRNA (precursor miRNA)**
- 簡單理解...

$$pri\text{-}miRNA \xrightarrow{\text{Drosha + DGCR8}} pre\text{-}miRNA$$

<iframe src="https://Jacklyn301.github.io/molecular_model/9ASN_Human%20Drosha%20and%20DGCR8%20in%20complex%20with%20Pri-miR-98.html" width="100%" height="650px"></iframe>

> [!Important]
> - 這是 miRNA pathway 與典型 siRNA pathway 很重要的差異：
>   - **miRNA**：先經過 nuclear processing
>   - **siRNA**：典型情況下，long dsRNA 可以**直接在 cytoplasm 被 Dicer 加工**

##### Exportin-5
- pre-miRNA 形成之後，需要離開 nucleus，這時候會使用 **Exportin-5**
- 在 Ran-GTP 協助下，Exportin-5 可以辨識 pre-miRNA 的結構，形成 export complex，將它運送到 cytoplasm
- 到達 cytoplasm 後，Ran-GTP hydrolysis 協助 complex 解離，釋放 pre-miRNA

$$pre\text{-}miRNA_{\text{nucleus}} \xrightarrow{\text{Exportin-5}} pre\text{-}miRNA_{\text{cytoplasm}}$$

<iframe src="https://Jacklyn301.github.io/molecular_model/3A6P_Crystal%20structure%20of%20Exportin-5_Ran-GTP_pre-miRNA%20complex.html" width="100%" height="650px"></iframe>

##### Dicer 再加工一次
- pre-miRNA 到達 cytoplasm 後，同樣會遇到 Dicer
- Dicer 將 hairpin precursor 切割，產生較短的 miRNA duplex

$$pre\text{-}miRNA \xrightarrow{\text{Dicer}} miRNA\ duplex$$

- miRNA duplex 的兩條 strands 都是 RNA
  - 其中通常只有一條會成為主要的 functional guide strand
  - 另一條則稱為 passenger strand


<iframe src="https://Jacklyn301.github.io/molecular_model/7XW2_Cryo-EM%20structure%20of%20human%20DICER-pre-miRNA%20in%20a%20dicing%20state.html" width="100%" height="650px"></iframe>

#### RISC loading
- RISC = RNA-induced silencing complex
- 它不是單一蛋白質，而是一組參與 RNA silencing 的 protein complex
- 其中最重要的核心蛋白質是 **Argonaute (AGO)**

> [!Tip]
> - 下圖的 PIWI 區域帶有 RNase H 活性 😗

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_slicer_activity_of_Argonaute_1128.png)

<iframe src="https://Jacklyn301.github.io/molecular_model/10JG_Structure%20of%20Human%20Argonaute2-miR200b%20RISC%20bound%20to%2013nt%20long%20target%20in%20open%20conformation.html" width="100%" height="650px"></iframe>

- siRNA duplex 或 miRNA duplex 會被載入 Argonaute-containing complex
- 這個步驟稱為 **RISC loading**

##### Duplex loading
- small RNA duplex 被載入 RISC
- 此時兩條 strands 都還存在 Guide strand 和 Passenger strand
    

##### Passenger strand removal
- RISC 需要選擇哪一條 strand 作為 guide，而 Passenger strand 會被移除
- 某些情況下，Argonaute 可以直接切割 passenger strand；其他情況則可透過解旋與移除機制完成

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/delivery_of_single-stranded_siRNA_to_RISC--the_names_of_the_proteins_are_from_Drosophila_1128.png)

#### target (👉ﾟヮﾟ)👉
- 當 mature RISC 遇到 target RNA，guide strand 就會與 target sequence 進行 base pairing
- 這裡有兩種常見情況...

##### siRNA：高度互補配對
- siRNA 通常與 target mRNA 有**高度甚至近乎完全的序列互補**
- Argonaute 中具有 slicer activity 的成員 (例如 AGO2) 可以直接切割 target RNA

##### miRNA：通常是不完全互補配對

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/two_pathways_to_gene_silencing_by_miRNAs_1128.png)

- miRNA 則常常不需要與 target mRNA 完全互補。
- 只要 seed region 與 target mRNA 有**部分配對**，就可能產生 regulatory effect，通常不是切斷，而是...
  - Inhibition of translation
  - Deadenylation
  - Decapping

#### 總結在這

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/mechanism_of_RNAi_1128.png)

### 補充
#### 不是只有 Drosha
一般 canonical miRNA pathway：

$$pri\text{-}miRNA \xrightarrow{\text{Drosha + DGCR8}} pre\text{-}miRNA$$

- Mirtron pathway 則是：

$$pre\text{-}mRNA \xrightarrow{\text{Spliceosome}} spliced\ intron$$

- 接著 intron 經過折疊，形成類似 pre-miRNA 的 hairpin
- 所以 Mirtron 的來源不是獨立的 miRNA primary transcript，而是一般基因的 intron
- 在正常 splicing 中
  - 5′ splice site 被辨識
  - Branch point A 參與第一步 transesterification
  - Intron 形成 lariat structure
  - 第二步 transesterification 將兩個 exons ligate 起來
- 這時候會產生兩個產物：
  - Mature mRNA
  - Excised intron lariat
- 而**這個 intron lariat 裡面就包含 Mirtron sequence**


> [!Note]
> - 所以不要小看一般intron，他們可能也是有用的 ! 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/epigenetic_regulation_of_microRNA.jfif)

#### siRNA amplification
> [!Tip]
> - **RNAi 不一定是一次性的 silencing。有些生物可以把最初的 siRNA 訊號放大，產生更多 siRNA，讓 gene silencing 持續擴散**

- 這個機制叫做 **siRNA amplification**，核心角色是 **RNA-dependent RNA polymerase (RdRP)**
- 一般 RNAi 的基本流程是：

$$dsRNA \xrightarrow{Dicer} siRNA \xrightarrow{RISC} target\ mRNA\ silencing$$

- 但具有 RdRP 的生物還能多做一件事: **利用已經存在的 siRNA 作為起始訊號，讓 RdRP 在 target RNA 上合成新的 complementary RNA strand，重新製造 dsRNA**
- 然後新 dsRNA 再被 Dicer 切割，就能產生更多 siRNA
- siRNA 的 Guide strand 與 target mRNA 上的互補序列進行 base pairing
- 此時，siRNA 不只是讓 RISC 辨識 target (也就是切開)，它還能**提供一個起始位置，讓 RdRP 開始合成 RNA**
- RdRP 以 RNA 作為 template，合成新的 RNA strand
  - siRNA guide strand 與 target mRNA 配對
  - RdRP 利用 target mRNA 作為 template
  - 合成與 target mRNA 互補的新 RNA strand
  - **形成新的 dsRNA**

> [!Warning]
> - RdRP **不是把原本的 siRNA 複製一份 !!** 😾
> - 它是利用 target mRNA 作為 template，合成新的 complementary RNA，進而形成 第二種不同於原本 siRNA 序列，但 target 同一條 mRNS 的 dsRNA
> - 不是所有物種都有這種東西 !!
> 
> | 生物  | RdRP-mediated siRNA amplification |
> | --- | --- |
> | C. elegans | 有，secondary siRNA 很重要 |
> | 植物  | 有，參與 systemic RNA silencing 等機制 |
> | 哺乳類 | **沒有典型的 RdRP-dependent siRNA amplification** |

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/amplification_of_siRNA_1128.png)

#### RNA-directed heterochromatin formation
- RITS 全名是 **RNA-induced Transcriptional Silencing complex**
- 它主要在 *Schizosaccharomyces pombe*（裂殖酵母）的 RNAi-mediated heterochromatin formation 研究中被描述
- 其中核心成員包括...
  - **Ago1**：Argonaute protein，負責結合 siRNA
  - **Chp1**：包含 chromodomain 的蛋白質，可辨識甲基化的 histone H3
  - **Tas3**：協助組裝及穩定 RITS complex
- **RITS 並不是直接用 siRNA 去辨識 DNA sequence**
- 它主要是透過 guide RNA 與正在轉錄的 nascent RNA 配對，間接定位到相應的 chromosomal region
- 當 RITS 透過 siRNA 與 nascent RNA 配對後，會促進 histone modification

> [!Tip]
> - 其中最重要的是就是 **Histone H3 lysine 9 methylation (H3K9me)**
> - 當 H3K9 methylation 增加時，更多 Swi6 就能被招募到該區域，最終形成染色質

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/model_for_the_involvement_of_the_RNAi_machinery_in_the_heterochromatization_at_Schizosaccharomyces_pombe_centromere_1128.png)


| 特徵  | RISC | RITS |
| --- | --- | --- |
| 全名  | RNA-induced silencing complex | RNA-induced transcriptional silencing complex |
| 核心角色 | Argonaute | Ago1 等 |
| Guide RNA | siRNA / miRNA | siRNA |
| 主要 target | 通常是 target RNA | 與 chromatin-associated nascent RNA 配對 |
| 主要作用 | Post-transcriptional silencing | Transcriptional silencing |
| 結果  | mRNA degradation / translation repression | Heterochromatin formation |













































