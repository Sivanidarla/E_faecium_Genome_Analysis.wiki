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