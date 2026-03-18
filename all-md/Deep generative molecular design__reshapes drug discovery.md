                                                                                                                           ll
                                                                                                                      OPEN ACCESS



Review
Deep generative molecular design
reshapes drug discovery
Xiangxiang Zeng,1 Fei Wang,2 Yuan Luo,3 Seung-gu Kang,4 Jian Tang,5 Felice C. Lightstone,6 Evandro F. Fang,7,8
Wendy Cornell,4 Ruth Nussinov,9,10 and Feixiong Cheng11,12,13,*
1College of Computer Science and Electronic Engineering, Hunan University, Changsha, Hunan 410082, P.R. China
2Department of Population Health Sciences, Weill Cornell Medical College, Cornell University, New York, NY 10065, USA
3Division of Health and Biomedical Informatics, Department of Preventive Medicine, Feinberg School of Medicine, Northwestern University,

Chicago, IL 60611, USA
4Healthcare & Life Sciences Research, IBM TJ Watson Research Center, 1101 Kitchawan Road, Yorktown Heights, NY 10598, USA
5Mila-Quebec Institute for Learning Algorithms and CIFAR AI Research Chair, HEC Montreal, Montréal, QC H3T 2A7, Canada
6Biosciences and Biotechnology Division, Physical and Life Sciences Directorate, Lawrence Livermore National Lab, Livermore,

CA 94550, USA
7Department of Clinical Molecular Biology, University of Oslo and Akershus University Hospital, 1478 Lørenskog, Oslo, Norway
8The Norwegian Centre on Healthy Ageing (NO-Age), Oslo, Norway
9Computational Structural Biology Section, Frederick National Laboratory for Cancer Research in the Laboratory of Cancer

Immunometabolism, National Cancer Institute, Frederick, MD 21702, USA
10Department of Human Molecular Genetics and Biochemistry, Sackler School of Medicine, Tel Aviv University, Tel Aviv 69978, Israel
11Genomic Medicine Institute, Lerner Research Institute, Cleveland Clinic, Cleveland, OH 44195, USA
12Department of Molecular Medicine, Cleveland Clinic Lerner College of Medicine, Case Western Reserve University, Cleveland,

OH 44195, USA
13Case Comprehensive Cancer Center, Case Western Reserve University School of Medicine, Cleveland, OH 44106, USA

*Correspondence: chengf@ccf.org
 https://doi.org/10.1016/j.xcrm.2022.100794

SUMMARY

Recent advances and accomplishments of artificial intelligence (AI) and deep generative models have estab-
lished their usefulness in medicinal applications, especially in drug discovery and development. To correctly
apply AI, the developer and user face questions such as which protocols to consider, which factors to scru-
tinize, and how the deep generative models can integrate the relevant disciplines. This review summarizes
classical and newly developed AI approaches, providing an updated and accessible guide to the broad
computational drug discovery and development community. We introduce deep generative models from
different standpoints and describe the theoretical frameworks for representing chemical and biological
structures and their applications. We discuss the data and technical challenges and highlight future direc-
tions of multimodal deep generative models for accelerating drug discovery.



INTRODUCTION: DEEP GENERATIVE MODELS IN DRUG                             The rapid growth in computing power, amount of data,
DISCOVERY                                                             and advanced algorithms has led to breakthroughs in AI
                                                                      for drug discovery,2 especially in the application of deep
