# Project planning

## - Overview of the project

### - Goals 
This study aims to describe a draft genome assembly of the D.zibethinus Musang King cultivar and characterize important genes and pathways involved in different processes in different tissues of durian.

### - Type of data and sample
| SRA         | Data     | Tissue                                      | Tool    |
|-------------|----------|---------------------------------------------|---------|
| SRR6058604  | WGS      | Fruit stalk of D. zibethinus (Musang King)  | Illumina|
| SRR6037732  | WGS      | Fruit stalk of D. zibethinus (Musang King)  | PacBio  |
| SRR6040092  | RNA-seq  | Leaf of D. zibethinus (Musang King)         | Illumina|
| SRR6040093  | RNA-seq  | Root of D. zibethinus (Musang King)         | Illumina|
| SRR6040094  | RNA-seq  | Aril 2 of D. zibethinus (Musang King)       | Illumina|
| SRR6040096  | RNA-seq  | Stem of D. zibethinus (Musang King)         | Illumina|
| SRR6040097  | RNA-seq  | Aril 3 of D. zibethinus (Musang King)       | Illumina|
| SRR6156066  | RNA-seq  | Aril 2 of D. zibethinus (Monthong)          | Illumina|
| SRR6156067  | RNA-seq  | Aril 3 of D. zibethinus (Monthong)          | Illumina|
| SRR6156069  | RNA-seq  | Aril 1 of D. zibethinus (Monthong)          | Illumina|
| SRR6040095  | RNA-seq  | Aril 1 of D. zibethinus (Musang King)       | Illumina|


## - Which analyses/software

```mermaid
graph TD
    RNA_fasta(RNA.fasta) --> Trimmomatic2 --> STAR --> RNA_bam(RNA.bam) --> BRAKER --> annotation_gff(annotation.gff) --> Htseq --> count --> DESeq2
    RNA_bam --> Htseq
    PacBio_fasta(PacBio.fasta) --> Flye --> Flye_fasta(Flye.fasta)
    Flye_fasta --> BWA
    Illumina_fasta(Illumina.fasta) --> Trimmomatic1 --> BWA --> Illumina_bam(Illumina.bam)
    Flye_fasta(Flye.fasta) --> Pilon --> Pilon_fasta(Pilon.fasta) --> Quast 
    Illumina_bam --> Pilon
    Pilon_fasta --> RepeatMasker --> STAR
    RepeatMasker --> BRAKER
    RNA_bam(RNA.bam) --> VCF --> R
    annotation_gff(annotation.gff) --> GO/KEGG
```

## - Time frame

| Day  | Hours | Process            | Status     | Data Type     | Software    | Estimated Time |
|------|-------|--------------------|------------|---------------|-------------|----------------|
| 28/3 | 4     | Project Planning   | Completed  | --            | Github      | 4h             |
| 8/4  | 0.2   | Preprocessing      | Completed  | WGS (Illumina)| Trimmomatic | 1h             |
| 8/4  | 3.6   | DNA assembly       | Completed  | WGS (PacBio)  | Flye        | 5h             |
| 12/4 | 1.0   | Aligner            | Completed  | WGS           | BWA         | 2h             |
| 12/4 | 1.0   | DNA assembly       | Completed  | WGS           | Pilon       | 1h             |
| 13/4 | 0.2   | RNA Preprocessing  | Completed  | RNA-seq       | Trimmomatic | 0.5h           |
| 14/4 | 0.1   | Evaluation         | Completed  | WGS           | Quast       | 30min          |
| 14/4 | 7.1   | DNA assembly       | Completed  | WGS           | RepeatMasker| 1h             |
| 16/4 | 3.5   | Aligner            | Completed  | RNA-seq/WGS   | STAR        | 3h             |
| 17/4 | 7.4   | Annotation         | Completed  | WGS           | BRAKER      | 9h             |
| 19/4 | 0.5   | Expression         | Completed  | RNA-seq/WGS   | Htseq       | 5h             |
| 25/4 | 10h   | Expression         | Completed  | RNA-seq/WGS   | DEseq2      | 3h             |
| 8/5  | 2.5h  | Extra analyses     | Completed  | WGS (PacBio)  | Flye        | 5h             |
| 9/5  | 21h   | Extra analyses     | Completed  | WGS (PacBio)  | Canu        | 17h            |
| 9/5  | 4h    | Extra analyses     | Completed  | WGS           | BUSCO       | 2h             |
| 9/5  | 0.5h  | Extra analyses     | Completed  | WGS           | MUMmer      | 30min          |
| 13/5 | 6.5h  | Extra analyses     | Completed  | RNA-seq       | Trinity     | 6h             |
| 13/5 | 3h    | Extra analyses     | Completed  | RNA-seq       | GO/KEGG     | 2h             |
| 13/5 | 0.5h  | Extra analyses     | Completed  | RNA-seq       | vcftools    | 30min          |
| 15/5 | 6h    | Writing Report     | Completed  | --            | Word        | 5h             |


