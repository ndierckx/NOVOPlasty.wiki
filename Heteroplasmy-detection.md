![Sheme](https://user-images.githubusercontent.com/15016981/64979896-00792700-d8b9-11e9-8972-965c2ccf7847.png)
_Workflow of heteroplasmy detection with NOVOPlasty. For simplicity, the representation of the workflow is limited to unidirectional extension. (A) During consensus calling, all positions with a polymorphism higher than the given minor allele frequency (MAF) are marked for further analysis. (B) Each marked position will be subjected to additional filtering steps, low quality scores and overrepresented reads (as a result of duplications during PCR) will be removed. (C) The remaining polymorphisms will be subjected to an additional assembly step to link to other mutations sites or to exclude NUMT sequences._

<br>
<br>
Only use heteropalsmy detection when you have enough coverage (>100X)!

#### 1. Assemble the organelle genome

First assemble the organelle genome with NOVOPlasty but without the heteroplasmy function.
A close reference genome can also be used. This is useful for Human samples to get the same positions as the reference genome. For non-human samples, it is recommended to first assemble the organelle genome with NOVOPlasty.

#### 2. Prepare the reference sequence

For heteroplasmy detection, you have to use the same sequence as reference AND as seed!
If there are no repetitive regions (control regions of some species), you can use the complete sequence, otherwise you should remove these regions.

The <code>filter_read.pl</code> script can be used to speed up the process or to avoid the high memory requirements of large WGS datasets. After assembling the organelle genome (only need a fraction of a large dataset to do this) you can use the assembled reference to filter out all the organelle sequences with this script. Like this you can do the whole process with modest memory requirements.  

<code>perl filter_reads.pl -1 forward_reads.fastq -2 reverse_reads.fastq -ref reference_sequence.fasta -out project_name</code>

#### 3. Minimum minor allele frequency (MAF)

Only potential mutations above this frequency will be detected (Value for the "MAF" option in the config file)
Heteroplasmy detection will be activated by giving a value for this option in the config file.

A value of 0.01 will detect heteroplasmy above 1%, a value of 0.2 will detect heteropalsmy above 20%.
If you want to detect low frequencies around 1%, you should not go lower than 0.007. And only go this low when you have very high coverage (>1000X). The higher the coverage the more accurate!

#### 4. PCR-free libraries

If your dataset is obtained from PCR-free libraries, you should indicate it with "yes" in the config file
Ideally they should be PCR-free, as recombination during PCR amplification generates hybrid sequences, which creates artificial linkages between mutations. If they your libraries were not PCR-free, the heteroplasmy detection will still work well, only linking of variants will be limited to nearby positions. The local assemblies will be shorter and haplotyping will be limited.

#### 5. Output files
<br>

![SFigure2](https://user-images.githubusercontent.com/15016981/64981060-8f873e80-d8bb-11e9-87db-39e3300aed4c.png)
_Workflow of heteroplasmy detection with NOVOPlasty. Besides a VCF output, NOVOPlasty will produce a fasta file, containing the local assemblies around each detected SNP. The linkage table is a list of SNPs that were linked to each other during the local assemblies. If desired, a set of Circos files will be outputted to automatically generate Circos figures_

<br>

For more detail of the different types of output files, we refer to the "Output files" section of this wiki.

#### 6. Circos drawings

For the different types of Circos files, we refer to the "NOVOPlasty Files" and "Circos drawings" sections of this wiki.
