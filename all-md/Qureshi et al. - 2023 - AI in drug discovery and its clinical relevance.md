                                                                    Heliyon 9 (2023) e17575


                                                          Contents lists available at ScienceDirect


                                                                          Heliyon
                                                        journal homepage: www.cell.com/heliyon


Review article

AI in drug discovery and its clinical relevance
Rizwan Qureshi a,e,∗ , Muhammad Irfan b , Taimoor Muzaﬀar Gondal c ,
Sheheryar Khan d , Jia Wu e , Muhammad Usman Hadi f , John Heymach g ,
Xiuning Le g , Hong Yan h , Tanvir Alam a,∗∗
a
  College of Science and Engineering, Hamad Bin Khalifa University, Doha, Qatar
b
  Faculty of Electrical Engineering, Ghulam Ishaq Khan Institute of Engineering Sciences and Technology, Swabi, Pakistan
c
  Faculty of Engineering and Technology, Superior University, Lahore, 54000, Pakistan
d
  School of Professional Education & Executive Development, The Hong Kong Polytechnic University, Hong Kong
e
  Department of Imaging Physics, MD Anderson Cancer Center, The University of Texas, Houston, USA
f
  School of Engineering, Ulster University, Belfast, United Kingdom
g
  Department of Thoracic Head and Neck Medical Oncology, Division of Cancer Medicine, The University of Texas, MD Anderson Cancer Center,
Houston, USA
h
  Department of Electrical Engineering, City University of Hong Kong, Kowloon, Hong Kong




A R T I C L E            I N F O                        A B S T R A C T

Keywords:                                               The COVID-19 pandemic has emphasized the need for novel drug discovery process. However,
Artiﬁcial intelligence                                  the journey from conceptualizing a drug to its eventual implementation in clinical settings is
Biotechnology                                           a long, complex, and expensive process, with many potential points of failure. Over the past
Graph neural networks
                                                        decade, a vast growth in medical information has coincided with advances in computational
Molecule representation
                                                        hardware (cloud computing, GPUs, and TPUs) and the rise of deep learning. Medical data
Reinforcement learning
Drug discovery                                          generated from large molecular screening proﬁles, personal health or pathology records, and
Molecular dynamics simulation                           public health organizations could beneﬁt from analysis by Artiﬁcial Intelligence (AI) approaches
                                                        to speed up and prevent failures in the drug discovery pipeline. We present applications of AI
                                                        at various stages of drug discovery pipelines, including the inherently computational approaches
                                                        of de novo design and prediction of a drug’s likely properties. Open-source databases and AI-
                                                        based software tools that facilitate drug design are discussed along with their associated problems
                                                        of molecule representation, data collection, complexity, labeling, and disparities among labels.
                                                        How contemporary AI methods, such as graph neural networks, reinforcement learning, and
                                                        generated models, along with structure-based methods, (i.e., molecular dynamics simulations and
                                                        molecular docking) can contribute to drug discovery applications and analysis of drug responses
                                                        is also explored. Finally, recent developments and investments in AI-based start-up companies for
                                                        biotechnology, drug design and their current progress, hopes and promotions are discussed in this
                                                        article.




 * Corresponding author at: College of Science and Engineering, Hamad Bin Khalifa University, Doha, Qatar.
** Corresponding author.
    E-mail addresses: engr.rizwanqureshi786@gmail.com (R. Qureshi), talam@hbku.edu.qa (T. Alam).

https://doi.org/10.1016/j.heliyon.2023.e17575
Received 10 January 2023; Received in revised form 17 June 2023; Accepted 21 June 2023
Available online 26 June 2023
2405-8440/© 2023 The Author(s).          Published by Elsevier Ltd.                      This is an open access article under the CC BY license
(http://creativecommons.org/licenses/by/4.0/).
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                           Heliyon 9 (2023) e17575


1. Introduction

    Six to seven% of global gross domestic product (8.5 to 9 trillion US$) is spent on healthcare annually [1] and bringing a new
medicine to market costs well over $1 billion and can take up to 14 years [2]. Success in drug development (deﬁned as phase I
clinical trials to drug approval) is very low across all therapeutic categories worldwide [3] with, for example, 97% of the cancer
drugs failing during clinical trials [4]. This makes investments risky and inﬂates the price of approved drugs to compensate for all
the failures [5].
    With the digitization of medical records; clinical trials, precision medicine, drug discovery, and health policy will be able to
beneﬁt from data-driven methods. Drug discovery has been radically transformed over the last decade by such novel analytical
methods and computational advances [6] [7] [8] [9] [10]. Due to recent progress, there is a great interest in the application of
artiﬁcial intelligence (AI) methods to improve various stages of drug discovery pipeline, including de novo molecular design and
optimization, structure-based drug design, and pre-clinical and clinical development [11]. Biomedical datasets, such as genomic
proﬁles, imaging data, and chemical and drug databases, can be coupled with analytical methods, especially deep learning models,
to coordinate the tools needed to discover useful drugs and their clinical applications [12].
    Motivation for this survey: Multiple reviews are available on the application of AI in drug discovery. For example, the role
of GPU computing and deep learning models for drug discovery is presented in [13], deep learning for precision medicine in [14],
generative models for calculating the electronic properties of materials in [15], the advancements due to the completion of human
genome project in [8]. The role of machine learning and its implications in drug discovery for understanding biological interactions
is presented in [16]. Methods using 3D structure-based drug discovery and dynamics simulation are covered in [17], and applications
of machine learning at various stages of drug design are discussed in [12]. The role of graphs in formulating therapeutic problems
as machine learning tasks is presented in [18], the applications of AI in drug discovery and challenges are highlighted in [19–21].
In [22], the progress of traditional machine learning algorithms for protein-ligand docking scoring functions, and in [23] machine
learning-based scoring function for structure-based virtual screening are presented.
    In this review, we discuss the challenges involved in data representation and prediction, which are key problems in drug design,
and where AI can excel. Many drug discovery tasks are diﬃcult to formulate as machine learning problems, due to a lack of AI-ready
benchmark datasets and standardized knowledge representations. For example, drugs can be represented in a number of diﬀerent
formats; such as SMILES strings, extended connectivity ﬁngerprint (ECFP), and graphs. Similarly, protein can be represented as
1D amino acid representation, protein sequence representation, and 3D-structure. Another problem is the low resource labels and
disparity among labels to formulate meaningful learning tasks. We also discuss the potential use of machine learning libraries,
diﬀerent molecular representations, and the role of graph neural networks at diﬀerent stages of the drug discovery pipeline, as well
as problems in data collection, labeling, disparity among labels, small sample size, noisy labels and approaches to deal with them. The
last two years have seen great progress in utilizing deep-learning methods for drug discovery. Many open-source tools [24], AI-ready
benchmark datasets [25] and deep learning platforms [26], tailored for drug design have been developed. We present updated and
in-depth insights on these topics.
    A drug discovery pipeline will usually consist of several stages as shown in Fig. 1. In target-based discovery, the ﬁrst step
is to identify novel targets, with evidence of association to disease, from a large space of proteins (an organism’s proteome) [12].
Potentially interacting molecules are identiﬁed by high throughput screening of compound libraries against these targets. Compounds
will be optimized for favorable drug properties, tested in pre-clinical and clinical trials, and given FDA approval in the ideal case.
All stages of the drug discovery pipeline could beneﬁt from AI [11], for example, generative models for the design of new synthetic
molecules [30], reinforcement learning (RL) to optimize properties of molecules in a particular direction [31], GNNs to predict
drug-disease associations, drug-repurposing, and the response to a drug [32]. Natural language processing (NLP) could be used to
ﬁnd drugs by mining the scientiﬁc literature and to automate FDA approval steps [33,34]. These applications of data science to drug
discovery are discussed in (Section 2).
    Predicting the three-dimensional structures of potential target proteins, solely from their amino acid sequence, is often necessary
for drug discovery, and AI systems had a major recent success in this, with AlphaFold2 [35] winning the Critical Assessment of Struc-
ture Prediction CASP14 [36]. Existing deep learning-based libraries, such as DeepChem and DeepAﬃnity, and databases, including
PubChem, PDB, and ChEMBL, that could help drug discovery are discussed, along with AlphaFold2, in Section 3.
    As drug discovery applications focus on the three-dimensional structures of molecules (proteins, DNA, RNA, and drugs/medicines)
and their interactions, the atom is the fundamental unit of these structures and can be considered as a “machine learning datatype”.
Molecular systems contain poorly described higher-level patterns, which could be learned from their data. Interrelations among
biomedical data are attributes that could be represented in the form of graphs in the design of data-driven systems. Graph ma-
chine learning allows modeling of unstructured multimodal datasets [37] and so could model more complex relationships between
drugs and disease, protein-protein interactions, side eﬀects of drugs, prediction of responses to a drug and drug re-purposing [18].
When coupled with an attention mechanism, graph machine learning may identify drug binding sites [38], highly communicating
residues/atoms, and provide more interpretable models [39]. A detailed discussion of molecular representation, GNNs, and their
application in the context of drug discovery processes is presented in Section 4.
    Experimental high-throughput screening, combinatorial chemistry, and other technical methods have been the main choices to
create new chemical entities with speciﬁc desired features [40] but AI applications now have the potential to be better than a human
expert [41]. The application of GNN, generative models and RL for de novo molecule generation and optimization is presented in
Section 5.

                                                                  2
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                   Heliyon 9 (2023) e17575




Fig. 1. Applications of AI-based methods at diﬀerent stages of a drug discovery pipeline. There are about 2700 known potential drug target proteins in the human
body and about 9600 FDA-approved small molecule drugs [27–29]. Machine learning can be used to identify the targeted protein, GNNs can be used for predicting
drug-target interactions and binding aﬃnity, and reinforcement learning can be used to optimize the properties of a molecule. Computer vision can determine the
spatial state of the tumor microenvironment. Generative models can be employed to design new molecules, simulation-based studies can suggest properties of protein-
drug complexes, such as stability and dynamics, and NLP can be used to mine the existing scientiﬁc literature for drug re-purposing, FDA review, and post-market
analysis.


    Simulation of bio-molecular structures by detailed, physics-based atomic methods, such as molecular dynamics (MD), [17] is
central to drug discovery and biotechnology. The 3D structures of proteins and drugs from the Protein Data Bank (PDB) and DrugBank
(or structures predicted by AlphaFold2) can be docked for MD simulations, to investigate the stability, dynamics, geometry, and
binding eﬃcacy of a protein-drug complex, giving a time-trajectory of atomic movements. Deep learning or advanced data analysis
methods can be applied to analyze these trajectories of biological systems [42], hopefully leading to new hypotheses about the
structural changes and interactions in complex biological systems, that may answer questions about diseases, pathways, and drug-
response / resistance mechanisms. Structure-based drug design, with the application of MD simulations, for the analysis of drug
response and resistance, is discussed in Section 6.
    The interests of big pharmaceutical and start-up companies in using AI for drug development, are highlighted in Section 7. Current
challenges, and what can be expected in the near future are presented in (Section 8), with conclusions in Section 9. Nano-medicine,
medical robotics, medical imaging, and multi-omics data analysis are beyond the scope of this review. The terms small molecule and
drug are used interchangeably throughout the manuscript.

2. Application of data science in the drug discovery process

    The emergence of epidemics and pandemics, such as inﬂuenza and COVID-19 [43], and the prevalence of severe diseases, such as
cancer and heart disease, demonstrate the ongoing need to discover new drugs. A multi-stage process (Fig. 1), requiring target identi-
ﬁcation, validation, high throughput screening, animal studies, safety and eﬃcacy protocols, clinical trials, and regulatory approval,
is usually followed [12]. Development of a new drug takes approximately 14.6 years and costs about US$ 2.6 billion [2] on average.
AI-based methods could be utilized at several stages in this process: identifying novel targets [44], evaluating drug-target interac-
tions [45,46], examining disease mechanisms [12], and improving small molecule compound design and optimization [47]. These
methods can also be used to identify and develop prognostic bio-markers, and study drug eﬃcacy, response, and resistance [132].

2.1. Target identiﬁcation in drug discovery

    Target identiﬁcation during drug discovery aims to identify molecules, usually proteins, that could alter a disease state if their
activity was modulated. Machine learning algorithms can analyze various types of data, including gene expression proﬁles, protein-

                                                                                3
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                            Heliyon 9 (2023) e17575


protein interaction networks, and genomic and proteomic data, to identify potential targets that are likely to be involved in disease
pathways [48]. Of the approximately 20,000 proteins in the human proteome, only about 3,000 have been identiﬁed as potential
therapeutic targets [49]. Future knowledge might expand our understanding of which proteins could become drug targets.
    The ﬁrst step in identifying a target is to establish a causal relationship between the target and the disease [50]. Causal relation-
ships between genes and diseases can be identiﬁed using graphs, GNNs, or tree-based methods. A decision tree-based meta-classiﬁer
trained on a network topology involving protein-protein, metabolic, and transcriptions interactions, and tissue expression and sub-
cellular localization of proteins was proposed in [51] to predict morbidity-associated genes that are also druggable. Regulation by
multiple transcription factors (TFs), centrality in metabolic pathways, and extracellular location were identiﬁed as key parameters
from the decision tree. Machine learning-based methods classiﬁed proteins as drug targets or non-targets for speciﬁc diseases, such
as lung, pancreatic, and ovarian cancer, based on features such as protein-protein interaction, gene expression, DNA copy number,
and occurrence of mutations [44].
    The primary source of information on target association with disease is the literature. Text mining and Natural Language Pro-
cessing (NLP) approaches can also be used to identify relevant target-disease pairs from literature and develop databases for target
identiﬁcation [52]. BeFree [53], PKDE4J [54] and other deep learning-based tools [55] can be used to mine articles to identify
drug–disease, gene–disease, and target–drug associations.
    Drug–target interactions may also be inferred, based on descriptor similarity to reference ligands, in the same cell without
explicitly addressing the target identity of those reference ligands. A software tool (SPiDER) [56] discretizes the input feature
similarity vector onto a so-called feature map using a neural network-inspired approach.

2.2. Virtual screening and optimization of compounds

    AI can be used to virtually screen and optimize compounds, estimate their bio-activities, and predict protein-drug interac-
tions [57]. One way AI can help in virtual screening is through the development of predictive models, that can identify compounds
with a high probability of binding to a target protein. These models can be trained using various types of data, such as known
protein-ligand complexes, structural information, and molecular descriptors. Physico-chemical properties of the drug, such as solu-
bility, partition coeﬃcient (logP), degree of ionization, and intrinsic permeability, may have an indirect eﬀect on a drug’s interaction
with a target receptor family and must be considered when designing a new drug [58]. AI can also be used to plan eﬃcient routes
for chemical synthesis and develop insights into the reaction mechanisms of drugs to identify potentially unwanted interactions with
other molecules.
    Candidate structures of drugs are reﬁned and modiﬁed to improve target speciﬁcity and selectivity, and their pharmacodynamics,
pharmacokinetics, and toxicological properties. A virtual chemical space with structure and ligand information may provide proﬁle
analysis, faster elimination of non-lead structures, and speed up the drug discovery process by avoiding costly time-consuming
laboratory work. Multi-objective optimization methods can tune molecules in a desired direction [47]. MD simulation and docking
methods can be used to model the orientation, stability, and dynamics of the compounds.

2.3. Pre-clinical and clinical development

    Predicting possible responses to a drug is a critical step in a drug design pipeline. Similarity or feature-based machine learning
methods can be used to predict the response of a drug on individual cells and the eﬃcacy of a drug-target interaction by binding
aﬃnity or free energy of binding. Similarity methods assume that similar drugs act on similar targets [59], while feature-based
methods ﬁnd individual features of drugs and targets and feed the drug-target feature vector to the classiﬁer. Deep learning-based
methods, such as DeepConv-DTI [45] and DeepAﬃnity [38] are examples methods, where the embedding of drugs and targets are
learned using convolution and attention mechanism.
    AI-based techniques can assist in selecting potential patients for pre-clinical trials by identifying relevant human-disease bio-
markers and anticipating potential toxic or unnecessary side eﬀects [60] and by ﬁltering a high dimensional set of clinical variables
to select a cohort of patients. AI can also help in predicting the outcome of clinical trials well ahead of the actual trial minimizing
the chance of any harmful eﬀect on patients [61].

2.4. FDA approval and post-market analysis

    Natural Language Processing (NLP) can be used to mine scientiﬁc literature to report adverse eﬀects, such as toxicity, of a drug or
resistance to it and prepare automated evaluations for regulatory (FDA) approval or a patent application [62]. NLP-based sentiment
analysis methods can be used to recommend drugs [63]. Prediction of likely sales of a product by machine learning-based systems
could help pharmaceutical companies optimize their business resources [64].

3. Existing databases and tools for drug development

3.1. Chemical and biological databases

   Experimental bio-assay and computationally produced drug-target interactions (DTI) data need to be collated in publicly available
databases. Compound and bio-activity databases are listed in Table 1 and target and chemical databases are given in Table 2.

                                                                   4
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                         Heliyon 9 (2023) e17575


         Table 1
         List of Compound and Bio-activity databases.

           Reference            Description                                                                     Link

           PubChem [27]         Largest collection of freely accessible chemical and bio-activity information   https://pubchem.ncbi.nlm.nih.gov/
           ChEMBL [65]          A large-scale bioactivity database for drug discovery                           https://www.ebi.ac.uk/chembl/
           DrugBank [66]        A knowledge-base of drugs, drug actions, and drug targets                       https://go.drugbank.com/
           ZINC [67]            An open resource for virtual screening of compounds                             https://zinc.docking.org/
           BindingDB [68]       A database of measuring binding aﬃnity between target and the drug              https://www.bindingdb.org/bind/index.jsp
           ADME [69]            An online database for pharmacokinetic information                              https://www.fujitsu.com/global/solutions/
                                                                                                                business-technology/tc/sol/admedatabase/
           STITCH [70]          An integrated database of chemical-protein interactions                         http://stitch.embl.de/
           SIDER [71]           Marketed medicines and their recorded adverse drug reactions                    http://sideeﬀects.embl.de/
           GDSC [72]            Drug response data and genomic biomarkers                                       https://www.cancerrxgene.org/
           PDBBind [73]         A comprehensive collection of binding aﬃnities for the protein–ligand com-      http://www.pdbbind.org.cn/
                                plexes in the Protein Data Bank (PDB)
           canSar [74]          Cancer translational research and drug discovery knowledgebase                  https://cansarblack.icr.ac.uk/




            Table 2
            List of Target and Chemical databases.

              Reference              Description                                                                       Link

              PDB [75]               Protein data bank archive provides information about 3D structure of pro-         https://www.rcsb.org/
                                     tein, nucleic acids and complex assemblies
              UniProt [28]           An open resource of protein sequences and functional information                  https://www.uniprot.org/
              Atom3D [76]            A benchmark of existing datasets of 3D molecules, spanning on several types       https://github.com/drorlab/atom3d
              TTD [77]               A therapeutic target database                                                     http://db.idrblab.net/ttd/
              MoleculeNet [78]       A benchmark of datasets for molecular machine learning                            https://moleculenet.org/




3.1.1. PubChem
   PubChem [27] is the largest free database of chemical information, with about 111 Million compounds, 279 Million substances,
295 Million bio-activities, and 34 Million articles, organized into three inter-linked web data pages; substance, compound, and bio-
assay [79]. The descriptions of, and test results from, bio-assays are stored in the bio-assay database. Data mining methods can be
used to identify compounds for a particular target or protein.

3.1.2. ChEMBL
    ChEMBL [65] is an open-access drug discovery database, developed by the European Molecular Biology Laboratory (EMBL). Data
on authorized and candidate medications, such as the mechanism of action and therapeutic indications, are gathered from full-text
papers in high-impact publications and combined with data on small, compounds and their biological activity. The bio-activity data
is exchanged with another database; such as BindingDB [68] and PubChem Bioassay. The ChEMBL database has been used to identify
chemical tools for a target of interest, to predict drug-target interactions, to re-purpose a drug, to determine target tractability, and
to integrate with existing drug discovery tools [29].

3.1.3. DrugBank
   DrugBank provides molecular-level data, clinical information, drug interactions, side eﬀects, and drug re-purposing. It is widely
used for in silico drug design, re-purposing, and drug discovery using machine learning.

3.1.4. UniProt database
   UniProt [28] is a public database of protein sequences annotated with taxonomic data and information on biological functions.
There are four components; UniProt Knowledgebase (UniProtKB), UniProt Reference Clusters (UniRef), UniProt Archive (UniParc),
and UniProt Metagenomic and Environmental Sequences (UniMES). Uniprot contains more than 189 million records; more than half
were curated by human experts.

3.1.5. Protein data bank
   The Protein Data Bank (PDB) is the largest database of the 3D-structures of proteins, ribosomes, and nucleic acids that were
determined primarily by X-ray crystallography or nuclear magnetic resonance spectroscopy [75].

3.2. AI-based software tools for drug development process

   AI tools have the potential to transform drug discovery by enabling researchers to rapidly analyze large-scale data sets, design
new molecules, and predict the eﬃcacy of potential drug candidates. Here, we review some of the popular AI tools for drug discovery
applications.

                                                                                    5
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                  Heliyon 9 (2023) e17575


  Table 3
  List of AI-based software for drug discovery, development, and analysis.

    Reference                      Description                                                                   Source code

    AlphaFold2 [35]                Deep learning based model for 3D structure prediction of proteins from        https://github.com/deepmind/alphafold/
                                   amino acid sequences
    DeepChem [80]                  A deep learning library for drug discovery and computational chemistry        https://github.com/deepchem/deepchem
    DeepBind [81]                  A computational tool to analyze binding between the protein and DNA/RNA       https://github.com/MedChaabane/DeepBind-
                                                                                                                 with-PyTorch
    DeepBar [82]                   A method for accurate and fast prediction of binding free energy              https://fastmbar.readthedocs.io/en/latest/
    Deep-Screening [83]            Web-server based in deep learning for virtual screening of compounds          http://deepscreening.xielab.net/
    DeepScreen [84]                High performance drug target interaction                                      https://github.com/cansyl/DEEPScreen
    DeepConv-DTI [45]              A convolutional neural network based model for predicting drug-target in-     https://github.com/GIST-CSBL/DeepConv-DTI
                                   teractions
    DeepPurpose [24]               A Deep learning library for drug-target interaction, drug-drug interaction,   https://github.com/kexinhuang12345/
                                   protein-protein interaction and protein function prediction                   DeepPurpose
    DeepTox [85]                   A deep learning model for toxicity prediction of chemical compounds           http://www.bioinf.jku.at/research/DeepTox/
    AtomNet [86]                   A deep convolutional neural network for bioactivity prediction                github
    PathDSP [87]                   A deep learning method for predicting drug sensitivity using cancer cell      https://github.com/TangYiChing/PathDSP
                                   lines
    Graph level representa-        Learning graph representation for drug discovery                              https://github.com/ZJULearning/graph_level_
    tion [88]                                                                                                    drug_discovery
    Chemical VAE [89]              An auto-encoder based framework to generate new molecules                     https://github.com/aspuru-guzik-group/
                                                                                                                 chemical_vae/
    DeepGraphMol [87]              A computational method for molecule generation with desired properties        https://github.com/dbkgroup/prop_gen
                                   using graph neural networks and reinforcement learning
    TorchDrug [26]                 A pytorch based ﬂexible framework for drug discovery models                   https://torchdrug.ai/



3.2.1. AlphaFold2
   Predicting the 3D structures of proteins from their amino acid sequence is a very complex and challenging problem. AlphaFold2,
developed by DeepMind, has achieved a breakthrough level of accuracy [35]) and is openly available via Google Colab.

