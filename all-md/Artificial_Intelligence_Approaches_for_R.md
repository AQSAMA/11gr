                                                  Current Pharmaceutical Design, 2007, 13, 000-000                                            1


Artificial Intelligence Approaches for Rational Drug Design and Discovery

Wodzisaw Duch1,2,*, Karthikeyan Swaminathan3 and Jarosaw Meller1,3

1
 Department of Informatics, Nicolaus Copernicus University, Grudzidzka 5, 87100 Toru, Poland; 2School of
Computer Engineering, Nanyang Technological University, Singapore and 3Division of Biomedical Informatics,
Children’s Hospital Research Foundation, 3333 Burnet Avenue, Cincinnati, OH 45242, USA

            Abstract: Pattern recognition, machine learning and artificial intelligence approaches play an increasingly important role
            in rational drug design, screening and identification of candidate molecules and studies on quantitative structure-activity
            relationships (QSAR). In this review, we present an overview of basic concepts and methodology in the fields of machine
            learning and artificial intelligence (AI). An emphasis is put on methods that enable an intuitive interpretation of the results
            and facilitate gaining an insight into the structure of the problem at hand. We also discuss representative applications of
            AI methods to docking, screening and QSAR studies. The growing trend to integrate computational and experimental
            efforts in that regard and some future developments are discussed. In addition, we comment on a broader role of machine
            learning and artificial intelligence approaches in biomedical research.
Key Words: QSAR, rational drug design, docking, artificial intelligence, machine learning, pattern recognition, neural
networks, support vector regression.

INTRODUCTION                                                                 the primary DNA sequence [8-10], and prediction of second-
                                                                             ary structures from the amino acid sequence [11].
    Artificial Intelligence (AI) is defined here in very broad
terms as a field that deals with the design and application of                   In the realm of drug design, AI techniques are being used
algorithms for analysis of, learning from and interpreting                   to classify candidate compounds in terms of their activity
data. Thus, broadly defined AI encompasses many branches                     and other properties. For example, a predictive model
of statistical and machine learning, pattern recognition,                    capable of approximating the strength of binding for candi-
clustering, similarity-based methods, logics and probability                 date molecules may be developed based on experimentally
theory, as well as biologically motivated approaches, such as                measured binding affinities for a range of substrates. Such
neural networks, evolutionary computing or fuzzy modeling,                   predictors can subsequently be used for fast in silico
collectively described as “computational intelligence” [1-5].                screening and identification of potential drugs with desired
Typical applications of AI methods involve selection of                      properties [12]. Moreover, AI methods are also being used to
relevant information, data modeling, classification and                      identify informative biomarkers that correlate with tested
regression, optimization and prediction. In this review, we                  outcomes. Food and Drug Administration (FDA) allows for
focus on those aspects of AI methodology that are relevant                   monitoring the effectiveness of drugs using such biomarkers.
for drug design and discovery.                                               For example, changes in cholesterol levels may be used to
                                                                             measure the effectiveness of some drugs because low choles-
    Many AI problems involve capturing complex relations
                                                                             terol level correlates well with a healthy cardiovascular sys-
between relevant descriptors (attributes used to represent
                                                                             tem. On the other hand, traditional drug development process
objects of interest or similarities between these objects), and
                                                                             takes many years and is very costly, relying on clinical eva-
observed outcomes (e.g. biological activity of a chemical
                                                                             luation of efficacy and safety of new drugs, their influence
compound [6]). Multiple examples of such relationships are
                                                                             on clinical symptoms and mortality rates.
often available as a result of experimental studies, e.g., on
complex molecular systems and processes. The advantage of                        The structure of the review is as follows. In the next
AI approaches is that they can be applied to learn from exam-                section, general concepts pertaining to machine learning and
ples and develop predictive models even when our under-                      more broadly AI are introduced, with focus on learning from
standing of the underlying molecular processes is limited, or                examples with known outcomes (supervised learning).
when computational simulations based on fundamental                          Several AI approaches that are widely used in the field of
physical models are too expensive to carry out (for general                  drug design, including regression and classification problems
overview of machine learning in science see, e.g. [7]).                      and techniques to solve them, are briefly revisited. In the
Canonical examples of successful applications of statistical                 third section, the issues of finding appropriate representation
and machine learning methods include gene prediction from                    of the problem, model complexity as well as understanding
                                                                             and interpretation of the results of data analysis are
                                                                             discussed. In the next part, an overview of applications of AI
*Address correspondence to this author at the Department of Informatics,
Nicolaus Copernicus University, Grudzidzka 5, 87100 Toru, Poland;
                                                                             methods to QSAR, docking and other problems in drug
E-mail: wduch@is.umk.pl


                                               1381-6128/07 $50.00+.00       © 2007 Bentham Science Publishers Ltd.
2 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                    Duch et al.

design and discover is given, followed by discussion of                Most pattern recognition methods of classification and
future directions and challenges in the field.                     regression are formulated assuming a common vector space
                                                                   representation of all input attributes. It is important to
OVERVIEW OF AI APPROACHES                                          realize, however, that many problems in drug design cannot
    There are many alternative methods and formulations for        be naturally represented using a common vector space. In
learning a predictor from data and for other relevant appli-       particular, the molecules considered may be quite diverse,
cations of AI methods considered here. Moreover, there is a        implying vectors of different size. Therefore, alternative
variety of existing implementations and software packages          approaches have been proposed that rely on similarities
that can be applied, e.g., when solving specific data mining       between classified molecules or their structural descriptor,
and analysis problems in the context of drug design and            e.g., defined in terms of trees or graphs to capture structural
discovery. Consequently, it is often difficult (especially for a   relations between chemical groups or individual atoms.
non-specialist) to assess the usefulness and limitations of a      Although methods based on structural representations are not
particular method for the problem at hand. One of the goals        yet common, in recent years several new approaches with
of this review is to provide the reader with a conceptual and      numerous potential applications have been formulated [13-
practical framework to better navigate this field. We start by     15].
informally introducing some central concepts, including                There are many learning algorithms that use different
supervised and unsupervised learning, classification and           underlying formulations and models to construct a specific
regression, as well as feature selection and aggregation. Next,    discriminatory function and the resulting decision boundaries
a brief non-technical introduction to selected AI methods is       to classify the data. In general, there are two groups of classi-
provided, with emphasis on underlying ideas, advantages            ification methods: those that partition the “feature space”
and limitations of different approaches.                           using hyperplanes (i.e. a plane in high-dimensional spaces)
    In order to introduce some basic concepts, let us assume       or non-linear surfaces into regions containing data from a
that our goal is to predict various characteristics of candidate   single class, and those that use prototypes and similarity eva-
compounds, such as their toxicity or affinity for binding to       luations to define such regions (frequently localized around
their targets. These characteristics will be represented by        the prototypes). For example, a simple linear “classifier”
“target variables”, with values indicating the type (class) or     may be obtained in the “feature space” by finding a hyper-
continuous attributes of candidate compounds. Specifically,        plane that separates two classes of training vectors, or, alter-
if the target variable to be predicted has a few symbolic or       natively, the most similar labeled prototypes may be used to
numerical values the problem is of the classification type,        classify a new data point. In the following, we present
and if the target value is continuous or has many numerical        examples of both approaches.
values the problem is of the regression type. If each data
                                                                   Linear Discriminant Analysis and Support Vector
sample is given a label or has an associated target value, then
                                                                   Machines
supervised learning techniques for classification or regress-
ion can be used to develop a predictor. If no such informa-            The name “Linear Discriminant Analysis” (LDA) refers
tion is available for known data samples, then unsupervised        to the one of the oldest groups of classification methods.
learning techniques are used to discover interesting struc-        These methods find a hyperplane in the vector space X that
tures in data, e.g., clusters or patterns. The essence of super-   separates vectors of one group (e.g., toxic substances) from
vised learning approach, which is the focus of this review, is     another group (non-toxic substances). Two-class problems
to learn from known examples in order to subsequently make         are sufficient in most cases because if more than two classes
predictions for new instances of data. In the case of classi-      are defined a single class may be separated from the
fication problems, the training examples are assigned class        remaining ones. A hyperplane W for N features Xi may be
labels (e.g. active vs. inactive for a chemical compound           found using many algorithms [3-5], providing combination
considered as a potential drug) and the task is to train a         of feature values:
system that can be used to classify new data points.                                          N
    Another crucial consideration is the choice of an appro-           Y = W  X + W0 = Wi X i + W0 > 0
priate representation of the problem at hand. The most                                       i =1
common representation is based on a vector X of numerical          for vectors X from the first group, and Y<0 for vectors of the
and/or symbolic values Xi of a set of attributes (or features)
                                                                   second group. Results on a new data that have not been used
