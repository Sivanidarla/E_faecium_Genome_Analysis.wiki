# Core Analyses

The core workflow focused on reconstructing and analysing the genome of *Enterococcus faecium* E745 and examining its transcriptional response during growth in human serum. The analyses included PacBio genome assembly and evaluation, genome annotation, comparison of the assembled chromosome with the published E745 reference genome, RNA-seq quality control and preprocessing, read mapping and counting, and differential expression analysis.

The PacBio assembly generated in this project was used as the reference genome for the downstream core analyses.

## 1. PacBio Genome Assembly and Assembly Evaluation

Genome assembly was performed to reconstruct the *E. faecium* E745 genome from PacBio long reads. Long-read sequencing is useful for bacterial genome assembly because longer reads can span repetitive regions that are difficult to resolve using short reads alone (Wick et al., 2017). The PacBio reads were assembled using CANU. The resulting assembly was evaluated using QUAST to examine its size and continuity before it was used for downstream analyses. The CANU assembly contained 10 contigs with a total assembly length of 3,115,034 bp. The largest contig was 2,762,475 bp and the N50 was also 2,762,475 bp.

| Metric | Result |
|---|---:|
| Number of contigs | 10 |
| Total assembly length | 3,115,034 bp |
| Largest contig | 2,762,475 bp |
| N50 | 2,762,475 bp |
| N90 | 199,382 bp |
| L50 | 1 |
| L90 | 2 |
| GC content | 37.80% |

The largest contig, `tig00000001`, was chromosome-sized. Its length of 2,762,475 bp was very close to the 2,765,010 bp chromosome reported for E745 by Zhang et al. (2017). The N50 being equal to the length of this contig and an L50 of 1 also showed that a large proportion of the genome was reconstructed as one continuous sequence.

Zhang et al. (2017) reported a complete E745 genome containing one chromosome and six plasmids. The CANU assembly obtained in this project contained 10 contigs, so it did not reconstruct the genome into the same number of complete replicons as the published assembly. However, the chromosome was recovered with high continuity and the assembly was suitable for the downstream annotation and RNA-seq analyses. The comparison of this assembly with the Illumina-only and hybrid assemblies is presented separately on the [[1. Genome assembly with Nanopore and Illumina reads]] page.

## 2. Genome Annotation and Synteny Analysis

The CANU assembly was annotated using Prokka to identify genomic features and obtain gene coordinates and locus tags. These annotations were also needed later for assigning RNA-seq reads to genes. Prokka identified 3,093 coding sequences, 70 tRNA genes, and one tmRNA gene. Of the predicted coding sequences, 1,361 were annotated as hypothetical proteins.

| Feature | Count |
|---|---:|
| CDS | 3,093 |
| tRNA | 70 |
| tmRNA | 1 |
| Hypothetical proteins | 1,361 |

Zhang et al. (2017) reported 3,095 predicted coding sequences across the complete E745 genome. The 3,093 CDS detected in this project were therefore close to the number reported for the published genome. The small difference may reflect differences between the reconstructed assembly and the published genome as well as differences in the annotation workflow. A large number of predicted proteins were annotated as hypothetical proteins because Prokka could identify them as probable coding sequences without assigning a specific known function. The resulting annotation was used for the later RNA-seq read-counting analysis. The structure of the chromosome assembly was then compared with the published E745 chromosome. The largest assembled contig, `tig00000001`, was aligned against the E745 chromosome reference CP014529 using MUMmer.

Two major alignment blocks were obtained:

| Reference region | Assembly region | Identity |
|---|---|---:|
| 1–1,342,098 | 1,420,421–2,762,475 | 99.99% |
| 1,344,526–2,765,010 | 1–1,420,420 | 99.99% |

The alignment covered almost the entire chromosome and showed 99.99% sequence identity in both major alignment blocks. This strongly supported the identification of `tig00000001` as the E745 chromosome. The blocks appeared in a different coordinate order compared with the reference. Since a bacterial chromosome is circular but is represented as a linear sequence in a FASTA file, differences in the selected starting coordinate can affect the appearance of a whole-chromosome alignment.

![Figure 1. Synteny between the E745 reference chromosome and assembled chromosome](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_03_Genome_Synteny_E745_vs_Assembly.png)

