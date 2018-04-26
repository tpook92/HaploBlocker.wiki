OLD LIST!

* Parameter-name	Default	Other option:
* prefilter	FALSE	TRUE
* maf	0.00	Value between 0 and 0.5
* equal_remove	FALSE	TRUE
* window_sequence	NULL (automatic generated)	 
* window_size	20	Natural number (1,2,3,…)
* merging_error	1	Natural number (1,2,3,…)  - lower than window_size!
* max_groups	0	to active: Natural number >= 2 
* bp_map	NULL	 
* window_anchor_gens	NULL	 
* blockinfo_mode	0	1 to minimize groups per window
* at_least_one	TRUE	FALSE
* node_min	5	Natural number (1,2,3,…)
* gap	10	Natural number (1,2,3,…)
* min_share	0.975	Value between 0.5 and 1 (highly recommend to not use small values!
* edge_min	5	Natural number (1,2,3,…)
* consider_nodes	TRUE	FALSE
* consider_edge	TRUE	FALSE
* subgroups	NULL (automatic generated)	List(1:500, 1:200, 1:300) 
* Subpopulation 1 in first 200 colums
* Subpopulation 2 in last 300 colums
* min_per_subgroup	0	Natural number (1,2,3,…)
* Only when one is explicitly interested in the overlap between both populations!
* min_majorblock	5’000	Non-negativ-number (0,1,2,…)

* min_majorblock_steps	4	Non-negativ-number (0,1,2,…)
* min_similarity	0.99	Value between 0 and 1 (highly recommend to not use values below 0.9!
* save_allblock	TRUE	FALSE
* consider_all	TRUE	FALSE
* merge_closeblock	FALSE	TRUE
* max_diff_i	1	Non-negative-number (0,2,3,…)
* max_diff_l	1	Non-negative-number (0,2,3,…)
* off_lines	5	Natural number (1,2,3,…)
* block_extending	TRUE	FALSE
* snp_extending	TRUE	FALSE
* max_extending_diff	1	Non-negative-number (0,2,3,…)
* max_extending_diff_snp	0	Non-negative-number (1,2,3,…)
* extending_ratio	20	Natural number (1,2,3,…) Avoid low values
* extending_ratio_snp	Inf	Naturual number (1,2,3,…) Only change for long windows and high number of haplotypes in blocks
* off_node_addition	FALSE	TRUE
* raster	5	Natural number (1,2,3,…)
* recoding	FALSE	TRUE
* recoding_notneeded	FALSE	TRUE
* fast_compiler	TRUE	FALSE
* intersect_func	2 (efficient C-version)	0 (base::intersect), 1 ( semi-efficient R-version)
* c_dhm_mode	TRUE	FALSE
* big_output	FALSE	TRUE
