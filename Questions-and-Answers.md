# ****Questions for grade 4****

To get a grade 4 you need to answer all questions 1-27.

### ****Reads quality control****

**1\. How is the quality of your data?**

The overall read quality was sufficient for downstream analysis. FastQC showed some warnings and failures in the raw reads, particularly related to adapter content and sequence duplication. After trimming, the retained reads showed improved quality and were suitable for downstream mapping..

**2\. What can generate the "fails" in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

The FastQC fails can be caused by adapter contamination, duplicated reads, low-quality bases near the ends of reads, or biased sequence composition. These issues can affect mapping, assembly quality, and differential expression analysis if they are not corrected. Trimming and quality filtering help reduce these problems before downstream analyses.

### ****Reads preprocessing****

**3\. How many reads have been discarded after trimming?**

| **Sample** | **Condition** | **Discarded reads** |
| ---------- | ------------- | ------------------- |
| ERR1797969 | Serum         | **15,864,536**      |
| ERR1797970 | Serum         | **14,993,746**      |
| ERR1797971 | Serum         | **17,372,801**      |
| ERR1797972 | BHI           | **16,790,381**      |
| ERR1797973 | BHI           | **12,761,685**      |
| ERR1797974 | BHI           | **13,585,553**      |

**4\. How can this affect your future analyses and results?**

If too many reads are removed, sequencing depth becomes lower and lowly expressed genes may become harder to detect. However, removing poor-quality reads is important because low-quality bases and adapters can produce incorrect mapping and biased results.

**5\. How is the quality of your data after trimming?**

The read quality improved after trimming and the cleaned reads were suitable for downstream analysis. The RNA-seq mapping percentages were very high for all samples, around 98%, indicating that the trimmed reads were of good quality.

**6\. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**

The reads were trimmed using leading (3), trailing (3), and slidingwindow (4:15). The leading and trailing thresholds of Q3 were used to remove low-quality bases from the ends of the reads. The slidingwindow setting was used to trim regions where the average quality of a 4-base window fell below Q15. These thresholds were used to remove low-quality sequence while retaining sufficient read length for downstream mapping.

### ****Genome and Metagenome Assembly****

**7\. What information can you get from the plots and reports given by the assembler (if you get any)?**

The assembler output provided information about contig length, number of reads, possible repeats, bubbles, and circularity of contigs. The Canu assembly output also showed which contigs were likely circular, which helped identify possible plasmids.

**8\. What intermediate steps generate informative output about the assembly?**

Useful intermediate outputs included the Canu assembly logs, contig headers, SPAdes assembly graphs, QUAST reports, and fasta assembly files. These outputs helped evaluate assembly quality, fragmentation, and continuity.

**9\. How many contigs do you expect? How many do you obtain?**

The published E745 genome contains one chromosome and six plasmids, so around seven complete replicons would be expected in a complete assembly. The PacBio Canu assembly produced 10 contigs, including one chromosome-sized contig and several smaller plasmid-associated contigs.

**10\. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**

Different assemblers do not usually produce identical results because they use different algorithms and sequencing data types. The Illumina-only assembly was highly fragmented with 204 contigs and N50 of 49,306 bp. The hybrid assembly improved continuity with 16 contigs and N50 of 488,217 bp. The PacBio Canu assembly produced the best continuity with 10 contigs and N50 of 2,762,475 bp. Long reads improve repeat resolution and genome continuity, which explains these differences.

**11\. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

K-mers are DNA sequences of length k that are used to construct the assembly graph. Small k-mers provide greater sensitivity at low coverage but can increase ambiguity in repetitive regions, whereas large k-mers provide greater specificity but require higher coverage and can result in fragmented assemblies when coverage is insufficient.

**12\. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Read correction attempts to identify and fix sequencing errors before assembly. This improves overlap detection between reads and reduces assembly errors, especially for long-read sequencing data that have higher raw error rates.

### ****Assembly evaluation****

**13\. How does your assembly compare with the reference assembly? What could have caused the differences?**

The published E745 genome contains a 2,765,010 bp chromosome and six plasmids. The largest Canu contig was 2,762,475 bp, which is very close to the expected chromosome size. The total assembly length was around 3.1 Mbp. Differences between the assemblies can result from unresolved repetitive regions, sequencing errors, and differences in assembly and polishing approaches.

**14\. Do you think your assembly is better/worse than the public one?**

The public assembly is more complete and polished because it contains a fully closed chromosome and plasmids. However, the PacBio Canu assembly still showed high continuity and was suitable for downstream analyses such as annotation, AMR detection, and RNA-seq mapping.

### ****Annotation****

**15\. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

Prokka detected coding sequences (CDS), tRNA genes, and tmRNA genes. tRNA and tmRNA predictions are generally more reliable because these genes are highly conserved. Functional predictions for protein-coding genes are less certain when they are annotated as hypothetical proteins.

**16\. How can you evaluate the quality of the obtained functional annotation?**

