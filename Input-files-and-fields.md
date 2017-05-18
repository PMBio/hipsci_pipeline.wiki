## Input

Here we describe the files needed for  the QTL  mapping

### Annotation features
a path for each file
text file matrix

Column names:


     feature_id
     chromosome
     feature_start
     feature_end
OPTIONAL


     ensembl_gene_id
     gene_name
     superior_feature_id


### Phenotype file
   
text file / matrix/ tab
 row  names are feature_id
    column name = sample name
    line name = feature_id/
examle


2) Genotypes:
*  Plink files

         description of the plink input?
2) 2. 0 link file Genotypes:

3)  Covariate matrix
    tab txt 
    sampels rows 
    covariate columns

5) Kinship matrix
    column name = sample_id
    row name = sample_id
    line name = sample_id

6)  Output folder location
