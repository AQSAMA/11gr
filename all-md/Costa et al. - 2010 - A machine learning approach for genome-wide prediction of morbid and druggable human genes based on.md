Costa et al. BMC Genomics 2010, 11(Suppl 5):S9
http://www.biomedcentral.com/1471-2164/11/S5/S9




 PROCEEDINGS                                                                                                                                   Open Access

A machine learning approach for genome-wide
prediction of morbid and druggable human
genes based on systems-level data
Pedro R Costa, Marcio L Acencio*, Ney Lemke
From 5th International Conference of the Brazilian Association for Bioinformatics and Computational Biology
(X-meeting 2009)
Angra Dos Reis, RJ, Brazil. 18-22 October 2009


  Abstract
  Background: The genome-wide identification of both morbid genes, i.e., those genes whose mutations cause
  hereditary human diseases, and druggable genes, i.e., genes coding for proteins whose modulation by small
  molecules elicits phenotypic effects, requires experimental approaches that are time-consuming and laborious.
  Thus, a computational approach which could accurately predict such genes on a genome-wide scale would be
  invaluable for accelerating the pace of discovery of causal relationships between genes and diseases as well as the
  determination of druggability of gene products.
  Results: In this paper we propose a machine learning-based computational approach to predict morbid and
  druggable genes on a genome-wide scale. For this purpose, we constructed a decision tree-based meta-classifier
  and trained it on datasets containing, for each morbid and druggable gene, network topological features, tissue
  expression profile and subcellular localization data as learning attributes. This meta-classifier correctly recovered
  65% of known morbid genes with a precision of 66% and correctly recovered 78% of known druggable genes
  with a precision of 75%. It was than used to assign morbidity and druggability scores to genes not known to be
  morbid and druggable and we showed a good match between these scores and literature data. Finally, we
  generated decision trees by training the J48 algorithm on the morbidity and druggability datasets to discover
  cellular rules for morbidity and druggability and, among the rules, we found that the number of regulating
  transcription factors and plasma membrane localization are the most important factors to morbidity and
  druggability, respectively.
  Conclusions: We were able to demonstrate that network topological features along with tissue expression profile
  and subcellular localization can reliably predict human morbid and druggable genes on a genome-wide scale.
  Moreover, by constructing decision trees based on these data, we could discover cellular rules governing morbidity
  and druggability.


Background                                                                           i.e. genes coding for proteins whose modulation by
Currently, the large-scale experimental identification of                            small molecules elicits phenotypic effects, demands
both morbid genes, i.e. those genes whose mutations                                  time-consuming and laborious approaches that are
cause hereditary human diseases, and druggable genes,                                impractical for rapidly revealing the causal relationships
                                                                                     between genes and diseases and determining the drugg-
                                                                                     ability of gene products. The discovery of morbid genes,
* Correspondence: mlacencio@ibb.unesp.br
Departamento de Física e Biofísica, Instituto de Biociências de Botucatu,            for instance, requires a large effort to gather inheritance
UNESP - Univ Estadual Paulista, Distrito de Rubião Jr. s/n, Botucatu, São            patterns from families with the disease and to perform
Paulo, 18618-970, Brazil                                                             linkage and mutation analyses in order to identify
Full list of author information is available at the end of the article

                                        © 2010 Costa et al; licensee BioMed Central Ltd. This is an open access article distributed under the terms of the Creative Commons
                                        Attribution License (http://creativecommons.org/licenses/by/2.0), which permits unrestricted use, distribution, and reproduction in
                                        any medium, provided the original work is properly cited.
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                Page 2 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




candidate gene(s) involved in a particular hereditary dis-    detailed in “Methods”). This network is comprised by
order [1]. In similar fashion, the discovery of new drug      10,241 genes interacting with one another via 43,342
targets also requires a large effort involving a variety of   protein physical interactions, 24,540 metabolic interac-
genomics, proteomics, genetic association and forward         tions and 3,015 transcriptional regulation interactions.
and reverse genetics-related techniques [2] in order to       INHGI contains approximately 25% of the already iden-
find drugs capable to modulate disease processes.             tified ≈ 45,000 human genes according to the Entrez-
  In the light of above mentioned facts, a computational      Gene database [5].
approach which could accurately predict morbid and               From the INHGI, we calculated 12 different topologi-
druggable genes, especially on a genome-wide scale,           cal features for each gene, including degree centralities
would be thus invaluable since the number of experi-          for each type of interaction, clustering coefficient,
mental techniques to be performed to discover these           betweenness centralities for each type of interaction,
genes could be minimized. With the vast amount of cur-        closeness centrality and identicalness. The detailed
rent available systems-level data, such as molecular          description of these topological features and how they
interaction data and genome-wide gene expression and          were calculated are found in the Additional file 1 and
subcellular localization data, we have now the opportu-       “Methods”.
nity for developing a computational approach based on
data mining tools, such as machine learning, to extract       Evaluation of classifier performance
patterns that could be used as genome-wide predictors         To examine how well a machine learning-based
of morbid and druggable genes. Based on this assump-          approach is able to predict human morbid and drug-
tion, we have previously used a machine learning-based        gable genes on a genome-wide scale using knowledge
methodology as a data mining tool to extract knowledge        acquired from systems-level data, we designed a meta-
from systems-level data and then apply this knowledge         classifier similar to that used to predict essential genes
to predict essential genes on a genome-wide scale and         in Escherichia coli[3] and Saccharomyces cerevisiae[4]
determine cellular rules for essentiality on Escherichia      and trained it on network topological features, tissue
coli[3] and Saccharomyces cerevisiae[4]. In addition to       expression profile and subcellular localization data of
attain successful prediction rates, we have also obtained     known morbid and druggable genes (see “Methods” for
biologically plausible cellular rules for gene essentiality   details). We then assessed its performance by measuring
using this machine learning approach.                         its median recall, precision and area under the curve
  Due this successful prediction of essential genes and       (AUC) of the receiver operating characteristic (ROC)
determination of cellular rules for gene essentiality in      curve across 10 different normal morbidity datasets and
Escherichia coli and Saccharomyces cerevisiae, we sought      10 different normal druggability datasets (see “Methods”
to verify in this present work whether a similar machine      for more details).
learning-based approach is able to predict human mor-           Before analyzing the performance measures of our
bid and druggable genes on a genome-wide scale and to         meta-classifier trained on the datasets described above,
reveal cellular rules governing morbidity and druggabil-      we decided to estimate the performance measures of
ity of genes. Using knowledge acquired from network           our meta-classifier on equivalent normal morbidity and
topological features, tissue expression profile and subcel-   druggability datasets where the class labels—morbid and
lular localization data, we show here that the classifiers    druggable—were randomly shuffled among genes
trained on these systems-level data can reliably predict      (shuffled morbidity and shuffled druggability datasets)
morbid and druggable genes on a genome-wide scale             and then compared them with our meta-classifier
and also can define some general rules governing mor-         trained on the normal morbidity and druggability data-
bidity and druggability in human.                             sets. This was done to check whether the meta-classifier
                                                              trained on non-shuffled datasets learned the traits actu-