3.2.2. DeepChem
   The DeepChem [80] library is a Tensorﬂow wrapper that understands and streamlines the analysis of chemical datasets. It has been
used for algorithmic research into one-shot deep-learning algorithms for drug discovery and application projects such as modeling
inhibitors for BACE-1) [80,90]. DeepChem can be used to analyze protein structures, predict the solubility of small molecule drugs
and their binding aﬃnity to targets, and count the number of cells in a microscopic image. MoleculeNet [78], which contains the
properties of 700,000 compounds has been integrated into the DeepChem package.

3.2.3. DeeperBind
   DeeperBind [81] is a long short-term recurrent convolutional network that predicts protein binding speciﬁcity in relation to
DNA probes, which can model the interaction between transcription factors (TF) and their corresponding (DNA/RNA) binding sites.
DeeperBind can eﬀectively predict the dynamics of probe sequences. It can also be trained and tested on datasets with sequences of
variable lengths.

3.2.4. DeepAﬀnity
    DeepAﬃnity [38] is a semi-supervised model that uniﬁes recurrent and convolutional neural networks to predict the binding
aﬃnity between a drug and target sequences. The model uses both labeled and unlabeled data to jointly encode molecular represen-
tations under unique structurally annotated protein sequence representations. DeepAﬃnity outperformed random forest, ensemble
methods, and RNN-CNN models. A list of AI-based software for drug discovery is given in Table 3.

4. Data representation and graph neural networks for drug discovery applications

    Machine-readable representations of molecules allow rapid computing, querying, and storage of molecules in machine learning
algorithms for drug discovery [91]. Their quality can aﬀect the utilization of the variation in the data [92].
    Most machine learning algorithms assume both training and testing data are independent and identically distributed [93], How-
ever, this assumption does not hold valid for drug discovery applications. Small molecule optimization and design necessitate the
exploration of structural variations drawn from purposely unique chemical space. A model must generalize to out-of-distribution
situations in order to be useful. Despite the distribution shift, chemo-informatics and medicinal chemistry will beneﬁt from learned
features [91]. Here, we discuss some key advancements in molecular representation learning.

4.1. Molecule representations

   Fixed molecular descriptors can be classiﬁed based on their dimension [94]. Molecules have 0D attributes, such as molecular
weight (MW), atom number, and atom-type count. For functional groups, descriptors involving more structural information are

                                                                                  6
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                Heliyon 9 (2023) e17575




Fig. 2. Illustration of diﬀerent formats of Small Molecule Representations. Molecules can be represented as Kekule diagrams with bonds and atoms, SMILES strings
(which can be converted into a one-hot encoding), and as molecular graphs, where adjacency, node, and feature matrices can be constructed.


needed, such as ﬁngerprints (two-dimensional binary vectors) [95]. More complex representations, such as SMILES [96], molecular
graphs, and ﬁngerprints [97], were developed for machine learning algorithms (Fig. 2).
   Molecular descriptors used in machine learning models [58] are ﬁxed and not learnable. String-based representations, such as
SMILES [96] that are widely used for storage in chemical databases [27] compactly encode molecular structure. SMILES is a line
notation that uses short ASCII strings to describe the structure of chemical species and can be converted into a one-hot encoding or
word embedding for machine learning and NLP methods. A review of diﬀerent representations for bio-molecules is presented in [98].
The paper presents [98] atom-based, residue-based, and graph-based representations, and also highlight the importance of choosing
an appropriate representation for the speciﬁc problem at hand, and notes that combining diﬀerent types of representations can lead
to more accurate and eﬀective models.
   For deep learning, compounds, and target can be represented in diﬀerent encodings; for example, we can use Transformer
encoders to learn SMILES representations and Recurrent Neural Networks (RNN) for protein representations. Molecules can also be
embedded directly into the continuous latent space, without feature engineering, by a molecular graph (G = (V, E)) [97] where
atoms or residues are mapped to nodes (V) and bonds or connections between nodes are assigned to edges (E). The attributes of each
atom can be represented by a node matrix X and those of bonds are represented by an edge matrix E, while an adjacency matrix A
can keep a record of the pairwise connections. An adjacency tensor is usually formed by combining the edge feature matrix with the
adjacency matrix. The graph representations allow more structural information to represent a molecule.

4.2. Topological data analysis

    Topological data analysis (TDA) [99] can be used to examine complex data sets, such as the representation of biomolecules.
TDA is based on Algebraic topology. a branch of mathematics that examines the characteristics of spaces that are preserved through
continuous transformations, serves as the foundation for TDA [100]. In [101] proposed algebraic topology, speciﬁcally persistent
homology, to extract topological features from molecular structures in order to overcome this limitation. Their analysis reveals that
the machine learning model performs better when persistent homology features are added to predict binding aﬃnity and identify
active compounds in virtual screening.
    A novel representation of bio-molecules based on their underlying topology, which captures the shape and connectivity of atoms
