                                                                                                                                          TECHNOLOGY AND CODE
                                                                                                                                         published: 18 December 2020
                                                                                                                                       doi: 10.3389/fphar.2020.565644




                                           Molecular Sets (MOSES): A
                                           Benchmarking Platform for Molecular
                                           Generation Models
                                           Daniil Polykovskiy 1*, Alexander Zhebrak 1, Benjamin Sanchez-Lengeling 2,
                                           Sergey Golovanov 3, Oktai Tatanov 3, Stanislav Belyaev 3, Rauf Kurbanov 3,
                                           Aleksey Artamonov 3, Vladimir Aladinskiy 1, Mark Veselov 1, Artur Kadurin 1,
                                           Simon Johansson 4, Hongming Chen 4, Sergey Nikolenko 1,3,5*, Alán Aspuru-Guzik 6,7,8,9*
                                           and Alex Zhavoronkov 1*
                                           1
                                             Insilico Medicine Hong Kong Ltd., Pak Shek Kok, Hong Kong, 2Chemistry and Chemical Biology Department, Harvard University,
                                           Cambridge, MA, United States, 3Neuromation OU, Tallinn, Estonia, 4Molecular AI, DiscoverySciences, R&D, AstraZeneca,
                                           Gothenburg, Sweden, 5Computer Science Department, National Research University Higher School of Economics, St.
                        Edited by:         Petersburg, Russia, 6Chemical Physics Theory Group, Department of Chemistry, University of Toronto, Toronto, ON, Canada,
                                           7
                     Jianxun Ding,           Department of Computer Science, University of Toronto, Toronto, ON, Canada, 8CIFAR AI Chair, Vector Institute for Artiﬁcial
Chinese Academy of Sciences, China         Intelligence, Toronto, ON, Canada, 9Lebovic Fellow, Canadian Institute for Advanced Research (CIFAR), Toronto, ON, Canada

                       Reviewed by:
                  Nazareno Paolocci,       Generative models are becoming a tool of choice for exploring the molecular space. These
            Johns Hopkins University,
                        United States
                                           models learn on a large training dataset and produce novel molecular structures with
                           Felix Zhou,     similar properties. Generated structures can be utilized for virtual screening or training
University of Oxford, United Kingdom
                                           semi-supervized predictive models in the downstream tasks. While there are plenty of
                 *Correspondence:
                                           generative models, it is unclear how to compare and rank them. In this work, we introduce
                    Daniil Polykovskiy
                   daniil@insilico.com     a benchmarking platform called Molecular Sets (MOSES) to standardize training and
                    Alex Zhavoronkov       comparison of molecular generative models. MOSES provides training and testing
                    alex@insilico.com
                   Alán Aspuru-Guzik
                                           datasets, and a set of metrics to evaluate the quality and diversity of generated
                    alan@aspuru.com        structures. We have implemented and compared several molecular generation models
                    Sergey Nikolenko
                                           and suggest to use our results as reference points for further advancements in generative
               snikolenko@gmail.com
                                           chemistry research. The platform and source code are available at https://github.com/
                    Specialty section:     molecularsets/moses.
         This article was submitted to
          Translational Pharmacology,      Keywords: generative models, drug discovery, deep learning, benchmark, distribution learning
               a section of the journal
            Frontiers in Pharmacology
           Received: 25 May 2020
                                           INTRODUCTION
       Accepted: 26 October 2020
     Published: 18 December 2020           The discovery of new molecules for drugs and materials can bring enormous societal and technological
                                           progress, potentially curing rare diseases and providing a pathway for personalized precision medicine
                             Citation:
             Polykovskiy D, Zhebrak A,
                                           (Lee et al., 2018). However, complete exploration of the huge space of potential chemicals is
  Sanchez-Lengeling B, Golovanov S,        computationally intractable; it has been estimated that the number of pharmacologically-sensible
  Tatanov O, Belyaev S, Kurbanov R,        molecules is in the order of 1023 to 1080 compounds (Kirkpatrick and Ellis, 2004; Reymond, 2015).
Artamonov A, Aladinskiy V, Veselov M,      Often, this search is constrained based on already discovered structures and desired qualities such as
    Kadurin A, Johansson S, Chen H,        solubility or toxicity. There have been many approaches to exploring the chemical space in silico and
     Nikolenko S, Aspuru-Guzik A and
                                           in vitro, including high throughput screening, combinatorial libraries, and evolutionary algorithms (Hu
Zhavoronkov A (2020) Molecular Sets
 (MOSES): A Benchmarking Platform
                                           et al., 2009; Curtarolo et al., 2013; Pyzer-Knapp et al., 2015; Le and Winkler, 2016). Recent works
     for Molecular Generation Models.      demonstrated that machine learning methods can produce new small molecules (Merk et al., 2018a;
         Front. Pharmacol. 11:565644.      Merk et al., 2018b; Polykovskiy et al., 2018b; Zhavoronkov et al., 2019a) and peptides (Grisoni et al.,
      doi: 10.3389/fphar.2020.565644       2018) showing biological activity.


Frontiers in Pharmacology | www.frontiersin.org                                    1                                      December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                       Molecular Sets (MOSES)




  FIGURE 1 | Molecular Sets (MOSES) pipeline. The open-source library provides a dataset, baseline models, and evaluation metrics.




    Over the last few years, advances in machine learning, and                         Distribution learning models are mainly used for building
especially in deep learning, have driven the design of new                          virtual libraries (van Hilten et al., 2019) for computer-assisted
computational systems for modeling increasingly complex                             drug discovery. While imposing simple rule-based restrictions on
phenomena. One approach that has been proven fruitful for                           a virtual library (such as maximum or minimum weight) is
modeling molecular data is deep generative models. Deep                             straightforward, it is unclear how to apply implicit or soft
generative models have found applications in a wide range of                        restrictions on the library. For example, a medicinal chemist
settings, from generating synthetic images (Karras et al., 2018)                    might expect certain substructures to be more prevalent in
and natural language texts (Yu et al., 2017), to the applications in                generated structures. Relying on a set of manually or
biomedicine, including the design of DNA sequences (Killoran                        automatically selected compounds, distribution learning
et al., 2017), and aging research (Zhavoronkov et al., 2019b). One                  models produce a larger dataset, preserving implicit rules from
important ﬁeld of application for deep generative models lies in                    the dataset. Another application of distribution learning models is
the inverse design of drug compounds (Sanchez-Lengeling and                         extending the training set for downstream semi-supervized
Aspuru-Guzik, 2018) for a given functionality (solubility, ease of                  predictive tasks: one can add new unlabeled data by sampling
synthesis, toxicity). Deep learning also found other applications                   compounds from a generative model.
in biomedicine (Mamoshina et al., 2016; Ching et al., 2018),                           The quality of a distribution learning model is a deviation
including target identiﬁcation (Mamoshina et al., 2018),                            measure between p(x) and q(x). The model can deﬁne a
antibacterial drug discovery (Ivanenkov et al., 2019), and drug                     probability mass function q(x) implicitly or explicitly. Explicit
repurposing (Aliper et al., 2016; Vanhaelen et al., 2017).                          models such as Hidden Markov Models, n-gram language
    Part of the success of deep learning in different ﬁelds has been                models, or normalizing ﬂows (Dinh et al., 2017; Shi et al.,
driven by ever-growing availability of large datasets and standard                  2019) can analytically compute q(x) and sample from it.
benchmark sets. These sets serve as a common measuring stick                        Implicit models, such as variational autoencoders, adversarial
for newly developed models and optimization strategies (LeCun                       autoencoders, or generative adversarial networks (Kadurin et al.,
et al., 1998; Deng et al., 2009). In the context of organic molecules,              2016; De Cao and Kipf, 2018; Gómez-Bombarelli et al., 2018) can
MoleculeNet (Wu et al., 2018) was introduced as a standardized                      sample from q(x), but can not compute the exact values of the
benchmark suite for regression and classiﬁcation tasks. Brown                       probability mass function. To compare both kinds of models,
et al. (2019) proposed to evaluate generative models on goal-                       evaluation metrics considered in this paper depend only on
oriented and distribution learning tasks with a focus on the                        samples from q(x).
former. We focus on standardizing metrics and data for the
distribution learning problem that we introduce below.                              Molecular Representations
    In this work, we provide a benchmark suite—Molecular Sets                       In this section, we discuss different approaches to representing a
