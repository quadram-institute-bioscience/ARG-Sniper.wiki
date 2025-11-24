# Simulate Mock-Community

> ## 1. Public Datset
The two public datasets were used to create a mock community.
The two public datasets were used to create a mock community.
  - **Dataset 1: HumGut**
    - **Description**: Human Gut Genome Collection[^1]
    - **Genomes**: [https://github.com/larssnip/HumGut?tab=readme-ov-file#fasta-files](https://github.com/larssnip/HumGut?tab=readme-ov-file#fasta-files)
    - **Metadata**: [https://github.com/larssnip/HumGut?tab=readme-ov-file#metadata-tables](https://github.com/larssnip/HumGut?tab=readme-ov-file#metadata-tables)
  - **Dataset 2: Hight resistance bacterial genomes**
    - **Description**: Collection of bacterial genomes with high resistance[^2]
    - **GitHub**:[https://github.com/ewissel/hAMRoaster](https://github.com/ewissel/hAMRoaster)#
  - **Move genomes to a directory**
`mkdir -p genomes && cp HumGut/*.fasta ./genomes && cp High_resistance_mock_community/*.fasta ./genomes`

> ## 2. Resistant and Non-resistant genomes
Classify genomes into resistant (>1 ARG detected) and non-resistant (0 ARGs) categories. This classification will be based on screening each genome against the panARG database using ABRicate, with a minimum threshold of ≥90% sequence identity and ≥90% coverage.

>> ### 2.1 Prepare abricate database
  ```
  ## Reference panARG/sequences
  makeblastdb -in sequences -title panARG -dbtype nucl -hash_index
  ```
>> ### 2.2 Screen for ARGs within genomes
```
abricate --threads 16 --datadir ./ --db panARG --nopath ./genomes/*.fasta --minid 90 --mincov 90 >./resistance_profile/resistance_profile.tsv
abricate --summary ./resistance_profile/HumGut.tsv >./resistance_profile/resistance_summary.tsv
```
>> ### 2.3 Create list of non-arg genomes
The `resistance_summary.tsv` file contains only genomes with at least one ARG detected. Therefore, to identify the non-ARG genomes, you need to compare this list against the full genome list and extract those absent from `resistance_summary.tsv`.
```
## All genomes list
ls ./resistance_profile/*.fasta >all_genomes.list 

## Resistant genomes
cut -f1 ./resistance_profile/resistance_profile.tsv | grep -v "#FILE" >$datadir/resistance_profile/resistant_genomes.list  list

## Non-resistant genomes list
grep -vf ./resistance_profile/HumGut_resistant_strains.list ./resistance_profile/all_genomes.list >./resistance_profile/non-resistant_genomes.list
```
### Join the Resistance and non-resistant genomes.
```
## Modify non-resistant Genomes and merge them with resistant genomes.
awk '{print $0"\t"0}' ./resistance_profile/non-resistant_genomes.list > temp && cat ./resistance_profile/resistance_profile.tsv temp >./resistance_profile/resistant_non-resistant_genomes.tsv && mv temp

## Add the full path of genomes to resistance_non-resistant_genomes.tsv
awk -v genomes_path="./genomes" 'BEGIN {OFS="\t"} 
  NR==1 {print $0, "GENOME_LOC"} 
  NR>1 {
      if ($1 ~ /\.fasta$/) 
          print $0, genomes_path $1
      else if ($1 ~ /\.fna$/) 
          print $0, genomes_path $1
  }' ./resistance_profile/resistant_non-resistant_genomes.tsv >./resistance_profile/res_non-res_genomes_full.tsv
```


