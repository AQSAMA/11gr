Jiang et al. J Cheminform   (2021) 13:12
https://doi.org/10.1186/s13321-020-00479-8                                                               Journal of Cheminformatics


 RESEARCH ARTICLE                                                                                                                                            Open Access

Could graph neural networks learn better
molecular representation for drug discovery?
A comparison study of descriptor‑based
and graph‑based models
Dejun Jiang1,2,3†, Zhenxing Wu1†, Chang‑Yu Hsieh4, Guangyong Chen5, Ben Liao4, Zhe Wang1, Chao Shen1,
Dongsheng Cao6*, Jian Wu3* and Tingjun Hou1,2*



  Abstract
  Graph neural networks (GNN) has been considered as an attractive modelling method for molecular property predic‑
  tion, and numerous studies have shown that GNN could yield more promising results than traditional descriptor-
  based methods. In this study, based on 11 public datasets covering various property endpoints, the predictive
  capacity and computational efficiency of the prediction models developed by eight machine learning (ML) algo‑
  rithms, including four descriptor-based models (SVM, XGBoost, RF and DNN) and four graph-based models (GCN,
  GAT, MPNN and Attentive FP), were extensively tested and compared. The results demonstrate that on average the
  descriptor-based models outperform the graph-based models in terms of prediction accuracy and computational
  efficiency. SVM generally achieves the best predictions for the regression tasks. Both RF and XGBoost can achieve reli‑
  able predictions for the classification tasks, and some of the graph-based models, such as Attentive FP and GCN, can
  yield outstanding performance for a fraction of larger or multi-task datasets. In terms of computational cost, XGBoost
  and RF are the two most efficient algorithms and only need a few seconds to train a model even for a large dataset.
  The model interpretations by the SHAP method can effectively explore the established domain knowledge for the
  descriptor-based models. Finally, we explored use of these models for virtual screening (VS) towards HIV and dem‑
  onstrated that different ML algorithms offer diverse VS profiles. All in all, we believe that the off-the-shelf descriptor-
  based models still can be directly employed to accurately predict various chemical endpoints with excellent comput‑
  ability and interpretability.
  Keywords: Graph neural networks, Extreme gradient boosting, Ensemble learning, Deep learning, ADME/T
  prediction


                                                                                             Introduction
*Correspondence: oriental‑cds@163.com; wujian2000@zju.edu.cn;
                                                                                             Molecular property modelling, which assists in hunt-
tingjunhou@zju.edu.cn
†
 Dejun Jiang and Zhenxing Wu are equivalent authors                                          ing for chemicals with desired pharmacological and
1
  Innovation Institute for Artificial Intelligence in Medicine of Zhejiang                   ADME/T (absorption, distribution, metabolism, excre-
University, College of Pharmaceutical Sciences, Zhejiang University,
                                                                                             tion, and toxicity) properties, is one of the most classi-
Hangzhou 310058, Zhejiang, China
3
  College of Computer Science and Technology, Zhejiang University,                           cal cheminformatics tasks [1, 2]. A variety of machine
Hangzhou, China                                                                              learning (ML) approaches, such as Naive Bayes (NB)
6
  Xiangya School of Pharmaceutical Sciences, Central South University,
                                                                                             [3–5], k-Nearest Neighbors (k-NN) [6], logistic
Changsha 410004, Hunan, China
Full list of author information is available at the end of the article                       regression (LR) [7, 8], support vector machine (SVM)

                                           © The Author(s) 2021. This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing,
                                           adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and
                                           the source, provide a link to the Creative Commons licence, and indicate if changes were made. The images or other third party material
                                           in this article are included in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If material
                                           is not included in the article’s Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the
                                           permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit http://creat​iveco​
                                           mmons​.org/licen​ses/by/4.0/. The Creative Commons Public Domain Dedication waiver (http://creat​iveco​mmons​.org/publi​cdoma​in/
                                           zero/1.0/) applies to the data made available in this article, unless otherwise stated in a credit line to the data.
Jiang et al. J Cheminform    (2021) 13:12                                                                               Page 2 of 23




[9–13], random forest (RF), [10, 14, 15] artificial neu-                  Essentially, GNN aims to learn the representations of
ral network (ANN) [13] and more, have been widely                       each atom by aggregating the information from its neigh-
employed in property prediction. More recently, the                     boring atoms encoded by the atom feature vector and
emergence of deep learning (DL) methods has revolu-                     the information of the connected bonds encoded by the
tionized this traditional cheminformatics task due to                   bond feature vector through message passing across the
their extraordinary capacity to learn intricate relation-               molecular graph recursively (Fig. 1), followed by the state
ships between structures and properties [16–23]. The                    updating of the central atoms and read-out operation.
models developed by DL can be roughly classified into                   Then, the learned atom representations can be used for
two categories: descriptor-based models and graph-                      the prediction of molecular properties through the read-
based models [24]. As to descriptor-based DL models,                    out phase [19, 26]. The key feature of GNN is its capacity
molecular descriptors and/or fingerprints commonly                      to automatically learn task-specific representations using
used in traditional quantitative structure–activity rela-               graph convolutions while does not need traditional hand-
tionship (QSAR) models are used as the input, and then                  crafted descriptors and/or fingerprints. The state-of-the-
a specific DL architecture is employed to train a model                 art accuracy of GNN models in property prediction has
[25]. As to graph-based DL models, the basic chemical                   been well represented [17, 24, 27–32]. The representa-
information encoded by molecular graphs is used as the                  tive GNN models and their statistical performances on
input, and then a graph-based DL algorithm, such as                     the MoleculeNet benchmark datasets [32] are summa-
graph neural networks (GNN), is used to train a model.                  rized in Table 1. As we can see, their performances on the
Similar to the convolutions on the regular data such                    benchmark datasets vary from one to another, which may
as images and texts, GNN generalizes this operation                     be attributed to the discrepancies on the model archi-
to the irregular molecular graph that is a natural rep-                 tectures, evaluation methods, training strategies and so
resentation for chemical structures. More specifically,                 on. Recently, a GNN method: Attentive FP, has gained
a graph G = (V, E) can be defined as the connectivity                   increasing attention from the scientific community [27].
relations between a set of nodes (V) and a set of edges                 As shown in Table 1, Attentive FP yields the best pre-
(E). Naturally, a molecule can also be considered as a                  dictions to 6 out of 11 benchmark datasets, including 2
graph consisting of a set of atoms (nodes) and a set of                 regression tasks (ESOL and FreeSolv) and 4 classification
bonds (edges).                                                          tasks (MUV, BBBP, ToxCast and ClinTox), highlighting its




  Fig. 1 The general workflow of GNN in molecular property prediction
                                                                                                                                                                                                                          Jiang et al. J Cheminform




Table 1 The reported GNN models in molecular property prediction
Year   Model         References       Datasets
       Name
                                                                                                                                                                                                                          (2021) 13:12
                                      Regression (RMSE)                               Classification (AUC_ROC)

                                      ESOL            FreeSolv        Lipop           MUVa             HIV              BACE             BBBP             Tox21           ToxCast         SIDER           ClinTox

2019   Attentive     Xiong et al.     0.503 ± 0.076   0.736 ± 0.037   0.578 ± 0.018   0.221 ± 0.047    0.832 ± 0.021    0.850 ± 0.012    0.920 ± 0.015    0.858 ± 0.014   0.805 ± 0.022   0.637 ± 0.017   0.940 ± 0.018
         ­FPb          [27]
2019   D-MPNNc       Yang et al.      0.665 ± 0.052   1.167 ± 0.150   0.596 ± 0.050   0.122 ± 0.020    0.816 ± 0.023    0.878 ± 0.032    0.913 ± 0.026    0.845 ± 0.015   0.737 ± 0.013   0.646 ± 0.016   0.894 ± 0.027
                       [24]
2019   PAGTNd        Chen et al.      0.554 ± 0.060   NA              0.572 ± 0.040   NA               NA               0.880 ± 0.010    0.913 ± 0.030    NA              NA              NA              NA
                       [29]
2019   EIGNNb        Chen et al.      0.653 ± 0.025   1.273 ± 0.137   0.776 ± 0.071   NA               NA               NA               NA               NA              NA              NA              NA
                       [28]
2018   EAGCNb        Shang et al.     NA              0.950 ± 0.140   0.610 ± 0.020   NA               0.830 ± 0.010    NA               NA               0.860 ± 0.010   NA              NA              NA
                       [30]
2018   AGCN          Li et al [72].   NA              NA              NA              NA               NA               NA               NA               0.802           0.703           0.592           0.868
2017   GCb           Wu et al. [32]   0.970 ± 0.010   1.400 ± 0.160   0.655 ± 0.036   0.046 ± 0.031    0.763 ± 0.016e   0.783 ± 0.014e   0.690 ± 0.009e   0.829 ± 0.006   0.716 ± 0.014   0.638 ± 0.012   0.807 ± 0.047
2017   Weaveb        Wu et al. [17,   0.610 ± 0.070   1.220 ± 0.280   0.715 ± 0.035   0.109 ± 0.028    0.703 ± 0.039e   0.806 ± 0.002e   0.671 ± 0.014e   0.820 ± 0.010   0.742 ± 0.003   0.581 ± 0.027   0.832 ± 0.037
                      32]
2017   DAGb          Wu et al. [32]   0.820 ± 0.080   1.630 ± 0.180   0.835 ± 0.039   NA               NA               NA               NA               NA              NA              NA              NA
2017   MPNNb         Wu et al. [32]   0.580 ± 0.030   1.150 ± 0.120   0.719 ± 0.031   NA               NA               NA               NA               NA              NA              NA              NA
2017   NA            Li et al [31]    NA              1.112           NA              NA               0.851            NA               NA               0.854           0.768           NA              NA

All the results were taken from the corresponding publication directly under the single model pattern and the best model for each dataset were italic
a
  Model built on MUV was evaluated by AUC-PRC (the area under precision-recall curve); bAverage performance of 3 times independent runs with the standard deviation; cAverage performance of 10 times independent
runs with the standard deviation except for HIV, and HIV is the average performance of 3 times independent runs with the standard deviation; dAverage performance of 10 times independent runs with the standard
deviation; eModel was evaluated in scaffold splitting rather than random splitting; NA not available




                                                                                                                                                                                                                          Page 3 of 23
Jiang et al. J Cheminform   (2021) 13:12                                                                        Page 4 of 23




impressive performance in modelling a variety of chemi-        and MPNN) and a state-of-the-art graph-based model
cal properties in comparison with several other graph-         (Attentive FP) were used as the graph-based model base-
based methods. A majority of those studies claimed that        lines, and the informationized molecular graph using
graph-based models are typically superior or comparable        atom-level or bond-level features were taken as the input.
to traditional descriptor-based models [24, 30–35], and        Both of the predictability and computability of these
only a few studies gave the opposite conclusions [36].         models were assessed. The results illustrate that the com-
For example, in 2017, Wu et al. reported MoleculeNet,          putational cost of the descriptor-based models is far less
a large benchmark for molecular machine learning, and          than that of the graph-based model baselines, and the
the evaluation results illustrated that graph-based meth-      descriptor-based models generally yield more promising
ods outperformed descriptor-based methods on most              predictions than the graph-based methods. More con-
datasets [32]. Similarly, in 2019, Yang et al. introduced a    cretely, SVM generally performs best on the regression
novel GNN framework named directed message passing             tasks. Both RF and XGBoost are reliable classifiers for the
neural networks (D-MPNN), and the extensive evalua-            classification tasks, but the graph-based models, such as
tion on a large dataset collection indicated that D-MPNN       GCN and Attentive FP, can also show excellent perfor-
consistently matched or outperformed descriptor-based          mance on some tasks. In terms of computational cost,
methods on most datasets [24]. More recently, Korolev          XGBoost and RF are efficient and they only need a few
et al. reported a universal graph convolutional networks       seconds to train a model even for a large dataset. Moreo-
(GCN) architecture for the predictions of various chemi-       ver, the established descriptor-based models were inter-
cal endpoints [33], and the application of GCN illustrated     preted by the Shapley additive explanations (SHAP), and
that its performance was comparable to state-of-the-art        the important descriptors and structural features learned
ML algorithms such as SVM, RF, and gradient boosting           by the prediction models were highlighted. Finally, the
decision trees (GBDT).                                         developed ML models were used to conduct a virtual
  In most of these reported studies, traditional ML            screening (VS) study toward human immunodeficiency