Results and Discussion                                        ally associated with morbidity and druggability instead
The integrated network of human gene interactions and         of traits associated with any random subset of genes.
calculation of topological features                           For this comparison, we used the Wilcoxon signed-rank
For obtaining the network topological features used as        statistical test as described in “Methods”. As can be
training data for predicting morbid and druggable genes,      observed in Table 1, all performance measures of our
we first constructed an integrated network of human           meta-classifier trained on the correspondent shuffled
gene interactions (INHGI) simultaneously containing           datasets were statistically different from measures of
experimentally verified protein physical interactions,        meta-classifier trained on normal datasets (for all perfor-
metabolic interactions and transcriptional regulation         mance measures, W ≤ Wc with N = 10 at the p = 0.05
interactions (definitions for each type of interaction are    level; see “Methods” and [6]), thereby indicating that the
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                     Page 3 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




Table 1 Classifier performance measures for prediction of morbid and druggable genes
                                                               Prediction of morbid genes
Performance measure                     Median [min,max] 1            Median [min,max] 1            N            W     Wc (two-tailed p = 0.05)2
                                        Normal                        Shuffled
Precision                               0.658 [0.648,0.679]           0.495 [0.473,0.522]           10           0                8*
Recall                                  0.648 [0.632,0.657]           0.502 [0.471,0.521]           10           0                8*
AUC                                     0.716 [0.706,0.729]           0.498 [0.462,0.526]           10           0                8*
                                                              Prediction of druggable genes
Performance measure                     Median [min,max] 1            Median [min,max] 1            N            W     Wc (two-tailed p = 0.05)2
                                        Normal                        Shuffled
Precision                               0.748 [0.72,0.763]            0.5 [0.451,0.556]             10           0                8*
Recall                                  0.782 [0.732,0.809]           0.492 [0.447,0.564]           10           0                8*
AUC                                     0.820 [0.801,0.835]           0.500 [0.43,0.546]            10           0                8*
1
  Of 10 datasets
2
  According to table of critical values for W in [6]
* Difference statistically significant


traits actually associated with morbidity and druggability                       contributing factor for the existence of shared common
were learned by our meta-classifier.                                             features between morbid and non-morbid genes could
   After confirmation that our meta-classifier trained on                        be the incompleteness of INHGI: Stumpf et al.[7], for
normal datasets was likely to learn the traits actually                          example, have estimated that the size of human interac-
associated with morbidity and druggability, we aimed to                          tome (only protein-protein interactions) is about
analyze its performance measures. As shown in Table 1,                           650,000 interactions. Since our network contains about
for the genome-wide prediction of morbid genes, our                              43,000 protein-protein interactions, we could envisage
meta-classifier achieved a median recall of 0.648 and a                          that the values of all network topological parameters
median precision of 0.658, i.e., it correctly recovered                          might change with the enlargement of network size and,
64.8% of known morbid genes with a precision of 65.8%.                           therefore, some of the network topological parameters-
Furthermore, the probability of a gene predicted as mor-                         related shared common features between morbid and
bid belongs to the set of known morbid genes is 71.2%                            non-morbid might disappear as a consequence. The
as indicated by the median AUC. For the genome-wide                              existence of shared common features between druggable
prediction of druggable genes, our meta-classifier                               and non-druggable genes also seems to affect the perfor-
achieved a median recall of 0.782 and a median preci-                            mance of our meta-classifier, but to a lesser extent: our
sion of 0.748, i.e, it correctly recovered 78.2% of known                        meta-classifier achieved reliables values for the median
druggable genes with a precision of 74.8% (Table 1).                             recall (0.782) and precision (0.748) for genome-wide
Furthermore, the probability of a gene predicted as                              prediction of druggable genes (Table 1).
druggable belongs to the set of known druggable genes                              Despite these limitations discussed above, our meta-
is 82.0% as indicated by the median AUC.                                         classifier trained on network topological features, tissue
   The moderate values for both median recall (0.648)                            expression profile and subcellular localization data
and median precision (0.662) for genome-wide predic-                             seems indeed to be a reliable predictor of morbid and
tion of morbid genes indicate that the level of noise in                         druggable genes on a genome-wide scale as shown by
the training data is high and likely associated with exis-                       Figures 1 and 2: the frequency distribution of known
tence of shared common features between morbid and                               morbid and known druggable genes per intervals of
non-morbid genes that induced our meta-classifier to                             morbidity and druggability scores—probabilities of clas-
yield a moderate performance in discriminating morbid                            sifying genes as morbid and druggable, respectively, as
from non-morbid genes. This could be partially due to                            output by the meta-classifier (see “Prediction of novel
the approach used to select non-morbid genes: since it                           morbid and druggable genes” and “Methods” for more
is impossible at present to compile a list of genes not                          details)—tend to increase as morbidity (Figure 1) and
known to cause any hereditary disease, we selected                               druggability (Figure 2) scores increase.
genes not known to be morbid, i.e., all genes in INHGI
except the known morbid genes, as non-morbid genes.                              Evaluation of individual features on classifier performance
Thus, some of these non-morbid genes may actually be                             We sought to verify the influence of individual features
existing unknown morbid genes sharing common char-                               on the meta-classifier performance. To achieve this goal,
acteristics with the existing known morbid genes. Other                          we first trained our meta-classifier on normal morbidity
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                  Page 4 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




 Figure 1 Frequency distribution of known morbid genes per intervals of morbidity scores Bars show the frequency distribution of known
 morbid genes (in percent) per 0.2 intervals of normal morbidity scores.The blue-shaded area represents the frequency distribution of known
 morbid genes (in percent) per intervals of shuffled morbidity scores.



and druggability datasets without one of the features,                  plasma membrane feature (W = 1 versus Wc = 8 for N =
which we call “without-one-feature” datasets as described               10 at p = 0.05). This result is in concert with the most
in “Methods” . We then compared the output AUC                          important cellular rule for druggability derived from the
values with those of meta-classifier trained on datasets                analysis of decision trees (see more details in “Methods”)
with all features by using the Wilcoxon signed-rank sta-                that we will show in the section“Cellular rules for gene
tistical test [6]. A difference is considered statistically sig-        morbidity and druggability”): if proteins are located in
nificant If the obtained W is lower than or equal to Wc                 plasma membrane, their encoding genes are likely to be
with a given N at the p = 0.05 level (see “Methods”).                   druggable. This rule is supported by Bakheet and Doig
Note that we use AUC instead of recall or precision to                  [8] that demonstrated that proteins encoded by drug-
compare the overall performances of meta-classifiers                    gable genes had more transmembrane helices than pro-
because it represents the meta-classifier performance                   teins encoded by non-druggable ones which suggests
across all combinations of recall and precision (see                    that proteins encoded by druggable genes are more
“Methods”). Table 2 shows that the median AUC of our                    likely to be found in plasma membrane.
meta-classifier trained on morbidity datasets without the
number of tissues in which the gene is expressed at least               Comparison with other methods
5 transcripts per million (tpm) (see “Methods” for details)             Regarding prediction of morbid genes, there have been
was statistically lower than the median AUC for normal                  several methods available for predicting morbid genes
morbidity datasets (W = 7 versus Wc = 8 for N = 10 at p                 [9-16]. However, our method can not be directly com-
= 0.05). So, the tissue expression profile seems to be an               pared to most of them since they have been constructed
important feature to distinguish morbids from non-mor-                  to predict only small sets of disease-specific candidate
bids genes.                                                             genes, such as ENDEAVOUR [13] and ToppGene [15],
   As shown in Table 3, for prediction of druggable                     while our method has been constructed for the genome-
genes, the overall performance (AUC) of our meta-clas-                  wide prediction of morbid genes. We can, however,
sifier was statistically lower following the removal of the             compare our method to PROSPECTR [9], CIPHER [14]
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                    Page 5 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




 Figure 2 Frequency distribution of known druggable genes per intervals of druggability scores Bars show the frequency distribution of
 known druggable genes (in percent) per 0.2 intervals of normal druggability scores.The blue-shaded area represents the frequency distribution
 of known druggable genes (in percent) per intervals of shuffled druggability scores


and that developed by Xu and Li [16]. Our method out-                    among all links to node i; 2N index, defined as the pro-
performs CIPHER (this method, for genome-wide pre-                       portion of the number of links to morbid genes among
diction, yields a precision of about 0.1; there is no value              all links to neighbors of node i; the average distance to
of recall reported) and is comparable to PROSPECTR                       morbid genes; and positive topological coefficient, a var-
that achieves a recall of 0.70, a precision of 0.62 and an               iant of the classical topological coefficient [17]. The
AUC of 0.70. Although PROSPECTR has a higher recall,                     apparent success of Xu and Li approach in predicting
we considered our method comparable to it as the pre-                    morbid genes mostly relies on the 2N index: when node
cision and AUC values of our method are higher than                      i is a morbid gene, 2N index is always higher than zero
those of PROSPECTR. Moreover, our performance mea-                       since at least one neighbor of node i’s neighbor—the
sures are medians of 10 runs of 10-cross-fold validation                 node i itself—is a morbid gene; if node i is a non-mor-
(see “Methods” for more details), while the performance                  bid gene, 2N index is higher than or equal to zero.
measures of PROSPECTR were obtained by only one                          Thus, this parameter induces a spurious correlation on
run of 10-cross-fold validation.                                         dataset that is captured by classifiers that, in turn,
  The method developed by Xu and Li is the only gen-                     achieve high performance measures. Therefore, the Xu
ome-wide prediction method that apparently outper-                       and Li method can be disregarded for comparison pur-
forms our method (this method achieves, for genome-                      poses and, accordingly, our approach, although showing
wide prediction, an average recall about 0.78 and an                     moderate recall and precision values, is currently, along
average precision about 0.77). Their method is also                      with PROSPECTR, the most accurate predictor of mor-
based on network topological parameters, but while we                    bid genes on a genome-wide scale.
trained our meta-classifier on various features, including                  Concerning the prediction of druggable genes, as for
12 network topological parameters (see “Methods” and                     prediction of morbid genes, we can compare our
Additional file 1), they trained their classifiers on only               method only with those developed to predict druggable
five network topological parameters: degree, defined as                  genes on a genome-wide scale. Therefore, to our knowl-
the number of links to node i; 1N index, defined as the                  edge, we can compare our methodology with that devel-
proportion of the number of links to morbid genes                        oped by Sugaya and Ikeda [18]. Using support vector
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                                       Page 6 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