(MOSES)—for molecular generation: a standardized dataset, data                      molecule in a machine learning-friendly way (Figure 2): string
preprocessing utilities, evaluation metrics, and molecular                          and graph representations.
generation models. We hope that our platform will serve as a                            String representations. Representing a molecular structure as
clear and uniﬁed testbed for current and future generative                          a string have been quickly adopted (Jaques et al., 2016; Guimaraes
models. We illustrate the main components of MOSES in                               et al., 2017; Kadurin et al., 2017; Olivecrona et al., 2017; Yang
Figure 1.                                                                           et al., 2017; Kang and Cho, 2018; Popova et al., 2018; Putin et al.,
                                                                                    2018; Segler et al., 2018) for generative models due to the
Distribution Learning                                                               abundance of sequence modeling tools such as recurrent
In MOSES, we study distribution learning models. Formally,                          neural networks, attention mechanisms, and dilated
given a set of training samples Xtr  {x1tr , . . . , xNtr } from an                convolutions. Simpliﬁed molecular input line entry system
unknown distribution p(x), distribution learning models                             (SMILES) (Weininger, 1988) is the most widely used string
approximate p(x) with some distribution q(x).                                       representation for generative machine learning models.


Frontiers in Pharmacology | www.frontiersin.org                                 2                                     December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                          Molecular Sets (MOSES)




                                                                         Other approaches such as Junction Tree VAE (Jin et al., 2018)
                                                                         process molecules in terms of their subgraphs.


                                                                         Metrics
                                                                         In this section, we propose a set of metrics to assess the quality of
                                                                         generative models. The proposed metrics detect common issues
                                                                         in generative models such as overﬁtting, imbalance of frequent
                                                                         structures or mode collapse. Each metric depends on a generated
                                                                         set G and a test (reference) set R. We compute all metrics (except
                                                                         for validity) only for valid molecules from the generated set. We
                                                                         suggest generating 30, 000 molecules and obtaining G as valid
                                                                         molecules from this set.
                                                                             Fraction of valid (Valid) and unique (Unique@k)
                                                                         molecules report validity and uniqueness of the generated
                                                                         SMILES strings. We deﬁne validity using RDKit’s molecular
  FIGURE 2 | Different views on a vanillin molecule.                     structure parser that checks atoms’ valency and consistency of
                                                                         bonds in aromatic rings. In the experiments, we compute
                                                                         Unique@K and for the ﬁrst K  1, 000 and K  10, 000 valid
SMILES algorithm traverses a spanning tree of a molecular graph          molecules in the generated set. If the number of valid molecules
in depth-ﬁrst order and stores atom and edge tokens. SMILES              is less than K, we compute uniqueness on all valid molecules.
also uses special tokens for branching and edges not covered with        Validity measures how well the model captures explicit
a spanning tree. Note that since a molecule can have multiple            chemical constraints such as proper valence. Uniqueness
spanning trees, different SMILES strings can represent a single          checks that the model does not collapse to producing only a
molecule. While there is a canonicalization procedure to uniquely        few typical molecules.
construct a SMILES string from a molecule (Weininger et al.,                 Novelty is the fraction of the generated molecules that are not
1989), ambiguity of SMILES can also serve as augmentation and            present in the training set. Low novelty indicates overﬁtting.
improve generative models (Arús-Pous et al., 2019).                          Filters is the fraction of generated molecules that pass ﬁlters
    DeepSMILES (O’Boyle and Dalke, 2018) was introduced as an            applied during dataset construction (see Section 5). While the
extension of SMILES that seeks to reduce invalid sequences by            generated molecules are often chemically valid, they may contain
altering syntax for branches and ring closures. Some methods try         unwanted fragments: when constructing the training dataset, we
to incorporate SMILES syntax into a network architecture to              removed molecules with such fragments and expect the models to
increase the fraction of valid molecules (Kusner et al., 2017; Dai       avoid producing them.
et al., 2018). SELFIES (Krenn et al., 2019) deﬁnes a new syntax              Fragment similarity (Frag) compares distributions of BRICS
based on a Chomsky type-2 grammar augmented with self-                   fragments (Degen et al., 2008) in generated and reference sets.
referencing functions. International Chemical Identiﬁer                  Denoting cf (A) a number of times a substructure f appears in
(InChI) (Stein et al., 2003) is a more verbose string                    molecules from set A, and a set of fragments that appear in either
representation which explicitly speciﬁes a chemical formula,             G or R as F, the metric is deﬁned as a cosine similarity:
atoms’ charges, hydrogens, and isotopes. However, Gómez-
                                                                                                         cf (G) · cf (R)
Bombarelli et al. (2018) reported that InChI-based models                                              f ∈F
perform substantially worse than SMILES-based models in                                  Frag(G, R)   .                      (1)
                                                                                                          c2f (G)  c2f (R)
generative modeling—presumably due to a more complex syntax.                                             f ∈F        f ∈F
    Molecular graphs. Graph representations have long been used
in chemoinformatics for storing and processing molecular data.               If molecules in both sets have similar fragments, Frag metric is
In a molecular graph, each node corresponds to an atom and each          large. If some fragments are over- or underrepresented (or never
edge corresponds to a bond. Such graph can specify hydrogens             appear) in the generated set, the metric will be lower. Limits of
either explicitly or implicitly. In the latter case, the number of       this metric are [0,1].
hydrogens can be deduced from atoms’ valencies.                              Scaffold similarity (Scaff) is similar to fragment similarity
    Classical machine learning methods mostly utilize molecular          metric, but instead of fragments we compare frequencies of
descriptors extracted from such graphs. Deep learning models,            Bemis–Murcko scaffolds (Bemis and Murcko, 1996).
however, can learn from graphs directly with models such as              Bemis–Murcko scaffold contains all molecule’s ring structures
Graph Convolutional Networks (Duvenaud et al., 2015), Weave              and linker fragments connecting rings. We use RDKit
Networks (Wu et al., 2018), and Message Passing Networks                 implementation of this algorithm which additionally considers
(Gilmer et al., 2017). Molecular graph can also be represented           carbonyl groups attached to rings as part of a scaffold. Denoting
as adjacency matrix and node feature matrix; this approach has           cs (A) a number of times a scaffold s appears in molecules from set
been successfully employed in the MolGAN model (De Cao and               A, and a set of fragments that appear in either G or R as S, the
Kipf, 2018) for the QM9 dataset (Ramakrishnan et al., 2014).             metric is deﬁned as a cosine similarity:


