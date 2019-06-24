## Construction of Gene Modules
**Expression Files:** `brain_networks/wgcna/filtered_expression_by_tissue`
* Input to Chris' WGCNA pipeline 
* V8 expression in 9 brain tissues filtered to only protein-coding and lincRNA genes
* Corrected expression data through Chris' multi-stage process by accounting for PCs and covariates

***
**Gene Module Files:** `brain_networks/wgcna/modules`
* Output of WGCNA that indicates the modules each gene belongs to 
* Module 0 indicates gene is not clustered into a module

**Number of Modules Per Brain Tissue**
![Number of Modules Per Brain Tissue](https://github.com/ahe3/brain_networks/blob/master/results/module_count.png)

**Module Sizes Per Brain Tissue**

![Module Sizes Per Tissue](https://github.com/ahe3/brain_networks/blob/master/results/module_size.png)
* Most modules contain < 1000 genes
* Tissues with relatively fewer number of modules have 1-2 big modules

***
**Expression Files Subsetted by Modules:** `brain_networks/wgcna/modules_subsetted`
* Expression was quantile-normalized
* Normalized expression files: `brain_networks/wgcna/modules_subsetted_normalized`

## Cluster Agreement between V6 and V8
**V6 and V8 Gene Module Sizes**
![V6 and V8 Gene Module Sizes](https://github.com/ahe3/brain_networks/blob/master/results/v6_v8_modulesize.jpg)

***

**V6 and V8 Crand Indexes**

![V6 and V8 Crand Indexes](https://github.com/ahe3/brain_networks/blob/master/results/v6_v8_crandindex.JPG)
* V6 and V8 modules show signal that they are comparable as the cluster agreement indexes are mostly >0.5 

## Cluster Agreement among Brain Tissues

![Cluster Agreement within Brain Tissues](https://github.com/ahe3/brain_networks/blob/master/results/tissue_cluster_agreement.jpg)
* Used `comparing.Partitions` in package `clusterSim` to see module similarities between brain tissues
* Clear clusters of tissues, but even after literature review, it will be require more opinions about the suggested brain interactions 

## Selection of Influential Genes 
**Selected Hub Genes’ Average Correlations with Other Genes in Same Module**: `brain_networks/influential_genes/cent`
![Selected Hub Genes’ Average Correlations with other genes in same module](https://github.com/ahe3/brain_networks/blob/master/results/cent_corrs.png)

* Calculated the average Pearson correlation of a gene's expression to all other genes' expression in the same module
* Filtered to the genes with the top 1% correlation of each module, because top 1% across all modules represents only 2-3 modules in a brain tissue 

**Selected Communicator Genes’ Correlation to Another Module’s PC** `brain_networks/influential_genes/comm`
![Selected Communicator Genes’ Correlation to another module’s PC](https://github.com/ahe3/brain_networks/blob/master/results/comm_corrs.png)

* Calculated the Pearson correlation of a gene's expression to every other module's PC
* Filtered to the genes with the top 1% correlation across all modules in a brain tissue

**Percentage of Communicator Genes Per Module**
![Percentage of Communicator Genes Per Module](https://github.com/ahe3/brain_networks/blob/master/results/comm_mod%25_bp.png)

## Analysis on Influential Genes 
**Influential Genes in Brain Tissue Overlap**
![Influential Genes in Brain Tissue Overlap](https://github.com/ahe3/brain_networks/blob/master/results/tiss_overlap.png)

**Hub & Communicator Genes Overlap**
![Hub & Communicator Genes Overlap](https://github.com/ahe3/brain_networks/blob/master/results/cent_comm_overlap.png)

**Central Genes across Chromosomes**
![Central Genes across Chromosomes](https://github.com/ahe3/brain_networks/blob/master/results/cent_chr%25_count.png)
* Hub genes relatively evenly distributed across chromosomes

**Communicator Genes across Chromosomes**
![Communicator Genes across Chromosomes](https://github.com/ahe3/brain_networks/blob/master/results/comm_chr%25_count.png)
* Communicator genes relatively evenly distributed across chromosomes

**Enrichment Analysis on Influential Genes**
* Results on Canonical Pathways: Enriched for gene-related pathways (see `brain_networks/results/All.cent.comm.enrich.xls`)

* Results on Biological Function: Enriched for protein kinases 
![Results on Biological Function](https://github.com/ahe3/brain_networks/blob/master/results/bio_function_enrich.JPG)

* Median TPM Expression for Influential Genes Enriched for Protein Kinases across all Human Tissues
![Median TPM Expression for Influential Genes Enriched for Protein Kinases across all Human Tissues](https://github.com/ahe3/brain_networks/blob/master/results/cent-tpm-heatmap.png)
* Influential genes selected for the brain that serve as protein kinases have brain-specific expression, where brain tissues are the 7th to the 19th column on heatmap
* Specifically, cortex and cerebellar hemisphere have high expression, most likely due to their broad functions compared to other more specific brain tissues. 10th/11th column on heatmap is cerebellum and 12th/13th column are cortex. 
* _Note:_ One pair of frontal cortex and cerebellar hemisphere were frozen and sampled afterwards, similar to other brain regions. Another pair of cerebellum and cortex were sampled at same time as non-brain regions.
* Data grid of all influential genes with normalized TPM across all tissues with columns z[6] to z[18] as brain tissues: `https://github.com/ahe3/brain_networks/blob/master/results/cent-comm-tpm-heatmap%20Grid.csv`


