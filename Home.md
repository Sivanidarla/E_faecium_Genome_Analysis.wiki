# Enterococcus faecium E745 Genome Analysis Project

# Project Overview

This project reproduced and extended analyses from _Zhang et al. (2017)_, which studied fitness determinants of vancomycin-resistant *Enterococcus faecium* E745 during growth in human serum. The project used sequencing datasets provided for the Genome Analysis course and combined genome assembly, annotation, transcriptomics, antimicrobial resistance analysis, plasmid identification, and Tn-seq fitness analysis.

The base pipeline included PacBio genome assembly with CANU, assembly evaluation with QUAST, genome annotation with Prokka, synteny analysis against the published E745 reference chromosome, and RNA-seq differential expression analysis between BHI and serum growth conditions. Additional analyses included comparative assembly using Illumina-only and hybrid assemblies, antimicrobial resistance profiling, plasmid identification, and Tn-seq analysis of nucleotide biosynthesis genes.

The published *E. faecium* E745 genome from _Zhang et al. (2017)_ was used as the main reference for comparison and interpretation. The chromosome reference used for synteny analysis was CP014529.

# Background

*Enterococcus faecium* is a Gram-positive bacterium that normally occurs in the gastrointestinal tract but has become an important hospital-associated pathogen. Clinical strains are often resistant to multiple antibiotics, which makes infections difficult to treat, especially in immunocompromised patients _(Hollenbeck & Rice, 2012)_.

Vancomycin-resistant *E. faecium* is clinically important because vancomycin is often used against serious Gram-positive infections. Resistance is commonly linked to the *vanA* operon, which changes the peptidoglycan precursor target and reduces vancomycin binding _(Arthur & Courvalin, 1993)_. These resistance genes are often carried on mobile genetic elements, which makes plasmid and resistance analysis important in this project.

Zhang et al. (2017) used RNA-seq and Tn-seq to investigate how *E. faecium* E745 adapts to growth in human serum. Their study showed that serum growth causes major transcriptional changes and that genes involved in de novo nucleotide biosynthesis contribute to bacterial fitness in this condition.

Long-read sequencing is useful for bacterial genome assembly because it can span repeats and mobile genetic elements that often fragment short-read assemblies. This is especially relevant for plasmid-rich bacterial genomes such as *E. faecium* _(Wick et al., 2017)_. RNA-seq was used to study gene expression changes, while Tn-seq was used to investigate gene-level fitness effects during serum growth.

# Workflow Overview

All analyses were performed on the UPPMAX/Pelle HPC cluster using datasets from _Zhang et al. (2017)._

The workflow included:

- PacBio genome assembly using CANU
- Assembly evaluation using QUAST
- Genome annotation using Prokka
- Synteny analysis against the E745 reference chromosome
- RNA-seq quality control, mapping, read counting, and DESeq2 differential expression analysis
- Comparative assembly analysis using Illumina-only and hybrid assemblies
- Antimicrobial resistance analysis using Prokka annotation, ResFinder, and BLAST
- Plasmid identification using PlasmidFinder and NCBI BLAST
- Tn-seq fitness analysis using insertion tag extraction and Bowtie2 mapping

# Project Timeline and Planning

| Time Period | Main Activities | Target Checkpoint |
|---|---|---|
| Week 1 | Data setup, FastQC, CANU assembly, software testing | PacBio assembly completed |
| Week 2 | QUAST analysis, annotation, synteny analysis, RNA-seq mapping | Base pipeline completed |
| Week 3 | DESeq2 analysis, assembly comparison, AMR analysis, plasmid analysis, Tn-seq processing | Main computational analyses completed |
| Week 4 | Figure generation, interpretation, troubleshooting, result checking | Results finalized |
| Final Week | GitHub wiki writing and figure organization | Final submission ready |

Most computational analyses were completed before the final writing phase, which allowed time for result checking, figure preparation, and interpretation.

# Data Handling and Organization

The project was organized under the main `genome_project/` directory on the UPPMAX/Pelle cluster. The top-level folders included `data/`, `analyses/`, `code/`, `logs/`, `plots/`, and `results/`.

The `data/` directory contained linked or copied input datasets and reference files. It included separate folders for PacBio reads, raw reads, trimmed reads, RNA-seq raw and trimmed reads, metadata, and reference genome files.

```text
genome_project/
├── data/
│   ├── metadata/
│   ├── pacbio/
│   ├── raw/
│   ├── reference/
│   ├── rnaseq_raw/
│   ├── rnaseq_trimmed/
│   └── trimmed/
├── analyses/
├── code/
├── logs/
├── plots/
└── results/
```