in a molecule is proposed in [102]. Deep convolutional neural networks (CNNs) are trained to learn a hierarchical representation of
the molecule’s topology, to predict various properties of the molecule. The multi-task learning framework is used, to predict several
molecular properties at once. This method can increase the accuracy of predictions for speciﬁc properties because it makes use of
shared representations across various tasks.

4.2.1. Topological data analysis for protein-ligand binding aﬃnity prediction
    One typical method to predict the protein-ligand binding aﬃnities of a compound is to visualize the protein-ligand complex as
a persistent diagram, which is a geometric object. The complex’s topology, including the number of connected components and
the existence of holes and voids, is depicted in the persistence diagram. In [103], authors proposed persistent homology to extract
features from the complex geometries of protein-ligand complexes. These features are then used as inputs to a machine learning
algorithm, trained to predict the binding aﬃnity of new protein-ligand complexes. The approach is called PerSpect ML, which stands
for “Persistent spectral-based machine learning.” The authors demonstrate that PerSpect ML outperforms existing state-of-the-art
methods for protein-ligand binding aﬃnity prediction on several benchmark datasets.
    Wee et al. [104] proposed a combination of persistent homology and machine learning for binding aﬃnity prediction. The
approach is based on Forman’s Ricci curvature, a geometric quantity that characterizes the local geometry of space and is a useful
tool in mathematics. The Forman persistent Ricci curvature (FPRC), is a variation of Forman’s Ricci curvature, used to extract

                                                                               7
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                     Heliyon 9 (2023) e17575




Fig. 3. Graph Neural Networks in Prediction Mode. Molecules can be represented as linear data structures, such as adjacency, node, or feature matrices. These matrices
can be fed to graph neural networks to learn an embedding, which can be used to predict molecular properties.


topological features from the intricate geometries of protein-ligand complexes. The ﬁndings demonstrate the eﬃcacy of the proposed
approach for drug development.
    The use of hypergraph, persistent homology, and machine learning to predict the binding aﬃnity is presented in [105]. In order
to capture the topological and geometric characteristics of the complex, the authors used persistent homology to extract features from
the hypergraph and fed it to a machine learning model. The proposed “PSH-ML” outperforms current state-of-the-art approaches for
predicting protein-ligand binding aﬃnity on several benchmark datasets.

4.3. Graph neural network

    Most biomedical data, such as protein-protein interactions, protein-drug interactions, drug-disease interactions, and drug-
repurposing used in drug discovery is interconnected and so suitable to be represented by a graph. Small molecule drugs can
also be represented as graphs, with atoms as nodes and chemical bonds as edges. Knowledge graphs can be used to present complex
relationships between drugs, adverse eﬀects, drug re-purposing, and associated outcomes to assist in generating novel hypotheses.
    An important structural attribute of a graph is that nodes are usually not required to be presented in any particular order, and
functions acting on graphs should be permutation invariant (order-independent) so that the output of those functions should be the
same for any two isomorphic graphs. This property makes a graph a suitable candidate to represent molecules and drugs. Molecular
graphs and subgraphs can be readily mapped to a chemical (sub-)structure, making them interpretable.
    Graph neural networks (GNNs) are a type of machine learning algorithm that can be applied to drug discovery. GNNs are designed
to work with graph data, which represents relationships between entities, such as chemical compounds and proteins [106]. They
encode pairwise connectivity instead of points in a non-Euclidean space, capturing a structured representation of atomistic data. A
typical GNN consists of one or more layers that learn a permutation invariant aggregation of nodes from node feature vectors and
across the neighboring nodes [107] through recursive message passing, leading to a readout operation (Fig. 3). The concept is that a
node in a graph constantly exchanges information/messages with its neighbors until it reaches a stable equilibrium.
    A feature vector can be constructed by combining diﬀerent properties of the atoms, such as mass, electron number, and charge.
To predict a certain property of a molecule/drug, the spatial structure and feature vectors can be used to learn a meaningful
representation. The node feature vectors can be stacked into a matrix X which is multiplied by the adjacency matrix A to capture the
underlying structure of the molecules. Increasing the power of the adjacency matrix A to A𝑛 results in the propagation of features
to nodes at an n-hop distance, an eﬀect similar to increasing the receptive ﬁelds in images. The learned embedding can be used to
predict molecular properties.
    GNNs are widely used in drug discovery applications [18]. Directed message-passing GNNs operating on molecular structures
were used to oﬀer possibilities to re-purpose drugs as antibiotics [108] and in vivo validation gave viable candidates that were
structurally unique to existing antibiotics. Other examples are: AlphaFold2 [35] which uses information about proteins to construct
a graph of residues; MolCLR, a self-supervised method to learn molecular representations from a large unlabelled dataset (10 million
examples) [109] via GNN encoders that extract useful representations from molecular graphs using graph convolutional (GCN) and
graph isomorphism networks (GIN) [110]. The model was ﬁne-tuned using MoleculeNet [78] benchmarks and had an eﬃcient
performance on both classiﬁcation and regression tasks.

4.3.1. Graph convolutional neural networks
    Modern graph convolutional networks (GCNs) use customized convolutions and readout functions to learn the common local and
global structural patterns of graphs. Each graph’s node representations are collapsed into a graph representation via a readout layer.
Convolutional graph neural networks (ConvGNNs) [111] generalize the grid-to-graph data convolution technique. Since graph data
lies in a non-Euclidean space and there is no ﬁxed input size, the node representation is transformed into a spectral domain using
the graph Fourier transform, and the convolution operation is replaced with a simple multiplication.
    The idea is to produce a node v’s representation by combining its own x𝑣 and neighbors’ x𝑢 characteristics, where u 𝜖 N is the
neighbors of N(v). ConvGNNs stack many graph convolutional layers to extract high-level node representations. More complicated
GNN models rely on ConvGNNs for their construction; such as spectral-based, spatially based message passing neural networks, graph
attention network, and graph isomorphism network (GIN) [112,113].

                                                                                  8
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                    Heliyon 9 (2023) e17575




Fig. 4. Graph Neural Networks in Generation Mode. Initialization is performed to add the ﬁrst atom to the empty graph G0 . A graph transition (append, connect, or
terminate) is sampled and performed on the intermediate molecule structure at each step [20].




Fig. 5. The variational auto-encoder (VAE) for de novo design of molecules with desired properties [89]. The neural network converts the discrete input molecule into
a Gaussian distribution. The latent variables are reparametrized against the mean and variance. The decoder generates a new molecule from the sampled latent space.


4.3.2. Attention-based graph convolution neural networks
    Attention networks have become a gold standard when dealing with time series or sequential data. Attention mechanisms allow
the network to cope with variable-sized inputs by focusing on the most relevant elements of the information to make decisions.
Self-attention [114] or intra-attention is the term used when an attention mechanism is utilized to calculate a representation of
a single sequence or a node. In graph attention networks (GAT) [113], the GAT layer extends the GCN layer’s basic aggregation
function by using attention coeﬃcients to assign varying importance to each edge. In this way, the costly matrix inversion operations
are avoided allowing deeper training of the neural networks. GAT mechanisms can be used to identify drug binding sites in a
protein-drug complex, highly communicating atoms in a large protein system, and atoms (nodes) involved in predictions of binding
aﬃnity [38].

5. Deep learning models for molecule generation

   Graph neural networks (GNNs) can also be used for molecule generation in drug discovery. GNN-based models can generate new
molecules with desirable properties by learning the relationships between the atoms and molecular fragments in a given dataset. In
MolMP [32], graph creation is modeled as a Markov Decision Process [115] problem, where the action to develop the graph, append,
connect or terminate, is only dependent on its current state, with a neural network controlling the sampling process, as shown in
Fig. 4. MolMP outperformed SMILES-based molecule creation on a number of diﬀerent evaluation indicators.

5.1. Generative models

   Deep molecular generative models allow rapid exploration of a large chemical space [116] including novel structures generated
by merging parts of existing compounds. By utilizing genetic algorithms or particle swarm optimization. Generative Adversarial
Networks (GAN) [117] can generate synthetic compounds, or molecules, with a desired property and learn the probability distri-
bution of the training data and generate new chemical structures by sampling from the learned probability distribution. Chemical
ﬁngerprints, SMILES, molecular graphs, three-dimensional structures, and other molecular representations can be used in generative
models. However, assessing the uniqueness, and eventually, the relevance, of the molecules produced by generative models remains
an open issue. An Editorial provides guidelines [118] about the assessment of the molecules produced by generative models.

5.2. Variational auto-encoder

    Variational Auto-Encoders (VAEs) were used in [119] to generate novel chemical structures, that were mapped by unsupervised
learning into the ZINC database [67] (Fig. 5). The model consists of an encoder, a decoder, and a predictor. VAE converts a discrete

                                                                                 9
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                             Heliyon 9 (2023) e17575


molecular structure into a real-valued continuous vector and the decoder converts it back to a discrete structure. The generation
of new chemical structures with desired properties can be realized by searching the continuous latent space by any optimization
method. The property value is applied to VAE’s latent space, which can be used to sample molecules in the direction of the desired
property value.

5.3. Reinforcement learning

    It is diﬃcult to control the properties of generated molecules using continuous data-driven representation [89]. For example,
in generative adversarial networks, generating a molecule with the desired set of physio-chemical properties from a large physio-
chemical search space is challenging and time-consuming [120]. Reinforcement learning (RL) is a type of machine learning algorithm
that has been applied to molecule generation in drug discovery. RL, a machine learning paradigm, which is used to make dynamic
decisions, can be used to design chemical compounds with optimal values such as solubility, pharmacokinetic properties, or bioac-
tivity [121]. It entails analyzing potential actions and estimating the statistical relationship between those actions and their potential
consequences, then determining a policy that aims to get the best feasible result. Deep reinforcement learning attempts to ﬁnd the
optimal set of actions from the theoretically inﬁnite action space. This property of the algorithm can be exploited for exploring the
inﬁnite chemical search space, by avoiding brute-force computing to examine every possible solution. ReLeaSE [122], an RL model
for structural evolution, integrates two deep neural networks—generative and predictive. Both networks are trained individually but
used together to produce innovative targeted chemical libraries, based on deep RL techniques.

6. Structure-based drug design

    The completion of the human genome project [14] resulted in the explosion of genomic, proteomic, and structural data. Excellent
drug targets are being identiﬁed at a faster rate and low cost due to advances in bioinformatics and data analytics methods [123].
Computational structure-based drug design takes advantage of the accumulation of biological data, such as structures of proteins
(Protein Data Bank) and drug databanks (DrugBank). The knowledge about the potential drug target’s structure is extremely
valuable, not only for lead discovery and optimization but also in the later stages of drug development, when issues like toxicity,
drug resistance, or bio-availability may arise. If experimental structures are not available for a bio-molecule or complex, molecular
modeling softwares [124] can be used to predict the structures and their quality can be assessed using computational tools [125].
In this Section, we discuss various methods for structure-based drug design; such as Molecular Dynamics (MD) simulation of the
drug-target pair, molecular docking for predicting the orientation, and computational geometry of the drug binding site.

6.1. Computational modeling

    Although Protein Data Bank (PDB) [75] and DrugBank [66] provide high-quality resources for a large number of protein struc-
tures and drug complexes, structural information for a particular drug-target complex may not be available, especially for mutant
structures and drug-mutant complexes. In such cases, computational modeling can be used to predict the mutant structures. Rosetta-
Commons [124] models protein structures and macromolecular complexes. Other computational and statistical methods ([126,127])
are available to further assess the quality of the predicted models.

6.2. Molecular docking

    Molecular docking [128] is used to predict the relative orientations of molecules when they form a complex and allows the
estimation of their binding aﬃnity. Several open-source molecular docking software packages, such as Auto-Dock, Flex-Aid, and
rDock, are available [129].
    Proteins are mobile objects and their ability to make conformational changes inﬂuences the protein-drug interactions that molec-
ular docking aims to capture. Molecular dynamics simulations can be used to predict the time-dependent behavior (motion) of
protein-drug complexes.

6.3. Molecular dynamics simulation

    Molecular Dynamics (MD) [130] simulates the movement of molecules such as DNA, proteins, and drug-target complexes. It can
be used to identify the free energy landscape and physiological conformations of proteins and complexes, which may even not be
accessible through experimental techniques, and so provide insights into the bio-activity of structures and protein-drug complexes.
In an MD simulation, the trajectories of all atoms, based on their positions, velocities, and accelerations are obtained using Newton’s
second law of motion. MD simulations are computationally expensive and require eﬀective computational resources, such as parallel
computing.
    MD simulation packages, such as Amber, Gromacs, and Charmm [131], provide functions to analyze, visualize and predict the
properties of proteins, drugs, and complexes. Table 4 provides a list of computational tools for MD simulation packages.
    Fig. 6 shows a pipeline for performing MD simulations. Starting from the template structure, the structure is solvated by a water
box, and a molecular force ﬁeld is selected. The system is neutralized, energy minimized, heated, and equilibrated before a production
run is performed, usually over several nanoseconds.

                                                                   10
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                   Heliyon 9 (2023) e17575


Table 4
List of software for MD simulation, Modeling, Docking, Visualization and analysis of Molecules.

  Reference             Description                         Pros                           Cons                              Source code

  AMBER [144]           A package for MD simulation         High Performance MD, Com-      License required for parallel     https://ambermd.org/
                                                            prehensive trajectory analy-   CPU or GPU computation
                                                            sis tools
  ACEMD [145]           An accelerated platform for         Super computer level perfor-   License required for ful func-    https://www.acellera.com/
                        faster and longer biomolecular      mance                          tionality
                        simulations
  AutoDock              A program for molecular dock-       Receptor ﬂexibility, blind     Diﬃcult to dock small pep-        https://vina.scripps.edu/
  Vina [146]            ing and screening                   docking                        tides
  DeePMD [147]          A deep learning package for MD      Optimized code, interfaced     Model compression issues          https://github.com/
                        simulation and energy represen-     with Tensorﬂow                                                   deepmodeling/deepmd-kit/
                        tation
  RBio3D [148]          R package for the analysis of MD    Tools for protein-networks,    -                                 http://thegrantlab.org/bio3d/
                        trajectories                        conformations
  Pymol [149]           An interactive platform for visu-   Homology Modeling, Dock-       License required for full fea-    https://pymol.org/2/
                        alization of molecules              ing, Virtual Screening         tures
  Rosetta               A tool for predicting the mutant    Protein modeling and folding   Preference for aromatics, Pref-   https://www.rosettacommons.org/
  Commons [124]         structure                                                          erence for hydrogen bonding




