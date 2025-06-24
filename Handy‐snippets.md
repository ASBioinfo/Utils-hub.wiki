**1. Blast**
```
blastx -query stringtie_transcripts_2.fa -db /home/niab/NR_db/chordata_NR.fasta -outfmt "7 qseqid sseqid evalue bitscore pident length salltitles qstart qend qlen sstart send slen nident mismatch gapopen gaps qcovs qcovhsp" -evalue 1e-6 -max_target_seqs 1 -max_hsps 1 -num_threads 15 -out stringtie_qry2_chordata_NR_db
blastp -query augustus_protein_id_change.faa -db /home/niab/NR_db/chordata_NR.fasta -outfmt "7 qseqid sseqid evalue bitscore pident length salltitles qstart qend qlen sstart send slen nident mismatch gapopen gaps qcovs qcovhsp" -evalue 1e-6 -max_target_seqs 1 -max_hsps 1 -num_threads 10 -out augustus_qry_chordata_NR_db
```
* Filter criteria:

_blastp 80% identity 50% qry_cov 1e-6 evalue_

_blastx 80% identity 1e-6 evalue, (No query coverage filter)_

_tblastn 80% identity 1e-6 evalue_

***
* split single fasta to multiple fasta file 
```
seqkit split NIAB_Gir_supernova_contig.fa -p 40 --out-dir gir_supernova
```

***
* GNU parallel the command for multi fire
```
ls *.fa | parallel -j 40 "blastn -query {} -db ../brahman_contigs_assembley.fna -outfmt \"7 qseqid sseqid evalue bitscore pident length salltitles qstart qend qlen sstart send slen nident mismatch gapopen gaps qcovs qcovhsp\" -evalue 1e-10 -perc_identity 95 -num_threads 1 -max_hsps 1 -max_target_seqs 10 -qcov_hsp_perc 85 -out {/.}.blastn_filtered.txt"
```

***
* Run BWA mem2 alignment 
```
bwa-mem2 mem GCF_003369695.1_UOA_Brahman_1_genomic.fna -t 60 SRR6691719_1.fastq SRR6691719_2.fastq|samtools sort -@ 40 -o SRR6691719.bam
```

***
* ID mapping (Protein accession conversion to Gene symbol)
```
>$ for i in `cat file`; do printf ${i}"\t"; esearch -db protein -query ${i} | elink -target gene | esummary | xtract -pattern DocumentSummary -element Name; done
```

***
* bedtools intersect
```
bedtools intersect -wa -wb -a redsindhi_mapped -b gir_mapped kankrej_mapped tharparkar_mapped sahiwal_mapped -sorted -filenames >redsindhi_vs_others
```

***
