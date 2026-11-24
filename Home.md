# NIBB GITC 2027 春 ゲノム解析入門 〜アセンブルからアノテーションまで〜

**開催日：2027年3月4日(木) 〜 5日(金) 開催**

自然科学研究機構 基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース (GITC)  
**ゲノム解析入門 〜アセンブルからアノテーションまで〜**

- [公式HP@NIBB](https://www.nibb.ac.jp/gitc/)
- **[[講義資料・サンプルデータ・配信に関する著作権・利用条件および免責事項|terms]]** **(※ご利用前に必ずご確認ください)**

---

## 1. 日程・宿題・講義資料

### 日程・タイムテーブル
- **[[Program（開催日程）|program]]**

### 宿題
トレーニングコースをより深く理解するため、以下の宿題に取り組んだ上でご参加ください。
- **[[宿題|homework]]**

### 講義資料（カラー版PDF）
*(※正常に表示されない場合は、リンク先右上のダウンロードボタンからPCに保存してご覧ください)*

#### 1. 導入
- [演習環境への移動]() *(※必要に応じて資料を追加)*
- [概論](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/1-1_GITC2026Mar_overview_HO.pdf)
- いきなり実践〜納豆菌のゲノム解析 *(配布資料はありません。[[Exercise（演習問題）|exercise]] の ex101 をご確認ください)*

#### 2. アセンブル
- [k-mer解析とゲノムサイズ推定](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-1_GITC2026Mar_kmer_HO.pdf)
- [ゲノムのアセンブル](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-2_GITC2026Mar_assembly_HO.pdf)
- [遺伝子予測](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-3_GITC2026Mar_annot_gene_pred_HO.pdf)

#### 3. アノテーション
- [機能アノテーション + オーソログ解析](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/3-1_homology.pdf)
- [Gene Ontology](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/3-2_GO.pdf)
  - 演習用データ（`~/gitc_genome/data/IU/3_go` 等に配置）: [goslim_generic.obo](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/goslim_generic.obo) / [lth.emapper.annotations](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/lth.emapper.annotations)

#### 4. ゲノム情報の可視化
- [ゲノムブラウザ概論](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/4-1_GITC2026Mar_Visualize_HO.pdf)
- [IGVとデータフォーマット](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/4-2_IGVとデータフォーマット.pdf)

#### 5. 比較ゲノム解析
- [比較ゲノム](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/5-1_GITC2026Mar_CompGenom_HO.pdf)

### 演習問題
- **[[Exercise（演習問題）|exercise]]**

---

## 2. サポート・補足・発展資料

### トラブルシューティング・正誤表・Tips
- **[[よくある質問（FAQ・エラー逆引き集）|faq]]**
- **[[Errata（正誤表）|errata]]** *(テキストの修正箇所が見つかればここに記します。練習問題はWikiを直接修正します)*
- **[[Tips（解析のヒント・補足集）|tips]]**

### サンプルデータ（講習会後・自習用）
- [サンプルデータ一式](https://www.nibb.ac.jp/gitc/dataset/gitc202603.html) *(※約10GBと非常に重いためダウンロード時にご注意ください)*

---

## 3. 受講後アンケート

講習会終了後、今後の運営改善のためアンケートへのご協力をお願いいたします。
- 受講生（現地参加）の方: 後日記載

---

## Web links

### 計算科学研究センター・参考コース
- [RCCSホームページ](https://ccportal.ims.ac.jp/) : 自然科学研究機構 計算科学研究センター
- [NIBB GITC 生命科学者のためのインフォマティクス入門](https://github.com/nibb-unix/gitc202702-unix/wiki) : UNIX・Rの基礎を扱う先行コースWiki

### ゲノム解析・アセンブリ・アノテーション関連ツール
**NGS Informatics**
- [samtools](http://www.htslib.org)
- [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
- [RSEM](http://deweylab.biostat.wisc.edu/rsem/)
- [bedtools](https://github.com/arq5x/bedtools2)
- [IGV](http://www.broadinstitute.org/software/igv/)
- [JBrowse](http://jbrowse.org/)
- [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml)
- [StringTie](http://www.ccb.jhu.edu/software/stringtie/)
- [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
- [Salmon](https://combine-lab.github.io/salmon/)
- [SRAtoolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=std)
- [cutadapt](https://cutadapt.readthedocs.io/en/stable/)
- [seqkit](https://bioinf.shenwei.me/seqkit/)

**R**
- [R home](https://www.r-project.org/)
- [Bioconductor](http://www.bioconductor.org/)
  - [edgeR](http://www.bioconductor.org/packages/release/bioc/html/edgeR.html)

**Programming**
- [BioRuby](http://bioruby.open-bio.org/)
- [BioPerl](http://bioperl.org)
- [BioPython](http://biopython.org/wiki/Main_Page)

**Gene Ontology**
- [Gene Ontology Consortium](http://www.geneontology.org/)

**NGS Informatics (Obsolete)**
- [eXpress](http://bio.math.berkeley.edu/eXpress/overview.html)
- [tophat2](https://ccb.jhu.edu/software/tophat/index.shtml)
- [cufflinks](http://cole-trapnell-lab.github.io/cufflinks/)

---

## 参考図書
自習による発展学習の参考に。

- **[新Linux/UNIX入門 改訂](https://www.sbcr.jp/)**
  - 林晴比古 [ISBN: 9784797327427] UNIXの基本操作・コマンドを体系的に学びたい方に
- **[バイオサイエンスの統計学 正しく活用するための実践理論](https://www.nankodo.co.jp/g/g9784524220366/)**
  - 統計の基礎や検定の選び方について充実した教科書
- **[Rの基礎とプログラミング技法](https://www.maruzen-publishing.co.jp/item/b294191.html)**
  - Rプログラミングの基礎からパッケージ作成法まで