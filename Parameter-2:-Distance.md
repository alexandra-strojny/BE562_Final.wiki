## Parameter 2: Distance

####Our proposal says:
On the bacterial chromosome, most TF genes are located near genes they regulate. We thus hypothesize that  TF/promoter distance is an appropriate feature for our predictive model, and will be modeled probabilistically based on the training data.

The second parameter is the distance between a TF gene and the regulated gene along the genome. In general, the genes which create TFs are close to the genes which the TFs regulate. The probability of a certain distance between the TF gene and the regulated gene will be calculated using the probabilities found in the training set data. Exceptions to this generality will included in the training set and will therefore be accounted for in the resultant probability.

#### Outline:
Step 1: Get distance between TF gene and Regulated Gene (does it matter which gene is in front of the other?)
Step 2: Bin the training data in yes/no pair based on the distance (should bins have a certain width?)
Step 3: Get the probability of a pair based on a certain distance d by = number of yes pairs of distance d/total number of pairs of distance d

After we get all the probabilities of the pairs we are evaluating in an organism we could go back and use that as training data and repeat the above steps until "convergence"

- beginning position of TF gene found from list of TFs - A
- beginning position of gene chosen based on RNA-seq data - B
- Result: A - B = N
    - should N be modulated by total length of genome? N = (difference/total length)?
    - how do we get a probability from this? training data?
        - compare N to distributions from training data
    - will we need different distributions depending on the organism? 
        - need to test this
