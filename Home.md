# Enterococcus faecium E745 Genome Analysis Project

# Project Overview

This project reproduced and extended analyses from _Zhang et al. (2017)_, which investigated fitness determinants of vancomycin-resistant *Enterococcus faecium* E745 during growth in human serum. The project combined genome assembly, genome annotation, transcriptomics, antimicrobial resistance profiling, plasmid identification, and Tn-seq fitness analysis using datasets provided for the Genome Analysis course.

The base workflow included PacBio genome assembly using CANU, assembly evaluation using QUAST, genome annotation using Prokka, synteny analysis against the published E745 reference genome, and RNA-seq differential expression analysis between BHI and serum growth conditions. Additional analyses included Illumina-only and hybrid assembly comparison, antimicrobial resistance analysis using ResFinder and BLAST, plasmid identification using PlasmidFinder and NCBI BLAST, and Tn-seq analysis targeting nucleotide biosynthesis genes.

The published *E. faecium* E745 genome from _Zhang et al. (2017)_ was used as the primary reference for comparison and interpretation. The chromosome reference sequence used for synteny analysis was CP014529.

# Background

*Enterococcus faecium* is a Gram-positive bacterium that normally colonizes the gastrointestinal tract but has emerged as an important hospital-associated pathogen. Clinical isolates are frequently resistant to multiple antibiotics, which complicates treatment, particularly in immunocompromised patients _(Hollenbeck & Rice, 2012)_.

Vancomycin-resistant *E. faecium* is clinically significant because vancomycin is often used to treat severe Gram-positive infections. Resistance is commonly associated with the *vanA* operon, which alters peptidoglycan precursor targets and reduces vancomycin binding _(Arthur & Courvalin, 1993)_. These resistance determinants are frequently carried on plasmids and other mobile genetic elements, making plasmid analysis an important component of this project.

_Zhang et al. (2017)_ used RNA-seq and Tn-seq to investigate how *E. faecium* E745 adapts during growth in human serum. Their results showed extensive transcriptional changes and identified de novo nucleotide biosynthesis genes as important contributors to bacterial fitness under serum-associated growth conditions.

Long-read sequencing technologies are particularly useful for bacterial genome assembly because they can span repetitive regions and mobile genetic elements that often fragment short-read assemblies _(Wick et al., 2017)_. RNA-seq enables transcriptome-wide differential expression analysis, while Tn-seq can identify genes associated with fitness under specific environmental conditions.

# Workflow Overview

All analyses were performed on the UPPMAX/Pelle HPC cluster using datasets from _Zhang et al. (2017)_.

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

Most computational analyses were completed before the final writing stage, which allowed time for result validation, troubleshooting, and figure preparation.

# Data Handling and Organization

The project was organized under the main `genome_project/` directory on the UPPMAX/Pelle cluster. The top-level folders included `data/`, `analyses/`, `code/`, `logs/`, `plots/`, and `results/`.

The `data/` directory contained linked or copied sequencing datasets and reference files. Separate folders were maintained for PacBio reads, raw reads, trimmed reads, RNA-seq datasets, metadata, and reference genomes.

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

The `analyses/` directory contained numbered folders corresponding to each major analysis step.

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

The `code/` directory contained SLURM submission scripts and R scripts used during the analyses. The `logs/` directory stored standard output and error files generated during HPC jobs. The `plots/` directory contained figures used in the wiki and presentation.

The largest storage usage came from RNA-seq BAM alignment files and Tn-seq intermediate mapping files. The `analyses/07_rnaseq_mapping/` directory used approximately 8.2 GB of storage, while the `analyses/14_tnseq_fitness/` directory used approximately 2.2 GB. Overall, the `analyses/` directory used approximately 12 GB of storage.

# Assembly Analysis

PacBio reads were assembled using CANU. Assembly quality was evaluated using QUAST based on contig count, total assembly length, largest contig size, N50 statistics, and GC content.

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

The largest contig, tig00000001, was chromosome-sized and likely represented most of the E745 chromosome. This was later supported by synteny analysis against the published chromosome reference CP014529. Several smaller contigs were later identified as plasmid-associated sequences.

![Figure 1. Assembly N50 comparison](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_01_Assembly_N50_Comparison.png)

# Comparative Assembly Analysis

Three assemblies were compared to evaluate the effect of sequencing strategy on assembly quality:

- PacBio CANU assembly
- Illumina-only SPAdes assembly
- Hybrid Nanopore + Illumina SPAdes assembly

