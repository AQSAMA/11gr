                           REVIEWS                                                                                         Drug Discovery Today  Volume 26, Number 1  January 2021



                                               Teaser Artificial intelligence-integrated drug discovery and development has accelerated the
                                                  growth of the pharmaceutical sector, leading to a revolutionary change in the pharma
                                               industry. Here, we discuss areas of integration, tools, and techniques utilized in enforcing
                                                                                        AI, ongoing challenges, and ways to overcome them.




Reviews  KEYNOTE REVIEW   Artificial intelligence in drug
                           discovery and development
                           Debleena Paulz, Gaurav Sanapz, Snehal Shenoyz,                                                                   Rakesh K. Tekade,
                                                                                                                                            currently an associate
                                                                                                                                            professor in NIPER,
                           Dnyaneshwar Kalyane, Kiran Kalia and Rakesh K. Tekade                                                            Ahmedabad, is an
                                                                                                                                            academic-researcher with
                           National Institute of Pharmaceutical Education and Research-Ahmedabad (NIPER-A), An Institute of National        >10 years of teaching and
                           Importance, Government of India, Department of Pharmaceuticals, Ministry of Chemicals and Fertilizers, Palaj,    research experience. Dr
                           Opp. Air Force Station, Gandhinagar, 382355, Gujarat, India                                                      Tekade’s research group
                                                                                                                                            investigates the design, development, and
                                                                                                                                            characterization of targeted nanotechnology-based
                                                                                                                                            products for the site-specific delivery of therapeutic
                           Artificial Intelligence (AI) has recently started to gear-up its application in                                  drugs, siRNA, miRNA, and so on, for the treatment of
                           various sectors of the society with the pharmaceutical industry as a front-                                      cancer, diabetes, arthritis, and neurological disorders.
                                                                                                                                            He has coauthored >100 peer-reviewed publications
                           runner beneficiary. This review highlights the impactful use of AI in                                            in international journals, contributed >50
                           diverse areas of the pharmaceutical sectors viz., drug discovery and                                             international reference book chapters, five invited
                                                                                                                                            editorial articles, and four patent applications. Dr
                           development, drug repurposing, improving pharmaceutical productivity,                                            Tekade is an editor in chief of a Book Series entitled
                                                                                                                                            Advances in Pharmaceutical Product Development
                           clinical trials, etc. to name a few, thus reducing the human workload as                                         and Research Series.
                           well as achieving targets in a short period. Crosstalk on the tools and                                          Debleena Paul received a
                                                                                                                                            BSc in pharmacy from
                           techniques utilized in enforcing AI, ongoing challenges, and ways to                                             Maulana Abul Kalam Azad
                           overcome them, along with the future of AI in the pharmaceutical                                                 University of Technology
                                                                                                                                            and is currently pursuing her
                           industry, is also discussed.                                                                                     MS Pharm at NIPER-
                                                                                                                                            Ahmedabad under the
                                                                                                                                            guidance Rakesh K. Tekade.
                                                                                                                                            Her research focuses on the
                           The use of artificial intelligence (AI) has been increasing in various sectors of society, particularly          development of in situ gelling dusting powder for
                                                                                                                                            wound dressing applications.
                           the pharmaceutical industry. In this review, we highlight the use of AI in diverse sectors of the
                                                                                                                                            Kiran Kalia is a professor
                           pharmaceutical industry, including drug discovery and development, drug repurposing, improv-                     of pharmacology and
                           ing pharmaceutical productivity, and clinical trials, among others; such use reduces the human                   Director of NIPER,
                                                                                                                                            Ahmedabad; she is also a
                           workload as well as achieving targets in a short period of time. We also discuss crosstalk between
                                                                                                                                            professor in lien in the
                           the tools and techniques utilized in AI, ongoing challenges, and ways to overcome them, along                    Department of
                           with the future of AI in the pharmaceutical industry.                                                            Biosciences, Sardar Patel
                                                                                                                                            University. She has
                                                                                                                                            research experience spanning over 35 years and has
                                                                                                                                            mentored several MSc and PhD students. She was an
                                                                                                                                            awardee of the Indian National Science Academy
                           Artificial intelligence: things to know                                                                          (INSA) Research fellowship and has received several
                           Over the past few years, there has been a drastic increase in data digitalization in the pharma-                 CSIR Fellowships. Professor Kiran is an editorial
                           ceutical sector. However, this digitalization comes with the challenge of acquiring, scrutinizing,               board and review committee member of several
                                                                                                                                            international journals. Her research interests
                           and applying that knowledge to solve complex clinical problems [1]. This motivates the use of AI,                encompass proteomic markers for diabetic
                           because it can handle large volumes of data with enhanced automation [2]. AI is a technology-                    nephropathy from urine, genomic markers of the
                                                                                                                                            susceptibility of diabetic retinopathy, genomic
                           based system involving various advanced tools and networks that can mimic human intelligence.
                                                                                                                                            alterations in oral cancer, and environmental
                           At the same time, it does not threaten to replace human physical presence [3,4] completely.                      biotechnology & toxicology studies.
                           AI utilizes systems and software that can interpret and learn from the input data to make

                           Corresponding author: Tekade, R.K. (rakeshtekade@gmail.com), (rakeshtekade@niperahm.ac.in)
                           z
                               These authors contributed equally and are joint first authors.

                                                                                                                                               1359-6446/ã 2020 Elsevier Ltd. All rights reserved.
                           80      www.drugdiscoverytoday.com                                                                                         https://doi.org/10.1016/j.drudis.2020.10.010
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                           REVIEWS



independent decisions for accomplishing specific objectives. Its        system modeling, processing complex brain functions, pattern
applications are continuously being extended in the pharmaceu-          recognition, and sophisticated signal processing [13]. The more
tical field, as described in this review. According to the McKinsey     complex forms include Kohonen networks, RBF networks, LVQ
Global Institute, the rapid advances in AI-guided automation will       networks, counter-propagation networks, and ADALINE networks
be likely to completely change the work culture of society [5,6].       [9,11]. Examples of method domains of AI are summarized in
                                                                        Figure 1.
AI: networks and tools                                                     Several tools have been developed based on the networks that




                                                                                                                                                 Reviews  KEYNOTE REVIEW
AI involves several method domains, such as reasoning, knowl-           form the core architecture of AI systems. One such tool developed
edge representation, solution search, and, among them, a funda-         using AI technology is the International Business Machine (IBM)
mental paradigm of machine learning (ML). ML uses algorithms            Watson supercomputer (IBM, New York, USA). It was designed to
that can recognize patterns within a set of data that has been          assist in the analysis of a patient’s medical information and its
further classified. A subfield of the ML is deep learning (DL), which   correlation with a vast database, resulting in suggesting treatment
engages artificial neural networks (ANNs). These comprise a set of      strategies for cancer. This system can also be used for the rapid
interconnected sophisticated computing elements involving               detection of diseases. This was demonstrated by its ability to detect
‘perceptons’ analogous to human biological neurons, mimicking           breast cancer in only 60 s [14,15].
the transmission of electrical impulses in the human brain [7].
ANNs constitute a set of nodes, each receiving a separate input,        AI in the lifecycle of pharmaceutical products
ultimately converting them to output, either singly or multi-           Involvement of AI in the development of a pharmaceutical
linked using algorithms to solve problems [8]. ANNs involve             product from the bench to the bedside can be imagined given
various types, including multilayer perceptron (MLP) networks,          that it can aid rational drug design [16]; assist in decision making;
recurrent neural networks (RNNs), and convolutional neural net-         determine the right therapy for a patient, including personalized
works (CNNs), which utilize either supervised or unsupervised           medicines; and manage the clinical data generated and use it for
training procedures [9,10].                                             future drug development [17]. E-VAI is an analytical and deci-
   The MLP network has applications including pattern recogni-          sion-making AI platform developed by Eularis, which uses ML
tion, optimization aids, process identification, and controls, are      algorithms along with an easy-to-use user interface to create
usually trained by supervised training procedures operating in a        analytical roadmaps based on competitors, key stakeholders,
single direction only, and can be used as universal pattern classi-     and currently held market share to predict key drivers in sales
fiers [11]. RNNs are networks with a closed-loop, having the            of pharmaceuticals [18], thus helping marketing executives to
capability to memorize and store information, such as Boltzmann         allocate resources for maximum market share gain, reversing
constants and Hopfield networks [11,12]. CNNs are a series of           poor sales and enabled them to anticipate where to make invest-
dynamic systems with local connections, characterized by its            ments. Different applications of AI in drug discovery and devel-
topology, and have use in image and video processing, biological        opment are summarized in Figure 2.




                                                                                                             Drug Discovery Today


FIGURE 1




                                                                                                               www.drugdiscoverytoday.com   81
                           REVIEWS                                                                                           Drug Discovery Today  Volume 26, Number 1  January 2021