*Figure 1. MUMmer comparison between the published E745 chromosome CP014529 and the assembled chromosome candidate `tig00000001`.*

Together with the chromosome-sized length obtained from the assembly, the high sequence identity and near-complete alignment provided additional support for the quality of the main CANU contig.

## 3. RNA-seq Quality Control and Read Preprocessing

RNA-seq quality control was performed before mapping to identify technical problems in the sequencing reads that could interfere with read alignment and gene-expression analysis. The RNA-seq dataset contained six paired-end libraries, consisting of three biological replicates grown in serum and three grown in BHI.

| Sample | Condition |
|---|---|
| ERR1797969 | Serum |
| ERR1797970 | Serum |
| ERR1797971 | Serum |
| ERR1797972 | BHI |
| ERR1797973 | BHI |
| ERR1797974 | BHI |

FastQC was first run on the raw RNA-seq reads. The raw reads generally passed the checks for basic statistics, per-base sequence quality, per-sequence quality, and per-base N content. Frequent failures were observed for per-base sequence content, sequence duplication levels, overrepresented sequences, and adapter content. Because adapter contamination and other unwanted sequence could interfere with downstream mapping, the RNA-seq reads were trimmed before further analysis. The number of reads discarded during preprocessing differed between samples.

| Sample | Condition | Discarded reads |
|---|---|---:|
| ERR1797969 | Serum | 15,864,536 |
| ERR1797970 | Serum | 14,993,746 |
| ERR1797971 | Serum | 17,372,801 |
| ERR1797972 | BHI | 16,790,381 |
| ERR1797973 | BHI | 12,761,685 |
| ERR1797974 | BHI | 13,585,553 |

FastQC was run again after trimming to check the quality of the processed reads before mapping. Adapter content improved strongly and was reported as PASS in all trimmed files, while per-base sequence quality remained good. Some warnings or failures remained for sequence content, GC content, sequence duplication, overrepresented sequences, and sequence-length distribution. These results showed that trimming successfully addressed the clear adapter-content problem, although not every FastQC warning disappeared after preprocessing. The trimmed reads were retained for downstream mapping. Their suitability for further analysis was also supported by the subsequent mapping results, where more than 98% of reads mapped to the assembled E745 genome in every sample.

## 4. RNA-seq Mapping and Read Counting

The trimmed RNA-seq reads were mapped against the CANU assembly to determine where the sequenced transcripts originated in the reconstructed E745 genome. Mapping also provided a way to evaluate how well the RNA-seq reads matched the assembly used as the reference. The paired-end reads were aligned against the CANU assembly using BWA. The resulting alignments were stored as sorted BAM files, and mapping statistics were obtained using SAMtools.

Mapping was consistently high across all six RNA-seq samples.

| Sample | Condition | Total reads | Mapped reads | Mapping rate | Properly paired |
|---|---|---:|---:|---:|---:|
| ERR1797969 | Serum | 26,172,310 | 25,702,067 | 98.20% | 96.00% |
| ERR1797970 | Serum | 29,422,976 | 28,925,032 | 98.31% | 96.17% |
| ERR1797971 | Serum | 28,111,996 | 27,617,743 | 98.24% | 96.33% |
| ERR1797972 | BHI | 27,538,339 | 27,141,532 | 98.56% | 96.72% |
| ERR1797973 | BHI | 27,418,657 | 27,042,279 | 98.63% | 96.80% |
| ERR1797974 | BHI | 24,849,662 | 24,504,135 | 98.61% | 96.79% |

The mapping rates ranged from 98.20% to 98.63%, while the proportion of properly paired reads ranged from 96.00% to 96.80%. There were no large differences in mapping percentage among the biological replicates. These high mapping rates showed that the processed RNA-seq reads matched the reconstructed E745 genome well. They also provided additional support for using the CANU assembly as the reference for the expression analysis.

After mapping, HTSeq was used to assign mapped reads to the genomic features identified by Prokka. Individual count files were generated for the six samples and combined into a gene-level count matrix. Of the 3,093 annotated CDS, 2,988 genes, corresponding to 96.6%, had at least one detected read in at least one of the six samples. A total of 105 genes, or 3.4%, had zero counts in all samples. In addition, 2,814 genes, corresponding to 91.0%, had at least 10 reads in at least two samples.

