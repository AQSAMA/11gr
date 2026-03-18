                                                                                                                                                                  This is an open access article published under a Creative Commons Non-Commercial No
                                                                                                                                                                  Derivative Works (CC-BY-NC-ND) Attribution License, which permits copying and
                                                                                                                                                                  redistribution of the article, and creation of adaptations, all for non-commercial purposes.



                                                                                                                                                                                                                                                                      Article

                                                                                                                                                                   Cite This: J. Chem. Inf. Model. 2019, 59, 3370−3388                                    pubs.acs.org/jcim




                                                                                                          Analyzing Learned Molecular Representations for Property
                                                                                                          Prediction
                                                                                                          Kevin Yang,*,† Kyle Swanson,*,† Wengong Jin,† Connor Coley,‡ Philipp Eiden,¶ Hua Gao,§
                                                                                                          Angel Guzman-Perez,§ Timothy Hopper,§ Brian Kelley,∥ Miriam Mathea,¶ Andrew Palmer,¶
                                                                                                          Volker Settels,¶ Tommi Jaakkola,† Klavs Jensen,‡ and Regina Barzilay†
                                                                                                          †
                                                                                                           Computer Science and Artiﬁcial Intelligence Laboratory, MIT, Cambridge, Massachusetts 02139, United States
                                                                                                          ‡
                                                                                                           Department of Chemical Engineering, MIT, Cambridge, Massachusetts 02139, United States
                                                                                                          ¶
                                                                                                            BASF SE, Ludwigshafen 67063, Germany




               Downloaded via 45.128.121.112 on March 16, 2026 at 02:57:20 (UTC).
                                                                                                          §
                                                                                                           Amgen Inc., Cambridge, Massachusetts 02141, United States
                                                                                                          ∥
                                                                                                            Novartis Institutes for BioMedical Research, Cambridge, Massachusetts 02139, United States
                                                                                                              *
                                                                                                              S Supporting Information



                                                                                                              ABSTRACT: Advancements in neural machinery have led to
                                                                                                              a wide range of algorithmic solutions for molecular property
                                                                                                              prediction. Two classes of models in particular have yielded
                                                                                                              promising results: neural networks applied to computed
                                                                                                              molecular ﬁngerprints or expert-crafted descriptors and
                                                                                                              graph convolutional neural networks that construct a learned
                                                                                                              molecular representation by operating on the graph structure
                                                                                                              of the molecule. However, recent literature has yet to clearly determine which of these two methods is superior when
                                                                                                              generalizing to new chemical space. Furthermore, prior research has rarely examined these new models in industry research
                                                                                                              settings in comparison to existing employed models. In this paper, we benchmark models extensively on 19 public and 16
                                                                                                              proprietary industrial data sets spanning a wide variety of chemical end points. In addition, we introduce a graph convolutional




See https://pubs.acs.org/sharingguidelines for options on how to legitimately share published articles.
                                                                                                              model that consistently matches or outperforms models using ﬁxed molecular descriptors as well as previous graph neural
                                                                                                              architectures on both public and proprietary data sets. Our empirical ﬁndings indicate that while approaches based on these
                                                                                                              representations have yet to reach the level of experimental reproducibility, our proposed model nevertheless oﬀers signiﬁcant
                                                                                                              improvements over models currently used in industrial workﬂows.


                                                                                                          ■    INTRODUCTION
                                                                                                          Molecular property prediction, one of the oldest cheminfor-
                                                                                                                                                                                            neural models may overﬁt the training data but still score highly
                                                                                                                                                                                            on the test data. This is particularly true for convolutional
                                                                                                          matics tasks, has received new attention in light of recent                       models that can learn a poor molecular representation by
                                                                                                          advancements in deep neural networks. These architectures                         memorizing the molecular scaﬀolds in the training data and
                                                                                                          either operate over ﬁxed molecular ﬁngerprints common in                          thereby fail to generalize to new ones. Therefore, a meaningful
                                                                                                          traditional QSAR models, or they learn their own task-speciﬁc                     evaluation of property prediction models needs to account
                                                                                                          representations using graph convolutions.1−11 Both approaches                     explicitly for scaﬀold overlap between train and test data in light
                                                                                                          are reported to yield substantial performance gains, raising state-               of generalization requirements.
                                                                                                          of-the-art accuracy in property prediction.                                          In this paper, we aim to answer both of these questions by
                                                                                                             Despite these successes, many questions remain unanswered.                     designing a comprehensive evaluation setup for assessing neural
                                                                                                          The ﬁrst question concerns the comparison between learned                         architectures. We also introduce an algorithm for property
                                                                                                          molecular representations and ﬁngerprints or descriptors.                         prediction that outperforms existing strong baselines across a
                                                                                                          Unfortunately, current published results on this topic do not                     range of data sets. The model has two distinctive features: (1) It
                                                                                                          provide a clear answer. Wu et al.2 demonstrate that convolution-                  operates over a hybrid representation that combines con-
                                                                                                          based models typically outperform ﬁngerprint-based models,                        volutions and descriptors. This design gives it ﬂexibility in
                                                                                                          while experiments reported in Mayr et al.12 report the opposite.                  learning a task speciﬁc encoding, while providing a strong prior
                                                                                                          Part of these discrepancies can be attributed to diﬀerences in                    with ﬁxed descriptors. (2) It learns to construct molecular
                                                                                                          evaluation setup, including the way data sets are constructed.                    encodings by using convolutions centered on bonds instead of
                                                                                                          This leads us to a broader question concerning current                            atoms, thereby avoiding unnecessary loops during the message
                                                                                                          evaluation protocols and their capacity to measure the                            passing phase of the algorithm.
                                                                                                          generalization power of a method when applied to a new
                                                                                                          chemical space, as is common in drug discovery. Unless special                    Received: March 18, 2019
                                                                                                          care is taken to replicate this distributional shift in evaluation,               Published: July 30, 2019

                                                                                                                                        © 2019 American Chemical Society             3370                                                            DOI: 10.1021/acs.jcim.9b00237
                                                                                                                                                                                                                                          J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                        Article

   We extensively evaluate our model and other recently                         The other main line of research is the optimization of the
published neural architectures with over 850 experiments on                  model architecture, whether the model is applied to descriptors
19 publicly available benchmarks from Wu et al.2 and Mayr et                 or ﬁngerprints12,37 or is directly applied to SMILES38 strings12
al.12 and on 16 proprietary data sets from Amgen, Novartis, and              or the underlying graph of the molecule.1−11 Our model belongs
BASF (Badische Anilin und Soda Fabrik). Our goal is to assess                to the last category of models, known as graph convolutional
whether the models’ performance on the public data sets and                  neural networks. In essence, such models learn their own expert
their relative ranking are representative of their ranking on the            feature representations directly from the data, and they have
proprietary data sets. We demonstrate that under a scaﬀold split             been shown to be very ﬂexible and capable of capturing complex
of training and testing data, the relative ranking of the models is          relationships given suﬃcient data.2,4
consistent across the two classes of data sets. We also show that a             In a direction orthogonal to our own improvements, Ishiguro
scaﬀold-based split of the training and testing data is a good               et al.39 also make a strong improvement to graph neural
approximation of the temporal split commonly used in industry                networks. Liu et al.40 also evaluate their model against private
in terms of the relevant metrics. By contrast, a purely random               industry data sets, but we cannot compare against their method
split is a poor approximation to a temporal split, conﬁrming the             directly owing to data set diﬀerences.40
ﬁndings of Sheridan.13 To put the performance of current                        The property prediction models most similar to our own are
models in perspective, we report bounds on experimental error                encapsulated in the Message Passing Neural Network (MPNN)
and show that there is still room for improving deep learning                framework presented in Gilmer et al.4 We build upon this basic
models to match the accuracy and reproducibility of screening                framework by adopting a message-passing paradigm based on
results.                                                                     updating representations of directed bonds rather than atoms.
   Building on the diversity of our benchmark data sets, we                  Additionally, we further improve the model by combining
explore the impact of molecular representation with respect to               computed molecule-level features with the molecular represen-
the data set characteristics. We ﬁnd that a hybrid representation            tation learned by the MPNN.
yields higher performance and generalizes better than either
convolution-based or ﬁngerprint-based models. We also note
that on small data sets (up to 1000 training molecules)
                                                                             ■    METHODS
                                                                             We ﬁrst summarize MPNNs in general using the terminology of
ﬁngerprint models can outperform learned representations,                    Gilmer et al.,4 and then we expand on the characteristics of
which are negatively impacted by data sparsity. Beyond                       Directed MPNN (D-MPNN)19 used in this paper. (D-MPNN is
molecular representation issues, we observe that hyper-                      originally called structure2vec in Dai et al.19 In this paper, we refer
parameter selection plays a crucial role in model performance,               to it as Directed MPNN to show it is a variant of the generic
consistent with prior work. 14 We show that Bayesian                         MPNN architecture.)
optimization yields a robust, automatic solution to this issue.                 Message Passing Neural Networks. An MPNN is a
The addition of ensembling further improves accuracy, again                  model which operates on an undirected graph G with node
consistent with the literature.15                                            (atom) features xv and edge (bond) features evw. MPNNs
   Our experiments show that our model achieves consistently                 operate in two phases: a message passing phase, which transmits