### - Data management plan
```text
Data Management Plan
├── Align
|   ├── RNA_pilon
│   │   ├── different_expreesion
│   │   |    ├── RNA_Pilon_STAR.sh
|   |   |    └── *.bam
|   |   ├── index
|   |   ├── merge_bam.sh
|   |   └── merge.bam
|   ├── VCF
|   |   ├── combine.sh
│   │   ├── rna_vcf.sh
|   |   ├── SNP_freq.sh
|   |   ├── *.vcf
|   |   ├── *.frq
|   |   ├── vcf.R
|   |   ├── merged.vcf
│   │   └── assembly_pilon.sh
|   ├── post_mapping
|   |   ├── post_mapping.sh
│   │   └── *.out
│   ├── p_i_bwa.sh
│   ├── p_i_bwa_un.sh
│   ├── sam_bam.sh
│   ├── sam_bam_un.sh
│   ├── sorted_output.bam
│   └── sorted_output_un.bam
├── Annotation
|   ├── augustus_config
|   ├── braker
|   |   ├── Durio_zibethinus
|   |   |    ├── augustus.hints.gff
|   |   |    ├── augustus.hints.gtf
|   |   |    ├── genemark_hintsfile.gff
|   |   |    └── hintsfile.gff
|   ├── annotation_emapper_cds.sh
|   ├── annotation_emapper.sh
|   ├── annotation_seq.sh
|   ├── annotation.sh
|   ├── blast_match.sh
|   ├── *_cds.fasta
|   └── output_prefix.emapper.annotations
├── DNA_assembly
│   ├── canu
|   |   ├── out
|   |   |    ├── canu_assembly.correctedReads.fasta.gz
|   |   |    └── canu_assembly.trimmedReads.fasta.gz
|   |   ├── out_0.035
|   |   |    └── canu_assembly.contigs.fasta
|   |   ├── out_0.050
|   |   |    └── canu_assembly.contigs.fasta
|   |   └── canu.sh
│   ├── flye
|   |   ├── pacbio_assembly.sh
|   |   └── assembly.fasta
│   ├── modified_flye
|   |   ├── modified_flye.sh
|   |   └── assembly.fasta
│   ├── pilon
│   │   ├── pilon.fasta
│   │   ├── pilon_repeatmasker.sh
│   │   └── assembly_pilon.sh
├── Evaluation
│   ├── busco
|   |   ├── canu_0.05
|   |   |    └── short_summary.specific.embryophyta_odb10.canu_0.05_busco.txt
|   |   ├── canu_0.035
|   |   |    └── short_summary.specific.embryophyta_odb10.canu_0.35_busco.txt
|   |   ├── flye
|   |   |    └── short_summary.specific.embryophyta_odb10.flye_busco.txt
|   |   ├── modified_flye
|   |   |    └── short_summary.specific.embryophyta_odb10.modified_flye_busco.txt
|   |   ├── pilon
|   |   |    └── short_summary.specific.embryophyta_odb10.pilon_busco.txt
|   |   ├── assemble_busco.sh
│   ├── MUMmer
|   |   ├── all_evaluation.sh
|   |   ├── *.delta
|   |   └── *.png
│   ├── quast
|   |   ├── canu_0.05
|   |   |    └── report.pdf
|   |   ├── canu_0.035
|   |   |    └── report.pdf
|   |   ├── flye
|   |   |    └── report.pdf
|   |   ├── modified_flye
|   |   |    └── report.pdf
|   |   ├── pilon
|   |   |    └── report.pdf
|   |   ├── all_quast.sh
│   ├── reapr
│   │   └── assemble_reapr.sh
│   ├── kmer.py
│   ├── kmer.sh
│   └── kmer_histogram.txt
├── Expression
│   ├── augustus_hints_cleaned_fixed.gff
│   ├── change.py
│   ├── clean_gff.py
|   ├── different_gene.R
│   ├── expression_counts.sh
│   ├── fix_gff_attributes.py
│   ├── GO.R
│   ├── KO.R
│   ├── same.py
│   ├── seq_match.R
│   └── *_counts.txt
├── Illumina
│   ├── SRR6058604_scaffold_06.1P.fastq.gz
│   ├── SRR6058604_scaffold_06.2P.fastq.gz
├── preprocessing
│   ├── SRR6058604_scaffold_06_paired.1P.fastq.gz
│   ├── SRR6058604_scaffold_06_paired.2P.fastq.gz
│   ├── SRR6058604_scaffold_06_unpaired.1P.fastq.gz
|   ├── SRR6058604_scaffold_06_unpaired.2P.fastq.gz
│   ├── fastqc.sh
|   ├── count.sh
│   └── illumina_pre.sh
├── PacBio
│   └── SRR6037732_scaffold_06.fq.gz
├── RNA_seq
|    └── trimmed
│        └── SRR6040092_scaffold_06.1.fastq.gz
│        ├── SRR6040092_scaffold_06.2.fastq.gz
│        ├── SRR6040093_scaffold_06.1.fastq.gz
│        ├── SRR6040093_scaffold_06.2.fastq.gz
│        ├── SRR6040094_scaffold_06.1.fastq.gz
│        ├── SRR6040094_scaffold_06.2.fastq.gz
│        ├── SRR6040096_scaffold_06.1.fastq.gz
│        ├── SRR6040096_scaffold_06.2.fastq.gz
│        ├── SRR6040097_scaffold_06.1.fastq.gz
│        ├── SRR6040097_scaffold_06.2.fastq.gz
│        ├── SRR6156066_scaffold_06.1.fastq.gz
│        ├── SRR6156066_scaffold_06.2.fastq.gz
│        ├── SRR6156067_scaffold_06.1.fastq.gz
│        ├── SRR6156067_scaffold_06.2.fastq.gz
│        ├── SRR6156069_scaffold_06.1.fastq.gz
│        └── SRR6156069_scaffold_06.2.fastq.gz
│   ├── untrimmed
│       ├── rna_pre.sh
│       ├── expression_counts.sh
│       ├── pilon_STAR.sh
│       ├── rna_pre.sh
│       ├── *_counts.txt
│       ├── *.bam
│       ├── SRR6040095_scaffold_06.1.fastq.gz
│       ├── SRR6040095_scaffold_06.2.fastq.gz
│       ├── SRR6040095_scaffold_06_paired.1.fastq.gz
│       ├── SRR6040095_scaffold_06_paired.2.fastq.gz
│       ├── SRR6040095_scaffold_06_unpaired.1.fastq.gz
│       └── SRR6040095_scaffold_06_unpaired.2.fastq.gz
├── RNA_Trinity
│   ├── rna_trinity.sh
│   ├── stat.sh
│   ├── Stat.txt
│   └── trinity_out.Trinity.fasta
```
# Project Results
Using default parameters in Flye software and referencing the genome size of 27.39 Gb from the NCBI database, genome assembly was performed on 1.7 Gb of original data (SRR6037732_scaffold_06.fq.gz) obtained from PacBio sequencing. The assembly resulted in a sequence size of 33.16 MB. Subsequently, 666 MB of original data from Illumina sequencing (SRR6058604_scaffold_06.1P.fastq.gz, SRR6058604_scaffold_06.2P.fastq.gz) was quality-controlled using Trimmomatic. The quality-controlled results were aligned using BWA to generate BAM files. The assembly from Flye, in conjunction with the BAM files, was further assembled using Pilon, resulting in an assembly size of 32.98 MB. This assembly was processed with RepeatMasker, yielding a sequence size of 33.22 MB for subsequent analyses. Results from RepeatMasker indicated that interspersed repeats constituted 17.92% of the sequence, with retroelements being the predominant repeat element, accounting for 14.00% of the total sequence, of which LTR elements comprised the largest portion at 13.23%. DNA transposons constituted 2.45%, with MULE-MuDR and hobo-Activator being the primary types. Simple repeats and low-complexity sequences accounted for 2.29% and 0.93%, respectively.

