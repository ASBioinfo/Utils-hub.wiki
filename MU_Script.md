* advance touch command 
```
python3 ../restamp_order.py . 30 --apply
```
* touch command to update date in folder and sub-folder 
```
find ./raw_data -exec touch {} +
```
* touch only files and not the folders, directories
```
find . -maxdepth 1 -type f -exec touch {} +
```
* rclone command to create a directory in the acacia

```
rclone mkdir pawsey0676:abhi

rclone copy 'DATA of 114 papaya WGR' pawsey0676:projects/hortInno/papaya/papaya_china_2025/DATA_of_114_papaya_WGR -P

rclone copy 08.Wheat_Data pawsey0676:projects/wheat/data/HangHe/08.Wheat_Data --transfers 1 --checkers 1 --retries 3 --low-level-retries 10 --multi-thread-streams 4 --min-size 0 -P

rclone check 08.Wheat_Data pawsey0676:projects/wheat/data/HangHe/08.Wheat_Data --size-only -P

```

* GFA to Fasta format

```
awk '/^S/{print ">"$2"\n"$3}' arjuna.asm.bp.p_ctg.gfa >arjuna.asm.bp.p_ctg.fa
```
* FastQ stats

```
seqkit stats -j 40 arjuna_pb_m84346_251030_134345.fastq.gz
```
* subread_bam to hifi fastq

```
ccs --report-json m64137_250728_105952.report.json --report-file m64137_250728_105952.report.txt -j 56 m64137_250728_105952.subreads.bam m64137_250728_105952.hifi.fastq.gz

# m64137_250728_105952.subreads.bam -> Input

# m64137_250728_105952.hifi.fastq.gz -> Output

```
* hisat2 commands

```
hisat2-build -p 32 --exon PASHI002_hap1.exon --ss PASHI002_hap1.ss PASHI002_hap1.fasta PASHI002_hap1_tran

# with splicing site information available along with .gff file

```

