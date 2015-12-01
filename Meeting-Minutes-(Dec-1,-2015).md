#### Distance measures
- bin size 250 bp
- distance between two genes should be: shortest distance between start codons (min (d2 - d1, tot + d1 - d2))

#### Genomes and annotation
- use genbank format (has annotations)
- fasta files (has sequence)
    - genes with term "regulator" "putative regulator" "hypothetical regulator" after function are TFs

[TB](http://www.ncbi.nlm.nih.gov/nuccore/AL123456.3)

[E. coli](http://www.ncbi.nlm.nih.gov/nuccore/U00096.3)

#### Promoter regions
- need direction of gene
- need whether it is in an operon - will be more than 25 bp apart? check this number
- 200 bp for a promoter

#### Coregulation
- TFs generally act as either an activator or a repressor, not both
- need to subtract out a control

### Need to make a master CSV from genbank files - for tonight
Alex:
- gene name and synonyms
- start codon position 
- end codon position
- direction
- tf (yes/no and type) 

R:
- make program to calculate promoter position (closest to gene) that takes into account direction and polycistronic genes