A recent study estimates that pharmaceutical companies spent          generative models.3–5 The models have emerged as high po-
$2.6 billion in 2015 for the development of new, US Food and          tential tools to transform the design, optimization, and syn-
Drug Administration-approved drugs, up from $802 million in           thesis of small molecules, and macromolecules (Figure 1).
2003.1 Although more direct costs are incurred during clinical        Applications of deep generative models have already deliv-
trials, since the preclinical investment comes earlier the capital-   ered new partially optimized candidate leads, in some cases
ized costs of the two stages are roughly equal. Recent ad-            in less time typically required by conventional sequential ap-
vances in computational sciences and technologies capture             proaches.6–10 If applied on a large scale, deep generative
the requisites and urgencies and provide a set of potentially         modeling has the potential of boosting the development
promising approaches. Among these, the developers can                 (R&D) process.
select the right artificial intelligence (AI) to target the problem      Deep generative models correspond to a theoretical frame-
at hand, in particular deep generative models, appropriate pro-       work for generating novel chemical and biological structures
tocol, and factors. Collectively, they map paths that integrate       with desired properties using data structures, such as graphs
biology, chemistry, computational science, pharmacology,              and fingerprints, and operations, such as the flow of functional
and disease treatments.                                               or experimental information. Creative deep generative models


                                                           Cell Reports Medicine 3, 100794, December 20, 2022 ª 2022 The Author(s). 1
                     This is an open access article under the CC BY-NC-ND license (http://creativecommons.org/licenses/by-nc-nd/4.0/).
            ll
      OPEN ACCESS                                                                                                                                    Review

              A                                                                                                       C




              B




              D




Figure 1. AI and deep generative model applications in the drug discovery pipeline
Several successful applications of AI and deep generative models in various stage of the drug development pipeline: (A) AI-assistant target selection and
validation, (B) molecular design, lead optimization, and chemical synthesis, (C) biological evaluation (in vitro and in vivo), clinical development, and post marketing
surveillance, and (D) several successful preclinical and clinical molecules identified by AI and deep generative models. DDR1, discoidin domain receptor 1; DDR2,
discoidin domain receptor tyrosine kinase 2; GSK3B, glycogen synthase kinase 3 beta; JNK3, c-Jun N-terminal kinase 3.



can significantly promote algorithm development and applica-                         a vast chemical space, are ineffective. Deep generative models
tion in drug discovery. In this ‘‘big data’’ era, deep generative                    have become popular because they can automatically generate
models would offer a cutting-edge technology that could                              new bioactive and synthesizable molecules in a time- and cost-
revolutionize an informatics view of biology, disease, and                           effective way.
therapeutics. In this review, we describe classical and state-
of-the-art deep generative models and their applications                             Big biomedical datasets for drug discovery
(Figure 1) in computational drug discovery and discuss limita-                       We begin with a brief overview of several commonly used chem-
tions and challenges. Our aim is to provide an overview of cur-                      ical and bioinformatics databases, which provide both labeled
rent tools and techniques (the toolbox) of deep generative                           and unlabeled data to train, validate, and test deep generative
models in multiple applications on small-molecule and macro-                         models for the drug discovery community. Pharmaceutical com-
molecular systems.                                                                   panies have their in-house proprietary collections on the order of
                                                                                     2–3M compounds with associated data from past drug discov-
THE TOOLBOXES FOR DEEP GENERATIVE MODELS                                             ery quests. In the public domain, the ZINC database collected
                                                                                     nearly 2 billion purchasable, commercially available, ‘‘drug-
Designing a novel drug is a complex undertaking that needs to                        like’’ compounds for in silico screening.11 Its massive size makes
satisfy pre-defined criteria for on-target potency, specificity rela-                it also useful for learning molecular patterns for pre-training
tive to off-targets, physical properties, and other chemistry and                    generative models. Bioactive molecules, such as those in the
biology measures. Traditional methods, which require chemists                        manually curated ChEMBL database, which approaches 1.5M
to select and validate candidate molecules experimentally from                       of real bioactive molecules with every molecule having at least


2 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                          ll
Review                                                                                                               OPEN ACCESS


one experimental bioactivity measurement,12 are of particular in-   AI approaches, such as AlphaFold2, can provide massive
terest. They can be used for training models to generate mole-      protein 3D data to address these challenges.30
cules with certain properties. The GDB-17 database13 enumer-
ates most organic molecules (166.4 billion) of up to 17 heavy       Recurrent neural networks
atoms of C, N, O, S, and halogens. This includes many of the        Recurrent neural networks (RNNs) are fundamental components
lower-molecular-weight small-molecule drugs as well as              of generative neural networks in processing human language.
the smaller typical lead compounds. Ultra-large chemical            They are useful for modeling systems that have a sequential or
databases,14 such as Enamine (https://enamine.net) and              time component and have been powerful in NLP automated
REALdb,15 contain billions of synthesizable compounds identi-       computer code generation31 and musical composition.32 The
fied by chemoinformatics approaches and expert-system type          language of molecules, such as SMILES, is similar to human lan-
rules. These ultra-large databases offer an opportunity to train    guage. Thus, it is natural to use RNNs for generating molecules
models with broadened applicability. In addition to small-mole-     based on sequential representation. As depicted in Figure 3A,
cule resources, several macromolecular databases offer en-          SMILES (i.e., ‘‘c1cc . c1’’) can be generated by RNNs in the
riched data for generative model training in macromolecule          following way. RNNs receive the first character ‘‘c’’ and assign
design, such as the PDB.16                                          different probabilities to possible next characters: character
                                                                    ‘‘1’’ would receive a high probability and may be sampled as
Representation of compounds/molecules                               the next one. ‘‘1’’ is feedback input to RNNs. This process is
The representation of molecules is important for generative         repeated until the end token ‘‘\n’’ is generated. Long short-
models. There are three types of representations: (1)               term memory (LSTM)33 and gated recurrent unit (GRU)34 intro-
sequence based, (2) graph based, and (3) images (Figure 2).         duce a gate mechanism to remember valuable input information
The unprecedented success of natural language processing            for a long series of steps, lacking in traditional RNNs. Whether
(NLP) inspired the idea to describe molecules in symbols in         LSTM or GRU is preferable may depend on the specific
a way analogous to human language. Semantics and gram-              application. LSTM cell can hold much longer history than GRU.
mars in biological structures bear a resemblance to human           However, additional parameters in LSTM may increase the risk
language; hence, molecules can be represented as se-                of overfitting. RNNs with LSTM or GRU are among the most
quences of characters. De novo small-molecule designs               promising for the generation of de novo small molecules under
generally use simplified molecular input line entry systems         the representation of SMILES.35
(SMILES).17 The sequence-based structure is generated by
following the SMILES grammar rules encoded into vectors             Variational autoencoder
(Figure 2A). A more direct method to represent molecules is         An autoencoder (AE) is constructed of two networks: (1) one (the
graph based.18 In the graph representation, the atoms of a          encoder) is trained to map the input into a low-dimensional latent
small molecule form a set of nodes and the bonds are re-            vector, and (2) the other (the decoder) to map the latent vector
garded as edges (Figure 2B). For macromolecules, a contact          into the inputted data. The original AE creates a latent space
map19 is a graph that denotes the distance between any two          by reproducing the input. To avoid overfitting and discontinuities
amino acid residue pairs. Training graph-based models on a          in the original AE, variational AE (VAE) regularizes the latent
large number of nodes is expensive because the space                space by replacing latent space points with distributions. In a
complexity increases with the square of their number.20             pioneering work, VAE was employed for molecule generation,
Compared with sequence-based approaches, graph-based                ushering in a new strategy in de novo drug design.10 As shown
representations are easy to implement as graph convolutional        in Figure 3C, the encoder is trained to map the molecules (e.g.,
layers, and bond weights can be optimized in message-pass-          SMILES) into a low-dimensional latent vector that is assumed
ing networks. Sequence-based representations are in general         to be sampled from a Gaussian distribution, and the decoder
compact, memory-efficient, and easily searchable. However,          to map the latent vector into the inputted molecules (e.g.,
both sequence-based and graph-based approaches cannot               SMILES). The latent vectors are constrained to follow a probabil-
capture the 3D information of ligands or proteins in biologi-       ity distribution (usually Gaussian distribution) so that a molecule
cally meaningful ligand-protein interactions. The 3D confor-        is represented as an explicit probability distribution over latent
mation of a molecule captures the relative orientation of           space. When the encoder and decoder are trained jointly, the
atoms21–24 (Figure 2C). Several latest 3D representations           output must reconstruct the training samples’ probability distri-
were presented as well.25–27 DEVELOP incorporate an                 bution. Recently, learning disentangled representations for
existing graph-based deep generative model, De-Linker,              VAE has attracted increasing attention, where the main goal is
along with a convolutional neural network to utilize 3D repre-      to make each latent variable of the latent vector encode an inde-
sentations of molecules and target pharmacophores.28                pendent property or factor of data.36 If disentangled VAE is suc-
DeepLigBuilder is a graph-based generative model that uti-          cessfully introduced for molecular generation, a molecular prop-
lizes 3D structural representation of ligand-receptor interac-      erty can be edited without changing other properties, by editing
tions for the end-to-end design of chemically and conforma-         the latent variables associated with that property.
tionally valid 3D molecules with drug-likeness properties.29
Traditional image or 3D representation of proteins requires         Generative adversarial networks
accurate 3D structural data from cryoelectron microscopy            The invention of generative adversarial networks (GANs)37
and crystallography, which is challenging to obtain. Recent         started a flurry of generative models. Unlike VAE, GANs do not


                                                                              Cell Reports Medicine 3, 100794, December 20, 2022 3
            ll
      OPEN ACCESS                                                                                                                               Review

                                  A                                            B                                   C




Figure 2. A diagram illustrating three molecular representation approaches
Three molecular representation approaches include: (A) one-dimensional (1D) sequence-based representation; (B) graph-based representation; and (C) 3D
representation for both small molecules and macromolecules (i.e., proteins). The value of contact map matrix is 1 if the distance is greater than a predetermined
threshold, otherwise it is 0.



work with an explicit probability density function (Figure 3D), but                Reinforcement learning
provide an adversarial training framework composed of a gener-                     Deep RL has emerged as one of the most prominent toolboxes
ator and a discriminator. The discriminator trains a classification                for optimizing an objective, especially with recent break-
model aiming at maximizing the error rate of synthetic molecules                   throughs, such as AlphaGo.40 The immensity of the chemical
from the generator, which resemble the real data. The generator                    space is similar to Go’s enormous possible solution space;
and the discriminator are trained together in an adversarial, zero-                hence, RL is a potential method for exploring the chemical
sum game, until the discriminator model is fooled, meaning the                     space by a dynamic decision process.41 As depicted in Fig-
generator network is generating plausible (i.e., realistic fake)                   ure 3E, RL—consisting of an agent, a reward function, and envi-
molecules.                                                                         ronment—aims to optimize toward a user-directed target. The
                                                                                   agent chooses the next action, and the reward function evalu-
Flow-based models                                                                  ates the quality of the actions according to the environment
VAE and GAN do not explicitly model the real probability density                   (domain-specific rules) and provides feedback to the agent. Af-
function. VAE implicitly optimizes the log likelihood of the data by               ter the generative model is trained on a large and general set of
maximizing a lower bound on a likelihood function, whereas GAN                     molecules to learn the SMILES grammar, RL can be applied as a
avoids modeling the distribution but learns in an adversarial way                  technique for fine-tuning of target properties, such as synthetic
to measure the difference between ‘‘valid molecules’’ and ‘‘syn-                   accessibility42 and quantitative estimate of druglikeness,43
thetic molecules.’’ Deep flow-based models resolve the intracta-                   which assesses physical properties. For example, policy
bility issue of explicit density estimation by leveraging normal-                  gradient for forward synthesis (PGFS) (more below) was pro-
izing flow.38 A normalizing flow is an invertible deterministic                    posed to generate synthetically accessible molecules using
transformation between the raw data space and latent space                         RL.44 For this, (1) the agent is a neural network; (2) the policy ac-
(Figure 3B). For example, a recent method called MoFlow learns                     tions are chemical transformations executed by modifying a
a chain of transformation to map valid molecules to their latent                   molecule by adding or removing atoms and bonds; and (3) the
representations, and the reverse chain of transformation to                        reward is synthetic accessibility.44
map the latent representations to valid molecules.39 One major
limitation for the flow-based models is that they are time                         APPLICATIONS IN SMALL-MOLECULE DRUG DESIGN
consuming due to the complex hyperparameter tuning pro-
cesses. To take full advantage of the flow-based models, the                       Conventional exploration, such as virtual screening,45,46 needs
molecular graphs must be transformed into continuous data by                       to navigate a vast chemical space, posing time and cost chal-
incorporating real-value noise into the molecular generation                       lenges. De novo design, a technique of automatically generating
flow.                                                                              molecules with desired properties from scratch, has benefitted


4 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                                     ll
Review                                                                                                                            OPEN ACCESS



  A                                                                                                  E




  B




  C




  D




Figure 3. A diagram illustrating the theory framework of five deep generative models (A–E) in the drug discovery applications
RNN, recurrent neural networks; VAE, variational autoencoder; GAN, generative adversarial networks; RL, reinforcement learning.




from advances in deep generative models.47 Here, we describe                   that training VAE jointly with a molecular property prediction task
their applications toward various design purposes.                             and optimizing via a Gaussian process were promising. This
                                                                               paradigm promoted the development of de novo small-molecule
Generating valid small molecules                                               design, even if the output included invalid molecules. Subse-
As deep generative models for de novo small-molecule design                    quently, inspired by the compiler theory where the syntax and
were emerging, research initially focused on how to generate                   semantics check is done via syntax-directed translation (SDT),
molecules with high validity, with a particular emphasis on the                Dai et al. incorporated SDT into VAE for constraining the
grammar and semantics of small molecules. In 2016, Gómez-                     decoder.48 The proposed model (SD-VAE) can generate both
Bombarelli et al. pioneered a data-driven method that generates                syntactically and semantically valid molecules.48
molecules by mapping discrete high-dimensional chemical                          Previous works achieved high validity by incorporating extra
space to and from continuous latent space.10 The model showed                  constraints. Inspired by fragment-based drug discovery, Jin


                                                                                          Cell Reports Medicine 3, 100794, December 20, 2022 5
          ll
     OPEN ACCESS                                                                                                           Review

et al. proposed junction tree variational encoder (JT-VAE).49 JT-    covery. RationaleRL55 trained a graph-based RL model to com-
VAE considers chemically valid substructures, such as aromatic       plete a pre-selected molecular subgraph into an integral mole-
rings as nodes in the graph structure. A molecular graph assem-      cule with several desired co-existing properties, such as
bled by these nodes can maintain chemical validity without im-       bioactivities toward multiple targets (e.g., GSK3b and JNK3; Fig-
plementing additional chemical rules. JT-VAE reached 100%            ure 1D), quantitative estimate of drug-likeness, and synthetic
validity due to obeying the ground truth in chemistry by gener-      accessibility. As part of multi-objective optimization, the predic-
ating bioactive molecules from fragments. A new AE, the Was-         tiveness to drug-likeness has been significantly improved by
serstein autoencoder character (cWAE),50 incorporates adversa-       combining individual classifiers and calculating their Bayesian
rial training and has shown improved model accuracy. When            errors. The difficulty lies in how to define and characterize non-
applied to molecular design and trained on 1.6 billion com-          drug-like molecules.56
pounds, compared with JT-VAE, cWAE produces an accurate
generative model (the compound reconstruction error is reduced       Generating better bioavailable molecules with
by over 80%).51 MoFlow39 generates a molecular graph in a one-       optimization
shot manner that generates bonds and atoms by a flow-based           Molecular optimization aims toward desired properties for a
model and then assembles them into a molecular graph. Instead,       given starting molecule. This process is analogous to image-
MolGrow52 generates a molecular graph in an iterative manner,        to-image translation (e.g., turn horses into zebras) in computer
termed a hierarchical normalizing flow model via generating mo-      vision or style transfer in NLP. Jin et al. presented an optimization
lecular graphs from a single-node graph by recursively splitting     method inspired by style transfer.57 Molecular optimization can
every node into two. Experimental results show that both Mo-         be formulated as graph-to-graph translation via converting one
Flow and MolGrow can generate 100% valid molecules.                  molecular graph to another with better properties using the
                                                                     paired training sets.
Generating molecules with drug-like properties                          Inspired by the image-to-image translation approach that
With the gradual maturity of generative models, molecular gener-     CycleGAN58 learned to translate an image from a source domain
ative models have been aiming to find molecules with specific        X to a target domain Y in the absence of paired examples, Mol-
properties, not only focusing on their validity. Drug-like proper-   CycleGAN59 was proposed and trained on two datasets with and
ties, such as biological activity and synthetic accessibility, are   without a desired property. The training framework consists of
critical for the success of drug candidates. In 2020, a molecular    two GANs forming a cycle: (1) the first GAN is used to generate
GAN model53 conditioned on gene expression signatures was            molecules with the desired property when the input is not equip-
shown to generate molecules with a high probability to induce        ped with the target property, and (2) the second network has the
a desired transcriptomic profile.                                    opposite input/output order. The objective of the model is to
   Generative tensorial reinforcement learning (GENTRL)54 was        minimize the distance between the original molecules and the
designed to generate novel molecules that can inhibit DDR1 (dis-     generated molecules of the second network.
coidin domain receptor 1) by designing a reward function. The
generated molecules were evaluated using in vitro and in vivo        Capturing 3D information of ligand-protein interactions
mouse assays to verify the binding affinity on DDR1 and the pre-     In an attempt to bring 3D protein structure information directly
clinical and pharmacokinetic properties. With a time frame of        into generative molecule creation rather than by post-generation
46 days from target selection to partially validated molecule,       docking, a high-quality target family sequence alignment was
GENTRL validated a promising outlook for accelerating drug dis-      leveraged to identify binding site residues across the kinase fam-
covery (Figure 1D). Notably, GENTRL leveraged a set of relevant      ily and train 1D string representation of the PaccMann model.60
information which is frequently available, such as crystal struc-    The quantitative structure-activity relationship (QSAR) model
ture data and information related to active compounds. This          built with this reduced dataset outperformed the QSAR model
model is not generalizable to cases where target-specific activity   built with the conventional full-sequence approach, and the mol-
data are unavailable, and a model requiring less information         ecules created with the generative model were likewise encour-
could be more practical in such cases.                               aging in terms of their similarity to validated kinase inhibitors.61
   PGFS44 was designed to generate molecules that can be
feasibly synthesized. PGFS treats the molecular generation           APPLICATIONS IN MACROMOLECULAR DRUG DESIGN
problem as a sequential decision process of selecting reactant
molecules and reaction transformation in a linear synthetic          In addition to designing small molecules, the application of AI
sequence, where the choice of reactants is considered an action      has been extended to the design of medicinal macromolecules,
and synthetic accessibility a reward. PGFS has been validated in     such as designing antimicrobial peptides (AMPs), therapeutic
an in-silico proof-of-concept associated with three HIV targets.44   proteins, and CRISPR-Cas9 systems design and optimization,
                                                                     as detailed below.
Generating molecules with multi-objective drug-like
properties                                                           AMP generation
Generative models for de novo molecular generation are able to       The emergence of antibiotic-resistant bacteria led to nearly 1
design molecules with multiple design constraints such as po-        million deaths worldwide each year from bacterial infections
tency, safety, and desired metabolic profile. Molecules with         that cannot be treated with ordinary antibiotics.62 AMPs increase
such constraints will better meet the requirements of drug dis-      the repertoire and deep generative models are a promising way


6 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                              ll
Review                                                                                                                   OPEN ACCESS


of designing them. Das et al. augmented a variant of VAE (Was-        and off-target profile in the same framework. In addition, it auto-
serstein Autoencoder)63 with molecular dynamics information to        matically detects important features of optimized gRNAs to pro-
generate AMPs with broad-spectrum potency and low toxicity.64         mote effective CRISPR design. SpCas9 genome editing tools68
For a controlled sequence generation, linear binary classifiers       can address the off-target issue. A DeepHF model, which com-
conditional latent (attribute) space sampling (CLaSS) for attribute   bined RNNs with the secondary structure, GC content, and ther-
prediction was trained on the latent space, and then rejected         modynamics features was developed, but could not be automat-
sampling was utilized for screening the molecules of interest.        ically obtained by RNNs.69 Although deep learning models have
CLaSS can be trained for binary classification of antimicrobial       conveniently facilitated CRISPR-Cas9 systems design, these
function, broad-spectrum efficacy, presence of secondary              data-driven approaches are subject to the problems of data het-
structures, and toxicity at the same time. Within 48 days, two        erogeneity, sparsity, and imbalance.67 CRISPR-Cas9 systems
new antimicrobial peptides with high potency against Gram+            design can be further optimized using advanced algorithms
and Gram bacteria were synthesized and tested in vitro and            with higher-quality data.
in mice. Both resulted in low resistance in Escherichia coli and
low toxicity. Another example of antibiotic discovery emerged         OUTSTANDING QUESTIONS, PERSPECTIVE, AND
from combining the message-passing approach and experi-               FUTURE DIRECTION
mental assays to predict the growth inhibition of E. coli followed
by screening an existing compound library to identify molecules       Despite the enthusiasm for AI-enabled drug discovery, ques-
with antimicrobial activity and different structures from known       tions and challenges abound. For decades, translational science
antibiotics.9 In the message-passing approach, the processors         has been facing the challenge of how to translate research find-
execute a task independently and communicate data between             ings into a novel, more effective medicine.70 In fact, the ‘‘ultimate
them by exchanging messages.                                          goal of the translational challenge is to eliminate the Valley of
                                                                      Death, through scientific understanding and innovation.’’71
Therapeutic protein generation                                        Most machine learning models in the drug discovery pipeline
De novo protein design plays important roles in protein thera-        require large volumes of data for training and validation, particu-
pies. For instance, a de novo design strategy was proposed to         larly deep learning models.72 The lack of adequate quality and
produce rapidly and accurately decoy proteins by replicating          robust data-sharing practices remain critical barriers for ma-
the protein interface of human angiotensin I-converting enzyme        chine learning models to positively impact drug discovery.73
2 (hACE2) for a potential treatment of coronavirus disease            Inadequate data quality can lead to models that have poor
2019 (COVID-19).65 Deep generative models can also be used            generalizability. Data harmonization, which improves the data
to design protein therapies by modeling the spatial properties        quality and utilization via domain knowledge and machine
of the amino acid sequence. ProteinGAN,66 which incorporated          learning techniques, plays a crucial role in the development
a self-attention mechanism into GAN and learned the evolu-            and application of drug discovery.74 Here, we briefly discuss
tionary relationships of protein sequences, was a generalizable       several challenges and potential future directions as follows.
framework to generate protein sequences with specific func-
tions. About 24% of the generated sequences were soluble              Interpretable generative models
and showed activity comparable with the wild types, including         While generative models and other deep learning-based ap-
some highly mutated sequences. The generated sequences                proaches offer great potential, they are often essentially ‘‘black
include 119 novel structural sequence motifs, not present in          boxes’’ that require objective algorithmic interpretation of the
the training dataset, showcasing de novo generation of func-          predictions to provide confidence and actionability. Drug discov-
tional proteins for therapeutic development.                          ery is a highly complex process involving interactions between
                                                                      compounds and targets and interconnected biological systems.
CRISPR-Cas9 systems design and optimization                           Current deep generative models are limited to capturing shallow
The CRISPR-Cas9 system, consisting of a Cas9 nuclease and a           statistical correlations of the data, which cannot explain mecha-
guide RNA (gRNA), is a technology for genome editing and a tool       nisms and results, possibly misleading decisions. Thus, model
to identify targets in drug discovery (Figure 1A). Based on the       users must understand how the algorithms are constructed,
principle of complementary base pairing, gRNA guides Cas pro-         which data they rely on, and to what extent the models are reli-
tein localization to the genome and CRISPR KO (knockout).             able. It is also important for AI scientists to involve biologists
CRISPRi (interference) and CRISPRa (activation) technologies          and clinicians in experimental design and data interpretation.
then determine whether the candidate genes are the key to dis-           Models should be made interpretable.75 One way is to perturb
ease and thus a therapeutic target. The selection of gRNA se-         the input or parameters in the model and observe how the results
quences affects knockout efficacy and is essential for target         change. For example, controllable molecular generation can be
identification. Recent studies have demonstrated the power of         achieved by disentanglement, which decomposes the latent
deep learning algorithms, such as CNNs and RNNs, to design            space into interpretable and independent factors that corre-
and optimize CRISPR-Cas9 systems. Recently, Chuai et al. pro-         spond to each property,76 such as bioactivity and synthesizabil-
posed a design tool called DeepCRISPR for gRNA with high              ity. In this way, molecules with desired properties can be gener-
sensitivity and specificity, which adopts a combination of unsu-      ated. Another solution can be displaying more semantic
pervised and supervised CNNs to learn the representations of          information from the algorithm to explain the causality of the re-
gRNAs.67 DeepCRISPR can predict on-target knockout efficacy           sults. The reasoning of relationships between molecular


                                                                                Cell Reports Medicine 3, 100794, December 20, 2022 7
          ll
     OPEN ACCESS                                                                                                            Review

structures and drug-like properties may guide the construction          generative models using multimodal data may have significant
of causal graphs followed by molecule generation. Models can            advantages over unimodal counterparts since the multimodal
also be made transparent. Algorithms rationalize their prediction       data contain complementary insights.77 Current studies usually
processes in a way that a human can understand. A hierarchical          focus on the molecular structural data, and do not fully use other
generative model may better trace each step back to previous            data modalities, such as drug-target interactions, drug-disease
levels, allowing for human-computer interaction to achieve tar-         knowledge, and relevant gene expression in specific cells
geted optimization.77                                                   following drug treatment (Figure 4A). Therefore, how to make
                                                                        full use of diverse and heterogeneous biological data is a matter
Few-shot generative models                                              worth discussing. There are multiple possible solutions to this
Current AI techniques rely on learning from large amounts of            challenge. First is ‘‘modality alignment,’’ which means connect-
data. However, the available data are often quantitatively imbal-       ing all modalities with an intermediate modality. Because estab-
anced due to, e.g., privacy, security, ethics,78 or a small number      lishing relationships with molecular structures is easier, the
of patients suffering from rare diseases, leading to little clinical    structure modality is chosen as the intermediary to other modal-
data about the toxicity and poor bioactivity. Such situations           ities, such as drug-induced gene expression. We then connect
could be alleviated by machines that learn from few samples.            the structure modality with other modalities and finally align all
Combined with past knowledge, they can achieve good perfor-             modalities in the middle space. ‘‘Modality fusion,’’ which drops
mance. Here, we highlight strategies to address insufficient data.      the median modality converter, is another possibility. All modal-
   Starting from the source is the intuitive way to solve problems.     ities are directly mapped to a common latent space and
Increasing the sample size can be achieved through data                 indicated by a hybrid representation (Figure 4A). Different modal-
augmentation. Some approaches change the starting atom                  ities describing the same molecules should be closer in the mo-
and the branching order in SMILES to enrich the data, taking            dality-shared space, while the same modalities reflecting diverse
advantage of the non-uniqueness of SMILES sequences for a               molecules should be farther apart.
structure.79 Graph-based data can be varied by adding or                   The above discussion is based on training data with sufficient
removing edges using appropriate strategies,80 such as 3D con-          and complete modalities, but the reality often does not satisfy
formations.81 This can be compounded by information at                  such assumptions. To further exploit these partial data, we
different granularity (e.g., atomic, pharmacophore, and toxico-         need to consider how to complement the missing modality.
phore levels).                                                          One possible way is to generate synthetic modalities through es-
   Insufficient training data of specific targets is inevitable in de   tablished relationships between modalities covering biological
novo molecular generation, especially for peptide or protein            activities and pharmacokinetics and pharmacodynamics prop-
design. Transfer learning aims to transfer knowledge learned            erties of molecules (Figure 4B). There is an urgent need to seek
from one domain to a target domain related to the source                ways to integrate multimodal information that can generate mol-
domain, as solving data scarcity of the target domain.82 Transfer       ecules meaningfully to speed up the process of drug discovery.
learning drives molecule generation toward desired properties
commonly in a fine-tuning manner from a pre-trained model.83            Generative models from data consumer to data
The parameters obtained from the pre-trained model serve as             producer
the initialization of the specific task.                                Unprecedented provision of data is pivotal to boosting data-
   If no bioactive molecules are available, zero-shot learning,         driven drug discovery, in addition to the emergence of deep-
where a model can learn to recognize effects, or conditions,            learning algorithms and advances in high-performance compu-
that were not observed, can be employed. Zero-shot learning re-         tations based on the graphics processing unit. Pharmaceutical
quires more knowledge and alleviates the dependence on data.            companies possess vast amounts of labeled data associated
In rare diseases or orphan targets, learning compound-target in-        with their 2–3M proprietary molecules and generated from
teractions from big datasets, such as ChEMBL,12 and designing           the assays routinely run to support lead optimization. In addition,
molecules through disease-related targets instead of fitting mo-        unlabeled data can be used for training as can computationally
lecular distributions, builds on ‘‘understanding the drug-target        generated data such as from docking or molecular dynamics
interactions.’’                                                         trajectories.86
   Considering that AlphaFold has uncovered 98.5% of human                 The quantity of high-quality data87 alone does not guarantee
protein structures,84 the target-based molecule generation can          actionable decisions in drug discovery.88 For example,
be converted into a classical image captioning problem. For             leveraging a deep learning algorithm, AlphaFold predicts the
example, image is the distance map (or 3D image) for a protein          3D structure of proteins from their amino acid sequences and
and captioning is the molecular SMILES code to be generated.            multi-sequence alignments with superior performance.30 Yet
In this configuration, target-based molecule generation can             critical details of the sites of molecular recognition, the active
generally be handled with pipelines composed of a target visual         site for ligand binding or quaternary structure for protein-protein
encoder and a language model for SMILES generation.                     interaction, both vital for structure-based therapeutics design,
                                                                        remain unresolved. The affinity of the drug to the protein versus
Multimodal generative models                                            that of the substrate (or cofactor) determines its effectiveness.
The promise of successful drug discovery lies in the diversity of       Yet, thermodynamic and dynamic properties are even farther
multiple data modalities that offer complementary perspectives          from being routinely deployed in deep-learning models for drug
and enable triangulating the evidence for discovery.85 Deep             design, despite their recognized importance. Free energy


8 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                                             ll
Review                                                                                                                                 OPEN ACCESS



 A




 B




Figure 4. A proposed multimodal generative model in the drug discovery applications
(A) A hybrid data model can fully capture diverse information during drug design, including chemical, drug-target interactions, drug-disease knowledge, and
disease-relevant expression of target (protein/gene).
(B) A multimodal generative model can consider various drug discovery pipeline components to increase likelihood of success of clinical trials. ADME-Tox,
absorption, distribution, metabolism, and excretion-toxicity; IC50, half-maximal inhibitory concentration.



calculations are frequently applied in lead optimization with a                tem in configuration around its initial state, lacking conforma-
manageable size (>100 s) of molecules, and, recently, pro-                    tional sampling.89
tein-ligand binding kinetics have attracted attention in medicinal                In this regard, a considerable effort employing deep-learning
chemistry. However, the protein-ligand binding/unbinding dy-                   methods has been focused on enhanced samplings for extract-
namics is impractical to observe even in a long trajectory                     ing the free energy surface and kinetics, computing thermody-
(ms) from conventional molecular dynamics due to transition                   namics variables, constructing coarse-grained models, and
states separated by high energy barriers, thus locking the sys-                generative modeling for molecular structure sampling.90 For


                                                                                           Cell Reports Medicine 3, 100794, December 20, 2022 9
          ll
     OPEN ACCESS                                                                                                                     Review

example, a VAE-based generative network was employed to              and federated learning,74,107,108 will accelerate data sharing
learn low-dimensional, non-linear embeddings by reconstruct-         among industries, academics, governments, and health care
ing time-lagged conformations, revealing the slow dynamics           systems for drug development. For example, a recent platform
from the stochastic protein motions.91 With a modified VAE in        called collaborative Profile-QSAR74 developed collaborative
another example, weighted reaction coordinates optimized by          models from previously reported biological assays to broaden
maximizing a predictive information bottleneck framework can         the domain of applicability without sharing any of the training
efficiently guide a biased simulation for capturing rare events in   data, offering a way to address data scarcity.
a short trajectory as well as calculating free energy and               In summary, recent advances triggered by the rapidly growing
kinetics.92                                                          deep generative molecular design have brought new momentum
   Generative networks combined with molecular simulations           for drug discovery, including the production and optimization of
solidly rooted in physics, could provide not only meaningful in-     small molecules and macromolecules. However, the bottlenecks
sights but also an invaluable framework for producing statisti-      of AI technologies, such as lack of or limited interpretability of the
cally reliable protein dynamics data for drug discovery,             model, inaccessibility, and lack of availability of high-quality
including COVID-19.93 Still, in its infancy, it poses open ques-     data, currently restrict their application and affect their perfor-
tions, including some related to applications of generative          mance. There is a critical need to further develop and evaluate
modeling, e.g., accurate and efficient force field parameteriza-     intelligent generative models in realistic real-world drug discov-
tion, enhanced sampling for kinetic modeling, and scalable           ery contexts in order for deep learning to reach its full potential.
generative modeling for a biological system. While current           Under such developments, the intelligent generative model par-
drug discovery is primarily devoted to small-molecule systems        adigms will have the potential to transform from theoretical
due to the data of proteins is severely limited, once the protein    research to practical generation of therapeutics and provide
conformational dynamics data become more feasible, drug              easy-to-use toolkits for chemists and chemistry modelers in their
design would be driven toward enhanced safety and                    daily work.
effectivity.
                                                                     ACKNOWLEDGMENTS

Conclusions and outlook                                              This project has been funded in whole or in part with federal funds from the Na-
Drug discovery platforms are becoming increasingly industrial-       tional Cancer Institute, National Institutes of Health, under contract number
ized with the ability to both consume and generate big data using    HHSN261201500003I (to R.N.). This research was supported (in part) by the
                                                                     Intramural Research Program of the NIH, National Cancer Institute, and Center
AI to drive new molecule design.94 Ageing,95,96 Alzheimer’s
                                                                     for Cancer Research to R.N. This project was supported by the IBM-Cleveland
disease,97,98 COVID-19,6,65,93 antimicrobial resistance,9 and de-    Clinic Accelerator Initiative to F.C. and W.C.
velopments assisting the diagnosis and therapeutics of the
COVID-19 pandemic6,99–101 provide examples. These suc-               AUTHOR CONTRIBUTIONS
cesses encourage us to embrace the challenges in further opti-
mization and validation of AI approaches in medical applications.    F.C. conceived the manuscript. X.Z., F.C., F.W., J.T., F.C.L., S.K., W.C., and
Increased enterprise architecture and infrastructure, including      E.F.F. contributed to critical discussion. X.Z. drafted the manuscript. X.Z.,
                                                                     F.C., Y.L., S.K, W.C., and R.N. critically revised the manuscript.
exascale computing,102 quantum computers,103,104 hardware,
and connectivity, are a priority in drug discovery data strategies
                                                                     DECLARATION OF INTERESTS
in industries, academia, and governments. Strong data steward-
ship practices enable the realization of interoperability and        E.F.F. has a CRADA arrangement with ChromaDex (USA) and is consultant to
adherence to standards. Three rules have been highly                 Aladdin Healthcare Technologies (UK and Germany), the Vancouver Dementia
recommended:                                                         Prevention Centre (Canada), Intellectual Labs (Norway), and MindRank AI
                                                                     (China). The content of this publication does not necessarily reflect the views
   1. Data stewardship must ensure that data ownership rights        or policies of the Department of Health and Human Services, nor does mention
      (which lays the groundwork for data-sharing models) are        of trade names, commercial products, or organizations imply endorsement by
      operationalized and considered for data acquisition, use,      the US Government. S.K. and W.C. are employees of IBM TJ Watson Research
                                                                     Center. The other authors declare no competing interests.
      and distribution practices.
   2. Representative data (including diverse chemical and
      target coverage) is critical to ensuring the absence of        REFERENCES

      data biases to allow deep learning models to cover a
                                                                       1. Avorn, J. (2015). The $2.6 billion pill–methodologic and policy consider-
      wide range of applications.                                         ations. N. Engl. J. Med. 372, 1877–1879.
   3. Big data’s volume, variety, velocity, and veracity (4Vs)         2. Fleming, N. (2018). How artificial intelligence is changing drug discovery.
      require automated and rigorous data harmonization and               Nature 557, S55–S57.
      validation.                                                      3. Schu€tt, K.T., Gastegger, M., Tkatchenko, A., M€
                                                                                                                         uller, K.R., and Maurer,
                                                                          R.J. (2019). Unifying machine learning and quantum chemistry with a
  Data harmonization and validation from diverse biological               deep neural network for molecular wavefunctions. Nat. Commun. 10,
endpoints and different assays can ensure data quality                    5024.
(completeness, consistency, integrity, fairness, and transpar-         4. Zeng, X., Zhu, S., Lu, W., Liu, Z., Huang, J., Zhou, Y., Fang, J., Huang, Y.,
ency) and data accuracy. In addition, advanced data-sharing               Guo, H., Li, L., et al. (2020). Target identification among known drugs by
and model-learning strategies, such as swarm learning105,106              deep learning from heterogeneous networks. Chem. Sci. 11, 1775–1797.



10 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                                                        ll
Review                                                                                                                                            OPEN ACCESS


 5. Hie, B., Zhong, E.D., Berger, B., and Bryson, B. (2021). Learning the lan-        23. Mahmoud, A.H., Masters, M.R., Yang, Y., and Lill, M.A. (2020). Eluci-
    guage of viral evolution and escape. Science 371, 284–288.                            dating the multiple roles of hydration for accurate protein-ligand binding
 6. Zhou, Y., Wang, F., Tang, J., Nussinov, R., and Cheng, F. (2020). Artificial          prediction via deep learning. Commun. Chem. 3, 19.
    intelligence in COVID-19 drug repurposing. Lancet. Digit. Health 2, e667–         24. Jones, D., Kim, H., Zhang, X., Zemla, A., Stevenson, G., Bennett, W.F.D.,
    e676.                                                                                 Kirshner, D., Wong, S.E., Lightstone, F.C., and Allen, J.E. (2021).
 7. Schneider, P., Walters, W.P., Plowright, A.T., Sieroka, N., Listgarten, J.,           Improved protein–ligand binding affinity prediction with structure-based
    Goodnow, R.A., Jr., Fisher, J., Jansen, J.M., Duca, J.S., Rush, T.S., et al.          deep fusion inference. J. Chem. Inf. Model. 61, 1583–1592.
    (2020). Rethinking drug design in the artificial intelligence era. Nat. Rev.      25. Xu, M., Wang, W., Luo, S., Shi, C., Bengio, Y., Gomez-Bombarelli, R., and
    Drug Discov. 19, 353–364.                                                             Tang, J. (2021). An end-to-end framework for molecular conformation
 8. Riesselman, A.J., Ingraham, J.B., and Marks, D.S. (2018). Deep genera-                generation via bilevel programming. In International Conference on Ma-
    tive models of genetic variation capture the effects of mutations. Nat.               chine Learning (PMLR), pp. 11537–11547.
    Methods 15, 816–822.                                                              26. Shi, C., Luo, S., Xu, M., and Tang, J. (2021). Learning gradient fields for
 9. Stokes, J.M., Yang, K., Swanson, K., Jin, W., Cubillos-Ruiz, A., Donghia,             molecular conformation generation. In International Conference on Ma-
    N.M., MacNair, C.R., French, S., Carfrae, L.A., Bloom-Ackermann, Z.,                  chine Learning (PMLR), pp. 9558–9568.
    et al. (2020). A deep learning approach to antibiotic discovery. Cell             27. Axelrod, S., and Gómez-Bombarelli, R. (2022). GEOM, energy-annotated
    181, 475–483.                                                                         molecular conformations for property prediction and molecular genera-
10. Gómez-Bombarelli, R., Wei, J.N., Duvenaud, D., Hernández-Lobato,                    tion. Sci. Data 9, 185–214.
    J.M., Sánchez-Lengeling, B., Sheberla, D., Aguilera-Iparraguirre, J., Hir-       28. Imrie, F., Hadfield, T.E., Bradley, A.R., and Deane, C.M. (2021). Deep
    zel, T.D., Adams, R.P., and Aspuru-Guzik, A. (2018). Automatic chemical               generative design with 3D pharmacophoric constraints. Chem. Sci. 12,
    design using a data-driven continuous representation of molecules. ACS                14577–14589.
    Cent. Sci. 4, 268–276.
                                                                                      29. Li, Y., Pei, J., and Lai, L. (2021). Structure-based de novo drug design us-
11. Irwin, J.J., Tang, K.G., Young, J., Dandarchuluun, C., Wong, B.R., Khur-              ing 3D deep generative models. Chem. Sci. 12, 13664–13675.
    elbaatar, M., Moroz, Y.S., Mayfield, J., and Sayle, R.A. (2020). ZINC20-A
                                                                                      30. Jumper, J., Evans, R., Pritzel, A., Green, T., Figurnov, M., Ronneberger,
    free ultralarge-scale chemical database for ligand discovery. J. Chem.
                                                                                          O., Tunyasuvunakool, K., Bates, R.,    Zı́dek, A., Potapenko, A., et al.
    Inf. Model. 60, 6065–6073.
                                                                                          (2021). Highly accurate protein structure prediction with AlphaFold. Na-
12. Gaulton, A., Bellis, L.J., Bento, A.P., Chambers, J., Davies, M., Hersey,             ture 596, 583–589.
    A., Light, Y., McGlinchey, S., Michalovich, D., Al-Lazikani, B., and Over-
                                                                                      31. Sun, Z., Zhu, Q., Mou, L., Xiong, Y., Li, G., and Zhang, L. (2019). A
    ington, J.P. (2012). ChEMBL: a large-scale bioactivity database for drug
                                                                                          grammar-based structural cnn decoder for code generation. Proc.
    discovery. Nucleic Acids Res. 40, D1100–D1107.
                                                                                          AAAI Conf. Artif. Intell. 33, 7055–7062.
13. Ruddigkeit, L., van Deursen, R., Blum, L.C., and Reymond, J.L. (2012).
    Enumeration of 166 billion organic small molecules in the chemical uni-           32. Hadjeres, G., and Nielsen, F. (2020). Enforcing unary constraints in
    verse database GDB-17. J. Chem. Inf. Model. 52, 2864–2875.                            sequence generation, with application to interactive music generation.
                                                                                          Neural Comput. Appl. 32, 995–1005.
14. Patel, H., Ihlenfeldt, W.D., Judson, P.N., Moroz, Y.S., Pevzner, Y., Peach,
    M.L., Delannée, V., Tarasova, N.I., and Nicklaus, M.C. (2020). SAVI,             33. Hochreiter, S., and Schmidhuber, J. (1997). Long short-term memory.
    in silico generation of billions of easily synthesizable compounds through            Neural Comput. 9, 1735–1780.
    expert-system type rules. Sci. Data 7, 384.                                       34. Cho, K., Merrienboer, B.V., Gulcehre, C., Bahdanau, D., Bougares, F.,
15. Hoffmann, T., and Gastreich, M. (2019). The next level in chemical space              Schwenk, H., and Bengio, Y. (2014). Learning phrase representations us-
    navigation: going far beyond enumerable compound libraries. Drug Dis-                 ing RNN encoder-decoder for statistical machine translation. In Proceed-
    cov. Today 24, 1148–1156.                                                             ings of the 2014 Conference on Empirical Methods in Natural Language
                                                                                          Processing, EMNLP 2014, October 25-29, 2014, Doha, Qatar (ACL). A
16. Berman, H.M., Westbrook, J., Feng, Z., Gilliland, G., Bhat, T.N., Weissig,
                                                                                          meeting of SIGDAT, a special interest Group of the ACL 1724-1734.
    H., Shindyalov, I.N., and Bourne, P.E. (2000). The protein Data Bank. Nu-
    cleic Acids Res. 28, 235–242.                                                     35. Brown, N., Fiscato, M., Segler, M.H.S., and Vaucher, A.C. (2019). Guaca-
                                                                                          Mol: benchmarking models for de novo molecular design. J. Chem. Inf.
17. Weininger, D. (1988). A chemical language and information system. 1.
                                                                                          Model. 59, 1096–1108.
    Introduction to methodology and encoding rules. J. Chem. Inf. Model.
    28, 31–36.                                                                        36. Mita, G., Filippone, M., and Michiardi, P. (2021). An identifiable double
                                                                                          VAE for disentangled representations. In International Conference on
18. Schwalbe-Koda, D., and Gómez-Bombarelli, R. (2020). Generative
                                                                                          Machine Learning (PMLR), pp. 7769–7779.
    models for automatic chemical design. In Machine Learning Meets
    Quantum Physics (Springer), pp. 445–467.                                          37. Goodfellow, I., Pouget-Abadie, J., Mirza, M., Xu, B., Warde-Farley, D.,
                                                                                          Ozair, S., Courville, A., and Bengio, Y. (2020). Generative adversarial net-
19. Gupta, N., Mangal, N., and Biswas, S. (2005). Evolution and similarity
                                                                                          works. Commun. ACM 63, 139–144.
    evaluation of protein structures in contact map space. Proteins 59,
    196–204.                                                                          38. Rezende, D., and Mohamed, S. (2015). Variational inference with normal-
                                                                                          izing flows. In International Conference on Machine Learning (PMLR),
20. David, L., Thakkar, A., Mercado, R., and Engkvist, O. (2020). Molecular
                                                                                          pp. 1530–1538.
    representations in AI-driven drug discovery: a review and practical guide.
    J. Cheminform. 12, 56.                                                            39. Zang, C., and Wang, F. (2020). MoFlow: an invertible flow model for
                                                                                          generating molecular graphs. In Proceedings of the 26th ACM SIGKDD
21. Gainza, P., Sverrisson, F., Monti, F., Rodolà, E., Boscaini, D., Bronstein,
                                                                                          International Conference on Knowledge Discovery & Data Mining,
    M.M., and Correia, B.E. (2020). Deciphering interaction fingerprints from
                                                                                          pp. 617–626.
    protein molecular surfaces using geometric deep learning. Nat. Methods
    17, 184–192.                                                                      40. Silver, D., Schrittwieser, J., Simonyan, K., Antonoglou, I., Huang, A.,
22. Wójcikowski, M., Kukie1ka, M., Stepniewska-Dziubinska, M.M., and                     Guez, A., Hubert, T., Baker, L., Lai, M., Bolton, A., et al. (2017). Mastering
    Siedlecki, P. (2019). Development of a protein–ligand extended connec-                the game of go without human knowledge. nature 550, 354–359.
    tivity (PLEC) fingerprint and its application for binding affinity predictions.   41. Popova, M., Isayev, O., and Tropsha, A. (2018). Deep reinforcement
    Bioinformatics 35, 1334–1341.                                                         learning for de novo drug design. Sci. Adv. 4, eaap7885.



                                                                                                Cell Reports Medicine 3, 100794, December 20, 2022 11
            ll
      OPEN ACCESS                                                                                                                                       Review
 42. Ertl, P., and Schuffenhauer, A. (2009). Estimation of synthetic accessi-          60. Cadow, J., Born, J., Manica, M., Oskooei, A., and Rodrı́guez Martı́nez, M.
     bility score of drug-like molecules based on molecular complexity and                 (2020). A web service for interpretable anticancer compound sensitivity
     fragment contributions. J. Cheminform. 1, 8.                                          prediction. Nucleic Acids Res. 48, W502–W508.
 43. Wang, J., Xu, P., Hao, Y., Yu, T., Liu, L., Song, Y., and Li, Y. (2021). Multi-   61. Born, J., Huynh, T., Stroobants, A., Cornell, W.D., and Manica, M. (2021).
     constraint molecular generation based on conditional transformer,                     Active site sequence representations of human kinases outperform full
     knowledge distillation and reinforcement learning. BMC Cancer 21,                     sequence representations for affinity prediction and inhibitor generation:
     914–922.                                                                              3D effects in a 1D model. J. Chem. Inf. Model. 62, 240–257.
 44. Gottipati, S.K., Sattarov, B., Niu, S., Pathak, Y., Wei, H., Liu, S., Thomas,     62. Ghosh, D., Veeraraghavan, B., Elangovan, R., and Vivekanandan, P.
     K.M.J., Blackburn, S., Coley, C.W., Tang, J., et al. (2020). Learning to              (2020). Antibiotic resistance and epigenetics: more to it than meets the
     navigate the synthetically accessible chemical space using reinforce-                 eye. Antimicrob. Agents Chemother. 64. 022255-e19.
     ment learning. In International Conference on Machine Learning                    63. Arjovsky, M., Chintala, S., and Bottou, L. (2017). Wasserstein generative
     (PMLR), pp. 3668–3679.                                                                adversarial networks. In International Conference on Machine Learning
 45. Kitchen, D.B., Decornez, H., Furr, J.R., and Bajorath, J. (2004). Docking             (PMLR), pp. 214–223.
     and scoring in virtual screening for drug discovery: methods and applica-         64. Das, P., Sercu, T., Wadhawan, K., Padhi, I., Gehrmann, S., Cipcigan, F.,
     tions. Nat. Rev. Drug Discov. 3, 935–949.                                             Chenthamarakshan, V., Strobelt, H., Dos Santos, C., Chen, P.Y., et al.
                                   €ller, K., and Alanine, A.I. (2003). Hit and
 46. Bleicher, K.H., Böhm, H.J., Mu                                                       (2021). Accelerated antimicrobial discovery via deep generative models
     lead generation: beyond high-throughput screening. Nat. Rev. Drug Dis-                and molecular dynamics simulations. Nat. Biomed. Eng. 5, 613–623.
     cov. 2, 369–378.                                                                  65. Linsky, T.W., Vergara, R., Codina, N., Nelson, J.W., Walker, M.J., Su, W.,
 47. Chen, H., Engkvist, O., Wang, Y., Olivecrona, M., and Blaschke, T. (2018).            Barnes, C.O., Hsiang, T.Y., Esser-Nobis, K., Yu, K., et al. (2020). De novo
     The rise of deep learning in drug discovery. Drug Discov. Today 23,                   design of potent and resilient hACE2 decoys to neutralize SARS-CoV-2.
     1241–1250.                                                                            Science 370, 1208–1214.
 48. Dai, H., Tian, Y., Dai, B., Skiena, S., and Song, L. (2018). Syntax-directed      66. Repecka, D., Jauniskis, V., Karpus, L., Rembeza, E., Rokaitis, I., Zrimec,
     variational autoencoder for molecule generation. In Proceedings of the                J., Poviloniene, S., Laurynenas, A., Viknander, S., Abuajwa, W., et al.
     International Conference on Learning Representations.                                 (2021). Expanding functional protein sequence spaces using generative
 49. Jin, W., Barzilay, R., and Jaakkola, T. (2018). Junction tree variational au-         adversarial networks. Nat. Mach. Intell. 3, 324–333.
     toencoder for molecular graph generation. In International Conference on          67. Chuai, G., Ma, H., Yan, J., Chen, M., Hong, N., Xue, D., Zhou, C., Zhu, C.,
     Machine Learning (PMLR), pp. 2323–2332.                                               Chen, K., Duan, B., et al. (2018). DeepCRISPR: optimized CRISPR guide
 50. Tolstikhin, I., Bousquet, O., Gelly, S., and Schölkopf, B. (2018). Wasser-           RNA design by deep learning. Genome Biol. 19, 80.
     stein auto-encoders. In 6th International Conference on Learning Repre-           68. Casini, A., Olivieri, M., Petris, G., Montagna, C., Reginato, G., Maule, G.,
     sentations (ICLR).                                                                    Lorenzin, F., Prandi, D., Romanel, A., Demichelis, F., et al. (2018). A highly
 51. Jacobs, S.A., Moon, T., McLoughlin, K., Jones, D., Hysom, D., Ahn, D.H.,              specific SpCas9 variant is identified by in vivo screening in yeast. Nat.
     Gyllenhaal, J., Watson, P., Lightstone, F.C., Allen, J.E., et al. (2021).             Biotechnol. 36, 265–271.
     Enabling rapid COVID-19 small molecule drug design through scalable               69. Wang, D., Zhang, C., Wang, B., Li, B., Wang, Q., Liu, D., Wang, H., Zhou,
     deep learning of generative models. Int. J. High Perform. Comput.                     Y., Shi, L., Lan, F., and Wang, Y. (2019). Optimized CRISPR guide RNA
     Appl. 35, 469–482.                                                                    design for two high-fidelity Cas9 variants by deep learning. Nat. Com-
 52. Kuznetsov, M., and Polykovskiy, D. (2021). MolGrow: a graph normal-                   mun. 10, 4284–4314.
     izing flow for hierarchical molecular generation. Proc. AAAI Conf. Artif. In-     70. Gelijns, A.C. (1989). Institute of Medicine Committee on Technological
     tell. 35, 8226–8234.                                                                  Innovation in, M. Technological Innovation: Comparing Development of
 53. Méndez-Lucio, O., Baillif, B., Clevert, D.-A., Rouquié, D., and Wichard, J.         Drugs, Devices, and Procedures in Medicine (National Academies
     (2020). De novo generation of hit-like molecules from gene expression                 Press).
     signatures using artificial intelligence. Nat. Commun. 11, 1–10.                  71. Austin, C.P. (2021). Opportunities and challenges in translational sci-
 54. Zhavoronkov, A., Ivanenkov, Y.A., Aliper, A., Veselov, M.S., Aladinskiy,              ence. Clin. Transl. Sci. 14, 1629–1647.
     V.A., Aladinskaya, A.V., Terentiev, V.A., Polykovskiy, D.A., Kuznetsov,           72. AlQuraishi, M., and Sorger, P.K. (2021). Differentiable biology: using deep
     M.D., Asadulaev, A., et al. (2019). Deep learning enables rapid identifica-           learning for biophysics-based and data-driven modeling of molecular
     tion of potent DDR1 kinase inhibitors. Nat. Biotechnol. 37, 1038–1040.                mechanisms. Nat. Methods 18, 1169–1180.
 55. Jin, W., Barzilay, R., and Jaakkola, T. (2020). Multi-objective molecule          73. Bender, A., and Cortes-Ciriano, I. (2021). Artificial intelligence in drug dis-
     generation using interpretable substructures. In International Conference             covery: what is realistic, what are illusions? Part 2: a discussion of chem-
     on Machine Learning (PMLR), pp. 4849–4859.                                            ical and biological data. Drug Discov. Today 26, 1040–1052.
 56. Beker, W., Wo1os, A., Szymku  c, S., and Grzybowski, B.A. (2020). Mini-          74. Martin, E.J., and Zhu, X.W. (2021). Collaborative profile-QSAR: a natural
     mal-uncertainty prediction of general drug-likeness based on Bayesian                 platform for building collaborative models among competing companies.
     neural networks. Nat. Mach. Intell. 2, 457–465.                                       J. Chem. Inf. Model. 61, 1603–1616.
 57. Jin, W., Yang, K., Barzilay, R., and Jaakkola, T.S. (2019). Learning multi-       75. Weber, J.K., Morrone, J.A., Bagchi, S., Pabon, J.D.E., Kang, S.G.,
     modal graph-to-graph translation for molecule optimization. In 7th Inter-             Zhang, L., and Cornell, W.D. (2022). Simplified, interpretable graph con-
     national Conference on Learning Representations, ICLR 2019, New Or-                   volutional neural networks for small molecule activity prediction.
     leans, LA, USA, May 6-9, 2019 (OpenReview.net).                                       J. Comput. Aided Mol. Des. 36, 391–404.
 58. Zhu, J.-Y., Park, T., Isola, P., and Efros, A.A. (2017). Unpaired image-to-       76. Higgins, I., Matthey, L., Pal, A., Burgess, C., Glorot, X., Botvinick, M., Mo-
     image translation using cycle-consistent adversarial networks. In Pro-                hamed, S., and Lerchner, A. (2017). Beta-VAE: learning basic visual
     ceedings of the IEEE International Conference on Computer Vision,                     concepts with a constrained variational framework. In 5th International
     pp. 2223–2232.                                                                        Conference on Learning Representations, ICLR 2017, Toulon, France,
 59. Maziarka, q., Pocha, A., Kaczmarczyk, J., Rataj, K., Danel, T., and                   April 24-26, 2017, Conference Track Proceedings (OpenReview.net).
     Warcho1, M. (2020). Mol-CycleGAN: a generative model for molecular                77. Manica, M., Oskooei, A., Born, J., Subramanian, V., Sáez-Rodrı́guez, J.,
     optimization. J. Cheminform. 12, 2–18.                                                and Rodrı́guez Martı́nez, M. (2019). Toward explainable anticancer



12 Cell Reports Medicine 3, 100794, December 20, 2022
                                                                                                                                                          ll
Review                                                                                                                                              OPEN ACCESS


    compound sensitivity prediction via multimodal attention-based convo-                   et al. (2022). Synthon-based ligand discovery in virtual libraries of over
    lutional encoders. Mol. Pharm. 16, 4797–4806.                                           11 billion compounds. Nature 601, 452–459.
78. Wang, Y., Yao, Q., Kwok, J.T., and Ni, L.M. (2020). Generalizing from a             95. Aman, Y., Frank, J., Lautrup, S.H., Matysek, A., Niu, Z., Yang, G., Shi, L.,
    few examples: a survey on few-shot learning. ACM Comput. Surv. 53,                      Bergersen, L.H., Storm-Mathisen, J., Rasmussen, L.J., et al. (2020). The
    1–34.                                                                                   NAD(+)-mitophagy axis in healthy longevity and in artificial intelligence-
79. Arús-Pous, J., Johansson, S.V., Prykhodko, O., Bjerrum, E.J., Tyrchan,                 based clinical applications. Mech. Ageing Dev. 185, 111194.
    C., Reymond, J.L., Chen, H., and Engkvist, O. (2019). Randomized
                                                                                        96. Mkrtchyan, G.V., Abdelmohsen, K., Andreux, P., Bagdonaite, I., Barzilai,
    SMILES strings improve the quality of molecular generative models.
                                                                                            N., Brunak, S., Cabreiro, F., de Cabo, R., Campisi, J., Cuervo, A.M., et al.
    J. Cheminform. 11, 71.
                                                                                            (2020). Ardd 2020: from aging mechanisms to interventions. Aging
80. Zhao, T., Liu, Y., Neves, L., Woodford, O., Jiang, M., and Shah, N. (2021).             (Albany NY) 12, 24484–24503.
    Data augmentation for graph neural networks. Proc. AAAI Conf. Artif. In-
                                                                                        97. Fang, J., Zhang, P., Zhou, Y., Chiang, C.W., Tan, J., Hou, Y., Stauffer, S.,
    tell. 35, 11015–11023.
                                                                                            Li, L., Pieper, A.A., Cummings, J., and Cheng, F. (2021). Endophenotype-
81. Hemmerich, J., Asilar, E., and Ecker, G.F. (2020). COVER: conformational                based in-silico network medicine discovery combined with insurance re-
    oversampling as data augmentation for molecules. J. Cheminform. 12, 18.                 cords data mining identifies sildenafil as a candidate drug for Alzheimer’s
82. Zhuang, F., Qi, Z., Duan, K., Xi, D., Zhu, Y., Zhu, H., Xiong, H., and He, Q.           disease. Nat. Aging 1, 1175–1188.
    (2021). A comprehensive survey on transfer learning. Proc. IEEE 109,
                                                                                        98. Taubes, A., Nova, P., Zalocusky, K.A., Kosti, I., Bicak, M., Zilberter, M.Y.,
    43–76.
                                                                                            Hao, Y., Yoon, S.Y., Oskotsky, t., Pineda, S., et al. (2021). Experimental
83. Segler, M.H.S., Kogej, T., Tyrchan, C., and Waller, M.P. (2018). Gener-                 and real-world evidence supporting the computational repurposing of
    ating focused molecule libraries for drug discovery with recurrent neural               bumetanide for APOE4-related Alzheimer’s disease. Nat. Aging 1,
    networks. ACS Cent. Sci. 4, 120–131.                                                    932–947.
                                                                      
84. Tunyasuvunakool, K., Adler, J., Wu, Z., Green, T., Zielinski, M., Zı́dek, A.,
                                                                                        99. Zhou, Y., Hou, Y., Shen, J., Huang, Y., Martin, W., and Cheng, F. (2020).
    Bridgland, A., Cowie, A., Meyer, C., Laydon, A., et al. (2021). Highly ac-
                                                                                            Network-based drug repurposing for novel coronavirus 2019-nCoV/
    curate protein structure prediction for the human proteome. Nature
                                                                                            SARS-CoV-2. Cell Discov. 6, 14.
    596, 590–596.
85. Luo, Y., Eran, A., Palmer, N., Avillach, P., Levy-Moonshine, A., Szolovits,        100. Zhou, Y., Hou, Y., Shen, J., Mehra, R., Kallianpur, A., Culver, D.A., Gack,
    P., and Kohane, I.S. (2020). A multidimensional precision medicine                      M.U., Farha, S., Zein, J., Comhair, S., et al. (2020). A network medicine
    approach identifies an autism subtype characterized by dyslipidemia.                    approach to prediction and population-based validation of disease man-
    Nat. Med. 26, 1375–1379.                                                                ifestations and drug repurposing for COVID-19. PLoS Biol. 18, e3000970.

86. Bayarri, G., Hospital, A., and Orozco, M. (2021). 3dRS, a web-based tool           101. Galindez, G., Matschinske, J., Rose, T.D., Sadegh, S., Salgado-Albarrán,
    to share interactive representations of 3D biomolecular structures and                  M., Späth, J., Baumbach, J., and Pauling, J.K. (2021). Lessons from the
    molecular dynamics trajectories. Front. Mol. Biosci. 8, 726232.                         COVID-19 pandemic for advancing computational drug repurposing
87. Nigam, A., Pollice, R., Hurley, M.F.D., Hickman, R.J., Aldeghi, M., Yoshi-              strategies. Nat. Comput. Sci. 1, 33–41.
    kawa, N., Chithrananda, S., Voelz, V.A., and Aspuru-Guzik, A. (2021). As-          102. Nussinov, R., Jang, H., Nir, G., Tsai, C.J., and Cheng, F. (2021). A new
    signing confidence to molecular property prediction. Expert Opin. Drug                  precision medicine initiative at the dawn of exascale computing. Signal
    Discov. 16, 1009–1023.                                                                  Transduct. Target. Ther. 6, 3.
88. Bender, A., and Cortés-Ciriano, I. (2021). Artificial intelligence in drug dis-   103. Abbott, A. (2021). Quantum computers to explore precision oncology.
    covery: what is realistic, what are illusions? Part 1: ways to make an                  Nat. Biotechnol. 39, 1324–1325.
    impact, and why we are not there yet. Drug Discov. Today 26, 511–524.
                                                                                       104. Satzinger, K.J., Liu, Y.J., Smith, A., Knapp, C., Newman, M., Jones, C.,
89. Allison, J.R. (2020). Computational methods for exploring protein confor-
                                                                                            Chen, Z., Quintana, C., Mi, X., Dunsworth, A., et al. (2021). Realizing to-
    mations. Biochem. Soc. Trans. 48, 1707–1724.
                                                                                            pologically ordered states on a quantum processor. Science 374,
90. Noé, F., Tkatchenko, A., M€
                               uller, K.R., and Clementi, C. (2020). Machine                1237–1241.
    learning for molecular simulation. Annu. Rev. Phys. Chem. 71, 361–390.
                                                                                       105. Warnat-Herresthal, S., Schultze, H., Shastry, K.L., Manamohan, S., Mu-
91. Wehmeyer, C., and Noé, F. (2018). Time-lagged autoencoders: deep
                                                                                            kherjee, S., Garg, V., Sarveswara, R., Händler, K., Pickkers, P., Aziz, N.A.,
    learning of slow collective variables for molecular kinetics. J. Chem.
                                                                                            et al. (2021). Swarm Learning for decentralized and confidential clinical
    Phys. 148, 241703.
                                                                                            machine learning. Nature 594, 265–270.
92. Wang, Y., Ribeiro, J.M.L., and Tiwary, P. (2019). Past-future information
                                                                                       106. Ferrer, E.C., Hardjono, T., Pentland, A., and Dorigo, M. (2021). Secure
    bottleneck for sampling molecular reaction coordinate simultaneously
                                                                                            and secret cooperation in robot swarms. Sci. Robot. 6, eabf1538.
    with thermodynamics and kinetics. Nat. Commun. 10, 3573.
93. Sztain, T., Ahn, S.H., Bogetti, A.T., Casalino, L., Goldsmith, J.A., Seitz, E.,    107. Chen, S., Xue, D., Chuai, G., Yang, Q., and Liu, Q. (2021). A federated
    McCool, R.S., Kearns, F.L., Acosta-Reyes, F., Maji, S., et al. (2021). A                learning-based QSAR prototype for collaborative drug discovery. Bioin-
    glycan gate controls opening of the SARS-CoV-2 spike protein. Nat.                      formatics 36, 5492–5498.
    Chem. 13, 963–968.                                                                 108. Rieke, N., Hancox, J., Li, W., Milletarı̀, F., Roth, H.R., Albarqouni, S., Ba-
94. Sadybekov, A.A., Sadybekov, A.V., Liu, Y., Iliopoulos-Tsoutsouvas, C.,                  kas, S., Galtier, M.N., Landman, B.A., Maier-Hein, K., et al. (2020). The
    Huang, X.P., Pickett, J., Houser, B., Patel, N., Tran, N.K., Tong, F.,                  future of digital health with federated learning. NPJ Digit. Med. 3, 119.




                                                                                                  Cell Reports Medicine 3, 100794, December 20, 2022 13
