HaploBlocker is an R-package to compute a haplotype block library according to our paper “HaploBlocker: a novel approach to create subgroup specific haplotype blocks and libraries”. In the following we will give some short guidelines on how to use the package and what parameters to change according to what one is interested in.
The main function of the package is block_calculation and the only mandatory input of the function is a dataset (parameter: dhm) containing haplotypes: 
FIGURE DATASET

When running the user is informed of the current state of the algorithm by updates regarding the current size window cluster and which step is currently performed. Here we used the test dataset ex_maze with is included in the package:

FIGURE BLOCK_CALC