Reviews  KEYNOTE REVIEW
                                                                                                                                                               Drug Discovery Today


                           FIGURE 2
                           Applications of artificial intelligence (AI) in different subfields of the pharmaceutical industry, from drug discovery to pharmaceutical product management.




                           AI in drug discovery                                                                Numerous in silico methods to virtual screen compounds from
                           The vast chemical space, comprising >1060 molecules, fosters the                 virtual chemical spaces along with structure and ligand-based
                           development of a large number of drug molecules [19]. However,                   approaches, provide a better profile analysis, faster elimination
                           the lack of advanced technologies limits the drug development                    of nonlead compounds and selection of drug molecules, with
                           process, making it a time-consuming and expensive task, which                    reduced expenditure [19]. Drug design algorithms, such as cou-
                           can be addressed by using AI [15]. AI can recognize hit and lead                 lomb matrices and molecular fingerprint recognition, consider the
                           compounds, and provide a quicker validation of the drug target                   physical, chemical, and toxicological profiles to select a lead
                           and optimization of the drug structure design [19,20]. Different                 compound [23].
                           applications of AI in drug discovery are depicted in Figure 3.                      Various parameters, such as predictive models, the similarity of
                              Despite its advantages, AI faces some significant data chal-                  molecules, the molecule generation process, and the application
                           lenges, such as the scale, growth, diversity, and uncertainty of                 of in silico approaches can be used to predict the desired chemical
                           the data. The data sets available for drug development in pharma-                structure of a compound [20,24]. Pereira et al. presented a new
                           ceutical companies can involve millions of compounds, and                        system, DeepVS, for the docking of 40 receptors and 2950 ligands,
                           traditional ML tools might not be able to deal with these types                  which showed exceptional performance when 95 000 decoys were
                           of data. Quantitative structure-activity relationship (QSAR)-based               tested against these receptors [25]. Another approach applied a
                           computational model can quickly predict large numbers of com-                    multiobjective automated replacement algorithm to optimize the
                           pounds or simple physicochemical parameters, such as log P or log                potency profile of a cyclin-dependent kinase-2 inhibitor by asses-
                           D. However, these models are some way from the predictions of                    sing its shape similarity, biochemical activity, and physicochemi-
                           complex biological properties, such as the efficacy and adverse                  cal properties [26].
                           effects of compounds. In addition, QSAR-based models also face                      QSAR modeling tools have been utilized for the identification of
                           problems such as small training sets, experimental data error in                 potential drug candidates and have evolved into AI-based QSAR
                           training sets, and lack of experimental validations. To overcome                 approaches, such as linear discriminant analysis (LDA), support
                           these challenges, recently developed AI approaches, such as DL                   vector machines (SVMs), random forest (RF) and decision trees,
                           and relevant modeling studies, can be implemented for safety and                 which can be applied to speed up QSAR analysis [27–29]. King et al.
                           efficacy evaluations of drug molecules based on big data modeling                found a negligible statistical difference when the ability of six AI
                           and analysis. In 2012, Merck supported a QSAR ML challenge to                    algorithms to rank anonymous compounds in terms of biological
                           observe the advantages of DL in the drug discovery process in the                activity was compared with that of traditional approaches [30].
                           pharmaceutical industry. DL models showed significant predictiv-
                           ity compared with traditional ML approaches for 15 absorption,                   AI in drug screening
                           distribution, metabolism, excretion, and toxicity (ADMET) data                   The process of discovering and developing a drug can take over a
                           sets of drug candidates [21,22].                                                 decade and costs US$2.8 billion on average. Even then, nine out of
                              The virtual chemical space is enormous and suggests a geo-                    ten therapeutic molecules fail Phase II clinical trials and regulatory
                           graphical map of molecules by illustrating the distributions of                  approval [31,32]. Algorithms, such as Nearest-Neighbour classi-
                           molecules and their properties. The idea behind the illustration of              fiers, RF, extreme learning machines, SVMs, and deep neural net-
                           chemical space is to collect positional information about mole-                  works (DNNs), are used for VS based on synthesis feasibility and
                           cules within the space to search for bioactive compounds and,                    can also predict in vivo activity and toxicity [31,33]. Several
                           thus, virtual screening (VS) helps to select appropriate molecules               biopharmaceutical companies, such as Bayer, Roche, and Pfizer,
                           for further testing. Several chemical spaces are open access, in-                have teamed up with IT companies to develop a platform for the
                           cluding PubChem, ChemBank, DrugBank, and ChemDB.                                 discovery of therapies in areas such as immuno-oncology and

                           82   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                                                       REVIEWS




                                                                                                                                                                           Reviews  KEYNOTE REVIEW




                                                                                                                                              Drug Discovery Today


FIGURE 3
Role of artificial intelligence (AI) in drug discovery. AI can be used effectively in different parts of drug discovery, including drug design, chemical synthesis, drug
screening, polypharmacology, and drug repurposing.



cardiovascular diseases [19]. The aspects of VS to which AI has been                      Kumar et al. developed six predictive models [SVMs, ANNs, k-
applied are discussed below.                                                           nearest neighbor algorithms, LDAs, probabilistic neural network
Prediction of the physicochemical properties                                           algorithms, and partial least square (PLS)] utilizing 745 com-
Physicochemical properties, such as solubility, partition coeffi-                      pounds for training; these were used later on 497 compounds to
cient (logP), degree of ionization, and intrinsic permeability of                      predict their intestinal absorptivity based on parameters including
the drug, indirectly affect its pharmacokinetics properties and its                    molecular surface area, molecular mass, total hydrogen count,
target receptor family and, hence, must be considered when                             molecular refractivity, molecular volume, logP, total polar surface
designing a new drug [34]. Different AI-based tools can be used                        area, the sum of E- states indices, solubility index (log S), and
to predict physicochemical properties. For example, ML uses large                      rotatable bonds [40]. On similar lines, RF and DNN-based in silico
data sets produced during compound optimization done previ-                            models were developed to determine human intestinal absorption
ously to train the program [35]. Algorithms for drug design include                    of a variety of chemical compounds [41]. Thus, AI has a significant
molecular descriptors, such as SMILES strings, potential energy                        role in the development of a drug, to predict not only its desired
measurements, electron density around the molecule, and coor-                          physicochemical properties, but also the desired bioactivity.
dinates of atoms in 3D, to generate feasible molecules via DNN and                     Prediction of bioactivity
thereby predict its properties [36].                                                   The efficacy of drug molecules depends on their affinity for the
   Zang et al. created a quantitative structure–property relation-                     target protein or receptor. Drug molecules that do not show any
ship (QSPR) workflow to determine the six physicochemical prop-                        interaction or affinity towards the targeted protein will not be able
erties of environmental chemicals obtained from the                                    to deliver the therapeutic response. In some instances, it might
Environmental Protection Agency (EPA) called the Estimation                            also be possible that developed drug molecules interact with
Program Interface (EPI) Suite [35]. Neural networks based on the                       unintended proteins or receptors, leading to toxicity. Hence, drug
ADMET predictor and ALGOPS program have been used to predict                           target binding affinity (DTBA) is vital to predict drug–target inter-
the lipophilicity and solubility of various compounds [37]. DL                         actions. AI-based methods can measure the binding affinity of a
methods, such as undirected graph recursive neural networks and                        drug by considering either the features or similarities of the drug
graph-based convolutional neural networks (CVNN), have been                            and its target. Feature-based interactions recognize the chemical
used to predict the solubility of molecules [38].                                      moieties of the drug and that of the target to determine the feature
   In several instances, ANN-based models, graph kernels, and                          vectors. By contrast, in similarity-based interaction, the similarity
kernel ridge-based models were developed to predict the acid                           between drug and target is considered, and it is assumed that
dissociation constant of compounds [35,39]. Similarly, cell lines,                     similar drugs will interact with the same targets [42].
such as Madin-Darby canine kidney cells and human colon ade-                              Web applications, such as ChemMapper and the similarity
nocarcinoma (Caco-2) cells have been utilized to generate cellular                     ensemble approach (SEA), are available for predicting drug–target
permeability data of a diverse class of molecules, which are subse-                    interactions [43]. Many strategies involving ML and DL have been
quently fed to AI-assisted predictors [34].                                            used to determine DTBA, such as KronRLS, SimBoost, DeepDTA,

                                                                                                                                      www.drugdiscoverytoday.com      83
                           REVIEWS                                                                                        Drug Discovery Today  Volume 26, Number 1  January 2021



                           and PADME. ML-based approaches, such as Kronecker-regularized                    and common biological pathway [43]. The bioactivity of a drug
                           least squares (KronRLS), evaluate the similarity between drugs and               also includes ADME data. AI-based tools, such as XenoSite, FAME,
                           protein molecules to determine DTBA. Similarly, SimBoost utilized                and SMARTCyp, are involved in determining the sites of metabo-
                           regression trees to predict DTBA, and considers both feature-based               lism of the drug. In addition, software such as CypRules, MetaSite,
                           and similarity-based interactions. Drug features from SMILES,                    MetaPred, SMARTCyp, and WhichCyp were used to identify spe-
                           ligand maximum common substructure (LMCS), extended con-                         cific isoforms of CYP450 that mediate a particular drug metabo-
                           nectivity fingerprint, or a combination thereof can also be consid-              lism. The clearance pathway of 141 approved drugs was done by




