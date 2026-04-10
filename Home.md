Project Overview
***

This project is based on Zhang et al. (2017), "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum." The organism being studied is Enterococcus faecium E745, a vancomycin-resistant clinical isolate. The goal is to reproduce and explore parts of that study using base pipeline, covering genome assembly, annotation, RNA-seq differential expression analysis, and Tn-seq fitness analysis.

Background
***

Enterococcus faecium is a gram-positive bacterium that lives as a commensal in the human gut but is also a significant cause of hospital-acquired infections, especially in immunocompromised patients (Guzman Prieto et al.,2016). Over recent decades it has acquired resistance to multiple antibiotics, including vancomycin, making treatment increasingly difficult (Arias & Murray et al., 2012). Vancomycin-resistant E. faecium (VRE) strains mostly belong to the hospital-adapted clade A-1, which carries genetic elements associated with gut colonization and pathogenicity (Lebreton et al., 2013).

For E. faecium to cause bloodstream infections, it needs to survive and grow in blood. Serum is a nutrient-limited environment, and the mechanisms that allow E. faecium to thrive there were not well understood before Zhang et al. (2017). That study used RNA-seq and Tn-seq to identify genes required for growth in human serum, revealing that nucleotide biosynthesis and carbohydrate metabolism are key for survival in blood. Understanding these mechanisms matters both for understanding pathogenesis and for identifying potential drug targets.

Workflow 
***
First, genome assembly is performed using both Illumina and Nanopore data. The goal is to reconstruct the genome by combining short-read accuracy with long-read continuity, producing assembled contigs representing the chromosome and plasmids. An Illumina-only assembly is also generated to allow comparison between assembly strategies.

The assembled genome is then annotated using Prokka. This step identifies genes and other genomic features and produces annotation files that are used in later analyses.

For RNA-seq analysis, reads from BHI and serum conditions are mapped back to the annotated genome. Gene-level read counts are generated and used for differential expression analysis between the two conditions.

For Tn-seq analysis, transposon insertion reads are mapped to the genome, and read counts per gene are calculated. Comparison between BHI and serum conditions is used to identify genes with reduced insertion frequency in serum, indicating reduced fitness when those genes are disrupted.

Analyses
***
Genome Assembly Evaluation
The Illumina-only and hybrid assemblies will be compared using standard assembly metrics: N50, number of contigs, size of the largest contig, and total assembly length. These values will be compared against the expected genome size reported in Zhang et al. (2017), which is approximately 2.7 Mbp for the chromosome plus six plasmids. The goal is to evaluate which assembly is more suitable for downstream analyses based on contiguity and completeness.

Clinical Resistome and Plasmids
Antibiotic resistance genes in the assembly will be identified using ResFinder. The focus will be on three resistance determinants reported in Zhang et al. (2017): the vanA operon located on plasmid pE745-2, the trimethoprim resistance gene dfrG on plasmid pE745-6, and the chromosomally encoded macrolide resistance gene msrC. The goal is to confirm that these genes are present in the assembly and their genomic locations.

Tn-Seq Functional Mapping
Tn-seq data from BHI and serum growth conditions will be analyzed to identify genes where transposon insertions are reduced in serum compared to BHI. Reduced insertions indicate that a gene is likely important for fitness in that condition. The analysis will focus on three gene groups highlighted in Zhang et al. (2017): purine biosynthesis genes (purD, purH, purL, purQ, purC), pyrimidine biosynthesis genes (pyrF, pyrK_2), and the PTS carbohydrate uptake gene manY_2. The output will include a ranked set of candidate fitness genes and visual summaries of insertion patterns across conditions.

Expected Outcomes
***
The hybrid assembly is expected to produce a more contiguous genome compared to the Illumina-only assembly, with a chromosome of roughly 2.7 Mbp and six plasmids.
The vanA operon, dfrG, and msrC resistance genes are expected to be detectable by ResFinder at the genomic locations reported in the paper.

RNA-seq analysis is expected to show condition-dependent gene expression changes, with a notable fraction of genes responding to serum growth conditions.

Tn-seq analysis is expected to recover nucleotide biosynthesis and carbohydrate uptake genes as important contributors to fitness in serum, consistent with Zhang et al. (2017).

**Summary**
***
This project plans to reproduce key parts of the Zhang et al. (2017) study on E. faecium E745 using a structured bioinformatics pipeline. The workflow covers hybrid genome assembly, Prokka annotation, RNA-seq differential expression analysis, and Tn-seq fitness mapping. Three downstream analyses are planned: assembly comparison, resistance gene identification, and Tn-seq functional mapping.

References
***
Guzman Prieto, A. M., van Schaik, W., Rogers, M. R., Coque, T. M., Baquero, F., Corander, J., & Willems, R. J. (2016). Global Emergence and Dissemination of Enterococci as Nosocomial Pathogens: Attack of the Clones?. Frontiers in microbiology, 7, 788. https://doi.org/10.3389/fmicb.2016.00788

Arias, C. A., & Murray, B. E. (2012). The rise of the Enterococcus: beyond vancomycin resistance. Nature reviews. Microbiology, 10(4), 266–278. https://doi.org/10.1038/nrmicro2761

Lebreton, F., van Schaik, W., McGuire, A. M., Godfrey, P., Griggs, A., Mazumdar, V., Corander, J., Cheng, L., Saif, S., Young, S., Zeng, Q., Wortman, J., Birren, B., Willems, R. J., Earl, A. M., & Gilmore, M. S. (2013). Emergence of epidemic multidrug-resistant Enterococcus faecium from animal and commensal strains. mBio, 4(4), e00534-13. https://doi.org/10.1128/mBio.00534-13

Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M. R. C., Bonten, M. J. M., Mesnage, S., Willems, R. J. L., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9