| Assembly Type | Contigs | Largest Contig (bp) | N50 (bp) | Total Length (bp) |
|---|---|---|---|---|
| PacBio CANU | 10 | 2,762,475 | 2,762,475 | 3,115,034 |
| Hybrid Nanopore + Illumina | 16 | 840,748 | 488,217 | 3,134,737 |
| Illumina-only | 204 | 114,283 | 49,306 | 2,928,069 |

The Illumina-only assembly was substantially more fragmented than assemblies incorporating long-read data. The hybrid assembly improved contiguity, but the PacBio assembly produced the best overall result, including the highest N50 and largest contig size. These findings support the expected advantages of long-read sequencing for plasmid-rich bacterial genomes _(Wick et al., 2017)_.

![Figure 2. Assembly contig comparison](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_02_Assembly_Contig_Comparison.png)

# Synteny Analysis

Synteny analysis was performed by aligning tig00000001 against the published E745 chromosome reference CP014529 using MUMmer.

The resulting alignment showed strong large-scale similarity between the assembled chromosome contig and the published reference chromosome. The synteny plot largely followed a continuous diagonal pattern, supporting the interpretation that tig00000001 represents the main chromosome.

No major large-scale rearrangements were observed. This supported the structural quality of the PacBio assembly beyond basic assembly statistics.

![Figure 3. Synteny between E745 reference chromosome and assembled chromosome contig](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_03_Genome_Synteny_E745_vs_Assembly.png)

# Genome Annotation

The PacBio assembly was annotated using Prokka, a rapid prokaryotic genome annotation pipeline _(Seemann, 2014)_.

| Feature | Count |
|---|---|
| CDS | 3,093 |
| tRNA | 70 |
| tmRNA | 1 |

The annotation output was used for downstream RNA-seq, AMR, plasmid, and Tn-seq analyses. Gene coordinates and locus tags from the annotation were particularly important for HTSeq read counting and target gene extraction.

The number of predicted coding sequences was broadly consistent with the published E745 reference genome described by _Zhang et al. (2017)_.

# Antimicrobial Resistance Analysis

Antimicrobial resistance analysis was performed using Prokka annotation, ResFinder phenotype prediction, mutation analysis, and local BLAST searches.

## Resistance Gene Detection

