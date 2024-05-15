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