Table 2 Statistical comparison of performances of classifiers trained on normal and without-one-feature morbidity
datasets
Missing feature 1                   Median AUC [min,max]2                 N                                       W                  Wc (two-tailed p = 0.05)3
ppi                                 0.715 [0.705,0.726]                   10                                      26                            8
metin                               0.714 [0.707,0.727]                   10                                      26                            8
metout                              0.713 [0.707,0.729]                   10                                      25                            8
regin                               0.714 [0.703,0.726]                   9                                       18                            6
regout                              0.716 [0.705,0.729]                   10                                      26                            10
c                                   0.713 [0.701,0.724]                   10                                      13                            8
identicalness                       0.711 [0.704,0.727]                   10                                      24                            8
cent                                0.714 [0.707,0.727]                   10                                      25                            8
inbet                               0.716 [0.708,0.731]                   10                                      25                            8
inbetppi                            0.714 [0.707,0.727]                   9                                       21                            6
inbetmet                            0.714 [0.707,0.728]                   9                                       21                            6
inbetreg                            0.715 [0.706,0.727]                   10                                      25                            8
numtissuesexp4                      0.709 [0.701,0.719]                   10                                      7                             8*
avegexptec5                         0.715 [0.704,0.727]                   10                                      27                            8
Unknown                             0.713 [0.701,0.725]                   10                                      18                            8
Cytoplasm                           0.715 [0.706,0.728]                   10                                      26                            8
Endoplasmic reticulum               0.716 [0.705,0.727]                   10                                      26                            8
Mitochondrion                       0.714 [0.706,0.728]                   10                                      24                            8
Nucleus                             0.715 [0.704,0.728]                   10                                      24                            8
Other localization                  0.714 [0.704,0.726]                   10                                      21                            8
Cellular component                  0.714 [0.705,0.727]                   9                                       21                            6
Extracellular space                 0.710 [0.7,0.723]                     10                                      14                            8
Golgi apparatus                     0.715 [0.706,0.728]                   10                                      26                            8
Median AUC [min,max] for normal datasets: 0.716 [0.706,0.729]
1
  See “Methods” and Additional file 1 for a description of features
2
  Of 10 datasets
3
  According to table of critical values for W in [6]
4
  The number of tissues (out of 32) in which the gene is expressed at least 5 transcripts per million (tpm) according to Reverter et al. [33]
5
  The average expression in tpm among all the tissues in which the gene is expressed according to Reverter et al. [33]
* Difference statistically significant


machines trained on 69 different features covering struc-                            test the significance of normal scores. For this purpose,
tural, drug and chemical, and functional information on                              we used the Wilcoxon signed-rank statistical test as
protein-protein interactions, Sugaya and Ikeda classifiers                           described in “Methods”.
achieved an average recall of 75%, an average precision                                 Table 4 shows genes not known to be morbid with the
of 70% and an average AUC of 72%, performance mea-                                   10 highest morbidity scores (see Additional file 2 for the
sures comparable to those obtained by our meta-                                      normal and shuffled morbidity scores of all genes in
classifier.                                                                          INHGI). All these scores are significantly higher than
                                                                                     the shuffled scores (W ≤ W c with N = 10 at the p =
Prediction of novel morbid and druggable genes                                       0.05 level; see “Methods” and [6]). With the purpose of
Since the morbidity and druggability of most of genes in                             investigating whether the assigned scores resemble the
INHGI are unknown—only ≈ 14% and ≈ 3% are known                                      potential morbidities of these genes, we mined the
to be morbid and druggable, respectively—we applied                                  Human Genome Epidemiology Network (HuGENet)
our trained meta-classifier to determine the morbidity                               database [19] for articles clearly stating that such genes
and druggability statuses of these genes. Instead of sim-                            may be associated with some disease, which we call as
ply predicting genes as morbid or druggable, we decided                              “morbidity evidences”. According to this approach, we
to assign a “morbidity score” and a “druggability score”                             found that 10 of 11 (≈ 90%) genes with the 10 highest
(see “Methods”) to each gene since we understand that                                morbidity scores are considered to be associated with
there is no gene that is absolutely non-morbid or non-                               some disease (Table 4). This shows that our meta-classi-
druggable. We also assigned to each gene a “shuffled                                 fier is quite capable of assigning high morbidity scores
morbidity score” and a “shuffled druggability score” to                              to genes potentially morbid.
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                  Page 7 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




Table 3 Statistical comparison of performances of                               assigning high druggability scores to genes potentially
classifiers trained on normal and without-one-feature                           druggable. Among these candidates, five (PLAU, CD8A,
druggability datasets                                                           CD19, ITGAM and IL6) are known morbid genes and
Missing feature 1     Median AUC              N    W       Wc (two-tailed       two (THBS1 and TIMP2) are within the list of genes with
                      [min,max]2                            p = 0.05)3          the 10 highest morbidity scores. About the known mor-