strong out-of-the-box performance and even stronger optimized                information across the molecule to build a neural representation
performance across a wide variety of public and proprietary data             of the molecule, and a readout phase, which uses the ﬁnal
sets. Our model achieves comparable or better performance on                 representation of the molecule to make predictions about the
12 out of 19 public data sets and on all 16 proprietary data sets            properties of interest.
compared to all baseline models. Furthermore, no single                         More speciﬁcally, the message passing phase consists of T
baseline model is clearly superior across the remaining 7 public             steps. On each step t, hidden states hvt and messages mvt
data sets, and the relative performance of the baseline models               associated with each vertex v are updated using message
often varies from data set to data set, whereas our model is                 function Mt and vertex update function Ut according to
consistently strong across data sets. These results indicate that
our model and learned molecular ﬁngerprints, in general, are                     mvt + 1 =     ∑ Mt (hvt , hwt , evw)
applicable and ready to be used as a powerful tool for chemists                              w ∈ N (v)
actively working on drug discovery.
                                                                                 hvt + 1 = Ut(hvt , mvt + 1)

■    BACKGROUND
Since the core element of our model is a graph encoder
                                                                             where N(v) is the set of neighbors of v in graph G, and h0v is some
                                                                             function of the initial atom features xv. The readout phase then
architecture, our work is closely related to previous work on                uses a readout function R to make a property prediction based
graph encoders, such as those for social networks6,16 or for                 on the ﬁnal hidden states according to
chemistry applications.1,7−9,17−24                                               y ̂ = R({hvT |v ∈ G})
  Common approaches to molecular property prediction today
involve the application of well-known models like support vector             The output ŷ may be either a scalar or a vector, depending on
machines25 or random forests26 to expert-engineered descrip-                 whether the MPNN is designed to predict a single property or
tors or molecular ﬁngerprints, such as the Dragon descriptors27              multiple properties (in a multitask setting).
or Morgan (ECFP) ﬁngerprints.28 One direction of advance-                      During training, the network takes molecular graphs as input
ment is the use of domain expertise to improve the base feature              and outputs a prediction for each molecule. A loss function is
representation of molecular descriptors27,29−32 to drive better              computed based on the predicted outputs and the ground truth
performance.12 Additionally, many studies have leveraged                     values, and the gradient of the loss is backpropagated through
explicit 3D atomic coordinates to improve performance                        the readout phase and the message passing phase. The entire
further.2,33−36                                                              model is trained end-to-end.
                                                                      3371                                                         DOI: 10.1021/acs.jcim.9b00237
                                                                                                                        J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                      Article




Figure 1. Illustration of bond-level message passing in our proposed D-MPNN. (a) Messages from the orange directed bonds are used to inform the
update to the hidden state of the red directed bond. By contrast, in a traditional MPNN, messages are passed from atoms to atoms (for example, atoms
1, 3, and 4 to atom 2) rather than from bonds to bonds. (b) Similarly, a message from the green bond informs the update to the hidden state of the
purple directed bond. (c) Illustration of the update function to the hidden representation of the red directed bond from diagram (a).

   Directed MPNN. The main diﬀerence between the Directed                      where Wi ∈ h × hi is a learned matrix, cat(xv , evw) ∈ hi is the
MPNN (D-MPNN)19 and the generic MPNN described above                           concatenation of the atom features xv for atom v and the bond
is the nature of the messages sent during the message passing                  features evw for bond vw, and τ is the ReLU activation function.43
phase. Rather than using messages associated with vertices                        We choose to use relatively simple message passing functions
(atoms), D-MPNN uses messages associated with directed                         Mt and edge update functions Ut. Speciﬁcally, we deﬁne Mt(xv,
edges (bonds). The motivation of this design is to prevent                     xw, htvw) = htvw, and we implement Ut with the same neural
totters,41 that is, to avoid messages being passed along any path              network on every step
of the form v1v2···vn where vi = vi+2 for some i. Such excursions are
likely to introduce noise into the graph representation. Using                        t
                                                                                  Ut(hvw    t+1
                                                                                         , mvw         t
                                                                                               ) = U (hvw    t+1
                                                                                                          , mvw        0
                                                                                                                ) = τ(hvw      t+1
                                                                                                                          + Wmmvw )
Figure 1 as an illustration, in D-MPNN, the message 1 → 2 will
only be propagated to nodes 3 and 4 in the next iteration,
                                                                               where Wm ∈ h × h is a learned matrix with hidden size h. Note
whereas in the original MPNN it will be sent to node 1 as well,
                                                                               that the addition of h0vw on every step provides a skip connection
creating an unnecessary loop in the message passing trajectory.
Compared to the atom based message passing approach, this                      to the original feature vector for that edge.
                                                                                 Finally, we return to an atom representation of the molecule
message passing procedure is more similar to belief propagation
in probabilistic graphical models.42 We refer to Dai et al.19 for              by summing the incoming bond features according to
further discussion about the connection between D-MPNN and
belief propagation.                                                               mv =     ∑ hkvT
                                                                                         k ∈ N (v)
   The D-MPNN works as follows. The D-MPNN operates on
hidden states htvw and messages mtvw instead of on node based                      hv = τ(Wa cat(xv , mv))
hidden states htv and messages mtv. Note that the direction of
messages matters (i.e., htvw and mtvw are distinct from htwv and               where Wa ∈ h × h is a learned matrix.
mtwv). The corresponding message passing update equations are                    Altogether, the D-MPNN message passing phase operates
thus                                                                           according to
    t+1
   mvw  =        ∑            M t (xv , xk , hkvt)                                 0
                                                                                  hvw = τ(Wi cat(xv , evw))
             k ∈{N (v) \ w}
     t+1
    hvw        t
         = Ut(hvw    t+1
                  , mvw )                                                      followed by
                                                                                   t+1
Observe that message mt+1                                                         mvw  =         ∑            hkvt
                          vw does not depend on its reverse
message mtwv from the previous iteration. Prior to the ﬁrst step of                          k ∈{N (v) \ w}

message passing, we initialize edge hidden states with                              t+1      0       t+1
                                                                                   hvw  = τ(hvw + Wmmvw )
    0
   hvw = τ(Wi cat(xv , evw))                                                   for t ∈ {1, . . ., T}, followed by
                                                                        3372                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                      J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                                  Article

      mv =       ∑ hvwT                                                                    that can be computed rapidly in silico using RDKit. The neural
             w ∈ N (v)
                                                                                           network architecture requires that the features are appropriately
                                                                                           scaled to prevent features with large ranges dominating smaller
      hv = τ(Wa cat(xv , mv))                                                              ranged features, as well as preventing issues where features in the
                                                                                           training set are not drawn from the same sample distribution as
   The readout phase of the D-MPNN is the same as the readout
                                                                                           features in the testing set. To prevent these issues, a large sample
phase of a generic MPNN. In our implementation of the readout
                                                                                           of molecules was used to ﬁt cumulative density functions
function R, we ﬁrst sum the atom hidden states to obtain a
                                                                                           (CDFs) to all features. CDFs were used as opposed to simpler
feature vector for the molecule
                                                                                           scaling algorithms mainly because CDFs have the useful
     h = ∑ hv                                                                              property that each value has the same meaning: the percentage
           v∈G                                                                             of the population observed below the raw feature value. Min-
                                                                                           max scaling can be easily biased with outliers, and Z-score scaling
Finally, we generate property predictions ŷ = f(h) where f(·) is a                        assumes a normal distribution which is most often not the case
feed-forward neural network.                                                               for chemical features, especially if they are based on counts.
   Initial Featurization. Our model’s initial atom and bond                                   The CDFs were ﬁt to a sample of 100k compounds from the
features are listed in Tables 1 and 2, respectively. The D-                                Novartis internal catalog using the distributions available in the
                                                                                           scikit-learn package,45 a sample of which can be seen in Figure 2.
Table 1. Atom Featuresa                                                                    One could do a similar normalization using publicly available
       feature                             description                       size          databases such as ZINC46 and PubChem.47 scikit-learn was used
    atom type            type of atom (ex. C, N, O), by atomic number        100
                                                                                           primarily due to the simplicity of ﬁtting and the ﬁnal application.
    # bonds              number of bonds the atom is involved in               6
                                                                                           However, more complicated techniques could be used in the
    formal charge        integer electronic charge assigned to atom            5           future to ﬁt to empirical CDFs, such as ﬁnding the best ﬁt general
    chirality            unspeciﬁed, tetrahedral CW/CCW, or other              4           logistic function, which has been shown to be successful for
    # Hs                 number of bonded hydrogen atoms                       5           other biological data sets.48 No review was taken to remove odd
    hybridization        sp, sp2, sp3, sp3d, or sp3d2                          5           distributions. For example, azides are hazardous and rarely used
    aromaticity          whether this atom is part of an aromatic system       1           outside of a few speciﬁc reactions, as reﬂected in the fr_azide
    atomic mass          mass of the atom, divided by 100                      1           distribution in Figure 2. As such, since the sample data was
a                                                                                          primarily used for chemical screening against biological targets,
 All features are one-hot encodings except for atomic mass, which is a
real number scaled to be on the same order of magnitude.                                   the distribution used here may not accurately reﬂect the
                                                                                           distribution of reagents used for chemical synthesis. For the full
Table 2. Bond Featuresa                                                                    list of calculated features, please refer to the Supporting
                                                                                           Information.
        feature                           description                      size               To incorporate these features, we modify the readout phase of
      bond type                single, double, triple, or aromatic          4              the D-MPNN to apply the feed-forward neural network f to the
      conjugated               whether the bond is conjugated               1              concatenation of the learned molecule feature vector h and the
      in ring                  whether the bond is part of a ring           1              computed global features hf
      stereo                   none, any, E/Z or cis/trans                  6
