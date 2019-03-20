Parameters: min_share, subgroups, consider_nodes, consider_edge, min_per_subgroup, consider_multi, multi_min, node_min, edge_min, double_share

To not consider nodes or edges in the identification step one can set the consider_nodes, consider_edge to FALSE. Both those changes are not recommended (setting one to FALSE will decrease computation time). To additionally screen for blocks based on haplotypes in two adjacent edges use consider_multi (only recommened for small dataset & use multi_window_mode first). To change the minimum number of haplotypes per block one can use edge_min (Blocks by Edge), node_min (Blocks by node) and multi_min (multiple edges). 

To change the minimum proportion of a block transitioning in the same node needed to extend the block one can use the parameter min_share. By this one can control the average length of each block and the similarity between haplotypes from a block. A higher value leads to shorter blocks and thereby leads to a higher similarity between the haplotypes in a block and a higher number of blocks overall. Additional the number of overlapping blocks is heavily reduced.

To form blocks not only for the whole dataset but also for subgroups one has to use the parameter subgroups and set the minimum number haplotypes of each subgroup to be in each block (min_per_subgroup).  A change in this parameter leads to blocks which are in all subgroups of the dataset and therefore can lead to low coverages. A change here is only recommended when one is explicitly interested in the overlapping regions in multiple subgroups. 

To consider both the long and the short segments in the block-identification (cf. extended-block-identification) set double_share to minimum share of the haplotypes that need to transition in the same longer segment. 
