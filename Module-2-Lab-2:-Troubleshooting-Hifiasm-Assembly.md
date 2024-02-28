Get stats
```
# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta

# convert gfa to fasta - alternative haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta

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
-s 0.4 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
Sassafras_DS_60x.fastq \
>& hifiasm_output.txt
```

PASTE REPORTS ON GOOGLE SHEET (and probably here) & FIND OUT MOST SIMILAR MITOCHONDRIA TO SASSAFRAS!