Reviews  KEYNOTE REVIEW
                           ered [42].                                                                       SVM-based predictors with high accuracy [48].
                              DL approaches have shown improved performance compared                        Prediction of toxicity
                           with ML because they apply network-based methods that do not                     The prediction of the toxicity of any drug molecule is vital to avoid
                           depend on the availability of the 3D protein structure [43].                     toxic effects. Cell-based in vitro assays are often used as prelimi-
                           DeepDTA, PADME, WideDTA, and DeepAffinity are some DL                            nary studies, followed by animal studies to identify the toxicity of
                           methods used to measure DTBA. DeepDTA accepts drug data in                       a compound, increasing the expense of drug discovery. Several
                           the form of SMILES, whereby, the amino acid sequence is entered                  web-based tools, such as LimTox, pkCSM, admetSAR, and Toxtree,
                           for protein input data and for the 1D representation of the drug                 are available to help reduce the cost [35]. Advanced AI-based
                           structure [44]. WideDTA is CVNN DL method that incorporates                      approaches look for similarities among compounds or project
                           ligand SMILES (LS), amino acid sequences, LMCS, and protein                      the toxicity of the compound based on input features. The
                           domains and motifs as input data for assessing the binding affinity              Tox21 Data Challenge organized by the National Institutes of
                           [45].                                                                            Health, Environmental Protection Agency (EPA), and US Food
                              DeepAffinity and Protein And Drug Molecule interaction prE-                   and Drug Administration (FDA) was an initiative to evaluate
                           diction (PADME) are similar to the approaches described earlier                  several computational techniques to forecast the toxicity of 12
                           [46]. DeepAffinity is an interpretable DL model that uses both RNN               707 environmental compounds and drugs [35]; an ML algorithm
                           and CNN and both unlabeled and labeled data. It takes into                       named DeepTox outperformed all methods by identifying static
                           account the compound in the SMILES format and protein                            and dynamic features within the chemical descriptors of the
                           sequences in the structural and physicochemical properties [47].                 molecules, such as molecular weight (MW) and Van der Waals
                           PADME is a DL-based platform that utilizes feed-forward neural                   volume, and could efficiently predict the toxicity of a molecule
                           networks for predicting drug target interactions (DTIs). It consid-              based on predefined 2500 toxicophore features [49]. The different
                           ers the combination of the features of the drug and target protein               AI tools used in drug discovery are listed in Table 1.
                           as input data and forecasts the interaction strength between the                    SEA was used to evaluate the safety target prediction of 656
                           two. For the drug and the target, the SMILES representation and                  marketed drugs against 73 unintended targets that might produce
                           the protein sequence composition (PSC) are used for illustration,                adverse effects [43]. Developed using an ML-based approach,
                           respectively [46]. Unsupervised ML techniques, such as MANTRA                    eToxPred was applied to estimate the toxicity and synthesis feasi-
                           and PREDICT, can be used to forecast the therapeutic efficacy of                 bility of small organic molecules and showed accuracy as high as
                           drugs and target proteins of known and unknown pharmaceuti-                      72% [48]. Similarly, open-source tools, such as TargeTox and
                           cals, which can also be extrapolated to the application of drug                  PrOCTOR, are also used in toxicity prediction [50]. TargeTox is
                           repurposing and interpreting the molecular mechanism of the                      biological network target-based drug toxicity risk prediction meth-
                           therapeutics. MANTRA groups compound based on similar gene                       od that uses the guilt-by-association principle whereby entities
                           expression profiles using a CMap data set and clusters those                     that have similar functional properties share similarities in bio-
                           compounds predicted to have a common mechanism of action                         logical networks [51]. It can produce protein network data and


                           TABLE 1
                           Examples of AI tools used in drug discovery
                           Tools                      Details                                                        Website URL                                                Refs
                           DeepChem                   MLP model that uses a python-based AI system to find a         https://github.com/deepchem/deepchem                       [21]
                                                      suitable candidate in drug discovery
                           DeepTox                    Software that predicts the toxicity of total of 12 000 drugs   www.bioinf.jku.at/research/DeepTox                         [22]
                           DeepNeuralNetQSAR          Python-based system driven by computational tools that         https://github.com/Merck/DeepNeuralNet-QSAR                [23]
                                                      aid detection of the molecular activity of compounds
                           ORGANIC                    A molecular generation tool that helps to create               https://github.com/aspuru-guzik-group/ORGANIC              [24]
                                                      molecules with desired properties
                           PotentialNet               Uses NNs to predict binding affinity of ligands                https://pubs.acs.org/doi/full/10.1021/acscentsci.8b00507   [25]
                           Hit Dexter                 ML technique to predict molecules that might respond to        http://hitdexter2.zbh.uni-hamburg.de
                                                      biochemical assays
                           DeltaVina                  A scoring function for rescoring drug–ligand binding           https://github.com/chengwang88/deltavina
                                                      affinity
                           Neural graph fingerprint   Helps to predict properties of novel molecules                 https://github.com/HIPS/neural-fingerprint
                           AlphaFold                  Predicts 3D structures of proteins                             https://deepmind.com/blog/alphafold
                           Chemputer                  Helps to report procedure for chemical synthesis in            https://zenodo.org/record/1481731
                                                      standardized format


                           84   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                                REVIEWS



unite pharmacological and functional properties in a ML classifier        prediction of ligand–protein interactions, ensuring better thera-
to predict drug toxicity [52]. PrOCTOR was trained using a RF             peutic efficacy [55,59]. Wang et al. reported a model using the SVM
model and took into account drug-likeliness properties, molecular         approach, trained on 15 000 protein–ligand interactions, which
features, target-based features, and properties of the protein targets    were developed based on primary protein sequences and structural
to generate a ‘PrOCTOR score’, which forecasted whether a drug            characteristics of small molecules to discover nine new com-
would fail in clinical trials owing to its toxicity. It also recognized   pounds and their interaction with four crucial targets [60].
FDA-approved drugs that later reported adverse drug events [53].             Yu et al. exploited two RF models to predict possible drug–




                                                                                                                                                     Reviews  KEYNOTE REVIEW
In another approach, Tox_(R)CNN involving a deep CVNN meth-               protein interactions by the integration of pharmacological and
od evaluated the cytotoxicity of drugs that had been exposed to           chemical data and validating them against known platforms, such
DAPI-stained cells [54].                                                  as SVM, with high sensitivity and specificity. Also, these modes
                                                                          were capable of predicting drug–target associations that could be
AI in designing drug molecules                                            further extended to target–disease and target–target associations,
Prediction of the target protein structure                                thereby speeding up the drug discovery process [61]. Xiao et al.
While developing a drug molecule, it is essential to assign the           adopted the Synthetic Minority Over-Sampling Technique and the
correct target for successful treatment. Numerous proteins are            Neighborhood Cleaning Rule to obtain optimized data for the
involved in the development of the disease and, in some cases,            subsequent development of iDrugTarget. This is a combination of
they are overexpressed. Hence, for selective targeting of disease, it     four subpredictors (iDrug-GPCR, iDrug-Chl, iDrug-Enz, and iDrug-
is vital to predict the structure of the target protein to design the     NR) for identifying interactions between a drug and G-protein-
drug molecule. AI can assist in structure-based drug discovery by         coupled receptors (GPCRs), ion channels, enzymes, and nuclear
predicting the 3D protein structure because the design is in accor-       receptors (NR) respectively. When this predictor was compared
dance with the chemical environment of the target protein site,           with existing predictors through target-jackknife tests, the former
thus helping to predict the effect of a compound on the target            surpassed the latter in terms of both prediction accuracy and
along with safety considerations before their synthesis or produc-        consistency [62].
tion [55]. The AI tool, AlphaFold, which is based on DNNs, was               The ability of AI to predict drug–target interactions was also
used to analyze the distance between the adjacent amino acids and         used to assist the repurposing of existing drugs and avoiding
the corresponding angles of the peptide bonds to predict the 3D           polypharmacology. Repurposing an existing drug qualifies it di-
target protein structure and demonstrated excellent results by            rectly for Phase II clinical trials [19]. This also reduces expenditure
correctly predicting 25 out of 43 structures.                             because relaunching an existing drug costs US$8.4 million com-
   In a study by AlQurashi, RNN was used to predict the protein           pared with the launch of a new drug entity (US$41.3 million)
structure. The author considered three stages (i.e., computation,         [63]. The ‘Guilt by association’ approach can be utilized to forecast
geometry, and assessment) termed a recurrent geometric network            the innovative association of a drug and disease, which is either a
(RGN). Here, the primary protein sequence was encoded, and the            knowledge-based or computationally driven network [64]. In a
torsional angles for a given residue and a partially completed            computationally driven network, the ML approach is widely used,
backbone obtained from the geometric unit upstream of this were           which utilizes techniques such as SVM, NN, logistic regression,
then considered as input and provided a new backbone as output.           and DL. Logistic regression platforms, such as PREDICT, SPACE,
The final unit produced the 3D structure as the output. Assessment        and other ML approaches, consider drug–drug, disease–disease
of the deviation of predicted and experimental structures was done        similarity, the similarity between target molecules, chemical struc-
using the distance-based root mean square deviation (dRMSD)               ture, and gene expression profiles while repurposing a drug [65].
metric. The parameters in RGN were optimized to keep the dRMSD               Cellular network-based deep learning technology (deepDTnet)
low between the experimental and predicted structures [56].               has been explored to predict the therapeutic use of topotecan,
AlQurashi predicted that his AI method would be quicker than              currently used as a topoisomerase inhibitor. It can also be used for
AlphaFold in terms of the time taken to predict the protein               the therapy of multiple sclerosis by inhibiting human retinoic acid
structure. However, AlphaFold is likely to have better accuracy           receptor-related orphan receptor-gamma t (ROR-gt) [66]. This
in predicting protein structures with sequences similar to the            platform is currently under a provisional US patent. Self-organiz-
reference structures [57].                                                ing maps (SOMs) are in the unsupervised category of ML and are
   A study was conducted to predict the 2D structure of a protein         used in drug repurposing. They use a ligand-based approach to
