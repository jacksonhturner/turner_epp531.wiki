This document details the steps necessary for the completion of Lab 2 of EPP531.

### 1. 
`wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz`

### 2.
`gunzip TAIR10_chr_all.fas.gz`

### 3.
`less TAIR10_chr_all.fas`

### 4.
`grep -c '>' TAIR10_chr_all.fas`

### 5.
`wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz`

### 6.
`spack load blast-plus`

### 7.
`makeblastdb -in zebrafish.1.protein.faa -title Danio -dbtype prot -out danio`

### 8.
`blastp -query ../Lab1/Data/mgProteome.fasta -db danio -out proteins_blastp.txt`

### 9.

### 10.
HW: run danio vs arabidopsis. 