a
 All features are one-hot encodings.                                                          y ̂ = f (cat(h , hf ))

                                                                                           This is a very general method of incorporating external
MPNN’s initial node features xv are simply the atom features for                           information and can be used with any MPNN and any
that node, while the D-MPNN’s initial edge features evw are the                            computed features or descriptors.
bond features for bond vw. All features are computed using the                                Hyperparameter Optimization. The performance of
open-source package RDKit.44                                                               MPNNs, like most neural networks, can depend greatly on the
   D-MPNN with Features. Next, we discuss further                                          settings of the various model hyperparameters, such as the
extensions and optimizations to improve performance. Although                              hidden size of the neural network layers. Thus, to maximize
an MPNN should ideally be able to extract any information                                  performance, we perform hyperparameter optimization via
about a molecule that might be relevant to predicting a given                              Bayesian Optimization14 using the Hyperopt49 Python package.
property, two limitations may prevent this in practice. First,                             We speciﬁcally optimize our model’s depth (number of
many property prediction data sets are very small, i.e., on the                            message-passing steps), hidden size (size of bond message
order of only hundreds or thousands of molecules. With so little                           vectors), number of feed-forward network layers, and dropout
data, MPNNs are unable to learn to identify and extract all                                probability.
features of a molecule that might be relevant to property                                     Ensembling. A common technique in machine learning for
prediction, and they are susceptible to overﬁtting to artifacts in                         improving model performance is ensembling, where the
the data. Second, most MPNNs use fewer message passing steps                               predictions of multiple independently trained models are
than the diameter of the molecular graph, i.e., T < diam(G),                               combined to produce a more accurate prediction.15 We apply
meaning atoms that are a distance of greater than T bonds apart                            this technique by training several copies of our model, each
will never receive messages about each other. This results in a                            initialized with diﬀerent random weights, and then averaging the
molecular representation that is fundamentally local rather than                           predictions of these models (each with equal weight) to generate
global in nature, meaning the MPNN may struggle to predict                                 an ensemble prediction.
properties that depend heavily on global features.                                            Since prior work did not report performance using
   In order to counter these limitations, we introduce a variant of                        ensembling, all direct comparisons we make to prior work use
the D-MPNN that incorporates 200 global molecular features                                 a single D-MPNN model for a fair comparison. However, we
                                                                                    3373                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                                  J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                   Article




Figure 2. Four example distributions ﬁt to a random sample of 100,000 compounds used for biological screening in Novartis. Note that some
distributions for discrete calculations, such as fr_pyridine, are not ﬁt especially well. This is an active area for improvement.

also report results using an ensemble to illustrate the maximum               Table 3. Descriptions of the Public Data Sets Used in This
possible performance of our model architecture.                               Paper
   Implementation. We implement our model using the
                                                                                  data set       category                  description
PyTorch50 deep learning framework. All code for the D-MPNN
                                                                              QM7, QM8,       quantum       computer-generated quantum
and its variants is available in our GitHub repository.51 Code for             QM9              mechanics     mechanical properties
computing and using the RDKit feature CDFs is available in the                ESOL            physical      water solubility
Descriptastorus package.52 Additionally, a Web demonstration                                    chemistry
of our model’s predictive capability on public data sets is                   FreeSolv        physical      hydration free energy in water
                                                                                                chemistry
available online.53

■
                                                                              Lipophilicity   physical      octanol/water distribution coeﬃcients
                                                                                                chemistry
    EXPERIMENTS                                                               PDBbind         biophysics    protein binding aﬃnity
                                                                              PCBA            biophysics    assorted biological assays
   Data. We test our model on 19 publicly available data sets
                                                                              MUV             biophysics    assorted biological assays
from Wu et al.2 and Mayr et al.12 These data sets range in size               HIV             biophysics    inhibition of HIV replication
from less than 200 molecules to over 450,000 molecules. They                  BACE            biophysics    inhibition of human β-secretase 1
include a wide range of regression and classiﬁcation targets                  BBBP            physiology    ability to penetrate the blood-brain
spanning quantum mechanics, physical chemistry, biophysics,                                                   barrier
and physiology. Detailed descriptions are provided in Table 3.                Tox21           physiology    toxicity
   Summary statistics for all the data sets are provided in Table 4,          ToxCast         physiology    toxicity
and further details on the data sets are available in Wu et al.,2             SIDER           physiology    side eﬀects of drugs
with the exception of the ChEMBL data set which is described in               ClinTox         physiology    toxicity
Mayr et al.12 Additional information on the class balance of the              ChEMBL          physiology    biological assays
classiﬁcation data sets is provided in the Supporting
Information. Although most classiﬁcation data sets are                           It is worth noting that for some data sets, the number of
reasonably balanced, the MUV data set is particularly                         compounds in Table 4 does not precisely match the numbers
unbalanced, with only 0.2% of molecules classiﬁed as positive.                from Wu et al.2 This is because Wu et al.2 included duplicate
This makes our model unstable, leading to the wide variation in               molecules in that count while we count the unique number of
performance on this data set in the subsequent sections.                      molecules. Additionally, we left out one or two molecules which
                                                                       3374                                                   DOI: 10.1021/acs.jcim.9b00237
                                                                                                                   J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                   Article

Table 4. Summary Statistics of the Public Data Sets Used in                  diversity of the validation and test sets. All remaining bins are
This Papera                                                                  placed randomly into the training, validation, and test sets until
                                                                             each set has reached its desired size. As this latter process
                    no. of                     no. of
      data set      tasks     task type      compounds     metric            involves randomly placing scaﬀolds into bins, we are able to
                                                                             generate several diﬀerent scaﬀold splits for evaluation.
    QM7                1        regression      6,830    MAE
                                                                                None of our splits on classiﬁcation data sets are stratiﬁed; we
    QM8               12        regression     21,786    MAE
                                                                             do not enforce class balance. Compared to random splits, the
    QM9               12        regression    133,885    MAE
                                                                             scaﬀold splits have more class imbalance on average but are not
    ESOL               1        regression      1,128    RMSE
                                                                             excessively imbalanced; we analyze this class balance quantita-
    FreeSolv           1        regression        642    RMSE
                                                                             tively in the Additional Data Set Statistics section of the
    Lipophilicity      1        regression      4,200    RMSE
                                                                             Supporting Information.
    PDBbind-F          1        regression      9,880    RMSE
    PDBbind-C          1        regression        168    RMSE
                                                                                Compared to a random split, a scaﬀold split is a more
    PDBbind-R          1        regression      3,040    RMSE
                                                                             challenging and realistic evaluation setting as shown in Figures
    PCBA             128     classiﬁcation    437,929    PRC-AUC
                                                                             11 and 13. This allows us to use a scaﬀold split as a proxy for the
    MUV               17     classiﬁcation     93,087    PRC-AUC
                                                                             chronological split present in real-world property prediction
    HIV                1     classiﬁcation     41,127    ROC-AUC
                                                                             data, where one trains a model on past data to make predictions
    BACE               1     classiﬁcation      1,513    ROC-AUC
                                                                             on future data, although chronological splits are still preferred
    BBBP               1     classiﬁcation      2,039    ROC-AUC
                                                                             when available. However, as chronological information is not
    Tox21             12     classiﬁcation      7,831    ROC-AUC
                                                                             available for most public data sets, we use a scaﬀold-based split
    ToxCast          617     classiﬁcation      8,576    ROC-AUC
                                                                             for all evaluations except for our direct comparison with the
    SIDER             27     classiﬁcation      1,427    ROC-AUC
                                                                             MoleculeNet models from Wu et al.,2 for which we use their
    ClinTox            2     classiﬁcation      1,478    ROC-AUC
                                                                             original data splits.
    ChEMBL          1310     classiﬁcation    456,331    ROC-AUC
                                                                                Baselines. We compare our model to the following baselines:
a
 Note: PDBbind-F, PDBbind-C, and PDBbind-R refer to the full,                    • The best model for each data set from MoleculeNet by
core, and reﬁned PDBbind data sets from Wu et al.2                                  Wu et al.2
                                                                                 • The best model from Mayr et al.,12 a feed-forward neural
                                                                                    network on a concatenation of assorted expert-designed
could not be processed by RDKit.44 However, the impact of                           molecular ﬁngerprints.
removing these molecules is negligible on overall model                          • Random forest on binary Morgan ﬁngerprints.
performance. Furthermore, we have fewer molecules in QM7
                                                                                 • Feed-forward network (FFN) on binary Morgan ﬁnger-
because we used SMILES strings generated by Wu et al.2 from
                                                                                    prints using the same FFN architecture that our D-
the original 3D coordinates in the data set, but the SMILES
                                                                                    MPNN uses during its readout phase.
conversion process failed for ∼300 molecules. For this reason,
we do not directly compare our model’s performance on QM7                        • FFN on count-based Morgan ﬁngerprints.
to the QM7 performance numbers reported by Wu et al.2                            • FFN on RDKit-calculated descriptors.
   Experimental Procedure. Cross-Validation and Hyper-                          The models in MoleculeNet by Wu et al.2 include MPNN,4
