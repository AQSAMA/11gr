                                                                                                                Chemical
                                                                                                                Science




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                                                                                                                                View Article Online
                                                                                                                      EDGE ARTICLE                                                                                                              View Journal | View Issue




                                                                                                                                                             MoleculeNet: a benchmark for molecular machine
                                                                                                                Cite this: Chem. Sci., 2018, 9, 513
                                                                                                                                                             learning†
                                                                                                                                                             Zhenqin Wu, ‡a Bharath Ramsundar,‡b Evan N. Feinberg,§c Joseph Gomes,                                          §a
                                                                                                                                                             Caleb Geniesse,c Aneesh S. Pappu,b Karl Leswingd and Vijay Pande*a

                                                                                                                                                             Molecular machine learning has been maturing rapidly over the last few years. Improved methods and the
                                                                                                                                                             presence of larger datasets have enabled machine learning algorithms to make increasingly accurate
                                                                                                                                                             predictions about molecular properties. However, algorithmic progress has been limited due to the lack
                                                                                                                                                             of a standard benchmark to compare the eﬃcacy of proposed methods; most new algorithms are
                                                                                                                                                             benchmarked on diﬀerent datasets making it challenging to gauge the quality of proposed methods. This
                                                                                                                                                             work introduces MoleculeNet, a large scale benchmark for molecular machine learning. MoleculeNet
                                                                                                                                                             curates multiple public datasets, establishes metrics for evaluation, and oﬀers high quality open-source
                                                                                                                                                             implementations of multiple previously proposed molecular featurization and learning algorithms
                                                                                                                                                             (released as part of the DeepChem open source library). MoleculeNet benchmarks demonstrate that




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                                                             learnable representations are powerful tools for molecular machine learning and broadly oﬀer the best
                                                                                                                Received 15th June 2017
                                                                                                                Accepted 30th October 2017
                                                                                                                                                             performance. However, this result comes with caveats. Learnable representations still struggle to deal
                                                                                                                                                             with complex tasks under data scarcity and highly imbalanced classiﬁcation. For quantum mechanical
                                                                                                                DOI: 10.1039/c7sc02664a
                                                                                                                                                             and biophysical datasets, the use of physics-aware featurizations can be more important than choice of
                                                                                                                rsc.li/chemical-science                      particular learning algorithm.


                                                                                                                                                                                                         has been limited by the lack of a standard evaluation platform
                                                                                                                1         Introduction                                                                   for proposed machine learning algorithms. Algorithmic papers
                                                                                                                Overlap between chemistry and statistical learning has had                               oen benchmark proposed methods on disjoint dataset
                                                                                                                a long history. The eld of cheminformatics has been utilizing                           collections, making it a challenge to gauge whether a proposed
                                                                                                                machine learning methods in chemical modeling (e.g. quanti-                              technique does in fact improve performance.
                                                                                                                tative structure activity relationships, QSAR) for decades.1–6 In                           Data for molecule-based machine learning tasks are highly
                                                                                                                the recent 10 years, with the advent of sophisticated deep                               heterogeneous and expensive to gather. Obtaining precise and
                                                                                                                learning methods,7,8 machine learning has gathered increasing                            accurate results for chemical properties typically requires
                                                                                                                amounts of attention from the scientic community. Data-                                 specialized instruments as well as expert supervision (contrast
                                                                                                                driven analysis has become a routine step in many chemical                               with computer speech and vision, where lightly trained workers
                                                                                                                and biological applications, including virtual screening,9–12                            can annotate data suitable for machine learning systems). As
                                                                                                                chemical property prediction,13–16 and quantum chemistry                                 a result, molecular datasets are usually much smaller than those
                                                                                                                calculations.17–20                                                                       available for other machine learning tasks. Furthermore, the
                                                                                                                    In many such applications, machine learning has shown                                breadth of chemical research means our interests with respect to
                                                                                                                strong potential to compete with or even outperform conven-                              a molecule may range from quantum characteristics to measured
                                                                                                                tional ab initio computations.16,18 It follows that introduction of                      impacts on the human body. Molecular machine learning
                                                                                                                novel machine learning methods has the potential to reshape                              methods have to be capable of learning to predict this very broad
                                                                                                                research on properties of molecules. However, this potential                             range of properties. Complicating this challenge, input molecules
                                                                                                                                                                                                         can have arbitrary size and components, highly variable
                                                                                                                a
                                                                                                                                                                                                         connectivity and many three dimensional conformers (three
                                                                                                                 Department of Chemistry, Stanford University, Stanford, CA 94305, USA. E-mail:
                                                                                                                pande@stanford.edu
                                                                                                                                                                                                         dimensional molecular shapes). To transform molecules into
                                                                                                                b
                                                                                                                    Department of Computer Science, Stanford University, Stanford, CA 94305, USA         a form suitable for conventional machine learning algorithms
                                                                                                                c
                                                                                                                    Program in Biophysics, Stanford School of Medicine, Stanford, CA 94305, USA          (that usually accept xed length input), we have to extract useful
                                                                                                                d
                                                                                                                    Schrodinger Inc., USA                                                                and related information from a molecule into a xed dimen-
                                                                                                                † Electronic supplementary           information    (ESI)   available.   See      DOI:   sional representation (a process called featurization).21–23
                                                                                                                10.1039/c7sc02664a                                                                          To put it simply, building machine learning models on
                                                                                                                ‡ Joint rst authorship.                                                                 molecules requires overcoming several key issues: limited
                                                                                                                § Joint second authorship.



                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                                       Chem. Sci., 2018, 9, 513–530 | 513
                                                                                                                                                                                                                                          View Article Online

                                                                                                                Chemical Science                                                                                                             Edge Article


                                                                                                                amounts of data, wide ranges of outputs to predict, large          2 Related work
                                                                                                                heterogeneity in input molecular structures and appropriate
                                                                                                                learning algorithms. Therefore, this work aims to facilitate the   MoleculeNet draws upon a broader movement within the
                                                                                                                development of molecular machine learning methods by               chemical community to gather large sources of curated data.




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                curating a number of dataset collections, creating a suite of      PubChem34 and PubChem BioAssasy35 gather together thou-
                                                                                                                soware that implements many known featurizations of mole-         sands of bioassay results, along with millions of unique
                                                                                                                cules, and providing high quality implementations of many          molecules tested within these assays. The ChEMBL database
                                                                                                                previously proposed algorithms. Following the footsteps of         oﬀers a similar service, with millions of bioactivity outcomes
                                                                                                                WordNet24 and ImageNet,25 we call our suite MoleculeNet,           across thousands of protein targets. Both PubChem and
                                                                                                                a benchmark collection for molecular machine learning.             ChEMBL are human researcher oriented, with web portals that
                                                                                                                    In machine learning, a benchmark serves as more than           facilitate browsing of the available targets and compounds.
                                                                                                                a simple collection of data and methods. The introduction of       ChemSpider is a repository of nearly 60 million chemical
                                                                                                                the ImageNet benchmark in 2009 has triggered a series of           structures, with web based search capabilities for users. The
                                                                                                                breakthroughs in computer vision, and in particular has facil-     Crystallography Open Database36 and Cambridge Structural
                                                                                                                itated the rapid development of deep convolutional networks.       Database37 oﬀer large repositories of organic and inorganic
                                                                                                                The ILSVRC, an annual contest held by the ImageNet team,26         compounds. The protein data bank38 oﬀers a repository of
                                                                                                                draws considerable attention from the community, and greatly       experimentally resolved three dimensional protein structures.
                                                                                                                stimulates collaborations and competitions across the eld.        This listing is by no means comprehensive; the methods
                                                                                                                The contest has given rise to a series of prominent machine        section will discuss a number of smaller data sources in
                                                                                                                learning models such as AlexNet,27 GoogLeNet,28 ResNet29 which     greater detail.
                                                                                                                have had broad impact on the academic and industrial                   These past eﬀorts have been critical in enabling the growth
                                                                                                                computer science communities. We hope that MoleculeNet will        of computational chemistry. However, these previous databases
                                                                                                                trigger similar breakthroughs by serving as a platform for the     are not machine-learning focused. In particular, these collec-




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                wider community to develop and improve models for learning         tions don't dene metrics which measure the eﬀectiveness of
                                                                                                                molecular properties.                                              algorithmic methods in understanding the data contained.
                                                                                                                    In particular, MoleculeNet contains data on the properties     Furthermore, there is no prescribed separation of the data into
                                                                                                                of over 700 000 compounds. All datasets have been curated          training/validation/test sets (critical for machine learning
                                                                                                                and integrated into the open source DeepChem package.30            development). Without specied metrics or splits, the choice is
                                                                                                                Users of DeepChem can easily load all MoleculeNet bench-           le to individual researchers, and there are indeed many
                                                                                                                mark data through provided library calls. MoleculeNet also         chemical machine learning papers which use subsets of these
                                                                                                                contributes high quality implementations of well known (bio)       data stores for machine learning evaluation. Unfortunately, the
                                                                                                                chemical featurization methods. To facilitate comparison and       choice of metric and subset varies widely between groups, so
                                                                                                                development of new methods, we also provide high quality           two methods papers using PubChem data may be entirely
                                                                                                                implementations of several previously proposed machine             incomparable. MoleculeNet aims to bridge this gap by
                                                                                                                learning methods. Our implementations are integrated with          providing benchmark results for a reasonable range of metrics,
                                                                                                                DeepChem, and depend on Scikit-Learn31 and Tensorow32             splits, and subsets of these (and other) data collections.
                                                                                                                underneath the hood. Finally, evaluation of machine learning           It's important to note that there have been some eﬀorts to
                                                                                                                algorithms requires dened methods to split datasets into          create benchmarking datasets for machine learning in chem-
                                                                                                                training/validation/test collections. Random splitting,            istry. The Quantum Machine group39 and previous work on
                                                                                                                common in machine learning, is oen not correct for chem-          multitask learning10 both introduce benchmarking collections
                                                                                                                ical data.33 MoleculeNet contributes a library of splitting        which have been used in multiple papers. MoleculeNet incor-
                                                                                                                mechanisms to DeepChem and evaluates all algorithms with           porates data from both these eﬀorts and signicantly expands
                                                                                                                multiple choices of data split. MoleculeNet provide a series of    upon them.
                                                                                                                benchmark results of implemented machine learning algo-
                                                                                                                rithms using various featurizations and splits upon our data-      3 Methods
                                                                                                                set collections. These results are provided within this paper,
                                                                                                                and will be maintained online in an ongoing fashion as part of     MoleculeNet is based on the open source package DeepChem.30
                                                                                                                DeepChem.                                                          Fig. 1 shows an annotated DeepChem benchmark script. Note
                                                                                                                    The related work section will review prior work in the         how diﬀerent choices for data splitting, featurization, and
                                                                                                                chemistry community on gathering curated datasets and              model are available. DeepChem also directly provides molnet
                                                                                                                discuss how MoleculeNet diﬀers from these previous eﬀorts.         sub-module to support benchmarking. The single line below
                                                                                                                The methods section reviews the dataset collections, metrics,      runs benchmarking on the specied dataset, model and fea-
                                                                                                                featurization methods, and machine learning models included        turizer. User dened models capable of handling DeepChem
                                                                                                                as part of MoleculeNet. The results section will analyze the       datasets are also supported.
                                                                                                                benchmarking results to draw conclusions about the algo-
                                                                                                                rithms and datasets considered.                                       deepchem.molnet.run_benchmark (datasets, model, split,
                                                                                                                                                                                                           featurizer)


                                                                                                                514 | Chem. Sci., 2018, 9, 513–530                                                    This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                              View Article Online

                                                                                                                Edge Article                                                                                                               Chemical Science




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.




                                                                                                                Fig. 1    Example code for benchmark evaluation with DeepChem, multiple methods are provided for data splitting, featurization and learning.



                                                                                                                   In this section, we will further elaborate the benchmarking             1 for classication tasks, or oating point numbers for regres-
                                                                                                                system, introducing available datasets as well as implemented              sion tasks. At the time of writing, MoleculeNet contains 17
                                                                                                                splitting, metrics, featurization, and learning methods.                   datasets prepared and benchmarked, but we anticipate adding
                                                                                                                                                                                           further datasets in an on-going fashion. We also highly welcome




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                                                                                           contributions from other public data collections. For more
                                                                                                                3.1      Datasets
                                                                                                                                                                                           detailed dataset structure requirements and instructions on
                                                                                                                MoleculeNet is built upon multiple public databases. The full              curating datasets, please refer to the tutorial notebook in the
                                                                                                                collection currently includes over 700 000 compounds tested on             example folder of DeepChem github repository.
                                                                                                                a range of diﬀerent properties. These properties can be sub-                  Table 1 lists details of datasets in the collection, including
                                                                                                                divided into four categories: quantum mechanics, physical                  tasks, compounds and their features, recommended splits and
                                                                                                                chemistry, biophysics and physiology. As illustrated in Fig. 2,            metrics. Contents of each dataset will be elaborated in this
                                                                                                                separate datasets in the MoleculeNet collection cover various              subsection, function calls to access the datasets can be found in
                                                                                                                levels of molecular properties, ranging from molecular-level               the ESI.†
                                                                                                                properties to macroscopic inuences on human body. For                        3.1.1 QM7/QM7b. The QM7/QM7b datasets are subsets of
                                                                                                                each dataset, we propose a metric and a splitting pattern                  the GDB-13 database,41 a database of nearly 1 billion stable and
                                                                                                                (introduced in the following texts) that best t the properties of         synthetically accessible organic molecules, containing up to
                                                                                                                the dataset. Performances on the recommended metric and                    seven “heavy” atoms (C, N, O, S). The 3D Cartesian coordinates
                                                                                                                split are reported in the results section.                                 of the most stable conformation and electronic properties
                                                                                                                   In most datasets, SMILES strings40 are used to represent                (atomization energy, HOMO/LUMO eigenvalues, etc.) of each
                                                                                                                input molecules, 3D coordinates are also included in part of the           molecule were determined using ab initio density functional
                                                                                                                collection as molecular features, which enables diﬀerent                   theory (PBE0/tier2 basis set).17,18 Learning methods
                                                                                                                methods to be applied. Properties, or output labels, are either 0/




                                                                                                                Fig. 2    Tasks in diﬀerent datasets focus on diﬀerent levels of properties of molecules.



                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                        Chem. Sci., 2018, 9, 513–530 | 515
                                                                                                                                                                                                                                                 View Article Online

                                                                                                                Chemical Science                                                                                                                    Edge Article


                                                                                                                Table 1    Dataset details: number of compounds and tasks, recommended splits and metrics

                                                                                                                Category                  Dataset         Data type                  Tasks                       Compounds         Rec – split       Rec – metric

                                                                                                                Quantum mechanics         QM7             SMILES, 3D coordinates       1     Regression             7165           Stratied         MAE




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                          QM7b            3D coordinates              14     Regression             7211           Random            MAE
                                                                                                                                          QM8             SMILES, 3D coordinates      12     Regression           21 786           Random            MAE
                                                                                                                                          QM9             SMILES, 3D coordinates      12     Regression          133 885           Random            MAE
                                                                                                                Physical chemistry        ESOL            SMILES                       1     Regression             1128           Random            RMSE
                                                                                                                                          FreeSolv        SMILES                       1     Regression              643           Random            RMSE
                                                                                                                                          Lipophilicity   SMILES                       1     Regression             4200           Random            RMSE
                                                                                                                Biophysics                PCBA            SMILES                     128     Classication       439 863           Random            PRC-AUC
                                                                                                                                          MUV             SMILES                      17     Classication        93 127           Random            PRC-AUC
                                                                                                                                          HIV             SMILES                       1     Classication        41 913           Scaﬀold           ROC-AUC
                                                                                                                                          PDBbind         SMILES, 3D coordinates       1     Regression           11 908           Time              RMSE
                                                                                                                                          BACE            SMILES                       1     Classication          1522           Scaﬀold           ROC-AUC
                                                                                                                Physiology                BBBP            SMILES                       1     Classication          2053           Scaﬀold           ROC-AUC
                                                                                                                                          Tox21           SMILES                      12     Classication          8014           Random            ROC-AUC
                                                                                                                                          ToxCast         SMILES                     617     Classication          8615           Random            ROC-AUC
                                                                                                                                          SIDER           SMILES                      27     Classication          1427           Random            ROC-AUC
                                                                                                                                          ClinTox         SMILES                       2     Classication          1491           Random            ROC-AUC



                                                                                                                benchmarked on QM7/QM7b are responsible for predicting                calculations using molecular dynamics simulations. We include
                                                                                                                these electronic properties given stable conformational coor-         the experimental values in the benchmark collection, and use
                                                                                                                dinates. For the purpose of more stable performances as well as       calculated values for comparison.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                better comparison, we recommend stratied splitting (intro-               3.1.6 Lipophilicity. Lipophilicity is an important feature of
                                                                                                                duced in the next subsection) for QM7.                                drug molecules that aﬀects both membrane permeability and
                                                                                                                   3.1.2 QM8. The QM8 dataset comes from a recent study on            solubility. This dataset, curated from ChEMBL database,45
                                                                                                                modeling quantum mechanical calculations of electronic                provides experimental results of octanol/water distribution
                                                                                                                spectra and excited state energy of small molecules.42 Multiple       coeﬃcient (log D at pH 7.4) of 4200 compounds.
                                                                                                                methods, including time-dependent density functional theories             3.1.7 PCBA. PubChem BioAssay (PCBA) is a database con-
                                                                                                                (TDDFT) and second-order approximate coupled-cluster (CC2),           sisting of biological activities of small molecules generated by
                                                                                                                are applied to a collection of molecules that include up to eight     high-throughput screening.35 We use a subset of PCBA, con-
                                                                                                                heavy atoms (also a subset of the GDB-17 database43). In total,       taining 128 bioassays measured over 400 thousand compounds,
                                                                                                                four excited state properties are calculated by three diﬀerent        used by previous work to benchmark machine learning
                                                                                                                methods on 22 thousand samples.                                       methods.10
                                                                                                                   3.1.3 QM9. QM9 is a comprehensive dataset that provides                3.1.8 MUV. The Maximum Unbiased Validation (MUV)
                                                                                                                geometric, energetic, electronic and thermodynamic properties         group is another benchmark dataset selected from PubChem
                                                                                                                for a subset of GDB-17 database,43 comprising 134 thousand            BioAssay by applying a rened nearest neighbor analysis.46 The
                                                                                                                stable organic molecules with up to nine heavy atoms.44 All           MUV dataset contains 17 challenging tasks for around 90
                                                                                                                molecules are modeled using density functional theory (B3LYP/         thousand compounds and is specically designed for validation
                                                                                                                6-31G(2df,p) based DFT). In our benchmark, geometric prop-            of virtual screening techniques.
                                                                                                                erties (atomic coordinates) are integrated into features, which           3.1.9 HIV. The HIV dataset was introduced by the Drug
                                                                                                                are then applied to predict other properties.                         Therapeutics Program (DTP) AIDS Antiviral Screen, which
                                                                                                                   The datasets introduced above (QM7, QM7b, QM8, QM9)                tested the ability to inhibit HIV replication for over 40 000
                                                                                                                were curated as part of the Quantum-Machine eﬀort,39 which            compounds.47 Screening results were evaluated and placed into
                                                                                                                has processed a number of datasets to measure the eﬃcacy of           three categories: conrmed inactive (CI), conrmed active (CA)
                                                                                                                machine-learning methods for quantum chemistry.                       and conrmed moderately active (CM). We further combine the
                                                                                                                   3.1.4 ESOL. ESOL is a small dataset consisting of water            latter two labels, making it a classication task between inactive
                                                                                                                solubility data for 1128 compounds.13 The dataset has been            (CI) and active (CA and CM). As we are more interested in
                                                                                                                used to train models that estimate solubility directly from           discover new categories of HIV inhibitors, scaﬀold splitting
                                                                                                                chemical structures (as encoded in SMILES strings).22 Note that       (introduced in the next subsection) is recommended for this
                                                                                                                these structures don't include 3D coordinates, since solubility is    dataset.
                                                                                                                a property of a molecule and not of its particular conformers.            3.1.10 PDBbind. PDBbind is a comprehensive database of
                                                                                                                   3.1.5 FreeSolv. The Free Solvation Database (FreeSolv)             experimentally measured binding aﬃnities for bio-molecular
                                                                                                                provides experimental and calculated hydration free energy of         complexes.48,49 Unlike other ligand-based biological activity
                                                                                                                small molecules in water.16 A subset of the compounds in the          datasets, in which only the structures of ligands are provided,
                                                                                                                dataset are also used in the SAMPL blind prediction challenge.15      PDBbind provides detailed 3D Cartesian coordinates of both
                                                                                                                The calculated values are derived from alchemical free energy         ligands and their target proteins derived from experimental



                                                                                                                516 | Chem. Sci., 2018, 9, 513–530                                                          This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                          View Article Online

                                                                                                                Edge Article                                                                                                           Chemical Science


                                                                                                                (e.g., X-ray crystallography) measurements. The availability of      3.2   Dataset splitting
                                                                                                                coordinates of the protein–ligand complexes permits
                                                                                                                                                                                     Typical machine learning methods require datasets to be split
                                                                                                                structure-based featurization that is aware of the protein–
                                                                                                                                                                                     into training/validation/test subsets (or alternatively into K-
                                                                                                                ligand binding geometry. We use the “rened” and “core”
                                                                                                                                                                                     folds) for benchmarking. All MoleculeNet datasets are split into




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                subsets of the database,50 more carefully processed for data
                                                                                                                                                                                     training, validation and test, following a 80/10/10 ratio.
                                                                                                                artifacts, as additional benchmarking targets. Samples in
                                                                                                                                                                                     Training sets were used to train models, while validation sets
                                                                                                                PDBbind dataset are collected over a relatively long period of
                                                                                                                                                                                     were used for tuning hyperparameters, and test sets were used
                                                                                                                time (since 1982), hence a time splitting pattern (introduced        for evaluation of models.
                                                                                                                in the next subsection) is recommended to mimic actual                  As mentioned previously, random splitting of molecular data
                                                                                                                development in the eld.
                                                                                                                                                                                     isn't always best for evaluating machine learning methods.
                                                                                                                    3.1.11 BACE. The BACE dataset provides quantitative (IC50)
                                                                                                                                                                                     Consequently, MoleculeNet implements multiple diﬀerent
                                                                                                                and qualitative (binary label) binding results for a set of
                                                                                                                                                                                     splittings for each dataset (Fig. 3). Random splitting randomly
                                                                                                                inhibitors of human b-secretase 1 (BACE-1).51 All data are
                                                                                                                                                                                     splits samples into the training/validation/test subsets. Scaﬀold
                                                                                                                experimental values reported in scientic literature over the
                                                                                                                                                                                     splitting splits the samples based on their two-dimensional
                                                                                                                past decade, some with detailed crystal structures available. We
                                                                                                                                                                                     structural frameworks,62 as implemented in RDKit.63 Since
                                                                                                                merged a collection of 1522 compounds with their 2D structures       scaﬀold splitting attempts to separate structurally diﬀerent
                                                                                                                and binary labels in MoleculeNet, built as a classication task.     molecules into diﬀerent subsets, it oﬀers a greater challenge for
                                                                                                                Similarly, regarding a single protein target, scaﬀold splitting
                                                                                                                                                                                     learning algorithms than the random split.
                                                                                                                will be more practically useful.
                                                                                                                                                                                        In addition, a stratied random sampling method is imple-
                                                                                                                    3.1.12 BBBP. The Blood–brain barrier penetration (BBBP)
                                                                                                                                                                                     mented on the QM7 dataset to reproduce the results from the
                                                                                                                dataset comes from a recent study52 on the modeling and
                                                                                                                                                                                     original work.18 This method sorts datapoints in order of
                                                                                                                prediction of the barrier permeability. As a membrane sepa-
                                                                                                                                                                                     increasing label value (note this is only dened for real-valued
                                                                                                                rating circulating blood and brain extracellular uid, the blood–
                                                                                                                                                                                     output). This sorted list is then split into training/validation/




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                brain barrier blocks most drugs, hormones and neurotrans-            test by ensuring that each set contains the full range of
                                                                                                                mitters. Thus penetration of the barrier forms a long-standing       provided labels. Time splitting is also adopted for dataset that
                                                                                                                issue in development of drugs targeting central nervous
                                                                                                                                                                                     includes time information (PDBbind). Under this splitting
                                                                                                                system. This dataset includes binary labels for over 2000
                                                                                                                                                                                     method, model will be trained on older data and tested on
                                                                                                                compounds on their permeability properties. Scaﬀold splitting
                                                                                                                                                                                     newer data, mimicking real world development condition.
                                                                                                                is also recommended for this well-dened target.
                                                                                                                                                                                        MoleculeNet contributes the code for these splitting
                                                                                                                    3.1.13 Tox21. The “Toxicology in the 21st Century”
                                                                                                                                                                                     methods into DeepChem. Users of the library can use these
                                                                                                                (Tox21) initiative created a public database measuring
                                                                                                                                                                                     splits on new datasets with short library calls.
                                                                                                                toxicity of compounds, which has been used in the 2014
                                                                                                                Tox21 Data Challenge.53 This dataset contains qualitative
                                                                                                                toxicity measurements for 8014 compounds on 12 diﬀerent              3.3   Metrics
                                                                                                                targets, including nuclear receptors and stress response             MoleculeNet contains both regression datasets (QM7, QM7b,
                                                                                                                pathways.                                                            QM8, QM9, ESOL, FreeSolv, lipophilicity and PDBbind) and
                                                                                                                    3.1.14 ToxCast. ToxCast is another data collection (from         classication datasets (PCBA, MUV, HIV, BACE, BBBP, Tox21,
                                                                                                                the same initiative as Tox21) providing toxicology data for          ToxCast and SIDER). Consequently, diﬀerent performance
                                                                                                                a large library of compounds based on in vitro high-throughput       metrics need to be measured for each. Following suggestions
                                                                                                                screening.54 The processed collection in MoleculeNet includes        from the community,64 regression datasets are evaluated by mean
                                                                                                                qualitative results of over 600 experiments on 8615 compounds.       absolute error (MAE) and root-mean-square error (RMSE), clas-
                                                                                                                    3.1.15 SIDER. The Side Eﬀect Resource (SIDER) is a data-         sication datasets are evaluated by area under curve (AUC) of the
                                                                                                                base of marketed drugs and adverse drug reactions (ADR).55 The       receiver operating characteristic (ROC) curve65 and the precision
                                                                                                                version of the SIDER dataset in DeepChem56 has grouped drug          recall curve (PRC).66 For datasets containing more than one task,
                                                                                                                side-eﬀects into 27 system organ classes following MedDRA            we report the mean metric values over all tasks.
                                                                                                                classications57 measured for 1427 approved drugs (following            To allow better comparison, we propose regression metrics
                                                                                                                previous usage56).                                                   according to previous work on either same models or datasets.
                                                                                                                    3.1.16 ClinTox. The ClinTox dataset, introduced as part of       For classication datasets, we propose recommended metrics
                                                                                                                this work, compares drugs approved by the FDA and drugs that         from the two commonly used metrics: AUC-PRC and AUC-ROC.
                                                                                                                have failed clinical trials for toxicity reasons.58,59 The dataset   Four representative sets of ROC curves and PRCs are depicted in
                                                                                                                includes two classication tasks for 1491 drug compounds with        Fig. 4, resulting from the predictions of logistic regression and
                                                                                                                known chemical structures: (1) clinical trial toxicity (or absence   graph convolutional models on four tasks. Details about these
                                                                                                                of toxicity) and (2) FDA approval status. List of FDA-approved       tasks and AUC values of all curves are listed in Table 2. Note that
                                                                                                                drugs are compiled from the SWEETLEAD database,60 and list           these four tasks have diﬀerent class imbalances, represented as
                                                                                                                of drugs that failed clinical trials for toxicity reasons are        the number of positive samples and negative samples.
                                                                                                                compiled from the Aggregate Analysis of ClinicalTrials.gov              As noted in previous literature,66 ROC curves and PRCs are
                                                                                                                (AACT) database.61                                                   highly correlated, but perform signicantly diﬀerently in case of


                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                    Chem. Sci., 2018, 9, 513–530 | 517
                                                                                                                                                                                                                                              View Article Online

                                                                                                                Chemical Science                                                                                                                 Edge Article


                                                                                                                                                                                     Although SMILES strings are unique representations of mole-
                                                                                                                                                                                     cules, most molecular machine learning methods require
                                                                                                                                                                                     further information to learn sophisticated electronic or topo-
                                                                                                                                                                                     logical features of molecules from limited amounts of data.




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                                                                     (Recent work has demonstrated the ability to learn useful
                                                                                                                                                                                     representations from SMILES strings using more sophisticated
                                                                                                                                                                                     methods,67 so it may be feasible to use SMILES strings for
                                                                                                                                                                                     further learning tasks in the near future.) Furthermore, the
                                                                                                                                                                                     enormity of chemical space oen requires representations of
                                                                                                                                                                                     molecules specically suited to the learning task at hand.
                                                                                                                                                                                     MoleculeNet contains implementations of six useful molecular
                                                                                                                                                                                     featurization methods (Fig. 5).
                                                                                                                                                                                        3.4.1 ECFP. Extended-Connectivity Fingerprints (ECFP) are
                                                                                                                                                                                     widely-used molecular characterizations in chemical infor-
                                                                                                                                                                                     matics.21 During the featurization process, a molecule is
                                                                                                                                                                                     decomposed into submodules originated from heavy atoms,
                                                                                                                                                                                     each assigned with a unique identier. These segments and
                                                                                                                                                                                     identiers are extended through bonds to generate larger
                                                                                                                                                                                     substructures and corresponding identiers.
                                                                                                                                                                                        Aer hashing all these substructures into a xed length
                                                                                                                                                                                     binary ngerprint, the representation contains information
                                                                                                                Fig. 3    Representation of data splits in MoleculeNet.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                high class imbalance. As shown in Fig. 4, the fraction of positive
                                                                                                                samples decreases from over 80% (panels A and B) to less than 5%
                                                                                                                (panels G and H). This change accompanies the diﬀerence in how
                                                                                                                the two metrics treat model performances. In particular, PRCs put
                                                                                                                more emphasis on the low recall (also known as true positive rate
                                                                                                                (TPR)) side in case of highly imbalanced data: logistic regression
                                                                                                                slightly outperforms graph convolutional models in the low TPR
                                                                                                                side of ROC curves (panels C, E and G, lower le corner), which
                                                                                                                creates diﬀerent margins on the low recall side of PRCs.
                                                                                                                    ROC curves and PRCs share one same axis, while using false
                                                                                                                positive rate (FPR) and precision for the other axis respectively.
                                                                                                                Recall that FPR and precision are dened as follows:
                                                                                                                                                  false positive
                                                                                                                                 FPR ¼
                                                                                                                                          false positive þ true negative


                                                                                                                                                     true positive
                                                                                                                               precision ¼
                                                                                                                                             false positive þ true positive


                                                                                                                   When positive samples form only a small proportion of all
                                                                                                                samples, false positive predictions exert a much greater inu-
                                                                                                                ence on precision than FPR, amplifying the diﬀerence between
                                                                                                                PRC and ROC curves. Virtual screening experiments do have
                                                                                                                extremely low positive rates, suggesting that the correct metric
                                                                                                                to analyze may depend on the experiment at hand. In this work,
                                                                                                                we hence propose recommended metrics based on positive
                                                                                                                rates, PRC-AUC is used for datasets with positive rates less than    Fig. 4 Receiver operating characteristic (ROC) curves and precision
                                                                                                                                                                                     recall curves (PRC) for predictions of logistic regression and graph
                                                                                                                2%, otherwise ROC-AUC is used.                                       convolutional models under diﬀerent class imbalance condition
                                                                                                                                                                                     (details listed in Table 2). (A, B) task “FDA_APPROVED” from ClinTox,
                                                                                                                3.4      Featurization                                               test subset; (C, D) task “Hepatobiliary disorders” from SIDER, test
                                                                                                                                                                                     subset; (E, F) task “NR-ER” from Tox21, validation subset; (G, H): task
                                                                                                                A core challenge for molecular machine learning is eﬀectively        “HIV_active” from HIV, test subset. Black dashed lines are perfor-
                                                                                                                encoding molecules into xed-length strings or vectors.              mances of random classiﬁers.



                                                                                                                518 | Chem. Sci., 2018, 9, 513–530                                                        This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                            View Article Online

                                                                                                                Edge Article                                                                                                             Chemical Science


                                                                                                                Table 2    Task details and area under curve (AUC) values of sample curves

                                                                                                                Task                                                         P/Na                Model                           ROC                    PRC

                                                                                                                “FDA_APPROVED” ClinTox, test subset                          128/21              Logistic regression             0.691                  0.932




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                                                                                 Graph convolution               0.791                  0.959
                                                                                                                “Hepatobiliary disorders” SIDER, test subset                 64/79               Logistic regression             0.659                  0.612
                                                                                                                                                                                                 Graph convolution               0.675                  0.620
                                                                                                                “NR-ER” Tox21, valid subset                                  81/553              Logistic regression             0.612                  0.308
                                                                                                                                                                                                 Graph convolution               0.705                  0.333
                                                                                                                “HIV_active” HIV, test subset                                132/4059            Logistic regression             0.724                  0.236
                                                                                                                                                                                                 Graph convolution               0.783                  0.169
                                                                                                                a
                                                                                                                    Number of positive samples/number of negative samples.



                                                                                                                about topological characteristics of the molecule, which enables           3.4.4 Symmetry function. Symmetry function, rst intro-
                                                                                                                it to be applied to tasks such as similarity searching and activity     duced by Behler and Parrinello,70 is another common encoding
                                                                                                                prediction. The MoleculeNet implementation uses ECFP4                   of atomic coordinates information. It focuses on preserving the
                                                                                                                ngerprints generated by RDKit.63                                       rotational and permutation symmetry of the system. The local
                                                                                                                    3.4.2 Coulomb matrix. Ab initio electronic structure calcu-         environment of an atom in the molecule is expressed as a series
                                                                                                                lations typically require a set of nuclear charges {Z} and the          of radial and angular symmetry functions with diﬀerent
                                                                                                                corresponding Cartesian coordinates {R} as input. The                   distance and angle cutoﬀs, the former focusing on distance
                                                                                                                Coulomb Matrix (CM) M, proposed by Rupp et al.17 and dened             between atom pairs and the latter focusing on angles formed
                                                                                                                below, encodes this information by use of the atomic self-              within triplets of atoms.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                energies and internuclear coulomb repulsion operator.                      As symmetry function put most emphasis on spatial posi-
                                                                                                                                          8                                             tions of atoms, it is intrinsically hard for it to distinguish
                                                                                                                                          >
                                                                                                                                          < 0:5ZI
                                                                                                                                                  2:4
                                                                                                                                                       for I ¼ J
                                                                                                                                                                                        diﬀerent atom types (H, C, O). MoleculeNet utilizes a slightly
                                                                                                                                  MIJ ¼       ZI ZJ
                                                                                                                                          >
                                                                                                                                          :              for IsJ                        modied version of original symmetry function71 which further
                                                                                                                                            jRI  RJ j                                  separate radial and angular symmetry terms according to the
                                                                                                                                                                                        type of atoms in the pair or triplet. Further details can be found
                                                                                                                   Here, the oﬀ-diagonal elements correspond to the Coulomb             in the article71 or our implementation.
                                                                                                                repulsion between atoms I and J, and the diagonal elements                 3.4.5 Graph convolutions. The graph convolutions featuri-
                                                                                                                correspond to a polynomial t of atomic self-energy to nuclear          zation support most graph-based models. It computes an initial
                                                                                                                charge. The Coulomb matrix of a molecule is invariant to                feature vector and a neighbor list for each atom. The feature
                                                                                                                translation and rotation of that molecule, but not with respect         vector summarizes the atom's local chemical environment,
                                                                                                                to atom index permutation. In the construction of Coulomb               including atom-types, hybridization types, and valence struc-
                                                                                                                matrix, we rst use the nuclear charges and distance matrix             tures. Neighbor lists represent connectivity of the whole mole-
                                                                                                                generated by RDKit63 to acquire the original Coulomb matrix,            cule, which are further processed in each model to generate
                                                                                                                then an optional random atom index sorting and binary                   graph structures (discussed in further details in following
                                                                                                                expansion transformation can be applied during training in              parts).
                                                                                                                order to achieve atom index invariance, as reported by Mon-                3.4.6 Weave. Similar to graph convolutions, the weave
                                                                                                                tavon et al.18                                                          featurization encodes both local chemical environment and
                                                                                                                   3.4.3 Grid featurizer. The grid featurizer is a featurization        connectivity of atoms in a molecule. Atomic feature vectors are
                                                                                                                method (introduced in the current work) initially designed for          exactly the same, while connectivity uses more detailed pair
                                                                                                                the PDBbind dataset in which structural information of both             features instead of neighbor listing. The weave featurization
                                                                                                                the ligand and target protein are considered. Since binding             calculates a feature vector for each pair of atoms in the mole-
                                                                                                                aﬃnity stems largely from the intermolecular forces between             cule, including bond properties (if directly connected), graph
                                                                                                                ligands and proteins, in addition to intramolecular interac-            distance and ring info, forming a feature matrix. The method
                                                                                                                tions, we seek to incorporate both the chemical interaction             supports graph-based models that utilize properties of both
                                                                                                                within the binding pocket as well as features of the protein and        nodes (atoms) and edges (bonds).
                                                                                                                ligand individually.
                                                                                                                   The grid featurizer was inspired by the NNscore featurizer68         3.5   Models – conventional models
                                                                                                                and SPLIF69 but optimized for speed, robustness, and general-           MoleculeNet tests the performance of various machine learning
                                                                                                                izability. The intermolecular interactions enumerated by the            models on the datasets discussed previously. These models
                                                                                                                featurizer include salt bridges and hydrogen bonding between            could be further categorized into conventional method and
                                                                                                                protein and ligand, intra-ligand circular ngerprints, intra-           graph-based method according to their structures and input
                                                                                                                protein circular ngerprints, and protein–ligand SPLIF nger-           types. The following sections will give brief introductions to
                                                                                                                prints. A more detailed breakdown can be found in the ESI.†             benchmarked algorithms. The results section will discuss


                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                      Chem. Sci., 2018, 9, 513–530 | 519
                                                                                                                                                                                                                                               View Article Online

                                                                                                                Chemical Science                                                                                                                  Edge Article


                                                                                                                performance numbers in detail. Here we briey review                 moderate eﬀect.80 As a result, MoleculeNet does not attempt to
                                                                                                                conventional methods including logistic regression, support          train extremely large multitask networks combining all data for
                                                                                                                vector classication, kernel ridge regression, random forests,72     all datasets.
                                                                                                                gradient boosting,73 multitask networks,9,10 bypass networks74           3.5.7 Bypass multitask networks. Multitask modeling relies




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                and inuence relevance voting.75 The next section graph-based        on the fact that some features have explanatory power that is
                                                                                                                models will give introductions to graph convolutional                shared among multiple tasks. Note that the opposite may well
                                                                                                                models,22 weave models,23 directed acyclic graph models,14 deep      be true; features useful for one task can be detrimental to other
                                                                                                                tensor neural networks,19 ANI-1 (ref. 71) and message passing        tasks. As a result, vanilla multitask networks can lack the power
                                                                                                                neural networks.76 As part of this work, all methods are imple-      to explain unrelated variations in the samples. Bypass networks
                                                                                                                mented in the open source DeepChem package.30                        attempt to overcome this variation by merging in per-task
                                                                                                                    3.5.1 Logistic regression. Logistic regression models (Log-      independent layers that “bypass” shared layers to directly
                                                                                                                reg) apply the logistic function to weighted linear combinations     connect inputs with outputs.74 In other words, bypass multitask
                                                                                                                of their input features to obtain model predictions. It is oen      networks consist of ntasks + 1 independent components: one
                                                                                                                common to use regularization to encourage learned weights to         “multitask” layers mapping all inputs to shared representa-
                                                                                                                be sparse.77 Note that logistic regression models are only           tions, and ntasks “bypass” layers mapping inputs for each
                                                                                                                dened for classication tasks.                                      specic task to their labels. As the two groups have separate
                                                                                                                    3.5.2 Support vector classication. Support vector machine       parameters, bypass networks may have greater explanatory
                                                                                                                (SVM) is one of the most famous and widely-used machine              power than vanilla multitask networks.
                                                                                                                learning method.78 As in classication task, it denes a decision        3.5.8 Inuence relevance voting. Inuence Relevance
                                                                                                                plane which separates data points of diﬀerent class with maxi-       Voting (IRV) systems are rened K-nearest neighbour classi-
                                                                                                                mized margin. To further increase performance, we incorpo-           ers.75 Using the hypothesis that compounds with similar
                                                                                                                rates regularization and a radial basis function kernel              substructures have similar functionality, the IRV classier
                                                                                                                (KernelSVM).




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                    3.5.3 Kernel ridge regression. Kernel ridge regression
                                                                                                                (KRR) is a combination of ridge regression and kernel trick. By
                                                                                                                using a nonlinear kernel function (radial basis function), it
                                                                                                                learns a non-linear function in the original space that maps
                                                                                                                features to predicted values.
                                                                                                                    3.5.4 Random forests. Random forests (RF) are ensemble
                                                                                                                prediction methods.72 A random forest consists of many indi-
                                                                                                                vidual decision trees, each of which is trained on a subsampled
                                                                                                                version of the original dataset. The results for individual trees
                                                                                                                are averaged to provide output predictions for the full forest.
                                                                                                                Random forests can be used for both classication and
                                                                                                                regression tasks. Training a random forest can be computa-
                                                                                                                tionally intensive, so benchmarks only include random forest
                                                                                                                results for smaller datasets.
                                                                                                                    3.5.5 Gradient boosting. Gradient boosting is another
                                                                                                                ensemble method consisting of individual decision trees.73 In
                                                                                                                contrast to random forests, it builds relatively simple trees
                                                                                                                which are sequentially incorporated to the ensemble. In each
                                                                                                                step, a new tree is generated in a greedy manner to minimize
                                                                                                                loss function. A sequence of such “weak” trees are combined
                                                                                                                together into an additive model. We utilize the XGBoost
                                                                                                                implementation of gradient boosting in DeepChem.79
                                                                                                                    3.5.6 Multitask/singletask network. In a multitask
                                                                                                                network,10 input featurizations are processed by fully connected
                                                                                                                neural network layers. The processed output is shared among
                                                                                                                all learning tasks in a dataset, and then fed into separate linear
                                                                                                                classiers/regressors for each diﬀerent task. In the case that
                                                                                                                a dataset contains only a single task, multitask networks are just
                                                                                                                fully connected neural networks (Singletask Network). Since
                                                                                                                multitask networks are trained on the joint data available for
                                                                                                                various tasks, the parameters of the shared layers are encour-
                                                                                                                aged to produce a joint representation which can share infor-
                                                                                                                mation between learning tasks. This eﬀect does seem to have
                                                                                                                limitations; merging data from uncorrelated tasks has only           Fig. 5   Diagrams of featurizations in MoleculeNet.



                                                                                                                520 | Chem. Sci., 2018, 9, 513–530                                                         This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                                 View Article Online

                                                                                                                Edge Article                                                                                                                  Chemical Science


                                                                                                                makes its prediction by combining labels from the top-K                   process. MoleculeNet provides implementations of multiple
                                                                                                                compounds most similar to a provided test sample.                         graph-based models which use diﬀerent variants of molecular
                                                                                                                  The Jaccard–Tanimoto similarity between ngerprints of                  graphs. Fig. 6 provide simple illustrations of these methods'
                                                                                                                compounds is used as the similarity measurement:                          core structures. We describe these methods in details in the




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                                   ​                                    following sections. To further validate the model implementa-
                                                                                                                                        ~B
                                                                                                                                     S A;  ~ ¼ AX​ B                                      tions, we compare the performances of these models with their
                                                                                                                                                 AW B
                                                                                                                                                                                          original sources, results can be found in the ESI.†
                                                                                                                                                                                              3.6.1 Graph convolutional models. Graph convolutional
                                                                                                                    Then IRV model calculates a weighted sum of labels of top K           models (GC) extend the decomposition principles of circular
                                                                                                                similar compounds to predict the result, in which weights are             ngerprints. Both methods gradually merge information for
                                                                                                                the outputs of a one-hidden layer neural network with similar-            distant atoms by extending radially through bonds. This infor-
                                                                                                                ities and rankings of top-K compounds as input. Detailed                  mation is used to generate identiers for all substructures.
                                                                                                                descriptions of the model can be found in the original article.75         However, instead of applying xed hash functions, graph con-
                                                                                                                                                                                          volutional models allow for adaptive learning by using diﬀer-
                                                                                                                3.6      Models – graph based models                                      entiable network layers. This creates a learnable process
                                                                                                                Early attempts to directly use molecular structures instead of            capable of extracting useful representations of molecules suited
                                                                                                                selected features has emerged in 1990s.81,82 While in recent              to the task at hand (note that this property is shared, to some
                                                                                                                years, models propelled by the very similar idea start to grow            degree, by all deep architectures considered in MoleculeNet.
                                                                                                                rapidly. These specically designed methods, namely graph-                However, graph convolutional architectures are more explicitly
                                                                                                                based models, are naturally suitable for modelling molecules.             designed to encourage extraction of useful featurizations).
                                                                                                                By dening atoms as nodes, bonds as edges, molecules can be                   On a higher level, graph convolutional models treat mole-
                                                                                                                modeled as mathematical graphs. As noted in a recent paper,76             cules as undirected graphs, and apply the same learnable
                                                                                                                this natural similarity has inspired a number of models to                function to every node (atom) and its neighbors (bonded atoms)




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                utilize the graph structure of molecules to gain higher perfor-           in the graph. This structure recapitulates convolution layers in
                                                                                                                mances. In general, graph-based models apply adaptive func-               visual recognition deep networks.
                                                                                                                tions to nodes and edges, allowing for a learnable featurization




                                                                                                                Fig. 6  Core structures of graph-based models implemented in MoleculeNet. To build features for the central dark green atom: (A) graph
                                                                                                                convolutional model: features are updated by combination with neighbour atoms; (B) directed acyclic graph model: all bonds are directed
                                                                                                                towards the central atom, features are propagated from the farthest atom to the central atom through directed bonds; (C) Weave model: pairs
                                                                                                                are formed between each pair of atoms (including not directly bonded pairs), features for the central atom are updated using all other atoms and
                                                                                                                their corresponding pairs, pair features are also updated by combination of the two pairing atoms; (D) message passing neural network:
                                                                                                                neighbour atoms' features are input into bondtype-dependent neural networks, forming outputs (messages). Features of the central atom are
                                                                                                                then updated using the outputs; (E) deep tensor neural network: no explicit bonding information is included, features are updated using all other
                                                                                                                atoms based on their corresponding physical distances; (F) ANI-1: features are built on distance information between pairs of atoms (radial
                                                                                                                symmetry functions) and angular information between triplets of atoms (angular symmetry functions).



                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                           Chem. Sci., 2018, 9, 513–530 | 521
                                                                                                                                                                                                                                              View Article Online

                                                                                                                Chemical Science                                                                                                                 Edge Article


                                                                                                                   MoleculeNet uses the graph convolutional implementation            Comparing with Weave models, DTNNs share the same idea in
                                                                                                                in DeepChem from previous work.56 This implementation                 terms of updating based on both atomic and pair features, while
                                                                                                                converts SMILES strings into molecular graphs using RDKit63 As        the diﬀerence is using physical distance instead of graph
                                                                                                                mentioned previously, the initial representations assign to each      distance. Note that the use of 3D coordinates to calculate




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                atom a vector of features including its element, connectivity,        physical distances limits DTNNs to quantum mechanical (or
                                                                                                                valence, etc. Then several graph convolutional modules, each          perhaps biophysical) datasets.
                                                                                                                consisting of a graph convolutional layer, a batch normalization          We reimplement the model proposed by Schütt et al.19 in
                                                                                                                layer and a graph pool layer, are sequentially added, followed by     a more generalized fashion. Atom numbers and a distance
                                                                                                                a fully-connected dense layer. Finally, the feature vectors for all   matrix are calculated by RDKit,63 using the Coulomb matrix
                                                                                                                nodes (atoms) are summed, generating a graph feature vector,          featurizer. Aer embedding atom numbers into feature vectors
                                                                                                                which is fed to a classication or regression layer.                  ai, we update ai in each convolutional layer by adding the
                                                                                                                   3.6.2 Weave models. The Weave architecture is another              outputs from all network layers which use dij and aj (i s j) as
                                                                                                                graph-based model that regards each molecule as a undirected          input. Aer several layers of convolutions, all atomic features
                                                                                                                graph. Similar to graph convolutional models, it utilizes the         are summed together to form molecular features, used for
                                                                                                                idea of adaptive learning on extracting meaningful representa-        classication and regression tasks.
                                                                                                                tions.23 The major diﬀerence is the size of the convolutions: to          3.6.5 ANI-1. ANI-1 is designed as a deep neural network
                                                                                                                update features of an atom, weave models combine info from all        capable of learning accurate and transferable potentials for
                                                                                                                other atoms and their corresponding pairs in the molecule.            organic molecules. It is based on the symmetry function
                                                                                                                Weave models are more eﬃcient at transmitting information             method,70 with additional changes enabling it to learn diﬀerent
                                                                                                                between distant atoms, at the price of increased complexity for       potentials for diﬀerent atom types. Feature vector, a series of
                                                                                                                each convolution.                                                     symmetry functions, is built for each atom in the molecule
                                                                                                                   In our implementation, a molecule is rst encoded into a list      based on its atom type and interaction with other atoms. Then
                                                                                                                of atomic features and a matrix of pair features by the weave         the feature vectors are fed into diﬀerent neural network




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                model's featurization method. Then in each weave module,              potentials (depending on atom types) to generate predictions of
                                                                                                                these features are inputted into four sets of fully connected         properties.
                                                                                                                layers (corresponding to four paths from two original features to         This model is rst introduced by Smith et al.71 In their
                                                                                                                two updated features) and concatenated to form new atomic             original article, the model is trained on 58k small molecules
                                                                                                                and pair features. Aer stacking several weave modules,               with 8 or less heavy atoms, each with multiple poses and
                                                                                                                a similar gather layer combines atomic features together to           potentials. Training set in total has 17.2 million data points,
                                                                                                                form molecular features that are fed into task-specic layers.        which is far bigger than qm8 or qm9 in our collection. Since we
                                                                                                                   3.6.3 Directed acyclic graph models. Directed Acyclic              only have molecules in their most stable conguration, we
                                                                                                                Graph (DAG) models regard molecules as directed graphs.               cannot expect similar level of accuracy. Further comparison and
                                                                                                                While chemical bonds typically do not have natural directions,        benchmarking with similar size of training set is le to future
                                                                                                                one can arbitrarily generate a DAG on a molecule by designating       work.
                                                                                                                a central atom and then dene directions of all bonds in certain          3.6.6 Message passing neural networks. Message passing
                                                                                                                orientations towards the atom.14 In the case of small molecules,      neural network (MPNN) is a generalized model proposed by
                                                                                                                taking all possible orientations is computationally feasible. In      Gilmer et al.76 that targets to formulate a single framework for
                                                                                                                other words, for a molecule with na atoms, the model will             graph based model. The prediction process is separated into
                                                                                                                generate na DAGs, each centered on a diﬀerent atom.                   two phases: message passing phase and readout phase.
                                                                                                                   In the actual calculations of a graph, a vector of graph           Multiple message passing phases are stacked to extract abstract
                                                                                                                features is calculated for each atom based on its atomic features     information of the graph, then the readout phase is responsible
                                                                                                                (reusing the graph convolutions featurizer) and its parents'          for mapping the graph to its properties.
                                                                                                                graph features. As features gradually propagate through bonds,            Here we reimplemented the best-performing model in the
                                                                                                                information converges on the central atom. Then a nal sum of         original article: using an Edge network as message passing
                                                                                                                all graphs gives the molecular features, which are fed into           function and a set2set model83 as readout function. In message
                                                                                                                classication or regression tasks. Note that na graphs are eval-      passing phase, an edge-dependent neural network maps all
                                                                                                                uated for each molecule, which can cause a signicant increase        neighbour atoms' feature vectors to updating messages, which
                                                                                                                in required calculations.                                             are then merged using gated recurrent units. In the nal
                                                                                                                   3.6.4 Deep tensor neural networks. Deep Tensor Neural              readout phase, feature vectors for all atoms are regarded as
                                                                                                                Networks (DTNN) are adaptable extensions of the Coulomb               a set, then an LSTM using attention mechanism is applied on
                                                                                                                matrix featurizer.19 The core idea is to directly use nuclear         the set for multiple steps, with its nal state used as the output
                                                                                                                charge (atom number) and the distance matrix to predict               for the molecule.
                                                                                                                energetic, electronic or thermodynamic properties of small
                                                                                                                molecules. To build a learnable system, the model rst maps           4 Results and discussion
                                                                                                                atom numbers to trainable embeddings (randomly initialized)
                                                                                                                as atomic features. Then each atomic feature ai is updated            In this section, we discuss the performance of benchmarked
                                                                                                                based on distance info dij and other atomic features aj.              models on MoleculeNet datasets. Diﬀerent models are applied


                                                                                                                522 | Chem. Sci., 2018, 9, 513–530                                                        This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                          View Article Online

                                                                                                                Edge Article                                                                                                           Chemical Science


                                                                                                                depending on the size, features and task types of the dataset. All   expensive to be run on the larger datasets. All of these datasets
                                                                                                                graph models use their corresponding featurizations. Non-            contain only classication tasks.
                                                                                                                graph models use ECFP featurizations by default, Coulomb                 Most models have train scores (listed in Tables S2 and S3†)
                                                                                                                Matrix (CM) and Grid featurizer are also applied for certain         higher than validation/test scores, indicating that overtting is




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                datasets.                                                            a general issue. Singletask logistic regression exhibits the
                                                                                                                   We run a brief Gaussian process hyperparameter optimiza-          largest gaps between train scores and validation/test scores,
                                                                                                                tion on each combination of dataset and model. Then three            while models incorporating multitask structure generally show
                                                                                                                independent runs with diﬀerent random seeds are performed.           less overt, suggesting that multitask training has a regular-
                                                                                                                More detailed description of optimization method and perfor-         izing eﬀect. Most physiological and biophysical datasets in
                                                                                                                mance tables can be found in ESI.† Note that all benchmark           MoleculeNet have only a low volume of data for each task.
                                                                                                                results presented here are the average of three runs, with           Multitask algorithms combine diﬀerent tasks, resulting in
                                                                                                                standard deviations listed or illustrated as error bars.             a larger pool of data for model training. In particular, multitask
                                                                                                                   We also run a set of experiments focusing on how variable         training can, to some extent, compensate for the limited data
                                                                                                                size of training set aﬀect model performances (Tox21, FreeSolv       amount available for each individual task.
                                                                                                                and QM7). Details will be presented in the following texts.              Graph convolutional models and weave models, each based
                                                                                                                                                                                     on an adaptive method of featurization,22,23 show strong
                                                                                                                                                                                     validation/test results on larger datasets, along with less overt.
                                                                                                                4.1   Biophysics and physiology tasks                                Similar results are reported in previous graph-based algo-
                                                                                                                Tables S2, S3† and Fig. 7–9 report AUC-ROC or AUC-PRC results        rithms,14,19,22,23,76 showing that learnable featurizations can
                                                                                                                of 4 to 9 diﬀerent models on biophysics datasets (PCBA, MUV,         provide a large boost compared with conventional featurizations.
                                                                                                                HIV, BACE) and physiology datasets (BBBP, Tox21, Toxcast,                For smaller singletask datasets (less than 3000 samples),
                                                                                                                SIDER, ClinTox). Some models were too computationally                diﬀerences between models are less clear. Kernel SVM and




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.




                                                                                                                Fig. 7 Benchmark performances for biophysics tasks: PCBA, 4 models are evaluated by AUC-PRC on random split; MUV, 8 models are evaluated
                                                                                                                by AUC-PRC on random split; HIV, 8 models are evaluated by AUC-ROC on scaﬀold split; BACE, 9 models are evaluated by AUC-ROC on
                                                                                                                scaﬀold split. For AUC-ROC and AUC-PRC, higher value indicates better performance (to the right).



                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                    Chem. Sci., 2018, 9, 513–530 | 523
                                                                                                                                                                                                                                           View Article Online

                                                                                                                Chemical Science                                                                                                              Edge Article




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.   Fig. 8 Benchmark performances for physiology tasks: ToxCast, 8 models are evaluated by AUC-ROC on random split; Tox21, 9 models are
                                                                                                                evaluated by AUC-ROC on random split; BBBP, 9 models are evaluated by AUC-ROC on scaﬀold split; SIDER, 9 models are evaluated by AUC-
                                                                                                                ROC on random split. For AUC-ROC, higher value indicates better performance (to the right).



                                                                                                                ensemble tree methods (gradient boosting and random forests)       results on MUV (positive rate 0.20%) are much less stable,
                                                                                                                are more robust under data scarcity, while they generally need     which is most likely due to its extreme low amount of positive
                                                                                                                longer running time (see Table S1†). Worse performances of         samples. Under such high imbalance, graph-based models are
                                                                                                                graph-based models are within expectation as complex models        still not robust enough in controlling false positives.
                                                                                                                generally require more training data.                                  Here we performed a more detailed experiment to illustrate
                                                                                                                   Bypass networks show higher train scores and equal or           how model performances change with increasing training
                                                                                                                higher validation/test scores compared with vanilla multitask      samples. We trained multiple models on Tox21 with training
                                                                                                                networks, suggesting that the bypass structure does add            sets of diﬀerent size (10% to 90% of the whole dataset) Fig. 10
                                                                                                                robustness. IRV models achieve performance broadly compa-          displayed mean out-of-sample performances (and standard
                                                                                                                rable with multitask networks. However, the quadratic nearest      deviations) of ve independent runs. A clear increase on
                                                                                                                neighbor search makes the IRV models slower to train than the      performance is observed for each model, and graph-based
                                                                                                                multitask networks (see Table S1†).                                models (graph convolutional model and weave model) always
                                                                                                                   Three datasets (HIV, BACE, BBBP) in these two categories are    stay on top of the lines. By drawing a horizontal line at around
                                                                                                                evaluated under scaﬀold splitting. As compounds are divided by     0.80, we can see graph-based models achieve the similar level of
                                                                                                                their molecular scaﬀolds, increasing diﬀerences between train,     accuracy with multitask networks by using only one-third of the
                                                                                                                validation and test performances are observed. Scaﬀold splits      training samples (30% versus 90%).
                                                                                                                provide a stronger test of a given model's generalizability
                                                                                                                compared with random splitting. Two datasets (PCBA, MUV) are
                                                                                                                evaluated by AUC-PRC, which is more practically useful under       4.2   Biophysics task – PDBbind
                                                                                                                high class imbalance as discussed above. Graph convolutional       The PDBbind dataset maps distinct ligand–protein structures to
                                                                                                                model performs the best on PCBA (positive rate 1.40%), while       their binding aﬃnities. As discussed in the datasets section, we


                                                                                                                524 | Chem. Sci., 2018, 9, 513–530                                                     This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                          View Article Online

                                                                                                                Edge Article                                                                                                           Chemical Science


                                                                                                                                                                                      signicantly superior to models with less data; this eﬀect may
                                                                                                                                                                                      be due to the additional data being less clean.
                                                                                                                                                                                         Note that all models display heavy overtting. Additional
                                                                                                                                                                                      clean data may be required to create more accurate models for




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                                                                                      protein–ligand binding.

                                                                                                                                                                                      4.3   Physical chemistry tasks
                                                                                                                                                                                      Solubility, solvation free energy and lipophilicity are basic
                                                                                                                                                                                      physical chemistry properties important for understanding how
                                                                                                                                                                                      molecules interact with solvents. Fig. 12 and Table S5† pre-
                                                                                                                                                                                      sented performances on predicting these properties.
                                                                                                                                                                                         Graph-based methods: graph convolutional model, DAG,
                                                                                                                                                                                      MPNN and weave model all exhibit signicant boosts over
                                                                                                                                                                                      vanilla singletask network, indicating the advantages of learn-
                                                                                                                                                                                      able featurizations. Diﬀerences between graph-based methods
                                                                                                                                                                                      are rather minor and task-specic. The best-performing models
                                                                                                                                                                                      in this category can already reach the accuracy level of ab initio
                                                                                                                Fig. 9 Benchmark performances for physiology tasks: ClinTox, 9        predictions (0.5 for ESOL, 1.5 kcal mol1 for FreeSolv).
                                                                                                                models are evaluated by AUC-ROC on random split.                         We performed a more detailed comparison between data-
                                                                                                                                                                                      driven methods and ab initio calculations on FreeSolv. Hydra-
                                                                                                                                                                                      tion free energy has been widely used as a test of computational
                                                                                                                created grid featurizer to harness the joint ligand–protein           chemistry methods. With free energy values ranging from 25.5
                                                                                                                structural information in PDBbind to build a model that               to 3.4 kcal mol1 in the FreeSolv dataset, RMSE for calculated




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                predicts the experimental Ki of binding. We applied time              results reach up to 1.5 kcal mol1.15 On the other hand, though
                                                                                                                splitting to all three subsets: core, rened, and full subsets of     machine learning methods typically need large amounts of
                                                                                                                PDBbind (Core contains roughly 200 structures, rened 4000,           training data to acquire predictive power, they can achieve
                                                                                                                and full 15 000. The smaller datasets are cleaned more thor-          higher accuracies given enough data. We investigate how the
                                                                                                                oughly than larger datasets.), with all results displayed in Table    performance of machine learning methods on FreeSolv changes
                                                                                                                S4† and Fig. 11. Clearly as dataset size increased, we can see        with the volume of training data. In particular, we want to know
                                                                                                                a signicant boost on validation/test set performances. At the        the amount of data required for machine learning to achieve
                                                                                                                same time, for the two larger subsets: rened and full, switching     accuracy similar to that of physically inspired algorithms.
                                                                                                                from pure ligand-based ECFP to grid featurizer do increase the           For Fig. 13, we similarly generated a series of models with
                                                                                                                performances by a small margin in both Singletask networks            diﬀerent training set volumes and calculated their out-of-
                                                                                                                and random forests. While for core subset, all models are             sample RMSE. Each data point displayed is the average of 5
                                                                                                                showing relatively high errors and two featurizations do not          independent runs, with standard deviations displayed as error
                                                                                                                show clear diﬀerences, which is within expectation as sample          bars. Both graph convolutional model and weave model are
                                                                                                                amount in core subset is too small to support a stable model          capable of achieving better performances with enough training
                                                                                                                performance. Note that models on the full set aren't                  samples (30% and 50% of the data respectively). Given the size
                                                                                                                                                                                      of FreeSolv dataset is only around 600 compounds, a weave
                                                                                                                                                                                      model can reach state-of-the-art free energy calculation perfor-
                                                                                                                                                                                      mances by training on merely 200 samples. On the other hand,
                                                                                                                                                                                      comparing with singletask network's performance, weave
                                                                                                                                                                                      model achieved the same level of accuracy with only one-third of
                                                                                                                                                                                      the training samples.

                                                                                                                                                                                      4.4   Quantum mechanics tasks
                                                                                                                                                                                      The QM datasets (QM7, QM7b, QM8, QM9) represent another
                                                                                                                                                                                      distinct category of properties that are typically calculated
                                                                                                                                                                                      through solving Schrödinger's equation (approximately using
                                                                                                                                                                                      techniques such as DFT). As most conventional methods are
                                                                                                                                                                                      slower than data-driven methods by orders of magnitude, we
                                                                                                                                                                                      hope to learn eﬀective approximators by training on existing
                                                                                                                                                                                      datasets.
                                                                                                                Fig. 10 Out-of-sample performances with diﬀerent training set sizes
                                                                                                                                                                                         Table S6† and Fig. 15 display the performances in mean
                                                                                                                on Tox21. Each datapoint is the average of 5 independent runs, with   absolute error of multiple methods. Tables S7–S9† show
                                                                                                                standard deviations shown as error bars.                              detailed performances for each task (due to diﬀerence in range


                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                    Chem. Sci., 2018, 9, 513–530 | 525
                                                                                                                                                                                                                                                 View Article Online

                                                                                                                Chemical Science                                                                                                                    Edge Article




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.




                                                                                                                Fig. 11 Benchmark performances of PDBbind: 5 models are evaluated
                                                                                                                by RMSE on the three subsets: core, reﬁned and full. Time split is
                                                                                                                applied to all three subsets. Noe that for RMSE, lower value indicates
                                                                                                                better performance (to the right).

                                                                                                                                                                                         Fig. 12 Benchmark performances for physical chemistry tasks: ESOL,
                                                                                                                                                                                         8 models are evaluated by RMSE on random split; FreeSolv, 8 models
                                                                                                                of labels, mean performances of QM7b and QM9 are more                    are evaluated by RMSE on random split; lipophilicity, 8 models are
                                                                                                                skewed). Unsurprisingly, signicant boosts on performances               evaluated by RMSE on random split. Note that for RMSE, lower value
                                                                                                                and less overtting are observed for models incorporating                indicates better performance (to the right).
                                                                                                                distance information (multitask networks and KRR with
                                                                                                                Coulomb matrix featurization, DTNN, MPNN). In particular,
                                                                                                                KRR and multitask networks (CM) outperform their corre-                  networks and KRR (CM) on most tasks. Table S7† shows that
                                                                                                                sponding baseline models in QM7 and QM9 by a large margin,               DTNN outperforms KRR (CM) on 12/14 tasks in QM7b (though
                                                                                                                while DTNN and MPNN display less error comparing with                    the mean error shows the opposite result due to averaging
                                                                                                                graph convolutional models as well. At the same time, DTNN               errors on diﬀerent magnitudes). In total, DTNN and MPNN
                                                                                                                and MPNN gains better performances than multitask                        covers the best-performing models on 28/39 of all tasks in this


                                                                                                                526 | Chem. Sci., 2018, 9, 513–530                                                           This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                             View Article Online

                                                                                                                Edge Article                                                                                                              Chemical Science




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                Fig. 13 Out-of-sample performances with diﬀerent training set sizes
                                                                                                                on FreeSolv. Each datapoint is the average of 5 independent runs, with
                                                                                                                standard deviations shown as error bars.



                                                                                                                category, again reecting the superiority of learnable
                                                                                                                featurization.
                                                                                                                   Another variable training size experiment is performed on
                                                                                                                QM7: predicting atomization energy. All mean absolute error
                                                                                                                performances are displayed in Fig. 14. Clearly incorporation of




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                spatial position creates the huge gap between models, DTNN
                                                                                                                and multitask networks (CM) reach similar level of accuracy as
                                                                                                                reported in previous work on this dataset (there is still a gap
                                                                                                                between the MoleculeNet implementation and best reported
                                                                                                                numbers from previous work,18,19 which would likely be closed
                                                                                                                by training models longer). ANI-1 is also reported to achieve
                                                                                                                comparable performances on similar task in the previous
                                                                                                                work71 with a much larger dataset. Apparently its worse
                                                                                                                performance is restricted by training set size, as the MAE is keep
                                                                                                                decreasing with more training samples.
                                                                                                                   For QM series, proper choice of featurization appears crit-
                                                                                                                ical. As mentioned previously, ECFP only consider graph
                                                                                                                substructures, while Coulomb matrix and graph featurizations
                                                                                                                used by DTNN and MPNN are explicitly calculated on charges




                                                                                                                                                                                         Fig. 15 Benchmark performances for quantum mechanics tasks:
                                                                                                                                                                                         QM7, 8 models are evaluated by MAE on stratiﬁed split; QM7b, 3
                                                                                                                                                                                         models (QM7b only provides 3D coordinates) are evaluated by MAE on
                                                                                                                                                                                         random split; QM8, 7 models are evaluated by MAE on random split;
                                                                                                                                                                                         QM9, 5 models are evaluated by MAE on random split. Note that for
                                                                                                                Fig. 14 Out-of-sample performances with diﬀerent training set sizes
                                                                                                                                                                                         MAE, lower value indicates better performance (to the right).
                                                                                                                on QM7. Each datapoint is the average of 5 independent runs, with
                                                                                                                standard deviations shown as error bars.



                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                       Chem. Sci., 2018, 9, 513–530 | 527
                                                                                                                                                                                                                                              View Article Online

                                                                                                                Chemical Science                                                                                                                 Edge Article


                                                                                                                Table 3 Summary of performances (test subset): conventional methods versus graph-based methods. Graph-based models outperform
                                                                                                                conventional methods on 11/17 datasets

                                                                                                                                                                                                 Best performances –                 Best performances
                                                                                                                Category                             Dataset               Metric                conventional methods                – graph-based methods




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                Quantum mechanics                    QM7                   MAE                   KRR (CM): 10.22                     DTNN: 8.75
                                                                                                                                                     QM7b                  MAE                   KRR (CM): 1.05                      DTNN: 1.77a
                                                                                                                                                     QM8                   MAE                   Multitask: 0.0150                   MPNN: 0.0143
                                                                                                                                                     QM9                   MAE                   Multitask (CM): 4.35                DTNN: 2.35
                                                                                                                Physical chemistry                   ESOL                  RMSE                  XGBoost: 0.99                       MPNN: 0.58
                                                                                                                                                     FreeSolv              RMSE                  XGBoost: 1.74                       MPNN: 1.15
                                                                                                                                                     Lipophilicity         RMSE                  XGBoost: 0.799                      GC: 0.655
                                                                                                                Biophysics                           PCBA                  AUC-PRC               Logreg: 0.129                       GC: 0.136
                                                                                                                                                     MUV                   AUC-PRC               Multitask: 0.184                    Weave: 0.109
                                                                                                                                                     HIV                   AUC-ROC               KernelSVM: 0.792                    GC: 0.763
                                                                                                                                                     BACE                  AUC-ROC               RF: 0.867                           Weave: 0.806
                                                                                                                                                     PDBbind (full)        RMSE                  RF(grid): 1.25                      GC: 1.44
                                                                                                                Physiology                           BBBP                  AUC-ROC               KernelSVM: 0.729                    GC: 0.690
                                                                                                                                                     Tox21                 AUC-ROC               KernelSVM: 0.822                    GC: 0.829
                                                                                                                                                     ToxCast               AUC-ROC               Multitask: 0.702                    Weave: 0.742
                                                                                                                                                     SIDER                 AUC-ROC               RF: 0.684                           GC: 0.638
                                                                                                                                                     ClinTox               AUC-ROC               Bypass: 0.827                       Weave: 0.832
                                                                                                                a
                                                                                                                  As discussed in Section 4.4, DTNN outperforms KRR (CM) on 14/16 tasks in QM7b while the mean-MAE is skewed due to diﬀerent magnitudes of
                                                                                                                labels.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                and physical distances, which are exactly the required input for      and QM7 results emphasize the necessity of using specialized
                                                                                                                solving Schrödinger's equation.                                      features for diﬀerent tasks. DTNN and MPNN which use
                                                                                                                                                                                      distance information perform better on QM datasets than
                                                                                                                                                                                      simple graph convolutions. While out of the scope of this paper,
                                                                                                                5 Conclusions                                                         we note similarly that customized deep learning algorithms12
                                                                                                                                                                                      could in principle supplant the need for hand-derived,
                                                                                                                This work introduces MoleculeNet, a benchmark for molecular
                                                                                                                                                                                      specialized features in such biophysical settings. On the Free-
                                                                                                                machine learning. We gathered data for a wide range of
                                                                                                                                                                                      Solv dataset, comparison between conventional ab initio calcu-
                                                                                                                molecular properties: 17 dataset collections including over 800
                                                                                                                                                                                      lations and graph-based models for the prediction of solvation
                                                                                                                diﬀerent tasks on 700 000 compounds. Tasks are categorized
                                                                                                                                                                                      energies shows that data-driven methods can outperform
                                                                                                                into 4 levels as illustrated in Fig. 2: (i) quantum mechanical
                                                                                                                                                                                      physical algorithms with moderate amounts of data. These
                                                                                                                characters; (ii) physical chemistry properties; (iii) biophysical
                                                                                                                                                                                      results suggest that data-driven physical chemistry will become
                                                                                                                aﬃnity and activity with bio-macromolecules; (iv) macroscopic
                                                                                                                                                                                      increasingly important as methods mature. Results for
                                                                                                                physiological eﬀects on human body.
                                                                                                                                                                                      biophysical and physiological datasets are currently weaker
                                                                                                                   MoleculeNet contributes a data-loading framework, featuri-
                                                                                                                                                                                      than for other datasets, suggesting that better featurizations or
                                                                                                                zation methods, data splitting methods, and learning models to
                                                                                                                                                                                      more data may be required for data-driven physiology to
                                                                                                                the open source DeepChem package (Fig. 1). By adding inter-
                                                                                                                                                                                      become broadly useful.
                                                                                                                changeable featurizations, splits and learning models into the
                                                                                                                                                                                          By providing a uniform platform for comparison and evalua-
                                                                                                                DeepChem framework, we can apply these primitives to the
                                                                                                                                                                                      tion, we hope MoleculeNet will facilitate the development of new
                                                                                                                wide range of datasets in MoleculeNet.
                                                                                                                                                                                      methods for both chemistry and machine learning. In future
                                                                                                                   Broadly, our results show that graph-based models (graph
                                                                                                                                                                                      work, we hope to extend MoleculeNet to cover a broader range of
                                                                                                                convolutional models, weave models and DTNN) outperform
                                                                                                                                                                                      molecular properties than considered here. For example, 3D
                                                                                                                other methods by comfortable margins on most datasets (11/17,
                                                                                                                                                                                      protein structure prediction, or DNA topological modeling would
                                                                                                                best performances comparison in Table 3), revealing a clear
                                                                                                                                                                                      benet from the presence of strong benchmarks to encourage
                                                                                                                advantage of learnable featurizations. However, this eﬀect has
                                                                                                                                                                                      algorithmic development. We hope that the open-source design
                                                                                                                some caveats: graph-based methods are not robust enough on
                                                                                                                                                                                      of MoleculeNet will encourage researchers to contribute imple-
                                                                                                                complex tasks under data scarcity; on heavily imbalanced
                                                                                                                                                                                      mentations of other novel algorithms to the benchmark suite. In
                                                                                                                classication datasets, conventional methods such as kernel
                                                                                                                                                                                      time, we hope to see MoleculeNet grow into a comprehensive
                                                                                                                SVM outperform learnable featurizations with respect to recall
                                                                                                                                                                                      resource for the molecular machine learning community.
                                                                                                                of positives. Furthermore, for the PDBbind and quantum
                                                                                                                mechanics datasets, the use of appropriate featurizations which
                                                                                                                contains pertinent information is very signicant. Comparing          Conﬂicts of interest
                                                                                                                fully connected neural networks, random forests, and other
                                                                                                                comparatively simple algorithms, we claim that the PDBbind            There are no conicts to declare.


                                                                                                                528 | Chem. Sci., 2018, 9, 513–530                                                        This journal is © The Royal Society of Chemistry 2018
                                                                                                                                                                                                                                            View Article Online

                                                                                                                Edge Article                                                                                                             Chemical Science


                                                                                                                Acknowledgements                                                       18 G. Montavon, M. Rupp, V. Gobre, A. Vazquez-Mayagoitia,
                                                                                                                                                                                          K. Hansen, A. Tkatchenko, K.-R. Müller and
                                                                                                                We would like to thank the Stanford Computing Resources for               O. A. V. Lilienfeld, New J. Phys., 2013, 15, 095003.
                                                                                                                providing us with access to the Sherlock and Xstream GPU               19 K. T. Schütt, F. Arbabzadah, S. Chmiela, K. R. Müller and




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                nodes. Thanks to Steven Kearnes and Patrick Riley for early               A. Tkatchenko, 2016, arXiv preprint arXiv:1609.08259.
                                                                                                                discussions about the MoleculeNet concept. Thanks to Aarthi            20 R. T. McGibbon, A. G. Taube, A. G. Donchev, K. Siva,
                                                                                                                Ramsundar for help with diagram construction. Thanks to                   F. Hernández, C. Hargus, K.-H. Law, J. L. Klepeis and
                                                                                                                Zheng Xu for feedback on the MoleculeNet API. Thanks to                   D. E. Shaw, J. Chem. Phys., 2017, 147, 161725.
                                                                                                                Patrick Hop for contribution of the lipophilicity dataset to           21 D. Rogers and M. Hahn, J. Chem. Inf. Model., 2010, 50, 742–
                                                                                                                MoleculeNet. Thanks to Anthony Gitter and Johnny Israeli for              754.
                                                                                                                suggesting the addition of AuPRC for imbalanced datasets.              22 D. Duvenaud, D. Maclaurin, J. Aguilera-Iparraguirre,
                                                                                                                Thanks to Keri McKiernan for composing the tutorial of                    R. Gómez-Bombarelli, T. Hirzel, A. Aspuru-Guzik and
                                                                                                                preparing datasets. The Pande Group is broadly supported by               R. P. Adams, 2015, arXiv preprint arXiv:1509.09292.
                                                                                                                grants from the NIH (R01 GM062868 and U19 AI109662) as well            23 S. Kearnes, K. McCloskey, M. Berndl, V. Pande and P. Riley,
                                                                                                                as gi funds and contributions from Folding@home donors.                  2016, arXiv preprint arXiv:1603.00856.
                                                                                                                We acknowledge the generous support of Dr Anders G. Frøseth            24 G. A. Miller, Commun. ACM, 1995, 38, 39–41.
                                                                                                                and Mr Christian Sundt for our work on machine learning. B. R.         25 J. Deng, W. Dong, R. Socher, L.-J. Li, K. Li and L. Fei-Fei,
                                                                                                                was supported by the Fannie and John Hertz Foundation.                    CVPR09, 2009.
                                                                                                                                                                                       26 O. Russakovsky, J. Deng, H. Su, J. Krause, S. Satheesh, S. Ma,
                                                                                                                                                                                          Z. Huang, A. Karpathy, A. Khosla, M. Bernstein, A. C. Berg
                                                                                                                                                                                          and L. Fei-Fei, Int. J. Comput. Vis., 2015, 115, 211–252.
                                                                                                                References                                                             27 A. Krizhevsky, I. Sutskever and G. E. Hinton, NIPS
                                                                                                                                                                                          Proceedings, 2012.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                 1 J. Gasteiger and J. Zupan, Angew. Chem., Int. Ed., 1993, 32,        28 C. Szegedy, W. Liu, Y. Jia, P. Sermanet, S. Reed, D. Anguelov,
                                                                                                                   503–527.                                                               D. Erhan, V. Vanhoucke and A. Rabinovich, 2014, arXiv
                                                                                                                 2 J. Zupan and J. Gasteiger, Neural networks in chemistry and            preprint arXiv:1409.4842.
                                                                                                                   drug design, John Wiley & Sons, Inc., 1999.                         29 K. He, X. Zhang, S. Ren and J. Sun, 2015, arXiv preprint
                                                                                                                 3 A. Varnek and I. Baskin, J. Chem. Inf. Model., 2012, 52, 1413–         arXiv:1512.03385.
                                                                                                                   1437.                                                               30 DeepChem: Deep-learning models for Drug Discovery and
                                                                                                                 4 J. B. Mitchell, Wiley Interdiscip. Rev.: Comput. Mol. Sci., 2014,      Quantum         Chemistry,         http://github.com/deepchem/
                                                                                                                   4, 468–481.                                                            deepchem, accessed 2017-09-27.
                                                                                                                 5 J. Devillers, Neural networks in QSAR and drug design,              31 F. Pedregosa, G. Varoquaux, A. Gramfort, V. Michel,
                                                                                                                   Academic Press, 1996.                                                  B. Thirion, O. Grisel, M. Blondel, P. Prettenhofer, R. Weiss,
                                                                                                                 6 G. Schneider and P. Wrede, Prog. Biophys. Mol. Biol., 1998,            V. Dubourg, et al., J. Mach. Learn. Res., 2011, 12, 2825–2830.
                                                                                                                   70, 175–222.                                                        32 M. Abadi, A. Agarwal, P. Barham, E. Brevdo, Z. Chen,
                                                                                                                 7 Y. LeCun, Y. Bengio and G. Hinton, Nature, 2015, 521, 436–             C. Citro, G. S. Corrado, A. Davis, J. Dean and M. Devin,
                                                                                                                   444.                                                                   et al., 2016, arXiv preprint arXiv:1603.04467.
                                                                                                                 8 J. Schmidhuber, Neural Network, 2015, 61, 85–117.                   33 R. P. Sheridan, J. Chem. Inf. Model., 2013, 53, 783–790.
                                                                                                                 9 J. Ma, R. P. Sheridan, A. Liaw, G. E. Dahl and V. Svetnik, J.       34 E. E. Bolton, Y. Wang, P. A. Thiessen and S. H. Bryant, Annu.
                                                                                                                   Chem. Inf. Model., 2015, 55, 263–274.                                  Rep. Comput. Chem., 2008, 4, 217–241.
                                                                                                                10 B. Ramsundar, S. Kearnes, P. Riley, D. Webster,                     35 T. Wang, J. Xiao, T. O. Suzek, J. Zhang, J. Wang, Z. Zhou,
                                                                                                                   D. Konerding and V. Pande, 2015, arXiv preprint                        L. Han, K. Karapetyan, S. Dracheva, B. A. Shoemaker,
                                                                                                                   arXiv:1502.02072.                                                      E. Bolton, A. Gindulyte and S. H. Bryant, Nucleic Acids Res.,
                                                                                                                11 T. Unterthiner, A. Mayr, G. Klambauer, M. Steijaert,                   2012, 40, D400–D412.
                                                                                                                   J. Wenger, H. Ceulemans and S. Hochreiter, Deep Learning            36 S. Gražulis, D. Chateigner, R. T. Downs, A. Yokochi,
                                                                                                                   and Representation Learning Workshop (NIPS 2014), 2014.                M. Quirós, L. Lutterotti, E. Manakova, J. Butkus, P. Moeck
                                                                                                                12 I. Wallach, M. Dzamba and A. Heifets, 2015, arXiv preprint             and A. Le Bail, J. Appl. Crystallogr., 2009, 42, 726–729.
                                                                                                                   arXiv:1510.02855.                                                   37 C. R. Groom, I. J. Bruno, M. P. Lightfoot and S. C. Ward, Acta
                                                                                                                13 J. S. Delaney, J. Chem. Inf. Model., 2004, 44, 1000–1005.              Crystallogr., Sect. B: Struct. Sci., Cryst. Eng. Mater., 2016, 72,
                                                                                                                14 A. Lusci, G. Pollastri and P. Baldi, J. Chem. Inf. Model., 2013,       171–179.
                                                                                                                   53, 1563–1575.                                                      38 H. Berman, K. Henrick and H. Nakamura, Nat. Struct. Mol.
                                                                                                                15 D. L. Mobley, K. L. Wymer, N. M. Lim and J. P. Guthrie, J.             Biol., 2003, 10, 980.
                                                                                                                   Comput.-Aided Mol. Des., 2014, 28, 135–150.                         39 Quantum Machine, http://quantum-machine.org/datasets/,
                                                                                                                16 D. L. Mobley and J. P. Guthrie, J. Comput.-Aided Mol. Des.,            accessed 2017-09-27.
                                                                                                                   2014, 28, 711–720.                                                  40 D. Weininger, J. Chem. Inf. Comput. Sci., 1988, 28, 31–36.
                                                                                                                17 M. Rupp, A. Tkatchenko, K.-R. Müller and O. A. V. Lilienfeld,      41 L. C. Blum and J.-L. Reymond, J. Am. Chem. Soc., 2009, 131,
                                                                                                                   Phys. Rev. Lett., 2012, 108, 058301.                                   8732–8733.


                                                                                                                This journal is © The Royal Society of Chemistry 2018                                                      Chem. Sci., 2018, 9, 513–530 | 529
                                                                                                                                                                                                                                               View Article Online

                                                                                                                Chemical Science                                                                                                                  Edge Article


                                                                                                                42 R. Ramakrishnan, M. Hartmann, E. Tapavicza and                      62 G. W. Bemis and M. A. Murcko, J. Med. Chem., 1996, 39,
                                                                                                                   O. A. V. Lilienfeld, J. Chem. Phys., 2015, 143, 084111.                2887–2893.
                                                                                                                43 L. Ruddigkeit, R. V. Deursen, L. C. Blum and J.-L. Reymond,         63 G. Landrum, RDKit: Open-Source Cheminformatics Soware,
                                                                                                                   J. Chem. Inf. Model., 2012, 52, 2864–2875.                             http://www.rdkit.org/.




