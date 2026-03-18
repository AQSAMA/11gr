                                                                                                          pubs.acs.org/jcim                                                                                                                     Application Note



                                                                                                          Chemistry42: An AI-Driven Platform for Molecular Design and
                                                                                                          Optimization
                                                                                                          Yan A. Ivanenkov, Daniil Polykovskiy, Dmitry Bezrukov, Bogdan Zagribelnyy, Vladimir Aladinskiy,
                                                                                                          Petrina Kamya, Alex Aliper, Feng Ren, and Alex Zhavoronkov*
                                                                                                                Cite This: J. Chem. Inf. Model. 2023, 63, 695−701                                Read Online


                                                                                                          ACCESS                         Metrics & More                              Article Recommendations               *
                                                                                                                                                                                                                           sı Supporting Information




               Downloaded via 45.128.121.112 on March 16, 2026 at 03:04:42 (UTC).




                                                                                                          ABSTRACT: Chemistry42 is a software platform for de novo small molecule design and optimization that integrates Artificial
                                                                                                          Intelligence (AI) techniques with computational and medicinal chemistry methodologies. Chemistry42 efficiently generates novel
                                                                                                          molecular structures with optimized properties validated in both in vitro and in vivo studies and is available through licensing or




See https://pubs.acs.org/sharingguidelines for options on how to legitimately share published articles.
                                                                                                          collaboration. Chemistry42 is the core component of Insilico Medicine’s Pharma.ai drug discovery suite. Pharma.ai also includes
                                                                                                          PandaOmics for target discovery and multiomics data analysis, and inClinico�a data-driven multimodal forecast of a clinical trial’s
                                                                                                          probability of success (PoS). In this paper, we demonstrate how the platform can be used to efficiently find novel molecular
                                                                                                          structures against DDR1 and CDK20.


                                                                                                          ■   INTRODUCTION
                                                                                                          Deep Learning (DL) has proven to be very effective in speech
                                                                                                                                                                                            therapeutic areas (https://insilico.com/pipeline) and has
                                                                                                                                                                                            evolved significantly during the past years.9 In the following
                                                                                                                                                                                            sections, we describe the key features of the Chemistry42
                                                                                                          and image recognition. This is because DL-based architectures
                                                                                                                                                                                            platform.
                                                                                                          are uniquely suited for the automatic identification of patterns
                                                                                                          within complex, nonlinear data sets without the need for manual
                                                                                                          feature engineering. DL methods have recently been adapted to
                                                                                                          successfully overcome limitations inherent in the standard
                                                                                                                                                                                            ■   OVERVIEW OF THE GENERATIVE CAPABILITIES OF
                                                                                                                                                                                                THE CHEMISTRY42 PLATFORM
                                                                                                          techniques used for small molecule design.1−3 These adapta-                       Chemistry42 is a platform that connects state-of-the-art
                                                                                                          tions offer exciting possibilities for the development of new                     generative AI algorithms with medicinal and computational
                                                                                                          methods that efficiently explore uncharted chemical space.                        chemistry expertise and best engineering practices. It was
                                                                                                             Insilico Medicine was one of the first groups to publish a                     launched in 2020 and has been used by over 20 pharmaceutical
                                                                                                          method that uses a deep adversarial model for new compound                        companies, over 15 external programs, and over 30 internal
                                                                                                          generation.4 Since then, DL-based architectures that combine                      programs.
                                                                                                          generative algorithms with reinforcement learning (RL) have                          The main objective of this platform is to accelerate the design
                                                                                                          been developed and applied in chemistry and pharmacology to                       of novel molecules with user-defined properties. The general
                                                                                                          generate novel molecular structures with predefined properties.2
                                                                                                          Especially encouraging is the recent progress in the de novo                      Received: September 22, 2022
                                                                                                          design of active molecules that have been validated in both in                    Published: February 2, 2023
                                                                                                          vitro and in vivo assays.5,6 Generative chemistry is now one of the
                                                                                                          fastest-growing areas in drug discovery.2,7,8 The Chemistry42
                                                                                                          platform has been routinely and successfully used at Insilico
                                                                                                          Medicine to drive the drug discovery process in several
                                                                                                                                                  © 2023 The Authors. Published by
                                                                                                                                                        American Chemical Society                                                https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                                                                                      695                                           J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                      pubs.acs.org/jcim                                Application Note

workflow for Chemistry42 is illustrated and described in Figure
1.
   Generative experiments are created using the user-friendly
web-based interface of Chemistry42 and can be started using
ligand- or structure-based drug design workflows depending on
the available information for the target of choice. The Ligand-
Based Drug Design (LBDD) approach requires a 2D or 3D
ligand structure as input in an .sdf file, a SMILES string, or the
molecule can be sketched directly on the platform using the
handy sketcher panel. A pharmacophore hypothesis can also be
added as needed and created manually using a widget or
automatically within the platform. In the Structure-Based Drug
Design (SBDD) approach, the structure of a protein target,
either in the apo format or in complex with a ligand, must be
uploaded to the platform as a prepared .pdb file. One can pick
either the pocket around the ligand (ligand binding site) or
select one from the set of alternative pockets indicated by the
Pocket Scanner Module. As with the case of LBDD, a
pharmacophore hypothesis can also be added as needed (Figure
2). To complete the configuration of a generation experiment,
the user defines acceptable ranges for multiple properties (e.g.,
physicochemical properties and diversity) of the generated
structures. The user can prioritize reward modules by adjusting
their weights and specify how restrictive the modules should be
by adjusting corresponding thresholds. In both LBDD and
SBDD approaches, advanced options enable the user to specify
and fine-tune reward modules and which generative models
should be used in an experiment. Hit expansion, hit-
optimization, and Fragment-Based Drug Design (FBDD)
workflows are also available on the platform through
functionality called Anchor points. With Anchor points, users
can fix in 3D space specified cores or R-groups of a hit-molecule
while the rest of the molecule varies during a generative
experiment. Anchor points also support multiple reference
substructures by editing atom types to include alternatives
(supported by SMARTS). For example, the user can specify
whether they would like to see nitrogen or carbon in an aromatic
ring. Autoconfiguration is a quick way of adjusting all the
parameters automatically, based on the provided input data. To
see how the platform can be autoconfigured based on the input
ligand structure and properties see S1 section in the SI.
   The generative pipeline in Chemistry42 engages an                       Figure 1. A schematic representation of the three-step workflow for a de
asynchronous ensemble of proprietary generative models.                    novo generative experiment using the Chemistry42 platform. In the first
These carefully curated and selected algorithms have diverse               step, on a secure and company-specific instance of the software, users
architectures that implement distinct strategies. The platform             upload their data and configure the platform with the desired properties
takes advantage of multiple machine learning models and                    for the generated structures. The second step involves running the
molecular representations for different generative scenarios to            platform where an ensemble of 40+ generative models functions in
maximize each model’s contribution and the platform’s                      parallel to generate the novel structures�this step is called the
                                                                           generation phase. A variety of filters scrutinize the generated molecular
efficiency. For example, some models focus on the exploration              structures in the generation phase. The molecular structures are then
of the chemical space, while being tailored to improve these               subjected to multiple sets of reward and scoring modules, classified as
explored structures. In the current version of Chemistry42, there          either 2D or 3D modules, that dynamically assess the generated
are over 40 generative models, including generative autoen-                structures’ properties according to the predefined criteria. Additional
coders,5,10 generative adversarial networks,4,11,12 flow-based             custom scoring modules (such as ADME predictors) can also be
approaches,13 evolutionary algorithms,14 language models,15                integrated into the reward pipeline to prioritize the generated
and others. These models employ different molecular                        structures. These modules form the backbone of Chemistry42’s
representations�string-based, graph-based, and 3D-based.                   multiagent reinforcement learning (RL)-based generation protocol.
   It is essential to understand and stimulate the interplay of            Generated structures’ scores are fed back to the generative models to
                                                                           reinforce them and guide the generative process toward high-scoring
multiple generative models. As such, rather than treating these
                                                                           structures�this is called the learning phase. The final step is analysis.
algorithms as black-box solutions, we provide deep domain-                 The generated structures are automatically ranked according to
specific analytics to understand the advantages and drawbacks of           customizable metrics based on their predicted properties, including
each approach. Combining various state-of-the-art machine                  synthetic accessibility, novelty, diversity, etc. The platform also
learning methods, Chemistry42 delivers diverse, high-quality               provides users with interactive tools to monitor generative model
molecular structures within hours. As the structures are                   performance.

                                                                     696                                            https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                       J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                        pubs.acs.org/jcim                              Application Note




Figure 2. Chemistry42 interface for configuring an SBDD generative experiment.

generated, they are dynamically assessed using the reward and                 useful in two types of generative design workflows. The first
scoring modules in the platform.                                              involves defining 2D PF substructure(s) that will be found in all
   The reward and scoring modules used in Chemistry42 for RL-                 generated structures with no predefined positioning in 3D space.
based generations are either two-dimensional (2D) or three-                   This is useful if you only have an apoprotein structure with no
dimensional (3D) (Figure 1). The 2D modules are composed of                   reported inhibitors. For example, if your target is the apo
multiple scores and in-house Medicinal Chemistry Filters (MCFs)               structures of the novel kinase, 2D PFs of hinge binders can be
that are used to assess the generated structures. In the current              used in the generative experiments to navigate the generation
version of Chemistry42, the MCFs include a set of over 460 in-                into well-established chemical space. The second workflow
house structure-based rules that exclude “bad” structures, i.e.,              involves the use of Anchor Points�essentially 3D privileged
those that contain structure alerts, PAINS16 or functional groups             fragments. Here, the presence of the substructure of interest is
that are reactive, unstable or potentially toxic. The Medicinal               essential in either a protein−ligand complex (SBDD mode) or a
Chemistry Evolution (MCE-18) function is a unique molecular                   3D conformation of a ligand (LBDD mode). The self-organizing
descriptor that scores structures by novelty in terms of their                maps (SOM) Classif ier Module (general SOM map 100 × 100) is
cumulative sp3 complexity.17 Other 2D modules include                         used to drive the generation of molecular structures toward the
Lipinski’s Rule of Five (Ro5),18 Drug-likeness and Weighted                   chemical space corresponding to a specified target class. Since
atom-type portion descriptors, a rule-based filter that constitutes a         the general SOM contains neurons with the classification power
set of rules to eliminate structures with an unbalanced number of             below a predefined threshold for a selected category of
heteroatoms and aromatic atoms. Novelty scores assess the 2D                  molecules, all the reference molecules from such neurons are
similarity between the generated structures and the reference                 collected and then subjected to automatically generated ZOOM
data set (that can be customized) to improve novelty. Drug-                   maps of an adapted size to achieve reliable classification
likeness is estimated using a set of extended rules. The synthetic            accuracy. The data set used to train the SOMs Classifier
accessibility (SA) of the generated structures is assessed using              Module,21 and ZOOM maps are called the Hierarchical Active
the Retrosynthesis Related Synthetic Accessibility (ReRSA) score.19           Molecules (HAM) data set. The HAM data set consists of data
ReRSA is an improved fragment-based SA estimation method                      from 800k+ experimentally validated molecules with IC50s of 10
that is based on the fragmentation of the generated structure                 μM or less. The Structure Morphing module contains two
from a retrosynthesis perspective, which results in a more                    components: a rule-based Metabolic Stability Enhancer22 that
accurate estimation of SA. ReRSA also takes into account the                  addresses metabolic instability caused by potential sites of
space of commercially available building blocks and rewards a                 metabolism in the generated structures and the Bioisostere
structure if it can be converted into existing building blocks                Module that performs bioisosteric/isosteric transformations.23
(BBs). By default, ReRSA exploits the approximately 200,000                      Following the assessment of the generated structures with the
commonly used BBs. Diversity assessments and clustering                       2D modules, multiple 3D modules are deployed for further
metrics are performed for the generated structures using a                    assessment. The Conf Gen Module is the first 3D module. It
custom similarity function. Tracking the Diversity of the                     produces a conformational ensemble for each generated
generated structures provides a means of understanding how                    structure. The Conf Gen Module generates conformational
structurally diverse the generated molecules are based on the                 ensembles through an in-house set of rules and predefined
number of generated chemotypes following clustering. Privileged               substructure geometries based on small molecule cocrystal X-ray
Fragments (PFs) are defined structural motifs that contribute to              data followed by energy minimization using Insilico’s propri-
the activity of a target or target class.20 PFs functionality is most         etary force field. A flexibility assessment (FLEX score) is used to
                                                                        697                                         https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                       J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                          pubs.acs.org/jcim                                 Application Note




Figure 3. DDR1 inhibitors generation was performed in 2018 by the GENTRL model in Case study 1 (above). The supporting postgeneration
modules (MCFs, SOMs, and pharmacophores) were utilized to narrow down the generation output. Chemistry42 is an integrated platform released in
2020, where more than 40 generative models work together and get information from the reward modules and filters to produce molecular structures
with desired properties. The newer version of the platform enables the exploitation of .pdb files of protein−ligand complexes and apo-structures as
input data. The CDK20 model from AlfaFold2 was used in two sequential rounds of generation. The first round was focused on the de novo design of
potential CDK20 inhibitors from apo-structure, while the second round exploited a hit-opt workflow starting from the primary hit identified in the first
round.

rank molecular structures by intrinsic rigidity. Once the                       section of SI. The generated structures are automatically
conformational ensembles have been generated, the 3D-                           evaluated and ranked according to metrics incorporated in the
Descriptors Module evaluates the 3D similarity between the                      modules that are integrated into the platform. All corresponding
generated structures and a reference molecule (input ligand)                    data, including scores, molecular structures, and generative
using a set of calculated 3D-descriptors. The Pharmacophore                     model performance, are stored and accessible on the results page
Module then assesses if any of the generated conformations                      of the platform. Once a generative experiment is complete, the
match the specified pharmacophore hypothesis, including all                     results can be analyzed through an interactive interface.
important binding points, distances, angles, and tolerance. If the                 A mediocre user can get valuable results (1−5 novel
Anchor Points module is used in the generation, it checks if the                molecules for synthesis) even from the first run of the generation
user-defined 3D substructures are present in the generated                      for both SBDD, LBDD, and other various workflows. The
structure in the correct position and conformation. The Shape                   obtained results and their subsequent analysis can help to
Similarity Module evaluates the 3D-shape similarity to a                        configure the second run in a more specific way to get more
reference molecule using weighted Gaussian functions.24 The                     expected results. Usually, at the second run the user can utilize
final module focuses on positioning and scoring the generated                   some ideas that have been provided by the platform at the first
structures to assess how well they fit the selected binding site                run (e.g., add some privileged structures at the second run). An
(Pocket Module) and approximates the binding affinity with a                    advanced user who is deeply familiar with the functionality and
Pocket-Ligand Interaction (PLI) score. The PLI score was                        outcomes of the platform can configure the platform and get
trained on the PDBBind Refined Set v2020 (both Ki and Kd data                   expected results (10−20 of novel molecules for synthesis) even
were used).25 The score takes into account hydrogen bonds, π-                   in the first run for a new project.
staking, π-cation, XH-π, hydrophobic interactions, as well as salt                 A user is provided at the platform with an online well-
bridges and chelating bonds. The units of the PLI score are kcal/               documented manual describing sample virtual case studies for
mol, where the more negative the value, the better the score. The               different workflows mentioned in SI section S2, step-by-step
list of most important scores and rewards for each individual                   instructions for these case studies and sample outcomes as .sdf
workflow (e.g., de novo SBDD or FBDD) is available in the S2                    files and their analysis by medicinal and computational chemists.
section of SI. The tabulated list of all mentioned modules,                     These case studies can help a fresher to accept the more
scores, and rewards, as well as default ranges, values, and options,            appropriate strategy to exploit the platform for their own project
for them can be found in the S3 section of SI.                                  purposes.
   The user can specify how long they want to run the generative
experiment. In most cases, we observe convergence after 72 h.
During a generative experiment, the performance of each
generative model is monitored and recorded. This allows the
                                                                                ■   BENCHMARKING THE GENERATIVE MODELS IN
                                                                                    CHEMISTRY42
user to follow the progress of their experiments in real-time from              The performance of all generative models used in an experiment
start to completion. An example of the generation monitoring at                 is monitored and recorded by a benchmarking system based on
the early stage and after the completion can be found in S4                     the Molecular Sets (MOSES) system. MOSES assesses the
                                                                          698                                            https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                            J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                      pubs.acs.org/jcim                              Application Note




Figure 4. PandaOmics and Chemistry42 platforms integrated into your drug discovery pipeline. The interoperability of these platforms allows an
efficient interaction between target identification and de novo small molecule generation.

performance of each model and the reward components,                        (also known as cell cycle-related kinase, CCRK), was identified
including novelty, diversity, and others, during the generation             as a promising drug target for hepatocellular carcinoma by the
and once the experiment is completed.26 Based on the provided               PandaOmics29 software. The absence of structural information
analytics, users can analyze each model’s performance. A record             for both protein and reported tool compounds makes CDK20 an
of the results and training data is kept during the experiment and          ideal candidate for the validation of our AlphaFold2+Chemis-
stored to ensure that reproducibility and monitoring are both               try42 approach. The CDK20 AlphaFold2 model (AF-Q8IZL9-
simple and feasible. An example of MOSES-based analytics for a              F1-model_v1) was used as input for Chemistry42 in the SBDD
generation is available in the S5 of Supporting Information.                mode to produce new molecular structures that would inhibit
                                                                            CDK20. The Pocket Scanner Module mapped the ATP-binding
■    CASE STUDIES
Early versions of the generative pipeline (prior to the launch of
                                                                            site as an ideal pocket of choice to generate potential inhibitors.
                                                                            To navigate the generation into the chemical space common for
                                                                            kinases and specifically CDK inhibitors a classic hinge binder
Chemistry42), were used to demonstrate the ability of
                                                                            pharmacophore and a SOM trained on the known CDK
generative algorithms to design experimentally validated,
                                                                            inhibitors were used. The Novelty filter was engaged to ensure
druglike molecular structures (see Figure 3).
                                                                            that generated molecules will not share similar structures to the
   Case Study 1: GENTRL Model Enabled the Rapid
Generation of Potent DDR1 Inhibitors. The GENTRL                            existing molecules from the CDK subset of the HAM data set.
model and postgeneration protocols are the ancestors of the                 Also Shape and 3D-descriptors modules were disabled at the first
current architecture of the Chemistry42 platform. In the seminal            de novo stage, since these modules are not applicable in the
and widely discussed study5 the model developed in 2018                     absence of the template ligand, when the apo-structure of
generated experimentally validated potent DDR1 kinase                       modeled protein is used (see disabled modules at the Figure 3).
inhibitors. GENTRL was trained on the ZINC data set and                     In total, 8918 molecules were designed by the generative
then fine-tuned on reported DDR1 inhibitors and a publicly                  pipeline. After molecular docking and visual pose inspection, 54
available kinase inhibitor data set. The obtained structures were           molecules with diverse hinge binder scaffolds were prioritized
then passed through structural filters to eliminate structures with         and seven compounds were nominated for synthesis based on
reactive groups, PAINS, and other alerts. This functionality was            their scores. Among these compounds, a primary hit containing
further converted into the MCFs module of the Chemistry42                   a quinazoline ring with Kd value of 8.9 ± 1.6 μM in a CDK20
platform. The number of structures was further reduced by                   binding assay was discovered. The experimental details of the
clustering and the selection of the most diverse members of each            assay are available in the section S6 of SI. Hit-optimization at the
cluster. This smaller subset of structures was then assessed on             second stage using the 2D PFs functionality was deployed to
kinase SOMs and by pharmacophore hypotheses, constructed                    maintain the quinazoline scaffold and explore the R-group space
from reported cocrystals of DDR1 with its inhibitors. The                   to improve the binding affinity of the identified hit-molecule.
remaining structures were subject to a random selection of 40               From this hit-optimization generation that exploited the same
that were further subjected to a manual synthetic accessibility             pharmacophore from the first round and did not use SOM
evaluation. Of the 40 structures, six were nominated for                    scoring, six molecules were short-listed for synthesis based on
synthesis and biological assessment. By day 35, the compounds               their scores, and two compounds showed remarkable improve-
had been successfully synthesized and tested in vitro for the               ment in potency resulting in Kd values of 210.0 ± 42.4 nM and
inhibition of DDR1 enzymatic kinase assay. More than half of                375 ± 5 nM, respectively. The default set of MCFs and default
the compounds were found to be active (IC50 < 1 μM), including              ranges for Drug-likeness related properties (see section S3 in SI)
two two-digit nanomolar inhibitors (10 nM and 21 nM), while                 were applied for both generations. Altogether this work
two compounds showed no activity in the assay.                              demonstrated the synergy between AI methods supporting
   Case Study 2: The Use of AlphaFold2 Generated 3D                         target identification (PandaOmics), protein folding (Alpha-
Protein Structures to Generate Hit-Molecules. We have                       Fold2), and generative chemistry (Chemistry42) in their ability
recently demonstrated the use of an AlphaFold227 predicted                  to effectively contribute to a digital drug development process
protein structure in an SBDD case study of Cyclin-Dependent                 when structural data are limited. The structures of all 7
Kinase 20 (CDK20) inhibitors.28 The selected target, CDK20                  compounds selected from the first round, as well as those of
                                                                      699                                         https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                     J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                        pubs.acs.org/jcim                                Application Note

optimized hit-compound and their similarity analysis using
ChEMBL tools, are available in the section S7 of SI.
                                                                             ■   AUTHOR INFORMATION
                                                                             Corresponding Author

■    CHEMISTRY42 INTEROPERABILITY
Chemistry42 is accessible through a web interface built on top of
                                                                                Alex Zhavoronkov − Insilico Medicine Kong Kong Ltd., Pak
                                                                                  Shek Kok, Hong Kong; orcid.org/0000-0001-7067-8966;
                                                                                  Email: alex@insilico.com
a distributed cloud platform with scalable cloud architecture.               Authors
The implementation integrates a variety of features aimed at                    Yan A. Ivanenkov − Insilico Medicine Kong Kong Ltd., Pak
optimizing performance, including cluster management with                         Shek Kok, Hong Kong; orcid.org/0000-0002-8968-0879
Kubernetes, multiple flexible workflows, and integrated                         Daniil Polykovskiy − Insilico Medicine Canada Inc., Montreal,
monitoring and logging. The structure and interoperability of                     Quebec H3B 4W8, Canada; orcid.org/0000-0002-0899-
the Chemistry42 platform allow its deployment on either the                       8368
AWS or Azure cloud or as a SaaS solution (chemistry42.com).                     Dmitry Bezrukov − Insilico Medicine Kong Kong Ltd., Pak Shek
For either deployment scenario, the platform can be integrated                    Kok, Hong Kong
into already established workflows.                                             Bogdan Zagribelnyy − Insilico Medicine AI Limited, Abu
   Chemistry42 can be connected to Insilico Medicine’s                            Dhabi, UAE
bioinformatics web service PandaOmics (https://pandaomics.                      Vladimir Aladinskiy − Insilico Medicine AI Limited, Abu
com) (Figure 4). PandaOmics is a comprehensive computa-                           Dhabi, UAE
tional suite for the analysis of -omics data that provides access to            Petrina Kamya − Insilico Medicine Canada Inc., Montreal,
information ranging from disease signatures to prospective                        Quebec H3B 4W8, Canada
targets and existing drugs. PandaOmics combines classic                         Alex Aliper − Insilico Medicine AI Limited, Abu Dhabi, UAE
bioinformatics methods with signaling pathway analysis using                    Feng Ren − Insilico Medicine Shanghai Ltd., Shanghai 201203,
the iPANDA algorithm.29−33 PandaOmics also provides access                        China; orcid.org/0000-0001-9157-9182
to an AI-powered toolkit including deep feature selection for
pathway reconstruction, a pathway scoring engine, causal                     Complete contact information is available at:
inference, a deep-learned transcriptional response scoring                   https://pubs.acs.org/10.1021/acs.jcim.2c01191
engine, and an activation-based scoring engine. This multimodal
approach combines big data, chemistry, biology, and medicine                 Notes
and allows a complete characterization of the interplay between              The authors declare the following competing financial
molecular structures, properties, alteration in biological samples,          interest(s): Y.A.I., D.P., D.B., B.Z., V.A., P.K., A.A., F.R., and
and drug response required for target discovery.                             A.Z. work for Insilico Medicine, a commercial artificial
                                                                             intelligence company that developed the Chemistry42 platform.

■    CONCLUSION
The Chemistry42 platform (https://chemistry42.com) is a
                                                                             ■   ACKNOWLEDGMENTS
                                                                             The authors gratefully acknowledge the valuable comments and
customizable working environment that offers state-of-the-art                suggestions made by Dr. Jiye Shi from UCB Pharma (Slough,
AI technologies developed for de novo molecular design. The                  UK).
flexible, user-friendly interface makes Chemistry42 accessible to
medicinal and computational chemists, AI experts, and other
scientists working in the field of drug discovery. The
collaborative nature of Chemistry42 enables and fosters
                                                                             ■   REFERENCES
                                                                              (1) Chen, H.; Engkvist, O.; Wang, Y.; Olivecrona, M.; Blaschke, T.
                                                                             The Rise of Deep Learning in Drug Discovery. Drug Discovery Today
relationships between different scientific communities and                   2018, 23 (6), 1241−1250.
facilitates the decision-making process�a process which is                    (2) Vanhaelen, Q.; Lin, Y.-C.; Zhavoronkov, A. The Advent of
exceptionally demanding in the field of drug design.                         Generative Chemistry. ACS Med. Chem. Lett. 2020, 11, 1496.
                                                                              (3) Yang, X.; Wang, Y.; Byrne, R.; Schneider, G.; Yang, S. Concepts of
■   ASSOCIATED CONTENT
Data Availability Statement
                                                                             Artificial Intelligence for Computer-Assisted Drug Discovery. Chem.
                                                                             Rev. 2019, 119 (18), 10520−10594.
                                                                              (4) Kadurin, A.; Aliper, A.; Kazennov, A.; Mamoshina, P.; Vanhaelen,
The Chemistry42 platform is commercially available to the                    Q.; Khrabrov, K.; Zhavoronkov, A. The Cornucopia of Meaningful
public (https://chemistry42.com). Parts of the platform, such as             Leads: Applying Deep Adversarial Autoencoders for New Molecule
the GENTRL algorithm, are available online https://github.                   Development in Oncology. Oncotarget 2017, 8 (7), 10883−10890.
com/insilicomedicine/GENTRL. Data for training the models                     (5) Zhavoronkov, A.; Ivanenkov, Y. A.; Aliper, A.; Veselov, M. S.;
                                                                             Aladinskiy, V. A.; Aladinskaya, A. V.; Terentiev, V. A.; Polykovskiy, D.
is constructed from publicly available sources such as ChEMBL                A.; Kuznetsov, M. D.; Asadulaev, A.; Volkov, Y.; Zholus, A.;
(https://www.ebi.ac.uk/chembl/).                                             Shayakhmetov, R. R.; Zhebrak, A.; Minaeva, L. I.; Zagribelnyy, B. A.;
*
sı Supporting Information                                                    Lee, L. H.; Soll, R.; Madge, D.; Xing, L.; Guo, T.; Aspuru-Guzik, A.
The Supporting Information is available free of charge at                    Deep Learning Enables Rapid Identification of Potent DDR1 Kinase
https://pubs.acs.org/doi/10.1021/acs.jcim.2c01191.                           Inhibitors. Nat. Biotechnol. 2019, 37 (9), 1038−1040.
                                                                              (6) Chen, H.; Engkvist, O. Has Drug Design Augmented by Artificial
      Example of autoconfiguration, the list of the most                     Intelligence Become a Reality? Trends Pharmacol. Sci. 2019, 40 (11),
      important scores and rewards for different workflows,                  806−809.
      the list of reward/scoring functions, visualization of                  (7) Schneider, G. Generative Models for Artificially-Intelligent
                                                                             Molecular Design. Mol. Inform. 2018, 37 (1−2), 1880131.
      generative models’ performance during the generation,
                                                                              (8) Merk, D.; Friedrich, L.; Grisoni, F.; Schneider, G. De Novo Design
      CDK20 Human CMGC kinase binding assay protocol,                        of Bioactive Small Molecules by Artificial Intelligence. Mol. Inform.
      and similarity analysis using ChEMBL tools (PDF)                       2018, 37 (1−2), 1700153.

                                                                       700                                            https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                         J. Chem. Inf. Model. 2023, 63, 695−701
Journal of Chemical Information and Modeling                                                 pubs.acs.org/jcim                                 Application Note

  (9) Zhavoronkov, A. From Paper to Industrial-scale Platform: a 3-Year               Benchmarking Platform for Molecular Generation Models. Front.
Behind the Paper Journey from GENTRL to Chemistry42.                                  Pharmacol. 2020, 11, 1931.
Bioengeering, Springer Nature. http://bioengineeringcommunity.                          (27) Jumper, J.; Evans, R.; Pritzel, A.; Green, T.; Figurnov, M.;
nature.com/posts/from-paper-to-industrial-scale-platform-a-3-year-                    Ronneberger, O.; Tunyasuvunakool, K.; Bates, R.; Ž ídek, A.;
behind-the-paper-journey-from-gentrl-to-chemistry42 (accessed 2022-                   Potapenko, A.; Bridgland, A.; Meyer, C.; Kohl, S. A. A.; Ballard, A. J.;
09-21).                                                                               Cowie, A.; Romera-Paredes, B.; Nikolov, S.; Jain, R.; Adler, J.; Back, T.;
  (10) Polykovskiy, D.; Zhebrak, A.; Vetrov, D.; Ivanenkov, Y.;                       Petersen, S.; Reiman, D.; Clancy, E.; Zielinski, M.; Steinegger, M.;
Aladinskiy, V.; Mamoshina, P.; Bozdaganyan, M.; Aliper, A.;                           Pacholska, M.; Berghammer, T.; Bodenstein, S.; Silver, D.; Vinyals, O.;
Zhavoronkov, A.; Kadurin, A. Entangled Conditional Adversarial                        Senior, A. W.; Kavukcuoglu, K.; Kohli, P.; Hassabis, D. Highly Accurate
Autoencoder for de Novo Drug Discovery. Mol. Pharmaceutics 2018, 15                   Protein Structure Prediction with AlphaFold. Nature 2021, 596 (7873),
(10), 4398−4405.                                                                      583−589.
  (11) Kadurin, A.; Nikolenko, S.; Khrabrov, K.; Aliper, A.;                            (28) Ren, F.; Ding, X.; Zheng, M.; Korzinkin, M.; Cai, X.; Zhu, W.;
Zhavoronkov, A. druGAN: An Advanced Generative Adversarial                            Mantsyzov, A.; Aliper, A.; Aladinskiy, V.; Cao, Z.; Kong, S.; Long, X.;
Autoencoder Model for de Novo Generation of New Molecules with                        Man Liu, B. H.; Liu, Y.; Naumov, V.; Shneyderman, A.; Ozerov, I. V.;
Desired Molecular Properties in Silico. Mol. Pharmaceutics 2017, 14                   Wang, J.; Pun, F. W.; Polykovskiy, D. A.; Sun, C.; Levitt, M.; Aspuru-
(9), 3098−3104.                                                                       Guzik, A.; Zhavoronkov, A. AlphaFold Accelerates Artificial Intelli-
  (12) Putin, E.; Asadulaev, A.; Ivanenkov, Y.; Aladinskiy, V.; Sanchez-              gence Powered Drug Discovery: Efficient Discovery of a Novel CDK20
Lengeling, B.; Aspuru-Guzik, A.; Zhavoronkov, A. Reinforced                           Small Molecule Inhibitor. Chem. Sci. 2023, DOI: 10.1039/
                                                                                      D2SC05709C.
Adversarial Neural Computer for de Novo Molecular Design. J.
                                                                                        (29) Ozerov, I. V.; Lezhnina, K. V.; Izumchenko, E.; Artemov, A. V.;
Chem. Inf. Model. 2018, 58 (6), 1194−1204.
                                                                                      Medintsev, S.; Vanhaelen, Q.; Aliper, A.; Vijg, J.; Osipov, A. N.; Labat,
  (13) Kuznetsov, M.; Polykovskiy, D. MolGrow: A Graph Normalizing
                                                                                      I.; West, M. D.; Buzdin, A.; Cantor, C. R.; Nikolsky, Y.; Borisov, N.;
Flow for Hierarchical Molecular Generation. AAAI 2021, 35 (9),
                                                                                      Irincheeva, I.; Khokhlovich, E.; Sidransky, D.; Camargo, M. L.;
8226−8234.                                                                            Zhavoronkov, A. In Silico Pathway Activation Network Decomposition
  (14) Devi, R. V.; Sathya, S. S.; Coumar, M. S. Evolutionary Algorithms              Analysis (iPANDA) as a Method for Biomarker Development. Nat.
for de Novo Drug Design − A Survey. Appl. Soft Comput. 2015, 27,                      Commun. 2016, 7, 13427.
543−552.                                                                                (30) Stamatas, G. N.; Wu, J.; Pappas, A.; Mirmirani, P.; McCormick,
  (15) Segler, M. H. S.; Kogej, T.; Tyrchan, C.; Waller, M. P. Generating             T. S.; Cooper, K. D.; Consolo, M.; Schastnaya, J.; Ozerov, I. V.; Aliper,
Focused Molecule Libraries for Drug Discovery with Recurrent Neural                   A.; Zhavoronkov, A. An Analysis of Gene Expression Data Involving
Networks. ACS Cent Sci. 2018, 4 (1), 120−131.                                         Examination of Signaling Pathways Activation Reveals New Insights
  (16) Baell, J. B.; Holloway, G. A. New Substructure Filters for                     into the Mechanism of Action of Minoxidil Topical Foam in Men with
Removal of Pan Assay Interference Compounds (PAINS) from                              Androgenetic Alopecia. Cell Cycle 2017, 16 (17), 1578−1584.
Screening Libraries and for Their Exclusion in Bioassays. J. Med.                       (31) Ravi, R.; Noonan, K. A.; Pham, V.; Bedi, R.; Zhavoronkov, A.;
Chem. 2010, 53 (7), 2719−2740.                                                        Ozerov, I. V.; Makarev, E.; V. Artemov, A.; Wysocki, P. T.; Mehra, R.;
  (17) Ivanenkov, Y. A.; Zagribelnyy, B. A.; Aladinskiy, V. A. Are We                 Nimmagadda, S.; Marchionni, L.; Sidransky, D.; Borrello, I. M.;
Opening the Door to a New Era of Medicinal Chemistry or Being                         Izumchenko, E.; Bedi, A. Bifunctional Immune Checkpoint-Targeted
Collapsed to a Chemical Singularity? J. Med. Chem. 2019, 62 (22),                     Antibody-Ligand Traps That Simultaneously Disable TGFβ Enhance
10026−10043.                                                                          the Efficacy of Cancer Immunotherapy. Nat. Commun. 2018, 9 (1), 741.
  (18) Lipinski, C. A.; Lombardo, F.; Dominy, B. W.; Feeney, P. J.                      (32) Saloura, V.; Izumchenko, E.; Zuo, Z.; Bao, R.; Korzinkin, M.;
Experimental and Computational Approaches to Estimate Solubility                      Ozerov, I.; Zhavoronkov, A.; Sidransky, D.; Bedi, A.; Hoque, M. O.;
and Permeability in Drug Discovery and Development Settings. Adv.                     Koeppen, H.; Keck, M. K.; Khattri, A.; London, N.; Kotlov, N.; Fatima,
Drug Delivery Rev. 2001, 46 (1−3), 3−26.                                              A.; Vougiouklakis, T.; Nakamura, Y.; Lingen, M.; Agrawal, N.; Savage,
  (19) Zagribelnyy, B.; Putin, E. O.; Fedorchenko, S. A.; Ivanenkov, Y.               P. A.; Kron, S.; Kline, J.; Kowanetz, M.; Seiwert, T. Y. Immune Profiles
A.; Zavoronkovs, A. Retrosynthesis-Related Synthetic Accessibility.                   in Primary Squamous Cell Carcinoma of the Head and Neck. Oral
Patent 2021229454:A1, November 18, 2021. https://patentimages.                        Oncol. 2019, 96, 77−88.
storage.googleapis.com/cc/f9/aa/90acd239be7c4c/                                         (33) Subbannayya, T.; Leal-Rojas, P.; Zhavoronkov, A.; Ozerov, I. V.;
WO2021229454A1.pdf (accessed 2022-08-11).                                             Korzinkin, M.; Babu, N.; Radhakrishnan, A.; Chavan, S.; Raja, R.; Pinto,
  (20) Yet, L. Privileged Structures in Drug Discovery: Medicinal Chemistry           S. M.; Patil, A. H.; Barbhuiya, M. A.; Kumar, P.; Guerrero-Preston, R.;
and Synthesis; Methods and Principles in Medicinal Chemistry; John                    Navani, S.; Tiwari, P. K.; Kumar, R. V.; Prasad, T. S. K.; Roa, J. C.;
Wiley & Sons, 2018.                                                                   Pandey, A.; Sidransky, D.; Gowda, H.; Izumchenko, E.; Chatterjee, A.
  (21) Kohonen, T. Self-Organizing Maps, 3rd. extended ed.; Springer                  PIM1 Kinase Promotes Gallbladder Cancer Cell Proliferation via
Series in Information Sciences; Springer-Verlag, Berlin, Germany,                     Inhibition of Proline-Rich Akt Substrate of 40 kDa (PRAS40). J. Cell
2001; Vol. 30.                                                                        Commun. Signal. 2019, 13 (2), 163−177.
  (22) Kirchmair, J.; Göller, A. H.; Lang, D.; Kunze, J.; Testa, B.; Wilson,
I. D.; Glen, R. C.; Schneider, G. Predicting Drug Metabolism:
Experiment And/or Computation? Nat. Rev. Drug Discovery 2015, 14
(6), 387−404.
  (23) Bioisosteres in Medicinal Chemistry; Brown, N., Ed.; Methods and
Principles in Medicinal Chemistry; John Wiley & Sons, 2012; Vol. 54.
  (24) Yan, X.; Li, J.; Liu, Z.; Zheng, M.; Ge, H.; Xu, J. Enhancing
Molecular Shape Comparison by Weighted Gaussian Functions. J.
Chem. Inf. Model. 2013, 53 (8), 1967−1978.
  (25) Liu, Z.; Li, Y.; Han, L.; Li, J.; Liu, J.; Zhao, Z.; Nie, W.; Liu, Y.;
Wang, R. PDB-Wide Collection of Binding Data: Current Status of the
PDBbind Database. Bioinformatics 2015, 31 (3), 405−412.
  (26) Polykovskiy, D.; Zhebrak, A.; Sanchez-Lengeling, B.; Golovanov,
S.; Tatanov, O.; Belyaev, S.; Kurbanov, R.; Artamonov, A.; Aladinskiy,
V.; Veselov, M.; Kadurin, A.; Johansson, S.; Chen, H.; Nikolenko, S.;
Aspuru-Guzik, A.; Zhavoronkov, A. Molecular Sets (MOSES): A

                                                                                701                                             https://doi.org/10.1021/acs.jcim.2c01191
                                                                                                                                   J. Chem. Inf. Model. 2023, 63, 695−701
