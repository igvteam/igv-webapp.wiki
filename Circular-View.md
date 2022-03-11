_**Note: experimental feature available at https://igv.org/app-test**_

This page describes the integration of igv-webapp with the  [JBrowse 2 circular view component](https://github.com/GMOD/jbrowse-components), 
for exploring structural variants, chromatin interactions, and other long-distance interactions.  Currently this 
integration supports structural variants from VCF files, paired and split-read alignments from BAM/CRAM files, 
and interaction pairs from bedPE and interact tracks.


## Examples

### Genome wide chromatin interactions

Example contributed by Chee-Hong Wong of the [Wei Lab]() with data from
[Oncogenic extrachromosomal DNA functions as mobile enhancers to globally amplify chromosomal transcription; Yanfen Zhu, Amit D. Gujar, et. al,
Cell 2021; 39; 694-707](https://www.cell.com/cancer-cell/pdf/S1535-6108(21)00164-1.pdf)

1. Open [https://igv.org/app-test](https://igv.org/app-test)

1. From the Sessions menu select ChIA-Pet - Wei Lab GSM3553630 

    [[/images/circview/chiapet/2.png]]

1. After some time 2 tracks are loaded.  The top track, **Trans Interactions**, contains inter-chromosomal interactions.
The bottom track, **Cis Interactions**, contains intra-chromosomal interactions.   The tracks are split into 3 panels 
at loci of interest.

    [[/images/circview/chiapet/3.png]]

1. Select **_Show_** from the **_Circular View_** menu.  This will open the circular view panel.

    [[/images/circview/chiapet/4.png]]

1. Right click over the rightmost panel in the upper Trans interactions track.  **_Select Add interactions to circular view_**.

    [[/images/circview/chiapet/5.png]]

1. Repeat for the other 2 panels (chr7 and chr8)

    [[/images/circview/chiapet/7.png]]

1. Click **_Show Controls_** on the circular view panel.  Use sliders to adjust transparency of each chord set

    [[/images/circview/chiapet/8.png]]

1. Click Clear All from the circular view panel.

1. To focus on dominant signals click the gear icon [[/images/circview/chiapet/gear.png]] for the Trans Interactions 
track and select Set data range.

    [[/images/circview/chiapet/9.png]]

1. set a minimum threshold of 9

    [[/images/circview/chiapet/10.png]]

1. From the gear menu select **_Add interactions to circular view_** to add interactions from all panels

    [[/images/circview/chiapet/12.png]]

1. Repeat for Cis Interactions track

    [[/images/circview/chiapet/14.png]]    





### Structural variants from the SKBR3 cell line

Data courtesy of the [Schatz Lab](http://schatz-lab.org/publications/SKBR3/).      _**Complex rearrangements and oncogene amplifications revealed by long-read DNA and RNA sequencing of the SKBR3 breast cancer cell line**_, Nattestad et al. (2017) [Genome Research doi: 10.1101/gr.231100.117](https://genome.cshlp.org/content/28/8/1126).

#### PacBio long read analysis

1. Start IGV

1. Start Circular View app

1. Verify the Circular View is enabled in View > Preferences > Advanced tab.

1. Load the following session from the menu item **File > Load from URL**.  Note this is an unusually large and deep coverage long read file and initial loading can take up to 20 seconds.

```
https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_skbr3_longreads.xml
```

5. Right click over the "Sniffles variants" track and select "Add SVs to Circular View"

5. Click "Clear All" from the Circular View app

5. From IGV jump to gene "NEMF". (type NEMF in the IGV locus / search box and click "Go").

1. Right click over alignments and select "Add Split Reads to Circular View".  You should now see arcs representing split reads from the region of NEMF in the circular view.

1. Click on one of the arcs to chromosome 17 to see both regions in IGV.

1. Right click over the reads for the rightmost panel (chr 17 region) and select "Add Split Reads to Circular View"


#### Illumina analysis

1. Start IGV

1. Start Circular View app

1. Verify the Circular View is enabled in View > Preferences > Advanced tab.

1. Load the following session from the menu item **File > Load from URL**. 

```
https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_paired-end.xml
```

5. Jump to gene "NEMF". (type NEMF in the locus / search box and click "Go").

1. Right click over the "Delly SVs" track and select "Add SVs to Circular View".

1. Click on the arcs to chromosome 17 to see both regions in IGV.

1. Right click over the reads for the rightmost panel (chr 17 region) and select "Add Discordant Pairs to Circular View"
