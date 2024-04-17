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

5. Download RNAseq Data from NCBI

Make an SRR-accession list .txt file

```
screen -S mapping
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir mapping
cd mapping
source ~/.bashrc
nano SRA.txt
#Entered the following without hashes:
#ERR706845
#SRR1909127
#SRR1909126
#SRR957672
```

Now lets download the data from NCBI

```
spack load sratoolkit
vdb-config --interactive
for i in $(cat SRA.txt);
do
    prefetch $i && fasterq-dump $i
done
```

Merge all the fastq files in their respective pairs and compress them.

```
#skip merging
gzip ERR706845_1.fastq
gzip ERR706845_2.fastq
gzip SRR1909127*
gzip SRR1909126*
gzip SRR957672*
```

6. STAR index the masked genome

Copy/softlink your masked genome to current directory

```
screen -S STAR
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy/mapping
source ~/.bashrc
cp /pickett_sphinx/projects/EPP531_AGA/dgrootmy/repeatmasker/Repeatmasker_out/Redbud_Genome_Hap2.fasta.masked .
spack load star

STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeSAindexNbases 13 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3
```

7. STAR Mapping RNAseq Data

#AS GROUP

STAR \
        --genomeDir Hap1 \
        --readFilesIn Redbud_rnaseq_1.fastq.gz Redbud_rnaseq_2.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap1.out