Frontiers in Pharmacology | www.frontiersin.org                      3                                 December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                              Molecular Sets (MOSES)



                                     [cs (G) · cs (R)]                         model selection. Values of this metric are non-negative, lower
                                    ∈S
                     Frag(G, R)  s  .                (2)       is better.
                                     c2s (G)  c2s (R)                            Properties distribution is a useful tool for visually assessing
                                       s∈S        s∈S
                                                                                the generated structures. To quantitatively compare the
   The purpose of this metric is to show how similar are the                    distributions in the generated and test sets, we compute a 1D
scaffolds present in generated and reference datasets. For                      Wasserstein-1 distance between property distributions of
example, if the model rarely produces a certain chemotype                       generated and test sets. We also visualize a kernel density
from a reference set, the metric will be low. Limits of this                    estimation of these distributions in the Experiments section.
metric are [0,1].                                                               We use the following four properties:
   Note that both fragment and scaffold similarities compare
molecules at a substructure level. Hence, it is possible to have a                • Molecular weight (MW): the sum of atomic weights in a
similarity one even when G and R contain different molecules.                       molecule. By plotting histograms of molecular weight for
   Similarity to a nearest neighbor (SNN) is an average                             the generated and test sets, one can judge if a generated set is
Tanimoto similarity T(mG, mR) (also known as the Jaccard                            biased toward lighter or heavier molecules.
index) between ﬁngerprints of a molecule mG from the                              • LogP: the octanol-water partition coefﬁcient, a ratio of a
generated set G and its nearest neighbor molecule mR in the                         chemical’s concentration in the octanol phase to its
reference dataset R:                                                                concentration in the aqueous phase of a two-phase
                                                                                    octanol/water system; computed with RDKit’s Crippen
                                   1                                                (Wildman and Crippen, 1999) estimation.
                 SNN(G, R)             maxT(mG , mR ),              (3)
                                  |G| mG∈G mR∈R                                   • Synthetic Accessibility Score (SA): a heuristic estimate of how
                                                                                    hard (10) or how easy (1) it is to synthesize a given molecule.
   In this work, we used standard Morgan (extended                                  SA score is based on a combination of the molecule’s
connectivity) ﬁngerprints (Rogers and Hahn, 2010) with                              fragments contributions (Ertl and Schuffenhauer, 2009).
radius 2 and 1024 bits computed using RDKit library                                 Note that SA score does not adequately assess up-to-date
(Landrum, 2006). The resulting similarity metric can be                             chemical structures, but it is useful for assessing distribution
interpreted as precision: if generated molecules are far from                       learning models.
the manifold of the reference set, similarity to the nearest                      • Quantitative Estimation of Drug-likeness (QED): a [0,1]
neighbor will be low. Limits of this metric are [0,1].                              value estimating how likely a molecule is a viable candidate
   Internal diversity (IntDivp) (Benhenda, 2017) assesses the                       for a drug. QED is meant to capture the abstract notion of
chemical diversity within the generated set of molecules G.                         esthetics in medicinal chemistry (Bickerton et al., 2012).
                                                                 Similar to SA, descriptor limits in QED have been changing
                                1
           IntDivp (G)  1 − p 2  T(m1 , m2 )p .           (4)                     during the last decade and current limits may not cover
                              |G| m1 ,m2∈ G                                         latest drugs (Shultz, 2018).
   This metric detects a common failure case of generative
models—mode collapse. With mode collapse, the model
produces a limited variety of samples, ignoring some areas of                   DATASET
the chemical space. A higher value of this metric corresponds to
                                                                                The proposed dataset used for training and testing is based on the
higher diversity in the generated set. In the experiments, we
                                                                                ZINC Clean Leads (Sterling and Irwin, 2015) collection which
report IntDiv1 (G) and IntDiv2 (G). Limits of this metric
                                                                                contains 4, 591, 276 molecules with molecular weight in the range
are [0,1].
                                                                                from 250 to 350 Da, a number of rotatable bonds not greater than
   Fréchet ChemNet Distance (FCD) (Preuer et al., 2018) is
                                                                                7, and XlogP (Wang et al., 1997) not greater then 3.5. Clean-leads
calculated using activations of the penultimate layer of a deep
                                                                                dataset consists of structures suitable for identifying hit
neural network ChemNet trained to predict biological activities
                                                                                compounds and they are small enough to allow for further
of drugs. We compute activations for canonical SMILES
                                                                                ADMET optimization of generated molecules (Teague et al.,
representations of molecules. These activations capture both
                                                                                1999). We removed molecules containing charged atoms,
chemical and biological properties of the compounds. For two
                                                                                atoms besides C, N, S, O, F, Cl, Br, H, or cycles larger than
sets of molecules G and R, FCD is deﬁned as
                                                                                eight atoms. The molecules were ﬁltered via custom medicinal
     FCD(G, R)  μG − μR
                                  2
                                      + TrΣG + ΣR − 2(ΣG ΣR )1/2    (5)       chemistry ﬁlters (MCFs) and PAINS ﬁlters (Baell and Holloway,
                                                                                2010). We describe MCFs and discuss PAINS in Supplementary
where μG , μR are mean vectors and ΣG , ΣR are full covariance                  Information 1. We removed charged molecules to avoid
matrices of activations for molecules from sets G and R                         ambiguity with tautomers and pH conditions. Note that in the
respectively. FCD correlates with other metrics. For                            initial set of molecules, functional groups were present in both
example, if the generated structures are not diverse enough                     ionized and unionized forms.
(low IntDivp ) or the model produces too many duplicates (low                       The ﬁnal dataset contains molecules, with internal diversity
uniqueness), FCD will decrease, since the variance is smaller.                  IntDiv1  0.857; it contains 448, 854 unique Bemis-Murcko
We suggest using FCD for hyperparameter tuning and ﬁnal                         (Bemis and Murcko, 1996) scaffolds and 58, 315 unique BRICS


Frontiers in Pharmacology | www.frontiersin.org                             4                                December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                     Molecular Sets (MOSES)




  FIGURE 3 | Examples of molecules from MOSES dataset.




(Degen et al., 2008) fragments. We show example molecules in                   Variational autoencoder (VAE) (Kingma and Welling, 2013)
Figure 3 and a representative diverse subset in Supplementary              consists of two neural networks—an encoder and a decoder—that
Information 2. We provide recommended split into three non-                infer a mapping from high-dimensional data representation onto
intersecting parts: train (1, 584, 664 molecules), test (176, 075          a lower-dimensional space and back. The lower-dimensional
molecules) and scaffold test (176, 226 molecules). The scaffold            space is called the latent space, which is often a continuous
test set has all molecules containing a Bemis-Murcko scaffold              vector space with normal prior distribution. VAE parameters are
from a random subset of scaffolds. Hence, scaffolds from the               optimized to encode and decode data by minimizing
scaffold test set differ from scaffolds in both train and test sets.       reconstruction loss and regularization term in a form of
We use scaffold test split to assess whether a model can                   Kullback-Leibler divergence. VAE-based architecture for the
produce novel scaffolds absent in the training set. The test               molecular generation was studied in multiple previous works
set is a random subset of the remaining molecules in the                   (Kadurin et al. 2016; Blaschke et al. 2018; Gómez-Bombarelli et al.
dataset.                                                                   2018). We combine aspects from these implementations and use
                                                                           SMILES as input and output representations.
                                                                               Adversarial Autoencoder (AAE) (Makhzani et al., 2016) replaces
