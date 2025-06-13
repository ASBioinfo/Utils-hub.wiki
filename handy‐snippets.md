**1. Blast**
```
blastx -query stringtie_transcripts_2.fa -db /home/niab/NR_db/chordata_NR.fasta -outfmt "7 qseqid sseqid evalue bitscore pident length salltitles qstart qend qlen sstart send slen nident mismatch gapopen gaps qcovs qcovhsp" -evalue 1e-6 -max_target_seqs 1 -max_hsps 1 -num_threads 15 -out stringtie_qry2_chordata_NR_db
blastp -query augustus_protein_id_change.faa -db /home/niab/NR_db/chordata_NR.fasta -outfmt "7 qseqid sseqid evalue bitscore pident length salltitles qstart qend qlen sstart send slen nident mismatch gapopen gaps qcovs qcovhsp" -evalue 1e-6 -max_target_seqs 1 -max_hsps 1 -num_threads 10 -out augustus_qry_chordata_NR_db
```
* Filter criteria:

_blastp 80% identity 50% qry_cov 1e-6 evalue_

_blastx 80% identity 1e-6 evalue, (No query coverage filter)_

_tblastn 80% identity 1e-6 evalue_