using MATLAB assisted by a nonlinear three-layered NN toolbox             search novel off-targets for a set of drug molecules by training the
based on a feed-forward supervised learning and backpropagation           system on a defined number of compounds with recognized
error algorithm. MATLAB was used to train input and output data           biological activities, which is later used for the analysis of different
sets, and the NNs were learning algorithms and performance                compounds [67]. In a recent study, DNN was used to repurpose
evaluators. The accuracy in predicting the 2D structure was               existing drugs with proven activity against SARS-CoV, HIV, influ-
62.72% [58].                                                              enza virus, and drugs that are 3C-like protease inhibitors. In this,
Predicting drug–protein interactions                                      extended connectivity fingerprint (ECFP), functional-class finger-
Drug–protein interactions have a vital role in the success of a           prints (FCFPs), and an octanol-water partition coefficient (ALogP_-
therapy. The prediction of the interaction of a drug with a receptor      count) were considered to train the AI platform. From the results, it
or protein is essential to understand its efficacy and effectiveness,     was concluded that 13 of the screened drugs could be carried
allows the repurposing of drugs, and prevents polypharmacology            toward further development based on their cytotoxicity and viral
[55]. Various AI methods have been useful in the accurate                 inhibition [68].

                                                                                                                  www.drugdiscoverytoday.com   85
                           REVIEWS                                                                                 Drug Discovery Today  Volume 26, Number 1  January 2021



                              Drug–protein interactions can also predict the chances of             former outperformed in generating unique structures without
                           polypharmacology, which is the tendency of a drug molecule               sufficient loss of their structure length [77].
                           to interact with multiple receptors producing off-target ad-                Even RNN was based on the long short-term memory (LSTM)
                           verse effects [69]. AI can design a new molecule based on the            relating to molecules obtained from the ChEMBL database and
                           rationale of polypharmacology and aid in the generation of               fed as SMILES strings. This was used to generate a diverse library
                           safer drug molecules [70]. AI platforms such as SOM, along               of molecules for VS. This approach was extended to procure novel
                           with the vast databases available, can be used to link several           molecules toward a particular target, such as targets for the 5-




Reviews  KEYNOTE REVIEW
                           compounds to numerous targets and off-targets. Bayesian                  HT2A receptor, Staphylococcus aureus, and Plasmodium falciparum
                           classifiers and SEA algorithms can be used to establish links            [78].
                           between the pharmacological profiles of drugs and their pos-                Popova et al. developed the Reinforcement Learning for Struc-
                           sible targets [67].                                                      tural Evolution strategy for de novo drug synthesis, which involves
                              Li et al. demonstrated the use of KinomeX, an AI-based online         generative and predictive DNNs to develop new compounds. In
                           medium using DNNs for the detection of polypharmacology of               this, the generative model produces more unique molecules in
                           kinases based on their chemical structures. This platform uses           terms of SMILE strings based on a stack memory, whereas the
                           DNN trained with 14 000 bioactivity data points developed based         predictive models are used to forecast the properties of the devel-
                           on >300 kinases. Thus, it has practical application in studying the      oped compound [79]. Merk et al. also exploited the generative AI
                           overall selectivity of a drug towards the kinase family and particu-     model to design retinoid X and PPAR agonist molecules, with
                           lar subfamilies of kinases, thus helping to design novel chemical        desired therapeutic effects without requiring complex rules. The
                           modifiers. This study used NVP-BHG712 as a model compound to             authors successfully designed five molecules, four out of which
                           predict its primary targets and also its off-targets with reasonable     have shown good modulatory activity in cell assays, thereby
                           accuracy [71]. One prominent instance is Cyclica’s cloud-based           emphasizing the use of generative AI in new molecule synthesis
                           proteome-screening AI platform, Ligand Express, which is used to         [80]. The involvement of AI in the de novo design of molecules can
                           find receptors that can interact with a particular small molecule        be beneficial to the pharmaceutical sector because of its various
                           (the molecular description of which is in SMILE string) and pro-         advantages, such as providing online learning and simultaneous
                           duce on and off-target interactions. This helps in understanding         optimization of the already-learned data as well as suggesting
                           the possible adverse effects of the drug [72].                           possible synthesis routes forcompounds leading to swift lead
                              AI in de novo drug design Over the past few years, the de novo drug   design and development[78,81].
                           design approach has been widely used to design drug molecules.
                           The traditional method of de novo drug design is being replaced by       AI in advancing pharmaceutical product development
                           evolving DL methods, the former having shortcomings of compli-           The discovery of a novel drug molecule requires its subsequent
                           cated synthesis routes and difficult prediction of the bioactivity of    incorporation in a suitable dosage form with desired delivery
                           the novel molecule [36]. Computer-aided synthesis planning can           characteristics. In this area, AI can replace the older trial and error
                           also suggest millions of structures that can be synthesized and also     approach [82]. Various computational tools can resolve problems
                           predicts several different synthesis routes for them [73].               encountered in the formulation design area, such as stability
                              Grzybowski et al. developed the Chematica program [74], now           issues, dissolution, porosity, and so on, with the help of QSPR
                           renamed Synthia, which has the ability to encode a set of rules into     [83]. Decision-support tools use rule-based systems to select the
                           the machine and propose possible synthesizing routes for eight           type, nature, and quantity of the excipients depending on the
                           medicinally essential targets. This program has proven to be effi-       physicochemical attributes of the drug and operate through a
                           cient both in terms of improving the yield and reducing expenses.        feedback mechanism to monitor the entire process and intermit-
                           It is also capable of providing alternate synthesizing strategies for    tently modify it [84].
                           patented products and is said to be helpful in the synthesis of             Guo et al. integrated Expert Systems (ES) and ANN to create a
                           compounds that have not yet been synthesized. Similarly, DNN             hybrid system for the development of direct-filling hard gelatin
                           focuses on rules of organic chemistry and retrosynthesis, which,         capsules of piroxicam in accordance with the specifications of its
                           with the aid of Monte-Carlo tree searches and symbolic AI, help in       dissolution profile. The MODEL EXPERT SYSTEM (MES) makes
                           reaction prediction and the process of drug discovery and design,        decisions and recommendations for formulation development
                           which is much faster than traditional methods [75,76].                   based on the input parameters. By contrast, ANN uses backpropa-
                              Coley et al. developed a framework in which a rigid forward           gation learning to link formulation parameters to the desired
                           reaction template was applied to a group of reactants to synthesize      response, jointly controlled by the control module, to ensure
                           chemically feasible products with a significant rate of reaction. ML     hassle-free formulation development [82].
                           was used to determine the dominant product based on a score                 Various mathematical tools, such as computational fluid dynam-
                           given by the NNs [23]. Putin et al. explored a DNN architecture          ics (CFD), discrete element modeling (DEM), and the Finite Element
                           called the reinforced adversarial neural computer (RANC) based on        Method have been used to examine the influence of the flow
                           RL for de novo design of small organic molecules. This platform was      property of the powder on the die-filling and process of tablet
                           trained with molecules represented as SMILES strings. It then            compression [85,86]. CFD can also be utilized to study the impact
                           generated molecules with predefined chemical descriptors in              of tablet geometry on its dissolution profile [87]. The combination of
                           terms of MW, logP, and topological polar surface area (TPSA).            these mathematical models with AI could prove to be of immense
                           RANC was compared with another platform, ORGANIC, where the              help in the rapid production of pharmaceutical products.



                           86   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                               REVIEWS



AI in pharmaceutical manufacturing                                       in the future [93]. Goh et al. studied the dissolution profile, an
With the increasing complexities of manufacturing processes              indicator of batch-to-batch consistency of theophylline pellets
along with increasing demand for efficiency and better product           with the aid of ANN, which correctly predicted the dissolution
quality, modern manufacturing systems are trying to confer hu-           of the tested formulation with an error of <8% [96].
man knowledge to machines, continuously changing the                        AI can also be implemented for the regulation of in-line
manufacturing practice [88]. The incorporation of AI in                  manufacturing processes to achieve the desired standard of the
manufacturing can prove to be a boost for the pharmaceutical             product [95]. ANN-based monitoring of the freeze-drying process




                                                                                                                                                    Reviews  KEYNOTE REVIEW
industry. Tools, such as CFD, uses Reynolds-Averaged Navier-             is used, which applies a combination of self-adaptive evolution
Stokes solvers technology that studies the impact of agitation           along with local search and backpropagation algorithms. This can
and stress levels in different equipment (e.g., stirred tanks),          be used to predict the temperature and desiccated-cake thickness at a
exploiting the automation of many pharmaceutical operations.             future time point (t + Dt) for a particular set of operating conditions,
Similar systems, such as direct numerical simulations and large          eventually helping to keep a check on the final product quality [97].
eddy simulations, involve advanced approaches to solve compli-              An automated data entry platform, such as an Electronic Lab
cated flow problems in manufacturing [85].                               Notebook, along with sophisticated, intelligent techniques, can
   The novel Chemputer platform helps digital automation for the         ensure the quality assurance of the product [98]. Also, data mining
synthesis and manufacturing of molecules, incorporating various          and various knowledge discovery techniques in the Total Quality
chemical codes and operating by using a scripting language known         Management expert system can be used as valuable approaches in
as Chemical Assembly [23]. It has been successfully used for the         making complex decisions, creating new technologies for intelli-
synthesis and manufacture of sildenafil, diphenhydramine hydro-          gent quality control [99].
chloride, and rufinamide, with the yield and purity significantly
similar to manual synthesis [89]. The estimated completion of            AI in clinical trial design
granulation in granulators of capacities ranging from 25 to 600 l        Clinical trials are directed toward establishing the safety and efficacy
can be done efficiently by AI technologies [90]. The technology          of a drug product in humans for a particular disease condition and
and neuro-fuzzy logic correlated critical variables to their             require 6–7 years along with a substantial financial investment.
responses. They derived a polynomial equation for the prediction         However, only one out of ten molecules entering these trials gain
of the proportion of the granulation fluid to be added, required         successful clearance, which is a massive loss for the industry [100].
speed, and the diameter of the impeller in both geometrically            These failures can result from inappropriate patient selection, short-
similar and dissimilar granulators [91].                                 age of technical requirements, and poor infrastructure. However,
   DEM has been widely utilized in the pharmaceutical industry,          with the vast digital medical data available, these failures can be