Fig. 6. A pipeline for a molecular dynamics simulation. The MD simulation pipeline can be divided into three steps, (i) System preparation, including solvation and
topology and coordinate ﬁle generation (ii) System simulation for the desired time scale (iii) System or trajectory analysis using analytical methods.


   Root mean square deviation is commonly used to analyze the ﬂuctuation between diﬀerent ‘snapshots’ or time points in the
MD trajectory [132]. Binding free energy can be used to estimate the strength of binding between a drug and target over time
and principal component analysis can be used to analyze the dominant motions [133]. Network theory can be applied to extract
diﬀerent conformational communities [134]. The stability of a structure can be analyzed using correlation [135] and hydrogen bond
analysis [136]. The impact of mutations on drug binding aﬃnity can be estimated using time series or geometrical properties of the
complex [137]. Machine learning-based models can be used to predict the drug response based on features extracted from the MD
simulation [138].

6.3.1. Machine learning-based MD simulation models for drug discovery applications
    Molecular dynamics simulation calculations can be sped up using machine learning techniques. To accelerate the simulation
towards more energetically advantageous states, for instance, machine learning models can be trained to predict the potential energy
of a given conﬁguration of atoms. This strategy is referred to as “machine learning force ﬁeld” or “machine learning potential [139]”.

                                                                                11
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                              Heliyon 9 (2023) e17575




Fig. 7. Molecular docking and molecular dynamics simulations can investigate the eﬃcacy of a protein-ligand system, using binding free energy and geometrical
properties.


   As mentioned above, machine learning is currently taking on a more and more crucial role in Structure-based drug discovery.
Researchers can now understand the binding mode, aﬃnity, and evolution of atomic systems by using appropriate models and
algorithms that allow the chosen model to “learn” the patterns present in the input data. This is especially true of advances made in
the use of DL-based MD computational methods [140].

6.4. Modeling the binding pocket of a protein-drug complex

    The energy released due to bond formation and protein-ligand interactions is known as the free energy of binding and it can be
used to estimate the binding aﬃnity and predict responses to a drug. The MD trajectory and the (MMGBSA) [141] tool in Amber can
be used to calculate the free energy of binding. The energetic contribution of individual residues is used to infer the binding mode of
a ligand and protein.
    Geometrical features such as the drug binding site position, the number of interacting atoms at the interface of a protein and a
drug, and the shape of interacting atoms can be used to evaluate the eﬃcacy of a drug. A drug binding site on a protein will often be
a cavity or pocket and so have a concave shape and a greater potential contact surface area and so have a higher molecule aﬃnity
than surface protrusions that have a convex shape. The geometry of the complex can be modeled by the Alpha shape [142], which is
a linear approximation method that uses geometrical data to reconstruct a target object’s surface properties. Alpha shape modeling
and Delaunay triangulation methods are used to predict protein-ligand and protein-protein interactions and protein structure [143].
A list of software for molecular dynamics simulation, molecular docking and visualization is given in Table 4.
    A framework for structure-based docking and drug response analysis is shown in Fig. 7. A target structure from the PDB or other
drug databanks or modeling can be used to perform docking followed by MD simulation to investigate the conformations, stability,
and binding free energy. Modern geometrical deep learning methods [150] can be used to learn geometry for protein-drug complexes.
Drug or drug-dose response curves show the response of an organism or system as a function of exposure to a drug over time, the
commonly used parameter is IC50 which measures the potency of a substance to inhibit a speciﬁc biological or biochemical function.
The IC50 values are determined by expensive biological experiments and are prone to errors [151]. Deep learning-based methods can
be used for the prediction of IC50 values [151].

6.5. Limitations in current structure-based drug design and a way forward

    Time-limitations, inaccuracies in force-ﬁelds, quantum eﬀects [17], model interpretation, data collection, and privacy issues [11]
aﬀect the ability of MD simulations and molecular docking to provide meaningful information. Biological properties such as protein
folding, ligand binding, and release may occur over larger time scales than can be simulated. Selecting (and designing) a correct
force ﬁeld remains a signiﬁcant challenge and the ability of the force ﬁeld to mimic reality aﬀects the accuracy of an MD simulation.

                                                                             12
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                             Heliyon 9 (2023) e17575




                                               Fig. 8. Statistics of AI start-ups for drug discovery.



    Classical MD simulations are incapable of simulating the chemical reaction of a drug substrate as well as the binding of covalently
bonded ligands. Electronic polarization and the quantum eﬀect are diﬃcult to deﬁne in MD simulations.
    To model the chemical reactions of a drug substrate, reactive force ﬁelds are being developed. Electronic polarization can be
modeled by quantum mechanic MD (QM-MD), which is computationally expensive and limited to a small number of atoms. The high
arithmetic and inherent parallelism of graphical processing units (GPUs) can be used to run longer MD simulations.
    Overall, the use of machine learning in molecular dynamics simulations has the potential to signiﬁcantly speed up the discovery
of new substances and molecules with desirable properties, such as enhanced catalytic activity or improved drug binding.

7. AI-based pharmaceutical start-up companies

    According to Emersion Insights research, AI start-ups in drug development raised about 2.1 billion USD in the ﬁrst half of 2021
[152]. AI is already been used by big biopharmaceutical companies at various stages of drug discovery. For example, Pﬁzer is
using IBM Watson, a machine learning-based system to search for immuno-oncology drugs. Roche Gentech is using GNS healthcare
from Cambridge, Novartis is using Microsoft for research on cell and image segmentation, and Astrazenecca is associated with
BenovalentAI to develop and commercialize Jenssen’s novel clinical stage candidates [153].
    Companies like Google, DeepMind, Insilico Medicine, Deep Genomics, Healx etc., are also making huge investments in AI-based
drug discovery applications. In this Section, we discuss recent developments and prominent AI-based companies for drug develop-
ment.
    USA is the pioneer and the dominant participant in AI implementation and hosting more than half of the world’s AI companies
for drug discovery businesses. A huge increase in the number of investors in the USA and the European Union has been observed
in recent years. As a result, these areas, along with the United Kingdom, are the leaders in terms of the number of investors in
AI-based drug discovery applications. Novartis is a major player in the pharmaceutical AI race in the United Kingdom and the
European Union. BenevolentAI and AstraZeneca, two UK-based companies, are working together on a novel AI-generated chronic
kidney disease target. Recently, China is also focusing on investment in AI for drug discovery and it has vowed to invest US $5 billion
in AI. Tianjin, one of China’s largest cities, will invest US $16 billion in its AI business, while Beijing will create a $2.12 billion AI
development project. By 2030, China envisions becoming the leader in AI-based drug discovery start-ups.
    As shown in Fig. 8, the USA is the leading country with 55.10% companies, followed by Europe and the UK with 19.90%
and 9.95% proportion in the adoption of AI-based solutions for drug discovery. Meanwhile, Asia currently has the fourth-lowest
proportion in the adoption of AI-empowered drug discovery start-ups [154].
    USA also leads the AI race in terms of Contract Research Organizations (CRO), with 50% of CROs situated in the United States
followed by Europe which has 25% CROs. Meanwhile, Asia also has 10% CRO interested in AI-oriented drug discovery. According to
the number of IT companies using AI in healthcare and drug research, the United States leads all the countries. However, in terms of
the number of chemical corporations, Asia has the second highest number, with the EU in third place. This makes sense in light of the
EU’s recent growth in the chemical sector, which now outnumbers the US and Asian markets for chemical compounds and related
goods. Table 5 provides an overview of some major start-up companies using AI to solve industrial problems in pharmaceutical
research.

                                                                        13
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                  Heliyon 9 (2023) e17575


   Table 5
   Overview of top AI-oriented pharmaceutical and biotechnology Start-ups across the globe with major applications in the drug discovery pipeline.

     Sr. No.     Company              Country     Year     Major Applications                           Revenue/Year      Link

     1           Atomwise             USA         2012     Machine learning based discovery of          17.1M USD         https://www.atomwise.com/
                                                           small molecule oriented medicines
     2           Verge       Ge-      USA         2015     Drug design for neurodegenrative disease     2.78M USD         https://www.vergegenomics.com/
                 nomics
     3           Biovista             USA         1996     Drug re-positioning and de-risking, per-     4M USD            https://www.biovista.com/
                                                           sonalized medicine
     4           Aria Pharma-         USA         2015     Small molecule design                        5M USD            https://ariapharmaceuticals.com/
                 ceuticals
     5           PathAI               USA         2016     Digital pathology analysis for drug devel-   255M USD          https://www.pathai.com/
                                                           opment
     6           Recursion            USA         2013     Clinical stage drug development              2.5M USD          https://www.recursion.com/
                 Pharmaceuti-
                 cals
     7           Valohealth           USA         2007     An integrated system for end-to-end drug     19.4M USD         https://www.valohealth.com//
                                                           development
     8           Catalia Health       USA         2014     AI-based platform for remote heath care      5.9M USD          http://www.cataliahealth.com/
                                                           management
     9           Verantos             USA                  A real world evidence (RWE) company                            https://verantos.com/
                                                           for clinical, regulatory and reimburse-
                                                           ment claims.
     10          Insitro              USA         2018     Predictive models for drug development       20.6M USD         https://insitro.com/
     11          Trials.ai            USA         2016     Intelligent AI clinical design               1.2M USD          https://www.trials.ai/about-us/
     12          ReviveMed            USA         2016     AI-driven drug design for metabolomic        0.26M USD         https://www.revivemed.io/
                                                           diseases
     13          OneThree             USA         2018     AI-driven drug discovery platform with       3.5M USD          https://onethree.bio/
                 Biotech                                   multiple clinical validations
     14          BERG Health          USA         2009     Clinical-stage AI-driven biotechnology       17.9M USD         https://www.berghealth.com/
                                                           company
     15          BenevolentAI         UK          2013     Explore inter-connected disease network      45.4M USD         https://www.benevolent.com/
                                                           using data to design eﬀective treatment
                                                           strategies and drug development.
     16          Nuleome Ther-        UK          2019     Decoding dark matter of human genome         6.3M USD          https://nucleome.com/
                 apeutics                                  for new ways of disease treatment
     17          BioSymetrics         Canada      2015     Phenomics-driven approach for drug dis-      2.6M USD          https://www.biosymetrics.com/
                                                           covery
     18          Deep        Ge-      Canada      2014     AI-based platform for complexities in        9.5M USD          https://www.deepgenomics.com/
                 nomics                                    RNA biology for drug development
     19          Insilico             Hong Kong   2014     AI-assisted identiﬁcation of drugs           10.9M USD         https://insilico.com/
                 Medicine
     20          iCarbonX             China       2015     Multi-omics technologies for innovative      5M USD            https://www.icarbonx.com/en/
                                                           biomarkers discovery



8. Challenges, hype, hope, and reality for AI in drug discovery

    In the drug-development arena, we have witnessed the rapid change from single molecule design to high-throughput chemical
library screening within years; now AI-assisted drug development is on the horizon. In this Section, we discuss the progress of AI on
drug discovery applications, challenges in data representation and learning, and discuss the current hype, hope, and reality.

8.1. Challenges

    Many challenges exist for AI in the drug discovery domain, such as data representation, data labeling, disparity among labels,
small sample size, data privacy, ethical concerns, learning paradigms, and model interpretations. For example, a molecule can be
represented in a number of ways, such as SMILES, molecular ﬁngerprints, and molecular graphs. For example, the toxicity of a
compound depends upon the dose and the biological system, and in clinics, it depends upon the clinical information, such as; age,
sex, race, and medical history. In other words, the labels are not entirely captured by the structure or any other representation,
and the disparity in data labels also exists among the practitioners. The behavior of proteins and compounds can rapidly change in
patients, cell lines, and tissues, which may cause a distribution shift. Therefore devising a system, learning the true representation,
and labeling the data are major challenges for the success of AI in the drug discovery domain. Many deep learning systems also suﬀer
from repeatability crisis [155] due to stochastic initialization and optimization of parameters, which can be sensitive to the initial
settings.
    The type of learning paradigms and evaluation metrics are also important since biological datasets are imbalanced, complex,
partially labeled, and not fully understood. Unsupervised or semi-supervised learning can be used to address these challenges and
to generate hypotheses for understanding complex diseases and signaling pathways patterns [156]. We also hypothesize that over-
ﬁtted machine learning models may generate a novel data-driven hypothesis, which can be validated with experimental Biologists.

                                                                                14
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575




               Fig. 9. A typical learning pyramid with critical questions that must be kept in mind while developing AI applications for drug discovery.


Reinforcement Learning (RL) can be applied to navigate through the chemical space, which chooses a set of actions to maximize
the reward function. RL learning paradigm can be used to generate molecules with desired properties and design optimal treatment
strategies. To deal with the imbalanced datasets, we need to obtain data balancing methods, as well as appropriate evaluation
metrics. In Fig. 9, we show a pyramid-based learning approach for designing useful AI applications in the drug discovery domain.
    AI is very successful in computer vision (CV) and Natural Language Processing (NLP). The problems in CV and NLP are well
deﬁned, and the solution is veriﬁable; such as in face recognition systems, we have the true label to train the system. However,
problems related to healthcare are neither well-deﬁned nor veriﬁable, involving safety and security risks, and leading to privacy con-
cerns. In CV or NLP, a large amount of high-quality labeled datasets are available, and the data can be comprehensively represented
in the spatial or temporal domains, relatively easier for a computer program to extract the patterns from the datasets. Whereas,
data representation and data labels remain a big challenge in computational chemistry and computational biology. For example; in
the chemical domain, there are about 3000 known preset descriptors [157], therefore it is very diﬃcult to say which one captures
the most signiﬁcant data, and how to represent the data for a particular descriptor. Some molecular properties are captured by
local features; such as hydrogen bonds or charges, whereas others depend upon external context; ligand binding which is spatially
deﬁned.
    Another challenge is the black-box nature of deep learning models. We can not fully trust the predictions, without knowing
the underlying biological and chemical reasons. We need interpretable and transparent deep learning models and must have a clear
grasp of the accuracy of the model, the dynamics of biology, and the precision of our measurements in order to accurately exploit our
data [158]. Drug discovery problems have been addressed by black-box optimization methods, such as Bayesian optimization, which
ﬁnd the global optimum (minima or maxima) of a function, to ﬁnd small molecules that might optimize a speciﬁc property [159],
or design sequences from initial gene sequences to maximize transcription or translation rates.