that describe objects (such as molecules or amino acid
                                                                   for determining coefficients W, will usually be better if the
residues) or states to be classified. If large amount of infor-
                                                                   hyperplane decision border W is placed as far from the data
mation is provided, then relevant features should be first
                                                                   as possible, increasing the margin between the decision
identified (feature selection) or extracted (feature aggrega-
                                                                   boundary and data points. This idea is explored explicitly in
tion or transformation). For example, an amino acid residue
                                                                   linear support vector machines (SVMs), which may be
in a protein may be represented in terms of its physico-chem-
                                                                   regarded as generalizations of LDA classifiers and are based
ical properties or one can take into account the evolutionary
                                                                   on a learning algorithm that selects all vectors close to the
context of this residue, e.g., by considering patterns of
                                                                   decision boundary to “support” the orientation of the hyper-
substitutions at that position in homologous proteins [11].
                                                                   plane W. When the information contained in features is not
Artificial Intelligence Approaches for Rational Drug Design                               Current Pharmaceutical Design, 2007, Vol. 13, No. 00   3

sufficient to achieve linear separability, a tradeoff between             using some functions hk(X)=(Wk.X+Wk0), where the scalar
the margin of separation and the misclassification error                  functions (x) are usually chosen to be logistic functions i.e.
needs to be specified.                                                    they have a sigmoidal shape with output bounded by
    An alternative approach is to add more features, either by            maximum and minimum values. As a result, the outputs are
measuring or calculating new properties, or combining exist-              in general non-linear functions of inputs (see Fig. 2).
ing features (e.g. taking products or ratios). Extended fea-
tures spaces may lead to some data becoming linearly
separable. A simple trick to avoid explicit consideration of
new features is to define a “kernel function” K(W,X) that
computes the combination (scalar product) W.X in some
high-dimensional space. Various classifiers known as
“kernel machines”, including non-linear versions of SVMs,
use this trick to achieve separability in the extended space.
The separating hyperplane may subsequently be mapped
back into the original feature space in order to obtain a non-
linear separating hypersurface (see Fig. 1). Popular choices
for kernel functions are low-order polynomial functions
K(W,X)=(W.X)n or Gaussian functions K(W,X)=exp
(|WX|2). More sophisticated kernels, reflecting some prior
knowledge about the specific problem analyzed, may be
designed [16]. Due to their efficiency and overall excellent
performance, such classifiers have achieved great popularity
in recent years [17].
                                                                           Fig. (2). An example of a multilayer perceptron with one hidden
Neural Networks                                                            layer and a binary output layer for two-class classification
                                                                           problems.
    Another solution that goes beyond LDA is provided by
neural networks (NNs). NNs can generate arbitrary non-                        There is a distant analogy between NNs and the activity
linear decision boundaries by addition of many simple func-               of biological neurons that sum input signals weighted by the
tions. This is typically achieved by a multi-stage transfor-              strength of synaptic connections and send output signals that
mation, which may be represented graphically as a network                 are bounded by some maximum values. For that reason NNs’
(directed graph) of interconnected layers of “computing”                  nodes are called artificial neurons or perceptrons. A number
nodes that integrate input signals from previous layers. In               of these nodes connected to the same input form a layer that
particular, the input features (attributes), Xi , are represented         transforms the input vector X to the vector of hidden layer
by individual nodes in the input layer and are subsequently               activities H. NNs with sigmoidal-shape activation functions
transformed into a new set of features using several                      are called “multilayered perceptrons” (MLP). In general,
hyperplanes, Wk, corresponding to the hidden layer nodes                  neural networks are basically function-mapping systems for
(here for simplicity we assume that only one hidden layer is              classification and regression that can learn how to associate
used). In other words, the inputs for the hidden layer nodes              numerical inputs with arbitrary outputs, changing their
are linear combinations of the original N inputs Xi, with the             internal parameters. Many training algorithms have been
coefficients of the linear combination, Wik, associated with              devised to find parameters W that fit inputs X to the desired
connections between the input node i and hidden layer node                outputs [3-5].
k. The hidden layer nodes transform these signals further,




Fig. (1). Kernel-based approaches for classification: a) data distribution in the feature space X where no separating hyperplane exists; b) data
distribution in the extended feature space H with one of the possible separating hyperplanes shown; c) non-linear decision boundary in the
original feature space.
4 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                   Duch et al.

Self-Organizing Maps                                                class label, providing classical prepositional logic rules.
                                                                    Many other methods to extract logical rules from data are
    Another type of neural network has been inspired by the
                                                                    reviewed in [21-24]. If the problem has an inherent logical
self-organizing developmental processes that lead to the
                                                                    structure they frequently provide the best and the most
topographical organization of auditory, visual and somato-
                                                                    intuitive results. Furthermore, symbolic information may be
sensory cortex [1-2]. The Self-Organized Mapping (SOM,
                                                                    handled in a natural way in this framework by using proba-
also called the Kohonen network) is a grid with nodes that
                                                                    bilistic data-dependent similarity measures and based on
adjust their parameters to the incoming data. After the
                                                                    them logical rules. However, mixing features of different
presentation of a vector X to node i, with parameters Wi, the
                                                                    types makes the interpretation difficult in some applications.
vector that is most similar to X is selected as a “winner”
representing node i. At the same time, parameters of grid           Graphical Probabilistic Models
nodes that are close to the winning node i are adjusted to
make them more similar to Wi. As a result of many presen-               Many classification and regression models that transform
tations of input data, parameters of a whole group of nodes         features characterizing objects to class labels or numerical
become clustered around the peaks of the data density in the        values ignore the fact that local interdependencies between
feature space. Therefore, SOM can be regarded as a cluster-         some features may exist. For example, some features may be
ing method and may also be used to visualize the structure of       first used in order to generate intermediate descriptors, with
highly dimensional data, as reflected in activations of the         the goal of improving the final classification. A family of
nodes in the grid.                                                  probabilistic graphical models may be used to capture such
                                                                    dependencies in an explicit way, directly reflecting the input
Similarity Based Approaches                                         data structures [25-26]. In particular, Bayesian networks
                                                                    allow one to incorporate conditional probabilities, with net-
    Kernel-based approaches use implicitly the notion of
                                                                    work connections representing variables that determine the
similarity between objects, e.g., in order to find the decision
                                                                    probability distribution of a variable associated with a node.
boundary in the feature space. There is a whole group of
                                                                    Hidden Markov Models (HMMs) provide one example of a
methods that use similarity (or dissimilarity, i.e., distance) to
                                                                    successful realization of probabilistic graphical models, with
known samples (prototypes) directly. For example, the k-
                                                                    applications in sequence modeling and other areas of bioin-
nearest neighbors (k-NN) method [4] compares new cases to
                                                                    formatics [27-28] It should be noted, however, that (as with
all known reference cases (prototypes) and assigns each
                                                                    NNs) the choice of an appropriate topology of the graph and
point to the class represented by the majority of its k nearest     the optimization of parameters (e.g. transition and emission
neighbors, providing flexible decision boundaries. Variants         probabilities) may be computationally quite demanding for
of this method use different similarity functions, e.g., weigh-
                                                                    these models.
ing contributions of the reference vectors, selecting and
optimizing reference vectors, adjusting cost functions for          Inductive Logic Programming
different types of errors, and other parameters and proce-
dures [18]. Similarity-based models may be used for classi-             Structured data may be described in terms of a set of
fication, regression, clustering and to address the problem of      relationships that can be expressed using logical formulas.
missing feature values. They do not require an explicit             Inductive Logic Programming (ILP) is a subfield of AI tech-
numerical representation; just the distance matrix D(X,Y)           niques that use the background knowledge to derive logical
between objects X, Y. Therefore, they may be used in con-           rules from positive and negative facts stored typically in
junction with any method for evaluation of similarity in            relational databases. The language of predicate logic allows
chemical applications [19].                                         ILP approach to incorporate complex concepts, e.g., repre-
                                                                    senting all atoms, bonds, and other properties of a molecule.
Logical Rules                                                       ILP has a great potential, especially for symbolic data. In
                                                                    addition, ILP has interesting connections with graphical
    Similarity based methods may also be used to elucidate
                                                                    models and stochastic grammars and may be combined with
the structure of data. In particular, the nearest neighbor
                                                                    statistical approaches [29-30]. Unfortunately, even though
approach may be represented in terms of decision rules, e.g.,
                                                                    ILP can inductively learn (in principle) any function, the
if D(X,R1) < D(X,R2) then X has the same class as the
                                                                    space of all logical theories is extremely large, causing