BASELINES                                                                  the Kullback-Leibler divergence from VAE with an adversarial
                                                                           objective. An auxiliary discriminator network is trained to
We implemented several models that cover different approaches              distinguish samples from a prior distribution and model’s latent
to molecular generation, such as character-level recurrent neural          codes. The encoder then adapts its latent codes to minimize
networks (CharRNN) (Preuer et al., 2018; Segler et al., 2018),             discriminator’s predictive accuracy. The training process oscillates
Variational Autoencoders (VAE) (Kadurin et al., 2016; Blaschke             between training the encoder-decoder pair and the discriminator.
et al., 2018; Gómez-Bombarelli et al., 2018), Adversarial                  Unlike Kullback-Leibler divergence that has a closed-form analytical
Autoencoders (AAE) (Kadurin et al., 2016; Polykovskiy et al.,              solution only for a handful of distributions, a discriminator can be
2018b), Junction Tree Variational Autoencoders (JTN-VAE) (Jin              used for any prior distribution. AAE-based models for molecular
et al., 2018), LatentGAN (Prykhodko et al., 2019), and non-neural          design were studied in (Kadurin et al., 2016; Kadurin et al., 2017;
baselines.                                                                 Polykovskiy et al., 2018b). Similar to VAE, we use SMILES as input
    Model comparison can be challenging since different training           and output representations.
parameters (number of epochs, batch size, learning rate, initial
state, optimizer) and architecture hyperparameters (hidden layer
dimension, number of layers, etc.) can signiﬁcantly alter their
performance. For each model, we attempted to preserve its                  TABLE 1 | Performance metrics for baseline models: fraction of valid molecules,
original architecture as published and tuned the                           fraction of unique molecules from and molecules.
hyperparameters to improve the performance. We used
                                                                           Model                   Valid (↑)            Unique@1k (↑)           Unique@10k (↑)
random search over multiple architectures for every model
and selected the architecture that produced the best value of              Train                       1.0                    1.0                      1.0
FCD. Models are implemented in Python 3 utilizing PyTorch                  HMM                  0.076 ± 0.0322          0.623 ± 0.1224          0.5671 ± 0.1424
                                                                           NGram               0.2376 ± 0.0025          0.974 ± 0.0108          0.9217 ± 0.0019
(Paszke et al., 2017) framework. Please refer to the Supplementary
                                                                           Combinatorial            1.0 ± 0.0          0.9983 ± 0.0015          0.9909 ± 0.0009
Information three for the training details and hyperparameters.            CharRNN               0.975 ± 0.026             1.0 ± 0.0               0.999 ± 0.0
    Character-level recurrent neural network (CharRNN)                     VAE                   0.977 ± 0.001             1.0 ± 0.0             0.998 ± 0.001
(Segler et al., 2018) models a distribution over the next token            AAE                   0.937 ± 0.034             1.0 ± 0.0             0.997 ± 0.002
given previously generated ones. We train this model by                    JTN-VAE                  1.0 ± 0.0              1.0 ± 0.0            0.9996 ±0.0003
                                                                           LatentGAN             0.897 ± 0.002             1.0 ± 0.0             0.997 ± 0.005
maximizing log-likelihood of the training data represented as
SMILES strings.                                                            Reported (mean ± SD) over three independent model initializations.




Frontiers in Pharmacology | www.frontiersin.org                        5                                        December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                                       Molecular Sets (MOSES)



TABLE 2 | Performance metrics for baseline models: fraction of molecules passing ﬁlters (MCF, PAINS, ring sizes, charge, atom types), novelty, and internal diversity.

Model                                     Filters (↑)                               Novelty (↑)                                 IntDiv1                             IntDiv2

Train                                        1.0                                        0.0                                      0.857                               0.851
HMM                                   0.9024 ± 0.0489                             0.9994 ± 0.001                           0.8466 ± 0.0403                      0.8104 ± 0.0507
NGram                                  0.9582 ± 0.001                             0.9694 ± 0.001                           0.8738 ± 0.0002                      0.8644 ± 0.0002
Combinatorial                         0.9557 ± 0.0018                            0.9878 ± 0.0008                           0.8732 ± 0.0002                      0.8666 ± 0.0002
CharRNN                                 0.994 ± 0.003                              0.842 ± 0.051                              0.856 ± 0.0                          0.85 ± 0.0
VAE                                      0.997 ± 0.0                               0.695 ± 0.007                              0.856 ± 0.0                          0.85 ± 0.0
AAE                                     0.996 ± 0.001                              0.793 ± 0.028                            0.856 ± 0.003                         0.85 ± 0.003
JTN-VAE                                0.976 ± 0.0016                            0.9143 ± 0.0058                           0.8551 ± 0.0034                      0.8493 ± 0.0035
LatentGAN                               0.973 ± 0.001                              0.949 ± 0.001                              0.857 ± 0.0                          0.85 ± 0.0

Reported (mean ± SD) over three independent model initializations.




TABLE 3 | Performance metrics for baseline models: Fréchet ChemNet Distance (FCD) and Similarity to a nearest neighbor (SNN).

Model                                                            FCD (↓)                                                                          SNN (↑)
                                             Test                                      TestSF                                      Test                             TestSF

Train                                        0.008                                     0.476                                      0.642                               0.586
HMM                                   24.4661 ± 2.5251                           25.4312 ± 2.5599                           0.3876 ± 0.0107                     0.3795 ± 0.0107
NGram                                  5.5069 ± 0.1027                            6.2306 ± 0.0966                            0.5209 ± 0.001                     0.4997 ± 0.0005
Combinatorial                           4.2375 ± 0.037                            4.5113 ± 0.0274                           0.4514 ± 0.0003                     0.4388 ± 0.0002
CharRNN                                  0.073 ± 0.025                              0.52 ± 0.038                              0.601 ± 0.021                       0.565 ± 0.014
VAE                                     0.099 ± 0.013                              0.567 ± 0.034                               0.626 ± 0.0                        0.578 ± 0.001
AAE                                     0.556 ± 0.203                              1.057 ± 0.237                              0.608 ± 0.004                       0.568 ± 0.005
JTN-VAE                                0.3954 ± 0.0234                            0.9382 ± 0.0531                           0.5477 ± 0.0076                      0.5194 ± 0.007
LatentGAN                               0.296 ± 0.021                              0.824 ± 0.030                              0.538 ± 0.001                       0.514 ± 0.009

Reported (mean ± SD) over three independent model initializations. Results for random test set (Test) and scaffold split test set (TestSF).




TABLE 4 | Fragment similarity (Frag), Scaffold similarity (Scaff).

Model                                                           Frag (↑)                                                                          Scaf (↑)
                                             Test                                     TestSF                                      Test                              TestSF

