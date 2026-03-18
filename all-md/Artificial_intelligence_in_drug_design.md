                                                                   SCIENCE CHINA
                                                                           Life Sciences
FROM CAS & CAE MEMBERS. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . October 2018 Vol.61 No.10: 1191–1204
•REVIEW•. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . https://doi.org/10.1007/s11427-018-9342-2




                                            Artificial intelligence in drug design
                Feisheng Zhong1,2†, Jing Xing1,2†, Xutong Li1,2, Xiaohong Liu1,3, Zunyun Fu1,2,
             Zhaoping Xiong1,3, Dong Lu1,2, Xiaolong Wu1,2, Jihui Zhao1,2, Xiaoqin Tan1,2, Fei Li1,4,
              Xiaomin Luo1, Zhaojun Li5, Kaixian Chen1,3, Mingyue Zheng1* & Hualiang Jiang1,3*
        1
         Drug Discovery and Design Center, State Key Laboratory of Drug Research, Shanghai Institute of Materia Medica, Chinese Academy of
                                                           Sciences, Shanghai 201203, China;
                               2
                                 School of Pharmacy, University of Chinese Academy of Sciences, Beijing 100049, China;
                             3
                              School of Life Science and Technology, ShanghaiTech University, Shanghai 200031, China;
                           4
                            Department of Chemistry, College of Sciences, Shanghai University, Shanghai 200444, China;
                                     5
                                      School of Information Management, Dezhou University, Dezhou 253023, China

                                         Received April 24, 2018; accepted May 22, 2018; published online July 18, 2018



       Thanks to the fast improvement of the computing power and the rapid development of the computational chemistry and biology,
       the computer-aided drug design techniques have been successfully applied in almost every stage of the drug discovery and
       development pipeline to speed up the process of research and reduce the cost and risk related to preclinical and clinical trials.
       Owing to the development of machine learning theory and the accumulation of pharmacological data, the artificial intelligence
       (AI) technology, as a powerful data mining tool, has cut a figure in various fields of the drug design, such as virtual screening,
       activity scoring, quantitative structure-activity relationship (QSAR) analysis, de novo drug design, and in silico evaluation of
       absorption, distribution, metabolism, excretion and toxicity (ADME/T) properties. Although it is still challenging to provide a
       physical explanation of the AI-based models, it indeed has been acting as a great power to help manipulating the drug discovery
       through the versatile frameworks. Recently, due to the strong generalization ability and powerful feature extraction capability,
       deep learning methods have been employed in predicting the molecular properties as well as generating the desired molecules,
       which will further promote the application of AI technologies in the field of drug design.
       drug design, artificial intelligence, deep learning, QSAR, ADME/T

       Citation:    Zhong, F., Xing, J., Li, X., Liu, X., Fu, Z., Xiong, Z., Lu, D., Wu, X., Zhao, J., Tan, X., et al. (2018). Artificial intelligence in drug design. Sci China
                    Life Sci 61, 1191–1204. https://doi.org/10.1007/s11427-018-9342-2




INTRODUCTION                                                                                  et al., 2016) and it takes about 10–15 years (Turner, 2010).
                                                                                              However, given the high investment, the estimated clinical
The process of drug research and development includes drug                                    approval success rate of innovative small molecules during
target identification, target validation, hit to lead generation,                             the drug discovery and development process is still only
lead optimization, the preclinical candidate identification,                                  13%, with a relatively high risk of failure eventually. The
preclinical study and clinical study (Vohora and Singh,                                       development of computer-assisted drug design technique is
2017). To develop a novel prescription drug, the mean pre-                                    among the most ambitious to change this thorny situation
tax expenditure is approximately 2.558 billion USD (DiMasi                                    based on the rational guidance to the process (Hassan Baig et
                                                                                              al., 2015). The drug discovery process and the corresponding
†Contributed equally to this work                                                             computer-assisted drug design methods can be found in the
*Corresponding authors (Hualiang Jiang, email: hljiang@simm.ac.cn;                            book Computer-Assisted Drug Design (Mason, 2007). The
Mingyue Zheng, email: myzheng@simm.ac.cn)

© Science China Press and Springer-Verlag GmbH Germany, part of Springer Nature 2018 . . . . . . . . . . . . . . . . . . . . . . .              life.scichina.com link.springer.com
1192 . . . . . . . . . . . . . . . . . .Zhong, F., et al.   Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1192


computational methods not only guarantee a systematical                          tailed introduction to deep learning techniques in the book
assessment of the molecular characteristics (e.g., bioactivity,                  Deep Learning (Goodfellow et al., 2016).
selectivity, side effects, physicochemical properties, ab-                          This review introduces the AI methods involved in the
sorption, distribution, metabolism and excretion) at the the-                    field of drug design, and gives a special focus on the appli-
oretical level, but also generate lead molecules with                            cation of deep learning methods in the discovery and de-
favorable properties in silico. In addition, the computational                   velopment of new drugs. The drug discovery, drug design
methods with multi-objective optimization can be used to                         topics and AI models are listed in Figure 1. In addition, this
decrease the attrition rate of the preclinical candidate com-                    review also introduces machine learning strategies related to
pounds. In the field of drug design, artificial intelligence (AI)                drug design scenarios including methods of the molecular
refers to the application of algorithms that analyze, learn and                  representation, transfer learning for low data, the cross-va-
explain pharmaceutical related big data to discover new                          lidation method and the skills of training the deep neural
drugs, incorporating the development of machine learning in                      networks. Finally, this review summarizes the applications of
a more integrated and automatic manner (Duch et al., 2007).                      AI in the field of drug design and gives a prospective to the
Due to the development of machine learning methods and the                       future of AI in drug discovery and development.
accumulation of chemical and pharmacological data, the AI
technology has cut a figure in the field of drug design as a
data-driven computational approach. Compared with tradi-                         THE APPLICATION OF AI IN DRUG DESIGN
tional methods, machine learning based methods, as a branch
of AI, do not rely on the theoretical advancement of the                         Protein structure and function
complicated physical and chemical concrete principles, but                       Prediction of protein folding from sequence
put more focus on the transformation of enormous biome-                          Most diseases are related to protein dysfunctions. By
dical big data into new insight and reusable knowledge.                          studying the structures of proteins, the structure-based drug
Common algorithms for machine learning include logistic                          design strategies can be used to discover the active small
regression (LR), naive Bayesian classification (NBC), k                          molecules towards the protein targets. However, measuring
nearest neighbor (KNN), multiple linear regression (MLR),                        the three-dimensional (3D) structures of the proteins will
support vector machine (SVM), probabilistic neural network                       cost a lot of time and money at present, and it is meaningful
(PNN), binary kernel discrimination (BKD), linear dis-                           to develop algorithms to predict the 3D structure of a protein.
criminant analysis (LDA), random forest (RF), artificial                         Although the sequence information of most proteins is
neural network (ANN), partial least-squares (PLS), principal                     available, it is still an unresolved problem to make accurate
component analysis (PCA), and so on (Lavecchia and Gio-                          de novo prediction of their 3D structures. Recently, owing to
vanni, 2013; Melville et al., 2009). Recently, AI technolo-                      the powerful capability of feature extraction, deep learning
gies, especially the deep learning models, show great                            technologies have been applied to predict the secondary
prospects in drug design owing to their powerful general-                        structure (Spencer et al., 2015), backbone torsion angle (Li et
ization and feature extraction capability. Traditional machine                   al., 2017) and residue contacts of proteins (Wang et al.,
learning methods use manually designed features, while the                       2017). For example, the deep learning method by combining
deep learning methods can automatically learn features from                      one-dimensional (1D) with two-dimensional (2D) CNN to
the input data, which can transform simple features into                         predict the residue contacts outperformed others in CASP12
complex features through multi-layer feature extraction. In                      (12th Community Wide Experiment on the Critical Assess-
addition, the deep learning methods usually have less gen-                       ment of Techniques for Protein Structure Prediction)
eralization errors than the traditional machine learning                         (Schaarschmidt et al., 2017; Wang et al., 2017). The archi-
methods, which helps them getting more satisfactory results                      tecture of deep learning may accurately learn the relationship
on some benchmark or competitive tests. For example,                             between the sequence and the structure through feature ex-
George Dahl’s team won the Merck Molecular Activity                              traction. Currently, it is still a distant goal to precisely predict
Challenge by applying the AI technology especially the deep                      3D structures of proteins, and the deep learning method has
learning method (Ma et al., 2015). Due to the above ad-                          shown great promise on promoting the development in this
vantages, the deep learning method as a data mining method                       field.
has shown great promise in the field of drug design. The deep
learning methods mainly consist of deep neural network                           Prediction of protein-protein interactions
(DNN), convolutional neural network (CNN), recurrent                             The protein-protein interactions (PPIs) are critical for many
neural network (RNN), autoencoder, restricted Boltzmann                          biological processes and related to many diseases (Falchi et
machine (RBN). A quick overview of deep learning algo-                           al., 2014; Scott et al., 2016). A PPIs database—the String
rithms can be found elsewhere (Angermueller et al., 2016;                        database, contains about 1.4 billion PPIs obtained by both
LeCun et al., 2015; Schmidhuber, 2015), with a more de-                          experimental and bioinformatics methods (Szklarczyk et al.,
3. . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.   Sci China Life Sci   October (2018) Vol.61 No.10. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1193




Figure 1     The drug discovery, drug design topics and AI models.



2015).                                                                                     (Schneidman-Duhovny et al., 2005)) can be used to predict
   The PPI interface is defined as the protein-protein binding                             the interface of PPI when the structure of two interactive