prototype R1 (and the class of the prototype R2 otherwise).
                                                                    problems with the efficiency of learning.
Alternatively, a threshold rule may be introduced: if the
distance D(X,R1) < 1 then X has the same class as R1. In the       Evolutionary Computing
latter case, the decision boundaries are localized around the
prototype R1. This type of rules may have strong exploratory            Many drug design and discovery approaches involve sol-
power, provided that the number of prototypes is limited and        ving global optimization problems. For example, sampling
the distance function is rather simple. Thus, finding informa-      conformational space in order to find the optimal docking
tive rules may require selecting prototypes and features in         structure for a protein substrate involves finding a global
order to simplify similarity measures [20]. Decision trees try      maximum of a scoring function. Several biologically-ins-
to achieve the same result splitting the data using subsets or      pired computational intelligence techniques are used to solve
intervals of single feature values, and thus partitioning the       such optimization problems. For example, widely used evo-
feature space into hyperboxes. Each of these boxes has a            lutionary methods are based on the concept of “evolving”
Artificial Intelligence Approaches for Rational Drug Design                               Current Pharmaceutical Design, 2007, Vol. 13, No. 00   5

improved (according to a fitness or scoring function) solu-                 , for different types of training examples that may differ in
tions from less accurate ones. Thus, a population of “struc-                their characteristics [32].
tures” (or, at a deeper level, population of “genes” that
control programs creating “structures”) is modified mimick-
ing “mutation” and “recombination” processes observed in
biological systems. Evolutionary operators that represent
these processes may frequently be tailored to a specific
problem at hand. A fitness function is defined to evaluate
each solution and to select a pool of the fittest (best scoring)
solutions, which is subsequently expanded by producing an
“offspring” generation [1-2, 31].
    Because of their intuitive appeal and ability to solve hard
optimization problems, evolutionary computing techniques
have become popular among pharmaceutical companies. For
example, Axys Pharmaceuticals, Daylight Chemical Infor-
mation Systems, Nanodesign and Tripos offer products and
services that are based on evolutionary algorithms. They are
used to fit ligands into protein binding sites, design useful
ligands, explore molecular conformations and assess simi-
larity indices for optimal matching. Evolutionary Molecular
                                                                            Fig. (3). Support Vector Regression model with -insensitive
Design (EMD) developed by Nanodesign, identifies the
                                                                            definition of the error measure M(r).
desired activity of a receptor and searches for the appropriate
ligand structures using genetic algorithms.
                                                                            REPRESENTATIONS AND AI MODELS FOR DRUG
Support Vector Regression                                                   DESIGN

    Regression problems occur very frequently in the field of                   Among issues to be considered when applying AI tech-
drug design. In particular, many applications of quantitative               niques are: the complexity of the model, as roughly defined
structure-activity relationship (QSAR) approaches involve                   by the type of its discriminatory function (e.g., linear vs.
                                                                            non-linear) and the number of free parameters to be opti-
solving (multiple) regression problems. Let us assume that
                                                                            mized; design of appropriate (representative and non-redun-
observed binding affinities (or other numerical measures of                 dant) training and control sets; and careful validation of the
             obs
activity), Yk , are given for a number of ligands represen-                 results. Examples of parameters to be optimized are the
ted as vectors, X k , in some feature space. The problem is to              weights of connections between the nodes (“neurons”) in
find a mapping Y that approximates the observed affinities,                 NNs, or the coefficients defining a separating hyperplane in
                                                     obs
such that the differences between observed, Yk , and                        case of SVM. Typically, free parameters are optimized with
predicted values, Y(X k ) , are minimized. If the mapping                   the goal of minimizing the misclassification error in the
takes the form of a linear combination of input features,                   training. Other criteria may involve estimates of generaliza-
Y(X k ) =  Wi X ki + W0 , and the sum of squared errors                    tion capabilities in order to avoid over-fitting [3-5]. The im-
between the predicted and observed values is minimized,                     portance of the choice of an appropriate model and represen-
then one obtains a classical least square (LS) regression                   tation for the problem at hand are illustrated here using
                                                                            several well established problems and examples of applica-
problem [5] that may be solved using many standard
                                                                            tions of AI methods in structural bioinformatics. Structural
packages.
                                                                            bioinformatics deals primarily with protein and other macro-
    Support Vector Regression (SVR) approach offers an-                     molecular structure and involves, for example, protein struc-
other solution to the regression problem. SVR is closely                    ture and function prediction. Therefore, prediction methods
related to the SVMs for classification, offering similar ad-                developed in structural bioinformatics are relevant for drug
vantages. In particular, SVR problems may be solved using                   design and discovery and are being integrated with modeling
mathematical programming techniques which guarantee to                      and docking techniques.
find optimal solutions in polynomial time. Thus, SVR
approach is numerically very efficient and can be applied to                AI Techniques for Structural Bioinformatics
large-scale problems. In addition, SVR offers flexibility of                    Finding representations capable of capturing the underly-
the model, especially in conjunction with kernel approaches.                ing principles and correlations is critical for the success of
In particular, the so-called -insensitive SVR model assumes                applications of any AI technique. In order to illustrate the
that the error measure M(r), where r = Yk        |   obs
                                                                    |
                                                            Y(X k ) , is   above point, let us revisit some classical problems in
set to zero if r<  and increase linearly otherwise (see Fig. 3).           structural bioinformatics, such as the prediction of secondary
This allows one to define the error function in a flexible way,             structure of an amino acid residue in a protein. In fact, se-
reflecting the expected level of errors by varying error bars,              condary structure prediction was one of the first successful
                                                                            applications of machine learning techniques in the field of
6 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                  Duch et al.

protein structure prediction. In their pioneering work, Rost       quired in N dimensions. For example, if m=10 points are
and Sander [11] demonstrated the importance of multiple            sufficient to approximate the relation for each parameter,
alignment representation and used a neural network to train a      then for just N=20 parameters the number of examples that
successful classifier capable of assigning each residue to one     are required is equal to 1020. With a small number of
of the three classes (helix, beta strand or coil) with over 70%    examples a very large number of N-parameter functions may
classification accuracy.                                           perfectly fit the data. This problem is addressed in compu-
                                                                   tational learning theory, where methods of selection of appro-
    Subsequent developments pushed the accuracy of secon-
dary structure prediction to about 80%, which proved to be         priate data models are provided. The choice of appropriate
sufficient for many important applications, e.g., to protein       model is also related to the learning algorithm used and the
                                                                   representation of data. For example, model selection is very
folding simulations and prediction of protein 3D structure
                                                                   important for QSAR approaches that rely on solving
[33]. At the same time, however, these studies showed
                                                                   explicitly the underlying (multiple) regression [6].
clearly that the multiple alignment representation is far more
important than the type of a classifier used. In particular,           As mentioned before, information about chemical com-
differences in accuracy between top performing methods,            pounds and other structured objects may be better represen-
based on NNs, SVMs or HMMs, are not statistically signi-           ted in the form of labeled graphs, rather than vectors. One
ficant (see, e.g. [33]). Since then many different pattern         common approach to represent molecular structures is to use
recognition and machine learning techniques have been              “fingerprints”, i.e. long bit-strings (100-1000) encoding yes/
devised to improve protein structure and function prediction.      no answers about the presence or absence of various fea-
For example, AI-based protein annotation protocols are being       tures, including substructures within the molecular structure
used to provide proteome-wide prediction and annotation of         of a chemical compound [20]. For each atom of the chemical
membrane domains, solvent accessibility, protein-protein in-       compound, a depth-first search for substructures may be
teractions, post-translational modifications and other attri-      used. Each bit set to one in the string represents the presence
butes that can be used to facilitate drug design and discovery     of particular substructure in the search tree, or several bits
(see, e.g., [34-40]).                                              are assigned to substructures using hashing techniques.
    As a further illustration of some of the issues arising            “Molecular holograms” is a variant of fingerprinting tech-