models such as LR, RF, SVM (especially ‘gold stand-            virus (HIV), and the results indicate that different ML
ard’ RF) [31, 37] were employed to develop the predic-         models offer varied performance in identifying poten-
tion models based on a set of individual fingerprints          tial HIV inhibitors. All in all, we believe that the ready-
(especially Extended Connectivity Fingerprints, ECFP)          made and light-weight descriptor-based models can
[31–33]. However, it is well known that the performance        reach better or comparable accuracy, computability, and
of descriptor-based models is highly depending on the          interpretability to the highly complicated and specialized
descriptors used in training and many previous studies         graph-based DL models.
have highlighted that ML models only based on molec-
ular fingerprints are not such well-performing [4, 5, 38,      Materials and methods
39]. In addition, little attention was paid to several newly   Datasets
state-of-the-art ML algorithms, such as XGBoost and            To well compare the performance of descriptor-based
LightGBM, which have illustrated great potentials for          and graph-based models, the dataset collection related
modelling various molecular properties [39–42]. Accord-        to drug discovery used by Attentive FP was also adopted
ingly, the conclusion that graph-based methods outper-         in this study [27]. This dataset collection contains 11 dif-
form traditional descriptor-based methods still remains        ferent datasets originally reported in MoleculeNet for a
controversial.                                                 variety of chemical endpoints [32]. In the study reported
  The present study attempts to give a comprehensive           by Xiong et al. [27], the molecules that could not be suc-
evaluation of descriptor-based and graph-based models          cessfully processed by RDKit [43] or the Attentive FP
on 11 public datasets with different property endpoints.       model were excluded from the original datasets. The
Four ML algorithms were used to develop the descriptor-        details of those datasets are summarized in Table 2.
based models, including SVM, extreme gradient boost-           Here, three datasets were used for the regression tasks,
ing (XGBoost), RF and deep neural networks (DNN).              including ESOL, FreeSolv, and Lipop, and the remain-
In order to better represent the chemical and structure        ing eight datasets were used for the classification tasks,
features of the molecules for the descriptor-based mod-        which can be further divided into the single-task datasets
els, the combination of one set of molecular descriptors       (ESOL, FreeSolv, Lipop, HIV, BACE, and BBBP) and the
(206 MOE 1-D and 2-D descriptors) and two sets of fin-         multi-task datasets (CilnTox, SIDER, Tox21, ToxCast,
gerprints (881 PubChem fingerprints and 307 substruc-          and MUV). Notably, we found that, in the ToxCast multi-
ture fingerprints) were considered, and such molecular         task datasets, some subdatasets are extremely imbal-
representations are also commonly seen and easily acces-       anced (the ratio of two classes is higher than 50) or quite
sible. Three typical GNN architectures (GCN, GAT               small (the number of compounds is smaller than 500).
Jiang et al. J Cheminform     (2021) 13:12                                                                                                Page 5 of 23




Table 2 The detailed information of the datasets used in this study
Datasets Task Type          Compounds Tasks Metric           Descriptions

ESOL       Regression       1127              1   RMSE       Water solubility for organic small molecules
FreeSolv   Regression        639              1   RMSE       Hydration free energy of small molecules in water
Lipop      Regression       4200              1   RMSE       Octanol/water distribution coefficient (logD at pH = 7.4)
HIV        Classification 40748               1   AUC-ROC Inhibition to HIV replication
BACE       Classification   1513              1   AUC-ROC Inhibition to human β-secretase 1 (BACE-1)
BBBP       Classification   2035              1   AUC-ROC Binary labels of blood–brain barrier penetration
ClinTox    Classification   1475              2   AUC-ROC Qualitative data of drugs approved by the FDA and those that have failed clinical trials for
                                                           toxicity reasons
SIDER      Classification   1366             27   AUC-ROC Database of marketed drugs and adverse drug reactions (ADR), grouped into 27 system
                                                           organ classes
Tox21      Classification   7811             12   AUC-ROC Qualitative toxicity measurements on 12 biological targets, including nuclear receptors
                                                           and stress response pathways
ToxCast    Classification   8539        182       AUC-ROC Toxicology data for a large library of compounds based on in vitro high-throughput
                                                            screening, including experiments on over 600 tasks
MUV        Classification 93087              17   AUC-PRC Subset of PubChem BioAssay by applying a refined nearest neighbor analysis, designed for
                                                            the validation of virtual screening techniques



Apparently, it seems reluctant to include these subdata-                      radical electrons, hybridization, aromaticity, hydrogens,
sets for the development and assessment of ML models                          chirality and chirality type) and four kinds of bond fea-
because of biased evaluation metric or insufficient train-                    tures (i.e., bond type, conjugation, ring, and stereo). Most
ing data, especially for traditional ML methods. One                          of them were encoded into a molecular graph in a one-
of the strengths for graph-based models is that multi-                        hot manner and subsequently the encoded molecular
task learning can be applied for such highly imbalanced                       graph was used as the input. The more details about the
subdatasets and the corresponding statistics may be                           molecular representations for graph-based models are
improved in comparison with traditional ML methods,                           available in the publication [27].
but the prediction performances for such highly unbal-                          All the molecules were minimized using the MMFF94
anced subdatasets are not so convinced. Therefore, for                        force field in MOE (Version: 2015.1001) with the default
the sake of fairness and simplification, such subdatasets                     parameters. Then, the expert-crafted descriptors and
were excluded directly, leading to the number of the tasks                    fingerprints were computed to develop the descriptor-
for ToxCast is 182, not the original number of 617. All                       based models. To comprehensively represent molecular
the assessed ML models were evaluated based on the                            structures, 206 MOE 1-D and 2-D descriptors and two
same remaining 182 ToxCast tasks, and we believe that                         sets of fingerprints, including 881 PubChem fingerprints
the results can still make sense.                                             (PubchemFP) and 307 substructure fingerprints (SubFP),
                                                                              were used. The MOE descriptors were calculated by MOE