RNA-seq data were aligned to the assembled genome using the STAR tool, facilitating the assessment of gene expression levels under various conditions and detecting SNPs and INDELs. Based on the .bam files generated by STAR, the newly assembled, reference-free genome was annotated using the BRAKER software, with the AUGUSTUS tool identifying 2928 genes. These genes were annotated for GO and KEGG pathways using eggNOG-mapper, identifying 2183 genes in the assembled genome.

Gene expression levels were quantified using Htseq and differential expression analysis across samples using the R package DESeq2. A total of 1029 genes showed significant differential expression in the transcriptomes of Musang King's roots, stems, leaves, and aril, as well as in the aril transcriptome of Monthong. Of these, 484 genes were upregulated, where 'response to lipid' and 'cellular response to hormone stimulus' were among the most significantly enriched GO terms, indicating a vital role in lipid and hormone response processes. The Ribosome pathway was the most enriched considerably, suggesting a key role in protein synthesis. And 439 genes were downregulated. These genes were significantly enriched in the 'Coronavirus disease - COVID-19' and 'Ribosome' pathways, indicating their importance in viral infection responses and protein synthesis. The GO terms 'nucleolus' and 'cellular response to oxygen-containing compound' were significantly enriched among downregulated genes, underscoring their roles in nucleolar functions and responses to oxygenated compounds.

