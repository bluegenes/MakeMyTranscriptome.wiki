## Input
The Annotation Table is a script that will compile Tab-separated files consisting of data of assembled transcripts as well as all possible data from correlation databases.

```
python annot_table_main.py [INPUT] [DATABASE PATHS] [OPTIONS]


Input - These arguments are required

  --fasta PATH/myassembly.fasta
                        Fasta transcriptome assembly.
  --geneTransMap PATH/myassembly.gene_trans_map
                        Translational map for genes associated with fasta file.
  --spX PATH/myassembly_uniprot_sprot.blastx
                        Swissprot BlastX results.
  --transdecoder PATH/myassembly.fasta.transdecoder.pep
                        Transdecoder results.
  --spP PATH/myassembly_uniprot_sprot.blastn
                        Swissprot BlastP results.
  --outfile PATH/myassembly
                        Beginning of name for out files generated.

Database Paths - These arguments are required and contain the path to the database files used to build
                 the conversion files.

  --ko2path PATH/orthology_pathway.list 
  --sp2enzyme PATH/swiss_enzyme.list 
  --enzyme2path PATH/enzyme_pathway.list 
  --pfam2enzyme PATH/pfam_enzyme.list 
  --go2path PATH/go_pathway.txt 
  --nog2function PATH/allKOG_functional_info.txt 
  --contig2closest PATH/contig2closest 
  --go2slim PATH/goslim_generic.obo 
  --contig2blastnr PATH/contig2blastnr.txt 
  --sp2ko PATH/idmapping.KO 
  --sp2nog PATH/idmapping.eggNOG 
  --sp2ortho PATH/idmapping.orthodb 
  --sp2bioc PATH/idmapping.biocyc 
  --sp2goentrez PATH/idmapping_selected.tab


Options - Optional files that are not necessary for a run

  --ur90X PATH/Uniref90BlastX file
  --rnammer PATH/RNAMMER file
  --ur90P PATH/Uniref90BlastP file
  --pfam PATH/Pfam file
  --signalP PATH/SignalP file
  --tmhmm PATH/TMHMM file

```

The output of the annotation table is an set of TSVs, the basic structure has 29 columns listed blow:

```
Column #        Name
  01		Transcript ID
  02		Gene ID
  03		Transcript Length
  04		Sprot BLASTX
  05		Sprot BLASTX Length
  06		Prot ID
  07		Prot coordinates
  08		Sprot BLASTP
  09		PFAM
  10		SignalP
  11		TmHMM
  12		RNAMMER
  13		Uniref90 BLASTX
  14		Uniref90 BLASTP
  15		EggNOG
  16		EggNOG Function
  17		GO Terms
  18		GO Slim
  19		Kegg Orthology
  20		Kegg Enzyme
  21		Kegg Pathway
  22		BLAST NR
  23		BLAST NR Length
  24		BLAST NR BestWords
  25		Closest BLASTX
  26		Closest BLASTX Length
  27		OrthoDB
  28		BioCyc
  29		Entrez Gene
```

### Description of columns in annotation table
**Transcript ID** -

**Gene ID** -

**Transcript Length** -

**Sprot BLASTX** -

**Sprot BLASTX Length** -

**Prot ID** -

**Prot coordinates** -

**Sprot BLASTP** -

**PFAM** -

**SignalP** -

**TmHMM** -

**RNAMMER** -

**Uniref90 BLASTX** -

**Uniref90 BLASTP** -

**EggNOG** -

**EggNOG Function** -

**GO Terms** -

**GO Slim** -

**Kegg Orthology** -

**Kegg Enzyme** -

**Kegg Pathway** -

**BLAST NR** -

**BLAST NR Length** -

**BLAST NR BestWords** -

**Closest BLASTX** -

**Closest BLASTX Length** -

**OrthoDB** -

**BioCyc** -

**Entrez Gene** - 

### Description of output files and directories
**\<out\_name\>\_annotation\_table.tsv** - This file compiles all of the output of the various annotation tools into a single easily parsable tab separated file.

**\<out\_name\>\_annotation_slim\_table.tsv** - This file is a slimmed down version of the first file which only contains Contigs with expanded information from the annotation tools.

**\<out\_name\>\_annotation_by_gene\_table.tsv** - This file compiles all of the output of the various annotation tools into a single easily parsable tab separated file indexed by Gene ID.
