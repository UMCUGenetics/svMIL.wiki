# Output

This page contains information about the output file(s) of the model. It should describe the format of the output file in detail, and ideally also information about why specific annotations (and there values) were chosen. 

## Output

File: output/(filename.txt), example in output/TP_annotations.txt, which are annotations for all True Positive SVs in data/TPTNTestSet/TP.txt <br />
Description: each row describes the genomic position of a structural variant and its associated annotations. <br />
Format: tab-separated (format is debatable) <br />

Example:

`1	59024628	59024628	1	204494628	204494628	10	0.98140856728469,3.51132911001781e-09,NA,0.20524803232453,0.0202316448544944,0.98140856728469,3.51132911001781e-09,NA,0.20524803232453,0.0202316448544944	30.86021505,80.31280547,NA,53.3431085,46.19745846,30.86021505,80.31280547,NA,53.3431085,46.19745846	1582	135 190 190 191 191 195 195 209 209`

Per-column description (within-column separation character being debatable):

Column 1, 'Chromosome 1': name of the first chromosome on which the variant is located<br />
Column 2, 'Start 1': start position of the variant on the first chromosome<br />
Column 3, 'End 1': end position of the variant on the first chromosome<br />
Column 4, 'Chromosome 2': name of the second chromosome on which the variant is located<br />
Column 5, 'Start 2': start position of the variant on the second chromosome<br />
Column 6, 'End 2': end position of the variant on the second chromosome<br />
Column 7, 'nearestGeneDistance': **TODO** column name is strange, this currently describes the number of genes within +/- 2Mb of the variant region<br />
Column 8, 'pLI': pLI score (pathogenicity indicator) of the genes within 2 Mb<br />
Column 9, 'RVIS': RVIS (pathogenicity indicator) score of the genes within 2 Mb<br />
Column 10, 'overlappingTadBoundaries': Number of TAD boundaries that the variant region overlaps with<br />
Column 11, 'hiCDegree': Top 10 Hi-C network degrees of regions that a variant overlaps with. <br />

The first 6 columns are related to the variant region, which are directly extracted from the input file. The rest of the columns represent annotations. 
 