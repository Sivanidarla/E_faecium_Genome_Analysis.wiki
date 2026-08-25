# Enterococcus faecium E745 Genome Analysis Project

# Project Overview

This project reproduced and extended analyses from _Zhang et al. (2017)_, which investigated fitness determinants of vancomycin-resistant *Enterococcus faecium* E745 during growth in human serum. The project combined genome assembly, genome annotation, transcriptomics, antimicrobial resistance profiling, plasmid identification, and Tn-seq fitness analysis using datasets provided for the Genome Analysis course.

The base workflow included PacBio genome assembly using CANU, assembly evaluation using QUAST, genome annotation using Prokka, synteny analysis against the published E745 reference genome, and RNA-seq differential expression analysis between BHI and serum growth conditions. Additional analyses included Illumina-only and hybrid assembly comparison, antimicrobial resistance analysis using ResFinder and BLAST, plasmid identification using PlasmidFinder and NCBI BLAST, and Tn-seq analysis of genes associated with fitness during growth in human serum.

The published *E. faecium* E745 genome from _Zhang et al. (2017)_ was used as the primary reference for comparison and interpretation. The chromosome reference sequence used for synteny analysis was CP014529.

# Project Aim

The aim of this project was to reproduce key genomic and transcriptomic analyses from Zhang et al. (2017) using the provided *Enterococcus faecium* E745 datasets and to evaluate the obtained results in relation to the published study. The project also investigated genome assembly performance, antimicrobial resistance, plasmid content, and genes associated with fitness during growth in human serum.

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

# Wiki Navigation

The project documentation is divided into the following pages:

- [[Core Analyses]] – PacBio assembly, assembly evaluation, genome annotation, synteny analysis, RNA-seq quality control, trimming, mapping, read counting, and differential expression analysis.
- [[1. Genome assembly with Nanopore and Illumina reads]] – Comparison of PacBio, Illumina-only, and hybrid genome assemblies.
- [[2. Plasmid identification]] – Identification and interpretation of antimicrobial resistance determinants.
- [[3. Antimicrobial Resistance Analysis]] – Identification and characterization of plasmid-associated contigs.
- [[4. Tn‐seq Fitness Analysis]] – Analysis of genes associated with fitness during growth in human serum.
- [[Questions and Answers]] – Answers to the required grade 4 and grade 5 questions.
- [[Discussion, Limitations & References]] – Overall interpretation, comparison with the published study, methodological limitations, and references.