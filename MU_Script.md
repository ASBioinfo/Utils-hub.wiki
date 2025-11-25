* rclone command to create a directory in the acacia

```
rclone mkdir pawsey0676:abhi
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
```
_m64137_250728_105952.subreads.bam -> Input_

_m64137_250728_105952.hifi.fastq.gz -> Output_
