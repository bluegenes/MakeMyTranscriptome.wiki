Links to documentation & publications for external tools

## Assembly Module
[Prinseq](http://prinseq.sourceforge.net)

[Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)  |  doi:[10.1093/bioinformatics/btu170](http://dx.doi.org/10.1093/bioinformatics/btu170)

?[Khmer](http://khmer.readthedocs.org/) | doi:[10.12688/f1000research.6924.1](http://dx.doi.org/10.12688/f1000research.6924.1)

[Trinity](http://trinityrnaseq.github.io) | doi:

## Quality Module
[BUSCO](http://buscos.ezlab.org) | doi:[10.1093/bioinformatics/btv351](http://dx.doi.org/10.1093/bioinformatics/btv351)

[Transrate](http://hibberdlab.com/transrate/)  |  [bioRxiv preprint](http://biorxiv.org/content/early/2015/06/27/021626)

## Annotation Module
[Transdecoder](https://transdecoder.github.io) 

[DIAMOND](https://github.com/bbuchfink/diamond) | doi:[10.1038/nmeth.3176](http://dx.doi.org/10.1038/nmeth.3176)

[HMMER](http://hmmer.janelia.org)  |  [publications page](http://hmmer.janelia.org/publications.html)

[Trinotate](https://trinotate.github.io/) 

####Optional tools:
These tools are only available free for academic users. The links to academic download are provided below, and support is provided for these results within the MMT framework. However, these tools may be phased out in later versions of the pipeline in favor of fully open-source software.

  [signalP](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp)  |  doi:[10.1038/nmeth.1701](http://dx.doi.org/10.1038/nmeth.1701)

  [TMHMM](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?tmhmm)  |  doi:[10.1006/jmbi.2000.4315](http://dx.doi.org/10.1006/jmbi.2000.4315)

  [RNAmmer](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer)  |  doi:[10.1093/nar/gkm160](http://dx.doi.org/10.1093/nar/gkm160)

    Installation notes from Trinotate:
        RNAMMER requires the older version of hmmsearch (v2).
        You can obtain the hmmsearch_v2 at ftp://selab.janelia.org/pub/software/hmmer/2.3.2/hmmer2.3.2.tar.gz[ftp://selab.janelia.org/pub/software/hmmer/2.3.2/hmmer-2.3.2.tar.gz].
        After building the software, we suggest you rename this version of hmmsearch as 'hmmsearch2'.
        In the 'rnammer' software configuration, edit the rnammer script to point
        $HMMSEARCH_BINARY = "/path/to/hmmsearch2";
        Be sure that rnammer functions correctly by executing it on their provided sample data.  RNAMMER is quite useful, but the current implementation is not robust to error, so check carefully.


## Expression Module
[Salmon](http://combine-lab.github.io/salmon/)  |  doi:[10.1101/021592](http://dx.doi.org/10.1101/021592)

[DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)  |  doi:[10.1186/s13059-014-0550-8](http://doi.org/10.1186/s13059-014-0550-8)

[EdgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html)  |  doi:[10.1093/bioinformatics/btp616](http://doi.org/10.1093/bioinformatics/btp616)

Sleuth?