such as in studying the segregation of powders in a binary mixture,      reduced with the implementation of AI [101].
the effects of varying blade speed and shape, predicting the                The enrolment of patients takes one-third of the clinical trial
possible path of the tablets in the coating process, along with          timeline. The success of a clinical trial can be ensured by the
analysis of time spent by tablets under the spray zone [85]. ANNs,       recruitment of suitable patients, which otherwise leads to 86%
along with fuzzy models, studied the correlation between machine         of failure cases [102]. AI can assist in selecting only a specific
settings and the problem of capping to reduce tablet capping on          diseased population for recruitment in Phase II and III of clinical
the manufacturing line [92].                                             trials by using patient-specific genome–exposome profile analysis,
   Meta-classifier and tablet-classifier are AI tools that help to       which can help in early prediction of the available drug targets in
govern the quality standard of the final product, indicating a           the patients selected [19,101]. Preclinical discovery of molecules as
possible error in the manufacturing of the tablet [93]. A patent         well as predicting lead compounds before the start of clinical trials
has been filed, demonstrating a system capable of determining the        by using other aspects of AI, such as predictive ML and other
most exquisite combination of drug and dosage regimen for each           reasoning techniques, help in the early prediction of lead mole-
patient, using a processor receiving patient information, and            cules that would pass clinical trials with consideration of the
designs the desired transdermal patch accordingly [94].                  selected patient population [101].
                                                                            Drop out of patients from clinical trials accounts for the failure of
AI in quality control and quality assurance                              30% of the clinical trials, creating additional recruiting requirements
Manufacturing of the desired product from the raw materials              for the completion of the trial, leading to a wastage of time and
includes a balance of various parameters [93]. Quality control tests     money. This can be avoided by close monitoring of the patients and
on the products, as well as maintenance of batch-to-batch consis-        helping them follow the desired protocol of the clinical trial [102].
tency, require manual interference. This might not be the best           Mobile software was developed by AiCure that monitored regular
approach in each case, showcasing the need for AI implementation         medication intake by patients with schizophrenia in a Phase II trial,
at this stage [85]. The FDA amended the Current Good Manufactur-         which increased the adherence rate of patients by 25%, ensuring
ing Practices (cGMP) by introducing a ‘Quality by Design’ approach       successful completion of the clinical trial [19].
to understand the critical operation and specific criteria that govern
the final quality of the pharmaceutical product [95].                    AI in pharmaceutical product management
   Gams et al. used a combination of human efforts and AI,               AI in market positioning
wherein preliminary data from production batches were analyzed           Market positioning is the process of creating an identity of the
and decision trees developed. These were further translated into         product in the market to attract consumers to buy them, making
rules and analyzed by the operators to guide the production cycle        it an essential element in almost all business strategies for companies

                                                                                                                 www.drugdiscoverytoday.com   87
                           REVIEWS                                                                                 Drug Discovery Today  Volume 26, Number 1  January 2021



                           to establish their own unique identity [103,104]. This approach was      determine this price is harnessing its ability to mimic the thinking
                           used in the marketing of pioneer brand Viagra, where the company         of a human expert to assess the factors that control the pricing of a
                           targeted it not only for the treatment of men’s erectile dysfunction,    product after its manufacture [114]. Factors, such as expenditure
                           but also for other problems affecting quality of life [105].             during research and development of the drug, strict price regula-
                              With the help of technology and e-commerce as a platform, it          tory schemes in the concerned country, length of the exclusivity
                           has become easier for companies to get a natural recognition of          period, market share of the innovated drug after a year before are
                           their brand in the public domain. Companies exploit search               patent expiry, price of the reference product, and price-fixing




Reviews  KEYNOTE REVIEW
                           engines as one of the technological platforms to occupy a promi-         policies determine the price of branded and generic drugs [115].
                           nent position in online marketing and help in the positioning of            In ML, large sets of statistical data, such as product development
                           the product in the market, as also confirmed by the Internet             cost, product demand in the market, inventory cost, manufacturing
                           Advertising Bureau. Companies continuously try to rank their             cost, and competitors’ product price, are analyzed by the software,
                           websites higher than those of other companies, giving recognition        subsequently developing algorithms for predicting the product
                           to their brand in a short period [106].                                  price. AI platforms, such as In competitor, launched by Intelligence
                              Other techniques, such as statistical analysis methods, particle      Node (founded in the year 2012), is a complete retail competitive
                           swarm optimization algorithms (proposed by Eberhart and Ken-             intelligence platform that analyzes the competitor pricing data and
                           nedy in 1995) in combination with NNs, provided a better idea            helps retailers and brands to monitor the competition. Wise Athena
                           about markets. They can help decide the marketing strategy for the       and Navetti PricePoint enable the user to determine the pricing of
                           product based on accurate consumer-demand prediction [107].              their product, suggesting that pharmaceutical companies can adopt
                                                                                                    the same to assist product costing [116].
                           AI in market prediction and analysis
                           The success of a company lies in the continuous development and          AI-based advanced applications
                           growth of its business. Even with access to substantial funds, R&D       AI-based nanorobots for drug delivery
                           output in the pharmaceutical industry is falling because of the          Nanorobots comprise mainly integrated circuits, sensors, power
                           failure of companies to adopt new marketing technologies [108].          supply, and secure backup of data, which are maintained via compu-
                           The advances in digital technologies, referred to as the ‘Fourth         tational technologies, such as AI [117,118]. They are programmed to
                           industrial revolution’, is helping innovative digitalized marketing      avoid the collision, target identification, detect and attach, and
                           via a multicriteria decision-making approach, which collects and         finally excretion from the body. Advances in nano/microrobots give
                           analyzes statistical and mathematical data and implements hu-            them the ability to navigate to the targeted site based on physiologi-
                           man inferences to make AI-based decision-making models explore           cal conditions, such as pH, thus improving the efficacy and reducing
                           new marketing methodology [109].                                         systemic adverse effects [118]. Development of implantable nanor-
                              AI also helped in a comprehensive analysis of the fundamental         obots developed for controlled delivery of drugs and genes requires
                           requirements of a product from the customer’s point of view as           consideration of parameters such as dose adjustment, sustained
                           well as understanding the need of the market, which aid in               release, and control release, and the release of the drugs requires
                           decision-making using prediction tools. It can also forecast sales       automation controlled by AI tools, such as NNs, fuzzy logic, and
                           and analyze the market. AI-based software engages consumers and          integrators [119]. Microchip implants are used for programmed
                           creates awareness among physicians by displaying advertisements          release as well as to detect the location of the implant in the body.
                           directing them to the product site by just a click [110]. In addition,
                           these methods use natural language-processing tools to analyze           AI in combination drug delivery and synergism/antagonism
                           keywords entered by customers and relate them to the probability         prediction
                           of purchasing the product [111,112].                                     Several combinations of drugs are approved and marketed to treat
                              Several businesses to business (B2B) companies have announced         complex diseases, such as TB and cancer, because they can provide
                           self-service technologies that allow free browsing of health pro-        a synergistic effect for quick recovery [120,121]. The selection of
                           ducts, easily found by giving its specification, place orders, and       precise and potential drugs for combination requires high-
                           track their shipping. Pharmaceutical companies are also introduc-        throughput screening of a considerable number of drugs, making
                           ing their online applications such as 1 mg, Medline, Netmeds, and        the process tedious; for example, cancer therapy requires six or
                           Ask Apollo, to fulfill the unmet needs of the patients [109].            seven drugs as a combination therapy. ANNs, logistic regression,
                           Prediction of the market is also essential for various pharmaceuti-      and network-based modeling can screen drug combinations and
                           cal distribution companies, which can implement AI in the field,         improve overall dose regimen [120,122]. Rashid et al. developed a
                           such as ‘Business intelligent Smart Sales Prediction Analysis’,          quadratic phenotype optimization platform for the detection of
                           which uses a combination of time series forecasting and real-time        optimal combination therapy for the treatment of bortezomib-
                           application. This helps pharmaceutical companies to predict the          resistant multiple myeloma using a collection of 114 FDA-ap-
                           sale of products in advance to prevent costs of excess stock or          proved drugs. This model recommended the combination of
                           prevent customer loss because of shortages [113].                        decitabine (Dec) and mitomycin C (MitoC) as the best two-drug
                                                                                                    combination and Dec, MitoC, and mechlorethamine as the super-
                           AI in product cost                                                       ior three-drug combination [121].
                           Based on the market analysis and cost incurred in the development           Combination drug delivery can be more efficient if backed up by data
                           of the pharmaceutical product, the company determines the final          on the synergism or antagonism of drugs administered together. The
                           price of the product. The critical concept in applying AI to             Master Regulator Inference Algorithm used ‘Mater regulator genes’ to

                           88   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                                           REVIEWS



efficiently predict 56% synergism. Other methods, such as Network-               This model was formed based on gene expression profiles and
based Laplacian regularized least square synergistic drug combination,           various networks, and the authors successfully predicted 28 syn-
and RF, can also be used for the same [122].                                     ergistic anticancer combinations. They have reported three such
   Li et al. developed a synergistic drug combination model using                combinations, although the remainder might also prove to be
RF for the prediction of synergistic anticancer drug combinations.               important [69]. Similarly, Mason et al. applied an ML approach,




                                                                                                                                                              Reviews  KEYNOTE REVIEW




                                                                                                                          Drug Discovery Today


