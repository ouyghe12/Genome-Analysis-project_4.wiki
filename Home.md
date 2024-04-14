# Project planning

## - Overview of the project

### - Goals 
This study aims to describe a draft genome assembly of the D.zibethinus Musang King cultivar and characterize important genes and pathways involved in different processes in different tissue of durian.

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


## - Which analyses / software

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
| 12/4 | --    | DNA assembly       | --         | WGS           | RepeatMasker| 1h             |
| 16/4 | --    | Aligner            | --         | RNA-seq/WGS   | STAR        | 1.5h           |
| 18/4 | --    | Aligner            | --         | RNA-seq/WGS   | STAR        | 1.5h           |
| 22/4 | --    | Annotation         | --         | WGS           | BRAKER      | --             |
| 23/4 | --    | Expression         | --         | RNA-seq/WGS   | Htseq       | 5h             |
| 25/4 | --    | Expression         | --         | RNA-seq/WGS   | DEseq2      | 3h             |
| 29/4 | --    | Extra analyses     | --         | WGS (PacBio)  | Flye        | 5h             |
| 30/4 | --    | Extra analyses     | --         | WGS (PacBio)  | Canu        | 17h            |
| 2/5  | --    | Extra analyses     | --         | WGS           | MUMmerplot  | 30min          |
| 6/5  | --    | Extra analyses     | --         | RNA-seq       | Trinity     | 2h             |
| 7/5  | --    | Extra analyses     | --         | RNA-seq       | Trinity     | 2h             |
| 8/5  | --    | Extra analyses     | --         | RNA-seq       | Trinity     | 2h             |
| 13/5 | --    | Writing Report     | --         | --            | Word        | 5h             |
| 15/5 | --    | Writing Report     | --         | --            | Word        | 5h             |


### - Data management plan
![image](https://github.com/ouyghe12/Genome-Analysis-project_4/assets/61512869/ba6ac726-ef41-4e58-9cae-1c7e481ce170)


