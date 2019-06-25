## Preprocess Gene Expression Files 
Run `/matrix-eqtl/preprocess_expr.sh`
* Filters samples gene expression data to be left with the samples listed in `wgcna/samples` 
* Quantile normalizes gene expression data
* Separates genes of each chromosome onto a separate expression matrix file: 
  * _Ex._ `GE.chr8.txt` contains genes not in chromosome 8 which will be tested with SNPs in chromosome 8 for trans-relationships

## Preprocess SNP Files
* Determine the TSS of all influential genes
* List the SNPs that are within 100000 bases of TSS sites and > 0.05 MAF and save it into `/matrix-eqtl/data/BRN*/all_snps.txt`

Run `/matrix-eqtl/preprocess_snp.sh` to submit batch jobs
* Subsets SNP matrix files by chromosome and with samples that match expression matrices:
  * _Ex._ `SNP.chr10.txt` contains SNPs in chromosome 10 that are within 100000 bases of TSS sites of influential genes and are > 0.05 MAF

## Add Covariates Files
* Add covariate matrices to `/matrix-eqtl/data/BRN*/Covariates.txt`
* Samples have to match SNP and expression matrices as well

## Run Matrix-eQTL
Run `/matrix-eqtl/matrix_job.sh` to submit batch jobs
* Submits an matrix-eqtl job per chromosome due to the big size of trans results
* Outputs all trans pairs with no filter to `/matrix-eqtl/data/BRN*/chr*.trans.txt`

## Filter Results
* Run `matrix-eqtl/hits/filter_results_job.sh` to submit batch jobs of filtering gene-snp pairs to the following criteria: the target gene's module is same as a) SNP's cis-central gene module OR b) the module that SNP's cis-communicator gene has a correlation with
* Run `matrix-eqtl/hits/filter_fdr_job.sh` to submit batch jobs of calculating FDR and filtering for hits with <= 0.1 FDR
* Results with Chris' gene expression files: `/matrix-eqtl/hits/allcov_final_cent_trans_fdr0.1.txt` and  `/matrix-eqtl/hits/allcov_final_comm_trans_fdr0.1.txt`
* Results with GTEX gene expression files: 

## Enrichment Analysis 
* Run `matrix-eqtl/enrichment/find_top50_target.R` to select the top 50 target genes associated with a certain hub/communicator gene in eqtl hits (_Note_: have to modify the tissue and gene on the script to run)
* Enrichment gene sets: `matrix-eqtl/enrichment/data`
* Canonical Pathway Enrichment results: `matrix-eqtl/enrichment/pathway_results`
* Biological Function Enrichment results: `matrix-eqtl/enrichment/genetype_results`