The `analyses/` directory contained numbered subfolders for each major analysis step. This made it easier to follow the workflow from assembly to downstream interpretation.

```text
analyses/
├── 01_pacbio_assembly/
├── 02_quast/
├── 03_prokka/
├── 04_synteny/
├── 05_fastqc_raw_rnaseq/
├── 06_fastqc_trimmed_rnaseq/
├── 07_rnaseq_mapping/
├── 08_htseq_counts/
├── 09_deseq2/
├── 10_spades_illumina/
├── 11_spades_hybrid_nanopore/
├── 12_quast_extra_assemblies/
├── 13_amr_resfinder/
├── 14_tnseq_fitness/
└── 15_plasmid_identification/
```

The `code/` directory contained SLURM scripts and R scripts used to run the analyses. The `logs/` directory stored standard output and error files from submitted jobs. The `plots/` directory contained figures used for the wiki and presentation.

The largest storage requirement came from intermediate BAM files in the RNA-seq mapping step. The `analyses/07_rnaseq_mapping/` folder used about 8.2 GB, while the Tn-seq analysis folder used about 2.2 GB. Overall, the `analyses/` directory used approximately 12 GB of storage. Most of this came from BAM alignment files, Tn-seq mapping outputs, and assembly intermediate files.

# Assembly Analysis

PacBio reads were assembled using CANU. The assembly was evaluated with QUAST using general assembly statistics such as contig number, total length, largest contig, N50, and GC content.

| Metric | Value |
|---|---|
| Number of contigs | 10 |
| Total assembly length | 3,115,034 bp |
| Largest contig | 2,762,475 bp |
| N50 | 2,762,475 bp |
| N90 | 199,382 bp |
| L50 | 1 |
| L90 | 2 |
| GC content | 37.80% |

The largest contig, tig00000001, was chromosome-sized and likely represented most of the E745 chromosome. This was supported by later synteny analysis against the published chromosome reference CP014529. Several smaller contigs were later identified as plasmid-associated sequences.

![Figure 1. Assembly N50 comparison](images/Figure_01_Assembly_N50_Comparison.png)

# Comparative Assembly Analysis

Three assemblies were compared to evaluate how sequencing technology affected genome reconstruction:

- PacBio CANU assembly
- Illumina-only SPAdes assembly
- Hybrid Nanopore + Illumina SPAdes assembly

| Assembly Type | Contigs | Largest Contig (bp) | N50 (bp) | Total Length (bp) |
|---|---|---|---|---|
| PacBio CANU | 10 | 2,762,475 | 2,762,475 | 3,115,034 |
| Hybrid Nanopore + Illumina | 16 | 840,748 | 488,217 | 3,134,737 |
| Illumina-only | 204 | 114,283 | 49,306 | 2,928,069 |

The Illumina-only assembly was much more fragmented than the assemblies that used long-read data. The hybrid assembly improved contiguity, but the PacBio assembly produced the best overall result, with the largest contig and highest N50. This supports the expected advantage of long-read sequencing for bacterial genomes with repeats and plasmid-associated regions (Wick et al., 2017).

![Figure 2. Assembly contig comparison](images/Figure_02_Assembly_Contig_Comparison.png)

# Synteny Analysis

Synteny analysis was performed by aligning the chromosome-sized contig tig00000001 against the published E745 chromosome reference CP014529 using MUMmer.

The alignment showed strong large-scale similarity between the assembled chromosome contig and the reference chromosome. The synteny plot mainly followed a continuous diagonal pattern, supporting the interpretation that tig00000001 represents the main chromosome.

No major large-scale rearrangements were observed in this comparison. This result supported the quality of the PacBio assembly and provided an additional check beyond basic QUAST statistics.

![Figure 3. Synteny between E745 reference chromosome and assembled chromosome contig](images/Figure_03_Genome_Synteny_E745_vs_Assembly.png)

# Genome Annotation

The PacBio assembly was annotated using Prokka, which is a rapid prokaryotic genome annotation tool (Seemann, 2014).

| Feature | Count |
|---|---|
| CDS | 3,093 |
| tRNA | 70 |
| tmRNA | 1 |

The Prokka annotation output was used for downstream RNA-seq, AMR, plasmid, and Tn-seq analyses. Gene identifiers and coordinates from the annotation were especially important for read counting and target gene extraction.

