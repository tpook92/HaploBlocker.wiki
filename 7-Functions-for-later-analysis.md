Since only limited later analysis was done so far we have only programmed some smaller functions to assess the relevant parts of the output and generate basic plots to get an overview of the structure of the blocks.
We are always happy for feedback on additional wishes for possible outputs or other options to include in our algorithm. 

block_plot(blocklist, indi=NULL, type=”snp”, bw=1)
Plot of each blocks position (x-axis length, y-axis number of haplotypes in block). The red lines indicated the coverage of the full block library per position.
Parameter indi is automatically calculated – for big datasets computation time can be saved by setting the parameter.  Type can be set to “window”, “snp” or “bp” depending on the wanted scaling. The usage of “window” is not recommended when using multiple window sizes. To smooth the coverage function change the bandwidth in the smoothing (default: no smoothing) with the parameter bw.

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig3_location.png]]
 
blocklist_plot(blocklist, cutoff2=5, bound_weighted=TRUE, type=”snp”)
Location of the blocks is according to the y-axis. Additionally recombination hotspots are indicated by horizontal lines. Cutoff2 (for the example 3 was used) is the minimum number of blocks to end to mark a position as a hotspot and bound_weighted scales blocks according to the size of the block.

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig4_blocklist.png]]
 
blocklist_plot_xsize(blocklist, cutoff2=5, bound_weighted=TRUE, type=”snp”)
Plot of the blocks with width according to the number of haplotypes in the respective block. Location according to the y-axis. Additionally recombination hotspots are indicated by horizontal lines. Cutoff2 is the minimum number of blocks to end to mark a position as a hotspot and bound_weighted scales blocks according to the size of the block.

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig5_blocklist_size.png]]

blocklist_size(blocklist, intersect_func=intersect,first_block=1)
Calculate the number of haplotypes in each block – other parameters are only needed for internal use in the block_calculation function

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig6_blockset.png]]

Blocklist_startend(blocklist, type=”snp”, first_block=1)
Calculate the start and end point of each block. Select the type (“window”, “snp”, “bp”) accordingly. 
 
[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig7_startend.png]]

block_matrix_construction(blocklist, indi=NULL)
Calculate a block-dataset according to the block library

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig8_blocksize.png]]
 
plot_block(blocklist, type=”snp”, orientation=”snp”, include=TRUE, indi=NULL, min_to_plot=5, intensity=0.5, add_sort=TRUE, max_step=500, snp_ori=NULL, export_order=FALSE, import_order=FALSE)
Generate a graphical representation of the blocklist. Use type to select scaling of the x-axis (“bp”, “snp”, “window”). To sort haplotypes use the parameter orientation – To align against blocks in set it to “front”, “mid” or “back”. We recommend to align against a location in SNP. On default the middle of the dataset is used but can be manually set using snp_ori. For ordering haplotypes only the adjacent max_step blocks are considered – 500 should be enough for all applications. Instead of using our sorting algorithm one can import the order of haplotypes using import_order (or export using export_order=TRUE).
Only those blocks are displayed with at least min_to_plot haplotypes in it. To show overlap blocks are shown with a low color intensity.

[[https://github.com/tpook92/HaploBlocker/blob/master/Figure/Fig9_plot.png]]

