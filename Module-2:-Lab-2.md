**Hifiasm Assembly**

Sassafras Chromosome Number: 2n=48
1. Convert Hifiasm output to FASTA file

# convert gfa to fasta - primary haplotype

```
source ~/.bashrc
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy/
mkdir lab2
cd lab2
screen -s lab2
awk '/^S/{print ">";print }' \
/pickett_sphinx/projects/EPP531_AGA/dgrootmy/01_data/Sassafras_V1.0_with_Hi-C.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_20X.hic.hap1.p_ctg.fasta
```

# convert gfa to fasta - alternative haplotype

```
awk '/^S/{print ">"$2;print $3}' \
/pickett_sphinx/projects/EPP531_AGA/dgrootmy/01_data/Sassafras_V1.0_with_Hi-C.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_20X.hic.hap2.p_ctg.fasta
```

2. Generate stats for the Hifiasm assembly

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_20X.hic.hap1.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_20X.hic.hap1.p_ctg.stats.txt
```

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_20X.hic.hap2.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_20X.hic.hap2.p_ctg.stats.txt
```

* Notes on Bbmap stats
N/L50: The length of the shortest contig for which longer and equal length contigs cover at least 50 % of the assembly (L50 gives number of contigs).
N/L90: The length of the shortest contig for which longer and equal length contigs cover at least 90 % of the assembly (L90 gives number of contigs).

* [Hifiasm Initial Stats](https://docs.google.com/spreadsheets/d/1319B5ErMF6ZYiZctRXXdMEmss8kDd8oA/edit?usp=sharing&ouid=107171962759302771798&rtpof=true&sd=true)

3. Hifi and Hi-C Data

Hi-C Data

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```

90x Hifi Data

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/Sassafras_DS_90x.fastq .
```

4. Troubleshooting with (-s) and (--hg-size) [parameters](https://github.com/Lavadav/EPP531_AGA/wiki/Troubleshooting-Assignment)

```
screen -S troubleshooting
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir troubleshooting
cd troubleshooting
source ~/.bashrc

/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C_90x_045_1700m \
-t 10 \
-s 0.45 \
--hg-size  1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
Sassafras_DS_90x.fastq \
>& hifiasm_output.txt
```

5. Assignment for next week

Next Step is removal of Chloroplast and Mitochondria sequences. Sassafras has chloroplast genome but no mitochondria genome.

Find the Mitochondrial genome for the closest relative of Sassafras albidum?