when applying machine learning and AI techniques, let us           niques that uses integers to denote the number of fragments
consider the problem of predicting which amino acid resi-          of a particular type. Some chemical databases include para-
dues can undergo phosphorylation due to the enzymatic              meters to generate useful fingerprint strings. The Tanimoto
activity of protein kinases. In fact, kinases are targeted by      distance between pairs of bit strings generated by molecular
many rational drug design efforts since phosphorylation            fingerprinting is widely used to measure similarity in data-
plays an important role in cancer and other diseases by            base searches. However, recent calculations on five bio
modulating structure and function of specific proteins, e.g.,      -logical activity classes showed strong influence of the
by affecting their interactions with co-factors. The computa-      compound class-specific effects on the results [47]. Although
tional prediction of phosphorylation and other post-trans-         molecular fingerprinting captures some structural similari-
lational modification sites, both from the structure and the       ties, based on it representations of chemical structures lack
primary amino acid sequence is an active field of research         the information about the geometry and global properties of
[41-46]. Examples of methods for phosphorylation site              the molecule. On the other hand, coupling the universal en-
prediction are NetPhos [44], a NN-based predictor, Scansite        coding with classification tasks should increase the efficacy
[46], a sequence-motif based predictor, and DISPHOS [42],          in this context. For a review of other approaches to measure
which uses indicators of intrinsic disorder, in addition to        chemical similarity the reader is referred to [19]. Chemical
sequence information. It should be also noted that some            information may also be encoded into kernel functions
“negative” sites might include those which have not (yet)          K(R,S) in SVMs [48]. These kernels effectively measure
been reported as phosphorylated, suggesting the importance         similarity between structures R and S. Several such kernels
of the so-called “one-class” machine learning protocols            have been proposed recently, based on adjacency matrices,
(using positive examples only) for prediction of phosphory-        sequences of labels in subgraphs, the number of shared
lation [17]. Next, we specifically address some of the above       walks in subgraphs, and may be combined with molecular
considerations in the context of the drug design field.            fingerprinting. Many variants of such kernels have been
                                                                   constructed and proved to be quite useful in screening for
Representation and Model Selection for Drug Design                 drugs that inhibit cancer cell growth [49].
    Learning from examples may be simple if relations bet-             Trees and directed acyclic graphs may also be used to
ween attributes and outcomes are almost linear. However, in        represent chemical entities, often in conjunction with
drug design the number of parameters that may have influ-          sequential processing, fragment after fragment, by neural
ence on biological activity is typically high and relations        nodes with recurrent connections [13-16, 48-52]. Recurrent
may be strongly non-linear. Moreover, with limited number          connections are needed to preserve information about graph
of experimental data, the predictive ability of statistical        fragments that have already been processed. Each node s of
learning systems may suffer from the “curse of dimensio-           the graph has some features X associated with it, and the
nality” [3-5]: if m points are sufficient to obtain a reasonable   function implemented by a neuron depends on W.X+h(X),
approximation in each dimension, then mN points are re-            where the extra term represents the sum of weighted outputs
Artificial Intelligence Approaches for Rational Drug Design                     Current Pharmaceutical Design, 2007, Vol. 13, No. 00   7

from nodes that are connected to s. Such generalized re-          descriptors are those related to steric effects, such as the
current neurons are used to transform input graphs G into         molar refraction (MR) index, various parameters accounting
vectors X, and conventional NNs are used in this space for        for the shape of a compound [57] and descriptors indicating
the classification. To use this approach for drug design all      the presence or absence of certain structural features.
molecular structures must be decomposed, and become               Another QSAR approach that has gained a lot of momentum
fragments of directed acyclic graphs (DAGs). The number of        is the use of quantum-chemical descriptors, which theoreti-
recurrent connections is equal to the maximum number of           cally can account (at least in principle) for other properties,
bonds for a given atom represented by the node. However,          both electronic and geometric [58]. The increase in the num-
the decomposition process is not unique and depends on the        ber of parameters required the use of AI approaches to obtain
starting point and orientation (for covalent bonds) chosen        correlations between the molecular and other attributes and
initially.                                                        observed activities. A typical QSAR study, would involve
                                                                  Hammett’s constants, partition coefficients, molar refractivi-
    Inductive Logic Programming (ILP) is another approach
                                                                  ty and many other descriptors. Statistical and machine learn-
that may be used to address some of the issues in model
                                                                  ing techniques, such as multiple linear regression (MLR),
selection, especially in the context of symbolic attributes of
                                                                  principal component analysis (PCA) or partial least squares
molecular systems. ILP uses an expressive language and
                                                                  (PLS) [59] would then be used to solve the problem. It
enables construction of new, interesting features [29]. How-
                                                                  should be mentioned that MLR is still one of the most widely
ever, due to computational costs and other difficulties in
                                                                  used AI techniques in QSAR studies [57-59].
learning, ILP-based models did not show clear advantage
over QSAR in applications to mutagenicity, cancerogenicity,           Oftentimes, the structure of the target protein is not known.
toxicology and biodegradability. Summary and bibliography         In such cases, the potential drugs may be analyzed using
of ILP applications to 3D protein structure, discovery of         experimental techniques and common structural features
neuropeptides, chemical compound structure elucidation,           called pharmacophores identified [61]. Such pharmacophore
diagnosis, mutagenesis, pharmacophore discovery for ACE           (or ligand)-based methods include the 3D-QSAR techniques,
inhibition, carcinogenicity, toxicology and other areas may       for instance [62]. Examples of popular 3D-QSAR methods
be found at http://www-ai.ijs.si/~ilpnet2/apps/.                  are the comparative molecular field analysis (CoMFA) [63],
                                                                  the comparative molecular similarity indices analysis
AI AND QUANTITATIVE STRUCTURE-ACTIVITY                            (CoMSIA) [64] and GRID [65]. For a more comprehensive
RELATIONSHIPS                                                     list of representative methods and programs within this
QSAR Approach to Drug Design                                      category, the reader is referred to [66]. The basic idea behind
                                                                  CoMFA is that the biological activity of molecules is related
    In the past, drug identification was done largely through     to its electrostatic and steric interactions. The molecules
random experimentation and it was clearly not very effective      (ligands) that are being studied are aligned structurally on a
[54]. Furthermore, the mechanism of action of a successful        3D grid. Using a probe atom, electrostatic and steric fields
drug would typically remain obscured. It was in the 1960s         are determined at every point in the grid. CoMSIA, on the
that alternative approaches to drug design were beginning to      other hand, also takes into account hydrophobic parameters
be explored, with focus on Quantitative Structure-Activity        [66]. Such obtained descriptors are then analyzed using
Relationships (QSAR). The idea behind QSAR approaches is          statistical methods, such as partial least squares (PLS), to
to use the known responses (activities) of simple compounds       obtain correlations between activity and the fields leading to
(structures) to predict the responses of complex compounds,       a 3D-QSAR model of the ligand [58][66-67]. GRID is
made from different combinations of basic modules. Only           similar to CoMFA and may also be used to determine the
compounds predicted to have desired properties would then         interaction energies between the probe and the ligand. In
be tested.                                                        addition, GRID can also be used to calculate hydrogen
    QSAR typically relies on electronic, hydrophobic and          bonding energies [66].
steric attributes of a molecule, as well as structural, quantum       3D-QSAR methods have been employed to design anti-
mechanical and other descriptors. A classical example is the      HIV-1 drugs [68], matrix metalloproteinase inhibitors [69],
Hammett’s study of the effect that different substituents have    therapeutic agents for Alzheimer’s and Parkinson’s diseases
on the ionization of the carboxylic group in benzoic acid         [70] and anti-tuberculosis agents [71], to name a few. Fur-
[55]. The effect on ionization was measured in terms of equi-     thermore, 3D-QSAR has been applied along with molecular
librium (dissociation) constant for the reaction. Hammett         modeling and molecular dynamics in the design of pteridine-
discovered that equilibrium constants were higher for more        derived therapeutic agents [72], indolomorphinan derivatives
electron-withdrawing substituents. This led to the formula-       [73] and in vaccinology studies [74]. A detailed review on
tion of linear free energy relationships (LFERs) that motiva-     the applications of CoMFA and CoMSIA has been presented
ted subsequent development of many similar approaches for         by Bordas et al. [67]. In 4D-QSAR, the fourth dimension
quantitatively describing structure-activity relationships[56].   represents an ensemble of conformations, orientations, or
    Hydrophobicity and lipophilicity play a vital role in many    protonation states for each molecule [75]. This reduces the
biological processes, especially in receptor-ligand interac-      bias that may come from the ligand alignment, but requires
tions. Therefore, QSAR methods often employ hydrophobi-           identification of the most likely bioactive conformation and
city-related descriptors [57]. Another important set of QSAR      orientation (or protonation state), frequently obtained using
8 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                  Duch et al.

evolutionary algorithms [31]. The 5-D QSAR carries this           SVMs were also used (providing accuracies competitive
one step further, allowing for changes in the receptor binding    with that of other QSAR approaches) to predict oral absorp-
pocket and ligand topology [76]. Adding solvation effects         tion in humans involving molecular structure descriptors
leads to 6D-QSAR, which allowed, in combination with              [87] and to calculate the activity of certain enzyme inhibitors
flexible docking, for relatively accurate identification of the   [88], as well as many other investigations of similar type.
endocrine-disrupting potential associated with a drug candi-
                                                                      Furthermore, evolutionary QSAR techniques that employ