Molecular representation                                                      (Version: 2015.1001), and the two sets of fingerprints
Graph-based methods are capable of learning molecu-                           were calculated by PaDEL-Descriptor (Version: 2.1). [44]
lar representations by operating the convolutions on                          Prior to the development of the descriptor-based models,
the encoded molecular graphs directly. In the graph                           all the molecular features were pretreated as follows: (1)
representation for a molecule, the connectivity relation                      the features with missing values and extremely low vari-
between atoms is represented by a graph G = (V, E). Here,                     ance (< 0.05) were removed; (2) the feature that has a high
the nodes V are represented by the node feature vector Xv                     correlation (r > 0.95) with another feature was removed;
consisting of a series of atomic features and the edges E                     (3) the retained features were normalized to the mean
are represented by the edge feature vector Ekm consisting                     value of 0 and variance of 1.
of a series of bond features, where the subscript km indi-
cates that atoms k and m are bonded. Followed by pre-                         Machine learning algorithms
vious studies [27], almost all the easily accessible atom/                    As one of the most classic cheminformatics problems,
bond-level features were exhausted to comprehensively                         molecular property prediction has made considerable
squeeze chemical information into molecular graph for                         progress over the last decade due to the application of
graph-based models, where include nine kinds of atomic                        new ML methods represented by deep learning and
features (i.e., atom symbol, atom degree, formal charge,                      ensemble learning [25, 40, 45, 46]. In this study, four
Jiang et al. J Cheminform   (2021) 13:12                                                                          Page 6 of 23




representative ML algorithms (i.e., DNN, SVM, XGBoost           split finding technique for efficient training on sparse
and RF) were used to develop the descriptor-based mod-          data, etc. [51]. XGBoost has gained extensive attention
els, and four representative graph-based methods (i.e.,         in the property prediction due to its significant predic-
MPNN, GCN, GAT and Attentive FP) were employed to               tive power and low computational cost [42, 52, 53]. In
develop the graph-based models.                                 the training of XGBoost, the following hyper-parameters
                                                                were optimized: learning_rate (0.01 to 0.2), gamma (0 to
Deep neural networks (DNN)                                      0.2), min_child_weight (1 to 6), subsample (0.7 to 1.0),
As one of the typical DL algorithms, DNN has an input           colsample_bytree (0.7 to 1.0), max_depth (3 to 10) and
layer, an output layer, and many hidden layers. DNN is          n_estimators (50, 100, 200, 300, 400, 500, 1000).
composed of many individual neurons [16, 25]. Each neu-
ron in DNN aggregates information from its connected            Random forest (RF)
neurons and then the aggregated information is activated        Random forest is another representative ensemble learn-
by a non-linear activation function. Such manifestations        ing ML algorithms. It constructs a strong classifier or
mimick the behavior of biological neural networks. All          regressor by an ensemble of individual decision trees
the operations in DNN aim to learn intricate and rap-           under the frame of bagging and makes predictions by
idly-varying non-linear functions and extract a hierar-         majority vote or averaging of multiple decision trees [10,
chy of useful features from the input [18]. In this study,      15]. In the implementation of RF algorithm, sample per-
three hidden layers feed-forward neural networks were           turbation via bootstrap sampling of the training data and
employed, and the following key hyper-parameters were           feature perturbation via random feature subset selection
optimized: L2 regularization (0 to 0.01), dropout rate (0.0     are introduced to improve the diversity of base learner
to 0.5) and neurons for each hidden layer (64, 128, 256,        (decision trees), which corrects for the overfitting habit
512). The other important hyper-parameters were fixed:          of decision trees and subsequently enhances the gener-
ReLU function that has been recommended by many pre-            alization ability of RF. In the training of RF, the following
vious studies was used as the activation function [25, 47],     hyper-parameters were optimized: n_estimators (10, 50,
and the optimizer was set to an adaptive learning rate          100, 200, 300, 400, 500), max_depth (3 to 12), min_sam-
algorithm: Adadelta [48].                                       ples_leaf (1, 3, 5, 10, 20, 50), min_impurity_decrease (0 to
                                                                0.01) and max_features (‘sqrt’, ‘log2’, 0.7, 0.8, 0.9).
Support vector machine (SVM)
SVM is one of the most popular ML approaches and it is          Message passing neural networks (MPNN)
appropriate for both classification and regression [9, 49,      MPNN is a common framework for GNN that was used
50]. It is also capable of dealing with both linearly separa-   for chemical prediction in 2017 by Gilmer et al. [54], and
ble and linearly inseparable problems. For linearly insep-      it has shown versatility in many applications such as nat-
arable feature space, the kernel trick is needed to map the     ural language processing, image segmentation, chemical/
original feature space onto a new higher separable linear       molecular graphs, and so on. Many recently proposed
space. The basic objective of SVM is to find the optimal        GNN architectures for molecular property prediction
hyperplane in the feature space that can maximize the           can be formulated in this flexible framework [24, 26, 34,
distance between the data points and hyperplane, and            37]. In theory, MPNN operates the convolutions on undi-
the discriminant results generated from this optimal            rected molecular graphs G = (V, E) with node features
hyperplane should be insensitive to small perturbation of       Xv and edge features Ekm. The forward propagation of
training samples. Here, the commonly used radial basis          MPNN has two phases: message passing phase and read-
function (RBF) was used as the kernel and the following         out phase. The message passing phase transmits infor-
main hyper-parameters were optimized: C (0.1 to 100)            mation across the molecular graph to learn a molecular
and gamma values (0 to 0.2).                                    embedding using the message functions Mt and node
                                                                updating functions Ut, and the readout phase computes a
Extreme gradient boosting (XGBoost)                             feature vector for the whole molecular graph using some
XGBoost is one of the most representative ensemble              readout functions R to model the properties of inter-
learning ML algorithms under the frame of gradient              est. More mathematical details are available in the study
boosting [51]. Compared with traditional gradient boost-        reported by Gilmer et al. [54] In the training of MPNN,
ing, several algorithm optimizations were introduced to         the following hyper-parameters were optimized: L2 regu-
XGBoost, such as minor improvement in the loss func-            larization (0, 10e-8, 10e-6, 10e-4), learning rate (10e-2.5,
tion by penalizing the complexity of the model, introduc-       10e-3.5, 10e-1.5), dimension of node feature in hidden
tion of shrinkage and column subsampling for further            layers (64, 32, 16), dimension of edge feature in hidden
preventing over-fitting, employment of sparsity-aware           layers (64, 32, 16), and number of set2set layers (2,3,4).
Jiang et al. J Cheminform   (2021) 13:12                                                                                 Page 7 of 23




The number of message passing steps and set2set steps                   optimized for each task: L2 regularization (0, 10e−8,
were fixed to 6.                                                        10e−6, 10e−4), learning rate (10e−2.5, 10e−3.5,
                                                                        10e−1.5), dimension of GAT hidden layers ([128, 128],
Graph convolutional networks (GCN)                                      [256, 256], [128, 64], [256, 128]), dimension of FNN clas-
To date, various GCN frameworks and variants have                       sifier (64, 128, 256), and the number of attention heads
been proposed, and the most classical GCN model was                     ([2, 2], [3, 3], [4, 4], [3, 4], [2, 3]).
introduced by Kipf et al. in 2017 [55]. Mathematically, it
follows the propagation rule: H (l+1) = σ D̂− 2 ÂD̂− 2 H (l) W (l) ,   Attentive FP
                                              1       1



where H (l) and W (l) denote the l th neural networks layer             Attentive FP, proposed by Xiong et al. [27] is a state-of-
and its corresponding learnable parameters, respectively.               the-art GNN model for molecular property prediction.
σ represents a non-linear activation function. Generally,               In Attentive FP, the recursive neural networks (RNN)
D and A are the degree matrix and adjacency matrix,                     was employed to agglomerate the structural informa-
respectively, Â = A + I where I is the identity matrix,                tion encoding in molecular graph from nearby to dis-
and D̂ is the diagonal node degree matrix of Â. The                    tant and update the state of centered atom. Moreover, a
                    1     1
design of the D̂− 2 ÂD̂− 2 term is intended to add a self-             graph attention mechanism was introduced to allow the
connection to each node and keep the scale of the feature               model to focus on the most relevant parts of the input.
vectors. From the message passing point of view, it can                 The results reported by Xiong et al. illustrated that Atten-
also be ascribed to the following two step: (1): aggregate              tive FP can achieve state-of-the-art predictions to a wide
neighbors’ information hv to produce an intermediate                    range of molecular properties (Table 1) [57]. The main
representation ĥu; (2) transform the aggregated represen-              hyper-parameters for Attentive FP include num_layers
tation ĥu with a linear 
                         projection
                                  followed by a non-line-              (the number of attentive layers for atom embedding),
arity activation: hu = σ Wu ĥu . In this study, the vanilla            num_timesteps (the number of attentive layers for mol-
                                                                        ecule embedding), graph_feat_size (fingerprint dimen-
GCN model proposed by Kipf et al. was used and the fol-
                                                                        sion), L2 regularization, learning rate, and dropout rate.
lowing hyper-parameters were optimized: L2 regulariza-
                                                                        Here, all those main hyper-parameters were optimized:
tion (0, 10e−8, 10e−6, 10e−4), learning rate (10e−2.5,
                                                                        L2 regularization (0, 10e-8, 10e-6, 10e-4), learning rate
10e−3.5, 10e−1.5), dimension of FNN classifier (64, 128,
                                                                        (10e-2.5, 10e-3.5, 10e-1.5), num_layers (2, 3, 4, 5, 6),
256), and dimension of GCN hidden layers ([128, 128],
                                                                        num_timesteps (1, 2, 3, 4, 5), dropout (0, 0.1, 0.3, 0.5),
[256, 256], [128, 64], [256, 128]).
                                                                        and graph_feat_size (50, 100, 200, 300).
                                                                          For the development of the four descriptor-based
Graph attention network (GAT)
                                                                        models, the DNN algorithm was implemented in the
GAT is an extension of the vanilla GCN model, and the
                                                                        PyTorch package (Version: 1.3.1 + cu92) of Python (Ver-
biggest distinction between vanilla GCN and GAT is the
                                                                        sion: 3.6.5 × 64), and the XGBoost (Version: 0.80), RF
way of neighboring information aggregation. In the
                                                                        and SVM algorithms were implemented in the scikit-
vanilla GCN model, the graph convolution operation
                                                                        learn package (Version: 0.20.1) of Python [58]. All the
aggregates the normalized sum of neighboring informa-
                                                                        four graph-based models were implemented by the Deep
tion. In the GAT, attention mechanisms by specifying dif-
                                                                        Graph Library (DGL) package (Version: 0.4.1) using
ferent weights to different nodes are introduced and the
                                                                        PyTorch as the backend of Python [59].
corresponding graph convolution operation aggregates
the weighed sum ofneighboring information       in a formu-
           (l+1)                 (l)   (l) H (l) , where α (l) is       Model training, optimization and evaluation protocols
lation: Hi
                     
                 =σ            α     W
                        j∈N (i) ij          i             ij            In the first stage, the same training, validation and test
the normalized attention score between node i and node                  sets at a ratio of 8:1:1 used by Attentive FP were also
j in the l th graph convolution layer. W , N (i) and σ are              used in our study (Additional file 1 generated from the
learnable weight matrix, the neighbors of node i , and                  source code provided in the github). For the assessed
non-linear activation function respectively. The calcula-               ML algorithms, the prediction on the validation set
tion of the attention score and other details can be refer-             was used to guide the optimization of hyper-param-
ence to the corresponding publication [56]. The                         eters. The Tree of Parzen Estimators (TPE) algorithm
application of attention mechanisms in the graph convo-                 was used to identify the best hyper-parameters for dif-
lution can force the model to learn the most meaningful                 ferent ML models in 50 evaluations (Here four graph-
parts in neighbors and local environment and it has                     based models on the HIV and MUV datasets were in
gained preferable performance in comparison with other                  30 evaluations due to the high computation overhead).
usual GCN architectures [27, 34, 56]. In the training of                The TPE algorithm is an optimization algorithm under
GAT model, the following key hyper-parameters were                      the sequential model-based global optimization frame
Jiang et al. J Cheminform   (2021) 13:12                                                                      Page 8 of 23




and capable of finding ideal hyper-parameters only           Model interpretation
through a few objective function evaluations. TPE was        ML algorithms usually function as a “black-box”, and
implemented by the hyperopt package (Version: 0.2)           how to interpret these complicated ML models remains
in Python (Version: 3.6.5 × 64) [60]. Then, in the sec-      a big challenge. Several interpretation methods have
ond stage, in order to alleviate the effect of the ran-      been proposed to uncover the “black-box” essence of
domness of data splitting, 50 independent runs with          ML algorithms and they can be roughly classified into
different random seeds for data splitting (training/vali-    two major categories: model-specific and model-agnos-
dation/test = 8:1:1) were performed to evaluate each         tic strategies. The model-specific strategies are relevant
ML model in a more reliable way. Similarly, four graph-      to the specific structure of a model, such as the fea-
based models on the HIV and MUV datasets were in a           ture weights for the simplistic linear model and feature
20 independent runs due to the high computation over-        importance determined by Gini index for RF model.
head, and the optimized hyper-parameters determined          One of the strengths for the model-agnostic strategies
in the first stage were straightly adopted. For avoiding     is that they do not depend on the specific model archi-
overfitting and tremendous time consumption, all the         tecture and can mitigate the necessity to balance model
neural network (NN)-based model (i.e. DNN, GCN,              performance and interpretability [62, 63]. Some model-
GAT, MPNN and Attentive FP) were trained in an early         agnostic strategies such as sensitivity analysis have
stopping way for all tasks if no validation performance      been applied in model interpretation but it becomes
improvement was observed in successive 50 epochs,            inefficient with the increase of model dimensionality
and followed by the previous DNN hyper-parameter             [64, 65].
recommendations [25, 61], the maximum epoch was                 Here, a recently-developed model-agnostic inter-
set as an empirical value of 300 for all the task. The       pretation framework called SHapley Additive exPla-
additional check of the training logs also proved that       nations (SHAP) was employed to interpret the ML
this empirical value is enough to learn representative       models due to its both local and global interpretability
parameters for NN-based models. The training batch           [66]. SHAP method was inspired from the game theory
for most tasks was set as 128. However, this number          and the corresponding SHAP value was employed to
was also merely empirical and could change depending         quantify the contributions of single players to a col-
on the complexity of model and data volume. All the          laborative game [65]. Some published studies have
model training and evaluation scripts were available in      demonstrated that SHAP method has high potential
Additional file 2.                                           in understanding arbitrary complicated ML models
  According to the recommendations of MoleculeNet            [39, 65]. In a more specific way, this method defines an
benchmarks [32], the classification models were evalu-       explanation model that belongs  to a linear
                                                                                                       function       of
                                                                                                                ′
ated by the area under the receiver operating charac-        binary variables: f (x) ≈ g z ′ = ∅0 + M       ∅ z
                                                                                                         i=1 i i  , where
teristic curve (AUC-ROC) for the classification tasks        z ′ ∈ {0, 1}M denotes the absence (0) or presence (1) of
except the maximum unbiased validation (MUV) data-           a certain descriptor, and M is the number of molecular
set, which was evaluated by the area under precision-        descriptors. ∅i is the so-called SHAP value, and similar to
recall curve (AUC-PRC) due to its extreme biased data        previous descriptions, it measures the impact of the pres-
distribution. The regression models were evaluated by        ence or absence of a descriptor on the model
                                                                                                        output, and
root mean square error (RMSE). In a more diverse eval-       the sum of all descriptor attributions g z ′ approximates
uation, we also considered mean absolute error (MAE)         the output f (x) of the original model. More details about
and R-Square (R2) metrics for regression model. As           this method can be found in the relevant publications
shown in Table 2, five datasets contain more than one        [39, 65]. The SHAP method was implemented in the shap
task. The multi-task learning was applied in the devel-      package (Version: 0.35.0) of Python software (Version:
opment of the five NN-based models including DNN,            3.6.5 x64).
GCN, GAT, MPNN and Attentive FP for each multi-
task dataset, and the average performance across mul-        Washing of the benchmark datasets
tiple tasks was reported. However, it is not practical to    Data quality is one of the fundamental questions in
generalize the multi-task learning to traditional descrip-   cheminformatics and the incorrect or inappropri-
tor-based models (i.e. SVM, XGBoost, and RF). In this        ate structures contained in datasets would hinder
case, each multi-task dataset was split into multiple        the effort of developing reliable prediction models.
single-task datasets and the individual descriptor-based     Here we found that some salts, inorganics, counte-
model on each single dataset was trained, and then the       rions, solvents, mixtures and even duplicates with
average performance was reported in a similar way.           inconsistent labels existing in the datasets provided
Jiang et al. J Cheminform   (2021) 13:12                                                                       Page 9 of 23




by Xiong et al. [27], but we do not remove them                Results and discussion
first for the sake of fairness. The original data was          Performance of descriptor‑based and graph‑based models
reported by Wu et al. and it is apparently unreason-           At the outset, the same training, validation, and test sets
able to use such datasets for model building. In this          for the development of the Attentive FP models were
regard, we developed a python script based on MOE              adopted, and the corresponding statistical results for the
(Version: 2015.1001) and RDKit (Version: 2019.09.1)            six single-task datasets including three regression tasks
to automatically eliminate the incorrect or inappro-           and three classification tasks given by the four descrip-
priate structures from the original datasets with the          tor-based and four graph-based models are summarized
following steps: (1) For the mixtures and compounds            in Table 3 (regression tasks) and Table 4 (classification
containing salts, counterions, and solvents, we used           tasks).
a compromised method of keeping the major com-                   For the regression tasks, one of the graph-based mod-
ponent with the largest number of heavy atoms and              els, Attentive FP, achieves the best statistical perfor-
the retained component was neutralized if possible.            mance on ESOL with the RMSE of 0.471 for the test
This step was accomplished by the sdwash module                set, and the performances of SVM (RMSE = 0.516) and
in MOE and the compounds that cannot be recog-                 DNN (RMSE = 0.553) are slightly worse than it. As we
nized by MOE were eliminated; (2) A molecule was               can see, the performances of three classical graph-based
identified as an inorganics if it does not contain any         models (i.e., GCN, GAT and MPNN) and RF are obvi-
carbon atom and then eliminated from the datasets.             ously unpleasant on this dataset. For FreeSolv, both SVM
Similarly, the compounds that cannot be recognized             and XGBoost offer considerable and comparable per-
by RDKit were also eliminated in this step; (3) Dupli-         formances with RMSE = 0.674 and 0.707 for the test set
cates were identified by the canonical SMILES gener-           respectively, which are slightly better than that of DNN
ated from RDKit. After that, the duplicated records            (RMSE = 0.724). With regard to Lipop, three methods
with inconsistent labels were removed.                         including one graph-based method (Attentive FP) and


Table 3 The performance comparison (RMSE) of the four descriptor-based and four graph-based models on the three
regression datasets (data folds were generated from Attentive FP and the top three model were italic for each dataset)
Dataset             No.            Tasks   Metric         Model                 Training         Validation         Test

ESOL                1127           1       RMSE           SVM                   0.158            0.624              0.516
                                                          XGBoost               0.188            0.511              0.571
                                                          RF                    0.391            0.635              0.631
                                                          DNN                   0.448            0.568              0.553
                                                          GCN                   0.429            0.622              0.598
                                                          GAT​                  0.402            0.518              0.604
                                                          MPNN                  0.467            0.546              0.665
                                                          Attentive FP          0.407            0.479              0.471
FreeSolv             639           1       RMSE           SVM                   0.347            0.423              0.674
                                                          XGBoost               0.106            0.685              0.707
                                                          RF                    0.536            0.932              0.888
                                                          DNN                   0.483            0.527              0.724
                                                          GCN                   0.187            0.526              0.795
                                                          GAT​                  0.496            0.634              0.851
                                                          MPNN                  0.316            0.772              1.050
                                                          Attentive FP          0.529            0.517              0.813
Lipop               4200           1       RMSE           SVM                   0.185            0.552              0.567
                                                          XGBoost               0.145            0.524              0.556
                                                          RF                    0.481            0.625              0.649
                                                          DNN                   0.210            0.553              0.591
                                                          GCN                   0.315            0.573              0.612
                                                          GAT​                  0.409            0.602              0.676
                                                          MPNN                  0.474            0.606              0.662
                                                          Attentive FP          0.282            0.521              0.559
Jiang et al. J Cheminform   (2021) 13:12                                                                         Page 10 of 23




Table 4 The performance comparison (AUC_ROC) of the four descriptor-based and four graph-based models on the three
classification datasets (data folds were generated from Attentive FP and the top three model were italic for each dataset)
Dataset            No.             Tasks     Metric            Model              Training          Validation         Test

HIV                40748           1         AUC_ROC           SVM                1.000             0.821              0.840
                                                               XGBoost            0.999             0.842              0.848
                                                               RF                 0.962             0.805              0.846
                                                               DNN                0.978             0.835              0.858
                                                               GCN                0.994             0.862              0.857
                                                               GAT​               0.997             0.853              0.825
                                                               MPNN               0.968             0.865              0.828
                                                               Attentive FP       0.905             0.852              0.847
BACE                 1513          1         AUC_ROC           SVM                0.976             0.883              0.861
                                                               XGBoost            1.000             0.898              0.889
                                                               RF                 0.989             0.876              0.861
                                                               DNN                0.973             0.921              0.883
                                                               GCN                1.000             0.945              0.876
                                                               GAT​               0.996             0.937              0.848
                                                               MPNN               0.972             0.921              0.848
                                                               Attentive FP       1.000             0.923              0.889
BBBP                 2035          1         AUC_ROC           SVM                0.988             0.922              0.899
                                                               XGBoost            0.977             0.946              0.886
                                                               RF                 0.991             0.929              0.907
                                                               DNN                0.981             0.933              0.856
                                                               GCN                0.997             0.947              0.881
                                                               GAT​               0.999             0.947              0.872
                                                               MPNN               0.944             0.961              0.889
                                                               Attentive FP       0.971             0.952              0.907



two descriptor-based methods (SVM and XGBoost)                 performances on BACE with AUC-ROC = 0.889 for the
achieve similar performances with RMSE ≈ 0.560 for the         test set, and DNN is slightly inferior to them with AUC-
test set and this predictive capability is superior to other   ROC = 0.883 for the test set. For BBBP, both Attentive FP
methods, especially RF, GAT and MPNN. Clearly, the             and RF offer the same predictive ability for the test set
RF and three graph-based models (i.e., GCN, GAT and            with AUC_ROC = 0.907, and SVM gives slightly worse
MPNN) show disappointing predictive capability to the          results with AUC_ROC = 0.899 for the test set.
three regression tasks. On average, SVM achieves the             Next, the performances of the descriptor-based and
best predictions on the test sets of the regression tasks.     graph-based models were further compared on the five
XGBoost and Attentive FP perform similarly but slightly        multi-task datasets including ClinTox, SIDER, Tox21,
worse than SVM.                                                ToxCast, and MUV. As shown in Table 5, it seems also
  As for the three classification tasks including HIV,         struggling to distinguish which type of model is more
BACE and BBBP, it gets puzzled to tell which type of           promising. Here from the overall level, the models that
model, i.e. descriptor-based and graph-based, is supe-         perform well in the aforementioned three classification
rior in the light of statistical results only from one ran-    tasks (i.e. GCN, Attentive FP, XGBoost, RF and DNN)
dom partition. However, it can be observed that three          can still give satisfactory predictions to the five multi-task
descriptor-based models (i.e. XGBoost, RF, and DNN)            datasets. More specifically, for ClinTox, two descriptor-
and two graph-based models (i.e. GCN and Attentive             based models (SVM and RF) and one-graph based model
FP) are more powerful than the other models in general.        (GAT) give more promising predictions than the other
Concretely, GCN and DNN offer almost the same pre-             models. For both SIDER and Tox21, two descriptor-
dictions to HIV with AUC-ROC ≈ 0.857 for the test set,         based models (XGBoost and RF) and one graph-based
and three models including XGBoost, Attentive FP and           model (Attentive FP) share similar and more powerful
RF are slightly worse than them with AUC-ROC ≈ 0.847.          predictions on the corresponding test sets. For MUV,
Besides, XGBoost and Attentive FP give the same                one descriptor-based model (SVM) and two graph-based
Jiang et al. J Cheminform   (2021) 13:12                                                                   Page 11 of 23




Table 5 The performance comparison (AUC_ROC, MUV: AUC_PRC) of the four descriptor-based and four graph-based
models on the five multi-task classification datasets (data folds were generated from Attentive FP and the top three
model were italic for each dataset)
Dataset            No.             Tasks   Metric          Model             Training         Validation         Test

ClinTox              1475            2     AUC_ROC         SVM               0.991            0.879              0.966
                                                           XGBoost           0.997            0.954              0.919
                                                           RF                0.972            0.939              0.964
                                                           DNN               0.993            0.943              0.956
                                                           GCN               0.987            0.967              0.901
                                                           GAT​              0.992            0.965              0.968
                                                           MPNN              0.943            0.950              0.955
                                                           Attentive FP      0.951            0.961              0.944
SIDER                1366           27     AUC_ROC         SVM               0.975            0.683              0.620
                                                           XGBoost           0.930            0.732              0.665
                                                           RF                0.934            0.678              0.659
                                                           DNN               0.939            0.658              0.639
                                                           GCN               0.940            0.697              0.647
                                                           GAT​              0.924            0.681              0.602
                                                           MPNN              0.880            0.666              0.606
                                                           Attentive FP      0.985            0.651              0.670
Tox21                7811           12     AUC_ROC         SVM               0.971            0.946              0.826
                                                           XGBoost           0.990            0.885              0.847
                                                           RF                0.981            0.861              0.858
                                                           DNN               0.941            0.849              0.854
                                                           GCN               0.992            0.857              0.837
                                                           GAT​              0.985            0.844              0.830
                                                           MPNN              0.889            0.833              0.802
                                                           Attentive FP      0.984            0.870              0.847
ToxCast              8539          182     AUC_ROC         SVM               0.987            0.731              0.724
                                                           XGBoost           0.973            0.836              0.773
                                                           RF                0.950            0.811              0.782
                                                           DNN               0.950            0.910              0.909
                                                           GCN               0.969            0.904              0.902
                                                           GAT​              0.975            0.905              0.904
                                                           MPNN              0.860            0.858              0.849
                                                           Attentive FP      0.990            0.921              0.919
MUV                93087            17     AUC_PRC         SVM               0.852            0.080              0.144
                                                           XGBoost           0.730            0.158              0.087
                                                           RF                0.707            0.061              0.091
                                                           DNN               0.030            0.031              0.024
                                                           GCN               0.115            0.063              0.052
                                                           GAT​              0.187            0.113              0.134
                                                           MPNN              0.020            0.017              0.025
                                                           Attentive FP      0.090            0.030              0.141



models (GAT and Attentive FP) offer more promising         NN-based models and 0.760 for three descriptor-based
results on the test set compared with the others.          models). The careful analysis of the Attentive FP source
  To our surprising, five NN-based models including        code suggests that the unreasonable data splitting for