ppi                   0.819 [0.798,0.835]     10 27               8             bid genes with druggability evidence—PLAU, CD19,
metin                 0.817 [0.803,0.834]     10 26               8             ITGAM and IL6—, it is interesting to note that the
metout                0.817 [0.801,0.832]     9    20             6             druggabilities assigned to these genes by our classifier are
regin                 0.818 [0.799,0.83]      9    18             6             not related to the diseases caused by their corresponding
regout                0.818 [0.801,0.833]     10 26               8             mutated versions. The gene PLAU is a susceptibility gene
c                     0.821 [0.799,0.836]     10 21               8             for late-onset Alzheimer disease according to the Online
identicalness         0.819 [0.8,0.836]       10 27               8             Mendelian Inheritance in Man (OMIM) database [20]
cent                  0.814 [0.797,0.832]     10 18               8             (MIM # 191840), but the protein encoded by this gene
inbet                 0.821 [0.804,0.837]     10 25               8             seems to be a good candidate target for treatment of can-
inbetppi              0.819 [0.803,0.833]     10 25               8             cer in combination with conventional therapeutics such
inbetmet              0.82 [0.791,0.833]      10 26               8             as chemotherapy or radiation [21]. Similarly, mutations in
inbetreg              0.818 [0.802,0.83]      9    19             6             the gene CD19 cause antibody deficiency that increases
numtissuesexp4        0.806 [0.795,0.832]     9    11             6             susceptibility to infection ([22] (MIM #107265), but its
avegexptec5           0.814 [0.799,0.835]     10 23               8             encoded protein has proven to be a promise as a novel
Unknown               0.816 [0.796,0.832]     9 12                6             and well-tolerated therapy in B-cell non-Hodgkin’s lym-
Cytoplasm             0.814 [0.794,0.834]     10 20               8             phoma [23]. Regarding ITGAM, while Yang et al.[24]
Endoplasmic           0.820 [0.799,0.834]     10 27               8             have confirmed the association of the this gene with dis-
reticulum
                                                                                ease susceptibility and renal nephritis of systemic lupus
Mitochondrion         0.820 [0.796,0.831]     9    22             6
                                                                                erythematosus (MIM # 609939), Romano et al.[25], on
Nucleus               0.816 [0.793,0.831]     10 20               8
                                                                                the other hand, have suggested that the protein encoded
Other localization    0.821 [0.802,0.837]     9    20             6
                                                                                by ITGAM is a potential target of the femtomolar-acting
Cellular              0.82 [0.801,0.835]      10 25               8
component                                                                       eight-amino-acid peptide for protection against the dele-
Extracellular space   0.817 [0.8,0.837]       10 26               8             terious effects of closed head injury in mice. Finally,
Golgi apparatus       0.812 [0.8,0.834]       10 24               8             according to OMIM database (MIM # 147620), the gene
Plasma membrane       0.781 [0.762,0.816]     10 1               8*             IL6 mediates growth failure in Crohn disease [26], but we
Median AUC [min,max] for normal datasets : 0.820 [0.801,0.835]
                                                                                found that its encoded protein is a promising target for
                                                                                therapy of several chronic inflammatory and autoimmune
1
  See “Methods” and Additional file 1 for a description of features
2
  Of 10 datasets
                                                                                diseases as well as in cancer [27]. These findings show
3
  According to table of critical values for W in [6]                            that our classifier, besides discovering new druggable
4
  The number of tissues (out of 32) in which the gene is expressed at least 5   genes, can also reveal unexpectedly roles for known mor-
transcripts per million (tpm) according to Reverter et al. [33]                 bid genes in the modulation of diseases caused by other
5
  The average expression in tpm among all the tissues in which the gene is
expressed according to Reverter et al. [33]
                                                                                seemingly unrelated genes.
* Difference statistically significant                                             Two potential morbid genes, THBS1 and TIMP2, rein-
                                                                                force the fact that our meta-classifier is able to reveal
                                                                                unexpectedly roles for morbid genes in the modulation
  Table 5 shows genes not known to be druggable with                            of diseases caused by other seemingly unrelated genes.
the 10 highest druggability scores (see Additional file 2                       Mutations in the gene THBS1 have been suggested to
for the normal and shuffled druggability scores of all                          play a role in atherosclerosis and thrombosis [28], but
genes in INHGI). All these scores are significantly higher                      its encoded protein may be considered a promising ther-
than the shuffled scores (W ≤ Wc with N = 10 at the p =                         apeutic target for diabetic nephropathy [29]; alterations
0.05 level; see “Methods” and [6]). With the purpose of                         in TIMP2 has been demonstrated to be one of the
investigating whether the assigned scores resemble the                          causes of chronic obstructive pulmonary disease [30],
potential druggabilities of these genes, we mined the lit-                      but targeting its encoded protein may be a therapeutic
erature for articles clearly stating that such genes may be                     intervention against connective amino acid tissue degra-
drug target candidates, which we call as “druggability evi-                     dation [30].
dences”. According to this approach, we found that 8 of
11 (≈ 73%) genes with the 10 highest druggability scores                        Cellular rules for gene morbidity and druggability
are considered to be drug target candidates (Table 5).                          Beyond the prediction capability, machine learning tech-
This shows that our meta-classifier is quite capable of                         niques can be used for knowledge acquisition in order to
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                                        Page 8 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




Table 4 List of the human genes in the INHGI with the 10 highest morbidity scores
Gene                  Morbidity score                (Median [min,max])1               N                 W     Wc2 (two-tailed p = 0.05)     Morbidity evidence3
                   Normal                           Shuffled
TFRC               0.880 [0.576,0.939]              0.568 [0.447,0.678]                10                1                   8*              5941956
ITGA5              0.875 [0.635,0.916]              0.491 [0.377,0.631]                10                0                   8*              No evidence
LTF                0.868 [0.803,0.913]              0.509 [0.356,0.642]                10                0                   8*              19258923
SFTPD              0.866 [0.618,0.923]              0.565 [0.458,0.682]                10                2                   8*              19590686
THBS1              0.865 [0.831,0.918]              0.511 [0.354,0.566]                10                0                   8*              18178577
TIMP2              0.860 [0.603,0.92]               0.574 [0.388,0.609]                10                0                   8*              19933216
TGFB2              0.857 [0.565,0.918]              0.526 [0.407,0.707]                10                3                   8*              19258923
CGA                0.856 [0.62,0.916]               0.535 [0.283,0.656]                10                0                   8*              19730683
SPP1               0.856 [0.577,0.887]              0.564 [0.34,0.696]                 10                0                   8*              15868370
FLT1               0.854 [0.61,0.931]               0.527 [0.424,0.715]                10                3                   8*              19741061
NOL3               0.850 [0.647,0.875]              0.576 [0.31,0.651]                 10                1                   8*              19773279
1
  Of 10 scores
2
  According to table of critical values for W in [6]
3
  Pudmed IDs of most recent article(s) clearly stating a gene-disease association
* Difference statistically significant



describe patterns in datasets. The machine learning algo-                             Therefore, in order to discover the rules for gene mor-
rithms most used for knowledge acquisition are those                                bidity and druggability, we analyzed decision trees gen-
that generate decision trees. Decision trees are decision                           erated by training the J48 algorithm, a WEKA’s
support tools inferred from the training data that use a                            implementation of the C4.5 algorithm [32] (for more
graph of conditions and their possible consequences. The                            details, see “Methods”), on the normal morbidity and
structure of a decision tree consists of a root node repre-                         druggability datasets containing all network topological
senting the most important condition for discriminating                             features, tissue expression profiles and subcellular locali-
classes, internal nodes representing additional conditions                          zation as training data. The decision trees in Figures 3
for class discrimination under the main condition, and                              and 4 are the best representative tree among the 10 gen-
leaf nodes representing the final classification. So, one                           erated decision trees for morbidity (Figure 3) and the 10
can learn the conditions for classifying instances in a                             generated decision trees for druggability (Figure 4).
given class by following the path from the root node to                               From the best representative decision tree for morbid-
the leaf node [31].                                                                 ity, we were able to devise some general rules for


Table 5 List of the human genes in the INHGI with the 10 highest druggability scores
Gene                Druggability score              (Median [min,max])1               N              W       Wc2 (two-tailed p = 0.05)     Druggability evidence3
                    Normal                          Shuffled
HLA-F               0.887[0.803,0.915]              0.530[0.427,0.584]                10             0                  8*                 No evidence
PLAU4               0.886[0.808,0.907]              0.561[0.387,0.675]                10             0                  8*                 19301652
CD8A4               0.885[0.871,0.902]              0.56[0.37,0.664]                  10             0                  8*                 No evidence
CD194               0.880[0.751,0.907]              0.562[0.38,0.628]                 10             0                  8*                 19509168
ITGAM4              0.878[0.614,0.887]              0.534[0.36,0.656]                 10             1                  8*                 11931348
THBS15              0.875[0.53,0.9]                 0.532[0.293,0.592]                10             0                  8*                 17878288
ITGAX               0.873[0.784,0.897]              0.539[0.422,0.691]                10             0                  8*                 No evidence
CXCR5               0.871[0.755,0.895]              0.537[0.49,0.59]                  10             0                  8*                 17652619
EBI3                0.871[0.801,0.888]              0.529[0.391,0.626]                10             0                  8*                 19556516
IL64                0.87[0.766,0.893]               0.591[0.361,0.643]                10             0                  8*                 17465721
TIMP25              0.869[0.645,0.916]              0.584[0.34,0.701]                 10             0                  8*                 10985804
1
  Of 10 scores
2
  According to table of critical values for W in [6]
3
  Pudmed IDs of most recent articles clearly stating that such genes may be drug target candidates
4
  Morbid genes according to Morbid Map [46]
5
  Genes among those with 10 highest morbidity scores (Table 4)
* Difference statistically significant
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                       Page 9 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




                                                                                                                      
                                                                                                     


                                                                                  
                                                                             
                                                                                                                               


                                                                                              
                                                            




                                                                               
                                                           
                                 




                                                     
                                                                     



                                                                        
                                                                        

 Figure 3 Decision tree generated by training the J48 algorithm on the normal morbidity datasets This decision tree was generated by
 training the J48 algorithm on the normal morbidity datasets (see “Methods”). The uppermost ellipse is the node root of tree that represents the
 most important condition for discriminating morbid genes from non-morbid genes. In this case, such condition is the number of transcription
 factors regulating the gene (regin). The remaining ellipses are internal nodes that represent additional conditions for considering a gene as
 morbid or non-morbid. In the left branch of tree, such conditions are a central position in a metabolic pathway (inbetmet), the extracellular or
 plasma membrane localization of respective encoded proteins and tendency of encoded proteins to form clusters with others (c). The rectangles
 depict genes that, under certain conditions (represented by the root node and internal nodes), are respectively and predominantly classified as
 morbid (True) and non-morbid (Unknown). In the round brackets inside rectangles, the number before the slash indicates the total number of
 genes that are actually morbid or non-morbid and the number after the slash indicates how many genes were incorrectly predicted.



morbidity in human. As we can observe in Figure 3, the                       genes, since a high level of transcriptional regulation is
root node of decision tree is the number of transcription                    needed in this case.
factors that regulate a given gene (regin). So, this attri-                    Walking the path from root node to first and second
bute can be considered the most important feature,                           leaf nodes through the left branch (Figure 4), we found
among those used to train the J48 algorithm, for discri-                     the following rule for morbidity: if genes are regulated
minating a morbid from a non-morbid gene. To rein-                           by one transcription factor and their encoded proteins
force this, we found, by walking the path from root                          are either centrally located in metabolic pathways (inbet-
node to first leaf node through the right branch, the fol-                   met is the betweenness centrality via metabolic interac-
lowing rule for morbidity: if genes are regulated by                         tions; see “Methods” and Additional file 1) or play a role
more than one transcription factor, they are likely to be                    in the extracellular region, genes are likely to be morbid.
morbid (Figure 3). The study by Reverter et al.[33] sup-                     This rule is supported by Jimenez-Sanchez and collea-
ports this rule as they showed that morbid genes are                         gues [34] that showed that morbid genes are more likely
more likely to show tissue specific expression than non-                     to be enzymes than non-morbid ones and by Winter et
morbid ones. Genes whose expression is tissue specific                       al. [35] that demonstrated that ≈ 40% of proteins
tend to be regulated by more transcription factors than                      encoded by morbid genes are predicted to be secreted.
those that are ubiquitously expressed, e.g. housekeeping                     Furthermore, if proteins are neither centrally located in
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                      Page 10 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




                                                                                                         


                                                                          
                                                                      
                                                                                                                             

                                                         
                                                                                             



                                                     
                                                                       
 Figure 4 Decision tree generated by training the J48 algorithm on the normal druggability datasets This decision tree was generated by
 training the J48 algorithm on the normal druggability datasets (see “Methods”). The uppermost ellipse is the node root of tree that represents
 the most important condition for discriminating druggable genes from non-druggable genes. In this case, such condition is the plasma
 membrane localization of encoded proteins. The remaining ellipses are internal nodes that represent additional conditions for considering a
 gene as druggable or non-druggable. In the left branch of tree, such conditions are a central position in a transcriptional regulatory circuitry
 (inbetreg) and being an enzyme (metin). The rectangles depict genes that, under certain conditions (represented by the root node and internal
 nodes), are respectively and predominantly classified as druggable (True) and non-druggable (Unknown). In the round brackets inside
 rectangles, the number before the slash indicates the total number of genes that are actually druggable or non-druggable and the number after
 the slash indicates how many genes were incorrectly predicted.


metabolic pathways nor play a role in the extracellular                     encoded by druggable genes are more likely to be found
region but are located in plasma membrane and tend to                       in plasma membrane. Walking the path from root node
form clusters with other proteins (recall that c is the                     to first and second leaf nodes through the left branch
clustering coefficient, a network feature the measures                      (Figure 4), we found the following rule for druggability:
the local group cohesiveness; see “Methods” and Addi-                       if proteins are not located in plasma membrane but are
tional file 1), their encoding genes are likely to be mor-                  either centrally located in a transcriptional regulatory
bid. For this rule, we could not find any article                           circuitry (inbetreg is the betweenness centrality via tran-
supporting it. Therefore, the plasma membrane localiza-                     scriptional regulation interactions; see “Methods” and
tion of proteins encoded by morbid genes as well as the                     Additional file 1) or are enzymes (metin is the number
tendency of these proteins to form clusters with other                      of metabolites catalyzed by a given enzyme; see Addi-
proteins are issues to be examined.                                         tional file 1), their encoding genes are likely to be drug-
  From the best representative decision tree for drugg-                     gable. This rule is partially supported by Bakheet and
ability, we were able to devise some general rules for                      Doig [8] as they showed that druggable proteins are
druggability in human. As we can observe in Figure 4,                       more likely to be enzymes than non-morbid ones. In
the root node of decision tree is the plasma membrane                       respect to central position in a transcriptional regulatory
localization of proteins. So, this attribute can be consid-                 circuitry, this is an issue that remains to be elucidated.
ered the most important feature, among those used to
train the J48 algorithm, for discriminating a druggable                     Conclusions
from a non-druggable gene. To reinforce this, we found,                     The identification of morbid and druggable genes has
by walking the path from root node to first leaf node                       largely been an experimental effort mostly performed by
through the right branch, the following rule for drugg-                     time-consuming experiments. In an effort to accelerate
ability: if proteins are located in plasma membrane, their                  the pace of discovery of such genes, we designed a
encoding genes are likely to be druggable (Figure 4).                       machine learning-based computational approach that
This rule is supported by Bakheet and Doig [8] that                         relies on network topological features, tissue expression
demonstrated that proteins encoded by druggable genes                       profile and subcellular localization information for pre-
had more transmembrane helices than proteins encoded                        dicting morbid and druggable genes in human on a gen-
by non-druggable ones which suggests that proteins                          ome-wide scale.
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                Page 11 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




  We could demonstrate that our method is able to             druggable genes, we first constructed an integrated net-
reliable predict morbid and druggable genes on a gen-         work of human gene interactions (INHGI) based on
ome-wide scale as demonstrated by (i) the moderate to         assumption that two genes, g 1 and g 2 , coding respec-
high performance measures achieved by the meta-classi-        tively for proteins p1 and p2, are interacting genes if (i)
fiers (Table 1), (ii) the observation that the designed       p1 and p2 interact physically (protein physical interac-
meta-classifiers learned traits actually related to morbid-   tion), (ii) the transcription factor p1 directly regulates
ity and druggability instead of traits associated with any    the transcription of gene g2, i.e., p1 binds to the promo-
random sets of genes (Table 1) and (iii) the fact that        ter region of g2 (transcriptional regulation interaction),
known morbid and druggable genes tend to have high            or (iii) the enzymes p1 and p2 share metabolites, i.e., a
morbidity and druggability scores, respectively (Figures      product generated by a reaction catalyzed by enzyme p1
1 and 2). Furthermore, in comparison with other avail-        is used as reactant by a reaction catalyzed by enzyme p2
able genome-wide prediction methods, the performance          (metabolic interaction). Experimentally verified human
of our method proved to be equal or superior . We             protein physical interactions data were obtained from
could also devise some cellular rules for gene morbidity      the following databases: the Biological General Reposi-
and druggability using all network topological features,      tory for Interaction Datasets (BioGRID) database
tissue expression profile and subcellular localization        (release 2.0.47; [36]), the Database of Interacting Pro-
information as learning attributes for generation of deci-    teins (DIP; release Hsapi20081014; [37]), the Human
sion trees (see details in section “Cellular rules for gene   Protein Reference Database (HPRD; release 7; [1]),
morbidity and druggability”). We discovered that num-         IntAct (release 91; [38]), the Molecular Interactions
ber of regulating transcription factors, the central posi-    Database (MINT; October 2008 release; [39]) and The
tion in metabolic pathways, the localization of their         Munich Information Center for Protein Sequences
encoded proteins in extracellular region and plasma           (MIPS) Mammalian Protein Interaction Database
membrane and tendency to form clusters with other             (MPPI; downloaded in December 2008; [40]. Experimen-
proteins are important factors determining gene mor-          tally verified human transcriptional regulation interac-
bidity. In respect to druggability, the important factors     tions were obtained from the Transcriptional Regulatory
determining druggability are plasma membrane localiza-        Element Database (TRED; [41]).
tion, a central position in a transcriptional regulatory        Experimentally verified human metabolic interactions
circuitry and being an enzyme. The fact that almost all       were extracted from the human metabolic model
discovered rules are supported by some additional evi-        Recon 1 [42] by a code implemented in Mathematica®
dences solidifies decision trees as useful tools for          7.0 (Wolfram Research, Inc.). We excluded those meta-
extracting knowledge from complex biological data.            bolic interactions generated by the so-called “currency
Albeit the good prediction performance and the ability        metabolites”, abundant molecular species present
to discover cellular rules for morbidity and druggability,    throughout the cell most of the time and, therefore,
our approach suffers from three limitations. First, it        unlikely to impose any constraints on the dynamics of
depends on existing Gene Ontology annotation and              metabolic reactions. Due to this feature of currency
interaction data which are likely to be enriched in           metabolites, the functionality of the network would be
small-scale experiments involving morbid and druggable        better represented without them [43]. We considered
genes. Second, the construction of an integrated net-         currency metabolites the eight most connected meta-
work of gene interactions requires a large amount of          bolites (ADP, ATP, H+, H2O, NADP+, NADPH, ortho-
experimental interaction data that are currently available    phosphate and pyrophosphate) in the original
only to a limited number of human genes—our INHGI,            metabolic model Recon 1.
for example, covers only ≈ 25% of already identified            The final INHGI is the result of integration of the
human genes. Third, the lack of negative examples to          protein physical, metabolic and transcriptional regula-
train the classifier forces us to consider all genes not      tion interactions datasets through genes common to
known to be morbid or druggable as de facto non-mor-          these datasets. Before performing the integration, we
bid and non-druggable genes. We expect, however, that         converted all human gene names to their GeneIDs—as
such limitations will be soon addressed as more sys-          provided by the Entrez Gene database [5]—to avoid the
tems-level data are generated.                                creation of false interactions due to gene name
                                                              ambiguity.
Methods                                                         For each gene g in INHGI, we computed 12 network
Generation of the set of training features                    topological features as listed in Additional file 1. Briefly,
Network topological features                                  degree centrality is defined as the number of links to
In order to compute the network topological features          node (in our case, gene). We considered each type of
used as training features for predicting morbid and           interaction as a distinct measure of degree as described
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                              Page 12 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




in Additional file 1. Clustering coefficient (c) of a node   profile of a given gene is (i) the number of tissues (out
(in our case, a gene) quantifies how close the node and      of 32) in which the gene is expressed at least 5 tran-
its neighbors are to being a clique, i.e., all nodes con-    scripts per million (tpm) and (ii) the average expression
nected to all nodes. For the INHGI, c is defined as the      in tpm among all the tissues in which the gene is
proportion of links between the genes within the neigh-      expressed [33].
borhood of g divided by the number of links that could
possibly exist between them. Betweenness centrality          Classifier design and evaluation
reflects the role played by a node (in our case, a gene)     Construction of training datasets
in the global network architecture and, for the INHGI,       For evaluating the performance of the chosen training
is defined as the fraction of shortest paths between gi      features–network topological features, subcellular locali-
and gj passing through g. We computed the betweenness        zation and tissue expression profile–in predicting mor-
centrality based on shortest paths via all types of inter-   bid and druggable genes, we constructed four different
action (inbet) as well as based on shortest paths via each   groups of balanced training datasets, i.e., datasets con-
type of interaction (inbetppi, inbetmet and inbetreg).       taining the same number of positive (in our case, mor-
Closeness centrality (cent) measures how close a node        bid or druggable genes) and negative (in our case, non-
(in our case, a gene) is to all others in the network and,   morbid or non-druggable genes) examples: (1) “normal
for the INHGI, is defined as the mean shortest path          morbidity datasets”, (2) “shuffled morbidity datasets”, (3)
between g and all other genes reachable from it. Identi-     “normal druggability datasets” and (4) “shuffled drugg-
calness is the number of genes with identical network        ability datasets”.
topological characteristics.                                    For the construction of the morbidity datasets, we first
  All these network topological features, except for the     gathered a list of “morbid genes”—genes whose muta-
betweenness centrality-related features, were calculated     tions cause hereditary diseases—from the morbid map
by a program written in a Mathematica® 7.0 notebook.         table in the Online Mendelian Inheritance in Man
The betweenness centrality-related features were calcu-      (OMIM) [46] and then mapped them to the INHGI.
lated by the Python package NetworkX 0.99 [44].              The final list of morbid genes used as positive examples
Subcellular localization of human genes                      to train our classifier is comprised by 1,412 morbid
We determined the subcellular localization of proteins       genes present in the INHGI. Regarding the negative
encoded by the genes in the INHGI by using the               examples, we considered as “non-morbid genes” the
QuickGO tool, a Gene Ontology (GO) browser asso-             remaining genes present in the INHGI; this was done
ciated with the integrated database resource for protein     since building a list of genes not known to be involved
families (InterProt) at the European Bioinformatics Insti-   in hereditary diseases is impossible currently. We ran-
tute [45]. We selected GO slim terms—subsets of GO           domly selected 10 different sets of 1,412 of these non-
terms consisting of a limited number of high-level GO        morbid genes and combine them with the list of morbid
terms that cover some or all of the content of GO—           genes to build 10 different training datasets which we
related to cellular components provided by QuickGO to        call “normal morbidity datasets”. From these normal
annotate genes in the INHGI. Genes were annotated to         morbidity datasets, we generate 10 different “shuffled
the following slim terms:“cytoplasm”, “endoplasmic reti-     morbidity datasets” by randomly shuffling the class
culum”, “mitochondrion”, “nucleus”, “extracellular           labels (morbid and non-morbid) among genes.
space”, “Golgi apparatus”, “plasma membrane” and “cel-          For the construction of the druggability dataset, we
lular component”. Genes annotated to other slim terms        first built a list of “druggable genes”—genes coding for
were reannotated to one of these terms or to a new           proteins whose modulation by small molecules elicits
term named “other localization” and genes with no GO         phenotypic effects—from the drug-target network con-
cellular component slim term annotation was annotated        structed by Yildirim and colleagues [47] and then
to the term “unknown”.                                       mapped them to the INHGI. The final list of druggable
Tissue expression profile of human genes                     genes used as positive examples to train our classifier is
We retrieved the tissue expression profiles of genes in      comprised by 257 druggable genes present in the
the INHGI from the study performed by Reverter and           INHGI. Regarding the negative examples, we considered
colleagues [33]. In their study, Reverter and colleagues     as “non-druggable genes” the remaining genes present
mined three large datasets comprising expression data        in the INHGI; this was done since, similar to non-mor-
obtained from massively parallel signature sequencing        bid genes, it is also impossible to construct a list of
across 32 tissues in order to classify genes as housekeep-   genes coding for proteins whose modulation by small
ing or tissue-specific genes and then relate this tissue     molecules do not elicits phenotypic effects. We ran-
specificity with gene interactions and disease states.       domly selected 10 different sets of 257 of these non-
According to Reverter and colleagues, tissue expression      druggable genes and combine them with the list of
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                      Page 13 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




druggable genes to build 10 different training datasets                               TP
which we call “normal druggability datasets”. From these              Precision =
                                                                                    TP + FP
normal druggability datasets, we generate 10 different
“shuffled druggability datasets” by randomly shuffling               FP denotes the amount of actual non-morbid or non-
the class labels (druggable and non-druggable) among              druggable genes incorrectly predicted as morbid or
genes. We also constructed 25 additional morbidity and            druggable, respectively.
25 additional druggability datasets lacking one of the 25            The AUC is a widely used summary measure of the
features used as training attributes. We call these data-         ROC curve–a plot of the true positive rate versus false
sets as “without-one-feature” datasets, where one can be          positive rate that indicates the probability of a true positive
replaced by the name of feature.                                  prediction as a function of the probability of a false posi-
Classifier design                                                 tive prediction for all possible threshold values [55]–and is
Using WEKA (Waikato Environment for Knowledge Ana-                equivalent to the probability that a randomly chosen nega-
lysis) software package, a collection of machine learning         tive example (in our case, a non-morbid or non-druggable
algorithms for data mining tasks [48], we designed the            gene) will have a smaller estimated probability of belong-
classifier used for predicting morbid and druggable genes         ing to the positive class than a randomly chosen positive
in the INHGI. This classifier is an ensemble of seven deci-       example (in our case, a morbid or druggable gene) [56].
sion tree algorithms using the meta-classifier “Vote”, a             We estimated the above-mentioned performance mea-
WEKA’s implementation of the voting algorithm that                sures by performing a 10-fold cross-validation test–
combines the output predictions of each classifier by dif-        using WEKA–on the 10 normal and 10 shuffled mor-
ferent rules [49]. We combined the classifiers by the aver-       bidity datasets and on the 10 normal and 10 shuffled
age rule, where the output predictions computed by the            druggability datasets constructed as described in the sec-
individual classifiers for each class are averaged and this       tion “Construction of training datasets”. During the 10-
average is used in its decision [49]. The classifiers compos-     fold cross-validation test process, each dataset is ran-
ing our model were: (1) REPtree [48], (2) random tree             domly partitioned into 10 subsets. Of the 10 subsets, a
[48], (3) random forest [50], (4) J48, a WEKA’s implemen-         single subset is retained as the validation data for testing
tation of the C4.5 decision tree [32], with minimum num-          the model, and the remaining 9 subsets are used as
ber of 32 instances per leaf, (5) best-first decision tree with   training data. The cross-validation process is then
minimum number of 32 instances at the terminal nodes              repeated 10 times, with each of the 10 subsets used
[51], (6) logistic model tree [52] and (7) alternating deci-      exactly once as the validation data. The 10 results from
sion tree with 25 boost iterations [53]. In addition, we          the folds are then averaged to produce a single estima-
applied the bootstrap aggregating (bagging) approach [54]         tion for each performance measure for each dataset. We
to each classifier. Parameters values for each classifier are     reported the performance measures estimated by the
provided in the Additional file 3.                                10-fold cross-validation as medians of the 10 datasets
Classifier evaluation                                             for each category (normal morbidity, shuffled morbidity,
We assessed the performance of our classifier by estimat-         normal morbidity and shuffled morbidity).
ing the following measures: recall, precision and area               The statistical comparisons of (i) the performance
under the curve (AUC) of the receiver operating charac-           measures estimated by our classifier trained on normal
teristic (ROC) curve. Recall is the proportion of actual          and shuffled datasets, (ii) the AUC values estimated by
morbid or druggable genes which are correctly predicted           our classifier trained on normal datasets and without-
as such against all actual morbid or druggable genes:             one-feature datasets, and (iii) the normal and shuffled
                                                                  morbidity and druggability scores for each gene in
                 TP                                               INHGI were performed by the Wilcoxon signed-rank
    Recall =
               TP + FN                                            test [6]. Following established conventions in the
                                                                  machine learning community, we used this test since it
  TP (true positive) denotes the amount of actual mor-
                                                                  makes minimal assumptions about the underlying distri-
bid or druggable genes correctly predicted as such and
                                                                  bution of performance measures used to evaluate classi-
FN (false negative) denotes the amount of actual morbid
                                                                  fiers [57]. The differences were statistically significant if
or druggable genes incorrectly predicted as non-morbid
                                                                  the obtained Wilcoxon’s test statistic value (W) was
or non-druggable, respectively.
                                                                  equal to or smaller than the critical Wilcoxon’s test sta-
  Precision is the proportion of actual morbid or drug-
                                                                  tistic value (Wc) for a given sample size (N) at the two-
gable genes which are correctly predicted as such
                                                                  tailed significance level of 0.05 (p = 0.05) according to
against all genes predicted as morbid or druggable:
                                                                  the table of critical values for the Wilcoxon test [6].
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                               Page 14 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




Prediction of novel morbid and druggable genes                                 pursued the biological interpretation of results and drafted the manuscript.
                                                                               NL conceived, designed and directed the project. All authors read and
The “normal morbidity scores” and the “normal drugg-                           approved the final manuscript.
ability scores” were generated by applying the models
constructed by training our meta-classifier on the nor-                        Published: 22 December 2010
mal datasets to the entire set of genes in INHGI where
                                                                               References
the class labels were removed. These scores are the                            1. Keshava Prasad TS, Goel R, Kandasamy K, Keerthikumar S, Kumar S,
probability values of classifying each gene as morbid or                           Mathivanan S, Telikicherla D, Raju R, Shafreen B, Venugopal A,
druggable as returned by the models. The final normal                              Balakrishnan L, Marimuthu A, Banerjee S, Somanathan DS, Sebastian A,
                                                                                   Rani S, Ray S, Harrys Kishore CJ, Kanth S, Ahmed M, Kashyap MK,
morbidity and druggability scores are median scores of                             Mohmood R, Ramachandra YL, Krishna V, Rahiman BA, Mohan S,
10 scores. We also obtained “shuffled morbidity scores”                            Ranganathan P, Ramabadran S, Chaerkady R, Pandey A: Human Protein
and “shuffled druggability scores” that were generated                             Reference Database–2009 update. Nucleic Acids Res 2009, 37(Database
                                                                                   issue):D767-72.
by models trained on the shuffled datasets.                                    2. Lindsay MA: Target discovery. Nat Rev Drug Discov 2003, 2(10):831-8.
                                                                               3. da Silva JPM, Acencio ML, Mombachb JCM, Vieirac R, da Silva J, Lemke N,
Determination of rules for gene morbidity and                                      Sinigagliac M: In silico network topology-based prediction of gene
                                                                                   essentiality. Physica A 2008, 387:1049-1055.
druggability
                                                                               4. Acencio ML, Lemke N: Towards the prediction of essential genes by
The determination of rules for gene morbidity and                                  integration of network topology, cellular localization and biological
druggability was performed by analyzing the best repre-                            process information. BMC Bioinformatics 2009, 10:290.
                                                                               5. Maglott D, Ostell J, Pruitt KD, Tatusova T: Entrez Gene: gene-centered
sentative decision tree for each category among the 10                             information at NCBI. Nucleic Acids Res 2007, 35:D26-D31.
decision trees generated through the training of J48                           6. Wilcoxon F: Probability tables for individual comparisons by ranking
algorithm [32] on the 10 normal morbidity and 10 nor-                              methods. Biometrics 1947, 3(3):119-22.
                                                                               7. Stumpf MPH, Thorne T, de Silva E, Stewart R, An HJ, Lappe M, Wiuf C:
mal druggability datasets. The parameters values for                               Estimating the size of the human interactome. Proc Natl Acad Sci U S A
producing decision trees by J48 algorithm training are                             2008, 105(19):6959-64.
provided in the Additional file 3.                                             8. Bakheet TM, Doig AJ: Properties and identification of human protein
                                                                                   drug targets. Bioinformatics 2009, 25(4):451-7.
                                                                               9. Adie EA, Adams RR, Evans KL, Porteous DJ, Pickard BS: Speeding disease
Additional material                                                                gene discovery by sequence based candidate prioritization. BMC
                                                                                   Bioinformatics 2005, 6:55.
                                                                               10. Perez-Iratxeta C, Bork P, Andrade MA: Association of genes to genetically
 Additional file 1: Network topological features Description: This file
                                                                                   inherited diseases using data mining. Nat Genet 2002, 31(3):316-9.
 includes a table showing the functions and descriptions of the 12
                                                                               11. Turner FS, Clutterbuck DR, Semple CAM: POCUS: mining genomic
 network topological features used as learning attributes for training the
                                                                                   sequence annotation to predict disease genes. Genome Biol 2003, 4(11):
 classifier algorithm
                                                                                   R75.
 Additional file 2: Morbidity and druggability scores of genes in              12. Van Driel MA, Cuelenaere K, Kemmeren PPCW, Leunissen JAM, Brunner HG:
 INHGI Description: Tab-limited text file containing all genes (Entrez             A new web-based data mining tool for the identification of candidate
 GeneIDs) in the INHGI with their morbidity and druggability scores.               genes for human genetic disorders. Eur J Hum Genet 2003, 11:57-63.
 Additional file 3: Parameters used to train the meta-classifier and           13. Aerts S, Lambrechts D, Maity S, Van Loo P, Coessens B, De Smet F,
 J48 Description: File containing all parameters values used to train the          Tranchevent LC, De-Moor B, Marynen P, Hassan B, Carmeliet P, Moreau Y:
 meta-classifier for prediction of morbid and druggable genes and all              Gene prioritization through genomic data fusion. Nat Biotechnol 2006,
 parameters values used to train the J48 algorithm to generate decision            24(5):537-44.
 trees for discovery of cellular rules for morbidity and druggability.         14. Wu X, Jiang R, Zhang MQ, Li S: Network-based global inference of human
                                                                                   disease genes. Mol Syst Biol 2008, 4:189.
                                                                               15. Chen J, Bardes EE, Aronow BJ, Jegga AG: ToppGene Suite for gene list
                                                                                   enrichment analysis and candidate gene prioritization. Nucleic Acids Res
                                                                                   2009, 37(Web Server issue):W305-11.
Competing interests statement                                                  16. Xu J, Li Y: Discovering disease-genes by topological features in human
The authors declare that they have no competing interests.                         protein-protein interaction network. Bioinformatics 2006, 22(22):2800-5.
                                                                               17. Goldberg DS, Roth FP: Assessing experimentally derived interactions in a
Acknowledgments                                                                    small world. Proc Natl Acad Sci U S A 2003, 100(8):4372-6.
The authors would like to thank FAPESP (The State of Sao Paulo Research        18. Sugaya N, Ikeda K: Assessing the druggability of protein-protein
Foundation) for the financial support through the FAPESP research grants           interactions by a supervised machine-learning method. BMC
2007/02827-9, 2007/01213-7 and 2007/08466-8. This research was supported           Bioinformatics 2009, 10:263.
by resources supplied by the Center for Scientific Computing (NCC/             19. Lin BK, Clyne M, Walsh M, Gomez O, Yu W, Gwinn M, Khoury MJ: Tracking
GridUNESP) of the Univ Estadual Paulista (UNESP).                                  the epidemiology of human genes in the literature: the HuGE Published
This article has been published as part of BMC Genomics Volume 11                  Literature database. Am J Epidemiol 2006, 164:1-4.
Supplement 5, 2010: Proceedings of the 5th International Conference of the     20. Finckh U, van Hadeln K, Müller-Thomsen T, Alberici A, Binetti G, Hock C,
Brazilian Association for Bioinformatics and Computational Biology. The full       Nitsch RM, Stoppe G, Reiss J, Gal A: Association of late-onset Alzheimer
contents of the supplement are available online at http://www.                     disease with a genotype of PLAU, the gene encoding urokinase-type
biomedcentral.com/1471-2164/11?issue=S5.                                           plasminogen activator on chromosome 10q22.2. Neurogenetics 2003,
                                                                                   4(4):213-7.
Authors contributions                                                          21. Gondi CS, Rao JS: Therapeutic potential of siRNA-mediated targeting of
PRC obtained the tissue expression profile and gene ontology data, analyzed        urokinase plasminogen activator, its receptor, and matrix
the meta-classifiers’ performances, implemented the program for calculation        metalloproteinases. Methods Mol Biol 2009, 487:267-81.
of network topological features and drafted the manuscript. MLA obtained       22. van Zelm MC, Reisli I, van der Burg M, Castaño D, van Noesel CJM, van
all interaction data, constructed the network, designed the meta-classifier,       Tol MJD, Woellner C, Grimbacher B, Patiño PJ, van Dongen JJM, Franco JL:
Costa et al. BMC Genomics 2010, 11(Suppl 5):S9                                                                                                      Page 15 of 15
http://www.biomedcentral.com/1471-2164/11/S5/S9




      An antibody-deficiency syndrome due to mutations in the CD19 gene. N          43. Huss M, Holme P: Currency and commodity metabolites: their
      Engl J Med 2006, 354(18):1901-12.                                                 identification and relation to the modularity of metabolic networks. IET
23.   Al-Katib AM, Aboukameel A, Mohammad R, Bissery MC, Zuany-Amorim C:                Syst Biol 2007, 1(5):280-285.
      Superior antitumor activity of SAR3419 to rituximab in xenograft models       44. NetworkX package. [https://networkx.lanl.gov].
      for non-Hodgkin’s lymphoma. Clin Cancer Res 2009, 15(12):4038-45.             45. Binns D, Dimmer E, Huntley R, Barrell D, O’Donovan C, Apweiler R:
24.   Yang W, Zhao M, Hirankarn N, Lau CS, Mok CC, Chan TM, Wong RWS,                   QuickGO: a web-based tool for Gene Ontology searching. Bioinformatics
      Lee KW, Mok MY, Wong SN, Avihingsanon Y, Lin IO, Lee TL, Ho MHK,                  2009, 25(22):3045-6.
      Lee PPW, Wong WHS, Sham PC, Lau YL: ITGAM is associated with disease          46. McKusick VA: Mendelian Inheritance in Man and its online version,
      susceptibility and renal nephritis of systemic lupus erythematosus in             OMIM. Am J Hum Genet 2007, 80(4):588-604.
      Hong Kong Chinese and Thai. Hum Mol Genet 2009, 18(11):2063-70.               47. Yildirim MA, Goh KI, Cusick ME, Barabási AL, Vidal M: Drug-target network.
25.   Romano J, Beni-Adani L, Nissenbaum OL, Brenneman DE, Shohami E,                   Nat Biotechnol 2007, 25(10):1119-26.
      Gozes I: A single administration of the peptide NAP induces long-term         48. Witten IH, Frank E: Data Mining: Practical Machine Learning Tools and
      protective changes against the consequences of head injury: gene Atlas            Techniques with Java Implementations. San Francisco: Morgan Kaufmann;
      array analysis. J Mol Neurosci 2002, 18(1-2):37-45.                               2000.
26.   Sawczenko A, Azooz O, Paraszczuk J, Idestrom M, Croft NM, Savage MO,          49. Kittler J, Hatef M, Duin RP, Matas J: On Combining Classifiers. IEEE Trans
      Ballinger AB, Sanderson IR: Intestinal inflammation-induced growth                Pattern Anal Mach Intell. 1998, 20(3):226-239.
      retardation acts through IL-6 in rats and depends on the -174 IL-6 G/C        50. Breiman L: Random forests. Mach Learn 2001, 45:5-32.
      polymorphism in children. Proc Natl Acad Sci U S A 2005, 102(37):13260-5.     51. Shi H: Best-first Decision Tree Learning. Master Thesis The University of
27.   Rose-John S, Waetzig GH, Scheller J, GrÖtzinger J, Seegert D: The IL-6/sIL-       Waikato; 2007.
      6R complex as a novel target for therapeutic approaches. Expert Opin          52. Landwehr N, Hall M, Frank E: Logistic Model Trees. Mach Learn 2005, 95(1-
      Ther Targets 2007, 11(5):613-24.                                                  2):161-205.
28.   Koch W, Hoppmann P, de Waha A, SchÖmig A, Kastrati A: Polymorphisms           53. Freund Y, Mason L: The alternating decision tree learning algorithm.
      in thrombospondin genes and myocardial infarction: a case-control                 Proceedings of the Sixteenth International Conference on Machine Learning
      study and a meta-analysis of available evidence. Hum Mol Genet 2008,              San Francisco: Morgan Kaufmann; 1999, 124-133.
      17(8):1120-6.                                                                 54. Breiman L: Bagging predictors. Mach Learn 1996, 24(2):123.
29.   Daniel C, Schaub K, Amann K, Lawler J, Hugo C: Thrombospondin-1 is an         55. Huang J, Ling CX: Using AUC and Accuracy in Evaluating Learning
      endogenous activator of TGF-beta in experimental diabetic nephropathy             Algorithms. IEEE Trans. on Knowl. and Data Eng 2005, 17(3):299-310.
      in vivo. Diabetes 2007, 56(12):2982-9.                                        56. Hand DJ, Till RJ: A Simple Generalisation of the Area Under the ROC
30.   Castaldi PJ, Cho MH, Cohn M, Langerman F, Moran S, Tarragona N,                   Curve for Multiple Class Classification Problems. Mach. Learn 2001,
      Moukhachen H, Venugopal R, Hasimja D, Kao E, Wallace B, Hersh CP,                 45(2):171-186.
      Bagade S, Bertram L, Silverman EK, Trikalinos TA: The COPD genetic            57. Demšar J: Statistical Comparisons of Classifiers over Multiple Data Sets. J.
      association compendium: a comprehensive online database of COPD                   Mach. Learn. Res. 2006, 7:1-30.
      genetic associations. Hum Mol Genet 2010, 19(3):526-34.
31.   Kingsford C, Salzberg SL: What are decision trees? Nat Biotechnol 2008,        doi:10.1186/1471-2164-11-S5-S9
      26(9):1011-1013.                                                               Cite this article as: Costa et al.: A machine learning approach for
32.   Quinlan JR: C4.5: programs for machine learning. San Francisco: Morgan         genome-wide prediction of morbid and druggable human genes based
      Kaufmann; 1993.                                                                on systems-level data. BMC Genomics 2010 11(Suppl 5):S9.
33.   Reverter A, Ingham A, Dalrymple B: Mining tissue specificity, gene
      connectivity and disease association to reveal a set of genes that
      modify the action of disease causing genes. BioData Min. 2008, 1:8.
34.   Jimenez-Sanchez G, Childs B, Valle D: Human disease genes. Nature 2001,
      409(6822):853-5.
35.   Winter EE, Goodstadt L, Ponting CP: Elevated rates of protein secretion,
      evolution, and disease among tissue-specific genes. Genome Res 2004,
      14:54-61.
36.   Breitkreutz BJ, Stark C, Reguly T, Boucher L, Breitkreutz A, Livstone M,
      Oughtred R, Lackner DH, Bähler J, Wood V, Dolinski K, Tyers M: The
      BioGRID Interaction Database: 2008 update. Nucleic Acids Res 2008,
      36(Database issue):D637-40.
37.   Salwinski L, Miller CS, Smith AJ, Pettit FK, Bowie JU, Eisenberg D: The
      Database of Interacting Proteins: 2004 update. Nucleic Acids Res 2004,
      32(Database issue):D449-51.
38.   Hermjakob H, Montecchi-Palazzi L, Lewington C, Mudali S, Kerrien S,
      Orchard S, Vingron M, Roechert B, Roepstorff P, Valencia A, Margalit H,
      Armstrong J, Bairoch A, Cesareni G, Sherman D, Apweiler R: IntAct: an
      open source molecular interaction database. Nucleic Acids Research 2004,
      32:D452-D455.
39.   Chatr-aryamontri A, Ceol A, Palazzi LM, Nardelli G, Schneider MV,
      Castagnoli L, Cesareni G: MINT: the Molecular INTeraction database.                Submit your next manuscript to BioMed Central
      Nucleic Acids Res. 2007, 35:D572-D574.                                             and take full advantage of:
40.   Pagel P, Kovac S, Oesterheld M, Brauner B, Dunger-Kaltenbach I,
      Frishman G, Montrone C, Mark P, Stümpflen V, Mewes HW, Ruepp A,
                                                                                         • Convenient online submission
      Frishman D: The MIPS mammalian protein–protein interaction database.
      Bioinformatics 2005, 21:832-834.                                                   • Thorough peer review
41.   Jiang C, Xuan Z, Zhao F, Zhang MQ: TRED: a transcriptional regulatory              • No space constraints or color figure charges
      element database, new entries and other development. Nucleic Acids Res.
      2007, 35:D137-D140.                                                                • Immediate publication on acceptance
42.   Duarte NC, Becker SA, Jamshidi N, Thiele I, Mo ML, Vo TD, Srivas R,                • Inclusion in PubMed, CAS, Scopus and Google Scholar
      Palsson B: Global reconstruction of the human metabolic network based
                                                                                         • Research which is freely available for redistribution
      on genomic and bibliomic data. PNAS 2007, 104:1777-1782.

                                                                                         Submit your manuscript at
                                                                                         www.biomedcentral.com/submit