parameter Optimization. Since many of the data sets are very                 Weave,3 GraphConv, kernel ridge regression, gradient boost-
small (2000 molecules or fewer), we use a cross-validation                   ing,54 random forest,26 logistic regression,55 directed acyclic
approach to decrease noise in the results both while optimizing              graph models,56 support vector machines,57 Deep Tensor
the hyperparameters and while determining ﬁnal performance                   Neural Networks,10 multitask networks,58 bypass networks,59
numbers. For consistency, we maintain the same approach for all              inﬂuence relevance voting,60 and/or ANI-1,61 depending on the
of our data sets. Speciﬁcally, for each data set, we use 20                  data set. Full details can be found in Wu et al.2 For the feed-
iterations of Bayesian optimization on 10 randomly seeded                    forward network model from Mayr et al.,12 we modiﬁed the
80:10:10 data splits to determine the best hyperparameters,                  authors’ original code with their guidance in order to run their
selecting hyperparameters based on validation set performance.               code on all of the data sets, not just on the ChEMBL data set
We then evaluate the model by retraining using the optimal                   they experimented with. We tuned learning rates and hidden
hyperparameters and checking performance on the test set. Due                dimensions in addition to the extensive hyperparameter search
to computational cost, we only use 3 splits for HIV, QM9, MUV,               already present in their code.
PCBA, and ChEMBL. When we run the best model from Mayr
et al.12 for comparative purposes, we optimize their model’s
hyperparameters with the same splits, using their original
                                                                             ■   RESULTS AND DISCUSSION
                                                                             In the following sections, we analyze the performance of our
hyperparameter optimization script.                                          model on both public and proprietary data sets. Speciﬁcally, we
   Split Type. We evaluate all models on random and scaﬀold-                 aim to answer the following questions:
based splits as well as on the original splits from Wu et al.2 and
Mayr et al.12 The one exception is the model of Mayr et al.,12                  1. How does our model perform on both public and
which we only ran on scaﬀold-based splits, due to the large                        proprietary data sets compared to public benchmarks, and
computational cost of optimizing their model. Results on                           how close are we to the upper bound on performance
scaﬀold-based splits are reported below, while results on random                   represented by experimental reproducibility?
splits are presented in the Supporting Information.                             2. How should we be splitting our data, and how does the
   Our scaﬀold split is similar to that of Wu et al.2 Molecules are                method of splitting aﬀect our evaluation of the model’s
partitioned into bins based on their Murcko scaﬀold calculated                     generalization performance?
by RDKit.44 Any bins larger than half of the desired test set size              3. What are the key elements of our model, and how can we
are placed into the training set, in order to guarantee the scaﬀold                maximize its performance?
                                                                      3375                                                    DOI: 10.1021/acs.jcim.9b00237
                                                                                                                   J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                      Article




Figure 3. Comparison of our D-MPNN with features to the best models from Wu et al.2

   In the following sections, all results using root-mean-square               Wilcoxon test for regression data sets, we directly compare
error (RMSE) or mean absolute error (MAE) are displayed as                     test errors molecule-by-molecule. For the classiﬁcation data sets,
plots showing change relative to a baseline model rather than                  we divide all the test molecules into 30 equal parts, compute
showing absolute performance numbers. This is because the                      AUC on each part, and then use the Wilcoxon test on these AUC
scale of the errors can diﬀer drastically between data sets. All               values. This subdivision of the test molecules into 30 parts gives
results using R2, area under the receiver operating characteristic             the Wilcoxon test more strength than evaluating directly on the
curve (ROC-AUC), or area under the precision recall curve                      original 3 or 10 test cross-validation folds while still keeping each
(PRC-AUC) are displayed as plots showing the actual values.                    part large enough to result in a meaningful AUC computation.
For RMSE and MAE, lower is better, while for R2, ROC-AUC,                      We deﬁne statistical signiﬁcance as p-value less than 0.05.
and PRC-AUC, higher is better. Table 4 indicates the metric                       Additionally, note that in all ﬁgures and tables, “D-MPNN”
used for each data set. Tables showing the exact performance                   refers to the base D-MPNN model, “D-MPNN Features” refers
numbers for all experiments can be found in the Supporting                     to the D-MPNN with RDKit features, “D-MPNN Optimized”
Information. Note that the error bars on all plots show the
                                                                               refers to the D-MPNN with RDKit features and optimized
standard error of the mean across multiple runs, where standard
                                                                               hyperparameters, and “D-MPNN Ensemble” refers to an
error is deﬁned as the standard deviation divided by the square
root of the number of runs.                                                    ensemble of ﬁve D-MPNNs with RDKit features and optimized
   We evaluate statistical signiﬁcance using two statistical tests: a          hyperparameters.
one-sided Wilcoxon signed-rank test and a one-sided Welch’s t                     Comparison to Baselines. After optimizing our model, we
test. While the Wilcoxon test is stronger, as it is a paired test              compare our best single (nonensembled) model on each data set
comparing performance molecule-by-molecule, it requires                        against models from prior work.
knowing per-molecule predictions, which we do not have easy                       Comparison to MoleculeNet. We ﬁrst compare our D-
access to for the models from MoleculeNet2 and Mayr et al.12                   MPNN to the best model from MoleculeNet2,62 on the same
Furthermore, comparisons between data split types inherently                   data sets and splits on which Wu et al.2 evaluate their models. We
involve comparing performance on diﬀerent test molecules,                      were unable to reproduce their original data splits on BACE,
meaning a per-molecule test is not possible. Therefore, for these              ToxCast, and QM7, but we have evaluated our model against
comparisons we use the weaker Welch’s t test, and for all other                their original splits on all of the other data sets. The splits are a
comparisons we use the Wilcoxon test. When using the                           mix of random, scaﬀold, and time splits, as indicated in Figure 3.
                                                                        3376                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                      J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                   Article




Figure 4. Comparison of our best single model (i.e., optimized hyperparameters and RDKit features) to the model from Mayr et al.

   Overall on the 10 data sets where the MoleculeNet models                  outperforms the best model in MoleculeNet with or without 3D
only use 2D information, i.e., all data sets except the QM and               coordinates.
PDBbind data sets, our D-MPNN is signiﬁcantly better than the                   Comparison to Mayr et al.12 In addition, we compare D-
best MoleculeNet models on 5 data sets, is not signiﬁcantly                  MPNN to the baseline from Mayr et al.12 in Figure 4. We
diﬀerent on 3 data sets, and is signiﬁcantly worse on 2 data sets.           reproduced the features from their best model on each data set
This indicates that D-MPNN tends to outperform even the best                 using their scripts or equivalent packages.63 We then ran their
MoleculeNet models, with the added beneﬁt that the D-MPNN                    code and hyperparameter optimization directly on the
model architecture is the same for every data set while the best             classiﬁcation data sets, and we modiﬁed their code to run on
MoleculeNet model architecture diﬀers between data sets.                     regression data sets with the authors’ guidance.63 On most
   Furthermore, we note that there are two cases in which our D-             classiﬁcation data sets, we obtain a similar performance to Mayr
MPNN may underperform. The ﬁrst is the MUV data set, which                   et al.12 On regression data sets, the baseline from Mayr et al.12
is large but extremely imbalanced; only 0.2% of samples are                  performs poorly in comparison, despite extensive tuning. We
labeled as positives. Wu et al.2 also encountered great diﬃculty             hypothesize that this poor performance on regression in
with this extreme class imbalance when experimenting with the                comparison to classiﬁcation is the result of a large number of
MUV data set; all other data sets we experiment on contain at                binary input features to the output feed-forward network; this
least 1% positives (see the Supporting Information for full class            hypothesis is supported by the similarly poor performance of our
balance information). The second exception is when there is                  Morgan ﬁngerprint FFN baseline. In addition, their method
auxiliary 3D information available, as in the three variants of the          does not employ early stopping based on validation set
PDBbind data set and in QM9. The current iteration of our D-                 performance and therefore may overﬁt to the training data in
MPNN does not use 3D coordinate information, and we leave                    some cases; this may be the source of some numerical instability.
this extension to future work. Thus, it is unsurprising that our D-             Overall, our D-MPNN is signiﬁcantly better than the Mayr et
MPNN model underperforms models using 3D information on                      al.12 model on 8 data sets, is not signiﬁcantly diﬀerent on 10 data
a protein binding aﬃnity prediction task such as PDBbind,                    sets, and is signiﬁcantly worse on 1 data set. This indicates that
where 3D structure is key. Nevertheless, our D-MPNN model                    D-MPNN generally outperforms the Mayr et al.12 model,
outperforms the best graph-based method in MoleculeNet on                    especially on regression data sets.
PDBbind and QM9. Moreover, we note that on another data set                     Out-of-the-Box Comparison of D-MPNN to Other Base-
that provides 3D coordinate information, QM8, our model                      lines. For our ﬁnal baseline comparison, we evaluate our model’s
                                                                      3377                                                    DOI: 10.1021/acs.jcim.9b00237
                                                                                                                   J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                    Article




Figure 5. Comparison of our unoptimized D-MPNN against several baseline models. We omitted the random forest baseline on PCBA, MUV,
ToxCast, and ChEMBL due to large computational cost. Random forest is omitted on ClinTox due to numerical instability. The D-MPNN
signiﬁcantly outperforms each baseline on at least 8 data sets.

Table 5. Details on Internal Amgen Data Setsa
         category                  data set            no. of tasks              task type            no. of compounds                    metric
     ADME                       rPPB                   1                        regression                  1,441                      RMSE
     physical chemistry         solubility             3                        regression                 18,007                      RMSE
     ADME                       RLM                    1                        regression                 64,862                      RMSE
     ADME                       hPXR                   2                        regression                 22,188                      RMSE
     ADME                       hPXR (class)           2                        classiﬁcation              22,188                      ROC-AUC