date [77].
                                                                  genetic algorithms are being developed for docking and
                                                                  related studies. One example is the Multi-objective genetic
AI Methods in QSAR
                                                                  QSAR (MoQSAR) that has been used to study neuronal
    Ligands may be represented by multiple structural and         nicotinic acetylcholine ion channel receptors (nAChRs) [70].
other descriptors. Thus, selection of key descriptors is an       Other examples involve the use of genetic algorithms for
important step in any QSAR study. Another important step is       prediction of binding affinities of receptor-ligands [89] and
the identification of patterns (predictive fingerprints or        in classification-based SAR [91]. Another technique similar
combinations of features) that correlate with activity. Fur-      to evolutionary methods and inspired by biological pheno-
thermore, compounds exhibiting promising properties may           mena is Particle Swarm Optimization (PSO) [92]. This tech-
be compared with other candidates in order to identify other      nique has been employed in many QSAR studies [93-95] and
potential drugs that share critical features. Therefore, it is    for biomarker selection [96]. Bayesian networks have also
evident that the AI approaches to feature-selection, pattern-     been used to solve different problems in the context of drug
recognition, classification and clustering can be applied to      design, for examples see [97] and [98].
the problems posed above [78-80].
                                                                  AI in Predictive Toxicology
    In fact, various clustering methods (e.g., hierarchical di-
visive clustering, hierarchical agglomerative clustering, non-        Identification of potential toxic effects of candidate drugs
hierarchical clustering and multi-domain clustering) have         using bioassays is a costly and time consuming procedure
been applied to such problems [78]. For example, clustering       that often requires animal testing. Attrition rates due to the
receptor proteins, based on their structural similarity, has      drug toxicity have already reached over 20%, and are
been shown to improve docking studies and drug design             quickly rising [99]. The problem of estimating the toxicity,
[80]. Applications of clustering techniques and genetic           mutagenicity and carcinogenicity of potential and existing
algorithms towards predicting molecular interactions have         drugs has been approached from three main perspectives:
been reviewed in [62]. The role of feature selection in QSAR      physical simulations using molecular modeling techniques,
has also been reviewed recently [79]. Furthermore, another        expert systems capable of reasoning about the domain, and
method called consensus k-nearest neighbor (kNN) QSAR             data mining systems based on AI techniques. Reviews of
has been developed towards predicting estrogenic activity         these approaches are presented in several recent books [100-
[81]. The concept behind this approach is that the activity       102].
can be estimated by averaging activities over k-nearest
                                                                      AI methods learn from data, and the quality of results is
neighbors. Multiple models, each making use of different
                                                                  determined by availability of databases for training. The
sets of descriptors, are then used to make the consensus
                                                                  Distributed Structure-Searchable Toxicity (DSSTox) Data-
prediction [81].
                                                                  base Network created by the U.S. Environmental Protection
    Many other studies have made use of machine learning          Agency's Computational Toxicology Program (http://www.
techniques to address similar problems. In particular, NNs        epa.gov/nheerl/dsstox/) created a public data foundation for
have been widely used to solve many problems in drug              predictive toxicology research. Another database initiative,
design. A comprehensive review of the applications of NNs         Vitic toxicity database, supported by a number of pharma-
in variety of QSAR problems, has been presented by                ceutical and chemical companies, has been initiated by the
Winkler [82]. The review discusses how NNs can be applied         Health and Environmental Sciences Institute (HESI), as part
to the prediction of physicochemical, toxicological and           of the International Life Sciences Institute (ILSI), and is
pharmacokinetic parameters. In another study, the NN              being managed now by the Lhasa Limited (http://www.
methods were compared with statistical approaches [83].           lhasalimited.org). These databases store various in-house
Self-organized maps (SOM) have been used for studying             toxicology data that may be re-analyzed using different
molecular diversity and employed in drug design [84]. In          techniques.
particular, the SOM-based method of comparative molecular
                                                                      The availability of such databases and well annotated,
surface analysis (CoMSA) has been presented in detail [84].
                                                                  large data sets makes it possible to develop and evaluate
    In recent years, SVMs have become relatively widely           novel approaches. In particular, a number of challenges in
used. For example, Zhao et al. made use of SVMs for pre-          data analysis have been proposed. Conclusions from predic-
dicting toxicity and found that this method yielded improved      tive toxicology challenges [100] and recent work in this area
performance compared to multiple linear regression and            [103-104] are very encouraging. Accuracy of computational
radial basis function NNs [85]. A new method called least         approaches in some cases is in the range of 80-95%, com-
squares support vector machine (LSSVM) was employed to            parable to in vivo assessments.
screen calcium channel antagonists in a QSAR study [86].
Artificial Intelligence Approaches for Rational Drug Design                    Current Pharmaceutical Design, 2007, Vol. 13, No. 00   9

Docking and AI Methods                                           evolutionary computing or fuzzy modeling, collectively
                                                                 described as “computational intelligence” [1,2]. In the last
    The goal of docking methods is to determine the mode
                                                                 decade, the barriers between these fields started to soften,
and strength of binding between a ligand and a receptor
                                                                 with algorithms that use inspiration from many sources being
molecule (typically protein). Traditional docking studies that
                                                                 applied to various problems, including drug design and
attempt to determine the binding between a few potential
                                                                 discovery which is the focus of this review.
ligands and receptors have been extended in recent years to
high-throughput docking (HTD), in which large-scale in               Drug design poses many challenging problems in terms
silico screening of potential drugs for known receptors is       of selection of relevant information, data modeling, classi-
employed [105] A variety of methods have been used to            fication, prediction, and optimization [3-5] that stimulate the
solve docking problems, involving improvements in terms of       development and applications of tailored AI approaches. In
both: search algorithms and scoring functions.                   fact, many AI methods reviewed here have only been for-
                                                                 mulated in recent years. Various challenges, such as the
    The search for the optimal binding conformation in dock-
                                                                 predictive toxicology challenge and the feature selection
ing methods leads, in general, to a global optimization
                                                                 challenge, show on difficult, real life problems advantages of
problem. Many optimization algorithms are being used to
                                                                 new approaches over the established statistical and pattern
find good solutions to this hard problem, including gradient-
                                                                 recognition methods [114,115]. Some of these new
based minimization, Molecular Dynamics protocols, Monte
                                                                 approaches have been summarized here.
