## Preprocess Gene Expression Files 
Run `/matrix-eqtl/preprocess_expr.sh`
* Filter samples gene expression data to be left with the samples listed in `wgcna/samples`(why?)
* Quantile normalize gene expression data
* Separate genes of each chromosome onto a separate file: 
  * _Ex._ `GE.chr8.txt` will contain genes not in chromosome 8 which will be tested with SNPs in chromosome 8 for trans-relationships

## Preprocess SNP Files

## Preprocess Covariates Files

## Run Matrix-eQTL

## Filter Results

## Enrichment Analysis 