Annotation quality can be evaluated by comparing the results with published annotations, checking if expected genes are present, and comparing predicted proteins against databases such as UniProt, KEGG, BLAST, or eggNOG.

**17\. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

The annotation detected 3,093 CDS features, 70 tRNA genes, and 1 tmRNA gene. Zhang et al. (2017) reported 3,095 predicted coding sequences across the chromosome and plasmids of E745. Therefore, this analysis detected two fewer CDS than the published genome. The small difference may be related to differences in the genome assembly and annotation workflow.

**18\. How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?**

1361 genes were annotated as hypothetical proteins. These are predicted protein-coding genes for which no reliable functional annotation could be assigned by the annotation databases used by Prokka. Further characterization could be performed using additional protein databases, BLAST searches, protein-domain analysis, and comparative genomics.

### ****Mapping****

**19\. What percentage of your reads map back to your contigs? Why do you think that is?**

The RNA-seq mapping percentages were approximately 98.20%, 98.31%, 98.24%, 98.56%, 98.63%, and 98.61% for the six samples. The high mapping percentages indicate that the assembly represents the sequenced strain well and that the read quality was good.

**20\. What do you interpret from your read coverage differences across the genome?**

Coverage differences mainly reflect differences in gene expression levels because RNA-seq reads were mapped to the genome. Highly expressed genes showed higher coverage, while lowly expressed genes showed lower coverage. Some regions may also have lower coverage because of repetitive sequences or mapping ambiguity.

**21\. Do you see big differences between replicates?**

No major differences were observed between replicates. The mapping percentages were very similar across all samples, and the PCA plot showed that samples grouped mainly according to growth condition.

### ****Read counting****

**22\. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

The read-count distribution was right-skewed, with many genes showing relatively low counts and fewer genes showing very high counts. Of the 3,093 annotated genes, 2,988 (96.6%) had at least one detected read in at least one of the six samples, while 105 genes (3.4%) had zero counts in all samples. Furthermore, 2,814 genes (91.0%) had at least 10 reads in at least two samples, indicating that most genes had substantial read support across multiple samples. Very low read counts provide limited evidence for reliable expression because they are more affected by sampling variation.

![Gene count histogram](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/Figures/gene_count_histogram.png)

### ****Expression analyses****

**23\. If your expression results differ from those in the published article, why could it be?**

Differences may be caused by using a different assembly, different annotation versions, different mapping and counting software, different statistical thresholds, or biological and technical variation between experiments.

**24\. How do the different samples and replicates cluster together?**

The PCA plot showed that the serum samples clustered together and the BHI samples clustered together. Biological replicates within the same condition also grouped closely, indicating good reproducibility.

**25\. How did you sort your differential expression results? Why?**

The differential expression results were sorted mainly by adjusted p-value and log2 fold change. Adjusted p-values help identify statistically significant genes, while log2 fold change shows the magnitude and direction of expression change.

**26\. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Normalization is necessary because sequencing depth and library sizes differ between samples. DESeq2 performs normalization automatically using size factors before differential expression analysis.

**27\. What would you do to increase the statistical power of your expression analysis?**

Statistical power could be improved by increasing the number of biological replicates, improving sequencing depth, and reducing technical variation between samples.

# ****Questions for grade 5****

To achieve a grade of 5, you must answer the questions for two of your additional analyses. The specific analyses will depend on your project and the specific analyses you have done. If you performed an analysis that is not listed among the suggested extra analyses, please consult the TAs, and they will provide appropriate questions for your analysis.

### ****1\. Genome assembly with Nanopore and Illumina reads****

**1\. Which assembly is more suitable for downstream analyses? Why?**

The PacBio Canu assembly was the most suitable for downstream analyses because it had the highest continuity. It produced only 10 contigs and had an N50 of 2,762,475 bp, which made it more suitable for annotation, AMR analysis, and plasmid investigation than the fragmented Illumina-only assembly.

**2\. What is the size of the largest contig of each assembly?**

| **Assembly**                        | **Largest contig** |
| ----------------------------------- | ------------------ |
| Illumina-only assembly              | 114,283 bp         |
| Hybrid Nanopore + Illumina assembly | 840,748 bp         |
| PacBio Canu assembly                | 2,762,475 bp       |

**3\. Which assembly do you think is more accurate?**

Based on the available assembly statistics, the PacBio CANU assembly was the most contiguous, with the lowest contig count and the highest N50. However, these statistics do not directly measure base-level sequence accuracy.

**4\. Compare total assembly length to known/expected genome size.**

The published E745 genome contains a chromosome of about 2.76 Mbp together with several plasmids. The PacBio Canu assembly had a total assembly size of around 3.1 Mbp, which is reasonable when plasmid contigs are included. The Illumina-only assembly was shorter and more fragmented than the hybrid and PacBio assemblies.

### ****2\. Plasmid identification****

