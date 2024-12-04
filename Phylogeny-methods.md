### The steps doing the phylogeny

***


1. A single genome was selected per genus, resulting in 110 genera with at least one genome sequence available.;
1. The [UBGC](https://www.ezbiocloud.net/tools/ubcg) tool was run to identify and analyze the 92 concatenated genes 
2. The concatenated sequences were analyzed using [IQ-TREE](http://www.iqtree.org/) with the following parameters: 


`` iqtree -s concatbacillaceae.fna  --seqtype DNA -m ''    --msub 'nuclear'    --cmin '2'  --cmax '10'  --merit 'AIC' --ninit '100'  --ntop '20'  --nbest '5'  --nstop '100'   --radius '6'  --perturb '0.5'  --alrt '1000'   --sup-min '0.0'      --ufboot '1000'  --nmax '1000'  --nstep '100' --bcor '0.99'  --beps '0.5'``

> Note: The -m '' parameter was set to "auto," enabling ModelFinder to determine the best substitution model for the input sequences. This approach is highly recommended, as it ensures optimal model selection. In this case, the best model identified was GTR+F+R10 (further details can be found in the report).

4. The tree visualization  was performed by [ETE toolkit](https://github.com/etetoolkit/ete) and [Figtree](http://tree.bio.ed.ac.uk/software/figtree/)
 
