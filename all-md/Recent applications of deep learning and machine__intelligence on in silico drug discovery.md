                                                                               Briefings in Bioinformatics, 20(5), 2019, 1878–1912

                                                                               doi: 10.1093/bib/bby061
                                                                               Advance Access Publication Date: 31 July 2018
                                                                               Review article




Recent applications of deep learning and machine
intelligence on in silico drug discovery: methods,




                                                                                                                                                             Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
tools and databases
Ahmet Sureyya Rifaioglu, Heval Atas, Maria Jesus Martin,
Rengul Cetin-Atalay, Volkan Atalay and Tunca Dog  an
Corresponding author: Tunca Dog    an, Cancer System Biology Laboratory (CanSyL), Graduate School of Informatics, Middle East Technical University,
Ankara, 06800, Turkey. E-mail: tuncadogan@gmail.com




Abstract
The identification of interactions between drugs/compounds and their targets is crucial for the development of new drugs.
In vitro screening experiments (i.e. bioassays) are frequently used for this purpose; however, experimental approaches are
insufficient to explore novel drug-target interactions, mainly because of feasibility problems, as they are labour intensive,
costly and time consuming. A computational field known as ‘virtual screening’ (VS) has emerged in the past decades to aid
experimental drug discovery studies by statistically estimating unknown bio-interactions between compounds and bio-
logical targets. These methods use the physico-chemical and structural properties of compounds and/or target proteins
along with the experimentally verified bio-interaction information to generate predictive models. Lately, sophisticated ma-
chine learning techniques are applied in VS to elevate the predictive performance.
The objective of this study is to examine and discuss the recent applications of machine learning techniques in VS, includ-
ing deep learning, which became highly popular after giving rise to epochal developments in the fields of computer vision
and natural language processing. The past 3 years have witnessed an unprecedented amount of research studies consider-
ing the application of deep learning in biomedicine, including computational drug discovery. In this review, we first describe
the main instruments of VS methods, including compound and protein features (i.e. representations and descriptors), fre-
quently used libraries and toolkits for VS, bioactivity databases and gold-standard data sets for system training and bench-
marking. We subsequently review recent VS studies with a strong emphasis on deep learning applications. Finally, we dis-
cuss the present state of the field, including the current challenges and suggest future directions. We believe that this



Ahmet Sureyya Rifaioglu is a PhD student in Computer Engineering program. He is a computer scientist by training and is working on machine learning-
based predictive method development in the fields of bioinformatics and computer science.
Heval Atas is a PhD student in Medical Informatics program. She is a molecular biologist by training and has previous experience on in vitro bioassays for
drug discovery. She is currently working in the fields of bioinformatics and computational biology.
Maria Jesus Martin is a PhD and a group leader of Protein Function Development Team at EMBL–EBI. Martin’s team comprises software engineers and bio-
informaticians and provides the bioinformatics infrastructure for the databases and services of the Universal Protein Resource (UniProt) and study novel
methods for protein annotation.
Rengul Cetin-Atalay is an MD PhD and a group leader of CanSyL and faculty member of the Department of Health Informatics. She is a medical doctor by
training and is working on cancer research and drug discovery. Her team comprises both wet-lab and dry-lab researchers to study the systems perspective
of liver cancer and potential novel treatments via experimental drug discovery.
Volkan Atalay is a PhD and a faculty member of the Department of Computer Engineering and is a computer scientist by training. He is working on machine
learning method development and applications on biological data, in the field of bioinformatics, specifically on the functional annotation of proteins.
Tunca Do  gan is a PhD and an adjunct faculty member at the Department of Health Informatics, a member of CanSyL, research associate at the Protein
Function Development Team at EMBL–EBI, working on biological data analysis, machine learning and data mining-based predictive method development,
in the fields of bioinformatics and computational biology, specifically on protein sequence analysis and computational drug discovery.
Submitted: 25 January 2018; Received (in revised form): 25 May 2018
V The Author(s) 2018. Published by Oxford University Press.
C

This is an Open Access article distributed under the terms of the Creative Commons Attribution License (http://creativecommons.org/licenses/by/4.0/),
which permits unrestricted reuse, distribution, and reproduction in any medium, provided the original work is properly cited.


                                                                                                                                                1878
                                                                                            Deep learning in drug discovery     |   1879



survey will provide insight to the researchers working in the field of computational drug discovery in terms of comprehend-
ing and developing novel bio-prediction methods.

Key words: virtual screening; drug-target interactions; ligand-based VS and proteochemometric modelling; machine learning;
deep learning; compound and bioactivity databases; gold-standard data sets



Introduction                                                           • Some of the compounds, bioactive compounds, modulate the
                                                                         functions of bio-molecules such as proteins.
The development of new drugs remains the key problem and               • A drug is an approved [by Food and Drug Administration (FDA),
challenge to improve the current field of biomedicine.
                                                                         for example] bioactive compound that acts on protein targets to
Computational methods have been used in bioinformatics and
                                                                         cure/decelerate a specific disease or to promote the health of a
cheminformatics studies for nearly three decades, to aid under-
                                                                         living being.




                                                                                                                                               Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
standing the molecular mechanisms and propose novel treat-             • A target protein (or just a target) is a naturally occurring bio-
ment options for several diseases. Recent advances in
                                                                         molecule of an organism that is bound by a ligand and has its
computational power (e.g. massively parallel and computing on
                                                                         function modulated, which results in a physiological change in
graphical processing units (GPU)) and in data analysis and infer-
                                                                         the body of the organism.
ence techniques (e.g. artificial intelligence, machine learning        • The Anatomical Therapeutic Chemical (ATC) Classification
and deep learning) provide opportunities for various fields of
                                                                         System is a controlled vocabulary to classify drugs hierarchically
data science, including biomedicine.
                                                                         based on their therapeutic, pharmacological and chemical prop-
    In this study, our objective is to provide an overview of re-
                                                                         erties. There are five levels in each ATC code and each level of an
cent applications of computational drug discovery methods,
                                                                         ATC code represents a different property of drugs. The first level
called virtual screening (VS), where the aim is to predict the bio-
                                                                         represents anatomical groups; the second level shows a thera-
interactions between drug-like small molecules (i.e. com-
                                                                         peutic main group; the third level represents a therapeutic and
pounds) and potential target proteins for the identification of
                                                                         pharmacological subgroup; the fourth level represents a chem-
novel drugs, using structural and physico-chemical properties
                                                                         ical, therapeutic and pharmacological subgroup; and the fifth
of compounds and targets along with the experimentally
                                                                         level shows the indicated chemical substance.
known (i.e. validated) bioactivities. In this review, we explored      • Cheminformatics is the application of computational techniques
various data resources that provide vast amount of information,
                                                                         to the field of chemistry. Most of the VS methods are considered
which is essential for conducting VS studies. We also investi-
                                                                         to be cheminformatics based.
gated novel machine learning approaches with recent applica-
tions to drug-target interaction (DTI) prediction. In this                It is important to note that, in this article, the terms: ‘small
framework, we discussed in detail the recent applications of          molecule’ and ‘compound’ are used synonymously to refer to
deep learning techniques, which outperformed state-of-the-art         the ‘chemical substances’. The term ‘bioactive compound’ cor-
VS methods. Finally, we stated our observations and comments          responds to chemical substances with biological activities. The
about the current status of the field of VS.                          term ‘ligand’ represents a chemical substance that interacts
    We divided the text in six main chapters. The first chapter,      with a target biomolecule to accomplish a biological purpose.
introduction, defines the basic terminology, provide statistics       The term ‘drug’ is used to represent approved bioactive com-
regarding the relevant information stored in source biological        pounds, which are currently being used in the clinics. ‘Active
databases, summarizes the experimental procedures along with          pharmaceutical ingredients’ (APIs) refers to the biologically ac-
computational approaches in drug discovery. The second chap-          tive ingredient in a drug and is responsible for the interactions
ter, descriptors and features for VS, lists and explains in detail    with cellular polymeric macromolecules as well as small sec-
molecular representations and descriptors for both compounds          ondary messenger molecules. The terms ‘biomolecule’, ‘recep-
and targets. The third chapter, libraries and toolkits for VS,        tor’, ‘target’ and ‘protein’ refer to the cellular biological
expresses the available computational tools and libraries to          molecules targeted by APIs and/or bioactive compounds.
generate these descriptors/representations. The fourth chapter,           In terms of the statistics, there are tens of millions of com-
compound and bioactivity databases and gold-standard data             pounds available in compound and bioactivity databases [1–4].
sets, explains the available repositories for bioactivity data. The   There are about 9000 FDA-approved small molecule drugs
fifth chapter, machine learning approaches in VS, provides an         (approved þ experimental) [5], roughly 550 000 reviewed protein
overview of the recent machine learning and data mining appli-        records available (20 244 of which are human proteins) in protein
cations, including the deep learning for drug discovery, together     sequence and annotations resources (e.g. UniProtKB/Swiss-Prot)
with the explanations of performance evaluation metrics and a         and nearly 2700 of human proteins are known to be targeted by
predictive performance comparison between the machine                 either approved or experimental drugs [1, 6]. The 3D structure in-
learning-based VS methods. The sixth and the last chapter, dis-       formation of proteins and compounds provide important qual-
cussion and conclusion, summarizes the field and briefly dis-         ities of these molecules to determine their functions and
cusses the future directions together with challenges.
                                                                      bioactivities. However, 3D structures of a relatively small subset
    The terminology used in this survey is given below:
                                                                      of compounds (i.e. around 24 000) and human proteins (i.e. about
 • A ligand is a molecular structure that physically binds another    6200) are experimentally known (partly or completely) and cur-
   molecular structure and modulates its function.                    rently available in Protein Data Bank–PDB (Figure 1) [5].
 • A compound is a chemical structure that is formed by the com-          The main role of drugs, which are bioactive compounds, is
   bination of two or more atoms that are connected by chemical       the alteration of cellular events involved in disease conditions
   bonds.                                                             for treatment purposes. The following two problems are of
    1880     | Rifaioglu et al.




                                                                                                                                                                  Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Figure 1. Statistics of current chemical and protein spaces in open access chemical and biological data repositories.



importance for the hit discovery, one of the initial steps in the                       through the experimental screening procedure (Figure 2). In
development of new drugs:                                                               this sense, VS has the potential to greatly reduce the cost and
                                                                                        time required for high-throughput screening [10]. Although the
 • Identification of novel bioactive compounds for a target protein;
                                                                                        main purpose of VS is to identify new drug candidates for
   and
                                                                                        specified targets, it also has other applications such as finding
 • identification of new targets for known bioactive compounds.
                                                                                        beneficial drug pairs [11] and the prediction of ATC codes for
    Drug discovery is defined as the process of identifying the                         known drugs [12, 13]. In addition, the computational
roles of bioactive compounds to develop new drugs, and it is                            approaches mainly employed in VS can also be used for drug
usually one of the initial steps in a drug development pipeline.                        repurposing and off target effect identification, where the aim
Traditionally, drug research and development starts with the                            is to find new uses for the already approved drugs [14]. Drug
identification of the biomolecular targets for an intended treat-                       repurposing is an important research area since the approved
ment and proceeds with the high-throughput screening experi-                            drugs are already tested for safety issues; therefore, the cost
ments to identify bioactive compounds for the defined targets,                          and the required time for marketing repurposed drugs is much
together with the corresponding bioactivity levels. The aim of                          less than discovering and marketing novel drugs [15]. There
high-throughput screening is to find suitable drug candidates.                          are various examples of repurposed drugs in the market, most
With the advancement of high-throughput screening technol-                              of which are being used for treatments of multiple
ogy, it is now possible to conduct experiments to scan thou-                            diseases [16].
sands of different compounds and detect their bioactivity levels                            There have been several successful applications of VS in
on selected target proteins [7]. However, designing high-                               detecting compounds with high affinities against pre-specified
throughput screening experiments is expensive, it is a time-                            targets [17]. Some of these drug candidate compounds have also
consuming process, and it requires advanced laboratories                                passed the clinical trials and became marketed drugs [18–22].
having chemical and biological libraries. Furthermore, it is not                        Doman et al. showed that their VS approach substantially
feasible to conduct high-throughput screening experiments for                           improved the rate of identified drug candidates against protein
all expressed proteins in the human genome and for all known                            tyrosine phosphatase-1B enzyme. The authors experimentally
compounds [8]. Another problem with high-throughput screen-                             showed that the hit rate of their method was 34.8%, whereas
ing is its high failure rates, which limits the identification of                       the hit rate of the high-throughput screening experiment was
novel drugs [9]. The problem escalates when we consider the                             only 0.021% [23]. Another successful application of VS was pro-
process of drug development. The term drug development                                  posed by Powers et al., which led to the discovery of a novel in-
refers to the whole process to bring a drug to the market, start-                       hibitor of AmpC ß-lactamase [24].
ing with the drug discovery and ending with clinical trial                                  Both in high-throughput screening experiments and in con-
phases. In Figure 2, main phases of the drug development pro-                           ventional VS approaches, the aim is to identify whether a given
cedure are shown. Most of the drug candidates fail to become                            set of compounds is bound to a pre-specified target protein or
an approved drug in the late phases of clinical trials because of                       not. In these applications, off-target effects are generally over-
the unexpected side effects and toxicity problems. In 2010, the                         looked and other possible targets of the compounds cannot be
cost of developing a single drug was estimated about 1.8                                identified. However, it is known that most of the bioactive com-
billion US dollars, and the process requires about 13 years the                         pounds act on multiple targets (which causes these off target
on average [8].                                                                         effects); in fact, the cases where a compound interacts with only
    To address the abovementioned challenges and problems,                              a one-target protein are considered as exceptional [25, 26]. The
computational methods have been developed and used in the                               identification of the off-target effects is crucial to obtain potential
past decades. The field of in silico estimation of unknown drug-                        side effect and toxicity information of the test compounds. For
target pairs using statistical models is called ‘virtual screen-                        this purpose, another type of computational approach, target pre-
ing’–VS–(i.e. DTI prediction). In drug development pipelines,                           diction (also known as the reverse VS), was proposed [27, 28]. In
VS methods are mostly placed just before the high-throughput                            target prediction, a compound is screened against a large set of
screening, so that the unlikely drug-target pairs are elimi-                            proteins with the aim of identifying all possible targets of the cor-
nated; as a result, only potentially active combinations are run                        responding compound (Figure 3). Generally speaking, the goal of
                                                                                                                     Deep learning in drug discovery          |   1881




                                                                                                                                                                          Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Figure 2. A broad overview of drug development and the place of virtual screening in this process.




Figure 3. (A) In conventional virtual screening, multiple compounds are screened against a pre-specified target, and candidate interacting compounds (i.e. ligands) are
identified, whereas (B) in target prediction (i.e. reverse virtual screening), a compound is searched against multiple proteins and candidate targets are identified.



both approaches is the prediction of unknown interactions be-
                                                                                         representations and descriptors) according to their molecular
tween various compound–protein pairs.
                                                                                         features. VS methods use these feature vectors as input to
    Most of the VS methods make use of biological, topological
                                                                                         model the interactions between compounds and target mole-
and physico-chemical properties of compounds and/or targets
                                                                                         cules. VS methods can be divided into three groups based on
along with the experimentally validated bioactivity values
                                                                                         the employed input features:
