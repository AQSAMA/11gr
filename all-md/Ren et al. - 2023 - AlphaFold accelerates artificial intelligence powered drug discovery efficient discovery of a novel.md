                                                                                                  Chemical
                                                                                                  Science
                                                                                                                                                                                                                                 View Article Online
                                                                                                        EDGE ARTICLE                                                                                                              View Journal | View Issue




                                                                                                                                                 AlphaFold accelerates artiﬁcial intelligence




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  Cite this: Chem. Sci., 2023, 14, 1443
                                                                                                                                                 powered drug discovery: eﬃcient discovery of
                                                                                                     All publication charges for this article
                                                                                                                                                 a novel CDK20 small molecule inhibitor†
                                                                                                  have been paid for by the Royal Society
                                                                                                  of Chemistry                                   Feng Ren,a Xiao Ding,a Min Zheng,a Mikhail Korzinkin,b Xin Cai,a Wei Zhu,a
                                                                                                                                                 Alexey Mantsyzov,b Alex Aliper,b Vladimir Aladinskiy,b Zhongying Cao,a
                                                                                                                                                 Shanshan Kong,a Xi Long,b Bonnie Hei Man Liu,b Yingtao Liu,a Vladimir Naumov,b
                                                                                                                                                 Anastasia Shneyderman, b Ivan V. Ozerov,b Ju Wang,a Frank W. Pun,b
                                                                                                                                                 Daniil A. Polykovskiy,b Chong Sun,c Michael Levitt,d Alán Aspuru-Guzik*c
                                                                                                                                                 and Alex Zhavoronkov *ab

                                                                                                                                                 The application of artiﬁcial intelligence (AI) has been considered a revolutionary change in drug discovery
                                                                                                                                                 and development. In 2020, the AlphaFold computer program predicted protein structures for the whole
                                                                                                                                                 human genome, which has been considered a remarkable breakthrough in both AI applications and
                                                                                                                                                 structural biology. Despite the varying conﬁdence levels, these predicted structures could still
                                                                                                                                                 signiﬁcantly contribute to structure-based drug design of novel targets, especially the ones with no or




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                                                                 limited structural information. In this work, we successfully applied AlphaFold to our end-to-end AI-
                                                                                                                                                 powered drug discovery engines, including a biocomputational platform PandaOmics and a generative
                                                                                                                                                 chemistry platform Chemistry42. A novel hit molecule against a novel target without an experimental
                                                                                                                                                 structure was identiﬁed, starting from target selection towards hit identiﬁcation, in a cost- and time-
                                                                                                                                                 eﬃcient manner. PandaOmics provided the protein of interest for the treatment of hepatocellular
                                                                                                                                                 carcinoma (HCC) and Chemistry42 generated the molecules based on the structure predicted by
                                                                                                                                                 AlphaFold, and the selected molecules were synthesized and tested in biological assays. Through this
                                                                                                                                                 approach, we identiﬁed a small molecule hit compound for cyclin-dependent kinase 20 (CDK20) with
                                                                                                                                                 a binding constant Kd value of 9.2 ± 0.5 mM (n = 3) within 30 days from target selection and after only
                                                                                                                                                 synthesizing 7 compounds. Based on the available data, a second round of AI-powered compound
                                                                                                                                                 generation was conducted and through this, a more potent hit molecule, ISM042-2-048, was
                                                                                                                                                 discovered with an average Kd value of 566.7 ± 256.2 nM (n = 3). Compound ISM042-2-048 also
                                                                                                                                                 showed good CDK20 inhibitory activity with an IC50 value of 33.4 ± 22.6 nM (n = 3). In addition,
                                                                                                  Received 14th October 2022
                                                                                                  Accepted 5th January 2023
                                                                                                                                                 ISM042-2-048 demonstrated selective anti-proliferation activity in an HCC cell line with CDK20
                                                                                                                                                 overexpression, Huh7, with an IC50 of 208.7 ± 3.3 nM, compared to a counter screen cell line HEK293
                                                                                                  DOI: 10.1039/d2sc05709c
                                                                                                                                                 (IC50 = 1706.7 ± 670.0 nM). This work is the ﬁrst demonstration of applying AlphaFold to the hit
                                                                                                  rsc.li/chemical-science                        identiﬁcation process in drug discovery.


                                                                                                                                                                                           acid mutations. A protein structure is a versatile tool to study
                                                                                                  Introduction                                                                             the gene–disease association and mode of action (MoA), to
                                                                                                  The 3D structures of proteins are highly correlated with their                           evaluate the druggability of a therapeutic target. Structure-
                                                                                                  functions in cells and the biological impacts caused by amino                            based drug discovery (SBDD) has been a mainstay method
                                                                                                                                                                                           to identify hit molecules and perform lead optimization,
                                                                                                  a
                                                                                                   Insilico Medicine Shanghai Ltd, Suite 901, Tower C, Changtai Plaza, 2889 Jinke Road.
                                                                                                                                                                                           which requires the 3D structure of a target.2–4 Aer an
                                                                                                  Pudong New District, Shanghai 201203, China. E-mail: alex@insilico.com                   endeavor spanning decades, only a small fraction of known
                                                                                                  b
                                                                                                   Insilico Medicine Kong Kong Ltd, Unit 310, 3/F, Building 8W, Phase 2, Hong Kong         proteins have experimentally determined structures. Accurate
                                                                                                  Science Park, Pak Shek Kok, Hong Kong, China                                             protein structure prediction has been a longstanding chal-
                                                                                                  c
                                                                                                    Department of Chemistry, Department of Computer Science, University of Toronto,        lenge until the appearance of AlphaFold at CASP14.5 The
                                                                                                  Vector Institute for Articial Intelligence, Canadian Institute for Advanced Research,
                                                                                                                                                                                           structures predicted by AlphaFold can reach an accuracy level
                                                                                                  Toronto, Ontario, Canada. E-mail: alan@aspuru.com
                                                                                                  d
                                                                                                                                                                                           comparable to those of experimental methods.6,7 The scien-
                                                                                                      Department of Structural Biology, Stanford University, Palo Alto, CA, USA
                                                                                                  † Electronic supplementary information (ESI) available: Synthesis of compounds.
                                                                                                                                                                                           tic community celebrated DeepMind's accomplishment8–12
                                                                                                  See DOI: https://doi.org/10.1039/d2sc05709c                                              and the release of proteome-wide AlphaFold DB,11 which has


                                                                                                  © 2023 The Author(s). Published by the Royal Society of Chemistry                                                     Chem. Sci., 2023, 14, 1443–1452 | 1443
                                                                                                                                                                                                                            View Article Online

                                                                                                  Chemical Science                                                                                                          Edge Article

                                                                                                  now expanded to contain over 804 000 protein structures
                                                                                                  covering 21 species.13 Although the protein models predicted
                                                                                                  by AlphaFold have variable qualities from good, bad to ugly,10
                                                                                                  the predicted local distance diﬀerence test score is provided
                                                                                                  as a condence metric to guide the usage of 3D structures
                                                                                                  produced by AlphaFold. AlphaFold models have been used to
                                                                                                  aid the determination of experimental structures by crystal-
                                                                                                  lography14 and cryo-EM,15 to guide the functional study of
                                                                                                  PINK1,16 to help identify pathogenic mutations,17,18 and to




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  explore the protein–protein interaction.19 Public databases
                                                                                                  include AlphaFold models as references, e.g., UniProt,20 the
                                                                                                  therapeutic target database,21 and APPRIS.22 The method-
                                                                                                  ology of AlphaFold has inspired RoseTTAFold,23 a potentially
                                                                                                  faster and cheaper protein prediction tool with adequate
                                                                                                  accuracy, and AlphaDesign, 24 a protein design framework. AI-
                                                                                                  powered protein prediction has been selected as one of the
                                                                                                  2021 breakthroughs by both Science25 and Nature26 journals.
                                                                                                     In this work, we rapidly identify de novo molecules for
                                                                                                  a novel target by combining the protein structure predicted by
                                                                                                  AlphaFold with the end-to-end AI-powered drug discovery
                                                                                                  platforms PandaOmics and Chemistry42. The process
                                                                                                  embarked on indication, target selection, hit generation and
                                                                                                  hit identication.27 While we were aware of the capabilities of
                                                                                                  AlphaFold2 applied to the scientic community, the applica-
                                                                                                  tion and modication of the algorithm for commercial




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                  purposes are still poorly understood. Here, we used the
                                                                                                  freely-available predicted structures from the AlphaFold DB
                                                                                                  repository as a starting point.
                                                                                                     The general workow is described in Fig. 1 where hepato-
                                                                                                  cellular carcinoma (HCC) was used as the indication of
                                                                                                  interest due to its high prevalence in liver cancers and lack of
                                                                                                  eﬀective treatments. In general, by analysis of text and OMICs
                                                                                                  data from 10 datasets for HCC, PandaOmics provided a list of
                                                                                                  the top 20 targets. Aerwards multidimensional ltration was
                                                                                                  applied including novelty, accessibility by biologics, safety,
                                                                                                  small molecule accessibility, and tissue specicity. Cyclin-
                                                                                                  dependent kinase 20 (CDK20) was nally selected as our             Fig. 1 The pipeline to combine AlphaFold with Insilico Medicine end-
                                                                                                  initial target to work on due to its strong disease association,   to-end, and AI-powered drug discovery platforms PandaOmics and
                                                                                                  limited experimental structure information, and shortage of        Chemistry42 in the drug discovery for hepatocellular carcinoma from
                                                                                                  approved drugs or clinical compounds in the context of any         target selection and hit generation to hit identiﬁcation. A novel ther-
                                                                                                  disease during the last 3 years. Through Chemistry42               apeutic target was identiﬁed from a pool of dark targets that have
                                                                                                                                                                     AlphaFold-predicted but lack experimentally determined structures.
                                                                                                  structure-based compound generation using the AlphaFold            Such a target represents a ﬁrst-in-class novel target which is revealed
                                                                                                  predicted CDK20 structure, 8918 molecules were generated           for the ﬁrst time to treat HCC.
                                                                                                  and, aer molecular docking and clustering, 7 were selected
                                                                                                  for synthesis and biological testing. Among them, compound
                                                                                                  ISM042-2-001 demonstrated a Kd value of 9.2 ± 0.5 mM (n = 3)
                                                                                                  in CDK20 kinase binding assay. Empowered by Chemistry42            Target selection and identiﬁcation
                                                                                                  and AlphaFold predicted protein structures, it took us only 30     Primary liver cancer is the sixth most frequently occurring cancer
                                                                                                  days to discover our rst hit. The predicted binding mode was      and the third most common cause of worldwide cancer mortality
                                                                                                  then used as guidance for the second-round compound                according to the GLOBOCAN 2020 update released by the Inter-
                                                                                                  generation, synthesis, and testing, which resulted in a more       national Agency for Research on Cancer (IARC). Hepatocellular
                                                                                                  potent hit molecule ISM042-2-048 with nanomolar potency. To        carcinoma (HCC) is the dominant type of liver cancer, accounting
                                                                                                  the best of our knowledge, this work is the rst reported          for approximately 75% of the total patient population. The inci-
                                                                                                  example that successfully utilized AlphaFold-predicted             dence rate of liver cancer is very close to its mortality rate due to
                                                                                                  protein structures to identify a conrmed hit for a novel          very poor prognosis in all regions around the world.28 PD-L1
                                                                                                  target in early drug discovery.                                    inhibitor atezolizumab in combo with bevacizumab has become



                                                                                                  1444 | Chem. Sci., 2023, 14, 1443–1452                                © 2023 The Author(s). Published by the Royal Society of Chemistry
                                                                                                                                                                                                                              View Article Online

                                                                                                  Edge Article                                                                                                          Chemical Science

                                                                                                  the new standard-of-care (SoC) rst-line treatment for advanced         including the brain, lung, liver, pancreas, and gastrointestinal
                                                                                                  HCC aer demonstrating improvement in both 12 months overall            tract.38 More importantly, increasing preclinical evidence sug-
                                                                                                  survival (OS) and progression-free survival (PFS) compared to the       gested that CDK20 is overexpressed in many tumor cell lines
                                                                                                  previous SoC Nexavar,29 but there's still a huge unmet medical          including tumor samples from patients with diﬀerent types of
                                                                                                  need for HCC patients.                                                  cancer, such as colorectal cancer, hepatocellular carcinoma
                                                                                                      PandaOmics is an automated drug discovery AI engine to              (HCC), lung cancer, and ovarian carcinoma.39–42 In vitro studies
                                                                                                  accelerate and optimize key steps in the early stages of drug           showed that the androgen receptor (AR), CDK20, and b-catenin
                                                                                                  discovery.30 This biocomputational platform combines bio-               constitute a positive feedback circuit to promote cell cycle
                                                                                                  informatics methods for data analysis, visualization and inter-         progression in HCC cells, and CDK20 overexpression frequently




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  pretation with advanced multimodal deep learning approaches             correlates with ectopic expression of the AR and b-catenin in
                                                                                                  for target identication.31–35 The PandaOmics therapeutic target        primary HCC tissue samples and with tumor staging and poor
                                                                                                  and biomarker identication system is based on the combination          overall survival of patients.40 In lung cancer cells, CDK20
                                                                                                  of multiple scores derived from text and OMICs data associating         competes with nuclear factor erythroid 2-related factor 2 (NRF2)
                                                                                                  genes with a disease of interest. Text evidence prioritization (text,   for kelch-like ECH associated protein 1 (KEAP1) binding, which
                                                                                                  nancial and key opinion leader (KOL) score families) singles out       prevents degradation of NRF2 and enhances its transcriptional
                                                                                                  the genes, which are extensively mentioned across the scientic         activity, therefore lowering the cellular reactive oxygen species
                                                                                                  literature and grant description. OMICs-based scores, in contrast,      (ROS) level. Moreover, CDK20 depletion in lung cancer cells
                                                                                                  explore the molecular connection of genes with diseases based on        demonstrates impaired cell proliferation, defective G2/M arrest,
                                                                                                  diﬀerential expression, gene variants, interactome topology,            and increased radiochemosensitivity.41 In addition to its pro-
                                                                                                  signaling pathway perturbation analysis algorithms,36 knockout/         tumorigenic role through modulation of the cell cycle and
                                                                                                  overexpression experiments and more. This approach allows               oncogenic signaling, CDK20 is also involved in immunosup-
                                                                                                  users to unveil hidden hypotheses that might not be obvious from        pression in certain types of tumors. Zhou et al. reported that by
                                                                                                  common general knowledge or simple bioinformatics analysis. AI          activating the EZH2-NF-kB pathway, CDK20 expressed in HCC
                                                                                                  tools are extremely helpful for eﬃcient target hypothesis gener-        cells increased IL-6 production and induced immunosuppressive
                                                                                                  ation. The overall scoring approach results in a ranked list of         MDSC expansion from human peripheral blood mononuclear




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                  target hypotheses for a given disease which can be subsequently         cells; inhibition of tumorous CDK20 increased IFN-g + TNF-a +
                                                                                                  ltered according to their novelty, accessibility by small mole-        CD8+ T cell inltration and upregulated PD-L1 expression level in
                                                                                                  cules and antibodies, safety, tissue specicity, crystal structure      tumors, providing a greater chance of combination therapy with
                                                                                                  availability and major biological structures.33,34                      PD-L1 blockade to eradicate HCC tumors.43 Hence emerging
                                                                                                      Another unique feature of the PandaOmics platform is its            scientic evidence suggested that CDK20 inhibition could be
                                                                                                  ability to combine the data from diﬀerent experiments into              considered a promising therapeutic approach for cancer treat-
                                                                                                  a single meta-analysis and leverage the insights from all the           ment, especially for HCC.
                                                                                                  datasets together for precise target prioritization. We created
                                                                                                  a meta-analysis for each of the diseases of interest composed of
                                                                                                  10 datasets for HCC (1133 disease samples and 674 healthy               Generation of novel hits targeting
                                                                                                  controls). Aer obtaining the ranked list of target hypotheses we       CDK20 by using AlphaFold predicted
                                                                                                  applied PandaOmics lters in order to get a list of the most            structures
                                                                                                  promising targets that satisfy the rst-in-class scenario (see the
                                                                                                  Methods section) characteristics and share the current unavail-         As of today, there are limited CDK20 inhibitors reported (dis-
                                                                                                  ability of crystal structures but have structure folds predicted by     played in Fig. 2) despite great success being achieved with
                                                                                                  AlphaFold. The nal list of top 20 targets was then manually            inhibitors against other members of the CDK family. One
                                                                                                  curated as the most promising candidates. For the HCC case,             possible reason is that there is no available 3D-structure infor-
                                                                                                  CDK20 was chosen due to its highest scores aligned with the             mation for this target. In 2005, Nikolai and co-workers described
                                                                                                  rst-in-class scenario. The proposed therapeutic target CDK20           a potential CDK20 inhibitor named RGB-286147 without
                                                                                                  was passed to the Chemistry42 platform for the automated                reporting any binding aﬃnity data.44 Eurons disclosed BMS-
                                                                                                  generation of small molecule inhibitors.                                357075 as a CDK20 binder with a Kd value of 56 nM.45 AAPK-25
                                                                                                                                                                          was also reported as a CDK20 inhibitor with a Kd value of 8020
                                                                                                                                                                          nM.46 Moreover, Mueller et al. described several potential CDK20
                                                                                                  CDK20 as a promising target for cancer                                  inhibitors in their recent poster, including Palbociclib, Fla-
                                                                                                  treatment                                                               vopiridol, Dinaciclib, and Roscovitine with IC50 values ranging
                                                                                                                                                                          from 1260 nM to 8680 nM.47 Besides, they also identied another
                                                                                                  CDK20, also known as cell cycle-related kinase (CCRK), is the           potent CDK20 inhibitor MER-128 with an IC50 value of 2 nM;
                                                                                                  latest identied member of the cyclin-dependent kinase family,          however, the structure of this molecule was not disclosed.47 Fig. 3
                                                                                                  which has attracted great attention in recent years due to its          describes our generative procedures for the identication of
                                                                                                  functions (both cell cycle-dependent and -independent) in               CDK20 inhibitors starting from structure extraction to hit
                                                                                                  a variety of human tissues.37 CDK20 is widely expressed at              generation through the SBDD approach by utilizing
                                                                                                  a comparable translational level in many human tissues                  Chemistry42.27,48–55


                                                                                                  © 2023 The Author(s). Published by the Royal Society of Chemistry                                     Chem. Sci., 2023, 14, 1443–1452 | 1445
                                                                                                                                                                                                                                  View Article Online

                                                                                                  Chemical Science                                                                                                                Edge Article




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                  Fig. 2 Reported CDK20 inhibitors from the literature and the novel inhibitor ISM042-2-048 discovered in this paper. The Tanimoto similarities of
                                                                                                  reported molecules to ISM042-2-048 are calculated from Morgan ﬁngerprints using RDKit.1




                                                                                                  Fig. 3   Insilico Medicine generative procedures for CDK20 hits.



                                                                                                     Aer uploading a protein structure to the Chemistry42                 Arg305 on the C-terminal occupies the ATP pocket as shown in
                                                                                                  platform, the built-in energy-based approach is automatically            Fig. 4A. The C-terminal has a exible loop that has various
                                                                                                  used in order to determine putative binding sites. The surface of        conformations. The C-terminal in the AlphaFold predicted
                                                                                                  the protein is evenly covered with probes (methyl), and the              structure is not in a favorable conformation for the design of an
                                                                                                  energy of non-covalent interactions with the receptor atoms is           inhibitor by occupying the ATP pocket. Hence the C-terminal
                                                                                                  calculated for each probe. Probes having energy lower than               (Pro303-Gly346) is removed and only the structure from
                                                                                                  a user-dened threshold are clustered into separate pockets.             residue Met1 to residue Ile302 is used as an input for molecule
                                                                                                  Each identied cavity is scored using pocket volume, surface,            generation in Chemistry42. For this structural model, Chem-
                                                                                                  and depth descriptors. Based on these descriptors, Chemistry42           istry42 identied a shallow ATP binding pocket with an esti-
                                                                                                  provides a list of identied binding sites.                              mated volume of around 150 Å3 as shown in Fig. 4B. Near the
                                                                                                     The CDK20 structure predicted by AlphaFold (AF-Q8IZL9-F1-             hinge residue Met84, residue Phe81 occupies the gatekeeper
                                                                                                  model_v1) has a high condence level overall except for the C-           and stops a ligand from reaching the back pocket. The pre-
                                                                                                  terminal as displayed in Fig. 4A. The C-terminal conformation            dicted binding pocket has a DFG-in conformation and two
                                                                                                  in the AlphaFold predicted structure with very low condence             acidic centers (Asp87 and Glu90) in the solvation region. A
                                                                                                  blocks the solvent-exposed region of the protein and the residue         pocket-based generation approach was then utilized to generate


                                                                                                  1446 | Chem. Sci., 2023, 14, 1443–1452                                      © 2023 The Author(s). Published by the Royal Society of Chemistry
                                                                                                                                                                                                                                  View Article Online

                                                                                                  Edge Article                                                                                                              Chemical Science




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                                                                                           Fig. 6 (A) Representative binding aﬃnity curve of ISM042-2-001 in
                                                                                                                                                                           CDK20 kinase binding assay. Data points are presented as the mean of
                                                                                                                                                                           duplicate wells in one experiment. Similar results were obtained in
                                                                                                  Fig. 4 (A) The AlphaFold predicted structure of CDK20 (AF-Q8IZL9-        three independent experiments and the KD is the mean ± SD of three
                                                                                                  F1-model_v1); (B) ATP pocket of CDK20 with a DFG-in (residue             independent experiments. (B) Predicted binding pose for ISM042-2-
                                                                                                  Phe146) conformation. Met84 is the hinge residue. P-loop is colored in   001 with CDK20.
                                                                                                  green. Two acid centers Asp87 and Glu90 are located in the solvent-
                                                                                                  exposed region of the protein.

                                                                                                                                                                           compound ISM042-2-001 demonstrated a Kd value of 9.2 ± 0.5
                                                                                                                                                                           mM (n = 3, one representative binding curve is shown in Fig. 6A)
                                                                                                  novel molecule structures. The hinge residue Met84 is dened
                                                                                                                                                                           in CDK20 kinase binding assay and an IC50 value of >6000 nM in
                                                                                                  as the required binding point. Other 3D structural information
                                                                                                                                                                           CDK20 kinase activity assay. It took us only 30 days to discover
                                                                                                  from the ATP pocket has been used to guide the generation of
                                                                                                                                                                           the hit molecule. We also proposed the binding mode for
                                                                                                  molecules towards better tting the targeted pocket, such as the
                                                                                                                                                                           ISM042-2-001 via molecular docking as depicted in Fig. 6B: the
                                                                                                  3D shape of the pocket, the pocket volume, and the spatial
                                                                                                                                                                           four hydrogen bond interactions are represented as dashed
                                                                                                  arrangements of atoms in the pocket. In total 8918 molecules




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                                                                                           lines. Besides the two hydrogen bonds formed with the hinge
                                                                                                  were designed by Chemistry42. Aer molecular docking and
                                                                                                                                                                           residue Met84, ISM042-2-001 also interacts with residue Leu85
                                                                                                  clustering, 54 molecules with diverse hinge core structures were
                                                                                                                                                                           via the amide-NH group and with residue Ile10 in the P-loop via
                                                                                                  prioritized and 7 compounds were selected for synthesis.
                                                                                                                                                                           the pyrrole-NH group. Alternatively, the amide-NH group or the
                                                                                                                                                                           pyrrole-NH group may form hydrogen bonds with the two acid
                                                                                                  Results and discussion                                                   centers Asp87 and Glu90 in the solvation region.
                                                                                                  Fig. 5 shows the chemical structures for the 7 compounds
                                                                                                  selected to synthesize and to assess the binding abilities
                                                                                                  towards CDK20. Among the selected compounds, one




                                                                                                                                                                           Fig. 7 Chemical structures for the second-round Chemistry42
                                                                                                  Fig. 5 Chemical structures for the selected 7 molecules from the ﬁrst-   generation for synthesis and testing in CDK20 binding and kinase
                                                                                                  round Chemistry42 generation for synthesis and testing in CDK20          activity assays. Biological data with a standard deviation are presented
                                                                                                  binding assay.                                                           from three independent experiments.



                                                                                                  © 2023 The Author(s). Published by the Royal Society of Chemistry                                        Chem. Sci., 2023, 14, 1443–1452 | 1447
                                                                                                                                                                                                                              View Article Online

                                                                                                  Chemical Science                                                                                                            Edge Article

                                                                                                     Based on the predicted binding pose and potency data, we              ± 3.3 nM), an HCC cell line with CDK20 overexpression,
                                                                                                  conducted a second round of compound generation utilizing our            compared to a counter screen cell line HEK293 (IC50 = 1706.7 ±
                                                                                                  generative AI tool Chemistry42. 16 novel molecules were gener-           670.0 nM), as displayed in Fig. 9. Next-round of optimization will
                                                                                                  ated aiming to improve the binding aﬃnity based on two                   be initiated soon to further improve potency, and the ADME
                                                                                                  approaches: (1) occupation of the hydrophobic pocket near the            properties and kinase selectivity will also be evaluated.
                                                                                                  gatekeeper region with functional groups on the quinazoline
                                                                                                  ring; (2) modications of the pyrrole-2-carboxamide group to             Conclusions
                                                                                                  access the solvation region and interact with acidic residues
                                                                                                  Asp87 or Glu90. With the above strategies, 6 out of 16 generated         Structure-based drug discovery (SBDD) has been a mainstay




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  molecules were synthesized and tested as shown in Fig. 7, of             method to identify hit molecules and perform lead optimiza-
                                                                                                  which ISM042-2-048 and ISM042-2-049 displayed 15 and 24 fold             tion. And the predicted protein structure by AlphaFold has been
                                                                                                  improvements in binding aﬃnity compared to ISM042-2-001,                 considered a powerful tool to identify hits for novel targets with
                                                                                                  with measured Kd values of 566.7 ± 256.2 nM and 360.0 ±                  no or limited structure information. Herein, we present an
                                                                                                  14.1 nM, respectively. A predicted binding mode of ISM042-2-048          example of rapid identication of a CDK20 hit molecule by
                                                                                                  with CDK20 was shown in Fig. 8B. Based on the proposed                   using AlphaFold predictions as inputs to our automated drug
                                                                                                  binding mode, in addition to the interactions in the hinge and           discovery AI engines PandaOmics and Chemistry42 within 30
                                                                                                  solvent areas, the pyrazole group of ISM042-2-048 forms                  days covering target selection, molecule generation, compound
                                                                                                  a hydrogen bond with residue Lys33, which explains the signif-           synthesis and biological testing. Among the 7 compounds
                                                                                                  icant improvement of its binding aﬃnity. ISM042-2-048 is                 synthesized, ISM042-2-001 demonstrated a Kd value of 9.2 ± 0.5
                                                                                                  diﬀerent from the reported CDK20 inhibitors with a novel scaf-           mM (n = 3) in CDK20 kinase binding assay. Based on the
                                                                                                  fold and low molecular similarity as shown in Fig. 2. Further-           preliminary SAR, a second round of AI-powered compound
                                                                                                  more, the inhibition of CDK20 kinase activity by ISM042-2-048            generation was conducted and 6 more compounds were
                                                                                                  was conrmed with an average IC50 of 33.4 ± 22.6 nM (n = 3) and          synthesized and tested within 30 days from the discovery of the
                                                                                                  showed selective anti-proliferation activity in Huh7 (IC50 = 208.7       rst hit ISM042-2-001. To our delight, a more potent hit mole-
                                                                                                                                                                           cule, ISM042-2-048, was discovered with an average Kd value of




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                                                                                           566.7 ± 256.2 nM (n = 3) and an average IC50 value of 33.4 ±
                                                                                                                                                                           22.6 nM (n = 3). Furthermore, ISM042-2-048 also demonstrated
                                                                                                                                                                           good anti-proliferation activity in an HCC cell line Huh7 with
                                                                                                                                                                           high expression levels of CDK20 (IC50 = 208.7 ± 3.3 nM)
                                                                                                                                                                           whereas less eﬀect was seen in the counter screen cell line
                                                                                                                                                                           HEK293 (IC50 = 1706.7 ± 670.0 nM). This preliminary result
                                                                                                                                                                           indicated that our CDK20 inhibitor didn't induce indiscrimi-
                                                                                                                                                                           nate cyto-toxicity but rather showed a stronger eﬀect on CDK20-
                                                                                                                                                                           overexpressing HCC cells and therefore could serve as a tool
                                                                                                                                                                           molecule to evaluate biological functions for this target. Further
                                                                                                                                                                           optimization of this molecule as well as the evaluation of ADME
                                                                                                  Fig. 8 (A) Representative binding aﬃnity curve for ISM042-2-048 in       properties are in progress. Moreover, this work represents the
                                                                                                  CDK20 kinase binding assay. Data points are presented as the mean of
                                                                                                                                                                           rst example of successfully utilizing AlphaFold predicted
                                                                                                  duplicate wells in one experiment. Similar results were obtained in
                                                                                                  three independent experiments and the KD is the mean ± SD of the         protein structures for hit identication for a novel target.
                                                                                                  three independent experiments. (B) Predicted binding pose for            Further applications of this approach to other target classes
                                                                                                  ISM042-2-048 in CDK20.                                                   such as GPCR and E3 ligase are ongoing.


                                                                                                                                                                           Materials and methods
                                                                                                                                                                           Target ID and target proposal
                                                                                                                                                                           The PandaOmics platform was used to conduct hypothesis
                                                                                                                                                                           generation for hepatocellular carcinoma, limiting the target list
                                                                                                                                                                           to the proteins whose structures were predicted by AlphaFold2.
                                                                                                                                                                           HCC analysis combined the data from ten experiments:
                                                                                                                                                                           GSE36376,56 GSE107170,56,57 GSE102079,58 GSE45267,58,59
                                                                                                                                                                           GSE133039,60 GSE104766,61 GSE77314,61,62 GSE60502,63 E-MTAB-
                                                                                                  Fig. 9 (A) Representative dose–response curve for ISM042-2-048 in        5905 64 and TCGA-LIHC,65 resulting in 1133 disease samples and
                                                                                                  CDK20 kinase activity assay. Similar results were obtained in three      674 healthy controls. Targets are proposed by following our
                                                                                                  independent experiments and the IC50 is the mean ± SD of the three
                                                                                                                                                                           first-in-class scenario. The first-in-class scenario is dened as
                                                                                                  independent experiments. (B) Cell viability curves for ISM042-2-048 in
                                                                                                  cell line Huh7 and counter screen cell line HEK293. Data points are      follows: the protein is druggable by small molecules, the target
                                                                                                  presented as the mean of duplicate wells in one experiment. Similar      is considered novel by the PandaOmics system, and the target
                                                                                                  results were obtained in three independent experiments.                  was not in phase 1 clinical trials in the context of any disease


                                                                                                  1448 | Chem. Sci., 2023, 14, 1443–1452                                     © 2023 The Author(s). Published by the Royal Society of Chemistry
                                                                                                                                                                                                                            View Article Online

                                                                                                  Edge Article                                                                                                        Chemical Science

                                                                                                  during the last 3 years and is not a target of previously approved   “low control” was dened as the value that reects unspecic
                                                                                                  drugs.                                                               binding of radioactivity to the plate in the absence of a protein
                                                                                                                                                                       kinase but in the presence of the substrate. The “high control”
                                                                                                  CDK20 human CMGC kinase binding assay                                was dened as the full activity in the absence of any inhibitor.
                                                                                                                                                                       The diﬀerence between high and low controls was taken as
                                                                                                  The assay was available as a product of the KINOMEscan service
                                                                                                                                                                       100% activity. As part of the data evaluation the low control
                                                                                                  from DiscoverX/Eurons. In brief, CDK20 proteins were
                                                                                                                                                                       value from a particular plate was subtracted from the high
                                                                                                  produced in HEK-293 cells and subsequently tagged with DNA
                                                                                                                                                                       control value as well as from all 80 “compound values” of the
                                                                                                  for qPCR detection. Streptavidin-coated magnetic beads were
                                                                                                                                                                       corresponding plate.




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  treated with biotinylated small molecule ligands for 30 minutes
                                                                                                                                                                          The residual activities for each concentration and the
                                                                                                  at room temperature to generate aﬃnity resins. The liganded
                                                                                                                                                                       compound’s IC50 values were calculated using Quattro Work-
                                                                                                  beads were blocked with excess biotin and washed with block-
                                                                                                                                                                       ow V3.1.1 (Quattro Research GmbH, Munich, Germany; http://
                                                                                                  ing buﬀer (SeaBlock (Pierce), 1% BSA, 0.05% Tween 20, and
                                                                                                                                                                       www.quattro-research.com/). The tting model for the IC50
                                                                                                  1 mM DTT) to remove the unbound ligand and to reduce non-
                                                                                                                                                                       determinations was “sigmoidal response (variable slope)” with
                                                                                                  specic binding. Binding reactions were assembled by
                                                                                                                                                                       parameters “top” xed at 100% and “bottom” at 0%. The
                                                                                                  combining kinases, liganded aﬃnity beads, and test
                                                                                                                                                                       tting method used was a least-squares t.
                                                                                                  compounds in 1× binding buﬀer (20% SeaBlock, 0.17× PBS,
                                                                                                  0.05% Tween 20, and 6 mM DTT). Test compounds were
                                                                                                  prepared as 111X stocks in 100% DMSO. Binding constants (Kds)        Cell viability assay
                                                                                                  were determined using an 11-point 3-fold compound dilution
                                                                                                                                                                       The Huh7 and HEK293 cells were maintained in DMEM with
                                                                                                  series with three DMSO control points. All compounds for Kd
                                                                                                                                                                       10% FBS and 1% streptomycin and penicillin in 5% CO2. When
                                                                                                  measurements are distributed by acoustic transfer (non-contact
                                                                                                                                                                       the conuence of these two cell lines reached 80–90%, cells
                                                                                                  dispensing) in 100% DMSO. The compounds were then diluted
                                                                                                                                                                       were harvested and resuspended, and the proper cells were
                                                                                                  directly into the assays such that the nal concentration of DMSO
                                                                                                                                                                       added into a 384-well plate as below: Huh-7: 650 cells per well;
                                                                                                  was 0.9%. All reactions were performed in polypropylene 384-well
                                                                                                                                                                       HEK-293 : 300 cells per well. The nal testing concentrations of




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                  plates. Each has a nal volume of 0.02 ml. The assay plates were
                                                                                                                                                                       the compounds were: 10 000, 3333, 1111, 370, 123, 41.2, 13.7,
                                                                                                  incubated at room temperature with shaking for 1 hour and the
                                                                                                                                                                       4.57, 1.52, and 0.51 nM. The cells were incubated in a 37 °C, 5%
                                                                                                  aﬃnity beads were washed with washing buﬀer (1× PBS and
                                                                                                                                                                       CO2 incubator for 3 days, and then a reagent was added (Cell-
                                                                                                  0.05% Tween 20). The beads were then re-suspended in elution
                                                                                                                                                                       titer Glo assay kit) to the cells for testing and a Multiplate reader
                                                                                                  buﬀer (1× PBS, 0.05% Tween 20, and a 0.5 mM non-biotinylated
                                                                                                                                                                       was used to record the chemiluminescence value. And Graph-
                                                                                                  aﬃnity ligand) and incubated at room temperature under
                                                                                                                                                                       Pad Prism 9 soware was used to calculate IC50 and plot the
                                                                                                  shaking for 30 minutes. The kinase concentration in the eluates
                                                                                                                                                                       eﬀect–dose curve of compounds. The assays were conducted at
                                                                                                  was measured by qPCR. Kds were calculated with a standard
                                                                                                                                                                       Pharmaron Inc. in a fee-for-service mode.
                                                                                                  dose–response curve. The curves were tted using a non-linear
                                                                                                  least squares t with the Levenberg–Marquardt algorithm.
                                                                                                                                                                       Code availability
                                                                                                  CDK20 kinase activity assay
                                                                                                                                                                       Two products were used in this study: PandaOmics and
                                                                                                  A radiometric protein kinase assay (33PanQinase® ActivityAssay,
                                                                                                                                                                       Chemistry42. These platforms are commercially available
                                                                                                  available as a service product from Reaction Biology Corp.) was
                                                                                                                                                                       online at https://www.pandaomics.com/ and https://
                                                                                                  used for measuring the kinase activity of the CDK20 kinases.
                                                                                                                                                                       www.chemistry42.com/ correspondingly. Several algorithms
                                                                                                  This assay was performed in 96-well FlashPlates™ from Perki-
                                                                                                                                                                       used on the platform are publicly available, including the
                                                                                                  nElmer (Boston, MA, USA) in a 50 ml reaction volume. The
                                                                                                                                                                       IPANDA algorithm used in PandaOmics (https://github.com/
                                                                                                  reaction cocktail was pipetted in four steps in the following
                                                                                                                                                                       insilicomedicine/ipanda), GENTRL model used as part of
                                                                                                  order: (a) 25 ml of assay buﬀer (standard buﬀer/[g-33P]-ATP); (b)
                                                                                                                                                                       Chemistry42 (https://github.com/insilicomedicine/GENTRL),
                                                                                                  10 ml of ATP solution (in H2O); (c) 5 ml of test compound (in 10%
                                                                                                                                                                       and VAE-TRIP used in Chemistry42 (https://github.com/
                                                                                                  DMSO); (d) 10 ml of enzyme/substrate mixture. The assay for
                                                                                                                                                                       insilicomedicine/TRIP). Demo of both platforms can be
                                                                                                  CDK20 kinase contained 70 mM HEPES-NaOH pH 7.5, 3 mM
                                                                                                                                                                       requested on the platforms under the “request demo” link.
                                                                                                  MgCl2, 3 mM MnCl2, 3 mM Na-orthovanadate, 1.2 mM DTT, 50
                                                                                                  mg ml−1 PEG20000, 1.0 mM ATP [g-33P],-ATP (approx. 7 × 105 cpm
                                                                                                  per well), and 200 ng/50 ml kinase protein, and the substrate was    Data availability
                                                                                                  4.0 mg/50 ml. The compounds were dissolved to 1 × 10−3 M in
                                                                                                  volumes of 100% DMSO. The 1 × 10−3 M stock solutions were            AlphaFold structures are available online at https://
                                                                                                  subjected to a serial, semi-logarithmic dilution using 100%          alphafold.ebi.ac.uk/. Gene series data are publicly available at
                                                                                                  DMSO as a solvent. The nal volume of the assay was 50 mL All        the GEO database (https://www.ncbi.nlm.nih.gov/geo/),
                                                                                                  compounds were tested at 10 nal assay concentrations in the         ArrayExpress (https://www.ebi.ac.uk/arrayexpress/), and the
                                                                                                  range from 1 × 10−5 M to 3 × 10−10 M. The nal DMSO                  Cancer Genome Atlas (TCGA, https://www.cancer.gov/about-
                                                                                                  concentration in the reaction cocktails was 1% in all cases. The     nci/organization/ccg/research/structural-genomics/tcga).


                                                                                                  © 2023 The Author(s). Published by the Royal Society of Chemistry                                   Chem. Sci., 2023, 14, 1443–1452 | 1449
                                                                                                                                                                                                                            View Article Online

                                                                                                  Chemical Science                                                                                                          Edge Article

                                                                                                                                                                         D. Silver, O. Vinyals, A. W. Senior, K. Kavukcuoglu, P. Kohli
                                                                                                  Author contributions
                                                                                                                                                                         and D. Hassabis, Proteins, 2021, 89, 1711–1721.
                                                                                                  F. R. led the project. X. D. conducted compound selection and        6 J. Jumper, R. Evans, A. Pritzel, T. Green, M. Figurnov,
                                                                                                  synthesis and draed the initial version of the manuscript. M.         O. Ronneberger, K. Tunyasuvunakool, R. Bates, A. Zidek,
                                                                                                  Z. performed compound generation and docking. M. K. per-               A. Potapenko, A. Bridgland, C. Meyer, S. A. A. Kohl,
                                                                                                  formed target identication. X. C. conducted biology and assay         A. J. Ballard, A. Cowie, B. Romera-Paredes, S. Nikolov,
                                                                                                  development and execution. W. Z. performed compound                    R. Jain, J. Adler, T. Back, S. Petersen, D. Reiman, E. Clancy,
                                                                                                  selection and synthesis. A. M. provided support to Chemistry42         M. Zielinski, M. Steinegger, M. Pacholska, T. Berghammer,
                                                                                                  for compound generation. A. A. developed Chemistry42 for               S. Bodenstein, D. Silver, O. Vinyals, A. W. Senior,




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  compound generation. V. A. generated compounds from                    K. Kavukcuoglu, P. Kohli and D. Hassabis, Nature, 2021,
                                                                                                  Chemistry42. Z. C. developed and executed assays. S. K. per-           596, 583–589.
                                                                                                  formed target selection and identication. X. L. and B. H. M. L.     7 R. Evans, M. O'Neill, A. Pritzel, N. Antropova, A. Senior,
                                                                                                  drew gures. Y. L. conducted compound docking. V. N., A. S.            T. Green, A. Žı́dek, R. Bates, S. Blackwell, J. Yim,
                                                                                                  and I. V. O. performed target selection and identication. J. W.       O. Ronneberger, S. Bodenstein, M. Zielinski, A. Bridgland,
                                                                                                  performed target identication and developed the assays. F. W.         A. Potapenko, A. Cowie, K. Tunyasuvunakool, R. Jain,
                                                                                                  P. drew gures. D. A. P. provided support to Chemistry42 for           E. Clancy, P. Kohli, J. Jumper and D. Hassabis, bioRxiv
                                                                                                  compound generation. C. S. wrote, reviewed and edited the              2022, preprint, DOI: 10.1101/2021.10.04.463034.
                                                                                                  manuscript. M. L. and A. A.-G. conceived the project. A. Z.          8 M. Akdel, D. E. V. Pires, E. P. Pardo, J. Jänes, A. O. Zalevsky,
                                                                                                  conceived and drove the project.                                       B. Mészáros, P. Bryant, L. L. Good, R. A. Laskowski,
                                                                                                                                                                         G. Pozzati, A. Shenoy, W. Zhu, P. Kundrotas, V. R. Serra,
                                                                                                  Conﬂicts of interest                                                   C. H. M. Rodrigues, A. S. Dunham, D. Burke, N. Borkakoti,
                                                                                                                                                                         S. Velankar, A. Frost, K. Lindorﬀ-Larsen, A. Valencia,
                                                                                                  Insilico Medicine is a company developing an AI-based end-to-          S. Ovchinnikov, J. Durairaj, D. B. Ascher, J. M. Thornton,
                                                                                                  end integrated pipeline for drug discovery and development             N. E. Davey, A. Stein, A. Elofsson, T. I. Croll and P. Beltrao,
                                                                                                  and engaged in aging and cancer research. Alán Aspuru-Guzik is        bioRxiv, 2021, preprint, DOI: 10.1101/2021.09.26.461876.




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                  co-founder and Chief Vision oﬃcer of Kebotix, an AI-powered          9 A. Perrakis and T. K. Sixma, EMBO Rep., 2021, 22, e54046.
                                                                                                  materials and molecular discovery company and co-founder            10 J. M. Thornton, R. A. Laskowski and N. Borkakoti, Nat. Med.,
                                                                                                  and Chief Scientic Oﬃcer of Zapata Computing, a quantum               2021, 27, 1666–1669.
                                                                                                  soware computing company. Alán Aspuru-Guzik is a scientic        11 M. Varadi, S. Anyango, M. Deshpande, S. Nair, C. Natassia,
                                                                                                  advisor to Insilico Medicine. Michael Levitt is an advisor to          G. Yordanova, D. Yuan, O. Stroe, G. Wood, A. Laydon,
                                                                                                  Insilico Medicine.                                                     A. Zidek, T. Green, K. Tunyasuvunakool, S. Petersen,
                                                                                                                                                                         J. Jumper, E. Clancy, R. Green, A. Vora, M. Lut,
                                                                                                  Acknowledgements                                                       M. Figurnov, A. Cowie, N. Hobbs, P. Kohli, G. Kleywegt,
                                                                                                                                                                         E. Birney, D. Hassabis and S. Velankar, Nucleic Acids Res.,
                                                                                                  Alán Aspuru-Guzik would like to thank the Canada 150                  2022, 50, D439–D444.
                                                                                                  Research Chairs Program for their generous support, as well as      12 Y. Zhang, P. Li, F. Pan, H. Liu, P. Hong, X. Liu and J. Zhang,
                                                                                                  Anders G. Frøseth.                                                     bioRxiv, 2021, preprint, DOI: 10.1101/2021.11.03.467194.
                                                                                                                                                                      13 EMBI-EBI, AlphaFold Protein Structure Database, 2022,
                                                                                                  References                                                             https://www.alphafold.ebi.ac.uk/.
                                                                                                                                                                      14 T. G. Flower and J. H. Hurley, Protein Sci., 2021, 30, 728–734.
                                                                                                   1 RDKit, RDKit: Open-Source Cheminformatics Soware, 2022,         15 M. F. Peter, P. Depping, N. Schneberger, E. Severi,
                                                                                                     https://rdkit.org/.                                                 K. Gatterdam, S. Tindall, A. Durand, V. Heinz,
                                                                                                   2 M. Batool, B. Ahmad and S. Choi, Int. J. Mol. Sci., 2019,           P.-A. Koenig, M. Geyer, C. Ziegler, G. H. Thomas and
                                                                                                     20(11), 2783.                                                       G. Hagelueken, bioRxiv, 2021, preprint, DOI: 10.1101/
                                                                                                   3 K. Nyiri, G. Koppany and B. G. Vertessy, Cancer Metastasis          2021.12.03.471092.
                                                                                                     Rev., 2020, 39, 1091–1105.                                       16 P. Kakade, H. Ojha, O. G. Raimi, A. Shaw, A. D. Waddell,
                                                                                                   4 J. J. Marineau, K. B. Hamman, S. Hu, S. Alnemy, J. Mihalich,        J. R. Ault, S. Burel, K. Brockmann, A. Kumar,
                                                                                                     A. Kabro, K. M. Whitmore, D. K. Winter, S. Roy, S. Ciblat,          M. S. Ahangar, E. M. Krysztonska, T. Macartney,
                                                                                                     N. Ke, A. Savinainen, A. Wilsily, G. Malojcic, R. Zahler,           R. Bayliss, J. C. Fitzgerald and M. M. K. Muqit, Open Biol.,
                                                                                                     D. Schmidt, M. J. Bradley, N. J. Waters and C. Chuaqui, J.          2022, 12, 210264.
                                                                                                     Med. Chem., 2022, 65, 1458–1480.                                 17 C. M. Lin, J. H. Yang, H. J. Lee, Y. P. Lin, L. P. Tsai, C. S. Hsu,
                                                                                                   5 J. Jumper, R. Evans, A. Pritzel, T. Green, M. Figurnov,             G. W. G. Luxton and C. F. Hu, Life, 2021, 11.
                                                                                                     O. Ronneberger, K. Tunyasuvunakool, R. Bates, A. Zidek,          18 N. Sen, I. Anishchenko, N. Bordin, I. Sillitoe, S. Velankar,
                                                                                                     A. Potapenko, A. Bridgland, C. Meyer, S. A. A. Kohl,                D. Baker and C. Orengo, Briengs Bioinf., 2022, 23(4),
                                                                                                     A. J. Ballard, A. Cowie, B. Romera-Paredes, S. Nikolov,             bbac187.
                                                                                                     R. Jain, J. Adler, T. Back, S. Petersen, D. Reiman, E. Clancy,   19 I. R. Humphreys, J. Pei, M. Baek, A. Krishnakumar,
                                                                                                     M. Zielinski, M. Steinegger, M. Pacholska, T. Berghammer,           I. Anishchenko, S. Ovchinnikov, J. Zhang, T. J. Ness,


                                                                                                  1450 | Chem. Sci., 2023, 14, 1443–1452                                 © 2023 The Author(s). Published by the Royal Society of Chemistry
                                                                                                                                                                                                                           View Article Online

                                                                                                  Edge Article                                                                                                      Chemical Science

                                                                                                     S. Banjade, S. R. Bagde, V. G. Stancheva, X. H. Li, K. Liu,      35 J. L. Chao, M. Korzinkin, A. Zhavoronkov, I. V. Ozerov,
                                                                                                     Z. Zheng, D. J. Barrero, U. Roy, J. Kuper, I. S. Fernandez,         M. T. Walker, K. Higgins, M. W. Lingen, E. Izumchenko
                                                                                                     B. Szakal, D. Branzei, J. Rizo, C. Kisker, E. C. Greene,            and P. A. Savage, Cell Rep. Med., 2021, 2, 100399.
                                                                                                     S. Biggins, S. Keeney, E. A. Miller, J. C. Fromme,               36 I. V. Ozerov, K. V. Lezhnina, E. Izumchenko, A. V. Artemov,
                                                                                                     T. L. Hendrickson, Q. Cong and D. Baker, Science, 2021,             S. Medintsev, Q. Vanhaelen, A. Aliper, J. Vijg, A. N. Osipov,
                                                                                                     374, eabm4805.                                                      I. Labat, M. D. West, A. Buzdin, C. R. Cantor, Y. Nikolsky,
                                                                                                  20 UniProt, UniProt Database, 2022, https://www.uniprot.org/.          N. Borisov, I. Irincheeva, E. Khokhlovich, D. Sidransky,
                                                                                                  21 Y. Zhou, Y. Zhang, X. Lian, F. Li, C. Wang, F. Zhu, Y. Qiu and      M. L. Camargo and A. Zhavoronkov, Nat. Commun., 2016,
                                                                                                     Y. Chen, Nucleic Acids Res., 2022, 50, D1398–D1407.                 7, 13427.




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                  22 J. M. Rodriguez, F. Pozo, D. Cerdan-Velez, T. Di Domenico,       37 M. T. Mok, J. Zhou, W. Tang, X. Zeng, A. W. Oliver, S. E. Ward
                                                                                                     J. Vazquez and M. L. Tress, Nucleic Acids Res., 2022, 50,           and A. S. Cheng, Pharmacol. Ther., 2018, 186, 138–151.
                                                                                                     D54–D59.                                                         38 M. Uhlen, L. Fagerberg, B. M. Hallstrom, C. Lindskog,
                                                                                                  23 M. Baek, F. DiMaio, I. Anishchenko, J. Dauparas,                    P. Oksvold, A. Mardinoglu, A. Sivertsson, C. Kampf,
                                                                                                     S. Ovchinnikov, G. R. Lee, J. Wang, Q. Cong, L. N. Kinch,           E. Sjostedt, A. Asplund, I. Olsson, K. Edlund, E. Lundberg,
                                                                                                     R. D. Schaeﬀer, C. Millan, H. Park, C. Adams,                       S. Navani, C. A. Szigyarto, J. Odeberg, D. Djureinovic,
                                                                                                     C. R. Glassman, A. DeGiovanni, J. H. Pereira,                       J. O. Takanen, S. Hober, T. Alm, P. H. Edqvist, H. Berling,
                                                                                                     A. V. Rodrigues, A. A. van Dijk, A. C. Ebrecht,                     H. Tegel, J. Mulder, J. Rockberg, P. Nilsson, J. M. Schwenk,
                                                                                                     D. J. Opperman, T. Sagmeister, C. Buhlheller, T. Pavkov-            M. Hamsten, K. von Feilitzen, M. Forsberg, L. Persson,
                                                                                                     Keller, M. K. Rathinaswamy, U. Dalwadi, C. K. Yip,                  F. Johansson, M. Zwahlen, G. von Heijne, J. Nielsen and
                                                                                                     J. E. Burke, K. C. Garcia, N. V. Grishin, P. D. Adams,              F. Ponten, Science, 2015, 347, 1260419.
                                                                                                     R. J. Read and D. Baker, Science, 2021, 373, 871–876.            39 X. An, S. S. Ng, D. Xie, Y. X. Zeng, J. Sze, J. Wang, Y. C. Chen,
                                                                                                  24 M. Jendrusch, J. O. Korbel and S. K. Sadiq, bioRxiv, 2021,          B. K. Chow, G. Lu, W. S. Poon, H. F. Kung, B. C. Wong and
                                                                                                     DOI: 10.1101/2021.10.11.463937.                                     M. C. Lin, Eur. J. Cancer, 2010, 46, 1752–1761.
                                                                                                  25 Science's 2021 Breakthrough of the Year: AI brings protein       40 H. Feng, A. S. Cheng, D. P. Tsang, M. S. Li, M. Y. Go,
                                                                                                     structures to all, https://www.science.org/content/article/         Y. S. Cheung, G. J. Zhao, S. S. Ng, M. C. Lin, J. Yu,




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                     breakthrough-2021, 2022.                                            P. B. Lai, K. F. To and J. J. Sung, J. Clin. Invest., 2011, 121,
                                                                                                  26 Nature, 2021, DOI: 10.1038/d41586-021-03734-6.                      3159–3175.
                                                                                                  27 Y. A. Ivanenkov, A. Zhebrak, D. Bezrukov, B. Zagribelnyy,        41 Q. Wang, J. Ma, Y. Lu, S. Zhang, J. Huang, J. Chen, J. X. Bei,
                                                                                                     V. Aladinskiy, D. Polykovskiy, E. Putin, P. Kamya, A. Aliper        K. Yang, G. Wu, K. Huang, J. Chen and S. Xu, Oncogene, 2017,
                                                                                                     and      A.    Zhavoronkov,       arXiv,   2021,     preprint,      36, 5321–5330.
                                                                                                     arXiv:2101.09050, DOI: 10.48550/arXiv.2101.09050.                42 G. Q. Wu, D. Xie, G. F. Yang, Y. J. Liao, S. J. Mai, H. X. Deng,
                                                                                                  28 H. Sung, J. Ferlay, R. L. Siegel, M. Laversanne,                    J. Sze, X. Y. Guan, Y. X. Zeng, M. C. Lin and H. F. Kung, Int. J.
                                                                                                     I. Soerjomataram, A. Jemal and F. Bray, Ca-Cancer J. Clin.,         Cancer, 2009, 125, 2631–2642.
                                                                                                     2021, 71, 209–249.                                               43 J. Zhou, M. Liu, H. Sun, Y. Feng, L. Xu, A. W. H. Chan,
                                                                                                  29 A. Jain, S. Chitturi, G. Peters and D. Yip, World J. Hepatol.,      J. H. Tong, J. Wong, C. C. N. Chong, P. B. S. Lai,
                                                                                                     2021, 13, 1132–1142.                                                H. K. Wang, S. W. Tsang, T. Goodwin, R. Liu, L. Huang,
                                                                                                  30 A. Zhavoronkov, F. Pun and B. Belli, Bioengineering, 2022,          Z. Chen, J. J. Sung, K. L. Chow, K. F. To and A. S. Cheng,
                                                                                                     https://go.nature.com/3QuoY8F.                                      Gut, 2018, 67, 931–944.
                                                                                                  31 R. Ravi, K. A. Noonan, V. Pham, R. Bedi, A. Zhavoronkov,         44 M. Caligiuri, F. Becker, K. Murthi, F. Kaplan, S. Dedier,
                                                                                                     I. V. Ozerov, E. Makarev, A. V. Artemov, P. T. Wysocki,             C. Kaufmann, A. Machl, G. Zybarth, J. Richard,
                                                                                                     R. Mehra, S. Nimmagadda, L. Marchionni, D. Sidransky,               N. Bockovich, A. Kluge and N. Kley, Chem. Biol., 2005, 12,
                                                                                                     I. M. Borrello, E. Izumchenko and A. Bedi, Nat. Commun.,            1103–1115.
                                                                                                     2018, 9(1), 741.                                                 45 Eurons, CDK20, https://www.discoverx.com/kinase-data-
                                                                                                  32 P. Mamoshina, M. Volosnikova, I. V. Ozerov, E. Putin,               sheets/cdk20, 2022.
                                                                                                     E. Skibina, F. Cortese and A. Zhavoronkov, Front. Genet.,        46 ChEMBL, Assay Report Card, https://www.ebi.ac.uk/chembl/
                                                                                                     2018, 9, 242.                                                       assay_report_card/CHEMBL4375310/, 2022.
                                                                                                  33 F. W. Pun, B. H. M. Liu, X. Long, H. W. Leung,                   47 D. Mueller, F. Totzke, T. Weber, C. Beisenherz-Huss,
                                                                                                     G. H. D. Leung, Q. T. Mewborne, J. Gao, A. Shneyderman,             D. Kraemer, C. Heidemann-Dinger, C. Ketterer, C. Eckert
                                                                                                     I. V. Ozerov, J. Wang, F. Ren, A. Aliper, E. Bischof,               and M. H. G. Kubbutat, Cancer Res., 2016, 76, 2821.
                                                                                                     E. Izumchenko, X. Guan, K. Zhang, B. Lu, J. D. Rothstein,        48 A. Zhavoronkov, Y. A. Ivanenkov, A. Aliper, M. S. Veselov,
                                                                                                     M. E. Cudkowicz and A. Zhavoronkov, Front. Aging                    V. A. Aladinskiy, A. V. Aladinskaya, V. A. Terentiev,
                                                                                                     Neurosci., 2022, 14, 914017.                                        D. A. Polykovskiy, M. D. Kuznetsov, A. Asadulaev,
                                                                                                  34 F. W. Pun, G. H. D. Leung, H. W. Leung, B. H. M. Liu,               Y. Volkov, A. Zholus, R. R. Shayakhmetov, A. Zhebrak,
                                                                                                     X. Long, I. V. Ozerov, J. Wang, F. Ren, A. Aliper,                  L. I. Minaeva, B. A. Zagribelnyy, L. H. Lee, R. Soll,
                                                                                                     E. Izumchenko, A. Moskalev, J. P. de Magalhaes and                  D. Madge, L. Xing, T. Guo and A. Aspuru-Guzik, Nat.
                                                                                                     A. Zhavoronkov, Aging, 2022, 14, 2475–2506.                         Biotechnol., 2019, 37, 1038–1040.



                                                                                                  © 2023 The Author(s). Published by the Royal Society of Chemistry                                  Chem. Sci., 2023, 14, 1443–1452 | 1451
                                                                                                                                                                                                                          View Article Online

                                                                                                  Chemical Science                                                                                                        Edge Article

                                                                                                  49 Q. Vanhaelen, Y. C. Lin and A. Zhavoronkov, ACS Med. Chem.       60 J. Carrillo-Reixach, L. Torrens, M. Simon-Coma, L. Royo,
                                                                                                     Lett., 2020, 11, 1496–1505.                                         M. Domingo-Sabat, J. Abril-Fornaguera, N. Akers, M. Sala,
                                                                                                  50 A. Kadurin, S. Nikolenko, K. Khrabrov, A. Aliper and                S. Ragull, M. Arnal, N. Villalmanzo, S. Cairo, A. Villanueva,
                                                                                                     A. Zhavoronkov, Mol. Pharm., 2017, 14, 3098–3104.                   R. Kappler, M. Garrido, L. Guerra, C. Sabado, G. Guillen,
                                                                                                  51 D. Polykovskiy, A. Zhebrak, D. Vetrov, Y. Ivanenkov,                M. Mallo, D. Pineyro, M. Vazquez-Vitali, O. Kuchuk,
                                                                                                     V. Aladinskiy, P. Mamoshina, M. Bozdaganyan, A. Aliper,             M. E. Mateos, G. Ramirez, M. L. Santamaria, Y. Mozo,
                                                                                                     A. Zhavoronkov and A. Kadurin, Mol. Pharm., 2018, 15,               A. Soriano, M. Grotzer, S. Branchereau, N. G. de Andoin,
                                                                                                     4398–4405.                                                          B. Lopez-Ibor, R. Lopez-Almaraz, J. A. Salinas, B. Torres,
                                                                                                  52 D. Polykovskiy, A. Zhebrak, B. Sanchez-Lengeling,                   F. Hernandez, J. J. Uriz, M. Fabre, J. Blanco, C. Paris,




Open Access Article. Published on 10 January 2023. Downloaded on 3/16/2026 3:07:09 AM.
                                                                                                     S. Golovanov, O. Tatanov, S. Belyaev, R. Kurbanov,                  V. Bajciova, G. Laureys, H. Masnou, A. Clos, C. Belendez,
                                                                                                     A. Artamonov, V. Aladinskiy, M. Veselov, A. Kadurin,                C. Guettier, L. Sumoy, R. Planas, M. Jorda, L. Nonell,
                                                                                                     S. Johansson, H. Chen, S. Nikolenko, A. Aspuru-Guzik and            P. Czauderna, B. Morland, D. Sia, B. Losic, M. A. Buendia,
                                                                                                     A. Zhavoronkov, Front. Pharmacol., 2020, 11, 565644.                M. R. Sarrias, J. M. Llovet and C. Armengol, J. Hepatol.,
                                                                                                  53 E. Putin, A. Asadulaev, Q. Vanhaelen, Y. Ivanenkov,                 2020, 73, 328–341.
                                                                                                     A. V. Aladinskaya, A. Aliper and A. Zhavoronkov, Mol.            61 K. B. Hooks, J. Audoux, H. Fazli, S. Lesjean, T. Ernault,
                                                                                                     Pharm., 2018, 15, 4386–4397.                                        N. Dugot-Senant, T. Leste-Lasserre, M. Hagedorn,
                                                                                                  54 E. Putin, A. Asadulaev, Y. Ivanenkov, V. Aladinskiy,                B. Rousseau, C. Danet, S. Branchereau, L. Brugieres,
                                                                                                     B.      Sanchez-Lengeling,       A.     Aspuru-Guzik       and      S. Taque, C. Guettier, M. Fabre, A. Rullier, M. A. Buendia,
                                                                                                     A. Zhavoronkov, J. Chem. Inf. Model., 2018, 58, 1194–1204.          T. Commes, C. F. Grosset and A. A. Raymond, Hepatology,
                                                                                                  55 M. Kuznetsov and D. Polykovskiy, Proceedings of the AAAI            2018, 68, 89–102.
                                                                                                     Conference on Articial Intelligence, 2021, vol. 35, pp. 8226–   62 G. Liu, G. Hou, L. Li, Y. Li, W. Zhou and L. Liu, Oncotarget,
                                                                                                     8234.                                                               2016, 7, 32607–32616.
                                                                                                  56 Y. A. Cho, S. Choi, S. Park, C. K. Park and S. Y. Ha, Cancer     63 Y. H. Wang, T. Y. Cheng, T. Y. Chen, K. M. Chang,
                                                                                                     Genomics Proteomics, 2020, 17, 747–755.                             V. P. Chuang and K. J. Kao, BMC Cancer, 2014, 14, 815.
                                                                                                  57 G. Diaz, R. E. Engle, A. Tice, M. Melis, S. Montenegro,          64 B. Losic, A. J. Craig, C. Villacorta-Martin, S. N. Martins-Filho,




            This article is licensed under a Creative Commons Attribution 3.0 Unported Licence.
                                                                                                     J. Rodriguez-Canales, J. Hanson, M. R. Emmert-Buck,                 N. Akers, X. Chen, M. E. Ahsen, J. von Felden, I. Labgaa,
                                                                                                     K. W. Bock, I. N. Moore, F. Zamboni, S. Govindarajan,               D. D'Avola, K. Allette, S. A. Lira, G. C. Furtado, T. Garcia-
                                                                                                     D. E. Kleiner and P. Farci, Mol. Cancer Res., 2018, 16, 1406–       Lezana, P. Restrepo, A. Stueck, S. C. Ward, M. I. Fiel,
                                                                                                     1419.                                                               S. P. Hiotis, G. Gunasekaran, D. Sia, E. E. Schadt, R. Sebra,
                                                                                                  58 N. Chiyonobu, S. Shimada, Y. Akiyama, K. Mogushi, M. Itoh,          M. Schwartz, J. M. Llovet, S. Thung, G. Stolovitzky and
                                                                                                     K. Akahoshi, S. Matsumura, K. Ogawa, H. Ono, Y. Mitsunori,          A. Villanueva, Nat. Commun., 2020, 11, 291.
                                                                                                     D. Ban, A. Kudo, S. Arii, T. Suganami, S. Yamaoka, Y. Ogawa,     65 B. J. Erickson, S. Kirk, Y. Lee, O. Bathe, M. Kearns, C. Gerdes,
                                                                                                     M. Tanabe and S. Tanaka, Am. J. Pathol., 2018, 188, 1213–           K. Rieger-Christ and J. Lemmerman, The Cancer Imaging
                                                                                                     1224.                                                               Archive, 2016, DOI: 10.7937/K9/TCIA.2016.IMMQW8UQ.
                                                                                                  59 H. W. Wang, T. H. Hsieh, S. Y. Huang, G. Y. Chau, C. Y. Tung,
                                                                                                     C. W. Su and J. C. Wu, BMC Genomics, 2013, 14, 736.




                                                                                                  1452 | Chem. Sci., 2023, 14, 1443–1452                                © 2023 The Author(s). Published by the Royal Society of Chemistry
