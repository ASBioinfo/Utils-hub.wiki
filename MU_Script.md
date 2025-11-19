* GFA to Fasta format

```
awk '/^S/{print ">"$2"\n"$3}' arjuna.asm.bp.p_ctg.gfa >arjuna.asm.bp.p_ctg.fa
```
* FastQ stats

```
seqkit stats -j 40 arjuna_pb_m84346_251030_134345.fastq.gz
```