| Resistance Determinant | Result | Location |
|---|---|---|
| *vanA* | Detected | tig00000005 |
| *vanH* | Detected | tig00000005 |
| *vanX* | Detected | tig00000005 |
| *msr(C)* | Detected | Chromosome |
| *aac(6')-Ii* | Detected | Chromosome |
| *pbp5*-associated resistance | Detected | Chromosome |
| *gyrA/parC*-associated quinolone resistance | Detected | Chromosome |
| *dfrG* | Not confidently detected | Not localized |

The *vanA*-associated glycopeptide resistance genes were detected on tig00000005, which was also identified as a plasmid-associated contig. This is consistent with plasmid-mediated vancomycin resistance described in enterococci _(Arthur & Courvalin, 1993)_.

The chromosomal *msr(C)* gene associated with macrolide resistance and *aac(6')-Ii* associated with aminoglycoside resistance were also detected. The *dfrG* gene reported by _Zhang et al. (2017)_ could not be confidently identified using the available BLAST results and was therefore reported cautiously.

## ResFinder Phenotype Prediction

| Antibiotic | Class | Predicted Phenotype | Genetic Basis |
|---|---|---|---|
| Ciprofloxacin | Quinolone | Resistant | *gyrA*, *parC* mutations |
| Gentamicin | Aminoglycoside | Resistant | *aac(6')-Ii* |
| Ampicillin | Beta-lactam | Resistant | *pbp5* mutations |
| Erythromycin | Macrolide | Resistant | *msr(C)* |
| Teicoplanin | Glycopeptide | Resistant | VanHAX |
| Vancomycin | Glycopeptide | Resistant | VanHAX |
| Fosfomycin | Fosfomycin | No resistance predicted | None detected |
| Linezolid | Oxazolidinone | No resistance predicted | None detected |
| Quinupristin/dalfopristin | Streptogramin A | No resistance predicted | None detected |
| Tigecycline | Tetracycline | No resistance predicted | None detected |
| Chloramphenicol | Amphenicol | No resistance predicted | None detected |
| Tetracycline | Tetracycline | No resistance predicted | None detected |

Overall, ResFinder predicted resistance to six antibiotics and no resistance prediction for six antibiotics. However, absence of a detected resistance determinant does not guarantee true susceptibility because unknown resistance mechanisms may still be present.

## Mutation Analysis

| Gene | Mutation | Nucleotide Change | Amino Acid Change | Associated Resistance |
|---|---|---|---|---|
| *gyrA* | p.E87G | GAG to GGG | E to G | Nalidixic acid, ciprofloxacin |
| *parC* | p.S80I | AGC to ATC | S to I | Nalidixic acid, ciprofloxacin |

Additional mutations associated with ampicillin resistance were also identified in *pbp5*. These results were consistent with the multidrug-resistant phenotype described for clinical *E. faecium* strains _(Hollenbeck & Rice, 2012)_.

# Plasmid Identification

Plasmid-associated contigs were identified using BLAST similarity searches, CANU circularity predictions, and PlasmidFinder replicon typing.

| Contig | Length (bp) | Circular | Best BLAST Match | PlasmidFinder Replicon |
|---|---|---|---|---|
| tig00000002 | 199,382 | No | *E. faecium* strain A_020709_82 plasmid unnamed1, CP018129 | RepA_N repUS15 |
| tig00000005 | 40,013 | Yes | *E. faecium* strain E745 plasmid pl2, CP014531 | Inc18 rep1/rep2 |
| tig00000007 | 16,044 | Yes | *E. faecium* strain E745 plasmid pl4, CP014533 | RepA_N rep17 |
| tig00000008 | 15,428 | Yes | *E. faecium* VRE_08 plasmid-associated sequence, CP197032 | Rep3 rep29 |

Three contigs were flagged as circular by CANU: tig00000005, tig00000007, and tig00000008. Tig00000005 and tig00000007 showed strong similarity to known E745 plasmids described in _Zhang et al. (2017)_.

The strongest E745 plasmid match was obtained for tig00000005, which matched *E. faecium* strain E745 plasmid pl2, accession CP014531, with 99.978% identity. Tig00000007 matched *E. faecium* strain E745 plasmid pl4, accession CP014533, with 98.532% identity.

PlasmidFinder identified Inc18-associated replicons on tig00000005. Inc18 plasmids are commonly associated with dissemination of vancomycin resistance determinants in enterococci.

No strong evidence suggested that a single plasmid was fragmented across multiple contigs. However, additional plasmid finishing analyses would be required to fully confirm plasmid structure.

# RNA-seq Analysis

RNA-seq analysis compared gene expression between serum-grown and BHI-grown *E. faecium* samples.

Six Illumina paired-end libraries were analyzed:

- Serum replicates: ERR1797969, ERR1797970, ERR1797971
- BHI replicates: ERR1797972, ERR1797973, ERR1797974

Mapping rates were consistently high across all samples.

| Sample | Condition | Mapping Rate |
|---|---|---|
| ERR1797969 | Serum | 98.20% |
| ERR1797970 | Serum | 98.31% |
| ERR1797971 | Serum | 98.24% |
| ERR1797972 | BHI | 98.56% |
| ERR1797973 | BHI | 98.63% |
| ERR1797974 | BHI | 98.61% |

HTSeq was used for read counting, and DESeq2 was used for differential expression analysis _(Love et al., 2014)_.

A total of 1,195 genes passed the significance threshold of adjusted p-value < 0.001 and absolute log2 fold change > 1.

The PCA plot showed clear clustering by growth condition, indicating strong transcriptomic differences between serum and BHI conditions.

![Figure 4. RNA-seq PCA plot](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_04_RNAseq_PCA_BHI_vs_HSerum.png)

The volcano plot showed widespread differential expression across the genome, supporting the conclusion that *E. faecium* undergoes extensive transcriptional adaptation during serum growth.

![Figure 5. RNA-seq volcano plot](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_05_RNAseq_Volcano_BHI_vs_HSerum.png)

# Tn-seq Fitness Analysis

Tn-seq analysis investigated genes associated with fitness during growth in heat-inactivated human serum.

The analysis focused on nucleotide biosynthesis genes previously highlighted by _Zhang et al. (2017)_:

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

Initial RPKM analysis showed reduced insertion abundance in serum for most target genes. However, *purH* showed abnormal amplification caused by highly enriched insertion pileups at a limited number of genomic positions. Because of this, unique insertion-site analysis was used for the main biological interpretation.

| Gene | Mean Unique Sites (BHI) | Mean Unique Sites (HSerum) |
|---|---|---|
| *purD* | 1.33 | 0.00 |
| *purH* | 3.00 | 2.67 |
| *purL* | 3.00 | 0.67 |
| *purQ* | 1.67 | 0.33 |
| *purC* | 2.00 | 0.67 |
| *pyrF* | 1.00 | 0.33 |
| *pyrK_2* | 1.00 | 0.33 |

Most genes showed reduced insertion complexity in HSerum compared with BHI, particularly *purD*, *purL*, *purQ*, *purC*, *pyrF*, and *pyrK_2*. The *purH* result was interpreted cautiously because amplification bias affected the insertion counts.

![Figure 6. Tn-seq RPKM comparison](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_06_TnSeq_RPKM_BHI_vs_HSerum.png)

![Figure 7. Tn-seq unique insertion-site comparison](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_07_TnSeq_UniqueInsertionSites_BHI_vs_HSerum.png)

Overall, the Tn-seq results broadly supported the conclusion from _Zhang et al. (2017)_ that de novo nucleotide biosynthesis contributes to *E. faecium* fitness during serum-associated growth.

# Discussion

This project reproduced the major analyses from _Zhang et al. (2017)_ using publicly available sequencing datasets and standard bioinformatics workflows on the UPPMAX/Pelle HPC cluster.

The PacBio assembly produced a highly contiguous genome with a chromosome-sized primary contig and several plasmid-associated contigs. In contrast, the Illumina-only assembly was substantially more fragmented, highlighting the advantages of long-read sequencing for plasmid-rich bacterial genomes.

AMR analysis identified clinically relevant resistance determinants, including *vanA*-associated glycopeptide resistance, *msr(C)*-associated macrolide resistance, aminoglycoside resistance determinants, and quinolone-associated mutations. Plasmid analysis also supported the presence of multiple plasmid-associated contigs, including Inc18-associated plasmids linked to vancomycin resistance dissemination.

RNA-seq analysis showed strong transcriptomic differences between serum and BHI growth conditions, with clear replicate clustering and widespread differential expression. Tn-seq analysis further supported the importance of nucleotide biosynthesis genes during serum-associated growth, although interpretation required caution because of amplification bias and short insertion-tag mapping limitations.

Overall, the project demonstrated how genome assembly, annotation, transcriptomics, AMR analysis, plasmid analysis, and Tn-seq can be integrated to study bacterial adaptation and antimicrobial resistance in clinically important pathogens.

# Limitations

The Illumina-only assembly remained highly fragmented and was less suitable for structural interpretation. The *dfrG* resistance gene reported in the original paper could not be confidently identified in the current assembly.

The Tn-seq analysis was limited by the use of short 16-nt insertion tags, which introduced mapping ambiguity and amplification bias at some loci, particularly *purH*. The low number of unique insertion sites per gene also reduced statistical resolution.

Additionally, exact trimming parameters for the provided RNA-seq datasets were unavailable because pre-trimmed reads were supplied for the course datasets. Therefore, trimming threshold choices could not be fully evaluated.

Despite these limitations, the project successfully reproduced the major findings reported by _Zhang et al. (2017)_.

# References

Arthur, M., & Courvalin, P. (1993). *Genetics and mechanisms of glycopeptide resistance in enterococci*. *Antimicrobial Agents and Chemotherapy*, 37(8), 1563–1571. https://doi.org/10.1128/AAC.37.8.1563

Hollenbeck, B. L., & Rice, L. B. (2012). *Intrinsic and acquired resistance mechanisms in enterococcus*. *Virulence*, 3(5), 421–433. https://doi.org/10.4161/viru.21282

Love, M. I., Huber, W., & Anders, S. (2014). *Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2*. *Genome Biology*, 15(12), 550. https://doi.org/10.1186/s13059-014-0550-8

Seemann, T. (2014). *Prokka: rapid prokaryotic genome annotation*. *Bioinformatics*, 30(14), 2068–2069. https://doi.org/10.1093/bioinformatics/btu153

Wick, R. R., Judd, L. M., Gorrie, C. L., & Holt, K. E. (2017). *Completing bacterial genome assemblies with multiplex MinION sequencing*. *Microbial Genomics*, 3(10), e000132. https://doi.org/10.1099/mgen.0.000132

Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M. R. C., Bonten, M. J. M., Mesnage, S., Willems, R. J. L., & van Schaik, W. (2017). *RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum*. *BMC Genomics*, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9