FIGURE 4
Leading pharmaceutical companies and their association with Artificial Intelligence (AI) organizations that are working in fields including oncology,
cardiovascular diseases, and central nervous system disorders.

                                                                                                                            www.drugdiscoverytoday.com   89
                           REVIEWS                                                                                Drug Discovery Today  Volume 26, Number 1  January 2021



                           called the Combination Synergy Estimation, to predict potential            Automation of certain tasks in drug development, manufactur-
                           synergistic antimalarial combinations based on a data set of 1540       ing, and supply chains, clinical trials, and sales will take place with
                           antimalarial drug compounds [123].                                      time, but these all fall under the category of ‘narrow AI’; where AI
                                                                                                   has to be trained using a large volume of data and, thus, makes it
                           AI emergence in nanomedicine                                            suitable for a particular task. Therefore, human intervention is
                           Nanomedicines use nanotechnology and medicines for the diag-            mandatory for the successful implementation, development, and
                           nosis, treatment, and monitoring of complex diseases, such as           operation of the AI platform. However, the fear of unemployment




Reviews  KEYNOTE REVIEW
                           HIV, cancer, malaria, asthma, and various inflammatory diseases.        could be a myth given that AI is currently is taking over repetitive
                           In recent years, nanoparticle-modified drug delivery has become         jobs, while leaving scope for human intelligence to be used for
                           important in the field of therapeutics and diagnostics because they     developing more complicated insights and creativity.
                           have enhanced efficacy and treatment [121,124]. A combination              Nevertheless, AI has been adopted by several pharmaceutical
                           of nanotechnology and AI could provide solutions to many pro-           companies, and it is expected that a revenue of US$2.199 billion
                           blems in formulation development [125].                                 will be created by 2022 through AI-based solutions in the pharma-
                              A methotrexate nanosuspension was computationally formulat-          ceutical sector, with an investment exceeding US$7.20 billion across
                           ed by studying the energy generated on the interaction between the      300+ deals between 2013 and 2018 by the pharmaceutical industry
                           drug molecules, monitoring the conditions that could lead to the        [127]. Pharmaceutical organizations need clarity about the potential
                           aggregation of the formulation [83]. Coarse-grained simulation,         of AI technology in finding solutions to problems once it has been
                           along with chemical calculation, can aid the determination of drug-     implemented, along with understanding the reasonable goals that
                           –dendrimer interactions and evaluation of drug encapsulation with-      can be achieved. Skilled data scientists, software engineers with a
                           in the dendrimer. In addition, software such as LAMMPS and              sound knowledge of AI technology, and a clear understanding of the
                           GROMACS 4 can be used to examine the impact of surface chemistry        company business target and its R&D goal can be developed to utilize
                           on the internalization of nanoparticles into cells [83].                the full potential of the AI platform.
                              AI assisted the preparation of silicasomes, which is a combina-
                           tion of iRGD, a tumor-penetrating peptide, and irinotecan-loaded        Concluding remarks and prospects
                           multifunctional mesoporous silica nanoparticles. This increased         The advancement of AI, along with its remarkable tools, continu-
                           the uptake of silicasomes three–fourfold because iRGD improves          ously aims to reduce challenges faced by pharmaceutical companies,
                           the transcytosis of silicasomes, with improved treatment outcome        impacting the drug development process along with the overall
                           and enhanced overall survival [124].                                    lifecycle of the product, which could explain the increase in the
                                                                                                   number of start-ups in this sector [23]. The current healthcare sector
                           Pharmaceutical market of AI                                             is facing several complex challenges, such as the increased cost of
                           To decrease the financial cost and chances of failures that accom-      drugs and therapies, and society needs specific significant changes in
                           pany VS, pharmaceutical companies are shifting towards AI. There        this area. With the inclusion of AI in the manufacturing of pharma-
                           was an increase in the AI market from US$200 million in 2015 to         ceutical products, personalized medications with the desired dose,
                           US$700 million in 2018, and is expected to increase to $5 billion       release parameters, and other required aspects can be manufactured
                           by 2024 [126]. A 40% projected growth from 2017 to 2024 indi-           according to individual patient need [85]. Using the latest AI-based
                           cates that AI will likely revolutionize the pharmaceutical and          technologies will not only speed up the time needed for the products
                           medical sectors. Various pharmaceutical companies have made             to come to the market, but will also improve the quality of products
                           and are continuing to invest in AI and have collaborated with AI        and the overall safety of the production process, and provide better
                           companies to developed essential healthcare tools. The collabora-       utilization of available resources along with being cost-effective,
                           tion of DeepMind Technologies, a subsidiary of Google, with the         thereby increasing the importance of automation [128].
                           Royal Free London NHS Foundation Trust for the assistance of               The most significant worry regarding the incorporation of these
                           acute kidney injury, is an example of this. Major pharmaceutical        technologies is the job losses that would follow and the strict
                           companies and AI players are detailed in Figure 4 [19].                 regulations needed for the implementation of AI. However, these
                                                                                                   systems are intended only to make work easier and not to
                           Ongoing challenges in adopting AI: leads on ways to                     completely replace humans [129]. AI can not only aid quick
                           overcome                                                                and hassle-free hit compound identification, but also contribute
                           The entire success of AI depends on the availability of a substantial   to suggestions of synthesis routes of these molecules along with
                           amount of data because these data are used for the subsequent           the prediction of the desired chemical structure and an under-
                           training provided to the system. Access to data from various            standing of drug–target interactions and its SAR.
                           database providers can incur extra costs to a company, and the             AI can also make major contributions to the further incorpo-
                           data should also be reliable and high quality to ensure accurate        ration of the developed drug in its correct dosage form as well as its
                           result prediction. Other challenges that prevent full-fledged adop-     optimization, in addition to aiding quick decision-making, lead-
                           tion of AI in the pharmaceutical industry include the lack of skilled   ing to faster manufacturing of better-quality products along with
                           personnel to operate AI-based platforms, limited budget for small       assurance of batch-to-batch consistency. AI can also contribute to
                           organizations, apprehension of replacing humans leading to job          establishing the safety and efficacy of the product in clinical trials,
                           loss, skepticism about the data generated by AI, and the black box      as well as ensuring proper positioning and costing in the market
                           phenomenon (i.e., how the conclusions are reached by the AI             through comprehensive market analysis and prediction. Although
                           platform) [6].                                                          there are no drugs currently on the market developed with

                           90   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                                                                   REVIEWS



