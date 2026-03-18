                                                                                                                                          ORIGINAL RESEARCH
                                                                                                                                          published: 21 May 2020
                                                                                                                                   doi: 10.3389/fphar.2020.00639




                                          Dual Transcriptomic and Molecular
                                          Machine Learning Predicts all Major
                                          Clinical Forms of Drug Cardiotoxicity
                                          Polina Mamoshina 1,2*, Alfonso Bueno-Orovio 1 and Blanca Rodriguez 1
                                          1 Department of Computer Science, University of Oxford, Oxford, United Kingdom, 2 Insilico Medicine Hong Kong Ltd, Hong

                                          Kong, Hong Kong



                                          Computational methods can increase productivity of drug discovery pipelines, through
                                          overcoming challenges such as cardiotoxicity identiﬁcation. We demonstrate prediction
                                          and preservation of cardiotoxic relationships for six drug-induced cardiotoxicity types
                                          using a machine learning approach on a large collected and curated dataset of
                                          transcriptional and molecular proﬁles (1,131 drugs, 35% with known cardiotoxicities,
                                          and 9,933 samples). The algorithm generality is demonstrated through validation in an
                                          independent drug dataset, in addition to cross-validation. The best prediction attains an
                           Edited by:     average accuracy of 79% in area under the curve (AUC) for safe versus risky drugs, across
                         Jianfeng Pei,    all six cardiotoxicity types on validation and 66% on the unseen set of drugs. Individual
              Peking University, China
                                          cardiotoxicities for speciﬁc drug types are also predicted with high accuracy, including
                     Reviewed by:
                        Zhi-Liang Ji,     cardiac disorder signs and symptoms for a previously unseen set of anti-inﬂammatory
            Xiamen University, China      agents (AUC = 80%) and heart failures for an unseen set of anti-neoplastic agents (AUC =
                    Cao Dongsheng,
      Central South University, China
                                          76%). Besides, independent testing on transcriptional data from the Drug Toxicity
                          Feng Zhu,       Signature Generation Center (DToxS) produces similar results in terms of accuracy and
           Zhejiang University, China     shows an average AUC of 72% for previously seen drugs and 60% for unseen
                *Correspondence:          respectively. Given the ubiquitous manifestation of multiple drug adverse effects in
                 Polina Mamoshina
      polina.mamoshina@cs.ox.ac.uk        every human organ, the methodology is expected to be applicable to additional tissue-
                                          speciﬁc side effects beyond cardiotoxicity.
                   Specialty section:
         This article was submitted to    Keywords: machine learning, cardiotoxic adverse effect, safety pharmacology, bioinformatics and computational
         Translational Pharmacology,      biology, in silico analysis
               a section of the journal
           Frontiers in Pharmacology

         Received: 17 October 2019        INTRODUCTION
           Accepted: 21 April 2020
           Published: 21 May 2020         Drug cardiotoxicity signiﬁcantly limits the application of numerous therapies, and also slows down
                             Citation:    the drug research and development process (Cook et al., 2014; Onakpoya et al., 2016). As the
  Mamoshina P, Bueno-Orovio A and         attrition rate due to cardiotoxicity remains high, the need and importance of novel approaches
               Rodriguez B (2020) Dual    capable of efﬁcient safety testing has been widely emphasized, but not solved (Cook et al., 2014;
         Transcriptomic and Molecular
                                          Waring et al., 2015). Human-based approaches exploiting in silico methods have been postulated as
  Machine Learning Predicts all Major
 Clinical Forms of Drug Cardiotoxicity.
                                          the most promising alternative to costly animal experiments (Lawrence et al., 2008; Vicente et al.,
             Front. Pharmacol. 11:639.    2018), which frequently exhibit limited translation ability to human (Mak et al., 2014; Rodriguez
       doi: 10.3389/fphar.2020.00639      et al., 2016).


Frontiers in Pharmacology | www.frontiersin.org                                 1                                             May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                               Machine Learning Predicts Drug-Induced Cardiotoxicities



    In this regard, great progress has been made for example to            unsupervised ones. In this work, we overcome these challenges
evaluate the ability of in silico models to assess and predict the         by the application of supervised classiﬁers, as they generally
clinical risk of drug-induced arrhythmias (Lancaster and Sobie,            demonstrate higher predictive performance on unbalanced
2016; Passini et al., 2017; Dutta et al., 2017). However, less             biological data (Miller et al., 2008). Importantly, we
attention has been paid to the prediction of other forms of drug-          demonstrate prediction of all six main forms of cardiotoxicity
induced cardiotoxicity, such as cardiomyopathies, heart failure,           related to drug action in human. Through this work, we therefore
myocardial ischemia or myocarditis (Mladěnka et al., 2018).               signiﬁcantly increase the domain of applicability and translation
Novel approaches are therefore needed to account for the wider             capabilities of machine-learning for cardiotoxicity prediction in
spectrum of possible cardiovascular drug side effects beyond               preclinical drug evaluation. The ﬁndings and methodologies are
those mainly linked to adverse electrophysiological interactions.          expected to be generalizable to other organ-speciﬁc side effects.
    Machine learning methods are gaining recognition in