DNN, GCN, GAT, MPNN and Attentive FP yields much           ToxCast may attribute to the over-optimistic predic-
better prediction than three descriptor-based models to    tions of five NN-based models where multi-task learn-
the ToxCast dataset (average AUC-ROC = 0.897 for five      ing was applied. More concretely, it is quite possible that
Jiang et al. J Cheminform   (2021) 13:12                                                                       Page 12 of 23




all positive samples or negative samples may occur for         FP (average AUC_ROC of five NN-based models: 0.897
some columns of the data folds generated from a strongly       to 0.770), demonstrating the over-optimistic predictions
biased subdataset in ToxCast based on the random data          given by five NN-based models based on the original
splitting and the average AUC-ROC cannot be calculated         splitting strategy. Here, it can be found that the average
for such data folds accordingly (AUC-ROC metric cal-           performance of the 50 times independent runs is worse
culation error). In this case, Xiong et al. adopted a com-     than that of the one-time run for the 11 studied data-
promised splitting strategy where a stratified sampling        sets. To our knowledge, many previous studies evaluated
at a ratio of 8:1:1 was individually applied to each single    the ML models by only averaging the performance from
task of ToxCast to generate 182 independent training           three independent runs and their results may be sensitive
sets, validation sets and test sets for 182 different tasks    to the randomness of data splitting [27, 32]. To well illus-
[27]. After that, those independent training/validation/       trate this point, we counted the average performances for
test sets were merged one task by one task in an outer         the top three runs and the worst three runs among the 50
join manner to produce the final training/validation/          times independent runs for XGBoost (Additional file 3:
test set. It is the fact that the aforementioned situation     Table S1). It can be recognized that the average perfor-
(AUC-ROC metric calculation error) was well avoided,           mances for the top three runs and the worst three runs
but the issue raised by such splitting strategy is the over-   have big discrepancies for XGBoost. Therefore, with the
estimated statistical results when multi-task learning was     aim of alleviating the randomness of data splitting, it is
applied because many samples in the final test or valida-      recommended to conduct sufficient independent runs to
tion sets will be included in the final training set. How-     evaluate ML models more reliably.
ever, such situation (over-estimated statistical results)         As shown in the Table 6, it can be recognized that two
was well evaded by descriptor-based model where each           descriptor-based models (SVM and XGBoost) and one
single task was detached to train the model individually       graph-based model (Attentive FP) generally give better
and no duplicated samples could occur in the data folds.       performances than the other models, which is consist-
More details about the data splitting used by Xiong et al.     ent, to some extent, with the findings from the previous
could be found in their webpage [67]. Besides, it is the       one random split. Among them, SVM gives the best pre-
same manner for the splitting of the biased MUV data-          dictions to the ESOL and FreeSolv datasets with average
set in Attentive FP. To our knowledge, a reasonable way        RMSE of 0.569 and 0.852 to the test sets, respectively.
to solve this problem is to change the random seed for         Attentive FP gives the best predictions to the Lipop
data splitting if the randomly generated data folds suf-       dataset with average RMSE of 0.553 to the test set, and
fer from such situation. Hence, the obvious inferiority        SVM and XGBoost are slightly worse than Attentive FP
of three descriptor-based models on ToxCast compared           with RMSE ≈ 0.574. Here, XGBoost offers satisfactory
with five NN-based models may be reasonably explained          but slightly worse predictions to all the three regres-
by the over-optimistic predictions of our NN-based mod-        sion datasets (average RMSE = 0.582, 1.025, and 0.574 to
els (what we will discuss later).                              ESOL, Freesolv, and Lipop respectively) compared with
  Actually, it seems arbitrary to judge which of models        SVM and Attentive FP. In addition, the MAE and R2
is better only based on the statistical results from one-      metrics given by the eight models on the three regres-
time run because of the randomness in data splitting. To       sion tasks were also calculated (Additional file 3: Tables
evaluate the ML models in a more reliable way, 50 times        S2 and S3). As shown in Additional file 3: Table S2 and
independent runs based on different random seeds to            S3, similar conclusions could be drawn where SVM,
split data into 50 different folds of training, validation,    XGBoost and Attentive FP are well-performing regres-
and test sets at the ratio of 8:1:1 were conducted for each    sors and on average SVM is the best one. Here what we
dataset, and the average performance over the 50 folds         found from Table 6 is that the descriptor-based models,
with the corresponding standard deviation was used to          especially SVM, generally show much better training
evaluate the ML models. And the splitting strategy for         set performances in comparison with the graph-based
the ToxCast and MUV datasets was revised. The cor-             models (especially for two smallest datasets FreeSolv
responding statistical results for the 11 studied datasets     and ESOL). However, some graph-based models, espe-
given by eight assessed models are listed in Table 6 (three    cially Attentive FP, are able to reach comparable predic-
regression datasets), Table 7 (three single-task classifi-     tion results to the descriptor-based models for the test
cation datasets) and Table 8 (five multi-task classifica-      sets, implying that the descriptor-based models are more
tion datasets). From the Table 8, it can be observed that      likely to be over-fitted and less generalized compared
the predictions to the randomly split ToxCast datasets         with the graph-based models learnt from small and
(Table 5) are much worse than those to the data gener-         chemically narrow datasets. As for the three single-task
ated by the original splitting strategy used by Attentive      classification datasets shown in Table 7, what we can
Jiang et al. J Cheminform   (2021) 13:12                                                                       Page 13 of 23




Table 6 The performance comparison (average RMSE) of the 50 times independent runs on the three regression datasets
for the eight models. (the top three model were italic for each dataset)
Dataset           No.          Tasks       Metric    Model               Training           Validation         Test

ESOL              1127         1           RMSE      SVM                 0.149 ± 0.005      0.565 ± 0.038      0.569 ± 0.052
                                                     XGBoost             0.224 ± 0.057      0.573 ± 0.048      0.582 ± 0.056
                                                     RF                  0.391 ± 0.008      0.664 ± 0.053      0.663 ± 0.074
                                                     DNN                 0.492 ± 0.061      0.617 ± 0.060      0.670 ± 0.092
                                                     GCN                 0.272 ± 0.049      0.650 ± 0.064      0.708 ± 0.068
                                                     GAT​                0.300 ± 0.093      0.608 ± 0.083      0.658 ± 0.109
                                                     MPNN                0.463 ± 0.074      0.652 ± 0.051      0.700 ± 0.073
                                                     Attentive FP        0.390 ± 0.076      0.535 ± 0.045      0.587 ± 0.065
FreeSolv           639         1           RMSE      SVM                 0.307 ± 0.023      0.804 ± 0.192      0.852 ± 0.171
                                                     XGBoost             0.228 ± 0.168      0.988 ± 0.197      1.025 ± 0.185
                                                     RF                  0.518 ± 0.011      1.129 ± 0.248      1.143 ± 0.230
                                                     DNN                 0.574 ± 0.115      0.840 ± 0.158      1.013 ± 0.197
                                                     GCN                 0.703 ± 0.127      0.872 ± 0.191      1.149 ± 0.262
                                                     GAT​                0.937 ± 0.375      1.079 ± 0.204      1.304 ± 0.272
                                                     MPNN                0.824 ± 0.220      1.130 ± 0.245      1.327 ± 0.279
                                                     Attentive FP        0.720 ± 0.131      0.881 ± 0.207      1.091 ± 0.191
Lipop             4200         1           RMSE     SVM                  0.191 ± 0.005      0.566 ± 0.037      0.577 ± 0.039
                                                    XGBoost              0.191 ± 0.040      0.569 ± 0.033      0.574 ± 0.034
                                                    RF                   0.478 ± 0.003      0.660 ± 0.031      0.659 ± 0.031
                                                    DNN                  0.271 ± 0.068      0.583 ± 0.031      0.608 ± 0.034
                                                    GCN                  0.360 ± 0.081      0.616 ± 0.038      0.664 ± 0.086
                                                    GAT​                 0.372 ± 0.084      0.658 ± 0.037      0.683 ± 0.060
                                                    MPNN                 0.476 ± 0.065      0.640 ± 0.037      0.673 ± 0.038
                                                    Attentive FP         0.309 ± 0.045      0.533 ± 0.033      0.553 ± 0.035



find is that the four descriptor-based models are obvi-         for NN-based models where their performances are sen-
ously superior to the four graph-based models on the            sitive to the hyper-parameters such as the initial param-
BBBP dataset, where the average AUC_ROC of the four             eters and learning rate. Compared with graph-based
descriptor-based models is 0.924 compared with that             models, descriptor-based models such as RF or SVM
of 0.891 for the four graph-based models. Similarly, on         may be more stable for a long time. With regard to the
average the four descriptor-based models can give more          five multi-task datasets shown in Table 8, it can be found
reliable predictions to the BACE dataset where the aver-        that the descriptor-based models, especially XGBoost
age AUC_ROC of the four descriptor-based models is              and RF, achieve better predictions than the graph-based
0.891 compared with that of 0.875 for the four graph-           models on the ClinTox, SIDER and MUV datasets. How-
based models. However, for the larger HIV, it seems             ever, one graph-based model, Attentive FP, achieves the
that the graph-based models are slightly better than            best predictions to the two relatively large toxicity-rele-
the descriptor-based models, implying that inclusion            vant datasets including Tox21 and ToxCast with average
of more samples may be helpful to train a better graph-         AUC_ROC of 0.852 and 0.794 to the test sets, respec-
based model. In some cases, one may need to re-train            tively, which may benefit from the multi-task learning
their ML models with the gradual accumulation of avail-         and larger data volume. Numerous studies demonstrated
able experimental datasets. Such operations can benefit         that multi-task models have advantages over single-task
more to graph-based models due to their data-hungry             models due to their ability to excavate the inconspicuous
essence, but the rapid accumulation of qualitied experi-        hidden relations between different subtasks and trans-
mental datasets is not an easy task. On the contrary, reg-      parently share the learned features among all the tasks
ular re-training of ML models by adding a small number          [57, 68, 69]. Nevertheless, the performance of multi-task
of new compounds one time could be some of routine.             models is highly related to the favorable correlations of
Generally speaking, the optimization of hyper-parame-           individual tasks but such ready-to-use tasks are not so
ters is necessary when re-training ML models, especially        commonly seen in practical drug discovery campaigns.
Jiang et al. J Cheminform   (2021) 13:12                                                                       Page 14 of 23




Table 7 The performance comparison (Average AUC_ROC) of the 50 times independent runs on the three classification
datasets for the eight models. (the top three model were italic for each dataset)
Dataset          No.           Tasks       Metric      Model               Training         Validation        Test

HIV              40748         1           AUC_ROC     SVM                 1.000 ± 0.000     0.825 ± 0.023     0.822 ± 0.020
                                                       XGBoost             0.990 ± 0.012     0.831 ± 0.022    0.816 ± 0.020
                                                       RF                  0.963 ± 0.002     0.819 ± 0.021    0.820 ± 0.016
                                                       DNN                 0.935 ± 0.040     0.825 ± 0.020    0.797 ± 0.018
                                                       GCN                 0.984 ± 0.024     0.852 ± 0.023     0.834 ± 0.025
                                                       GAT​                0.957 ± 0.036     0.841 ± 0.019     0.826 ± 0.030
                                                       MPNN                0.934 ± 0.040     0.828 ± 0.022    0.811 ± 0.031
                                                       Attentive FP        0.928 ± 0.052     0.839 ± 0.022    0.822 ± 0.026
BACE              1513         1           AUC_ROC     SVM                 0.979 ± 0.002     0.891 ± 0.026     0.893 ± 0.020
                                                       XGBoost             0.994 ± 0.010     0.903 ± 0.029    0.889 ± 0.021
                                                       RF                  0.988 ± 0.001     0.896 ± 0.031     0.890 ± 0.022
                                                       DNN                 0.976 ± 0.015     0.916 ± 0.024    0.890 ± 0.024
                                                       GCN                 0.990 ± 0.018     0.921 ± 0.025     0.898 ± 0.019
                                                       GAT​                0.981 ± 0.021     0.916 ± 0.024    0.886 ± 0.023
                                                       MPNN                0.926 ± 0.028     0.876 ± 0.030    0.838 ± 0.027
                                                       Attentive FP        0.970 ± 0.029     0.906 ± 0.033    0.876 ± 0.023
BBBP              2035         1           AUC_ROC     SVM                 0.988 ± 0.002     0.919 ± 0.029    0.919 ± 0.028
                                                       XGBoost             0.995 ± 0.005     0.938 ± 0.022     0.926 ± 0.026
                                                       RF                  0.990 ± 0.001     0.929 ± 0.026     0.927 ± 0.025
                                                       DNN                 0.990 ± 0.010     0.938 ± 0.022     0.922 ± 0.029
                                                       GCN                 0.981 ± 0.018     0.931 ± 0.024    0.903 ± 0.027
                                                       GAT​                0.987 ± 0.016     0.927 ± 0.022    0.898 ± 0.033
                                                       MPNN                0.961 ± 0.024     0.916 ± 0.030    0.879 ± 0.037
                                                       Attentive FP        0.972 ± 0.021     0.922 ± 0.027    0.887 ± 0.032



For the purpose of simplicity, we counted the top three          descriptors to reconstruct the four descriptor-based
models and the corresponding performances based on               models based on the optimal hyper-parameter con-
the results from 50 times independent runs for each              figurations determined in the first evaluation stage. The
dataset. As can be seen from Table 9, the descriptor-            evaluation metrics were also averaged from the 50 times
based model achieves the best predictions to six out of          independent runs (Additional file 3: Table S4). It can
11 datasets including ESOL, FreeSolv, BBBP, ClinTox,             be observed that the performance of the models devel-
SIDER and MUV. Moreover, it can be observed that                 oped based on the remaining descriptors do not show
the top three models of all the datasets were mainly             large difference compared with those developed based
occupied by the descriptor-based models (the ratio is            on the original descriptors. Moreover, we found that
24/33 = 73%), substantiating the more powerful predic-           the descriptor-based models without thse high-related
tive abilities of the descriptor-based models compared           descriptors are still superior to the graph-based models
with the graph-based models. It is possible that the supe-       (Additional file 3: Table S4). Here what we found is that
riority of the descriptor-based models for some datasets         the graph-based models can outperform the descriptor-
(ESOL, FreeSolv, and Lipop) may be partially contrib-            based models on some lager or multi-task datasets such
uted from the descriptors that are highly correlated to          as the HIV, Tox21 and ToxCast datasets, which is in well
the target values (such as the ‘LogS’ descriptor for the         accordance with the previous conclusions where DNN
ESOL dataset). To systematically check this problem, we          excel at larger amounts of data and multi-task learn-
removed the top three descriptors that are highly corre-         ing [68, 69]. However, to build such generalizable and
lated to the target values according to the Pearson’s cor-       robust deep models requires large-scale high-quality
relation coefficients (ESOL: ‘logS’, ‘h_logS’, and ‘SlogP’;      datasets and the datasets in the practical drug discovery
FreeSolv: ‘vsa_pol’, ‘h_emd’ and ‘a_donacc’; Lipop:              campaigns routinely suffer from narrow chemical diver-
‘SlogP’, ‘h_logD’, and ‘logS’) and then used the remaining       sity and insignificant sample sizes [70]. On the ground,
Jiang et al. J Cheminform   (2021) 13:12                                                                    Page 15 of 23




Table 8 The performance comparison (Average AUC_ROC, MUV: Average AUC_PRC) of the 50 times independent runs
on the five multi-task classification datasets for the eight models. (the top three model were italic for each dataset)
Dataset          No.           Tasks       Metric     Model              Training         Validation        Test

ClinTox           1475           2         AUC_ROC    SVM                 0.922 ± 0.001    0.896 ± 0.048    0.888 ± 0.044
                                                      XGBoost             0.985 ± 0.009    0.938 ± 0.035    0.911 ± 0.036
                                                      RF                  0.975 ± 0.003    0.918 ± 0.041    0.911 ± 0.042
                                                      DNN                 0.984 ± 0.014    0.929 ± 0.041    0.884 ± 0.051
                                                      GCN                 0.977 ± 0.020    0.945 ± 0.039    0.895 ± 0.046
                                                      GAT​                0.989 ± 0.010    0.941 ± 0.033    0.888 ± 0.042
                                                      MPNN                0.895 ± 0.056    0.884 ± 0.069    0.847 ± 0.062
                                                      Attentive FP        0.965 ± 0.018    0.943 ± 0.033    0.904 ± 0.043
SIDER             1366          27         AUC_ROC    SVM                 0.953 ± 0.021    0.630 ± 0.025    0.630 ± 0.021
                                                      XGBoost             0.954 ± 0.010    0.694 ± 0.023    0.642 ± 0.020
                                                      RF                  0.932 ± 0.001    0.655 ± 0.024    0.646 ± 0.022
                                                      DNN                 0.814 ± 0.064    0.657 ± 0.029    0.631 ± 0.028
                                                      GCN                 0.902 ± 0.047    0.656 ± 0.021    0.634 ± 0.026
                                                      GAT​                0.865 ± 0.068    0.663 ± 0.024    0.627 ± 0.024
                                                      MPNN                0.741 ± 0.010    0.637 ± 0.030    0.598 ± 0.031
                                                      Attentive FP        0.834 ± 0.103    0.657 ± 0.024    0.623 ± 0.026
Tox21             7811          12         AUC_ROC    SVM                 0.972 ± 0.001    0.821 ± 0.013    0.817 ± 0.009
                                                      XGBoost             0.989 ± 0.005    0.857 ± 0.009    0.836 ± 0.010
                                                      RF                  0.981 ± 0.001    0.840 ± 0.010    0.838 ± 0.011
                                                      DNN                 0.920 ± 0.022    0.849 ± 0.012    0.840 ± 0.014
                                                      GCN                 0.961 ± 0.019    0.846 ± 0.013    0.836 ± 0.016
                                                      GAT​                0.946 ± 0.025    0.842 ± 0.013    0.835 ± 0.014
                                                      MPNN                0.896 ± 0.023    0.826 ± 0.014    0.809 ± 0.017
                                                      Attentive FP        0.939 ± 0.021    0.859 ± 0.012    0.852 ± 0.012
ToxCast           8539         182         AUC_ROC    SVM                 0.982 ± 0.007    0.723 ± 0.005    0.722 ± 0.006
                                                      XGBoost             0.976 ± 0.002    0.800 ± 0.004    0.774 ± 0.004
                                                      RF                 0.949 ± 0.000     0.783 ± 0.005    0.782 ± 0.005
                                                      DNN                 0.900 ± 0.021    0.797 ± 0.017    0.786 ± 0.019
                                                      GCN                 0.891 ± 0.020    0.784 ± 0.019    0.770 ± 0.016
                                                      GAT​                0.881 ± 0.021    0.782 ± 0.018    0.768 ± 0.018
                                                      MPNN                0.802 ± 0.033    0.746 ± 0.022    0.731 ± 0.021
                                                      Attentive FP        0.921 ± 0.037    0.804 ± 0.020    0.794 ± 0.017
MUV              93087          17         AUC_PRC    SVM                 0.834 ± 0.046    0.107 ± 0.036    0.112 ± 0.045
                                                      XGBoost             0.646 ± 0.064    0.095 ± 0.039    0.068 ± 0.028
                                                      RF                  0.704 ± 0.019    0.053 ± 0.024    0.061 ± 0.032
                                                      DNN                 0.027 ± 0.028    0.030 ± 0.031    0.021 ± 0.030
                                                      GCN                 0.182 ± 0.012    0.067 ± 0.030    0.061 ± 0.034
                                                      GAT​                0.151 ± 0.078    0.062 ± 0.028    0.057 ± 0.030
                                                      MPNN                0.011 ± 0.005    0.024 ± 0.022    0.016 ± 0.010
                                                      Attentive FP        0.066 ± 0.052    0.040 ± 0.034    0.038 ± 0.024




we believe that the descriptor-based models can be still        the traditional descriptor-based models generally out-
widely used and give reliable predictions in the drug dis-      perform the state-of-the-art graph-based models. Among
covery campaigns.                                               them, SVM is the best algorithm in modelling regression
  In conclusion, regardless of the statistical results on       tasks. Both RF and XGBoost can be well-performing in
the same data folds used by Attentive FP or a more reli-        modelling classification tasks, and some graph-based
able 50 times independent runs, what we found is that           models, such as Attentive FP and GCN, can outperform
Jiang et al. J Cheminform          (2021) 13:12                                                                                                    Page 16 of 23




Table 9 The top three model and corresponding performances based on the results from 50 times independent
runs for each dataset. (the descriptor-based models were colored as italic and the graph-based model were colored
as undeline)
Dataset          No.              Tasks       Metric           Top 1                                   Top 2                         Top 3

ESOL              1127              1         RMSE             SVM (0.569 ± 0.052)                     XGBoost (0.582 ± 0.056)       Attentive FP (0.587 ± 0.065)
FreeSolv           639              1         RMSE             SVM (0.852 ± 0.171)                     DNN (1.013 ± 0.197)           XGBoost (1.025 ± 0.185)
Lipop             4200              1         RMSE             Attentive FP (0.553 ± 0.035)            XGBoost (0.574 ± 0.034)       SVM (0.577 ± 0.039)
HIV              40748              1         AUC_ROC          GCN (0.834 ± 0.025)                     GAT (0.826 ± 0.030)           SVM (0.822 ± 0.020)
BACE              1513              1         AUC_ROC          GCN (0.898 ± 0.019)                     SVM (0.893 ± 0.020)           RF (0.890 ± 0.022)
BBBP              2035              1         AUC_ROC          RF (0.927 ± 0.025)                      XGBoost (0.926 ± 0.026)       DNN (0.922 ± 0.029)
ClinTox           1475              2         AUC_ROC          XGBoost (0.911 ± 0.036)                 RF (0.911 ± 0.042)            Attentive FP (0.904 ± 0.043)
SIDER             1366             27         AUC_ROC          RF (0.646 ± 0.022)                      XGBoost (0.642 ± 0.020)       GCN (0.634 ± 0.026)
Tox21             7811             12         AUC_ROC          Attentive FP (0.852 ± 0.012)            DNN (0.840 ± 0.014)           RF (0.838 ± 0.011)
ToxCast           8539            182         AUC_ROC          Attentive FP (0.794 ± 0.017)            DNN (0.786 ± 0.019)           RF (0.782 ± 0.005)
MUV              93087             17         AUC_PRC          SVM (0.112 ± 0.045)                     XGBoost (0.068 ± 0.028)       RF (0.061 ± 0.032)



the descriptor-based model on some larger or multi-task                                Here, we summarized the training speed of the four
datasets.                                                                           descriptor-based and four graph-based models on the six
                                                                                    single-task datasets (Table 10), and the training speed was
Computational consumption of different ML algorithms                                evaluated by the mean wall-clock time (seconds) from
It is worthwhile mentioning that an optimal predictive                              five independent runs where each run is to fit one corre-
model should have a good balance between prediction                                 sponding model using the corresponding optimal hyper-
accuracy and computational efficiency. As we all know, the                          parameters. It is worthwhile that the training speed of
run time complexity of SVM is quadratic to the number of                            ML models can partly depend on the used hyper-param-
training data [36]. As can be seen from Table 10, it takes                          eters, such as the hidden layers of DNN, the trees of RF
a few seconds (average wall-clock time) to fit a model for                          model and the graph convolution layers of GNN model.
the tasks whose data size is less than 4000. However, the                           In this study, the training speed of all the ML models
average wall-clock time is centupled when fitting the larg-                         were evaluated under the corresponding optimal hyper-
est HIV dataset (data size of 40,748). That is to say, SVM is                       parameters determined in the first stage of performance
a good choice in dealing with small to medium datasets,                             comparison. In addition, we shall emphasize that we are
but it will be frustrated when dealing with large datasets.                         not analyzing the time and space complexity of different
To some extent, the same problem exists for the NN-based                            algorithms theoretically but intend to provide intuitive
methods, which highly depend on the acceleration of                                 and touchable elapsed time of different algorithms under
graphics processing units (GPU) cards. However, XGBoost                             the affordable computational resources. All the compared
and RF provide a parallel tree training with high efficiency,                       algorithms were implemented by the recognized python
and one of their strengths is the speed [40].                                       packages (i.e., scikit-learn, PyTorch and PyTorch-based


Table 10 The mean wall-clock time (seconds) for the six single-task datasets given by the four descriptor-based and four
graph-based models
Dataset                  SVMa             XGBoostb         RFb             DNNc             GCNd               GAT​d             MPNNd           Attentive ­FPd

FreeSolv (639)             0.17            0.209             1.429           6.27             18.458             29.37             77.85          20.927
ESOL (1127)                0.51            0.329             0.342           9.032            68.197             80.597           181.114         59.199
Lipop (4200)               6.431           7.379             5.722          28.686          159.879             151.191           611.048        652.777
BACE (1513)                2.105           0.327             1.327           8.911          108.967             156.074           630.748        137.291
BBBP (2035)                8.033           0.242             0.873           6.74             83.062            129.817           316.224         98.743
HIV (40748)              852.312          23.653           14.118          215.965          867.148            1122.126          1867.602        677.536
a
  SVM was implemented with the scikit-learn package and run in a single thread (CPU: Intel(R) Xeon(R) CPU E5-2620 v2 @ 2.10 GHz); bXGBoost and RF were
implemented with the scikit-learn package and run in six parallel threads (CPU: Intel(R) Xeon(R) CPU E5-2620 v2 @ 2.10 GHz); cDNN was implemented with PyTorch
package and run in a single GPU card (NVIDIA GEFORCE RTX 2080 Ti with video memory of 11G); dGCN, GAT, MPNN and Attentive FP were implemented with DGL
package using PyTorch as the backend and run in a single GPU card (NVIDIA GEFORCE RTX 2080 Ti with video memory of 11G); All tested NN-based models were
trained with a batch-size 128 in early-stopping way as described in ‘Materials and methods’ (HIV with a batch-size 128*5 due to the large data volume)
Jiang et al. J Cheminform    (2021) 13:12                                                                                            Page 17 of 23




DGL), and more details can be accessed from the foot-                      wall-clock time including the hyper-parameter selection
note of Table 10. The choice of one-core, multi-cores or                   for each model was also analyzed but the conclusions are
GPU largely depends on the inherent nature and com-                        basically similar to the results discussed above (data are
mon usage scenarios of algorithms, and what we try to                      not shown).
present here is more likely a kind of rough users’ experi-                   Briefly, in terms of computational cost, the descrip-
ence under the common usage scenarios, not the exactly                     tor-based models are basically more efficient than the
CPU or GPU-time.                                                           graph-based models. Among them, XGBoost and RF
   As shown in Table 10, the training speed for the                        give the best computational efficiency and it only needs
descriptor-based models is overwhelmingly faster than                      a few seconds to train a model even for a large dataset.
that of the graph-based models. For the three tradi-                       The descriptor-based DNN method is the most efficient
tional descriptor-based models, only a few seconds were                    one in its counterparts including GCN, GAT, MPNN and
needed to finish the training of a model to most datasets.                 Attentive FP, but the training of them largely depends on
Among them, XGBoost and RF are the two most efficient                      GPU acceleration.
algorithm and they are also able to manage big data with
high proficiency. As expected, SVM performs efficiently                    The interpretation of XGBoost Model
on the relatively small datasets but its practicability will               To check whether the learned knowledge from XGBoost
become much worse for large datasets. The descriptor-                      is interpretable and reasonable, the SHAP method
based DNN models show higher computability than                            was used to analyze and interpret the developed mod-
GCN, GAT, MPNN and Attentive FP, but all the NN-                           els. Here, the XGBoost models for a regression dataset
based models are highly dependent on GPU acceleration                      (ESOL) and a classification dataset (BBBP) were used
as mentioned above. Here, the top-performing graph-                        as the examples. The top 20 representative molecular
based algorithm, Attentive FP, demonstrates affordable                     descriptors and the corresponding SHAP values are pre-
computational efficiency compared with its counterparts.                   sented in Fig. 2.
Among the four graph-based models, the vanilla GCN                           ESOL: ESOL is a small regression dataset for aqueous
model is the most efficient algorithm and MPNN model                       solubility. As can be seen from Fig. 2a, the most impor-
is the worst one, which is in line with the common sense                   tant descriptor given by the XGBoost model is h_logS,
where the frameworks of vanilla GCN model are much                         which represents the logarithm of aqueous solubility
simpler than that of MPNN model. Actually, the total                       (mol/L). The feature value and SHAP value in Fig. 2a




  Fig. 2 Importance of the representative molecular descriptors (the top 20) and the corresponding SHAP values given by XGBoost for the a ESOL
  and b BBBP datasets. One molecule gets one dot on each descriptor’s line and dots stack up to show density
Jiang et al. J Cheminform   (2021) 13:12                                                                       Page 18 of 23




illustrate a clear positive correlation between the values     accuracy and explore the VS profiles of different ML
of h_logS and the values of aqueous solubility, that means     methods have the same priority because different ML
a higher h_logS will increase the aqueous solubility of a      models may offer quite different predictions in practical
compound and vice versa, which is well in line with the        VS campaigns even they have similar predictive accuracy,
expert knowledge. In Fig. 2a, h_logD (the octanol/water        which may directly determine what kinds of candidates
distribution coefficient at pH = 7), which is related to the   are experimentally tested. To this end, a case study was
hydrophobicity of molecules, is the second most impor-         conducted by identifying potential inhibitors towards
tant descriptor, and it presents a clear negative correla-     HIV replication through the four descriptor-based and
tion with the value of aqueous solubility. This finding also   four graph-based models, and the small molecule drugs
well accords with the general phenomenon that higher           deposited in DrugBank (Version: 5.1.5) were virtually
hydrophobicity means lower solubility. In addition, the        screened by these models. All the explored models were
most significant parameter in the linear regression model      developed based on the training set of the HIV dataset,
for estimating the aqueous solubility of a compound            optimized by the corresponding validation set and vali-
developed by Delaney et al. is also a descriptor highly        dated by the corresponding test set (the data folds were
related to hydrophobicity (­logPoctanol) [71]. Other two       kept the same as those used in the first evaluation stage).
significant descriptors, including vsurf_D1 and vsurf_D7       The choice of this dataset was considered because of its
that measure the hydrophobic volume of a molecule, are         relatively large data size and a more realistic propor-
highly related to hydrophobicity. Similar to h_logD, both      tion between inhibitors and noninhibitors. Prior to the
of them have negative correlations with aqueous solubil-       screening, the polymers, inorganics, mixtures, salts were
ity, which is also well explainable where a higher hydro-      removed from the DrugBank small molecule drug data-
phobic volume will decrease the solubility of molecules.       base. The duplicated compounds between the DrugBank
                                                               database and the training set were also eliminated from
BBBP                                                           the database. Finally, the remaining 1960 small molecule
BBBP is a classification dataset for the blood–brain bar-      drugs were used for screening. The output probabil-
rier (BBB) penetration of compounds. As we can see             ity given by the optimal model was used as the score to
from Fig. 2b, a number of the representative descriptors       measure the HIV replication inhibition ability (Fig. 3).
show clearly inverse correlations with BBB permeability,       The higher the prediction score is, the greater the likeli-
especially the descriptors a_don, SlopP_VSA2, h_ema            hood of being a HIV inhibitor is, and vice versa.
and PubchemFP659 (2-(methylamino)ethan-1-ol sub-                 It can be observed that the distributions of the pre-
sturcture), implying higher values of such descriptors         diction scores for the 1960 molecules given by the eight
will block molecules to cross the BBB. Here, compared          models vary from one to another although these models
with the SHAP value distributions of other descriptors,        have similar prediction accuracy (Table 4). If an arbitrary
that of opr_leadlike (Oprea’s lead-like test) shows a huge     threshold of 0.5 was used to classify inhibitors and non-
difference due to the clear and successive blue dots on        inhibitors, the number of potential inhibitors given by the
the left part of Fig. 2b, indicating that opr_leadlike has     eight models are 7, 7, 45, 329, 86, 90, 158 and 284 respec-
positive correlations with BBB permeability. That’s to         tively, highlighting the large difference of the predictions
say, compounds with more lead-likeness would be more           among different models. It seems that the conventional
likely to cross the BBB. Here, most of those descrip-          descriptor-based models (SVM, XGBoost and RF) are
tors with inverse correlations with BBB permeability           inclined to give more conservative predictions and the
are polar-related descriptors, such as a_don (number of        NN-based models are opposite. Among the eight mod-
hydrogen bond donor atoms), h_ema (sum of hydrogen             els, SVM and XGBoost are the most two conservative
bond acceptor strengths) and PubchemFP659 (2-(meth-            models where only seven inhibitors were predicted by
ylamino)ethan-1-ol substurcture). This is consistent with      them. Inversely, the descriptor-based DNN model is the
the well-known fact that highly polar compounds have           most radical one and about 17% compounds (329/1960)
very low BBB permeation.                                       in the DrugBank database were predicted as inhibitors.
                                                               Furthermore, the Euclidean distance of the prediction
Virtual screening profile analysis of different ML methods     score distributions for the 1960 drugs given by any two
Many efforts have been dedicated to improving the pre-         models was used to investigate the VS profile similarity
diction accuracy of different ML algorithms for molecu-        of model pairs, and the lower this distance is, the more
lar property prediction. In reality, these models can be       similar between the VS profiles of two models is, and vice
served as VS tools to search for potential candidates from     versa (the minimum and maximum of this distance here
large chemical libraries and promote the discovery pro-        are 0 and 44.27, respectively). As shown in Fig. 4, with
cess. In our opinion, the efforts to improve the predictive    the exception of the SVM and XGBoost model pair, it is
Jiang et al. J Cheminform    (2021) 13:12                                                                                             Page 19 of 23




 Fig. 3 The distributions of the prediction scores for the 1960 screened molecules predicted by the four descriptor-based models including a SVM,
 b XGBoost, c RF, d DNN and the four graph-based models including e GCN, f GAT, g MPNN and h Attentive FP



                                                                            Three types of structural fragments were used, includ-
                                                                            ing Murcko Assemblies (contiguous ring systems plus
                                                                            chains that link two or more rings), Ring Assemblies
                                                                            (contiguous ring systems), and Bridge Assemblies (con-
                                                                            tiguous ring systems that share two or more bonds). The
                                                                            generated fragments were counted and the representa-
                                                                            tive fragments whose counts are higher than or equal to
                                                                            four (not consider the common benzene component) for
                                                                            each model are shown in Fig. 5 (descriptor-based models)
                                                                            and Fig. 6 (graph-based models). As expected, the struc-
                                                                            tural features of the potential inhibitors given by different
                                                                            models are highly diverse, demonstrating that different
                                                                            ML models are inclined to identify different sets of candi-
                                                                            dates and their diverse performances may be contributed
                                                                            from the different features used in training and the dif-
 Fig. 4 The heat map of the Euclidean distances of the prediction           ferent principles of the algorithms. In addition, in the top
 scores for different model pairs
                                                                            160 compounds given by the eight ML models (20 com-
                                                                            pounds for each model), 116 compounds are unique, and
                                                                            only a small fraction of compounds (10) were ranked in
apparent that the Euclidean distances of the prediction                     the top 20 in any three models, which also supported the
scores between any two of the eight models are relatively                   aforementioned argument. Among the 10 compounds,
high, demonstrating that different ML models could per-                     it is pleasurable to observe that one compound used
form very differently in practical VS campaigns.                            to combat HIV/AIDS, zidovudine, was predicted as a
  In order to uncover the structural features of the poten-                 promising HIV inhibitor by all the eight models (Fig. 6e).
tial HIV inhibitors predicted by different ML models.                       Here we found that the inhibitors predicted by the eight
The top 20 compounds with the highest scores given                          models share some nitrogen or oxygen heterocyclic
by each model were decomposed into different struc-                         components, four models including SVM, XGBoost, RF
tural fragments and analyzed using Pipeline Pilot 2017.                     and GAT have the tetrahydrofuran component in their
Jiang et al. J Cheminform    (2021) 13:12                                                                                              Page 20 of 23




 Fig. 5 The structural features of the potential inhibitors given by the four descriptor-based models including a SVM, b XGBoost, c RF and d DNN




predicted inhibitors and two models including GCN                           algorithms (i.e., XGBoost and Attentive FP) were used
and MPNN have the tetrahydro-2H-pyran component                             to build the prediction models for the washed datasets
in their predicted inhibitors. The structural features                      of BBBP, Tox21, ToxCast, and SIDER. The same hyper-
given by the SVM and GAT models are highly overlap-                         parameters described above were used in model build-
ping. However, for all the eight ML models, no common                       ing. Similarly, the models were validated by 50 times
structural component was found and the representative                       independent runs and the statistical results are listed in
structural features given by the Attentive FP model show                    Additional file 3: Table S6. It can be observed that the
a high diversity. All in all, the structural features of the                predictions of the models to the washed datasets do not
identified candidates by different ML models are diverse                    show large difference compared with those to the original
from each other.                                                            datasets. The predictions to the washed datasets of BBBP
                                                                            become slightly better for both models, while those to the
Washing results of the benchmark datasets                                   washed datasets of ToxCast and SIDER become slightly
As described above, three washing steps were developed                      worse for both models. And the predictions to the
to automatically eliminate the incorrect or inappropri-                     washed datasets of Tox21 get slightly better for XGBoost
ate structures from the original datasets. The washed                       and slightly worse for Attentive FP. However, it should be
datasets containing the original columns coupled with                       noted that our purpose is not highlighting the impact of
the canonical SMILES column were output as the final                        incorrect or inappropriate structures on the predictive
datasets. All of them are available in Additional file 1 and                accuracy of models but merely points out that the quality
the detailed information of them are listed in Additional                   of the public datasets should be carefully checked.
file 3: Table S5. As shown in Additional file 3: Table S5,
several datasets, including BBBP, ClinTox, SIDER, Tox21,                    Conclusion
and ToxCast, contain relatively large numbers of incor-                     GNN has gained great interest in molecular property
rect or inappropriate structures (the ratio of the number                   prediction due to its ability to learn molecular repre-
of the removed compounds to its original number is large                    sentations automatically. It appears that most studies
than 4%). In order to check the effect of the eliminated                    reported so far have drawn the conclusion that GNN
structures on model performance, two representative                         is more promising than traditional descriptor-based
Jiang et al. J Cheminform    (2021) 13:12                                                                                                Page 21 of 23




 Fig. 6 The structural features of the potential inhibitors predicted by the four graph-based models including a GCN, b GAT, c (MPNN) and d
 Attentive FP; e the structure of the known HIV inhibitor identified by all the eight models




models. In this study, we demonstrated that on average                      Supplementary information
the descriptor-based models outperform the graph-based                      Supplementary information accompanies this paper at https​://doi.
models in the predictions of a variety of molecular prop-                   org/10.1186/s1332​1-020-00479​-8.
erties in terms of predictive accuracy and computational
efficiency. SVM generally gives the best predictions to                       Additional file 1. The datasets for the single tasks.
regression tasks. Both XGBoost and RF can give reli-                          Additional file 2. The python source codes that implement the workflow.
able predictions to classification tasks, and graph-based                     Additional file 3: Table S1. The performance of the top three runs and
methods, such as GCN and Attentive FP, can offer out-                         the worst three runs among the 50 times independent runs given by
                                                                              the XGBoost model for the 11 datasets. Table S2. The performance com‑
standing performance on a fraction of larger or multi-                        parison (MAE metric) of the four descriptor-based and four graph-based
task datasets. In terms of computational efficiency,                          models on the three regression datasets. Table S3. The performance
XGBoost and RF have fast computability and only need                          comparison (R2 metric) of the four descriptor-based and four graph-based
                                                                              models on the three regression datasets. Table S4: The performance
a few seconds to train a model even for a large dataset.                      comparison (average RMSE) of the 50 times independent runs on three
Moreover, descriptor-based model can be well inter-                           regression datasets including ESOL, FreeSolv, and Lipop before/after
preted by the SHAP method. Finally, the ML models                             removing the top three related descriptors given by the four descriptor-
                                                                              based models (SVM, XGBoost, RF and DNN). All the models named with
were used to conduct a VS study towards HIV, and the                          suffix ‘1’ refer to the models developed based on the remaining descrip‑
results demonstrate that different ML algorithms offer                        tors. Table S5. The detailed information for the 11 washed datasets.
diverse VS profiles. In conclusion, our study illustrates                     Table S6. The performance comparison of the 50 times independent runs
                                                                              on four datasets including BBBP, Tox21, ToxCast, and SIDER before/after
that the descriptor-based models are able to achieve bet-                     washing for the XGBoost and Attentive FP models.
ter or comparable predictions to the highly-intricate and
specialized graph-based models in terms of prediction
                                                                            Acknowledgements
accuracy, computability and interpretability.                               Not applicable.
Jiang et al. J Cheminform        (2021) 13:12                                                                                                      Page 22 of 23




                                                                                    15. Svetnik V, Liaw A, Tong C et al (2003) Random forest: a classification and
Authors’ contributions                                                                  regression tool for compound classification and QSAR modeling. J Chem
DJ and ZW developed the prediction models, analyzed the data, wrote the                 Inf Comput Sci 43:1947–1958
manuscript; CH, GC, BL, ZW and CS evaluated and interpreted the results,            16. Gawehn E, Hiss JA, Schneider G (2016) Deep learning in drug discovery.
wrote the manuscript; DC, JW and TH conceived and supervised the project,               Mol Inform 35:3–14
interpreted the results, wrote the manuscript. All authors read and approved        17. Chen H, Engkvist O, Wang Y et al (2018) The rise of deep learning in drug
the final manuscript.                                                                   discovery. Drug Discov Today 23:1241–1250
                                                                                    18. Dahl GE, Jaitly N, Salakhutdinov R. Multi-task Neural Networks for QSAR
Funding                                                                                 Predictions, arXiv preprints arXiv:1406.1231 2014
This work was financially supported by Key R&D Program of Zhejiang                  19. Sun M, Zhao S, Gilvary C et al (2019) Graph convolutional networks
Province (2020C03010), National Natural Science Foundation of China                     for computational drug development and discovery. Brief Bioinform
(21575128, 81773632), and Natural Science Foundation of Zhejiang Province               21(3):919–935
(LZ19H300001).                                                                      20. Bhhatarai B, Walters WP, Hop C et al (2019) Opportunities and challenges
                                                                                        using artificial intelligence in ADME/Tox. Nat Mater 18:418–422
Competing interests                                                                 21. Zhang L, Tan JJ, Han D et al (2017) From machine learning to deep learn‑
The authors declare that they have no competing interests.                              ing: progress in machine intelligence for rational drug discovery. Drug
                                                                                        Discovery Today 22:1680–1685
Author details                                                                      22. Li X, Xu Y, Lai L et al (2018) Prediction of human cytochrome P450 inhibi‑
1
  Innovation Institute for Artificial Intelligence in Medicine of Zhejiang              tion using a multitask deep autoencoder neural network. Mol Pharm
University, College of Pharmaceutical Sciences, Zhejiang University,                    15:4336–4345
Hangzhou 310058, Zhejiang, China. 2 State Key Lab of CAD & CG, Zhejiang             23. Xu Y, Dai Z, Chen F et al (2015) Deep learning for drug-induced liver
University, Hangzhou 310058, Zhejiang, China. 3 College of Computer Science             injury. J Chem Inf Model 55:2085–2093
and Technology, Zhejiang University, Hangzhou, China. 4 Tencent Quantum             24. Yang K, Swanson K, Jin W et al (2019) Analyzing learned molecular repre‑
Laboratory Tencent, Shenzhen 518057, Guangdong, China. 5 Shenzhen                       sentations for property prediction. J Chem Inf Model 59:3370–3388
Institutes of Advanced Technology, Shenzhen 518055, Guangdong, China.               25. Ma J, Sheridan RP, Liaw A et al (2015) Deep neural nets as a method for
6
  Xiangya School of Pharmaceutical Sciences, Central South University, Chang‑           quantitative structure-activity relationships. J Chem Inf Model 55:263–274
sha 410004, Hunan, China.                                                           26. Flam-Shepherd D, Wu T, Friederich P et al. Neural Message Passing on
                                                                                        High Order Paths, arXiv preprint arXiv​:2002.10413​
Received: 21 September 2020 Accepted: 26 November 2020                              27. Xiong Z, Wang D, Liu X et al. Pushing the boundaries of molecular repre‑
                                                                                        sentation for drug discovery with the graph attention mechanism. J Med
                                                                                        Chem. 2019.
                                                                                    28. Chen P, Liu W, Hsieh C-Y et al. Utilizing Edge Features in Graph Neural
                                                                                        Networks via Variational Information Maximization, arXiv preprint
References                                                                              arXiv:.05488 2019
1. Hou T, Li Y, Zhang W et al (2009) Recent developments of in silico predic‑       29. Chen B, Barzilay R, Jaakkola T. Path-Augmented Graph Transformer Net‑
    tions of intestinal absorption and oral bioavailability. Comb Chem High             work, arXiv preprint arXiv:.12712 2019
    Throughput Screening 12:497–506                                                 30. Shang C, Liu Q, Chen K-S et al. Edge attention-based multi-relational
2. Basile AO, Yahi A, Tatonetti NP (2019) Artificial intelligence for drug toxic‑       graph convolutional networks, arXiv preprint arXiv:.04944 2018
    ity and safety. Trends Pharmacol Sci 40:624–635                                 31. Li J, Cai D, He X. Learning graph-level representation for drug discovery,
3. Xia XY, Maliski EG, Gallant P et al (2004) Classification of kinase inhibitors       arXiv preprint arXiv:.03741 2017
    using a Bayesian model. J Med Chem 47:4463–4470                                 32. Wu Z, Ramsundar B, Feinberg EN et al (2018) MoleculeNet: a benchmark
4. Tian S, Wang J, Li Y et al (2012) Drug-likeness analysis of traditional              for molecular machine learning. Chem Sci 9:513–530
    chinese medicines: prediction of drug-likeness using machine learning           33. Korolev V, Mitrofanov AA, Korotcov A et al (2020) Graph convolutional
    approaches. Mol Pharm 9:2875–2886                                                   neural networks as” general-purpose” property predictors: the universality
5. Li D, Chen L, Li Y et al (2014) ADMET Evaluation in Drug Discovery. 13.              and limits of applicability. J Chem Inf Model 60:22–28
    Development of in silico prediction models for P-Glycoprotein Substrates.       34. Withnall M, Lindelöf E, Engkvist O et al (2020) Building attention and
    Mol Pharm 11:716–726                                                                edge message passing neural networks for bioactivity and physical–
6. Mitchell JB (2014) Machine learning methods in chemoinformatics, Wiley               chemical property prediction. J Cheminform 12:1
    Interdisciplinary Reviews: computational Molecular. Science 4:468–481           35. Hop P, Allgood B, Yu J (2018) Geometric deep learning autonomously
7. Montanari F, Cseke A, Wlcek K et al (2017) Virtual screening of drugbank             learns chemical features that outperform those engineered by domain
    reveals two drugs as new BCRP inhibitors. Slas Discov 22:86–93                      experts. Mol Pharm 15:4371–4377
8. Ren Y, Zhou L, Yang L et al (2016) Predicting the aquatic toxicity mode          36. Mayr A, Klambauer G, Unterthiner T et al (2018) Large-scale comparison
    of action using logistic regression and linear discriminant analysis. SAR           of machine learning methods for drug target prediction on ChEMBL.
    QSAR Environ Res 27:721–746                                                         Chem Sci 9:5441–5451
9. Zernov VV, Balakin K, Ivaschenko AA et al (2003) Drug discovery using            37. Tang B, Kramer ST, Fang M et al (2020) A self-attention based message
    support vector machines. The case studies of drug-likeness, agrochemi‑              passing neural network for predicting molecular lipophilicity and aque‑
    cal-likeness, and enzyme inhibition predictions. J Chem Inform Comput               ous solubility. J Cheminform 12:1–9
    Sci 43:2048–2056                                                                38. Chen L, Li Y, Zhao Q et al (2011) ADME evaluation in drug discovery 10
10. Zhang Q-Y, Aires-de-Sousa J (2007) Random forest prediction of muta‑                predictions of P-glycoprotein inhibitors using recursive partitioning and
    genicity from empirical physicochemical descriptors. J Chem Inf Model               naive bayesian classification techniques. Mol Pharm 8:889–900
    47:1–8                                                                          39. Wu Z, Lei T, Shen C et al (2019) ADMET evaluation in drug discovery. 19.
11. Alvarsson J, Lampa S, Schaal W et al (2016) Large-scale ligand-based                Reliable prediction of human cytochrome P450 inhibition using artificial
    predictive modelling using support vector machines. J Cheminform 8:39               intelligence approaches. J Chem Inform Model 59:4587–4601
12. Hou T, Wang J, Li Y (2007) ADME evaluation in drug discovery 8 The              40. Sheridan RP, Wang WM, Liaw A et al (2016) Extreme gradient boosting
    prediction of human intestinal absorption by a support vector machine. J            as a method for quantitative structure–activity relationships. J Chem Inf
    Chem Inform Model 47:2408–2415                                                      Model 56:2353–2360
13. Xu C, Cheng F, Chen L et al (2012) In silico prediction of chemical ames        41. Zhang J, Mucs D, Norinder U et al (2019) LightGBM: an effective
    mutagenicity. J Chem Inf Model 52:2840–2847                                         and scalable algorithm for prediction of chemical toxicity-applica‑
14. Lombardo F, Obach RS, DiCapua FM et al (2006) A hybrid mixture discri‑              tion to the TOX21 and mutagenicity data sets. J Chem Inf Model
    minant analysis-random forest computational model for the prediction of             59:4150–4158
    volume of distribution of drugs in human. J Med Chem 49:2262–2267
Jiang et al. J Cheminform       (2021) 13:12                                                                                                           Page 23 of 23




42. Lei T, Sun H, Kang Y et al (2017) ADMET evaluation in drug discovery. 18.      60. Bergstra J, Yamins D, Cox DD. Hyperopt: A python library for optimizing
    Reliable prediction of chemical-induced urinary tract toxicity by boosting         the hyperparameters of machine learning algorithms. In: Proceedings of
    machine learning-approaches. Mol Pharm 14:3935–3953                                the 12th Python in science conference. 2013, p. 13-20. Citeseer
43. Landrum G. RDKit: Open-source cheminformatics. 2013                            61. Lenselink EB, ten Dijke N, Bongers B et al (2017) Beyond the hype: deep
44. Yap CW (2011) PaDEL-descriptor: an open source software to calculate               neural networks outperform established methods using a ChEMBL bioac‑
    molecular descriptors and fingerprints. J Comput Chem 32:1466–1474                 tivity benchmark set. J Cheminform 9:45
45. Klambauer G, Unterthiner T, Mayr A et al (2017) DeepTox: toxicity predic‑      62. Johansson U, Sönströd C, Norinder U et al (2011) Trade-off between
    tion using deep learning. Toxicol Lett 280:S69–S69                                 accuracy and interpretability for predictive in silico modeling. Future Med
46. Kearnes S, McCloskey K, Berndl M et al (2016) Molecular graph convolu‑             Chem 3:647–663
    tions: moving beyond fingerprints. J Comput Aided Mol Des 30:595–608           63. Fujita T, Winkler DA (2016) Understanding the roles of the “two QSARs”. J
47. Koutsoukas A, Monaghan KJ, Li X et al (2017) Deep-learning: investigating          Chem Inf Model 56:269–274
    deep neural networks hyper-parameters and comparison of performance            64. Polishchuk P (2017) Interpretation of quantitative structure-activity
    to shallow methods for modeling bioactivity data. J Cheminform 9:42                relationship models: past, present, and future. J Chem Inform Model
48. Zeiler MD. Adadelta: an adaptive learning rate method, arXiv preprint              57:2618–2639
    arXiv:1212.5701 2012                                                           65. Rodríguez-Pérez R, Bajorath J. Interpretation of compound activity predic‑
49. Byvatov E, Fechner U, Sadowski J et al (2003) Comparison of support                tions from complex machine learning models using local approximations
    vector machine and artificial neural network systems for drug/nondrug              and Shapley values. J Med Chem. 2019.
    classification. J Chem Inf Comput Sci 43:1882–1889                             66. Lundberg SM, Lee S-I. A unified approach to interpreting model predic‑
50. Czerminski R, Yasri A, Hartsough D (2001) Use of support vector Machine            tions. In: Advances in Neural Information Processing Systems. 2017, p.
    in pattern classification: application to QSAR studies. Quant Struct-Act           4765-4774
    Relat 20:227–240                                                               67. Xiong E. OpenDrugAI/AttentiveFP. https​://githu​b.com/OpenD​rugAI​/
51. Chen T, Guestrin C. Xgboost: A scalable tree boosting system. In: Proceed‑         Atten​tiveF​P/blob/maste​r/code/2_Physi​ology​_or_Toxic​ity_ToxCa​st.ipynb​.
    ings of the 22nd acm sigkdd international conference on knowledge                  Accessed 8 July 2020.
    discovery and data mining. 2016, p. 785-794. ACM                               68. Wenzel J, Matter H, Schmidt F (2019) Predictive multitask deep neural
52. Jiang D, Lei T, Wang Z et al (2020) ADMET evaluation in drug discovery 20          network models for ADME-Tox properties: learning from large data sets. J
    Prediction of breast cancer resistance protein inhibition through machine          Chem Inf Model 59:1253–1268
    learning. J Cheminform 12:1                                                    69. Sosnin S, Karlov D, Tetko IV et al (2018) Comparative study of multi‑
53. Yang Z-Y, Yang Z-J, Dong J et al (2019) Structural analysis and identi‑            task toxicity modeling on a broad chemical space. J Chem Inf Model
    fication of colloidal aggregators in drug discovery. J Chem Inf Model              59:1062–1072
    59:3714–3726                                                                   70. Chuang KV, Gunsalus LM, Keiser MJ. Learning Molecular Representations
54. Gilmer J, Schoenholz SS, Riley PF et al. Neural message passing for quan‑          for Medicinal Chemistry, J Med Chem 2020
    tum chemistry. In: Proceedings of the 34th International Conference on         71. Delaney JS (2004) ESOL: estimating aqueous solubility directly from
    Machine Learning-Volume 70. 2017, p. 1263-1272. JMLR. org                          molecular structure. J Chem Inf Comput Sci 44:1000–1005
55. Kipf TN, Welling M. Semi-supervised classification with graph convolu‑         72. Li R, Wang S, Zhu F et al. Adaptive graph convolutional neural networks,
    tional networks, arXiv preprint arXiv:1609.02907 2016                              arXiv preprint arXiv:1801.03226 2018
56. Veličković P, Cucurull G, Casanova A et al. Graph attention networks, arXiv
    preprint arXiv:1710.10903. 2017.
57. Li Y, Cong Y, Feng G et al (2018) The impact of interior dielectric constant   Publisher’s Note
    and entropic change on HIV-1 complex binding free energy prediction.           Springer Nature remains neutral with regard to jurisdictional claims in pub‑
    Struct Dyn. 5:064101                                                           lished maps and institutional affiliations.
58. Pedregosa F, Varoquaux G, Gramfort A et al (2011) Scikit-learn: machine
    learning in Python. J Mach Learn Res 12:2825–2830
59. Wang M, Yu L, Zheng D et al. Deep graph library: towards efficient and
    scalable deep learning on graphs, arXiv preprint arXiv:1909.01315 2019




                                                                                       Ready to submit your research ? Choose BMC and benefit from:

                                                                                         • fast, convenient online submission
                                                                                         • thorough peer review by experienced researchers in your field
                                                                                         • rapid publication on acceptance
                                                                                         • support for research data, including large and complex data types
                                                                                         • gold Open Access which fosters wider collaboration and increased citations
                                                                                         • maximum visibility for your research: over 100M website views per year

                                                                                       At BMC, research is always in progress.

                                                                                       Learn more biomedcentral.com/submissions