sites composed of many residues (Cukuroglu et al., 2014). It                               proteins is available (Vakser, 2014). Among these methods,
can become a new class of the drug targets which are dif-                                  the challenging issue is how to predict the conformational
ferent from the traditional drug targets such as G-protein                                 change when two unbound proteins become a combined one.
coupled receptors (GPCRs), ion channels, kinases, and nu-                                  Deep learning methods can extract the most relevant se-
clear receptors (Higueruelo et al., 2013; Santos et al., 2017).                            quence features to predict PPI interfaces, which shows an
For example, there are 1,756 non-peptide inhibitors among                                  obvious improvement compared to other machine learning
18 families of PPIs reported in the iPPI-DB (inhibitors of                                 methods such as SVM (Du et al., 2016).
protein-protein Database) (Labbé et al., 2016). As a new                                      Considering the large buried area (1500–3000 Å2) of the
class of targets, PPIs will extend the target space and pro-                               interface (Scott et al., 2016), it is necessary to search for the
mote the development of the small molecule drugs (Shin et                                  druggable sites or local region in the interface. The hot spots
al., 2017). Compared with the traditional methods, targeting                               may be the druggable sites because it contributes to a large
PPIs may reduce the adverse effects because it can increase                                amount of binding free energy (Cukuroglu et al., 2014). Bai
the biological selectivity of regulatory effects (Valkov et al.,                           et al. used fragment docking and direct coupling analysis
2012). For instance, compound DC_AC50 can block copper                                     (FD-DCA) to detect the druggable PPI sites (Bai et al.,
ion transport within cells by binding with the copper-transfer                             2016). They firstly developed a fragment docking tool called
interfaces, and inhibit specifically tumor cell proliferation                              iFitDock, which can be used to seek the druggable hot spots
without affecting normal somatic cell survival at the same                                 in PPI interfaces. Then, the small hot spots were clustered to
time (Wang et al., 2015).                                                                  form candidate binding sites. Finally, the scoring function
   To achieve the idea of the drug design based on the                                     based on the evolutionary conservative level was employed