# Antimicrobial Resistance Analysis

Antimicrobial resistance analysis was performed using Prokka annotation, ResFinder, and BLAST searches. The aim was to identify resistance-related genes and compare the findings with Zhang et al. (2017).

| Resistance Determinant | Result | Location |
|---|---|---|
| *vanA* | Detected | tig00000005 |
| *vanH* | Detected | tig00000005 |
| *vanX* | Detected | tig00000005 |
| *msr(C)* | Detected | Chromosome |
| *pbp5*-associated resistance | Detected | Chromosome |
| *gyrA/parC*-associated quinolone resistance | Detected | Chromosome |
| *dfrG* | Not detected | Not confidently localized |

The *vanA*-associated glycopeptide resistance genes were detected on tig00000005, which was also identified as a plasmid-associated contig. This is consistent with the role of mobile genetic elements in vancomycin resistance (Arthur & Courvalin, 1993). The chromosomal *msr(C)* gene was also detected, matching the AMR profile described for *E. faecium*.

The *dfrG* gene reported by Zhang et al. (2017) could not be confidently identified in this assembly using the local BLAST search and available results. Therefore, it was reported as not detected rather than confirmed absent.

# Plasmid Identification

Plasmid-associated contigs were identified using BLAST similarity searches and PlasmidFinder replicon results. This analysis was important because the E745 genome is plasmid-rich and several AMR determinants are plasmid-associated (Zhang et al., 2017).

| Contig | Length (bp) | Best Match |
|---|---|---|
| tig00000002 | 199,382 | Large *E. faecium* plasmid |
| tig00000005 | 40,013 | E745 plasmid pl2 |
| tig00000007 | 16,044 | E745 plasmid pl4 |
| tig00000008 | 15,428 | *E. faecium* plasmid-associated sequence |

Three contigs were flagged as circular by CANU: tig00000005, tig00000007, and tig00000008. Tig00000005 and tig00000007 showed strong similarity to known E745 plasmids. PlasmidFinder also detected plasmid-associated replicons, including Inc18-related markers on tig00000005.

These results support the presence of multiple plasmid-associated contigs in the assembly and agree with the plasmid-rich genome structure reported by Zhang et al. (2017).

# RNA-seq Analysis

RNA-seq analysis compared gene expression between serum-grown and BHI-grown *E. faecium* samples. Six Illumina paired-end libraries were analyzed:

- Serum replicates: ERR1797969, ERR1797970, ERR1797971
- BHI replicates: ERR1797972, ERR1797973, ERR1797974

Mapping rates were high across all samples.

| Sample | Condition | Mapping Rate |
|---|---|---|
| ERR1797969 | Serum | 98.20% |
| ERR1797970 | Serum | 98.31% |
| ERR1797971 | Serum | 98.24% |
| ERR1797972 | BHI | 98.56% |
| ERR1797973 | BHI | 98.63% |
| ERR1797974 | BHI | 98.61% |

HTSeq was used to generate gene-level counts, and DESeq2 was used for differential expression analysis (Love et al., 2014). A total of 1,195 genes passed the threshold of adjusted p-value < 0.001 and absolute log2 fold change > 1.

The PCA plot showed clear separation between BHI and serum samples, while replicates from the same condition clustered together. This indicated that the main transcriptomic differences were associated with the growth condition.

![Figure 4. RNA-seq PCA plot](images/Figure_04_RNAseq_PCA_BHI_vs_HSerum.png)

The volcano plot showed widespread differential expression between the two conditions. This supported the conclusion that *E. faecium* changes its transcriptional program during growth in serum, consistent with Zhang et al. (2017).

![Figure 5. RNA-seq volcano plot](images/Figure_05_RNAseq_Volcano_BHI_vs_HSerum.png)

# Tn-seq Fitness Analysis

Tn-seq analysis was performed to investigate genes associated with fitness during growth in heat-inactivated human serum. The analysis focused on nucleotide biosynthesis genes reported as important in Zhang et al. (2017):

- *purD*
- *purH*
- *purL*
- *purQ*
- *purC*
- *pyrF*
- *pyrK_2*

Six Tn-seq libraries were analyzed:

- HSerum: ERR1801009, ERR1801010, ERR1801011
- BHI: ERR1801012, ERR1801013, ERR1801014

The workflow included 16-nt insertion tag extraction, Bowtie2 mapping, gene-level insertion counting, and unique insertion-site analysis.

