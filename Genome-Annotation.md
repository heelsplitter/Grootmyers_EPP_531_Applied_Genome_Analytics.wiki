**RepeatModeler and RepeatMasker**

**Dependencies Needed**

Prerequisites: Perl 5.8.0 or higher, Python 3.

Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)

Softwares: [Tandem Repeat Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF), [RECON](http://eddylab.org/software/recon/), [RMBlast](https://www.repeatmasker.org/rmblast/), [GenomeTools](https://genometools.org/), [LTR_retriever](https://github.com/oushujun/LTR_retriever), [MAFFT](https://mafft.cbrc.jp/alignment/software/), [CD-HIT](https://sites.google.com/view/cd-hit), [NINJA](https://github.com/TravisWheelerLab/NINJA)

Search Engine: We will use BLAST.

Core Softwares: [RepeatMasker](https://www.repeatmasker.org/RepeatMasker/), [RepeatModeler](https://www.repeatmasker.org/RepeatModeler/)

Input Data: Redbud Genome

```
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir repeatmodeler
cd repeatmodeler
source ~/.bashrc
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```

1. Building Database

```
# Load the right Perl
spack load /ajwoixl
#Did not run this portion personally.
/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```

2. RepeatModeler

```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_re
#Did not run this portion personally.
```

3. Merge All the repeat libraries

```
screen -S repeatmasker
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir repeatmasker
cd repeatmasker
cp -r /pickett_sphinx/projects/EPP531_AGA/hkaur3/genome_annotation-redbud .
cd genome_annotation-redbud
nano Redbud_totalRepeatLib.fa
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta Path_to/Redbud-families.fa > Redbud_totalRepeatLib.fa
#I am running this portion personally.
```

4. RepeatMasker

```
#Mask our genome
/pickett_shared/software/RepeatMasker/RepeatMasker \
-lib Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_Genome_Hap2.fasta \
>& Redbud_1.0.0_RMasker.out
#Ran this part personally
```

#chmod 777 /pickett_sphinx/projects/EPP531_AGA/dgrootmy/repeatmasker/Repeatmasker_out