Train                                        1.0                                       0.999                                    0.991                                  0.0
HMM                                   0.5754 ± 0.1224                            0.5681 ± 0.1218                           0.2065 ± 0.0481                       0.049 ± 0.018
NGram                                 0.9846 ± 0.0012                            0.9815 ± 0.0012                           0.5302 ± 0.0163                      0.0977 ± 0.0142
Combinatorial                         0.9912 ± 0.0004                            0.9904 ± 0.0003                           0.4445 ± 0.0056                      0.0865 ± 0.0027
CharRNN                                   1.0 ± 0.0                                 0.998 ± 0.0                             0.924 ± 0.006                         0.11 ± 0.008
VAE                                      0.999 ± 0.0                                0.998 ± 0.0                             0.939 ± 0.002                         0.059 ± 0.01
AAE                                    0.991 ± 0.005                               0.99 ± 0.004                             0.902 ± 0.037                        0.079 ± 0.009
JTN-VAE                               0.9965 ± 0.0003                            0.9947 ± 0.0002                           0.8964 ± 0.0039                      0.1009 ± 0.0105
LatentGAN                              0.999 ± 0.003                              0.998 ± 0.003                             0.886 ± 0.015                          0.1 ± 0.006

Reported (mean ± SD) over three independent model initializations. Results for random test set (Test) and scaffold split test set (TestSF).




   Junction Tree VAE (JTN-VAE) (Jin et al., 2018) generates                                     pretrains an autoencoder to map SMILES structures onto latent
molecules in two phases by exploiting valid subgraphs as                                        vectors. A generative adversarial network is then trained to
components. In the ﬁrst phase, it generates a tree-structured                                   produce latent vectors for the pre-trained decoder.
object (a junction tree) whose role is to represent the scaffold of                                Non-neural baselines implemented in MOSES are n-gram
subgraph components and their coarse relative arrangements.                                     generative model, Hidden Markov Model (HMM), and a
The components are valid chemical substructures automatically                                   combinatorial generator. N-gram model collects statistics of
extracted from the training set. In the second phase, the                                       n-grams frequencies in the training set and uses such
subgraphs (nodes of the tree) are assembled together into a                                     distribution to sequentially sample new strings. Hidden
coherent molecular graph.                                                                       Markov models utilize Baum-Welch algorithm to learn a
   Latent Vector Based Generative Adversarial Network                                           probabilistic distribution over the SMILES strings. The
(LatentGAN) (Prykhodko et al., 2019) combines an                                                model consists of several states (s 1 ,...,s K ), transition
autoencoder and a generative adversarial network. LatentGAN                                     probabilities between states p(s i+1 | s i ), and token emission


Frontiers in Pharmacology | www.frontiersin.org                                            6                                          December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                               Molecular Sets (MOSES)




  FIGURE 4 | Distribution of chemical properties for MOSES dataset and sets of generated molecules. In brackets—Wasserstein-1 distance to MOSES test set.
  Parameters: molecular weight, octanol-water partition coefﬁcient (logP), quantitative estimation of drug-likeness (QED) and synthetic accessibility score (SA).




probabilities p(x i | s i ). Beginning from a “start” state, at each                    RESULTS
iteration the model samples a next token and state from
emission and transition probabilities correspondingly. A                                We trained the baseline models on MOSES train set and provide
combinatorial generator splits molecular graphs of the                                  results in this section. In Table 1 we compare models with respect
training data into BRICS fragments and generates new                                    to the validity and uniqueness metrics. Hidden Markov Model
molecules by randomly connecting random substructures.                                  and NGram models fail to produce valid molecules since they
We sample fragments according to their frequencies in the                               have a limited context. Combinatorial generator and JTN-VAE
training set to model the distribution better.                                          have built-in validity constraints, so their validity is 100%.
                                                                                           Table 2 reports additional properties of the generated set:
                                                                                        fraction of molecules passing ﬁlters, fraction of molecules not
PLATFORM                                                                                present in the training set, and internal diversity. All modules
                                                                                        successfully avoid forbidden structures (MCF and PAINS) even
The dataset, metrics and baseline models are provided in a                              though such restrictions were only deﬁned implicitly—using a
GitHub repository https://github.com/molecularsets/moses                                training dataset. Combinatorial generator has higher diversity
and as a PyPI package molsets. To contribute a new model,                               than the training dataset, which might be favorable for
one should train a model on MOSES train set, generate 30,                               discovering new chemical structures. Autoencoder-based
000 samples and compute metrics using the provided                                      models show low novelty, indicating that these models overﬁt
utilities. We recommend running the experiment at least                                 to the training set.
three times with different random seeds to estimate                                        Table 3 reports Fréchet ChemNet Distance (FCD) and
sensitivity of the model to random parameter                                            similarity to a nearest neighbor (SNN). All neural network-
initialization. We store molecular structures in SMILES                                 based models show low FCD, indicating that the models
format; molecular graphs can be reconstructed using                                     successfully captured the statistics of the dataset. Surprisingly, a
RDKit (Landrum, 2006).                                                                  simple language model, character level RNN, shows the best results




Frontiers in Pharmacology | www.frontiersin.org                                     7                                       December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                                  Molecular Sets (MOSES)



in terms of the FCD measure. Variational autoencoder (VAE)                               structures, an implementation of baseline models, and metrics
showed the best results in terms of SNN, but combined with low                           for their evaluation. While standardized comparative studies and
novelty we suppose that the model overﬁtted on the training set.                         test sets are essential for the progress of machine learning
   In Table 4 we report similarities of substructure                                     applications, the current ﬁeld of de novo drug design lacks
distributions—fragments and scaffolds. Scaffold similarity from                          evaluation protocols for generative machine learning models.
the training set to the scaffold test set (TestSF) is zero by design.                    Being on the intersection of mathematics, computer science,
Note that CharRNN successfully discovered many novel scaffolds                           and chemistry, these applications are often too challenging to
(11%), suggesting that the model generalizes well.                                       explore for research scientists starting in the ﬁeld. Hence, it is
   Finally, we compared distributions of four molecular                                  necessary to develop a transparent approach to implementing
properties in generated and test sets (Figure 4): molecular                              new models and assessing their performance. We presented a
weight (MW), octanol-water partition coefﬁcient (logP),                                  benchmark suite with uniﬁed and extendable programming
quantitative estimation of drug-likeness (QED), and synthetic                            interfaces for generative models and evaluation metrics.
accessibility score (SA). Deep generative models closely match the                          This platform should allow for a fair and comprehensive
data distribution; hidden Markov Model is biased toward lighter                          comparison of new generative models. For future work on this
molecules, which is consistent with low validity: larger molecules                       project, we will keep extending the MOSES repository with new
impose more validity constraints. A combinatorial generator has                          baseline models and new evaluation metrics. We hope this work
higher variance in molecular weight, producing larger and                                will attract researchers interested in tackling drug discovery
smaller molecules than those present in the training set.                                challenges.


DISCUSSION                                                                               DATA AVAILABILITY STATEMENT
From a wide range of presented models, CharRNN currently                                 The data and code of the MOSES platform is available at https://
performs the best in terms of the key metrics. Speciﬁcally, it                           github.com/molecularsets/moses.
produces the best FCD, Fragment, and Scaffold scores, indicating
that the model not only captured the training distribution well,
but also did not overﬁt on the training set.                                             AUTHOR CONTRIBUTIONS
   The presented set of metrics assesses models’ performance
