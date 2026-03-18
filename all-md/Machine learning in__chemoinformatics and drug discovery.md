                        REVIEWS                                                                                                                 Drug Discovery Today  Volume 23, Number 8  August 2018




Reviews  INFORMATICS
                        Machine learning in
                        chemoinformatics and drug discovery
                        Yu-Chen Lo, Stefano E. Rensi, Wen Torng and Russ B. Altman
                        Department of Bioengineering, Stanford University, Stanford, CA, USA


                        Chemoinformatics is an established discipline focusing on extracting, processing and extrapolating
                        meaningful data from chemical structures. With the rapid explosion of chemical ‘big’ data from HTS and
                        combinatorial synthesis, machine learning has become an indispensable tool for drug designers to mine
                        chemical information from large compound databases to design drugs with important biological
                        properties. To process the chemical data, we first reviewed multiple processing layers in the
                        chemoinformatics pipeline followed by the introduction of commonly used machine learning models in
                        drug discovery and QSAR analysis. Here, we present basic principles and recent case studies to
                        demonstrate the utility of machine learning techniques in chemoinformatics analyses; and we discuss
                        limitations and future directions to guide further development in this evolving field.


                        Introduction                                                                                      QSAR, or quantitative structure–property relationships (QSPR),
                        Machine learning is currently one of the most important and                                       and develop artificial intelligence programs that accurately predict
                        rapidly evolving topics in computer-aided drug discovery [1]. In                                  in silico how chemical modifications might influence biological
                        contrast to physical models that rely on explicit physical equations                              behavior [3]. Many physiochemical properties of drugs, such as
                        like quantum chemistry or molecular dynamics simulations, ma-                                     toxicity, metabolism, drug–drug interactions and carcinogenesis,
                        chine learning approaches use pattern recognition algorithms to                                   have been effectively modeled by QSAR techniques [3]. Early QSAR
                        discern mathematical relationships between empirical observa-                                     models, such as Hansch and Free–Wilson analysis, used simple
                        tions of small molecules and extrapolate them to predict chemical,                                multivariate regression models to correlate potency (logIC50) with
                        biological and physical properties of novel compounds. Also, in                                   substructure motifs and chemical properties like solubility (logP),
                        comparison to physical models, machine learning techniques are                                    hydrophobicity, substituent pattern and electronic factors [4].
                        more efficient and can easily be scaled to big datasets without the                               Although groundbreaking and successful, these approaches were
                        need for extensive computational resources. One of the primary                                    ultimately limited by unavailability of experimental data and the
                        application areas for machine learning in drug discovery is helping                               linearity assumption made in modeling. Therefore, advanced
                        researchers understand and exploit relationships between chemi-                                   chemoinformatics and machine learning techniques capable of
                        cal structures and their biological activities or SAR [2]. For instance,                          modeling nonlinear datasets, as well as big data of increasing
                        given a hit compound from a drug screening campaign, we might                                     depth and complexity, are needed.
                        wish to know how its chemical structure can be optimized to
                        improve its binding affinity, biological responses or physiochem-                                 Overview of chemoinformatics
                        ical properties. Fifty years ago, this type of problem could only be                              Chemoinformatics is a broad field that encompasses computer
                        addressed through numerous costly, time-consuming, labor-in-                                      science and chemistry with the goal of utilizing computer infor-
                        tensive cycles of medicinal chemistry synthesis and analysis.                                     mation technology to solve problems in the field of chemistry
                        Today, modern machine learning techniques can be used to model                                    such as chemical information retrieval and extraction, com-
                                                                                                                          pound database searching and molecular graph mining [5,6].
                        Corresponding author: Altman, R.B. (rbaltman@stanford.edu)                                        Other areas of chemoinformatics related to drug discovery also

                                                                1359-6446/ã 2018 The Authors. Published by Elsevier Ltd. This is an open access article under the CC BY license (http://creativecommons.org/licenses/by/4.0/).
                        1538    www.drugdiscoverytoday.com                                                                                                                         https://doi.org/10.1016/j.drudis.2018.05.010
Drug Discovery Today  Volume 23, Number 8  August 2018                                                                               REVIEWS



include computer-aided drug synthesis (a very broad field with          reported in the literature, and include topological indices, molec-
>50 years’ history), chemical space exploration, pharmacophore          ular profiles and 2D autocorrelation descriptors [18]. An important
and scaffold analysis, library design, among others [7,8]. Con-         feature of 2D descriptors, which makes them useful for structure
verting a compound structure into chemical information                  differentiation, is graph invariance where descriptor values are
applicable for machine learning tasks requires multilayer compu-        unaffected by the renumbering of graph nodes (vertices). To
tational processing from chemical graph retrieval, descriptor           facilitate analysis of the large space of 2D descriptors, Hong
generation, fingerprint construction to similarity analysis, in         et al. reported the Mol2 system that rapidly generates up to 200
which each layer is built upon the successful development of            types of 2D descriptors for large compound datasets [19]. Other




                                                                                                                                                   Reviews  INFORMATICS
previous layers and often has a substantial impact on the quality       commercial software packages commonly used in the descriptor
of the chemical data for machine learning (Fig. 1).                     generation include the DRAGON system, which can generate up to
                                                                        5000 types of descriptors as part of several QSAR studies [20,21].
Chemical graph theory                                                      3D chemical descriptors extract chemical features from 3D coor-
To understand how the structures of chemicals influence their           dinate representations and are considered the most sensitive to
biological activities, it is imperative to review the foundations of    structural variations [22–25]. Well-known 3D descriptors include
chemical graph theory [9]. A chemical graph, also known as a            autocorrelation descriptors, substituent constants, surface:volume
‘molecular graph’ or ‘structural graph’, is a mathematical construct    descriptors and quantum–chemical descriptors [18]. 3D chemical
comprising an ordered pair G = (V,E), where V is a set of vertices      descriptors are useful for identifying ‘scaffold hops’ – distinct chem-
(atoms) connected by a set of edges (bonds) E. Chemical graph           ical scaffolds with similar binding activities [26]. A key limitation of
theory maintains that, because chemical structures are fully speci-     3D chemical descriptors in QSAR analysis is the computational
fied by their graph representations, they contain the information       complexity of conformer generation and structure alignments;
necessary to model and provide insight into a wide range of             which are absent of any guarantees that predicted conformations
biological phenomena. Several variations of chemical graphs have        correspond to relevant bioactive conformations. 4D chemical
been proposed [10]. Weighted chemical graphs assign values to           descriptors are an extension of 3D chemical descriptors that simul-
edges and vertices to indicate bond lengths and other atomic            taneously consider multiple structural conformations [27]. Ash and
properties [11]. Chemical pseudographs or reduced graphs use            Fourches applied molecular dynamics simulation on ERK2 kinase to
multiple edges and self-loops to capture detailed bond valence          compute 3D descriptors over a grid box based on the 20 ns trajectory,
information [7]. Regardless of flavor, chemical graphs represent        and showed that such 4D chemical descriptors can effectively dif-
atomic connectivity using a bond adjacency matrix, or topological       ferentiate the most active ERK2 inhibitors from the inactive ones
distance matrix, which supports the computation of several topo-        with superior enrichment rates [28].
logical indices useful for chemoinformatics modeling [12]. Garcia-
Domenech et al. demonstrated the application of chemical graphs         Chemical fingerprints
for chemometric analysis. In their study, they proposed an equa-        Chemical fingerprints are high-dimensional vectors, commonly
tion that combined pseudograph vertex degree derived from the           used in chemometric analysis and similarity-based virtual screen-
adjacency matrix with two key parameters from the complete              ing applications, the elements of which are chemical descriptor
graph to model the electronegativity of 30 elements from the            values [29]. Molecular ACCess System (MACCS) substructure fin-
main group of the periodic table [10]. More recently, Fourches          gerprints are 2D binary fingerprints (0 and 1), with each of 166 bits
and Tropsha developed the advanced dataset graph analysis               indicating the presence or absence of particular substructure keys
(ADDAGRA) approach. In this work, they combined multiple                [30]. Daylight fingerprints and extended connectivity fingerprints
graph indices from bond connectivity matrices to compare and            (ECFP) extract chemical patterns of up to a specified length or
quantify chemical diversity for large compound sets using chemi-        diameter from a chemical graph. In comparison to the predefined
cal space networks in high-dimensional space. The study showed          substructure keys of MACCS, these fingerprints can dynamically
that the ADDAGRA approach could uncover shared chemical                 index features using hash functions and often yield higher speci-
space between chemical databases to improve SAR analysis [13].          ficity when searching complex structures [31]. The latest develop-
                                                                        ment in 2D fingerprints are continuous kernel and neural
Chemical descriptors                                                    embedded fingerprints – internal representations learned by sup-
Chemical descriptors are numerical features extracted from chem-        port vector machines (SVMs) and neural networks. Duvenaud et al.
ical structures for molecular data mining, compound diversity           extended the convolution concept to molecules represented as 2D
analysis and compound activity prediction [14–16]. Chemical             molecular graphs for extracting molecular representation [32]. The
descriptors can be one-dimensional (0D or 1D), 2D, 3D or 4D             architecture generalizes the fingerprint computation such that the
(Table 1) [17]. One-dimensional descriptors are scalars that de-        representation can be learned via backpropagation in a data-driven
scribe aggregate information such as atom counts, bond counts,          manner, and improves predictions of solubility, drug efficacy and
molecular weight, sums of atomic properties or fragment counts          organic photovoltaic efficiency.
[18]. Although simple to compute, 1D descriptors suffer from               3D fingerprints commonly used in 3D-QSAR studies include
degeneracy problems where distinct compounds are mapped to              chemical features based on pharmacophoric patterns, surface
identical descriptor values for a given descriptor. Thus, 1D descrip-   properties, molecular volumes or molecular interaction fields
tors are usually used in concert with higher-dimensional descrip-       [24,33]. One of the best known 3D fingerprints is molecular
tors or expressed as a vector of multiple 1D descriptors. 2D            interaction field (MIF), as implemented in the GRID program by
chemical descriptors are the most frequent descriptor type              Goodford [34]. The MIF-based fingerprint places the ligand in a

                                                                                                              www.drugdiscoverytoday.com   1539
                        REVIEWS                                                                                           Drug Discovery Today  Volume 23, Number 8  August 2018




                                                           Compound database                                            Chemical feature extraction
                                                                                                                       Compounds retrieved from




Reviews  INFORMATICS
                                                                                                                       database were characterized by
                                                                                                                       the chemical substructure
                                                                                                                       fragments or other methods




                                                                                                                       Chemical fingerprint creation
                                                                                                                      The presence and absence of
                                                                                                                      particular substructure fragments
                                                            [...,1,0,1,1,1,0,0,.....1,0,1,0,1,0,0,0...]
                                                                                                                      were used to create a chemical
                                                                                                                      fingerprint for similarity comparison



                                            Mol A


                                            Mol B

                                                                                                        3
                                          Tc ( Mol A     , Mol B        )=                        =         = 0.23
                                                                                   +    −             9+7-3
                                                                                                                            QSAR/QSPR modeling
                                                                                                                      Given known compound properties,
                                                                                                                      the chemical features can be used
                                                                                                                      to train machine learning models
                                                                                                                      (instance-based or model-based) for
                                                                                                                      compound property predictions




                                             Instance-based learning                     Model-based learning

                                                                                                                                                    Drug Discovery Today


                        FIGURE 1
                        Computational workflow for chemoinformatics analysis using machine learning. The first step of chemoinformatics analysis is feature extraction, through which
                        the compound is characterized by substructure fragments or other chemical descriptors (first box). The chemical features of the compound are represented by
                        chemical fingerprints and applied for compound similarity comparison based on the presence and absence of shared chemical features. The chemical fingerprint
                        can be used for predicting other chemical and physiochemical properties in QSAR/QSPR analysis using diverse machine learning models including making
                        inference from the training data by comparison (instance-based learning) or from the trained statistical model (model-based learning) (second box).




                        1540   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 8  August 2018                                                                                 REVIEWS


TABLE 1
Common chemical descriptors for QSAR/QSPR analysis
Chemical descriptors                        Based on                              Examples
Theoretical descriptors
0D                                          Molecular formula                     Molecular weights, atom counts, bond counts
1D                                          Chemical graph                        Fragment counts, functional group counts
2D                                          Structural topology                   Weiner index, Balaban index, Randic index, BCUTS
3D                                          Structural geometry                   WHIM, autocorrelation, 3D-MORSE, GETAWAY
4D                                          Chemical conformation                 Volsurf, GRID, Raptor




                                                                                                                                                      Reviews  INFORMATICS
Experimental descriptors
Hydrophobic parameters                      Hydrophobicity                        Partition coefficents (logP), hydrohobic substituent constant (p)
Electronic parameters                       Electronic properties                 Acid dissociation constant, Hammett constant
Steric parameters                           Steric properties                     Taft steric constant, Charton's constant




rectangular grid with a fixed interval and calculates the electronic,   overlap between crucial functional groups. Lo et al. developed
steric and hydrophobic contribution independently at each grid          the ShapeAlign program that combines 2D and 3D metrics based
point. The resulting MIF-based fingerprints can then be used in         on the Obabel PF2 fingerprint, shapes and pharmacophoric points
comparative molecular field analysis (CoMFA) by deriving rela-          for unsupervised 3D chemical similarity clustering [44,45]. The
tionships between 3D grid points and compound activities [35].          validation study using 20 known drug classes retrieved from the
The dependency upon the relative orientation of the molecules           directory of useful decoys (DUD) showed that the combined
within the grid box is a major limitation of 3D-QSAR techniques         metrics outperformed either 2D or 3D metrics and successfully
such as CoMFA analysis. To remove the dependency of ligand              detected shared 3D features between several structural distinct HIV
orientation in 3D-QSAR analysis, Baskin and Zhokhova recently           reverse transcriptase (HIVRT) inhibitors. A similar concept related
introduced the continuous molecular field (CMF) approach which          to pharmacophoric similarity is molecular field similarity as imple-
replaced grid points with continuous function to represent mo-          mented in the FieldAlign tool (by the CRESSET company), which
lecular fields and showed that its simplest form provides either        uses energetic probes to identify similar ligands that might not
comparable or enhanced predictive performance in comparison             have explicit structural overlap [46]. Recently, Ferreira and Couto
with state-of-the-art CoMFA methods [36].                               developed a new similarity measure called chemical sematic simi-
                                                                        larity to classify chemical compounds based on their semantic
Chemical similarity analysis                                            characterization such as drug annotation in the ChEMBL database
Chemical similarity search is a fundamental technique for ligand-       [47]. The study showed that comparing compounds by their
based drug discovery [37]. Its objective is to identify and return      functional roles improved predictions of several drug properties
database compounds with structures and bioactivities similar to         by complementing existing compound classification systems.
query compounds [38]. The chemical similarity principle, which             Analog analysis seeks to characterize chemical transformations,
states that compounds with similar structures will probably have        which are defined over pairs of molecules. Recently, the matched
similar bioactivities, is an underlying assumption of similarity-       molecular pairs (MMP) formalism has emerged as a way to define a
based virtual screening [39]. However, this assumption might not        specific type of transformation or relationship, non-ring single-
always be valid. For example, ‘activity cliffs’ where minor modifi-     bond substitutions and facilitate the development of methods for
cation of functional groups causes an abrupt change in activity         indexing and searching analog relationships [48]. The fragment-
violate this principle and can cause failure of QSAR models [40,41].    indexing algorithm developed by Hussain and Rea [48] is currently
The structural similarity of two molecules is most commonly             the most widely used MMP search method but does not support a
evaluated by computing the Tanimoto coefficient (Tc) of their           similarity search. Rensi and Altman developed a method for
chemical fingerprints. The Tc, also known as the Jaccard index, is a    computing the similarity of chemical transformations using Tani-
measure of similarity between sets that compute a similarity score      moto kernel embedded fingerprints and extended a fuzzy search
as the fraction of bits shared by two feature vectors. High Tc values   capability to the MMP framework [49]. They demonstrated the
indicate two compounds are similar but do not provide informa-          capability to query MMP relationships at multiple levels of con-
tion dimensions of similarity, such as which specific chemical          textual abstraction with stable results over a range of dataset sizes
groups they share.                                                      of over four orders of magnitude from 103 high-impact pharma-
   Chemical similarity can also be evaluated based on 3D structural     cological targets.
features of compounds. The 3D Tc is a common 3D similarity
metric that computes the fraction of shared molecular volumes           Machine learning models in QSAR
between two comparing ligands [42]. Examples of volume-based            Machine learning techniques can be broadly classified as super-
similarity implementation include the rapid overlap of chemical         vised or unsupervised learning [50] (Table 2). For the supervised
structures (ROCS) program – the most popular shape similarity           learning, labels are assigned to the training data and, once trained,
approach in drug discovery based on Gaussian representation of          the model can predict labels for given data inputs. Supervised
molecular shape [43]. An alternative 3D similarity metric is the        machine learning models include regression analysis, k-nearest
pharmacophoric similarity, which considers only the volume              neighbor (kNN), Bayesian probabilistic learning, SVMs, random

                                                                                                              www.drugdiscoverytoday.com     1541
                        REVIEWS                                                                                         Drug Discovery Today  Volume 23, Number 8  August 2018


                        TABLE 2
                        Summary of machine learning methods
                        Methods                               Descriptions                                                                                                   Refs
                        Supervised learning
                        Multiple regression analysis          A statistical process to find relationships between dependent variables and one or more independent            [61]
                                                              variables
                        k-nearest neighbor                    An instance-based learning where an object is classified by the majority rule among its k nearest neighbor,    [72]
                                                              where k is an integer
                        Naive bayes                           A probablistic approach that uses probability prior and Bayes rule to predict membership by assuming           [58]




Reviews  INFORMATICS
                                                              feature independency
                        Random forest                         A classification technique based on the essemble of multiple decision trees and majority voting rules          [76]
                        Neural network and deep learning      A model-based learning method that learns from input data based on layers of connected neurons consisting      [85]
                                                              of input layers, multiple hidden layers (for deep learning) and output layers
                        Support vector machine                A statistical method that maps data into high-dimensional space to identify a lower dimensional hyperplane     [77]
                                                              that maximizes the data separation using a nonlinear kernel. This is achieved by maximizing the margins
                                                              between hyperplanes known as support vectors
                        Unsupervised learning
                        k-means clustering                    A classsification method that classifies data into k groups by minimizing within-group distances to the        [54]
                                                              centroid
                        Hierarchical clustering               A classification method that builds a hierachy of clusters by agglomerative clustering e.g., merging smaller   [54]
                                                              clusters or divisive clustering e.g., splitting a large cluster to smaller ones
                        Principal component analysis          A statistical method that uses orthogonal procedure to transform a set of correlated features to new           [55]
                                                              independent variables called principal components
                        Independent component analysis        A statistical method that separates a multivariable output into statistical independent additive components    [52]




                        forests and neural networks. Unsupervised machine learning tech-               inhibition, human plasma protein binding and bioavailability in
                        niques learn underlying patterns of molecular features directly                animal models (rattus norvegicus) [60].
                        from unlabeled data. A special case of supervised learning is semi-
                        supervised learning or tranductive learning, in which a small                  Regression analysis
                        amount of labeled data is mixed with labeled data in the training              Regression analysis can refer to linear regression modeling for
                        process to improve the learning accuracy for modeling a small and              continuous data or logistic regression analysis modeling for cate-
                        unbalanced dataset [51]. Unsupervised methods include di-                      gorical data [61]. Given a set of training data points, the goal of
                        mensionality reduction techniques such as principal components                 linear regression analysis is to find a linear function of a set of
                        analysis (PCA), independent components analysis (ICA) and sev-                 predictor variables, such that the fitted line minimizes the dis-
                        eral supervised methods that can also support unsupervised learn-              tances to the data points along the dimensions of a set of outcome
                        ing, such as SVMs, probabilistic graphical models and neural                   variables. Early QSAR techniques like Hansch and Free–Wilson
                        networks [52–55]. Clustering algorithms represent another family               analysis make extensive use of multivariate linear regression. How-
                        of unsupervised algorithms, where the dataset is first divided by              ever, correlations between features and high-dimensional feature
                        predefined distance metrics in high-dimensional space and the                  spaces present challenges for the application of linear regression
                        labels are later assigned based on the number of observed catego-              models in QSAR. Several techniques such as regularization, di-
                        ries. Modern machine learning techniques offer a powerful suite of             mensionality reduction and genetic algorithms are available to
                        techniques to explore nonlinear SAR relationships with high                    combat the twin curses of dimensionality and collinearity, which
                        accuracy and precision.                                                        result in model overfitting and coefficient coupling which con-
                                                                                                       found accuracy and interpretability [62]. L1 regularization meth-
                        Naive Bayes                                                                    ods and evolutionary algorithms shrink the number of variables
                        Naive Bayes classifiers are probabilistic models based on Bayes’ rule          explicitly by selecting small subsets that are most relevant to the
                        [56–58]. They estimate the probability that a given item of data is            outcome being predicted by the QSAR model [63]. By contrast, L2
                        correctly assigned to a certain label based on the prior probability           regularization methods like Gaussian processes and ridge regres-
                        distribution (priors) representing the relative proportions of labels in       sion reduce the ‘effective’ number of variables (VC-dimensionality)
                        training sets. If multiple labels are presented, then the probability          without changing their actual number [64,65]. Recently, Algamal
                        associated with each label is conditionally independent. A well-               et al. demonstrated the utility of an adaptive least absolute shrink-
                        known example of this approach is the PASS program for predicting              age and selection operator (LASSO) variable selection approach for
                        drug activities [59]. In the PASS program, the priors are first estab-         predicting the anticancer potency of imidazo-pyridine derivatives
                        lished for a set of biological active compounds based on the propor-           [66]. In another study, Helguera et al. used evolutionary variable
                        tions of chemical substructures in the active and inactive class. Then,        selection to model the activity and selectivity of monoamine
                        a variant of Naive Bayes is used to estimate the drug activity based on        oxidase inhibitors [67]. By contrast, dimensionality reduction
                        the query structures using the prior probability distribution. Chen            techniques such as principal components analysis (PCA) transform
                        et al. demonstrated their efficiency in large-scale virtual screens for        large sets of correlated variables into smaller sets of uncorrelated
                        important pharmacological properties such as cytochrome P450                   features [68]. In a seminal study on QSAR classification, Gao et al.

                        1542    www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 8  August 2018                                                                            REVIEWS



used PCA to decorrelate features for prediction of estrogen receptor    voting scheme similar to kNN is used to make classification or
binding [69]. More recently, Rensi and Altman demonstrated              regression predictions for new inputs [57]. Svetnik et al. demon-
performance improvements over LASSO regression for predicting           strated the utility of random forest models in QSAR classification
activity against a broad set of pharmacological protein targets using   and regression for a number of important pharmacological trans-
kernel principal components analysis, and nonlinear variant of          porters, targets and properties such as P-glycoprotein (PGP),
PCA [70]. Another popular regression method is partial least            cyclooxegenase-2 (COX2) and blood–brain barrier permeability
squares (PLS), which couples dimensionality reduction with mul-         [77]. They achieved accuracy comparable to SVMs and neural
tivariate regression to transform predictors into uncorrelated vari-    networks with superior interpretability.




                                                                                                                                                Reviews  INFORMATICS
ables that are maximally correlated with the activity or property of
interest. Erikkson et al. recommend PLS as a first-line approach to     Support vector machines
QSAR modeling for its superior efficiency and accuracy relative to      SVMs solve the classification problem by using nonlinear kernel
explicitly combing unsupervised dimensionality with multivariate        functions to map data into high-dimensional space by finding an
regression, and PLS is used extensively in 3D-QSAR [5,71]. Howev-       optimally separating hyperplane [78]. The hyperplane is fit to
er, tight coupling of dimensionality reduction and model fitting        maximize the margin between support vectors, points nearest to
can limit utility in unsupervised or semi-supervised problems           the decision boundary and is expressed as a linear combination of
where knowledge of the outcome variable is missing or incomplete.       data points. Liu et al. used SVMs in a QSAR study of transcription
Although linear regression analysis has been successfully applied in    factors activator protein (AP)-1 and nuclear factor (NF)-kB by
many drug optimization problems, underlying linearity and vector        ethyl 2-[(3-methyl-2,5-dioxo(3-pyrrolinyl))amino]-4-(trifluoro-
space assumptions which are not valid for most QSAR problems are        methyl)pyrimidine-5-carboxylate derivatives [79]. More recently,
a significant limitation. Thus, careful selection of the features and   Nekoei et al. combined a genetic variable selection approach with
modeled system, although crucial, is sometimes insufficient to          SVMs to identify a number of structural features of aminopyr-
ensure the success of linear regression models.                         imidine-5-carbaldehyde oxime derivatives that are responsible
                                                                        for strong vascular endothelial growth factor (VEGF)-2 inhibition
k-Nearest neighbors                                                     activity [80].
In kNN, the data containing labeled and unlabeled nodes are
represented in a high-dimensional feature space and the labels          Neural networks and deep learning
from the closest nodes are transferred to the query using a majori-     Artificial neural networks (ANNs) are a family of machine learning
ty-voting rule [72,73]. Here, the value k specifies the number of       algorithms, inspired by the operations of neurons in the brain [81].
closest neighbors participating in the voting system. kNN in            Each neuron in an ANN receives numerous input signals (analo-
ligand-based virtual screening can be thought of as an extension        gous to dendrites), performs a weighted sum of the inputs, gen-
of chemical similarity search to supervised learning, where a           erates an activation response through a nonlinear activation
chemical similarity metric such as Tc is used as a measure of           function (analogous to cell body) and passes the output signals
distance between compounds, and bioactivities are predicted from        to subsequent connected neurons (analogous to axons). Multilay-
the top search results.                                                 er ANNs can be constructed by organizing neurons into different
   However, there is no principled way of choosing the number           layers and connecting neurons in consecutive layers. The combi-
of nearest neighbors to use, and values of k that are too high or       nation of nonlinear units enables ANNs to learn highly complex
low can yield unfavorable false-positive or false-negative rates.       functions of the inputs. ANNs have been widely applied to all
This was addressed by the similarity ensemble approach (SEA),           branches of chemoinformatics, including modeling QSAR/QSPR
which compares chemical similarity values to a randomized               properties of small molecules as well as performing pharmacoki-
background score similar to that used in a BLAST sequence               netic and pharmacodynamic analysis [82–84]. We refer the readers
similarity search [74]. Lo et al. proposed another approach for         to the work by Baskin et al. for a latest comprehensive review of
large-scale compound drug-target profiling called chemical sim-         ANN-based methods in chemoinformatics [85].
ilarity network analysis pull-down (CSNAP) [75]. Instead of                Deep learning networks are a recent extension of ANNs, which
defining nearest neighbor values, the CSNAP approach used a             utilize deep and specialized architectures to learn useful features
threshold network to cluster compounds based on a predefined            from raw data [86]. The recent success of deep learning provides an
Tc cut-off. After an initial clustering step, query compounds           opportunity to develop tools for automatically extracting task-
were assigned the most probable drug targets by ranking the             specific representations of chemical structures. Deep convolu-
shared targets among the first-order neighbors. Recently, Huang         tional neural networks (CNNs) comprise a subclass of deep learn-
et al. developed the most-similar ligand-based target inference         ing networks [87,88]. In CNNs, local filters scan through the input
(MOST) approach which utilizes explicit bioactivity of the most-        space to search for recurring local spatial patterns that are useful
similar ligands to predict targets of the query compound [76].          for the classification performance. Owing to unique local spatial
They showed that the MOST approach could alleviate false-               properties of images, CNNs have achieved great success in the
positive predictions associated with the common nearest neigh-          computer vision community [88,89], and have recently been
bor similarity search.                                                  applied to the biomedical field. For example, Torng and Altman
                                                                        viewed protein structures as ‘3D images’ with four different atom-
Random forest                                                           type channels, and used 3D-CNNs to analyze amino acid micro-
Random forest is an ensemble learning method where multiple             environment similarities and to predict effects of mutations in
decision trees are built based on the training data and a majority-     proteins [90].

                                                                                                            www.drugdiscoverytoday.com   1543
                        REVIEWS                                                                                                    Drug Discovery Today  Volume 23, Number 8  August 2018



                            Graph convolutional networks (GCNs) are variants of CNNs                             and the test sets for final model performance evaluation. The
                        that have been commonly applied to 2D molecular graph analysis.                          performances of the QSAR models are commonly evaluated by
                        GCNs employ similar concepts of local spatial filters, but operate                       standard metrics such as sensitivity, specificity, precision and
                        on graphs, to learn features from graph neighborhoods. Following                         recall. For unbalanced datasets, area-under-curve (AUC) derived
                        the first application of GCNs in QSAR analysis by Baskin et al. [91],                    from receiver-operating-characteristics (ROC) curves can be used.
                        different graph convolutional architectures for learning small                           Although 3D-QSAR methods like CoMFA consider structural con-
                        molecule representations have also been proposed, each defining                          formation, the approach necessitates substantial computation
                        local graph neighborhoods and convolution operations in differ-                          resource and is subject to uncertainty generated from conforma-




Reviews  INFORMATICS
                        ent ways. For example, Duvenaud et al. used different ‘degree                            tion prediction, ligand orientation and structural alignment.
                        filters’ to learn features for nodes with different degrees [32].                        Thus, the 2D-QSAR model can be competitive and sometimes
                        Kearns et al. employed ‘Weave modules’, that integrate informa-                          even superior to 3D-QSAR approaches [42,104].
                        tion from all atoms and atom pairs to learn molecular features [92].
                        More recently, Hechtlinger et al. used random walks to define the                        Concluding remarks and future directions
                        local neighborhood of each node in a graph [93].                                         Machine learning techniques have been widely applied in the field
                            Recurrent neural networks (RNNs) are another major family of                         of chemoinformatics to discover and design new drugs with super-
                        deep neural networks that have been widely used in natural                               ior biological activities. Mathematical mining of chemical graphs
                        language processing [94]. Long-short-term-memory (LSTM) net-                             enables the derivation of a constellation of 2D or 3D chemical
                        works are a subclass of RNNs that use gated units and memory cells                       descriptors, which are packaged as chemical fingerprints in a
                        to capture long- and short-term temporal dependencies within                             diverse array of machine learning models and predictive tasks.
                        input sequences [95]. LSTM networks have been applied to de novo                         A key area of innovation in the field is the marriage of big data and
                        drug design, where the LSTM model is trained to learn                                    machine learning to predict wider ranges of biological phenome-
                        ‘grammatical structures’ within SMILES strings and to output                             na. Traditional drug design methods based on simple ligand–
                        novel molecules following the learned rules [96]. Variational                            protein interactions are no longer sufficient for meeting clinical
                        autoencoders (VAEs) [97], generative adversarial networks (GANs)                         drug safety criteria. High drug attrition rates from severe side
                        [98] and deep reinforcement learning [99] have also been applied                         effects often involve biological pathways and systematic responses
                        to learning latent representations of molecules [100] and to gen-                        at higher levels. Consequently, incorporating multiple data types
                        erating new compounds with desired molecular properties                                  and sources, also known as ‘data fusion’ techniques, that aggregate
                        [101,102].                                                                               structural, genetic and pharmacological data from the molecular
                                                                                                                 to organism level, will be crucial for the discovery of safer and
                        QSAR modeling                                                                            more-effective drugs [105]. Likewise, novel machine learning
                        The general protocol for constructing QSAR models for drug                               models capable of processing big data at high volume, velocity
                        discovery has been systematized and consists of several modular                          and veracity with great versatility are also needed. Recent evolu-
                        steps involving the chemoinformatics and machine learning tech-                          tion in deep learning networks has proven to be a promising
                        niques previously discussed. The first step is ‘molecular encoding’                      architecture for efficient learning from massive datasets for mod-
                        where the chemical features and properties are derived from                              ern drug discovery campaigns [106]. Other aspects of machine
                        chemical structures or lookup of experimental results. Second, a                         learning techniques such as increased data interpretability to
                        feature selection step is performed where unsupervised learning                          prove mechanistic hypothesis as well as methods preventing over-
                        techniques are used to identify the most relevant properties and                         fitting are also important topics that warrant further development
                        reduce the dimensionality of the feature vector. Finally, in the                         in the field of machine-learning-based drug discovery.
                        learning phase, a supervised machine learning model is applied to
                        discover an empirical function (either explicitly or implicitly) that                    Acknowledgments
                        can achieve an optimal mapping between the input feature vectors                         We thank all members of the Helix group at Stanford University for
                        and the biological responses. Building an accurate QSAR model                            their helpful feedback and suggestions. The project was supported
                        also requires careful consideration and selection of the SAR data-                       by Stanford Dean’s Postdoctoral Fellowship, Genentech, Pfizer and
                        sets used for training and model validation [103]. This includes                         the following funding sources: NIHGM102365 and
                        strict separation of training and test sets for initial model creation                   FDAU01FD004979.



                        References
                          1 Varnek, A. and Baskin, I. (2012) Machine learning methods for property prediction      6 Varnek, A. and Baskin, I.I. (2011) Chemoinformatics as a theoretical chemistry
                            in chemoinformatics: Quo Vadis? J. Chem. Inf. Model. 52, 1413–1437                       discipline. Mol. Inf. 30, 20–32
                          2 Ali, S.M. et al. (1997) Butitaxel analogues: synthesis and structure-activity          7 Bajorath, J.R., ed. (2011) Chemoinformatics and Computational Chemical Biology,
                            relationships. J. Med. Chem. 40, 236–241                                                 Humana Press
                          3 Cherkasov, A. et al. (2014) QSAR modeling: where have you been? Where are you          8 Kapetanovic, I.M. (2008) Computer-aided drug discovery and development
                            going to?. J. Med. Chem. 57, 4977–5010                                                   (CADDD): in-silico-chemico-biological approach. Chem. Biol. Interact. 171, 165–176
                          4 Kubinyi, H. (1988) Free Wilson analysis. Theory, applications and its relationship     9 Bonchev, D. and Rouvray, D.H., eds (1991) Chemical Graph Theory: Introduction
                            to Hansch analysis. Quant. Struct. Act. Relat. 7, 121–133                                and Fundamentals, Abacus Press
                          5 Gasteiger, J., ed. (2003) Handbook of Chemoinformatics: from Data to Knowledge,       10 Garcia-Domenech, R. et al. (2008) Some new trends in chemical graph theory.
                            Wiley-VCH                                                                                Chem. Rev. 108, 1127–1169



                        1544    www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 8  August 2018                                                                                                                    REVIEWS


 11 Trinajstić, N., ed. (1983) Chemical Graph Theory, CRC Press                              47 Ferreira, J.D. and Couto, F.M. (2010) Semantic similarity for automatic
 12 Cormen, T.H. and Cormen, T.H., eds (2001) Introduction to Algorithms, MIT Press              classification of chemical compounds. PLoS Comput. Biol. 6
 13 Fourches, D. and Tropsha, A. (2013) Using graph indices for the analysis and              48 Hussain, J. and Rea, C. (2010) Computationally efficient algorithm to identify
    comparison of chemical datasets. Mol. Inf. 32, 827–842                                       matched molecular pairs (MMPs) in large data sets. J. Chem. Inf. Model. 50, 339–348
 14 Khan, A.U. (2016) Descriptors and their selection methods in QSAR analysis:               49 Rensi, S. and Altman, R.B. (2017) Flexible analog search with kernel PCA
    paradigm for drug design. Drug Discov. Today 21, 1291–1302                                   embedded molecule vectors. Comput. Struct. Biotechnol. J. 15, 320–327
 15 Testa, B. and Seiler, P. (1981) Steric and lipophobic components of the                   50 Nasrabadi, N.M. (2007) Pattern recognition and machine learning. J. Electron.
    hydrophobic fragmental constant. Arzneimittelforschung. 31, 1053–1058                        Imag. 16, 049901
 16 Hansch, C. et al. eds (1995) Exploring QSAR, American Chemical Society                    51 Kondratovich, E. et al. (2013) Transductive support vector machines: promising
 17 Consonni, V. and Todeschini, R., eds (2000) Handbook of Molecular Descriptors,               approach to model small and unbalanced datasets. Mol. Inf. 32, 261–266
    Wiley-VCH                                                                                 52 Hyvarinen, A. and Oja, E. (2000) Independent component analysis: algorithms




                                                                                                                                                                                           Reviews  INFORMATICS
 18 Bajorath, J. (2001) Selected concepts and investigations in compound                         and applications. Neural Netw. 13, 411–430
    classification, molecular descriptor analysis, and virtual screening. J. Chem. Inf.       53 Chuprina, A. et al. (2010) Drug- and lead-likeness, target class, and molecular
    Comput. Sci. 41, 233–245                                                                     diversity analysis of 7.9 million commercially available organic compounds
 19 Hong, H. et al. (2008) Mold(2), molecular descriptors from 2D structures for                 provided by 29 suppliers. J. Chem. Inf. Model. 50, 470–479
    chemoinformatics and toxicoinformatics. J. Chem. Inf. Model. 48, 1337–1344                54 MacCuish, J.D. and MacCuish, N.E. (2014) Chemoinformatics applications of
 20 Sawada, R. et al. (2014) Benchmarking a wide range of chemical descriptors for               cluster analysis. Comput. Mol. Sci. 4, 34–48
    drug–target interaction prediction using a chemogenomic approach. Mol. Inf. 33,           55 Akella, L.B. and DeCaprio, D. (2010) Cheminformatics approaches to analyze
    719–731                                                                                      diversity in compound screening libraries. Curr. Opin. Chem. Biol. 14, 325–330
 21 Chavan, S. et al. (2014) Towards global QSAR model building for acute toxicity:           56 Bender, A. et al. (2006) Bayes affinity fingerprints improve retrieval rates in virtual
    Munro database case study. Int. J. Mol. Sci. 15, 18162–18174                                 screening and define orthogonal bioactivity space: when are multitarget drugs a
 22 Saiz-Urra, L. et al. (2007) Quantitative structure-activity relationship studies of          feasible concept? J. Chem. Inf. Model. 46, 2445–2456
    HIV-1 integrase inhibition. 1. GETAWAY descriptors. Eur. J. Med. Chem. 42, 64–70          57 Schierz, A.C. (2009) Virtual screening of bioassay data. J. Cheminf. 1, 21
 23 Karelson, M. et al. (1996) Quantum-chemical descriptors in QSAR/QSPR studies.             58 Hert, J. et al. (2006) New methods for ligand-based virtual screening: use of data
    Chem. Rev. 96, 1027–1044                                                                     fusion and machine learning to enhance the effectiveness of similarity searching.
 24 Kubinyi, H. et al. eds (1998) 3D QSAR in Drug Design, Kluwer Academic                        J. Chem. Inf. Model. 46, 462–470
 25 Sliwoski, G. et al. (2016) Autocorrelation descriptor improvements for QSAR:              59 Poroikov, V.V. et al. (2000) Robustness of biological activity spectra predicting by
    2DA_Sign and 3DA_Sign. J. Comput. Aided Mol. Des. 30, 209–217                                computer program PASS for noncongeneric sets of chemical compounds. J. Chem.
 26 Hu, Y. et al. (2017) Recent advances in scaffold hopping. J. Med. Chem. 60, 1238–            Inf. Comput. Sci. 40, 1349–1355
    1246                                                                                      60 Chen, B. et al. (2012) Comparison of random forest and Pipeline Pilot Naive Bayes
 27 Andrade, C.H. et al. (2010) 4D-QSAR: perspectives in drug design. Molecules 15,              in prospective QSAR predictions. J. Chem. Inf. Model. 52, 792–803
    3281–3294                                                                                 61 Marill, K.A. (2004) Advanced statistics: linear regression, part II: multiple linear
 28 Ash, J. and Fourches, D. (2017) Characterizing the chemical space of ERK2 kinase             regression. Acad. Emerg. Med. 11, 94–102
    inhibitors using descriptors computed from molecular dynamics trajectories. J.            62 Kubinyi, H. (1996) Evolutionary variable selection in regression and PLS analyses.
    Chem. Inf. Model. 57, 1286–1299                                                              J. Chemom. 10, 119–133
 29 Raymond, J.W. and Willett, P. (2002) Effectiveness of graph-based and fingerprint-        63 Frank, L.E. and Friedman, J.H. (1993) A statistical view of some chemometrics
    based similarity measures for virtual screening of 2D chemical structure databases.          regression tools. Technometrics 35, 109–135
    J. Comput. Aided Mol. Des. 16, 59–71                                                      64 Hoerl, A.E. and Kennard, R.W. (1970) Ridge regression: biased estimation for
 30 Yeo, W.K. et al. (2012) Extraction and validation of substructure profiles for               nonorthogonal problems. Technometrics 12, 55–67
    enriching compound libraries. J. Comput. Aided Mol. Des. 26, 1127–1141                    65 Seeger, M. (2004) Gaussian processes for machine learning. Int. J. Neural Syst. 14,
 31 Heikamp, K. and Bajorath, J. (2011) Large-scale similarity search profiling of               69–106
    ChEMBL compound data sets. J. Chem. Inf. Model. 51, 1831–1839                             66 Algamal, Z.Y. et al. (2015) High-dimensional QSAR prediction of anticancer
 32 Duvenaud, D.K. et al. (2015) Convolutional networks on graphs for learning                   potency of imidazo [4,5-b] pyridine derivatives using adjusted adaptive LASSO. J.
    molecular fingerprints. In Advances in Neural Information Processing Systems (Jordan,        Chemometrics 29, 547–556
    M.I., ed.), pp. 2224–2232, MIT Press                                                      67 Helguera, A.M. et al. (2013) Combining QSAR classification models for predictive
 33 Verma, J. et al. (2010) 3D-QSAR in drug design—a review. Curr. Top. Med. Chem. 10,           modeling of human monoamine oxidase inhibitors. Eur. J. Med. Chem. 59, 75–90
    95–115                                                                                    68 Owen, J.R. et al. (2011) Visualization of molecular fingerprints. J. Chem. Inf. Model.
 34 Goodford, P.J. (1985) A computational procedure for determining energetically                51, 1552–1563
    favorable binding sites on biologically important macromolecules. J. Med. Chem.           69 Gao, H. et al. (1999) Binary quantitative structure–activity relationship (QSAR)
    28, 849–857                                                                                  analysis of estrogen receptor ligands. J. Chem. Inf. Comput. Sci. 39, 164–168
 35 Cramer, R.D. et al. (1988) Comparative molecular field analysis (CoMFA). 1. Effect        70 Rensi, S.E. and Altman, R.B. (2017) Shallow representation learning via kernel PCA
    of shape on binding of steroids to carrier proteins. J. Am. Chem. Soc. 110, 5959–            improves QSAR modelability. J. Chem. Inf. Model. 57, 1859–1867
    5967                                                                                      71 Eriksson, L. et al. (2003) Methods for reliability and uncertainty assessment and for
 36 Baskin, I.I. and Zhokhova, N.I. (2013) The continuous molecular fields approach              applicability evaluations of classification- and regression-based QSARs. Environ.
    to building 3D-QSAR models. J. Comput. Aided Mol. Des. 27, 427–442                           Health Perspect. 111, 1361–1375
 37 Sheridan, R.P. and Kearsley, S.K. (2002) Why do we need so many chemical                  72 Khanfar, M.A. and Taha, M.O. (2013) Elaborate ligand-based modeling coupled
    similarity search methods? Drug Discov. Today 7, 903–911                                     with multiple linear regression and k nearest neighbor QSAR analyses unveiled
 38 Maldonado, A.G. et al. (2006) Molecular similarity and diversity in                          new nanomolar mTOR inhibitors. J. Chem. Inf. Model. 53, 2587–2612
    chemoinformatics: from theory to applications. Mol. Divers. 10, 39–79                     73 Sahigara, F. et al. (2013) Defining a novel k-nearest neighbours approach to assess
 39 Bajorath, J. (2017) Molecular similarity concepts for informatics applications.              the applicability domain of a QSAR model for reliable predictions. J.
    Methods Mol. Biol. 1526, 231–245                                                             Cheminformatics 5, 27
 40 Hu, Y. et al. (2013) Advancing the activity cliff concept. F1000Res 2, 199                74 Keiser, M.J. et al. (2007) Relating protein pharmacology by ligand chemistry. Nat.
 41 Stumpfe, D. et al. (2014) Advancing the activity cliff concept, part II. F1000Res 3, 75      Biotechnol. 25, 197–206
 42 Hu, G. et al. (2012) Performance evaluation of 2D fingerprint and 3D shape                75 Lo, Y.C. et al. (2015) Large-scale chemical similarity networks for target profiling of
    similarity methods in virtual screening. J. Chem. Inf. Model. 52, 1103–1113                  compounds identified in cell-based chemical screens. PLoS Comput. Biol. 11,
 43 Rush, T.S., 3rd et al. (2005) A shape-based 3-D scaffold hopping method and its              e1004153
    application to a bacterial protein?protein interactio. J. Med. Chem. 48, 1489–1495        76 Huang, T. et al. (2017) MOST: most-similar ligand based approach to target
 44 Lo, Y.C. et al. (2016) 3D chemical similarity networks for structure-based target            prediction. BMC Bioinf. 18, 165
    prediction and scaffold hopping. ACS Chem. Biol. 11, 2244–2253                            77 Svetnik, V. et al. (2003) Random forest: a classification and regression tool for
 45 Lo, Y.C. et al. (2017) Computational cell cycle profiling of cancer cells for                compound classification and QSAR modeling. J. Chem. Inf. Comput. Sci. 43, 1947–
    prioritizing FDA-approved drugs with repurposing potential. Sci. Rep. 7, 11261               1958
 46 Cheeseright, T.J. et al. (2008) FieldScreen: virtual screening using molecular fields:    78 Noble, W.S. (2006) What is a support vector machine? Nat. Biotechnol. 24, 1565–
    application to the DUD data set. J. Chem. Inf. Model. 48, 2108–2117                          1567


                                                                                                                                             www.drugdiscoverytoday.com          1545
                        REVIEWS                                                                                                         Drug Discovery Today  Volume 23, Number 8  August 2018


                        79 Liu, H. et al. (2003) QSAR study of ethyl 2-[(3-methyl-2, 5-dioxo (3-pyrrolinyl))          92 Kearnes, S. et al. (2016) Molecular graph convolutions: moving beyond
                           amino]-4-(trifluoromethyl) pyrimidine-5-carboxylate: an inhibitor of AP-1 and                 fingerprints. J. Comput. Aided Mol. Des. 30, 595–608
                           NF-kB mediated gene expression based on support vector machines. J. Chem. Inf.             93 Hechtlinger, Y. et al. (2017) A generalization of convolutional neural networks to
                           Comput. Sci. 43, 1288–1296                                                                    graph-structured data. Available at: https://arxiv.org/pdf/1704.08165.pdf
                        80 Nekoei, M. et al. (2015) QSAR study of VEGFR-2 inhibitors by using genetic                 94 Bahdanau, D. et al. (2014) Neural machine translation by jointly learning to align
                           algorithm-multiple linear regressions (GA-MLR) and genetic algorithm-support                  and translate. arXiv:1409.0473
                           vector machine (GA-SVM): a comparative approach. Med. Chem. Res. 24, 3037–                 95 Graves, A. et al. (2013) Speech recognition with deep recurrent neural networks.
                           3046                                                                                          Acoustics, Speech and Signal Processing, 2013 IEEE International Conference 6645–6649
                        81 Zurada, J.M., ed. (1992) Introduction to Artificial Neural Systems, West St. Paul          96 Segler, M.H. et al. (2017) Generating focused molecule libraries for drug discovery
                        82 Myint, K.-Z. et al. (2012) Molecular fingerprint-based artificial neural networks             with recurrent neural networks. Available at: https://arxiv.org/pdf/1701.01329.
                           QSAR for ligand biological activity predictions. Mol. Pharm. 9, 2912–2923                     pdf




Reviews  INFORMATICS
                        83 Devillers, J. (2004) Prediction of mammalian toxicity of organophosphorus                  97 Kingma, D.P. and Welling, M. (2013) Auto-encoding variational bayes.
                           pesticides from QSTR modeling. SAR QSAR Environ. Res. 15, 501–510                             arXiv:1312.6114
                        84 Gobburu, J.V. and Chen, E.P. (1996) Artificial neural networks as a novel approach         98 Goodfellow, I. et al. (2014) Generative adversarial nets. In Advances in Neural
                           to integrated pharmacokinetic-pharmacodynamic analysis. J. Pharm. Sci. 85, 505–               Information Processing Systems (Jordan, M.I., ed.), pp. 2672–2680, MIT Press
                           510                                                                                        99 Mnih, V. et al. (2015) Human-level control through deep reinforcement learning.
                        85 Baskin, I.I. et al. (2016) A renaissance of neural networks in drug discovery. Expert         Nature 518, 529
                           Opin. Drug Discov. 11, 785–795                                                            100 Kusner, M.J. et al. (2017) Grammar variational autoencoder. arXiv:1703.01925
                        86 LeCun, Y. et al. (2015) Deep learning. Nature 521, 436–444                                101 Kadurin, A. et al. (2017) druGAN: an advanced generative adversarial autoencoder
                        87 LeCun, Y. et al. (1990) Handwritten digit recognition with a back-propagation                 model for de novo generation of new molecules with desired molecular properties
                           network. In Advances in Neural Information Processing Systems (Jordan, M.I., ed.), pp.        in silico. Mol. Pharm. 14, 3098–3104
                           396–404, MIT Press                                                                        102 Olivecrona, M. et al. (2017) Molecular de-novo design through deep reinforcement
                        88 Krizhevsky, A. et al. (2012) Imagenet classification with deep convolutional neural           learning. J. Cheminf. 9, 48
                           networks. In Advances in Neural Information Processing Systems (Jordan, M.I., ed.), pp.   103 Tropsha, A. (2010) Best practices for QSAR model development, validation, and
                           1097–1105, MIT Press                                                                          exploitation. Mol. Inf. 29, 476–488
                        89 Szegedy, C. et al. (2014) Going deeper with convolutions. arXiv 1409, 4842                104 Nettles, J.H. et al. (2006) Bridging chemical and biological space: target fishing
                        90 Torng, W. and Altman, R.B. (2017) 3D deep convolutional neural networks for                   using 2D and 3D molecular descriptors. J. Med. Chem. 49, 6802–6810
                           amino acid environment similarity analysis. BMC Bioinf. 18, 302                           105 Searls, D.B. (2005) Data integration: challenges for drug discovery. Nat. Rev. Drug
                        91 Baskin, I.I. et al. (1997) A neural device for searching direct correlations between          Discov. 4, 45–58
                           structures and properties of chemical compounds. J. Chem. Inf. Comput. Sci. 37,           106 Chen, H. et al. (2018) The rise of deep learning in drug discovery. Drug Discov.
                           715–721                                                                                       Today http://dx.doi.org/10.1016/j.drudis.2018.01.039




                        1546   www.drugdiscoverytoday.com
