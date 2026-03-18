View metadata, citation and similar papers at core.ac.uk                                                                                                                                      brought to you by     CORE
                                                                                                                                             provided by Archivio della ricerca - Università degli studi di Napoli Federico II
                           REVIEWS                                                                                                    Drug Discovery Today  Volume 20, Number 3  March 2015



                                                Teaser This paper focuses on machine-learning approaches in the context of ligand-based
                                                              virtual screening for addressing complex compound classification problems
                                                                                                    and predicting new active molecules.




Reviews  KEYNOTE REVIEW   Machine-learning approaches in drug
                           discovery: methods and applications
                           Antonio Lavecchia                                                                                                              Antonio Lavecchia
                                                                                                                                                          received his PhD in
                                                                                                                                                          pharmaceutical sciences in
                           Department of Pharmacy, Drug Discovery Laboratory, University of Napoli ‘Federico II’, via D. Montesano 49,                    1999 from the University of
                           I-80131 Napoli, Italy                                                                                                          Catania, Italy. During his
                                                                                                                                                          doctoral studies, he
                                                                                                                                                          conducted research in the
                           During the past decade, virtual screening (VS) has evolved from traditional                                                    College of Pharmacy at the
                                                                                                                                                          University of Minnesota
                           similarity searching, which utilizes single reference compounds, into an                                                       (USA) as well as at the IMIM Hospital del Mar
                           advanced application domain for data mining and machine-learning                                                               Research Institute in Barcelona (Spain). At present, he
                                                                                                                                                          is professor of medicinal chemistry and head of the
                           approaches, which require large and representative training-set                                                                Drug Discovery Laboratory of the Department of
                                                                                                                                                          Pharmacy, University of Napoli ‘Federico II’. In 2006,
                           compounds to learn robust decision rules. The explosive growth in the                                                          he was awarded the Farmindustria Prize for Phar-
                           amount of public domain-available chemical and biological data has                                                             maceutical Research. His research focuses on appli-
                                                                                                                                                          cation of computational tools to the design and
                           generated huge effort to design, analyze, and apply novel learning                                                             discovery of bioactive molecules and to the study of
                           methodologies. Here, I focus on machine-learning techniques within the                                                         targeting biological systems of pharmacological in-
                                                                                                                                                          terest.
                           context of ligand-based VS (LBVS). In addition, I analyze several relevant
                           VS studies from recent publications, providing a detailed view of the
                           current state-of-the-art in this field and highlighting not only the
                           problematic issues, but also the successes and opportunities for further
                           advances.


                           Introduction
                           Data mining is defined as the automatic extraction of useful, often previously unknown
                           information from large databases or data sets using advanced search techniques and algorithms
                           to discover patterns and correlations in large pre-existing databases. Through data mining, one
                           derives a model that relates a set of molecular descriptors to biological key attributes, such as
                           efficacy or absorption, distribution, metabolism, and excretion (ADMET) properties. The result-
                           ing model can be used to predict key property values of new compounds, to prioritize them for
                           follow-up screening, and to gain insight into their structure–activity relations (SARs). Data-
                           mining models range from simple, parametric equations derived from linear techniques to
                           complex, nonlinear models derived from nonlinear techniques [1–5]. For data-mining
                           approaches, a major target area within the chemoinformatics spectrum is VS; that is, the
                           application of computational tools to search large databases for new leads with higher probability
                           of strong binding affinity to the target protein. This is also possible without knowing the
                           molecular target or when the reference molecule(s) binds to more than one receptor (e.g., in
                           bioprofile similarity searching). Successful studies have led to the identification of molecules
                           either resembling the native ligands of a particular target or novel compounds [6,7]. VS methods
                           can be classified into structure-based (SBVS) and ligand-based (LBVS) approaches depending on

                             E-mail address: antonio.lavecchia@unina.it.


                           318   www.drugdiscoverytoday.com                    1359-6446/06/$ - see front matter ß 2014 Elsevier Ltd. All rights reserved. http://dx.doi.org/10.1016/j.drudis.2014.10.012
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                              REVIEWS



the amount of structural and bioactivity data available. If the 3D      spectrum of applications for machine-learning methods in com-
structure of the receptor is known, a SBVS method that can be used      puter-aided drug discovery that makes it attractive to review
is high-throughput docking [8], but where the information on the        selected approaches and to highlight their applications.
receptor is scant, LBVS methods [4] are commonly used. Docking             Here, I survey the most popular machine-learning approaches
involves a complex optimization task of finding the most favorable      in the context of LBVS, paying particular attention to novel
3D binding conformation of the ligand to the receptor molecule.         algorithms and methods that have evolved to largely dominate
Being computationally intensive, docking is not suitable for very       the field at present. I concentrate on the developments of these




                                                                                                                                                 Reviews  KEYNOTE REVIEW
large VS experiments. By contrast, LBVS methods, whose goal is to       methodologies over the past few years and highlight the benefits,
search chemical databases to find compounds that best match a           bottlenecks, and successes of each.
given query, are popular because they are computationally inex-
pensive and easy to use. Furthermore, the assumption that struc-        Support vector machines
turally similar molecules exhibit similar biological activity           SVMs, developed by Vapnik and coworkers [30,31], are supervised
compared with dissimilar or less similar molecules is generally         machine-learning algorithms for facilitating compound classifica-
valid. However, it is well known that small modifications of active     tion, ranking and regression-based property value prediction.
compounds can either improve or decrease their potency and that         Typically, SVMs are used for binary property or activity predic-
active and inactive compounds might be similar and distinguish-         tions, for example, to distinguish between drugs and nondrugs
able only by small chemical differences [9]. This situation corre-      [32,33] or between compounds that have or do not have specific
sponds to the presence of ‘activity cliffs’ [10] in the activity        activity [33–35], synthetic accessibility [36], or aqueous solubility
landscape that produce an area of a rugged canyon-like surface          [37]. First, the compound libraries are projected into a high-
[11,12], falling outside the applicability domain of global similari-   dimensional feature space where molecules, represented as de-
ty approaches in LBVS [13]. Thus, LBVS methods have an increas-         scriptor vectors, hopefully become linearly separable, as visualized
ingly important role at the beginning of the drug discovery             in Fig. 1. This projection is achieved via the use of a kernel
projects, especially where little 3D information is available for       function, such as one of the following four families of functions:
the receptor.                                                           linear, polynomial, sigmoid, and radial basis (RBF). The first three
    LBVS approaches are divided broadly into similarity search and      functions are global kernels, and only RBF is a local kernel.
compound classification techniques [14]. Similarity search utilizes     Extensive work has shown that RBF-based SVM outperforms
molecular fingerprints derived from molecular graphs (2D) or            SVM based on the other three kernels and, thus, is used widely
conformations (3D) [15,16], 3D pharmacophore models [17], sim-          [38]. The Gaussian or other polynomial kernel functions are often
plified molecular graph representations [18], or molecular shape        used in LBVS in combination with numerical property descriptors
queries [19–22], compares them in a pair-wise manner with data-         or 2D fingerprints, but simple linear kernels have also been used
base compounds using a similarity metric, and produces a com-           successfully [39]. The choice of SVM kernels and setup of the kernel
pound ranking in the order of decreasing molecular similarity to        parameters are largely dependent on empirical and experimental
reference molecules. From this ranking, candidate compounds are         analysis, because no well-established methods are currently avail-
selected. As a measure of similarity, fingerprint or feature set        able for this. Foody and Mathur showed that the kernel parameters
overlap is quantified using similarity coefficients, most frequently    and the error penalty factor, C, defined by the user, rather than the
the Tanimoto coefficient, defined as Nab/(Na + Nb – Nab), where Na      class of the chosen kernels, are the decisive factors in the perfor-
and Nb are the number of features/bits set in the fingerprint of        mance of SVM [40].
compounds a and b, respectively, and Nab is the number of                  Once linearly separable, the two classes of compound can be
features/bits set in both fingerprints of a and b.                      separated in this feature space by a hyperplane. In fact, there is an
    Compound classification techniques are divided further into         infinite number of such hyperplanes and SVM chooses the hyper-
basic classification methods, such as clustering and partitioning       plane that maximizes the margin between the two classes on the
(for which many different algorithms exist), and machine-learn-         assumption that the larger the margin, the lower the error of the
ing approaches [23,24], such as support vector machines (SVM),          classifier when dealing with unknown data. The hyperplanes that
decision trees (DT), k-nearest neighbors (k-NN), naı̈ve Bayesian        define such margins are called ‘support hyperplanes’, and the data
methods and artificial neural networks (ANN), which are becom-          points that lie on these hyperplanes are the ‘support vectors’
ing increasingly popular in LBVS. The goal of all these techniques      (Fig. 1). In the case of nonseparable classes, which are common,
is to predict compound class labels (e.g., active versus inactive) on   the soft-margin hyperplane is applicable, which maximizes the
the basis of models derived from training sets, as well as to provide   margin while keeping the number of misclassified samples mini-
a ranking of database compounds according to the probability of         mal.
activity [25]. In addition, selection of compounds for the assembly        In LBVS, the scores derived by a SVM classification have also
of target-focused compound libraries is also possible [26]. The first   been successfully used to rank database compounds according to
application of machine learning in drug discovery was substruc-         their decreasing probability of activity [35,41]. The signed distance
tural analysis (SSA), which was described by Cramer et al. as a tool    between a candidate compound and the hyperplane can be used
for the automated analysis of biological screening data [27]. Ma-       for such a ranking. To further improve the SVM ranking, which is
chine learning is now an active area of research in computer            generally undervalued compared with the tendency by SVMs to
science, with the increasing availability of big data collections       optimize the classification performance, two studies have intro-
of all sorts prompting interest in the development of novel tools       duced specialized ranking functions for VS that utilize optimiza-
for data mining [28,29]. Thus, taken together, there is a broad         tion functions to minimize the ranking error [42,43].

                                                                                                              www.drugdiscoverytoday.com   319
                           REVIEWS                                                                                              Drug Discovery Today  Volume 20, Number 3  March 2015



                                            (a)                                                          Φ        (b)




                                                                             Active                                                     e          Active
                                                                             compounds                                               lan           compounds
                                                                                                                                   rp




