Create a new directory \<feature_name\>_\<\> containing  the following files:

#### Log file

Text, one file for each job chromosome??

     parameters


#### Feature metadata file 

Text, one file for each chromosome

Name: Feature_metadata_\<chr\>.h5

    feature_id 
    gene_id 
    gene_name 
    strand 
    chromosome 
    start 
    end

#### SNP metadata file 

Text, one file for each chromosome

Name: SNP_metadata_\<chr\>.h5

    snp_id 
    chromosome 
    position
    assessed_allele

only for he ones 


####  Results file

HDF5, one file for each chromosome

Name: Qtl_results_<chr>(_Perm\<PermRound\>).h5

    +--feature_id
datase
    | +--snp_id [S, (Nsnp,)]
    | +--number_samples [int, (Nsnp,)]
    | +--beta [float, (Nsnp,)]
    | +--p_value [float, (Nsnp,)]



### Aggregation of chromosome results in one file. Deal with permutations at     the same step.


