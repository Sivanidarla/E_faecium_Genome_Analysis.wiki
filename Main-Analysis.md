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

# Genome Annotation

The PacBio assembly was annotated using Prokka, a rapid prokaryotic genome annotation pipeline _(Seemann, 2014)_.

| Feature | Count |
|---|---|
| CDS | 3,093 |
| tRNA | 70 |
| tmRNA | 1 |

The annotation output was used for downstream RNA-seq, AMR, plasmid, and Tn-seq analyses. Gene coordinates and locus tags from the annotation were particularly important for HTSeq read counting and target gene extraction.

The number of predicted coding sequences was broadly consistent with the published E745 reference genome described by _Zhang et al. (2017)_.


# Synteny Analysis

Synteny analysis was performed by aligning tig00000001 against the published E745 chromosome reference CP014529 using MUMmer.

The resulting alignment showed strong large-scale similarity between the assembled chromosome contig and the published reference chromosome. The synteny plot largely followed a continuous diagonal pattern, supporting the interpretation that tig00000001 represents the main chromosome.

No major large-scale rearrangements were observed. This supported the structural quality of the PacBio assembly beyond basic assembly statistics.

![Figure 3. Synteny between E745 reference chromosome and assembled chromosome contig](https://raw.githubusercontent.com/Sivanidarla/E_faecium_Genome_Analysis/main/plots/Figure_03_Genome_Synteny_E745_vs_Assembly.png)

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