Reviews  KEYNOTE REVIEW
                                                                                                                                 pe
                                                                                                                               Hy




                                                                                                                                                     in
                                                                                                                                                   rg
                                                                                                                                                 Ma
                                                  Inactive                                                              Inactive
                                                  compounds                                                             compounds


                                                                Input space                                                         Feature space
                                                                                                                                                          Drug Discovery Today


                           FIGURE 1
                           Projection into high-dimensional feature space. Using a mapping function F, active (empty gray points) and inactive (filled pink points) compounds that are not
                           linearly separable in low-dimensional input space L (a) are projected into high-dimensional feature space * (b) and separated by the maximum-margin
                           hyperplane. Points intercepted by the dotted line are called ‘support vectors’ (circled points).


                              A variety of new kernel functions have been introduced for                     ontology information) was not necessarily the most reliable.
                           SVMs, including both ligand and target kernels that capture rather                Bajorath and colleagues [53] suggested that simplified strategies
                           different information for similarity assessment [44–46], such as                  for designing target–ligand SVM kernels should be used because
                           graph or descriptor similarity (compounds) and sequence or bind-                  varying the complexity of the target kernel does not influence the
                           ing site similarity (target proteins). For example, graph kernels                 identification of ligands much for virtually deorphanized targets.
                           [47,48], that enable one to compute the overall similarity between                Hence, predicting protein–ligand association is dominated by the
                           labeled graphs, have the advantage of enabling similarity mea-                    ligand neighborhood [53]. Meslamani et al. [54] proposed that the
                           surement without the need to compute or store a vector represen-                  use of kernel functions, taking into account true 3D cavity descrip-
                           tation of the compounds. However, they are computationally                        tors rather than simple sequence-based target, slightly enhances
                           expensive and necessitate parameter determination. The Tani-                      the accuracy of the models to discriminate true target–ligand
                           moto kernel [49], defined in accordance with the popular Tani-                    complexes from false pairs. Recently, newly designed kernel func-
                           moto coefficient, is widely applied to molecular fingerprints.                    tions have been introduced that compare compound pairs based
                           Using different fingerprint representations or descriptor vectors                 on the ‘matched-molecular pairs’ [55]. These kernel functions
                           of molecules, the comparison of different compound properties is                  capture chemical transformation and core structure information
                           possible. In addition, the Tanimoto kernel is parameter free.                     for pairs of compounds to predict ‘activity cliffs’, that is, structur-
                           Furthermore, kernel functions that consider the 3D structure of                   ally similar compounds having large potency differences, from
                           compounds have been developed. For example, the pharmaco-                         which SAR determinants can be deduced.
                           phore kernel [50], which focuses on three-point pharmacophores                       A new development of SVM research is the introduction of
                           in 3D space, outperforms fingerprint representations of pharma-                   hybrid techniques, according to which multiple machine-learning
                           cophores in SVM calculations [50]. Different kernel functions [51]                methods are combined to improve the quality of predictions. For
                           have been introduced for molecular representations at different                   example, Plewczynski [56] proposed the ‘brainstorming ap-
                           levels, ranging from 1D SMILES strings and 2D bond graphs to 3D                   proach’, which effectively combines different powerful supervised
                           atom coordinates. However, Azencott et al. overall showed that the                machine-learning methods (i.e., SVM, random forest, neural net-
                           2D kernel functions for feature vectors outperform kernel func-                   works, and DT), trained on an initial set of active compounds, into
                           tions designed for higher-dimensional compound representations                    a single metapredictor that can be used to search for unknown
                           [51]. Ligand and target kernels have also been combined in the so-                inhibitors. This metapredictor approach achieved higher perfor-
                           called ‘target–ligand kernel’ [52,45], where the similarity in target–            mance than any single method used in consensus. Similarly,
                           ligand space is expressed as the tensor product of pairwise ligand                Cheng et al. [57] introduced a new method to classify cytochrome
                           and target similarities. Interestingly, the most precise protein                  P450 inhibitors and non-inhibitors by combining different single
                           kernel (based on sequence similarity, structural similarity, or                   machine-learning classifiers algorithms, including SVM, DT, k-NN,

                           320   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                REVIEWS



and naı̈ve Bayesian classification, fused in a back-propagation          to take), starting with the first question from the root node. In the
artificial neural network (BP-ANN) algorithm. The overall perfor-        example in Fig. 2a, an unknown compound will be classified with
mance of the newly developed combined classifier was found               target property YA, if it fulfills a certain condition for molecular
superior to that of three classic fusion techniques (mean, maxi-         descriptor X1. Otherwise, molecular descriptor X2 of the unknown
mum, and multiply), and led to improvements in predictive                compound is checked at the next step. If the value is less than 1,
accuracy.                                                                the unknown compound will be marked with target property YA. If
   Xie et al. [58] focused on the application of two-stage SVM and       not, the unknown will be given the label of target property YB.




                                                                                                                                                   Reviews  KEYNOTE REVIEW
docking calculations for searching novel c-Met tyrosine kinase              DTs are generally formed in a top-down manner and the tree
inhibitors from 18 million compounds. The combined approach              construction process focuses on selecting the best test conditions
considerably increased hit rates and enrichment factors of active        to expand the extremities of the tree. The quality of the test
compounds compared with the individual methods. The authors              conditions (i.e., the conditions used to split the data at the node)
identified 1000 top-ranked virtual hits, with eight of the 75            is usually determined by the ‘purity’ of a split, which is often
selected hits tested active (hit rate 10.7% after additional selec-      computed as the weighted average of the purity values of each
tion). In a recent paper, Meslamani et al. [59] presented an auto-       branch, where the weights are determined by the fraction of
mated workflow, PROFILER, using several methods to predict               examples that follow that branch. The metrics (e.g., information
active compounds for different targets. The protocol used four           gain) used to select the best test generally prefer test conditions
ligand-based (SVM classification, SVR affinity prediction, nearest       that result in a balanced tree, where purity is increased for most of
neighbors interpolation, and shape similarity) and two structure-        the examples, over test conditions that yield high purity for a
based approaches (docking and protein–ligand pharmacophore               relatively small subset of the data but low purity for the rest [71].
match) in series, according to well-defined ligand and target            Entropy, information-gain ratio [72], or Gini diversity index [73]
property checks. The workflow successfully recovered the main            can be used as measure for the best classification. Thus, rare cases,
targets of 189 clinical candidates in 72% of the cases and enabled       which correspond to high purity branches covering few examples,
the deciphering of previously unknown cross-reactivities of some         will often not be included in the decision tree.
drug candidates to unrelated targets.                                       DT models are simple to understand, interpret, and validate.
   New techniques similar to SVMs have also appeared recently in         However, their predictions are known to suffer from high variance.
the field of chemoinformatics. For example, Tipping [60] intro-          Often a small change in the data can result in a different series of
duced the relevance vector machines (RVMs), a Bayesian infer-            splits, complicating the interpretation. This instability is the result
ence-based machine-learning method, which has an identical               of the hierarchical nature of the process: the effect of an error in
functional form to SVM, but provides probabilistic classification.       the top split is disseminated down to all the splits below. In
This methodology has also been successfully applied to LBVS [61].        addition, the structure of DT is sensitive to small changes in the
                                                                         training data. The DT learning process is significantly affected if
Decision tree                                                            the training data set size is small. By contrast, a huge training set
DT comprises a set of ‘rules’ that provide the means to associate        might introduce overfitting of the tree. Therefore, it is recom-
specific molecular features and/or descriptor values with the ac-        mended to maintain a moderate training data size, a height
tivity or property of interest. The DT approach has been applied to      balance tree structure with a moderate number of levels, and
problems such as designing combinatorial libraries, predicting           provision for heuristically improving the classification accuracy
‘drug-likeness’, predicting specific biological activities, and gener-   by adding or removing subtrees at the lowest level. The perfor-
ating some specific compound profiling data. This method is used         mance of a DT also depends on the proper selection of a sequence
not only for the identification of substructures that discriminate       of splitting attributes of the training set for different levels in the
activity from nonactivity within a given compound database [62],         hierarchy. The splitting attributes need to be sorted according to
but also for the classification of chemical compounds into drug          decreasing order of merit or importance. It is essential that the
and nondrug [63]. DTs are also used to predict ADME/Tox proper-          most important attribute is used for splitting at the root node, and
ties, such as absorption [64,65], distribution [66], solubility or       the next in the rank for the immediate descendants of the root,
permeability of drugs [67], P-glycoprotein [68] or blood–brain           and so on.
barrier (BBB) penetration [69], and metabolic stability [70].
   A DT is commonly depicted as a tree, with the root at the top         Ensemble methods