a
 Note: ADME stands for absorption, distribution, metabolism, and excretion.

performance “out-of-the-box”, i.e., using all the default settings           demonstrate the strong out-of-the-box performance of our
(hidden size = 300, depth = 3, number of feed-forward layers = 2,            model across a wide variety of data sets. Finally, we include the
dropout = 0) without any hyperparameter optimization and                     performance of the automatically optimized version of our
without any additional features. For this comparison, we                     model as a reference.
compare to a number of simple baseline models that use                         Figure 5 shows that even without optimization, our D-MPNN
computed ﬁngerprints or descriptors:                                         provides an excellent starting point on a wide variety of data sets
   1. Random forest (RF) with 500 trees run on Morgan                        and targets, though it can be improved further with proper
      (ECFP) ﬁngerprints using radius 2 and hashing to a bit                 optimization.
      vector of size 2048.                                                      Proprietary Data Sets. We also ran our model on several
   2. Feed-forward network (FFN) on Morgan ﬁngerprints.                      private industry data sets, verifying that our model’s strong
   3. FFN on Morgan ﬁngerprints which use substructure                       performance on public data sets translates to real-world
      counts instead of bits.                                                industrial data sets.
   4. FFN on RDKit descriptors.                                                 Amgen. We ran our model along with Mayr et al.12 model and
  The parameters of the simple baseline models are also out-of-              our simple baselines on four internal Amgen regression data sets.
the-box defaults. We make this comparison in order to                        The data sets are as follows:
                                                                      3378                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                    J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                    Article




Figure 6. Comparison of our D-MPNN against baseline models on Amgen internal data sets on a chronological data split. D-MPNN outperforms all of
the baselines. Note that the ensembles were ensembles of 3 models rather than 5 for the Amgen data sets only. Also note that RF on Morgan and Mayr
et al. FFN were only run once on RLM.

Table 6. Details on Internal BASF Data Setsa
           category                       data set                tasks               task type           no. of compounds                   metric
      quantum mechanics               benzene                      13                 regression               30,733                          R2
      quantum mechanics               cyclohexane                  13                 regression               30,733                          R2
      quantum mechanics               dichloromethane              13                 regression               30,733                          R2
      quantum mechanics               DMSO                         13                 regression               30,733                          R2
      quantum mechanics               ethanol                      13                 regression               30,733                          R2
      quantum mechanics               ethyl acetate                13                 regression               30,733                          R2
      quantum mechanics               H2O                          13                 regression               30,733                          R2
      quantum mechanics               octanol                      13                 regression               30,733                          R2
      quantum mechanics               tetrahydrofuran              13                 regression               30,733                          R2
      quantum mechanics               toluene                      13                 regression               30,733                          R2
a
 Note: R2 is the square of Pearson’s correlation coeﬃcient.

  1. Rat plasma protein binding free fraction (rPPB).                          classiﬁcation data set. Details of the data sets are shown in
  2. Solubility in 0.01 M hydrochloric acid solution, pH 7.4                   Table 5. Throughout the following, note that rPPB is in logit
     phosphate buﬀer solution, and simulated intestinal ﬂuid                   while Sol and RLM are in log10.
     (Sol HCL, Sol PBS, and Sol SIF, respectively).
                                                                                  For each data set, we evaluate on a chronological split. Our
  3. Rat liver microsomes intrinsic clearance (RLM).
                                                                               model outperforms the baselines across the data sets, as shown
  4. Human pregnane X receptor % activation at 2 μM and 10
     μM (hPXR).                                                                in Figure 6. Thus our D-MPNN’s strong performance on
 In addition, we binarized the hPXR data set according to                      scaﬀold splits of public data sets can translate well to
Amgen’s recommendations in order to evaluate on a                              chronological splits of private industry data sets.
                                                                        3379                                                   DOI: 10.1021/acs.jcim.9b00237
                                                                                                                    J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                     Article




Figure 7. Comparison of our D-MPNN against baseline models on BASF internal regression data sets on a scaﬀold data split (higher = better). Our D-
MPNN outperforms all baselines.

   BASF. We ran our model on 10 highly related quantum                        assay, which we refer to as the experimental error. Figure 9 shows
mechanical data sets from BASF. Each data set contains 13                     the R2 of our model on the private Amgen regression data sets
properties calculated on the same 30,733 molecules, varying the               together with the experimental error; in addition, this graph
solvent in each data set. Data set details are in Table 6.                    shows the performance of Amgen’s internal model using expert-
  For these data sets, we used a scaﬀold-based split because a                crafted descriptors. Both models remain far less accurate than
chronological split was unavailable. We found that the model of               the corresponding ground truth assays. Thus there remains
Mayr et al.12 is numerically unstable on these data sets, and we              signiﬁcant space for further performance improvement in the
therefore omit it from the comparison below. Once again we ﬁnd                future.
that our model, originally designed to succeed on a wide range of                 Analysis of Split Type. We now justify our use of scaﬀold
public data sets, is robust enough to transfer to proprietary data            splits for performance evaluation. The ultimate goal of building a
sets as shown in Figure 7.                                                    property prediction model is to predict properties on new
   Novartis. Finally, we ran our model on one proprietary data                chemistry in order to aid the search for drugs from new classes of
set from Novartis as described in Table 7. As with other                      molecules. On proprietary company data sets, performance on
proprietary data sets, our D-MPNN outperforms the other                       new chemistry is evaluated using a chronological split of the
baselines as shown in Figure 8.                                               data, i.e., everything before a certain date serves as the training
                                                                              set while everything after that date serves as the test set. This
Table 7. Details on the Internal Novartis Data Set                            approximates model performance on molecules that chemists
                                                                              are likely to investigate in the future. Since chronological data is
                   data                          no. of
    category        set   tasks   task type    compounds      metric          typically unavailable for public data sets, we investigate whether
                                                                              we can use our scaﬀold split as a reasonable proxy for a
physical           logP     1     regression      20,294      RMSE
 chemistry                                                                    chronological split, following the work of Sheridan.13
                                                                                 Figure 10 provides motivation for a scaﬀold split approach. As
                                                                              illustrated in the ﬁgure, train and test sets according to a
  Experimental Error. As a ﬁnal “oracle” baseline, we                         chronological split share fewer molecular scaﬀolds than train and
compare our model’s performance to an experimental upper                      test sets split randomly. Since our scaﬀold split enforces zero
upper bound: the agreement between multiple runs of the same                  molecular scaﬀold overlap between the train and test sets, it




Figure 8. Comparison of our D-MPNN against baseline models on the Novartis internal regression data set on a chronological data split (lower =
better). Our D-MPNN outperforms all baseline models.

                                                                       3380                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                     J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                           Article




Figure 9. Comparison of Amgen’s internal model and our D-MPNN (evaluated using a single run on a chronological split) to experimental error
(higher = better). Note that the experimental error is not evaluated on the exact same time split as the two models since it can only be measured on
molecules which were tested more than once, but even so the diﬀerence in performance is striking.




Figure 10. Overlap of molecular scaﬀolds between the train and test                Figure 12. Performance of D-MPNN on the Novartis regression data
sets for a random or chronological split of four Amgen regression data             set according to three methods of splitting the data (lower = better).
sets. Overlap is deﬁned as the percent of molecules in the test set which          The chronological split is signiﬁcantly harder than the random split
share a scaﬀold with a molecule in the train set.                                  while the scaﬀold split is not.

should ideally provide a split that is at least as diﬃcult as a                    scaﬀold splitting, which both have a random component and can
chronological split.                                                               generate diﬀerent splits depending on the random seed. We can
  As illustrated in Figures 11, 12, and 13, performance on our                     alleviate the problem with noise in chronological data sets by
scaﬀold split is on average closer to performance on a                             using a sliding time window to get diﬀerent equally sized splits,
chronological split on proprietary data sets from Amgen and                        at the cost of signiﬁcantly decreasing the data set size. We report
Novartis and on the public PDBbind data sets. However, the                         results on such sliding window splits in the Supporting
results are noisy due to the nature of chronological splitting,                    Information, as the conclusions from these splits are
where we only have a single data split, as opposed to random and                   qualitatively similar to those in the main paper.




Figure 11. Performance of D-MPNN on four Amgen regression data sets according to three methods of splitting the data (lower = better). The
chronological split is signiﬁcantly harder than both random and scaﬀold on Sol and hPXR, while the scaﬀold split is signiﬁcantly harder than the
random split on Sol only.

                                                                            3381                                                      DOI: 10.1021/acs.jcim.9b00237
                                                                                                                           J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                     Article




Figure 13. Performance of D-MPNN on the full (F), core (C), and reﬁned (R) subsets of the PDBbind data set according to three methods of splitting
the data (lower = better). The chronological and scaﬀold splits are signiﬁcantly harder than the random split in all cases except for the PDBbind-C
scaﬀold split.




Figure 14. Performance of D-MPNN on random and scaﬀold splits for several public data sets. Only the results on PDBbind-C, HIV, ClinTox, and
ChEMBL are not statistically signiﬁcant.

  Figure 14 shows the diﬀerence between a random split and a                  which to evaluate when it is available. Thus we additionally
