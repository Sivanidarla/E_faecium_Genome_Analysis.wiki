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