from different perspectives; therefore, for each speciﬁc                                 DP, AZhe, SG, OT, SB, RK, AA, AK, SJ, and HC designed and
downstream task, one could consider the most relevant metric.                            conducted the experiments; DP and AZhe, BS-L, VA, MV, SJ,
For example, evaluation based on Scaf/TestSF score could be                              HC, SN, AA-G, AZha wrote the manuscript.
relevant when model’s objective is to discover novel scaffolds. For
a general evaluation, we suggest using FCD/Test metric that
captures multiple aspects of other metrics in a single number.                           ACKNOWLEDGMENTS
However, it does not give insights into speciﬁc issues that cause
high FCD/Test values, hence more interpretable metrics                                   This manuscript has been released as a pre-print at https://arxiv.
presented in this paper are necessary to investigate the model’s                         org/abs/1811.12823 (Polykovskiy et al., 2018a).
performance thoroughly.

                                                                                         SUPPLEMENTARY MATERIAL
CONCLUSION
                                                                                         The Supplementary Material for this article can be found online
With MOSES, we have designed a molecular generation                                      at: https://www.frontiersin.org/articles/10.3389/fphar.2020.565644/
benchmark platform that provides a dataset with molecular                                full#supplementary-material.


                                                                                            their exclusion in bioassays. J. Med. Chem. 53, 2719–2740. doi:10.1021/
REFERENCES                                                                                  jm901137j
                                                                                         Bemis, G. W. and Murcko, M. A. (1996). The properties of known drugs. 1.
Aliper, A., Plis, S., Artemov, A., Ulloa, A., Mamoshina, P., and Zhavoronkov, A.            molecular frameworks. J. Med. Chem. 39, 2887–2893. doi:10.1021/
   (2016). Deep learning applications for predicting pharmacological properties of          jm9602928
   drugs and drug repurposing using transcriptomic data. Mol. Pharm. 13,                 Benhenda, M. (2017). ChemGAN challenge for drug discovery: can AI reproduce
   2524–2530. doi:10.1021/acs.molpharmaceut.6b00248                                         natural chemical diversity? Available from: https://arxiv.org/abs/1708.08227.
Arús-Pous, J., Johansson, S. V., Prykhodko, O., Bjerrum, E. J., Tyrchan, C.,             Bickerton, G. R., Paolini, G. V., Besnard, J., Muresan, S., and Hopkins, A. L. (2012).
   Reymond, J.-L., et al. (2019). Randomized smiles strings improve the quality             Quantifying the chemical beauty of drugs. Nat. Chem. 4, 90–98. doi:10.1038/
   of molecular generative models. J. Cheminf. 11, 1–13. doi:10.1186/s13321-019-            nchem.1243
   0393-0                                                                                Blaschke, T., Olivecrona, M., Engkvist, O., Bajorath, J., and Chen, H. (2018).
Baell, J. B. and Holloway, G. A. (2010). New substructure ﬁlters for removal of             Application of generative autoencoder in de novo molecular design. Mol.
   pan assay interference compounds (PAINS) from screening libraries and for                Inform. 37, 1700123. doi:10.1002/minf.201700123




Frontiers in Pharmacology | www.frontiersin.org                                      8                                        December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                                         Molecular Sets (MOSES)



Brown, N., Fiscato, M., Segler, M. H. S., and Vaucher, A. C. (2019). Guacamol:                 Kang, S. and Cho, K. (2018). Conditional molecular design with deep generative
    benchmarking models for de novo molecular design. J. Chem. Inf. Model. 59,                     models. J. Chem. Inf. Model. 59, 43–52. doi:10.1021/acs.jcim.8b00263
    1096–1108. doi:10.1021/acs.jcim.8b00839                                                    Karras, T., Aila, T., Laine, S., and Lehtinen, J. (2018). Progressive growing of gans
Ching, T., Himmelstein, D. S., Beaulieu-Jones, B. K., Kalinin, A. A., Do, B. T., Way,              for improved quality, stability, and variation,” in International conference on
    G. P., et al. (2018). Opportunities and obstacles for deep learning in biology and             learning representations. ICLR. 1–26.
    medicine. J. R. Soc. Interface 15, 20170387. doi:10.1098/rsif.2017.0387                    Killoran, N., Lee, L. J., Delong, A., Duvenaud, D., and Frey, B. J. (2017). Generating
Dai, H., Tian, Y., Dai, B., Skiena, S., and Song, L. (2018). “Syntax-directed                      and designing DNA with deep generative models. Available from: https://arxiv.
    variational autoencoder for structured data,” in International conference on                   org/abs/1712.06148.
    learning representations.                                                                  Kingma, D. P. and Welling, M. (2013). Auto-Encoding variational bayes,” in
De Cao, N. and Kipf, T. (2018). “MolGAN: an implicit generative model for small                    International conference on learning representations.
    molecular graphs,” in ICML 2018 workshop on Theoretical Foundations and                    Kirkpatrick, P. and Ellis, C. (2004). Chemical space. Nature 432, 823. doi:10.1038/
    Applications of Deep Generative Models.                                                        432823a
Degen, J., Wegscheid-Gerlach, C., Zaliani, A., and Rarey, M. (2008). On the art of             Krenn, M., Häse, F., Nigam, A., Friederich, P., and Aspuru-Guzik, A. (2019).
    compiling and using ’drug-like’ chemical fragment spaces. ChemMedChem 3,                       Selﬁes: a robust representation of semantically constrained graphs with an
    1503–1507. doi:10.1002/cmdc.200800178                                                          example application in chemistry. Available at: https://grlearning.github.io/
Deng, J., Dong, W., Socher, R., Li, L.-J., Li, K., and Fei-Fei, L. (2009).                         papers/59.pdf.
    CVPR09.ImageNet: a large-scale hierarchical image database,” in 2009 IEEE                  Kusner, M. J., Paige, B., and Hernández-Lobato, J. M. (2017). “Grammar
    Conference on Computer Vision and Pattern Recognition, Miami, FL, June                         variational autoencoder,”in Proceedings of the 34th international conference
    20–25, 2009. IEEE.                                                                             on machine learning. Editors D. Precup and Y. W. Teh (Sydney, Australia:
Dinh, L., Sohl-Dickstein, J., and Bengio, S. (2017). Density estimation using real                 Proceedings of Machine Learning Research), Vol. 70. 1945–1954.
    NVP. Available at: https://library.seg.org/doi/10.1190/segam2017-17559486.1                Labat, R., Fu, Y., and Lai, L. (1997). A new atom-additive method for calculating
Duvenaud, D. K., Maclaurin, D., Iparraguirre, J., Bombarell, R., Hirzel, T., Aspuru-               partition coefﬁcients. J. Chem. Inf. Comput. Sci. 37, 615–621. doi:10.1021/
    Guzik, A., et al. (2015). “Convolutional networks on graphs for learning                       ci960169p
    molecular ﬁngerprints,” in Advances in neural information processing                       Landrum, G. (2006). RDKit: open-source cheminformatics. Available at: http://
    systems 28. Editors C. Cortes, N. D. Lawrence, D. D. Lee, M. Sugiyama, and                     www.rdkit.org/.
    R. Garnett (New York, NY: Curran Associates, Inc.), 2224–2232.                             Le, T. C. and Winkler, D. A. (2016). Discovery and optimization of materials using
Ertl, P. and Schuffenhauer, A. (2009). Estimation of synthetic accessibility score of              evolutionary approaches. Chem. Rev. 116, 6107–6132. doi:10.1021/acs.chemrev.
    drug-like molecules based on molecular complexity and fragment                                 5b00691
    contributions. J. Cheminf. 1, 8. doi:10.1186/1758-2946-1-8                                 LeCun, Y., Bottou, L., Bengio, Y., and Haffner, P. (1998). Gradient-based learning
