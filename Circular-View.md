
This page describes the integration of the IGV-Web app with the [JBrowse 2 circular view component](https://github.com/GMOD/jbrowse-components), 
for exploring structural variants, chromatin interactions, and other long-distance interactions.  Currently this 
integration supports structural variants from VCF files, paired and split-read alignments from BAM/CRAM files, 
and interaction pairs from bedPE and interact tracks.


## Examples

### 1. Genome wide chromatin interactions

Example contributed by Chee-Hong Wong of the [Wei Lab]() with data from
[Oncogenic extrachromosomal DNA functions as mobile enhancers to globally amplify chromosomal transcription; Yanfen Zhu, Amit D. Gujar, et. al,
Cell 2021; 39; 694-707](https://www.cell.com/cancer-cell/pdf/S1535-6108(21)00164-1.pdf)

1. Open [https://igv.org/app](https://igv.org/app)

1. From the Sessions menu select _**ChIA-Pet - Wei Lab GSM3553630**_ 

    [[/images/circview/chiapet/2.png]]

1. Two BEDPE files are loaded. They are large and may take a few seconds to load. The top track contains _inter_-chromosomal interactions.
The bottom track contains _intra_-chromosomal interactions.   Using the IGV multi-locus view, the tracks are split into three panels 
at loci of interest on chromosomes 7, 8, and 12. 

    [[/images/circview/chiapet/3.png]]

1. Select **_Show_** from the **_Circular View_** menu.  This will open the circular view window.

    [[/images/circview/chiapet/4.png]]

1. Right-click over the rightmost panel in the _**Trans Interactions**_ track, which displays a region on chromosome 12. Select **_Add interactions to circular view_** to display chords in the circular view that represent the interactions seen in that region. The chords are drawn in the grey color representing chromosome 12.

    [[/images/circview/chiapet/5.png]]

1. Repeat for the other two panels (chr7 and chr8). The chords will be drawn in light blue and maroon for chromosomes 7 and 8, respectively.

    [[/images/circview/chiapet/7.png]]

1. Click **_Show Controls_** on the circular view window.  Use sliders to adjust transparency of each chord set

    [[/images/circview/chiapet/8.png]]

1. Select _**Clear All**_ from the circular view window.

1. To focus on dominant signals, click the gear icon [[/images/circview/chiapet/gear.png]] for the _**Trans Interactions**_
track and select _**Set data range**_. Set the _**Minimum**_ threshold to 9 in the window that pops up.

    [[/images/circview/chiapet/9.png]]

1. From the gear menu select **_Add interactions to circular view_** to add interactions from all panels.

    [[/images/circview/chiapet/12.png]]

1. Repeat for the _**Cis Interactions**_ track.

    [[/images/circview/chiapet/14.png]]    



***



### 2. Structural variants from the SKBR3 cell line

Data courtesy of the [Schatz Lab](http://schatz-lab.org/publications/SKBR3/).      _**Complex rearrangements and oncogene amplifications revealed by long-read DNA and RNA sequencing of the SKBR3 breast cancer cell line**_, Nattestad et al. (2017) [Genome Research doi: 10.1101/gr.231100.117](https://genome.cshlp.org/content/28/8/1126).


#### Illumina analysis

1. Open [https://igv.org/app](https://igv.org/app)

1. From the Sessions menu select _**SKBR3 - Illumina (Schatz)**_

1. The session loads two tracks. The top track _**Translocations (Delly)**_ contains structural variant calls from a VCF file; the second track contains paired-end alignments from a BAM file. The alignments are color-coded by the chromosomes of the mates; pairs where both reads  align to the same chromosome are grey.  

    [[/images/circview/SKBR3/Illumina1.png]]    

1. Select **_Show_** from the **_Circular View_** menu.  This will open the circular view window.

1. Right click over the _**Alignments**_ track and select _**Add discordant pairs to circular view**_.

1. Click on the chords in the circular view to see connecting regions in IGV's multi-locus view.  

    [[/images/circview/SKBR3/Illumina2.png]]    


#### PacBio long read analysis

1. From the Sessions menu select _**SKBR3 - Pacbio (Schatz)**_.   _Note: This is a large and unusually deep coverage long-read dataset.  It takes some time to load._

1. The session loads two tracks.  The top track _**Translocations (Sniffles)**_ contains structural variant calls from a VCF file; the second track contains long-read (Pacbio) alignments from a BAM file. The multicolor alignment blocks are "soft clips".

1. The session loads two tracks.  The top track _**Translocations (Sniffles)**_ contains structural variant calls from a VCF file; the second track contains long-read (Pacbio) alignments from a BAM file. The multicolor alignment blocks are "soft clips".   

    [[/images/circview/SKBR3/Pacbio1.png]]

1. Select **_Show_** from the **_Circular View_** menu.  This will open the circular view window.

1. Right click over the _**Alignments**_ track and select _**Add split reads to circular view**_.

1. Click on the chords in the circular view to see connecting regions in IGV's multi-locus view.  

    [[/images/circview/SKBR3/Pacbio2.png]]    

