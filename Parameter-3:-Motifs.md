## Parameter 3: Motifs

#### Our proposal says:
Common nucleic acid motifs will be identified in potential TF binding sites using a local alignment score. These will then be identified in the TF promoter taken from known genome sequences.

The last parameter, common motifs for binding, will be inferred using a local alignment between the query promoter and the promoter of a suspect TF. With the expression levels of the genes already procured as mentioned in the details of the first parameter and the genome of E. coli and TB, we can find the promoter sequence based on its expected position, or region, relative to the gene. We would also find whether or not a polycistronic gene produces a TF that regulates itself. Finding the score of the best alignments will also give us insight into where the most probable TF binding sites are.

## Outline
* get promoter region of gene and TF based on length of promoter regions and positions of TF gene and gene of interest from the genome
* for length n of the longest promoter region (gene or TF):
    * pair sequences, offset by 1 bp each time (for a total of n comparisons)
* compare sequences
    * wait for number of matches to rise above a threshold (two in a row?)
    * start calculating alignment score: matches are +1, mismatches are -1
    * once the score reaches 0, step back through and pick out highest score
    * compare this score to last highest score and take only very highest of comparisons
* result - score for each position of TF promoter relative to gene promoter
* compare score profile to training data (maybe randomly generated sequences against known TF/promoter pairs) and determine if it is more likely to contain a similar motif or not