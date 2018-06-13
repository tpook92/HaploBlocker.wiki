HaploBlocker is an R-package to compute a haplotype block library according to our paper “HaploBlocker: Creation of subgroup specific haplotype blocks and libraries”. The publication is currently available on biorvix (LINK) and submitted to PLoS Genetics. In the following we will give some short guidelines on how to use the package and what parameters to change according to what one is interested in.

Table of Content
1.	General
2.	[Installation](https://github.com/tpook92/HaploBlocker/wiki/2-Installation) 
3.	[Parameters of the main function](https://github.com/tpook92/HaploBlocker/wiki/3-Parameters-of-the-main-function)
4.	[Example Inputs](https://github.com/tpook92/HaploBlocker/wiki/4-Example-inputs)
5.	[Outputs](https://github.com/tpook92/HaploBlocker/wiki/5-Output)
6.	[Data Availability](https://github.com/tpook92/HaploBlocker/wiki/6-Data-Availability)
7.	[Functions for later analysis](https://github.com/tpook92/HaploBlocker/wiki/7-Functions-for-later-analysis)

The main function of the package is block_calculation and the only mandatory input of the function is a dataset (parameter: dhm) containing haplotypes: 

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig1_dataset.png]]

When running the user is informed of the current state of the algorithm by updates regarding the current size window cluster and which step is currently performed. Here we used the test dataset ex_maze with is included in the package:

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig2_block_calculation.png]]