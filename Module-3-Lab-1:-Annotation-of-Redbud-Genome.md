This code attempts to describe the annotation of the redbud genome. 

Create the analysis directory.

```
mkdir RepeatModeler
```

Soft link the redbud genome into the analysis directory.

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```

Use RepeatModeler to build a database for annotation.

```
spack load /ajwoixl

/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```

Run RepeatModeler. Since I'm running the `-pa` flag as 3, it will use 12 since it is using 4 cores each.

```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```