structure of protein-protein complex, it is important to study                             to find the best protein-protein binding sites. Altogether, the
the interface of PPI. Unfortunately, in most cases the exact                               hot spots in the PPI interface are promising drug targets and
PPI information is limited (Xue et al., 2015), which gives rise                            it is meaningful to develop computational approaches for
to many computational methods for predicting the interface                                 identifying the hot spots and designing small modulators
of PPI. The method based on the template is easier and more                                targeting PPI interfaces.
reliable owing to the conservation of PPI interfaces (Zhang et
al., 2010). For example, eFindSite (Maheshwari and Bry-                                    Hit discovery
linski, 2016), a web server for PPI interfaces prediction, uses
template-based, residue-based and sequence-based features                                  Drug repurposing
to develop SVM and NBC models. Based on the principle of                                   Drug repurposing, also called drug repositioning, is defined
the complementarity, the protein-protein docking methods                                   as the process to find novel indications of the approved drugs
(e.g., ZDOCK (Chen et al., 2003) and SymmDock                                              (Ashburn and Thor, 2004; Lotfi Shahreza et al., 2017), which
1194 . . . . . . . . . . . . . . . . . .Zhong, F., et al.   Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1194


can reduce the time and risk of drug development (Ashburn                        many successful applications of docking-based virtual
and Thor, 2004). The drug repurposing is feasible because                        screening have been constructed (Talele et al., 2010), there
most drugs may have multiple targets (Klaeger et al., 2017)                      are still obvious limitation of this method. For example,
and the targets may correspond to multiple effects, which is                     scoring function of docking cannot predict binding affinities
showing the high diversity of drug-disease relationship. For                     accurately because of inadequate consideration of solvation
example, Metformin, which was approved to treat the type 2                       and entropic effects (Huang and Zou, 2010), and the protein
diabetes, may extend lifespan (Cabreiro et al., 2013; De Haes                    flexibility makes the problem even more complicated (Chen,
et al., 2014; Martin-Montalvo et al., 2013).                                     2015). Moreover, since most docking methods only consider
   Drugs and diseases are two core elements to repurpose a                       binding affinities and ignore the other parameters such as the
drug. There are other elements related to the drug re-                           residence time (Copeland, 2010), the docking score is not an
purposing, such as drug targets and disease gene. Due to the                     ideal index for drug efficacy and the false positive rate of the
diversity of the interaction, the network analysis can be used                   docking-based VS is high (Chen, 2015; Xing et al., 2017).
to depict the interactions of these elements (Lotfi Shahreza et                     Unlike the docking-based virtual screening methods, the
al., 2017). In terms of drug design, there are nine kinds of                     ligand-based virtual screening methods do not rely on the 3D
important networks: gene regulatory networks, metabolic                          structural information of the proteins. It tries to map the
networks, protein-protein networks, drug-target networks,                        molecular features (descriptors) to bioactivity classes (La-
drug-drug networks, drug-disease networks, target-disease                        vecchia and Giovanni, 2013). In this respect, machine
networks, drug-adverse effect networks and disease-disease                       learning methods such as SVM have been frequently used for
networks (Lotfi Shahreza et al., 2017). The basic hypothesis                     virtual screening (Leelananda and Lindert, 2016; Liew et al.,
of the network-based method is that the similar drugs often                      2009; Melville et al., 2009), which has shown high yields
have the similar targets or effects (Yamanishi et al., 2008).                    (ratio of predicted known hits) and decreased false-hit rates
The information of the individual network is limited and                         simultaneously (false hit in predicted hits)(Ma et al., 2009).
partial, thus it is necessary to integrate multiple networks to                  Recently, deep learning methods have been applied in the
form the heterogeneous network for repurposing one drug. In                      virtual screening owing to its fantastic classification capa-
particular, it is important to combine drug repurposing with                     city, powerful feature extraction ability and low general-
the drug target prediction because the target can be regarded                    ization error (LeCun et al., 2015; Unterthiner et al., 2014).
as a bridge from the drug to the disease (Wang et al., 2014).                    For example, sparse distribution of the active compounds in
DTINet, a heterogeneous network integrating the informa-                         the general database generally wastes a lot of search time at
tion of multiple networks through the network diffusion al-                      virtual screening (Ma et al., 2008; Segler et al., 2018). To
gorithm and the dimensionality reduction approach, was                           address this issue, a long short-term memory network model
used to predict the new target and indications (Luo et al.,                      based on the similarity between natural language and the
2017). For example, this method suggested that telmisartan,                      simplified molecular input line entry specification (SMILES)
alendronate and chlorpropamide might have novel cycloox-                         was established to generate focused molecule libraries with
ygenase inhibitory effect. These effects were later verified                     molecules similar to the training molecules (Unterthiner et
experimentally by evaluating the expression of proin-                            al., 2014). The new molecular libraries generated by RNN
flammatory factors, and these three drugs thus provide high                      can be screened with machine learning methods such as
quality hits for inflammation prevention.                                        DNN and gradient boosting trees. Besides, owing to the
                                                                                 powerful generative ability, an adversarial autoencoder
Virtual screening                                                                (AAE) model was trained based on the NCI-60 cell line
Virtual screening refers to the application of algorithm and                     assay data (Shoemaker, 2006), which can be applied to
software to find bioactive molecules (hits) from in-house                        generate molecular fingerprints for searching potential an-
compound collections or commercial chemical libraries,                           ticancer agents (Kadurin et al., 2017a).
which provides a highly efficient approach to discover novel
hits and filter out compounds with unfavorable scaffolds in                      Activity scoring
early drug development (Lavecchia and Giovanni, 2013).                           As mentioned above, the core component of molecular
Virtual screening methods include docking-based, pharma-                         docking is the scoring function, which is designed to eval-
cophore-based (Kim et al., 2010), similarity searching                           uate the binding affinities of the drug-like molecules towards
(Willett, 2006) and machine learning methods (Leelananda                         a target of interest (Huang et al., 2010). Owing to the strong
and Lindert, 2016). In general, these methods can be clas-                       nonlinear mapping ability, machine-learning based scores
sified into two types: structure-based virtual screening and                     exhibit better performance by extracting various features
ligand-based virtual screening. Among them, molecular                            effectively, such as the geometric features, chemical features
docking has been widely used when the 3D structure of a                          and physical force field features (Khamis et al., 2015). These
target protein is available (Chen, 2015). Despite the fact that                  scores can be considered as data-driven black box models
5. . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.   Sci China Life Sci   October (2018) Vol.61 No.10. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1195


since they predict the binding affinity or ligand-protein                                  mathematical models, assessment and interpretation of
binding interaction from experimental data directly and                                    models, and application of models (Myint and Xie, 2010).
avoid the study of the complex physical function related to                                Among them, the key issues are the representation of the
the docking (Ain et al., 2015). Machine learning techniques                                chemical structure and the mathematical model reflecting
such as RF and SVM can be used to improve the perfor-                                      QSAR. After selecting the descriptors, it is necessary to find
mance of scoring function. For example, instead of using the                               a suitable mathematical model to fit the structure-activity
linear additive assumption of energy terms, an SVM model                                   relationship. In 1964, Hansch et al. proposed the well-known
described the nonlinear relationship between the individual                                Hansch equation which innovatively used linear regression
energy terms derived from the docking program eHiTS and                                    models and physicochemical descriptors (the hydrophobic
experimental binding affinity data showed improved                                         parameter, the electronic parameter and the steric parameter)
screening power and scoring power (Kinnings et al., 2011;                                  to describe the 2D structure-activity relationship, opening the
Zsoldos et al., 2007). Wang and Zhang reported a ΔvinaRF                                   chapter for QSAR study (Hansch and Fujita, 1964). In the
parameterization correction method combining the RF with                                   same year, Free et al. formulated the Free-Wilson method to
AutoDock scoring function (Wang and Zhang, 2017), which                                    describe the relationship between the chemical structure and
showed an excellent performance compared with GlideScore                                   bioactivity based on hypothesis that the contribution of
XP (Repasky et al., 2007). Recently, due to the good per-                                  substituents to the activity of the compound is additive (Free
formance of CNN in the field of image processing (LeCun et                                 and Wilson, 1964). Compared with Hansch method, Free-
al., 2015), some researchers have attempted to use CNN to                                  Wilson method does not need the physiochemical parameters
extract the features from protein-ligand interactions image so                             and it can directly predict the bioactivity from the chemical
as to predict the protein-ligand affinity. Jimenez et al. em-                              structure by encoding the chemical structure. With the de-
ployed a 3D graph CNN model to predict ligand-protein                                      velopment of machine learning techniques, various methods
binding affinities (Jimenez et al., 2018), which showed that                               have later been used to construct mathematical models
the predictive binding affinities had good correlation with                                (Dobchev et al., 2014; Dudek et al., 2006; Ning and Karypis,
experimental data in the datasets. The real power of deep                                  2011), such as RF and SVM. Recently, deep learning
learning lies in its ability to learn complex and abstract                                 methods have been introduced to QSAR modeling owing to
features from basic and primitive features. Therefore, it is                               the ability of dealing with diverse chemical characters and
important to depict the basic features of the compound-                                    the merit of extracting features automatically. George Dahl’s
protein complex such as the atom types, atom charge, atom                                  team won the Merck Molecular Activity Challenge (a Kag-
distance and amino types (LeCun et al., 2015). Deep VS, a                                  gle competition about QSAR problems) in 2012 by the en-
framework based on CNN, can learn the abstract features                                    semble models consisted of the multi-task DNN, Gaussian
from the basic features (the atom context) and it out-                                     progress regression and gradient boosting machine (Ma et
performed the traditional docking programs such as ICM                                     al., 2015). Inspired by the Kaggle competition results, Dahl
(Abagyan et al., 1994) and GLIDE SP (Friesner et al., 2004)                                et al. continued to systematically study the multi-task DNN
on the Directory of Useful Decoys (DUD) in terms of area                                   and his results had shown that the multi-task DNN out-
under the curve of receiver operating characteristic (AUC-                                 performed the single-task neural network because the multi-
ROC) and enrichment factor (Pereira et al., 2016). In prin-                                task method may learn general features by sharing para-
ciple, the CNN method predicts the binding affinities by                                   meters of different but related tasks (Dahl et al., 2014).
extracting the features in the protein-ligand interaction im-                              Ramsundar et al. integrated multi-task neural networks into
age, which is more akin to a knowledge-based scoring                                       the DeepChem platform, which eased the use of multi-task
function but with enhanced predictive capability.                                          neural networks algorithms for drug development (Ram-
                                                                                           sundar et al., 2017). They also evaluated the performance
Hit-to-lead optimization                                                                   and discovered that the multi-task deep networks were very
                                                                                           robust and outperformed random forests on various tasks.
QSAR                                                                                       Subramanian et al. employed the DNN with Canvas de-
During the process of hit-to-lead optimization, QSAR ana-                                  scriptors to build the classification and regression model to
lysis can be used to find the potent leading compounds from                                predict the binding affinities of the human β-secretase 1
a series of hits analogues by predicting bioactivity of the                                (hBACE-1) inhibitors (Subramanian et al., 2016). On the
analogues. QSAR mainly refers to the use of mathematical                                   validation set, this DNN model yielded good classification
methods for studying the quantitative mapping between the                                  ability with an accuracy of 0.82 and it also exhibited favor-
structural or physicochemical properties of compounds and                                  able regression ability with the coefficient of determination
                                                                                              2
their associated biological activities (Esposito et al., 2004).                            (R ) of 0.74 and mean absolute error (MAE) of 0.52. In
QSAR analysis mainly involves data collection, selection                                   addition, their results have shown that the DNN model with
and generation of molecular descriptions, establishment of                                 2D descriptors performed better than the force-field-based
1196 . . . . . . . . . . . . . . . . . .Zhong, F., et al.   Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1196


methods (e.g., CoMFA), which is partially due to the pow-                        identify the molecules with desirable properties. The model
erful generalization capabilities of deep learning models.                       has the advantage that it can produce a human-under-
Clearly, deep learning based QSAR models with improved                           standable chemical structure with higher predictive activity
activity prediction performance will play a more important                       automatically. However, it also generated many cases of
role in the future hit-to-lead optimization studies.                             invalid SMILES that do not correspond to valid chemical
                                                                                 structures. To overcome this difficulty, Pu et al. utilized the
Generative models for de novo design                                             grammar variational autoencoder to make the output more
De novo drug design means designing new chemical entities                        effective by defined SMILES syntax (Pu et al., 2017). More
to modulate the target of interest (Hartenfeller and Schneider,                  recently, Kadurin et al. introduced an AAE model named
2011). The traditional de novo design method such as the                         druGAN to generate molecular fingerprints, which out-
fragment-based approach can generate new molecules from                          performed the VAE model in terms of the reconstruction
scratch. However, many of them are difficult to synthesize                       error, generation ability and feature extraction capability
due to the complexity and impracticality of the molecular                        (Kadurin et al., 2017b).
structure (Schneider et al., 2017). In addition, it is hard to                      To evaluate whether a generated molecule is synthetically
evaluate their bioactivity because of the shortcomings of                        accessible, Coley et al. defined a synthetic complexity me-
scoring functions mentioned previously.                                          trics by training a neural network model based on a reaction
   Owing to the strong generative ability and learning cap-                      database (Coley et al., 2018). The principle for scoring
ability, deep learning methods have been used to auto-                           synthetic complexity is that the synthetic reaction is a pro-
matically generate new structures with some desired                              cess which will increase complexity of the reactant. For a
properties (Mullard, 2017). Olivecrona et al. developed the                      synthetic reaction, it means that the complexity score of
deep reinforcement learning method to tune the RNN to                            product should be greater than the reactant. Therefore, Coley
generate the molecules with predicted biological activity                        et al. encoded a chemical reaction into several (reactant,
(Olivecrona et al., 2017). The SMILES structures of mole-                        product) pairs and attempted to construct a scoring function
cules collected from ChEMBL were used to train the RNN                           for describing the inequality relationship between reactant
for getting the syntax of SMILES, and the RNN can generate                       complexity and product complexity (Figure 2). Since the
the molecules by sampling from the conditional probability                       neural networks have powerful function approximation
distribution of the training set. In reinforcement learning,                     ability (Andras, 2017), Coley et al. employed 22 million
Agents are the decision makers who take actions under                            (reactant, product) pairs to train the neural network for
certain states. If an Agent’s action leading to a positive re-                   learning the scoring function, with their results demonstrat-
ward, the Agent’s trend of generating this action will be                        ing that the learned function (SCScore) could well describe
enhanced (Mnih et al., 2015). SVM was utilized to upgrade                        the complexity increase in the synthesis process. This model
the action policy for obtaining the high expected reward by                      can not only guide chemists in performing the inverse syn-
activity scoring based on the ligands in the training set. When                  thetic analysis but also help them eliminate unrealistic mo-
the RNN with the deep reinforcement learning model was                           lecules in drug design by evaluating the synthetic
employed to generate molecules against dopamine receptor                         complexity.
type 2, more than 95% of the structures were predicted to be
bioactive via the SVM scoring function.                                          In silico evaluation of ADME/T properties
   Another application of generation models with deep
learning is the use of autoencoders to generate novel mole-                      Physical and chemical properties
cules. Gómez-Bombarelli et al. combined the variational                          Early identification of molecules with poor physical or
autoencoder (VAE) and the multilayer perceptron (MLP) to                         chemical properties in a drug discovery pipeline significantly
generate new compounds with desired properties auto-                             reduces the risk of failure. Many deep learning based ap-
matically (Gómez-Bombarelli et al., 2018). The network                           proaches have been developed on this topic (Lusci et al.,
consisted of three parts: the encoder, the decoder and the                       2013). Duvenaud et al. utilized the CNN-ANN to predict the
predictor. The encoder transforms discrete SMILES strings                        solubility by extracting information directly from the mole-
into continuous vectors in latent space, and the decoder can                     cular graph with a good predictive performance consequence
make these vectors back to the discrete SMILES strings. The                      (MAE is 0.53±0.07) (Duvenaud et al., 2015). The highlight
MLP is used to predict the property of the molecules, and the                    of this method lies in its interpretability. For example, the
gradient-based optimization can be employed to find the                          fragments contributing to molecule solubility such as hy-
continuous vectors with high predictive value of the prop-                       drophilic R-OH group can be obtained by backtracking the
erty. Owing to the continuity of the vector representation in                    model. Inspired by Duvenaud’s work, Coley et al. employed
the latent space, the gradient-based optimization combined                       a tensor-based convolutional embedding of attributed mo-
with the Bayesian inference can be utilized to quickly                           lecular graphs method to predict the molecular aqueous so-
7. . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.   Sci China Life Sci   October (2018) Vol.61 No.10. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1197




Figure 2     The encoding of the chemical reaction. A, B and C represent the reactants. P represents the main product.




lubility, which outperformed Duvenaud’s model (MAE is                                      reflects the degree of absorption. Predicting the bioavail-
0.424±0.005) (Coley et al., 2017). The model employed a                                    ability of a molecule can guide the medicinal chemist to
molecular tensor integrating the bond-level and atom-level                                 optimize its absorption properties. Tian et al. collected a
features to describe attributed molecular graph. Compared                                  dataset including 1,014 molecules and employed the MLR
with the Duvenaud’s model, Coley’s model used more atom-                                   model to predict bioavailability with structural fingerprints
level information to predict the molecular aqueous solubility.                             and molecular properties (Tian et al., 2011). Genetic function
   Since a good correlation was found between oral drug                                    approximation technique was used to make the selection of
absorption and Caco-2 permeability coefficient (Papp) (Ar-                                 molecular properties used for model training automatically,
tursson and Karlsson, 1991; Hubatsch et al., 2007), pre-                                   and the results gave a good predictive performance, with the
dicting the candidate drug Papp plays an important role to                                 correlation coefficient and RMSE of 0.71 and 0.2355, re-
evaluate the pharmacokinetics properties of candidate drugs.                               spectively.
Wang et al. collected 1,272 compounds with Caco-2 per-                                        Drug distribution is the process by which drugs circulate
meability data and used Boosting, SVM regression, PLS, and                                 with blood to interstitial fluid and intracellular fluid fol-
MLR to construct the prediction models with 30 descriptors                                 lowing drug absorption (Sim, 2015a). The distribution at
(Wang et al., 2016). The Boosting model showed the best                                    steady state (VDss) of a drug is the ratio of its dose in vivo to
results with excellent predictive ability (R2=0.81, root mean                              its plasma concentration at steady state. The VDss stands for
square error (RMSE)=0.31) for the test set, and this model                                 the extent to which a drug is distributed in the tissue and it is
followed strictly the Organization for Economic Co-opera-                                  an important index to evaluate the drug distribution. Pre-
tion and Development (OECD) principles about QSAR/                                         dicting VDss can guide medicinal chemists to make struc-
QSPR (OECD, 2014). A sequence of procedures complying                                      tural modifications for better pharmacokinetic properties.
with the OECD principle assures the rationality and relia-                                 Lombardo and Jing collected a dataset including 1,096 mo-
bility of the model.                                                                       lecules and constructed PLS and RF models to predict VDss
                                                                                           (Lombardo and Jing, 2016). The prediction results of their
Absorption, distribution, metabolism and excretion                                         model on the external test set was not satisfactory as only
Drug absorption is the process by which drugs enter the                                    about 50% molecules are within 2-fold error. Apparently, it is
bloodstram from the site of administration. The bioavail-                                  challenging to predict VDss value solely from molecular
ability is an important pharmacokinetic parameter which                                    structural information because there are many unknown
1198 . . . . . . . . . . . . . . . . . .Zhong, F., et al.   Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1198


factors that may affect VDss.                                                    networks training. In addition, the MGE-CNN model is
   After a drug is administrated into the body, it will first pass               highly flexible in which molecular fingerprints can be ad-
the metabolism system that might cause the drug for function                     justed according to specific problems. Xu et al. mapped the
loss, or produce toxic metabolites in some cases. Prediction                     toxicological features of fingerprints back to atomic levels
of the site of metabolism with high accuracy can guide the                       and obtained some highlighted fragments that correspond to
structural optimization for ensuring the metabolic stability of                  structural alerts defined in the ToxAlerts (Sushko et al.,
the molecule. A large amount of data related to drug meta-                       2012). Therefore, as a similarity to Duvenaud’s model, the
bolism have been collected, and many machine learning                            model of Xu et al. is also interpretable. Mayr et al. developed
methods have been used to predict the sites at which mole-                       a multi-task DNN model called DeepTox to predict the
cules are metabolized by different metabolic enzymes, in-                        toxicity and the DeepTox model obviously outperformed
cluding cytochrome P450s (CYP450s), aldehyde oxidase,                            other contestants in the Tox21 challenge (Mayr et al., 2016).
and UDP-glucuronosyltransferases (UGTs). For example,                            By sharing the same parameters, the multi-task neural net-
based on a neural networks method, XenoSite (Matlock et                          work model was trained to predict many different individual
al., 2015) can provide the possibility that the site of small                    tasks that are highly correlated. Compared with single-task
molecules metabolized by CYP450s with an overall accu-                           neural network, the performance of multi-task neural net-
racy of 87% (Zaretzki et al., 2013). In addition, the Xenosite                   work is ordinarily better because of the sharing parameters of
platform also uses a neural network trained on a large da-                       different tasks in helping the multi-task model for learning
tabase of UGT metabolism to predict UGT sites of the                             more common features.
compound metabolism (Dang et al., 2016).                                            Drug absorption, distribution, metabolism, excretion and
   Drug excretion is the process by which drugs and their                        drug toxicity in the body have some relevance and the multi-
metabolites are eliminated from the body. Drug metabolites                       tasking neural network can improve the prediction perfor-
are usually soluble in water and can be easily excreted while                    mance of these tasks. Kearnes et al. used ADME/T experi-
some drugs can be directly excreted without metabolism                           mental datasets of the Vertex Pharmaceuticals to compare the
(Sim, 2015b). Lombardo et al. used the PCA method to                             single-task and multi-task neural network, and their results
predict primary clearance mechanism and the model showed                         suggested that multi-task models would generate better re-
good discrimination results between different mechanisms,                        sults as expected (Kearnes et al., 2016a).
with a predictive accuracy of 84% (Lombardo et al., 2014).
Based on the elimination mechanism prediction model,
Lombardo et al. used the PLS model to predict the total                          MACHINE LEARNING STRATEGIES AND
human clearance and the PLS model performed well and was                         AVAILABLE PROGRAMS FOR DRUG DESIGN
competitive with animal scaling methods.                                         SCENARIOS

Toxicity and the ADME/T multi-task neural network                                Methods of the molecular representation
During the development of new drugs, pre-clinical and                            In drug design, molecular fingerprints, numbers, ASCII
clinical toxicity brings about the attrition of approximately                    strings and graphs that represent the molecules can be used
one-third of leading compounds (Guengerich, 2011).                               as the input features of machine learning methods.
Therefore, predicting the toxicity of compounds is helpful to                       The molecular fingerprints encode the molecular attributes
guide the optimization of lead compounds and reduce the                          as a series of binary bits (“1” indicates that the molecular
risk of failure during drug development. Traditionally, drug                     attribute exists, and “0” indicates that the molecular attribute
toxicity profiles (e.g., liver and kidney toxicity) are predicted                does not exist). In the field of the drug design, molecular
by rule-based expert knowledge and structural alerts, which                      fingerprints are constantly used to predict molecular prop-
tends to cause false positives and cannot extensively sum-                       erties and calculate molecular similarity because it is a
marize all essential structural features. Recently, due to the                   simple and effective method to represent the molecules. At
ability of handling diverse chemical characters and the merit                    present, the molecular fingerprints frequently used as the
of extracting features automatically, the deep learning                          input of the neural networks are structure-based 2D mole-
models yield good performance on toxicity prediction. For                        cular fingerprints, such as the Molecular ACCess System
example, based on the molecular graph encoding convolu-                          (MACCS) (Durant et al., 2003), the Extended-Connectivity
tional neural networks (MGE-CNN), Xu et al. built an acute                       Fingerprint (ECFP) (Rogers and Hahn, 2010), the Functional
oral toxicity prediction model, and the prediction results are                   Class Fingerprint (FCFP) and the Molprint2D (Bender et al.,
better than the previously reported models based on SVM                          2004). For example, MACCS has been employed in training
(Xu et al., 2017). The MGE-CNN model is consecutive be-                          an AAE model to search anti-cancer molecules (Kadurin et
cause the molecular encoding, feature extraction and model                       al., 2017a).
construction are carried out in the same process of the neural                      For a long time, chemists have used 2D molecular graphs
9. . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.   Sci China Life Sci   October (2018) Vol.61 No.10. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1199


to represent molecular structures and analyze molecular                                    1997), SMILES (Weininger, 2011) and the International
properties qualitatively. Amazingly, the development of AI                                 Chemical Identifier (InChI)(Heller et al., 2015). Among
makes it possible to quantify this process. CNN is a powerful                              them, SMILES is more widely used supported by many
tool to extract features from the molecular graph auto-                                    programs (e.g., ChemDraw, Cheopy, and RDKit) and data-
matically, which can be used for generating molecular re-                                  bases (e.g., PubChem and ZINC). RNN can be used to learn
presentation in predictions of bioactivity (Wallach et al.,                                the coding grammar of SMILES (Segler et al., 2018), which
2015), toxicity (Xu et al., 2017), physicochemical properties                              can be converted into the molecular graph. In addition,
(Duvenaud et al., 2015) and protein-ligand affinity (Jimenez                               SMILES can be directly used as an input feature of RNN in
et al., 2018). Compared with ECFP, the graph convolutional                                 predicting the molecular properties (Goh et al., 2017).
methods are more flexible because the graph architecture can                                 Molecular descriptors conventionally refer to the structural
be adjusted based on the given tasks. In addition, the graph                               or physicochemical properties of a molecule, which can be
convolutional architecture can be combined with neural                                     obtained by molecular encoding or through standard ex-
networks to predict the molecular properties, making the                                   periments (Todeschini and Consonni, 2009). The detailed
training process, molecular feature extraction and model                                   description of these descriptors has been reviewed elsewhere
construction completed simultaneously. The molecular graph                                 (Sahoo et al., 2016). The proper selection of the descriptors is
CNN fingerprints include Duvenaud’s graph convolutional                                    critical for machine learning, which can decrease the amount
fingerprints based on atomic radiation method (Duvenaud et                                 of computations, increase the model generalization ability
al., 2015), Kearnes’s graph convolutional fingerprints based                               and improve the performance and interpretability of the
on atoms, bonds and pairwise relationships (Kearnes et al.,                                model (Danishuddin and Khan, 2016). The common soft-
2016), and Coley’s graph convolutional fingerprints based                                  ware to calculate molecular descriptors includes Dragon
on the molecular tensor. The basic principle of the Duve-                                  (Mauri et al., 2006), Cheopy (Cao et al., 2013), PaDEL (Yap,
naud’s graph convolutional fingerprints is similar to the                                  2011) and Cinfony (O’Boyle and Hutchison, 2008). The
ECFP fingerprints and both of them gradually extend mo-                                    summary of the molecular representation is provided in Ta-
lecular substructures by atomic radiation methods. Specifi-                                ble 1.
cally, Duvenaud et al. first encoded atomic features (e.g.,
valence, atomic identity, and number of hydrogens) and bond                                Transfer learning for low data
features into vectors, then they used the atomic and bond
feature vectors to construct the atomic neighbor features to                               The deep learning methods have shown a good prospect in
generate the initial molecular feature vectors. CNN can be                                 drug design due to the strong data mining capabilities.
used to extract the features from the above initial feature                                However, the deep learning methods typically require a great
vectors at each iteration, and these values are then summed                                amount of training data, which has restricted its application
up as the molecular fingerprints. The underlying atomic and                                generally. For example, with only a small amount of the
bond features are expert-designed rather than learning from                                activity data available, it is difficult to predict the bioactivity
the molecular graph by the AI method. The advantage of                                     of the new molecules because low data cannot capture an
Duvenaud’s graph CNN is that it can generate the molecular                                 adequate chemical space. The transfer learning method can
fingerprints suitable for a given task, and it is interpretable                            be used in solving such problems by leveraging existing
because the molecular fragments related to the specific                                    knowledge obtained from other related data resources. As we
molecular properties can be obtained by backtracking                                       know, human experts can apply previously learned knowl-
through the neural network nodes. This model has been                                      edge to solve new problems and the ability helps us solve the
implemented in the DeepChem toolbox and the results of                                     problem efficiently. One of the directions of AI study is to
MoleculeNet benchmark tests suggest that the graph CNN                                     imitate this ability by a transferring learning scheme (Pan
can learn useful molecular features and it often performs                                  and Yang, 2010). The basic principle of the transfer learning
better than other models (Wu et al., 2017). In addition to                                 is to apply the knowledge seeking from some previous tasks
CNN, the recursive neural networks can also be used for                                    to a relevant target task with fewer training data. Further-
molecular representation. For instance, Gregor Urban et al.                                more, one-shot learning method has been proposed which
developed the inner and outer recursive neural networks for                                refers to the deep learning method that requires only a few
graph representation of the molecule (Urban et al., 2018).                                 training samples. It can transfer information between re-
Compared with Kearnes’s method, this method generally                                      levant, but different tasks by learning a meaningful distance
gives better prediction results on public data sets of the                                 metric (Vinyals et al., 2016). Altae-Tran et al. developed a
MoleculeNet benchmark tests (Wu et al., 2017).                                             one-shot learning method that combined the iterative re-
   The string representations of small molecules include the                               finement of long short-term neural networks with the graph
