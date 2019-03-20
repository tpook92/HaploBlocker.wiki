Parameters: node_min, gap, min_reduction_cross, min_reduction_neglet, early_remove, node_min_early

In the cluster-merging-step the number of haplotypes per node can be controlled via node_min. To avoid short segments between removed nodes all haplotypes in less than gap windows are also removed from the cluster.

To reduce computation time in the SG,SM and NN,SG,SM, SG cycles one can use min_reduction_cross and min_reduction_neglet to stop the cycles when there are less than that many changes to the window cluster. In case there is a high number of nodes with few haplotypes in it, one can consider removing them before the SG, SM cycle via early_remove and node_min_early. 
The minimum size of the nodes in the window cluster (node_min) and the minimum number of windows between two removed nodes for a segment to be included in the cluster (gap).