Ferrero, S., Hart, G. L. W., Nardelli, M. B., Mingo, N., Sanvito, S., and Levy, O.                 applied to document recognition. Proc. IEEE 86, 2278–2324. doi:10.1109/5.726791
    (2013). The high-throughput highway to computational materials design. Nat.                Lee, S.-I., Celik, S., Logsdon, B. A., Lundberg, S. M., Martins, T. J., Oehler, V. G.,
    Mater. 12, 191–201. doi:10.1038/nmat3568                                                       et al. (2018). A machine learning approach to integrate big data for precision
Gilmer, J., Schoenholz, S. S., Riley, P. F., Vinyals, O., and Dahl, G. E. (2017). Neural           medicine in acute myeloid leukemia. Nat. Commun. 9, 42. doi:10.1038/s41467-
    message passing for quantum chemistry,” in Proceedings of the 34th                             017-02465-5
    international conference on machine learning. JMLR, 1263–1272                              Makhzani, A., Shlens, J., Jaitly, N., and Goodfellow, I. (2016). “Adversarial
Gómez-Bombarelli, R., Wei, J. N., Duvenaud, D., Hernández-Lobato, J. M.,                           autoencoders,” in International conference on learning representations.
    Sánchez-Lengeling, B., Sheberla, D., et al. (2018). Automatic chemical design              Mamoshina, P., Vieira, A., Putin, E., and Zhavoronkov, A. (2016). Applications of
    using a Data-Driven continuous representation of molecules. ACS Cent. Sci. 4,                  deep learning in biomedicine. Mol. Pharm. 13, 1445–1454. doi:10.1021/acs.
    268–276. doi:10.1021/acscentsci.7b00572                                                        molpharmaceut.5b00982
Grisoni, F., Neuhaus, C. S., Gabernet, G., Müller, A. T., Hiss, J. A., and Schneider, G.       Mamoshina, P., Volosnikova, M., Ozerov, I. V., Putin, E., Skibina, E., Cortese, F.,
    (2018). Designing anticancer peptides by constructive machine learning.                        et al. (2018). Machine learning on human muscle transcriptomic data for
    ChemMedChem 13, 1300–1302. doi:10.1002/cmdc.201800204                                          biomarker discovery and tissue-speciﬁc drug target identiﬁcation. Front. Genet.
Guimaraes, G. L., Sanchez-Lengeling, B., Farias, P. L. C., and Aspuru-Guzik, A.                    9, 242. doi:10.3389/fgene.2018.00242
    (2017). Objective-Reinforced generative adversarial networks (ORGAN) for                   Merk, D., Friedrich, L., Grisoni, F., and Schneider, G. (2018a). De novo design of
    sequence generation models. Available at: https://arxiv.org/abs/1705.10843.                    bioactive small molecules by artiﬁcial intelligence. Mol. Inf. 37, 1700153. doi:10.
Hu, X., Beratan, D. N., and Yang, W. (2009). Emergent strategies for inverse                       1002/minf.201700153
    molecular design. Sci. China Ser. B-Chem. 52, 1769–1776. doi:10.1007/s11426-               Merk, D., Grisoni, F., Friedrich, L., and Schneider, G. (2018b). Tuning artiﬁcial
    009-0260-3                                                                                     intelligence on the de novo design of natural-product-inspired retinoid x
Ivanenkov, Y. A., Zhavoronkov, A., Yamidanov, R. S., Osterman, I. A., Sergiev, P.                  receptor modulators. Commun. Chem. 1, 68. doi:10.1038/s42004-018-
    V., Aladinskiy, V. A., et al. (2019). Identiﬁcation of novel antibacterials using              0068-1
    machine learning techniques. Front. Pharmacol. 10, 913. doi:10.3389/fphar.                 Olivecrona, M., Blaschke, T., Engkvist, O., and Chen, H. (2017). Molecular de-novo
    2019.00913                                                                                     design through deep reinforcement learning. J. Cheminf. 9, 48. doi:10.1186/
Jaques, N., Gu, S., Bahdanau, D., Hernández-Lobato, J. M., Turner, R. E., and Eck,                 s13321-017-0235-x
    D. (2016). Sequence tutor: conservative ﬁne-tuning of sequence generation                  O’Boyle, N. and Dalke, A. (2018). DeepSMILES: an adaptation of SMILES for use in
    models with KL-control. Available at: https://arxiv.org/abs/1611.02796.                        machine-learning of chemical structures. ChemRxiv. doi:10.26434/chemrxiv.
Jin, W., Barzilay, R., and Jaakkola, T. (2018). “Junction tree variational autoencoder             7097960
    for molecular graph generation,” in Proceedings of the 35th international                  Paszke, A., Gross, S., Chintala, S., Chanan, G., Yang, E., DeVito, Z., et al. (2017).
    conference on machine learning. Editors J. Dy and A. Krause                                    “Automatic differentiation in pytorch,” in NIPS workshop.
    (Stockholmsmässan, Stockholm Sweden: PMLR), 2323–2332.                                     Polykovskiy, D., Zhebrak, A., Sanchez-Lengeling, B., Golovanov, S., Tatanov, O.,
Kadurin, A., Aliper, A., Kazennov, A., Mamoshina, P., Vanhaelen, Q., Khrabrov,                     Belyaev, S., et al. (2018a). Molecular sets (moses): a benchmarking platform for
    K., et al. (2016). The cornucopia of meaningful leads: applying deep adversarial               molecular generation models. Available from: https://arxiv.org/abs/1811.12823.
    autoencoders for new molecule development in oncology. Oncotarget 8,                       Polykovskiy, D., Zhebrak, A., Vetrov, D., Ivanenkov, Y., Aladinskiy, V.,
    10883–10890. doi:10.18632/oncotarget.14073                                                     Mamoshina, P., et al. (2018b). Entangled conditional adversarial
Kadurin, A., Nikolenko, S., Khrabrov, K., Aliper, A., and Zhavoronkov, A. (2017).                  autoencoder for de novo drug discovery. Mol. Pharm. 15, 4398–4405.
    druGAN: an advanced generative adversarial autoencoder model for de novo                       doi:10.1021/acs.molpharmaceut.8b00839
    generation of new molecules with desired molecular properties in silico. Mol.              Popova, M., Isayev, O., and Tropsha, A. (2018). Deep reinforcement learning for de
    Pharm. 14, 3098–3104. doi:10.1021/acs.molpharmaceut.7b00346                                    novo drug design. Sci. Adv. 4, eaap7885. doi:10.1126/sciadv.aap7885




Frontiers in Pharmacology | www.frontiersin.org                                            9                                         December 2020 | Volume 11 | Article 565644
Polykovskiy et al.                                                                                                                                              Molecular Sets (MOSES)



Preuer, K., Renz, P., Unterthiner, T., Hochreiter, S., and Klambauer, G. (2018).               Weininger, D. (1988). Smiles, a chemical language and information system. 1.
    Fréchet ChemNet distance: a metric for generative models for molecules in drug                introduction to methodology and encoding rules. J. Chem. Inf. Model. 28,
    discovery. J. Chem. Inf. Model. 58, 1736–1741. doi:10.1021/acs.jcim.8b00234                   31–36. doi:10.1021/ci00057a005
