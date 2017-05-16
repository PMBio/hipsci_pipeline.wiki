Input

Here we describe the files needed for  the QTL  mapping:


1) Annotation features


2) Genotypes:
* Plink files

3)  Covariate matrix


5) Kinship matrix


6)  Output folder location






Output from hipsci QTL pipeline

Output a directory with these files:

1. Parameters file


Chr=1:22 ( X included?)

2. Gene metadata file (one file for all chromosomes)

Name: Feature_metadata_<chr>.h5

+--feature_id 

| +-- gene_id [|S8, (100,), None]
| +-- gene_name [|S8, (100,), None]
| +-- strand [|S8, (100,), None]
| +-- chromosome [|S8, (100,), None]
| +-- start [|S8, (100,), None]
| +-- end [|S8, (100,), None]



3. SNP metadata file (one file for  EACH  chromosome)


Name: SNP_metadata_<chr>.h5

+--snp_id 

| +-- chromosome [|S8, (100,), None]
| +-- position [|int, (100,), None]
| +-- snp_cis_ld [list, (33,), None]

4.  Results file

Name: Qtl_results_<chr>(_Perm<PermRound>).h5

+--feature_id

| +--snp_id [|S8, (100,), None]
| +--number_samples [int64, (100,), None]
| +--beta [float64, (100,), None]
| +--pv [float64, (100,), None]


5.	Aggregation of chromosome results in one file. Deal with permutations at     the same step.