scaﬀold split on the publicly available data sets, further                    report the results on chronological splits on all data sets where
demonstrating that a scaﬀold split generally results in a more                they are available.
diﬃcult, and ideally more useful, measure of performance.                       Overall, our results conﬁrm the ﬁndings of Sheridan13 that
Therefore, all of our results are reported on a scaﬀold split rather          scaﬀold and chronological splits are more diﬃcult than random
than a random split in order to better reﬂect the generalization              splits, and hence scaﬀold splits should be preferred over random
ability of our model on new chemistry. Nevertheless, it should be             splits during evaluation. Our ﬁndings diﬀer somewhat from
emphasized that the chronological split is still the ideal split on           those in Sheridan13 in that we ﬁnd some evidence that
                                                                       3382                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                     J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                 Article




Figure 15. Comparison of performance of diﬀerent message passing paradigms.

chronological splits may actually be harder than scaﬀold splits.          relevant to certain tasks while possibly confusing and distracting
However, owing to the small number of data sets where                     the model on other tasks. This implies that our model’s
chronological splits are available, further investigation is              performance on a given data set may be further optimized by
necessary on this point, ideally on a larger range of data sets.          selecting diﬀerent features more relevant to the task of interest.
   Ablations. Finally, we analyze and justify our modeling                   Another interesting trend is the eﬀect of adding features to the
choices and optimizations.                                                three PDBbind data sets. The features appear to help on all three
   Message Type. The most important distinction between our               data sets, but the beneﬁt is much more pronounced on the
D-MPNN and related work is the nature of the messages being               extremely small PDBbind-C (core) data set than it is on the
passed across the molecule. Most prior work uses messages                 larger PDBbind-R (reﬁned) and PDBbind-F (full) data sets.
centered on atoms, whereas our D-MPNN uses messages                       This indicates that the features may help compensate for the lack
centered on directed bonds. To isolate the eﬀect of the message           of training data and thus may be particularly relevant in low-data
passing paradigm on property prediction performance, we                   regimes. In particular, we hypothesize that the features may help
implemented message passing on undirected bonds and on                    to regularize a representation derived from a small data set:
atoms as well, as detailed in the Supporting Information and in           because the features are derived from more general chemical
our code. Figure 15 illustrates the diﬀerences in performance             knowledge, they implicitly provide the model some under-
between these three types of message passing. While on average            standing of a larger chemical domain. Thus, it is worthwhile to
the method using directed bonds outperforms the alternatives,             consider the addition of features both when they are particularly
the results are largely not statistically signiﬁcant, so more             relevant to the task of interest and when the data set is especially
investigation is warranted on this point.                                 small.
   RDKit Features. Next, we examined the impact of adding                    Hyperparameter Optimization. To improve model perform-
additional molecule-level features from RDKit to our model.               ance, we performed Bayesian Optimization to select the best
Figure 16 shows the eﬀect on model performance. The results               model hyperparameters for each data set. Figure 17 illustrates
appear to be highly data set-dependent. Some data sets, such as           the beneﬁt of performing this optimization, as model perform-
QM9 and ESOL, show marked improvement with the addition                   ance improves on virtually every data set. Interestingly, some
of features, while other data sets, such as PCBA and HIV,                 data sets are particularly sensitive to hyperparameters. While
actually show worse performance with the features. We                     most data sets experience a moderate 2−5% improvement in
hypothesize that this is because the features are particularly            performance following hyperparameter optimization, the
                                                                   3383                                                     DOI: 10.1021/acs.jcim.9b00237
                                                                                                                 J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                   Article




Figure 16. Eﬀect of adding molecule-level features generated with RDKit to our model.

quantum mechanics data sets (QM7, QM8, and QM9) and                           or descriptors and must therefore learn its features completely
PCBA see dramatic improvements in performance, with our D-                    from scratch based on the input data, it would be unsurprising if
MPNN model performing 37% better on QM9 after                                 the average ROC-AUC score of D-MPNN is worse than that of
optimization.                                                                 the feed-forward network running on human-engineered
   Ensembling. To maximize performance, we trained an                         descriptors in Mayr et al.12
ensemble of models. For each data set, we selected the best                      When we ﬁlter the ChEMBL data set by pruning low-data
single modeli.e., the best hyperparameters along with the                    targets at diﬀerent thresholds, we ﬁnd that our D-MPNN indeed
RDKit features if the features improved performanceand we                    may outperform the best model of Mayr et al.12 at larger data
trained ﬁve models instead of one. The results appear in Figure               thresholds (Figure 20, though our results are not fully
19. On most data sets, ensembling only provides a small 1−5%                  conclusive).
beneﬁt, but as with hyperparameter optimization, there are
certain data sets, particularly the quantum mechanics data sets,
which especially beneﬁt from the eﬀect of ensembling.
                                                                              ■    CONCLUSION AND FUTURE WORK
                                                                              In this paper, we performed an extensive comparison of
   While each of the latter three optimizations (RDKit                        molecular property prediction models based on either ﬁxed
descriptors, hyperparameter optimization, and ensembling) on                  descriptors or learned molecular representations by performing
its own has limited beneﬁts, altogether they signiﬁcantly                     over 850 experiments on 19 public and 16 proprietary data sets.
improve the model’s performance on every data set except                      Table 8 shows a summary of how our D-MPNN compares to
MUV.                                                                          each of the baseline models. Our model consistently matches or
   Eﬀect of Data Size. Finally, we analyze the eﬀect of data size             outperforms each baseline individually, and across all baselines,
on the performance of our model, using the ChEMBL data set.                   our model achieves comparable or better performance on 12 of
ChEMBL is a large data set of 456,331 molecules on 1,310                      the 19 public data sets: QM7, QM8, QM9, ESOL, FreeSolv,
targets but is extremely sparse: only half of the 1,310 targets have          Lipophilicity, BBBP, PDBbind-F, PCBA, BACE, Tox21, and
at least 300 labels. For this analysis, we use the original scaﬀold-          ClinTox. On the remaining 7 data sets, no single baseline model
based split of Mayr et al.,12 containing 3 cross-validation folds.            is consistently superior. Furthermore, our model’s strong results
From Figure 20, we hypothesize that our D-MPNN struggles on                   transfer to proprietary data sets, where our model outperforms
low-label targets in comparison to this baseline. As our D-                   the random forest, feed-forward neural network, and Mayr et
MPNN model does not use any human-engineered ﬁngerprints                      al.12 models on every one of the 16 data sets. The strong
                                                                       3384                                                   DOI: 10.1021/acs.jcim.9b00237
                                                                                                                   J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                         Article




Figure 17. Eﬀect of performing Bayesian hyperparameter optimization on the depth, hidden size, number of fully connected layers, and dropout of the
D-MPNN.




Figure 18. An illustration of ensembling models. On the left is a single model, which takes input and makes a prediction. On the right is an ensemble of
3 models. Each model takes the same input and makes a prediction independently, and then the predictions are averaged to generate the ensemble’s
prediction.

performance of our model over these baselines, many of which                    PDBbind models, 2) the data set is especially small, as in the
use computed ﬁngerprints or descriptors, demonstrate that                       PDBbind-C data set, or 3) the classes are particularly
learned molecular representations are indeed ready for “prime                   imbalanced, as in the MUV data set. One avenue of
time” use in industrial property prediction settings.                           improvement is the incorporation of additional 3D information
   Nevertheless, several avenues for future research remain.                    into our model, which currently includes only a very restricted
When analyzing the performance of our D-MPNN, we found                          and naive representation of such features. Another potential
that it typically underperforms when either 1) the other models                 improvement is a principled pretraining approach, which some
incorporate 3D information, as in MoleculeNet’s best QM and                     authors have already begun to explore.64,65 Such an approach
                                                                         3385                                                       DOI: 10.1021/acs.jcim.9b00237
                                                                                                                         J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                  Article




Figure 19. Eﬀect of using an ensemble of ﬁve models instead of a single model.

                                                                            Table 8. Number of Public Data Sets Where D-MPNN Is
                                                                            Statistically Signiﬁcantly Better than, Equivalent to, or Worse
                                                                            than Each Baseline Model
                                                                                             D-MPNN is    D-MPNN is         D-MPNN is          no. of
                                                                                 baseline      better      the same           worse           data sets
                                                                            MoleculeNet2         5            3                   2               10
                                                                            Mayr et al.12        8           10                   1               19
                                                                            RF on Morgan        14            0                   1               15
                                                                            FFN on Morgan       14            5                   0               19
                                                                            FFN on Morgan       15            4                   0               19
                                                                             Counts
                                                                            FFN on RDKit         8            5                   4               19

Figure 20. Eﬀect of data size on the performance of the model from


                                                                            ■
Mayr et al.12 and of our D-MPNN model (higher = better). All
comparisons besides the ﬁrst are statistically signiﬁcant.
                                                                                 ASSOCIATED CONTENT
could enable models to transfer learning from large chemical                *
                                                                            S Supporting Information

data sets to much smaller data sets, thereby improving                      The Supporting Information is available free of charge on the
performance in limited data settings. Another direction for                 ACS Publications website at DOI: 10.1021/acs.jcim.9b00237.
future research is to determine how to adapt models and training                 Links to our code and to demonstration of our Web-based
algorithms to classiﬁcation data sets with extreme class                         user interface, further comparisons of model performance
imbalance. Finally, in addition to these potential improvements,                 on both scaﬀold-based and random splits of data, tables
our analysis of how estimation of model generalizability is                      with all raw performance numbers (including p-values)
aﬀected by split type opens the door to future work in                           which appear in charts in this paper, analysis of class
uncertainty quantiﬁcation and domain of applicability assess-                    balance of classiﬁcation data sets, and list of RDKit
ment.                                                                            calculated features used by our model (PDF)
                                                                     3386                                                    DOI: 10.1021/acs.jcim.9b00237
                                                                                                                  J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                               Article