**1\. Based on your BLAST results, how many total plasmids did you identify in your E. faecium (canu) assembly? Assemblers sometimes break a single true plasmid into multiple smaller contigs. Did you find evidence of a single plasmid being fragmented across multiple contigs in your assembly? If yes: Choose one specific case study. State the exact tig numbers involved, and explain the analyses that you performed to prove these separate contigs actually belong to the same plasmid. Provide screenshots of your results to support your explanation.**

Four plasmid-associated contigs were identified in the Canu assembly: tig00000002, tig00000005, tig00000007, and tig00000008. BLAST and PlasmidFinder results showed strong similarity to known Enterococcus faecium plasmids. No strong evidence was found showing that a single plasmid had fragmented into multiple contigs, so no specific fragmentation case was concluded.

**2\. Based on your (canu) assembly output, which specific contigs did you identify as circular plasmids? Please list their exact tig numbers and provide a screenshot of your terminal showing the circularity evidence.**

The following contigs were identified as circular because the Canu output contained "suggestCircular=yes":

| **Contig**  |
| ----------- |
| tig00000005 |
| tig00000007 |
| tig00000008 |

These contigs were considered likely circular plasmid-associated contigs.

![Circular plasmids](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/Figures/circular_plasmids.png)


**3\. Select one of the circular contigs that you identified as a plasmid in Q2a. Run a BLAST search against Enterococcus faecium using the sequence from that specific contig. In your top 10 hits, is the E745 strain present? Provide a screenshot of your BLAST results showing the top hits and clearly state which tig number you chose to search.**

tig00000005 was selected for the BLAST search. The E745 strain was present in the top BLAST hits, where the contig matched Enterococcus faecium strain E745 plasmid pl2.

![BLAST hits](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/Figures/Blast_hits.png)

**4\. Looking at the E745 strain hit from the BLAST search you just performed, what is the exact Accession Number and the Percentage Identity? Provide a screenshot that displays both of these values for your specific hit.**

The E745 plasmid hit for tig00000005 had accession number CP014531. The percentage identity was approximately 99.98%.

![BLAST hit strain](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/Figures/Blast_hit_strain.png)

### ****3\. Evaluating antibiotic resistance potential****

**1\. How many antibiotics is the strain predicted to be resistant to? And sensitive?**

The ResFinder/PointFinder phenotype analysis predicted resistance to 15 antimicrobials. A total of 76 antimicrobial entries were reported as “No resistance.” However, “No resistance” should not be interpreted as confirmed sensitivity, because the output states that it only means no resistance determinant represented in the databases was detected. Unknown or unimplemented resistance mechanisms could still be present.

**2\. Which mutation in the gene gyrA confers resistance to nalidixic acid and ciprofloxacin? And in the gene parC?**

The mutation detected in gyrA was p.E87G, with nucleotide change GAG to GGG and amino acid change E to G. The mutation detected in parC was p.S80I, with nucleotide change AGC to ATC and amino acid change S to I. Both mutations are associated with resistance to nalidixic acid and ciprofloxacin.

**3\. Which mapping method uses ResFinder?**

ResFinder used BLAST-based sequence alignment for this analysis. The assembled genome was compared against reference resistance genes, while PointFinder used BLAST-based mapping to detect known resistance-associated chromosomal mutations.

**4\. Why is it important to evaluate the antibiotic resistance potential of a bacterial strain?**

Evaluating antibiotic resistance is important because Enterococcus faecium is a clinically important pathogen. Identifying resistance genes helps predict treatment difficulties, understand resistance spread, and investigate plasmid-associated resistance mechanisms.

**4\. Identify essential genes for growth in human serum based on the Tn-Seq data analysis.**

**1\. How did the authors get the data from the Tn-Seq analysis? What type of data is it?**

The authors created a transposon mutant library, grew the mutants in BHI and human serum, and sequenced the transposon insertion sites. The data are sequencing-based insertion counts showing how frequently transposons inserted into each gene.

**2\. What is the goal of the Tn-Seq analysis?**

The goal of the Tn-seq analysis is to identify genes that are important for bacterial survival and growth under specific conditions, especially growth in human serum.

**3\. Which genes seem to be important for E. faecium to grow in human serum? Attach a plot that supports your conclusion, analyze it and explain briefly your workflow.**

The genes purD, purL, purQ, purC, pyrF, and pyrK_2 appeared important for growth in human serum because they showed fewer unique insertion sites in HSerum than in BHI. Unique insertion-site counts were used for the main interpretation because read-abundance and RPKM values were affected by amplification at some insertion positions, especially for purH. The workflow involved extraction of genomic transposon-flanking tags, Bowtie2 mapping to the E745 assembly, assignment of insertions to the target genes, and comparison of insertion patterns between BHI and HSerum.

![TnSeq unique insertion sites: BHI vs HSerum](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_07_TnSeq_UniqueInsertionSites_BHI_vs_HSerum.png)

The workflow involved extraction of transposon tags, mapping to the assembly, counting insertion sites, calculating RPKM values, and comparing insertion patterns between BHI and serum conditions.