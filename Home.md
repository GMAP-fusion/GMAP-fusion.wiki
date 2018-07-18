# GMAP-fusion

GMAP-fusion is a utility for identifying candidate fusion transcripts based on transcript sequences reconstructed via RNA-Seq de novo transcriptome assembly. GMAP-fusion works as follows:

* Given a de novo transcriptome assembly (from running [Trinity](http://trinityrnaseq.github.io), [Oases](https://www.ebi.ac.uk/~zerbino/oases/), or [DISCASM](https://github.com/DISCASM/DISCASM/wiki), GMAP-fusion aligns the transcripts using GMAP to identify chimeric (split) alignments.

* Candidate fusion transcripts identified by GMAP are then further examined to determine the original reads that support the junction in the fusion transcript, identifying the number of spanning paired-end RNA-Seq fragments that align as proper-pairs on both sides of the fusion junction, and those reads that align directly across the candidate fusion junction.  The original reads are aligned to the candidate fusion transcripts using [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml).

* To eliminate likely false positives, extended segments of each fusion transcript region are realigned separately to the genome using GMAP, assessing the precision of the putative fusion breakpoint. Likely false positives are removed.  (Note, this step is based on earlier observations and a related implementation in [JAFFA](http://www.genomemedicine.com/content/7/1/43), which leverages BLAT).

* Likely false positive fusions involving partners that contain sequence similarity are further excluded. This filtering process leverages [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki).

## GMAP-fusion Installation Requirements

The following tools and data resources are required for GMAP-fusion:

Tools:

* [GMAP v2017-11-15](http://research-pub.gene.com/gmap/src/gmap-gsnap-2017-11-15.tar.gz)
* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)

>Note, GMAP-fusion comes bundled with [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) and [DISCASM](https://github.com/DISCASM/DISCASM/wiki)

Data:

* Data resources are provided for fusion-finding with human transcriptomes.  Visit the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) website for links to data, or instructions on how to set up your own custom data resources for use with GMAP-fusion.

## 3 ways to get started:
1. git clone https://github.com/GMAP-fusion/GMAP-fusion.git
2. [Conda installation](https://github.com/GMAP-fusion/GMAP-fusion/wiki/Conda-installation)
3. [Galaxy toolshed installation of the tool](https://github.com/GMAP-fusion/GMAP-fusion/wiki/Galaxy-toolshed-installation-of-the-tool)
4. Run this tool via our [Trinity CTAT Galaxy Portal](https://galaxy.ncgas-trinity.indiana.edu).

## Running GMAP-fusion

GMAP-fusion can be invoked like so:

     GMAP-fusion --transcripts /path/to/Transcripts.fasta \
                 --genome_lib_dir /path/to/FusionFilter/genome_lib_dir \
                 --left_fq  reads_1.fq --right_fq reads_2.fq

However, GMAP-fusion has additional options available, and full usage info is below:

```
############################################################################################################
#
#  Required:
#
#  --transcripts|T <string>        :transcript fasta file
#
#  --genome_lib_dir <string>             directory containing genome lib (see http://FusionFilter.github.io for details)
#
#  --left_fq <string>              :Illumina paired-end reads /1
#
#  --right_fq <string>             :Illumina paired-end reads /2
#
#  Optional:
#
#  --CPU <int>                     :number threads for GMAP (default 4)
#
#  --min_chim_len|L <int>            :minimum length for a chimeric alignment (default: 30)
#
#  --output|o <string>             :output directory name (default: GMAP_Fusion)
#
#   
#  --min_J|J <int>                 :minimum number of junction frags (default: 1)  
#
#  --min_sumJS|S <int>             :minimum sum (junction + spanning) frags (default: 2)
#
#  --min_novel_junction_support <int>   :minimum number of junction reads required for novel (non-reference) exon-exon junction support.
#                                        (default: 3)
#  --split_breakpoint_extend_length <int>   :in assessing breakpoint quality, the length to extend each split sequence beyond
#                                           the proposed breakpoint. (default: 25)
#
#  --max_fuzzy_overlap <int>               :maximum allowed overlap of extended length from breakpoint (default: 12)
#
#  --max_promiscuity <int>               maximum number of partners allowed for a given fusion. Default: 3
#
#  -E <float>                            E-value threshold for blast searches (default: 0.001)
#
#  --version                             report version (v0.3.0)
#
##############################################################################################################
```


## Output from GMAP-fusion

In the output directory, you'll find a file 'GMAP-fusion.final' that contains a summary of the predicted fusions in a tab-delimited format, as shown below:

    #fusion_name    J       S       trans_acc       trans_brkpt     geneA   chrA    coordA  geneB   chrB    coordB  junction_type
    RPS6KB1--SNF8   10      22      Locus_20_Transcript_1/1_Confidence_1.000_Length_350     156-157 RPS6KB1 chr17   57970686        SNF8    chr17   47021337        ONLY_REF_SPLICE
    ACACA--STAC2    9       22      Locus_6_Transcript_1/1_Confidence_1.000_Length_398      170-171 ACACA   chr17   35479453        STAC2   chr17   37374426        ONLY_REF_SPLICE
    VAPB--IKZF3     1       21      Locus_24_Transcript_1/1_Confidence_1.000_Length_308     168-169 VAPB    chr20   56964573        IKZF3   chr17   37934020        ONLY_REF_SPLICE
    AHCTF1--NAAA    3       8       Locus_44_Transcript_1/1_Confidence_1.000_Length_339     133-134 AHCTF1  chr1    247094880       NAAA    chr4    76846964        ONLY_REF_SPLICE
    MED1--ACSF2     4       2       Locus_51_Transcript_1/1_Confidence_1.000_Length_187     88-87   MED1    chr17   37595418        ACSF2   chr17   48548389        ONLY_REF_SPLICE
    TOB1--SYNRG     1       1       Locus_26_Transcript_1/1_Confidence_1.000_Length_201     90-91   TOB1    chr17   48943419        SYNRG   chr17   35880751        ONLY_REF_SPLICE



>(more details pending)

## Questions, Comments, etc?

Visit our google group at <https://groups.google.com/forum/#!forum/trinity_ctat_users>
