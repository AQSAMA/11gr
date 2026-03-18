Review


Deep learning for computational biology
Christof Angermueller1,†, Tanel Pärnamaa2,3,†, Leopold Parts2,3,* & Oliver Stegle1,**


Abstract                                                                                Most of these applications can be described within the canonical
                                                                                    machine learning workflow, which involves four steps: data clean-
Technological advances in genomics and imaging have led to an                       ing and pre-processing, feature extraction, model fitting and evalua-
explosion of molecular and cellular profiling data from large                       tion (Fig 1A). It is customary to denote one data sample, including
numbers of samples. This rapid increase in biological data dimen-                   all covariates and features as input x (usually a vector of numbers),
sion and acquisition rate is challenging conventional analysis                      and label it with its response variable or output value y (usually a
strategies. Modern machine learning methods, such as deep learn-                    single number) when available.
ing, promise to leverage very large data sets for finding hidden                        A supervised machine learning model aims to learn a function
structure within them, and for making accurate predictions. In this                 f(x) = y from a list of training pairs (x1,y1), (x2,y2), . . . for which data
review, we discuss applications of this new breed of analysis                       are recorded (Fig 1B). One typical application in biology is to predict
approaches in regulatory genomics and cellular imaging. We                          the viability of a cancer cell line when exposed to a chosen drug
provide background of what deep learning is, and the settings in                    (Menden et al, 2013; Eduati et al, 2015). The input features (x) would
which it can be successfully applied to derive biological insights. In              capture somatic sequence variants of the cell line, chemical make-up
addition to presenting specific applications and providing tips for                 of the drug and its concentration, which together with the measured
practical use, we also highlight possible pitfalls and limitations to               viability (output label y) can be used to train a support vector
guide computational biologists when and how to make the most                        machine, a random forest classifier or a related method (functional
use of this new technology.                                                         relationship f). Given a new cell line (unlabelled data sample x*) in
                                                                                    the future, the learnt function predicts its survival (output label y*) by
Keywords cellular imaging; computational biology; deep learning; machine            calculating f(x*), even if f resembles more of a black box, and its inner
learning; regulatory genomics                                                       workings of why particular mutation combinations influence cell
DOI 10.15252/msb.20156651 | Received 11 April 2016 | Revised 2 June 2016 |          growth are not easily interpreted. Both regression (where y is a real
Accepted 6 June 2016                                                                number) and classification (where y is a categorical class label) can be
Mol Syst Biol. (2016) 12: 878                                                       viewed in this way. As a counterpart, unsupervised machine learning
                                                                                    approaches aim to discover patterns from the data samples x them-
                                                                                    selves, without the need for output labels y. Methods such as cluster-
Introduction                                                                        ing, principal component analysis and outlier detection are typical
                                                                                    examples of unsupervised models applied to biological data.
Machine learning methods are general-purpose approaches to learn                        The inputs x, calculated from the raw data, represent what the
functional relationships from data without the need to define them a                model “sees about the world”, and their choice is highly problem-
priori (Hastie et al, 2005; Murphy, 2012; Michalski et al, 2013). In                specific (Fig 1C). Deriving most informative features is essential for
computational biology, their appeal is the ability to derive predictive             performance, but the process can be labour-intensive and requires
models without a need for strong assumptions about underlying                       domain knowledge. This bottleneck is especially limiting for high-
mechanisms, which are frequently unknown or insufficiently                          dimensional data; even computational feature selection methods do
defined. As a case in point, the most accurate prediction of gene                   not scale to assess the utility of the vast number of possible input
expression levels is currently made from a broad set of epigenetic                  combinations. A major recent advance in machine learning is
features using sparse linear models (Karlic et al, 2010; Cheng et al,               automating this critical step by learning a suitable representation of
2011) or random forests (Li et al, 2015); how the selected features                 the data with deep artificial neural networks (Bengio et al, 2013;
determine the transcript levels remains an active research topic.                   LeCun et al, 2015; Schmidhuber, 2015) (Fig 1D). Briefly, a deep
Predictions in genomics (Libbrecht & Noble, 2015; Märtens et al,                   neural network takes the raw data at the lowest (input) layer and
2016), proteomics (Swan et al, 2013), metabolomics (Kell, 2005) or                  transforms them into increasingly abstract feature representations by
sensitivity to compounds (Eduati et al, 2015) all rely on machine                   successively combining outputs from the preceding layer in a data-
learning approaches as a key ingredient.                                            driven manner, encapsulating highly complicated functions in the


1 European Molecular Biology Laboratory, European Bioinformatics Institute, Wellcome Trust Genome Campus, Hinxton, Cambridge, UK
2 Department of Computer Science, University of Tartu, Tartu, Estonia
3 Wellcome Trust Sanger Institute, Wellcome Trust Genome Campus, Hinxton, Cambridge, UK
  *Corresponding author. Tel: +44 1223 834 244; E-mail: leopold.parts@sanger.ac.uk
  **Corresponding author. Tel: +44 1223 494 101; E-mail: oliver.stegle@ebi.ac.uk
  †
    These authors contributed equally to this work



ª 2016 The Authors. Published under the terms of the CC BY 4.0 license                                                 Molecular Systems Biology   12: 878 | 2016   1
Molecular Systems Biology                                                                                                                   Deep learning for computational biology                           Christof Angermueller et al




    A
    Raw data                       Clean data                              Features                                                                                                Model                               Results
                                        A C G T C
                   Pre-
                                        G C G T A           Feature
                                                                            GGC
                                                                            TA G
                                                                            A CA
                                                                                     G
                                                                                     C
                                                                                     A A
                                                                                         CGC      GC
                                                                                                  CG
                                                                                                 GT T
                                                                                                   A
                                                                                                       C
                                                                                                        C
                                                                                                        T

                                                                                                        G
                                                                                                            T
                                                                                                            A
                                                                                                                    GC
                                                                                                                    C
                                                                                                                    A
                                                                                                                     G
                                                                                                                    TA
                                                                                                                        TGT
                                                                                                                            CGCGCGCC
                                                                                                                            AC
                                                                                                                            TA
                                                                                                                                        GT
                                                                                                                                        A A
                                                                                                                                                GGGGC
                                                                                                                                                 A
                                                                                                                                                     CC
                                                                                                                                                     TA
                                                                                                                                                     A   TA
                                                                                                                                                             G
                                                                                                                                                             T




                   processing           G T C C G           extraction      CTTAG
                                                                            GGA G
                                                                            T
                                                                            A
                                                                                CG
                                                                                AC
                                                                                    G GG CC CCCCC Training
                                                                                         A
                                                                                     T TA C
                                                                                           G GC G
                                                                                             C  A TT
                                                                                                  C
                                                                                                  AA AC
                                                                                                        TT
                                                                                                            A   T
                                                                                                                    C
                                                                                                                        GGG
                                                                                                                        A
                                                                                                                        CT A
                                                                                                                            C
                                                                                                                            A
                                                                                                                                C
                                                                                                                                T
                                                                                                                                    A
                                                                                                                                    T
                                                                                                                                         C
                                                                                                                                         G  A   GA   T   AT
                                                                                                                                                         G
                                                                                                                                                         TG
                                                                                                                                                                                                     Evaluation
                                        T T A G T                           AA   TAT AT C C CC TTT
                                                                                                 TA         A A C   GG
                                                                                                                            G
                                                                                                                            C   A G       GCG
                                                                                                                                         GT                  A




                                        C G T A G
                                                                                                 A TT
                                                                                                                                GT
                                                                                                                                   C             T

                                                                                                            TT
                                                                                                                    A                                        G

                                                                                         A
                                                                                                                                        T
                                                                                                                        TA T        A G
                                                                                                                                            C
                                                                                                                                            T   G

                                                                            T TCG            T    C                 T            CA         A
                                                                                                                                                         A
                                                                                                                                                             C



                                                                                             A          AC
                                                                            G
                                                                            C
                                                                             C
                                                                             GGCCG
                                                                                 C
                                                                                  G                    G
                                                                                                          G
                                                                                                                C




                                        G A G A A
                                                                            C
                                                                            T
                                                                            G
                                                                                 A
                                                                                 G
                                                                                 C
                                                                                     C
                                                                                     A
                                                                                     T
                                                                                     G
                                                                                             AC
                                                                                         C GTTGT
                                                                                         A   C
                                                                                                  CG
                                                                                                   A
                                                                                                         G
                                                                                                        GT      A
                                                                                                                C
                                                                                                                    A
                                                                                                                    T
                                                                                                                    CCC
                                                                                                                        G   ACA AGG
                                                                                                                             T
                                                                                                                        A TGTC   C
                                                                                                                                TG      G
                                                                                                                                                CA
                                                                                                                                                TA
                                                                                                                                                C    TT
                                                                                                                                                         G
                                                                                                                                                         C   T
                                                                                                                                                             C
                                                                                                                                                             G




    B                                                 C                                                                                                                                             D
                                                                                                                                                                                                    Label
    Supervised                  Unsupervised              Raw data                                                                                                        Discriminative features

          x           y             x                                                                                                                                                               Layer 2    TSS                    Intron                 Exon
                                                                                                      Feature

                                                                                                                                                                 Intron
                                                                                                      extraction
    • Linear regression         • PCA
    • Logistic regression       • Factor analysis                                                                                                                                                   Layer 1     GGC
                                                                                                                                                                                                                   G
                                                                                                                                                                                                                   C
                                                                                                                                                                                                                TA G
                                                                                                                                                                                                                A CA
                                                                                                                                                                                                                   A
                                                                                                                                                                                                                       CGC
                                                                                                                                                                                                                       A
                                                                                                                                                                                                                            GC
                                                                                                                                                                                                                            CG
                                                                                                                                                                                                                           GT T
                                                                                                                                                                                                                             A
                                                                                                                                                                                                                                 C
                                                                                                                                                                                                                                  C
                                                                                                                                                                                                                                  T

                                                                                                                                                                                                                                  G
                                                                                                                                                                                                                                      T
                                                                                                                                                                                                                                      A
                                                                                                                                                                                                                                               AA
                                                                                                                                                                                                                                               T TCG
                                                                                                                                                                                                                                               G
                                                                                                                                                                                                                                               C
                                                                                                                                                                                                                                                C
                                                                                                                                                                                                                                                GGCC
                                                                                                                                                                                                                                                    TA T A T
                                                                                                                                                                                                                                                    G
                                                                                                                                                                                                                                                    C
                                                                                                                                                                                                                                                     A
                                                                                                                                                                                                                                                     G
                                                                                                                                                                                                                                                         T
                                                                                                                                                                                                                                                         A
                                                                                                                                                                                                                                                             TA
                                                                                                                                                                                                                                                             A TT
                                                                                                                                                                                                                                                              C
                                                                                                                                                                                                                                                                  G
                                                                                                                                                                                                                                                                    A
                                                                                                                                                                                                                                                                        A
                                                                                                                                                                                                                                                                        TT
                                                                                                                                                                                                                                                                        CG
                                                                                                                                                                                                                                                                         C
                                                                                                                                                                                                                                                                          A




    • Random Forest             • Clustering
    • SVM                       • Outlier detection
    •…                          •…                                                                                                                                                 Exon             Raw data




    Figure 1. Machine learning and representation learning.
    (A) The classical machine learning workflow can be broken down into four steps: data pre-processing, feature extraction, model learning and model evaluation. (B) Supervised
    machine learning methods relate input features x to an output label y, whereas unsupervised method learns factors about x without observed labels. (C) Raw input data are
    often high-dimensional and related to the corresponding label in a complicated way, which is challenging for many classical machine learning algorithms (left plot).
    Alternatively, higher-level features extracted using a deep model may be able to better discriminate between classes (right plot). (D) Deep networks use a hierarchical
    structure to learn increasingly abstract feature representations from the raw data.



process (Box 1). Deep learning is now one of the most active fields in                                                                      reviews focusing on specific domains can be found elsewhere (Park
machine learning and has been shown to improve performance                                                                                  & Kellis, 2015; Gawehn et al, 2016; Leung et al, 2016; Mamoshina
in image and speech recognition (Hinton et al, 2012; Krizhevsky et al,                                                                      et al, 2016). Finally, we discuss both the potential and possible
2012; Graves et al, 2013; Zeiler & Fergus, 2014; Deng & Togneri, 2015),                                                                     pitfalls of deep learning and contrast these methods to traditional
natural language understanding (Bahdanau et al, 2014; Sutskever                                                                             machine learning and classical statistical analysis approaches.
et al, 2014; Lipton, 2015; Xiong et al, 2016), and most recently, in
computational biology (Eickholt & Cheng, 2013; Dahl et al, 2014;
Leung et al, 2014; Sønderby & Winther, 2014; Alipanahi et al, 2015;                                                                         Deep learning for regulatory genomics
Wang et al, 2015; Zhou & Troyanskaya, 2015; Kelley et al, 2016).
    The potential of deep learning in high-throughput biology is                                                                            Conventional approaches for regulatory genomics relate sequence