Wiswesser line-formula notation (WLN)(Smith and Wis-                                       CNN for low data learning (Altae-Tran et al., 2017; Good-
wesser, 1975), SYBYL line notation (SLN)(Ash et al.,                                       fellow et al., 2016). The model outperforms the RF and other
1200 . . . . . . . . . . . . . . . . . .Zhong, F., et al.   Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1200


Table 1   Summary of the molecular representation
              Representation methods                                                                   Examples
           Molecular fingerprints:                  MACCS was employed as the input and output of the AAE to search anti-cancer molecules (Kadurin
      MACCS, ECFP, FCFP, Molprint2D, etc.                                                 et al., 2017a).
                                                       CNN graph convolutional representation methods: Duvenaud graph convolution fingerprints
                                                    (Duvenaud et al., 2015), Kearnes graph convolution fingerprints (Kearnes et al., 2016b), and Coley’s
            Graphs: the molecular graph                                     graph convolution fingerprints (Coley et al., 2017).
                                                    Gregor Urban et al. developed the inner and outer recursive neural networks for graph representation
                                                                                   of the molecule (Urban et al., 2018).
                                                    Olivecrona et al. developed the deep reinforcement learning method to tune the RNN to generate the
                                                                   molecules with predicted biological activity (Olivecrona et al., 2017).
  ASCII strings: SMILES, InChI, SLN, WLN, etc.      SMILES can be directly used as an input feature of RNN to predict molecular properties (Goh et al.,
                                                                                                   2017).
                                                    Ma et al. used the DNN to predict molecular bioactivity with the union of the atom pair descriptor and
                                                                            the donor-acceptor pair descriptor (Ma et al., 2015).
           Numbers: molecular descriptor
                                                    Mayr et al. developed a multi-task DNN model to predict with the chemical descriptors (Mayr et al.,
                                                                                                   2016).



methods on the Tox21 and SIDER dataset. However, when                            stances when the samples are not enough or the feature
the toxicity data is utilized for training a model in predicting                 matrix is sparse. The training algorithm might only get a
a side effects dataset, it will completely fail because the                      local optimum and the accuracy is not satisfactory enough. In
relevance between the two datasets is rather weak.                               order to deal with this problem, the unsupervised pre-training
                                                                                 method such as deep belief network has been proposed to
The cross-validation method                                                      improve the parameter initialization, and the results suggest
                                                                                 that the method was more effective than the random initial
The cross-validation method is employed to evaluate the                          values (Ghasemi et al., 2017). The study of Ma et al. in-
performance of the model and the common practice is the                          dicated that the dropout strategy could effectively avoid
random-split cross validation. However, the random-split                         overfitting when training the QSAR dataset (Ma et al., 2015).
cross-validation method is often too optimistic for the esti-                    Moreover, compared with the sigmoid action function, ReLU
mation of model predictive effect because it weakens the                         action function is more suitable for the QSAR tasks as its
covariate changes in drug development through mixing dif-                        advantages in preventing the gradient disappear and local
ferent series data (Cortes et al., 2014). Alternatively, the                     optimum.
process of the time-split cross-validation was proposed,
where the datasets were divided into training and test sets
based on the experimental time order of the data (Chen et al.,                   The available AI source code for drug design
2012). Sheridan et al. compared different cross validation
methods used to estimate performance of the QSAR model                           In pharmaceutical industry, the commercial potential of
and their results showed that the R2 value given by time-split                   computer software for drug design is evident. However, there
cross validation method was much closer to the true pro-                         are still many researchers willing to share their programs on
spective predictive value (Sheridan, 2013). Guided by this                       github or other open source platforms, to integrate the AI
result, Ma et al. applied the time-split cross-validation rather                 methods with drug design methods. Several open source
than traditional random-spilt cross-validation to evaluate the                   implementation of AI-based drug design models are sum-
performance of the deep neural network in simulating the                         marized in Table 2. These open source projects will promote
realistic hit-to-lead process (Ma et al., 2015). For all of these                the widespread application of artificial intelligence technol-
studies, experimental time is a very important parameter, and                    ogies in the field.
time-split cross validation should be carried out in drug
discovery as long as the data of experimental time in-
formation is available.                                                          CONCLUSION AND FUTURE


The skills of training the deep neural networks                                  The AI technology, especially the deep learning method, can
                                                                                 be used to learn pharmaceutical knowledge (e.g., QSAR and
Although deep learning models outperform many traditional                        chemical structure) from vast amount of the pharmaceutical
machine learning methods, they still involve much more                           data. The learned knowledge can be then applied to discover
parameters and different architectures, which leads to some                      and design the molecule with desired properties, to optimize
difficulties while training, especially under the circum-                        the molecular properties, and to push forward the clinical
11 . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.    Sci China Life Sci   October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1201


Table 2    Summary of the AI implementation programs in drug design
                  Programs                                                    Websites                                                          Description
                                                                                                                        A free python library that incorporates many high
                 DeepChem                                   https://github.com/deepchem/deepchem                          quality AI algorithms for the drug discovery

        Neural Graph Fingerprints                          https://github.com/HIPS/neural-fingerprint                   CNN is used to generate molecular fingerprints to
                                                                                                                                 predict molecular properties.
                                                                                                                        The tensor-basd CNN is used to predict molecular
               Conv_qsar_fast                           https://github.com/connorcoley/conv_qsar_fast                                     properties.

          DeepNeuralNet-QSAR                           https://github.com/Merck/DeepNeuralNet-QSAR                         Multi-task DNN is used to predict molecular
                                                                                                                                            activity.
                                                                                                                           A rescoring approach combining the RF with
                  DeltaVina                                https://github.com/chengwang88/deltavina                                 AutoDock scoring function
                                                                                                                           An implementation of VAE generation model
               Chemical VAE                          https://github.com/aspuru-guzik-group/chemical_vae                       proposed by Gómez-Bombarelli et al.

 ORGANIC (Sanchez-Lengeling, 2017)                    https://github.com/aspuru-guzik-group/ORGANIC                     A generative model for de novo molecule design
                                                                                                                                    with desired properties
                                                                                                                        A generative model for de novo molecule design by
                REINVENT                              https://github.com/MarcusOlivecrona/REINVENT                           using RNN and reinforcement learning
 Open Drug Discovery Toolkit (ODDT)                                                                                      A modular and comprehensive toolkit for use in
                                                                     https://github.com/oddt/oddt                          cheminformatics and molecular modeling
      (Wójcikowski et al., 2015)

   JunctionTree VAE (Jin et al., 2018)           https://github.com/wengong-jin/icml18-jtnn/tree/master/mol- A generative model for de novo molecular design
                                                                            vae                                         based on junction tree VAE
                                                                                                                          A score evaluating synthetic complexity of the
                   SCScore                                   https://github.com/connorcoley/scscore                                         molecule

              InnerOuterRNN                         https://github.com/Chemoinformatics/InnerOuterRNN                    Two kinds of recursive neural networks used to
                                                                                                                                 predict molecular properties


approval success rate of the molecule. The AI technology has                               Compliance and ethics            The author(s) declare that they have no conflict
breathed a new life into the computer-aided drug design                                    of interest.

owing to its powerful data mining capabilities. However,
some difficult problems may still exist: (1) As a data mining                              Acknowledgements This work was supported by the National Natural
technology, the amount of available data directly affects the                              Science Foundation of China (21210003 and 81230076 to H.J., 81773634 to
performance of the related deep learning models since the                                  M.Z. and 81430084 to K.C.), the “Personalized Medicines—Molecular
                                                                                           Signature-based Drug Discovery and Development”, Strategic Priority
successful training of deep neural networks highly relies on
                                                                                           Research Program of the Chinese Academy of Sciences (XDA12050201 to
large amount of data. The development of transfer learning                                 M.Z.), National Key Research & Development Plan (2016YFC1201003 to
technology may be a potential approach for solving this                                    M.Z.), and the National Basic Research Program (2015CB910304 to X.L.).
problem. (2) The deep learning method is a “black box” and
the mechanism of the model remains mysterious. The                                         Abagyan, R., Totrov, M., and Kuznetsov, D. (1994). ICM—A new method
                                                                                              for protein modeling and design: Applications to docking and structure
counterfactual probe (e.g., LIME) was used to open the black
                                                                                              prediction from the distorted native conformation. J Comput Chem 15,
box of the deep learning method (Voosen, 2017) and the                                        488–506.
information bottleneck new theory was proposed to explain                                  Ain, Q.U., Aleksandrova, A., Roessler, F.D., and Ballester, P.J. (2015).
the mechanism of the deep learning method (Tishby and                                         Machine-learning scoring functions to improve structure-based binding
                                                                                              affinity prediction and virtual screening. WIREs Comput Mol Sci 5,
Zaslavsky, 2015). However, the studies trying to reveal the                                   405–424.
deep learning models are still in their early stages. (3)                                  Altae-Tran, H., Ramsundar, B., Pappu, A.S., and Pande, V. (2017). Low
Training neural network models involves adjusting many                                        data drug discovery with one-shot learning. ACS Cent Sci 3, 283–293.
parameters but there are only a few practical guidelines, and                              Andras, P. (2017). High-dimensional function approximation with neural
                                                                                              networks for large volumes of data. IEEE Trans Neural Netw Learn
the complete theoretical systems for the optimizations of                                     Syst 99, 1–9.
these models are still out of reach.                                                       Angermueller, C., Pärnamaa, T., Parts, L., and Stegle, O. (2016). Deep
  In the near future, the AI technology will be expected to                                   learning for computational biology. Mol Syst Biol 12, 878.
cover all the aspects of new drug discovery and develop-                                   Artursson, P., and Karlsson, J. (1991). Correlation between oral drug
                                                                                              absorption in humans and apparent drug permeability coefficients in
ment. An automated drug development AI platform that in-                                      human intestinal epithelial (Caco-2) cells. Biochem Biophys Res
tegrates theoretical computation results (e.g., molecular                                     Commun 175, 880–885.
docking, molecular dynamics simulation, and quantum                                        Ash, S., Cline, M.A., Homer, R.W., Hurst, T., and Smith, G.B. (1997).
                                                                                              ChemInform abstract: SYBYL line notation (SLN): a versatile language
chemistry calculation), omics data, chemistry data and bio-
                                                                                              for chemical structure representation. ChemInform 28, no.
medical data will emerge and we expect to witness a re-                                    Ashburn, T.T., and Thor, K.B. (2004). Drug repositioning: identifying and
volution in the new drug discovery campaign.                                                  developing new uses for existing drugs. Nat Rev Drug Discov 3, 673–
1202 . . . . . . . . . . . . . . . . . .Zhong, F., et al.      Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1202


   683.                                                                                 molecular fingerprints. In Proceedings of the 28th International
Bai, F., Morcos, F., Cheng, R.R., Jiang, H., and Onuchic, J.N. (2016).                  Conference on Neural Information Processing Systems, pp. 2224-2232.
   Elucidating the druggable interface of protein-protein interactions using        Esposito, E.X., Hopfinger, A.J., and Madura, J.D. (2004). Methods for
   fragment docking and coevolutionary analysis. Proc Natl Acad Sci USA                 applying the quantitative structure-activity relationship paradigm.
   113, E8051–E8058.                                                                    Methods Mol Biol 275, 131-214.
Bender, A., And, H.Y.M., Glen, R.C., and Reiling, S. (2004). Similarity             Falchi, F., Caporuscio, F., and Recanatini, M. (2014). Structure-based
   searching of chemical databases using atom environment descriptors                   design of small-molecule protein-protein interaction modulators: the
   (MOLPRINT 2D): evaluation of performance. J Chem Inf Comput Sci                      story so far. Future Medicinal Chem 6, 343–357.
   44, 1708–1718.                                                                   Free, S.M., and Wilson, J.W. (1964). A mathematical contribution to
Cabreiro, F., Au, C., Leung, K.Y., Vergara-Irigaray, N., Cocheme, H.M.,                 structure-activity studies. J Med Chem 7, 395–399.
   Noori, T., Weinkove, D., Schuster, E., Greene, N.D., and Gems, D.                Friesner, R.A., Banks, J.L., Murphy, R.B., Halgren, T.A., Klicic, J.J.,
   (2013). Metformin retards aging in C. elegans by altering microbial                  Mainz, D.T., Repasky, M.P., Knoll, E.H., Shelley, M., and Perry, J.K.
   folate and methionine metabolism. Cell 153, 228–239.                                 (2004). Glide: a new approach for rapid, accurate docking and scoring.
Cao, D.S., Xu, Q.S., Hu, Q.N., and Liang, Y.Z. (2013). ChemoPy: freely                  1. Method and assessment of docking accuracy. J Med Chem 47, 1739–
   available python package for computational biology and chemoinfor-                   1749.
   matics. Bioinformatics 29, 1092–1094.                                            Ghasemi, F., Mehridehnavi, A.R., Fassihi, A., and Pérez-Sánchez, H.
Chen, B., Sheridan, R.P., Hornak, V., and Voigt, J.H. (2012). Comparison of             (2017). Deep neural network in biological activity prediction using deep
   random forest and pipeline pilot naïve bayes in prospective QSAR                     belief network. Appl Soft Comput 62, doi: 10.1016/j.asoc.2017.09.040.
   predictions. J Chem Inf Model 52, 792–803.                                       Goh, G.B., Hodas, N.O., Siegel, C., and Vishnu, A. (2017). SMILES2Vec:
Chen, R., Li, L., and Weng, Z. (2003). ZDOCK: an initial-stage protein-                 An Interpretable General-Purpose Deep Neural Network for Predicting
   docking algorithm. Proteins 52, 80–87.                                               Chemical Properties. arXiv:1712.02034v2.
Chen, Y.C. (2015). Beware of docking! Trends Pharmacol Sci 36, 78–95.               Gómez-Bombarelli, R., Wei, J.N., Duvenaud, D., Hernández-Lobato, J.M.,
Coley, C.W., Barzilay, R., Green, W.H., Jaakkola, T.S., and Jensen, K.F.                Sánchez-Lengeling, B., Sheberla, D., Aguilera-Iparraguirre, J., Hirzel,
   (2017). Convolutional embedding of attributed molecular graphs for                   T.D., Adams, R.P., and Aspuru-Guzik, A. (2018). Automatic chemical
   physical property prediction. J Chem Inf Model 57, 1757–1772.                        design using a data-driven continuous representation of molecules. ACS
Coley, C.W., Rogers, L., Green, W.H., and Jensen, K.F. (2018). SCScore:                 Cent Sci 4, 268–276.
   synthetic complexity learned from a reaction corpus. J Chem Inf Model            Goodfellow, I., Bengio, Y., and Courville, A. (2016). Deep Learning
   58, 252–261.                                                                         (Cambridge: The MIT Press).
Copeland, R.A. (2010). The dynamics of drug-target interactions: drug-              Guengerich, F.P. (2011). Mechanisms of drug toxicity and relevance to
   target residence time and its impact on efficacy and safety. Expert Opin             pharmaceutical development. Drug Metab Pharmacokinetics 26, 3–14.
   Drug Discovery 5, 305–310.                                                       Hansch, C., and Fujita, T. (1964). Additions and corrections -ρ-σ-π analysis.
Cortes, C., Kuznetsov, V., and Mohri, M. (2014). Ensemble methods for                   A method for the correlation of biological activity and chemical
   structured prediction. Proceedings of 31st International Conference on               structure. J Am Chem Soc 86, 5710.
   Machine Learning 2014, 1134–1142.                                                Hartenfeller, M., and Schneider, G. (2011). De novo drug design. Methods
Cukuroglu, E., Engin, H.B., Gursoy, A., and Keskin, O. (2014). Hot spots                Mol Biol 672, 299–323.
   in protein–protein interfaces: Towards drug discovery. Prog Biophys              Hassan Baig, M., Ahmad, K., Roy, S., Mohammad Ashraf, J., Adil, M.,
   Mol Biol 116, 165–173.                                                               Haris Siddiqui, M., Khan, S., Amjad Kamal, M., Provazník, I., and
Dahl, G.E., Jaitly, N., and Salakhutdinov, R. (2014). Multi-task neural                 Choi, I. (2015). Computer aided drug design: success and limitations.
   networks for QSAR predictions. Comput Sci, arXiv:1406.1231v1.                        CPD 22, 572–581.
Dang, N.L., Hughes, T.B., Krishnamurthy, V., and Swamidass, S.J. (2016).            Heller, S.R., McNaught, A., Pletnev, I., Stein, S., and Tchekhovskoi, D.
   A simple model predicts UGT-mediated metabolism. Bioinformatics 32,                  (2015). InChI, the IUPAC international chemical identifier. J Chemin-
   3183–3189.                                                                           form 7, 23.
Danishuddin, and Khan, A.U. (2016). Descriptors and their selection                 Higueruelo, A.P., Jubb, H., and Blundell, T.L. (2013). Protein-protein
   methods in QSAR analysis: paradigm for drug design. Drug Discov                      interactions as druggable targets: recent technological advances. Curr
   Today 21, 1291–1302.                                                                 Opin Pharmacol 13, 791–796.
De Haes, W., Frooninckx, L., Van Assche, R., Smolders, A., Depuydt, G.,             Huang, S.Y., and Zou, X. (2010). Inclusion of solvation and entropy in the
   Billen, J., Braeckman, B.P., Schoofs, L., and Temmerman, L. (2014).                  knowledge-based scoring function for protein-ligand interactions. J
   Metformin promotes lifespan through mitohormesis via the peroxir-                    Chem Inf Model 50, 262–273.
   edoxin PRDX-2. Proc Natl Acad Sci USA 111, E2501–E2509.                          Huang, S.Y., Grinter, S.Z., and Zou, X. (2010). Scoring functions and their
DiMasi, J.A., Grabowski, H.G., and Hansen, R.W. (2016). Innovation in the               evaluation methods for protein-ligand docking: recent advances and
   pharmaceutical industry: New estimates of R&D costs. J Health                        future directions. Phys Chem Chem Phys 12, 12899–12908.
   Economics 47, 20–33.                                                             Hubatsch, I., Ragnarsson, E.G.E., and Artursson, P. (2007). Determination
Dobchev, D., Pillai, G., and Karelson, M. (2014). In silico machine learning            of drug permeability and prediction of drug absorption in Caco-2
   methods in drug development. CTMC 14, 1913–1922.                                     monolayers. Nat Protoc 2, 2111–2119.
Du, T., Liao, L., Wu, C.H., and Sun, B. (2016). Prediction of residue-              Jimenez, J., Skalic, M., Martinez-Rosell, G., and De Fabritiis, G. (2018).
   residue contact matrix for protein-protein interaction with Fisher score             KDEEP: protein-ligand absolute binding affinity prediction via 3D-
   features and deep learning. Methods 110, 97–105.                                     convolutional neural networks. J Chem Inf Model 58, 287–296.
Duch, W., Swaminathan, K., and Meller, J. (2007). Artificial intelligence           Jin, W., Barzilay, R., and Jaakkola, T. (2018). Junction tree variational
   approaches for rational drug design and discovery. CPD 13, 1497–1508.                autoencoder for molecular graph generation. arXiv:1802.04364v2.
Dudek, A., Arodz, T., and Galvez, J. (2006). Computational methods in               Kadurin, A., Aliper, A., Kazennov, A., Mamoshina, P., Vanhaelen, Q.,
   developing quantitative structure-activity relationships (QSAR): a                   Khrabrov, K., and Zhavoronkov, A. (2017a). The cornucopia of
   review. CCHTS 9, 213–228.                                                            meaningful leads: Applying deep adversarial autoencoders for new
Durant, J.L., Leland, B.A., Henry, D.R., and Nourse, J.G. (2003).                       molecule development in oncology. Oncotarget 8, 10883.
   Reoptimization of MDL keys for use in drug discovery. J Chem Inf                 Kadurin, A., Nikolenko, S., Khrabrov, K., Aliper, A., and Zhavoronkov, A.
   Comput Sci 34, 1273–1280.                                                            (2017b). druGAN: An advanced generative adversarial autoencoder
Duvenaud, D., Maclaurin, D., Aguilera-Iparraguirre, J., Hirzel, T., and                 model for de novo generation of new molecules with desired molecular
   Adams, R.P. (2015). Convolutional networks on graphs for learning                    properties in silico. Mol Pharm 14, 3098–3104.
13 . . . . . . . . . . . . . . . . . . . . . . . Zhong, F., et al.   Sci China Life Sci   October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1203


Kearnes, S., Goldman, B., and Pande, V. (2016a). Modeling industrial                      Mauri, A., Consonni, V., Pavan, M., and Todeschini, R. (2006). DRAGON
    ADMET data with multitask networks. arXiv:1606.08793v3.                                  software: An easy approach to molecular descriptor calculations. Match
Kearnes, S., Mccloskey, K., Berndl, M., Pande, V., and Riley, P. (2016b).                    Commun Math Comput Chem 56, 237–248.
    Molecular graph convolutions: moving beyond fingerprints. J Comput                    Mayr, A., Klambauer, G., Unterthiner, T., and Hochreiter, S. (2016).
    Aid Mol Design 30, 1–14.                                                                 DeepTox: toxicity prediction using deep learning. Front Environ Sci,
Khamis, M.A., Gomaa, W., and Ahmed, W.F. (2015). Machine learning in                         https://doi.org/10.3389/fenvs.2015.00080.
    computational docking. Artif Intell Med 63, 135–152.                                  Melville, J., Burke, E., and Hirst, J. (2009). Machine learning in virtual
Kim, K.H., Kim, N.D., and Seong, B.L. (2010). Pharmacophore-based                            screening. CCHTS 12, 332–343.
    virtual screening: a review of recent applications. Expert Opin Drug                  Mnih, V., Kavukcuoglu, K., Silver, D., Rusu, A.A., Veness, J., Bellemare,
    Discov 5, 205–222.                                                                       M.G., Graves, A., Riedmiller, M., Fidjeland, A.K., Ostrovski, G., et al.
Kinnings, S.L., Liu, N., Tonge, P.J., Jackson, R.M., Xie, L., and Bourne, P.                 (2015). Human-level control through deep reinforcement learning.
    E. (2011). A machine learning-based method to improve docking                            Nature 518, 529–533.
    scoring functions and its application to drug repurposing. J Chem Inf                 Mullard, A. (2017). The drug-maker’s guide to the galaxy. Nature 549,
    Model 51, 408–419.                                                                       445–447.
Klaeger, S., Heinzlmeir, S., Wilhelm, M., Polzer, H., Vick, B., Koenig, P.                Myint, K.Z., and Xie, X.Q. (2010). Recent advances in fragment-based
    A., Reinecke, M., Ruprecht, B., Petzoldt, S., Meng, C., et al. (2017).                   QSAR and multi-dimensional QSAR methods. IJMS 11, 3846–3866.
    The target landscape of clinical kinase drugs. Science 358, eaan4368.                 Ning, X., and Karypis, G. (2011). In silico structure-activity-relationship
Labbé, C.M., Kuenemann, M.A., Zarzycka, B., Vriend, G., Nicolaes, G.A.                       (SAR) models from machine learning: a review. Drug Dev Res 72, 138–
    F., Lagorce, D., Miteva, M.A., Villoutreix, B.O., and Sperandio, O.                      146.
    (2016). iPPI-DB: an online database of modulators of protein-protein                  O’Boyle, N.M., and Hutchison, G.R. (2008). Cinfony—combining Open
    interactions. Nucleic Acids Res 44, D542–D547.                                           Source cheminformatics toolkits behind a common interface. Chem
Lavecchia, A., and Giovanni, C. (2013). Virtual screening strategies in drug                 Cent J 2, 1–10.
    discovery: a critical review. CMC 20, 2839–2860.                                      OECD. (2014). Guidance document on the validation of (quantitative)
LeCun, Y., Bengio, Y., and Hinton, G. (2015). Deep learning. Nature 521,                     structure-activity relationship [(Q)Sar] models. 69, 1–154.
    436–444.                                                                              Olivecrona, M., Blaschke, T., Engkvist, O., and Chen, H. (2017). Molecular
Leelananda, S.P., and Lindert, S. (2016). Computational methods in drug                      de-novo design through deep reinforcement learning. J Cheminform 9,
    discovery. Beilstein J Org Chem 12, 2694–2718.                                           48.
Li, H., Hou, J., Adhikari, B., Lyu, Q., and Cheng, J. (2017). Deep learning               Pan, S.J., and Yang, Q. (2010). A survey on transfer learning. IEEE Trans
    methods for protein torsion angle prediction. BMC BioInf 18, 417.                        Knowl Data Eng 22, 1345–1359.
Liew, C.Y., Ma, X.H., Liu, X., and Yap, C.W. (2009). SVM model for                        Pereira, J.C., Caffarena, E.R., and Dos Santos, C.N. (2016). Boosting
    virtual screening of Lck inhibitors. J Chem Inf Model 49, 877.                           docking-based virtual screening with deep learning. J Chem Inf Model
Lombardo, F., and Jing, Y. (2016). In silico prediction of volume of                         56, 2495.
    distribution in humans. Extensive data set and the exploration of linear              Pu, Y., Wang, W., Henao, R., Chen, L., Gan, Z., Li, C., and Carin, L.
    and nonlinear methods coupled with molecular interaction fields                          (2017). Adversarial symmetric variational autoencoder. ar-
    descriptors. J Chem Inf Model 56, 2042–2052.                                             Xiv:1711.04915v2.
Lombardo, F., Obach, R.S., Varma, M.V., Stringer, R., and Berellini, G.                   Ramsundar, B., Liu, B., Wu, Z., Verras, A., Tudor, M., Sheridan, R.P., and
    (2014). Clearance mechanism assignment and total clearance prediction                    Pande, V. (2017). Is multitask deep learning practical for pharma? J
    in human based upon in silico models. J Med Chem 57, 4397–4405.                          Chem Inf Model 57, 2068–2076.
Lotfi Shahreza, M., Ghadiri, N., Mousavi, S.R., Varshosaz, J., and Green, J.              Repasky, M.P., Shelley, M., and Friesner, R.A. (2007). Flexible Ligand
    R. (2017). A review of network-based approaches to drug repositioning.                   Docking with Glide (John Wiley & Sons, Inc.).
    Brief Bioinform, doi: 10.1093/bib/bbx017.                                             Rogers, D., and Hahn, M. (2010). Extended-connectivity fingerprints. J
Luo, Y., Zhao, X., Zhou, J., Yang, J., Zhang, Y., Kuang, W., Peng, J., Chen,                 Chem Inf Model 50, 742–754.
    L., and Zeng, J. (2017). A network integration approach for drug-target               Sahoo, S., Adhikari, C., Kuanar, M., and Mishra, B. (2016). A short review
    interaction prediction and computational drug repositioning from                         of the generation of molecular descriptors and their applications in
    heterogeneous information. Nat Commun 8, 573.                                            quantitative structure property/activity relationships. CAD 12, 181–205.
Lusci, A., Pollastri, G., and Baldi, P. (2013). Deep architectures and deep               Sanchez-Lengeling, B., Outeiral, C., Guimaraes, G.L., and Aspuru-Guzik,
    learning in chemoinformatics: the prediction of aqueous solubility for                   A. (2017). Optimizing distributions over molecular space. An
    drug-like molecules. J Chem Inf Model 53, 1563–1575.                                     Objective-Reinforced Generative Adversarial Network for Inverse-
Ma, J., Sheridan, R.P., Liaw, A., Dahl, G.E., and Svetnik, V. (2015). Deep                   design Chemistry (ORGANIC). ChemRxiv Preprint.
    neural nets as a method for quantitative structure-activity relationships.            Santos, R., Ursu, O., Gaulton, A., Bento, A.P., Donadi, R.S., Bologa, C.G.,
    J Chem Inf Model 55, 263–274.                                                            Karlsson, A., Al-Lazikani, B., Hersey, A., Oprea, T.I., et al. (2017). A
Ma, X., Jia, J., Zhu, F., Xue, Y., Li, Z., and Chen, Y. (2009). Comparative                  comprehensive map of molecular drug targets. Nat Rev Drug Discov
    analysis of machine learning methods in ligand-based virtual screening                   16, 19–34.
    of large compound libraries. CCHTS 12, 344–357.                                       Schaarschmidt, J., Monastyrskyy, B., Kryshtafovych, A., and Bonvin, A.
Maheshwari, S., and Brylinski, M. (2016). Template-based identification of                   (2017). Assessment of contact predictions in CASP12: co-evolution and
    protein-protein interfaces using eFindSitePPI. Methods 93, 64–71.                        deep learning coming of age. Proteins 86, https://doi.org/10.1002/
Martin-Montalvo, A., Mercken, E.M., Mitchell, S.J., Palacios, H.H., Mote,                    prot.25407.
    P.L., Scheibye-Knudsen, M., Gomes, A.P., Ward, T.M., Minor, R.K.,                     Schmidhuber, J. (2015). Deep learning in neural networks: An overview.
    Blouin, M.J., et al. (2013). Metformin improves healthspan and lifespan                  Neural Networks 61, 85–117.
    in mice. Nat Commun 4, 2192.                                                          Schneider, G., Funatsu, K., Okuno, Y., and Winkler, D. (2017). De novo
Mason, J.S. (2007). Introduction to the volume and overview of computer-                     drug design—Ye olde scoring problem revisited. Mol Inform 36, https://
    assisted drug design in the drug discovery process. In Taylor, J.B., and                 doi.org/10.1002/minf.201681031.
    Triggle, D.J., ed. Comprehensive Medicinal Chemistry II (Elsevier), pp.               Schneidman-Duhovny, D., Inbar, Y., Nussinov, R., and Wolfson, H.J.
    1–11.                                                                                    (2005). PatchDock and SymmDock: servers for rigid and symmetric
Matlock, M.K., Hughes, T.B., and Swamidass, S.J. (2015). XenoSite                            docking. Nucleic Acids Res 33, W363–W367.
    server: a web-available site of metabolism prediction tool. Bioinfor-                 Scott, D.E., Bayly, A.R., Abell, C., and Skidmore, J. (2016). Small
    matics 31, 1136–1137.                                                                    molecules, big targets: drug discovery faces the protein-protein
1204 . . . . . . . . . . . . . . . . . .Zhong, F., et al.     Sci China Life Sci    October (2018) Vol.61 No.10 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1204


   interaction challenge. Nat Rev Drug Discov 15, 533–550.                            the Neural Information Processing Systems Conference.
Segler, M.H.S., Kogej, T., Tyrchan, C., and Waller, M.P. (2018). Generating        Vohora, D., and Singh, G. (2017). Pharmaceutical Medicine and
   focussed molecule libraries for drug discovery with recurrent neural               Translational Clinical Research (Academic Press).
   networks. ACS Cent Sci 4, 120-131.                                              Voosen, P. (2017). The AI detectives. Science 357, 22–27.
Sheridan, R.P. (2013). Time-split cross-validation as a method for                 Wallach, I., Dzamba, M., and Heifets, A. (2015). AtomNet: A deep
   estimating the goodness of prospective prediction.. J Chem Inf Model               convolutional neural network for bioactivity prediction in structure-
   53, 783–790.                                                                       based drug discovery. Mathematische Zeitschrift 47, 34–46.
Shin, W.H., Christoffer, C.W., and Kihara, D. (2017). In silico structure-         Wang, C., and Zhang, Y. (2017). Improving scoring-docking-screening
   based approaches to discover protein-protein interaction-targeting                 powers of protein-ligand scoring functions using random forest. J
   drugs. Methods 131, 22–32.                                                         Comput Chem 38, 169–177.
Shoemaker, R.H. (2006). The NCI60 human tumour cell line anticancer                Wang, J., Luo, C., Shan, C., You, Q., Lu, J., Elf, S., Zhou, Y., Wen, Y.,
   drug screen. Nat Rev Cancer 6, 813–823.                                            Vinkenborg, J.L., Fan, J., et al. (2015). Inhibition of human copper
Sim, D.S.M. (2015a). Drug Distribution (Springer International Publish-               trafficking by a small molecule significantly attenuates cancer cell
   ing).                                                                              proliferation. Nat Chem 7, 968–979.
Sim, D.S.M. (2015b). Drug elimination. In Chan, Y., Ng, K., and Sim, D.,           Wang, N.N., Dong, J., Deng, Y.H., Zhu, M.F., Wen, M., Yao, Z.J., Lu, A.P.,
   ed. Pharmacological Basis of Acute Care (Springer, Cham), pp. 37-47.               Wang, J.B., and Cao, D.S. (2016). ADME properties evaluation in drug
Smith, E.G., and Wiswesser, W.J. (1975). The Wiswesser Line-Formula                   discovery: prediction of Caco-2 cell permeability using a combination
   Chemical Notation (New York: McGraw-Hill).                                         of NSGA-II and boosting. J Chem Inf Model 56, 763–773.
Spencer, M., Eickholt, J., and Jianlin Cheng, J. (2015). A deep learning           Wang, S., Sun, S., Li, Z., Zhang, R., and Xu, J. (2017). Accurate de novo
   network approach to ab initio protein secondary structure prediction.              prediction of protein contact map by ultra-deep learning model. PLoS
   IEEE/ACM Trans Comput Biol Bioinf 12, 103–112.                                     Comput Biol 13, e1005324.
Subramanian, G., Ramsundar, B., Pande, V., and Denny, R.A. (2016).                 Wang, W., Yang, S., Zhang, X., and Li, J. (2014). Drug repositioning by
   Computational modeling of β-secretase 1 (BACE-1) inhibitors using                  integrating target information through a heterogeneous network model.
   ligand based approaches. J Chem Inf Model 56, 1936–1949.                           Bioinformatics 30, 2923–2930.
Sushko, I., Salmina, E., Potemkin, V.A., Poda, G., and Tetko, I.V. (2012).         Weininger, D. (2011). Simplified Molecular Input Line Entry Specification.
   ToxAlerts: a web server of structural alerts for toxic chemicals and            Willett, P. (2006). Similarity-based virtual screening using 2D fingerprints.
   compounds with potential adverse reactions. J Chem Inf Model 52,                   Drug Discovery Today 11, 1046–1053.
   2310–2316.                                                                      Wójcikowski, M., Zielenkiewicz, P., and Siedlecki, P. (2015). Open Drug
Szklarczyk, D., Franceschini, A., Wyder, S., Forslund, K., Heller, D.,                Discovery Toolkit (ODDT): a new open-source player in the drug
   Huerta-Cepas, J., Simonovic, M., Roth, A., Santos, A., Tsafou, K.P., et            discovery field. J Cheminform 7, 26.
   al. (2015). STRING v10: protein-protein interaction networks,                   Wu, Z., Ramsundar, B., Feinberg, E.N., Gomes, J., Geniesse, C., Pappu, A.
   integrated over the tree of life. Nucleic Acids Res 43, D447–D452.                 S., Leswing, K., and Pande, V. (2017). MoleculeNet: A benchmark for
Talele, T., Khedkar, S., and Rigby, A. (2010). Successful applications of             molecular machine learning. arXiv:1703.00564v2.
   computer aided drug discovery: moving drugs from concept to the                 Xing, J., Lu, W., Liu, R., Wang, Y., Xie, Y., Zhang, H., Shi, Z., Jiang, H.,
   clinic. CTMC 10, 127–141.                                                          Liu, Y.C., Chen, K., et al. (2017). Machine-learning-assisted approach
Tian, S., Li, Y., Wang, J., Zhang, J., and Hou, T. (2011). ADME evaluation            for discovering novel inhibitors targeting bromodomain-containing
   in drug discovery. 9. Prediction of oral bioavailability in humans based           protein 4. J Chem Inf Model 57, 1677–1690.
   on molecular properties and structural fingerprints. Mol Pharm 8, 841–          Xu, Y., Pei, J., and Lai, L. (2017). Deep learning based regression and
   851.                                                                               multiclass models for acute oral toxicity prediction with automatic
Tishby, N., and Zaslavsky, N. (2015). Deep learning and the information               chemical feature extraction. J Chem Inf Model 57, 2672–2685.
   bottleneck principle. Paper presented at: Information Theory Workshop,          Xue, L.C., Dobbs, D., Bonvin, A.M.J.J., and Honavar, V. (2015).
   arXiv:1503.02406v1.                                                                Computational prediction of protein interfaces: A review of data driven
Todeschini, R., and Consonni, V. (2009). Molecular Descriptors for                    methods. FEBS Lett 589, 3516–3526.
   Chemoinformatics (Wiley-VCH).                                                   Yamanishi, Y., Araki, M., Gutteridge, A., Honda, W., and Kanehisa, M.
Turner, J.R. (2010). New Drug Development (Springer New York).                        (2008). Prediction of drug-target interaction networks from the
Unterthiner, T., Mayr, A., Klambauer, G., Steijaert, M., Ceulemans, H.,               integration of chemical and genomic spaces. Bioinformatics 24, i232–
   Wegner, J.K., and Hochreiter, S. (2014). Deep learning as an                       i240.
   opportunity in virtual screening. Paper presented at: The Workshop              Yap, C.W. (2011). PaDEL-descriptor: an open source software to calculate
   on Deep Learning & Representation Learning.                                        molecular descriptors and fingerprints. J Comput Chem 32, 1466–1474.
Urban, G., Subrahmanya, N., and Baldi, P. (2018). Inner and outer recursive        Zaretzki, J., Matlock, M., and Swamidass, S.J. (2013). XenoSite: accurately
   neural networks for chemoinformatics applications. J Chem Inf Model                predicting CYP-mediated sites of metabolism with neural networks. J
   58, 207–211.                                                                       Chem Inf Model 53, 3373–3383.
Vakser, I.A. (2014). Protein-protein docking: from interaction to                  Zhang, Q.C., Petrey, D., Norel, R., and Honig, B.H. (2010). Protein
   interactome. BioPhys J 107, 1785–1793.                                             interface conservation across structure space. Proc Natl Acad Sci USA
Valkov, E., Sharpe, T., Marsh, M., Greive, S., and Hyvonen, M. (2012).                107, 10896–10901.
   Targeting protein-protein interactions and fragment-based drug dis-             Zsoldos, Z., Reid, D., Simon, A., Sadjad, S.B., and Johnson, A.P. (2007).
   covery. Top Curr Chem 317, 145–179.                                                eHiTS: a new fast, exhaustive flexible ligand docking system. J Mol
Vinyals, O., Blundell, C., Lillicrap, T., Kavukcuoglu, K., and Wierstra, D.           Graphics Model 26, 198–212.
   (2016). Matching networks for one shot learning. Papers published at