The distribution of gene-level counts was visualized after transforming the counts as log10(count + 1), which made the wide range of count values easier to display.

![Gene count histogram](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/Figures/gene_count_histogram.png)

*Figure 2. Distribution of RNA-seq read counts across annotated genes shown as log10(count + 1). The dashed line marks zero detected counts.*

The figure shows a group of genes with no detected counts followed by a broad distribution of genes with different expression levels. Overall, reads were detected for most annotated genes, and the combined count matrix provided the input for the differential expression analysis.

## 5. Differential Expression Analysis

Differential expression analysis was performed to identify genes whose expression differed between E745 grown in human serum and E745 grown in BHI. This allowed the transcriptional response of the bacterium to the serum growth condition to be examined. The HTSeq count matrix was analysed using DESeq2. Three serum biological replicates were compared with three BHI biological replicates. DESeq2 normalization was applied before differential expression testing to account for differences in sequencing depth and library size between samples (Love et al., 2014).

Genes were considered significantly differentially expressed when the adjusted p-value was below 0.001 and the absolute log2 fold change was greater than 1. Positive log2 fold change represented higher expression in serum, while negative log2 fold change represented lower expression in serum.

| Differential expression result | Number of genes |
|---|---:|
| Genes retained after filtering | 2,911 |
| Significant genes | 1,194 |
| Higher expression in serum | 611 |
| Lower expression in serum | 583 |

A total of 1,194 genes passed the significance criteria. Of these, 611 showed higher expression in serum and 583 showed lower expression in serum. The relationship between the six samples was first examined using principal component analysis. The PCA plot showed clear separation between serum and BHI samples, while the biological replicates within each condition clustered together.

![Figure 3. RNA-seq PCA plot](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_04_RNAseq_PCA_BHI_vs_HSerum.png)

*Figure 3. Principal component analysis of the six RNA-seq samples. Serum and BHI samples separate according to growth condition, while biological replicates cluster within each condition.*

The clustering showed that the growth condition was a major source of variation in the RNA-seq dataset and that the biological replicates behaved consistently.

An MA plot was used to examine the relationship between mean normalized expression and log2 fold change. Genes were distributed above and below zero across the range of mean expression levels, showing both increased and decreased expression in serum relative to BHI.

![Figure 4. MA plot of differential expression between serum and BHI](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/df353ca68b23699ff40e20fd1ab84b465e965894/Figures/MA_plot_Serum_vs_BHI.png)

*Figure 4. MA plot showing log2 fold change against mean normalized counts for the serum versus BHI comparison.*

The overall pattern of differential expression was also visualized using a volcano plot.

![Figure 5. RNA-seq volcano plot](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_05_RNAseq_Volcano_BHI_vs_HSerum.png)

*Figure 5. Volcano plot showing differential gene expression between serum and BHI conditions.*

Together, the PCA, MA plot, and volcano plot showed substantial transcriptional differences between E745 grown in serum and E745 grown in BHI.

Zhang et al. (2017) reported 860 genes with significantly different expression between BHI and heat-inactivated human serum using the significance criteria reported in their study. The analysis performed in this project identified 1,194 significant genes using an adjusted p-value below 0.001 and an absolute log2 fold change greater than 1. The exact numbers were therefore not identical. The computational workflows also differed. This project used the CANU assembly , Prokka annotation, BWA mapping, HTSeq read counting, and DESeq2 for differential expression analysis, whereas Zhang et al. (2017) used the completed E745 genome and the RNA-seq analysis workflow described in their study.

Despite the difference in the exact number of significant genes, both analyses showed that growth in human serum was associated with extensive changes in gene expression in *E. faecium* E745.

# References

Love, M. I., Huber, W., & Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome biology, 15(12), 550. https://doi.org/10.1186/s13059-014-0550-8

Wick, R. R., Judd, L. M., Gorrie, C. L., & Holt, K. E. (2017). Unicycler: Resolving bacterial genome assemblies from short and long sequencing reads. PLoS computational biology, 13(6), e1005595. https://doi.org/10.1371/journal.pcbi.1005595

Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M. R. C., Bonten, M. J. M., Mesnage, S., Willems, R. J. L., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9