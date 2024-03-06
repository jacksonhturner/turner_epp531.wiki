Link 103x HiFi reads here.
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/sassafras_samtools_HiFI_reads.fq .
```

Convert hifiasm results to fasta format.
```
# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta

# convert gfa to fasta - alternative haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta
```

Get assembly stats from assembly from each haplotype using bbmap.

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.stats.txt
```

Copy data into analysis directory.
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/Sassafras_DS_60x.fastq .
```

Run hifiasm.sh with name-specific parameters (1).

run_corrected_hifiasm.sh
```
/sphinx_local/software/hifiasm/hifiasm \
-o JHT_Sassafras_V1.0_with_Hi-C_0.5 \
-t 2 \
-s 0.5 \
--hg-size 1600m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
Sassafras_DS_60x.fastq \
>& hifiasm_output.txt
```
Run hifiasm.sh with name-specific parameters (2).

run_corrected_hifiasm.sh
```
/sphinx_local/software/hifiasm/hifiasm \
-o JHT_Sassafras_V1.0_with_Hi-C_0.4 \
-t 2 \
-s 0.5 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
Sassafras_DS_60x.fastq \
>& hifiasm_output.txt
```

Convert hifiasm results to fasta file for each haplotype.

```
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta

awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta
```

Run BBMAP to get stats for each haplotype.

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.stats.txt
```

IMAGES GO HERE

View results with `nano`. N/L50 are popular assembly statistics, high N50 and low L50 are generally best. Lower number of contigs with lots of base pairs is generally best as well. These results suggest the haplotype assemblies are imbalanced and, by comparing these assembly stats with others created through different parameters, reveal that the parameters selected for this project are suboptimal.

Next, chloroplast and mitochondrial sequences must be removed from assemblies. Download camphor plant mitochondria and sassafras plastome.

```
scp C_camphor_plastome.fasta jturne88@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis
scp S_albidum_plastome.fasta jturne88@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis
```