clear: in principle, it allows to better exploit the availability of                                                                        variation to changes in molecular traits. One approach is to leverage
increasingly large and high-dimensional data sets (e.g. from DNA                                                                            variation between genetically diverse individuals to map quantitative
sequencing, RNA measurements, flow cytometry or automated                                                                                   trait loci (QTL). This principle has been applied to identify regulatory
microscopy) by training complex networks with multiple layers that                                                                          variants that affect gene expression levels (Montgomery et al, 2010;
capture their internal structure (Fig 1C and D). The learned                                                                                Pickrell et al, 2010), DNA methylation (Gibbs et al, 2010; Bell et al,
networks discover high-level features, improve performance over                                                                             2011), histone marks (Grubert et al, 2015; Waszak et al, 2015) and
traditional models, increase interpretability and provide additional                                                                        proteome variation (Vincent et al, 2010; Albert et al, 2014; Parts et al,
understanding about the structure of the biological data.                                                                                   2014; Battle et al, 2015) (Fig 2A). Better statistical methods have
    In this review, we discuss recent and forthcoming applications of                                                                       helped to increase the power to detect regulatory QTL (Kang et al,
deep learning, with a focus on applications in regulatory genomics                                                                          2008; Stegle et al, 2010; Parts et al, 2011; Rakitsch & Stegle, 2016);
and biological image analysis. The goal of this review was not to                                                                           however, any mapping approach is intrinsically limited to variation that
provide comprehensive background on all technical details, which                                                                            is present in the training population. Thus, studying the effects of rare
can be found in the more specialized literature (Bengio, 2012;                                                                              mutations in particular requires data sets with very large sample size.
Bengio et al, 2013; Deng, 2014; Schmidhuber, 2015; Goodfellow                                                                                   An alternative is to train models that use variation between
et al, 2016). Instead, we aimed to provide practical pointers and the                                                                       regions within a genome (Fig 2A). Splitting the sequence into
necessary background to get started with deep architectures, review                                                                         windows centred on the trait of interest gives rise to tens of thou-
current software solutions and give recommendations for applying                                                                            sands of training examples for most molecular traits even when
them to data. The applications we cover are deliberately broad to                                                                           using a single individual. Even with large data sets, predicting molec-
illustrate differences and commonalities between approaches;                                                                                ular traits from DNA sequence is challenging due to multiple layers


2       Molecular Systems Biology 12: 878 | 2016                                                                                                                                                                                  ª 2016 The Authors
Christof Angermueller et al         Deep learning for computational biology                                                           Molecular Systems Biology




   Box 1: Artificial Neural Network

   An artificial neural network, initially inspired by neural networks in the brain (McCulloch & Pitts, 1943; Farley & Clark, 1954; Rosenblatt, 1958), consists of
   layers of interconnected compute units (neurons). The depth of a neural network corresponds to the number of hidden layers, and the width to the
   maximum number of neurons in one of its layers. As it became possible to train networks with larger numbers of hidden layers, artificial neural networks
   were rebranded to “deep networks”.
   In the canonical configuration, the network receives data in an input layer, which are then transformed in a nonlinear way through multiple hidden
   layers, before final outputs are computed in the output layer (panel A). Neurons in a hidden or output layer are connected to all neurons of the previous
   layer. Each neuron computes a weighted sum of its inputs and applies a nonlinear activation function to calculate its output f(x) (panel B). The most
   popular activation function is the rectified linear unit (ReLU; panel B) that thresholds negative signals to 0 and passes through positive signal. This type
   of activation function allows faster learning compared to alternatives (e.g. sigmoid or tanh unit) (Glorot et al, 2011).
   The weights w(i) between neurons are free parameters that capture the model’s representation of the data and are learned from input/output samples.
   Learning minimizes a loss function L(w) that measures the fit of the model output to the true label of a sample (panel A, bottom). This minimization is
   challenging, since the loss function is high-dimensional and non-convex, similar to a landscape with many hills and valleys (panel C). It took several
   decades before the backward propagation algorithm was first applied to compute a loss function gradient via chain rule for derivatives (Rumelhart et al,
   1988), ultimately enabling efficient training of neural networks using stochastic gradient descent. During learning, the predicted label is compared with
   the true label to compute a loss for the current set of model weights. The loss is then backward propagated through the network to compute the gradi-
   ents of the loss function and update (panel A). The loss function L(w) is typically optimized using gradient-based descent. In each step, the current
   weight vector (red dot) is moved along the direction of steepest descent dw (direction arrow) by learning rate g (length of vector). Decaying the learning
   rate over time allows to explore different domains of the loss function by jumping over valleys at the beginning of the training (left side) and fine-tune
   parameters with smaller learning rates in later stages of the model training. While learning in deep neural networks remains an active area of research,
   existing software packages (Table 1) can already be applied without knowledge of the mathematical details involved.
   Alternative architectures to such fully connected feedforward networks have been developed for specific applications, which differ in the way neurons
   are arranged. These include convolutional neural networks, which are widely used for modelling images (Box 2), recurrent neural networks for sequential
   data (Sutskever, 2013; Lipton, 2015), or restricted Boltzmann machines (Salakhutdinov & Larochelle, 2010; Hinton, 2012) and autoencoders (Hinton &
   Salakhutdinov, 2006; Alain et al, 2012; Kingma & Welling, 2013) for unsupervised learning. The choice of network architecture and other parameters can
   be made in a data-driven and objective way by assessing the model performance on a validation data set.


        A                                                                              B
        Input                 Hidden                   Output                          Inputs                Weighted           Activation            Output
        layer                  layer                    layer                                                sum                function

                                                                                                             1×0.6+
                               0.3                                                         1                                    max (0, 0.8 )
                                                                                                             0×0.4+
                   w (1)
                                                                                                  0.6        1×0.2= 0.8
                                          w   (2)
                                                                                                                                 ReLU

                                                                                                               Σ
            1                                                                                                           0.8
                                                                                           0      0.4                                                   0.8
                               0.8
                                                                                                  0.2
            0                                             0.7                              1


                               0.0
                                                                                       C
                                                                                                  w η Δw
            1                                                                                               w' = w + ηΔw


                                0
                                                    PREDICTED                TRUE
                                                                                           L(w)
                                                      label                   label
                FORWARD PROPAGATION                 f(x) = 0.7     =         y = 0.8

                                                                                                                     Local        Global
                BACKWARD PROPAGATION                    L(w) = ( 0.7 – 0.8 ) 2 LOSS                                 optimum      optimum




of abstraction between the effect of individual DNA variants and the                   frequencies, motif occurrences, conservation, known regulatory
trait of interest, as well as the dependence of the molecular traits on                variants or structural elements). Deep neural networks can help
a broad sequence context and interactions with distal regulatory                       circumventing the manual extraction of features by learning them
elements.                                                                              from data. Second, because of their representational richness, they
    The value of deep neural networks in this context is twofold.                      can capture nonlinear dependencies in the sequence and interaction
