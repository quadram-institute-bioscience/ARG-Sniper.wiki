# Simulate Mock-Community

## 1. Public Datset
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

## 2. Resistant and Non-resistant genomes
Classify genomes into resistant (>1 ARG detected) and non-resistant (0 ARGs) categories. This classification will be based on screening each genome against the panARG database using ABRicate, with a minimum threshold of ≥90% sequence identity and ≥90% coverage.

> ### 2.1 Prepare abricate database
  ```
  ## Reference panARG/sequences
  makeblastdb -in sequences -title panARG -dbtype nucl -hash_index
  ```
> ### 2.2 Screen for ARGs within genomes
```
abricate --threads 16 --datadir ./ --db panARG --nopath ./genomes/*.fasta --minid 90 --mincov 90 >./resistance_profile/resistance_profile.tsv
abricate --summary ./resistance_profile/HumGut.tsv >./resistance_profile/resistance_summary.tsv
```
> ### 2.3 Create list of non-arg genomes
The `resistance_summary.tsv` file contains only genomes with at least one ARG detected. Therefore, to identify the non-ARG genomes, you need to compare this list against the full genome list and extract those absent from `resistance_summary.tsv`.
```
## All genomes list
ls ./resistance_profile/*.fasta >all_genomes.list 

## Resistant genomes
cut -f1 ./resistance_profile/resistance_profile.tsv | grep -v "#FILE" >$datadir/resistance_profile/resistant_genomes.list  list

## Non-resistant genomes list
grep -vf ./resistance_profile/HumGut_resistant_strains.list ./resistance_profile/all_genomes.list >./resistance_profile/non-resistant_genomes.list
```
> ### 2.4 Join the Resistance and non-resistant genomes.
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
## 3. Simulate-reads
Genomes were randomly subsampled from the genome collection. Illumina HiSeq-like reads were then simulated from the subsampled genomes using InSilicoSeq (`iss generate`) with the `HiSeq` error model.
> ### 3.1 Subsampling of genomes
```
python3 ./utils/subsample_genomes.py \
 --genomes-file ./resistance_profile/res_non-res_genomes_full.tsv \
 --metadata-file ./resistance_profile/HumGut.tsv \
 --output-prefix dataset-1 \
 --random-state 42 \
 --sample-size 10 \
 --sequencing-depth 10 \
 --amr-count 2

## Expected output: dataset-1.txt, dataset-1_draft_genomes.fasta, dataset-1_complete_genomes.fasta

## Estimate number of reads to get a coverage of 10x
cut -f1,2 "dataset-1.txt" >"coverage-1-10x.txt"

sum_value=$(awk '{sum +=$4} END {print sum}' "dataset-1.txt")
n_reads=$(printf "%.1fM" $(echo "$sum_value / 1000000" | bc -l))
```
> ### 3.2 Simulation of reads
```
iss generate --draft dataset-1_draft_genomes.fasta \
 --genomes dataset-1_complete_genomes.fasta \
 --coverage_file ./coverage-1-10x.txt \
 --output dataset-1 \
 --seed 100 \
 --n_reads ${n_reads}M" \
 --model HiSeq \
 --compress --store_mutations --cpus 8

## Expected-output: dataset-1_R1.fastq.gz, dataset-1_R2.fastq.gz
```