8.2. Hype

     Despite all this progress and investment, only a few AI-based drugs are actually in human clinics [160]. Moreover, the cost of
developing a drug is still increasing and there is less adoption of AI tools for clinics at the moment. The pharmaceutical industries
are one of the riskiest industry in the world, due to high failure rates and a long timeline. Many traditional drug design scientists
still think that all AI-enabled drug development is incremental and hype. The de novo design, drug response analysis, molecule
optimization, and screening all are stages but most of the drug candidates fail in the clinical trials, making all of the developments
incremental. We have a very complex biological space, complex chemical space, and complex clinical space, and optimizing all of
them at once is a big challenge.

8.3. Hope

    MIT Technology Review named the discovery of promising drug-like molecules using AI as one of the top ten technology break-
throughs of 2020 [161]. AI tools have been around for a long time and have shown reasonable success. For example, Wellcome
Pharmaceuticals used computational chemistry and modeling to develop the drug Zomig, which is now an approved treatment for
migraines [162]. Deep learning was recently used to discover new antibiotics from a pool of 100 million molecules [153]. Insilico
Medicine developed Generative Tensorial Reinforcement Learning (GENTRL) AI, a system that can discover and successfully test new
compounds in 46 days, making the whole process 15 times faster [163]. The Alliance for AI in Healthcare (AAIH) was founded in
September 2018 by several AI companies. In November 2018, AI researchers at Insilico Medicine, led by the AAIH co-founders [164],
joined forces to create the ImageNet of generative drug discovery, establishing a set of standards for generative models in healthcare.
The success of AlphFold2 is another encouraging example.

                                                                                  15
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                            Heliyon 9 (2023) e17575


    In the recent COVID-19 pandemic, AI was used to re-purpose Baricitinib for COVID-19 patients in the United Kingdom (Clinical
trial: NCT04421027), which was later validated by the World Health Organization (WHO) [165]. AI also helped in optimizing
COVID-19 vaccines [26]. The above precedents of the successful application of AI in the drug discovery process are encouraging and
we hope that it will accelerate the role of AI in the drug discovery process.

8.4. Reality

    AI is most successful in de novo molecule design, which is the ﬁrst stage of the drug discovery pipeline. The next logical step is to
check, whether it binds to a target, and check its binding aﬃnity and other properties. Molecular docking, MD simulation, or deep
learning can be used for such predictions. These are the chemical stages, where we have a good amount of labeled data for in silico
approaches [166]. However, the computer-generated compounds will need to be manually manufactured, evaluated, and optimized
at some time.
    The more diﬃcult thing is, will the compound produce the same eﬀect in vivo? Drugs are chemical compounds, which act
on a biological system, which are much more complex and not yet fully understood. Moreover, the clinical patient information
further complicates the problem. We have a very large chemical space, an even more, complicated biological space, and the clinical
information of patients, which makes it a multi-dimensional diﬃcult learning problem, with fewer data, ground evidence, and
unknown labels in many cases. When it comes to AI in drug discovery, what is currently needed is an integrated approach that
incorporates both ligand–protein activity and target identiﬁcation, as well as the compound’s properties in vivo (pharmacokinetics)
with good ground evidence.
    The groundbreaking AI system AlphaFold2 predicts the protein structure with high speed and accuracy. However, how to translate
this into the in vivo situation is still an open question. AlphaFold2 is trained to predict unbound protein structures, whereas most
medicinal chemistry applications require protein-small molecule complexes. Secondly, the sub-angstrom resolution is frequently
required, which AlphaFold2 cannot provide. Designing protein-based treatments, such as antibodies and peptides, where ultra-high
resolution is not required, could be a more successful route for AlphaFold2 [167].
    There are also many limitations with AI-based methods in the pharmaceutical industry, such as model interpretation, repro-
ducibility, data access, data labeling, privacy, data quality, and computational infrastructure. Data availability and access are two
key components for the success of data science in healthcare. There are also many challenges in statistical learning models. More
good-quality datasets with appropriate labels for particular biological questions with suitable representations are needed. Many cur-
rent data analyses appear to produce very similar results in the end [168], thus, the future of AI in drug discovery is unlikely to lie
in the development of the right analysis method, but rather in asking the right question (and thus modeling the right endpoint) in
the ﬁrst place.
    It is commonly held in the AI community that we need to collect more and more data, and after that, the data analysis methods
can ﬁnd the activities in the cell or bring new insights, however, this may not be true. Data processing, engineering, and building
hypothesis are the key factors in the success of any machine learning algorithm. So, data generated in a hypothesis-free manner will
remain diﬃcult to analyze and identify any useful biological or chemical information. Data generated by the push of technology
rather than the pull of scientiﬁc knowledge need will remain largely useless. Therefore, we need to design algorithms that feed both
mind and the machine to adjust their weights and hypothesis. Human physicians will continue making care decisions and treatment
strategies, AI can only be used to assist in the decision-making process.

8.5. The way forward

    The key to the success of AI in drug discovery is to generate high-quality annotated labeled datasets and learn its representation,
which may be possible by collaborative eﬀorts from multiple disciplines. In computer vision, state-of-the-art deep learning models
are trained on an ImageNet dataset. We need to develop “ImageNet” for molecules and more benchmarks like MoleculeNet [78].
Robust methods where the human mind can teach the model to optimize so that models generate useful insights that could allow
humans to think in new directions are desirable. We need to bring better prospects into clinics, enhance target validation, increase
patient recruitment, and improve clinical trial design, as shown in Fig. 10.
    Our current AI approach mainly focuses on the manifestations of diseases, rather than the actual causes. Understanding the causal
pathway of diseases, through which genetic predisposition may manifest, may enable us to manipulate the disease, as well as reverse
the course of the disease. This is a potential venue for causal machine learning. Causal inference [169] can also be used in making
treatment decisions and the evolution of patient health.
    We also need to cultivate a ‘culture’ among stakeholders, so that they are willing to use computational models and utilize
the results. Research and collaboration between industry, academia, and other stakeholders, and the training of professionals to
understand both medicine and computer science are needed to fully utilize the potential of data science in the healthcare industry.
As an African proverb, “if you want to go fast go alone, and if you want to go far go together”.
    More workshops on AI for drug discovery, or computational biology at top AI conferences, like NeuralIPS and ICML should
be organized, or perhaps new degree programs for AI in drug discovery are needed in the long-term vision. In 2019, As-
traZeneca partnered with Dialog for Reverse Engineering Assessments and Methods (DREAM) to launch a drug-combination
challenge on a dataset of 11,576 experiments from 910 combinations across 85 molecularly characterized cancer cell lines. The
DREAM Challenges are group competitions that focus on model repeatability and methodological transparency on signiﬁcant
biomedical problems to the scientiﬁc community and evaluating participants’ forecasts in a statistically rigorous and objective

                                                                   16
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575




Fig. 10. Learning from various data sources can aid drug design, clinical decision support, and public health policy. The collaborative intelligence resulting from the
merger of “mind and machine” is expected to improve decision-making in healthcare.