Prykhodko, O., Johansson, S. V., Kotsias, P.-C., Arús-Pous, J., Bjerrum, E. J.,                Weininger, D., Weininger, A., and Weininger, J. L. (1989). Smiles. 2. algorithm for
    Engkvist, O., et al. (2019). A de novo molecular generation method using latent               generation of unique smiles notation. J. Chem. Inf. Model. 29, 97–101. doi:10.
    vector based generative adversarial network. J. Cheminf. 11, 74. doi:10.1186/                 1021/ci00062a008
    s13321-019-0397-9                                                                          Wildman, S. A. and Crippen, G. M. (1999). Prediction of physicochemical
Putin, E., Asadulaev, A., Vanhaelen, Q., Ivanenkov, Y., Aladinskaya, A. V., Aliper,               parameters by atomic contributions. J. Chem. Inf. Comput. Sci. 39, 868–873.
    A., et al. (2018). Adversarial threshold neural computer for molecular de novo                doi:10.1021/ci990307l
    design. Mol. Pharm. 15, 4386–4397. doi:10.1021/acs.molpharmaceut.7b01137                   Wu, Z., Ramsundar, B., Feinberg, E. N., Gomes, J., Geniesse, C., Pappu, A. S., et al.
Pyzer-Knapp, E. O., Suh, C., Gómez-Bombarelli, R., Aguilera-Iparraguirre, J., and                 (2018). MoleculeNet: a benchmark for molecular machine learning. Chem. Sci.
    Aspuru-Guzik, A. (2015). What is High-Throughput virtual screening? a                         9, 513–530. doi:10.1039/c7sc02664a
    perspective from organic materials discovery. Annu. Rev. Mater. Res. 45,                   Yang, X., Zhang, J., Yoshizoe, K., Terayama, K., and Tsuda, K. (2017). ChemTS: an
    195–216. doi:10.1146/annurev-matsci-070214-020823                                             efﬁcient python library for de novo molecular generation. Sci. Technol. Adv.
Ramakrishnan, R., Dral, P. O., Rupp, M., and von Lilienfeld, O. A. (2014).                        Mater. 18, 972–976. doi:10.1080/14686996.2017.1401424
    Quantum chemistry structures and properties of 134 kilo molecules.                         Yu, L., Zhang, W., Wang, J., and Yu, Y. (2017). “Seqgan: sequence generative
    Scientiﬁc Data 1, 140022. doi:10.1038/sdata.2014.22                                           adversarial nets with policy gradient,” in Thirty-ﬁrst AAAI conference on
Reymond, J.-L. (2015). The chemical space project. Acc. Chem. Res. 48, 722–730.                   artiﬁcial intelligence.
    doi:10.1021/ar500432k                                                                      Zhavoronkov, A., Ivanenkov, Y. A., Aliper, A., Veselov, M. S., Aladinskiy, V. A., Aladinskaya,
Rogers, D. and Hahn, M. (2010). Extended-connectivity ﬁngerprints. J. Chem. Inf.                  A. V., et al. (2019a). Deep learning enables rapid identiﬁcation of potent DDR1
    Model. 50, 742–754. doi:10.1021/ci100050t                                                     kinase inhibitors. Nat. Biotechnol., 37, 1038–1040. doi:10.1038/s41587-
Sanchez-Lengeling, B. and Aspuru-Guzik, A. (2018). Inverse molecular design                       019-0224-x
    using machine learning: generative models for matter engineering. Science 361,             Zhavoronkov, A., Mamoshina, P., Vanhaelen, Q., Scheibye-Knudsen, M.,
    360–365. doi:10.1126/science.aat2663                                                          Moskalev, A., and Aliper, A. (2019b). Artiﬁcial intelligence for aging and
Segler, M. H. S., Kogej, T., Tyrchan, C., and Waller, M. P. (2018). Generating                    longevity research: recent advances and perspectives. Ageing Res. Rev. 49,
    focused molecule libraries for drug discovery with recurrent neural networks.                 49–66. doi:10.1016/j.arr.2018.11.003
    ACS Cent. Sci. 4, 120–131. doi:10.1021/acscentsci.7b00512
Shi, C., Xu, M., Zhu, Z., Zhang, W., Zhang, M., and Tang, J. (2019). “Graphaf: a               Conﬂict of Interest: DP, AZhe, VA, MV, and AZha work for Insilico Medicine, a
    ﬂow-based autoregressive model for molecular graph generation,” in                         commercial artiﬁcial intelligence company. SG, OT, SB, RK, AA, and SN work for
    International conference on learning representations.                                      Neuromation OU, a company engaged in AI development through synthetic data
Shultz, M. D. (2018). Two decades under the inﬂuence of the rule of ﬁve and the                and generative models. SJ and HC work for a pharmaceutical company
    changing properties of approved oral drugs. J. Med. Chem. 62, 1701–1714.                   AstraZeneca. AA-G is a cofounder and board member of, and consultant for,
    doi:10.1021/acs.jmedchem.8b00686                                                           Kebotix, an artiﬁcial intelligence-driven molecular discovery company and a
Stein, S. E., Heller, S. R., and Tchekhovskoi, D. V. (2003). “An open standard for             member of the science advisory board of Insilico Medicine.
    chemical structure representation: the iupac chemical identiﬁer.” in
    International chemical information conference.                                             The remaining authors declare that the research was conducted in the absence of
Sterling, T. and Irwin, J. J. (2015). Zinc 15 - ligand discovery for everyone. J. Chem.        any commercial or ﬁnancial relationships that could be construed as a potential
    Inf. Model. 55, 2324–2337. doi:10.1021/acs.jcim.5b00559                                    conﬂict of interest.
Teague, S. J., Davis, A. M., Leeson, P. D., and Oprea, T. (1999). The design of
    leadlike combinatorial libraries. Angew. Chem. Int. Ed. 38, 3743–3748. doi:10.             Copyright © 2020 Polykovskiy, Zhebrak, Sanchez-Lengeling, Golovanov, Tatanov,
    1002/(SICI)1521-3773(19991216)38:24%3C3743::AID-ANIE3743%3E3.0.CO;                         Belyaev, Kurbanov, Artamonov, Aladinskiy, Veselov, Kadurin, Johansson, Chen,
    2-U                                                                                        Nikolenko, Aspuru-Guzik and Zhavoronkov. This is an open-access article
van Hilten, N., Chevillard, F., and Kolb, P. (2019). Virtual compound libraries in             distributed under the terms of the Creative Commons Attribution License (CC
    computer-assisted drug discovery. J. Chem. Inf. Model. 59, 644–651. doi:10.                BY). The use, distribution or reproduction in other forums is permitted, provided the
    1021/acs.jcim.8b00737                                                                      original author(s) and the copyright owner(s) are credited and that the original
Vanhaelen, Q., Mamoshina, P., Aliper, A. M., Artemov, A., Lezhnina, K., Ozerov, I.,            publication in this journal is cited, in accordance with accepted academic practice.
    et al. (2017). Design of efﬁcient computational workﬂows for in silico drug                No use, distribution or reproduction is permitted which does not comply with
    repurposing. Drug Discov. Today 22, 210–222. doi:10.1016/j.drudis.2016.09.019              these terms.




Frontiers in Pharmacology | www.frontiersin.org                                           10                                            December 2020 | Volume 11 | Article 565644