AI-based approaches and specific challenges remain with regards                               Acknowledgments
to the implementation of this technology, it is likely that AI will                           The authors acknowledge the Department of Pharmaceuticals,
become an invaluable tool in the pharmaceutical industry in the                               Ministry of Chemicals and Fertilizers, Government of India for
near future.                                                                                  financial support. R.K.T. would like to acknowledge the Science
                                                                                              and Engineering Research Board (Statutory Body Established
Declaration of Competing Interest                                                             through an Act of Parliament: SERB Act 2008), Department of
The authors declare that they have no known competing financial                               Science and Technology, Government of India for a grant (Grant




                                                                                                                                                                                           Reviews  KEYNOTE REVIEW
interests or personal relationships that could have appeared to                               #ECR/2016/001964) and N-PDF for funding (PDF/2016/003329)
influence the work reported in the paper.                                                     research in his laboratory.



References
  1 Ramesh, A. et al. (2004) Artificial intelligence in medicine. Ann. R. Coll. Surg. Engl.    27 Zhang, L. et al. (2017) From machine learning to deep learning: progress in
    86, 334–338                                                                                   machine intelligence for rational drug discovery. Drug Discovery Today 22, 1680–
  2 Miles, J. and Walker, A. (2006) The potential application of artificial intelligence in       1685
    transport. IEE Proc.-Intell. Transport Syst. 153, 183–198                                  28 Jain, N. et al. (2015) In silico de novo design of novel NNRTIs: a bio-molecular
  3 Yang, Y. and Siau, K. (2018) A Qualitative Research on Marketing and Sales in the             modelling approach. RSC Adv. 5, 14814–14827
    Artificial Intelligence Age. MWAIS                                                         29 Wang, Y. et al. (2015) A comparative study of family-specific protein–ligand
  4 Wirtz, B.W. et al. (2019) Artificial intelligence and the public sector—applications          complex affinity prediction based on random forest approach. J. Comput.-Aided
    and challenges. Int. J. Public Adm. 42, 596–615                                               Mol. Des. 29, 349–360
  5 Smith, R.G. and Farquhar, A. (2000) The road ahead for knowledge management:               30 King, R.D. et al. (1995) Comparison of artificial intelligence methods for modeling
    an AI perspective. AI Mag. 21 17–17                                                           pharmaceutical QSARS. Appl. Artif. Intell. 9, 213–233
  6 Lamberti, M.J. et al. (2019) A study on the application and use of artificial              31 Álvarez-Machancoses, Ó and Fernández-Martı́nez, J.L. (2019) Using artificial
    intelligence to support drug development. Clin. Ther. 41, 1414–1426                           intelligence methods to speed up drug discovery. Expert Opin. Drug Discovery 14,
  7 Beneke, F. and Mackenrodt, M.-O. (2019) Artificial intelligence and collusion. IIC            769–777
    Int. Rev. Intellectual Property Competition Law 50, 109–134                                32 Fleming, N. (2018) How artificial intelligence is changing drug discovery. Nature
  8 Steels, L. and Brooks, R. (2018) The Artificial Life Route to Artificial Intelligence:        557 S55–S55
    Building Embodied, Situated Agents. Routledge                                              33 Dana, D. et al. (2018) Deep learning in drug discovery and medicine; scratching the
  9 Bielecki, A. and Bielecki, A. (2019) Foundations of artificial neural networks. In            surface. Molecules 23, 2384
    Models of Neurons and Perceptrons: Selected Problems and Challenges (Kacprzyk,             34 Zang, Q. et al. (2017) In silico prediction of physicochemical properties of
    Janusz, ed.), pp. 15–28, Springer International Publishing                                    environmental chemicals using molecular fingerprints and machine learning. J.
 10 Kalyane, D. et al. (2020) Artificial intelligence in the pharmaceutical sector: current       Chem. Inf. Model. 57, 36–49
    scene and future prospect. In The Future of Pharmaceutical Product Development and         35 Yang, X. et al. (2019) Concepts of artificial intelligence for computer-assisted drug
    Research (Tekade, Rakesh K., ed.), pp. 73–107, Elsevier                                       discovery. Chem. Rev. 119, 10520–10594
 11 Da Silva, I.N. et al. (2017) Artificial Neural Networks. Springer                          36 Hessler, G. and Baringhaus, K.-H. (2018) Artificial intelligence in drug design.
 12 Medsker, L. and Jain, L.C. (1999) Recurrent Neural Networks: Design and Applications.         Molecules 23, 2520
    CRC Press                                                                                  37 Lusci, A. et al. (2013) Deep architectures and deep learning in chemoinformatics:
 13 Hänggi, M. and Moschytz, G.S. (2000) Cellular Neural Networks: Analysis, Design and          the prediction of aqueous solubility for drug-like molecules. J. Chem. Inf. Model. 53,
    Optimization. Springer Science & Business Media                                               1563–1575
 14 Rouse, M. (2017) IBM Watson Supercomputer. 2017 . Accessed 13 October 2020                 38 Kumar, R. et al. (2017) Prediction of human intestinal absorption of compounds
    https://searchenterpriseai.techtarget.com/definition/                                         using artificial intelligence techniques. Curr. Drug Discovery Technol. 14, 244–254
    IBM-Watson-supercomputer                                                                   39 Rupp, M. et al. (2010) Estimation of acid dissociation constants using graph
 15 Vyas, M. et al. (2018) Artificial intelligence: the beginning of a new era in pharmacy        kernels. Mol. Inf. 29, 731–740
    profession. Asian J. Pharm. 12, 72–76                                                      40 Chai, S. et al. (2020) A grand product design model for crystallization solvent
 16 Duch, W. et al. (2007) Artificial intelligence approaches for rational drug design            design. Comput. Chem. Eng. 135, 106764
    and discovery. Curr. Pharm. Des. 13, 1497–1508                                             41 Thafar, M. et al. (2019) Comparison study of computational prediction tools for
 17 Blasiak, A. et al. (2020) CURATE. AI: optimizing personalized medicine with                   drug–target binding affinities. Frontiers Chem. 7, 1–19
    artificial intelligence. SLAS Technol. 25, 95–105                                          42 Öztürk, H. et al. (2018) DeepDTA: deep drug–target binding affinity prediction.
 18 Baronzio, G. et al. (2015) Overview of methods for overcoming hindrance to drug               Bioinformatics 34, i821–i829
    delivery to tumors, with special attention to tumor interstitial fluid. Front. Oncol.      43 Lounkine, E. et al. (2012) Large-scale prediction and testing of drug activity on
    5, 165                                                                                        side-effect targets. Nature 486, 361–367
 19 Mak, K.-K. and Pichika, M.R. (2019) Artificial intelligence in drug development:           44 Mahmud, S.H. et al. (2019) iDTi-CSsmoteB: identification of drug–target
    present status and future prospects. Drug Discovery Today 24, 773–780                         interaction based on drug chemical structure and protein sequence using XGBoost
 20 Sellwood, M.A. et al. (2018) Artificial intelligence in drug discovery. Fut. Sci. 10,         with over-sampling technique SMOTE. IEEE Access 7, 48699–48714
    2025–2028                                                                                  45 Gao, K.Y. et al. (2018) Interpretable drug target prediction using deep neural
 21 Zhu, H. (2020) Big data and artificial intelligence modeling for drug discovery.              representation. In Proceedings of the Twenty-Seventh International Joint Conference on
    Annu. Rev. Pharmacol. Toxicol. 60, 573–589                                                    Artificial Intelligence (Lang, Jérôme, ed.), In IJCAI. pp. 3371–3377
 22 Ciallella, H.L. and Zhu, H. (2019) Advancing computational toxicology in the big           46 Feng, Q. et al. (2018) Padme: a deep learning-based framework for drug–target
    data era by artificial intelligence: data-driven and mechanism-driven modeling for            interaction prediction. arXiv arXiv:1807.09741
    chemical toxicity. Chem. Res. Toxicol. 32, 536–547                                         47 Karimi, M. et al. (2019) DeepAffinity: interpretable deep learning of compound–
 23 Chan, H.S. et al. (2019) Advancing drug discovery via artificial intelligence. Trends         protein affinity through unified recurrent and convolutional neural networks.
    Pharmacol. Sci. 40 (8), 592–604                                                               Bioinformatics 35 (18), 3329–3338
 24 Brown, N. (2015) Silico Medicinal Chemistry: Computational Methods to Support Drug         48 Pu, L. et al. (2019) eToxPred: a machine learning-based approach to estimate the
    Design. Royal Society of Chemistry                                                            toxicity of drug candidates. BMC Pharmacol. Toxicol. 20, 2
 25 Pereira, J.C. et al. (2016) Boosting docking-based virtual screening with deep             49 Mayr, A. et al. (2016) DeepTox: toxicity prediction using deep learning. Frontiers
    learning. J. Chem. Inf. Model. 56, 2495–2506                                                  Environ. Sci. 3, 80
 26 Firth, N.C. et al. (2015) MOARF, an integrated workflow for multiobjective                 50 (2019) Artificial intelligence for drug toxicity and safety. Trends Pharmacol. Sci. 40
    optimization: implementation, synthesis, and biological evaluation. J. Chem. Inf.             (September (9)), 624–635. http://dx.doi.org/10.1016/j.tips.2019.07.005 Epub
    Model. 55, 1169–1180                                                                          2019 Aug 2. PMID: 31383376; PMCID: PMC6710127



                                                                                                                                                www.drugdiscoverytoday.com          91
                           REVIEWS                                                                                                           Drug Discovery Today  Volume 26, Number 1  January 2021


                           51 Lysenko, A. et al. (2018) An integrative machine learning approach for prediction            87 Chen, W. et al. (2016) Mathematical model-based accelerated development of
                              of toxicity-related drug safety. Life Sci. Alliance 1, YYY–ZZZ                                  extended-release metformin hydrochloride tablet formulation. AAPS
                           52 Basile, A.O. et al. (2019) Artificial intelligence for drug toxicity and safety. Trends         PharmSciTech 17, 1007–1013
                              Pharmacol. Sci. 40, 624–635                                                                  88 Meziane, F. et al. (2000) Intelligent systems in manufacturing: current
                           53 Gayvert, K.M. et al. (2016) A data-driven approach to predicting successes and                  developments and future prospects. Integr. Manuf. Syst. 11, 218–238
                              failures of clinical trials. Cell Chem. Biolo. 23, 1294–1301                                 89 Steiner, S. et al. (2019) Organic synthesis in a modular robotic system driven by a
                           54 Jimenez-Carretero, D. et al. (2018) Tox_(R) CNN: deep learning-based nuclei                     chemical programming language. Science 363, eaav2211
                              profiling tool for drug toxicity screening. PLoS Comput. Biol. 14, e1006238                  90 Faure, A. et al. (2001) Process control and scale-up of pharmaceutical wet
                           55 Wan, F. and Zeng, J. (2016) Deep learning with feature embedding for compound–                  granulation processes: a review. Eur. J. Pharm. Biopharm. 52, 269–277




Reviews  KEYNOTE REVIEW
                              protein interaction prediction. bioRxiv 2016, 086033                                         91 Landin, M. (2017) Artificial intelligence tools for scaling up of high shear wet
                           56 AlQuraishi, M. (2019) End-to-end differentiable learning of protein structure. Cell             granulation process. J. Pharm. Sci. 106, 273–277
                              Syst. 8, 292–301                                                                             92 Das, M.K. and Chakraborty, T. (2016) ANN in pharmaceutical product and process
                           57 Hutson, M. (2019) AI protein-folding algorithms solve structures faster than ever.              development. In Artificial Neural Network for Drug Design, Delivery and Disposition
                              Nature XX, YYY–ZZZ                                                                              (Puri, Munish, ed.), pp. 277–293, Elsevier
                           58 Avdagic, Z. et al. (2009) Artificial intelligence in prediction of secondary protein         93 Gams, M. et al. (2014) Integrating artificial and human intelligence into tablet
                              structure using CB513 database. Summit Transl. Bioinf. 2009, 1                                  production process. AAPS PharmSciTech 15, 1447–1453
                           59 Tian, K. et al. (2016) Boosting compound-protein interaction prediction by deep              94 Kraft, D.L. System and methods for the production of personalized drug products.
                              learning. Methods 110, 64–72                                                                    US20120041778A1.
                           60 Wang, F. et al. (2011) Computational screening for active compounds targeting                95 Aksu, B. et al. (2013) A quality by design approach using artificial intelligence
                              protein sequences: methodology and experimental validation. J. Chem. Inf. Model.                techniques to control the critical quality attributes of ramipril tablets
                              51, 2821–2828                                                                                   manufactured by wet granulation. Pharm. Dev. Technol. 18, 236–245
                           61 Yu, H. et al. (2012) A systematic prediction of multiple drug–target interactions            96 Goh, W.Y. et al. (2002) Application of a recurrent neural network to prediction of
                              from chemical, genomic, and pharmacological data. PLoS One 7, e37608                            drug dissolution profiles. Neural Comput. Appl. 10, 311–317
                           62 Xiao, X. et al. (2015) iDrug-Target: predicting the interactions between drug                97 Dragoi, E.N. et al. (2013) On the use of artificial neural networks to monitor a
                              compounds and target proteins in cellular networking via benchmark dataset                      pharmaceutical freeze-drying process. Drying Technol. 31, 72–81
                              optimization approach. J. Biomol. Struct. Dyn. 33, 2221–2233                                 98 Reklaitis, R. (2008) Towards Intelligent Decision Support for Pharmaceutical Product
                           63 Persidis, A. (2011) The benefits of drug repositioning. Drug Discov. World 12, 9–12             Development. PharmaHub
                           64 Koromina, M. et al. (2019) Rethinking drug repositioning and development with                99 Wang, X. (2009) Intelligent quality management using knowledge discovery in
                              artificial intelligence, machine learning, and omics. Omics 23, 539–548                         databases. In 2009 International Conference on Computational Intelligence and
                           65 Park, K. (2019) A review of computational drug repurposing. Transl. Clin.                       Software Engineering. pp. 1–4, IEEE
                              Pharmacol. 27, 59–63                                                                        100 Hay, M. et al. (2014) Clinical development success rates for investigational drugs.
                           66 Zeng, X. et al. (2020) Target identification among known drugs by deep learning                 Nat. Biotechnol. 32, 40–51
                              from heterogeneous networks. Chem. Sci. 11, 1775–1797                                       101 Harrer, S. et al. (2019) Artificial intelligence for clinical trial design. Trends
                           67 Achenbach, J. et al. (2011) Computational tools for polypharmacology and                        Pharmacol. Sci. 40, 577–591
                              repurposing. Fut. Med. Chem. 3, 961–968                                                     102 Fogel, D.B. (2018) Factors associated with clinical trials that fail and opportunities
                           68 Yi-Yu, K. et al. (2020) Artificial intelligence approach fighting COVID-19 with                 for improving the likelihood of success: a review. Contemp. Clin. Trials Commun.
                              repurposing drugs. Biomed. J. 43, 355–362                                                       11, 156–164
                           69 Li, X. et al. (2017) Prediction of synergistic anticancer drug combinations based on drug   103 Kalafatis, S.P. et al. (2000) Positioning strategies in business markets. J. Bus. Ind.
                              target network and drug induced gene expression profiles. Artif. Intell. Med. 83, 35–43         Marketing 15, 416–437
                           70 Reddy, A.S. and Zhang, S. (2013) Polypharmacology: drug discovery for the future.           104 Jalkala, A.M. and Keränen, J. (2014) Brand positioning strategies for industrial
                              Expert Rev. Clin. Pharmacol. 6, 41–47                                                           firms providing customer solutions. J. Bus. Ind. Marketing 29, 253–264
                           71 Li, Z. et al. (2019) KinomeX: a web application for predicting kinome-wide                  105 Ding, M. et al. (2016) Innovation and Marketing in the Pharmaceutical Industry.
                              polypharmacology effect of small molecules. Bioinformatics 35, 5354–5356                        Springer
                           72 Cyclica (2017) Cyclica Launches Ligand ExpressTM, a Disruptive Cloud–Based Platform         106 Dou, W. et al. (2010) Brand positioning strategy using search engine marketing.
                              to Revolutionize Drug Discovery. Cyclica                                                        Mis Quarterly 261–279
                           73 Corey, E. and Wipke, W.T. (1969) Computer-assisted design of complex organic                107 Chiu, C.-Y. et al. (2009) An intelligent market segmentation system using k-means
                              syntheses. Science 166, 178–192                                                                 and particle swarm optimization. Expert Syst. Appl. 36, 4558–4565
                           74 Grzybowski, B.A. et al. (2018) Chematica: a story of computer code that started to          108 Toker, D. et al. (2013) A decision model for pharmaceutical marketing and a case
                              think like a chemist. Chem 4, 390–398                                                           study in Turkey. Ekonomska Istraivanja 26, 101–114
                           75 Klucznik, T. et al. (2018) Efficient syntheses of diverse, medicinally relevant targets     109 Singh, J. et al. (2019) Sales profession and professionals in the age of digitization
                              planned by computer and executed in the laboratory. Chem 4, 522–532                             and artificial intelligence technologies: concepts, priorities, and questions. J. Pers.
                           76 Segler, M.H. et al. (2018) Planning chemical syntheses with deep neural networks                Selling Sales Manage. 39, 2–22
                              and symbolic AI. Nature 555, 604–610                                                        110 Milgrom, P.R. and Tadelis, S. (2018) How Artificial Intelligence and Machine Learning
                           77 Putin, E. et al. (2018) Reinforced adversarial neural computer for de novo                      Can Impact Market Design. National Bureau of Economic Research
                              molecular design. J. Chem. Inform. Modeling 58, 1194–1204                                   111 Davenport, T. et al. (2020) How artificial intelligence will change the future of
                           78 Segler, M.H. et al. (2018) Generating focused molecule libraries for drug discovery             marketing. J. Acad. Marketing Sci. 48, 24–42
                              with recurrent neural networks. ACS Cent. Sci. 4, 120–131                                   112 Syam, N. and Sharma, A. (2018) Waiting for a sales renaissance in the fourth
                           79 Popova, M. et al. (2018) Deep reinforcement learning for de novo drug design. Sci.              industrial revolution: machine learning and artificial intelligence in sales research
                              Adv. 4, eaap7885                                                                                and practice. Ind. Marketing Manage. 69, 135–146
                           80 Merk, D. et al. (2018) De novo design of bioactive small molecules by artificial            113 Mahajan, K.N. and Kumar, A. (2017) Business intelligent smart sales prediction
                              intelligence. Mol. Inf. 37, 1700153                                                             analysis for pharmaceutical distribution and proposed generic model. Int. J.
                           81 Schneider, G. and Clark, D.E. (2019) Automated de novo drug design: are we nearly               Comput. Sci. Inform. Technol. 8, 407–412
                              there yet? Angew. Chem. 131, 10906–10917                                                    114 Duran, O. et al. (2009) Neural networks for cost estimation of shell and tube heat
                           82 Guo, M. et al. (2002) A prototype intelligent hybrid system for hard gelatin capsule            exchangers. Expert Syst. Appl. 36, 7435–7440
                              formulation development. Pharm. Technol. 6, 44–52                                           115 Park, Y. et al. (2016) A literature review of factors affecting price and competition in
                           83 Mehta, C.H. et al. (2019) Computational modeling for formulation design. Drug                   the global pharmaceutical market. Value Health 19, A265
                              Discovery Today 24, 781–788                                                                 116 de Jesus, A. (2019) AI for Pricing – Comparing 5 Current Applications. Emerj
                           84 Zhao, C. et al. (2006) Toward intelligent decision support for pharmaceutical               117 Hassanzadeh, P. et al. (2019) The significance of artificial intelligence in drug
                              product development. J. Pharm. Innovation 1, 23–35                                              delivery system design. Adv. Drug Delivery Rev. 151, 169–190
                           85 Rantanen, J. and Khinast, J. (2015) The future of pharmaceutical manufacturing              118 Luo, M. et al. (2018) Micro-/nanorobots at work in active drug delivery. Adv. Funct.
                              sciences. J. Pharm. Sci. 104, 3612–3638                                                         Mater. 28, 1706100
                           86 Ketterhagen, W.R. et al. (2009) Process modeling in the pharmaceutical industry             119 Fu, J. and Yan, H. (2012) Controlled drug release by a nanorobot. Nat. Biotechnol.
                              using the discrete element method. J. Pharm. Sci. 98, 442–470                                   30, 407–408


                           92   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 26, Number 1  January 2021                                                                                                                    REVIEWS


120 Calzolari, D. et al. (2008) Search algorithms as a framework for the optimization of        126 Pellat, G. and Anghelache, C. (Year) Governance in the EU Member States in the
    drug combinations. PLoS Comput. Biol. 4, e1000249                                               Era of Big Data, Publisher.
121 Wilson, B. and KM, G. (2020) Artificial intelligence and related technologies               127 Research and Markets (2019) Global Growth Insight - Role of AI in the
    enabled nanomedicine for advanced cancer treatment. Future Med. 15, 433–435                     Pharmaceutical Industry 2018-2022: Exploring Key Investment Trends, Companies-to-
122 Tsigelny, I.F. (2019) Artificial intelligence in drug combination therapy. Brief.               Action, and Growth Opportunities for AI in the Pharmaceutical Industry. Research and
    Bioinform. 20, 1434–1448                                                                        Markets
123 Mason, D.J. et al. (2018) Using machine learning to predict synergistic antimalarial        128 Jämsä-Jounela, S.-L. (2007) Future trends in process automation. Annu. Rev. Control
    compound combinations with novel structures. Front. Pharmacol. 9, 1096                          31, 211–220
124 Ho, D. et al. (2019) Artificial intelligence in nanomedicine. Nanoscale Horiz. 4, 365–377   129 Davenport, T.H. and Ronanki, R. (2018) Artificial intelligence for the real world.




                                                                                                                                                                                            Reviews  KEYNOTE REVIEW
125 Sacha, G.M. and Varona, P. (2013) Artificial intelligence in nanotechnology.                    Harvard Bus. Rev. 96, 108–116
    Nanotechnology 24, 452002




                                                                                                                                                  www.drugdiscoverytoday.com         93