Carlo approaches, genetic algorithms and evolutionary pro-
gramming techniques, fragment based methods, point com-              The overall impact of computational methods on drug
plementary methods, tabu and systematic searches [105].          design, testing and discovery will certainly grow even
Scoring functions are equally important part of the docking      further in the future. Already now many results show that
protocol and can range from simple force fields used in MD       computational methods are indispensable in drug design and
to specifically optimized potentials [105]. For an excellent     pre-clinical evaluations. Efforts to combine predictive, data-
review of docking methods and programs the reader is             driven techniques with molecular modeling and simulations
referred to Taylor et al. [105]. There are many programs for     are likely to bring further progress in this field. Use of
docking, as listed in [106], for instance. Examples of           ontologies and analysis of symbolic, as well as textual data
applications of docking protocols to drug design in diabetes     to build complex models of biological organisms, is another
and cancer and also in QSAR have been discussed in [106].        growing trend. For example, the EcoCyc model (http://
Another recent review discusses in detail latest improve-        ecocyc.org/) of the Escherichia coli bacterium includes the
ments in docking methods [107].                                  entire genome, transcriptional regulation, transporters, and
                                                                 metabolic pathways. Other organisms are being annotated in
    In analogy to pharmocophore methods, there are many
                                                                 a similar, integrated manner (see, e.g., http://biocyc.org/),
steps in which AI methods come into play in the context of
                                                                 with the potential to result in new approaches and enhanced
docking, including feature selection and extraction, classifi-
                                                                 tools for drug design.
cation and regression for the design of scoring functions and
the identification of putative binding sites [107]. Several          Among challenges in this field, one should consider the
recent examples include applications of probabilistic Naïve      danger of hampering both basic and applied research by the
Bayes methods to improve scoring functions for docking           growing tendency to patent specific findings, algorithmic
[108], applications of NNs to virtual screening in combi-        solutions and even general ideas pertaining to drug discovery
nation with docking methods [109], and combination of kNN        and design. For example, Axys Pharmaceuticals has a patent
and docking methods to achieve improved results in QSAR          on a NN-based approach to designing new compounds and
[110]. In general, one may observe a growing tendency to         modeling their activity. Furthermore, Health Discovery
combine different techniques and use consensus-based             Corporation owns over 80 patents for application of SVMs
methods, such as the lateral validation [111]. In addition, AI   (which is also a patented technique [116]) and other AI
methods are being used to address the problems of absorp-        algorithms to biomedical problems, such as the discovery of
tion, distribution, metabolism elimination and toxicology        biomarkers [117]. Even techniques such as the principal
(ADMET) in pharmacokinetics [112]. Many drugs have               component analysis, known for about 100 years, have been
failed to reach the market because of their ADMET proper-        patented in applications to text analysis [118]. These unfor-
ties. Therefore, prediction methods are being used in order to   tunate attempts to patent widely used and developed mostly
identify these properties early in the drug design pipeline/     in academic settings methods, as well as their obvious
process [113].                                                   applications, may slow down the rate of scientific discovery
                                                                 in the field of drug design.
DISCUSSION
                                                                     On the other hand, recent surge of interest in life sciences
    Artificial Intelligence (AI) is broadly defined here as a    accelerates the development of new approaches. AI and
field that deals with the design and application of algorithms   related methods play already an essential role in mining and
for analysis of, learning from and interpretation of data. AI    analysis of vast amounts of data being generated as a result
integrates many branches of statistical and machine learning,    of recent advances in genomics. Examples of new experi-
pattern recognition, logics and probability theory as well as    mental techniques and applications generating massive am-
biologically motivated approaches, such as neural networks,      ounts of data for analysis include: high throughput sequenc-
10 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                                       Duch et al.

ing and genotyping for large-scale studies of genomic varia-                  [25]   Jordan M, Sejnowski TJ Eds. Graphical models. Foundations of
                                                                                     neural computation. MIT Press, 2001.
tions, and genome-wide studies of gene expression profiles                    [26]   Jensen FV, Jensen FB. Bayesian networks and decision graphs.
with microarrays. Such studies hold the promise of eluci-                            Springer Verlag, 2001.
dating further the role of genetic variation in human disease,                [27]   Baldi P, Brunak S. Bioinformatics: The machine learning approach
identifying novel drug targets and enabling personalized                             (Adaptive computation and machine learning series), MIT Press,
                                                                                     2nd ed, 2001.
interventions with specifically optimized drugs and treat-                    [28]   Yanover C, Weiss Y. Approximate inference and protein-folding.
ments. In this context, AI methods are being used to find                            Adv NIPS 2002; 15: 1457-64.
correlations between patterns of genetic variations and                       [29]   Srinivasan A, King RD. Feature construction with inductive logic
                                                                                     programming: A study of quantitative predictions of biological
expression profiles with clinical and other phenotypes and to
                                                                                     activity aided by structural attributes. Data Min Knowl Discov
identify predictive fingerprints of disease states, progression                      1999; 3(1): 37-57.
and results of therapeutic interventions. Such applications                   [30]   Page D, Srinivasan A. ILP: A short look back and a longer look
pose both challenges and opportunities for AI methods,                               forward. J Mach Learn Res 2003; 1: 1-16.
                                                                              [31]   Devillers J Ed. Genetic algorithms in molecular modeling.
stimulating their further development.                                               Academic Press: New York, 1996.
                                                                              [32]   Wagner M, Adamczak R, Porollo A, Meller J. Linear regression
REFERENCES                                                                           models for solvent accessibility prediction in proteins. J Comput
                                                                                     Biol 2005; 12(3): 355-69.
[1]    Engelbrecht AP. Computational intelligence: An introduction. New       [33]   Przybylski D, Rost B. Alignments grow, secondary structure
       York: J. Wiley; 2003.                                                         prediction improves. Proteins 2002; 47: 197-205.
[2]    Konar A. Computational intelligence; principles, techniques and        [34]   Krogh A, Larsson B, von Heijne G, Sonnhammer E. Predicting
       applications. Berlin: Springer 2005.                                          transmembrane protein topology with a hidden markov model:
[3]    Duda RO, Hart PE, Stork DG. Pattern classification, New York: J.              Applications to complete genomes. J Mol Biol 2001; 305(3): 567-
       Wiley, 2nd ed 2001.                                                           80.
[4]    Webb A. Statistical pattern recognition. New York: J. Wiley 2002.      [35]   Fariselli P, Pazos F, Valencia A, Casadio R. Prediction of protein-
[5]    Hastie T, Tibshirani R, Friedman J. The elements of statistical               protein interaction sites in heterocomplexes with neural networks.
       learning. Springer 2001.                                                      Eur J Biochem 2002; 269: 1356-61.
[6]    Devillers J. Eds. Neural Networks in QSAR and Drug Design an           [36]   Blom N, Sicheritz-Ponten T, Gupta R, Gammeltoft S, Brunak S.
       essential reference source for those on the frontiers of this field.          Prediction of post-translational glycosylation and phosphorylation
       Academic Press 1996.                                                          of proteins from the amino acid sequence. Proteomics 2004; 4:
[7]    Mjolsness E, DeCoste D. Machine learning for science: State of the            1633-49.
       art and future prospects. Science 2001; 293: 2051-5                    [37]   Bigelow HR, Petrey DS, Liu J, Przybylski, D, Rost, B. Predicting
[8]    Burge C, Karlin S. Finding the genes in genomic DNA. Curr Opin                transmembrane beta-barrels in proteomes. Nucleic Acids Res 2004;
       in Struct Biol 1998; 8: 346-54.                                               32: 2566-77.
[9]    Krogh A, Mian S, Haussler D. A hidden Markov model that finds          [38]   Adamczak R, Porollo A, Meller J. Accurate prediction of solvent
       genes in E. coli DNA. Nucl Acid Res 1994; 22(22): 4768-78.                    accessibility using neural networks based regression. Proteins
[10]   Solovyev VV, Salamov AA, Lawrence CB. Predicting internal                     2004; 56: 753-67.
       exons by oligonucleotide composition and discriminant analysis of      [39]   Cao B, Porollo A, Adamczak R, Jarrell M, Meller J. Enhanced
       spliceable open reading frames. Nucl Acid Res 1994; 22: 5156-63.              recognition of protein transmembrane domains with prediction-
[11]   Rost B, Sander C. Prediction of protein secondary structure at                based structural profiles. Bioinformatics 2006; 22 (3): 303-9.
       better than 70% accuracy. J Mol Biol 1993; 232: 584-99.                [40]   Brunak S, Hansen JE, Lund O, Tolstrup N, Gooley AA, Williams
[12]   Kitchen DB, Stahura FL, Bajorath J. Computational techniques for              KL. NetOglyc: prediction of mucin type O-glycosylation sites
       diversity analysis and compound classification. Mini Rev Med                  based on sequence context and surface accessibility. Glycoconj J
       Chem 2004; 4(10): 1029-39.                                                    1998; 15: 115-30.
[13]   Frasconi P, Gori M, Sperduti, A. A general framework for adaptive      [41]   Berry EA, Dalby AR, Yang ZR. Reduced bio basis function neural
       processing of data structures. IEEE Trans Neural Netw 1998; 9(5):             network for identification of protein phosphorylation sites:
       768-85.                                                                       comparison with pattern recognition algorithms. Comput Biol
[14]   Sperduti A, Starita A. Supervised neural networks for classification          Chem 2004; 28: 75-85.
       of structures. IEEE Trans Neural Netw 1997; 8(3): 714-35.              [42]   Dunker AK, Iakoucheva LM, Radivojac P, Brown CJ, O'Connor
[15]   Sperduti A. In: Zurada J, Cloete I Eds, A tutorial on                         TR, Sikes JG, et al. The importance of intrinsic disorder for protein
       neurocomputing of structures. Knowledge-based neurocomputing.                 phosphorylation. Nucleic Acids Res 2004; 32: 1037-49.
       MIT Press 2000; 117-54.                                                [43]   Yao X, Zhou FF, Xue Y, Chen GL. GPS: a novel group-based
[16]   Gärtner T, Lloyd JW, Flach PA. Kernels and distances for                      phosphorylation predicting and scoring method. Biochem Biophys
       structured data. Mach Learn 2004; 57(3): 205-32                               Res Commun 2004; 325: 1443-8.
[17]   Schölkopf B, Smola AJ. Learning with kernels. MIT Press 2002.          [44]   Blom N, Gammeltoft S, Brunak S. Sequence and structure-based
[18]   Duch W. Similarity based methods: a general framework for                     prediction of eukaryotic protein phosphorylation sites. J Mol Biol
       classification, approximation and association. Control Cybern                 1999; 294: 1351-62.
       2000; 29(4): 937-68.                                                   [45]   Yaffe MB, Leparc GG, Lai J, Obata T, Volinia S, Cantley LC. A
[19]   Nikolova N, Jaworska J. Approaches to measure chemical                        motif-based profile scanning approach for genome-wide prediction
       similarity - A review. QSAR Comb Sci 2003; 22: 1006-26.                       of signaling pathways. Nat Biotechnol 2001; 19: 348-53.
[20]   Flower DR. On the properties of bit string-based measures of           [46]   Yaffe MB, Obenauer JC, Cantley LC. Scansite 2.0: Proteome-wide
       chemical similarity. J Chem Inf Comput Sci 1998; 38: 378-86.                  prediction of cell signaling interactions using short sequence
[21]   Duch W, Blachnik M, Fuzzy rule-based systems derived from                     motifs. Nucleic Acids Res 2003; 31: 3635-41.
       similarity to prototypes. Lect Notes Comput Sci 2004; 3316: 912-7.     [47]   Godden JW, Stahura FL, Bajorath J. Anatomy of fingerprint search
[22]   Duch W, Grbczewski K, Heterogeneous adaptive systems. IEEE                   calculations on structurally diverse sets of active compounds. J
       World Congress on Computational Intelligence, Honolulu, May                   Chem Inform Model 2005; 45(6): 1812-9.
       2002; 524-9.                                                           [48]   Hammer B, Saunders C, Sperduti A Eds. Special issue on neural
[23]   Duch W, Adamczak R, Grbczewski K. A new methodology of                       networks and kernel methods for structured domains. Neural Netw
       extraction, optimization and application of crisp and fuzzy logical           2005; 18(8).
       rules. IEEE Trans Neural Netw 2001; 12: 277-306.                       [49]   Bianucci AM, Micheli A, Sperduti A, Starita A. In: Sztandera L,
[24]   Duch W, Setiono R, Zurada JM. Computational intelligence                      Cartwright H, Eds. A novel approach to QSPR/QSAR based on
       methods for understanding of data. Proc IEEE 2004; 92(5): 771-                neural networks for structures, in soft computing approaches in
       805.                                                                          chemistry. Studies in fuzziness and soft computing, Springer-
                                                                                     Verlag 2003; 120: 265-96.
Artificial Intelligence Approaches for Rational Drug Design                                    Current Pharmaceutical Design, 2007, Vol. 13, No. 00      11

[50]    Bianucci AM, Micheli A, Sperduti A, Starita A. Analysis of the                  Novartis Found Symp 2003; 254: 102-20; discussion 120-5, 216-
        internal representations developed by neural networks for                       22, 250-2.
        structures applied to QSAR studies of benzodiazepines. J Chem            [75]   Vedani A, Briem H, Dobler M, Dollinger H, McMasters DR.
        Inform Comput Sci 2001; 41(1): 202-18.                                          Multiple conformation and protonation-state representation in 4D-
[51]    Ceroni A, Frasconi P, Pollastri G. Learning protein secondary                   QSAR: The neurokinin-1 receptor system. J Med Chem 2000; 43:
        structure from sequential and relational data. Neural Netw 2005;                4416-27.
        18(8): 1029-39.                                                          [76]   Vedani A, Dobler M. 5D-QSAR: The key for simulating induced
[52]    Vullo, A. and Frasconi, P. Prediction of protein coarse contact                 fit? J Med Chem 2002; 45: 2139-49.
        maps. J Bioinform Comput Biol 2003; 1(2): 411-31.                        [77]   Vedani A, Dobler M, Lill MA. Combining protein modeling and
[53]    Ralaivolaa L, Swamidassa SJ, Saigoa H, Baldi P, Graph kernels for               6D-QSAR - Simulating the binding of structurally diverse ligands
        chemical informatics. Neural Netw 2005; 18 (8): 1093-110.                       to the estrogen receptor. J Med Chem 2005; 48: 3700-3.
[54]    Reddy MR, Parrill AL. Overview of rational drug design. rational         [78]   Kitchen DB, Stahura FL, Bajorath J. Computational techniques for
        drug design, ACS Symposium Series 719, American Chemical                        diversity analysis and compound classification. Mini Rev Med
        Society, Washington, DC 1999; 1-11.                                             Chem 2004; 4(10): 1029-39.
[55]    Hammett LP. Reaction rates and indicator acidities. Chem. Rev            [79]   Walters WP, Goldman BB. Feature selection in quantitative
        1935; 17(1): 67-79.                                                             structure-activity relationships. Curr Opin Drug Discov Devel
[56]    Hammett LP. Physical organic chemistry: Reaction rates,                         2005; 8(3): 329-33.
        equilibria, and mechanisms. McGraw-Hill Book Co., New York,              [80]   Koch MA, Waldmann H. Protein structure similarity clustering and
        2nd ed. 1970.                                                                   natural product structure as guiding principles in drug discovery.
[57]    Selassie CD. History of quantitative structure-activity relationships.          Drug Discov Today 2005; 10(7): 471-83.
        Burger’s medicinal chemistry and drug discovery, 6th ed 2003; 1:         [81]   Asikainen AH, Ruuskanen J, Tuppurainen KA. Performance of
        1-48.                                                                           (consensus) kNN QSAR for predicting estrogenic activity in a large
[58]    Karelson M, Lobanov VS, Katritzky AR. Quantum-chemical                          diverse set of organic compounds. SAR QSAR Environ Res 2004;
        descriptors in QSAR/QSPR studies. Chem Rev 1996; 96(3): 1027-                   15(1): 19-32.
        44.                                                                      [82]   Winkler DA. Neural networks as robust tools in drug lead
[59]    Leonard JT, Roy K. QSAR by LFER model of HIV protease                           discovery and development. Mol Biotechnol 2004; 27(2): 139-68.
        inhibitor mannitol derivatives using FA-MLR, PCRA, and PLS               [83]   Douali L, Villemin D, Cherqaoui D. Comparative QSAR based on
        techniques. Bioorg Med Chem 2005; 14: 1039-46.                                  neural networks for the anti-HIV activity of HEPT derivatives.
[60]    Melagraki G, Afantitis A, Sarimveis H, Igglessi-Markopoulou O,                  Curr Pharm Des 2003; 9(22): 1817-26.
        Supuran CT. QSAR study on para-substituted aromatic                      [84]   Polanski J, Gieleciak R. Comparative molecular surface analysis: a
        sulfonamides as carbonic anhydrase II inhibitors using topological              novel tool for drug design and molecular diversity studies. Mol
        information indices. Bioorg Med Chem 2006; 14(4): 1108-14.                      Divers 2003; 7(1): 45-59.
[61]    Guner OF. History and evolution of the pharmacophore concept in          [85]   Zhao CY, Zhang HX, Zhang XY, Liu MC, Hu ZD, Fan BT.
        computer-aided drug design. Curr Top Med Chem 2002; 2(12):                      Application of support vector machine (SVM) for prediction toxic
        1321-32.                                                                        activity of different data sets. Toxicology 2006; 217(2-3): 105-19.
[62]    Dror O, Shulman-Peleg A, Nussinov R, Wolfson HJ. Predicting              [86]   Yao X, Liu H, Zhang R, Liu M, Hu Z, Panaye A, et al. QSAR and
        molecular interactions in silico: I. A guide to pharmacophore                   classification study of 1,4-dihydropyridine calcium channel
        identification and its applications to drug design. Curr Med Chem               antagonists based on least squares support vector machines. Mol
        2004; 11(1): 71-90.                                                             Pharm 2005; 2(5): 348-56.
[63]    Cramer RD, DePriest SA, Patterson DE, Hecht P. In: Kubinyi H             [87]   Liu HX, Hu RJ, Zhang RS, Yao XJ, Liu MC, Hu ZD, et al. The
        Ed, The developing practice of comparative molecular field                      prediction of human oral absorption for diffusion rate-limited drugs
        analysis, in 3D QSAR in drug design: theory, methods and                        based on heuristic method and support vector machine. J Comput
        applications. ESCOM, Netherlands 1993; 443-85.                                  Aided Mol Des 2005; 19(1): 33-46.
[64]    Klebe G, Abraham U, Mietzner T. Molecular similarity indices in a        [88]   Zernov VV, Balakin KV, Ivaschenko AA, Savchuk NP, Pletnev IV.
        comparative analysis (CoMSIA) of drug molecules to correlate and                Drug discovery using support vector machines. The case studies of
        predict their biological activity. J Med Chem 1994; 37: 4130-46.                drug-likeness, agrochemical-likeness, and enzyme inhibition
[65]    Goodford PJ. A computational procedure for determining                          predictions. J Chem Inf Comput Sci 2003; 43(6): 2048-56.
        energetically favorable binding sites on biologically important          [89]   Deng W, Breneman C, Embrechts MJ. Predicting protein-ligand
        macromolecules. J Am Chem Soc 1985; 28: 849-57.                                 binding affinities using novel geometrical descriptors and machine-
[66]    Akamatsu M. Curr state and perspectives of 3D-QSAR. Curr Top                    learning methods. J Chem Inf Comput Sci 2004; 44(2): 699-703.
        Med Chem 2002; 2(12): 1381-94.                                           [90]   Sutherland JJ, O'Brien LA, Weaver DF. Spline-fitting with a
[67]    Bordas B, Komives T, Lopata A. Ligand-based computer-aided                      genetic algorithm: a method for developing classification structure-
        pesticide design. A review of applications of the CoMFA and                     activity relationships. J Chem Inf Comput Sci 2003; 43(6): 1906-
        CoMSIA methodologies. Pest Manag Sci 2003; 59(4): 393-400.                      15.
[68]    Debnath AK. Application of 3D-QSAR techniques in anti-HIV-1              [91]   Lu Q, Wu H, Yu R, Shen G. The lifetime of CFC substitutes
        drug design  an overview. Curr Pharm Des 2005; 11(24): 3091-                   studied by a network trained with chaotic mapping modified
        110.                                                                            genetic algorithm and DFT calculations. SAR QSAR Environ Res
[69]    Kontogiorgis CA, Papaioannou P, Hadjipavlou-Litina DJ. Matrix                   2004; 15(4): 279-92.
        metalloproteinase inhibitors: a review on pharmacophore mapping          [92]   Kennedy J, Eberhart RC. Particle swarm optimization. Proceedings
        and (Q)SARs results. Curr Med Chem 2005; 12(3): 339-55.                         of IEEE International Conference on Neural Networks, Piscataway,
[70]    Nicolotti O, Altomare C, Pellegrini-Calace M, Carotti A. Neuronal               NJ 1995; 1942-8.
        nicotinic acetylcholine receptor agonists: pharmacophores,               [93]   Lin L, Lin WQ, Jiang JH, Shen GL, Yu RQ. QSAR analysis of
        evolutionary QSAR and 3D-QSAR models. Curr Top Med Chem                         substituted bis[(acridine-4-carboxamide)propyl]methylamines using
        2004; 4(3): 335-60.                                                             optimized block-wise variable combination by particle swarm
[71]    Nayyar A, Malde A, Jain R, Coutinho E. 3D-QSAR study of ring                    optimization for partial least squares modeling. Eur J Pharm Sci
        substituted quinoline class of anti-tuberculosis agents. Bioorg Med             2005; 25(2-3): 245-54.
        Chem 2006; 14(3): 847-56.                                                [94]   Shen Q, Jiang JH, Jiao CX, Huan SY, Shen GL, Yu RQ. Optimized
[72]    Matter H, Kotsonis P. Biology and chemistry of the inhibition of                partition of minimum spanning tree for piecewise modeling by
        nitric oxide synthases by pteridine-derivatives as therapeutic                  particle swarm algorithm. QSAR studies of antagonism of
        agents. Med Res Rev 2004; 24(5): 662-84.                                        angiotensin II antagonists. J Chem Inf Comput Sci 2004; 44(6):
[73]    Li W, Tang Y, Zheng YL, Qiu ZB. Molecular modeling and 3D-                      2027-31.
        QSAR studies of indolomorphinan derivatives as kappa opioid              [95]   Shen Q, Jiang JH, Jiao CX, Lin WQ, Shen GL, Yu RQ. Hybridized
        antagonists. Bioorg Med Chem 2006; 14(3): 601-10.                               particle swarm algorithm for adaptive structure training of
[74]    Flower DR, McSparron H, Blythe MJ, Zygouri C, Taylor D, Guan                    multilayer feed-forward neural network: QSAR studies of
        P, et al. Computational vaccinology: quantitative approaches.                   bioactivity of organic compounds. J Comput Chem 2004; 25(14):
                                                                                        1726-35.
12 Current Pharmaceutical Design, 2007, Vol. 13, No. 00                                                                                         Duch et al.

[96]    Ressom HW, Varghese RS, Abdel-Hamid M, Eissa SA, Saha D,                 [108]   Klon AE, Glick M, Thoma M, Acklin P, Davies JW. Finding more
        Goldman L, et al. Analysis of mass spectral serum profiles for                   needles in the haystack: A simple and efficient method for
        biomarker selection. Bioinformatics 2005; 21(21): 4039-45.                       improving high-throughput docking results. J Med Chem 2004;
[97]    Caballero J, Fernandez M. Linear and nonlinear modeling of                       47(11): 2743-9.
        antifungal activity of some heterocyclic ring derivatives using          [109]   Sangma C, Chuakheaw D, Jongkon N, Saenbandit K, Nunrium P,
        multiple linear regression and Bayesian-regularized neural                       Uthayopas P, et al. Virtual screening for anti-HIV-1 RT and anti-
        networks. J Mol Model 2006; 12(2): 168-81.                                       HIV-1 PR inhibitors from the Thai medicinal plants database: a
[98]    Wang YH, Li Y, Yang SL, Yang L. An in silico approach for                        combined docking with neural networks approach. Comb Chem
        screening flavonoids as P-glycoprotein inhibitors based on a                     High Throughput Screen 2005; 8(5): 417-29.
        Bayesian-regularized neural network. J Comput Aided Mol Des              [110]   Medina-Franco JL, Golbraikh A, Oloff S, Castillo R, Tropsha A.
        2005; 19(3): 137-47.                                                             Quantitative structure-activity relationship analysis of pyridinone
[99]    Kola I, Landis J. Can pharmaceutical industry reduce attrition                   HIV-1 reverse transcriptase inhibitors using the k-nearest neighbor
        rates? Nat Rev Drug Discov 2004; 3: 711-5.                                       method and QSAR-based database mining. J Comput Aided Mol
[100]   Helma C Ed. Predictive toxicology. Marcel Dekker, New York                       Des 2005; 19(4): 229-42.
        2005.                                                                    [111]   Doytchinova IA, Guan P, Flower DR. Quantitative structure-
[101]   Cronin M, Livingstone D Eds. Predicting Chemical Toxicity and                    activity relationships and the prediction of MHC supermotifs.
        Fate. CRC Press, Boca Raton, Florida 2004.                                       Methods 2004; 34(4): 444-53.
[102]   Benigni R Ed. Quantitative structure-activity relationship (QSAR)        [112]   Yamashita F, Hashida M. In silico approaches for predicting
        models of mutagens and carcinogens. CRC Press, Boca Raton,                       ADME properties of drugs. Drug Metab Pharmacokinet 2004;
        Florida 2003.                                                                    19(5): 327-38.
[103]   Matthews E, Kruhlak N, Benz R, Contrera J. Assessment of the             [113]   Davis AM, Riley RJ. Predictive ADMET studies, the challenges
        health effects of chemicals in humans: I. QSAR estimation of the                 and the opportunities. Curr Opin Chem Biol 2004; 8(4): 378-86.
        maximum recommended therapeutic dose (MRTD) and no effect                [114]   Toivonen H, Srinivasan A, King RD, Kramer S, Helma C.
        level (NOEL) of organic chemicals based on clinical trial data.                  Statistical evaluation of the predictive toxicology challenge 2000-
        Curr Drug Discov Technol 2004; 1: 61-76.                                         2001, Bioinformatics 2003; 19(10): 1183-93.
[104]   Cheng A, Dixon S. In silico models for the prediction of dose-           [115]   Guyon I, Gunn S, Nikravesh M, Zadeh L Eds, Feature extraction:
        dependent human hepatotoxicity. J Comput Aided Mol Des 2004;                     foundations and applications. NIPS 2003 challenge on feature
        17: 811-23.                                                                      extraction, Springer Verlag 2005.
[105]   Taylor RD, Jewsbury PJ, Essex JW. A review of protein-small              [116]   Boser B, Guyon I, Vapnik V. Pattern recognition system using
        molecule docking methods. J Comput Aided Mol Des 2002; 16(3):                    support vectors. US Patent 5,649,068, 1997.
        151-66.                                                                  [117]   Health Discovery Corporation, http: //www.healthdiscoverycorp.
[106]   Glen RC, Allen SC. Ligand-protein docking: cancer Res at the                     com
        interface between biology and chemistry. Curr Med Chem 2003;             [118]   Deerwester; SC, Dumais ST, Furnas GW, Harshman RA, Landauer
        10(9): 763-7.                                                                    TK, et al. Computer information retrieval using latent semantic
[107]   Schneidman-Duhovny D, Nussinov R, Wolfson HJ. Predicting                         structure. U. S. Patent No. 4,839,853, 1989.
        molecular interactions in silico: II. Protein-protein and protein-drug
        docking. Curr Med Chem 2004; 11(1): 91-107.
