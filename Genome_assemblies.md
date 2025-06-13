**1. Pangenome using Minigraph**
```
minigraph -cxggs -t45 GCF_003369695.1_UOA_Brahman_withY_sline.fna LGP01_arcs_gapc_sline.fa > ./final_1/ref_LGP01.gfa
```
* Mash distance calculation
```
minigraph --inv no -cxggs -t 80 ../GCF_003369695.1_UOA_Brahman_withY_sline.fna ../LGP02_supernova_N.fa ../LGP01_supernova_N.fa ../LGP04_supernova_N.fa ../LGP05_supernova_N.fa ../LGP03_supernova_N.fa >mash_genetic_distance.gfa
```
* Run the script.sh for multiple assemblies with backbone
```
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../GCF_003369695.1_UOA_Brahman_withY_sline.fna > graph_rev_brahman.gfa
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../LGP01_supernova_N.fa > graph_rev_LGP01.gfa
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../LGP02_supernova_N.fa > graph_rev_LGP02.gfa
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../LGP03_supernova_N.fa > graph_rev_LGP03.gfa
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../LGP04_supernova_N.fa > graph_rev_LGP04.gfa
minigraph -t 110 --cov -x asm mash_genetic_distance.gfa ../LGP05_supernova_N.fa > graph_rev_LGP05.gfa
```