and the leaves at the bottom, as displayed in Fig. 2a. Starting from     A common process to limit high variance is pruning of the tree
the root, the tree splits from the single trunk into two or more         using either model complexity parameters or cross-validation.
branches. Each branch itself might further split into two or more        Generally, a single DT does not provide a high-performance mod-
branches. This continues until a leaf is reached, which is a node        el. Ho proposed the use of an ensemble of DTs, each created using a
that is not further split. The split of a branch is referred as an       subset of the total descriptor set to increase the variance of the
internal node of the tree. The root and leaves are also referred to as   predictions, which he called the ‘random decision forest’ [74].
nodes. Each leaf node is assigned with a target property, whereas a      Ensemble techniques, such as bagging [75], boosting [76], and
nonleaf node (root or internal node) is assigned with a molecular        stacking [77], are better predictors than an individual constituent
descriptor that becomes a test condition with branches out into          learner and benefit from variability in the ensemble members, and
groups of differing characteristics. An unknown compound is              so they take advantage of the variance of DTs. The modern
classified based on the leaf node that it reaches after going through    adaption of the random decision forest, the random forest (RF)
a series of questions (nodes) and answers (deciding which branches       algorithm developed by Breiman [78], introduced bagging and

                                                                                                                www.drugdiscoverytoday.com   321
                           REVIEWS                                                                                                     Drug Discovery Today  Volume 20, Number 3  March 2015




                                              (a)                                                                                                          Leaf nodes

                                                                                                                                                           Split nodes
                                                                                               Molecular
                                                                                               descriptor

                                                                                                      X1




Reviews  KEYNOTE REVIEW
                                                                              Yes                                          No      Molecular
                                                                                                                                   descriptor

                                                                YA                                                                      X2
                                                                                                                           <1                           ≥1


                                                                                                                      YA                                     YB


                                              (b)
                                                                                    Input sample                Xi




                                                      Tree1                                                                                  TreeB




                                                                                                 Tree2




                                           K1(xi)

                                                                                                                                                             kB (xi)


                                                                                                      k2 (xi)


                                                                                                   Voting/averaging


                                                                                     Response                ki
                                                                                                                                                                   Drug Discovery Today


                           FIGURE 2
                           Decision tree. (a) The diagram displays a 2D structure with a single root node, followed by a set of yes/no decisions (binary splits) that finally result in a set of leaf
                           nodes. For classification, a test event is passed from the root node down the tree and will end up in a certain leaf node depending on how it responded to the
                           various split criteria. The event is then classified according to the class label of this leaf node. In the example, molecules with target properties YA and YB are
                           classified based on two descriptors, X1 and X2. (b) A general architecture of a random forest (RF). Tree structures indicate yes/no rules at each branching, with the
                           associated subspace partitioning of a hypothetical 2D space shown. Individual predictions from all trees are collected and combined as a single ensemble
                           prediction by voting (for classification) or averaging (for regression).



                           subset selection at each node of the DT to increase further predic-                       of each tree, approximately one third of the cases are left out of the
                           tion variance. RF is an ensemble classifier comprising many DTs                           selection and this becomes the out-of-bag cases that are used as a
                           (Fig. 2b). Many classification trees are grown during training. A                         test set. The classification performance of the test set is evaluated
                           training set is created for each tree by random sampling with                             based on the out-of-bag error rates. Features will not be deleted
                           replacement from the original data set. During the construction                           based on one decision or one tree, but many trees will decide and

                           322   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                 REVIEWS



confirm elimination of features. Another positive characteristic of     choice for training sets with reliable structures, and RF, where
RF is that it is applicable to high-dimensional data with a low         noise is expected.
number of observations, a large amount of noise, and high corre-
lated variables. Moreover, RF is less prone to overfitting and can      Naı̈ve Bayesian classifier
handle the problem of imbalanced classes. RF algorithms can also        Naı̈ve Bayesian classifiers are frequently used in chemoinformatics
be used for regression, but their advantages are less clear.            both alongside or compared against other classifiers, generally for
   RF models have been proved to further increase the LBVS              predicting biological rather than physicochemical properties.




                                                                                                                                                    Reviews  KEYNOTE REVIEW
performance of individual DTs. Moreover, RF has attractive prop-        Practical applications of these methods have been carried out
erties that have previously been found to improve the prediction        not only in the VS field, but also in other areas, such as the
of quantitative SAR (QSAR) data [79]. These properties include          prediction of the toxicity of the compound [86], phospholipidosis
relatively high accuracy of prediction, built-in descriptor selec-      mechanism [87], and protein target and bioactivity classification
tion, and a method for assessing the importance of each descriptor      for drug-like molecules [88,89]. It is in principle possible to use
to the model. Tong and coworkers [80] published a similar meth-         naı̈ve Bayesian classifiers for regression [90], but this is rarely seen
od, called Decision Forest, which uses a different set of descriptors   in chemoinformatics.
to build diverse accurate decision tree models. This method was            Bayesian methods are based on Bayes’ theorem, which gives a
applied to mining estrogen receptor binders from a data set of          mathematical framework for describing the probability of an event
57 000 molecules.                                                       that might have been the result of any of two or more causes [91]
   RF has also found applications in the area of post dock-scoring      (Eqn. (1)):
functions and predicting protein–ligand binding affinity. For ex-
                                                                                   PðB=AÞPðAÞ
ample, in a recent study by Ballester and Mitchell [81], the scoring    PðA=BÞ ¼                                                             (1)
                                                                                      PðBÞ
function (RF-Score) derived from the machine-learning method
yielded a high correlation (R2 = 0.953) for a large training set of        This equation describes the probability P for state A existing for a
1105 protein–ligand complexes. Teramoto and Fukunishi used a            given state B. To calculate the probability, Bayes used the probability
RF classifier to predict the root mean square deviation (rmsd) of a     of B existing given that A exists, multiplied by the probability that A
docked conformation from the bioactive conformation [82]. The           exists, and normalized by the probability that B exists. This admit-
authors used 100 protein–ligand crystal structures, and produced        tedly complicated explanation can be interpreted as follows: for an
100 decoys for each ligand using AutoDock. Descriptors for the RF       existing state B, what is the probability that state B is caused by state
classification were generated using 11 scoring functions. The RF        A? The importance of this theorem is that probabilities can be
classifiers predicted which poses were within 2.0 Å rmsd of the X-     derived without specified knowledge about P(A/B), if information
ray coordinates for 90% of cases, whereas the performance of the        about P(B/A), P(A), and P(B) is available. The essence of the Bayesian
individual scoring function varied from 26% to 76%.                     approach is to provide a mathematical rule explaining how a
   In 2005, Springer and coworkers [83] presented PostDOCK, a           hypothesis changes in light of new evidence [92]. In a Bayesian
post-processing filter to distinguish true binding protein–ligand       analysis, a set of observations should be seen as something that
complexes from docking artifacts generated by the popular dock-         changes opinion. In other words, Bayesian theory allows scientists
ing program DOCK 4.0.1 [84]. PostDOCK uses biochemical                  to combine new data with their existing knowledge or expertise. A
descriptors to characterize the protein–ligand interaction, includ-     Bayesian method can be used to model the dependencies between
ing vdW and electrostatic terms from the DOCK scoring function,         variables that directly influence each other, which are usually few.
solvent accessible surface area (SASA) terms, and hydrogen bond-        The rest of the variables are assumed conditionally independent.
ing, metal binding, lipophilic, and rotatable bond terms from the          Although the Bayesian idea has been used for many years, its
ChemScore scoring function. The authors used a RF classifier to         popularity as a tool within drug discovery and structure–activity
separate the binding and the nonbinding ligands from a test set of      analysis is only recent. Bayesian classifiers [93] are increasingly
44 structurally diverse protein targets, and showed that PostDOCK       being used given their versatility, robustness, and ease of use. In
was able to outperform both the DOCK and ChemScore scoring              LBVS, Bayesian modeling methods are applied to predict the
functions.                                                              probability that a compound represented by a descriptor vector
   Furthermore, Sato and coworkers [85] found that SVM, ANN,            is active [i.e., the probability of activity P(A/B) given descriptor
and RF models could outperform GlideScore when at least five            representation B]. From known active (A) and inactive (Z) training
crystal structures [protein kinase A (PKA), Src, cathepsin K, car-      compounds, the conditional probability distributions P(B/A) and
bonic anhydrase II, and HIV-1 protease] were used for model             P(B/Z) given representation B are estimated, respectively. There-
building. SVM produced peak performance models using 20 crystal         fore, Bayesian classifiers are also well suited for ranking of com-
structures, whereas ANN models depended on the choice of com-           pound databases with respect to probability of activity. The biggest
plexes. The authors also looked at screening efficiencies of ma-        weakness is that the naı̈ve Bayesian model is inappropriate in cases
chine learning-derived models for targets where only a few crystal      where there are strong conditional dependencies between vari-
structures are currently available and enriched these training sets     ables. However, there are a surprisingly large number of cases in
with docked poses of active compounds. In this scenario, the SVM        which it does well, partly because the classifications made can still
models did not show significant learning effects, whereas RF            be optimal, even if the probability estimations are inaccurate
models performance was improved dramatically, because RF                because of feature dependence.
is known as a statistical method robust against data with noise            Another Bayesian approach adapted for LBVS is the binary
(e.g., incorrect docked poses). Thus, SVM should be a method of         kernel discrimination [94], which makes use of binary fingerprint

                                                                                                                www.drugdiscoverytoday.com   323
                           REVIEWS                                                                                              Drug Discovery Today  Volume 20, Number 3  March 2015



                           representations and, unlike Bayesian classification, utilizes a Par-             Furthermore, molecular similarity-based clustering has been inte-
                           zen-window technique to evaluate the joint distributions, thus                   grated with Bayesian models of bioactivity to include activity
                           making no assumption of independence of individual features.                     information in the structural organization of biological screening
                           However, there has been a clear trend to utilize not individual                  data [99].
                           Bayesian classifiers, but combined multitarget classifiers or Bayes-
                           ian networks [95], which significantly improve the classification                k-Nearest neighbors
                           accuracy. Bayesian networks are directed acyclic graphs, in which                The k-NN algorithm is a simple and intuitive method to predict the




Reviews  KEYNOTE REVIEW
                           each node is annotated with quantitative probability information.                class [100], property [101], or rank [102] of a molecule based on
                           They are constructed by selecting a set of variables that define the             nearest training examples in the feature space. k-NN is a kind of
                           nodes of the network. The nodes are connected via directed links                 instance-based learning or lazy learning, where the function is
                           that indicate their inheritance, and each node has a conditional                 only approximated locally and all calculations are deferred until
                           probability distribution that quantifies the effect of the parents on            classification (Fig. 4). k-NN can also be used for regression. It is one
                           the node. The graphics in Fig. 3a shows a naı̈ve Bayesian classifier,            of the simplest machine-learning algorithms. A molecule is classi-
                           in which the arrows point from the label Y to the sample space X,                fied by a majority vote of its neighbors, with the molecule being
                           indicating assumption of knowledge of the sample distribution                    assigned to the class most common among its k nearest neighbors.
                           under the label. Furthermore, absence of arcs among all random                   k is a positive integer, typically small. If k = 1, then the molecule is
                           variables indicates that all random variables are mutually inde-                 simply assigned to the class of its nearest neighbor. In binary
                           pendent given the class (conditional independence). The depen-                   classification problems, it is helpful to choose k to be an odd
                           dencies between attributes, which are missing in naı̈ve Bayesian                 number to avoid tied votes. The same method can be used for
                           classifiers, are added in the Bayesian network shown in Fig. 3b.                 regression by simply assigning the property value of the object to
                              A recent development of Bayes’ methods applied to LBVS is the                 be the average of the values of its k nearest neighbors. However, it
                           Bayesian model averaging, a technique recently introduced in the                 can be useful to weigh the contributions of the neighbors, such
                           machine-learning world [96] and that has now also found appli-                   that the nearer neighbors contribute more to the average than the
                           cation in VS in a paper published by Angelopoulos et al. [97]. In                more distant ones; a procedure for doing this was published by
                           this study, the authors compared Bayesian model averaging to                     Nigsch et al. [103]. The neighbors are taken from a set of molecules
                           SVM and ANN for the prediction of protein pyruvate kinase                        for which the correct classification (or, in case of regression, the
                           activity using DRAGON descriptors. Bayesian models were aver-                    value of the property) is known. This can be regarded as the
                           aged over an ensemble of compound classification trees, and it was               training set for the algorithm, although no explicit training phase
                           found that the resulting models were interpretable, in addition to               is required. To identify neighbors, the objects are represented by
                           showing the performance was at least as good if not better than                  position vectors in the multidimensional feature space. Usually
                           SVM and ANN. Furthermore, Abdo et al. [98] introduced a novel                    Euclidean distance is adopted, although other distance measures,
                           similarity-based VS approach based on a Bayesian inference net-                  such as the Manhattan or Mahalanobis distance, could in principle
                           work (BIN), where the features carry different statistical weights,              be used instead. The Euclidean distance is the square root of the
                           with features that are statistically less relevant being deprioritized.          sum of squares differences between descriptor values, whereas
                           In this study, retrieval of active compounds from each of 12                     the Manhattan distance, city-block, or Hamming, represents the
                           activity data sets derived from the MDL Drug Data Report (MDDR)
                           database was increased by 2–4% in absolute terms (or approxi-
                           mately 8–10% in relative terms) using a variety of circular count                   (a)                                   (b)
                           fingerprint-based methods, compared with the benchmark Tani-
                           moto coefficient. This result still suggests the importance of                      X2                                      X2
                           considering mutual dependencies of features in the VS task.



                              (a)                                   (b)                                                                                               K=1
                                                                                                                                                                      K=3
                                               Y                                        Y                                                                             K=5




                                 X1       X2             Xn               X1      X2                Xn                                          X1                                         X1
                                                                                                                                                                            Drug Discovery Today


                                                                                    Drug Discovery Today    FIGURE 4
                                                                                                            k-Nearest neighbors. (a) 2D data set showing points belonging to two classes
                           FIGURE 3                                                                         (class 1: pink points; class 2: blue points). The green point is a new data point
                           Bayesian networks. (a) A naı̈ve Bayesian classifier. The arrows point from the   to be classified. (b) The simple nearest-neighbor technique (k = 1) classifies
                           label Y to the sample space X, indicating assumption or knowledge of the         the green point as class 1 because it is closest to a pink point (innermost
                           sample distribution given the label. Furthermore, absence of arcs between all    dashed circle). If k = 3, it will again be assigned to the pink class because there
                           pairs of random variables indicates that all random variables are mutually       are two pink points and one blue point inside the inner circle. If k = 5, it is
                           independent given the class (conditional independence). (b) Bayesian             assigned to the blue class because there are three blue points and two pink
                           network that captures interattribute dependencies.                               points in the outer circle.

                           324      www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                  REVIEWS



distance between points in a city road grid, and examines the              functions used as inhibitors (Fig. 5d). Sometimes, purely linear
absolute differences between the coordinates of a pair of feature          functions are also used for this purpose, especially in output layers.
vectors. Mahalanobis distance takes the distribution of the points         The process of adjusting weights and biases, from supplied data, is
(correlations) into account, and is a useful way of determining the        called ‘training’ and the used data, the ‘training set’. The process of
similarity of a set of values from an unknown sample to a set of           training an ANN can be broadly classified into two categories: (i)
values measured from a collection of known samples. The Maha-              supervised learning, which requires using both the input and the
lanobis distance is the same as the Euclidean distance if the              target values for each sample in the training set [111,112]. Tasks




                                                                                                                                                     Reviews  KEYNOTE REVIEW
covariance matrix is the identity matrix. A major difficulty is in         that fall within this paradigm are pattern recognition, classifica-
the construction of a distance measure that reflects a useful metric       tion (clustering), function approximation, and prediction. The
of similarity. A poor choice of distance metrics might result in           most common algorithm in this group is the back-propagation,
meaningless classifications. However, no rationale, except empir-          used in the MLP, but it also includes most of the training methods
ical analysis, seems to exist in choosing distance metrics.                for recurrent networks, time delay networks, and RBF networks;
   The k-NN algorithm is sensitive to the local structure of the data.     and (ii) unsupervised learning, which is used when the target
Thus, it is ideal for calculating properties with strong locality, as is   pattern is not completely known. It includes the methods based
the case with protein function prediction [104]. Although intui-           on the adaptive resonance theory (ART) and SOM. Tasks that fall
tive, the k-NN approach does have limitations. First, because only k       within this paradigm are general estimation of problems such as
neighbors are used to predict a new compound, this method is               pattern recognition, clustering, estimation of distributions, com-
sensitive to noisy data. A single misclassified training datum could       pression, and filtering.
cause a new molecule to be predicted incorrectly. By extension,               Back-propagation, which is applied to MLPs, is the most popular
irrelevant descriptors will likewise lead to spurious predictions. In      and well-studied training algorithm [117]. It is a gradient-descen-
addition, the predicted value can never be lower or greater than           dent method that minimizes the mean-square error of the differ-
the minimum and maximum activity in the training set.k-NN has              ence between the network outputs and the targets in the training
been used for predicting the activity of anticonvulsants and dopa-         set.
mine D1 antagonists [105], the inhibition of protein kinases [106],           Nonlinear function approximation is the most important ap-
the psychoactivity of cannabinoid compounds [107], the activity            plication of multilayer neural networks. It has been proved that a
of steroid, anti-inflammatory and anticancer drugs [108], and of           two-layer neural network can approximate any continuous func-
estrogen receptor agonists [109].                                          tion, within any arbitrary pre-established error, provided that it
                                                                           has a sufficient number of neurons in the hidden layer. This is the
Artificial neural networks                                                 so-called ‘universal approximation property’. A general and some-
ANNs are the most popular and deeply studied techniques in soft            times problematic feature of ANN simulations is that the resulting
computing. In medicinal chemistry, ANNs have been applied in               classification models can usually not be interpreted or explained in
compound classification, QSAR studies, primary VS of com-                  physical or chemical terms (a situation often referred to as the
pounds, identification of potential drug targets, and localization         ‘black box’ character of ANNs). By contrast, a major advantage of
of structural and functional features of biopolymers [110–113].            ANNs is their ability to capture and model nonlinear relations.
ANN techniques have been also used in the fields of robotics,
pattern identification, psychology, physics, computer science,             Kohonen’s SOMs and counterpropagation ANNs
biology, and others [113–116].                                             Kohonen’s SOMs comprise connected nodes that have an associ-
    ANNs arose as an attempt to model brain structure and func-            ated vector that corresponds to the input data (i.e., the molecular
tioning. However, in addition to any neurological interpretation,          descriptors) in the map. A simple Kohonen’s SOM network is
they can be considered as a class of general, flexible, nonlinear          presented in Fig. 6a. As can be seen, the map is an ordered array
regression models [117]. The network comprises several simple              of neurons. In the example, the map is a rectangle. However, the
units, called neurons, arranged in a certain topology, and con-            map can be a line, a circle, a hexagonal structure, or a multidi-
nected to each other. Neurons are organized into layers. Depend-           mensional structure of any desired shape. Once a map is con-
ing upon their position, layers are called input layers, hidden            structed, it must be trained to group similar items together, a
layers or output layers. An ANN can contain several hidden layers.         process called ‘clustering’. The SOM is trained using a combination
If, in an ANN, neurons are connected only to those in the follow-          of neighborhood size, neighborhood up-date parameters, and a
ing layers, it is called a feed-forward network (Fig. 5a). In this group   weight-change parameter. In molecular clustering, descriptor vec-
are included multiplayer perceptrons (MLP), radial basis function          tors are calculated for test molecules and SOM nodes are assigned
(RBF) networks, and Kohonen’s self-organizing maps (Kohonen’s              corresponding vectors, initially with random values. Then, each
SOM). By contrast, if recursive or feed-back connections exist             test molecule is mapped to the node having the smallest distance
between neurons in different layers, the network is called recurrent       to its descriptor vector in chemical space. The neuron closest in
(Fig. 5b). Elman and Hopfield networks are classic examples of             distance to the input is declared the winner (Fig. 6b). During the
recurrent topologies. A typical neuron comprises a linear activator        learning phase, vectors of machining nodes and connected neigh-
followed by a nonlinear inhibiting function (Fig. 5c). The linear          boring nodes are changed and made more similar to the one of the
activation function yields the sums of weighted inputs plus an             test molecule. This creates groups of similar nodes that match test
independent term, so-called ‘bias’, b. The nonlinear inhibiting            molecules having similar descriptor vectors. The learning process
function attempts to arrest the signal level of the sum. Step,             continues by gradually reducing the connection weights and value
sigmoid, and hyperbolic tangent functions are the most common              adjustments of neighboring nodes. These calculations generate

                                                                                                                  www.drugdiscoverytoday.com   325
                           REVIEWS                                                                                                                            Drug Discovery Today  Volume 20, Number 3  March 2015



                                              (a)                                                                                           (b)
                                                                               Outputs                                                                                Outputs
                                                              y1               y2                                yn                                         y1        y2                      yn

                                                                                                                                                                               •   •    •
                                                                                      •        •       •                   Output layer
                                                      w3




Reviews  KEYNOTE REVIEW
                                                                                      •       •        •                                                                       •   •    •


                                                      w2                                                                   Hidden layer
                                                                                      •       •        •                                                                       •   •    •



                                                      w1

                                                                                          •       •        •               Input layer                                         •   •    •




                                                              x1               x2                                xn                                         x1        x2                      xn
                                                                               Inputs                                                                                 Inputs


                                              (c)
                                                                          x1                                          Linear               Nonlinear
                                                                                                           wi1        activator            inhibitor


                                                                      x2

                                                                                              wi 2                                                 θi
                                                                                                                                                                 yi


                                                                                                                             f (•)         a(•)

                                                                                                           win
                                                                          xn
                                                                                                                      b1
                                              (d)

                                                                                              1            f≥0                                          1                                               2
                                                                    a      a (f ) =                                               a      a(f ) =                               a        a (f ) =              –1
                                                                                              0 Otherwise                                          1 + e–λf                                        1 + e–λf
                                                                1                                                             1                                            1

                                                                                                   f                                                    f                                           f
                                                                                                                                                                                   –1
                                                                    (i)                                                           (ii)                                     (iii)
                                                                                                                                                                                            Drug Discovery Today


                           FIGURE 5
                           Artificial neural networks. (a) Example of a multilayer feed-forward neural network. For the ith layer of links, the symbols w(i), x(i), and y(i) represent a vector of
                           weights between the layers, inputs of nodes at one layer, and output at the output layer, respectively. (b) Example of a recurrent neural network, which contains
                           feedback from the outputs to the inputs and its outputs are determined by the current inputs and by the preceding outputs. When organized in layers, there are
                           interconnections between neurons in the same layer and between nonconsecutive layers. (c) Logical scheme of a neuron as a perceptron. wij are the efficacies of
                           synapses coming into neuron i, represented by the large circle. xj are 1–0 variables representing the arrival or non-arrival of a spike along the presynaptic axon
                           connecting neuron w to i. Integration function f(.) is the postsynaptic potential and activation function a(.) is the decision function of the neuron. If the neuron will
                           (will not) fire, yi will take the value 1 (0). The neuronal model also includes an externally applied bias, denoted b1, which has the effect of increasing or decreasing
                           the net input of the activation function, depending on whether it is positive or negative, respectively. (d) Typical inhibiting functions: (i) step, (ii) sigmoid, and (iii)
                           hyperbolic tangents.




                           326    www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                    REVIEWS



   (a)                                         (b)                              layer containing the values of the properties to be predicted. The
                                                                                number of Grosberg layers is equal to the number of classes. The
   Output                                                    2                  learning in CP-ANN has an additional step. The first step runs in
   layer
                                                              1                 the input layer and is the same as in SOM (i.e., the objects are
                                                                                arranged into the map accordingly to similarity relations among
                                                                                them). In the second step of learning, the positions of objects are
                                                                                projected from the input layer to the output layer and the weights
                             Weights




                                                                                                                                                       Reviews  KEYNOTE REVIEW
                                                                                there are modified to become equal to corresponding output
                                                                                values. The reader can find more details about architecture and
                           Input                                                learning strategy of SOM and CP-ANN in many textbooks and
                X1    Xn   layer                                                articles [122–124]. For instance, Kohonen’s maps and CP-ANNs
                                                         Drug Discovery Today   have been successfully applied in LBVS for the prediction and
                                                                                identification of novel amyloid b-A4 protein (ABPP) inhibitors
FIGURE 6                                                                        [125]. In such work, the inhibitory activity of a series of 62 N-
Kohonen’s Self-Organizing Map (SOM) networks. (a) Topology of a simple          phenylanthranilic acids using Kohonen’s maps and CP-ANNs was
Kohonen’s 2D SOM. It comprises two layers: an input layer and an output
                                                                                explored. The effects of various structural modifications on bio-
layer. Each input layer neuron (pink circle) has a feed-forward connection to
each output layer neuron (blue circle). The output neurons that win the         logical activity were investigated and novel structures then
competition are called ‘winning neurons’, where a winning neuron is chosen      designed using the in silico model.
by selecting a neuron whose weight vector has a minimum Euclidean                  Several variations and extensions of Kohonen’s original SOM
distance (or maximum similarity) from the input vector. (b) A 5  6 Kohonen’s   algorithm have been published and applied to drug discovery
Layer with two neighborhood sizes around the winning neuron, identified as
                                                                                [126]. Such developments include self-organizing networks with
a green circle.
                                                                                an adapting grid size [127], cascaded SOMs [128], and hybrid
                                                                                neural networks [129,130]. These systems might provide alterna-
larger numbers of groups of similar nodes but reduce group size,                tive approaches to VS, although their practical usefulness and
which increases the resolution of the molecular classification                  applicability to hit and lead finding still need to be rigorously
scheme. SOMs ultimately assign similar molecules to regions of                  assessed.
similar nodes and additional compounds can be mapped based on
their descriptor vectors. Thus, SOMs can be used as a clustering                Concluding remarks and future directions
tool. A key concept in training SOM is the neighborhood Nk                      LBVS techniques are widely used for hit identification. The meth-
around a winning neuron, k, which is the collection of all nodes                odological spectrum of these techniques is wide, ranging from
with the same radial distance. Fig. 6b gives an example of neigh-               rather simplistic fingerprint-based approaches to highly complex
borhood nodes for a 5  6 Kohonen’s layer at radius of 1 and 2. The             machine-learning methods. In this article, I have emphasized the
main advantage of the SOM, in comparison to other projection                    theoretical foundations and exemplary recent developments of
methods, is that the algorithm is simple, straightforward to im-                five advanced machine-learning approaches that are commonly
plement, and fast to compute.                                                   used in chemoinformatics and in drug discovery: SVM, DT, k-NN,
   Given that SOMs are capable of projecting compound distribu-                 naı̈ve Bayesian methods, and AANs. These tools have become
tions in high-dimensional descriptor spaces on 2D arrays of nodes,              popular because they are easily accessible both as open source
this methodology is also useful as a dimension reduction tech-                  and commercial distributions [131], statistically consistent, com-
nique. SOMs have also been adapted for LBVS. For example,                       putationally efficient, but simple to implement and interpret.
Hristozov et al. [118] used a Kohonen’s SOM as a model to identify              Multiple variant open-source and commercial algorithms can be
and discard compounds that are unlikely to have a given biological              used to implement each approach, and specialized method-specif-
activity. In addition, SOMs have been used to concentrate LBVS                  ic software is available to support more flexible configurations
calculations on the structural proximity of reference compounds                 (Table 1). Machine-learning algorithms also can be implemented
[119]. Unlike other machine-learning methods, SOM built on a                    in a variety of programming languages. Data-mining software
relatively small but diverse training set might be an effective LBVS            enables users to implement versions of these algorithms via
enhancer of a much larger, independent database. Moreover, the                  point-and-click graphic user interfaces. However, these algorithms
use of oversized SOM training sets was shown to be not only                     can also be written and executed using packages such as R, Matlab,
unhelpful to further increase map performance, but also often                   and Octave. It is important that users understand how to apply
detrimental [119]. Empirical evidence shows that the quality of                 each unique method properly to produce optimal models and
many machine-learning algorithms improves with the size of the                  avoid spurious results.
training data, and that a simple algorithm is likely to outperform a               Here, I have also evaluated critically the opportunities and
more complex one if it gets more training data, but this is not                 limitations of these methods, with a particular focus on their
always the case.                                                                practical relevance and value in LBVS. Table 2 lists common
   Counterpropagation ANNs (CP-ANNs) are an extension of                        classification methods and provides a comparison of their perfor-
Kohonen’s SOMs for classification models [120] that, in addition                mance, computational cost, and other factors. Taken together,
to the Kohonen’s layer, contain a set of output layers, called                  SVMs and Bayesian methods currently dominate the LBVS field.
‘Grosberg layers’. A CP-ANN comprises [121] two layers: the input               However, there is no single approach that is superior, and LBVS
layer, which is a Kohonen’s network, and an associated output                   success strongly depends on the size and diversity of the training

                                                                                                                    www.drugdiscoverytoday.com   327
                           REVIEWS                                                                                           Drug Discovery Today  Volume 20, Number 3  March 2015


                           TABLE 1
                           Examples of available machine-learning programs that implement the methods discussed in this review.
                           Software                       Learning algorithms                               License                Website
                           Matlab                         SVM, ANN, Naı̈ve Bayes, DT, and k-NN              Commercial             http://www.mathworks.com/products/matlab/
                           TreeNet                        RF                                                Commercial             http://www.salford-systems.com/products/treenet
                           R                              RF,SVM, Naı̈ve Bayesian, and ANN                  Open source            http://www.r-project.org/




Reviews  KEYNOTE REVIEW
                           libSVM                         SVM                                               Open source            http://www.csie.ntu.edu.tw/cjlin/libsvm
                           Orange                         RF, SVM, and Naı̈ve Bayesian                      Open source            http://www.ailab.si/orange/
                           RapidMiner                     SVM, RF, Naı̈ve Bayes, DT, ANN, and k-NN          Open source            http://rapid-i.com/
                           Weka                           RF, SVM, and Naı̈ve Bayes                         Open source            http://www.cs.waikato.ac.nz/ml/weka/
                           Knime                          DT, Naı̈ve Bayes, and SVM                         Open source            http://www.knime.org/
                           AZOrange                       RT, SVM, ANN, and RF                              Open source            http://www.jcheminf.com/content/3/1/28
                           SciTegic Pipeline Pilot        SVM, Naı̈ve Bayes, and DT                         Commercial             http://www.accelrys.com
                           Tanagra                        SVM, RF, Naı̈ve Bayes, and DT                     Open source            http://eric.univ-lyon2.fr/ricco/tanagra/en/tanagra.html
                           Elki                           k-NN                                              Open source            http://elki.dbs.ifi.lmu.de/


                           data set, the linearity of the chemical problem to be solved, the                complex machine-learning approaches [132]. For nonlocal pro-
                           correlation of the descriptor set available, and the importance of               blems, some studies have reported that SVM outperforms RF
                           nonlocal information. For linear problems, a simple multiple                     [133,134], whereas others suggest that RF and SVM give similar
                           linear regression approach proved to be superior over more                       prediction quality [135,136]. Where local data structures are not

                           TABLE 2
                           Comparison of various classification algorithms.
                           Method        Classification   Computational    Memory            Difficult to   Online?   Easy to        Advantages                     Disadvantages
                                         error            cost             requirements      implement                interpret?
                           SVM           Low              Medium           Low               Medium         Yes       No             Does not make any              Training speed can be
                                                                                                                                     assumption about type          slow with large training
                                                                                                                                     of relation between            sets; predominantly
                                                                                                                                     target property and            binary classification only
                                                                                                                                     molecular descriptors;
                                                                                                                                     low risk of overfitting;
                                                                                                                                     able to provide expected
                                                                                                                                     classification accuracies
                                                                                                                                     for individual
                                                                                                                                     compounds
                           DT            Medium           Medium           Medium            Low            No        Yes            Does not make any              Might have overfitting
                                                                                                                                     assumption about type          when training set is small
                                                                                                                                     of relation between            and number of molecular
                                                                                                                                     target property and            descriptors is large; ranks
                                                                                                                                     molecular descriptors;         molecular descriptors
                                                                                                                                     fast classification speed;     using information gain,
                                                                                                                                     multiclass classification      which might not be the
                                                                                                                                                                    best for some problems
                           Naı̈ve        Low              Low              Low               High           Yes       Yes            Fast to train (single scan);   Assumes independence
                             Bayesian                                                                                                fast to classify; not          of features
                                                                                                                                     sensitive to irrelevant
                                                                                                                                     features; handles real and
                                                                                                                                     discrete data
                           k-NN          Medium–low       High             High              Low            No        No             Does not make any              Classification speed can
                                                                                                                                     assumption about type          be slow with large
                                                                                                                                     of relation between            training sets;
                                                                                                                                     target property and            classification is sensitive
                                                                                                                                     molecular descriptors;         to type of distance
                                                                                                                                     fast training time;            measures used
                                                                                                                                     multiclass classification
                           ANN           Low              Medium           Low               High           Yes       No             Does not make any              Difficult to design an
                                                                                                                                     assumption about type          optimal architecture; risk
                                                                                                                                     of relation between            of overfitting
                                                                                                                                     target property and
                                                                                                                                     molecular descriptors


                           328    www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                                                   REVIEWS



best summarized linearly (yet are important to the interpretation                               With the exponential growth of data sets over the past decade
of the experimental results), a nonlinear method, such as k-NN,                              and the increased use of medical data-mining applications, the
can be more appropriate. Although benchmark studies have                                     data-mining community has moved into high-performance set-
revealed some overall winners [137], the choice of a learning                                tings, including accelerators that are characterized as hardware
algorithm must be made in light of the characteristics of a given                            that perform certain computations faster than the computer pro-
prediction problem, data source, and prediction performance                                  cessing units (CPU). Examples of such accelerators include Field
[138,139].                                                                                   Programmable Gate Arrays, the Cell Broadband Engine Architec-




                                                                                                                                                                                        Reviews  KEYNOTE REVIEW
   In addition to the methods discussed above, several new                                   ture (CBEA), and Graphical Processing Units (GPUs). Liao et al.
algorithms and approaches are continually under development                                  [142] demonstrated the power of GPU acceleration of molecular
in the LBVS arena. A recent tendency is to assemble different                                similarity calculations for SVMs.
classifiers and to construct a metaclassifier, which combines the                               In the future, we are likely to see more focus on the development
predictions of the base classifiers [140]. Furthermore, Swamidass                            of machine learnings that reflect domain knowledge and utilize
et al. [141] introduced the Influence Relevance Voter (IRV), a                               output from several lower-level algorithms. Given that the current
new exemplary method that uses ANN architecture to learn how                                 trend toward wider, faster, and deeper surveys in the LBVS field is
to best integrate information from the nearest structural neigh-                             expected to accelerate, the importance of machine-learning tools
bors contained in the training set. The IRV tunes itself to each                             will continue to grow.
data set by a simple gradient descent-learning procedure and
produces continuous outputs that can be interpreted probabilis-                              Acknowledgments
tically and used to rank all the compounds. The IRV perfor-                                  I dedicate this work to the memory of my uncle, Francesco
mance was shown to be at least comparable to other machine-                                  Lavecchia, who passed away on 1 May 2014, while this article was
learning methods, such as SVMs. Moreover, the IRV approach                                   being prepared. His inquisitive mind, brightness, poetic
has several other important advantages over SVMs and other                                   imagination, work ethics, and dedication to the medical
methods: it is trained much more quickly, it provides a frame-                               profession will be greatly missed. Your strength and your wisdom
work that easily allows the incorporation of additional informa-                             will live on inside my mind forever. This research was supported by
tion, beyond the chemical structures; and its predictions are                                the Ministero dell’Istruzione, Università e Ricerca (MIUR-PRIN
interpretable.                                                                               2010-2011, prot. 2010W7YRLZ_003).



References
  1 Weaver, D.C. (2004) Applying data mining techniques to library design, lead               18 Gillet, V.J. et al. (2003) Similarity searching using reduced graphs. J. Chem. Inf.
    generation and lead optimization. Curr. Opin. Chem. Biol. 8, 264–270                         Comput. Sci. 43, 338–345
  2 Yang, Y. et al. (2009) Target discovery from data mining approaches. Drug Discov.         19 Cramer, R.D. et al. (1999) Prospective identification of biologically active
    Today 14, 147–154                                                                            structures by topomer shape similarity searching. J. Med. Chem. 42, 3919–3933
  3 Campbell, S.J. et al. (2010) Visualizing the drug target landscape. Drug Discov.          20 Hawkins, P.C.D. et al. (2007) Comparison of shape-matching and docking as
    Today 15, 3–15                                                                               virtual screening tools. J. Med. Chem. 50, 74–82
  4 Geppert, H. et al. (2010) Current trends in ligand-based virtual screening:               21 Totrov, M. (2008) Atomic property fields: generalized 3D pharmacophoric
    molecular representations, data mining methods, new application areas, and                   potential for automated ligand superposition, pharmacophore elucidation and 3D
    performance evaluation. J. Chem. Inf. Model. 50, 205–216                                     QSAR. Chem. Biol. Drug. Des. 71, 15–27
  5 Hasan, S. (2012) Network analysis has diverse roles in drug discovery. Drug Discov.       22 Kufareva, I. et al. (2012) Compound activity prediction using models of binding
    Today 17, 869–874                                                                            pockets or ligand properties in 3D. Curr. Top. Med. Chem. 12, 1869–1882
  6 Reddy, S. et al. (2007) Virtual screening in drug discovery: a computational              23 Mitchell, J.B.O. (2014) Machine learning methods in chemoinformatics. WIREs
    perspective. Curr. Prot. Pept. Sci. 8, 329–351                                               Comput. Mol. Sci. 4, 468–481
  7 Freitas, R.F. et al. (2008) 2D QSAR and similarity studies on cruzain inhibitors          24 Melville, J.L. et al. (2009) Machine learning in virtual screening. Comb. Chem. High
    aimed at improving selectivity over cathepsin L. Bioorg. Med. Chem. 16, 838–853              Throughput Screen. 12, 332–343
  8 Lavecchia, A. and Di Giovanni, C. (2013) Virtual screening strategies in drug             25 Bajorath, J. (2001) Selected concepts and investigations in compound
    discovery: a critical review. Curr. Med. Chem. 20, 2839–2860                                 classification, molecular descriptor analysis, and virtual screening. J. Chem. Inf.
  9 Kubinyi, H. (1998) Similarity and dissimilarity: a medicinal chemist’s view. Persp.          Comput. 41, 233–245
    Drug Discov. Des. 11, 225–252                                                             26 Schnur, D. et al. (2004) Approaches to target class combinatorial library design.
 10 Cruz-Monteagudo, M. et al. (2014) Activity cliffs in drug discovery: Dr. Jekyll or Mr.       chemoinformatics. Methods Mol. Biol. 275, 355–378
    Hyde? Drug Discov. Today http://dx.doi.org/10.1016/j.drudis.2014.02.003                   27 Cramer, R.D. et al. (1974) Substructural analysis. A novel approach to the problem
 11 Maggiora, G.M. (2006) On outliers and activity cliffs – why QSAR often                       of drug design. J. Med. Chem. 17, 533–535
    disappoints. J. Chem. Inf. Model. 46 1535–1535                                            28 Duda, R.O. et al. (2000) Pattern Classification. Wiley Interscience
 12 Stumpfe, D. and Bajorath, J. (2012) Exploring activity cliffs in medicinal                29 Hand, D. et al. (2001) Principles of Data Mining. MIT Press
    chemistry. J. Med. Chem. 55, 2932–2942                                                    30 Vapnik, V.N. (2000) The Nature of Statistical Learning Theory. Springer
 13 Eckert, H. and Bajorath, J. (2007) Molecular similarity analysis in virtual               31 Vapnik, V.N. (1998) Statistical Learning Theory. Wiley
    screening: foundations, limitations and novel approaches. Drug Discov. Today 12,          32 Byvatov, E. (2003) Comparison of support vector machine and artificial neural
    225–233                                                                                      network systems for drug/nondrug classification. J. Chem. Inf. Comput. Sci. 43,
 14 Bajorath, J. (2002) Integration of virtual and high-throughput screening. Nat. Rev.          1882–1889
    Drug Discov. 1, 882–894                                                                   33 Zernov, V.V. et al. (2003) Drug discovery using support vector machines. The case
 15 Willett, P. (2005) Searching techniques for databases of two- and three-                     studies of drug-likeness, agrochemical-likeness, and enzyme inhibition
    dimensional chemical structures. J. Med. Chem. 48, 4183–4199                                 predictions. J. Chem. Inf. Comput. Sci. 43, 2048–2056
 16 Willett, P. (2006) Similarity-based virtual screening using 2D fingerprints. Drug         34 Warmuth, M.K. et al. (2003) Active learning with support vector machines in the
    Discov. Today 11, 1046–1053                                                                  drug discovery process. J. Chem. Inf. Comput. Sci. 43, 667–673
 17 Mason, J.S. et al. (2001) 3-D pharmacophores in drug discovery. Curr. Pharm. Des. 7,      35 Jorissen, R.N. and Gilson, M.K. (2005) Virtual screening of molecular databases
    567–597                                                                                      using a support vector machine. J. Chem. Inf. Model. 45, 549–561


                                                                                                                                             www.drugdiscoverytoday.com         329
                           REVIEWS                                                                                                          Drug Discovery Today  Volume 20, Number 3  March 2015


                           36 Podolyan, Y. et al. (2010) Assessing synthetic accessibility of chemical compounds       67 Lamanna, C. et al. (2008) Straightforward recursive partitioning model for
                              using machine learning methods. J. Chem. Inf. Model. 50, 979–991                            discarding insoluble compounds in the drug discovery process. J. Med. Chem. 51,
                           37 Cheng, T. et al. (2011) Binary classification of aqueous solubility using support           2891–2897
                              vector machines with reduction and recombination feature selection. J. Chem. Inf.        68 de Cerqueira Lima, P. et al. (2006) Combinatorial QSAR modeling of P-
                              Model. 51, 229–236                                                                          glycoprotein substrates. J. Chem. Inf. Model. 46, 1245–1254
                           38 Camps-Valls, G. and Bruzzone, L. (2005) Kernel-based methods for hyperspectral           69 Mente, S.R. et al. (2005) A recursive-partitioning model for blood–brain barrier
                              image classification. IEEE Trans. Geosci. Remote Sens. 43, 1351–1362                        permeation. J. Comput. Aided Mol. Des. 19, 465–481
                           39 Hinselmann, G. et al. (2011) Large-scale learning of structure–activity                  70 Sakiyama, Y. et al. (2008) Predicting human liver microsomal stability with
                              relationships using a linear support vector machine and problem-specific metrics.           machine learning techniques. J. Mol. Graph. Model. 26, 907–915




Reviews  KEYNOTE REVIEW
                              J. Chem. Inf. Model. 51, 203–213                                                         71 Riddle, P. et al. (1994) Representation design and brute-force induction in a Boeing
                           40 Foody, G.M. and Mathur, A. (2006) The use of small training sets containing mixed           manufacturing design. Appl. Artif. Intell. 8, 125–147
                              pixels for accurate hard image classification: training on mixed spectral responses      72 Quinlan, J.R. (1993) C4.5: Programs for Machine Learning. Morgan Kaufmann
                              for classification by a SVM. Remote Sens. Environ. 103, 179–189                          73 Raileanu, L.E. and Stoffel, K. (2004) Theoretical comparison between the Gini
                           41 Geppert, H. et al. (2008) Support-vector-machine-based ranking significantly                Index and Information Gain criteria. Ann. Math. Artif. Intell. 41, 77–93
                              improves the effectiveness of similarity searching using 2D fingerprints and             74 Ho, T.K. (1998) The random subspace method for constructing decision forests.
                              multiple reference compounds. J. Chem. Inf. Model. 48, 742–746                              ITPAM 20, 832–844
                           42 Agarwal, S. et al. (2010) Ranking chemical structures for drug discovery: a new          75 Breiman, L. (1996) Bagging predictors. Mach. Learn. 24, 123–140
                              machine learning approach. J. Chem. Inf. Model. 50, 716–731                              76 Freund, Y. and Schapire, R.E. (1995) A decision-theoretic generalization of on-line
                           43 Rathke, F. et al. (2011) StructRank: a new approach for ligand-based virtual                learning and an application to boosting. In Proceedings of the Second European
                              screening. J. Chem. Inf. Model. 51, 83–92                                                   Conference on Computational Learning Theory (Vitányi, P.M.B., ed.), pp. 23–37,
                           44 Jacob, L. et al. (2008) Virtual screening of GPCRs: an in silico chemogenomics              Springer-Verlag
                              approach. BMC Bioinformatics 9, 363                                                      77 Breiman, L. (1996) Stacked regressions. Mach. Learn. 24, 49–64
                           45 Jacob, L. and Vert, J.-P. (2008) Protein–ligand interaction prediction: an improved      78 Breiman, L. (2001) Random forests. Mach. Learn. 45, 5–32
                              chemogenomics approach. Bioinformatics 24, 2149–2156                                     79 Svetnik, V. et al. (2003) Random forest: a classification and regression tool for
                           46 Vert, J.-P. and Jacob, L. (2008) Machine learning for in silico virtual screening and       compound classification and QSAR modelling. J. Chem. Inf. Comput. Sci. 43,
                              chemical genomics: new strategies. Comb. Chem. High. Throughput Screen. 11,                 1947–1958
                              677–685                                                                                  80 Tong, W.D. et al. (2003) Decision forest: combining the predictions of multiple
                           47 Gärtner, T. et al. (2003) On graph kernels: hardness results and efficient                 independent decision tree models. J. Chem. Inf. Comput. Sci. 43, 525–531
                              alternatives. In Learning Theory and Kernel Machines (Schölkopf, B. and Warmuth,        81 Ballester, P.J. and Mitchell, J.B.O. (2010) A machine learning approach to
                              M.K., eds), pp. 129–143, Springer-Verlag                                                    predicting protein–ligand binding affinity with applications to molecular docking.
                           48 Kashima, H. et al. (2003) Marginalized kernels between labeled graphs. In                   Bioinformatics 26, 1169–1175
                              Proceedings of the 21st International Conference on Machine Learning (ICML 2003)         82 Teramoto, R. and Fukunishi, H. (2007) Supervised consensus scoring for docking
                              (Fawcett, T. and Mishra, N., eds), pp. 321–328, AAAI Press                                  and virtual screening. J. Chem. Inf. Model. 47, 526–534
                           49 Ralaivola, L. et al. (2005) Graph kernels for chemical informatics. Neural Netw. 18,     83 Springer, C. et al. (2005) PostDOCK: a structural, empirical approach to scoring
                              1093–1110                                                                                   protein ligand complexes. J. Med. Chem. 48, 6821–6831
                           50 Mahé, P. et al. (2006) The pharmacophore kernel for virtual screening with support      84 Shoichet, B.K. and Kuntz, I.D. (1993) Matching chemistry and shape in molecular
                              vector machines. J. Chem. Inf. Model. 46, 2003–2014                                         docking. Protein Eng. 6, 723–732
                           51 Azencott, C.-A. et al. (2007) One-to four-dimensional kernels for virtual screening      85 Sato, T. et al. (2010) Combining machine learning and pharmacophore-based
                              and the prediction of physical, chemical, and biological properties. J. Chem. Inf.          interaction fingerprint for in silico screening. J. Chem. Inf. Model. 50, 170–185
                              Model. 47, 965–974                                                                       86 von Korff, M. and Sander, T. (2006) Toxicity-indicating structural patterns. J.
                           52 Erhan, D. et al. (2006) Collaborative filtering on a family of biological targets. J.       Chem. Inf. Model. 46, 536–544
                              Chem. Inf. Model. 46, 626–635                                                            87 Lowe, R. et al. (2012) Predicting the mechanism of phospholipidosis. J.
                           53 Wassermann, A.M. et al. (2009) Ligand prediction for orphan targets using support           Cheminformatics 4, 2
                              vector machines and various target-ligand kernels is dominated by nearest                88 Koutsoukas, A. et al. (2013) In silico target predictions: defining a benchmarking
                              neighbor effects. J. Chem. Inf. Model. 49, 2155–2167                                        dataset and comparison of performance of the multiclass Naı̈ve Bayes and Parzen-
                           54 Meslamani, J. and Rognan, D. (2011) Enhancing the accuracy of chemogenomic                  Rosenblatt Window. J. Chem. Inf. Model. 53, 1957–1966
                              models with a three-dimensional binding site kernel. J. Chem. Inf. Model. 5,             89 Nigsch, F. et al. (2008) Ligand-target prediction using Winnow and naı̈ve Bayesian
                              1593–1603                                                                                   algorithms and the implications of overall performance statistics. J. Chem. Inf.
                           55 Heikamp, K. et al. (2012) Prediction of activity cliffs using support vector                Model. 48, 2313–2325
                              machines. J. Chem. Inf. Model. 52, 2354–2365                                             90 Frank, E. et al. (2000) Technical note: naı̈ve Bayes for regression. Mach. Learn. 41, 5–25
                           56 Plewczynski, D. (2011) Brainstorming: weighted voting prediction of inhibitors for       91 Jensen, F.V. (2001) Bayesian Networks and Decision Graphs. Springer
                              protein targets. J. Mol. Model. 17, 2133–2141                                            92 Dempster, A.P. (1968) A generalization of Bayesian Inference. J. Royal Stat. Soc. B
                           57 Cheng, F. et al. (2011) Classification of cytochrome P450 inhibitors and                    30, 205–247
                              noninhibitors using combined classifiers. J. Chem. Inf. Model. 51, 99–1011               93 Watson, P. (2008) Naı̈ve Bayes classification using 2D pharmacophore feature
                           58 Xie, Q.-Q. et al. (2011) Combined SVM-based and docking-based virtual screening             triplet vectors. J. Chem. Inf. Model. 48, 166–178
                              for retrieving novel inhibitors of c-Met. Eur. J. Med. Chem. 46, 3675–3680               94 Willett, P. et al. (2007) Prediction of ion channel activity using binary kernel
                           59 Meslamani, J. et al. (2013) Computational profiling of bioactive compounds using            discrimination. J. Chem. Inf. Model. 47, 1961–1966
                              a target-dependent composite workflow. J. Chem. Inf. Model. 53, 2322–2333                95 Abdo, A. et al. (2010) Ligand-based virtual screening using Bayesian networks. J.
                           60 Tipping, M. (2001) Sparse Bayesian learning and the relevance vector machine. J.            Chem. Inf. Model. 50, 1012–1020
                              Mach. Learn. Res. 1, 211–244                                                             96 Wasserman, L. (2000) Bayesian model selection and model averaging. J. Math.
                           61 Lowe, R. et al. (2011) Classifying molecules using a sparse probabilistic kernel            Psychol. 44, 92–107
                              binary classifier. J. Chem. Inf. Model. 51, 1539–1544                                    97 Angelopoulos, N. et al. (2009) Bayesian model averaging for ligand discovery. J.
                           62 Klekota, J. and Roth, F.P. (2008) Chemical substructures that enrich for biological         Chem. Inf. Model. 49, 1547–1557
                              activity. Bioinformatics 24, 2518–2525                                                   98 Abdo, A. and Salim, N. (2009) Similarity-based virtual screening with a Bayesian
                           63 Schneider, N. et al. (2008) Gradual in silico filtering for druglike substances. J.         inference network. ChemMedChem 4, 210–218
                              Chem. Inf. Model. 48, 613–628                                                            99 Lounkine, E. et al. (2011) Activity-aware clustering of high throughput screening
                           64 Hou, T. et al. (2007) ADME evaluation in drug discovery. 8. The prediction of               data and elucidation of orthogonal structure–activity relationships. J. Chem. Inf.
                              human intestinal absorption by a support vector machine. J. Chem. Inf. Model. 47,           Model. 51, 3158–3168
                              2408–2415                                                                               100 Kauffman, G.W. and Jurs, P.C. (2001) QSAR and k-nearest neighbor classification
                           65 Deconinck, E. et al. (2006) Classification tree models for the prediction of blood–         analysis of selective cyclooxygenase-2 inhibitors using topologically-based
                              brain barrier passage of drugs. J. Chem. Inf. Model. 46, 1410–1419                          numerical descriptors. J. Chem. Inf. Comp. Sci. 41, 1553–1560
                           66 Gleeson, M.P. et al. (2006) In silico human and rat Vss quantitative structure–         101 Konovalov, D.A. et al. (2007) Benchmarking of QSAR models for blood–brain
                              activity relationship models. J. Med. Chem. 49, 1953–1963                                   barrier permeation. J. Chem. Inf. Comp. Sci. 47, 1648–1656


                           330   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 20, Number 3  March 2015                                                                                                                     REVIEWS


102 Votano, J.R. et al. (2004) Three new consensus QSAR models for the prediction of          124 Zupan, J. (2003) Basics of artificial neural network. In Nature-inspired Methods in
    Ames genotoxicity. Mutagenesis 19, 365–377                                                    Chemometrics: Genetic Algorithms and Artificial Neural Networks (Leardi, R., ed.), pp.
103 Nigsch, F. et al. (2006) Melting point prediction employing k-nearest neighbor                199–229, Elsevier
    algorithms and genetic parameter optimization. J. Chem. Inf. Model. 46, 2412–2422         125 Afantitis, A. et al. (2011) Ligand-based virtual screening procedure for the
104 De Ferrari, L. et al. (2012) EnzML: multi-label prediction of enzyme classes using            prediction and the identification of novel beta-amyloid aggregation inhibitors
    InterPro signatures. BMC Bioinf. 13, 61                                                       using Kohonen maps and counterpropagation artificial neural networks. Eur. J.
105 Itskowitz, P. and Tropsha, A. (2005) k-nearest neighbors QSAR modeling as a                   Med. Chem. 46, 497–508
    variational problem: theory and applications. J. Chem. Inf. Model. 45, 777–785            126 Selzer, P. and Ertl, P. (2006) Applications of self-organizing neural networks in
106 Briem, H. and Günther, J. (2005) Classifying ‘‘kinase inhibitor likeness’’ by using          virtual screening and diversity selection. J. Chem. Inf. Model. 46, 2319–2323




                                                                                                                                                                                           Reviews  KEYNOTE REVIEW
    machine-learning methods. Chembiochem 6, 558–566                                          127 Wu, Z. and Yen, G.G. (2003) A SOM projection technique with the growing
107 Honório, K.M. and da Silva, A.B. (2005) A study on the influence of molecular                structure for visualizing high-dimensional data. Int. J. Neural Syst. 13, 353–365
    properties in the psychoactivity of cannabinoid compounds. J. Mol. Model. 11,             128 Furukawa, T. (2009) SOM of SOMs. Neural Netw. 22, 463–478
    200–209                                                                                   129 Tetko, I.V. (2002) Associative neural network. Neural Process. Lett 16, 187–199
108 Ajmani, S. et al. (2006) Three-dimensional QSAR using the k-nearest neighbor              130 Gupta, S. et al. (2006) QSAR analysis of phenolic antioxidants using MOLMAP
    method and its interpretation. J. Chem. Inf. Model. 46, 24–31                                 descriptors of local properties. Bioorg. Med. Chem. 14, 1199–1206
109 Li, H. et al. (2006) Prediction of estrogen receptor agonists and characterization of     131 Karthikeyan, M. and Vyas, R. (2014) Machine learning methods in
    associated molecular descriptors by statistical learning methods. J. Mol. Graph.              chemoinformatics for drug discovery. In Practical Chemoinformatics (Karthikeyan,
    Model. 25, 313–323                                                                            M. and Vyas, R., eds), pp. 133–194, Springer
110 Patel, J. and Chaudhari, C. (2005) Introduction to the artificial neural networks         132 Hewitt, M. et al. (2009) In silico prediction of aqueous solubility: the solubility
    and their applications in QSAR studies. ALTEX 22, 271                                         challenge. J. Chem. Inf. Model. 49, 2572–2587
111 Patel, J.L. and Patel, L.D. (2007) Artificial neural networks and their applications in   133 Statnikov, A. et al. (2008) A comprehensive comparison of Random Forests and
    pharmaceutical research. Pharmabuzz. 2, 8–17                                                  support vector machines for microarray-based cancer classification. BMC
112 Patel, J.L. and Goyal, R.K. (2007) Applications of artificial neural networks in              Bioinformatics 9, 319
    medical science. Curr. Clin. Pharmacol. 2, 217–226                                        134 Hughes, L.D. et al. (2008) Why are some properties more difficult to predict than
113 Soyguder, S. (2011) Intelligent control based on wavelet decomposition and neural             others? A study of QSPR models of solubility, melting point, and Log P. J. Chem. Inf.
    network for predicting of human trajectories with a novel vision-based robotic.               Model. 48, 220–232
    Expert Syst. Appl. 38, 13994–14000                                                        135 Uriarte, R.D. and de Andres, S.A. (2006) Gene selection and classification of
114 Aitkenhead, M.J. and McDonald, A.J.S. (2006) The state of play in machine/                    microarray data using random forest. BMC Bioinformatics 7, 3
    environment interactions. Artif. Intell. Rev. 25, 247–276                                 136 Lowe, R. et al. (2010) Predicting phospholipidosis using machine learning. Mol.
115 Fogel, G.B. (2008) Computational intelligence approaches for pattern discovery in             Pharm. 7, 1708–1718
    biological systems. Brief Bioinform. 9, 307–316                                           137 Smusz, S. et al. (2013) A multidimensional analysis of machine learning methods
116 Perlovsky, L.I. (2006) Toward physics of the mind: concepts, emotions,                        performance in the classification of bioactive compounds. Chemom. Intell. Lab.
    consciousness, and symbols. Phys. Life. Rev. 3, 23–55                                         Syst. 128, 89–100
117 Haykin, S.S. (1999) Neural Networks: A Comprehensive Foundation. Prentice Hall            138 King, R. et al. (1995) Statlog: comparison of classification algorithms on large real-
118 Hristozov, D. et al. (2007) Ligand-based virtual screening by novelty detection with          world problems. Appl. Artificial Intell. 9, 259–287
    self-organizing maps. J. Chem. Inf. Model. 47, 2044–2062                                  139 Caruana, R. and Niculescu-Mizil, A. (2007) An empirical comparison of supervised
119 Bonachera, F. et al. (2012) Using self-organizing maps to accelerate similarity               learning algorithms. In Proceedings of the 23rd International Conference on Machine
    search. Bioorg. Med. Chem. 20, 5396–5409                                                      Learning (ICML 2006) (Airoldi, E.M., Blei, D.M., Fienberg, S.E., Goldenberg, A.,
120 Zupan, J. et al. (1995) Neural networks with counter-propagation learning strategy            Xing, E.P., Zheng, A.X., eds), pp. 161–168, Springer
    used for modelling. Chemom. Intell. Lab. Syst. 27, 175–187                                140 Cheng, F. et al. (2011) Classification of cytochrome P450 inhibitors and
121 Vracko, M. (2005) Kohonen artificial neural network and counter propagation                   noninhibitors using combined classifiers. J. Chem. Inf. Model. 51, 996–1011
    neural network in molecular structure-toxicity studies. Curr. Comput. Aided Drug          141 Swamidass, S.J. et al. (2009) Influence relevance voting: an accurate and
    Des. 1, 73–78                                                                                 interpretable virtual high throughput screening method. J. Chem. Inf. Model. 49,
122 Hecht-Nielsen, R. (1987) Counterpropagation networks. Appl. Optics 26, 4979–4984              756–766
123 Zupan, J. and Gasteiger, J. (1999) Neural Networks in Chemistry and Drug Design.          142 Liao, Q. et al. (2009) GPU accelerated support vector machines for mining high-
    Wiley-VCH                                                                                     throughput screening data. J. Chem. Inf. Model. 49, 2718–2725




                                                                                                                                               www.drugdiscoverytoday.com          331