■    AUTHOR INFORMATION
Corresponding Authors
                                                                                      (9) Coley, C. W.; Barzilay, R.; Green, W. H.; Jaakkola, T. S.; Jensen, K.
                                                                                    F. Convolutional Embedding of Attributed Molecular Graphs for
                                                                                    Physical Property Prediction. J. Chem. Inf. Model. 2017, 57, 1757−1772.
*E-mail: yangk@mit.edu.                                                               (10) Schütt, K. T.; Arbabzadah, F.; Chmiela, S.; Müller, K. R.;
*E-mail: swansonk@mit.edu.                                                          Tkatchenko, A. Quantum-Chemical Insights from Deep Tensor Neural
ORCID                                                                               Networks. Nat. Commun. 2017, 8, 13890.
                                                                                      (11) Battaglia, P.; Pascanu, R.; Lai, M.; Rezende, D. J. Interaction
Kyle Swanson: 0000-0002-7385-7844                                                   Networks for Learning about Objects, Relations and Physics. Advances
Connor Coley: 0000-0002-8271-8723                                                   in Neural Information Processing Systems 2016, 4502−4510.
Klavs Jensen: 0000-0001-7192-580X                                                     (12) Mayr, A.; Klambauer, G.; Unterthiner, T.; Steijaert, M.; Wegner,
Notes                                                                               J. K.; Ceulemans, H.; Clevert, D.-A.; Hochreiter, S. Large-Scale
                                                                                    Comparison of Machine Learning Methods for Drug Target Prediction
The authors declare no competing ﬁnancial interest.

■
                                                                                    on ChEMBL. Chem. Sci. 2018, 9, 5441−5451.
                                                                                      (13) Sheridan, R. P. Time-Split Cross-Validation as a Method for
     ACKNOWLEDGMENTS                                                                Estimating the Goodness of Prospective Prediction. J. Chem. Inf. Model.
This work was supported by the DARPA Make-It program                                2013, 53, 783−790.
                                                                                      (14) Shahriari, B.; Swersky, K.; Wang, Z.; Adams, R. P.; de Freitas, N.
under contract ARO W911NF-16-2-0023, and by the Machine
                                                                                    Taking the Human Out of the Loop: A Review of Bayesian
Learning for Pharmaceutical Discovery and Synthesis (MLPDS)                         Optimization. Proc. IEEE 2016, 104, 148−175.
consortium. The authors from Amgen Inc., BASF, and Novartis                           (15) Dietterich, T. G. Ensemble Methods in Machine Learning.
are funded by their respective organizations. We would like to                      International Workshop on Multiple Classifier Systems 2000, 1857, 1−15.
thank the other members of the computer science and chemical                          (16) Hamilton, W.; Ying, Z.; Leskovec, J. Inductive Representation
engineering groups in the Machine Learning for Pharmaceutical                       Learning on Large Graphs. Advances in Neural Information Processing
Discovery and Synthesis consortium for their helpful feedback                       Systems 2017, 1024−1034.
throughout the research process. We would also like to thank the                      (17) Scarselli, F.; Gori, M.; Tsoi, A. C.; Hagenbuchner, M.;
other industry members of the consortium for useful discussions                     Monfardini, G. The Graph Neural Network Model. IEEE Transactions
regarding how to use our model in a real-world setting. We thank                    on Neural Networks 2009, 20, 61−80.
Nadine Schneider and Niko Fechner at Novartis for helping to                          (18) Henaﬀ, M.; Bruna, J.; LeCun, Y. Deep Convolutional Networks
analyze our model on internal Novartis data and for feedback on                     on Graph-Structured Data. 2015, arXiv preprint arXiv:1506.05163.
the manuscript. We thank Ryan White, Stephanie Geuns-Meyer,                         https://arxiv.org/abs/1506.05163 (accessed Aug 6, 2019).
                                                                                      (19) Dai, H.; Dai, B.; Song, L. Discriminative Embeddings of Latent
and Florian Boulnois at Amgen Inc. for their help in enabling us
                                                                                    Variable Models for Structured Data. International Conference on
to run experiments on Amgen data sets. In addition, we thank                        Machine Learning 2016, 2702−2711.
Lior Hirschfeld for his work on our Web-based user interface.53                       (20) Lei, T.; Jin, W.; Barzilay, R.; Jaakkola, T. Deriving Neural
Finally, we thank Zhenqin Wu for his aid in recreating the                          Architectures from Sequence and Graph Kernels. 2017, arXiv preprint
original data splits of Wu et al.,2 and we thank Andreas Mayr for                   arXiv:1705.09037. https://arxiv.org/abs/1705.09037 (accessed Aug 6,
helpful suggestions regarding adapting the model from Mayr et                       2019).
al.12 to new classiﬁcation and regression data sets.                                  (21) Kusner, M. J.; Paige, B.; Hernández-Lobato, J. M. Grammar


■
                                                                                    Variational Autoencoder. 2017, arXiv preprint arXiv:1703.01925.
     REFERENCES                                                                     https://arxiv.org/abs/1703.01925 (accessed Aug 6, 2019).
                                                                                      (22) Gómez-Bombarelli, R.; Wei, J. N.; Duvenaud, D.; Hernández-
 (1) Duvenaud, D. K.; Maclaurin, D.; Iparraguirre, J.; Bombarell, R.;               Lobato, J. M.; Sánchez-Lengeling, B.; Sheberla, D.; Aguilera-
Hirzel, T.; Aspuru-Guzik, A.; Adams, R. P. Convolutional Networks on                Iparraguirre, J.; Hirzel, T. D.; Adams, R. P.; Aspuru-Guzik, A.
Graphs for Learning Molecular Fingerprints. Advances in Neural                      Automatic Chemical Design Using a Data-Driven Continuous
Information Processing Systems 2015, 2224−2232.
                                                                                    Representation of Molecules. ACS Cent. Sci. 2018, 4, 268−76.
 (2) Wu, Z.; Ramsundar, B.; Feinberg, E.; Gomes, J.; Geniesse, C.;
                                                                                      (23) Jin, W.; Barzilay, R.; Jaakkola, T. Junction Tree Variational
Pappu, A. S.; Leswing, K.; Pande, V. MoleculeNet: A Benchmark for
                                                                                    Autoencoder for Molecular Graph Generation. 2018, arXiv preprint
Molecular Machine Learning. Chem. Sci. 2018, 9, 513−530.
                                                                                    arXiv:1802.04364. https://arxiv.org/abs/1802.04364 (accessed Aug 6,
 (3) Kearnes, S.; McCloskey, K.; Berndl, M.; Pande, V.; Riley, P.
Molecular Graph Convolutions: Moving Beyond Fingerprints. J.                        2019).
Comput.-Aided Mol. Des. 2016, 30, 595−608.                                            (24) Jin, W.; Yang, K.; Barzilay, R.; Jaakkola, T. Learning Multimodal
 (4) Gilmer, J.; Schoenholz, S. S.; Riley, P. F.; Vinyals, O.; Dahl, G. E.          Graph-to-Graph Translation for Molecular Optimization. 2018, arXiv
Neural Message Passing for Quantum Chemistry. Proceedings of the                    preprint arXiv:1812.01070. https://arxiv.org/abs/1812.01070 (ac-
34th International Conference on Machine Learning 2017, 70, 1263−                   cessed Aug 6, 2019).
1272.                                                                                 (25) Cortes, C.; Vapnik, V. Support Vector Machine. Machine
 (5) Li, Y.; Tarlow, D.; Brockschmidt, M.; Zemel, R. Gated Graph                    Learning 1995, 20, 273−297.
Sequence Neural Networks. 2015, arXiv preprint arXiv:1511.05493.                      (26) Breiman, L. Random Forests. Machine Learning 2001, 45, 5−32.
https://arxiv.org/abs/1511.05493 (accessed Aug 6, 2019).                              (27) Mauri, A.; Consonni, V.; Pavan, M.; Todeschini, R. Dragon
 (6) Kipf, T. N.; Welling, M. Semi-Supervised Classiﬁcation with                    Software: An Easy Approach to Molecular Descriptor Calculations.
Graph C onvolutional Networks. 2016, ar Xiv p repri nt                              Match 2006, 56, 237−248.
arXiv:1609.02907. https://arxiv.org/abs/1609.02907 (accessed Aug                      (28) Rogers, D.; Hahn, M. Extended-Connectivity Fingerprints. J.
6, 2019).                                                                           Chem. Inf. Model. 2010, 50, 742−754.
 (7) Defferrard, M.; Bresson, X.; Vandergheynst, P. Convolutional                     (29) Swamidass, S. J.; Chen, J.; Bruand, J.; Phung, P.; Ralaivola, L.;
Neural Networks on Graphs with Fast Localized Spectral Filtering.                   Baldi, P. Kernels for Small Molecules and the Prediction of
Advances in Neural Information Processing Systems 2016, 3844−3852.                  Mutagenicity, Toxicity and Anti-Cancer Activity. Bioinformatics 2005,
 (8) Bruna, J.; Zaremba, W.; Szlam, A.; LeCun, Y. Spectral Networks                 21, i359−i368.
