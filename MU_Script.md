### GFA to Fasta format

```
awk '/^S/{print ">"$2"\n"$3}' arjuna.asm.bp.p_ctg.gfa >arjuna.asm.bp.p_ctg.fa
```