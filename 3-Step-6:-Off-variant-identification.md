This step is not included in the manuscript as its application is only recommend to obtain an absolute maximum coverage for a dataset. Here, in addition to the window cluster additional blocks are generated based on those positions not included in the block library before. 

Parameters: off_node_addition, raster, off_node_minimum_blocklength, off_node_minimum_size

This step is only performed when off_node_addition is set to TRUE. In the actual step each position is screen for section of  off_node_minimum_size haplotypes with the same sequence in off_node_minimum_blocklength windows. Afterward all other steps are peformed again (especially filtering for min_majorblock.

To save computation time not every window is consider, but instead only each raster window (this should still be a value below off_node_minimum_blocklength). 
