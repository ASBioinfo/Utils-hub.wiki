**ID mapping**

Protein accession conversion to Gene symbol

>$ for i in `cat file`; do printf ${i}"\t"; esearch -db protein -query ${i} | elink -target gene | esummary | xtract -pattern DocumentSummary -element Name; done