and Locally Connected Networks on Graphs. 2013, arXiv preprint                        (30) Cao, D.-S.; Xu, Q.-S.; Hu, Q.-N.; Liang, Y.-Z. ChemoPy: Freely
arXiv:1312.6203. https://arxiv.org/abs/1312.6203 (accessed Aug 6,                   Available Python Package for Computational Biology and Chemo-
2019).                                                                              informatics. Bioinformatics 2013, 29, 1092−1094.

                                                                             3387                                                         DOI: 10.1021/acs.jcim.9b00237
                                                                                                                               J. Chem. Inf. Model. 2019, 59, 3370−3388
Journal of Chemical Information and Modeling                                                                                                                  Article

  (31) Durant, J. L.; Leland, B. A.; Henry, D. R.; Nourse, J. G.                         (52) Descriptor computation(chemistry) and (optional) storage for
Reoptimization of MDL Keys for Use in Drug Discovery. J. Chem. Inf.                     machine learning. https://github.com/bp-kelley/descriptastorus (ac-
Model. 2002, 42, 1273−1280.                                                             cessed 2019-05-24).
  (32) Moriwaki, H.; Tian, Y.-S.; Kawashita, N.; Takagi, T. Mordred: A                   (53) Chemprop Machine Learning for Molecular Property Prediction.
Molecular Descriptor Calculator. J. Cheminf. 2018, 10, 4.                               http://chemprop.csail.mit.edu (accessed 2019-05-24).
  (33) Schütt, K.; Kindermans, P.-J.; Felix, H. E. S.; Chmiela, S.;                     (54) Friedman, J. H. Greedy Function Approximation: A Gradient
Tkatchenko, A.; Müller, K.-R. SchNet: A Continuous-Filter Convolu-                     Boosting Machine. Annals of Statistics 2001, 29, 1189−1232.
tional Neural Network for Modeling Quantum Interactions. Advances in                     (55) Cramer, J. S. Logit Models from Economics and Other Fields; 2003;
Neural Information Processing Systems 2017, 991−1001.                                   DOI: 10.1017/CBO9780511615412.
  (34) Kondor, R.; Son, H. T.; Pan, H.; Anderson, B.; Trivedi, S.                        (56) Lusci, A.; Pollastri, G.; Baldi, P. Deep Architectures and Deep
Covariant Compositional Networks for Learning Graphs. 2018, arXiv                       Learning in Chemoinformatics: The Prediction of Aqueous Solubility
preprint arXiv:1801.02144. https://arxiv.org/abs/1801.02144 (ac-                        for Drug-like Molecules. J. Chem. Inf. Model. 2013, 53, 1563−1575.
cessed Aug 6, 2019).                                                                     (57) Cortes, C.; Vapnik, V. Support-Vector Networks. Machine
  (35) Faber, F. A.; Hutchison, L.; Huang, B.; Gilmer, J.; Schoenholz, S.               Learning 1995, 20, 273−297.
S.; Dahl, G. E.; Vinyals, O.; Kearnes, S.; Riley, P. F.; von Lilienfeld, O. A.           (58) Ma, J.; Sheridan, R. P.; Liaw, A.; Dahl, G. E.; Svetnik, V. Deep
Machine Learning Prediction Errors Better than DFT Accuracy. 2017,                      Neural Nets as a Method for Quantitative Structure−Activity
arXiv preprint arXiv:1702.05532. https://arxiv.org/abs/1702.05532                       Relationships. J. Chem. Inf. Model. 2015, 55, 263−274.
(accessed Aug 6, 2019).                                                                  (59) Ramsundar, B.; Liu, B.; Wu, Z.; Verras, A.; Tudor, M.; Sheridan,
  (36) Feinberg, E. N.; Sur, D.; Wu, Z.; Husic, B. E.; Mai, H.; Li, Y.; Sun,            R. P.; Pande, V. Is Multitask Deep Learning Practical for Pharma? J.
S.; Yang, J.; Ramsundar, B.; Pande, V. S. PotentialNet for Molecular                    Chem. Inf. Model. 2017, 57, 2068−2076.
Property Prediction. ACS Cent. Sci. 2018, 4, 1520−1530.                                  (60) Swamidass, S. J.; Azencott, C.-A.; Lin, T.-W.; Gramajo, H.; Tsai,
  (37) Lee, A. A.; Yang, Q.; Bassyouni, A.; Butler, C. R.; Hou, X.;                     S.-C.; Baldi, P. Influence Relevance Voting: An Accurate and
Jenkinson, S.; Price, D. A. Ligand Biological Activity Predicted by                     Interpretable Virtual High Throughput Screening Method. J. Chem.
Cleaning Positive and Negative Chemical Correlations. Proc. Natl.                       Inf. Model. 2009, 49, 756−766.
Acad. Sci. U. S. A. 2019, 116, 3373.                                                     (61) Smith, J. S.; Isayev, O.; Roitberg, A. E. ANI-1: An Extensible
  (38) Weininger, D. SMILES, A Chemical Language and Information                        Neural Network Potential with DFT Accuracy at Force Field
System. 1. Introduction to Methodology and Encoding Rules. J. Chem.                     Computational Cost. Chem. Sci. 2017, 8, 3192−3203.
Inf. Model. 1988, 28, 31−36.                                                             (62) Ramsundar, B.; Eastman, P.; Leswing, K.; Walters, P.; Pande, V.
  (39) Ishiguro, K.; Maeda, S.-i.; Koyama, M. Graph Warp Module: An                     Deep Learning for th0e Life Sciences; O’Reilly Media: 2019.
Auxiliary Module for Boosting the Power of Graph Neural Networks.                        (63) Scripts for running lsc model on other datasets. https://github.com/
2019, arXiv preprint arXiv:1902.01020. https://arxiv.org/abs/1902.                      yangkevin2/lsc_experiments (accessed 2019-05-24).
01020 (accessed Aug 6, 2019).                                                            (64) Navarin, N.; Tran, D. V.; Sperduti, A. Pre-training Graph Neural
  (40) Liu, K.; Sun, X.; Jia, L.; Ma, J.; Xing, H.; Wu, J.; Gao, H.; Sun, Y.;           Networks with Kernels. 2018, arXiv preprint arXiv:1811.06930.
Boulnois, F.; Fan, J. Chemi-net: A Graph Convolutional Network for                      https://arxiv.org/abs/1811.06930 (accessed Aug 6, 2019).
Accurate Drug Property Prediction. 2018, arXiv preprint                                  (65) Goh, G. B.; Siegel, C.; Vishnu, A.; Hodas, N. Using Rule-Based
arXiv:1803.06236. https://arxiv.org/abs/1803.06236 (accessed Aug                        Labels for Weak Supervised Learning: A ChemNet for Transferable
6, 2019).                                                                               Chemical Property Prediction. Proceedings of the 24th ACM SIGKDD
  (41) Mahé, P.; Ueda, N.; Akutsu, T.; Perret, J.-L.; Vert, J.-P.                      International Conference on Knowledge Discovery & Data Mining; 2018;
Extensions of Marginalized Graph Kernels. Proceedings of the Twenty-                    pp 302−310, DOI: 10.1145/3219819.3219838.
First International Conference on Machine Learning; 2004; p 70.
  (42) Koller, D.; Friedman, N.; Bach, F. Probabilistic Graphical Models:
Principles and Techniques; MIT Press: 2009.
  (43) Nair, V.; Hinton, G. E. Rectiﬁed Linear Units Improve Restricted
Boltzmann Machines. Proceedings of the 27th International Conference on
Machine Learning; 2010; pp 807−814.
  (44) Landrum, G. RDKit: Open-Source Cheminformatics; 2006.
https://rdkit.org/docs/index.html (accessed 2019-05-24).
  (45) Pedregosa, F.; Varoquaux, G.; Gramfort, A.; Michel, V.; Thirion,
B.; Grisel, O.; Blondel, M.; Prettenhofer, P.; Weiss, R.; Dubourg, V.
Scikit-learn: Machine Learning in Python. Journal of Machine Learning
Research 2011, 12, 2825−2830.
  (46) Irwin, J. J.; Shoichet, B. K. ZINC−A Free Database of
Commercially Available Compounds for Virtual Screening. J. Chem.
Inf. Model. 2005, 45, 177−182.
  (47) Kim, S.; Thiessen, P. A.; Bolton, E. E.; Chen, J.; Fu, G.;
Gindulyte, A.; Han, L.; He, J.; He, S.; Shoemaker, B. A. PubChem
Substance and Compound Databases. Nucleic Acids Res. 2016, 44,
D1202−D1213.
  (48) Sartor, M. A.; Leikauf, G. D.; Medvedovic, M. LRpath: A Logistic
Regression Approach for Identifying Enriched Biological Groups in
Gene Expression Data. Bioinformatics 2009, 25, 211−217.
  (49) Distributed Asynchronous Hyperparameter Optimization in Python.
https://github.com/hyperopt/hyperopt (accessed 2019-05-24).
  (50) Paszke, A.; Gross, S.; Chintala, S.; Chanan, G.; Yang, E.; DeVito,
Z.; Lin, Z.; Desmaison, A.; Antiga, L.; Lerer, A. Automatic
diﬀerentiation in PyTorch. 31st Conference on Neural Information
Processing Systems; 2017.
  (51) Message Passing Neural Networks for Molecule Property Prediction.
https://github.com/swansonk14/chemprop (accessed 2019-05-24).

                                                                                 3388                                                        DOI: 10.1021/acs.jcim.9b00237
                                                                                                                                  J. Chem. Inf. Model. 2019, 59, 3370−3388