Open Access Article. Published on 31 October 2017. Downloaded on 3/16/2026 3:06:23 AM.
                                                                                                                44 R. Ramakrishnan, P. O. Dral, M. Rupp and O. A. V. Lilienfeld,       64 A. N. Jain and A. Nicholls, J. Comput.-Aided Mol. Des., 2008,
                                                                                                                   Sci. Data, 2014, 1, 140022.                                            22, 133–139.
                                                                                                                45 Experimental in vitro DMPK and physicochemical data on              65 T. Hastie, R. Tibshirani and J. Friedman, The Elements of
                                                                                                                   a set of publicly disclosed compounds.                                 Statistical Learning: Data Mining, Inference, and Prediction,
                                                                                                                46 S. G. Rohrer and K. Baumann, J. Chem. Inf. Model., 2009, 49,           Springer, 2009.
                                                                                                                   169–184.                                                            66 J. Davis and M. Goadrich, Proceedings of the 23rd
                                                                                                                47 AIDS Antiviral Screen Data, http://wiki.nci.nih.gov/display/           International Conference on Machine Learning, 2006.
                                                                                                                   NCIDTPdata/AIDS+Antiviral+Screen+Data, accessed 2017-               67 R. Gómez-Bombarelli, D. Duvenaud, J. M. Hernández-
                                                                                                                   09-27.                                                                 Lobato, J. Aguilera-Iparraguirre, T. D. Hirzel, R. P. Adams
                                                                                                                48 R. Wang, X. Fang, Y. Lu and S. Wang, J. Med. Chem., 2004, 47,          and A. Aspuru-Guzik, 2016, arXiv preprint arXiv:1610.02415.
                                                                                                                   2977–2980.                                                          68 J. D. Durrant and J. A. McCammon, J. Chem. Inf. Model.,
                                                                                                                49 R. Wang, X. Fang, Y. Lu, C.-Y. Yang and S. Wang, J. Med.               2011, 51, 2897–2903.
                                                                                                                   Chem., 2005, 48, 4111–4119.                                         69 C. Da and D. Kireev, J. Chem. Inf. Model., 2014, 54, 2555–
                                                                                                                50 Z. Liu, Y. Li, L. Han, J. Li, J. Liu, Z. Zhao, W. Nie, Y. Liu and      2561.
                                                                                                                   R. Wang, Bioinformatics, 2014, 31, 405–412.                         70 J. Behler and M. Parrinello, Phys. Rev. Lett., 2007, 98, 146101.
                                                                                                                51 G. Subramanian, B. Ramsundar, V. Pande and R. A. Denny, J.          71 J. S. Smith, O. Isayev and A. E. Roitberg, 2016, arXiv preprint
                                                                                                                   Chem. Inf. Model., 2016, 56, 1936–1949.                                arXiv:1610.08935.
                                                                                                                52 I. F. Martins, A. L. Teixeira, L. Pinheiro and A. O. Falcao, J.     72 L. Breiman, Mach. Learn., 2001, 45, 5–32.
                                                                                                                   Chem. Inf. Model., 2012, 52, 1686–1697.                             73 J. H. Friedman, Ann. Stat., 2001, 1189–1232.




            This article is licensed under a Creative Commons Attribution-NonCommercial 3.0 Unported Licence.
                                                                                                                53 Tox21 Challenge, http://tripod.nih.gov/tox21/challenge/,            74 B. Ramsundar, B. Liu, Z. Wu, A. Verras, M. Tudor,
                                                                                                                   accessed 2017-09-27.                                                   R. P. Sheridan and V. Pande, J. Chem. Inf. Model., 2017,
                                                                                                                54 A. M. Richard, R. S. Judson, K. A. Houck, C. M. Grulke,                57(8), 2068–2076.
                                                                                                                   P. Volarath, I. Thillainadarajah, C. Yang, J. Rathman,              75 S. J. Swamidass, C.-A. Azencott, T.-W. Lin, H. Gramajo,
                                                                                                                   M. T. Martin, J. F. Wambaugh, T. B. Knudsen,                           S.-C. Tsai and P. Baldi, J. Chem. Inf. Model., 2009, 49, 756–
                                                                                                                   J. Kancherla, K. Mansouri, G. Patlewicz, A. J. Williams,               766.
                                                                                                                   S. B. Little, K. M. Croon and R. S. Thomas, Chem. Res.             76 J. Gilmer, S. S. Schoenholz, P. F. Riley, O. Vinyals and
                                                                                                                   Toxicol., 2016, 29, 1225–1251.                                         G. E. Dahl, 2017, arXiv preprint arXiv:1704.01212.
                                                                                                                55 M. Kuhn, I. Letunic, L. J. Jensen and P. Bork, Nucleic Acids        77 J. Friedman, T. Hastie, R. Tibshirani, et al., Ann. Stat., 2000,
                                                                                                                   Res., 2016, 44, D1075–D41079.                                          28, 337–407.
                                                                                                                56 H. Altae-Tran, B. Ramsundar, A. S. Pappu and V. Pande,              78 C. Cortes and V. Vapnik, Mach. Learn., 1995, 20, 273–297.
                                                                                                                   2016, arXiv preprint arXiv:1611.03199.                              79 T. Chen and C. Guestrin, 2016, arXiv preprint
                                                                                                                57 Medical Dictionary for Regulatory Activities, http://                  arXiv:1603.02754.
                                                                                                                   www.meddra.org/, accessed 2017-09-27.                               80 S. Kearnes, B. Goldman and V. Pande, 2016, arXiv preprint
                                                                                                                58 K. M. Gayvert, N. S. Madhukar and O. Elemento, Cell Chem.              arXiv:1606.08793.
                                                                                                                   Biol., 2016, 23, 1294–1301.                                         81 I. I. Baskin, V. A. Palyulin and N. S. Zerov, J. Chem. Inf.
                                                                                                                59 A. V. Artemov, E. Putin, Q. Vanhaelen, A. Aliper, I. V. Ozerov         Comput. Sci., 1997, 37, 715–721.
                                                                                                                   and A. Zhavoronkov, bioRxiv, Biochem., 2016, 095653.                82 D. B. Kireev, J. Chem. Inf. Comput. Sci., 1995, 35, 175–180.
                                                                                                                60 P. A. Novick, O. F. Ortiz, J. Poelman, A. Y. Abdulhay and           83 O. Vinyals, S. Bengio and M. Kudlur, 2015, arXiv preprint
                                                                                                                   V. S. Pande, PLoS One, 2013, 8(11), e79568.                            arXiv:1511.06391.
                                                                                                                61 Aggregate Analysis of ClincalTrials.gov (AACT) Database,
                                                                                                                   http://www.ctti-clinicaltrials.org/aact-database,       accessed
                                                                                                                   2017-09-27.




                                                                                                                530 | Chem. Sci., 2018, 9, 513–530                                                         This journal is © The Royal Society of Chemistry 2018
