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

![](https://github.com/jacksonhturner/turner_epp531/blob/main/EPP_531_assembly_stats.png)

View results with `nano`. N/L50 are popular assembly statistics, high N50 and low L50 are generally best. Lower number of contigs with lots of base pairs is generally best as well. These results suggest the haplotype assemblies are imbalanced and, by comparing these assembly stats with others created through different parameters, reveal that the parameters selected for this project are suboptimal.

Next, chloroplast and mitochondrial sequences must be removed from assemblies. Download camphor plant mitochondria and sassafras plastome.

```
scp C_camphor_plastome.fasta jturne88@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis
scp S_albidum_plastome.fasta jturne88@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis
```