of compound-target pairs to predict the unknown activities
[29, 30]. For this, it is required to computationally record the                           • Structure-based VS employs 3D structure of targets and com-
compounds and targets as quantitative vectors (i.e.                                          pounds to model the interactions [31, 32],
   1882   | Rifaioglu et al.


 • Ligand-based VS uses the molecular properties of compounds       structures of that target protein [49]. Therefore, they do not re-
   (mostly non-structural) to model the interactions with targets   quire searching for low energy conformations of compounds
   [29, 33, 34],                                                    contrary to conventional methods, which reduces the computa-
 • Proteochemometric modeling (PCM) approach models the inter-      tional cost and makes them faster than traditional docking
   actions by combining non-structural descriptors of both com-     methods [48]. Both approaches can achieve high performance in
   pounds and targets at the input level [35–38].                   estimating the interactions; however, their applicability is lim-
                                                                    ited since the structural information is not available for the ma-
    Previously, VS was mainly divided in two groups (i.e.
                                                                    jority of the proteins and compounds, and the experimental
structure-based and ligand-based methods) [39, 40]; however,
                                                                    identification of the 3D structures is challenging [8]. Although
recent advances in PCM have put this field forward to be consid-
                                                                    homology models of proteins can be used as templates for dock-
ered as a third group [37]. Both ligand-based and PCM methods
                                                                    ing, it is not possible to obtain a reliable model for all proteins
can be considered as non-structure-based VS methods. The
                                                                    because of the lack of a reference protein structure that is evolu-
field of ligand-based VS has been extensively reviewed by
                                                                    tionarily close to the target protein to be modelled. Even if
Geppert et al. and Lavecchia and Di Giovanni [33, 34]. In another
                                                                    similarity-based docking approaches are less sensitive to weak-




                                                                                                                                          Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
study, Glaab reviewed the recent developments in both ligand-
                                                                    ly homologous protein models [49], they are not feasible in the
and structure-based VS approaches. The author defined a com-
                                                                    absence of similar compounds to the reference compound.
prehensive pipeline for VS over a target protein of interest and
                                                                    Therefore, non-structure-based VS methods are more prefer-
overviewed workflow management systems. The whole process
                                                                    able if a reliable target structure is not available [51]. It was
was divided into four main steps, namely, data collection, pre-
                                                                    reported in the literature that the non-structure-based methods
processing, screening, selectivity and ADMETox (i.e. absorption,
                                                                    have a similar potential to detect drug targets as the structure-
distribution, metabolism, excretion and toxicity) filtering, and
                                                                    based methods [52]. In addition, several studies showed that
explained each step with a focus on relevant open-access soft-
                                                                    structure and non-structure-based methods often provide com-
ware and databases. The author also implemented a download-
                                                                    plementary results [28, 53–55]. There are also hybrid-type meth-
able cross-platform software by integrating open-access
                                                                    ods that combine 3D structure information along with the
screening tools using the Docker platform [41]. Qiu et al. intro-
                                                                    ligand-based information in the literature [51]. Structure-based
duced the emergence of PCM and mentioned its advantages by
                                                                    VS methods are out of the scope of this study, and information
referring to studies in which PCM models outperform conven-
                                                                    about this field can be obtained from the literature [31, 32, 52,
tional quantitative structure-activity relationship (QSAR) mod-
                                                                    56, 57].
els in DTI modelling. The authors focused on the recent
progress in PCM modelling in terms of target descriptors, cross-
term descriptors and application scope of PCM, including            Descriptors and features for VS
protein-small molecule and protein-macro molecule interac-
                                                                    Compounds and biological target molecules are required to be
tions. The authors reported that, with further advancements in
                                                                    quantized to be used in VS models. Molecular representations
molecular representations, machine learning techniques and
                                                                    and descriptors are employed for this purpose. A descriptor
the available bioactivity data, it may be possible to generate
                                                                    should reflect the intrinsic physical and chemical properties of
PCM models for more complicated systems such as ligand-
                                                                    the corresponding molecule, so that the statistical model can
catalyst-target reactions, which could provide help to identify
                                                                    learn and generalize the shared properties among the mole-
biochemical reactions more accurately [37]. The field of PCM
                                                                    cules that lead to the interaction between compounds and tar-
was also reviewed by van Westen et al. and Cortés-Ciriano et al.
                                                                    gets. After the models are constructed using the descriptors of
[36, 38].
                                                                    known ligand-receptor pairs, interaction predictions are pro-
    Structure-based VS methods can only be applied when the
                                                                    duced for the unknown ligand-receptor couples, by providing
3D structure of both targets and the candidate compounds are
                                                                    query descriptors as input to the model.
available, which are either experimentally determined by X-ray
                                                                        There are various types of descriptors both for small mol-
crystallography or Nuclear magnetic resonance (NMR), or pre-
                                                                    ecule compounds and target proteins, each have strengths and
dicted by computational approaches such as the homology
                                                                    weaknesses in terms of the power of representation of molecu-
modelling. Once the 3D structural information is obtained,
                                                                    lar properties. The descriptors, which are highly used in the lit-
docking can be applied to find interactions between a com-
                                                                    erature, are explained in this chapter, which is further divided
pound and a target, which predicts compound conformations in
                                                                    into two subsections: compound and target descriptors. In the
the binding site of the target using search algorithms and ranks
                                                                    first subsection, we first describe the line representations that
them via scoring functions representing estimated binding
                                                                    are used to store and search compounds in data repositories.
affinities [23, 27]. Some of the most commonly used docking
                                                                    Subsequently, several types of numerical descriptors for
tools are AutoDock [42], DOCK [43], Glide [44], GOLD [45], FlexX
                                                                    compounds are explained. Finally, target descriptors are
[46] and Fred [47]. These methods rely on the conformations of
                                                                    investigated.
atoms in 3D space; as a result, they are computationally inten-
sive since the number of possible conformations of proteins
and compounds increase exponentially with the increasing
                                                                    Compound descriptors
number of rotatable bonds. Moreover, the calculation of binding     Line notations have been proposed to express the 2D structures
energies is a problematic issue [17]. In addition to these trad-    of compounds as a string of characters [58–60], to be able to
itional methods, there are also similarity-based docking            computationally store and search them in chemical databases.
approaches such as HomDock [48], eSimDock [49] and fkcombu          Line notations are also used by cheminformatics libraries and
[50] that use structural similarities of compounds to predict       toolkits to generate molecular descriptors. Each line notation
their protein-bound states by aligning them on the experimen-       uses a distinct algorithm to represent structures and chemical
tally determined 3D structure of a reference compound that is       properties (i.e. atoms, bonds and aromaticity) of compounds.
in complex with a target protein or evolutionarily related          The most popular line notations are SMILES [58] and InChI [59]
                                                                                              Deep learning in drug discovery   |   1883



                                                                        molecular descriptors (i.e. circular fingerprints, circular finger-
Table 1. Chemical formula, 2D/3D graphical representation, SMILES
                                                                        prints considering counts, path-based and keyed fingerprints
and InChI notations of aspirin
                                                                        and pharmacophoric descriptors) [69]. They reported that differ-
Category            Representation                                      ent fingerprints retrieved different active compounds, and com-
                                                                        bination of multiple fingerprints provided the best
Compound name Aspirin
                                                                        performance. Their evaluation results showed that ECFP4 per-
Chemical formula C9H8O4
                                                                        formed best, when the fingerprints were evaluated individually.
3D/2D structure
                                                                        Soufan et al. created several types of compound features and
                                                                        used a wrapper method (please see supplementary material for
                                                                        details regarding feature selection methods) to create the most
                                                                        representative features for training [70, 71]. The authors showed
                                                                        that combining several features with a classifier performance
                                                                        aware system enhanced the prediction results.
SMILES              CC(¼O)OC1 ¼ CC¼CC¼C1C(¼O)O
                                                                            To sum up, it can be said that each conventional molecular




                                                                                                                                               Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
InChI               InChI ¼ 1S/C9H8O4/c1-6(10)13-8-5-3-2-4-7
                                                                        descriptor is capable of representing different properties of
                      (8)9(11)12/h2-5H, 1H3, (H, 11, 12)
                                                                        compounds. For example, substructure keys-based fingerprints
                                                                        are created based on the presence or absence of predefined sub-
                                                                        structures in compounds (e.g. MACCs [72]); circular fingerprints
notations (for detailed information, please refer to the supple-        can be used to represent structural properties of compounds, in-
mentary material). Graphical representations are drawings of            dependent of a pre-defined key set (e.g. ECFPs [73]). On the other
compounds to display the positions of its atoms and bonds in            hand, pharmacophore descriptors can represent complex phys-
2D- or 3D. Most chemical databases (e.g. PubChem and ChEMBL)            ico-chemical properties of compounds. Therefore, combining
provide both line and graphical representations for the recorded        different molecular descriptors is frequently preferred in the lit-
compounds. Table 1 includes example graph and line notation             erature. Compound descriptors and their properties are listed in
representations for a sample compound.                                  Table 2. Citations column in this table references the studies
     Molecular descriptors are representative numerical vectors         from the literature that used the corresponding descriptors in
(i.e. feature vectors) for compounds that are generated by algo-        their methods.
rithms based on the geometrical, structural and physiochemical              Calculation of pairwise similarities of compounds based on
properties. There are more than a thousand different types of           fingerprints is another important issue in VS. Various types of
molecular descriptors in the literature [61]. Molecular descrip-        measures have been proposed for this purpose such as the Dice
tors are categorized based on the dimensionality of the included        coefficient [74] or the Tanimoto coefficient, which currently is
information. A popular sub-group of molecular descriptors are           the most popular similarity measure for compounds [62, 75].
fingerprints (i.e. binary vectors), where each dimension of the         Bajusz et al. performed statistical analysis and ranking of eight
vector represents presence (1) or absence (0) of a particular           different similarity metrics using the sum of ranking differences
property. Fingerprints are used to represent compounds by their         and the analysis of variance methods [62]. They used ECFP4 and
chemical bonds, structural fragments, functional groups and             Chemaxon Chemical Fingerprints to represent compounds. The
connectivity pathways. Several studies have been performed to           authors first showed that all the similarity metrics had signifi-
investigate the effects of choice of fingerprints on prediction         cantly better performance compared with the random selection.
performance in VS [62–66]. These studies showed that each fin-          They reported that Cosine, Dice, Tanimoto and Soergel metrics
gerprint type represents different aspects of compounds; there-         performed better than the others. For more details about finger-
fore, selection of fingerprints is crucial for VS [62]. Sawada et al.   prints and similarity measures, please refer to the first section
trained several models using 18 different compound descriptors          in the supplementary material.
to compare prediction performance of these descriptors [67].
They showed that KEGG chemical function and substructures
(KCF-S) fingerprints performed best among 18 different individ-         Target protein descriptors
ual fingerprints based on multiple criteria. However, the dimen-        In proteochemometrics, both ligand and target spaces are mod-
sionality of the KCF-S vector is considerably higher compared           elled to accurately predict DTIs in a large scale. Hence, target
with the conventional compound fingerprints [i.e. 63 891 as             protein descriptors are employed along with compound mo-
opposed to 1024 for extended connectivity fingerprints (ECFP4)],        lecular descriptors in PCM [35, 38]. Considering the type of pro-
which significantly increases the computational complexity,             tein properties used for the feature generation, target
and it is debatable if the obtained performance increase worth          descriptors are mainly categorized as sequence- and structure-
the significant increase in computational requirements. The             based descriptors. While sequence-based target descriptors use
authors also showed that integrating multiple descriptors usu-          the amino acid sequence of proteins, which can be retrieved
ally improve the predictive performance; nevertheless, the per-         from UniProt Knowledgebase (http://www.uniprot.org) [80],
formance gain was not significant in most cases. In another             structure-based descriptors use 3D atomic coordinates of pro-
study, Cano et al. used several compound descriptors with ran-          teins retrieved from Protein Databank–PDB– (http://www.rcsb.
dom forest algorithm for automatic selection and ranking of             org) [81]. In terms of the properties they describe, target descrip-
molecular descriptors based on relevancy [68]. Their report indi-       tors can roughly be divided into six groups, as briefly explained
cated that automatically selected and combined features sig-            below and shown in Table 3. Citations column in this table
nificantly enhanced the prediction accuracy. Duan et al.                references the studies from the literature, which employed the
reported that no fingerprint method could outperform the                corresponding descriptors in their methods.
others considering all targets and that different types of finger-          Descriptors based on sequence composition reflect the occur-
prints are effective on different targets [65]. Bender et al. com-      rence frequencies of different amino acid combinations on a pro-
pared 37 different fingerprints that belong to four classes of          tein sequence [96]. Descriptors based on physico-chemical
   1884    | Rifaioglu et al.



Table 2. Compound descriptors: categories, properties and fingerprints

Descriptor category               Properties                                 Fingerprints                                         Citations

0D descriptors                    Molecular weight                                                                                [76]
                                  Atom number
                                  Atom-type count
                                  Other basic descriptors such as
                                  number of heavy atoms

1D descriptors                    Functional groups                                                                               [61]
                                  List of structural fragments
                                  Substituent atoms

2D descriptors                    Topological descriptors                    1. Substructure keys based (e.g. MACCS)              [65, 67, 73]




                                                                                                                                                 Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
                                  Graph invariants                           2. Path based (e.g. DayLight and FP2)
                                  Graph-based substructures                  3. Circular (e.g. ECFPs)
                                  Connectivity bonds

3D descriptors                    Steric properties                          1. Geometrical (e.g. triangular descriptors)         [61, 77]
                                  Geometrical molecular descriptors          2. Pharmacophore (e.g. hydrogen bond,
                                  Surface area                                  hydrophobicity, charge and aromacity)
                                  Volume
                                  Binding site properties
                                  3D-based graph invariants

Non-structure-based               Substring occurrence in SMILES             1. LINGO descriptors                                 [78, 79]
  molecular descriptors           Text-based molecular fingerprints
                                  ATC code annotations




properties describe protein sequences in terms of a combination          study, van Westen and colleagues [36] compared the performan-
of physical and chemical properties of amino acids such as               ces of 13 different types of amino acid descriptors (i.e. three var-
hydrophobicity, van der Waals volume, polarity, polarizability,          iants of z-scales, BLOSUM, FASGAI, MSWHIM, T-scales, ST-scales,
charge, secondary structure and solvent accessibility [36, 82, 96–       VHSE and four variants of ProtFP as a novel descriptor set) and
109]. Descriptors based on similarity measures use similarities          their combined versions, for bioactivity modelling using random
between proteins via sequence or structural alignments, based            forest classifiers. According to their findings, z-scale descriptors
on the idea that similar targets may interact with similar com-          and combined sets were consistently better than the others
pounds [110–118]. Descriptors based on topological properties            while ProtFP and ST-scales descriptors consistently performed
characterize amino acids according to atom-connectivity indices          worse. Furthermore, they showed that the generated PCM mod-
generated from molecular graphs [119, 120]. Descriptors based on         els outperformed QSAR model that uses only compound descrip-
geometrical characteristics reflect structural characteristics of        tors. Shaikh et al. also developed PCM models for the prediction
proteins related to shape, size, atomic positions in space, etc.,        of DTIs using sequence- and structure-based descriptors,
mainly including residue–residue contacts, bond lengths, bond            employing different machine learning techniques. The authors
angles and torsion angles between atoms of residues, secondary           reported that, while models generated using random forests and
structures, flexibility and solvent accessibility of proteins [92,       support vector machines outperformed the others, there was no
121–124]. Descriptors based on functional sites describe certain         significant difference between the two types of descriptor sets in
functional characteristics of proteins that can be responsible for       terms of the model performance. As a result, the authors stated
the interactions with other molecules such as proteins, small            that using sequence-based descriptors was more advantageous
molecules and nucleic acids [38, 94, 95, 125, 126]. For detailed in-     as it comprised a larger set of proteins [83]. Apart from these
formation about different types of target descriptors, please refer      studies, Sun et al. performed an analysis for the prediction of
to the supplementary material.                                           RNA-binding protein residues using the random forest algorithm.
    The selection of descriptor sets is important to be able to gen-     They developed different predictive models based on five types
erate high-performance predictive models using PCM. There are            of protein features, including similarity measures, geometrical
a few studies on benchmarking of target descriptors. In 2007, Ong        characteristics and physico-chemical properties of amino acids
et al. evaluated the effectiveness of 10 commonly used descriptor        as well as two newly developed structural features. Among all
sets (i.e. amino acid composition (AAC); dipeptide composition           models generated using these features separately, and in differ-
(DC); three types of autocorrelation; Composition, transition and        ent combinations, they found that the model with the highest
distribution (CTD); Quasi-sequence-order descriptors (QSO); Pse-         performance was the one combining all these five features [86].
AAC; combination of AAC and DC; and combination of the first             Based on these studies, it can be inferred that there is no out-
eight descriptors) for the prediction of protein functional families     standing descriptor type that represents the proteins to achieve a
using support vector machines. The authors reported that the             significantly higher predictive performance. Therefore, we sug-
selected descriptors were effective in general, and their perform-       gest researchers to select protein descriptors specific to the prob-
ance did not significantly differ from each other although com-          lem at hand by carrying out performance comparison tests. Also,
bined sets of descriptors provided better results [82]. In another       combinations of different protein features should be considered
                                                                                                 Deep learning in drug discovery      |   1885



Table 3. Categories of target descriptors based on the properties they describe

Descriptor category                      Descriptor type                                                           Citations

Sequence composition                     Amino acid composition (AAC)                                              [82–85]
                                         Dipeptide composition (DC)
                                         Tripeptide composition (TC)

Physico-chemical properties              Autocorrelation (normalized Moreau-Broto, Moran and Geary)                [36, 82–84, 86]
                                         Composition, transition and distribution (CTD)
                                         Conjoint triad (CTriad)
                                         Sequence-order-coupling number (SOCN)
                                         Quasi-sequence-order descriptors (QSO)
                                         Pseudo amino acid composition (Pse-AAC)
                                         Amphiphilic pseudo amino acid composition (Am-Pse-AAC)




                                                                                                                                                 Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
                                         Z-scales
                                         MSWHIM
                                         Vectors of hydrophobic, steric and electronic properties (VHSE)
                                         FASGAI
                                         ProtFP

Similarity measures                      Sequence based:                                                           [36, 86–91]
                                            • BLOSUM/PAM substitution matrix
                                            • Needleman–Wunsch Score
                                            • Normalized Smith–Waterman Score
                                            • Position-specific scoring matrix (PSSM)
                                            • Substitution matrix representation (SMR)
                                         Structure based: Global alignment scores
                                            • RMSD score
                                            • GDT score
                                            • MaxSub score
                                            • TM ccore
                                         Local alignment scores
                                            • GA score
                                            • Match score
                                            • eMatchSite score
                                            • PS score
                                         Ontological annotation semantic similarity

Topological properties                   T-scales                                                                  [36, 84]
                                         ST-scales

Geometrical characteristics              Residue–residue contacts                                                  [86, 88, 92, 93]
                                         Local descriptors of protein structure (LDPS)
                                         Bond lengths, bond angles and dihedral angles
                                         Secondary structure prediction
                                         B-factor and disordered residues
                                         Solvent accessible surface area

Functional sites                         Protein domain profiles                                                   [83, 84, 94, 95]
                                         Binding pockets and cavities
                                            • FuzCav
                                            • FLAP




in these tests to be able to capture distinct aspects of proteins in       Several libraries and toolkits have been developed for these pur-
one model.                                                                 poses, each supported by different operating system(s) and pro-
                                                                           gramming language(s). In this chapter, we describe these
Libraries and toolkits for VS                                              libraries and toolkits.
                                                                               Table 4 provides information on tools, their features and
One issue in VS field is finding a convenient resource (i.e. a com-
                                                                           computational dependencies for compounds. Further informa-
putational tool or a programming library) to accomplish specific
                                                                           tion about compound-specific toolkits and libraries can be
tasks such as the construction of molecular descriptors, inter-
                                                                           found in the supplementary material. Target descriptors are
conversion between two different representations, calculation
                                                                           valuable sources to be used in predictive models not only for
of pairwise molecular similarities or the applications of various
                                                                           DTI prediction but also for protein structure and function
statistical and machine learning algorithms for DTI prediction.
   1886       | Rifaioglu et al.



Table 4. Libraries and toolkits for cheminformatics

Tools and libraries           Basic properties and included descriptors                               Operating          Programming
                                                                                                      systems            languages

RDKit [127]                   Descriptor and fingerprint generation for machine learning; mo-         Microsoft          Python; wrappers
                               lecular database cartridge for PostgreSQL; supporting substruc-          Windows,           are available for
                               ture and similarity searches as well as various descriptor               Linux, Mac         Java and C#
                               calculators; automatic feature perception (i.e. rings, bonds, hy-        OSX
                               bridization and aromaticity)
                              Supported file formats: SMILES, SMARTS and InChI

OpenBabel [128]               Filtering and searching molecular files; converting files, molecular    Microsoft          Cþþ, Perl, Python
                                searching, chirality detection and superimposing molecules;             Windows,           interfaces
                                Gasteiger–Marsili partial charge calculation; support for molecu-       Linux, Mac




                                                                                                                                                Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
                                lar mechanics; hydrogen addition and deletion; isotope support,         OSX
                                calculation of average and exact masses; automatic feature per-
                                ception (rings, bonds, hybridization and aromaticity)
                              Supported file formats: mol2, PDB and SMILES

Dragon [129]                  Calculation of molecular descriptors; graphical interface for selec-    Microsoft          Stand-alone
                               tion of structures; providing graphics and statistics tools; prelim-     Windows,           application
                               inary descriptor analysis such as the analysis of molecule               Linux
                               distribution in the descriptor space, as well as a preliminary cor-
                               relation analysis; a molecule viewer to display the molecular
                               structures; principal component analysis implementation for the
                               selected sets of descriptors
                              Supported file formats: SMILES, MDL, Sybyl

DayLight Tookit [130]         Subgraph pattern matching; analyzing and manipulate 2D and 3D           Microsoft          C, Fortran; Wrappers
                               data; creating new fingerprints; specifying size and folding             Windows,            are available for
                               parameters for a fingerprint; manipulating fingerprints in a bit-        Linux, Solaris      Java and Cþþ
                               wise fashion; creating new similarity metrics with mathematical
                               expressions
                              Supported file formats: SMILES and SMARTS

Chemistry                     Interconversion between different types of representations; simi-       Microsoft          Java
  Development                   larity calculation between two compounds; searching substruc-           Windows,
  Tookit [131]                  tures using SMARTS; rendering chemical structures; algorithms           Linux, MacOSX
                                for chemical graph theory; 3D conformer generation; various
                                types of fingerprint calculation; generation of QSAR descriptors
                              Supported file formats: SMILES, SMARTS, InChI, etc.

Open Eye Toolkit [132]        Real-time shape similarity for VS, lead hopping and shape cluster-      Microsoft          Cþþ; Wrappers are
                               ing; molecule rendering and depiction; 2D molecular similarity           Windows,           available for
                               calculation based on fingerprints; molecular property calculation        Linux, MacOSX      Python, Java,
                               and filtering; molecular docking and scoring; 3D conformer gen-                             and.NET
                               eration and superimposition.
                              Supported file formats: SMILES, InChI, RDF, etc.

ChemmineR [133]               Format Interconversions; similarity searching using various crite-      Microsoft          R
                                ria such as atom pairs, PubChem fingerprints etc.; rendering            Windows,
                                chemical structure images; providing various types of clustering        Linux, MacOSX
                                algorithms; searching PubChem database using various criteria
                                such as Id, SMILES, etc.; and visualization functions for com-
                                pound clustering
                              Supported file formats: InChI, SMILES, SDF

Indigo [134]                  Exact matching, substructure matching, SMARTS matching; mol-            Microsoft          Cþþ; Java, Python,
                               ecule fingerprinting, molecule similarity computation; molecular         Windows,           Wrapper is avail-
                               weight and molecular formula computation; combinatorial                  Linux, MacOSX      able for .NET
                               chemistry scripts; renderer plugin distributed together with the
                               Indigo API
                              Supported file formats: SMILES, SMARTS, RDF, etc.
                                                                                                                      Deep learning in drug discovery   |   1887



Table 5. Libraries and toolkits for protein analysis (including VS)

Tools and libraries               Basic properties and included descriptorsa                                    Operating systems         Programming languages

PROFEAT [95], ProPy               AAC, DC, TC (ProPy and PyDPI), autocorrelation, CTD, CTriad     Microsoft Windows,                      PROFEAT:
  [135], PyDPI [136]                (only PyDPI), SOCN, QSO, Pse-AAC, Am-Pse-AAC, topological       Linux                                 Web server
                                    descriptors (only PROFEAT), total amino acid properties (only                                         ProPy: Python
                                    PROFEAT)                                                                                              PyDPI: Python

protr/ProtrWebb [137],            AAC, DC, TC, autocorrelation, CTD, CTriad, SOCN, QSO, Pse-                    Microsoft Windows,        protr/ProtrWeb:
  Rcpi [138]                        AAC, Am-Pse-AAC, scales-based descriptors derived by PCA,                     Linux, MacOSX           Web server, R
                                    factor analysis, and multidimensional scaling, BLOSUM/PAM
                                    matrix derived descriptors, PSSM profiles, similarity meas-
                                    ures based on sequence alignment and GO annotation se-
                                    mantic similarity




                                                                                                                                                                     Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
camb [139]                        AAC, DC, TC, autocorrelation, CTD, CTriad, SOCN, QSO, Pse-                    Linux, Mac OS             Cþþ, Java, Python, R
                                    AAC, Am-Pse-AAC, Z-scales, T-scales, ST-scales, VHSE,
                                    MSWHIM, FASGAI, ProtFP8, BLOSUM62

ProFET [140]                      Various features based on biophysical quantitative properties,                Linux                     Python
                                    letter-based features, local potential features, information-
                                    based statistics, AA scale-based features, and transformed
                                    CTD features

BLAST [141], ClustalWc            Heuristic pairwise sequence alignments/database search                        Microsoft Windows,        Web server, C, Cþþ
  [142]                             (BLAST), multiple sequence alignments (ClustalW)                              Linux, MacOSX

DALI [143], MultiProt             Protein global structure alignments                                           MultiProt:Linux,          All: Web server,TM-
  [144], TM-align [145],                                                                                        TM-align: Linux             align:Fortran, Cþþ
  RCSB PDB
  Comparison Tool
  [146]

SiteEngine [147], APoc            Protein local structure alignmentsd                                           Linux                     SiteEngine/eMatchSite:
   [148], eMatchSite                                                                                                                        Web server
   [149], G-LosA [150]                                                                                                                    G-LosA/eMatchSite:
                                                                                                                                          Cþþ

POSSUM [151]                      PSSM profile-based feature descriptors                                        Microsoft Windows,        Web server, Perl, Python
                                                                                                                  Linux, MacOSX

GOSemSim [152]                    Gene Ontology annotation semantic similarity                                  Microsoft Windows,        R
                                                                                                                  Linux, MacOSX

FragHMMent [153]                  Prediction of residue-residue contacts                                        Linux                     Java

PSIPRED [154]                     Secondary structure prediction                                                Linux                     Web server, C

Naccess [155], POPS               Solvent accessible surface area                                               Naccess: Linux, POPS:     Naccess: Fortran, POPS:
  [156]                                                                                                           Microsoft Windows,        Java
                                                                                                                  Linux, MacOSX

PocketPicker [157]                Prediction of protein binding pockets                                         Linux                     PyMol plugin

SCREENc [158], trj_cavity         Identification of protein cavities                                            trj_cavity: Linux         SCREEN: Web server,
  [159]                                                                                                                                     trj_cavity: Cþþ

a
    Descriptor names are abbreviated according to information in Section 2.B Target Protein Descriptors.
b
    ProtrWeb only provides AAC, DC, TC, Autocorrelation, CTD, CTriad, SOCN, QSO, Pse-AAC and Am-Pse-AAC descriptors.
c
ClustalW has been retired and replaced with Clustal Omega. The original SCREEN tool is also replaced with SCREEN2.
d
    These tools can also be included in ‘prediction of protein binding pockets’ part, which are mainly used for this purpose.


prediction and estimation of protein-protein interactions. To fa-                             Open access web applications, online tools, data sets and
cilitate the retrieval of protein data and calculation of protein                          source codes for VS, provided in the websites or in the supple-
features, a vast number tools and data services have been con-                             mentary material of the reviewed studies, are given in Table 6.
structed. Some of currently available tools and libraries are                              Most of the VS studies in the literature describe methodologies
shown in Table 5 and explained in detail in the supplementary                              and test them on various data sets, without providing open ac-
material.                                                                                  cess web-services or tools that researchers can use to carry out
    1888      | Rifaioglu et al.



Table 6. Open access web services, online tools and data sets provided in the reviewed VS studies

Article                        Method/tool name                 Website                                                                      Resource type

Gfeller et al.[160]            SwissTargetPrediction            http://www.swisstargetprediction.ch                                          Web service

Shi et al. [161]               –                                http://www.bmlnwpu.org/us/tools/PredictingDTI_S2                             Source Code/Data set
                                                                  /METHODS.html

Yabuuchi et al. [162]          –                                http://msb.embopress.org/content/7/1/472                                     Data set (Supplementary)

Iwata et al. [11]              –                                https://pubs.acs.org/doi/abs/10.1021/acs.jcim.5b00444                        Data set (Supplementary)

Liu et al. [12]                SPACE                            http://www.bprc.ac.cn/space                                                  Web tool

Ma et al. [163]                –                                https://pubs.acs.org/doi/abs/10.1021/ci500747n                               Data set (Supplementary)




                                                                                                                                                                               Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Koutsoukas et al. [164]        –                                https://jcheminf.springeropen.com/articles/10.1186/s13321                    Source Code/Data set
                                                                  -017-0226-y                                                                  (Supplementary)

Wen et al. [85]                DeepDTIs                         https://github.com/Bjoux2/DeepDTIs_DBN                                       Source Code/Data set

Wallach et al. [165]           AtomNet                          –                                                                            Commercial

Altae-Tran et al. [166]        DeepChem                         https://github.com/deepchem/deepchem                                         Source Code/Data set

Soufan et al. [70]             DRABAL                           https://figshare.com/articles/ DRABAL/3309562                                Source Code/Data set



Table 7. Databases of chemicals/compounds, bioactivities and target proteins, statistics and links

Compound and                Statisticsa                                                                    Website                                             Version
bioactivity databases
                            Compounds                      Targets        Interactions

PubChem [1]                 93 977 773 (C) 235 653         10 341 (P)     233 799 255 (I) 1 252 820 (E) https://pubchem.ncbi.nlm.nih.gov                       03.12.2017
                               627 (S)
ChEMBL [2]                  1 735 442 (C)                  11 538 (P)    14 675 320 (I) 1 302 147 (E)      https://www.ebi.ac.uk/chembl                        v23
DrugBank [5]                9591 (D)                       4270 (P)      16 748 (I)                        http://www.drugbank.ca                              v5.0
STITCH [167]                500 000 (C)                   9 643 763 (P) 1.6 billion (I)                  http://stitch-beta.embl.de                          v5.0
BindingDB [168]             635 301 (C)                    7000 (P)      1 419 347 (I)                     http://www.bindingdb.org                            03.12.2017
BindingMoad [169]           12 440 (C)                     7599 (F)      25769 (I)                         http://bindingmoad.org                              Rel. 2014
KEGG [170]                  18 211 (C) 10 484 (D)          976 (P)       6502 (I)                          http://www.kegg.jp                                  Rel. 84.1
DCDB [171]                  904 (D) 1363 (DC)              805 (P)       –                                 http://www.cls.zju.edu.cn/dcdb/index.jsf            v2.0
T3DB [172]                  3673 (T)                       2087 (P)      42471 (I)                         http://www.t3db.ca/                                 v2.0

Side effect databases       Statisticsa                                                                    Website                                             Version

SIDER [173]                 1430 (D), 5868 (SE), 139 756 (A)                                               http://sideeffects.embl.de                          v4.1
                                       a
Metabolome databases Statistics                                                                            Website                                             Version

HMDB [174]                  114 089 (M)                                                                    http://www.hmdb.ca/                                 v4.0

Chemical databases          Compounds                                                                      Website                                             Version

ChemSpider [3]              62 000 000 (C)                                                                http://www.chemspider.com                           03.12.2017
ChEBI [4]                   53 495 (C)                                                                     https://www.ebi.ac.uk/chebi                         Rel. 158
ZINC [175]                  100 000 000 (C)                                                               http://zinc15.docking.org/                          ZINC 15

Target databases            Statisticsa                                                                    Website                                             Version

AAindex [176]               AAindex1:566 indices, AAindex2:94 matrices, AAindex3:47                        http://www.genome.jp/aaindex                        Rel. 9.2
                              contact potential matrices
UniProtKB [80]              Swiss-Prot: 556 196 (P), TrEMBL: 98 705 220 (P)                                http://www.uniprot.org                    v2017_11
InterPro [177]              2128 (SF), 20 410 (F), 8840 (DM)                                               https://www.ebi.ac.uk/interpro/           v66
Pfam [178]                  16 712 (F)                                                                     http://pfam.xfam.org/                     v31.0
RCSB PDB [81]               125 799 (P)                                                                    https://www.rcsb.org/                     28.11.2017
sc-PDB [179]                6326 (C), 4782 (P), 16 034 (I)                                                 http://bioinfo-pharma.u-strasbg.fr/scPDB/ Rel. 2017
CATH [180]                  6119 (SF), 434 857 (DM)                                                        http://www.cathdb.info                    v4.2
SCOPe [181]                 2008 (SF), 4851 (F), 244 326 (DM)                                              https://scop.berkeley.edu                 v2.06

a
Abbreviations in the statistic column: compound (C), substance (S), drug (D) protein (P), protein family (F), interaction (I), experiments (E), associations (A), toxin (T),
side effects (SE), drug combination (DC), metabolite (M), domain (DM), superfamily (SF).
                                                                                            Deep learning in drug discovery   |   1889



their own analysis. The underlying reason is that, successful VS      annotations for related protein-ligand interactions. In this
tools have potential to be employed in the pharmaceutical in-         sense, BindingMoad is especially convenient to be employed for
dustry; as a result, the researchers often choose to develop com-     the structure-based VS approaches. As an extensive network of
mercial products with their methods. There are several                biological systems, KEGG is a valuable resource for understand-
commercial VS services and tools on the market. We did not            ing functional hierarchies of biological events involving molecu-
provide any information regarding these commercial products,          lar interactions, pathways and disease mechanisms from
as they are out of scope of this study.                               molecular-level information of genes and genomes extracted
                                                                      from large-scale data sets of genome sequencing or other high-
Databases and gold-standard data sets                                 throughput experimental techniques. DrugBank database
                                                                      includes information regarding the approved and experimental
The aim of this chapter is to provide a brief overview of the
                                                                      drugs along with their target associations; hence, it is a small-
open access chemical and biological data repositories and the
                                                                      scale database. However, DrugBank covers almost all aspects of
available gold-standard data sets that are widely used in VS.
                                                                      drugs as a manually curated biomedical resource with high-
Compound and target databases, together with the tools that
                                                                      quality standards. The data obtained from DrugBank is often




                                                                                                                                            Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
they provide, are crucial for the development of novel VS meth-
                                                                      used in test sets for novel large-scale VS methods. SIDER and
ods. The databases for compounds, bioactivities and proteins
                                                                      STITCH are sister projects, where the former focuses on side ef-
and their statistics are given in Table 7.
                                                                      fect information, and the latter focuses on the compound-target
                                                                      interactions under biological networks point of view. Therefore,
Compound, bioactivity and target protein databases                    it is quite common to combine complementary features from
                                                                      these databases, when applicable. In addition to the abovemen-
With the improvements in the drug screening technologies and
                                                                      tioned resources, there are also useful databases such as DCDB,
VS methods, the amount of both the experimental bioassay
                                                                      HMDB and T3DB, which focus on drug combinations, human
data and computationally produced DTI data are increasing.
                                                                      metabolites and toxic substances, respectively. Considering
Therefore, researchers require structured chemical and bio-
                                                                      these bioactivity databases, PubChem, ChEMBL, Binding MOAD
logical databases to store and publish this vast amount of data
                                                                      and BindingDB represent activity data with quantitative meas-
in a well-organized way. A chemical database of bioactive mole-
                                                                      urements such as the IC50, EC50, Ki and potency, while
cules (i.e. a compound database) is a resource that contains sev-
                                                                      DrugBank, STITCH, KEGG, DCDB, HMDB and T3DB only provide
eral properties of chemical substances such as 2D and 3D
                                                                      the information regarding presence of an activity/interaction
structures, physical and chemical attributes, molecular descrip-
                                                                      between the corresponding drug-target pairs.
tors, side effects and clinical information, as well as targets and
                                                                          A protein information database includes protein sequences
activity measurements. The public release of large-scale experi-
                                                                      as well as their physico-chemical and biochemical properties,
mental bioactivity data, mostly from high throughput screening
                                                                      together with detailed functional annotation and structural in-
(HTS) assays, has started a new era in computational biomed-
                                                                      formation to provide data that can be used for various purposes,
ical research. Research groups from all around the world have
                                                                      including function prediction and drug discovery. Many com-
started to access and analyse the data, which boost the field of
                                                                      pound and target databases were constructed with the manual
computational drug discovery (specifically VS) in the past dec-
                                                                      curation of the literature by expert scientists. Most of the data-
ade. In this sense, the prominent bioactivity and compound
                                                                      bases also incorporate data from third-party resources and pro-
data resources can be listed as PubChem [1], ChEMBL [2],
                                                                      vide cross-references. UniProt is the main resource of protein
DrugBank [5], STITCH [167], BindingDB [168], BindingMoad [169],
                                                                      sequence and annotation [80]. It presents a comprehensive pro-
KEGG [170], SIDER [173], DCDB [171], HMDB [174] and T3DB [172].
                                                                      tein repository, a central hub, importing and organizing vast
Although the discussed databases have common properties,
                                                                      amount of information from third-party protein resources as
they also complement each other by providing different fea-
                                                                      well. The PDB includes experimental protein structure informa-
tures. For example, PubChem contains the largest bioactivity
                                                                      tion [81], which is crucial for structure-based VS studies, as well
data for compounds—mainly retrieved from HTS experiments—
                                                                      as for PCM. AAindex is a database of physico-chemical and bio-
and the other databases generally import data from PubChem.
                                                                      chemical properties of amino acids and a highly used resource
ChEMBL is also a large-scale compound and bioactivity data-
                                                                      for VS [176]. InterPro, Pfam, CATH and SCOP resources classify
base. However, one of the most significant differences of
                                                                      proteins in structural and functional groups/families, using pre-
ChEMBL from the other large-scale sources is that the provided
                                                                      defined curated sequence motifs and structural domains [177,
data are manually curated by experts from the literature in a
                                                                      178, 180, 181]. Further information about these data resources
comprehensive manner, making ChEMBL a more reliable re-
                                                                      can be obtained from the supplementary material.
source, whereas the PubChem data are non-curated. ChEMBL
also categorizes targets as ‘Single Protein’, ‘Protein Family’ and
‘Protein Complex’ and assigns a confidence score to state the
specificity of compound activity. The main advantage of using         Gold-standard data sets for VS
PubChem over the other resources is its unmatched high vol-
                                                                      In machine learning, the term ‘gold-standard data sets’ refers to
ume (i.e. in terms of the number of bioassays, bioactivities,
                                                                      reliable sets of information created to address a particular prob-
compounds and targets). Another bioactivity database
                                                                      lem, which can be used for the following purposes:
BindingDB contains only experimentally validated bioactivity
values of compound-target complexes without considering                • development (i.e. training and testing) of computational
other functional assay results. BindingDB directly provides val-         methods;
idation data sets for computational drug design studies. In con-       • adjustment of the parameters of computational methods;
trary to PubChem, ChEMBL and BindingDB, BindingMoad is a               • evaluation of the performance of trained models; and
small-scale bioactivity database, which includes high-                 • benchmarking to compare the performances of various predic-
resolution 3D structures of proteins and their ligand                    tion models.
   1890    | Rifaioglu et al.



    In VS, gold-standard data sets generally comprise manually              Another benchmark data set designed for VS is maximum
curated compound-target pairs and their bioactivity values. The         unbiased validation (MUV), which was generated from
abovementioned data repositories provide data that can be               PubChem bioactivity data by topological optimization based on
used for model training and benchmarking; however, it is not            a refined nearest neighbour analysis. MUV provides randomly
easy to understand which database to employ at which step, to           distributed sets of active compounds—selected from potential
obtain the required data. Therefore, data set construction is one       actives—and inactive compounds—selected from potential
of the critical steps in VS studies. Although these databases pro-      decoys—that minimizes the influence of data set bias on valid-
vide cross-references to each other to some extent, the data are        ation results. The workflow used for the generation of opti-
mostly disconnected, and it is often non-trivial to carry out data      mized MUV data set is also freely available as a software
integration operations on different resources, which requires           package that can be applied on other activity data sets for opti-
expert-level knowledge. As a result, expert curated gold-               mization. The data set and the software package can be
standard data sets are extremely valuable for the community.            accessed via https://www.tu-braunschweig.de/pharmchem/for
    Because of the lack of adequate experimental data and pub-          schung/baumann/muv [187].
licly available data repositories, it was a significant problem to          In 2012, Merck sponsored a drug target interaction challenge




                                                                                                                                                Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
define a suitable gold-standard data set for benchmark studies          over Kaggle data competition service (https://www.kaggle.com/
until 10 years ago. The early data sets were either too small or        c/MerckActivity). They provided 164 024 compounds for 15 bio-
proprietary. For example, a data set generated in 1988 for com-         logically relevant targets. For each activity, they provided a list
parative molecular field analysis included only 21 varied steroid       of chemicals along with their molecular descriptors and bio-
structures for the analysis of their binding affinities to human        activity measurement values. The participating teams tried to
corticosteroid- and testosterone-binding globulins [182]. In            predict the experimentally known held-out interactions among
2001, Hert et al. generated a data set for the comparison of dif-       the overall data set. The evaluation mechanism and the per-
ferent types of 2D fingerprints used in similarity-based VS with        formance results of the teams are available in the competition
a total of 11 activity class, each of which was involving active        page. Following the end of the competition, the held-out evalu-
compounds in a range of approximately 300–1200. However,                ation sets were released, which can now be used as benchmark-
this data set was derived from MDL Drug Data Report database,           ing data sets for different VS approaches. The data sets are
which is licensed and not publicly available [183].                     explained in the publication by Ma et al. [163] and available at
    As one of the first gold-standard data sets that is large enough    https://www.kaggle.com/c/MerckActivity/data.
and freely accessible, Yamanishi et al. created a data set with four        Another data set called Tox21 is also commonly used in ma-
classes (i.e. families) of targets that are enzymes, ion channels, G-   chine learning-based computational drug discovery applications.
protein coupled receptors (GPCRs) and nuclear receptors [90].           This data set has been generated by The Tox21 Data Challenge
These target families are explained in the supplementary material.      community in 2014 to evaluate the performances of different com-
The data set by Yamanishi et al. involves only human proteins and       putational methods in terms of toxicity prediction. The data set
was constructed using KEGG BRITE, BRENDA, SuperTarget and               comprises approximately 12 000 environmental chemicals and
DrugBank databases and generated mainly for evaluating and              approved drugs screened in 12 different bioassays related to nu-
training of their own VS method. This data set can be reached via:      clear receptor signalling and stress response pathways to reveal
http://web.kuicr.kyoto-u.ac.jp/supp/yoshi/drugtarget/. The numbers      their toxic effects based on the disruption of these processes [188].
of targets in these data sets are 664, 204, 95 and 26, whereas the          There are also novel approaches for generating gold-stand-
numbers of DTIs are 2926, 1476, 635 and 90, respectively, for each      ard data sets, especially for deep learning applications in DTI
class. An updated version of the data set was later created again by    prediction. Wu et al. developed a platform, MoleculeNet, as a
Yamanishi et al., including the same target classes [184]; this time    benchmark collection for machine learning methods used in
using the JAPIC database (http://www.japic.or.jp/). The numbers of      molecular systems. The curated data set of MoleculeNet con-
the targets in the updated set are the same as previous data set,       tains nearly 700 000 compounds retrieved from publicly avail-
and the numbers of the interactions are 1515, 776, 314 and 44, re-      able databases such as QM7/QM7b, QM8, QM9, ESOL, FreeSolv,
spectively, for each class. Yamanishi’s sets were generated to train    Lipophilicity and PDBbind for regression data sets and PCBA,
and test the performances of network/graph-based DTI prediction         MUV, HIV, BACE, BBBP, Tox21, ToxCast, ClinTox and SIDER for
methods; thus, they are among the most used benchmarking data           classification data sets. The data were split into training/valid-
sets for network/graph-based approaches. However, they usually          ation/test subsets and tested on a range of categories, such as
are not suitable for machine learning approaches, which require         quantum mechanics, physical chemistry, biophysics and physi-
large training data sets. Yamanishi’s gold-standard sets can be         ology. Furthermore, MoleculeNet provided evaluation metrics
downloaded from http://cbio.mines-paristech.fr/yyamanishi/phar         and open-source implementations of several well-known mo-
maco/.                                                                  lecular featurization methods and machine learning algo-
    Huang, Irwin and Shoichet have generated a benchmarking             rithms. All parts of MoleculeNet have also been integrated into
data set called directory of useful decoys (DUD) for testing VS         DeepChem open-source framework (https://github.com/deep
methods, by curating challenging decoys that have a low probabil-       chem/deepchem) [189]. Apart from these gold-standard sets,
ity of interacting with the selected targets. The DUD data set con-     there has also been efforts to generate purpose specific data
tained active compounds for the selected targets together with 50       sets [190], often using the ZINC database [175] as their resource.
decoys for each active compound, which have similar physico-            With the increased volume of open access experimental data in
chemical properties but different topology [185]. As an updated and     repositories such as PubChem, ChEMBL and ZINC the data
enhanced version of DUD (DUD-E) with more diverse target classes        resources for VS studies has been significantly changed, com-
such as GPCRs and ion channels (along with enzymes and nuclear          pared with 10 years ago. Novel data sets derived from these
receptors), DUD-E contains 22 886 ligands and their affinities          resources such as the DUD and MUV, together with the new al-
against 102 targets retrieved from the ChEMBL database, together        gorithmic approaches, are highly promising in terms of devel-
with property-matched decoys obtained from the ZINC database.           oping the field of computational drug discovery. The field of
The data set is freely available at http://dude.docking.org [186].      generating and utilizing gold-standard/benchmarking data sets
                                                                                                             Deep learning in drug discovery   |   1891




                                                                                                                                                            Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Figure 4. The steps of a typical feature-based virtual screening method for training a predictive model.


for VS has been extensively discussed in the recent works by                            because of they were published more than 5 years ago and were
Lagarde et al. and Xia et al. [190, 191].                                               the subject of previous VS field review papers.


                                                                                        Similarity-based approach
Machine learning applications in VS                                                     Similarity-based methods rely on the assumption that biologic-
The field of machine learning has been extensively reviewed                             ally, topologically and chemically similar compounds have
and discussed in several books [192]. There are two main                                similar functions and bioactivities and, therefore, they have
approaches in machine learning literature in terms of how the                           similar targets [160, 161, 197, 208]. In the similarity-based ap-
learning process is carried out, supervised learning and un-                            proach, the target associations of similar compounds (or the
supervised learning. In supervised learning, the objective is to                        compound associations of similar target proteins) are trans-
infer a function that maps the input data to the output class                           ferred between each other. Therefore, transfer approach is a
labels [193], whereas the aim in unsupervised learning is to                            term used interchangeably to define similarity-based methods.
learn the hidden structure of input data without having class                           In chemical space, similarities are calculated by searching mo-
labels. Unsupervised learning algorithms employ techniques to                           lecular substructure and isomorphism based on the representa-
discover relationships among the non-labeled input samples.                             tions of molecules such as SMILES and InChI. In target space,
The most popular applications of unsupervised learning are                              similarities are mainly calculated by sequence alignment meth-
clustering and dimensionality reduction. Once the groups and                            ods. The methods under this approach construct similarity
clusters are obtained with the application of an unsupervised                           matrices either for compounds or targets, or for both of them
learning method, each group can be inspected to assign seman-                           [207]. Subsequently, constructed similarity matrices are used by
tic meanings by experts [194]. Both supervised and unsuper-                             the machine learning models. Below, we provided reviews for
vised     machine     learning    techniques      are    used     in                    three similarity-based VS methods, which were published in
cheminformatics on a wide range of topics, including VS [195–                           the past few years.
206], yet most of the methods so far assumed the supervised ap-                             With the aim of identifying biologically and structurally
proach. The subject covered in this chapter is mostly the super-                        similar clusters of compounds, weighted clustering was pro-
vised learning applications in VS. A plethora of methods has                            posed by integrating multiple similarity matrices [197]. Two
been proposed for VS purposes in the past decade. These VS                              data sets were used: the epidermal growth factor receptor
methods use experimentally validated compound-target pairs                              (EGFR) and the fibroblast growth factor receptor (FGFR) data
and their features along with the bioactivity information to cre-                       sets. EGFR data set contained bioactivity assay readouts and
ate predictive models for future predictions of activities.                             gene expression profiles for 35 compounds and 3595 genes. In
    In terms of the methodological utilization of the input prop-                       FGFR data set, the chemical structure information, gene expres-
erties, VS methods can be divided into similarity-based and                             sion data and bioactivity assay readouts were available for 94
feature-based methods, although there is no such technical                              compounds and 1056 genes. Two similarity matrices were gen-
classification in the machine learning literature [192, 193, 201,                       erated based on the structural and the phenotypic properties.
207]. In the following sections, similarity-based and feature-                          Structural properties of compounds were represented by ECFP6
based VS methods are investigated, which is followed by the re-                         fingerprints, and similarities of compounds were calculated
cently popularized deep learning-based applications in VS. For                          using the Tanimoto coefficient. For the phenotypic similarity
this, we have mostly focused on the studies published in the                            matrix calculation, bioactivity readouts were used. The
past 3 years, some of which have aims beyond DTI prediction                             Euclidean distance was employed to calculate the phenotypic
(e.g. estimation of beneficial drug-drug combinations or ATC                            similarities between two compounds based on their bioactivity
code prediction). There are numerous examples of especially                             results on the same assays. Subsequently, generated similarity
ligand-based DTI prediction methods that are highly cited in                            matrices were used to perform clustering using a weighted clus-
the literature. We chose to leave these articles out of this review                     tering algorithm. The weighted clustering technique was shown
   1892   | Rifaioglu et al.



to be more efficient in terms of identifying structurally and bio-    of the query compound or by drawing 2D structure of com-
logically similar compounds compared with the individual clus-        pounds using the web tool provided. SwissTargetPrediction is
tering methods.                                                       available at http://www.swisstargetprediction.ch.
    A supervised similarity-based PCM method was described
for the detection of: (i) interactions between new drug candi-
dates and known targets and (ii) interactions between new drug        Feature-based approach
candidates and new targets [161]. The similarity between two          In Feature-based VS methods, each instance (i.e. compound
compounds was measured by a combination of non-structure-             and/or target) is represented by a numerical feature vector,
based score (ATC-based semantic similarity score) and 2D graph        which reflects various types of physico-chemical and molecular
structure-based score. ATC-based semantic similarity score was        properties of the corresponding molecules. Targets are usually
calculated by counting the common subgroups between ATC               modelled using their physical and chemical properties and sub-
code annotations of two compounds. 2D structure-based simi-           sequence distributions or functional attributes, whereas the
larity calculation was performed by aligning graph structures of      compounds are usually modelled using structural properties. In
compounds. The similarity score for a pair of targets was com-        a typical feature-based VS application, a set of compounds that




                                                                                                                                             Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
puted using a combination of a functional-similarity-based            is known to interact with a specific target is extracted from
(using Enzyme Commission -EC- numbers) score and a                    compound and bioactivity databases. Subsequently, feature
sequence-based similarity score. Functional similarity-based          vectors are generated for each compound. Finally, the con-
score was calculated by counting the number of common EC              structed feature vectors are fed to a machine learning algorithm
number annotations. For sequence-based similarity score calcu-        to create a predictive model for the interaction with the corre-
lation, subsequences in the ligand-binding domains were               sponding target. When a new query compound’s feature vector
extracted, and they aligned the extracted subsequences to cal-        is given to the trained model as input, the output of the predict-
culate similarity scores between targets. The data sets con-          ive model is either active or inactive against the corresponding
structed by Yamanishi et al. [90] for four classes of targets (i.e.   target protein (Figure 4). This is the so-called ligand-based ap-
GPCRs, ion channels, enzymes and nuclear receptors) were              proach in terms of the incorporated input feature types (i.e.
employed for the tests. A concept called ‘super-target’ was pro-      compound features). PCM methods also assume a similar meth-
posed to overcome the problem of the scarcity of training             odology, but they jointly model the target properties at the in-
instances in terms of targets. Similar targets were clustered,        put level along with the compounds, so that the query can be a
and it was assumed that if the drug interacted with a target, it      compound–protein pair, and the model predicts the presence of
would also interact with the other targets in the same super-         that specific interaction. Examples of feature-based VS methods
target cluster. For the prediction of new drug candidates for a       are given below.
known target, the following methodology was pursued: When a               A supervised machine learning methodology was proposed
new compound was given as input to the system, for each               by Liu et al. [12] using a combination of both similarity and
known target tx, a confidence score was calculated between the        feature-based approaches to predict drug–ATC code associa-
query compound and the super-target cluster that tx belonged          tions. DrugBank database was employed to create their positive
to, based on the drug associations of the targets in that super-      and negative training data sets. The total set was composed of
target cluster. Subsequently, another confidence score was cal-       1333 small molecule drugs and their ATC codes at various lev-
culated between query compound and tx based only on the drug          els. ATC code prediction problem was described as a binary clas-
associations of tx. Finally, these two scores were combined as a      sification problem. Therefore, for each ATC code, a positive
single prediction score. For the prediction of new drug candi-        training data set and a negative training data set were con-
dates for a new target, a similar procedure was followed. In this     structed. Known drug-ATC code pairs were retrieved to con-
case, the new target was considered as a member of most simi-         struct the positive training data sets. To construct a negative
lar super-target cluster based on its functional and sequence         training data set for each ATC code, they first removed the posi-
similarities.                                                         tive drug–ATC code pairs from all possible drug–ATC code pairs
    SwissTargetPrediction is a supervised similarity-based            and randomly selected samples from the remaining set. Then
method that combines 2D similarity and 3D similarity of com-          six scores were defined to calculate drug–drug similarities,
pounds with the aim of identifying new targets for query com-         which are based on chemical structures, functional groups, tar-
pounds [160]. ChEMBL database was employed to obtain known            get proteins, drug-induced gene expression profiles, side-effects
compound–target pairs. The training data set consisted of             and chemical–chemical associations. Each drug was repre-
280 381 small compounds for 2686 targets. When a compound             sented as a six-dimensional feature vector. The value of a cer-
was given as input to the system, a combination of 2D and 3D          tain feature was determined by taking the largest similarity
similarity scores were calculated between the query compound          score between the input drug and the drugs associated with the
and all compounds with known targets. To obtain 2D similarity         corresponding ATC code. Once the drugs were converted into
score, a compound was represented by FP2 fingerprints and the         feature vectors, the logistic regression method was used to train
2D similarity scores between the query compound and other             predictive models for each ATC code. When a new query com-
compounds were calculated by the Tanimoto coefficient. For            pound is given to the system, first, it is converted to the feature
the 3D similarity score, 20 different conformations of com-           vector based on the similarity values; then, it is given to the pre-
pounds were generated, and the Manhattan distance was used            dictive models as input to predict the candidate ATC codes. The
to calculate distances among all conformations of two com-            method, SPACE, is available at http://www.bprc.ac.cn/space.
pounds. The smallest distance was then chosen among the                   In the work by Cano et al. [68], the main objective was the in-
2020 distance scores, and it was converted into a 3D similarity      herent selection/ranking of features (see wrappers in feature se-
score. 2D and 3D similarity scores were combined as a single          lection section of supplementary material) and training a DTI
prediction score for targets. Finally, the system outputs a           prediction classifier using random forest. Directory of Useful
ranked list of targets based on the combined similarity scores.       Decoys (DUD) was used to create their training data set, which
Users can get predictions for a compound using SMILES string          was composed of kinases, nuclear hormone receptors and other
                                                                                          Deep learning in drug discovery   |   1893



proteins. The constitutional, charged partial surface area and       indications using a supervised classification method. In this
fingerprint-based descriptors were the input to the system. The      method, target proteins of the query drug and molecular fea-
performance of the model was compared with support vector            tures of diseases were used. Each drug–disease pair was repre-
machine (SVM) and neural network classifier-based models,            sented by a feature vector, and drug indication prediction was
and the random forest classifier was successful to select and        formulized as a binary classification problem, where the out-
rank most representative features, given a large set of input fea-   put of the regression-based classifier shows if the drug could
tures. In this setting, it was also observed that a reduced num-     be applicable to the paired disease. The cross-validation
ber of features drastically decreased the computational              results showed that IPTM and IPSC methods outperformed the
complexity of DTI prediction models.                                 previous methods from the literature.
    For drug repurposing, a combination of similarity and                A supervised feature-based PCM method was proposed for
feature-based supervised method was proposed by integrating          GPCR and protein kinase targets [162]. The positive training data
drug/compound, target protein, phenotypic effect and disease         set was generated using the GLIDA database by extracting ex-
association data from several sources [54]. The chemical struc-      perimental compound-target interactions, containing 5207
tures of drugs and compounds were retrieved from the                 interactions for 317 targets and 866 compounds [209]. Negative




                                                                                                                                         Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
ChEMBL database. Three different molecular descriptors were          training samples were generated among the unknown
used to represent compounds, which are ECFP4), Chemistry             compounds-target pairs. Compounds were converted into 929-
Development Kit (CDK) Fingerprints, and KEGG Chemical                dimensional molecular descriptors. Descriptors for targets were
FunKCF-S. The compounds were, thus, represented by 1024,             generated using a string kernel, resulting in 400-dimensional
1024 and 475 692 dimensional fingerprints. The obtained fea-         feature vectors. Two vectors, that is, compound and target
ture vectors were referred to as the ‘chemical profile’ of the       descriptors, were then concatenated for each positive and nega-
compounds. Phenotypic effects of drugs were obtained from            tive interaction. Finally, the generated feature vectors were fed
FDA Adverse Event Reporting System, and each of the 2594             to an SVM classifier to train predictive models for each target
drugs were represented as a 16 075-dimensional feature vec-          family. Selected novel drug predictions were also experimental-
tor, where each dimension represents the presence or absence         ly validated for both GPCR and protein kinase families.
of a phenotypic effect. This data set was named as the ‘pheno-           A supervised feature-based PCM method for the identifica-
typic profile’ of a drug. Compound–target interactions and the       tion of novel drug combinations was described by Iwata et al.
bioactivity values were obtained from seven different data-          [11]. Orange Book and the KEGG databases were proposed to ex-
bases. Their total activity set comprised 1 287 404 interactions     tract beneficial drug–drug combinations [170, 210]. Interacting
involving 519 061 compounds and 3736 targets. This data set          drug–target pairs were collected from seven different databases.
was referred as the ‘chemical protein interactome data set’.         Furthermore, 4007 DTIs were incorporated for 588 drugs and 930
Molecular features of diseases were obtained from the                targets. Each drug was represented by a 1078-dimensional bin-
International Classification of Diseases (ICD10) and the KEGG        ary feature vector, where 930 of them represent the presence or
DISEASE database. The diseases were represented as 6342-di-          absence of each target, and 148 of them represent the presence
mensional binary feature vectors, where each dimension rep-          or absence of ATC code annotations. Subsequently, each drug–
resents presence or absence of a molecular feature. Drug–            drug pair was represented as a binary feature vector by combin-
disease associations were obtained from medical books and            ing individual feature vectors of the corresponding drug pairs.
from the KEGG DRUG database. This data set comprised 5830            Finally, the obtained feature vectors were fed to a logistic re-
drug-disease associations involving 2271 drugs and 463 dis-          gression classifier. When a new drug–drug pair is given as a
eases. Disease–target associations were obtained from the            query to the system, the output was calculated as potentially
KEGG DRUG database. They created a data set consisting of            beneficial or not.
2062 disease-target associations for 250 diseases and 462                Another supervised PCM method was proposed for DTI pre-
therapeutic target proteins, and this data set was named as          diction [211]. In this approach, compounds were represented
the ‘disease-target association template’. Their prediction          using fingerprints, and targets were expressed as sequence
method was composed of three parts, which were called as             alignment-based profiles. First, the position-specific scoring
the Target Estimation with Similarity Search (TESS), Indication      matrices were generated for all target protein sequences.
Prediction by Template Matching (IPTM) and Indication                Subsequently, a local binary pattern method was adapted to ex-
Prediction by Supervised Classification (IPSC). In TESS, the aim     tract features from position-specific scoring matrices. In the
was to predict potential targets of a given drug based on simi-      end, targets and compounds were represented by 256- and 615-
larity search. Each compound was represented by a 3736-di-           dimensional feature vectors. Next, principal component ana-
mensional target interaction profile. The similarity search was      lysis was applied for both target and compound feature vectors
performed against the compounds in the chemical–protein              to obtain an uncorrelated and a reduced number of features.
interactome data set based on the chemical and phenotypic            Four different data sets were employed: enzymes, GPCRs, ion
profiles of the compounds. Subsequently, for each target, the        channels and nuclear receptors. The positive samples were
compounds that were associated with the corresponding tar-           interacting compounds-target pairs, and same number of nega-
get were retrieved, and the drug-target similarity score was         tive samples were selected randomly from remaining inter-
assigned using the similarity score between query drug and           action sets. Finally, obtained features were fed into
the most similar compound that were associated with the cor-         discriminative vector machine classifier which was proposed by
responding target. In IPTM, the aim was to predict novel drug        the same group. Support vector machine classifier based on the
indications for the query drugs. First, target proteins of the       same features was trained, and the performance of two classifi-
query drug were retrieved. For each target, the diseases that        cation methods was compared. The results were compared
were associated with the corresponding target were obtained          with three conventional methods, and this method had a better
from the disease target association template. This way, the          performance.
query drug was linked to the diseases based on their target              In terms of the methodological approach used in modelling
associations. In IPSC, the aim was to predict novel drug             the pairwise relationships, a highly studied topic is the
    1894     | Rifaioglu et al.




                                                                                                                                                              Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Figure 5. Schematic representations of different DNN architectures frequently used in the literature.




development of network or graph analysis-based DTI prediction                          network/graph-based methods can be given as Shi et al. [161],
methods. In these methods, compounds and targets are repre-                            Sawada et al. [54] and Li et al. [211], which are reviewed in this
sented as nodes on a graph, where the edges connecting these                           study. It is also important to note that the gold-standard data
nodes indicate interactions. Modelled this way, estimation of                          set generated by Yamanishi et al. (explained in the section enti-
unknown DTIs becomes a link prediction task. Various techni-                           tled: ‘Gold-Standard Data Sets for VS’) is suitable for testing net-
ques, borrowed from the fields of graph theory and social and                          work/graph-based DTI prediction methods.
biological network analysis, are employed to solve the problem                             In a review study by Chen et al., the available resources for
at hand. Frequently, the relationships in-between the com-                             DTI prediction were presented, including databases, web serv-
pounds (i.e. in terms of molecular/structural similarities) and                        ers and computational methods [213]. Methodological
in-between the targets (i.e. in terms of homology or protein-                          approaches were categorized as graph/network-based, machine
protein interactions) have been incorporated in the generated                          learning-based and other methods, and the advantages and dis-
networks to enrich the input information. An advantage of the                          advantages of each approach were discussed. For graph/
network/graph-based approach is that the system can work                               network-based drug discovery, the integration of different net-
well even when the number of training instances is low.                                work models and sequencing technologies has been indicated
Network/graph-based DTI prediction methods can be                                      to provide significant improvements for personalized medicine.
similarity-based, feature-based or a combination of both. One                          As a suggestion to further improve the DTI prediction perform-
seminal work on this subject is by Yamanishi et al. [184], where                       ance, the employment of heterogeneous training data by com-
the authors integrated both the similarities within the genomic                        bining different data sources was recommended. The graph/
space (using pairwise sequence alignment) and within the                               network-based approach (excluding artificial neural networks),
chemical space (using molecular and pharmacological effect                             which was highly employed in the DTI studies, especially be-
similarities) in their network, for the first time. In this study,                     tween 2006 and 2013 [67, 90, 184, 212, 214–218], was mostly left
chemical, pharmacological and genomic spaces are unified and                           out of this study to focus on novel DTI prediction approaches.
used together with the known DTIs to generate predictions for                              Both the similarity and the feature-based approaches are
target families of enzymes, ion channels, GPCRs and nuclear                            used extensively in the literature. One of the main advantages
receptors. In another study, Gönen [212] incorporated target                          of similarity-based approach is that when the problem involves
protein sequence similarities and compound molecular struc-                            heterogeneous data, different types of similarity matrices can
ture similarities in a kernelized Bayesian matrix factorization                        be combined in the same model. Another advantage of
framework to predict unknown DTIs. Other examples for                                  similarity-based methods is that, sophisticated kernel methods
                                                                                                     Deep learning in drug discovery    |   1895



Table 8. Deep learning architectures together with the VS studies that use each architecture

Architecture name        Description                                               DNN-based VS studies

                                                                                   Citation             Input protein         Input compound
                                                                                                        features              features

Feedforward DNN –        A feedforward DNN can be considered as the most           Dahl et al.          –                     Several different mo-
  FFDNN (an inter-         basic DNN architecture, which has multiple hid-           [238]                                      lecular descriptors
  changeably used          den layers that are usually fully connected to each     Ma et al. [163]      –                     Atom pairs and
  term in some of          other (Figure 5). These networks are mostly struc-                                                   donor-acceptor
  the resources:           tured to predict multiple number of tasks (usually                                                   pair descriptors
  multilayer percep-       targets in DTI prediction) in a single model (i.e.      Unterthiner          –                     ECFP12
  tron–MLP)                multi-task networks)                                      et al. [243]
                                                                                   Ramsundar            –                     ECFP4




                                                                                                                                                        Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
                                                                                     et al. [242]
                                                                                   Koutsoukas           –                     ECFP4
                                                                                     et al. [164]

Pairwise input neur-     PINNs are feedforward neural networks that take           Wang et al.          Binding sites         2D structural
  al network (PINN)        two different feature vectors as input and predicts      [244]                                       fingerprints
                           their relation as output. In some of the PINN appli-    Wan et al.           Amino acid trip-      2D structural
                           cations, the two individual input vectors are proc-      [245]                 lets in protein       fingerprints
                           essed by separate groups of neurons before they                                sequences
                           are merged at a subsequent fully connected layer.       Lenselink            Physicochemical       Morgan fingerprints
                           PINNs are especially suitable for the prediction of       et al. [246]         properties
                           pairwise relations such as DTIs

Recurrent neural         RNNs are specialized artificial neural networks that      Goh et al.           –                     SMILES strings
  network (RNN)            contain feedback loops to extract patterns using          [247]
                           not only the current input but also the previously
                           perceived inputs. RNNs successfully extract pat-
                           terns from sequential data such as texts, protein
                           sequences, audio signals and time series data.
                           RNNs mainly have applications in speech
                           recognition

Restricted               RBMs are single layer generative artificial neural net-   Wen et al. [85]      Sequence com-         2D structural
  Boltzmann ma-            works, which can learn probability distributions                               position               fingerprints
  chine (RBM)/Deep         given the training data. DBNs are constructed by                               descriptors
  belief network           stacking RBMs to solve more complex problems.           Wang et al.          Direct (e.g. compound-target binding) and
  (DBN)                    Different from FFDNNs, DBNs are trained stack-           [248]                 indirect (e.g. compound changes the
                           by-stack. DBNs are used in several applications                                level of expression of the target) interac-
                           such as clustering and generating objects such as                              tions on the multidimensional DTI
                           images.                                                                        network

Convolutional neur-      CNNs inherently extract the features hidden in the        Wallach et al.       3D binding sites      3D structures of
  al network (CNN)         input samples by applying sequential layers of            [165]                                      compounds
                           convolutions and pooling modules. The convolu-          Gonczarek            Binding pockets       3D structural
                           tion layers extract local patterns (sub-features) by      et al. [249]                               fingerprints
                           moving a window over the sample and the pool-           Goh et al.           –                     2D structure images
                           ing layers are used to sub-sample and reduce the          [250]                                      of compounds
                           features. CNNs are mainly used in image process-
                           ing applications.

Graph convolutional      GCNs are created by applying convoluting opera-           Kearnes et al.       –                     2D graphs of
  neural network           tions on graph encodings. GCNs can be used to             [251]                                      compounds
  (GCN)                    model any entity that is expressed as a graph           Altae-Tran           –                     2D graphs of
                           such as social networks and chemical                      et al. [167]                               compounds
                           compounds.




can be applied [207]. They are also relatively simple and easy to          properties of compounds and targets that play critical roles in
model. However, they are computationally not practical to                  DTIs, which leads to more interpretable results. Another advan-
apply on large data sets, as they require extremely high number            tage is that, a problem-specific feature selection can be per-
of similarity calculation operations. Considering the feature-             formed to obtain relatively more accurate predictions. One of
based methods, one advantage is that, they can reveal intrinsic            the challenges about the feature-based methods is the selection
   1896   | Rifaioglu et al.



of negative samples for the construction of negative training         the input signal from multiple connected neurons at the pre-
sets. Although chemical databases include experimentally vali-        ceding layer and modifies it before transmitting it to the next
dated DTIs, they do not provide sufficient number of experi-          neuron. A standard feedforward artificial DNN has three differ-
mentally validated non-interacting compound–target pairs.             ent types of layers: the input layer, hidden layers and the output
When this is the case, the frequently employed approach for           layer, each of which are composed of multiple parallel-
negative sample selection is to randomly select pairs from the        connected neurons. A neural network with two or more hidden
set remained after excluding the positive training samples.           layers is considered as a DNN [233]. The input features are dir-
However, this approach is problematic since the randomly              ectly fed to the input layer and after a number of non-linear
selected pairs may also include pairs that are interacting, which     transformations using hidden layers, the predictions are gener-
is unknown (and therefore not recorded in the source database)        ated at the output layer. Each output node corresponds to a task
so far. Negative sample selection is not only a problem for the       (i.e. class) to be predicted. If there is only one node in the output
VS field but also a problem for cheminformatics and bioinfor-         layer, then the corresponding network is referred as a single-
matics in general [219–221]. There are alternative algorithmic        task DNN. Otherwise, it is called a multi-task DNN.
methods to construct more reliable negative training data sets             A deep learning algorithm won the Kaggle Virtual Screening




                                                                                                                                              Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
[207, 213, 222–224]. The lack of sufficient negative training data    Challenge, which was sponsored by Merck, and it drew consid-
sets also leads to the class imbalance problem, which highly          erable attention to employing deep learning techniques for VS
affects the prediction performances of computational systems.         purposes [163, 238]. Recently, it was shown that deep learning
The class imbalance problem may produce a bias towards the            algorithms outperformed the state-of-the-art methods in nu-
class having most training samples, causing the model to give         merous VS studies [164, 165, 195, 238–243]. Several advantages
excessive number predictions for this class, resulting in a high      of deep learning architectures have been reported for VS:
number of false positive (FP) predictions. In their recent studies,
                                                                       • deep learning algorithms inherently build relationships between
Soufan et al. focused on the class imbalance and FP prediction
                                                                         multiple targets; therefore, they are suitable for multi-task
problems. Models using five different solutions were trained to
                                                                         learning;
overcome class imbalance problem and the performances of
                                                                       • they provide higher-level abstractions by building complex fea-
these systems were compared. Classifier performance aware
                                                                         tures from raw input data in a hierarchical manner and are able
methods were also used along with several evaluation metrics
                                                                         to identify the unknown structure in the data, and the observed
to reduce the FP rates [70, 71]. Another challenge for the feature-
                                                                         high performance of DNNs is usually attributed to this ability;
based methods is the high-dimensionality of feature vectors,
                                                                       • shared hidden units among the targets enhance the prediction
which can reach the order of millions [67, 225]. Extremely high-
                                                                         results of the targets having less training samples.
dimensional vectors create computational overhead, and they
often lower the accuracy of predictions. Usually combining dif-           There are several DNN techniques (or architectures), and
ferent types of informative features increases the performance        each has advantages and disadvantages according to the nature
of classifiers; however, after a certain point, adding more fea-      of the data being analysed and the types of features employed.
tures to the system starts to decrease the performance, which is      The most commonly used ones can be listed as feedforward
known as curse of dimensionality [226]. Therefore, feature-based      DNNs with multiple hidden layers [163] which can be consid-
methods may require the application of feature selection tech-        ered as the standard application, deep convolutional neural net-
niques to reduce dimensions and keep only the most relevant           works–CNNs–(highly used in computer vision), where each of
and distinctive features in the model. Various studies have           the several convolutional layers will capture a specific feature
been performed to analyse and compare feature reduction and           from the multi-structured input data [165, 239], and pairwise in-
selection techniques in the literature [227–232], which also have     put neural networks (PINNs), where the features belonging to
been discussed in the supplementary material.                         compounds and proteins can be fed to the model together [245].
                                                                      DNN-based techniques are also divided into two according to
                                                                      the number of prediction tasks in a model, such as the single-
Deep learning applications in VS                                      task and multi-task DNNs. Single-task networks are modelled
Deep learning algorithms have been extensively used in recent         in such a way that one model can only produce answer for one
years because of their successful results in computer vision,         specific question (e.g. is there an interaction between this com-
speech recognition and bioinformatics [233–236]. The term deep        pound–protein pair) [163], whereas multitask networks are
learning represents a group of machine learning approaches,           modelled to infer multiple unknowns in one model (e.g. which
which contain multiple data processing layers. Deep learning          of the 20 potential target proteins can interact with the input
algorithms yield successful learning of the representations of        compound) [238]. All of these DNN architectures can be consid-
the input data through multiple levels of abstraction [237]. Deep     ered under the title of feature-based machine learning methods.
neural networks (DNNs) are artificial neural network methods          Below we review a large collection of studies of deep learning
that have multiple hidden layers. In this sense, DNNs are con-        applications in computational drug discovery with an emphasis
sidered as a group of deep learning algorithms. DNNs convert          on DTI prediction. Table 8 summarizes frequently used DNN
the low-level features obtained from the input into more and          architectures in the field of VS and groups the reviewed studies
more complex features in each subsequent layer. An example            in terms of the employed DNN architectures. Figure 5 shows the
of a basic feedforward DNN (i.e. a multilayer perceptron—MLP)         schematic representations of those DNN architectures
architecture is given in Figure 5, along with other popular DNN       explained in Table 8.
architectures. In this figure, nodes correspond to neurons and            One of the early studies employed multi-task feedforward
the edges between nodes correspond to neural connections,             DNNs for the prediction of activities of compounds against 19
where the signal is transmitted. According to the model choice,       target assays from the PubChem database [238]. Active and in-
neurons at different layers can be fully connected to each other      active labels of compounds were used against each of the 19 tar-
or not. At each neuron, a non-linear activation function, whose       gets, and the training data set comprised 69 396 active and
coefficients are determined during the training procedure, takes      70 331 inactive compounds. The problem was stated as a
                                                                                          Deep learning in drug discovery   |   1897



classification problem, where inputs were the compound              performed best among the other methods. The following im-
descriptors, and outputs were the presence of interaction           portant observations were reported:
against the modelled targets. Furthermore, 3764 dimensional
                                                                     • the multi-task deep architecture achieved significant improve-
molecular descriptors were generated to represent the com-
                                                                       ment over standard machine learning algorithms;
pounds. The performance of a multi-task neural network was
                                                                     • the performance of multi-task networks increased as more tasks
compared with random forests, gradient boosted decision tree
                                                                       and data points were added;
ensembles and logistic regression methods. The results showed
                                                                     • shared bioactive compounds among targets had a significant
that multi-task neural networks performed best in most of the
                                                                       positive impact on performance.
cases. The performance of single-task and multi-task neural
networks was compared as well, and multi-task neural net-               The main difference between the study by Ramsundar et al.
works achieved better performance in the test cases. Feature se-    and the study by Unterthiner et al. is that, the number of known
lection was further performed. However, no significant              ligands for each target was much higher in this study (i.e. 2
performance gain because of feature selection was observed.         million samples for 1230 targets versus 40 million samples for
    To select hyper-parameters and compare single-task and          259 targets). In addition, the main concern of the study by




                                                                                                                                           Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
multi-task DNNs, Ma et al. [163] made use of Merck’s Kaggle         Ramsundar et al. was to discover the causes of performance
challenge data set along with the Merck’s in-house data sets.       changes based on parameter selections (i.e. number of tasks,
Each compound was represented as molecular descriptors              training data sizes and layer organizations), whereas in
based on atom pairs and donor–acceptor pair descriptors. In         Unterthiner et al., the main aim was to demonstrate the per-
total, there was 30 data sets, which included 129 295 unique        formance gain of multi-task DNNs over other baseline methods.
compounds. Several models were created using different hyper-           An investigative study was performed for virtual screening
parameters, and it was reported that the use of a single set of     by Koutsoukas et al. [164], using single-task feedforward DNNs.
hyper-parameters can perform better than using optimized            Their study was composed of two major parts: first, the effects
parameters for different data sets. The performance was com-        of the hyper-parameter choices on the performance were inves-
pared with the performances of models trained with random           tigated. In the second part, the aim was to compare the DNNs
forest classifier and DNNs achieved higher performance.             with other types of classifiers in terms of performance. ChEMBL
Furthermore, on the average, multi-task DNNs obtained better        database was used to create training data sets for seven differ-
prediction performance than the single-task DNNs. The per-          ent targets from diverse protein families and an individual pre-
formance of the single-task DNNs was reported to increase with      diction model was constructed for each target. Furthermore,
the increasing size of training data sets.                          7218 active compounds were tested against these targets, and
    In another early study, Unterthiner et al. [243] used multi-    the compounds were represented as 1024-dimensional molecu-
task DNNs for the prediction of activities of compounds for tar-    lar fingerprints. The rectified linear unit activation function per-
gets. ChEMBL database was used to obtain known compound–            formed better than the other activation functions during the
target interactions and the corresponding bioactivity values,       experiments. It was also reported that the number of neurons at
which were discretized as active, weakly active, weakly inactive    each layer that give the best performance was highly dependent
and inactive based on pre-defined bioactivity thresholds. This      on the data set and should be determined separately for each
way, a data set was generated that comprised 2 103 018 (972 268     model. The drop-out regularization helped to gain better per-
active—1 130 750 inactive) bioactivity measurements distrib-        formances around 50% drop-out rate. In the second part of the
uted across 5069 targets and 743 336 compounds. In the models,      study, the performance of DNNs was compared with Bernoulli
each compound was represented as about 13 million dimen-            Naive Bayes, k-nearest neighbour, random forest and SVM clas-
sional fingerprints using ECFP12 features and then the number
                                                                    sifiers, and DNNs outperformed all of them.
of features were reduced to 43 340 dimensions by discarding the         PINNs where inputs represented pairs of target–ligand fea-
features that were absent in the majority of compounds.             ture vectors are also a popular type of DNNs. Pursuing a PCM ap-
Finally, multi-task DNNs were trained where the inputs were         proach, Wang et al. considered target–ligand interaction as a
compound feature vectors and the outputs were target activity       binary classification problem, where inputs represented pairs of
values. The performance of their multi-task neural network was      target-ligand feature vectors, and the binary output represented
compared with support vector machine, binary kernel discrim-        the interaction prediction for the corresponding pair [244]. The
ination, logistic regression, k-nearest neighbour and Parzen-       training data set was obtained from sc-PDB database and com-
Rosenblatt methods. Multi-task neural network outperformed          prised 836 targets, 2710 ligands and 6830 target-ligand pairs
all other algorithms.                                               [179]. Binding sites of proteins were used as target features,
    A particular type of DNNs, pyramidal multi-task DNNs was        which were represented as 199-dimensional vectors. The com-
described and applied for VS [242]. In this pyramidal architec-     pounds were represented as 413 dimensional fingerprints.
ture, layers are organized such that each layer has less number     Subsequently, each known interacting target and ligand pair
of neurons than its previous layer. Training data sets were col-    was labelled as a positive example, and the remaining pairs
lected from four different publicly available data sources, which   were considered as the negative examples. This information
consisted of nearly 37.8 million experimental compound–pro-         was used then to train a four-layered pairwise neural network
tein interactions for 1.6 million compounds and 259 targets. The    model. The method achieved better performance than the con-
compounds were represented by ECFP4 fingerprints. Several           ventional methods from the literature in terms of several
experiments were conducted by changing the number of tasks          criteria.
and training samples in their models. The performance of pyr-           Wan et al. [245] proposed a DNN for DTI prediction. Their
amidal multi-task neural networks was compared with logistic        framework also included an unsupervised representation learn-
regression, random forest, single-task neural network, pyram-       ing for feature generation by identifying low-dimensional repre-
idal single-task neural network and one-hidden layer multi-         sentations of the initial input features. The initial input features
task neural network. Pyramidal multi-task neural network            were composed of Morgan fingerprints for compounds and
   1898   | Rifaioglu et al.



protein sequences for targets, which were embedded to a fixed         with different types of interactions. The interaction types were
low dimensional space (i.e. 200 dimensions for compounds and          divided between ligands and receptors into two groups as direct
100 for proteins) using natural language processing (NLP) tech-       and indirect interactions. The physical binding of small mol-
niques (i.e. latent semantic analysis and Word2vec). Sub-             ecule drugs to target proteins was referred to as direct inter-
structures in compounds and amino acid triplets in proteins           action. The indirect interactions corresponded to the effects of
were treated as words for the embeddings. The system was              the compounds on proteins by means other than direct binding
trained on large-scale ChEMBL bioactivity data by generating          (e.g. changing the expression level of the gene that encodes the
training set sizes of 360 835 positive and 93 903 negative exam-      target). The interaction type information was incorporated by
ples. These examples were selected using activity measurement         adding edge properties to their network. Besides, additional
values (i.e. IC50/Ki values  1 lM for positive and  30 lM for       models were constructed for predicting drug modes of action
negatives). The performance was measured using k-fold cross-          (e.g. activation and inhibition). DTI information in the
validation in different settings, and it was compared against         MATADOR and STITCH databases were used for the training
random forest as the baseline classifier, where the proposed ap-      and testing of their method, and it was found that the method
proach significantly surpassed on the difficult-to-predict set-       was able to predict different types of DTIs and drug modes of ac-




                                                                                                                                           Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
ting. The prediction performance was also measured on a test          tion with high accuracy. The proposed method was compared
set composed of DUD-E gold-standard data set interactions and         with a simple logic-based approach, and it performed better.
compared with another deep learning-based DTI prediction              Finally, new DTI predictions were produced using the proposed
method AtomNet [165]. The elevated performance has indicated          method and verified through literature evidence.
effectiveness of the word-embedding approach.                              DeepDTIs were developed for the prediction of DTIs using
    Lenselink et al. [246] proposed a PCM deep learning solution      deep belief network (DBN), which is constructed by stacking
to DTI prediction. The training data set was generated using          multiple RBMs [85]. In DeepDTIs, targets are not separated into
verified bioactivities in the ChEMBL database. Target protein         classes according to protein families to train individual models,
sequences were represented as 169-dimensional feature vectors         instead all targets in the training data are pooled to train one
based on their physico-chemical properties. Compounds were            predictive model. The training data was composed of DTIs from
represented by varying lengths of Morgan fingerprints (e.g.           the DrugBank database (i.e. 6262 DTIs between 1412 approved
4096, 2048, 512 and 256-dimensional). The interacting target-         drugs and 1520 targets). To generate input features, ECFP finger-
compound pairs were fed to multi-task DNN to create the pre-          prints were employed for compounds, and sequence compos-
dictive models. The performance change was investigated               ition descriptors were used for target proteins, and they were all
based on multiple criteria such as the length of the fingerprints,    merged to represent drug-target pairs (i.e. a 14 564-dimensional
input feature utilization approach (i.e. ligand-based against         vector for each pair). Experimental drug-target pairs from
PCM), the depth and the architecture of the DNNs. The perform-        DrugBank was used to assess the performance of DeepDTIs and
ance was compared with the models trained by naive Bayes,             to compare it with other ML methods (i.e. Bernoulli naive
random forest, support vector machines and logistic regression        Bayesian model, decision trees and random forests). The
classifiers for both ligand-based and PCM approaches, where-          method was also applied to predict the unknown DTIs between
ever possible. As a result, the DNN models outperformed the           all combinations of drug and targets in their training set and
models generated using conventional techniques, and the aver-         the most probable predictions were manually verified through
age performance of PCM-based models was slightly higher com-          literature-based evidence. Finally, to test the ability of DBN in
pared with the ligand-based ones.                                     abstracting the input and generating a more informative repre-
    SMILES2vec is a recurrent neural network (RNN) deep learn-        sentation of the data in each successive hidden layer, the trans-
ing solution to predict the same physical properties of com-          formed data generated at each layer was used to train a simple
pounds directly using the SMILES representations as the input         logistic regression classification model for the prediction of
[247]. The aim here was also similar to their previous study in       DTIs. The performance of the LR model increased with the
terms of performing minimal amount of feature engineering             increasing hidden layer depth, which indicated the effective-
and pre-processing for model construction. Recurrent DNNs             ness of the approach.
were used to train the predictive models and Bayesian opti-                The method ‘AtomNet’ by Wallach et al. [165] is one of the
mization technique was used to select the best hyperpara-             earliest applications of CNNs for structure-based VS. The pro-
meters. The performance results of SMILES2vec were compared           posed method incorporated both the compound and target fea-
with the performances of DNNs trained using engineered fea-           tures for training by using the 3D structural information of
tures. According to the results, SMILES2vec outperformed other        ligand–receptor (i.e. compound–target) complexes. 3D grids
methods on regression tasks and underperformed on classifica-         placed over the atomic coordinates in the ligand–receptor com-
tion tasks. The results of these two studies indicated the poten-     plexes were used as input to their CNN, where each grid con-
tial of deep learning in extracting relevant properties from the      tained numerical structural features such as atom type
training data even without carefully constructed features,            enumerations and structural protein–ligand interaction finger-
which may render feature extraction and selection applications        prints. Three data sets (i.e. the DUD-E set and two generated
unnecessary in the future.                                            data sets: a DUD-E like benchmark set composed of 78 904 ac-
    In one of the earliest applications of DNNs for DTI prediction,   tive compounds, 2 367 120 inactive compounds and 290 targets
restricted Boltzmann machines (RBMs), which is a two-layer un-        and another data set with experimentally verified inactive mol-
directed graphical model was employed [248]. An RBM is not            ecules composed of 78 904 active compounds, 363 187 inactive
considered as a deep architecture since it only contains one hid-     compounds for 290 targets, both constructed using ChEMBL)
den layer. However, an individual RBM was generated for each          were employed to train and validate their method. For the train-
target, and a large network composed of multiple RBMs was             ing of the system, targets that have at least one annotated bind-
implemented as the final model. The main aim in this study            ing site in sc-PDB database were used. The prediction results
was to construct a multidimensional DTI network model by              were compared with two state-of-the-art structure-based VS
incorporating DTIs from diverse set of compounds and targets          (i.e. docking) methods using abovementioned data sets, and the
                                                                                          Deep learning in drug discovery   |   1899



described method outperformed the other algorithms with a               A novel deep-learning architecture ‘iterative refinement
large margin. This study is significant in terms of indicating      long short-term memory’ was developed using graph CNNs, es-
that CNNs can be used to model the structural properties of lig-    pecially for protein targets with low number of training instan-
and–receptor complexes with a performance better than con-          ces [167]. The method allows the learning of sophisticated small
ventional docking-based approaches.                                 molecule features using one-shot learning methodology and
     A CNN architecture with a mixture of PCM and structure-        yield more reliable predictions when the training data set is
based DTI prediction approach was also proposed [249]. The          small. Training data sets were generated using assay results
method takes protein 3D structure information (i.e. the specific    from three different sources, which were Tox21 challenge data
binding pocket of the target) along with compound descriptors       set, SIDER database and MUV data set [173, 187, 241]. Drug-
(i.e. fixed-size 3D structural fingerprints based on learnable      target prediction problem was designed again as a binary classi-
atom convolution operations generated from ECFPs) in a              fication problem, and multiple models were trained for each
pairwise-input format. The insufficiency of current benchmark-      target, where inputs were 2 D graph structures of compounds,
ing data sets for testing structure-based methods was discussed     and outputs were binary variables as active or inactive. One-
and instead, a new data set generated from DUD-E, PDBBind           shot deep learning architecture was combined with iterative re-




                                                                                                                                          Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
and MUV data sets was described. The method was trained and         finement long short-term memories and graph convolutions.
tested by this described data set. The method was compared          Graph convolutional features of compounds were used as fea-
with the state-of-the-art methods (i.e. docking methods and         ture vectors to train neural network models. This novel method
AtomNet: another DNN-based approach), and the models                was compared with random forest as a baseline classifier. The
trained with learnt compound features resulted in better per-       proposed method obtained significant performance improve-
formance compared with the models trained with simple               ment on data sets having low number of training samples com-
ECFPs.                                                              pared with the baseline classifier. The models were released as
     Another CNN-based method for the prediction of chemical        a part of the open-source DeepChem framework (https://github.
properties of compounds such as binding, toxicity and free en-      com/deepchem/deepchem).
ergy solvation was described by Goh et al. [250]. CNN-based             According to the ‘deep learning for virtual screening’ studies
techniques are highly used in computer vision with high per-        published so far, DNNs are especially convenient for analysing
formance. The focus of this study was constructing predictive       the relationship between the compounds and targets since the
models with minimal amount of feature engineering and chem-         data is high dimensional, and the attributes contributing to mo-
ical knowledge. In this method, each compound was repre-            lecular interactions are not clearly known [238]. In these studies,
sented as an 8080 pixel sized image based on their 2D              the deep models have exhibited elevated DTI prediction per-
drawings, as shown in chemical databases. These images were         formance even with minimal data pre-processing and minimal
then fed to the CNN for classification. Three different data sets   parameter optimization. In these works, the authors mostly
were obtained from MoleculeNet benchmark database. The first        focus on discussing the applicability of deep learning techni-
data set was Tox21, which was composed of 8014 compounds            ques on DTI prediction problem over the architecture and
labelled as ‘toxic’ or ‘non-toxic’. The second data set was         hyper-parameter selections [167, 242, 243], concluding that deep
freeSolv data set, including 643 compounds with measured hy-        learning has a substantial potential to advance the field of com-
dration free energies of small molecules. Finally, HIV data set     putational drug discovery [163, 239].
included bioactivity measurements of 41 913 compounds                   Apart from DTI prediction, deep learning techniques are
against the inhibition of HIV replication. Two classification       also employed for other drug discovery-related purposes. For
models were separately trained using HIV and Tox21 data             instance, Mayr et al. developed DeepTox, an ensemble deep
sets, and a regression model was trained using the freeSolv         learning-based compound toxicity prediction method and
data set. The results were compared with the results of the         won the Tox21 data challenge [241]. Related to this, Maltarollo
models that were trained with conventional ECFP4 fingerprints       et al. reviewed the applications of various machine learning
using multi-task DNNs. The described method slightly outper-        approaches including DNNs for ADME-Tox (i.e. absorption,
formed the conventional feature utilization method in HIV           distribution, metabolism, excretion and toxicity) prediction
and freeSolv data sets and slightly underperformed in Tox21         [252]. Aliper et al. proposed a DNN-based therapeutic effect
data set.                                                           predictor for compounds, using only the drug-induced tran-
     A graph convolution deep learning method was described to      scriptomic profiles in different cell lines as input [253]. In
extract learnable features from the graph representations of        one of the earliest applications of deep learning in drug discov-
compounds (the vertices in the graphs correspond to atoms,          ery Lusci et al. proposed an ensemble of recursive neural net-
and edges correspond to bonds between atoms) and to perform         works to predict the molecular properties of compounds such
learning using the extracted features for DTI prediction [251].     as the aqueous solubility. The authors developed a web-based
Several data sets coming from PubChem, Tox21, MUV and DUD-          tool ‘AquaSol’ for the prediction of the aqueous solubility of
E were combined to achieve 38 million data points. The graph        compounds, which takes SMILES representations as input
structures of compounds were generated using SMILES repre-          [254].
sentations, and the extracted graphs were fed to the proposed           There are several review articles on deep learning applica-
DNN to train the system. The described models were compared         tions on the biomedical data [203, 235, 236, 239, 240, 250, 255,
with the models trained with multi-task DNN, random forest          256]. In some of these studies, the authors explained several
and logistic regression methods, which were trained using           DNN architectures that has been successfully applied on
ECFP4 fingerprints. The described method could not outperform       non-biomedical fields and discussed the current and poten-
the other methods but achieved a comparable performance.            tial applications on biomedicine [203, 235, 236, 239, 240]. In a
Nevertheless, this work stands as a proof of concept that indi-     few of these review studies, specific applications of DNNs in
cates graph convolutions can be a good alternative for employ-      VS have been discussed as well [239, 256, 257]; however,
ing deep learning for VS with a simple compound feature             most of the original research articles on this topic came out
encoding.                                                           just recently (in late 2016 and in 2017), which were not
     1900             | Rifaioglu et al.



included in these reviews. Apart from the machine learning-                                                                                       positive and the negative classes are imbalanced. Considering
based prediction methodologies, some review studies focused                                                                                       the VS data, the number of negative samples are usually signifi-
on available toolkits, frameworks, databases and representa-                                                                                      cantly higher than number of positive samples. For a failing pre-
tions/descriptors for computational drug discovery [37, 41,                                                                                       dictive model which classifies all instances as negative (i.e.
213, 257].                                                                                                                                        inactive or non-interacting), the accuracy measure would result
                                                                                                                                                  in overestimated performance. MCC is another measure which
                                                                                                                                                  also is a balanced performance calculation metric similar to the
Evaluation metrics and performance comparison of VS                                                                                               F1-score. It was reported that MCC can very well be used for per-
methods                                                                                                                                           formance evaluation when classes are imbalanced [258]. The
                                                                                                                                                  main difference between MCC and F1-score is that F1-score
Evaluating the performance of machine learning methods is
                                                                                                                                                  does not take TNs into account, whereas MCC does. Therefore,
crucial to be able to assess how well a method performs and to
                                                                                                                                                  using MCC for performance evaluation can be more convenient,
fairly compare the performances of different methods. Here, we
                                                                                                                                                  especially when one has a reliable negative training data set. All
demonstrate the most widely used evaluation metrics in the lit-
                                                                                                                                                  of the metrics explained above are used to measure the per-




                                                                                                                                                                                                                       Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
erature, which are precision, recall, F1-score, F0.5-score, accur-
                                                                                                                                                  formance of a predictive model at one point (i.e. at a selected
acy and Matthews correlation coefficient (MCC) (formulations
                                                                                                                                                  prediction score threshold, above which the corresponding
are given below together with quantitative ranges).
                                                                                                                                                  compound-target pair is predicted to be interacting/active, and
                                                                                                                                                  below which they are estimated to be non-interacting/inactive).
                                                                TP
                                   Precision ¼                        Range ½0; 1                                                          (1)   However, the generalization of the performance over the whole
                                                              TP þ FP
                                                                                                                                                  threshold spectrum is also required, especially to fairly compare
                                                             TP                                                                                   the performance of multiple methods. The area under the re-
                                     Recall ¼                      Range ½0; 1                                                             (2)
                                                           TP þ FN                                                                                ceiver operating characteristic (AUROC) curve (i.e. a 2D plot
                                                                                                                                                  where the horizontal and the vertical axes correspond to FPs
                                            2  Precision  Recall
                 F1 score ¼                                        Range ½0; 1                                                             (3)   rate and the TPs rate, respectively, drawn considering the per-
                                               Precision þ Recall
                                                                                                                                                  formance measures at different arbitrarily selected score
                                          1:25  Precision  Recall                                                                               thresholds) or the area under the precision versus recall curve
            F0:5 score ¼                                             Range ½0; 1                                                           (4)
                                           0:25  Precision þ Recall                                                                              (AUPR; i.e. a similar plot where the precision and recall values
                                                        TP þ TN                                                                                   are used as the two dimensions) are employed for this purpose.
                      Accuracy ¼                                     Range ½0; 1                                                           (5)   It is also important to note that the discriminative power of
                                                   TP þ TN þ FP þ FN
                                                                                                                                                  AUROC diminishes at low FPs rates; as a result, AUROC is usual-
                                      TP  TN  FP  FN
 MCC ¼ pﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ Range ½1; 1   (6)   ly considered inferior to AUPR. Considering the range of values
        ðTP þ FPÞ  ðTP þ FNÞ  ðTN þ FPÞ  ðTN þ FNÞ
                                                                                                                                                  that can be obtained using these metrics, 1 usually indicates a
                                                                                  FP                                                              perfect classifier, and the classifier performance decreases with
                 False positive rate ðFPRÞ ¼                                           Range ½0; 1                                         (7)
                                                                               FP þ TN                                                            the resulting measure getting closer to 0. As for MCC where the
                                                                                                                                                  range is between 1 and 1, the measure of 0 indicates a random
                       AUROC ¼ Area under the receiver operating
                                                                                                                                            (8)   classifier and 1 indicates a perfect negative correlation. As a
                                              characteristic curve Range ½0; 1                                                                   conclusion, the evaluation metrics should be selected based on
                                                                                                                                                  the nature of the problem at hand. Calculating the performance
                                                                                                                                                  of different systems using multiple evolution metrics is general-
    In the equations above, TP, FP, TN and FN represent the                                                                                       ly preferred to be able to observe the system behaviour from dif-
number of true positives, false positives, true negatives and                                                                                     ferent perspectives.
false negatives, respectively. Each of these metrics has different                                                                                    In most of the VS studies where a new predictive method-
properties. For example, precision refers to fraction of the cor-                                                                                 ology is developed, the performance of the proposed models is
rectly predicted samples (TP) among all positively predicted tar-                                                                                 measured using the abovementioned evaluation metrics and
gets, whereas recall (i.e. TPs rate) denotes the fraction of                                                                                      compared with the performance of the state-of-the-art methods
correctly predicted samples among all truly positive samples.                                                                                     from the literature. This process provides a general idea about
Evaluating the performance of methods using only precision or                                                                                     both the biological relevance of the results of the proposed
only recall may result in unrealistic conclusions. For example, if                                                                                method and its added value over the previously published
using only precision as the evaluation metric would results in                                                                                    approaches. Here, we combined the selected performance
overlooking the high number of FN predictions, since precision                                                                                    results from the reviewed deep learning studies and presented
does not take FNs into account. The same case is applied for the                                                                                  them in Table 9. Nearly all of the included works employed a
recall and the FPs. To overcome this issue, F1-score is employed,                                                                                 different test data set and used different evaluation metrics; as
which is a harmonic mean of precision and recall, to consider                                                                                     a result, it is not possible to make a cross performance compari-
both the FPs and FNs. F1-score gives equal weights to precision                                                                                   son between the methods mentioned in different studies.
and recall; therefore, both metrics are treated same. However,                                                                                    However, we included the results of the performance compari-
in some VS studies, reducing the number of FPs is considered to                                                                                   son provided in each individual study (i.e. the proposed method
be an important issue to provide more reliable predictions [70,                                                                                   is usually compared against a few other methods) in Table 9,
71]. For this, F0.5-score is used, where twice the weight is given                                                                                which indicates the effectiveness of each approach in a broad
to precision compared with recall, to minimize number of FP                                                                                       way. In other words, performance values given in each row of
predictions, in other words, to increase the probability of a posi-                                                                               Table 9 are comparable with each other. According to the
tive prediction to be a TP. Accuracy measure can be defined as                                                                                    reported performance comparison results in Table 9, deep
the fraction of correctly predicted samples among all samples                                                                                     learning-based models usually performed better when com-
in the training data set. Evaluating the system performance                                                                                       pared with shallow (i.e. non-deep learning) machine learning
based on accuracy may result in high bias, especially when the                                                                                    methods; however, in some cases the performance gain is only
Table 9. Predictive performance results and comparison reported in various deep learning-based VS studies

Article           Evaluation        Source of the test data Predictive performance results
                  metric            sets and Data set statis-
                                    tics (where available)    Proposed DNN      Compared methods
                                                              methoda

Dahl et al.                                                  Multi-task DNNb    Single-task DNN RFb            Decision Tree
  [238]                                                                                                           Ensembles
                  AUCb              PubChem                  0.825              0.793           0.783          0.795
                                    B: 19
                                    AC: 69 396
                                    IC: 70 331

Ma et al. [164]                                               Multi-task DNN    RF
                  Pearson correl-   Merck in house            0.496             0.423
                    ation             set and other data sets
                    coefficient     T: 15 (Merck)
                                    C: 164 024 (Merck)
                                    T: 15 (Other)
                                    C: 974 795 (Other)


Unterthiner                                                  Multi-task DNN     SVMb            BKDb           LRb             k-nearest    Parzen-       Bayesian         Similarity
  et al. [243]                                                                                                                    neighbour    Rosenblatt    Classifier       Ensemble
                  AUC               ChEMBL                   0.83               0.816           0.803          0.796           0.775        0.73          0.755            0.699
                                    T: 5069
                                    C: 743 336
                                    I: 2 103 018


Ramsundar                                                    Pyramidal multi-   LR              RF             Single-Task NN Pyramidal      Max{LR, RF,   Multi-task NN
  et al. [242]                                                 task                                               (STNN)         Single-      STNN,         (MTNN)
                                                               NNb (PMTNN)                                                       Task NN      PSTNN}
                                                                                                                                 (PSTNN)
                  AUC               PubChem Bioassay         0.873              0.801           0.800          0.795          0.809          0.824         0.842
                                    B: 128
                                    I: 282 000
                                    MUV                      0.841              0.752           0.774          0.732           0.745         0.781         0.797
                                    B: 17
                                    I: 15 000
                                    Tox21                    0.818              0.738           0.790          0.714           0.74          0.79          0.785
                                    T: 12
                                    I: 6000
                                                                                                                                                                                                  Deep learning in drug discovery


Koutsoukas                                                   DNN                SVM (rbf kernel) SVM (linear   RF              k-nearest    NBb
                                                                                                                                                                                                  |
  et al. [164]                                                                                      kernel)                       neighbour
                  Mean MCC          ChEMBL                   0.912              0.904            0.861         0.892           0.821        0.764
                                    T: 7                                                                                                                                                          1901
                                    AC: 7218

                                                                                                                                                                                    (continued)



                                                   Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Table 9. Continued
Article           Evaluation       Source of the test data Predictive performance results
                  metric           sets and Data set statis-
                                   tics (where available)    Proposed DNN      Compared methods                                                                                            1902
                                                             methoda

                                   IC: 72 082
Wang et al.                                                 PINNs               Bipartite Local   CS and PDb
 [244]                                                                             Model
                  AUC              sc-PDB                   0.959               0.799             0.858
                                   T: 836
                                                                                                                                                                                           | Rifaioglu et al.

                                   C: 2710
                                   I: 6830

Wan et al.                                                  DNN                 RF
 [245]            AUC              DrugBank                 0.792               0.686
                                   D: 2868
                                   T: 3314
                                   I: 9349
                  AUC              ChEMBL                   0.880               0.879
                                   AI: 156 083
                                   II: 39 857
                  AUC              Binding DB               0.875               0.855
                                   AI: 418 577
                                   II: 117 210
                  AUC              PDB-Bind                 0.880               0.763
                                   AI: 2188
                                   II: 578

Lenselink                                                   DNN PCMb            DNN QSAR          DNN Multi Class LR QSAR     SVM QSAR     NB QSAR      RF QSAR   RF Multi      RF PCM
  et al. [246]                                                                                                                                                       Class
                  AUC              ChEMBL                   0.894               0.879             0.89             0.858      0.858        0.679        0.868     0.502         0.845
                  MCC              T: 1, 227                0.610               0.600             0.63             0.572      0.572        0.380        0.630     0.010         0.670
                                   C: 204, 085
                                   I: 314, 767

Wen et al. [85]                                             Deep Belief Network Bernoulli NB      Decision Trees   RF
                  AUC              DrugBank                 0.916               0.754             0.768            0.910
                                   D: 1412
                                   T: 1520
                                   AI: 6262
                                   II: 6262
Wang et al.                                                 RBMs                Logic-based
 [248]                                                                             approach
                  AUC              MATADOR and STITCH 0.987                     0.921
                  AUC (precision   D: 784 (MATADOR)    0.896                    0.816
                    vs. recall)    T: 2431 (MATADOR)
                                   I: 13 064 (MATADOR)
                                   D: 598 (STITCH)
                                   T: 671 (STITCH)
                                   I: 3296 (STITCH)

                                                                                                                                                                             (continued)



                                                 Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
Table 9. Continued
Article          Evaluation          Source of the test data Predictive performance results
                 metric              sets and Data set statis-
                                     tics (where available)    Proposed DNN      Compared methods
                                                               methoda

Wallach et al.                                                    Conv. DNN                Smina
 [165]                                                               (AtomNet)
                 AUC                 ChEMBL-20 PMD                0.781                    0.552
                                     ChEMBL-20 in-actives         0.745                    0.607
                                     A subset of:
                                     T: 290
                                     AC: 78, 904
                                     IC: 2, 367, 120
                                     DUD-E-30                     0.855                    0.700
                                     DUD-E-102                    0.895                    0.696
                                     A subset of:
                                     T: 102
                                     AC: 22 886


Gonczarek                                                         Graph Conv. DNN          Neural               AutoDock Vina        Smina
  et al. [249]                                                                                fingerprints
                 AUC                 DUD-E                        0.567                    0.704                0.633                0.642
                                     T: 102
                                     AC: 22 886
                                     IC: 1
                                     million
                                     MUV                          0.474                    0.575                0.503                0.503
                                     B: 17

Kearnes et al.                                                    Graph Conv. DNN          MaxSim               LR                   RF                  Pyramidal
  [251]                                                                                                                                                     multi-task
                                                                                                                                                            NN
                 AUC                 PubChem Bioassay             0.908                    0.754                0.838                0.804               0.905
                                     B: 128
                                     I: 282 000
                                     MUV                          0.858                    0.638                0.736                0.655               0.869
                                     B: 17
                                     I: 15 000
                                     Tox21                        0.867                    0.728                0.789                0.802               0.854
                                     T: 12
                                     I: 6000

Altae-Tran                                                        Iterative refinement Graph Conv.              Siamese one-         Attention LSTM RF
  et al. [166]                                                       LSTMb                DNN                      shotlearning
                 AUC                 Tox21                        0.823                0.648                    0.820                0.801               0.586
                                     B: 12
                                                                                                                                                                                                                                           Deep learning in drug discovery


                                     SIDER                        0.669                    0.483                0.687                0.553               0.535
                                     27 side effects                                                                                                                                                                                       |
                                     MUV                          0.499                    0.568                0.601                0.504               0.754
                                     B: 17                                                                                                                                                                                                 1903

a
In the case of multiple DNN methods proposed, one of them is shown under the proposed method column and the rest are given under the group of compared methods.
b
 Abbreviations: T: target, D: drug, C: compound, AC: active compound, IC: inactive compound, I: interaction, B: bioassay, AI: active interaction, II: inactive interaction, DNN: deep neural network, RF: random forest, AUC: Area under
the ROC curve, SVM: support vector machine, BKD: binary kernel discrimination, LR: logistic regression, NB: naive Bayes, CS & PD: chemical substructures and protein domains, PCM: proteochemometric modelling, NN: neural net,
LSTM: long short-term memory.

                                                   Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
   1904    | Rifaioglu et al.



minor. Random forest classifier is generally the best performing              optimization steps have activity values below micromolar con-
shallow method, and its performance is close to the deep learn-               centrations. The reason behind relaxing this threshold to 10 mM
ing-based methods in many cases. Convolutional DNNs, which                    in computational studies is that, with more stringent values, the
employ target structure features, perform better than the con-                number of data points to be used in training is scarce. Naturally,
ventional structure-based VS methods (i.e. docking). There is no              using relaxed thresholds comes with the cost of noisy training
consensus regarding the performance comparison between                        data (e.g. labelling the cases, where the activity is not sufficient,
different deep learning-based architectures; nevertheless,                    as active). This issue is even more complicated during the selec-
multi-task architectures generally perform better than their                  tion of negative training data set instances (i.e. the drug-target
single-task counterparts. In terms of the input feature utiliza-              pairs that are labelled as non-interacting). There is no consensus
tion, methods that employ both the compound and target fea-                   on what constitutes a sufficient threshold, over which one can
tures together at the input level (i.e. PCM-based approaches)                 assume non-interaction. In different studies, values such as
perform better compared with the ones that employ only com-                   greater than 10, 20, 30, 40 or 100 lM are used. Data point scarcity
pound features.                                                               is even more pronounced in negative training data set selection.
                                                                              Since high IC50 values are not desirable, experimentally observed




                                                                                                                                                      Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
                                                                              high activity values are often not reported in the literature and in
                                                                              the bioactivity databases. In many cases experimentalists do not
Discussion and conclusion                                                     even measure the activity after the accepted near border active
                                                                              concentrations such as the 10 lM. In the end, there are few
In this survey, we focused on the recent machine learning appli-              instances to be used as negative training instances. This issue is
cations in VS with methods, tools, databases and the resources                generally known as the class imbalance problem in machine
that are used to construct models. First, we defined the terms                learning. The widely accepted solution to this problem in the
relevant to the field of VS and the importance of this field for              field of DTI prediction is removing the positive instances from all
the drug discovery process. We presented examples of VS stud-                 possible combinations of drugs and targets and randomly select-
ies that led to discoveries of novel bioactive compounds and                  ing cases from the remaining set. It is assumed that the ratio of
drugs. In the following parts of the study, we described several              truly active to inactive pairs is so low that random selection
types of features that are used in VS studies, especially for ma-             would yield a good quality negatives set. However, this is not al-
chine learning applications. We investigated various chemin-                  ways guaranteed as knowledge regarding the truly active to in-
formatics toolkits and libraries, which can handle different                  active ratio is not known. There are also alternative solutions to
representations of compounds, generate molecular descriptors                  this problem such as the advanced sampling techniques [259].
and carry out basic analyses. We examined currently available               • A similar issue is also reflected during the predictive perform-
chemical structure and bioactivity databases that are employed                ance calculations in model testing. In most applications, when
for data set generation. We also discussed gold-standard data                 the tested model predicts an active drug-target pair that was
sets that are frequently used to train and test VS models.                    marked as inactive in the validation set, the model is penalized
Subsequently, the two main machine learning approaches,                       with an FP count. However, there is always a chance that the pre-
namely, supervised and unsupervised, were discussed with sev-                 dicted activity would be true, but not experimentally proven yet
eral applications. We examined several VS methods based on                    (especially when the random selection process is employed in
the input feature representation (i.e. similarity-based and the               the generation of negative training sets). From a general perspec-
feature-based). Along with this, we discussed novel deep learn-               tive, the aim of constructing predictive models in the first place
ing applications, which outperformed the conventional meth-                   is identifying those unknown pairs that are probably interacting.
ods in terms of predictive performance. Our observations and                  Penalizing models in this sense directs them to predict only
comments about recent VS studies are given below together                     those drugs that are structurally similar to the known ones, and
with future perspectives.                                                     this is a common issue associated with a large portion of the
 • Today, the prediction performance of even the best conventional            conventional VS methods. Various performance metrics have
   VS methods is low. FP hits constitute the main problem in these            been proposed to tackle this issue by evaluating the performance
   methods. The precision measure should be considered during                 of predictive models from different angles (this topic is explained
   the method optimization procedure, since using only accuracy               and discussed in the section entitled: ‘Evaluation Metrics and
   may result in over optimistic evaluations. However, it is also im-         Performance Comparison of VS Methods’). One of the solutions
   portant to state that, FP hits are not considered as a problem in          proposed for negative test instance selection problem is employ-
   some of the practical applications. Nonetheless, there is room             ing decoys, which are compounds that have similar physico-
   for a great improvement, and the application of novel machine              chemical properties but different topologies compared with the
   learning methods for VS may remain as a non-trivial task for lon-          known active compounds for the selected targets. These decoy
   ger periods of time.                                                       molecules are inactive against the corresponding targets; as a re-
 • A significant issue in predictive model development in VS is the           sult, they can be used in negative test sets to accurately assess
   training data set construction. In DTI prediction, as in all ma-           the performance of the models regarding the FPs. The issue with
   chine learning applications, training sets should contain reliably         decoy sets is that they are available for just a few targets. Decoy
   labelled data. The labelling is usually a binary procedure, e.g. a         data sets are explained in the section entitled ‘Gold Standard
   certain compound is either interacting with the corresponding              Data sets for VS’.
   target (Label 1) or not (Label 0). However, in reality the interaction   • The ATC Classification System provides valuable information for
   is experimentally measured in a continuous scale (e.g. IC50 val-           the classification of drugs in terms of their therapeutic effect and
   ues measured in terms of molarity), and it is not clear what               their pharmacological and physico-chemical properties.
   should be the threshold activity value to assume interaction. In           Assigning an ATC code to a compound requires curation efforts,
   most computational research studies, the IC50 values of 10 lM or           as a result, only approved and experimental drugs have ATC
   lower are accepted as active. However, in drug development                 code annotations. Large-scale prediction of ATC codes for all
   pipelines most candidate drugs that pass the lead discovery and            compounds recorded in chemical databases can help to
                                                                                              Deep learning in drug discovery     |   1905



  identify the roles for these compounds. In addition, predicting          mainly comes from integrating different types of features in an
  new ATC codes for known drugs can be used to aid drug reposi-            ensemble/hybrid setting, where different features complement
  tioning. Currently, there are only a few ATC code prediction stud-       each other to produce a more complete picture. Since compo-
  ies in the literature, most of which have been proposed in               nents of the omic data have different structures (e.g. interac-
  the past few years. We expect to see more studies of this kind in        tomic data mostly define the pairwise relations between
  the future.                                                              proteins, transcriptomic data displays quantitative measure-
• Deep learning techniques have shown significantly better per-            ments in terms of how the expression of genes change under dif-
  formance for DTI prediction compared with the conventional               ferent conditions), generation of the feature vectors with the
  machine learning methods. As a result, we expect a significant           standardization of the information have critical importance.
  shift, not only in VS but also in the drug discovery field in gen-     • A significant factor affecting the performance of conventional
  eral, towards utilizing novel deep learning-based architectures in       machine learning models (i.e. non-deep learning-based techni-
  the near future. Besides, the flexibility of deep learning architec-     ques) is the quality of the input feature representation. The con-
  tures allows researchers to model DTIs in various ways, each of          structed feature vectors should accurately reflect various
  which may have specific advantages.                                      properties of compounds and/or targets that play roles in their




                                                                                                                                                 Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
• Most of the deep learning-based studies so far emphasized the            interaction. Usually, manual feature engineering is performed
  potential and applicability of DNNs for the development of effi-         for this purpose, where the aim is to generate or select the most
  cient VS methods; however, there are no public production pipe-          representative features for the DTI. Generating and manually
  lines to predict and publish large-scale DTIs. Considering the           testing these features is a tedious and an intensive process, and
  current availability of the chemical structures and bioactivity in-      automated feature selection methods are employed for this pur-
  formation in public databases, which is required for constructing        pose. Feature selection is especially important for methods that
  such pipelines, we expect to see DNN-based large-scale analyses          integrate large-scale omic data, since the raw feature vectors
  and novel web-services presenting their results in the near              produced by ensemble methods are usually quite large, which
  future.                                                                  increase the computational complexity and hinders the optimal
• Considering the problem of noise in the training data (especially        training of the systems. With the increasing interest in incorpo-
  in the negative training sets), which was discussed above, one           rating omic data for DTI prediction, we expect the feature selec-
  interesting point is that, deep learning methods have been               tion procedures to gain even more importance. For details
  reported to be robust against the noise in the training data, not        regarding the feature selection process, please refer to the sec-
  only for negatives but also for positives. It would be interesting       tion entitled ‘Feature Selection’ in the supplementary material.
  to observe the situation in DTI data. If DNN models can be stable      • It is reported in the deep learning literature that, as long as the
  against errors in the negative training data, the process of train-      models are trained successfully, DNNs are capable of extracting
  ing data preparation may become trivial. Nevertheless, we ex-            the information hidden in the data even without sophisticated
  pect to see new approaches in the literature to generate more            input features. The so called end-to-end learning approach
  reliable negative training data sets, especially for conventional        states that the multiple steps in a predictive procedure, such as
  machine learning techniques. One approach can be utilizing the           the data pre-processing, representative feature vector generation
  hierarchical structure of ATC classification system, as similar          and the prediction post-processing, can be automatically accom-
  ATC codes indicate similar functions and targets.                        plished by the predictive network model itself. For this purpose,
• In the literature, it was indicated that the prediction perform-         usually a task-specific complex architecture is required to be
  ance of computational methods was highly dependent on the                constructed by an expert. However, once the system is accurately
  targets. Therefore, target-specific machine learning and feature         constructed, it is easy to accomplish prediction tasks. The fea-
  selection methods can be investigated more to enhance accuracy           tures fed to an end-to-end learning system can be as simple as
  of predictions. To the best of our knowledge, there is no study in       one-hot-encodings of biomolecular sequences (i.e. n by 20 matri-
  the literature that employs target-specific feature selection.           ces filled with 0s and 1s, where n represents the sequence length,
  Conversely, it has been stated in the literature that deep learning      each of the 20 columns represent a unique amino acid and 1s in
  techniques do not require hand-crafted features generated with           the matrix show the presence of the corresponding amino acid
  the application of feature extraction and selection methods, and         at that position). DNNs are especially suitable for end-to-end
  simple encodings of the raw input data is sufficient for the mod-        learning approaches because of their modularity and complex
  els to produce high-quality predictions. This is because of the          nature. End-to-end learning-based DNN models are gaining
  ability of capturing the structures hidden in the data by building       popularity lately, and we expect to see successful applications in
  complex features in a hierarchical manner. We expect to see              VS in the near future.
  additional investigative studies to identify the status in the DTI     • A computational drug discovery topic that is rapidly gaining
  data.                                                                    popularity is the machine learning-based de novo drug design,
• A trend in DTI prediction that we expect to become more popular          proposed as a solution to the problem of reduced diversity of
  in the near future is integrating large-scale omic data (e.g. tran-      drug candidate compounds offered by the conventional predict-
  scriptomics, interactomics, epigenomics, metabolomics and                ive models. The aim behind the de novo drug design is identify-
  functional genomics) at the input level, to increase both the            ing novel drug candidates that are structurally significantly
  quality and the coverage of DTI predictions. Conventionally,             different compared with the ones already in the market (or the
  known bioactivities are used along with the structural attributes        ones in the development phase). Classical de novo drug design
  of compounds and/or target proteins to model the DTIs.                   methods follow a rather manual procedure, where the re-
  However, the recent accumulation of the omic data presents               searcher carries out a series of intensive computational proc-
  opportunities for the identification of the unknown parts of the         esses such as docking and/or molecular dynamics simulations.
  DTI space. The expected contribution of the omic approach                The desired molecular properties are extracted and combined
 1906   | Rifaioglu et al.



 with a fragment-based approach, to computationally generate                experimenting with deep learning libraries, frameworks and
 novel molecules. Various types of molecular properties can be              related tools to provide open-access data analysis instru-
 used for this process such as the physico-chemical properties              ments to the public (e.g. TensorFlow, Caffe, Theano, Torch,
 of compounds and the 3D structures of targets, including the               cuDNN and Apache Spark). However, there is still some time
 binding site information. At the end of a de novo drug design              before these systems (in terms of both hardware and software)
 process, the finalized computationally generated ‘non-existent’            become easily affordable, fully functional and available to the
 compounds are chemically synthesized and employed in bioas-                non-specialist.
 says to verify the predicted interactions against the corre-
 sponding targets. The directed approach used in classical de
 novo drug design produces reliable results, but the experiments
                                                                       Supplementary Data
 are time consuming, and the output is small scale. In machine         Supplementary data are available online at https://academ
 learning-based de novo drug design, first, the desired structural     ic.oup.com/bib.
 properties of molecules (i.e. the constraints) are identified (e.g.
 molecular attributes of a hypothetical compound that would
                                                                       Acknowledgements




                                                                                                                                              Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
 yield a high affinity to bind to a specific target, and the proper-
 ties that are required for the chemical synthesis and stability)      The authors thank Dr Marcus Bauman, (Baxendale Group,
 using ordinary labelled interaction data, similar to the classical    Department of Chemistry, University of Durham) for critical
 de novo drug design. After that, different varieties of these mol-    reading of the manuscript.
 ecules, which harbour the identified properties, are computa-
 tionally generated with a randomization factor to increase
                                                                       Funding
 diversity. This job is accomplished by generative models. This
 is followed by constructing the feature vectors for the compu-        This work was supported by the Turkish Ministry of
 tationally generated molecules and feeding them to an inter-          Development, KanSiL project (KanSil_2016K121540); the
 action prediction model, as the input. The output score               Newton/Katip Celebi Institutional Links program by
 obtained for each computationally generated molecule, which           TUBITAK, Turkey and British Council, UK (project no:
 indicates the probability of interaction, is fed back to the gen-     116E930); and the European Molecular Biology Laboratory
 erative model to create additional varieties, and the process         core funds.
 continues in an iterative manner until the optimal point (i.e.
 the maximum prediction probability) is achieved. Lately, DNNs
 are employed to construct both the generative and the testing              Key Points
 models in a fully automated manner [260]. It is also possible to
 construct just one model for both the generation and the test-             • There is room for great improvement in the predictive
 ing jobs, where the produced signals are transmitted back to                performances of VS methods.
 the initial (i.e. generative) layers using the backpropagation al-         • The class imbalance problem and high FP rates of cur-
 gorithm. We expect that, with the employment of DNN-based                    rent VS models are important issues to be considered
 models, the field of de novo drug design will start to produce               and handled carefully.
 truly novel drug candidates in the near future.                            • Deep learning is replacing the state-of-the-art in terms
• For some of the traditional ML methods, such as the SVM, low                of the employed machine learning techniques in the
 amount of training instances is often sufficient; however, the               bio-medical data analysis domain, because of signifi-
 training data should be error-free to generate a high-                       cantly better predictive performances.
 performance predictive model. It is generally the opposite for             • Deep learning is also changing the long-standing
 DNNs, as successful applications of DNN models are usually                   paradigms of machine learning regarding feature gener-
 trained with a large number of instances even though they con-               ation/selection and training data set quality require-
 tain high error rates in some cases. Although finding labelled               ments in the direction of reduced amount of manual
 data in this scale is not a problem in computer vision and NLP, it           intervention.
 usually is a difficult task considering the biological data.               • First applications of deep learning in DTI prediction
 Employment of the large-scale bioactivity data from public bio-              resulted in a significant boost in model performances.
 assay databases (e.g. ChEMBL, PubChem and BindingDB) is an                 • With the increasing number of available open access
 option that has already found applications in the literature.                programming libraries, toolkits and frameworks, to-
 Apart from that, we expect to observe training data set enrich-              gether with the elevated public interest in deep learning
 ment implementations for the deep learning applications on bio-              applications, we expect to see additional research stud-
 medical data.                                                                ies and also the first examples of deep learning-based
• One of the most important challenges regarding the develop-                 production pipelines for computational drug discovery
 ment of novel deep learning-based methods is still the com-                  (including DTI prediction) in the near future.
 putational complexity. Especially, system training processes
 using large-scale data requires extreme amounts of computa-
 tional power. There is a growing field of research on novel al-
 gorithmic approaches to reduce the complexity of DNN-based            References
 techniques without compromising the prediction perform-               1.    Kim S, Thiessen PA, Bolton EE. PubChem substance and
 ance. Apart from that, GPU-based technologies are emerging                  compound databases. Nucleic Acids Res 2016;44(D1):
 lately to provide affordable high-performance computational                 D1202–13.
 equipment to scale to the level of big data. The big-tech com-        2.    Bento AP, Gaulton A, Hersey A, et al. The ChEMBL bioactivity
 panies such as Google, IBM, Microsoft and Nvidia started                    database: an update. Nucleic Acids Res 2014;42:1083–90.
                                                                                            Deep learning in drug discovery   |   1907



3.  Williams A, Tkachenko V. The Royal Society of Chemistry           24. Powers RA, Morandi F, Shoichet BK. Structure-based discov-
    and the delivery of chemistry data repositories for the com-          ery of a novel, noncovalent inhibitor of AmpC b-lactamase.
    munity. J Comput Aided Mol Des 2014;28(10):1023–30.                   Structure 2002;10(7):1013–23.
4. Hastings J, De Matos P, et al. The ChEBI reference database        25. Yıldırım MA, Goh KI, Cusick ME, et al. Drug—target network.
    and ontology for biologically relevant chemistry: enhance-            Nat Biotechnol 2007;25(10):1119–26.
    ments for 2013. Nucleic Acids Res 2013;41:456–63.                 26. Hopkins AL. Network pharmacology: the next paradigm in
5. Law V, Knox C, Djoumbou Y, et al. DrugBank 4.0: shedding new           drug discovery. Nat Chem Biol 2008;4(11):682–90.
    light on drug metabolism. Nucleic Acids Res 2014;42:1091–7.       27. Li H, Gao Z, Kang L, et al. TarFisDock: a web server for identi-
6. Consortium TU. UniProt: a hub for protein information.                 fying drug targets with docking approach. Nucleic Acids Res
    Nucleic Acids Res 2015;43(D1):D204–12.                                2006;34:219–24.
7. Hertzberg RP, Pope AJ. High-throughput screening: new              28. Kinnings SL, Jackson RM. ReverseScreen3D: a structure-
    technology for the 21st century. Curr Opin Chem Biol 2000;            based ligand matching method to identify protein targets.
    4(4):445–51.                                                          J Chem Inf Model 2011;51(3):624–34.
8. Hopkins AL. Drug discovery: predicting promiscuity. Nature         29. Ripphausen P, Nisius B, Bajorath J. State-of-the-art in




                                                                                                                                             Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
    2009;462(7270):167–8.                                                 ligand-based virtual screening. Drug Discov Today 2011;
9. Paul SM, Mytelka DS, Dunwiddie CT, et al. How to improve               16(9–10):372–6.
    R&D productivity: the pharmaceutical industry’s grand             30. Chen B, Harrison RF, Papadatos G, et al. Evaluation of
    challenge. Nat Rev Drug Discov 2010;9(3):203–14.                      machine-learning methods for ligand-based virtual screen-
10. Schierz AC. Virtual screening of bioassay data. J Cheminform          ing. J Comput Aided Mol Des 2007;21(1–3):53–62.
    2009;1:21.                                                        31. Cheng T, Li Q, Zhou Z, et al. Structure-based virtual screen-
11. Iwata H, Sawada R, Mizutani S, et al. Large-scale prediction          ing for drug discovery: a problem-centric review. AAPS J
    of beneficial drug combinations using drug efficacy and tar-          2012;14(1):133–41.
    get profiles. J Chem Inf Model 2015;55(12):2705–16.               32. Lionta E, Spyrou G, Vassilatis DK, et al. Structure-based vir-
12. Liu Z, Guo F, Gu J, et al. Similarity-based prediction for ana-       tual screening for drug discovery: principles, applications
    tomical therapeutic chemical classification of drugs by inte-         and recent advances. Curr Top Med Chem 2014;14:1923–38.
    grating multiple data sources. Bioinformatics 2015;31(11):        33. Geppert H, Vogt M, Bajorath J. Current trends in ligand-
    1788–95.                                                              based virtual screening: molecular representations, data
13. Chen L, Zeng WM, Cai YD, et al. Predicting anatomical thera-          mining methods, new application areas, and performance
    peutic chemical (ATC) classification of drugs by integrating          evaluation. J Chem Inf Model 2010;50(2):205–16.
    chemical-chemical interactions and similarities. PLoS One         34. Lavecchia A, Di Giovanni C. Virtual screening strategies in
    2012;7:e35254.                                                        drug discovery: a critical review. Curr Med Chem 2013;20(23):
14. Ashburn T, Thor KB. Drug repositioning: identifying and               2839–60.
    developing new uses for existing drugs. Nat Rev Drug Discov       35. van Westen GJP, Wegner JK, IJzerman AP, et al.
    2004;3(8):673–83.                                                     Proteochemometric modeling as a tool to design selective
15. CR C, Sullivan D. New uses for old drugs. Infect Dis Clin North       compounds and for extrapolating to novel targets. Med Chem
    Am 1989;3:653–64.                                                     Commun 2011;2(1):16–30.
16. Boguski MS, Mandl KD, Sukhatme VP. Drug discovery.                36. Van Westen GJP, Swier RF, Cortes-Ciriano I, et al.
    Repurposing with a difference. Science 2009;324(5933):                Benchmarking of protein descriptor sets in proteochemo-
    1394–5.                                                               metric modeling (part 1): comparative study of 13 amino
17. Shoichet BK. Virtual screening of chemical libraries. Nature          acid descriptor sets. J Cheminform 2013;5:41.
    2004;432(7019):862–5.                                             37. Qiu T, Qiu J, Feng J, et al. The recent progress in proteoche-
18. Singh J, Chuaqui CE, Boriack-Sjodin PA, et al. Successful             mometric modelling: focusing on target descriptors, cross-
    shape-based virtual screening: the discovery of a potent in-          term descriptors and application scope. Brief Bioinform 2017;
    hibitor of the type I TGFbeta receptor kinase (TbetaRI). Bioorg       18(1):125–36.
    Med Chem Lett 2003;13:4355–9.                                     38. Cortés-Ciriano I, Ain QU, Subramanian V, et al.
19. Becker OM, Dhanoa DS, Marantz Y, et al. An integrated in sil-         Polypharmacology modelling using proteochemometrics
    ico 3D model-driven discovery of a novel, potent, and select-         (PCM): recent methodological developments, applications to
    ive amidosulfonamide 5-HT1A agonist (PRX-00023) for the               target families, and future prospects. Med Chem Commun
    treatment of anxiety and depression. J Med Chem 2006;                 2015;6(1):24–50.
    49(11):3116–35.                                                   39. Zheng M, Liu X, Xu Y, et al. Computational methods for drug
20. Rizzo RC, Wang DP, Tirado-rives J, et al. Validation of a model       design and discovery: focus on China. Trends Pharmacol Sci
    for the complex of HIV-1 reverse transcriptase with Sustiva           2013;34(10):549–59.
    through computation of resistance profiles. J Am Chem Soc         40. Koutsoukas A, Simms B, Kirchmair J, et al. From in silico tar-
    2000;122(51):12898–900.                                               get prediction to multi-target drug design: current data-
21. Brik A, Muldoon J, Lin YC, et al. Rapid diversity-oriented syn-       bases, methods and applications. J Proteomics 2011;74(12):
    thesis in microtiter plates for in situ screening of HIV prote-       2554–74.
    ase inhibitors. Chembiochem 2003;4(11):1246–8.                    41. Glaab E. Building a virtual ligand screening pipeline using
22. Keiser MJ, Setola V, Irwin JJ, et al. Predicting new                  free software: a survey. Brief Bioinform 2016;17(2):352–66.
    molecular targets for known drugs. Nature 2009;462(7270):         42. Morris GM, Goodsell DS, Halliday RS, et al. AutoDock-related
    175–81.                                                               material automated docking using a Lamarckian genetic al-
23. Doman TN, McGovern SL, Witherbee BJ, et al. Molecular                 gorithm and an empirical binding free energy function.
    docking and high-throughput screening for novel inhibitors            Comput Chem J Comput Chem 1998;19(14):1639–62.
    of protein tyrosine phosphatase-1B. J Med Chem 2002;45(11):       43. Ewing TJ, Makino S, Skillman AG, et al. DOCK 4.0:
    2213–21.                                                              search strategies for automated molecular docking of
   1908   | Rifaioglu et al.



    flexible molecule databases. J Comput Aided Mol Des 2001;15:          performance using eight fingerprint methods. J Mol Graph
    411–28.                                                               Model 2010;29:157–70.
44. Friesner RA, Banks JL, Murphy RB, et al. Glide: a new ap-         66. Kogej T, Engkvist O, Blomberg N, et al. Multifingerprint based
    proach for rapid, accurate docking and scoring. 1. Method             similarity searches for targeted class compound selection.
    and assessment of docking accuracy. J Med Chem 2004;47(7):            J Chem Inf Model 2006;46(3):1201–13.
    1739–49.                                                          67. Sawada R, Kotera M, Yamanishi Y. Benchmarking a wide
45. Verdonk ML, Cole JC, Hartshorn MJ, et al. Improved protein—           range of chemical descriptors for drug-target interaction
    ligand docking using gold. Proteins Struct Funct Bioinforma           prediction using a chemogenomic approach. Mol Inform
    2003;623:609–23.                                                      2014;33:719–31.
46. Kramer B, Rarey M, Lengauer T. Evaluation of the FlexX in-        68. Cano G, Garcia-Rodriguez J, Garcia-Garcia A, et al. Automatic
    cremental construction algorithm for protein- ligand dock-            selection of molecular descriptors using random forest: ap-
    ing. Proteins Struct Funct Genet 1999;37:228–41.                      plication to drug discovery. Expert Syst Appl 2017;72:151–9.
47. McGann M. FRED pose prediction and virtual screening ac-          69. Bender A, Jenkins JL, Scheiber J, et al. How similar are simi-
    curacy. J Chem Inf Model 2011;51(3):578–96.                           larity searching methods? A principal component analysis




                                                                                                                                             Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
48. Marialke J, Tietze S, Apostolakis J. Similarity based docking.        of molecular descriptor space. J Chem Inf Model 2009;49(1):
    J Chem Inf Model 2008;48(1):186–96.                                   108–19.
49. Brylinski M. Nonlinear scoring functions for similarity-          70. Soufan O, Ba-Alawi W, Afeef M, et al. DRABAL: novel method
    based ligand docking and binding affinity prediction. J Chem          to mine large high-throughput screening assays using
    Inf Model 2013;53(11):3097–112.                                       Bayesian active learning. J Cheminform 2016;8:64.
50. Kawabata T, Nakamura H. 3D flexible alignment using 2D            71. Soufan O, Ba-Alawi W, Afeef M, et al. Mining chemical activ-
    maximum common substructure: dependence of prediction                 ity status from high-throughput screening assays. PLoS One
    accuracy on target-reference chemical similarity. J Chem Inf          2015;10:e0144426.
    Model 2014;54(7):1850–63.                                         72. Tutorial: Fingerprints –MACCS, 2018. https//openbabel.org/
51. Drwal MN, Griffith R. Combination of ligand- and structure-           wiki/TutorialFingerprints, (8 January 2018, date last
    based methods in virtual screening. Drug Discov Today                 accessed).
    Technol 2013;10(3):e395–401.                                      73. Rogers D, Hahn M. Extended-connectivity fingerprints. J
52. Sliwoski G, Kothiwale S, Meiler J, et al. Computational meth-         Chem Inf Model 2010;50(5):742–54.
    ods in drug discovery. Pharmacol Rev 2014;66(1):334–95.           74. Sheridan RP, Kearsley SK. Why do we need so many chem-
53. Lounkine E, Keiser MJ, Whitebread S, et al. Large-scale pre-          ical simialrity search methods? Ddt 2002;7(17):903–11.
    diction and testing of drug activity on side-effect targets.      75. Bajusz D, Rácz A, Héberger K. Why is Tanimoto index an ap-
    Nature 2012;486(7403):361–7.                                          propriate choice for fingerprint-based similarity calcula-
54. Sawada R, Iwata H, Mizutani S, et al. Target-based drug repo-         tions? J Cheminform 2015;7:20.
    sitioning using large-scale chemical-protein interactome          76. Todeschini R, Consonni V. Handbook of Molecular Descriptors.
    data. J Chem Inf Model 2015;55(12):2717–30.                           Weinheim, Germany: Wiley-VCH, 2008.
55. Krüger DM, Evers A. Comparison of structure- and ligand-         77. Wood DJ, Vlieg J, De Wagener M, et al. Pharmacophore
    based virtual screening protocols considering hit list com-           fingerprint-based approach to binding site subpocket simi-
    plementarity and enrichment factors. ChemMedChem 2010;                larity and its application to bioisostere replacement. J Chem
    5(1):148–58.                                                          Inf Model 2012;52(8):2031–43.
56. Marrone TJ, Briggs JM, McCammon JA. Structure-based drug          78. Vidal D, Thormann M, Pons M. LINGO, an efficient holograph-
    design: computational advances. Annu Rev Pharmacol Toxicol            ic text based method to calculate biophysical properties and
    1997;37:71–90.                                                        intermolecular similarities. J Chem Inf Model 2005;45(2):386–93.
57. Anderson AC. The process of structure-based drug design.          79. Öztürk H, Ozkirimli E, Özgür A. A comparative study of
    Cell Chem Biol 2014;128:189–90.                                       SMILES-based compound similarity functions for drug-
58. Weininger D. SMILES, a chemical language and information              target interaction prediction. BMC Bioinformatics 2016;17:128.
    system. J Chem Inf Comput Sci 1988;28(1):31–6.                    80. The UniProt Consortium.UniProt: the universal protein
59. Heller SR, McNaught A, Pletnev I. InChI, the IUPAC inter-             knowledgebase. Nucleic Acids Res 2017;45(D1):D158–69.
    national chemical identifier. J Cheminform 2015;7:23.             81. Berman HM, Westbrook J, Feng Z, et al. The Protein Data
60. Homer RW, Swanson J, Jilek RJ, et al. SYBYL line notation             Bank. Nucleic Acids Res 2000;28(1):235–42.
    (SLN): a single notation to represent chemical structures,        82. Ong SA, Lin HH, Chen YZ, et al. Efficacy of different protein
    queries, reactions, and virtual libraries. J Chem Inf Model           descriptors in predicting protein functional families. BMC
    2008;48(12):2294–307.                                                 Bioinformatics 2007;8(1):300.
61. Todeschini R, Consonni V. Molecular Descriptors for               83. Shaikh N, Sharma M, Garg P. An improved approach for pre-
    Chemoinformatics, Vol. I and II. Weinheim, Germany: Wiley-            dicting drug–target interaction: proteochemometrics to mo-
    VCH, 2009.                                                            lecular docking. Mol Biosyst 2016;12(3):1006–14.
62. Cereto-Massagué A, Ojeda MJ, Valls C, et al. Molecular finger-   84. Ain QU, Méndez-Lucio O, Ciriano IC, et al. Modelling ligand
    print similarity search in virtual screening. Methods 2015;71:        selectivity of serine proteases using integrative proteoche-
    58–63.                                                                mometric approaches improves model performance and
63. Willett P. Similarity-based virtual screening using 2D finger-        allows the multi-target dependent interpretation of fea-
    prints. Drug Discov Today 2006;11(23–24):1046–53.                     tures. Integr Biol 2014;6(11):1023–33.
64. Riniker S, Landrum GA. Open-source platform to benchmark          85. Wen M, Zhang Z, Niu S, et al. Deep-learning-based drug-target
    fingerprints for ligand-based virtual screening. J Cheminform         interaction prediction. J Proteome Res 2017;16(4):1401–9.
    2013;5:26.                                                        86. Sun M, Wang X, Zou C, et al. Accurate prediction of RNA-
65. Duan J, Dixon SL, Lowrie JF, et al. Analysis and comparison of        binding protein residues with two discriminative structural
    2D fingerprints: insights into database screening                     descriptors. BMC Bioinformatics 2016;17:231.
                                                                                              Deep learning in drug discovery   |   1909



87. Nanni L, Lumini A, Brahnam S. A set of descriptors for iden-        105. Schneider G, Wrede P. The rational design of amino acid
     tifying the protein-drug interaction in cellular networking.            sequences by artificial neural networks and simulated mo-
     J Theor Biol 2014;359:120–8.                                            lecular evolution: de novo design of an idealized leader pep-
88. Wu D, Huang Q, Zhang Y. Screening of selective histone                   tidase cleavage site. Biophys J 1994;66(2):335–44.
     deacetylase inhibitors by proteochemometric modeling.              106. Chou KC. Prediction of protein subcellular locations by
     BMC Bioinformatics 2012;13:212.                                         incorporating quasi-sequence-order effect. Biochem Biophys
89. Zheng X, Ding H, Mamitsuka H, et al. Collaborative matrix                Res Commun 2000;278(2):477–83.
     factorization with multiple similarities for predicting drug-      107. Grantham R. Amino acid difference formula to help explain
     target interactions. ACM 2013;1025–33.                                  protein evolution. Science 1974;185(4154):862–4.
90. Yamanishi Y, Araki M, Gutteridge A, et al. Prediction of            108. Chen Y, Li W, Cai N. Predicting protein structural class based
     drug—target interaction networks from the integration of                on ensemble binary classification. In: 2009 Fifth International
     chemical and genomic spaces. Bioinformatics 2008;24:232–40.             Conference on Natural Computing, New Jersey: IEEE, 2009,
91. Li Y, Yang J. Structural and sequence similarity makes a sig-            167–70.
     nificant impact on machine-learning-based scoring func-            109. Chou KC. Prediction of protein cellular attributes using




                                                                                                                                               Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
     tions for protein-ligand interactions. J Chem Inf Model 2017;           pseudo- amino acid composition. Proteins Struct Funct Genet
     57(4):1007–12.                                                          2001;255:246–55.
90. Hvidsten TR, Kryshtafovych A, Komorowski J, et al. A novel          110. Henikoff S, Henikoff JG. Amino acid substitution matrices
     approach to fold recognition using sequence-derived prop-               from protein blocks. Proc Natl Acad Sci USA 1992;89(22):
     erties from sets of structurally similar local fragments of             10915–19.
     proteins. Bioinformatics 2003;19:ii81–91.                          111. Dayhoff MO, Schwartz RM, Orcutt BC. A model of evolution-
93. Hawkins JC, Zhu H, Teyra J, et al. Reduced false positives in            ary change in proteins. Atlas Protein Seq Struct 1978;5(Suppl
     PDZ binding prediction using sequence and structural                    3):345–51.
     descriptors. IEEE/ACM Trans Comput Biol Bioinforma 2012;9:         112. Needleman SB, Wunsch CD. A general method applicable to
     1492–503.                                                               the search for similarities in the amino acid sequence of two
94. Yamanishi Y, Pauwels E, Saigo H, et al. Extracting sets                  proteins. J Mol Biol 1970;48(3):443–53.
     of chemical substructures and protein domains                      113. Smith TF, Waterman MS. Identification of common molecu-
     governing drug-target interactions. J Chem Inf Model 2011;              lar subsequences. J Mol Biol 1981;147(1):195–7.
     51(5):1183–94.                                                     114. Gribskov M, McLachlan A, Eisenberg D. Profile analysis: de-
95. Baroni M, Cruciani G, Sciabola S, et al. A common reference              tection of distantly related proteins. Proc Natl Acad Sci USA
     framework for analyzing/comparing proteins and ligands.                 1987;84(13):4355–8.
     Fingerprints for Ligands and Proteins (FLAP): theory and ap-       115. Yu X, Zheng X, Liu T, et al. Predicting subcellular location of
     plication. J Chem Inf Model 2007;47:279–94.                             apoptosis proteins with pseudo amino acid composition:
96. Rao HB, Zhu F, Yang GB, et al. Update of PROFEAT: a web ser-             approach from amino acid substitution matrix and auto co-
     ver for computing structural and physicochemical features               variance transformation. Amino Acids 2012;42(5):1619–25.
     of proteins and peptides from amino acid sequence. Nucleic         116. Kufareva I, Abagyan R. Methods of protein structure com-
     Acids Res 2011;39(Suppl 2):W385–90.                                     parison. Methods Mol Biol 2012;857:231–57.
97. Li ZR, Lin HH, Han LY, et al. PROFEAT: a web server for com-        117. Zhang Y, Skolnick J. Scoring function for automated assess-
     puting structural and physicochemical features of proteins              ment of protein structure template quality. Proteins Struct
     and peptides from amino acid sequence. Nucleic Acids Res                Funct Bioinforma 2004;57(4):702–10.
     2006;34:W32–7.                                                     118. Couto FM, Silva MJ, Coutinho PM. Measuring semantic simi-
98. Chou KC. Using amphiphilic pseudo amino acid compos-                     larity between gene ontology terms. Data Knowl Eng 2007;
     ition to predict enzyme subfamily classes. Bioinformatics               61(1):137–52.
     2005;21(1):10–19.                                                  119. Tian F, Zhou P, Li Z. T-scale as a novel vector of topological
99. Sandberg M, Eriksson L, Jonsson J, et al. New chemical                   descriptors for amino acids and its application in QSARs of
     descriptors relevant for the design of biologically active pep-         peptides. J Mol Struct 2007;830(1–3):106–15.
     tides. A multivariate characterization of 87 amino acids.          120. Yang L, Shu M, Ma K, et al. ST-scale as a novel amino acid de-
     J Med Chem 1998;41(14):2481–91.                                         scriptor and its application in QSAM of peptides and ana-
100. Zaliani A, Gancia E. MS-WHIM scores for amino acids: a new              logues. Amino Acids 2010;38(3):805–16.
     3D-decription for peptide QSAR and QSPR studies. J Chem Inf        121. Berkholz DS, Krenesky PB, Davidson JR, et al. Protein geom-
     Comput Sci 1999;39(3):525–33.                                           etry database: a flexible engine to explore backbone confor-
101. Mei H, Liao ZH, Zhou Y, et al. A new set of amino acid                  mations and their relationships to covalent geometry.
     descriptors and its application in peptide QSARs. Biopolym              Nucleic Acids Res 2010;38(Suppl 1):D320–5.
     Pept Sci 2005;80(6):775–86.                                        122. Richardson JS. The anatomy and taxonomy of protein struc-
102. Liang G, Li Z. Factor analysis scale of generalized amino               ture. Adv Protein Chem 1981;34:167–339.
     acid information as the source of a new set of descriptors for     123. Kurgan L, Disfani FM. Structural protein descriptors in 1-di-
     elucidating the structure and activity relationships of cat-            mension and their sequence-based predictions. Curr Protein
     ionic antimicrobial peptides. QSAR Comb Sci 2007;26(6):                 Pept Sci 2011;12:470–89.
     754–63.                                                            124. Teilum K, Olsen JG, Kragelund BB. Functional aspects of pro-
103. Cao DS, Liu S, Xu QS, et al. Large-scale prediction of drug-            tein flexibility. Cell Mol Life Sci 2009;66(14):2231–47.
     target interactions using protein sequences and drug topo-         125. Stank A, Kokh DB, Fuller JC, et al. Protein binding pocket dy-
     logical structures. Anal Chim Acta 2012;752:1–10.                       namics. Acc Chem Res 2016;49(5):809–15.
104. Shen J, Zhang J, Luo X, et al. Predicting protein-protein inter-   126. Weill N, Rognan D. Alignment-free ultra-high-throughput
     actions based only on sequences information. Proc Natl Acad             comparison of druggable proteinligand binding sites.
     Sci USA 2007;104:4337–41.                                               J Chem Inf Model 2010;50(1):123–35.
   1910    | Rifaioglu et al.



127. RDKit: Open-Source Cheminformatics Software, 2018. http//          151. Wang J, Yang B, Revote J, et al. POSSUM: a bioinformatics tool-
     www.rdkit.org/ (8 January 2018, date last accessed).                    kit for generating numerical sequence feature descriptors
128. O’Boyle NM, Banck M, James CA, et al. Open Babel: an open               based on PSSM profiles. Bioinformatics 2017;33(17):2756–8.
     chemical toolbox. J Cheminform 2011;3:33.                          152. Yu G, Li F, Qin Y, et al. GOSemSim: an R package for measur-
129. Mauri a, Consonni V, Pavan M, et al. Dragon software: an                ing semantic similarity among GO terms and gene products.
     easy approach to molecular descriptor calculations. MATCH               Bioinformatics 2010;26:976–8.
     Commun Math Comput Chem 2006;56:237–48.                            153. Björkholm P, Daniluk P, Kryshtafovych A, et al. Using multi-
130. Daylight Toolkit, 2018. http//www.daylight.com/products/                data hidden Markov models trained on local neighborhoods
     toolkit.html (8 January 2018, date last accessed).                      of protein structure to predict residue–residue contacts.
131. The Chemistry Development Kit, 2018. https//cdk.github.io/              Bioinformatics 2009;25(10):1264–70.
     (8 January 2018, date last accessed).                              154. McGuffin LJ, Bryson K, Jones DT. The PSIPRED protein struc-
132. OpenEye Toolkit, 2018. https//docs.eyesopen.com/toolkits/               ture prediction server. Bioinformatics 2000;16(4):404–5.
     python/index.html (8 January 2018, date last accessed).            155. Hubbard SJ, Thornton JM. ‘NACCESS’, Computer Program.
133. Cao Y, Charisi A, Cheng LC, et al. ChemmineR: a compound                London: Department of Biochemistry and Molecular




                                                                                                                                                Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
     mining framework for R. Bioinformatics 2008;24(15):1733–4.              Biology, University College, 1993.
134. Indigo Toolkit, 2018. http//lifescience.opensource.epam.           156. Cavallo L, Kleinjung J, Fraternali F. POPS: a fast algorithm for
     com/indigo/ (8 January 2018, date last accessed).                       solvent accessible surface areas at atomic and residue level.
135. Cao DS, Xu QS, Liang YZ. Propy: a tool to generate various              Nucleic Acids Res 2003;31(13):3364–6.
     modes of Chou’s PseAAC. Bioinformatics 2013;29(7):960–2.           157. Weisel M, Proschak E, Schneider G. PocketPicker: analysis of
136. Cao DS, Liang YZ, Yan J, et al. PyDPI: freely available python          ligand binding-sites with shape descriptors. Chem Cent J
     package for chemoinformatics, bioinformatics, and chemo-                2007;1:7.
     genomics studies. J Chem Inf Model 2013;53(11):3086–96.            158. Nayal M, Honig B. On the nature of cavities on protein surfa-
137. Xiao N, Cao DS, Zhu MF, et al. protr/ProtrWeb: R package and            ces: application to the identification of drug-binding sites.
     web server for generating various numerical representation              Proteins Struct Funct Bioinforma 2006;63(4):892–906.
     schemes of protein sequences. Bioinformatics 2015;31(11):1857–9.   159. Paramo T, East A, Garzón D, et al. Efficient characterization
138. Cao DS, Xiao N, Xu QS, et al. Rcpi: R /Bioconductor package to          of protein cavities within molecular simulation trajectories:
     generate various descriptors of proteins, compounds and                 trj-cavity. J Chem Theory Comput 2014;10(5):2151–64.
     their interactions. Bioinformatics 2015;31(2):279–81.              160. Gfeller D, Grosdidier A, Wirth M, et al. SwissTargetPrediction:
139. Murrell DS, Cortes-Ciriano I, Van Westen GJP, et al.                    a web server for target prediction of bioactive small mole-
     Chemically aware model builder (camb): an R package for                 cules. Nucleic Acids Res 2014;42:32–8.
     property and bioactivity modelling of small molecules.             161. Shi JY, Yiu SM, Li Y, et al. Predicting drug-target interaction
     J Cheminform 2015;7:45.                                                 for new drugs using enhanced similarity measures and
140. Ofer D, Linial M. ProFET: feature engineering captures high-            super-target clustering. Methods 2015;83:98–104.
     level protein functions. Bioinformatics 2015;31(21):3429–36.       162. Yabuuchi H, Niijima S, Takematsu H, et al. Analysis of mul-
141. Boratyn GM, Camacho C, Cooper PS, et al. BLAST: a more effi-            tiple compound–protein interactions reveals novel bioactive
     cient report with usability improvements. Nucleic Acids Res             molecules. Mol Syst Biol 2011;7:472.
     2013;41:W29–33.                                                    163. Ma J, Sheridan RP, Liaw A, et al. Deep neural nets as a
142. Thompson JD, Higgins DG, Gibson TJ. CLUSTAL W: improv-                  method for quantitative structure—activity relationships.
     ing the sensitivity of progressive multiple sequence align-             J Chem Inf Model 2015;55(2):263–74.
     ment through sequence weighting, position-specific gap             164. Koutsoukas A, Monaghan KJ, Li X, et al. Deep-learning: inves-
     penalties and weight matrix choice. Nucleic Acids Res 1994;             tigating deep neural networks hyper-parameters and com-
     22(22):4673–80.                                                         parison of performance to shallow methods for modeling
143. Holm L, Laakso LM. Dali server update. Nucleic Acids Res 2016;          bioactivity data. J Cheminform 2017;9:42.
     44:W351–5.                                                         165. Wallach I, Dzamba M, Heifets A. AtomNet: a deep convolu-
144. Shatsky M, Nussinov R, Wolfson HJ. A method for simultan-               tional neural network for bioactivity prediction in structure-
     eous alignment of multiple protein structures. Proteins Struct          based drug discovery. arXiv 2015;1510:1–11.
     Funct Bioinforma 2004;56(1):143–56.                                166. Altae-Tran H, Ramsundar B, Pappu AS, et al. Low data drug dis-
145. Zhang Y, Skolnick J. TM-align: a protein structure alignment            covery with one-shot learning. ACS Cent Sci 2017;3(4):283–93.
     algorithm based on the TM-score. Nucleic Acids Res 2005;           167. Kuhn M, Szklarczyk D, Pletscher-Frankild S, et al. STITCH 4:
     33(7):2302–9.                                                           integration of protein-chemical interactions with user data.
146. Prlic A, Bliven S, Rose PW, et al. Pre-calculated protein struc-        Nucleic Acids Res 2014;42:401–7.
     ture alignments at the RCSB PDB website. Bioinformatics            168. Gilson MK, Liu T, Baitaluk M, et al. BindingDB in 2015: a pub-
     2010;26:2983–5.                                                         lic database for medicinal chemistry, computational chem-
147. Shulman-Peleg A, Nussinov R, Wolfson HJ. Recognition of                 istry and systems pharmacology. Nucleic Acids Res 2016;
     functional sites in protein structures. J Mol Biol 2004;339(3):         44(D1):D1045–53.
     607–33.                                                            169. Ahmed A, Smith RD, Clark JJ, et al. Recent improvements
148. Gao M, Skolnick J. APoc: large-scale identification of similar          to Binding MOAD: a resource for protein-ligand Binding
     protein pockets. Bioinformatics 2013;29(5):597–604.                     affinities and structures. Nucleic Acids Res 2015;43(D1):
149. Brylinski M. eMatchSite: sequence order-independent struc-              D465–9.
     ture alignments of ligand binding pockets in protein models.       170. Kanehisa M, Sato Y, Kawashima M, et al. KEGG as a reference
     PLoS Comput Biol 2014;10(9):e1003829.                                   resource for gene and protein annotation. Nucleic Acids Res
150. Lee HS, Im W. G-LoSA: an efficient computational tool for               2016;44(D1):D457–62.
     local structure-centric biological studies and drug design.        171. Liu Y, Wei Q, Yu G, et al. DCDB 2.0: a major update of the
     Protein Soc 2016;25(4):865–76.                                          drug combination database. Database 2014;2014:bau124.
                                                                                             Deep learning in drug discovery    |   1911



172. Wishart D, Arndt D, Pon A, et al. T3DB: the toxic exposome       195. Pérez-sianes J, Pérez-sánchez H, Dı́az F. Virtual screening: a
     database. Nucleic Acids Res 2015;43:D928–34.                          challenge for deep learning. In: 10th International
173. Kuhn M, Letunic I, Jensen LJ, et al. The SIDER database of            Conference on PACBB, Advances in Intelligent Analysis of
     drugs and side effects. Nucleic Acids Res 2016;44(D1):D1075–9.        Computers, New York City: Springer, 2016, 13–22.
174. Wishart DS, Feunang YD, Marcu A, et al. HMDB 4.0: the            196. MacCuish JD, MacCuish NE. Clustering in Bioinformatics and
     human metabolome database for 2018. Nucleic Acids Res                 Drug Discovery. CHAPMAN HALL/CRC Mathematical and
     2018;46(D1):D608–17.                                                  Computational Biology Series. Florida: CRC Press, 2011.
175. Sterling T, Irwin JJ. ZINC 15—ligand discovery for everyone. J   197. Perualila-Tan NJ, Shkedy Z, Talloen W, et al. Weighted
     Chem Inf Model 2015;55(11):2324–37.                                   similarity-based clustering of chemical structures and bio-
176. Kawashima S, Pokarowski P, Pokarowska M, et al. AAindex:              activity data in early drug discovery. J Bioinform Comput Biol
     amino acid index database, progress report 2008. Nucleic              2016;14:1650018.
     Acids Res 2008;36:D202–5.                                        198. Korkmaz S, Zararsiz G, Goksuluk D. MLViS: a web tool for
177. Finn RD, Attwood TK, Babbitt PC, et al. InterPro in 2017––be-         machine learning- based virtual screening in early-phase of
     yond protein family and domain annotations. Nucleic Acids             drug discovery and development. PLoS One 2015;10:




                                                                                                                                               Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
     Res 2017;45(D1):D190–9.                                               e0124600.
178. Finn RD, Coggill P, Eberhardt RY, et al. The Pfam protein fam-   199. Drakakaki G, Robert S, Szatmari A-M, et al. Clusters of bio-
     ilies database: towards a more sustainable future. Nucleic            active compounds target dynamic endomembrane net-
     Acids Res 2016;44(D1):D279–85.                                        works in vivo. PNAS 2011;108(43):17850–5.
179. Desaphy J, Bret G, Rognan D, et al. Sc-PDB: a 3D-database of     200. Larran ~ aga P, Calvo B, Santana R, et al. Machine learning in
     ligandable binding sites-10 years on. Nucleic Acids Res 2015;         bioinformatics. Brief Bioinform 2006;7(1):86–112.
     43:D399–404.                                                     201. Libbrecht MW, Noble WS. Machine learning applications in
180. Dawson NL, Lewis TE, Das S, et al. CATH: an expanded re-              genetics and genomics. Nat Rev Genet 2015;16(6):321–32.
     source to predict protein function through structure and se-     202. Jensen LJ, Bateman A. The rise and fall of supervised ma-
     quence. Nucleic Acids Res 2017;45(D1):D289–95.                        chine learning techniques. Bioinformatics 2011;27(24):3331–2.
181. Conte L, Lo Ailey B, Hubbard TJP, et al. SCOP: a structural      203. Mamoshina P, Vieira A, Putin E, et al. Applications of deep
     classification of proteins database. Nucleic Acids Res 2000;          learning in biomedicine. Mol Pharm 2016;13(5):1445–54.
     28(1):257–9.                                                     204. Butina D. Unsupervised data base clustering based on day-
182. Cramer RD, Patterson DE, Bunce JD. Comparative Molecular              light’s fingerprint and tanimoto similarity: a fast and auto-
     Field Analysis (CoMFA). 1. Effect of shape on binding of ste-         mated way to cluster small and large data sets. J Chem Inf
     roids to carrier proteins. J Am Chem Soc 1988;110(18):5959–67.        Model 1999;39(4):747–50.
183. Hert J, Willett P, Wilton DJ, et al. Comparison of topological   205. Bisgin H, Liu Z, Fang H, et al. Mining FDA drug labels using an
     descriptors for similarity-based virtual screening using mul-         unsupervised learning technique - topic modeling. BMC
     tiple bioactive reference structures. Org Biomol Chem 2004;2:         Bioinformatics 2011;12(Suppl 10):8.
     3256–66.                                                         206. Hert J, Keiser MJ, Irwin JJ, et al. Quantifying the relationships
184. Yamanishi Y, Kotera M, Kanehisa M, et al. Drug-target inter-          among drug classes. J Chem Inf Model 2008;48(4):755–65.
     action prediction from chemical, genomic and pharmaco-           207. Ding H, Takigawa I, Mamitsuka H, Zhu S. Similarity-based
     logical data in an integrated framework. Bioinformatics 2010;         machine learning methods for predicting drug-target inter-
     26:246–54.                                                            actions: a brief review. Brief Bioinform 2014;15(5):734–47.
185. Huang N, Shoichet BK, Irwin JJ. Benchmarking sets for mo-        208. Lim H, Gray P, Xie L. Improved genome-scale multi-target
     lecular docking. J Med Chem 2006;49(23):6789–801.                     virtual screening via a novel collaborative filtering approach
186. Mysinger MM, Carchia M, Irwin JJ, et al. Directory of useful          to cold-start problem. Sci Rep 2016;6:38860.
     decoys, enhanced (DUD-E): better ligands and decoys for          209. Okuno Y, Tamon A, Yabuuchi H, et al. GLIDA: GPCR—Ligand
     better benchmarking. J Med Chem 2012;55(14):6582–94.                  database for chemical genomics drug discovery—Database
187. Rohrer SG, Baumann K. Maximum Unbiased Validation                     and tools update. Nucleic Acids Res 2008;36:907–12.
     (MUV) data sets for virtual screening based on PubChem bio-      210. OrangeBook, 2018. https//www.fda.gov/Drugs/Information
     activity data. J Chem Inf Model 2009;49(2):169–84.                    OnDrugs/ucm129662.htm (8 January 2018, date last accessed).
188. Tox21 Data Challenge, 2014. https//tripod.nih.gov/tox21/         211. Li Z, Han P, You Z-H, et al. In silico prediction of drug-target
     challenge/ (20 March 2018, date last accessed).                       interaction networks based on drug chemical structure and
189. Wu Z, Ramsundar B, Feinberg EN, et al. MoleculeNet: a                 protein sequences. Sci Rep 2017;7:11174.
     benchmark for molecular machine learning. Chem Sci 2018;9:       212. Gönen M. Predicting drug-target interactions from chemical
     513–30.                                                               and genomic kernels using Bayesian matrix factorization.
190. Lagarde N, Zagury JF, Montes M. Benchmarking data sets for            Bioinformatics 2012;28(18):2304–10.
     the evaluation of virtual ligand screening methods: review       213. Chen X, Yan CC, Zhang X, et al. Drug – target interaction pre-
     and perspectives. J Chem Inf Model 2015;55(7):1297–307.               diction: databases, web servers and computational models.
191. Xia J, Tilahun EL, Reid TE, et al. Benchmarking methods and           Brief Bioinform 2016;17(4):696–712.
     data sets for ligand enrichment assessment in virtual            214. Bleakley K, Yamanishi Y. Supervised prediction of drug-
     screening. Methods 2015;71:146–57.                                    target interactions using bipartite local models.
192. Bishop CM. Pattern Recognition and Machine Learning.                  Bioinformatics 2009;25(18):2397–403.
     (Information Science and Statistics). New York, NY: Springer-    215. Rognan D. Chemogenomic approaches to rational drug de-
     Verlag, 2006.                                                         sign. Br J Pharmacol 2007;152:38–52.
193. Kotsiantis SB. Supervised machine learning: a review of          216. Jacob L, Vert J. Protein – ligand interaction prediction: an
     classification techniques. Informatica 2007;31:249–68.                improved chemogenomics approach. Bioinformatics 2008;
194. Xu D, Tian Y. A comprehensive survey of clustering algo-              24(19):2149–56.
     rithms. Ann Data Sci 2015;2(2):165–93.
   1912    | Rifaioglu et al.



217. Ba-alawi W, Soufan O, Essack M, et al. DASPfind: new effi-            240. Baskin II, Winkler D, Tetko IV. A renaissance of neural net-
     cient method to predict drug–target interactions. J                        works in drug discovery. Expert Opin Drug Discov 2016;11(8):
     Cheminform 2016;8:15.                                                      785–95. ISSN
218. Olayan RS, Ashoor H, Bajic VB. DDR: efficient computational           241. Mayr A, Klambauer G, Unterthiner T, et al. DeepTox: toxicity
     method to predict drug–target interactions using graph min-                prediction using deep learning. Front Environ Sci 2016;3:1–15.
     ing and machine learning approaches. Bioinformatics 2018;             242. Ramsundar B, Kearnes S, Edu K, et al. Massively Multitask
     34(7):1164–73.                                                             Networks for Drug Discovery. arXiv 2015; arXiv: 1502.02072.
219. Liu H, Sun J, Guan J, et al. Improving compound-protein               243. Unterthiner T, Mayr A, Klambauer G, et al. Deep learning as
     interaction prediction by building up highly credible nega-                an opportunity in virtual screening. Deep learn Represent
     tive samples. Bioinformatics 2015;31(12):i221–9.                           Learn Work NIPS 2014;2014:1–9.
220. Park Y, Marcotte EM. Revisiting the negative example sam-             244. Wang C, Liu J, Luo F, et al. Pairwise input neural network for
     pling problem for predicting protein-protein interactions.                 target-ligand interaction prediction. In: Proceedings of 2014
     Bioinformatics 2011;27(21):3024–8.                                         IEEE International Conference on Bioinformatics and
221. Ben-Hur A, Noble WS. Choosing negative examples                            Biomedicine, IEEE BIBM 2014, New Jersey: IEEE, 2014, 67–70.




                                                                                                                                                         Downloaded from https://academic.oup.com/bib/article/20/5/1878/5062947 by guest on 15 September 2025
     for the prediction of protein-protein interactions. BMC               245. Wan F, Zeng J. Deep learning with feature embedding for
     Bioinformatics 2006;7(Suppl 1):S2.                                         compound-protein interaction prediction. bioRxiv 2016; doi:
222. Iwata H, Sawada R, Mizutani S, et al. Systematic drug reposi-              10.1101/086033.
     tioning for a wide range of diseases with integrative analy-          246. Lenselink EB, Ten Dijke N, et al. Beyond the hype: deep neur-
     ses of phenotypic and molecular data. J Chem Inf Model 2015;               al networks outperform established methods using a
     55(2):446–59.                                                             ChEMBL bioactivity benchmark set John Holliday. J
223. Nantasenamat C, Isarankura-Na-Ayudhya C, Naenna T,                         Cheminform 2017;9:1–14.
     et al. A practical overview of quantitative structure-activity        247. Goh GB, Hodas N, Siegel C, et al. SMILES2vec: an interpret-
     relationship. Excli J 2009;8:74–88.                                        able general-purpose deep neural network for predicting
224. Kurczab R, Smusz S, Bojarski AJ. The influence of negative                 chemical properties. arXiv 2017; arXiv:1712.02034.
     training set size on machine learning-based virtual screen-           248. Wang Y, Zeng J. Predicting drug-target interactions using
     ing. J Cheminform 2014;6:32.                                               restricted Boltzmann machines. Bioinformatics 2013;29(13):
225. Guyon I, Elisseeff A. An Introduction to Variable and Feature              i126–34.
     Selection. J Mach Learn Res 2003;3:1157–82.                           249. Gonczarek A, Tomczak JM, Zare    R ba S, et al. Interaction prediction
226. Powell WB, Wiley InterScience (Online service). Approximate                in structure-based virtual screening using deep learning.
     Dynamic Programming: Solving the Curses of Dimensionality.                 Comput Biol Med 2017; doi: 10.1016/j.compbiomed.2017.09.007.
     Hoboken, NJ: Wiley Intersci, 2011, 627                                250. Goh GB, Siegel C, Vishnu A, et al. Chemception: a deep neural
227. Hall M. Correlation-based feature selection for machine                    network with minimal chemistry knowledge matches the
     learning. PhD thesis, Universityof Waikato, 1999, 21i195-i20,              performance of expert-developed QSAR/QSPR Models. arXiv
     1–5                                                                        2017; arXiv: 1706.06689.
228. Padmaja DL, Vishnuvardhan B. Comparative study of fea-                251. Kearnes S, McCloskey K, Berndl M, et al. Molecular graph
     ture subset selection methods for dimensionality reduction                 convolutions: moving beyond fingerprints. J Comput Aided
     on scientific data. In: 2016 IEEE 6th International Conference             Mol Des 2016;30(8):595–608.
     on Advanced Computer, New Jersey: IEEEXplore, 2016, 31–4.             252. Maltarollo VG, Gertrudes JC, Oliveira PR, et al. Applying ma-
229. Janecek A, Gansterer WNW, Demel M, et al. On the relation-                 chine learning techniques for ADME-Tox prediction: a re-
     ship between feature selection and classification accuracy.                view. Expert Opin Drug Metab Toxicol 2015;11(2):259–71.
     FSDM 2008;4:90–105.                                                   253. Aliper A, Plis S, Artemov A, et al. Deep learning applications
230. Saeys Y, Inza I, Larran~ aga P. A review of feature selection tech-        for predicting pharmacological properties of drugs and drug
     niques in bioinformatics. Bioinformatics 2007;23(19):2507–17.              repurposing using transcriptomic data. Mol Pharm 2016;13:
231. Liu Y. A comparative study on feature selection methods for                2524–30.
     drug discovery. J Chem Inf Comput Sci 2004;44(5):1823–8.              254. Lusci A, Pollastri G, Baldi P. Deep architectures and deep learn-
232. Fodor IK. A survey of dimension reduction techniques.                      ing in chemoinformatics: the prediction of aqueous solubility
     Library 2002;18:1–18.                                                      for drug-like molecules. J Chem Inf Model 2013;53(7):1563–75.
233. Hinton G, Deng L, Yu D, et al. Deep neural networks for               255. Miotto R, Wang F, Wang S, et al. Deep learning for healthcare:
     acoustic modeling in speech recognition. IEEE Signal Process               review, opportunities and challenges. Brief Bioinform 2017;
     Mag 2012;29(6):82–97.                                                      1–11; doi: 10.1093/bib/bbx044.
234. Deng L, Hinton G, Kingsbury B. New types of deep neural               256. Ching T, Himmelstein DS, Beaulieu-Jones BK, et al.
     network learning for speech recognition and related appli-                 Opportunities And Obstacles For Deep Learning In Biology
     cations. An overview. In: 2013 IEEE International Conference on            And Medicine. bioRxiv 2017;142760:
     Acoustics, Speech and Signal Processing. IEEE, 2013, 1–5.             257. Goh GB, Hodas NO, Vishnu A. Deep learning for computa-
235. Angermueller C, Pärnamaa T, Parts L, et al. Deep learning for             tional chemistry. J Comput Chem 2017;38(16):1291–307.
     computational biology. Mol Syst Biol 2016;12:1–16.                    258. Boughorbel S, Jarray F, El-Anbari M. Optimal classifier for
236. Min S, Lee B, Yoon S. Deep learning in bioinformatics. Brief               imbalanced data using Matthews correlation coefficient
     Bioinform 2017;18(5):851–69.                                               metric. PLoS One 2017;12:1–17.
237. Lecun Y, Bengio Y, Hinton G. Deep learning. Nature 2015;              259. Mervin LH, Afzal AM, Drakakis G, et al. Target prediction uti-
     521(7553):436–44.                                                          lising negative bioactivity data covering large chemical
238. Dahl GE, Navdeep J, Salakhutdinov R. Multi-task Neural                     space. J Cheminform 2015;7:51.
     Networks for QSAR Predictions. arXiv 2014; arXiv:1406.1231.           260. Segler MHS, Kogej T, Tyrchan C, et al. Generating focused
239. Gawehn E, Hiss JA, Schneider G. Deep Learning in Drug                      molecule libraries for drug discovery with recurrent neural
     Discovery. Mol Inform 2016;35(1):3–14.                                     networks. ACS Cent Sci 2018;4(1):120–31.
