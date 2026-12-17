# Potato_canopy_GWAS
Associated code and data for GWAS analysis of potato canopy traits and yield. Note this is simply a copy of the Potato_canopy_GWAS repo which provides data for the paper based on thesis chapter. This Repo contains additional supplementary tables relevant to thesis chapter but not paper.

#### BLUEs
[BLUEs.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/BLUEs.Rmd) and [/BLUEs_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/BLUEs_output) provide the code used to generate the baseline Best Linear Unbiased Estimates for phenotype data and the output of this analysis, respectively.

[Year_GxE_BLUEs.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/Year_GxE_BLUEs.Rmd) and [/Year_GxE_BLUEs_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/Year_GxE_BLUEs_output) provide the code used to generate the Best Linear Unbiased Estimates for phenotype data incorportating gene:year as a ranodm effect and the output of this analysis, respectively.

[System_GxE_BLUEs.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/System_GxE_BLUEs.Rmd) and [/System_GxE_BLUEs_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/System_GxE_BLUEs_output) provide the code used to generate the Best Linear Unbiased Estimates for phenotype data incorportating gene:system as a ranodm effect and the output of this analysis, respectively.

[Year_System_GxE_BLUEs.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/Year_System_GxE_BLUEs.Rmd) and [/Year_System_GxE_BLUEs_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/Year_System_GxE_BLUEs_output) provide the code used to generate the baseline Best Linear Unbiased Estimates for phenotype data incorportating gene:year and gene:system as ranodm effects and the output of this analysis, respectively.

#### DAPC
[DAPC.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/DAPC.Rmd) and [/DAPC_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/DAPC_output) provide the code used to for Discriminant Analysis of Principal Components run using [adegenet v2.1.7](https://github.com/thibautjombart/adegenet) in R and the output of this analysis, respectively.

#### DAPC STRUCTURE COMPARISON
[DAPC_STRUCTURE_comparison.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/DAPC_STRUCTURE_comparison.Rmd) and [/DAPC_STRUCTURE_comparison_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/DAPC_STRUCTURE_comparison_output) provided the code used to compare the cluster assignments for DAPC versus those for STRUCTURE along with the output of this analysis, respectively.

#### GWASpoly
[GWAS_poly.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/GWAS_poly.Rmd) and [/GWAS_poly_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/GWAS_poly_output) provide the code used for GWAS analysis of baseline BLUEs using [GWASpoly v2.13](https://github.com/jendelman/GWASpoly) and output of this analysis, respectively.

[Year_GxE_GWAS_poly.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/Year_GxE_GWAS_poly.Rmd) and [/Year_GxE_GWAS_poly_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/Year_GxE_GWAS_poly_output) provide the code used for GWAS analysis of gene:year BLUEs and output of this analysis, respectively.

[System_GxE_GWAS_poly.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/System_GxE_GWAS_poly.Rmd) and [/System_GxE_GWAS_poly_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/System_GxE_GWAS_poly_output) provide the code used for GWAS analysis of gene:system BLUEs and output of this analysis, respectively.

[Year_System_GxE_GWAS_poly.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/Year_System_GxE_GWAS_poly.Rmd) and [/Year_System_GxE_GWAS_poly_output](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/Year_System_GxE_GWAS_poly_output) provide the code used for GWAS analysis of gene:year + gene:system BLUEs and output of this analysis, respectively.

#### SNP_BLUEs_dist
[SNP_BLUEs_dist_analysis.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/SNP_BLUEs_dist_analysis.Rmd) and [/SNP_BLUEs_dist](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/SNP_BLUEs_dist) provide the code used to visualize the distribution of trait BLUEs for significant SNPs across the five possible genotypes in potato and the resulting boxplots + the relevant data, respectively.

#### STRUCTURE
 - [STRUCTURE_prep.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/STRUCTURE_prep.Rmd) provides the code used to prepare data for STRUCTURE analysis.
 - [/STRUCTURE](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/STRUCTURE) provides code used to run [STRUCTURE v2.3.4](https://web.stanford.edu/group/pritchardlab/structure.html), [Structure Threader v1.3.0](https://github.com/StuntsPT/Structure_threader), [StructureHarvester v0.7](https://github.com/dentearl/structureHarvester), and [CLUMPP v1.1.2](https://rosenberglab.stanford.edu/clumpp.html), along with outputs for the analysis.
 - [STRUCTURE_results.Rmd](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/STRUCTURE_results.Rmd) provides the R code used to visualize the STRUCTURE results.

#### raw_data
/raw_data provides all the relevant [genotype](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/raw_data/genotype) and [phenotype](https://github.com/JBosan/Potato_canopy_GWAS_thesis/tree/main/raw_data/phenotype) data used in analysis.

#### Thesis supplementary tables
[GWAS_chapter_supplementary.xlsx](https://github.com/JBosan/Potato_canopy_GWAS_thesis/blob/main/GWAS_chapter_supplementary.xlsx) provides the supplementary tables for the potato GWAS thesis chapter.
