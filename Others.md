**Biser**

* Before proceedings run the hardmask the sequence using trffinder

```
biser -T TEMP -t 40 -o brahman.bed --keep-contigs --no-decomposition --max-error=20 --max-edit-error=10 ./Brahman_trf_RM_bed.fasta
```
- Giving output at .bedpe format


**Survivour**
```
SURVIVOR merge list.txt 1000 1 1 0 0 50 final.vcf
```
Here,

* 1000--minimum length to be merged

* 1(field after 1000)--support by one caller

* 50--length greater than 50

>other fields can be ignored,or go for strict filter as per requirement