manner. More Competitions like DREAM challenge (http://dreamchallenges.org/) and data analysis competition (CAMDA) [170]
and networks (AI3SD) [171], and initiatives like Therapeutics Data Commons [25] are needed to connect experts from dif-
ferent disciplines. More user-friendly machine learning methods, such as AutoML, ClinicalAI and explainable AI (XAI), are
needed to enhance the conﬁdence of chemists and doctors for the utilization of machine learning models in daily clinic prac-
tice.

9. Conclusion

    AI-based methods are being adopted in the health care industry where low-cost, intelligent, and ﬂexible methods are aﬀecting
areas such as drug design, support for clinical decision making, diagnosis, prevention, and making clinical recommendations [172].
AI applications were previously thought to be inferior to experimental high-throughput screening, combinatorial chemistry, and other
technical drivers. It was diﬃcult to create new chemical entities using computer programs, with desired features from the ground up,
potentially even better than a human expert [41]. The long and costly process of drug design can be accelerated by employing data
science methods for target identiﬁcation, De novo molecular design, drug repurposing, retrosynthesis and prediction of reactivity and
bio-activity, FDA approval, and post-market analysis. AI has been implemented by some pharmaceutical organizations, with revenue
from AI-based solutions in the pharmaceutical sector estimated to reach US $2.199 billion by 2022 [173].
    Deep neural networks (DNNs) can be used to boost prediction power when inferring the properties of small molecules [11],
and one-shot learning [174] can be used if a large amount of experimental data is not available. Understanding technical and
human errors, labeling constraints, and biological variability associated with the underlying data is crucial to create useful predictive
models. It is diﬃcult to represent the experimental data in numerical or computer-assisted form. AI is now being utilized to create
representations of trials that allow for data categorization and, ultimately, the development of predictive models [175].
    Great things happen in minds and are never done alone, AI is delivering only a platform to execute the plans. We need to develop
novel hypotheses for drug discovery by employing the knowledge from diﬀerent domain experts. After that, we can design a data
analysis algorithm, and then we can learn from the data to modulate the hypothesis or modify the algorithms. In short, both mind
and machine need to work in synergy. We hope that the use of machine learning, especially deep learning, will increase in the future
and help us understand complex biological systems, generate particles with the desired properties, and lead to semi-automated smart
healthcare systems. We also expect that AI would be a valuable tool in understanding human biology, a catalyst in combating human
diseases and will accelerate drug design. In terms of drug discovery, quality, and safety are more important than speed and cost,
devising an AI system that can meet this multi-objective optimization in a multi-dimensional complex space is a huge challenge,
which needs collaborative eﬀorts from multiple disciplines in academia and industry.

                                                                                  17
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                        Heliyon 9 (2023) e17575


Funding statement

    The open access publication of this article was funded by the Qatar National Library (QNL), Qatar.

CRediT authorship contribution statement

   Conceived and designed: RQ, TA. Initial draft: RQ, TA. Analyzed and interpreted the data: All authors. Wrote the paper: All
authors.

Declaration of competing interest

    None declared.

Acknowledgements

   This work is supported by Hong Kong Innovation and Technology Commission (InnoHK Project CIMDA), Hong Kong Research
Grants Council (Project 11204821), College of Science and Engineering, Hamad Bin Khalifa University, Doha, Qatar, and Qatar
National Research Fund (QNRF) Grant TDF 03-1206-210011 and RRC02-0805-210019 to Tanvir Alam.

References

  [1] W.H. Organization, New perspectives on global health spending for universal health coverage, Tech. Rep., World Health Organization, 2017.
  [2] O.J. Wouters, M. McKee, J. Luyten, Estimated research and development investment needed to bring a new medicine to market, 2009-2018, JAMA 323 (9)
      (2020) 844–853.
  [3] I. Khanna, Drug discovery in pharmaceutical industry: productivity challenges and trends, Drug Discov. Today 17 (19–20) (2012) 1088–1102.
  [4] A. Lin, C.J. Giuliano, A. Palladino, K.M. John, C. Abramowicz, M.L. Yuan, E.L. Sausville, D.A. Lukow, L. Liu, A.R. Chait, et al., Oﬀ-target toxicity is a common
      mechanism of action of cancer drugs undergoing clinical trials, Sci. Transl. Med. 11 (509) (2019) eaaw8412.
  [5] D.H. Freedman, et al., Hunting for new drugs with ai, Nature 576 (7787) (2019) S49–S53.
  [6] T. Davenport, R. Kalakota, The potential for artiﬁcial intelligence in healthcare, Future Healthc. J. 6 (2) (2019) 94.
  [7] K.-H. Yu, A.L. Beam, I.S. Kohane, Artiﬁcial intelligence in healthcare, Nat. Biomed. Eng. 2 (10) (2018) 719–731.
  [8] M. Pandey, M. Fernandez, F. Gentile, O. Isayev, A. Tropsha, A.C. Stern, A. Cherkasov, The transformational role of gpu computing and deep learning in drug
      discovery, Nat. Mach. Intell. 4 (3) (2022) 211–221.
  [9] D. Sierra-Sosa, B. Garcia-Zapirain, C. Castillo, I. Oleagordia, R. Nuño-Solinis, M. Urtaran-Laresgoiti, A. Elmaghraby, Scalable healthcare assessment for diabetic
      patients using deep learning on multiple gpus, IEEE Trans. Ind. Inform. 15 (10) (2019) 5682–5689.
 [10] J. Powles, H. Hodson, Google deepmind and healthcare in an age of algorithms, Health Technol. 7 (4) (2017) 351–367.
 [11] H. Chen, O. Engkvist, Y. Wang, M. Olivecrona, T. Blaschke, The rise of deep learning in drug discovery, Drug Discov. Today 23 (6) (2018) 1241–1250.
 [12] J. Vamathevan, D. Clark, P. Czodrowski, I. Dunham, E. Ferran, G. Lee, B. Li, A. Madabhushi, P. Shah, M. Spitzer, et al., Applications of machine learning in
      drug discovery and development, Nat. Rev. Drug Discov. 18 (6) (2019) 463–477.
 [13] S. Zhang, S.M.H. Bamakan, Q. Qu, S. Li, Learning for personalized medicine: a comprehensive review from a deep learning perspective, IEEE Rev. Biomed. Eng.
      12 (2018) 194–208.
 [14] R.A. Gibbs, The human genome project changed everything, Nat. Rev. Genet. 21 (10) (2020) 575–576.
 [15] B. Sanchez-Lengeling, A. Aspuru-Guzik, Inverse molecular design using machine learning: generative models for matter engineering, Science 361 (6400) (2018)
      360–365.
 [16] M. Singh, D. Sharma, M. Garg, A. Kumar, A. Baliyan, R. Rani, V. Kumar, Current understanding of biological interactions and processing of dna origami
      nanostructures: role of machine learning and implications in drug delivery, Biotechnol. Adv. (2022) 108052.
 [17] A. Ganesan, M.L. Coote, K. Barakat, Molecular dynamics-driven drug discovery: leaping forward with conﬁdence, Drug Discov. Today 22 (2) (2017) 249–269.
 [18] T. Gaudelet, B. Day, A.R. Jamasb, J. Soman, C. Regep, G. Liu, J.B. Hayter, R. Vickers, C. Roberts, J. Tang, et al., Utilizing graph machine learning within drug
      discovery and development, Brief. Bioinform. 22 (6) (2021) bbab159.
 [19] J. Waring, C. Lindvall, R. Umeton, Automated machine learning: review of the state-of-the-art and opportunities for healthcare, Artif. Intell. Med. 104 (2020)
      101822.
 [20] J. Deng, Z. Yang, I. Ojima, D. Samaras, F. Wang, Artiﬁcial intelligence in drug discovery: applications and techniques, Brief. Bioinform. 23 (1) (2022) bbab430.
 [21] S. Dara, S. Dhamercherla, S.S. Jadav, C. Babu, M.J. Ahsan, Machine learning in drug discovery: a review, Artif. Intell. Rev. (2021) 1–53.
 [22] C. Shen, J. Ding, Z. Wang, D. Cao, X. Ding, T. Hou, From machine learning to deep learning: advances in scoring functions for protein–ligand docking, Wiley
      Interdiscip. Rev. Comput. Mol. Sci. 10 (1) (2020) e1429.
 [23] H. Li, K.-H. Sze, G. Lu, P.J. Ballester, Machine-learning scoring functions for structure-based virtual screening, Wiley Interdiscip. Rev. Comput. Mol. Sci. 11 (1)
      (2021) e1478.
 [24] K. Huang, T. Fu, L.M. Glass, M. Zitnik, C. Xiao, J. Sun, Deeppurpose: a deep learning library for drug–target interaction prediction, Bioinformatics 36 (22–23)
      (2020) 5545–5547.
 [25] K. Huang, T. Fu, W. Gao, Y. Zhao, Y. Roohani, J. Leskovec, C.W. Coley, C. Xiao, J. Sun, M. Zitnik, Therapeutics data commons: machine learning datasets and
      tasks for therapeutics, arXiv e-prints, 2021.
 [26] Z. Zhu, C. Shi, Z. Zhang, S. Liu, M. Xu, X. Yuan, Y. Zhang, J. Chen, H. Cai, J. Lu, et al., Torchdrug: a powerful and ﬂexible machine learning platform for drug
      discovery, preprint, arXiv:2202.08320, 2022.
 [27] S. Kim, P.A. Thiessen, E.E. Bolton, J. Chen, G. Fu, A. Gindulyte, L. Han, J. He, S. He, B.A. Shoemaker, et al., Pubchem substance and compound databases,
      Nucleic Acids Res. 44 (D1) (2016) D1202–D1213.
 [28] U. Consortium, Uniprot: a hub for protein information, Nucleic Acids Res. 43 (D1) (2015) D204–D212.
 [29] D. Mendez, A. Gaulton, A.P. Bento, J. Chambers, M. De Veij, E. Félix, M.P. Magariños, J.F. Mosquera, P. Mutowo, M. Nowotka, et al., Chembl: towards direct
      deposition of bioassay data, Nucleic Acids Res. 47 (D1) (2019) D930–D940.
 [30] A. Kadurin, S. Nikolenko, K. Khrabrov, A. Aliper, A. Zhavoronkov, drugan: an advanced generative adversarial autoencoder model for de novo generation of
      new molecules with desired molecular properties in silico, Mol. Pharm. 14 (9) (2017) 3098–3104.


                                                                                  18
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575


 [31] Y. Khemchandani, S. O’Hagan, S. Samanta, N. Swainston, T.J. Roberts, D. Bollegala, D.B. Kell, Deepgraphmolgen, a multi-objective, computational strategy for
      generating molecules with desirable properties: a graph convolution and reinforcement learning approach, J. Cheminform. 12 (1) (2020) 1–17.
 [32] Y. Li, L. Zhang, Z. Liu, Multi-objective de novo drug design with conditional graph generative model, J. Cheminform. 10 (1) (2018) 1–24.
 [33] P. Moingeon, M. Kuenemann, M. Guedj, Artiﬁcial intelligence-enhanced drug design and development: toward a computational precision medicine, Drug
      Discov. Today (2021).
 [34] S.A. Basit, R. Qureshi, S. Musleh, R. Guler, M.S. Rahman, K.H. Biswas, T. Alam, COVID-19base v3: update of the knowledgebase for drugs and biomedical
      entities linked to Covid-19, Front. Public Health 11 (2023) 579.
 [35] J. Jumper, R. Evans, A. Pritzel, T. Green, M. Figurnov, O. Ronneberger, K. Tunyasuvunakool, R. Bates, A. Žídek, A. Potapenko, et al., Highly accurate protein
      structure prediction with alphafold, Nature 596 (7873) (2021) 583–589.
 [36] J. Moult, K. Fidelis, A. Kryshtafovych, T. Schwede, A. Tramontano, Critical assessment of methods of protein structure prediction (casp)—round x, Proteins,
      Struct. Funct. Bioinform. 82 (2014) 1–6.
 [37] T. Baltrušaitis, C. Ahuja, L.-P. Morency, Multimodal machine learning: a survey and taxonomy, IEEE Trans. Pattern Anal. Mach. Intell. 41 (2) (2018) 423–443.
 [38] M. Karimi, D. Wu, Z. Wang, Y. Shen, Deepaﬃnity: interpretable deep learning of compound–protein aﬃnity through uniﬁed recurrent and convolutional neural
      networks, Bioinformatics 35 (18) (2019) 3329–3338.
 [39] C. Angermueller, T. Pärnamaa, L. Parts, O. Stegle, Deep learning for computational biology, Mol. Syst. Biol. 12 (7) (2016) 878.
 [40] G.D. Geromichalos, C.E. Aliﬁeris, E.G. Geromichalou, D.T. Trafalis, Overview on the current status of virtual high-throughput screening and combinatorial
      chemistry approaches in multi-target anticancer drug discovery; part I, J. Buon. 21 (4) (2016) 764–779.
 [41] G. Schneider, An insight into artiﬁcial intelligence in drug discovery: an interview with professor gisbert Schneider, Expert Opin. Drug Discov. 16 (9) (2021)
      933–935.
 [42] Y. Wang, J.M.L. Ribeiro, P. Tiwary, Machine learning approaches for analyzing and enhancing molecular dynamics simulations, Curr. Opin. Struct. Biol. 61
      (2020) 139–145.
 [43] Y. Zheng, Y. Ma, J. Zhang, X. Xie, Covid-19 and the cardiovascular system, nature reviews cardiology, 2020.
 [44] J. Jeon, S. Nim, J. Teyra, A. Datti, J.L. Wrana, S.S. Sidhu, J. Moﬀat, P.M. Kim, A systematic approach to identify novel cancer drug targets using machine
      learning, inhibitor design and high-throughput screening, Gen. Med. 6 (7) (2014) 1–18.
 [45] I. Lee, J. Keum, H. Nam, Deepconv-dti: prediction of drug-target interactions via deep learning with convolution on protein sequences, PLoS Comput. Biol.
      15 (6) (2019) e1007129.
 [46] T. Katsila, G.A. Spyroulias, G.P. Patrinos, M.-T. Matsoukas, Computational approaches in target identiﬁcation and drug discovery, Comput. Struct. Biotechnol.
      J. 14 (2016) 177–184.
 [47] C.A. Nicolaou, N. Brown, Multi-objective optimization methods in drug design, Drug Discovery Today. Technologies 10 (3) (2013) e427–e435.
 [48] G. Sliwoski, S. Kothiwale, J. Meiler, E.W. Lowe, Computational methods in drug discovery, Pharmacol. Rev. 66 (1) (2014) 334–395.
 [49] T.M. Bakheet, A.J. Doig, Properties and identiﬁcation of human protein drug targets, Bioinformatics 25 (4) (2009) 451–457.
 [50] B.-M. Lv, Y. Quan, H.-Y. Zhang, Causal inference in microbiome medicine: principles and applications, Trends Microbiol. 29 (8) (2021) 736–746.
 [51] P.R. Costa, M.L. Acencio, N. Lemke, A machine learning approach for genome-wide prediction of morbid and druggable human genes based on systems-level
      data, in: BMC Genomics, vol. 11, Springer, 2010, pp. 1–15.
 [52] J.Y. Khan, M.T.I. Khondaker, I.T. Hoque, H.R. Al-Absi, M.S. Rahman, R. Guler, T. Alam, M.S. Rahman, Toward preparing a knowledge base to explore potential
      drugs and biomedical entities related to Covid-19: automated computational approach, JMIR Med. Inform. 8 (11) (2020) e21648.
 [53] À. Bravo, J. Piñero, N. Queralt-Rosinach, M. Rautschka, L.I. Furlong, Extraction of relations between genes and diseases from text and large-scale data analysis:
      implications for translational research, BMC Bioinform. 16 (1) (2015) 1–17.
 [54] M. Song, M. Kim, K. Kang, Y.H. Kim, S. Jeon, Application of public knowledge discovery tool (pkde4j) to represent biomedical scientiﬁc knowledge, Front. Res.
      Metr. Anal. 3 (2018) 7.
 [55] T. Alam, S. Schmeier, Deep learning in biomedical text mining: contributions and challenges, in: Multiple Perspectives on Artiﬁcial Intelligence in Healthcare,
      Springer, 2021, pp. 169–184.
 [56] D. Reker, T. Rodrigues, P. Schneider, G. Schneider, Identifying the macromolecular targets of de novo-designed chemical entities through self-organizing map
      consensus, Proc. Natl. Acad. Sci. 111 (11) (2014) 4067–4072.
 [57] Ó. Álvarez-Machancoses, J.L. Fernández-Martínez, Using artiﬁcial intelligence methods to speed up drug discovery, Expert Opin. Drug Discov. 14 (8) (2019)
      769–777.
 [58] Q. Zang, K. Mansouri, A.J. Williams, R.S. Judson, D.G. Allen, W.M. Casey, N.C. Kleinstreuer, In silico prediction of physicochemical properties of environmental
      chemicals using molecular ﬁngerprints and machine learning, J. Chem. Inf. Model. 57 (1) (2017) 36–49.
 [59] K. Sachdev, M.K. Gupta, A comprehensive review of feature based methods for drug target interaction prediction, J. Biomed. Inform. 93 (2019) 103159.
 [60] M. Woo, An ai boost for clinical trials, Nature 573 (7775) (2019) S100.
 [61] S. Harrer, P. Shah, B. Antony, J. Hu, Artiﬁcial intelligence for clinical trial design, Trends Pharmacol. Sci. 40 (8) (2019) 577–591.
 [62] Y. Shi, P. Ren, Y. Zhang, X. Gong, M. Hu, H. Liang, Information extraction from fda drug labeling to enhance product-speciﬁc guidance assessment using natural
      language processing, Front. Res. Metr. Anal. 6 (2021).
 [63] S. Garg, Drug recommendation system based on sentiment analysis of drug reviews using machine learning, in: 2021 11th International Conference on Cloud
      Computing, Data Science & Engineering (Conﬂuence), IEEE, 2021, pp. 175–181.
 [64] N. Khalil Zadeh, M.M. Sepehri, H. Farvaresh, Intelligent sales prediction for pharmaceutical distribution companies: a data mining based approach, Math.
      Probl. Eng. 2014 (2014).
 [65] A. Gaulton, L.J. Bellis, A.P. Bento, J. Chambers, M. Davies, A. Hersey, Y. Light, S. McGlinchey, D. Michalovich, B. Al-Lazikani, et al., Chembl: a large-scale
      bioactivity database for drug discovery, Nucleic Acids Res. 40 (D1) (2012) D1100–D1107.
 [66] D.S. Wishart, C. Knox, A.C. Guo, D. Cheng, S. Shrivastava, D. Tzur, B. Gautam, M. Hassanali, Drugbank: a knowledgebase for drugs, drug actions and drug
      targets, Nucleic Acids Res. 36 (suppl_1) (2008) D901–D906.
 [67] J.J. Irwin, B.K. Shoichet, Zinc- a free database of commercially available compounds for virtual screening, J. Chem. Inf. Model. 45 (1) (2005) 177–182.
 [68] M.K. Gilson, T. Liu, M. Baitaluk, G. Nicola, L. Hwang, J. Chong, Bindingdb in 2015: a public database for medicinal chemistry, computational chemistry and
      systems pharmacology, Nucleic Acids Res. 44 (D1) (2016) D1045–D1053.
 [69] L. Di, E. Kerns, Drug-Like Properties: Concepts, Structure Design and Methods from ADME to Toxicity Optimization, Academic Press, 2015.
 [70] D. Szklarczyk, A. Santos, C. Von Mering, L.J. Jensen, P. Bork, M. Kuhn, Stitch 5: augmenting protein–chemical interaction networks with tissue and aﬃnity
      data, Nucleic Acids Res. 44 (D1) (2016) D380–D384.
 [71] M. Kuhn, I. Letunic, L.J. Jensen, P. Bork, The sider database of drugs and side eﬀects, Nucleic Acids Res. 44 (D1) (2016) D1075–D1079.
 [72] W. Yang, J. Soares, P. Greninger, E.J. Edelman, H. Lightfoot, S. Forbes, N. Bindal, D. Beare, J.A. Smith, I.R. Thompson, et al., Genomics of drug sensitivity in
      cancer (gdsc): a resource for therapeutic biomarker discovery in cancer cells, Nucleic Acids Res. 41 (D1) (2012) D955–D961.
 [73] R. Wang, X. Fang, Y. Lu, C.-Y. Yang, S. Wang, The pdbbind database: methodologies and updates, J. Med. Chem. 48 (12) (2005) 4111–4119.
 [74] E.A. Coker, C. Mitsopoulos, J.E. Tym, A. Komianou, C. Kannas, P. Di Micco, E. Villasclaras Fernandez, B. Ozer, A.A. Antolin, P. Workman, et al., cansar: update
      to the cancer translational research and drug discovery knowledgebase, Nucleic Acids Res. 47 (D1) (2019) D917–D922.
 [75] H.M. Berman, J. Westbrook, Z. Feng, G. Gilliland, T.N. Bhat, H. Weissig, I.N. Shindyalov, P.E. Bourne, The protein data bank, Nucleic Acids Res. 28 (1) (2000)
      235–242.


                                                                                 19
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575


 [76] R.J. Townshend, M. Vögele, P. Suriana, A. Derry, A. Powers, Y. Laloudakis, S. Balachandar, B. Jing, B. Anderson, S. Eismann, et al., Atom3d: tasks on molecules
      in three dimensions, preprint, arXiv:2012.04035, 2020.
 [77] X. Chen, Z.L. Ji, Y.Z. Chen, Ttd: therapeutic target database, Nucleic Acids Res. 30 (1) (2002) 412–415.
 [78] Z. Wu, B. Ramsundar, E.N. Feinberg, J. Gomes, C. Geniesse, A.S. Pappu, K. Leswing, V. Pande, Moleculenet: a benchmark for molecular machine learning,
      Chem. Sci. 9 (2) (2018) 513–530.
 [79] Y. Wang, S.H. Bryant, T. Cheng, J. Wang, A. Gindulyte, B.A. Shoemaker, P.A. Thiessen, S. He, J. Zhang, Pubchem bioassay: 2017 update, Nucleic Acids Res.
      45 (D1) (2017) D955–D963.
 [80] B. Ramsundar, Molecular machine learning with DeepChem, PhD thesis, Stanford University, 2018.
 [81] B. Alipanahi, A. Delong, M.T. Weirauch, B.J. Frey, Predicting the sequence speciﬁcities of dna- and rna-binding proteins by deep learning, Nat. Biotechnol.
      33 (8) (2015) 831–838.
 [82] X. Ding, B. Zhang, Deepbar: a fast and exact method for binding free energy computation, J. Phys. Chem. Lett. 12 (10) (2021) 2509–2515.
 [83] Z. Liu, J. Du, J. Fang, Y. Yin, G. Xu, L. Xie, Deepscreening: a deep learning-based screening web server for accelerating drug discovery, Database 2019 (2019).
 [84] A.S. Rifaioglu, E. Nalbat, V. Atalay, M.J. Martin, R. Cetin-Atalay, T. Doğan, Deepscreen: high performance drug–target interaction prediction with convolutional
      neural networks using 2-d structural compound representations, Chem. Sci. 11 (9) (2020) 2531–2557.
 [85] A. Mayr, G. Klambauer, T. Unterthiner, S. Hochreiter, Deeptox: toxicity prediction using deep learning, Front. Environ. Sci. 3 (2016) 80.
 [86] I. Wallach, M. Dzamba, A. Heifets, Atomnet: a deep convolutional neural network for bioactivity prediction in structure-based drug discovery, preprint,
      arXiv:1510.02855, 2015.
 [87] Y.-C. Tang, A. Gottlieb, Explainable drug sensitivity prediction through cancer pathway enrichment, Sci. Rep. 11 (1) (2021) 1–10.
 [88] X.H. Junying Li, Deng Cai, Learning graph-level representation for drug discoveryk, preprint, arXiv:1709.03741, 2017.
 [89] R. Gómez-Bombarelli, J.N. Wei, D. Duvenaud, J.M. Hernández-Lobato, B. Sánchez-Lengeling, D. Sheberla, J. Aguilera-Iparraguirre, T.D. Hirzel, R.P. Adams, A.
      Aspuru-Guzik, Automatic chemical design using a data-driven continuous representation of molecules, ACS Cent. Sci. 4 (2) (2018) 268–276.
 [90] G. Subramanian, B. Ramsundar, V. Pande, R.A. Denny, Computational modeling of 𝛽-secretase 1 (bace-1) inhibitors using ligand based approaches, J. Chem.
      Inf. Model. 56 (10) (2016) 1936–1949.
 [91] K.V. Chuang, L.M. Gunsalus, M.J. Keiser, Learning molecular representations for medicinal chemistry: miniperspective, J. Med. Chem. 63 (16) (2020)
      8705–8722.
 [92] Y. Bengio, A. Courville, P. Vincent, Representation learning: a review and new perspectives, IEEE Trans. Pattern Anal. Mach. Intell. 35 (8) (2013) 1798–1828.
 [93] C.M. Bishop, N.M. Nasrabadi, Pattern Recognition and Machine Learning, vol. 4, Springer, 2006.
 [94] A.S. Rifaioglu, H. Atas, M.J. Martin, R. Cetin-Atalay, V. Atalay, T. Doğan, Recent applications of deep learning and machine intelligence on in silico drug
      discovery: methods, tools and databases, Brief. Bioinform. 20 (5) (2019) 1878–1912.
 [95] M. Marzorati, L. Wittebolle, N. Boon, D. Daﬀonchio, W. Verstraete, How to get more out of molecular ﬁngerprints: practical tools for microbial ecology,
      Environ. Microbiol. 10 (6) (2008) 1571–1581.
 [96] D. Weininger, Smiles, a chemical language and information system. 1. Introduction to methodology and encoding rules, J. Chem. Inf. Comput. Sci. 28 (1)
      (1988) 31–36.
 [97] L. David, A. Thakkar, R. Mercado, O. Engkvist, Molecular representations in ai-driven drug discovery: a review and practical guide, J. Cheminform. 12 (1)
      (2020) 1–22.
 [98] D.D. Nguyen, Z. Cang, G.-W. Wei, A review of mathematical representations of biomolecular data, Phys. Chem. Chem. Phys. 22 (8) (2020) 4343–4367.
 [99] L. Wasserman, Topological data analysis, Annu. Rev. Stat. Appl. 5 (2018) 501–532.
[100] A. Hatcher, Algebraic Topology, 2005.
[101] Z. Cang, L. Mu, G.-W. Wei, Representability of algebraic topology for biomolecules in machine learning based scoring and virtual screening, PLoS Comput.
      Biol. 14 (1) (2018) e1005929.
[102] Z. Cang, G.-W. Wei, Topologynet: topology based deep convolutional and multi-task neural networks for biomolecular property predictions, PLoS Comput. Biol.
      13 (7) (2017) e1005690.
[103] Z. Meng, K. Xia, Persistent spectral–based machine learning (perspect ml) for protein-ligand binding aﬃnity prediction, Sci. Adv. 7 (19) (2021) eabc5329.
[104] J. Wee, K. Xia, Forman persistent Ricci curvature (fprc)-based machine learning models for protein–ligand binding aﬃnity prediction, Brief. Bioinform. 22 (6)
      (2021) bbab136.
[105] X. Liu, H. Feng, J. Wu, K. Xia, Persistent spectral hypergraph based machine learning (psh-ml) for protein-ligand binding aﬃnity prediction, Brief. Bioinform.
      22 (5) (2021) bbab127.
[106] F. Scarselli, M. Gori, A.C. Tsoi, M. Hagenbuchner, G. Monfardini, The graph neural network model, IEEE Trans. Neural Netw. 20 (1) (2008) 61–80.
[107] D. Jiang, Z. Wu, C.-Y. Hsieh, G. Chen, B. Liao, Z. Wang, C. Shen, D. Cao, J. Wu, T. Hou, Could graph neural networks learn better molecular representation for
      drug discovery? A comparison study of descriptor-based and graph-based models, J. Cheminform. 13 (1) (2021) 1–23.
[108] J.M. Stokes, K. Yang, K. Swanson, W. Jin, A. Cubillos-Ruiz, N.M. Donghia, C.R. MacNair, S. French, L.A. Carfrae, Z. Bloom-Ackermann, et al., A deep learning
      approach to antibiotic discovery, Cell 180 (4) (2020) 688–702.
[109] Y. Wang, J. Wang, Z. Cao, A. Barati Farimani, Molecular contrastive learning of representations via graph neural networks, Nat. Mach. Intell. (2022) 1–9.
[110] A.P. Bartók, R. Kondor, G. Csányi, On representing chemical environments, Phys. Rev. B 87 (18) (2013) 184115.
[111] G. Li, M. Muller, A. Thabet, B. Ghanem, Deepgcns: can gcns go as deep as cnns?, in: Proceedings of the IEEE/CVF International Conference on Computer Vision,
      2019, pp. 9267–9276.
[112] M. Deﬀerrard, X. Bresson, P. Vandergheynst, Convolutional neural networks on graphs with fast localized spectral ﬁltering, Adv. Neural Inf. Process. Syst. 29
      (2016).
[113] P. Veličković, G. Cucurull, A. Casanova, A. Romero, P. Lio, Y. Bengio, Graph attention networks, preprint, arXiv:1710.10903, 2017.
[114] P. Shaw, J. Uszkoreit, A. Vaswani, Self-attention with relative position representations, preprint, arXiv:1803.02155, 2018.
[115] J.S. Rose, Markov Decision Processes Under Uncertainty, Northwestern University, 1971.
[116] S.R. Atance, J.V. Diez, O. Engkvist, S. Olsson, R. Mercado, De novo drug design using reinforcement learning with graph-based deep generative models, 2021.
[117] I. Goodfellow, Nips 2016 tutorial: generative adversarial networks, preprint, arXiv:1701.00160, 2016.
[118] W.P. Walters, M. Murcko, Assessing the impact of generative ai on medicinal chemistry, Nat. Biotechnol. 38 (2) (2020) 143–145.
[119] R.-R. Griﬃths, J.M. Hernández-Lobato, Constrained Bayesian optimization for automatic chemical design using variational autoencoders, Chem. Sci. 11 (2)
      (2020) 577–586.
[120] A. Kadurin, A. Aliper, A. Kazennov, P. Mamoshina, Q. Vanhaelen, K. Khrabrov, A. Zhavoronkov, The cornucopia of meaningful leads: applying deep adversarial
      autoencoders for new molecule development in oncology, Oncotarget 8 (7) (2017) 10883.
[121] M. Olivecrona, T. Blaschke, O. Engkvist, H. Chen, Molecular de-novo design through deep reinforcement learning, J. Cheminform. 9 (1) (2017) 1–14.
[122] M. Popova, O. Isayev, A. Tropsha, Deep reinforcement learning for de novo drug design, Sci. Adv. 4 (7) (2018) eaap7885.
[123] M. Batool, B. Ahmad, S. Choi, A structure-based drug discovery paradigm, Int. J. Mol. Sci. 20 (11) (2019) 2783.
[124] S. Lyskov, F.-C. Chou, S.Ó. Conchúir, B.S. Der, K. Drew, D. Kuroda, J. Xu, B.D. Weitzner, P.D. Renfrew, P. Sripakdeevong, et al., Serveriﬁcation of molecular
      modeling applications: the Rosetta online server that includes everyone (rosie), PLoS ONE 8 (5) (2013) e63906.
[125] A. Kryshtafovych, K. Fidelis, Protein structure prediction and model quality assessment, Drug Discov. Today 14 (7–8) (2009) 386–393.
[126] M. Pawlowski, M.J. Gajda, R. Matlak, J.M. Bujnicki, Metamqap: a meta-server for the quality assessment of protein models, BMC Bioinform. 9 (1) (2008) 1–20.


                                                                                  20
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575


[127] R. Lüthy, J.U. Bowie, D. Eisenberg, Assessment of protein models with three-dimensional proﬁles, Nature 356 (6364) (1992) 83–85.
[128] A. Kukol, et al., Molecular Modeling of Proteins, vol. 443, Springer, 2008.
[129] L. Li, R. Chen, Z. Weng, Rdock: reﬁnement of rigid-body protein docking predictions, Proteins, Struct. Funct. Bioinform. 53 (3) (2003) 693–707.
[130] M. Karplus, J.A. McCammon, Molecular dynamics simulations of biomolecules, Nat. Struct. Biol. 9 (9) (2002) 646–652.
[131] K. Meier, N. Schmid, W.F. van Gunsteren, Interfacing the gromos (bio) molecular simulation software to quantum-chemical program packages, J. Comput.
      Chem. 33 (26) (2012) 2108–2117.
[132] R. Qureshi, B. Zou, T. Alam, J. Wu, V. Lee, H. Yan, Computational methods for the analysis and prediction of egfr-mutated lung cancer drug resistance: recent
      advances in drug design, challenges and future prospects, IEEE/ACM Trans. Comput. Biol. Bioinform. (2022).
[133] A. Shkurti, R. Goni, P. Andrio, E. Breitmoser, I. Bethune, M. Orozco, C.A. Laughton, pypcazip: a pca-based toolkit for compression and analysis of molecular
      simulation data, SoftwareX 5 (2016) 44–50.
[134] R. Qureshi, A. Ghosh, H. Yan, Correlated motions and dynamics in diﬀerent domains of egfr with l858r and t790m mutations, IEEE/ACM Trans. Comput. Biol.
      Bioinform. (2020).
[135] R. Qureshi, M. Nawaz, A. Ghosh, H. Yan, Parametric models for understanding atomic trajectories in diﬀerent domains of lung cancer causing protein, IEEE
      Access 7 (2019) 67551–67563.
[136] S. Hwang, Q. Shao, H. Williams, C. Hilty, Y.Q. Gao, Methanol strengthens hydrogen bonds and weakens hydrophobic interactions in proteins–a combined
      molecular dynamics and nmr study, J. Phys. Chem. B 115 (20) (2011) 6653–6660.
[137] D.D. Wang, L. Ou-Yang, H. Xie, M. Zhu, H. Yan, Predicting the impacts of mutations on protein-ligand binding aﬃnity based on molecular dynamics simulations
      and machine learning methods, Comput. Struct. Biotechnol. J. 18 (2020) 439–454.
[138] R. Qureshi, S.A. Basit, J.A. Shamsi, X. Fan, M. Nawaz, H. Yan, T. Alam, Machine learning based personalized drug response prediction for lung cancer patients,
      Sci. Rep. 12 (1) (2022) 18935.
[139] O.T. Unke, S. Chmiela, H.E. Sauceda, M. Gastegger, I. Poltavsky, K.T. Schütt, A. Tkatchenko, K.-R. Müller, Machine learning force ﬁelds, Chem. Rev. 121 (16)
      (2021) 10142–10186.
[140] Y. Sun, Y. Jiao, C. Shi, Y. Zhang, Deep learning-based molecular dynamics simulation for structure-based drug design against sars-cov-2, Comput. Struct.
      Biotechnol. J. (2022).
[141] L. Xu, H. Sun, Y. Li, J. Wang, T. Hou, Assessing the performance of mm/pbsa and mm/gbsa methods. 3. the impact of force ﬁelds and ligand charge models,
      J. Phys. Chem. B 117 (28) (2013) 8408–8421.
[142] J. Liang, H. Edelsbrunner, P. Fu, P.V. Sudhakar, S. Subramaniam, Analytical shape computation of macromolecules: I. Molecular area and volume through
      alpha shape, Proteins, Struct. Funct. Bioinform. 33 (1) (1998) 1–17.
[143] W. Zhou, H. Yan, Alpha shape and Delaunay triangulation in studies of protein-related interactions, Brief. Bioinform. 15 (1) (2014) 54–64.
[144] D.A. Case, T.A. Darden, T.E. Cheatham, C.L. Simmerling, J. Wang, R.E. Duke, R. Luo, M. Crowley, R.C. Walker, W. Zhang, et al., Amber 10, Tech. Rep.,
      University of California, 2008.
[145] M.J. Harvey, G. Giupponi, G.D. Fabritiis, Acemd: accelerating biomolecular dynamics in the microsecond time scale, J. Chem. Theory Comput. 5 (6) (2009)
      1632–1639.
[146] O. Trott, A.J. Olson, Autodock vina: improving the speed and accuracy of docking with a new scoring function, eﬃcient optimization, and multithreading,
      J. Comput. Chem. 31 (2) (2010) 455–461.
[147] H. Wang, L. Zhang, J. Han, E. Weinan, Deepmd-kit: a deep learning package for many-body potential energy representation and molecular dynamics, Comput.
      Phys. Commun. 228 (2018) 178–184.
[148] L. Skjærven, X.-Q. Yao, G. Scarabelli, B.J. Grant, Integrating protein structural dynamics and evolutionary analysis with bio3d, BMC Bioinform. 15 (1) (2014)
      1–11.
[149] W.L. DeLano, et al., Pymol: an open-source molecular graphics tool, CCP4 Newsl. Protein Crystallogr. 40 (1) (2002) 82–92.
[150] K. Atz, F. Grisoni, G. Schneider, Geometric deep learning on molecular representations, Nat. Mach. Intell. 3 (12) (2021) 1023–1032.
[151] E. Damiani, J.A. Solorio, A.P. Doyle, H.M. Wallace, How reliable are in vitro ic50 values? Values vary with cytotoxicity assays in human glioblastoma cells,
      Toxicol. Lett. 302 (2019) 28–34.
[152] D.I. Pharma, Ai for drug discovery, biomarker development and advanced r&d landscape overview, 2021.
[153] N. Fleming, Computer-calculated compounds, Nature 557 (7707) (2018) S55.
[154] A.S. Rich, C. Rudin, D.M.P. Jacoby, R. Freeman, O.R. Wearn, H. Shevlin, D. Kanta, S.S. Oheigeartaigh, J. Butcher, M. Lippi, et al., Ai reﬂections in 2019, Nat.
      Mach. Intell. 2 (1) (2020) 2–9.
[155] M. Hutson, Artiﬁcial intelligence faces reproducibility crisis, 2018.
[156] Y. Zhang, et al., Bayesian semi-supervised learning for uncertainty-calibrated prediction of molecular properties and active learning, Chem. Sci. 10 (35) (2019)
      8154–8163.
[157] S.M. Bell, X. Chang, J.F. Wambaugh, D.G. Allen, M. Bartels, K.L. Brouwer, W.M. Casey, N. Choksi, S.S. Ferguson, G. Fraczkiewicz, et al., In vitro to in vivo
      extrapolation for high throughput prioritization and decision making, Toxicol. in Vitro 47 (2018) 213–227.
[158] K.R. Shockley, Quantitative high-throughput screening data analysis: challenges and recent advances, Drug Discov. Today 20 (3) (2015) 296–300.
[159] E.O. Pyzer-Knapp, Bayesian optimization for accelerated drug discovery, IBM J. Res. Dev. 62 (6) (2018) 2.
[160] E. Strickland, How ibm Watson overpromised and underdelivered on ai health care-ieee spectrum, IEEE Spectrum: Technology, Engineering, and Science News
      (2019). Accessed from https://spectrum.ieee.org/biomedical/diagnostics/how-ibm-watson-overpromised-and-underdelivered-on-ai-health-care.
[161] Mit technology review top 10 breakthrough technologies in 2020, https://www.technologyreview.com/10-breakthrough-technologies/2020/.
[162] D.E. Clark, What has computer-aided molecular design ever done for drug discovery?, Expert Opin. Drug Discov. 1 (2) (2006) 103–110.
[163] A. Zhavoronkov, Y.A. Ivanenkov, A. Aliper, M.S. Veselov, V.A. Aladinskiy, A.V. Aladinskaya, V.A. Terentiev, D.A. Polykovskiy, M.D. Kuznetsov, A. Asadulaev,
      et al., Deep learning enables rapid identiﬁcation of potent ddr1 kinase inhibitors, Nat. Biotechnol. 37 (9) (2019) 1038–1040.
[164] M. Inc, Alliance for artiﬁcial intelligence in healthcare (AAIH) convenes in Boston and basel to announce mission and launch activities, https://www.
      swissbiotech.org/listing/alliance-for-artiﬁcial-intelligence-in-healthcare-aaih-convenes-in-boston-and-basel-to-announce-mission-and-launch-activities/, 2018.
[165] J. Stebbing, V. Krishnan, S. de Bono, S. Ottaviani, G. Casalini, P.J. Richardson, V. Monteil, V.M. Lauschke, A. Mirazimi, S. Youhanna, et al., Mechanism of
      baricitinib supports artiﬁcial intelligence-predicted testing in Covid-19 patients, EMBO Mol. Med. 12 (8) (2020) e12697.
[166] A. Bender, I. Cortés-Ciriano, Artiﬁcial intelligence in drug discovery: what is realistic, what are illusions? Part 1: ways to make an impact, and why we are not
      there yet, Drug Discov. Today 26 (2) (2021) 511–524.
[167] M. AlQuraishi, Alphafold2@ casp14: “it feels like one’s child has left home”, 2020.
[168] M.C. Robinson, R.C. Glen, et al., Validating the validation: reanalyzing a large-scale comparison of deep learning and machine learning models for bioactivity
      prediction, J. Comput.-Aided Mol. Des. 34 (7) (2020) 717–730.
[169] J. Peters, D. Janzing, B. Scholkopf, Causal inference on discrete data using additive noise models, IEEE Trans. Pattern Anal. Mach. Intell. 33 (12) (2011)
      2436–2450.
[170] P. McConnell, K. Johnson, D.J. Lockhart, An introduction to dna microarrays, in: Methods of Microarray Data Analysis II, Springer, 2002, pp. 9–21.
[171] S. Kanza, C.L. Bird, M. Niranjan, W. McNeill, J.G. Frey, The ai for scientiﬁc discovery network+, Patterns 2 (1) (2021) 100162.
[172] H. Kempt, S.K. Nagel, Responsibility, second opinions and peer-disagreement: ethical and epistemological challenges of using ai in clinical diagnostic contexts,
      J. Med. Ethics 48 (4) (2022) 222–229.


                                                                                  21
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                         Heliyon 9 (2023) e17575


[173] D. Paul, G. Sanap, S. Shenoy, D. Kalyane, K. Kalia, R.K. Tekade, Artiﬁcial intelligence in drug discovery and development, Drug Discov. Today 26 (1) (2021)
      80.
[174] L. Fei-Fei, R. Fergus, P. Perona, One-shot learning of object categories, IEEE Trans. Pattern Anal. Mach. Intell. 28 (4) (2006) 594–611.
[175] G. Schneider, P. Schneider, Macromolecular target prediction by self-organizing feature maps, Expert Opin. Drug Discov. 12 (3) (2017) 271–277.




                             Rizwan Qureshi received his PhD degree from City University of Hong Kong, Hong Kong in 2021. His PhD thesis focused on lung
                         cancer drug resistance analysis using molecular dynamics simulation and machine learning. He published his ﬁndings and methods in IEEE
                         Transactions on Computational biology and bioinformatics, IEEE Journal of Biomedical and health informatics, Pattern recognition and
                         IEEE BIBM conference. After that, he joined Fast National University of Computer and Emerging sciences Karachi, Pakistan as an Assistant
                         Professor. Currently, he is with the College of Science and Engineering, Hamad Bin Khalifa University, Doha, Qatar. His research focuses on
                         AI applications in life sciences, cancer data sciences, computer vision and machine learning.




                             Dr. Muhammad Irfan received his PhD degree in Electrical Engineering from City University of Hong Kong, Hong Kong in 2021. His
                         PhD thesis focused on designing low cost FPGA based memory devices for complex computing applications. After that, He joined Ghulam
                         Ishaq Institute of Engineering (GIKI), Pakistan as an Assistant Professor. His research interests include FPGA-based digital systems designs,
                         low-power computer architectures, memory design, and data analysis systems for healthcare applications.




                             Taimoor Muzaﬀar Gondal, Member IEEE is with the Faculty of Engineering & Technology at the Superior University Lahore, Pakistan.
                         He is the professional member of IEEE and currently serving as an Advisor IEEE PES, Lahore section, R10. Moreover, he is serving as a reviewer
                         in various reputed Journals of Springer, Elsevier and IEEE. His research interest includes computer vision, natural language processing, and
                         their implementation in interdisciplinary domains.




                             Dr. Sheheryar Khan received the Ph.D. degree in electrical engineering from the City University of Hong Kong in 2018, and the M.Sc.
                         degree (Hons.) in signal processing from Lancaster University, U.K., in 2010. He received postdoctoral training from Chinese University of
                         Hong Kong, Hong Kong. Currently, he is working as a lecturer at the School of Professional Education & Executive Development, The Hong
                         Kong Poly-technique University, Hong Kong. His research interests include image processing, computer vision, and pattern recognition.




                              Jia Wu is currently an Assistant Professor (tenure-track) at the Department of Imaging Physics, Division of Diagnostic Imaging, The
                         University of Texas MD Anderson Cancer Center, Houston, TX, USA. He received postdoctoral training from Stanford University, Palo Alto,
                         California, USA and Department of Radiology, University of Pennsylvania, Philadelphia, PA, USA. He received his PhD from University of
                         Pittsburgh, Pittsburgh, PA, USA in 2013. Prof. Wu’s research is focused on the development and application of innovative computational and
                         analytical approaches to improve the diagnosis, treatment, early detection and prevention of cancer. He received Pathway to Independence
                         Award, NIH/NCI, 2018 and the UT Rising STARs Award, The University of Texas System, 2021. He also won the Research Career Accelerator
                         Program, Stanford Center for Clinical & Translational Research & Education in 2018 and Rexanna’s Foundation Award for Fighting Lung
                         Cancer in 2021. He has published in several prestigious journals including Nature Machine Intelligence.



                             Dr Muhammad Usman Hadi (usmanhadi@ieee.org) is working as an Assistant Professor at the School of Engineering, Ulster University,
                         UK. Dr Hadi worked as a post-doctoral researcher at Aalborg University, Denmark, and completed his PhD at the University of Bologna, Italy.
                         His research interests are in the areas of machine learning, speciﬁcally for digital health, wireless communication, the Internet of Things,
                         microwave photonics and devices for telecommunications. Dr Hadi was among the top 2% cited researchers in 2021 and 2022. He serves as
                         an editorial and reviewer for many esteemed journals and transactions.




                              Dr. Heymach is the Chair of Thoracic/Head and Neck Medical Oncology at MD Anderson Cancer Center. He holds the David Bruton
                         Endowed Chair in Cancer Research. He received his undergraduate degree from Harvard University and his MD/PhD from Stanford. He
                         completed his Internship and Residency at Brigham and Women’s Hospital and his fellowship in Medical Oncology from the Dana Farber/Mass
                         General Brigham program. As a physician-scientist, Dr. Heymach’s research focuses on investigating mechanisms of therapeutic resistance
                         to targeted agents, understanding the regulation of angiogenesis in lung cancer, and the development of biomarkers for targeted agents and
                         immunotherapy. His research has led to new therapeutic approaches for KRAS mutant lung cancer, small cell lung cancer (SCLC), EGFR mutant
                         non-small cell lung cancer (NSCLC), adenoid cystic carcinoma, and oligometastatic NSCLC, many of which are now considered standard of
                         care regimens or undergoing clinical testing. He has directly mentored numerous fellows, including physician-scientists, and serves as chair
                         of the NCI Molecular Cancer Therapeutics-1 study section.


                                                                                  22
R. Qureshi, M. Irfan, T.M. Gondal et al.                                                                                                      Heliyon 9 (2023) e17575


                             Dr. Xiuning Le is an Assistant Professor, Department of Thoracic Head and Neck Medical Oncology, Division of Cancer Medicine, The
                         University of Texas, MD Anderson Cancer Center, Houston, USA. She received her PhD from Harvard Medical School, Boston, MA, USA, in
                         Biological and Biomedical Sciences and postdoctoral training from Dana-Farber Cancer Institute, Harvard Medical School, Boston, MA. She
                         received funding from American Society of Clinical Oncology (ASCO), Claudia Adams Barr Program for Innovative Cancer Research, and
                         National Cancer Institute.




                             Hong Yan received his PhD degree from Yale University. He was Professor of Imaging Science at the University of Sydney and is currently
                         Wong Chun Hong Professor of Data Engineering, Chair Professor of Computer Engineering at City University of Hong Kong, and Director of
                         Centre for Intelligent Multidimensional Data Analysis Limited (CIMDA). His research interests include image processing, pattern recognition
                         and bioinformatics, and he has over 600 journal and conference publications in these areas. Professor Yan is a Fellow of IEEE, Fellow of
                         International Association for Pattern Recognition (IAPR), Fellow of US National Academy of Inventors (NAI), and a member of European
                         Academy of Sciences and Arts. He received the 2016 Norbert Wiener Award from the IEEE SMC Society for contributions to image and
                         biomolecular pattern recognition techniques.



                              Dr. Tanvir Alam is an Assistant Professor at the College of Science and Engineering of Hamad Bin Khalifa University. Dr. Alam received
                         his PhD in Computer Science in December,2016 from King Abdullah University of Science & Technology (KAUST). Dr. Alam’s research work
                         centered around the application of artiﬁcial intelligence (AI) on the diagnosis and prognosis of communicable and non-communicable diseases.
                         He is working on risk factor stratiﬁcation, improving diagnosis plan, and recommending personalized treatment plan for patients with diseases
                         like diabetes, obesity, cardiovascular diseases and lung cancer. His group is working on developing integrated AI-enabled platforms in the
                         current healthcare setup. His group is also working on the identiﬁcation, localization, transcription regulation and interaction of non-coding
                         RNAs (e.g., lncRNA, miRNA) and their roles in human diseases including cancer. He has published many articles in conference and journals
                         including leading journals like Nature, Nature Biotechnology, Genome Research, Nucleic Acids Research. His vision is to establish AI-enabled
                         personalized healthcare system for community at larger scale.




                                                                                  23
