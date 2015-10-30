# GMAP-fusion

GMAP-fusion is a utility for identifying candidate fusion transcripts based on transcript sequences reconstructed via RNA-Seq de novo transcriptome assembly. GMAP-fusion works as follows:

* Given a de novo transcriptome assembly (from running [Trinity](http://trinityrnaseq.github.io), [Oases](https://www.ebi.ac.uk/~zerbino/oases/), or [DISCASM](https://github.com/DISCASM/DISCASM/wiki), GMAP-fusion aligns the transcripts using GMAP to identify chimeric (split) alignments.

* Candidate fusion transcripts identified by GMAP are then further examined to determine the original reads that support the junction in the fusion transcript, identifying the number of spanning paired-end RNA-Seq fragments that align as proper-pairs on both sides of the fusion junction, and those reads that align directly across the candidate fusion junction.  The original reads are aligned to the candidate fusion transcripts using [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml).

* To eliminate likely false positives, extended segments of each fusion transcript region are realigned separately to the genome using GMAP, assessing the precision of the putative fusion breakpoint. Likely false positives are removed.  (Note, this step is based on earlier observations and a related implementation in [JAFFA](http://www.genomemedicine.com/content/7/1/43), which leverages BLAT).

* Likely false positive fusions involving partners that contain sequence similarity are further excluded. This filtering process leverages [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki).

## GMAP-fusion Installation Requirements

The following tools and data resources are required for GMAP-fusion:

Tools:

* [GMAP](http://research-pub.gene.com/gmap/)
* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)

>Note, GMAP-fusion comes bundled with [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki).

Data:

* Data resources are provided for fusion-finding with human transcriptomes.  Visit the [FusionFilter](https://github.com/FusionFilter/FusionFilter/wiki) website for links to data, or instructions on how to set up your own custom data resources for use with GMAP-fusion.

## Running GMAP-fusion

GMAP-fusion can be invoked like so:

     GMAP-fusion --transcripts /path/to/Trinity.fasta \
                 --genome_lib_dir /path/to/FusionFilter/genome_lib_dir \
                 --left_fq  reads_1.fq --right_fq reads_2.fq

However, GMAP-fusion has additional options available, and full usage info is below:

    ############################################################################################################
    #
    #  Required:
    #
    #  --transcripts|T <string>        :transcript fasta file
    #
    #  --genome_lib_dir <string>             directory containing genome lib (see http://FusionFilter.github.io for details)
    #
    #  Optional:
    #
    #  --CPU <int>                     :number threads for GMAP (default 4)
    #
    #  --min_chim_len|L <int>            :minimum length for a chimeric alignment (default: 30)
    #
    #  --output|o <string>             :output directory name (default: GMAP_Fusion)
    #
    #  --left_fq <string>              :Illumina paired-end reads /1
    #  --right_fq <string>             :Illumina paired-end reads /2
    #   
    #  # min JS apply only if --left_fq && --right_fq are specified.
    #  --min_J|J <int>                 :minimum number of junction frags (default: 1)  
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
    ##############################################################################################################



