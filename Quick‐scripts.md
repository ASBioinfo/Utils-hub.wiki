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
