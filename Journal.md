## 0. Template Journal
- 0.1 Objective

State the objective of the journal entry.

- 0.2 Estimated duration

Estimated: XXh
 
Started: DD-MM-YY, 24:00

Finished: DD-MM-YY, 24:00

- 0.3 Results and Data

Results, used algorithm, pipeline details etc.

- 0.4 Conclusions

Conclusions about journal entry

- 0.5 Extra Material
Media, Code, Future directons, cross references, etc.

## 1. Account Set Up
- 1.1 Objective

Set up the account wiki and repository in GitHub.

- 1.2 Estimated duration

Estimated: ??h

Started: 12-01-22, 18:00

Finished: 14-01-22, 18:00

- 1.3 Results and Data

NA for this journal entry

- 1.4 Conclusions

GitHub wiki set, and journal+insights! are ready for future entries.

- 1.5 Extra Material

NA

## 2. Assignment #2 (Differential expression and Thresholded ORA)
- 2.1 Objective

Conduct differential expression on the normalized GEO dataset

- 2.2 Estimated duration

Estimated: 3-6h for differential, 3-6h for ORA
 
Started: 14-03-22, 14:00

Finished: 17-03-22, 19:45

- 2.3 Results and Data

- 2.3.1 Broken gene names fix

Cleaned up further the normalized data, as noted in the report of assignment 1. This was not addressed in the first assignment. In short, some genes (e.g. MARCHF1) were auto-translated to 1-Mar, a date format in excel (I presume). These were semi-manually fixed using a for loop and grep commands in R.

- 2.3.2 Linear model fit

To evaluate differential expression of genes, statistical methods are used such as a linear model fit for a RNAseq experiment. The data frame was converted to a matrix and passed through the package limma's lmFit and eBayes methods. Unfortunately, I don't fully understand what's under the hood of these functions, but they provide a p-value to evaluate the significance of the difference in expression of genes. Since I have 3 different treatments (healthy, resistant, and non-resistant), it might be best to split the data frame into 3 data frames: healthy vs. resistant; healthy vs. non-resistant; resistant vs. non-resistant. This would perhaps allow the analysis to be more explicit (and I could be more sure of it since I don't know how these functions work).
Update: I did all the ones both clustered and separate, and it seems that both the p-value coverage is better, and the heatmap signal looks very strong in all of the cases).

- 2.3.3 Thresholded Gene enrichment analysis

I tried PANTHR, ENRICHR, and DAVID manually with a set of significantly over-expressed genes. Since all of them produced similar results to each other (and other functionalities of these servers didn't produce any meaningful information (e.g. I hoped that DAVID's PubChem and related database search would produce at least something to do with 5-HT (Serotonin))), I decided to opt out for G:Profiler because the R package was easy to use and it produced very nice interactive Manhattan plots. In the HP (Human Phenotype) part, a lot of neurological disorders came up, but I wasn't exactly sure of the quality of the data so I decided to not include it. Unfortunately, any under-representation assay came up with very little information, and there was no significant results for NRvR condition (both have the disorder, but one is resistant to SSRIs). In the end, ORA didn't produce any new hypothesis, but helped support the authors' and mine, but I am still unsure if this support is nit-picking through the plethora of results/biological processes it produced.


- 2.4 Conclusions

In conclusion, differential gene expression and thresholded ORA could be a great way to form new hypotheses, investigate new ideas and see patterns of difference between samples. Nevertheless, I am skeptical about my gene count (around 2500 significant genes) versus what the authors reported to see (around 300). Maybe they picked a much more stringent approach to see the really significant expressed genes. In the end, they did only use their expression data to confirm the expression levels of receptors that are known to be directly related to Major Depressive Disorder.


- 0.5 Extra Material

I think the oligomerization idea with glutamate receptors was a neat idea and I wish I could follow up on that somehow.