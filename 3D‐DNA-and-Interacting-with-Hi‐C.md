**10. 3D-DNA**

Create new folder

```
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir 3D-DNA
cd 3D-DNA
source ~/.bashrc
```

Link the Fasta and Juicer output.

```
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/aligned/merged_nodups.txt .
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/references/assembly-CP_filtered.fasta.filtered
```

Load Parallel

```
spack load /acgsl7y
```

Run 3D-DNA

```
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh assembly-CP_filtered.fasta.filtered merged_nodups.txt
```

or

```
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh --editor-repeat-coverage 8 --editor-coarse-resolution 50000 --editor-coarse-region 250000 assembly-CP_filtered.fasta.filtered merged_nodups.txt
```

#Did not run either of these personally.

Finalize 3D-DNA

```
bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \ #no. of chromosomes
        -s 15000 \ #tiny_thresholds
        -l Your_Assembly \
        Your_Assembly.final.cprops \
        Your_Assembly.final.asm \
        Your_Assembly.final.fasta \
        final \
        >& Your_Assembly.3d_dna_final.out
```

#Did not run this personally.


Download Final .hic and .assembly files for Juicebox

Juicebox Documentation

https://github.com/aidenlab/Juicebox
[Juicebox Tutorial](https://www.youtube.com/watch?v=Nj7RhQZHM18)

Optional Step (on case by case basis)

```
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline-post-review.sh -r \
Your_Assembly.final.review.assembly \
Your_Assembly.fasta \
merged_nodups.txt
```

#Did not run this personally.

**11. Accessing Completeness**

Run BUSCO on your new Genome Assembly

**12. SyRi: Visualizing the genome**

Make new directory

```
screen -S syri
cd ..
mkdir Syri
cd Syri
```

Link the fasta files in the current directory

```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Dogwood_hap1-vs-hap2_Chr9.bam .
```

#Edited fasta headers to be "Hap1" and "Hap2" respectively

Align the two fasta sequences

```
spack load minimap2
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
```

convert SAM to BAM

```
spack load /r67sol
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
```

## Delete the SAM file to save space

```
rm hap1-vs-hap2.sam
```

Running SyRi on BAM file

```
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -q hap1_subset_9.fa -r hap2_subset_9.fa -F B --cigar --nc 3
```

#Hit the following errors:

#Reading Coords - WARNING - Chromosomes IDs do not match.
#Reading Coords - WARNING - Matching them automatically. For each reference genome, most similar query genome will be selected. Check mapids.txt for #mapping used.
#Running SyRI - ERROR - Chromosome ID CherokeeBrave_3.0.0_Hap2_Chr09 is present in alignments but not in query genome fasta. Exiting.

#Edited the fasta headers to simplify and received the following error:

#Reading BAM/SAM file - ERROR - Incorrect CIGAR string found. CIGAR string can only have I/D/H/S/X/=. CIGAR STRING: 15480000M76821416S

SyRi troubleshooting with Arabidopsis data:

```
screen -S SyRi_Arabidopsis
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir SyRi_Arabidopsis
cd SyRi_Arabidopsis
source ~/.bashrc
cp /pickett_sphinx/projects/EPP531_AGA/dgrootmy/Lab_2/TAIR10_chr_all.fas .
curl --cookie jgi_session=/api/sessions/8c83f65cc6732774fe59faf20d359467 --output download.20240408.215232.zip -d "{\"ids\":{\"Phytozome-384\":[\"585486967ded5e78cff8c52c\"]}}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/
#Downloaded Arabidopsis lyrata genome
unzip download.20240408.215232.zip
cp /pickett_sphinx/projects/EPP531_AGA/dgrootmy/SyRi_Arabidopsis/Phytozome/PhytozomeV12/Alyrata/assembly/Alyrata_384_v1.fa.gz .
gunzip Alyrata_384_v1.fa.gz



#spack load minimap2
conda install minimap2

minimap2 -ax asm5 -t 5 TAIR10_chr_all.fas Alyrata_384_v1.fa > Ar1-vs-Ar2.sam
#You have to use the --eqx command in your minimap2 line to replace the M for X/= in your CIGAR string


spack load /r67sol
#conda install instead?
#conda install /r67sol
#Did not work

samtools view -b -@ 1 Ar1-vs-Ar2.sam > Ar1-vs-Ar2.bam
rm Ar1-vs-Ar2.sam
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Ar1-vs-Ar2.bam -r TAIR10_chr_all.fas -q Alyrata_384_v1.fa -F B --cigar --nc 3
#Still getting Cigar String error. Need to set cigar option? If so what (I, D, H, S, X)?
##Removing "--cigar" yielded the same error
```

Make a text file to name Fasta files

```
nano genomes.txt
```

"Genome.txt" file format

hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09

#Make sure to replace spaces with tabs

Plot Figure with plotsr

#Install plotsr with conda

```
source ~/.bashrc
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr
```

#Run Plotsr

```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/syri.out .
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

```

#Traceback (most recent call last):
#  File "/home/dgrootmy/miniconda3/envs/plotsr/bin/plotsr", line 6, in <module>
#    main(sys.argv[1:])
#  File "/home/dgrootmy/miniconda3/envs/plotsr/lib/python3.12/site-packages/plotsr/scripts/plotsr.py", line 334, in main
#    plotsr(args)
#  File "/home/dgrootmy/miniconda3/envs/plotsr/lib/python3.12/site-packages/plotsr/scripts/plotsr.py", line 171, in plotsr
#    chrlengths, genomes = validalign2fasta(alignments, args.genomes.name)
#                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#  File "/home/dgrootmy/miniconda3/envs/plotsr/lib/python3.12/site-packages/plotsr/scripts/func.py", line 1036, in validalign2fasta
#    raise ImportError(errmess1.format(c, als[i-1][0], os.path.basename(line[1])))
#ImportError: Chromosome ID: CherokeeBrave_3.0.0_Hap2_Chr09 in structural annotation file: syri.out not present in genome fasta: Hap2_Chr09. Exiting.

Then after simplifying fasta headers to hap1 & hap2:

#Reading BAM/SAM file - ERROR - Incorrect CIGAR string found. CIGAR string can only have I/D/H/S/X/=. CIGAR STRING: 15480000M76821416S

Troubleshoot by using downloaded Arabidopsis data in pipeline!

conda deactivate