biological data analysis (Mamoshina et al., 2016; Lin and Lane,
2017; Lo et al., 2018). However, less than a handful of studies            MATERIALS AND METHODS
have addressed drug cardiotoxicity prediction beyond drug-
induced arrhythmias. Huang and colleagues used protein-                    Data Preparation
protein interactions to predict general cardiotoxicity for 578             The ﬁrst step was to curate a database of cardiotoxic and
drugs, using a support vector machine method (Huang et al.,                matching safe drugs (Figure 1B and Table 1), using diverse
2011). Using transcriptional proﬁles and ﬁngerprints of 251                publicly-available knowledge and data repositories, including
drugs, Wang et al. focused on prediction of gastrointestinal,              DrugBank (Wishart et al., 2008) (www.drugbank.com),
liver and kidney toxicities, and myocardial infraction, a single           Connectivity map Project (https://clue.io/cmap) (Subramanian
form of cardiotoxicity, using an extra trees algorithm for multi-          et al., 2017), SIDER(Kuhn et al., 2016) (sideeffects.embl.de),
label classiﬁcation (Wang et al., 2016). Messinis et al. (2018)            MedDRA (https://bioportal.bioontology.org/ontologies/
developed a transcriptomic-based predictor of drug-induced                 MEDDRA) and MESH (https://www.ncbi.nlm.nih.gov/mesh).
cardiomyopathy with 31 drugs. Importantly, although all these                  Names and IDs were retrieved from the MedDRA dictionary
studies reported relatively good accuracies (0.68 (Huang et al.,           for all cardiac (MedDRA ID 10007541) and vascular (MedDRA
2011), 0.80 (Wang et al., 2016) and 1 (Messinis et al., 2018),             ID 10047065) disorders. Interactions of chemicals in the form of
respectively) under different cross-validation strategies (random          STITCH compound identiﬁers and their MedDRA terms of side
split of samples or leave-one-drug out), none of them conducted            effects were downloaded from the publicly available SIDER
an independent validation on drugs previously unseen by the                database. We used PubChem Compound Identiﬁers (CIDs) to
trained model. This is crucial to ensure the translatability of            match this list to the information on drug targets, drug status
proposed approaches to real-world applications, and thus an                (‘approved', ‘investigational', etc.), and drug SMILES notations
important limitation of previous work. In addition, none of the            obtained from the Drugbank database. For drug target
previous algorithms was developed to predict all major forms of            information, only experimentally veriﬁed interactions (such as
drug cardiotoxicity.                                                       inhibition, activation and intercalation between drugs and
    Our hypothesis is that molecular and structural properties of          proteins or other molecules, like DNA) as provided by
drugs combined with their associated transcriptional changes in            Drugbank were considered for this work. Compounds linked
gene expression represent a suitable strategy to characterize their        to the MedDRA term ‘cardiac disorders' were labeled as drugs
cardiac safety. The goal of this work is therefore to tackle four          with cardiotoxicity reports and were considered as ‘positive cases'
main challenges in cardiotoxicity prediction, namely prediction            in further model contraction. Compounds with same targets and
of six cardiotoxicity types, addressing the class imbalance                no record of cardiac disorders in the database were considered as
problem, robust validation with independent datasets, and                  safe and as ‘negative cases' in further model contraction. Safe
combination of transcriptional data and molecular descriptors.             compounds were additionally ﬁltered by their status, and only
Our aim is to develop an independently-validated supervised                approved compounds currently on the market were used for
machine-learning-based approach for the simultaneous                       analysis, resulting in 26 (out of 759) drugs being removed from
prediction of all major forms of drug cardiotoxicity in human,             the analysis. This was performed to prevent possible unreported
using a substantial dataset of transcriptional and molecular               toxicities in drugs considered safe but withdrawn from the
descriptors compiled from diverse publicly-available data                  market. The unsafe group includes both marketed and
repositories. Our proposed approach speciﬁcally accounts for               withdrawn drugs, including drugs withdrawn due to cardiac
independent validation, the challenges of severe safety class              side effects. Information about therapeutic classes of drugs were
imbalance and the preservation of relationships between                    collected from the MESH medical vocabulary.
different drug-induced cardiotoxicities. Addressing class                      In this work, we used the Connectivity map project as a
imbalance is crucial as available datasets are usually heavily             source of gene expression cell responses to drugs, or drug
unbalanced (i.e., unequal distribution between drug types and/             transcriptional proﬁles. These were measured using an L1000
or cardiotoxic classes) (Banerjee et al., 2018), especially in large       high-throughput proﬁling method. The L1000 ﬂuorescent assay
datasets curated automatically. This limits the generalization             allows the detection and quantiﬁcation of the expression of up to
ability of data-driven methods, and in particular of                       978 landmark and 80 control transcripts simultaneously in each



Frontiers in Pharmacology | www.frontiersin.org                        2                                          May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                  Machine Learning Predicts Drug-Induced Cardiotoxicities




                                        A




                                   B




                                   C                                                     D




 FIGURE 1 | Proposed approach for drug-induced cardiotoxicty prediction. (A) In silico prediction of multiple forms of drug-induced cardiac adverse reactions. (B)
 The design of the proposed machine learning model builds on a comprehensive database of drugs linked to their transcriptional proﬁles, molecular descriptors,
 ﬁngerprints and safety information. Our database was collated using several publicly-available knowledge and data repositories, as detailed in Table 1. The rcdk
 package was used to calculate the set of molecular descriptors and ﬁngerprints. After collation, the whole dataset was split into training and testing sets of unique
 sets of drugs in each. Using training data, the set of the most predictive features was selected. Those features were later used to train multi-label models (chain of
 classiﬁers with nested stacking vs sets of individual classiﬁer). Training was performed with two cross-validation strategies: random vs leave-drug-out. (C) Proposed
 chain of classiﬁers with nested stacking model for multi-label prediction of drug cardiac safety. Each classiﬁer L in the chain is trained on a set of F features and the
 L-1 labels predicted by the previous L-1 classiﬁers. (D) Considered cross-validation approaches. Random cross-validation results in validation and testing sets
 having proﬁles of drugs from training sets, which leads to inﬂated performance on validation and low generalisation abilities on unseen test data compared to leave-
 drug-out cross-validation.




TABLE 1 | Summary of databases and knowledge portals used in the study.

Name                                          Type of data                                                Link                                            Reference

DrugBank                          Drug structure, list of targets                www.drugbank.com                                                 (Wishart et al., 2008)
MedDRA                            Side effect hierarchy                          https://bioportal.bioontology.org/ontologies/MEDDRA
SIDER                             Drug safety information                        sideeffects.embl.de                                              (Kuhn et al., 2016)
MESH                              Pharmacological classes information            https://www.ncbi.nlm.nih.gov/mesh
Connectivity map Project          Transcriptional proﬁles                        https://clue.io/cmap                                             (Subramanian et al., 2017)
DToxS                             Transcriptional proﬁles                        https://martip03.u.hpc.mssm.edu/index.php




Frontiers in Pharmacology | www.frontiersin.org                                      3                                                 May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                              Machine Learning Predicts Drug-Induced Cardiotoxicities



well of 384-well plate, where each well can contain a separate            between vectors was applied to binary vectors of cardiotoxicity
drug proﬁle. This massive scale expression data is available in           types, and between transcriptional features vectors selected using
multiple levels starting from raw ﬂuorescent intensity values             either correlation-based or wrapper-based methods, as described
from each well to replicate collapsed scores for drugs. In this           above. The Kappa scores are given by:
work, we used well-established ‘core' human cell lines with drug
transcriptional proﬁles available. We explored the provided                                                    1 − po
                                                                                                    k =1−                                        (1)
transcriptional proﬁles (normalized across each scan plate) of                                                 1 − pe
the 977 ‘landmark genes' (Level 3a—NORM, as described in                  where po is the relative observed agreement between two binary
detail in https://clue.io/connectopedia/data_levels), for six cell        vectors, and pe is the expected agreement between predicted and
lines (A549 and MCF7 for training and validation and PHH,                 actual values. Values smaller than 0 demonstrate poor agreement
SKB, SKM1, A673 for sensitivity testing), two incubation times            and values from 0.81 to 1 correspond to almost perfect
(6 and 12 h), and multiple drug concentrations. To link the drug          agreement. To analyze whether the chosen genes were
transcriptional proﬁles provided by the Connectivity map project          associated with the same or different biological functions, we
to the information about their side effects, targets and status, we       also intersected the lists of determined genes with the Reactome
utilized the Chemical Translation Service (http://cts.ﬁehnlab.            database of pathways (Fabregat et al., 2018).
ucdavis.edu/) to match PubChem CIDs to their corresponding
Broad IDs. In total, we collected a database of 1,131 drugs (fully        Training, Validation and Testing
analyzed for relationships across cardiotoxicity types), 357 of           Set Design
which had transcriptional proﬁles (used for prediction), with a           Models were trained on the expression values of relevant genes,
total of 9,933 samples. Samples refer to independent                      seven molecular descriptors values and 79 ﬁngerprint values,
transcriptional proﬁles of a drug at a given cell line, incubation        calculated as detailed above (340 features in total). We randomly
time or concentration.                                                    split the entire drug dataset by protein targets (information
                                                                          obtained from the Drugbank) into unique training (291 drugs,
Calculation of Molecular Descriptors                                      8,237 samples) and testing (66 drugs, 1,696 samples) sets. By
and Fingerprints                                                          such design, both datasets only overlap by a set of protein targets,
We used the ‘rcdk' package (Guha et al., ) to calculate seven             but drugs on the testing phase are completely unseen during
molecular descriptors widely used in drug property prediction             training, therefore facilitating preclinical translation to novel
(Dong et al., 2015; Zhang et al., 2016): molecular weight (MW),           chemicals. This strategy was also enforced during model
partition coefﬁcient (XLogP), atomic polarisabilities (apol),             development, where for each cardiotoxicity label its respective
topological polar surface area (TopoPSA), polar surface area              training and validation sets were preserved completely non-
expressed as a ratio to molecular size (tpsaEfﬁciency), Ghose-            overlapping by drugs with leave-drug-out cross-validation
Crippen LogKow (ALogP) and molar refractivity (AMR). We                   strategy (Figure 1D). We collapsed samples, so each drug
also calculated the commonly used 79-bit ‘estate' ﬁngerprint.             proﬁle referred to gene expression values for each individual
These are widely used descriptors in drug property prediction             drug with one cell line, incubation time and concentration.
and have been shown to characterize drug properties, including            Models were trained on matrices size of 340 × 1,154 and tested
safety (Dong et al., 2015; Zhang et al., 2016).                           on 340 × 746.
                                                                              To benchmark the performance of models and select the best
Selection of Transcriptional Features                                     set of parameters, we used leave-drug-out cross-validation in
In order to evaluate the predictive power of individual                   contrast to random cross-validation (Figure 1C). This cross-
transcriptional proﬁles to cardiac safety prediction, following           validation strategy is crucial to accurately assess the performance
(Cai et al., 2018) two selection methods (correlation-based,              of the model on unseen drugs, and therefore evaluate its
wrapped-based) were considered. Correlation-based methods                 translational potential into real-world practice. We performed
aim to identify transcriptional features (genes) highly                   the synthetic minority over-sampling technique (SMOTE)
correlated with each cardiotoxicity form. Wrapped-based                   (Chawla et al., 2002), implemented in the DMwR R package
methods use predictive models to score all combinations                   (Torgo, 2013), on the training set in cross-validation to avoid
of feature subsets for each form of cardiotoxicity. As a                  overﬁtting at any stage. To determine the generalisation ability of
correlation-based method, the ‘select.cfs' function from the              methods for novel drugs, we assessed the best-performing
Biocomb R package (Novoselova et al., 2018) was used, while               models on the selected testing set of 66 unique drugs.
the Boruta algorithm implemented in the Boruta R package
(Lagani et al., 2017) was used as a wrapper-based method. This            Chain of Classiﬁers With Nested Stacking
way, for each cardiotoxicity form, we identify two subsets                To predict cardiovascular safety we employed a chain classiﬁer
of genes.                                                                 with nested stacking, which takes into account label
    Cohen's Kappa scores (Cohen, 1960), calculated by the                 dependencies (Figure 1C). The chain of classiﬁers with nested
‘Kappa.test' function from the fmsb R package, were used (i) to           stacking (Senge et al., 2019) is a model that receives a feature
estimate the accuracy of classiﬁers, and (ii) to evaluate the             vector and maps it to a set of labels. Each classiﬁer in the chain is
similarities between vectors. The evaluation of similarities              trained on a set of features and the set of labels predicted by the



Frontiers in Pharmacology | www.frontiersin.org                       4                                          May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                                                                                     Machine Learning Predicts Drug-Induced Cardiotoxicities



previous classiﬁers. We used cardiotoxicity types as labels and                                                                                                 (elastic net logistic regression, random forest, gradient boosting
gene expression values along with molecular descriptors and                                                                                                     and categorical boosting) for this task. We adjusted the set of
ﬁngerprints as features. We used the following order of                                                                                                         hyperparameters and validation and tested models as described
cardiotoxicity types obtained from MedDRA (see ‘Data                                                                                                            in the previous section. The optimized parameters for each
Preparation'): ‘Vascular disorders', ‘Cardiac disorder signs and                                                                                                model are supplied in Supplementary Table 4.
symptoms', ‘Cardiac arrhythmias', ‘Heart failure', ‘Coronary
artery diseases', ‘Pericardial disorders' and ‘Myocardial                                                                                                       Model Evaluation
disorders'. This order was based on the number of drugs                                                                                                         In addition to MCC, the following metrics were used to evaluate
related to those side effects. Because the ﬁrst model will not                                                                                                  model performance for each cardiotoxicity forms:
receive the information from other cardiotoxicity types, we
introduced vascular disorders (which is also related to cardiac
disorders) as the ﬁrst disorder for prediction, in order to                                                                                                                  Accuracy =          otp + otn   ,                          (3)
minimize the effect of the ﬁrst position for ‘Cardiac disorder                                                                                                                             o otn + ofp + ofn
                                                                                                                                                                                            tp +
sign and symptoms'. However, the accuracy of ‘Vascular
                                                                                                                                                                where tp is a number of correctly predicted drugs with
disorder' prediction was not used in the evaluation of the
                                                                                                                                                                cardiotoxicity reports, tn is a number of correctly predicted
model performance. This way, the chain of classiﬁers takes a
                                                                                                                                                                drugs without cardiotoxicity reports, fn is a number of
set of features (transcriptional, molecular descriptors and
                                                                                                                                                                incorrectly predicted drugs with cardiotoxicity reports and fp is
ﬁngerprints) and is tasked to predict whether the drug has
                                                                                                                                                                a number of incorrectly predicted without cardiotoxicity reports.
cardiotoxicity reports (‘positive case') or not (‘negative case'),
                                                                                                                                                                Accuracy shows the ratio of correctly predicted drugs to a total
for six cardiotoxicity types.
                                                                                                                                                                number of drugs.
    To determine which algorithm accounts best for the observed
data, we adapted several supervised binary classiﬁcation
algorithms widely used in bioinformatics: elastic net logistic                                                                                                                                  precision  recall
regression (glmnet R library by Friedman et al. (Friedman                                                                                                                          F1 = 2                                              (4)
                                                                                                                                                                                                precision + recall
et al., 2010)), random forest (ranger R library by Marvin et al.
(Wright and Ziegler, 2017)), gradient boosting (gbm R library by                                                                                                or F1 score, where
Ridgeway et al. (Greenwell et al., 2007 )) and categorical boosting                                                                                                                     precision =     otp
(catboost R library by Prokhorenkova et al. (Prokhorenkova                                                                                                                                            o + ofp
                                                                                                                                                                                                       tp
et al., 2018)). All models were optimized with Latin hypercube                                                                                                  and
sampling of parameters (clhs R library by Roudier (Minasny and                                                                                                                           recall =     otp ;
McBratney, 2006)) towards maximum Matthews correlation                                                                                                                                              o + ofn
                                                                                                                                                                                                     tp
coefﬁcient (MCC):                                                                                                                                               where tp is a number of correctly predicted drugs with
                                                                                                                                                                cardiotoxicity reports, tn is a number of correctly predicted
                                         o tp  o tn −                      o        fp  o fn
                                                      ​                ​               ​                ​
        ﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ
 MCC = q                                                                                                                                       (2)       drugs without cardiotoxicity reports, fn is a number of
          o​ tp + o​ fp o​ tp + o​ fn o​ tn + o​ fp o​ tn + o​ fn                                                                                               incorrectly predicted drugs with cardiotoxicity reports and fp is
where tp (true positives) and tn (true negatives) are the number                                                                                                a number of incorrectly predicted without cardiotoxicity reports.
of unsafe and safe compounds predicted correctly, respectively,                                                                                                 Precision equals the fraction of correctly predicted unsafe
and fp (false positives) and fn (false negatives) are the number of                                                                                             compounds in all compounds predicted as unsafe, whereas
safe and unsafe drugs predicted wrongly, respectively. An MCC                                                                                                   recall shows the sensitivity of a model and equals the fraction
of 0 indicates that the prediction is not better than a random                                                                                                  of correctly predicted unsafe compounds out of all real
prediction, an MCC of 1 indicates perfect prediction or total                                                                                                   unsafe compounds.
agreement, and an MCC of −1 indicates total disagreement.
    The optimized parameters are supplied in Supplementary                                                                                                      External Validation
Table 4. We trained models with ﬁve-fold cross-validation                                                                                                       As external validation data, we downloaded gene expression drug
selected to leave drugs out to compensate for overﬁtting, and                                                                                                   proﬁles from the Drug Toxicity Signature Generation Center
to receive more robust performance metrics. Once trained, to                                                                                                    (DToxS) website (https://martip03.u.hpc.mssm.edu/index.php).
predict the cardiac safety of any unseen chemicals, the model                                                                                                   This website provides access to expression data of PromoCell
only receives as inputs their transcriptional features, molecular                                                                                               cardiomyocytes (up to four lines) incubated with FDA approved
descriptors, and ﬁngerprints.                                                                                                                                   drugs. In total, we obtained 1,338 samples, which were collapsed
                                                                                                                                                                in the same manner as Connectivity map data, so each drug
Model Comparison                                                                                                                                                proﬁle referred to gene expression values for one cell line,
In this study, our proposed chain of classiﬁers with nested                                                                                                     incubation time and concentration. As a result, models were
stacking for multi-label classiﬁcation of drug cardiotoxicity is                                                                                                tested on 654 proﬁles of 51 drugs, 18 of which were for the same
compared against a set of independent binary classiﬁers by                                                                                                      drugs used for training and validation of models. We used ‘rcdk'
cardiotoxicity types (meaning the drug has at least one side                                                                                                    package to calculate the same ﬁngerprints and set of molecular
effect). We adapted the same four classiﬁcation algorithms                                                                                                      descriptors as for the drug dataset that training and testing.



Frontiers in Pharmacology | www.frontiersin.org                                                                                                             5                                           May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                               Machine Learning Predicts Drug-Induced Cardiotoxicities


                           Z ∞
                                                                                     proﬁles with a total of 9,933 samples. As a strategy for validation,
                   AUC =         TPR(T) −FPR 0 (T)dT                         (5)
                            −∞                                                         these were split into unique training (291 drugs, 8,237 samples)
                                                                                       and testing (66 drugs, 1,696 samples) sets. Training was blinded
or area under the receiver operating characteristic (ROC)
                                                                                       to drugs on the testing set, hence facilitating preclinical
curve, where TPR is the true positive rate (identical to
                                                                                       translation to novel unseen chemicals (Figure 1C).
recall) and FPR is the false positive rate. AUC measures the
                                                                                          Transcriptional and molecular descriptors for the drugs
diagnostic ability of a predictor, where an AUC of 0.5
                                                                                       were used as inputs to the machine learning algorithms
indicates that the prediction is not better than a random
                                                                                       (Figure 1D). All machine-learning models were evaluated in
prediction, and an AUC of 1 indicates perfect prediction.
                                                                                       performance on the blinded testing dataset, also considering
The pROC R library by Robin et al. (2011) was used to
                                                                                       two independent (random and leave-drug-out) cross-
calculate AUC values for the classiﬁers.
                                                                                       validation strategies (Figure 1D). Further details on study
                                                                                       design are provided in Methods.
                                                                                          Figure 2A shows the number of drugs labeled as unsafe for
RESULTS                                                                                the six groups of cardiotoxicity forms considered. Notably,
                                                                                       49% (46 out of 93) of antineoplastic drugs are reported to
Enriched Analysis and Prediction of Six                                                cause ‘cardiac disorders and signs and symptoms', indicating a
Drug-Induced Cardiotoxicity Forms Using                                                high prevalence across cardiotoxicity forms and drug classes
Transcriptional and Molecular Data                                                     (Supplementary Table 1). On the other hand, 24% of CNS,
Figure 1 describes the computational and dataset framework                             21% of CV, and 27% of antineoplastic agents produced cardiac
deﬁned through this study. The six main drug-induced                                   arrhythmias, and 23% of CV and 25% of antineoplastic agents
cardiotoxicity forms were identiﬁed from MedDRA as the                                 induced coronary artery disease (Supplementary Table 1).
focus for prediction: ‘Cardiac disorders signs and symptoms',                          The prevalence of heart failure, myocardial disorders and
‘Cardiac arrhythmias', ‘Heart failure', ‘Coronary artery                               pericardial disorders was lower for all drug classes,
disease', ‘Pericardial disorders', and ‘Myocardium disorders'                          although still signiﬁcant in some cases (for example, 14%
(Figure 1A).                                                                           of antineoplastic agents producing heart failure;
   Then, a large dataset of drugs was collected from diverse                           Supplementary Table 1). We also evaluated the level of
publicly-available data repositories (Figure 1B), including two                        association between cardiotoxicity forms in terms of
sources of information: transcriptional proﬁles and derived                            Cohen's Kappa (Figure 2B). ‘Cardiac arrhythmias'
molecular descriptors and ﬁngerprints. This yielded                                    demonstrate a substantial association with both ‘cardiac
information on 1,131 drugs, 357 of which had transcriptional                           disorder signs and symptoms' and ‘coronary artery




              A                                                            B




 FIGURE 2 | Prevalence and association of different cardiotoxicity forms in the drug database. (A) Proportion of drugs labeled as unsafe for given cardiotoxicity forms
 out of all unsafe drugs (numbers in black) and all drugs (numbers in white). (B) Levels of association between cardiotoxicity forms, measured in terms of Cohen's
 Kappa. Symbols represent statistical signiﬁcance level by Z-test (*p <0.05, **p <0.01). ‘Cardiac dis S&S' is the MedDRA term for cardiac disorder signs and
 symptoms, ‘dis' is for disorders.




Frontiers in Pharmacology | www.frontiersin.org                                    6                                               May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                 Machine Learning Predicts Drug-Induced Cardiotoxicities



disorders', with Cohen's Kappa values of 0.61 and 0.60                                   Figures 3C, D show this comparison in terms of the
respectively. Interestingly, ‘heart failure' demonstrates a                              Reactome pathways to which those genes are related.
lower agreement with ‘cardiac disorder signs and symptoms'                                  Analysis of the list of genes showed little to no intersection
compared to ‘cardiac arrhythmias' and ‘coronary artery                                   between them (Supplementary Table 2). Conversely, the
disorders' but higher agreement with ‘myocardial disorders'.                             consideration of pathways signiﬁcantly improved the
   Based on the strong associations observed between drug-                               agreement (Supplementary Table 3). Gene and associated
induced cardiotoxicity forms, we concluded that a prediction                             pathways for ‘cardiac disorders', ‘cardiac arrhythmias' and
model should leverage dependance between side effects, and be                            ‘heart failure' identiﬁed by both methods display moderate to
able to re-use the information learned about the molecular basis                         high agreement, whereas for pericardial disorders no
of one side effect to better understand the molecular basis of                           signiﬁcant agreement was found. Interestingly, cardiac
others. This motivates our formulation of the cardiotoxicity                             arrhythmias and coronary artery diseases show high
prediction task as a multi-label classiﬁcation problem, and our                          similarity in both selected vectors of genes and pathways,
proposed machine-learning architecture as a chain of classiﬁers                          and of label vectors of drugs.
(Figure 1D), in order to preserve such relationships between                                Interestingly, G protein-coupled receptor transduction was
drug-induced cardiotoxicity forms.                                                       selected as important by both methods for the prediction of
                                                                                         cardiac disorder signs and symptoms (‘G alpha (q) signaling
Candidate Genes and Pathways                                                             events' and ‘G alpha (s) signaling events') and heart failure
Associated With Cardiotoxicity                                                           (‘G-alpha (i) signaling events'). IGF1R and IGF1R-related
We then evaluated whether the association between                                        signaling were also among the genes and Reactome terms
cardiotoxicity forms identiﬁed in Figure 2 was also evident                              selected by both methods for cardiac disorder signs and
from transcriptional data, either in terms of genes or                                   symptoms and for pericardial disorders. MAMLD1 gene,
pathways. We hypothesized that transcriptional data would                                included in the Notch signaling pathways, was the only one
reveal underlying information on cardiotoxicity types when                               ranked as important for predicting cardiac arrhythmias by
genetic pathways, rather than individual genes, are considered                           both selection procedures. This further suggests association
in the analysis. Figures 3A, B show the comparison of the                                between different cardiotoxicity forms also at the feature level,
gene vectors ranked as important by two feature selection                                which again motivates us to use a chain of classiﬁers to keep
methods for the different cardiotoxicity forms. Similarly,                               relations between cardiotoxicity forms during prediction.




                             A                                                                     B




                             C                                                                     D




 FIGURE 3 | Similarities in the list of selected genes identiﬁed by (A) the correlation feature selection, and (B) the Boruta wrapper-based algorithm. Similarities in the
 list of pathways associated with genes identiﬁed by correlation-based feature selection (C), and the wrapper-based algorithm (D). Levels of association between
 cardiotoxicity forms are measured in terms of Cohen's Kappa. Symbols represent statistical signiﬁcance level by Z-test (*p <0.05, **p <0.01). ‘Cardiac dis S&S' is the
 MedDRA term for cardiac disorder signs and symptoms, ‘dis' is for disorders.




Frontiers in Pharmacology | www.frontiersin.org                                      7                                                May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                Machine Learning Predicts Drug-Induced Cardiotoxicities




                              A




                              B                                    C                                      D




 FIGURE 4 | Prediction of cardiotoxicity forms using the chain of classiﬁers with nested stacking (CC) versus a set of binary classiﬁers (BC). (A) AUC of best
 performing CC and BC in safety drug prediction on validation (val) and testing sets (test) for each independent cardiac disorder. (B) Average AUC across all cardiac
 disorders for CC versus BC in validation and test sets. (C, D) Comparison between random vs leave-drug-out cross-validation strategies. Average performance
 across all labels is shown for the best performing chain of classiﬁers (CC) model, trained with leave-drug-out vs random cross-validation strategies, and for a set of
 independent binary classiﬁers (BC). Random cross-validation signiﬁcantly inﬂates the accuracy of the trained models compared to leave-drug-out validation. Cardiac
 dis S&S': cardiac disorder signs and symptoms, ‘dis': disorders, ‘arrhyt': arrhythmias.



Machine Learning Prediction of Drug-                                                    validation, and for all algorithms considered (elastic net logistic
Induced Cardiotoxicity Forms: The                                                       regression, gradient boosting, categorical boosting, and random
Importance of Leave-Drug-Out Cross-                                                     forests). The best results were obtained for the chain of random
Validation                                                                              forest classiﬁers, with an average AUC of 0.79 and an average
Using transcriptional and molecular features, all investigated                          MCC of 0.38 across all cardiotoxicity forms on validation, and
forms of drug-induced cardiotoxicity were predicted with                                0.66 and 0.15 on testing (Figure 4A, Table 2, Supplementary
relatively good accuracy using the proposed chain of classiﬁers                         Figure 1 and Supplementary Table 4). The second best results
model with nested stacking trained with leave-drug-out cross-                           were obtained with a chain of gradient boosting classiﬁers, with



Frontiers in Pharmacology | www.frontiersin.org                                     8                                               May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                            Machine Learning Predicts Drug-Induced Cardiotoxicities



TABLE 2 | The performance of multi-label classiﬁcation models trained on transcriptional proﬁles and molecular descriptors and ﬁngerprints of drugs on the validation
and the testing set. The values are reported for Area under the receiver operating characteristic (ROC) curve (AUC; upper value), % and Matthews correlation (MCC;
lower value).

Cardiotoxicity form               Set             Cardiac dis S&S          Cardiac         Heart failures      Coronary       Pericardial dis      Myocardial dis        Mean ± 0.5 SD
                                                                         arrhythmias                           artery dis

Leave drug out cross-validation strategy
Chain of classiﬁers with nested stacking
Dual feature set
RF                       Validation AUC                   63                   88                 79                91               64                   88                  79 ± 6
                                     MCC                 0.21                 0.50               0.29              0.68             0.13                 0.46              0.38 ± 0.10
                         Testing     AUC                  70                   64                 58                54               83                   87                  66 ± 9
                                     MCC                 0.33                 0.37               0.04              0.10             0.14                 −0.08             0.15 ± 0.9
ELNET                    Validation AUC                   62                   67                 65                55               71                   65                  64 ± 3
                                     MCC                 0.20                 0.23               0.19             −0.03              0.6                 0.37              0.17 ± 0.07
                         Testing     AUC                  67                   65                 63                49               66                   70                  63 ± 4
                                     MCC                 0.28                 0.28              −0.08             −0.08             −0.03                0.01              0.06 ± 0.09
GBM                      Validation AUC                   67                   87                 74                90               60                   86                  77 ± 6
                                     MCC                 0.29                 0.55               0.35              0.66             0.16                 0.54              0.42 ± 0.09
                         Testing     AUC                  66                   62                 51                55               60                   64                  60 ± 3
                                     MCC                 0.22                 0.26              −0.08              0.03             0.12                 −0.04             0.08 ± 0.07
CATBOOST                 Validation AUC                   64                   84                 64                88               65                   53                  70 ± 7
                                     MCC                 0.30                 0.68               0.32              0.65             0.24                 0.02              0.37 ± 0.13
                         Testing     AUC                  67                   63                 59                57               67                   49                  60 ± 3
                                     MCC                 0.27                 0.18              −0.07              0.09             0.35                  0.0              0.14 ± 0.08
Transcriptional features only
RF                       Validation AUC                   63                   83                82                90                61                    89                 78 ± 6
                                     MCC                 0.24                 0.47               0.4              0.66              −0.02                 0.62             0.4 ± 0.13
                         Testing     AUC                  69                   65                58                64                71                    67                 66 ± 2
                                     MCC                 0.22                 0.19                0               0.21              0.11                  0.11             0.14 ± 0.04
Descriptors and molecular ﬁngerprints only
RF                       Validation AUC                   66                   83                 82               86                48                   81                  74 ± 7
                                     MCC                 0.24                 0.55               0.37             0.51              −0.08                0.19              0.3 ± 0.12
                         Testing     AUC                  63                   72                 42               56                62                   58                  59 ± 5
                                     MCC                 0.21                 0.22               0.01             0.16              −0.08                −0.07             0.08 ± 0.07
A set of independent binary classiﬁers
RF                       Validation AUC                   57                   62                 61                61               57                   53                  58 ± 2
                                     MCC                 0.14                 0.12               0.06             −0.03              0.0                 0.17              0.08 ± 0.04
                         Testing     AUC                  64                   63                 59                59               45                   58                  58 ± 3
                                     MCC                 0.21                 0.18              −0.02              0.12             −0.01                −0.01             0.08 ± 0.05
ELNET                    Validation AUC                   60                   58                 61                55               72                   64                  62 ± 3
                                     MCC                 0.12                 0.15               0.10             −0.08             0.06                 0.17              0.09 ± 0.05
                         Testing     AUC                  65                   67                 61                52               64                   65                  62 ± 3
                                     MCC                 0.19                 0.25              −0.03             −0.08             −0.04                −0.05             0.04 ± 0.07
GBM                      Validation AUC                   59                   61                 50                49               58                   66                  57 ± 3
                                     MCC                 0.11                 0.22              −0.02             −0.03             −0.14                0.37              0.08 ± 0.09
                         Testing     AUC                  67                   61                 54                57               50                   63                  59 ± 3
                                     MCC                 0.21                 0.20              −0.02              0.04             −0.03                0.05              0.08 ± 0.05
CATBOOST                 Validation AUC                   62                   60                 61                56               54                   70                  60 ± 3
                                     MCC                 0.23                 0.26               0.20              0.28             0.07                 0.37              0.24 ± 0.05
                         Testing     AUC                  72                   66                 66                60               55                   61                  63 ± 3
                                     MCC                 0.37                 0.22               0.0               0.11              0.0                 0.06              0.13 ± 0.07
Random cross-validation strategy
Chain of classiﬁers with nested stacking
RF                       Validation AUC                   92                   96                 93                95                94                  92                  94 ± 1
                                     MCC                 0.70                 0.77               0.53              0.72              0.44                0.26              0.57 ± 0.10
                         Testing     AUC                  68                   62                 52                50                73                  79                  64 ± 6
                                     MCC                 0.21                 0.28              −0.09             −0.04              0.27                −0.07             0.09 ± 0.09
A set of independent binary classiﬁers
RF                       Validation AUC                   90                   88                 74                83               86                   77                  83 ± 3
                                     MCC                 0.67                 0.61               0.25              0.57             0.56                 0.16              0.47 ± 0.11
                         Testing     AUC                  66                   63                 59                56               45                   58                  58 ± 4
                                     MCC                 0.20                 0.20               0.03             −0.09             −0.01                −0.01             0.05 ± 0.06

Validation set and testing set performance are shown in the upper and the lower cells respectively and the best performance is shown in bold. RF is for random forest, ELNET is for elastic
net logistic regression, GBM is for gradient boosting machines, CATBOOST is for categorical boosting. Cardiac dis S&S is for cardiac disorders signs and symptoms MedDRA term,dis is
for disorders. Results for testing are shown in italics.




Frontiers in Pharmacology | www.frontiersin.org                                             9                                                    May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                              Machine Learning Predicts Drug-Induced Cardiotoxicities




                                  A                                           B




 FIGURE 5 | Sensitivity of predictive accuracy to feature types, cell lines and incubation times. (A) Merging of molecular descriptors and ﬁngerprints and
 transcriptional features results in increased average performance across all drug classes. (B) The best performing model demonstrates similar predictive accuracy
 across different cell lines (A549, MFC7) and incubation times (6 and 24 h) incubation times. For new cell lines (PHH, SKB, SKM1, A673), the model discriminates
 more accurately seen drugs with unseen cell lines (‘New val') than unseen drugs (‘New test'). For new data type (DToxS), the model also discriminates more
 accurately seen drugs (‘DToxS val') than unseen drugs (‘DToxS test').


average AUC of 0.71 and average MCC of 0.24 on validation, and                         outperformed the sets of individual binary classiﬁers. In line
0.66 and 0.15 on test set. The chain of categorical boosting                           with that, the exclusion of cardiotoxicity forms resulted in
classiﬁers showed average AUC of 0.77 and average MCC of 0.51                          a decreased prediction accuracy of sequential labels
on validation, with average AUC of 0.65 and average MCC of                             (Supplementary Table 4).
0.13 for testing. Finally, elastic net demonstrated the most                              On the contrary to leave-drug-out, in the case of random
modest performance among the trained set of chain classiﬁers,                          cross-validation, samples using the same drugs may be present in
achieving an average AUC of 0.66 and average MCC of 0.16 on                            training and testing datasets, and thus predictors learn
validation, with average AUC of 0.60 and average MCC of 0.11                           associations between individual drugs and their safety rather
for testing. Following these results, we selected a chain of random                    than general features related to cardiotoxicity forms. This may
forest classiﬁers as the best model and evaluated its performance                      produce unrealistically high results, indeed overestimating the
in detail, including validation on new cell types, external                            accuracy of prediction.
independent dataset and across cardiotoxicity types and                                   To investigate these aspects in further detail, we compared
pharmacological classes of drugs.                                                      predictions with our proposed chain of random forest classiﬁers
    Importantly, cardiotoxicity types predicted with the best                          with nested stacking and a set of independent random forest
performing chain of classiﬁers model kept similar relationships                        classiﬁers, both trained with either leave-drug-out or random
to the ones shown in the original data (Figure 2 and                                   cross-validation strategies. When validated and optimized with
Supplementary Figure 2). This was particularly clear for the                           random cross-validation, both models demonstrate almost
predominant associations between cardiac disease signs and                             perfect accuracy on validation (averages for all cardiotoxicity
symptoms, cardiac arrhythmias and coronary artery disease.                             types: AUC = 1, MCC = 0.95 for chain of classiﬁers; AUC = 1,
    With individual binary predictors, the best set of random                          MCC = 0.97 for independent predictors; Figures 4C, D, Table 2
forest classiﬁers only obtained an average AUC of 0.67 and an                          and Supplementary Table 4). Although apparently
average MCC of 0.08 across cardiotoxicity types on validation,                         outperforming the models trained with leave-drug-out cross-
with an average AUC of 0.62 and average MCC of 0.16 on testing                         validation, models trained with random cross-validation were
(Figure 4A, Table 2, Supplementary Figure 1 and                                        however less accurate when predicting cardiotoxicity types of
Supplementary Table 4). Therefore, while cardiotoxicy types                            previously unseen drugs (Figures 4C, D, Table 2 and
were predicted with different accuracies, the inclusion of                             Supplementary Table 4). Quantitatively, the chain of
information about other cardiotoxicities improved prediction                           classiﬁers trained and optimized with a random cross-
accuracy for all cardiotoxicity types (Figure 4B). This was also                       validation strategy exhibited an AUC of 0.67 and MCC of 0.13,
observed on ﬁve different partitions of the entire dataset                             compared to an AUC of 0.70 and MCC of 0.16 for leave-drug-
(Supplementary Figure 3), where the chain of classiﬁers                                out cross-validation (average values for all cardiotoxicity types).



Frontiers in Pharmacology | www.frontiersin.org                                   10                                              May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                              Machine Learning Predicts Drug-Induced Cardiotoxicities




 FIGURE 6 | Predictive accuracy across drug classes, cardiotoxicity forms and feature types. The best performing model trained on either molecular descriptors and
 ﬁngerprints, transcriptional features or both demonstrates different performance in predicting types of agents. For each drug class, the top bar plot shows the AUC
 of the best predictor and the bottom bar plot displays the number of safe and unsafe drugs. CV for cardiovascular agents, CNS for Central nervous system agents.



Similarly, a set of individual classiﬁers with random cross-                          on each feature set. Models trained on both feature types
validation showed an AUC of 0.62 and MCC of 0.09,                                     outperformed models trained only on one feature, showing on
compared to an AUC of 0.62 and MCC of 0.15 in the case of                             validation an AUC of 0.80 for both feature types vs an AUC of
leave-drug-out cross-validation.                                                      0.62 for molecular descriptors and ﬁngerprints, or an AUC of
    To further explore the predictive value of individual feature                     0.76 for transcriptional features only (Figure 5A, Table 2,
sets, we compared for the entire dataset the proposed chain of                        Supplementary Table 4). Similarly, the dual transcriptomic
random forest classiﬁers with nested stacking separately trained                      and molecular classiﬁer is more accurate on testing. The model



Frontiers in Pharmacology | www.frontiersin.org                                  11                                              May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                 Machine Learning Predicts Drug-Induced Cardiotoxicities



trained only on molecular descriptors and ﬁngerprints achieves               16 out of 56 total cardiovascular agents in our dataset are known to
0.65 AUC, being 0.66 AUC when trained only for                               cause cardiac arrhythmias and coronary artery diseases (Figure 6).
transcriptional features.                                                    However, for antineoplastic drugs the frequency of coronary artery
                                                                             disease (7/33) is the same than for cardiac arrhythmias (7/33) and
External Validation                                                          bigger than for heart failure (3/33), but the predictor performs
To further investigate the predictive power of the developed                 better in predicting the latter two than coronary artery disease,
predictor and to assess its performance on different source of               indicating a possible dependency on feature types.
transcriptional data, we additionally analyzed the DToxS dataset                Interestingly, the model trained individually on molecular
(https://martip03.u.hpc.mssm.edu/index.php).                                 descriptors and ﬁngerprints demonstrated higher accuracy than
    Notably, while DToxS provides gene expression data                       the transcriptomic or dual predictors in safety predictions of
measured with a different technique (RNAseq) and with                        ‘cardiac arrhythmias' for cardiovascular, antineoplastic and
different cell lines (PromoCell cardiomyocytes), the proposed                central nervous system agents, but not for anti-inﬂammatory
chain of random forest classiﬁers with nested stacking still                 agents (Figure 6). For central nervous system agents, in general,
achieved good accuracy when discriminating previously seen                   the molecular descriptor-based predictor is more accurate.
drugs (average AUC of 72%, Figure 5B). The accuracy partially                Notably, for ‘coronary artery disorders', a combination of the
drops when predicting cardiotoxicity forms for unseen drugs                  two feature types leads to a decrease in accuracy compared to
(average AUC of 60%, Figure 5B). Interestingly, while the model              individual feature set predictors.
trained on molecular descriptors and ﬁngerprints only shows                     For interpretability of these prediction differences, we
superior accuracy in predicting seen drugs (average AUC of 90%,              analyzed the feature space in testing against the best model
Supplementary Table 4), the dual transcriptomic and molecular                predictions when trained on either individual or combined
classiﬁer is still more accurate on testing for unseen drugs. For            feature types (Supplementary Table 5 and Supplementary
example, it is able to differentiate safe from drugs with reports of         Figures 4–8). Different transcriptional features and molecular
cardiac arrhythmias with an AUC of 70% (vs 58% for molecular                 descriptors were associated with the accuracy of prediction. For
descriptors and ﬁngerprints, Supplementary Table 4). The                     instance, drug samples with higher expression values of Alpha-
transcriptional feature only model shows less accuracy when                  Synuclein (SNCA) or Heat Shock Protein 8 (HSPA8) genes were
tested on new data, with an average AUC for all labels of 57%                more often predicted incorrectly by all three predictors
(Supplementary Table 4). However, this model is more accurate                (Supplementary Figures 4 and 5). Drugs with a higher
in predicting cardiac disorder signs and symptoms (AUC of 65%                number of atomic bonds (nAtomBond) (Supplementary
vs 56% and 52%, for dual and molecular descriptors and                       Figure 6) were classiﬁed less correctly when training on the
ﬁngerprints models, respectively; Supplementary Table 4).                    combined feature set or only on molecular descriptors. The same
                                                                             was observed for drugs with higher values of polar surface area to
Predictive Accuracy Across Drug Classes                                      molecular size ratio (tpsaEfﬁency) or topological polar surface
and Cardiotoxicity Forms                                                     area based on fragment contributions (TopoPSA)
The best model (chain of random forest classiﬁers with nested                (Supplementary Figures 7 and 8).
stacking) demonstrated different predictive accuracy across
cardiotoxicity forms and drug classes (Figure 6 and
Supplementary Table 4). For example, for antineoplastic                      DISCUSSION
drugs, the best model predicted ‘pericardial disorders' more
accurately (Figure 6; AUC = 0.95) than the average across all                This study presents the ﬁrst machine learning approach capable
drugs, also achieving high accuracy in the prediction of ‘heart              of predicting six forms of drug-induced cardiotoxicity from both
failure' (AUC = 0.76). ‘Cardiac disorder signs and symptoms',                gene expression and molecular descriptors data. Importantly, the
‘cardiac arrhythmias' and ‘heart failure' were also more                     algorithm (based on a chain of classiﬁers) is speciﬁcally
accurately predicted in the case of anti-inﬂammatory drugs                   developed to incorporate relationships between cardiotoxicity
compared to other cardiotoxicity types (Figure 6; AUCs of                    forms, identiﬁed in our data analysis, and to tackle class
0.86, 0.78 and 0.76, respectively).                                          imbalance between cardiotoxic and safe drugs. We
    High accuracy was also achieved in the prediction of                     demonstrate high accuracy with the strictest validation strategy
‘myocardial disorders' by cardiovascular agents, as well as for              using drug datasets not used in training, and its importance
‘heart failure' induced by central nervous system agents (both with          compared to random cross-validation on samples. A further
AUC = 0.77, Figure 6). On the contrary, predictions for ‘cardiac             speciﬁc contribution of this study is the large comprehensive
arrhythmias' were close or worse than random guessing for                    dataset of 1,131 drugs curated and collected from publicly
cardiovascular and central nervous system agents (AUCs of 0.51               available resources. This can provide a useful benchmark for
and 0.46, respectively) and for cardiovascular agents (AUC =                 future studies. Thus, we propose a novel and robust solution for
0.51). Greater error in the prediction of ‘coronary artery disorders'        preclinical drug safety testing that can potentially be expanded to
was found for antineoplastic agents (AUC = 0.35). Some of these              other organs' toxicities.
cases of limited performance may be partially explained by a small              To implement this solution, we ﬁrst collected and analyzed a
frequency of side effects for speciﬁc drug types. For example, only          large dataset of 1,131 drugs from publicly available databases.



Frontiers in Pharmacology | www.frontiersin.org                         12                                          May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                  Machine Learning Predicts Drug-Induced Cardiotoxicities



They include both safe and cardiotoxic drugs, 357 of which with              the proposed genes as possible therapeutic targets for
cellular transcriptional proﬁles and a total of 9,933 samples                cardiovascular therapies.
available. Secondly, we proposed and implemented a chain of                      Our method takes advantage of the chain of classiﬁers
classiﬁers with nested stacking approach that classiﬁes drugs by             approach. This approach signiﬁcantly outperformed binary
their risk, able to relatively accurately predict up to six forms of         classiﬁcation approaches that treat each label independently,
cardiotoxicity. Our method achieves a 0.80 average AUC across                with an improvement of 12.9% in terms of AUC (from AUC
all cardiotoxicity types on a leave-drug-out cross-validation                of 0.62 to 0.70). This highlights the importance of incorporating
strategy on 291 drugs (8,237 samples). Further validation of                 information about related adverse reactions in predicting drug
the method on new and previously unseen 66 drugs (1,696                      safety. While demonstrating good generalisation abilities on
samples) with multiple mechanisms of action demonstrated                     unseen data, the model showed different performance across
that the proposed model holds high generalisation abilities                  cardiotoxicity types depending on the type of agents. Cardiac
compared to sets of individual classiﬁers. Models trained with               arrhythmia-related safety was predicted more accurately for
leave-drug-out cross-validation were able to discriminate                    cancer and anti-inﬂammatory agents than for cardiovascular
between safe and unsafe drugs with a 0.70 average AUC across                 and central nervous system agents. This might be improved by
all cardiotoxicity types. The model demonstrated higher                      the introduction of information more relevant to speciﬁc
accuracy for speciﬁc adverse drug effects and type of agents,                mechanisms of arrhythmogenesis.
and in particular for pericardial disease, cardiac disease and                   The accumulated body of evidence suggests that gene
symptoms, heart failure and myocardial disease for                           expression signatures alone could also be used as a biomarker
antineoplastic, anti-inﬂammatory, cardiovascular and central                 of cell response to drugs (Aliper et al., 2016; Xie et al., 2018). Our
nervous system agents, respectively. These results suggest the               results, in line with previous studies (Wang et al., 2016),
translational potential of the proposed approach towards                     demonstrate that coupling of transcriptional proﬁles and
applications in a pre-clinical context.                                      molecular descriptors indeed improves the predictive power of
    The combined dataset collected in this study demonstrated                algorithms. Thus, the combination of both feature types indeed
associations between forms of drug-induced cardiac                           increases the mean accuracy of a chain of classiﬁers by 8% (AUC
complications, which are in agreement with the known                         of 0.65 to 0.70).
literature on cardiac comorbidities. Clinical reports have                       Previous research (Wang et al., 2016; Messinis et al., 2018)
evidenced a signiﬁcant association between heart failure and                 reported good accuracy in the prediction of multiple adverse
other cardiovascular comorbidities, such as atrial ﬁbrillation,              reactions and myocardial infarction. However, such approaches
ischemic heart disease and arrhythmias (Lawson et al., 2018;                 were evaluated using drugs included in the training, rather than
Kendir et al., 2018). Patients with a history of coronary heart              in an independent dataset as in our study, and neglected existing
disorders have been also shown to have a higher incidence of                 dependencies between various forms of cardiotoxicity, as
atrial ﬁbrillation, one of the most common forms of cardiac                  demonstrated here. Indeed, our ﬁndings suggest that the
arrhythmias (Naser et al., 2017). In our work, coronary artery               retention of the information about cardiotoxicity types
disorders, which include ischemia and myocardial infarction,                 dependencies results in greater accuracy (Figures 4A, B). At
demonstrated a signiﬁcant similarity to cardiac arrhythmias in               the same time, we show that models trained with random cross-
terms of the drugs they are related to. We showed the same for               validation may display a signiﬁcantly inﬂated performance on
heart failure and cardiac disorders, which displayed a moderate              validation (Figures 4C, D), however becoming less accurate
and substantial agreement to cardiac arrhythmias.                            when predicting previously unseen drugs. In general, a leave-
    Notably, the list of genes identiﬁed as most important features          drug-out cross-validation strategy demonstrated a more robust
(obtained by using two completely distinct feature selection                 performance compared to random cross-validation, the latter
methods while counting distinct genes for each label)                        evidencing inﬂated accuracy metrics, which in turn may
demonstrates a signiﬁcant amount of intersection at the level                complicate model optimisation and overstate their expected
of associated pathways. For example, pathways related to Notch               generalization ability. Our proposed chain of classiﬁers model
signaling were ranked as important for cardiac arrhythmia                    with nested stacking has indeed better generalization for multi-
prediction by both methods. Previous evidence has shown the                  label predictions than previous models such as that by Wang and
importance of Notch signaling in heart development and cardiac               colleagues (Wang et al., 2016), and demonstrates a superior
disease, including malignant congenital arrhythmias (D'Amato                 performance compared to models based on sets of
et al., 2016). IGF signaling and IGF1R were also selected                    individual classiﬁers.
consentaneously by both algorithms for cardiac disorder signs                    Our model can predict both acute (cardiac arrhythmias) and
and symptoms and pericardial disorders, evidencing their key                 chronic (coronary artery disorders and heart failures) effects of
role in heart tissue functioning (Troncoso et al., 2014). In spite of        drugs, based on clinical human responses collected via SIDER.
being proﬁled using cancer cell lines, the selected features seem            Chronic drug-induced cardiac changes are often irreversible and
biologically relevant to cardiotoxicity, given their human origin.           their effect is delayed. Therefore their prediction poses a
This emphasizes the potential beneﬁts of using the combined                  challenge, as they require long-term animal experimentation
approach for feature selection. At the same time, further detailed           and the drug effect on the animal cardiac system is highly
investigation of the feature importance list could help evaluate             variable and hard to translate into the human clinic (Lamberti



Frontiers in Pharmacology | www.frontiersin.org                         13                                           May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                     Machine Learning Predicts Drug-Induced Cardiotoxicities



et al., 2014). Another key advantage of our approach is the use of                          potential to shed light on aspects of the underlying cardiotoxicity
perturbation databases such as LINCS and Connectivity map.                                  mechanisms (Lancaster and Sobie, 2016). Whereas these aspects
They constitute great resources for preclinical applications                                fall beyond the goal of our study in presenting our proposed
(Musa et al., 2018) and even have been used extensively to                                  approach, they deserve future consideration in order to reﬁne its
identify novel drug candidates that conﬁrmed their effectiveness                            predictive power, so it does comparison against other multi-target
experimentally (Han et al., 2018). Providing a cheaper alternative                          machine-learning algorithms.
to animal models, computational methods that integrate
transcriptional responses of drugs and their molecular
characteristics, such as proposed, can be used prior to animal
experiments identifying drug cardiotoxicity early in the pre-
                                                                                            DATA AVAILABILITY STATEMENT
clinical phase.                                                                             The full curated dataset, together with a dedicated R package for
    Using transcriptional signatures, molecular descriptors and                             cardiotoxicity prediction, are freely available upon request.
ﬁngerprints, the general methodology proposed in this study
could be further applied to other tissue-speciﬁc side effects and
organs. We presume that our approach can be also extended to
other areas including drug target prediction, where information                             AUTHOR CONTRIBUTIONS
about the multi-label properties of drugs or multi-target
                                                                                            PM planned study, performed analysis and prepared the
properties plays a vital role (Ramsay et al., 2018).
                                                                                            manuscript. AB-O and BR planned the study and prepared
    A current limitation of the database used in this study is the
                                                                                            the manuscript.
absence of isomers (drugs with similar chemical structure, and
hence similar molecular descriptors and ﬁngerprints) with different
safety proﬁles. While we expect such chemicals to have different
transcriptional proﬁles, and therefore to be discriminated by their                         FUNDING
transcriptional features, further analysis is required to test this
hypothesis. Our model demonstrated good generalisation                                      The authors are ﬁnancially supported by a BHF Intermediate
properties under completely new cell lines (Figure 5B). However,                            Basic Science Research Fellowship (to AB-O, FS/17/22/32644), a
cross-platform differences in the acquisition of transcriptome data                         Wellcome Trust Senior Research Fellowship in Basic Biomedical
pose additional challenges for future use, and validation on an                             Sciences (to BR, 100246/Z/12/Z and 214290/Z/18/Z) and the
external dataset of RNAseq expression samples showed a moderate                             European Union's Horizon 2020 research and innovation
loss of prediction accuracy (Figure 5B). In addition, a limiting                            programme under Grant Agreement No. 675451 and 823712
factor in the number of drugs used in this study was the availability                       (CompBioMed project). BR and AB-O also acknowledge
of drug transcriptional proﬁles (rather than information on drug-                           additional support from an Impact for Infrastructure Award of
induced cardiotoxicities), and the release of additional datasets                           the National Centre for the Replacement, Reﬁnement &
would be a valuable resource for future studies. This study is also                         Reduction of Animals in Research (NC/P001076/1). PM is
constrained by the feature space explored, with only 971 of                                 funded by Insilico Medicine Hong Kong Ltd. The funders did
landmark genes analyzed, seven molecular descriptors, and one                               not have a role in the study design, data collection, and decision
type of ﬁngerprints used for model contraction. Inclusion of                                to publish.
information about expression values of other genes or more
comprehensive descriptors and ﬁngerprints might increase the
predictive power of models and bring more insights. Machine-                                SUPPLEMENTARY MATERIAL
learning algorithms, however, are known to be limited in their
ability to provide an interpretation of learnt associations.                                The Supplementary Material for this article can be found online
Mechanistic models coupled with machine-learning-based                                      at: https://www.frontiersin.org/articles/10.3389/fphar.2020.
approaches represent an alternative attractive approach, with the                           00639/full#supplementary-material


REFERENCES
                                                                                            Chawla, N. V., Bowyer, K. W., Hall, L. O., and Kegelmeyer, W. P. (2002). SMOTE:
Aliper, A., Plis, S., Artemov, A., Ulloa, A., Mamoshina, P., and Zhavoronkov, A.               Synthetic Minority Over-sampling Technique. J. Artif. Intell. Res. 16, 321–357.
   (2016). Deep Learning Applications for Predicting Pharmacological Properties                doi: 10.1613/jair.953
   of Drugs and Drug Repurposing Using Transcriptomic Data. Mol. Pharm. 13,                 Cohen, J. (1960). A Coefﬁcient of Agreement for Nominal Scales. Educ. Psychol.
   2524–2530. doi: 10.1021/acs.molpharmaceut.6b00248                                           Meas. 20, 37–46. doi: 10.1177/001316446002000104
Banerjee, P., Dehnbostel, F. O., and Preissner, R. (2018). Prediction Is a Balancing        Cook, D., Brown, D., Alexander, R., March, R., Morgan, P., Satterthwaite, G., et al.
   Act: Importance of Sampling Methods to Balance Sensitivity and Speciﬁcity of                (2014). Lessons learned from the fate of AstraZeneca's drug pipeline: a ﬁve-
   Predictive Models Based on Imbalanced Chemical Data Sets. Front. Chem. 6,                   dimensional framework. Nat. Rev. Drug Discovery 13, 419–431. doi: 10.1038/
   362. doi: 10.3389/fchem.2018.00362                                                          nrd4309
Cai, J., Luo, J., Wang, S., and Yang, S. (2018). Feature selection in machine               D'Amato, G., Luxá n, G., and de la Pompa, J. L. (2016). Notch signalling in
   learning: A new perspective. Neurocomputing 300, 70–79. doi: 10.1016/                       ventricular chamber development and cardiomyopathy. FEBS J. 283, 4223–
   j.neucom.2017.11.077                                                                        4237. doi: 10.1111/febs.13773




Frontiers in Pharmacology | www.frontiersin.org                                        14                                                May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                        Machine Learning Predicts Drug-Induced Cardiotoxicities



Dong, J., Cao, D. S., Miao, H. Y., Liu, S., Deng, B. C., Yun, Y. H., et al. (2015).          Minasny, B., and McBratney, A. B. (2006). A conditioned Latin hypercube method
   ChemDes: An integrated web-based platform for molecular descriptor and                       for sampling in the presence of ancillary information. Comput. Geosci. 32,
   ﬁngerprint computation. J. Cheminform. 7, 60. doi: 10.1186/s13321-015-                       1378–1388. doi: 10.1016/j.cageo.2005.12.009
   0109-z                                                                                    Mladěnka, P., Applová , L., Patočka, J., Costa, V. M., Remiao, F., Pourová , J., et al.
Dutta, S., Chang, K. C., Beattie, K. A., Sheng, J., Tran, P. N., Wu, W. W.,                     (2018). Comprehensive review of cardiovascular toxicity of drugs and related
   et al. (2017). Optimization of an In silico Cardiac Cell Model for                           agents. Med. Res. Rev. 38, 1332–1403. doi: 10.1002/med.21476
   Proarrhythmia Risk Assessment. Front. Physiol. 8, 616. doi: 10.3389/                      Musa, A., Ghoraie, L. S., Zhang, S.-D., Glazko, G., Yli-Harja, O., Dehmer, M.,
   fphys.2017.00616                                                                             et al. (2018). A review of connectivity map and computational approaches
Fabregat, A., Jupe, S., Matthews, L., Sidiropoulos, K., Gillespie, M., Kim, H. K.,              in pharmacogenomics. Brief Bioinform. 19, 506–523. doi: 10.1093/bib/
   et al. (2018). Reactome Pathway Knowledgebase. Nucleic Acids Res. 46, D649–                  bbw112
   D655. doi: 10.1093/nar/gkx1132                                                            Naser, N., Dilic, M., Durak, A., Kulic, M., Pepic, E., Smajic, E., et al. (2017). The
Friedman, J., Hastie, T., and Tibshirani, R. (2010). Regularization Paths for                   Impact of Risk Factors and Comorbidities on The Incidence of Atrial
   Generalized Linear Models via Coordinate Descent. J. Stat. Softw 33, 1–22.                   Fibrillation. Mater. Socio. Med. ScopeMed. Int. Med. J. Manage. Indexing
   doi: 10.18637/jss.v033.i01                                                                   Syst. 29, 231. doi: 10.5455/msm.2017.29.231-236
Greenwell, B., Boehmke, B., Cunningham, J.GBM Developers (2007). Generalized                 Novoselova, N., Wang, J., Pessler, F., and Klawonn, F. (2018). Biocomb: Feature
   Boosted Models: A guide to the gbm package.                                                  Selection and Classiﬁcation with the Embedded Validation Procedures for
Guha, R., Charlop-Powers, Z., and Schymanski, E. Package “rcdk.” 2018.                          Biomedical Data Analysis. https://rdrr.io/cran/Biocomb/
Han, H.-W., Hahn, S., Jeong, H. Y., Jee, J.-H., Nam, M.-O., Kim, H. K., et al.               Onakpoya, I. J., Heneghan, C. J., and Aronson, J. K. (2016). Post-marketing
   (2018). LINCS L1000 dataset-based repositioning of CGP-60474 as a highly                     withdrawal of 462 medicinal products because of adverse drug reactions: a
   potent anti-endotoxemic agent. Sci. Rep. 8, 14969. doi: 10.1038/s41598-018-                  systematic review of the world literature. BMC Med. England 14, 10. doi:
   33039-0                                                                                      10.1186/s12916-016-0553-2
Huang, L. C., Wu, X., and Chen, J. Y. (2011). Predicting adverse side effects of             Passini, E., Britton, O. J., Lu, H. R., Rohrbacher, J., Hermans, A. N., Gallacher, D. J.,
   drugs. BMC Genomics 12, S11. doi: 10.1186/1471-2164-12-S5-S11                                et al. (2017). Human in silico drug trials demonstrate higher accuracy than
Kendir, C., van den Akker, M., Vos, R., and Metsemakers, J. (2018).                             animal models in predicting clinical pro-arrhythmic cardiotoxicity. Front.
   Cardiovascular disease patients have increased risk for comorbidity: A cross-                Physiol. Front. Media S.A. 8, 668. doi: 10.3389/fphys.2017.00668
   sectional study in the Netherlands. Eur. J. Gen. Pract. 24, 45–50. doi: 10.1080/          Prokhorenkova, L., Gusev, G., Vorobev, A., Dorogush, A. V., and Gulin, A. (2018).
   13814788.2017.1398318                                                                        CatBoost: unbiased boosting with categorical features, in: 32nd Conference of
Kuhn, M., Letunic, I., Jensen, L. J., and Bork, P. (2016). The SIDER database of                Neural Information Processing Systems (NeurIPS 2018), Montreal, Canada:
   drugs and side effects. Nucleic Acids Res. 44, D1075–D1079. doi: 10.1093/                    Curran Associates Inc. p. 6639–6649.
   nar/gkv1075                                                                               Ramsay, R. R., Popovic-Nikolic, M. R., Nikolic, K., Uliassi, E., and Bolognesi, M. L.
Lagani, V., Athineou, G., Farcomeni, A., Tsagris, M., and Tsamardinos, I. (2017).               (2018). A perspective on multi-target drug discovery and design for complex
   Feature Selection with the R Package MXM: Discovering Statistically                          diseases. Clin. Transl. Med. 7, 3. doi: 10.1186/s40169-017-0181-2
   Equivalent Feature Subsets. J. Stat. Software 80 (7), 1–25. doi: 10.18637/                Robin, X., Turck, N., Hainard, A., Tiberti, N., Lisacek, F., Sanchez, J.-C., et al.
   jss.v080.i07                                                                                 (2011). pROC: an open-source package for R and S+ to analyze and compare
Lamberti, M., Giovane, G., Garzillo, E. M., Avino, F., Feola, A., Porto, S., et al.             ROC curves. BMC Bioinf. 12, 77. doi: 10.1186/1471-2105-12-77
   (2014). Animal models in studies of cardiotoxicity side effects from antiblastic          Rodriguez, B., Carusi, A., Abi-Gerges, N., Ariga, R., Britton, O., Bub, G., et al.
   drugs in patients and occupational exposed workers. BioMed. Res. Int. 2014,                  (2016). Human-based approaches to pharmacology and cardiology: an
   240642. doi: 10.1155/2014/240642                                                             interdisciplinary and intersectorial workshop. Europace 18, 1287–1298. doi:
Lancaster, M. C., and Sobie, E. A. (2016). Improved Prediction of Drug-                         10.1093/europace/euv320
   Induced Torsades de Pointes Through Simulations of Dynamics and                           Senge, R., del Coz, J. J., and Hüllermeier, E. (2019). Rectifying Classiﬁer Chains for
   Machine Learning Algorithms. Clin. Pharmacol. Ther. U. S. 100, 371–                          Multi-Label Classiﬁcation. arXiv.
   379. doi: 10.1002/cpt.367                                                                 Subramanian, A., Narayan, R., Corsello, S. M., Peck, D. D., Natoli, T. E., Lu, X.,
Lawrence, C. L., Pollard, C. E., Hammond, T. G., and Valentin, J.-P. (2008). In                 et al. (2017). A Next Generation Connectivity Map: L1000 Platform and the
   vitro models of proarrhythmia. Br. J. Pharmacol. 154, 1516–1522. doi: 10.1038/               First 1,000,000 Proﬁles. Cell. Cell Press; 171, 1437–1452.e17. doi: 10.1016/
   bjp.2008.195                                                                                 j.cell.2017.10.049
Lawson, C. A., Solis-Trapala, I., Dahlstrom, U., Mamas, M., Jaarsma, T., Kadam,              Torgo, L. (2013) DMwR [Internet]. [cited 2019 Oct 11]. Available from: http://
   U. T., et al. (2018). Comorbidity health pathways in heart failure patients: A               www.dcc.fc.up.pt/~ltorgo/DataMiningWithR.
   sequences-of-regressions analysis using cross-sectional data from 10,575                  Troncoso, R., Ibarra, C., Vicencio, J. M., Jaimovich, E., and Lavandero, S. (2014).
   patients in the Swedish Heart Failure Registry. PloS Med. 15, e1002540. doi:                 New insights into IGF-1 signaling in the heart. Trends Endocrinol. Metab. 25,
   10.1371/journal.pmed.1002540                                                                 128–137. doi: 10.1016/j.tem.2013.12.002
Lin, E., and Lane, H.-Y. (2017). Machine learning and systems genomics                       Vicente, J., Zusterzeel, R., Johannesen, L., Mason, J., Sager, P., Patel, V.,
   approaches for multi-omics data. Biomark Res. BioMed. Central 5, 2. doi:                     et al. (2018). Mechanistic Model-Informed Proarrhythmic Risk
   10.1186/s40364-017-0082-y                                                                    Assessment of Drugs: Review of the “CiPA” Initiative and Design of a
Lo, Y.-C., Rensi, S. E., Torng, W., and Altman, R. B. (2018). Machine learning in               Prospective Clinical Validation Study. Clin. Pharmacol. Ther. 103, 54–
   chemoinformatics and drug discovery. Drug Discovery Today 23, 1538–1546.                     66. doi: 10.1002/cpt.896
   doi: 10.1016/j.drudis.2018.05.010                                                         Wang, Z., Clark, N. R., and Ma'ayan, A. (2016). Drug Induced Adverse Events
Mak, I. W., Evaniew, N., and Ghert, M. (2014). Lost in translation: animal models               Prediction with the LINCS L1000 Data. Bioinformatics 32, 2338–2345. doi:
   and clinical trials in cancer treatment. Am. J. Transl. Res. 6, 114–118.                     10.1093/bioinformatics/btw168
Mamoshina, P., Vieira, A., Putin, E., and Zhavoronkov, A. (2016). Applications of            Waring, M. J., Arrowsmith, J., Leach, A. R., Leeson, P. D., Mandrell, S., Owen, R. M.,
   Deep Learning in Biomedicine. Mol. Pharm. 13, 1445–1454. doi: 10.1021/                       et al. (2015). An analysis of the attrition of drug candidates from four major
   acs.molpharmaceut.5b00982                                                                    pharmaceutical companies. Nat. Rev. Drug Discovery 14, 475. doi: 10.1038/
Messinis, D. E., Melas, I. N., Hur, J., Varshney, N., Alexopoulos, L. G., and Bai, J.           nrd4609
   P. F. (2018). Translational systems pharmacology-based predictive                         Wishart, D. S., Knox, C., Guo, A. C., Cheng, D., Shrivastava, S., Tzur, D., et al.
   assessment of drug-induced cardiomyopathy. CPT Pharmacometrics Syst.                         (2008). DrugBank: a knowledgebase for drugs, drug actions and drug targets.
   Pharmacol. 7, 166–174. doi: 10.1002/psp4.12272                                               Nucleic Acids Res. 36, D901–D906. doi: 10.1093/nar/gkm958
Miller, D. J., Wang, Y., and Kesidis, G. (2008). Emergent unsupervised clustering            Wright, M. N., and Ziegler, A. (2017). ranger: A Fast Implementation of Random
   paradigms with potential application to bioinformatics. Front. Biosci. U. S. 13,             Forests for High Dimensional Data in C++ and R. J. Stat. Software 77 (1), 1–17.
   677–690. doi: 10.2741/2711                                                                   doi: 10.18637/jss.v077.i01




Frontiers in Pharmacology | www.frontiersin.org                                         15                                                    May 2020 | Volume 11 | Article 639
Mamoshina et al.                                                                                                          Machine Learning Predicts Drug-Induced Cardiotoxicities



Xie, L., He, S., Zhang, Z., Lin, K., Bo, X., Yang, S., et al. (2018). Domain-Adversarial        The remaining authors declare that the research was conducted in the absence of
   Multi-Task Framework for Novel Therapeutic Property Prediction of                            any commercial or ﬁnancial relationships that could be construed as a potential
   Compounds. Bioinformatics 36, 2848–2855. doi: 10.1093/bioinformatics/                        conﬂict of interest.
   btaa063
Zhang, C., Zhou, Y., Gu, S., Wu, Z., Wu, W., Liu, C., et al. (2016). In silico                  Copyright © 2020 Mamoshina, Bueno-Orovio and Rodriguez. This is an open-access
   prediction of hERG potassium channel blockage by chemical category                           article distributed under the terms of the Creative Commons Attribution License (CC
   approaches. Toxicol. Res. 5, 570–582. doi: 10.1039/C5TX00294J                                BY). The use, distribution or reproduction in other forums is permitted, provided the
                                                                                                original author(s) and the copyright owner(s) are credited and that the original
Conﬂict of Interest: PM is associated with Insilico Medicine Hong Kong Ltd,                     publication in this journal is cited, in accordance with accepted academic practice. No
engaged in drug discovery research.                                                             use, distribution or reproduction is permitted which does not comply with these terms.




Frontiers in Pharmacology | www.frontiersin.org                                            16                                                  May 2020 | Volume 11 | Article 639