Initial RPKM analysis showed lower insertion abundance in serum for most target genes. However, *purH* showed an abnormal increase in HSerum due to highly amplified insertion pileups at a small number of positions. Because of this, unique insertion-site analysis was used as the main biological interpretation.

| Gene | Mean Unique Sites (BHI) | Mean Unique Sites (HSerum) |
|---|---|---|
| *purD* | 1.33 | 0.00 |
| *purH* | 3.00 | 2.67 |
| *purL* | 3.00 | 0.67 |
| *purQ* | 1.67 | 0.33 |
| *purC* | 2.00 | 0.67 |
| *pyrF* | 1.00 | 0.33 |
| *pyrK_2* | 1.00 | 0.33 |

Most genes showed reduced insertion complexity in HSerum compared with BHI, especially *purD*, *purL*, *purQ*, *purC*, *pyrF*, and *pyrK_2*. The *purH* result was more variable and was interpreted cautiously because of the insertion pileup issue.

![Figure 6. Tn-seq RPKM comparison](images/Figure_06_TnSeq_RPKM_BHI_vs_HSerum.png)

![Figure 7. Tn-seq unique insertion-site comparison](images/Figure_07_TnSeq_UniqueInsertionSites_BHI_vs_HSerum.png)

Overall, the Tn-seq results broadly supported the conclusion from Zhang et al. (2017) that de novo nucleotide biosynthesis contributes to *E. faecium* fitness during serum-associated growth.

# Discussion

This project reproduced the major analyses from _Zhang et al. (2017)_ using standard bioinformatics workflows on the UPPMAX/Pelle HPC cluster. The results were broadly consistent with the original study and supported the importance of genome structure, resistance determinants, transcriptional adaptation, and nucleotide biosynthesis in *E. faecium* E745.

The PacBio assembly produced a highly contiguous genome with a chromosome-sized primary contig and several plasmid-associated contigs. The Illumina-only assembly was more fragmented, showing why long-read data are useful for resolving bacterial genomes with repeats and plasmids.

AMR analysis detected several clinically relevant resistance determinants, including *vanA*-associated glycopeptide resistance and *msr(C)*-associated macrolide resistance. Plasmid identification also supported the presence of multiple plasmid-associated contigs, including contigs matching E745 plasmids.

RNA-seq analysis showed clear differences between serum and BHI growth conditions, with strong sample clustering by condition and many differentially expressed genes. Tn-seq analysis supported the importance of nucleotide biosynthesis genes for serum-associated growth, although interpretation required caution because short insertion tags introduced mapping and amplification issues.

Overall, the project showed how genome assembly, annotation, transcriptomics, AMR analysis, plasmid analysis, and Tn-seq can be combined to study bacterial adaptation and antimicrobial resistance.

# Limitations

The Illumina-only assembly was highly fragmented and was less useful for structural interpretation. The *dfrG* resistance gene reported in the original paper could not be confidently detected in the current assembly.

The Tn-seq analysis was affected by the short 16-nt insertion tags, which caused mapping ambiguity and amplification bias at some loci, especially *purH*. The number of unique insertion sites per gene was also low, which limited the resolution of the fitness interpretation.

Despite these limitations, the project reproduced the major findings of _Zhang et al. (2017)_ and provided a coherent analysis of *E. faecium* E745.

# References

Arthur, M., & Courvalin, P. (1993). Genetics and mechanisms of glycopeptide resistance in enterococci. *Antimicrobial Agents and Chemotherapy*, 37(8), 1563–1571. https://doi.org/10.1128/AAC.37.8.1563

Hollenbeck, B. L., & Rice, L. B. (2012). Intrinsic and acquired resistance mechanisms in enterococcus. *Virulence*, 3(5), 421–433. https://doi.org/10.4161/viru.21282

Love, M. I., Huber, W., & Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology*, 15(12), 550. https://doi.org/10.1186/s13059-014-0550-8

Seemann, T. (2014). Prokka: rapid prokaryotic genome annotation. *Bioinformatics*, 30(14), 2068–2069. https://doi.org/10.1093/bioinformatics/btu153

Wick, R. R., Judd, L. M., Gorrie, C. L., & Holt, K. E. (2017). Completing bacterial genome assemblies with multiplex MinION sequencing. *Microbial Genomics*, 3(10), e000132. https://doi.org/10.1099/mgen.0.000132

Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M. R. C., Bonten, M. J. M., Mesnage, S., Willems, R. J. L., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant *Enterococcus faecium* during growth in human serum. *BMC Genomics*, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9______