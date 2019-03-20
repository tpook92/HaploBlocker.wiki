The main function of the package is block_calculation and the only mandatory input of the function is a dataset (parameter: dhm) containing haplotypes – input can be up to 256 different characters/numeric/integer but for ideal performance use as little as possible (0L,1L):

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig1_dataset.png]]

When running, the user is receives  updates regarding the currently performed step of the algorithm. Here we used the test dataset ex_maze which is included in the package:

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig2_block_calculation.png]]