First, classical machine learning methods cannot operate on the                        effects and span wider sequence context at multiple genomic scales.
sequence directly, and thus require pre-defining features that can be                  Attesting to their utility, deep neural networks have been success-
extracted from the sequence based on prior knowledge (e.g. the                         fully applied to predict splicing activity (Leung et al, 2014; Xiong
presence or absence of single-nucleotide variants (SNVs), k-mer                        et al, 2015), specificities of DNA- and RNA-binding proteins


ª 2016 The Authors                                                                                                        Molecular Systems Biology 12: 878 | 2016   3
    Molecular Systems Biology                                                                                                                        Deep learning for computational biology                                                     Christof Angermueller et al




     A                                                                                                                                B   Input                  1st convolution                                   2nd convolution                      Fully     Output
                                                                       Within-individual                                                  sequence               layer                                             layer                                connected  layer
                                                                           variation                                                                                                                                                                    layers

                                Locus 1 Locus 2                                                              Locus 3
                                                                                                                                           T
     Individual 1                                                                                                                          A
                                                                                                                                           T      CGC
                    …ATGCTATACGCCTGCCG…                                                                                                    A
                                                                                                                         Between-          C
                                                                                                                         individual        G
     Individual 2                                                                                                                              Convolution
                                                                                                                         variation         C                                                     Pooling +
                    …ATGCTATAGGCCTGCCG…                                                                                                    C                                                     Convolution
                                                                                                                                                                                                                                                         …
                                                                                                                         ANOVA

     Individual 3
                                                                                                                         eQTL                            AA
                                                                                                                                                         T TCG
                                                                                                                                                         G
                                                                                                                                                         C
                                                                                                                                                          C
                                                                                                                                                          GGCC
                                                                                                                                                              TA T A T
                                                                                                                                                              G
                                                                                                                                                              C
                                                                                                                                                               A
                                                                                                                                                               G
                                                                                                                                                                   T
                                                                                                                                                                   A
                                                                                                                                                                       TA
                                                                                                                                                                       A TT
                                                                                                                                                                        C
                                                                                                                                                                            G
                                                                                                                                                                              A
                                                                                                                                                                              TT
                                                                                                                                                                              AC
                                                                                                                                                                                A
                                                                                                                                                                                G
                                                                                                                                                                                C




                                                                                                                                                                                                                                C
                                                                                                                                                                                                                                        AC
                                                                                                                                                                                                                                    C GTGTT       G




                                                                                                                                                                                     CGC
                                                                                                                                                                                                                        C
                                                                                                                                                                                                                        T
                                                                                                                                                                                                                        G
                                                                                                                                                                                                                            A
                                                                                                                                                                                                                            G
                                                                                                                                                                                                                            C
                                                                                                                                                                                                                                A
                                                                                                                                                                                                                                T
                                                                                                                                                                                                                                G   A   C
                                                                                                                                                                                                                                            CG
                                                                                                                                                                                                                                             A   GT
                                                                                                                                                                                                                                                  A
                                                                                                                                                                                                                                                  C




                    …ATGCTATACGCCTGCCG…                                                                                                                                     GG
                                                                                                                                                                            TA
                                                                                                                                                                              C

                                                                                                                                                                            A CA
                                                                                                                                                                                G
                                                                                                                                                                                    G
                                                                                                                                                                                    C
                                                                                                                                                                                    A A
                                                                                                                                                                                           GC
                                                                                                                                                                                           CG
                                                                                                                                                                                          GT T
                                                                                                                                                                                            A
                                                                                                                                                                                                C
                                                                                                                                                                                                 C
                                                                                                                                                                                                 T

                                                                                                                                                                                                 G
                                                                                                                                                                                                     T
                                                                                                                                                                                                     A




                                                                       ChIP-seq
                                                                         peak
     C                                                                                                                                                                                                   D
     Wild type
       T
       A      CGC
                                                                                                                       Wild type
                                                                                                                       response
                                                                                                                                                                                                         Motif         G
                                                                                                                                                                                                                       T

                                                                                                                                                                                                                       A
                                                                                                                                                                                                                        GC
                                                                                                                                                                                                                            A
                                                                                                                                                                                                                            CA
                                                                                                                                                                                                                                G
                                                                                                                                                                                                                                        G
                                                                                                                                                                                                                                        C
                                                                                                                                                                                                                                        A
                                                                                                                                                                                                                                             CGC
                                                                                                                                                                                                                                             A
                                                                                                                                                                                                                                                       GC
                                                                                                                                                                                                                                                       CG
                                                                                                                                                                                                                                                      GT T
                                                                                                                                                                                                                                                        A
                                                                                                                                                                                                                                                            C
                                                                                                                                                                                                                                                             C
                                                                                                                                                                                                                                                             T

                                                                                                                                                                                                                                                             G
                                                                                                                                                                                                                                                                 T
                                                                                                                                                                                                                                                                 A




       T
       A                                                                                                                                                                                                                A T G G C G C G C T G CGC
       C                                                                                                                                                                                                 Sequence       T C A C C G C G C C T
       G                 TA T A T
                                                                                                              …                                                                                          alignment      C T T C C G C C G T A
       C
                    AA
                    T TCG
                    G
                    C
                     C
                     GGCCG
                         CG
                           A   T
                               A
                                   TA
                                   A TT
                                    C
                                         G
                                          A
                                              A
                                              TT
                                              CG
                                               C
                                                A



                                                                                      C
                                                                                              AC
                                                                                          C GTGTT       GG                                                                                                              G G T G G G G G T T T Active
                                                     CGC
                                                                             C
                                                                             T
                                                                             G
                                                                                  A
                                                                                  G
                                                                                  C
                                                                                   G
                                                                                      A
                                                                                      T   A   C
                                                                                                  CG
                                                                                                   A    A
                                                                                                        C
                                                                                                         T




       C                             GGC
                                     TA G
                                     A CA A
                                                    G
                                                    CA
                                                          GC
                                                          CG
                                                         GT T A
                                                                  C
                                                                  T
                                                                  T
                                                                  A
                                                                  C
                                                                   G




                                                                                                                                                              Variant
                                                                                                                                                          0.9 score
     Mutant
       T                                                                                                                                                                                                 E
       A      CGC                                                                                                                                                                                             WT
       T
       A
                                                                                                                                                                         Deleterious                     >A
       G                                                                                                      …        Mutant                                                                            >C
       G                  TA T A T                                                                                                                                                                       >G
       C
                     AA
                     T TCG
                     G
                     C
                      C
                      GGCCG
                          CG
                            A   T
                                A
                                    TA
                                    A TT
                                     C
                                          G
                                           ACG
                                               A
                                               TT
                                                C
                                                 A



                                                                                      C
                                                                                              AC
                                                                                          C GTTGT        G             response                                                                          >T
                                                        CGC
                                                                              C
                                                                              T
                                                                              G
                                                                                  A
                                                                                  G
                                                                                  C
                                                                                   G
                                                                                      A
                                                                                      T   A   C
                                                                                                   CG
                                                                                                   A    GT
                                                                                                         A
                                                                                                         C




       C                                GGC
                                        TA G
                                        A CA A A
                                                     G
                                                     C
                                                           GC
                                                           CG
                                                         GT T A
                                                                  T
                                                                  C
                                                                   C
                                                                   T
                                                                   A
                                                                   G




                                                                                                                                                       Normal                 0.9


      Figure 2. Principles of using neural networks for predicting molecular traits from DNA sequence.
      (A) DNA sequence and the molecular response variable along the genome for three individuals. Conventional approaches in regulatory genomics consider variations between
      individuals, whereas deep learning allows exploiting intra-individual variations by tiling the genome into sequence DNA windows centred on individual traits, resulting
      in large training data sets from a single sample. (B) One-dimensional convolutional neural network for predicting a molecular trait from the raw DNA sequence in a window.
      Filters of the first convolutional layer (example shown on the edge) scan for motifs in the input sequence. Subsequent pooling reduces the input dimension, and
      additional convolutional layers can model interactions between motifs in the previous layer. (C) Response variable predicted by the neural network shown in
      (B) for a wild-type and mutant sequence is used as input to an additional neural network that predicts a variant score and allows to discriminate normal from deleterious
      variants. (D) Visualization of a convolutional filter by aligning genetic sequences that maximally activate the filter and creating a sequence motif. (E) Mutation map of
      a sequence window. Rows correspond to the four possible base pair substitutions, columns to sequence positions. The predicted impact of any sequence change is colour-coded.
      Letters on top denote the wild-type sequence with the height of each nucleotide denoting the maximum effect across mutations (figure panel adapted from Alipanahi et al, 2015).



    (Alipanahi et al, 2015) or epigenetic marks and to study the effect of                                                                           approaches, and in particular was able to identify rare mutations
    DNA sequence alterations (Zhou & Troyanskaya, 2015; Kelley et al,                                                                                implicated in splicing misregulation.
    2016).

                                                                                                                                                     Convolutional designs
    Early applications of neural networks in
    regulatory genomics                                                                                                                              More recent work using convolutional neural networks (CNNs)
                                                                                                                                                     allowed direct training on the DNA sequence, without the need to
    The first successful applications of neural networks in regulatory                                                                               define features (Alipanahi et al, 2015; Zhou & Troyanskaya, 2015;
    genomics replaced a classical machine learning approach with a                                                                                   Angermueller et al, 2016; Kelley et al, 2016). The CNN architecture
    deep model, without changing the input features. For example,                                                                                    allows to greatly reduce the number of model parameters compared
    Xiong et al (2015) considered a fully connected feedforward neural                                                                               to a fully connected network by applying convolutional operations
    network to predict the splicing activity of individual exons. The                                                                                to only small regions of the input space and by sharing parameters
    model was trained using more than 1,000 pre-defined features                                                                                     between regions. The key advantage resulting from this approach is
    extracted from the candidate exon and adjacent introns. Despite the                                                                              the ability to directly train the model on larger sequence windows
    relatively low number of 10,700 training samples in combination                                                                                  (Box 2; Fig 2B).
    with the model complexity, this method achieved substantially                                                                                        Alipanahi et al (2015) considered convolutional network archi-
    higher prediction accuracy of splicing activity compared to simpler                                                                              tectures to predict specificities of DNA- and RNA-binding proteins.


4        Molecular Systems Biology 12: 878 | 2016                                                                                                                                                                                                            ª 2016 The Authors
Christof Angermueller et al         Deep learning for computational biology                                                          Molecular Systems Biology




   Box 2: Convolutional Neural Network

   Convolutional neural networks (CNNs) were originally inspired by cognitive neuroscience and Hubel and Wiesel’s seminal work on the cat’s visual cortex,
   which was found to have simple neurons that respond to small motifs in the visual field, and complex neurons that respond to larger ones (Hubel &
   Wiesel, 1963, 1970).
   CNNs are designed to model input data in the form of multidimensional arrays, such as two-dimensional images with three colour channels (LeCun
   et al, 1989; Jarrett et al, 2009; Krizhevsky et al, 2012; Zeiler & Fergus, 2014; He et al, 2015; Szegedy et al, 2015a) or one-dimensional genomic sequences
   with one channel per nucleotide (Alipanahi et al, 2015; Wang et al, 2015; Zhou & Troyanskaya, 2015; Angermueller et al, 2016; Kelley et al, 2016). The
   high dimensionality of these data (up to millions of pixels for high-resolution images) renders training a fully connected neural network challenging, as
   the number of parameters of such a model would typically exceed the number of training data to fit them. To circumvent this, CNNs make additional
   assumptions on the structure of the network, thereby reducing the effective number of parameters to learn.
   A convolutional layer consists of multiple maps of neurons, so-called feature maps or filters, with their size being equal to the dimension of the input
   image (panel A). Two concepts allow reducing the number of model parameters: local connectivity and parameter sharing. First, unlike in a fully
   connected network, each neuron within a feature map is only connected to a local patch of neurons in the previous layer, the so-called receptive field.
   Second, all neurons within a given feature map share the same parameters. Hence, all neurons within a feature map scan for the same feature in the
   previous layer, however at different locations. Different feature maps might, for example, detect edges of different orientation in an image, or sequence
   motifs in a genomic sequence. The activity of a neuron is obtained by computing a discrete convolution of its receptive field, that is computing the
   weighted sum of input neurons, and applying an activation function (panel B).
   In most applications, the exact position and frequency of features is irrelevant for the final prediction, such as recognizing objects in an image. Using this
   assumption, the pooling layer summarizes adjacent neurons by computing, for example, the maximum or average over their activity, resulting in a
   smoother representation of feature activities (panel C). By applying the same pooling operation to small image patches that are shifted by more than
   one pixel, the input image is effectively down-sampled, thereby further reducing the number of model parameters.
   A CNN typically consists of multiple convolutional and pooling layers, which allows learning more and more abstract features at increasing scales from
   small edges, to object parts, and finally entire objects. One or more fully connected layers can follow the last pooling layer (panel A). Model hyper-para-
   meters such as the number of convolutional layers, number of feature maps or the size of receptive fields are application-dependent and should be
   strictly selected on a validation data set.


        A
        Input image                            Convolutional layer                           Pooling layer     Fully connected         Output layer
                                                                                                                    layers
                                                      Feature maps                ×N
                     Receptive
                       field                                                                                                            0.01 Cytoplasm



                                                                                                                                        0.96 Cell periphery
                                  Discrete
                                 convolution
                                                                                Max
                                                                               pooling                                                 …


                                                                                                                     …                  0.01 Vacuole



        B                   Discrete convolution                     C                   Max pooling




                         1×1+
                                                                         max({1, 2, 1, 2}) = 2
                         2×0+
                         1×0+
                         2×1=3




Their DeepBind model outperformed existing methods, was able to                          scan for motif sequences and combinations thereof, similar to
recover known and novel sequence motifs, and could quantify the                          conventional position weight matrices (Stormo et al, 1982). The
effect of sequence alterations and identify functional SNVs. A key                       learning signal from deeper layers informs the convolutional layer
innovation that enabled training the model directly on the raw                           which motifs are the most relevant. The motifs recovered by the
DNA sequence was the application of a one-dimensional convolu-                           model can then be visualized as heatmaps or sequence logos
tional layer. Intuitively, the neurons in the convolutional layer                        (Fig 2D).


ª 2016 The Authors                                                                                                       Molecular Systems Biology 12: 878 | 2016   5
    Molecular Systems Biology                                                 Deep learning for computational biology     Christof Angermueller et al




    In silico prediction of mutation effects                                  2015) and to a limited extent DNA sequences (Xu et al, 2007; Lee
                                                                              et al, 2015). RNNs are appealing for applications in regulatory geno-
    An important application of deep neural networks trained on the           mics, because they allow modelling sequences of variable length, and
    raw DNA sequence is to predict the effect of mutations in silico.         to capture long-range interactions within the sequence and across
    Such model-based assessments of the effect of sequence changes            multiple outputs. However, at present, RNNs are more difficult to
    complement methods based on QTL mapping, and can in particular            train than CNNs, and additional work is needed to better understand
    help to uncover regulatory effects of rare SNVs or to fine-map likely     the settings where one should be preferred over the other.
    causal genes. An intuitive approach for visualizing such predicted            Complementary to supervised methods, unsupervised deep learn-
    regulatory effects is mutation maps (Alipanahi et al, 2015), whereby      ing architectures learn low-dimensional feature representations from
    the effect of all possible mutations for a given input sequence is        high-dimensional unlabelled data, similarly to classical principal
    represented in a matrix view (Fig 2E). The authors could further          component analysis or factor analysis, but using a nonlinear model.
    reliably identify deleterious SNVs by training an additional neural       Examples of such approaches are stacked autoencoders (Vincent
    network with predicted binding scores for a wild-type and mutant          et al, 2010), restricted Boltzmann machines and deep belief networks
    sequence (Fig 2C).                                                        (Hinton et al, 2006). The learnt features can be used to visualize data
                                                                              or as input for classical supervised learning tasks. For example,
                                                                              sparse autoencoders have been applied to classify cancer cases using
    Joint prediction of multiple traits and further extensions                gene expression profiles (Fakoor et al, 2013) or to predict protein
                                                                              backbones (Lyons et al, 2014). Restricted Boltzmann machines can
    Following their initial successes, convolutional architectures have       also be used for unsupervised pre-training of deep networks to subse-
    been extended and applied to a range of tasks in regulatory geno-         quently train supervised models of protein secondary structures
    mics. For example, Zhou and Troyanskaya (2015) considered these           (Spencer et al, 2015), disordered protein regions (Eickholt & Cheng,
    architectures to predict chromatin marks from DNA sequence. The           2013) or amino acid contacts (Eickholt & Cheng, 2012). Skip-gram
    authors observed that the size of the input sequence window is a          neural networks have been applied to learn low-dimensional repre-
    major determinant of model performance, where larger windows              sentations of protein sequences and improve protein classification
    (now up to 1 kb) coupled with multiple convolutional layers               (Asgari & Mofrad, 2015). In general, unsupervised models are a
    enabled capturing sequence features at different genomic length           powerful approach if large quantities of unlabelled data are available
    scales. A second innovation was to use neural network architectures       to pre-train complex models. Once trained, these models can help to
    with multiple output variables (so-called multitask neural networks)      improve performance on classification tasks, for which smaller
    to predict multiple chromatin states in parallel. Multitask architec-     numbers of labelled examples are typically available.
    tures allow learning shared features between outputs, thereby
    improving generalization performance, and markedly reducing the
    computational cost of model training compared to learning indepen-        Deep learning for biological image analysis
    dent models for each trait (Dahl et al, 2014).
        In a similar vein, Kelley et al (2016) developed the open-source      Historically, perhaps the most important successes of deep neural
    deep learning framework Basset, to predict DNase I hypersensitivity       networks have been in image analysis. Deep architectures trained
    across multiple cell types and to quantify the effect of SNVs on chro-    on millions of photographs can famously detect objects in pictures
    matin accessibility. Again, the model improved prediction perfor-         better than humans do (He et al, 2015). All current state-of-the-art
    mance compared to conventional methods and was able to retrieve           models in image classification, object detection, image retrieval and
    both known and novel sequence motifs that are associated with             semantic segmentation make use of neural networks.
    DNase I hypersensitivity. A related architecture has also been               The convolutional neural network (Box 2) is the most common
    considered by Angermueller et al to predict DNA methylation states        network architecture for image analysis. Briefly, a CNN performs
    in single-cell bisulphite sequencing studies (Angermueller et al,         pattern matching (convolution) and aggregation (pooling) opera-
    2016). This approach combined convolutional architectures to              tions (Box 2). At a pixel level, the convolution operation scans the
    detect informative DNA sequence motifs with additional features           image with a given pattern and calculates the strength of the match
    derived from neighbouring CpG sites, thereby accounting for methy-        for every position. Pooling determines the presence of the pattern in
    lation context. Most recently, Koh, Pierson and Kundaje applied           a region, for example by calculating the maximum pattern match in
    CNNs to de-noise genomewide chromatin immunoprecipitation                 smaller patches (max-pooling), thereby aggregating region informa-
    followed by sequencing data in order to obtain a more accurate            tion into a single number. The successive application of convolution
    prevalence estimate for different chromatin marks (Koh et al, 2016).      and pooling operations is at the core of most network architectures
        At present, CNNs are among the most widely used architectures         used in image analysis (Box 2).
    to extract features from fixed-size DNA sequence windows. However,
    alternative architectures could also be considered. For example,
    recurrent neural networks (RNNs) are suited to model sequential           First applications in computational biology—pixel-
    data (Lipton, 2015) and have been applied for modelling natural           level classification
    language and speech (Hinton et al, 2012; Graves et al, 2013;
    Sutskever et al, 2014; Che et al, 2015; Deng & Togneri, 2015; Xiong       The early applications of deep networks for biological images
    et al, 2016), protein sequences (Agathocleous et al, 2010; Sønderby       focused on pixel-level tasks, with additional models building on the
    & Winther, 2014), clinical medical data (Che et al, 2015; Lipton et al,   network outputs. For example, Ning et al (2005) applied


6       Molecular Systems Biology 12: 878 | 2016                                                                                    ª 2016 The Authors
Christof Angermueller et al   Deep learning for computational biology                                                Molecular Systems Biology




convolutional neural networks in a study that predicted abnormal         mean that deep neural networks cannot be used when millions of
development in C. elegans embryo images. They trained a CNN on           images are not available. Regardless of image source, lower levels
40 × 40 pixel patches to classify the centre pixel to cell wall, cyto-   of the network tend to capture similar signal (edges, blobs) that are
plasm, nucleus membrane, nucleus or outside medium, using three          not specific to the training data and the application, but instead
convolutional and pooling layers, followed by a fully connected          recur in perceptual tasks in general. Thus, convolutional neural
output layer. The model predictions were then fed into an energy-        networks can reuse pictures from a similar domain to help with
based model for further analysis. CNNs have outperformed standard        learning, or even be pre-trained on other data, thereby requiring
methods, for example Markov random fields and conditional                fewer images to fine-tune the model for the task of interest. Indeed,
random fields (Li, 2009) in such raw data analysis tasks, for exam-      Donahue et al (2013) and Razavian et al (2014) showed that
ple restoring noisy neural circuitry images (Jain et al, 2007).          features learned from millions of images to classify objects, can
   Adding layers allows moving from clearing up pixel noise to           successfully be used in image retrieval, detection or classification on
modelling more abstract image features. Ciresan et al (2013) used        new domains where only hundreds of images are labelled. The
five convolutional and pooling layers, followed by two fully             effectiveness of such an approach depends on the similarity between
connected layers, to find mitosis in breast histology images. This       the training data and the new domain (Yosinski et al, 2014).
model won the mitosis detection challenge at the International               The concept of transferring model parameters has also been
Conference of Pattern Recognition 2012, outperforming competitors        successful in bioimage analysis. For example, Zhang et al (2015)
by a substantial margin. The same approach was also used to              showed that features learned from natural images can be transferred
segment neuronal structures in electron microscopy images, classi-       to biological data, improving the prediction of Drosophila melanoga-
fying each pixel as membrane or non-membrane (Ciresan et al,             ster developmental stages from in situ hybridization images. The
2012). In these applications, while the CNNs were trained in an          model was first pre-trained on data from the ImageNet
end-to-end manner, additional post-processing was required to            (Russakovsky et al, 2015), an open corpus of more than one million
obtain class probabilities from the outputs for new images.              diverse images, to extract rich features at different scales. Xie et al
   Successive pooling operations lose information on localization,       (2015) further used synthetic images to train a CNN for automatic
as only summaries are retained from larger and larger regions. To        cell counting in microscopy images. We expect that network reposi-
avoid this, skip links can be added to carry information from early,     tories that host pre-trained models will emerge for biological image
fine-grained layers forward to deeper ones. The currently best-          analysis; such efforts already exist for general image processing
performing pixel-level classification method for neuronal structures     tasks (see learning section below). These trained models could be
(U-Net; Ronneberger et al, 2015) employs an architecture in which        downloaded and used as feature extractors (Fig 3), or further fine-
neurons take inputs from lower layers to localize high-resolution        tuned and adapted to a particular task on small-scale data.
features, as well as to overcome the arbitrary choice of context size.

                                                                         Interpreting and visualizing convolutional networks
Analysis of whole cells, cell populations and tissues
                                                                         Convolutional neural networks have been successful across many
In many cases, pixel-level predictions are not required. For example,    domains. In interpreting their performance, it is useful to under-
Xu et al directly classified colon histopathology images into cancer-    stand the features they capture.
ous and non-cancerous, finding that supervised feature learning
with deep networks was superior to using handcrafted features (Xu        Visualizing input weights
et al, 2014). Pärnamaa and Parts used CNNs to classify pre-             One way to understand what a particular neuron represents is to
segmented image patches of individual yeast cells carrying a fluores-    look for inputs that maximally activate it. Under some mathematical
cent protein to different subcellular localization patterns (Pärnamaa   constraints, these patterns are proportional to the incoming weights
& Parts, 2016). Again, deep networks outperformed methods based          (see also Box 1). Krizhevsky et al visualized weights in the first
on traditional features. Further, Kraus et al combined the segmenta-     convolutional layer (Krizhevsky et al, 2012) and found that these
tion and classification tasks into a single architecture that can be     maximally activating patterns correspond to colour blobs, edges at
learned end-to-end and applied the model to full resolution yeast        different orientations and Gabor-like filters (Fig 4). Gabor filters are
microscopy images (Kraus et al, 2015). This approach allowed clas-       widely used pre-defined features in image analysis; neural networks
sifying entire images without performing segmentation as a pre-          rediscover them in a data-driven way as a useful component of the
processing step. CNNs have even been applied to count bacterial          image model. Higher layer weights can be visualized as well, but as
colonies in agar plates (Ferrari et al, 2015). Since the early de-       the inputs are not pixels, their weights are more difficult to interpret.
noising applications on the pixel level, the field has been moving
towards end-to-end image analysis pipelines that make use of large       Finding images that maximize neuron activity
bioimage data sets, and the representational power of CNNs.              To understand the deeper layers in terms of input pixels, Girshick
                                                                         et al (2014) retrieved and Simonyan et al (2013) generated images
                                                                         that maximize the output of individual neurons (Fig 4). While this
Reusing trained models                                                   approach yields no explicit representation, it can provide an over-
                                                                         view of the type of features that differentiate images with large
Training convolutional neural networks requires large data sets.         neuron activity from all others. Such visualizations tend to show
While biological data acquisition can be expensive, this does not        that second-layer features combine edges from the first layer,


ª 2016 The Authors                                                                                       Molecular Systems Biology 12: 878 | 2016   7
    Molecular Systems Biology                                                                      Deep learning for computational biology              Christof Angermueller et al




                                                                                                                                                 0.96 Cell periphery
                                                                                                                                     Fully       0.01 Cytoplasm
                                                   Conv          Pool         Conv          Pool          Conv         Pool                       …
                                                                                                                                   connected
                                                                                                                                                 0.01 Vacuole




      Figure 3. Convolution and pooling operators are stacked, thereby creating a deep network for image analysis.
      In standard applications, convolution layers are followed by a pooling layer (Box 2). In this example, the lowest level convolutional units operate on 3 × 3 patches, but deeper
      ones use and capture information from larger regions. These convolutional pattern-matching layers are followed by one or multiple fully connected layers to learn
      which features are most informative for classification. For each layer with learnable weights, three example images that maximize some neuron output are shown.




    thereby detecting corners and angles; deeper layer neurons activate                            specified in a configuration file and models can be trained and used
    for specific object parts (e.g. noses, eyes); and the deepest layers                           via command line, without writing code at all. Additionally, Python
    detect whole objects (e.g. faces, cars). It is complicated to hand-                            and MATLAB interfaces are available. Caffe offers one of the most
    engineer features that look specifically for noses, eyes or faces, but                         efficient implementations for CNNs and provides multiple pre-
    neural networks can learn these features solely from input–output                              trained models for image recognition, making it well suited for
    examples.                                                                                      computer vision tasks. As a downside, custom models need to be
                                                                                                   implemented in C++, which can be difficult. Additionally, Caffe is
    Hiding important image parts                                                                   not optimized for recurrent architectures.
    To understand which image parts are important for determining the                                  Theano (Bastien et al, 2012; Team et al, 2016) is developed and
    value of each feature, Zeiler and Fergus (2014) occluded images                                maintained by the University of Montreal and written in Python and
    with smaller grey boxes. The parts that are most influential will                              C++. Model definitions follow a declarative instead of an imperative
    drastically change the feature value when occluded. In a similar                               programing paradigm, which means that the user specifies what
    vein, Simonyan et al (2013) and Springenberg et al (2014) visual-                              needs to be done, not in which order. A neural network is declared
    ized which individual pixels make the most difference in the feature,                          as a computational graph, which is then compiled to native code
    and Bach, Binder and colleagues developed pixel relevance for indi-                            and executed. This design allows Theano to optimize computational
    vidual classification decisions in a more general framework (Bach                              steps and to automatically derive gradients—one of its main
    et al, 2015). This information can also be used for object localiza-                           strengths. Consequently, Theano is well suited for building custom
    tion or segmentation, as the sensitive image pixels usually correctly                          models and offers particularly efficient implementations for RNNs.
    correspond to the true object. Kraus et al (2015) used this idea to                            Software wrappers such as Keras (https://github.com/fchollet/
    effectively localize cells in large microscopy images.                                         keras) or Lasagne (https://github.com/Lasagne/Lasagne) provide
                                                                                                   additional abstraction and allow building networks from existing
    Visualizing similar inputs in two dimensions                                                   components, and reusing pre-trained networks. The major draw-
    Visualizing the CNN representations can help gauge what inputs get                             back of Theano is frequently long compile times when building
    mapped to similar feature vectors, and hence understand what the                               larger models.
    model has learned. Donahue et al (2013) projected CNN features                                     Torch7 (Collobert et al, 2011) was initially developed at the
    into two dimensions to show that each subsequent layer transforms                              University of New York and is based on the scripting language
    data to be more and more separable by a linear classifier. In general,                         LuaJIT. Networks can be easily built by stacking existing modules
    different CNN visualization methods show that higher layer features                            and are not compiled, hence making it more suited for fast prototyp-
    are more specific to the learning task, while low-level features tend                          ing than Theano. Torch7 offers an efficient CNN implementation and
    to capture general aspects of images, such as edges and corners.                               access to a range of pre-trained models. A possible downside is the
                                                                                                   need of the user to be familiar with the LuaJIT scripting language.
                                                                                                   Also, LuaJIT is less suited for building custom recurrent networks.
    Off-the-shelf tools and practical considerations                                                   TensorFlow (Abadi et al, 2016) is the most recent deep learning
                                                                                                   framework developed by Google. The software is written in C++ and
Deep learning frameworks                                                                           offers interfaces to Python. Similar to Theano, a neural network is
Deep learning frameworks have been developed to easily build                                       declared as a computational graph, which is optimized during
neural networks from existing modules on a high level. The most                                    compilation. However, the shorter compile time makes it more
popular ones are Caffe (Jia et al, 2014), Theano (Bastien et al, 2012),                            suited for prototyping. A key strength of TensorFlow is native
Torch7 (Collobert et al, 2011) and TensorFlow (Abadi et al, 2016;                                  support for parallelization across different devices, including CPUs
Rampasek & Goldenberg, 2016) (Table 1), which differ in modular-                                   and GPUs, and using multiple compute nodes on a cluster. The
ity, ease of use and the way models are defined and trained.                                       accompanying tool TensorBoard allows to conveniently visualize
    Caffe (Jia et al, 2014) is developed by the Berkeley Vision and                                networks in a web browser and to monitor training progress, for
Learning Center and is written in C++. The network architecture is                                 example learning curves or parameter updates. At present,


8       Molecular Systems Biology 12: 878 | 2016                                                                                                                    ª 2016 The Authors
Christof Angermueller et al           Deep learning for computational biology                                                                           Molecular Systems Biology




     First layer features                                                                          Third layer features

                   In top left?         In top right?    …         In bottom right?                              In left?             In right?        …          In bottom?

                   0.21                0.24                        0.01                                          2.51                 0.02                        2.92

                   0.02                0.01                        0.25                                          0.03                 0.01                        0.02

                   0.01                0.03                        0.19                                          0.02                 0.01                        0.01



  Figure 4. A pre-trained network can be used as a generic feature extractor.
  Feeding input into the first layer (left) gives a low-level feature representation in terms of patterns (left to right) present in smaller patches in every cell (top to bottom). Neuron
  activations extracted from deeper layers (right) give rise to more abstract features that capture information from a larger segment of the image.




TensorFlow provides the most efficient implementation for RNNs.                                  network that was pre-trained on a large data set for image recogni-
The software is recent and under active development; hence, only                                 tion [e.g. AlexNet (Krizhevsky et al, 2012), VGG (Simonyan &
few pre-trained models are currently available.                                                  Zisserman, 2014), GoogleNet (Szegedy et al, 2015b) or ResNet (He
                                                                                                 et al, 2015)], and to fine-tune its parameters on the data set of
                                                                                                 interest (e.g. microscopy images for a particular segmentation
Data preparation                                                                                 task). Such an approach exploits the fact that different data sets
                                                                                                 share important characteristics and features, such as edges or
Training data are key for every machine learning application. Since                              curves, which can be transferred between them. Caffe, Lasagne,
more data with informative features usually result in better perfor-                             Torch and to a limited extend TensorFlow provide repositories with
mance, effort should be spent on collecting, labelling, cleaning and                             pre-trained models.
normalizing data.
                                                                                                 Partitioning data into training, validation and test sets
Required data set sizes                                                                          Machine learning models need to be trained, selected and tested on
Most of the successful applications of deep learning have been in                                independent data sets to avoid overfitting and assure that the model
supervised learning settings, where sufficient labelled training                                 will generalize to unseen data. Holdout validation, partitioning the
samples are available to fit complex models. As a rule of thumb, the                             data into a training, validation and test sets, is the standard for deep
number of training samples should be at least as high as the number                              neural networks (Fig 5C). The training set is used to learn models
of model parameters, although special architectures and model regu-                              with different hyper-parameters, which are then assessed on the
larization can help to avoid overfitting if training data are scarce                             validation set. The model with best performance, for example
(Bengio, 2012).                                                                                  prediction accuracy or mean-squared error, is selected and further
    Central problems in regulatory genomics, for example predicting                              evaluated on the test set to quantify the performance on unseen data
molecular traits from genotype, are limited in the number of training                            and for comparison to other methods. Typical data set proportions
instances; hundreds to at most tens of thousands of training exam-                               are 60% for training, 10% for validation and 30% for model testing.
ples are typical. The strategy of considering sequence windows                                   If the data set is small, k-fold cross-validation or bootstrapping can
centred on the trait of interest (e.g. splice site, transcription factor                         be used instead (Hastie et al, 2005).
binding site or epigenetic marks; see Fig 2A) is now a widely used
approach and helps increasing the number of input–output pairs                                   Normalization of raw data
from a single individual.                                                                        Appropriate choices for data normalization can help to accelerate
    In image analysis, data can be abundant, but manually curated                                training and the identification of a good local minimum.
and labelled training examples are typically difficult to obtain. In                                 Categorical features such as DNA nucleotides first need to be
such instances, the training set can be augmented by scaling, rotat-                             encoded numerically. They are typically represented as binary
ing or cropping the existing images, an approach that also enhances                              vectors with all but one entry set to zero, which indicates the cate-
robustness (Krizhevsky et al, 2012). Another strategy is to reuse a                              gory (one-hot coding). For example, DNA nucleotides (categories)


 Table 1. Overview of existing deep learning frameworks, comparing four widely used software solutions.
                                   Caffe                               Theano                                     Torch7                              TensorFlow
 Core language                     C++                                 Python, C++                                LuaJIT                              C++
 Interfaces                        Python, Matlab                      Python                                     C                                   Python
 Wrappers                                                              Lasagne, Keras, sklearn-theano                                                 Keras, Pretty Tensor, Scikit Flow
 Programming paradigm              Imperative                          Declarative                                Imperative                          Declarative
 Well suited for                   CNNs, Reusing existing              Custom models, RNNs                        Custom models, CNNs,                Custom models, Parallelization,
                                   models, Computer vision                                                        Reusing existing models             RNNs



ª 2016 The Authors                                                                                                                        Molecular Systems Biology 12: 878 | 2016           9
     Molecular Systems Biology                                                                                 Deep learning for computational biology                                        Christof Angermueller et al




     A                                               B                 Un-normalized                          Zero-centered                                            Scaled                           Whitened
                                                          5.0                                      5.0                                                 5.0                                   5.0
           A                     1 0 0 0
           G                     0 1 0 0                  2.5                                      2.5                                                 2.5                                   2.5
           T                     0 0 0 1
                   One-hot
           C                     0 0 1 0                  0.0                                      0.0                                                 0.0                                   0.0
           A                     1 0 0 0
           G                     0 1 0 0                 –2.5                                     – 2.5                                               –2.5                                  –2.5
           C                     0 0 1 0
                                                         –5.0                                     – 5.0                                               –5.0                                  –5.0
                                                                –5.0   –2.5   0.0    2.5    5.0       – 5.0   – 2.5                 0.0   2.5   5.0      –5.0   –2.5     0.0    2.5   5.0      –5.0   –2.5     0.0   2.5   5.0



     C                                                   D                                                            E                                                               F
         TRAINING              Train
            60 %               model
                                                                                            Learning



                                                                                                                      Performance
                                                                                                                                           Training
                               Repeat
                                                                                             rates                                         set                   Overfitting

                                                         Loss
                                                                                                  Low
         VALIDATION           Evaluate       Selected
            10%                model          model                                               High
                                                                                                                                           Validation           Point of
            TEST             Test final                                                                                                    set                  early stopping
            30 %           performance                                                            Good
                                                                                    Epoch                                                                Epoch


       Figure 5. Data normalization for and pre-processing for deep neural networks.
       (A) DNA sequence one-hot encoded as binary vectors using codes A = 1 0 0 0, G = 0 1 0 0, C = 0 0 1 0 and T = 0 0 0 1. (B) Continuous data (green) after zero-centring (orange),
       scaling to unit variance (blue) and whiting (purple). (C) Holdout validation partitions the full data set randomly into training (~60%), validation (~10%) and test set (~30%).
       Models are trained with different hyper-parameters on the training set, from which the model with the highest performance on the validation set is selected. The
       generalization performance of the model is assessed and compared with other machine learning methods on the test set. (D) The shape of the learning curve indicates if the
       learning rate is too low (red, shallow decay), too high (orange, steep decay followed by saturation) or appropriate for a particular learning task (green, gradual decay). (E) Large
       differences in the model performance on the training set (blue) and validation set (green) indicate overfitting. Stopping the training as soon as the validation set performance
       starts to drop (early stopping) can prevent overfitting. (F) Illustration of the dropout regularization. Shown is a feedforward neural network after randomly dropping out
       neurons (crossed out), which reduces the sensitivity of neurons to neurons in the previous layer due to non-existent inputs (greyed edges).



     are commonly encoded as A = (1 0 0 0), G = (0 1 0 0), C = (0 0 1 0)                                       appropriate starting point for many problems. Convolutional archi-
     and T = (0 0 0 1) (Fig 5A). A DNA sequence can then be repre-                                             tectures are well suited for multi- and high-dimensional data, such
     sented as a binary string by concatenating the encoding nucleotides,                                      as two-dimensional images or abundant genomic data. Recurrent
     and treating each nucleotide as an independent input feature of a                                         neural networks can capture long-range dependencies in sequential
     feedforward neural network. In a CNN, the four bits of each                                               data of varying lengths, such as text, protein or DNA sequences.
     encoded base are commonly considered analogously to colour chan-                                          More sophisticated models can be built by combining different
     nels of an image to preserve the entity of a nucleotide.                                                  architectures. To describe the content of an image, for example, a
        Numerical features are typically zero-centred by subtracting their                                     CNN can be combined with an RNN, where the CNN encodes the
     mean value. Image pixels are usually not zero-centred individually,                                       image and the RNN generates the corresponding image description
     but jointly by subtracting the mean pixel intensity per colour chan-                                      (Vinyals et al, 2015; Xu et al, 2015). Most deep learning frame-
     nel. An additional common normalization step is to standardize                                            works provide modules for different architectures and their
     features to unit variance. Whiting can be used to decorrelate                                             combinations.
     features (Fig 5B), but can be computationally involved, since it
     requires computing the feature covariance matrix (Hastie et al,                                           Determining the number of neurons in a network
     2005). If the distribution of features is skewed due to a few extreme                                     The optimal number of hidden layers and hidden units is problem-
     values, log transformations or similar processing steps may be                                            dependent and should be optimized on a validation set. One
     appropriate. Validation and test data need to be normalized consis-                                       common heuristic is to maximize the number of layers and units
     tently with the training data. For example, features of the validation                                    without overfitting the data. More layers and units increase the
     data need to be zero-centred by subtracting the mean computed on                                          number of representable functions and local optima, and empirical
     the training data, not on the validation data.                                                            evidence shows that it makes finding a good local optimum less
                                                                                                               sensitive to weight initialization (Dauphin et al, 2014).

     Model building
                                                                                                               Model training
     Choice of model architecture
     After preparing the data, design choices about the model architec-                                        The goal of model training is to find parameters w that minimize an
     tures need to be made. The default architecture is a feedforward                                          objective function L(w), which measures the fit between the predic-
     neural network with fully connected hidden layers, which is an                                            tions the model parameterized by w and the actual observations.


10       Molecular Systems Biology 12: 878 | 2016                                                                                                                                                            ª 2016 The Authors
Christof Angermueller et al   Deep learning for computational biology                                               Molecular Systems Biology




The most common objective functions are the cross-entropy for clas-      point consistently, and therefore speed up the convergence. The
sification and mean-squared error for regression. Minimizing L(w)        momentum rate v can be set between [0, 1], and a typical value
is challenging since it is high-dimensional and non-convex (Fig 5C);     is 0.9. Nesterov momentum (Nesterov, 1983, 2013) is a special
see also Box 1 and Fig 2.                                                form of the same concept, which sometimes provides additional
                                                                         advantages.
Stochastic gradient descent
Stochastic gradient descent is widely used to train deep models.         Per-parameter adaptive learning rate methods
Starting from an initial set of parameters w0, the gradient dw of L      To reduce the sensitivity to the specific choice of the learning rate,
with respect to w is computed for a random batch of only few, for        adaptive learning rate methods, such as RMSprop, Adagrad
example 128, training samples. dw points to the direction of steepest    (Srivastava et al, 2014) and Adam (Kingma & Ba, 2014), have been
descent, towards which w is updated with step size eta, the learning     developed in order to appropriately adapt the learning rate per
rate (Fig 1C). At each step, the parameters are updated into the         parameter during training. The most recent method, Adam, combi-
direction of steepest descent until a minimum is reached, analo-         nes the strengths of previous methods RMSprop and Adagrad and is
gously to a ball running down a hill to a valley (Bengio, 2012). The     generally recommended for many applications.
training performance strongly depends on parameter initialization,
learning rate and batch size.                                            Batch normalization
                                                                         Batch normalization (Ioffe & Szegedy, 2015) is a recently described
Parameter initialization                                                 approach to reduce the dependency of training to the parameter
In general, model parameters should be initialized randomly to           initialization, speed up training and reduce overfitting. It is easy to
avoid local optima determined by a fixed initialization. Starting        implement, has marginal additional compute costs and has hence
points for model parameters can be sampled independently from a          become common practice. Batch normalization zero centres and
normal distribution with small variance, or more commonly from a         normalizes data not only at the input layer, but also at hidden layers
normal distribution with its variance scaled inversely by the number     before the activation function. This approach allows using higher
of hidden units in the input layer (Glorot & Bengio, 2010; He et al,     learning rates and hence also accelerates training.
2015).
                                                                         Analysing the learning curve
Learning rate and batch size                                             To validate the learning process, the loss should be monitored as a
The learning rate and batch size of stochastic gradient descent need     function of the number of training epochs, that is the number of
to be chosen with care, since they can strongly impact training          times the full training set has been traversed (Fig 5D). If the learn-
speed and model performance. Different learning rates are usually        ing curve decreases slowly, the learning rate may be too small and
explored on a logarithmic scale such as 0.1, 0.01 or 0.001, with 0.01    should be increased. If the loss decreases steeply at the beginning
as the recommended default value (Bengio, 2012). A batch size of         but saturates quickly, the learning rate may be too high. Extreme
128 training samples is suitable for most applications. The batch        learning rates can result in an increasing or fluctuating learning
size can be increased to speed up training or decreased to reduce        curve (Bengio, 2012).
memory usage, which can be important for training complex models
on memory-limited GPUs. The optimum learning rate and batch size         Monitoring training and validation performance
are connected, with larger batch sizes typically requiring smaller       In parallel with the training loss, it is recommended to monitor the
learning rates.                                                          target performance such as the accuracy for both the training and
                                                                         validation set during training (Fig 5E). A low or decreasing valida-
Learning rate decay                                                      tion performance relative to the training performance indicates over-
The learning rate can be gradually reduced during training, which is     fitting (Bengio, 2012).
based on the idea that larger steps may be helpful in early training
stages in order to overcome possible local optima, whereas smaller
step sizes allow exploring narrow parameter regions of the loss          Avoiding overfitting
function in advanced stages of training. Common approaches
include to linearly reduce the learning rate by a constant factor such   Deep neural networks are notoriously difficult to train, and overfit-
as 0.5 after the validation loss stops improving, or exponentially       ting to data is a major challenge, since they are nonlinear and have
after every training iteration or epoch (Bengio, 2012; Gawehn et al,     many parameters. Overfitting results from a too complex model
2016).                                                                   relative to the size of the training set, and can thus be reduced by
                                                                         decreasing the model complexity, for example the number of hidden
Momentum                                                                 layers and units, or by increasing the size of the training set, for
Vanilla stochastic gradient descent can be extended by “momen-           example via data augmentation. The following training guidelines
tum”, which usually improves training (Sutskever et al, 2013).           can help to avoid overfitting.
Instead of updating the current parameter vector wt at time t by the        Dropout (Srivastava et al, 2014) is the most common regulariza-
gradient vector dwt+1 directly, a fraction of the previous update is     tion technique and often one of the key ingredients to train deep
added to the current one. With momentum rate v, weights are              models. Here, the activation of some neurons is randomly set to
updated by a momentum vector mt+1 = m  mt - 2 dWt+1. This               zero (“dropped out”) during training in each forward pass, which
approach can help to take larger steps in directions where gradients     intuitively results in an ensemble of different networks whose


ª 2016 The Authors                                                                                      Molecular Systems Biology 12: 878 | 2016   11
 Molecular Systems Biology                                                      Deep learning for computational biology           Christof Angermueller et al




 predictions are averaged (Fig 5E). The dropout rate corresponds to             validation set are chosen. Frameworks such as Spearmint (Snoek
 the probability that a neuron is dropped out, where 0.5 is a sensible          et al, 2012), Hyperopt (Bergstra & Cox, 2013) or SMAC (Hutter
 default value. In addition to dropping out hidden units, input units           et al, 2011) allow to automatically explore the hyper-parameter
 can be dropped, however usually at a lower rate. Dropout is often              space using Bayesian optimization. However, although conceptu-
 combined with regularizing the magnitude or parameter values by                ally more powerful, they are at present more difficult to apply
 the L2 norm, and less commonly the L1 norm.                                    and parallelize than random sampling.
     Another popular regularization method is “early stopping”. Here,
 training is stopped as soon as the validation performance starts to
 saturate or deteriorate, and the parameters with the best perfor-              Training on GPUs
 mance on the validation set chosen.
     Layerwise pre-training (Bengio et al, 2007; Salakhutdinov &                Training neural networks is more time-consuming compared to
 Hinton, 2012) should be considered if the model overfits despite the           shallow models and can take hours, days or even weeks, depending
 mentioned regularization techniques. Instead of training the entire            on the size of training set and model architecture. Training on GPUs
 network at once, layers are first pre-trained unsupervised using               can considerably reduce the training time (commonly by tenfold or
 autoencoders or restricted Boltzmann machines. Afterwards, the                 more) and is therefore crucial for evaluating multiple models effi-
 entire network is fine-tuned using the actual supervised learning              ciently. The reason for this speedup is that learning deep networks
 objective.                                                                     requires large numbers of matrix multiplications, which can be
                                                                                parallelized efficiently on GPUs. All state-of-the-art deep learning
                                                                                frameworks provide support to train models on either CPUs or GPUs
 Hyper-parameter optimization                                                   without requiring any knowledge about GPU programming. On
                                                                                desktop machines, the local GPU card can often be used if the
 Table 2 summarizes recommendations and starting points for the                 framework supports the specific brand. Alternatively, commercial
 most common hyper-parameters, excluding architecture-dependent                 providers provide GPU cloud compute clusters.
 hyper-parameters such as the size and number of filters of a
 CNN. Since the best hyper-parameter configuration is data- and
 application-dependent, models with different configurations                    Pitfalls
 should be trained and their performance be evaluated on a valida-
 tion set. As the number of configurations grows exponentially                  No single method is universally applicable, and the choice of
 with the number of hyper-parameters, trying all of them is impos-              whether and how to use deep learning approaches will be problem-
 sible in practice (Bengio, 2012). It is therefore recommended to               specific. Conventional analysis approaches will remain valid and
 optimize the most important hyper-parameters such as the learn-                have advantages when data are scarce or if the aim is to assess
 ing rate, batch size or length of convolutional filters indepen-               statistical significance, which is currently difficult using deep learn-
 dently via line search, which is exploring different values while              ing methods. Another limitation of deep learning is the increased
 keeping all other hyper-parameters constant. The refined hyper-                training complexity, which applies both to model design and the
 parameter space can then be further explored by random                         required compute environment.
 sampling, and settings with the best performance on the

                                                                                Conclusion
     Table 2. Central parameters of a neural network and recommended
     settings.                                                                  Deep learning methods are a powerful complement to classical
     Name                            Range                  Default value       machine learning tools and other analysis strategies. Already, these
                                                                                approaches have found use in a number of applications in computa-
     Learning rate                   0.1, 0.01, 0.001,      0.01
                                     0.0001                                     tional biology, including regulatory genomics and image analysis.
                                                                                The first publicly available software frameworks have helped to
     Batch size                      64, 128, 256           128
                                                                                reduce the overhead of model development and provided a rich,
     Momentum rate                   0.8, 0.9, 0.95         0.9                 accessible toolbox to practitioners. We expect that continued
     Weight initialization           Normal, Uniform,       Glorot uniform      improvement of software infrastructure will make deep learning
                                     Glorot uniform                             applicable to a growing range of biological problems.
     Per-parameter adaptive          RMSprop, Adagrad,      Adam
     learning rate methods           Adadelta, Adam                             Acknowledgements
     Batch normalization             Yes, no                Yes                 OS and CA were funded by the European Molecular Biology Laboratory. TP was
     Learning rate decay             None, linear,          Linear (rate 0.5)   supported by the European Regional Development Fund through the BioMedIT
                                     exponential                                project, and Estonian Research Council (IUT34-4). LP was supported by the
                                                                                Wellcome Trust and Estonian Research Council (IUT34-4). OS was supported
     Activation function             Sigmoid, Tanh, ReLU,   ReLU
                                     Softmax                                    by the European Research Council (agreement N635290).

     Dropout rate                    0.1, 0.25, 0.5, 0.75   0.5
                                                                                Conflict of interest
     L1, L2 regularization           0, 0.01, 0.001
                                                                                The authors declare that they have no conflict of interest.



12      Molecular Systems Biology 12: 878 | 2016                                                                                              ª 2016 The Authors
Christof Angermueller et al         Deep learning for computational biology                                                        Molecular Systems Biology




References                                                                        Ciresan D, Giusti A, Gambardella LM, Schmidhuber J (2012) Deep neural
                                                                                     networks segment neuronal membranes in electron microscopy images. In
Abadi M, Agarwal A, Barham P, Brevdo E, Chen Z, Citro C, Corrado GS,                 Advances in neural information processing systems, pp 2843 – 2851.
   Davis A, Dean J, Devin M, Ghemawat S, Goodfellow I, Harp A, Irving G,             Cambridge: MIT Press
   Isard M, Jia Y, Josofowicz R, Kaiser L, Kudlur M, Levenberg J et al (2016)     Ciresan DC, Giusti A, Gambardella LM, Schmidhuber J (2013) Mitosis detection
   TensorFlow: large-scale machine learning on heterogeneous distributed             in breast cancer histology images with deep neural networks. In Medical
   systems. arXiv:1603.04467                                                         Image Computing and Computer-Assisted Intervention–MICCAI 2013, pp
Agathocleous M, Christodoulou G, Promponas V, Christodoulou C, Vassiliades           411 – 418. Berlin Heidelberg: Springer
   V, Antoniou A (2010) Protein secondary structure prediction with               Collobert R, Kavukcuoglu K, Farabet C (2011) Torch7: a matlab-like
   bidirectional recurrent neural nets: can weight updating for each residue         environment for machine learning. In BigLearn, NIPS Workshop
   enhance performance? In Artificial Intelligence Applications and               Dahl GE, Jaitly N, Salakhutdinov R (2014) Multi-task neural networks for
   Innovations, Papadopoulos H, Andreou AS, Bramer M (eds), Vol. 339, pp             QSAR predictions. arXiv:1406.1231
   128 – 137. Berlin Heidelberg: Springer                                         Dauphin YN, Pascanu R, Gulcehre C, Cho K, Ganguli S, Bengio Y (2014)
Alain G, Bengio Y, Rifai S (2012) Regularized auto-encoders estimate local           Identifying and attacking the saddle point problem in high-dimensional
   statistics. In Proc. CoRR, pp 1 – 17                                              non-convex optimization. In Advances in neural information processing
Albert FW, Treusch S, Shockley AH, Bloom JS, Kruglyak L (2014) Genetics of           systems, pp 2933 – 2941. Cambridge: MIT Press
   single-cell protein abundance variation in large yeast populations. Nature     Deng L (2014) Deep learning: methods and applications. Found Trends® Signal
   506: 494 – 497                                                                    Process 7: 197 – 387
Alipanahi B, Delong A, Weirauch MT, Frey BJ (2015) Predicting the sequence        Deng L, Togneri R (2015) Deep dynamic models for learning hidden
   specificities of DNA- and RNA-binding proteins by deep learning. Nat              representations of speech features. In Speech and audio processing for
   Biotechnol 33: 831 – 838                                                          coding, enhancement and recognition, Ogunfunmi T, Togneri R, Narasimha
Angermueller C, Lee H, Reik W, Stegle O (2016) Accurate prediction of single-        M (eds), pp 153 – 195. New York: Springer
   cell DNA methylation states using deep learning. bioRxiv. doi: 10.1101/        Donahue J, Jia Y, Vinyals O, Hoffman J, Zhang N, Tzeng E, Darrell T (2013)
   055715                                                                            Decaf: a deep convolutional activation feature for generic visual
Asgari E, Mofrad MRK (2015) ProtVec: a continuous distributed representation         recognition. arXiv:1310.1531
   of biological sequences. PLoS ONE 10: e0141287                                 Eduati F, Mangravite LM, Wang T, Tang H, Bare JC, Huang R, Norman T,
Bach S, Binder A, Montavon G, Klauschen F, Muller KR, Samek W (2015) On              Kellen M, Menden MP, Yang J, Zhan X, Zhong R, Xiao G, Xia M, Abdo N,
   pixel-wise explanations for non-linear classifier decisions by layer-wise         Kosyk O, Collaboration N-N-UDT, Friend S, Dearry A, Simeonov A et al
   relevance propagation. PLoS ONE 10: e0130140                                      (2015) Prediction of human population responses to toxic compounds by
Bahdanau D, Cho K, Bengio Y (2014) Neural machine translation by jointly             a collaborative competition. Nat Biotechnol 33: 933 – 940
   learning to align and translate. arXiv:1409.0473                               Eickholt J, Cheng J (2012) Predicting protein residue-residue contacts using
Bastien F, Lamblin P, Pascanu R, Bergstra J, Goodfellow I, Bergeron A,               deep networks and boosting. Bioinformatics 28: 3066 – 3072
   Bouchard N, Warde-Farley D, Bengio Y (2012) Theano: new features and           Eickholt J, Cheng J (2013) DNdisorder: predicting protein disorder using
   speed improvements. arXiv:1211.5590                                               boosting and deep networks. BMC Bioinformatics 14: 88
Battle A, Khan Z, Wang SH, Mitrano A, Ford MJ, Pritchard JK, Gilad Y (2015)       Fakoor R, Ladhak F, Nazi A, Huber M (2013) Using deep learning to enhance
   Genomic variation. Impact of regulatory variation from RNA to protein.            cancer diagnosis and classification. In Proceedings of the ICML Workshop
   Science 347: 664 – 667                                                            on the Role of Machine Learning in Transforming Healthcare, Atlanta, GA:
Bell JT, Pai AA, Pickrell JK, Gaffney DJ, Pique-Regi R, Degner JF, Gilad Y,          JMLR, W&CP
   Pritchard JK (2011) DNA methylation patterns associate with genetic and        Farley B, Clark W (1954) Simulation of self-organizing systems by digital
   gene expression variation in HapMap cell lines. Genome Biol 12: R10               computer. Trans IRE Profess Group Inf Theory 4: 76 – 84
Bengio Y, Lamblin P, Popovici D, Larochelle H (2007) Greedy layer-wise            Ferrari A, Lombardi S, Signoroni A (2015) Bacterial colony counting by
   training of deep networks. In Advances in neural information processing           Convolutional Neural Networks. In Engineering in Medicine and Biology
   systems, Schölkopf B, Platt B, Hofmann T (eds), Vol. 19, pp 153 . Cambridge:      Society (EMBC), 2015 37th Annual International Conference of the IEEE, pp
   MIT Press                                                                         7458 – 7461. New York: IEEE
Bengio Y (2012) Practical recommendations for gradient-based training of          Gawehn E, Hiss JA, Schneider G (2016) Deep learning in drug discovery. Mol
   deep architectures. In Neural networks: tricks of the trade, Montavon G,          Informatics 35: 3 – 14
   Orr G, Müller K-R (eds), pp 437 – 478. Berlin Heidelberg: Springer             Gibbs JR, van der Brug MP, Hernandez DG, Traynor BJ, Nalls MA, Lai S-L,
Bengio Y, Courville A, Vincent P (2013) Representation learning: a review and        Arepalli S, Dillman A, Rafferty IP, Troncoso J (2010) Abundant quantitative
   new perspectives. Pattern Anal Mach Intell IEEE Trans 35: 1798 – 1828             trait loci exist for DNA methylation and gene expression in human brain.
Bergstra J, Cox DD (2013) Hyperparameter optimization and boosting for               PLoS Genet 6: e1000952
   classifying facial expressions: how good can a “Null” model be?                Girshick R, Donahue J, Darrell T, Malik J (2014) Rich feature hierarchies for
   arXiv:1306.3476                                                                   accurate object detection and semantic segmentation. In Proceedings of
Che Z, Purushotham S, Khemani R, Liu Y (2015) Distilling knowledge from              the IEEE conference on computer vision and pattern recognition, pp
   deep networks with applications to healthcare domain. arXiv:1512.03542            580 – 587. New York: IEEE
Cheng C, Yan KK, Yip KY, Rozowsky J, Alexander R, Shou C, Gerstein M (2011)       Glorot X, Bengio Y (2010) Understanding the difficulty of training
   A statistical framework for modeling gene expression using chromatin              deep feedforward neural networks. In International Conference on
   features and application to modENCODE datasets. Genome Biol 12:                   Artificial Intelligence and Statistics, pp 249 – 256. JMLR Conference
   R15                                                                               Proceedings



ª 2016 The Authors                                                                                                    Molecular Systems Biology 12: 878 | 2016     13
     Molecular Systems Biology                                                         Deep learning for computational biology            Christof Angermueller et al




     Glorot X, Bordes A, Bengio Y (2011) Deep sparse rectifier neural networks. In     Kell DB (2005) Metabolomics, machine learning and modelling: towards
        International Conference on Artificial Intelligence and Statistics, pp            an understanding of the language of cells. Biochem Soc Trans 33:
        315 – 323. JMLR Conference Proceedings                                            520 – 524
     Goodfellow I, Bengio Y, Courville A (2016) Deep learning. Cambridge: MIT          Kelley DR, Snoek J, Rinn J (2016) Basset: learning the regulatory code of the
        Press in preparation                                                              accessible genome with deep convolutional neural networks. Genome Res
     Graves A, Mohamed A-R, Hinton G (2013) Speech recognition with deep                  doi:10.1101/gr.200535.115
        recurrent neural networks. In 2013 IEEE International Conference on            Kingma DP, Welling M (2013) Auto-encoding variational bayes.
        Acoustics, Speech and Signal Processing (ICASSP), pp 6645 – 6649. New York:       arXiv:1312.6114
        IEEE                                                                           Kingma D, Ba J (2014) Adam: a method for stochastic optimization.
     Grubert F, Zaugg JB, Kasowski M, Ursu O, Spacek DV, Martin AR, Greenside P,          arXiv:1412.6980
        Srivas R, Phanstiel DH, Pekowska A, Heidari N, Euskirchen G, Huber W,          Koh PW, Pierson E, Kundaje A (2016) Denoising genome-wide histone
        Pritchard JK, Bustamante CD, Steinmetz LM, Kundaje A, Snyder M (2015)             ChIP-seq with convolutional neural networks. bioRxiv doi:10.1101/052118
        Genetic control of chromatin states in humans involves local and distal        Kraus OZ, Ba LJ, Frey B (2015) Classifying and segmenting microscopy images
        chromosomal interactions. Cell 162: 1051 – 1065                                   using convolutional multiple instance learning. arXiv:1511.05286v1
     Hastie T, Tibshirani R, Friedman J, Franklin J (2005) The elements of             Krizhevsky A, Sutskever I, Hinton GE (2012) Imagenet classification with deep
        statistical learning: data mining, inference and prediction. Math Intell 27:      convolutional neural networks. In Advances in neural information
        83 – 85                                                                           processing systems, pp 1097 – 1105. Cambridge: MIT Press
     He K, Zhang X, Ren S, Sun J (2015) Deep residual learning for image               LeCun Y, Boser B, Denker JS, Henderson D, Howard RE, Hubbard W, Jackel LD
        recognition. arXiv:1512.03385                                                     (1989) Backpropagation applied to handwritten zip code recognition.
     Hinton GE, Salakhutdinov RR (2006) Reducing the dimensionality of data               Neural Comput 1: 541 – 551
        with neural networks. Science 313: 504 – 507                                   LeCun Y, Bengio Y, Hinton G (2015) Deep learning. Nature 521: 436 – 444
     Hinton GE, Osindero S, Teh Y-W (2006) A fast learning algorithm for deep          Lee B, Lee T, Na B, Yoon S (2015) DNA-level splice junction prediction using
        belief nets. Neural Comput 18: 1527 – 1554                                        deep recurrent neural networks. arXiv:1512.05135
     Hinton GE (2012) A practical guide to training restricted Boltzmann               Leung MKK, Xiong HY, Lee LJ, Frey BJ (2014) Deep learning of the tissue-
        machines. In Neural networks: tricks of the trade, Montavon G, Orr G,             regulated splicing code. Bioinformatics 30: i121 – i129
        Müller K-R (eds), pp 599 – 619. Heidelberg Berlin: Springer                    Leung MKK, Delong A, Alipanahi B, Frey BJ (2016) Machine learning in
     Hinton G, Deng L, Yu D, Dahl GE, Mohamed A-R, Jaitly N, Senior A, Vanhoucke          genomic medicine: a review of computational problems and data sets. In
        V, Nguyen P, Sainath TN (2012) Deep neural networks for acoustic                  Proceedings of the IEEE, Vol. 104, pp 176 – 197. New York: IEEE
        modeling in speech recognition: the shared views of four research groups.      Li SZ (2009) Markov random field modeling in image analysis. Berlin
        Signal Process Mag IEEE 29: 82 – 97                                               Heidelberg: Springer Science & Business Media
     Hubel D, Wiesel T (1963) Shape and arrangement of columns in cat’s striate        Li J, Ching T, Huang S, Garmire LX (2015) Using epigenomics data to predict
        cortex. J Physiol 165: 559                                                        gene expression in lung cancer. BMC Bioinformatics 16(Suppl. 5): S10
     Hubel DH, Wiesel TN (1970) The period of susceptibility to the physiological      Libbrecht MW, Noble WS (2015) Machine learning applications in genetics
        effects of unilateral eye closure in kittens. J Physiol 206: 419                  and genomics. Nat Rev Genet 16: 321 – 332
     Hutter F, Hoos HH, Leyton-Brown K (2011) Sequential model-based                   Lipton ZC (2015) A critical review of recurrent neural networks for sequence
        optimization for general algorithm configuration. In Learning and                 learning. arXiv:1506.00019
        intelligent optimization, Coello Coello CA (ed.), Vol. 6683, pp 507 – 523.     Lipton ZC, Kale DC, Elkan C, Wetzell R (2015) Learning to diagnose with LSTM
        Heidelberg Berlin: Springer                                                       recurrent neural networks. arXiv:1511.03677
     Ioffe S, Szegedy C (2015) Batch normalization: accelerating deep network          Lyons J, Dehzangi A, Heffernan R, Sharma A, Paliwal K, Sattar A, Zhou Y, Yang
        training by reducing internal covariate shift. arXiv:1502.03167                   Y (2014) Predicting backbone Ca angles and dihedrals from protein
     Jain V, Murray JF, Roth F, Turaga S, Zhigulin V, Briggman KL, Helmstaedter           sequences by stacked sparse auto-encoder deep neural network. J Comput
        MN, Denk W, Seung HS (2007) Supervised learning of image restoration              Chem 35: 2040 – 2046
        with convolutional networks. In 2007 IEEE 11th International Conference        Mamoshina P, Vieira A, Putin E, Zhavoronkov A (2016) Applications of deep
        on Computer Vision, pp 1 – 8. New York: IEEE                                      learning in biomedicine. Mol Pharm 13: 1445 – 1454
     Jarrett K, Kavukcuoglu K, Ranzato M, LeCun Y (2009) What is the                   Märtens K, Hallin J, Warringer J, Liti G, Parts L (2016) Predicting quantitative
        best multi-stage architecture for object recognition? In 2009 IEEE 12th           traits from genome and phenome with near perfect accuracy. Nat
        International Conference on Computer Vision, pp 2146 – 2153. New York:            Commun 7: 11512
        IEEE                                                                           McCulloch WS, Pitts W (1943) A logical calculus of the ideas immanent in
     Jia Y, Shelhamer E, Donahue J, Karayev S, Long J, Girshick R, Guadarrama S,          nervous activity. Bull Math Biophys 5: 115 – 133
        Darrell T (2014) Caffe: convolutional architecture for fast feature            Menden MP, Iorio F, Garnett M, McDermott U, Benes CH, Ballester PJ, Saez-
        embedding. In Proceedings of the ACM International Conference on                  Rodriguez J (2013) Machine learning prediction of cancer cell sensitivity to
        Multimedia, pp 675 – 678. New York: ACM                                           drugs based on genomic and chemical properties. PLoS ONE 8: e61318
     Kang HM, Ye C, Eskin E (2008) Accurate discovery of expression quantitative       Michalski RS, Carbonell JG, Mitchell TM (2013) Machine learning: an artificial
        trait loci under confounding from spurious and genuine regulatory                 intelligence approach. Berlin Heidelberg: Springer Science & Business
        hotspots. Genetics 180: 1909 – 1925                                               Media
     Karlic R, Chung HR, Lasserre J, Vlahovicek K, Vingron M (2010) Histone            Montgomery SB, Sammeth M, Gutierrez-Arcelus M, Lach RP, Ingle C, Nisbett
        modification levels are predictive for gene expression. Proc Natl Acad Sci        J, Guigo R, Dermitzakis ET (2010) Transcriptome genetics using second
        USA 107: 2926 – 2931                                                              generation sequencing in a Caucasian population. Nature 464: 773 – 777



14       Molecular Systems Biology 12: 878 | 2016                                                                                                    ª 2016 The Authors
Christof Angermueller et al         Deep learning for computational biology                                                          Molecular Systems Biology




Murphy KP (2012) Machine learning: a probabilistic perspective. Cambridge: MIT    Sønderby SK, Winther O (2014) Protein secondary structure prediction with
   Press                                                                             long short term memory networks. arXiv:1412.7828
Nesterov Y (1983) A method of solving a convex programming problem with           Spencer M, Eickholt J, Cheng J (2015) A deep learning network approach to
   convergence rate O (1/k2). Soviet Math Doklady 27: 372 – 376                      ab initio protein secondary structure prediction. IEEE/ACM Trans Comput
Nesterov Y (2013) Introductory lectures on convex optimization: a basic course,      Biol Bioinformatics 12: 103 – 112
   Vol. 87, Berlin Heidelberg: Springer Science & Business Media                  Springenberg JT, Dosovitskiy A, Brox T, Riedmiller M (2014) Striving for
Ning F, Delhomme D, LeCun Y, Piano F, Bottou L, Barbano PE (2005) Toward             simplicity: the all convolutional net. arXiv:1412.6806
   automatic phenotyping of developing embryos from videos. Image Process         Srivastava N, Hinton G, Krizhevsky A, Sutskever I, Salakhutdinov R (2014)
   IEEE Trans 14: 1360 – 1371                                                        Dropout: a simple way to prevent neural networks from overfitting. J Mac
Park Y, Kellis M (2015) Deep learning for regulatory genomics. Nat Biotechnol        Learn Res 15: 1929 – 1958
   33: 825 – 826                                                                  Stegle O, Parts L, Durbin R, Winn J (2010) A Bayesian framework to account
Pärnamaa T, Parts L (2016) Accurate classification of protein subcellular            for complex non-genetic factors in gene expression levels greatly increases
   localization from high throughput microscopy images using deep learning.          power in eQTL studies. PLoS Comput Biol 6: e1000770
   bioRxiv doi:10.1101/050757                                                     Stormo GD, Schneider TD, Gold L, Ehrenfeucht A (1982) Use of the
Parts L, Stegle O, Winn J, Durbin R (2011) Joint genetic analysis of                 ‘Perceptron’ algorithm to distinguish translational initiation sites in E. coli.
   gene expression data with inferred cellular phenotypes. PLoS Genet 7:             Nucleic Acids Res 10: 2997 – 3011
   e1001276                                                                       Sutskever I (2013) Training recurrent neural networks. PhD Thesis, Graduate
Parts L, Liu YC, Tekkedil MM, Steinmetz LM, Caudy AA, Fraser AG, Boone C,            Department of Computer Science, University of Toronto, Toronto, Canada
   Andrews BJ, Rosebrock AP (2014) Heritability and genetic basis of protein      Sutskever I, Martens J, Dahl G, Hinton G (2013) On the importance of
   level variation in an outbred population. Genome Res 24: 1363 – 1370              initialization and momentum in deep learning. In Proceedings of the 30th
Pickrell JK, Marioni JC, Pai AA, Degner JF, Engelhardt BE, Nkadori E, Veyrieras      International Conference on Machine Learning (ICML-13), pp 1139 – 1147.
   JB, Stephens M, Gilad Y, Pritchard JK (2010) Understanding mechanisms             JMLR Conference Proceedings
   underlying human gene expression variation with RNA sequencing. Nature         Sutskever I, Vinyals O, Le QV (2014) Sequence to sequence learning with
   464: 768 – 772                                                                    neural networks. In Advances in neural information processing systems, pp
Rakitsch B, Stegle O (2016) Modelling local gene networks increases power to         3104 – 3112. Cambridge: MIT Press
   detect trans-acting genetic effects on gene expression. Genome Biol 17: 33     Swan AL, Mobasheri A, Allaway D, Liddell S, Bacardit J (2013) Application of
Rampasek L, Goldenberg A (2016) TensorFlow: biology’s gateway to deep                machine learning to proteomics data: classification and biomarker
   learning? Cell Syst 2: 12 – 14                                                    identification in postgenomics biology. OMICS 17: 595 – 610
Razavian A, Azizpour H, Sullivan J, Carlsson S (2014) CNN features off-the-       Szegedy C, Liu W, Jia Y, Sermanet P, Reed S, Anguelov D, Erhan D, Vanhoucke
   shelf: an astounding baseline for recognition. In Proceedings of the IEEE         V, Rabinovich A (2015a) Going deeper with convolutions. In Proceedings of
   Conference on Computer Vision and Pattern Recognition Workshops, pp               the IEEE Conference on Computer Vision and Pattern Recognition, pp 1 – 9.
   806 – 813. New York: IEEE                                                         New York: IEEE
Ronneberger O, Fischer P, Brox T (2015) U-Net: convolutional networks for         Szegedy C, Vanhoucke V, Ioffe S, Shlens J, Wojna Z (2015b) Rethinking
   biomedical image segmentation. In Medical Image Computing and                     the inception architecture for computer vision. arXiv:1512.00567
   Computer-Assisted Intervention–MICCAI 2015, pp 234 – 241. Heidelberg           Team TTD, Al-Rfou R, Alain G, Almahairi A, Angermueller C, Bahdanau D,
   Berlin: Springer                                                                  Ballas N, Bastien F, Bayer J, Belikov A (2016) Theano: a python
Rosenblatt F (1958) The perceptron: a probabilistic model for information            framework for fast computation of mathematical expressions.
   storage and organization in the brain. Psychol Rev 65: 386                        arXiv:1605.02688
Rumelhart DE, Hinton GE, Williams RJ (1988) Learning representations by           Vincent P, Larochelle H, Lajoie I, Bengio Y, Manzagol P-A (2010) Stacked
   back-propagating errors. Cogn Model 5: 1                                          denoising autoencoders: learning useful representations in a deep network
Russakovsky O, Deng J, Su H, Krause J, Satheesh S, Ma S, Huang Z, Karpathy           with a local denoising criterion. J Mac Learn Res 11: 3371 – 3408
   A, Khosla A, Bernstein M (2015) Imagenet large scale visual recognition        Vinyals O, Toshev A, Bengio S, Erhan D (2015) Show and tell: a neural image
   challenge. Int J Comput Vis 115: 211 – 252                                        caption generator. In Proceedings of the IEEE Conference on Computer
Salakhutdinov R, Larochelle H (2010) Efficient learning of deep Boltzmann            Vision and Pattern Recognition, pp 3156 – 3164. New York: IEEE
   machines. In International Conference on Artificial Intelligence and           Wang K, Cao K, Hannenhalli S (2015) Chromatin and genomic determinants
   Statistics, pp 693 – 700. JMLR Conference Proceedings                             of alternative splicing. In Proceedings of the 6th ACM Conference on
Salakhutdinov R, Hinton G (2012) An efficient learning procedure for deep            Bioinformatics, Computational Biology and Health Informatics, pp 345 – 354.
   Boltzmann machines. Neural Comput 24: 1967 – 2006                                 New York: ACM
Schmidhuber J (2015) Deep learning in neural networks: an overview. Neural        Waszak SM, Delaneau O, Gschwind AR, Kilpinen H, Raghav SK, Witwicki RM,
   Netw 61: 85 – 117                                                                 Orioli A, Wiederkehr M, Panousis NI, Yurovsky A, Romano-Palumbo L,
Simonyan K, Vedaldi A, Zisserman A (2013) Deep inside convolutional                  Planchon A, Bielser D, Padioleau I, Udin G, Thurnheer S, Hacker D,
   networks: visualising image classification models and saliency maps.              Hernandez N, Reymond A, Deplancke B et al (2015) Population variation
   arXiv:1312.6034                                                                   and genetic control of modular chromatin architecture in humans. Cell
Simonyan K, Zisserman A (2014) Very deep convolutional networks for large-           162: 1039 – 1050
   scale image recognition. arXiv:1409.1556                                       Xie Y, Xing F, Kong X, Su H, Yang L (2015) Beyond classification: structured
Snoek J, Larochelle H, Adams RP (2012) Practical bayesian optimization of            regression for robust cell detection using convolutional neural network. In
   machine learning algorithms. In Advances in neural information processing         Medical Image Computing and Computer-Assisted Intervention–MICCAI
   systems, pp 2951 – 2959. Cambridge: MIT Press                                     2015, pp 358 – 365. Heidelberg Berlin: Springer



ª 2016 The Authors                                                                                                       Molecular Systems Biology 12: 878 | 2016       15
     Molecular Systems Biology                                                         Deep learning for computational biology         Christof Angermueller et al




     Xiong HY, Alipanahi B, Lee LJ, Bretschneider H, Merico D, Yuen RKC, Hua Y,           systems 27, Ghahramani Z, Welling M, Cortes C, Lawrence ND, Weinberger
        Gueroussov S, Najafabadi HS, Hughes TR, Morris Q, Barash Y, Krainer AR,           KQ (eds), pp 3320 – 3328. Cambridge: MIT Press
        Jojic N, Scherer SW, Blencowe BJ, Frey BJ (2015) The human splicing code       Zeiler MD, Fergus R (2014) Visualizing and understanding convolutional
        reveals new insights into the genetic determinants of disease. Science 347:       networks. In Computer vision–ECCV 2014, pp 818 – 833. Heidelberg Berlin:
        1254806                                                                           Springer
     Xiong C, Merity S, Socher R (2016) Dynamic memory networks for visual and         Zhang W, Li R, Zeng T, Sun Q, Kumar S, Ye J, Ji S (2015) Deep model
        textual question answering. arXiv:1603.01417                                      based transfer and multi-task learning for biological image analysis.
     Xu R, Wunsch D II, Frank R (2007) Inference of genetic regulatory networks           In Proceedings of the 21th ACM SIGKDD International Conference
        with recurrent neural network models using particle swarm optimization.           on Knowledge Discovery and Data Mining, pp 1475 – 1484. New York:
        IEEE/ACM Trans Comput Biol Bioinformatics 4: 681 – 692                            ACM
     Xu Y, Mo T, Feng Q, Zhong P, Lai M, Chang EI (2014) Deep learning of feature      Zhou J, Troyanskaya OG (2015) Predicting effects of noncoding variants
        representation with multiple instance learning for medical image analysis.        with deep learning-based sequence model. Nat Methods 12:
        In 2014 IEEE International Conference on Acoustics, Speech, and Signal            931 – 934
        Processing (ICASSP), pp 1626 – 1630. New York: IEEE
     Xu K, Ba J, Kiros R, Cho K, Courville A, Salakhutdinov R, Zemel R, Bengio Y                              License: This is an open access article under the
        (2015) Show, attend and tell: neural image caption generation with visual                             terms of the Creative Commons Attribution 4.0
        attention. arXiv:1502.03044                                                                           License, which permits use, distribution and reproduc-
     Yosinski J, Clune J, Bengio Y, Lipson H (2014) How transferable are features in                          tion in any medium, provided the original work is
        deep neural networks? In Advances in neural information processing                                    properly cited.




16       Molecular Systems Biology 12: 878 | 2016                                                                                                 ª 2016 The Authors
