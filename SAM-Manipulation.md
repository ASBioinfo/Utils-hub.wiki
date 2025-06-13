* Getting depth of sample from bam

```
samtools fastq -@ 5 -f 12 /home/livestock/storage/freebayes/analysis/Gir_100_RG.bam -1 Gir_100_Unmapped_R1.fq -2 Gir_100_Unmapped_R2.fq
samtools fastq -@ 5 -F 8 -f 4 /home/livestock/storage/freebayes/analysis/Gir_100_RG.bam >Gir_100_SE_unmapped.fq
bwa-mem2 mem -t 50 nui_final_set_300bp.fa Gir_100_Unmapped_R1.fq Gir_100_Unmapped_R2.fq |samtools sort -@ 50 -o Gir_100_PE_Unmapped.bam
bwa-mem2 mem -t 50 nui_final_set_300bp.fa Gir_100_SE_unmapped.fq|samtools sort -@ 50 -o Gir_100_SE_unmapped.bam
samtools merge -@ 40 Gir_100_final.bam Gir_100_PE_Unmapped.bam Gir_100_SE_unmapped.bam
samtools index -@ 40 -b Gir_100_final.bam
samtools depth -a Gir_100_final.bam >Gir_100_depth.txt
```

***
* Extract regions from fasta file
```
samtools faidx input.fasta "NC_040076.1:5000-10000" > region.fasta
```

***