Analysis of the vcf file revealed many alleles with frequencies close to 0.5, likely due to the data originating from a mixed sample of multiple individuals, each with different alleles at certain loci.

Quast software was used to evaluate the assembly results from Flye and Pilon, revealing identical contig numbers across different length thresholds, with the Number of contigs (>= 50,000 bp) being 78 for both. The largest contig was 1,647,539 bp in Flye and 1,646,237 bp in Pilon, with nearly identical GC content around 31%. The N50 values were very similar, 433,783 bp for Flye and 433,451 bp for Pilon, and both reports indicated 0 N's per 100 kbp, showing no gaps in the sequences. However, predictions based on k-mer distributions suggested that the assembly results should approach 256 MB, indicating that the total length of the assemblies was considerably smaller than the estimated genome size, possibly due to incomplete genome coverage or the presence of highly repetitive regions. BUSCO assessment of genome assembly completeness yielded results of 10.6% complete for Pilon (10.2% single-copy, 0.4% duplicated) and 10.7% complete for Flye (10.3% single-copy, 0.4% duplicated), with both assemblies exhibiting 88.9% missing BUSCOs. The low BUSCO completeness (below 11%) for both assemblies again suggests potential coverage issues.

Attempts to improve assembly results included using Canu and modifying Flye parameters. Data were filtered using Filtlong before running Flye assemblies, setting a minimum overlap length of 5000 bp. Canu assemblies were performed following these steps: 1. Correction phase: setting a minimum read length of 2000 bp, a minimum sequence overlap of 500 bp, and an output coverage of 110x for the correction phase. 2. Trimming phase: parameters remained consistent with the first phase. 3. Assembly phase: error correction rates were set at 0.035 and 0.050, respectively. Quast software results indicated that Canu_0.035 and Canu_0.05 assemblies generated more contigs and longer total lengths than other reports, with Canu_0.035 reaching the longest total length of 40,539,213 bp. The GC content of all assemblies was similar, around 31%, but the improved Flye assembly's N50 value (457,292) was significantly higher than others. BUSCO results indicated that the completeness of the three assemblies was also below 11%, showing that changes in parameters and software replacements did not significantly enhance assembly outcomes.

The transcriptome bam files were re-mapped to the assembly results, with mapping rates of 83.26% for Flye and the modified Flye, and 83.88% for Pilon, while Canu achieved mapping rates of 86.39% and 86.36%, respectively.

Transcriptome assembly using Trinity yielded an assembly result of 28 MB, with a Contig N50 of 2092 for all transcript contigs N50 of 770 for only the longest isoform per 'gene', and a GC content of 37.26%.


