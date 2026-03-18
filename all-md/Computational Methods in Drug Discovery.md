1521-0081/66/1/334–395$25.00                                                                                                                       http://dx.doi.org/10.1124/pr.112.007336
PHARMACOLOGICAL REVIEWS                                                                                                                         Pharmacol Rev 66:334–395, January 2014
Copyright © 2013 by The American Society for Pharmacology and Experimental Therapeutics


                                                                   ASSOCIATE EDITOR: ERIC L. BARKER


                   Computational Methods in Drug Discovery
                                     Gregory Sliwoski, Sandeepkumar Kothiwale, Jens Meiler, and Edward W. Lowe, Jr.
                             Meiler Laboratory, Center for Structure Biology, Vanderbilt University, Nashville, Tennessee



          Abstract. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 336
       I. Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 336
          A. Position of Computer-Aided Drug Design in the Drug Discovery Pipeline . . . . . . . . . . . . . . . . . 337
          B. Ligand Databases for Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 339
              1. Preparation of Ligand Libraries for Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . 339
              2. Representation of Small Molecules as “SMILES” . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 340
              3. Small Molecule Representations for Modern Search Engines: InChIKey . . . . . . . . . . . . . . . 341
          C. Target Data Bases for Computer-Aided Drug Discovery/Design . . . . . . . . . . . . . . . . . . . . . . . . . . . 341
          D. Benchmarking Techniques of Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 342
      II. Structure-Based Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 342
          A. Preparation of a Target Structure. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 342
              1. Comparative Modeling . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 343
                 a. Template identification and alignment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 343
                 b. Model building. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 343
                 c. Model refinement and evaluation. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 345
                 d. Model data bases . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 345
                 e. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 345
              2. Binding Site Detection and Characterization . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 345
                 a. Geometric method . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 345
                 b. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 346
                 c. Energy-based approaches . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 346
                 d. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 346
                 e. Pocket matching . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 346
                  f. Molecular dynamics-based detection . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 346
                 g. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 347
          B. Representing Small Molecules and Target Protein for Docking Simulations . . . . . . . . . . . . . . . 347
          C. Sampling Algorithms for Protein-Ligand Docking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 347
              1. Systematic Methods . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 347
                 a. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 348
              2. Molecular Dynamics Simulations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 348
              3. Monte Carlo Search with Metropolis Criterion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 349
                 a. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 349
              4. Genetic Algorithms. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 350
                 a. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 350
              5. Incorporating Target Flexibility in Docking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 350
          D. Scoring Functions for Evaluation Protein-Ligand Complexes. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 350
              1. Force-Field or Molecular Mechanics-Based Scoring Functions . . . . . . . . . . . . . . . . . . . . . . . . . 350
              2. Empirical Scoring Functions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 351
              3. Knowledge-Based Scoring Function . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 351


   This work was supported by the National Science Foundation through the Office for Cyber Infrastructure Transformative Computational
Sciences Fellowship [OCI-1122919] (E.W.L.); the National Institutes of Health National Institute of Mental Health [Grant R01 MH090192] (to
the Meiler laboratory); the National Institutes of Health National Institute of General Medical Sciences [Grant R01 GM099842]; and the
National Institutes of Health National Institute of Diabetes and Digestive and Kidney Diseases [Grant R01 DK097376].
   Address correspondence to: Dr. Edward W. Lowe, Jr., Center for Structural Biology, 465 21st Ave South, BIOSCI/MRBIII, Room 5144A,
Nashville, TN 37232-8725. E-mail: edward.w.lowe@vanderbilt.edu
   dx.doi.org/10.1124/pr.112.007336

                                                                                               334
                                                            Computational Methods in Drug Discovery                                                                               335

             4. Consensus-Scoring Functions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 351
                a. Example application in computer-aided drug design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 351
         E. Structure-Based Virtual High-Throughput Screening . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 351
             1. Inhibitors of Hsp90. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 352
             2. Discovery of M1 Acetylcholine Receptor Agonists . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 352
         F. Atomic-Detail/High-Resolution Docking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 352
             1. Inhibitors of Casein Kinase by Hierarchical Docking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 352
             2. Discovery of Peroxisome Proliferator-Activated Receptor g Agonists . . . . . . . . . . . . . . . . . . . 353
             3. Discovery of Novel Serotonin Receptor Agonists . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 353
             4. Molecular Dynamics for High-Resolution Docking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 354
         G. Binding Site Characterization . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 355
             1. Helicase Inhibitor . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 356
         H. Pharmacophore Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 357
             1. Virtual Screening Using a Pharmacophore Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 357
             2. Multitarget Inhibitors Using Common Pharmacophore Models . . . . . . . . . . . . . . . . . . . . . . . . 358
             3. Dynamic Pharmacophore Models that Account for Protein Flexibility . . . . . . . . . . . . . . . . . . 358
          I. Automated De Novo Design of Ligands. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 358
             1. Example Application in Computer-Aided Drug Design. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 359
         J. Strategies for Important Classes of Drug Targets. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 360
    III. Ligand-Based Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 361
         A. Molecular Descriptors/Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 362
             1. Functional Groups . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 362
             2. Prediction of Psychochemical Properties . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 362
                a. Electronegativity and partial charge. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 363
                b. Polarizability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 364
                c. Octanol/water partition coefficient . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 364
             3. Converting Properties into Descriptors. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 365
                a. Binary molecular fingerprints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 365
                b. 2D description of molecular constitution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 365
                c. 3D Description of molecular configuration and conformation . . . . . . . . . . . . . . . . . . . . . . . 366
         B. Molecular Fingerprint and Similarity Searches . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 367
             1. Similarity Searches in LB-CADD . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 367
             2. Polypharmacology: Similarity Networks and Off-Target Predictions . . . . . . . . . . . . . . . . . . . 368
             3. Fingerprint Extensions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 368
         C. Quantitative Structure-Activity Relationship Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 369
             1. Multidimensional QSAR: 4D and 5D Descriptors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 369
             2. Receptor-Dependent 3D/4D-QSAR . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 369
             3. Linear Regression and Related Methods . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 370
             4. Nonlinear Models Using Machine Learning Algorithms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 370
             5. Quantitative Structure-Activity Relationship Application in Ligand-Based
                Computer-Aided Drug Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 371
         D. Selection of Optimal Descriptors/Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 374
         E. Pharmacophore Mapping . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 375
             1. Superimposing Active Compounds to Create a Pharmacophore . . . . . . . . . . . . . . . . . . . . . . . . 375
             2. Pharmacophore Feature Extraction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 376
             3. Pharmacophore Algorithms and Software Packages . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 376

ABBREVIATIONS: 3D, three dimensional; 11b-HSD1, 11b-hydroxysteroid dehydrogenase; ACD, Available Chemical Directory; ACE,
angiotensin-converting enzyme; ADMET, absorption, distribution, metabolism, and excretion and the potential for toxicity; ADR, adverse
drug reaction; ANN, artificial neural networks; CADD, computer-aided drug discovery/design; CK2, casein kinase 2; CPE, chemical
penetration enhancers; DMPK, drug metabolism and pharmacokinetics; GPCR, G-protein–coupled receptor; HCV, hepatitis C virus; HIV,
human immunodeficiency virus; HTS, high-throughput screening; ICM, internal coordinate mechanics; IN, integrase; KIC, kinematic closure;
LB-CADD, ligand-based CADD; LTA4H-h, human leukotriene A4 hydrolase; mAChR, M1 acetylcholine receptor; MAPK, mitogen-activated
protein kinase; MD, molecular dynamics; MDM, murine double minute; MIF, molecular-interaction field; MLR, multivariate linear regression
analysis; p38 MAPK, p38 mitogen-activated protein kinase; P450, cytochrome P450; PCA, principal component analysis; PEOE, partial
equalization of orbital electronegativity; PLA2, phospholipase A2; PLS, partial least squares analysis; PPAR, peroxisome proliferator-
activated receptor; QSAR, quantitative structure activity relationship; RCS, relaxed complex scheme; RDF, radical distribution functions; RI,
receptor independent; SB-CADD, structure-based CADD; SEA, similarity ensemble approach; SVM, support vector machine; VEGF, vascular
endothelial growth factor; vHTS, virtual-HTS.
336                                                                                       Sliwoski et al.

      IV. Prediction and Optimization of Drug Metabolism and Pharmacokinetics Properties
          Including Absorption, Distribution, Metabolism, Excretion, and the Potential for
          Toxicity Properties . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 379
          A. Compound Library Filters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 380
          B. Lead Improvement: Metabolism and Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 381
          C. Prediction of Human Ether-a-go-go Rrelated Gene Binding . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 382
          D. Drug Metabolism and Pharmacokinetics/Absorption, Distribution, Metabolism,
              and Excretion and the Potential for Toxicity Prediction Software Packages and Algorithms . . . 384
          E. Drug Metabolism and Pharmacokinetics/Absorption, Distribution, Metabolism,
              and Excretion and the Potential for Toxicity: Clinical Trial Prediction and Dosing . . . . . . . . 384
       V. Conclusions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 384
          References . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 386


   Abstract——Computer-aided drug discovery/design                                                  activity depending on its similarity/dissimilarity to
methods have played a major role in the development                                                previously known active ligands. We review widely
of therapeutically important small molecules for over                                              used ligand-based methods such as ligand-based phar-
three decades. These methods are broadly classified                                                macophores, molecular descriptors, and quantitative
as either structure-based or ligand-based methods.                                                 structure-activity relationships. In addition, important
Structure-based methods are in principle analogous                                                 tools such as target/ligand data bases, homology
to high-throughput screening in that both target and                                               modeling, ligand fingerprint methods, etc., necessary
ligand structure information is imperative. Structure-                                             for successful implementation of various computer-aided
based approaches include ligand docking, pharma-                                                   drug discovery/design methods in a drug discovery
cophore, and ligand design methods. The article                                                    campaign are discussed. Finally, computational methods
discusses theory behind the most important methods                                                 for toxicity prediction and optimization for favorable
and recent successful applications. Ligand-based                                                   physiologic properties are discussed with successful
methods use only ligand information for predicting                                                 examples from literature.


                                I. Introduction                                                    traditional HTS assays often require extensive develop-
                                                                                                   ment and validation before they can be used. Because
   On October 5, 1981, Fortune magazine published a
                                                                                                   CADD requires significantly less preparation time, ex-
cover article entitled the “Next Industrial Revolution:
                                                                                                   perimenters can perform CADD studies while the tra-
Designing Drugs by Computer at Merck” (Van Drie,
                                                                                                   ditional HTS assay is being prepared. The fact that both
2007). Some have credited this as being the start of
intense interest in the potential for computer-aided                                               of these tools can be used in parallel provides an ad-
drug design (CADD). Although progress was being made                                               ditional benefit for CADD in a drug discovery project.
in CADD, the potential for high-throughput screening                                                  For example, researchers at Pharmacia (now part of
(HTS) had begun to take precedence as a means for                                                  Pfizer) used CADD tools to screen for inhibitors of
finding novel therapeutics. This brute force approach                                              tyrosine phosphatase-1B, an enzyme implicated in dia-
relies on automation to screen high numbers of mole-                                               betes. Their virtual screen yielded 365 compounds, 127
cules in search of those that elicit the desired biologic                                          of which showed effective inhibition, a hit rate of nearly
response. The method has the advantage of requiring                                                35%. Simultaneously, this group performed a tradi-
minimal compound design or prior knowledge, and                                                    tional HTS against the same target. Of the 400,000
technologies required to screen large libraries have                                               compounds tested, 81 showed inhibition, producing a hit
become more efficient. However, although traditional                                               rate of only 0.021%. This comparative case effectively
HTS often results in multiple hit compounds, some of                                               displays the power of CADD (Doman et al., 2002).
which are capable of being modified into a lead and                                                CADD has already been used in the discovery of com-
later a novel therapeutic, the hit rate for HTS is often                                           pounds that have passed clinical trials and become novel
extremely low. This low hit rate has limited the usage                                             therapeutics in the treatment of a variety of diseases.
of HTS to research programs capable of screening large                                             Some of the earliest examples of approved drugs that
compound libraries. In the past decade, CADD has                                                   owe their discovery in large part to the tools of CADD
reemerged as a way to significantly decrease the num-                                              include the following: carbonic anhydrase inhibitor
ber of compounds necessary to screen while retaining                                               dorzolamide, approved in 1995 (Vijayakrishnan 2009);
the same level of lead compound discovery. Many com-                                               the angiotensin-converting enzyme (ACE) inhibitor
pounds predicted to be inactive can be skipped, and                                                captopril, approved in 1981 as an antihypertensive drug
those predicted to be active can be prioritized. This                                              (Talele et al., 2010); three therapeutics for the treatment of
reduces the cost and workload of a full HTS screen                                                 human immunodeficiency virus (HIV): saquinavir (ap-
without compromising lead discovery. Additionally,                                                 proved in 1995), ritonavir, and indinavir (both approved
                                                  Computational Methods in Drug Discovery                                                      337

in 1996) (Van Drie 2007); and tirofiban, a fibrinogen                      compounds, whether to increase its affinity or optimize
antagonist approved in 1998 (Hartman et al., 1992).                        drug metabolism and pharmacokinetics (DMPK) proper-
  One of the most striking examples of the possibilities                   ties including absorption, distribution, metabolism, ex-
presented from CADD occurred in 2003 with the search                       cretion, and the potential for toxicity (ADMET); (3) design
for novel transforming growth factor-b1 receptor kinase                    novel compounds, either by "growing" starting molecules
inhibitors. One group at Eli Lilly used a traditional HTS                  one functional group at a time or by piecing together
to identify a lead compound that was subsequently im-                      fragments into novel chemotypes. Figure 2 illustrates the
proved by examination of structure-activity relationship                   position of CADD in drug discovery pipeline.
using in vitro assays (Sawyer et al., 2003), whereas a                        CADD can be classified into two general categories:
group at Biogen Idec used a CADD approach involving                        structure-based and ligand-based. Structure-based
virtual HTS based on the structural interactions bet-                      CADD relies on the knowledge of the target protein
ween a weak inhibitor and transforming growth factor-                      structure to calculate interaction energies for all com-
b1 receptor kinase (Singh et al., 2003a). Upon the                         pounds tested, whereas ligand-based CADD exploits the
virtual screening of compounds, the group at Biogen Idec                   knowledge of known active and inactive molecules
identified 87 hits, the best hit being identical in structure              through chemical similarity searches or construction of
to the lead compound discovered through the traditional                    predictive, quantitative structure-activity relation (QSAR)
HTS approach at Eli Lilly (Shekhar 2008). In this si-                      models (Kalyaanamoorthy and Chen, 2011). Structure-
tuation, CADD, a method involving reduced cost and                         based CADD is generally preferred where high-resolution
workload, was capable of producing the same lead as a                      structural data of the target protein are available, i.e., for
full-scale HTS (Fig. 1) (Sawyer et al., 2003).                             soluble proteins that can readily be crystallized. Ligand-
                                                                           based CADD is generally preferred when no or little
A. Position of Computer-Aided Drug Design in the                           structural information is available, often for mem-
Drug Discovery Pipeline                                                    brane protein targets. The central goal of structure-
   CADD is capable of increasing the hit rate of novel                     based CADD is to design compounds that bind tightly to
drug compounds because it uses a much more targeted                        the target, i.e., with large reduction in free energy, im-
search than traditional HTS and combinatorial chem-                        proved DMPK/ADMET properties, and are target specific,
istry. It not only aims to explain the molecular basis of                  i.e., have reduced off-target effects (Jorgensen, 2010). A
therapeutic activity but also to predict possible deriva-                  successful application of these methods will result in
tives that would improve activity. In a drug discovery                     a compound that has been validated in vitro and in vivo
campaign, CADD is usually used for three major pur-                        and its binding location has been confirmed, ideally
poses: (1) filter large compound libraries into smaller                    through a cocrystal structure.
sets of predicted active compounds that can be tested                         One of the most common uses in CADD is the
experimentally; (2) guide the optimization of lead                         screening of virtual compound libraries, also known as




Fig. 1. Identical lead compounds are discovered in a traditional high-throughput screen and structure-based virtual high-throughput screen. I, X-ray
crystal structures of 1 and 18 bound to the ATP-binding site of the TbR-I kinase domain discovered using traditional high-throughput screening.
Compound 1, shown as the thinner wire-frame is the original hit from the HTS and is identical to that which was discovered using virtual screening.
Compound 18 is a higher affinity compound after lead optimization. II, X-ray crystal structure of compound HTS466284 bound to the TbRI active site.
This compound is identical to compound 1 in I but was discovered using structure-based virtual high-throughput screening.
338                                                                     Sliwoski et al.




Fig. 2. CADD in drug discovery/design pipeline. A therapeutic target is identified against which a drug has to be developed. Depending on the
availability of structure information, a structure-based approach or a ligand-based approach is used. A successful CADD campaign will allow
identification of multiple lead compounds. Lead identification is often followed by several cycles of lead optimization and subsequent lead identification
using CADD. Lead compounds are tested in vivo to identify drug candidates .




virtual high-throughput screening (vHTS). This allows                         compound or predicted biologic activity, or in the case
experimentalists to focus resources on testing com-                           of docking, the lowest energy scoring poses for each
pounds likely to have any activity of interest. In this                       ligand bound to the target of interest (Joffe, 1991).
way, a researcher can identify an equal number of hits                        Often initial hits are rescored and ranked using higher
while screening significantly less compounds, because                         level computational techniques that are too time
compounds predicted to be inactive with high confi-                           consuming to be applied to full-scale vHTS. It is im-
dence may be skipped. Avoiding a large population of                          portant to note that vHTS does not aim to identify
inactive compounds saves money and time, because the                          a drug compound that is ready for clinical testing, but
size of the experimental HTS is significantly reduced                         rather to find leads with chemotypes that have not
without sacrificing a large degree of hits. Ripphausen                        previously been associated with a target. This is not
et al. (2010) note that the first mention of vHTS was in                      unlike a traditional HTS where a compound is gen-
1997 (Horvath, 1997) and chart an increasing rate of                          erally considered a hit if its activity is close to 10 mM.
publication for the application of vHTS between 1997 and                      Through iterative rounds of chemical synthesis and
2010. They also found that the largest fraction of hits has                   in vitro testing, a compound is first developed into a
been obtained for G-protein-coupled receptors (GPCRs)                         “lead” with higher affinity, some understanding of
followed by kinases (Ripphausen et al., 2010).                                its structure-activity-relation, and initial tests for DMPK/
   vHTS comes in many forms, including chemical sim-                          ADMET properties. Only after further iterative rounds of
ilarity searches by fingerprints or topology, selecting                       lead-to-drug optimization and in vivo testing does a
compounds by predicted biologic activity through QSAR                         compound reach a clinically appropriate potency and
models or pharmacophore mapping, and virtual docking                          acceptable DMPK/ADMET properties (Jorgensen,
of compounds into target of interest, known as structure-                     2004). For example, the literature survey performed
based docking (Enyedy and Egan, 2008). These methods                          by Ripphausen et al. (2010) revealed that a majority of
allow the ranking of “hits” from the virtual compound                         successful vHTS applications identified a small number of
library for acquisition. The ranking can reflect a property                   hits that are usually active in the micromolar range, and
of interest such as percent similarity to a query                             hits with low nanomolar potency are only rarely identified.
                                        Computational Methods in Drug Discovery                                       339

   The cost benefit of using computational tools in the        designs including general libraries that can be used to
lead optimization phase of drug development is sub-            screen against any target, focused libraries that are de-
stantial. Development of new drugs can cost anywhere in        signed for a family of related targets, and targeted
the range of 400 million to 2 billion dollars, with syn-       libraries that are specifically designed for a single
thesis and testing of lead analogs being a large contrib-      target (Takahashi et al., 2011).
utor to that sum (Basak, 2012). Therefore, it is beneficial       General libraries can be constructed using a variety
to apply computational tools in hit-to-lead optimization       of computational and combinatorial tools. Early systems
to cover a wider chemical space while reducing the num-        used molecular formula as the only constraint for
ber of compounds that must be synthesized and tested in        structure generation, resulting in all possible structures
vitro. The computational optimization of a hit compound        for a predetermined limit in the number of atoms. As
can involve a structure-based analysis of docking poses        comprehensive computational enumeration of all chemical
and energy profiles for hit analogs, ligand-based screen-      space is and will remain infeasible, additional restrict-
ing for compounds with similar chemical structure or           ions are applied. Typically, chemical entities difficult to
improved predicted biologic activity, or prediction of fav-    synthesize or known/expected to cause unfavorable
orable DMPK/ADMET properties. The comparably low               DMPK/ADMET properties are excluded. Fink et al. pro-
cost of CADD compared with chemical synthesis and              posed a generation method for the construction of virtual
biologic characterization of compounds make these              libraries that involved the use of connected graphs
methods attractive to focus, reduce, and diversify the         populated with C, N, O, and F atoms and pruned based
chemical space that is explored (Enyedy and Egan, 2008).       on molecular structure constraints and the removal of
   De novo drug design is another tool in CADD methods,        unstable structures. The final data base proposed with
but rather than screening libraries of previously synthe-      this method is called the GDB (Generated a DataBase)
sized compounds, it involves the design of novel com-          and contains 26.4 million chemical structures that have
pounds. A structure generator is needed to sample              been used for vHTS (Fink et al., 2005; Fink and
the space of chemicals. Given the size of the search           Reymond, 2007). A more recent variation of this data
space (more than 1060 molecules) (Bohacek et al., 1996)        base called GDB-13 includes atoms C, N, O, S, and Cl (F
heuristics are used to focus these algorithms on mo-           is not included in this variation to accelerate computa-
lecules that are predicted to be highly active, readily        tion) and contains 970 million compounds (Blum and
synthesizable, devoid of undesirable properties, often         Reymond, 2009).
derived from a starting scaffold with demonstrated                Most frequently, vHTS focuses on drug-like molecules
activity, etc. Additionally, effective sampling strat-         that have been synthesized or can be easily derived from
egies are used while dealing with large search spaces          already available starting material. For this purpose
such as evolutionary algorithms, metropolis search,            several small molecule data bases are available that
or simulated annealing (Schneider et al., 2009). The           provide a variety of information including known/available
construction algorithms are generally defined as either        chemical compounds, drugs, carbohydrates, enzymes,
linking or growing techniques. Linking algorithms              reactants, and natural products (Ortholand and Ganesan,
involve docking of small fragments or functional groups        2004; Song et al., 2009). Some widely used data bases are
such as rings, acetyl groups, esters, etc., to particular      listed in Table 1.
binding sites followed by linking fragments from                  1. Preparation of Ligand Libraries for Computer-
adjacent sites. Growing algorithms, on the other hand,         Aided Drug Design. Ligand libraries are often con-
begin from a single fragment placed in the binding site        structed by enriching ligands for drug likeness or certain
to which fragments are added, removed, and changed to          desirable physiochemical properties suitable for the
improve activity. Similar to vHTS, the role of de novo         target of interest. Even with rapid docking algorithms,
drug design is not to design the single compound with          docking millions of compounds requires considerable
nanomolar activity and acceptable DMPK/ADMET prop-             resources, and time can be saved through the elimination
erties but rather to design a lead compound that can be        of non-drug like, unstable, or unfavorable compounds.
subsequently improved.                                         Drug likeness is commonly evaluated using Lipinski’s
                                                               rule of five (Lipinski et al., 2001), which states that in
B. Ligand Databases for Computer-Aided                         general, an orally active drug should have no more
Drug Design                                                    than one violation of the following criteria: (1) max-
   Virtual HTS uses high-performance computing to              imum of five hydrogen bond donors, (2) no more than
screen large chemical data bases and prioritize com-           10 oxygen and nitrogen atoms; (3) molecular mass of
pounds for synthesis. Current hardware and algorithms          less than 500 Da; and (4) an octanol-water partition
allow structure-based screening of up to 100,000 mole-         coefficient of not greater than five. If two or more of
cules per day using parallel processing clusters (Agarwal      the conditions are violated, poor adsorption can be ex-
and Fishwick, 2010). To perform a virtual screen, how-         pected. Similarly, polar molecular surface is also used as
ever, a virtual library must be available for screening.       a determinant for oral absorption and brain penetration
Virtual libraries can be acquired in a variety of sizes and    (Kelder et al., 1999). It is a common practice to filter
340                                                               Sliwoski et al.

                                                                  TABLE 1
   Widely used chemical compound repositories along with content information about class of compounds they host and the size of repositories
                       Database                                                           Type                                        Size

 PubChem (Wheeler et al., 2006)                                  Biologic activities of small molecules                          ;40,000,000
 Accelrys Available Chemicals Directory (ACD)                    Consolidated catalog from major chemical suppliers               ;7,000,000
   (Accelrys, 2012)
 PDBeChem (Dimitropoulos, 2006)                                  Ligands and small molecules referred in PDB                          14,572
 Zinc (Irwin and Shoichet, 2005)                                 Annotated commercially available compounds                      ;21,000,000
 LIGAND (Goto et al., 2002)                                      Chemical compounds with target and reactions data                    16,838
 DrugBank (Wishart et al., 2006)                                 Detailed drug data with comprehensive drug target                     6711
                                                                   information
 ChemDB (Chen et al., 2005, 2007)                                Annotated commercially available molecules                        ;5,000,000
 WOMBAT Data base (World of Molecular BioAcTivity)               Bioactivity data for compounds reported in medicinal                 331,872
   (Ekins et al., 2007; Hristozov et al., 2007)                    chemistry journals
 MDDR (MDL Drug Data Report)                                     Drugs under development or released; descriptions of                 180,000
   (Hristozov et al., 2007)                                        therapeutic
 3D MIND (Mandal et al., 2009).                                  Molecules with target interaction and tumor cell line                100,000
                                                                   screen data


molecules based on predicted DMPK/ADMET properties                       conventionally assumes that hydrogens make up the
before initializing a vHTS campaign. Ligand-based meth-                  remainder of an atom’s lowest normal valence. All non-
ods to predict DMPK/ADMET properties use statistical                     hydrogen atoms are represented by their atomic sym-
and learning approaches, molecular descriptors, and ex-                  bols enclosed in square brackets. Atoms may also be
perimental data to model biologic processes such as oral                 listed without square brackets, implying the presence of
bioavailability, intestinal absorption/permeability, half-               hydrogens. Formal charges are specifically assigned as
life time, distribution in human blood plasma, etc.                      + or 2 followed by an optional digit inside the ap-
   Compound libraries are often enriched for a particular                propriate brackets. Aromatic atoms are specified using
target or family of targets. Physiochemical filters de-                  the lowercase atomic symbols. Single bonds, double
rived from observed ligand-target complexes are used for                 bonds, triple bonds, and aromatic bonds are denoted by
enriching a library with compounds that satisfy specific                 “-,” “=,” “#,” and “:,” respectively. Branched systems are
geometric or physicochemical constraints. Such libraries                 specified by enclosing them in parentheses. Cyclic struc-
are prepared by searching for ligands that are similar                   tures are represented by breaking a ring at a single or
to known active ligands (Orry et al., 2006; Harris                       aromatic bond and numbering the atoms on either side of
et al., 2011). Several target-specific libraries exist                   the break with a number. For example, cyclohexane is
in Cambridge Structure Data base like the kinase-                        represented with the SMILES string C1CCCCC1. Dis-
biased, GPCR-biased, ion channel-biased sets, etc. In                    connected compounds are separated by a period, and ionic
addition, a small molecule library requires prepara-                     bonds are considered disconnected structures with com-
tions such as conformational sampling and assigning                      plimentary formal charges (Weininger, 1988).
proper stereo isometric and protonation state (Cavasotto                    SMILES algorithms are capable of detecting most
and Phatak, 2011; Anderson, 2012). Molecules are                         aromatic compounds with an extended version of Huckel’s
flexible in solvent environment and hence represen-                      rule (all atoms in the ring must be sp2 hybridized and
tation of conformational flexibility is an important                     the number of available p electrons must satisfy 4N + 2)
aspect of molecular recognition. Often conformations                     (Weininger and Stermitz, 1984). Therefore, aromaticity
of protein and ligand are precomputed using simula-                      does not necessarily need to be defined beforehand. How-
tion or knowledge-based methods (Liwo et al., 2008;                      ever, tautomeric structures must be explicitly specified
Foloppe and Chen, 2009).                                                 as separate SMILES strings. There are no SMILES
   2. Representation of Small Molecules as “SMILES”.                     definitions for tautomeric bonds or mobile hydrogens.
Development and efficient use of ligand data bases                       SMILES was designed to have good human readability
require universally applicable methods for the virtual                   as a molecular file format. However, there are usually
representation of small molecules. SMILES (Simplified                    many different but equally valid SMILES descriptions
Molecular Input Line System) (Wiswesser, 1985) was                       for the same structure. It is most commonly used for
developed as an unambiguous and reproducible method                      storage and retrieval of compounds across multiple
for computationally representing molecules. It was                       computer platforms.
developed as an improvement over the Wiswesser Line                         SMARTS (SMILES ARbitrary Target Specification)
Notation (Wiswesser, 1954), which had a cumbersome                       is an extension of SMILES that allows for variability
set of rules, but was a preferred method due to the re-                  within the represented molecular structures. This pro-
presentation of molecular structure as a linear string of                vides substructure search functionality to SMILES. In
symbols that could be efficiently read and stored by                     addition to the SMILES naming conventions, SMARTS
computer systems.                                                        includes logical operators, such as "AND" (&), "OR" (,),
   Commonly, SMILES does not explicitly encode                           and "NOT" (!), and special atomic and bond symbols
hydrogen atoms (hydrogen-suppressed graph) and                           that provide a level of flexibility to chemical names. For
                                        Computational Methods in Drug Discovery                                        341

example, in SMARTS notation, [C,N] represents an atom          C. Target Data Bases for Computer-Aided
that can be either an aliphatic carbon or an aliphatic ni-     Drug Discovery/Design
trogen, and the symbol ";" will match any bond type               The knowledge of the structure of the target protein
(Daylight Chemical Information Systems, 2008).                 is required for structure-based CADD. The Protein
   3. Small Molecule Representations for Modern                Data Bank (PDB) (2013), established in 1971 at the
Search Engines: InChIKey. InChI (International                 Brookhaven National Laboratory, and the Cambridge
Chemical Identifier) was released in 2005 as an open           Crystallographic Data Center, are among the most com-
source structure representation algorithm that is meant        monly used data bases for protein structure. PDB cur-
to unify searches across multiple chemical data bases          rently houses more than 81,000 protein structures, the
using modern internet search engines. It is maintained         majority of which have been determined using X-ray
by the InChI Trust (http://www.inchi-trust.org) and            crystallography and a smaller set determined using
currently supports chemical elements up to 112                 NMR spectroscopy. When an experimentally deter-
(InChITRUST, 2013). The purpose of InChI and the               mined structure of a protein is not available, it is often
hash-key version InChIKey is to provide a nonpropri-           possible to create a comparative model based on the ex-
etary machine-readable code unique for all chemical            perimental structure of a related protein. Most fre-
structures that can be indexed by major search engines         quently the relation is based in evolution that introduced
such as Google without any alteration. By use of this          the term "homology model." The Swiss-Model server is
                                                               one of the most widely used web-based tools for homology
protocol, researchers can search for chemicals in
                                                               modeling (Arnold et al., 2006). Initially, static protein
a routine and straightforward manner. Before the
                                                               structures were used for all structure-based design
development of INChI, chemical searches spanning
                                                               methods. However, proteins are not static structures
multiple data bases using typical search engines
                                                               but rather exist as ensembles of different conforma-
were unreliable. Different systems have their own              tional states. The protein fluctuates through this
proprietary identification method for indexing chem-           ensemble depending on the relative free energies of
icals, SMILES-based searches are also insufficient,            each of these states, spending more time in conforma-
because different data bases have adopted their own            tions of lower free energy. Ligands are thought to
unique SMILES.                                                 interact with some conformations but not others, thus
   InChI is made up of several layers that represent           stabilizing conformational populations in the ensem-
different classes of structural information. The first         ble. Therefore, docking compounds into a static protein
two layers contain only general information, including         structure can be misleading, as the chosen conformation
the chemical formula and connections. More specific            may not be representative of the conformation capable
conformational information such as stereochemistry,            of binding the ligand. Recently, it has become state of
tautomerism, and isotopic information is represented           the art to use additional computational tools such as
in additional optional layers. Bonds between atoms can         molecular dynamics and molecular mechanics to simu-
be partitioned into up to three sublayers depending on         late and evaluate a protein’s conformational space. Con-
the level of specification desired. These layers represent     formational sampling provides a collection of snapshots
all bonds to nonbridging hydrogen atoms, immobile hy-          that can be used in place of a single structure that re-
drogen atoms, and mobile hydrogen atoms, respectively.         flect the breadth of fluctuations the ligand may encounter
The InChI algorithm includes six normalization rules           in vivo. This approach was proven to be invaluable in
that apply qualities such as variable protonation and          CADD by Schames et al. (2004) in the 2004 identification
identification of tautomeric patterns and resonances to        of novel HIV integrase inhibitors (Durrant and McCam-
                                                               mon, 2010). Some methods, such as ROSETTALIGAND
achieve a unique and consistent chemical representa-
                                                               (Meiler and Baker, 2006), are capable of incorporating
tion (InChITRUST, 2013).
                                                               protein flexibility during the actual docking procedure,
   InChIKey is a hash-key version of InChI that generates
                                                               omitting the need for snapshot ensembles.
two blocks using a truncated SHA-256 cryptographic hash
                                                                  The collection of events that occurs when a ligand binds
function. This allows the keys to contain a fixed length of
                                                               a receptor extends far beyond the noncovalent interac-
27 characters with high collision resistance (minimal          tions between ligand and protein. Desolvation of ligand
chance of two different molecules having the same hash         and binding pocket, shifts in the ligand and protein con-
key). Use of InChIKeys to search multiple data base with       formational ensembles, and reordering of water molecules
typical search engines was tested, and the incidence of        in the binding site all contribute to binding free energies.
false-positive hits was low (Southan, 2013). Publically        Consideration of water molecules as an integral part of
available web applets are available that allow chemists        binding sites is necessary for key mechanistic steps and
to draw molecules and automatically search the web             binding (Levitt and Park, 1993; Ball, 2008). These water
using an automatically calculated InChIKey (http://www.        molecules shift the free energy change of ligand binding
chemspider.com/StructureSearch.aspx).                          by either facilitating certain noncovalent interactions
342                                                    Sliwoski et al.

between the ligand and protein or by being displaced            The present review covers various established
into more favorable direct interactions between the          structure-based and ligand-based CADD methods fol-
ligand and protein, causing an overall change in free        lowed by a section on CADD methods in ADMET profile
energy upon binding (Ladbury, 1996; Li and Lazaridis,        prediction. The applications of various methods discussed
2007). Improvements in computational resources allow         in the manuscript are illustrated with recent studies.
inclusion of better representations of physiochemical        We prioritize studies that concluded in compounds
interactions in computational methods to increase their      that were at least tested in vivo and often entered
accuracies (de Beer et al., 2010).                           clinical trials.

D. Benchmarking Techniques of Computer-Aided
Drug Design                                                              II. Structure-Based Computer-Aided
   Effective benchmarks are essential for assessment of                              Drug Design
performance and accuracy of CADD algorithms. Design
                                                                Structure-based computer-aided drug design (SB-
of the benchmark in terms of number and type of target       CADD) relies on the ability to determine and analyze
proteins, size, and composition of active and inactive       3D structures of biologic molecules. The core hypothesis
chemicals, and selection of quality measures play a          of this approach is that a molecule’s ability to interact
key role when comparing new CADD methods with                with a specific protein and exert a desired biologic effect
existing ones. Scientific benchmarks usually involve         depends on its ability to favorably interact with a
screening a library of compounds that include a subset       particular binding site on that protein. Molecules that
of known actives combined with known inactive com-           share those favorable interactions will exert similar bio-
pounds and then evaluating the number of known               logic effects. Therefore, novel compounds can be eluci-
actives that were identified by the CADD technique           dated through the careful analysis of a protein’s binding
used (Stumpfe et al., 2012).                                 site. Structural information about the target is a pre-
   Performance is commonly reported by correlating pre-      requisite for any SB-CADD project. Scientists have been
dicted activities with experimentally observed activities    using a target protein’s structure to aid in drug discovery
through the use of receiver operating characteristic         since the early 1980s (NIH-structure based). Since then,
curves. These curves plot the number of true positive        SB-CADD has become a commonly used drug discovery
predictions on the y-axis versus the false-positive pre-     technique thanks to advances in genomics and proteo-
dictions on the x-axis. A random predictor would result      mics that have led to the discovery of a large number of
in a plot of a line with a slope of 1, whereas curves with   candidate drug targets (Bambini and Rappuoli, 2009;
high initial slopes above this line represent increasing     Lundstrom, 2011). Extensive use of biophysical techni-
performance scores for the method tested (Cleves and         ques such as X-ray crystallography and NMR spectros-
Jain, 2006; Hristozov et al., 2007). Receiver operating      copy has led to the elucidation of a number of 3D
characteristic curves are therefore analyzed by de-          structures of human and pathogenic proteins. For ex-
termining the area under the curve, positive predictive      ample, the PDB has over 81,000 protein structures,
value—the ratio of true positives in a subset selected in    whereas data bases such as PDBBIND (Wang et al.,
a vHTS screen, or enrichment—a benchmark that nor-           2004) and protein ligand data base house 5,671 and 129
malizes positive predictive value by the background          (as of 2003) ligand-protein cocrystal structures, respec-
ratio of positives in the dataset.                           tively. Drug discovery campaigns leveraging target struc-
   For structure-based CADD, it is now common also to        ture information have sped up the discovery process and
include decoy molecules that further test a technique’s      have led to the development of several clinical drugs. A
ability to discern actives from inactives at high resolu-    prerequisite for the drug discovery process is the ability
tion. Irwin et al. (2008) created the Directory of Useful    to rapidly determine potential binders to the target of
Decoys (DUD) dataset designed for high-resolution bench-     biologic interest. Computational methods in drug dis-
marking. It includes experimental data for approximately     covery allow rapid screening of a large compound library
3000 ligands covering up to 40 different targets and a set   and determination of potential binders through
of carefully chosen decoys (Huang et al., 2006). These       modeling/simulation and visualization techniques.
decoys were designed to resemble positive ligands
physically but not topologically (Irwin, 2008). These        A. Preparation of a Target Structure
decoys, however, are not experimentally validated and          A target structure experimentally determined through
are only postulated to be “inactive” against the targets.    X-ray crystallography or NMR techniques and deposited
Good and Oprea (2008) developed clustered versions of        in the PDB is the ideal starting point for docking.
DUD with added datasets from sources such as WOMBAT          Structural genomics has accelerated the rate at which
to avoid challenges in enrichment comparisons between        target structures are being determined. In the absence
methods due to different parameters and limited di-          of experimentally determined structures, several suc-
versity (Good and Oprea, 2008).                              cessful virtual screening campaigns have been reported
                                        Computational Methods in Drug Discovery                                        343

based on comparative models of target proteins (Becker         been demonstrated that combination of multiple tem-
et al., 2006; Warner et al., 2006; Budzik et al., 2010).       plates can improve comparative models by leveraging
Efforts have also been made to incorporate information         well-determined regions that are mutually exclusive
about binding properties of known ligands back into com-       (Rai and Fiser, 2006). Template selection is key for suc-
parative modeling process (Evers et al., 2003; Evers and       cessful homology modeling. Careful consideration should
Klebe, 2004).                                                  be given to alignment length, sequence identity, resolution
   Success of virtual screening is dependent upon the          of template structure, and consistency of secondary
amount and quality of structural information known             structure between target and templates.
about both the target and the small molecules being               b. Model building. Gaps or insertions in the original
docked. The first step is to evaluate the target for the       sequence alignment occur most frequently outside sec-
presence of an appropriate binding pocket (Hajduk et al.,      ondary structure elements and lead to chain breaks
2005; Fauman et al., 2011). This is usually done through       (gaps and insertions) and missing residues (gaps) in the
the analysis of known target-ligand cocrystal structures       initial target protein model. Modeling these missing re-
or using in silico methods to identify novel binding sites     gions involves connecting the anchor residues, which
(Laurie and Jackson, 2006).                                    are the N- or C-terminal residues of protein segments on
   1. Comparative Modeling. Advances in biophysical            either side of the missing region. Two broad classes of
techniques. such as X-ray crystallography and NMR              loop-modeling methods exist: (1) knowledge-based meth-
techniques. have led to increasing availability of protein     ods and (2) de novo methods. Knowledge-based methods
structures. This has allowed use of structural infor-          use loops from protein structures that have approxi-
mation to guide drug discovery. In the absence of ex-          mately the same anchors as found in target models.
perimental structures, computational methods are used          Loops from such structures are applied to the target
to predict the 3D structure of target proteins. Compar-        structure. De novo methods generate a large number
ative modeling is used to predict target structure based       of loop conformations and use energy functions to judge
on a template with a similar sequence, leveraging that         the quality of predicted loops (Hillisch et al., 2004). Both
protein structure is better conserved than sequence,           methods, however, solve the “loop closure” problem,
i.e., proteins with similar sequences have similar             i.e., identifying low-energy loop conformations from a
structures. Homology modeling is a specific type of com-       large conformational sample space that justify the struc-
parative modeling in which the template and target             tural restraint of connecting the two anchor points. Cyclic
proteins share the same evolutionary origin. Compara-          coordinate descent (Canutescu and Dunbrack, 2003) and
tive modeling involves the following steps: (1) identifica-    kinematic closure (KIC) (Mandell et al., 2009) algorithms
tion of related proteins to serve as template structures,      optimally search for conformations that satisfy con-
(2) sequence alignment of the target and template              straints for loop closure in a target structure. Cyclic
proteins, (3) copying coordinates for confidently aligned      coordinate descent iteratively changes dihedral angles
regions, (4) constructing missing atom coordinates of          one at a time such that a distance constraint between
target structure, and (5) model refinement and evalu-          anchor residues is satisfied (Canutescu and Dunbrack,
ation. Figure 3 illustrates the steps involved in com-         2003). The KIC algorithm derives from kinematic meth-
parative modeling. Several computer programs and web           ods that allow geometric analysis of possible conforma-
servers exist that automate the comparative modeling           tions of a system of rigid objects connected by flexible
process e.g., PSIPRED (Buchan et al., 2010) and                joints. The KIC algorithm generates a Fourier polynomial
MODELER (Marti-Renom et al., 2000).                            in N variables for a system of N rotatable bonds by ana-
   a. Template identification and alignment. In the            lyzing bond lengths and bond angles constraints (Coutsias
first step, the target sequence is used as a query for the     and Seok, 2004). Atom coordinates of the loop are then
identification of template structures in the PDB.              determined using the polynomial equation.
Templates with high sequence similarity can be deter-             The loop modeling step can be affected by two classes
mined by a straightforward PDB-BLAST search (Altschul          of errors: scoring function errors and insufficient sam-
et al., 1990). More sophisticated fold recognition methods     pling. The former arises when nonnative conformations
are available if PDB-BLAST does not yield any hits             are assigned better scores. Confidence in scoring can be
(Kelley and Sternberg, 2009; Soding and Remmert, 2011).        improved by scoring with different functions, assuming
Search for template structure is followed by sequence          that true native conformation will likely be best ranked
alignment using methods like ClustalW (Thompson et al.,        across multiple scoring methods. Insufficient sampling
1994), which is a multiple sequence alignment tool. For        arises when near native conformations are not sampled.
closely related protein structures, structurally conserved     Sufficient sampling can be achieved by running multiple
regions are identified and used to build the comparative       independent simulations to establish convergence.
model. Construction and evaluation of multiple compar-            The next step in comparative modeling is prediction of
ative models from multiple good-scoring sequence align-        side-chain conformations. A statistical clustering of ob-
ments improve the quality of the comparative model             served side-chain conformations in PDB, called a rotamer
(Chivian and Baker, 2006; Misura et al., 2006). It has         library, is used in most side-chain construction methods
344                                                        Sliwoski et al.




                                      Fig. 3. Steps in homology model building process.




(Krivov et al., 2009). Methods such as dead-end eli-               Binding pockets in homology models or even crystal
mination (Desmet et al., 1992) implemented in SCRWL              structures are often not amenable for ligand docking
(Dunbrack and Karplus, 1993; Dunbrack and Karplus,               because of insufficient accuracy. Ligand information
1994; Bower et al., 1997) and Monte Carlo searches               has been used to improve comparative models. Tanrikulu
(Rohl et al., 2004) are used for side-chain conformation         et al. (2009) and Tanrikulu and Schneider (2008) used
sampling. Dead-end elimination imposes conditions to             a pseudoreceptor modeling method to improve a
identify rotamers that cannot be members of global mi-           homology model of human histamine H 4 receptor.
nimum energy conformation. For example, the algorithm            Pseudoreceptor methods map binding pockets around
prunes a rotamer a if a second rotamer b exists, such that       one or more reference ligands by capturing their
lowest energy conformation containing a is greater than          shape and interactions with the target. Conformation
highest energy conformations containing b. The SCRWL             snapshots of the homology model were obtained by
algorithm evaluates steric interactions between side             MD simulation, and pocket-forming coordinates were
chains through the use of a backbone-dependent rotamer           extracted. Binding pockets of MD frames that matched
library that expresses frequency of rotamers as a function       pseudoreceptor were prioritized for virtual screening.
of dihedral angles f and c. Monte Carlo algorithms search        Hits from virtual screening were tested experimentally,
the side-chain conformational space stochastically using         and two compounds with diverse chemotypes ex-
the Metropolis criterion to guide the search into energetic      hibited pKi . 4 (Tanrikulu and Schneider, 2008;
minima.                                                          Tanrikulu et al., 2009). Katritich et al. (2010) used a
                                       Computational Methods in Drug Discovery                                       345

combined homology modeling and ligand-guided back-            SWISS-MODEL repository contains annotated 3D pro-
bone ensemble receptor optimization algorithm (LiB-           tein models generated by homology modeling of all se-
ERO) for prediction of a protein-ligand complex in CASP       quences in SWISS-PROT (Kiefer et al., 2009). As of May
experiments. The approach was identified as the best          2012, SWISS-MODEL contained 3.2 million entries for
in that it identified 40% of the 70 contacts that the         2.2 million unique sequences in UNIPROT data base.
antagonist ZM241385 makes with adenosine A2a                  MODBASE is organized into datasets of models for
receptor (PDB:3EML). In LiBERO, framework mul-                specific projects, which include datasets of 9 archaeal
tiple models are generated and normal mode analysis is        genomes, 13 bacterial genomes, and 18 eukaryotic ge-
used to generate backbone conformation ensembles.             nomes. Together with other datasets, MODBASE cur-
Conformers are selected according to docking perfor-          rently houses 5.2 million subdomain models across 1.6
mance through an iterative process of model building          million unique protein sequences (Pieper et al., 2009).
and docking (Katritch et al., 2010). Ligand information-         e. Example application in computer-aided drug design.
assisted homology modeling is contingent on (1) avail-        Park et al. (2009) used homology model of Cdc25A
ability of high-affinity ligands and (2) availability of      phosphatases, a drug target for cancer therapy, to id-
structurally close homologs to ensure good quality            entify novel inhibitors. The crystal structure of protein
initial homology model.                                       Cdc25B served as a template to generate structural
   c. Model refinement and evaluation. Atomic models          models of Cdc25A. Docking of a library of 85,000 com-
are refined by introducing ideal bond geometries and          pounds led to the discovery of structurally diverse com-
by removing unfavorable contacts introduced by the ini-       pounds with IC50 values ranging from 0.8 to 15 mM.
tial modeling process. Refinement involves minimizing            2. Binding Site Detection and Characterization.
models using techniques such as molecular dynamics            Protein-ligand interaction is a prerequisite for drug
(Raval et al., 2012), Monte Carlo Metropolis minimiza-        activity. Often possible binding sites for small mole-
tion (Misura and Baker, 2005), or genetic algorithms          cules are known from cocrystal structures of the target
(Xiang, 2006). For example, the ROSETTA refinement            or a closely related protein with a natural or nonnatural
protocol fixes bond lengths and angles at ideal values        ligand. In the absence of a cocrystal structure, muta-
and removes steric clashes in an initial low-resolution       tional studies can pinpoint ligand binding sites. How-
step. ROSETTA then minimizes energy as a function             ever, the ability to identify putative high-affinity
of backbone torsional angles f, c, and v using a Monte        binding sites on proteins is important if the binding
Carlo minimization strategy (Misura and Baker,                site is unknown or if new binding sites are to be iden-
2005). Molecular dynamics-based refinement techniques         tified, e.g., for allosteric molecules. Computational meth-
have been used widely as refinement strategy in drug          ods like POCKET, SURFNET, Q-SITEFINDER, etc.
design-oriented homology models (Serrano et al., 2006;        (Laurie and Jackson, 2006; Henrich et al., 2010) are often
Li et al., 2008).                                             used for binding site identification. Computational meth-
   Model evaluation involves comparison of observed           ods for identifying and characterizing binding sites can
structural features with experimentally determined            be divided into three general classes: (1) geometric al-
protein structures. Melo and Sali (2007) applied a ge-        gorithms to find shape concave invaginations in the tar-
netic algorithm that used 21 input model features like        get, (2) methods based on energetic consideration, and (3)
sequence alignment scores, measures of protein pack-          methods considering dynamics of protein structures.
ing, and geometric descriptors to assess folds of models.        a. Geometric method. Geometric algorithms iden-
Critical Assessment of Techniques for Protein Structure       tify binding sites through the detection of cavities on
Prediction (CASP) (Cozzetto et al., 2009) is a worldwide      a protein’s surface. These algorithms frequently use
competition in which many groups participate for an           grids to describe molecular surface or 3D structure of
objective assessment of methods in the area of protein        protein. The boundary of a pocket is determined by
structure prediction. Models are numerically assessed         rolling a “spherical probe” over the grid surface. A
and ranked by estimating similarity between a model           pocket is identified if there is a period of noninteraction
and corresponding experimental structure. Some eval-          i.e., probe does not touch any target atoms, between
uation methods used in CASP are full model root mean          periods of contact with protein. This technique is used
square deviation, global distance test-total scores (GDT-     by POCKET (Levitt and Banaszak, 1992) and LIGSITE
TS), and alignment accuracy (AL0 score). GDT-TS is the        (Hendlich et al., 1997). SURFNET (Laskowski, 1995)
average maximum number of residues in a predicted             places spheres between all pairs of target atoms and
model that deviate from corresponding residues in the         then reduces the radius of spheres until each sphere
target by no more than a specified distance, whereas          contains only a pair of atoms. The program thus
AL0 represents the percentage of correctly aligned            accumulates spheres in pockets, both inside the target
residues (Cozzetto et al., 2009).                             and on the surface. The SPHGEN program (Desjarlais
   d. Model data bases. SWISS-MODEL (Kiefer et al.,           et al., 1988) generates overlapping spheres to describe
2009) and MODBASE (Pieper et al., 2009) data bases            the 3D shape of binding pocket. The algorithm creates
store annotated comparative protein structure models.         a negative image of invaginations for target surface.
346                                                    Sliwoski et al.

Spheres are calculated all over the entire surface such         d. Example application in computer-aided drug
that each sphere touches the molecular surface at two        design. Segers et al. (2007) applied Q-SITEFINDER
points. The overlapping dense representation of spheres      and POCKETFINDER to identify the binding site for
is then filtered to include only the largest sphere as-      the C2 domain of coagulation factor V whose interaction
sociated with each target surface atom. The main dis-        with platelet membrane is necessary for coagulation.
advantages of geometric-based methods include that           Excessive coagulation caused by high thrombin pro-
geometric descriptors are method dependent and               duction could be controlled by small molecule inhib-
subjective, the target protein is typically rigid, and the   itors of factor V. Docking of 300,000 compounds into
methods are often tied to a generalized concept of a bind-   the predicted sites identified four inhibitors with IC50
ing pocket and may miss unorthodox binding sites within      , 10 mM. Novel putative drug binding regions were
channels or on protein-protein interaction interfaces        identified in Avian Influenza Neuraminidase H5N1
(Laurie and Jackson, 2006).                                  using computational solvent mapping (Landon et al.,
   b. Example application in computer-aided drug             2008). Virtual screening of the binding site with a library
design. Trypanosoma brucei is the causative agent of         of compounds led to the discovery of novel small-molecule
human trypanosomiasis in Africa (Smithson et al.,            inhibitor of H5N1 (An et al., 2009).
2010). A binding pocket identified by LIGSITE was               e. Pocket matching. Methods like Catalytic Site
used for identifying inhibitors of ornithine decarbox-       Atlas (Porter et al., 2004), AFT (Arakaki et al., 2004),
ylase, which is a molecular target for treatment of          SURFACE (Ferre et al., 2004), POCKET-SURFER
African trypanosomiasis (Smithson et al., 2010). SPHGEN      (Chikhi et al., 2010), and PATCH-SURFER (Sael and
was used to identify putative binding sites in BCL6          Kihara, 2012) detect similar pockets based on reference
(Cerchietti et al., 2010), a therapeutic target for B cell   ligand binding sites. Catalytic Site Atlas contains an-
lymphomas. Docking of a library of 1,000,000 com-            notated descriptors of enzyme active site residues as well
mercially available compounds into the identified sites      as equivalent sites in related proteins found by sequence
led to successful identification of inhibitors of BCL6       alignment. Query made by PDB code returns annotated
                                                             catalytic residues highlighted on amino acid sequence
(Cerchietti et al., 2010).
                                                             and on the structure via RasMol (Sayle and Milner-
   c. Energy-based approaches. Energy-based approaches
                                                             White, 1995). SURFACE is a repository of annotated protein
calculate van der Waals, electrostatic, hydrogen-binding,
                                                             functional sites with sequence and structure-derived
hydrophobic, and solvent interactions of probes that
                                                             information about function or interactions. The
could result in energetically favored binding. Simple
                                                             comparison algorithm explores all combinations of similar/
energy-based methods tend to be as fast as geometric
                                                             identical residues in a sequence-independent way between
methods but are more sensitive and specific. The Q-
                                                             query protein and data base structures. Pocket-surfer
SITEFINDER (Laurie and Jackson, 2005) algorithm
                                                             and patch-surfer describe property of binding pockets.
calculates the Van der Waals interaction energy for
                                                             Pocket-surfer captures global similarity of pockets,
aliphatic carbon probes on a grid and retains pockets        whereas Patch-surfer evaluates and compares binding
with favorable interactions. The GRID (Reynolds et al.,      pocketed in small circular patches. These methods
1989; Wade et al., 1993) algorithm samples the po-           describe patches using four properties, the surface
tential on a 3D grid to determine favorable binding po-      shape, visibility, the hydrophobicity, and the electro-
sitions for different probes. GRID determines interaction    static potential.
energy as a sum of Lennard-Jones, Coulombic, and                f. Molecular dynamics-based detection. The dynamic
hydrogen-bond terms. Other algorithms like POCK-             nature of biomolecules sometimes makes it insufficient
ETPICKER (Weisel et al., 2007) and FLAPSITE (Henrich         to use a single static structure to predict putative bind-
et al., 2010) use similar approaches but different metrics   ing sites. Multiple conformations of target are often
to evaluate the quality of a putative binding site. For      used to account for structural dynamics of target.
example, POCKETPICKER defines “buriedness” indices           Classic molecular dynamics (MD) simulations can be
in its binding site elucidation. A serious limitation of     used for obtaining an ensemble of target conformations
these methods is that they result in many different          beginning with a single structure. The MD method uses
energy minima on the surface of the protein, including       principles of Newtonian mechanics to calculate a trajec-
many false-positives (Laurie and Jackson, 2006).             tory of conformations of a protein as a function of time.
These shortcomings can be addressed in part by including     The trajectory is calculated for a specific number of
the solvation term in the scoring potential as is done in    atoms in small time steps, typically 1–10 fs (Vangun-
CS-Map algorithm (Kortvelyesi et al., 2003). More            steren and Berendsen, 1990). Classic MD methods tend
complex tools distinguish solvent accessible from            to get trapped in local energy minima. To overcome this,
solvent inaccessible surfaces. Kim et al. (2008) present a   several advanced MD algorithms such as targeted-MD
method for defining the topology of the protein as a         (Schlitter et al., 1994), SWARM-MD (Huber and van
Voronoi diagram of spheres and its use to elucidate          Gunsteren, 1998), conformational flooding simulations
binding pocket locations.                                    (Grubmuller, 1995), temperature accelerated MD
                                                    Computational Methods in Drug Discovery                                         347

simulations (Abrams and Vanden-Eijnden, 2010), and                            surfaces. Earliest implementation of DOCK (Kuntz
replica exchange MD (Sugita and Okamoto, 1999)                                et al., 1982) used a set of nonoverlapping spheres to
have been implemented for traversing multiple-                                represent invaginations of target surface and the
minima energy surface of proteins.                                            surface of the ligand (method described earlier in
  g. Example application in computer-aided drug design.                       detail for SPHGEN). Geometric matching begins by
MD simulations elucidated a novel binding trench in                           systematically pairing one ligand sphere a1 with one
HIV integrase (IN), which led to development of                               receptor sphere b1. This is followed by pairing a second
raltegravir, a drug used to treat HIV infection. MD sim-                      set of spheres, a2 and b2. The move is accepted if the
ulations of 5CITEP, a known inhibitor of IN, showed that                      change in atomic distances is less than an empirically
the inhibitor underwent various movements including                           determined cut-off value. The cut-off value specifies
entry into a novel binding trench (shown in Fig. 4) that                      the maximum allowed deviation between ligand and
went undetected with a static crystal structure (Schames                      receptor internal distance. The pairing step is re-
et al., 2004). The discovery of this trench led to the                        peated for a third pair of atoms with the same internal
development of raltegravir, by Merck (Summa et al.,                           distance checks as above. A minimum of four assignable
2008). Frembgen-Kesner and Elcock (2006) reproduced                           pairs is essential for determining orientation, otherwise
a cryptic drug binding site in an explicit-solvent MD                         the match is rejected. For the grid representation, the
simulations of unliganded p38 mitogen-activated pro-                          target is encoded as physicochemical features of its
tein kinase (p38 MAPK) protein, a target in the treat-                        surface. A grid method described by Katchalskikatzir
ment of inflammatory diseases.                                                et al. (1992) digitizes molecules using a 3D discrete
                                                                              function that distinguishes the surface from the interior
B. Representing Small Molecules and Target Protein                            of the target molecule. Molecules are scanned in relative
for Docking Simulations                                                       orientation in three dimensions, and the extent of
                                                                              overlap between molecules is determined using a corre-
  There are three basic methods to represent target
                                                                              lation function calculated from a Fourier transform.
and ligand structures in silico: atomic, surface, and
                                                                              Best overlap is determined from a list of overlap
grid representations (Halperin et al., 2002; Kitchen
                                                                              functions (Katchalskikatzir et al., 1992). Physiochemical
et al., 2004). Atomic representation of the surface of
                                                                              properties may be represented on the grid by storing
the target is usually used when scoring and ranking is
                                                                              energy potentials on surface grid points.
based on potential energy functions. An example is
DARWIN, which uses CHARMM force-field to calcu-                               C. Sampling Algorithms for Protein-Ligand Docking
late energy (Taylor and Burnett, 2000). Surface methods
                                                                                 Docking methods can be classified as rigid-body
represent the topography of molecules using geometric
                                                                              docking and flexible docking applications depending
features. The surface is represented as a network of
                                                                              on the degree to which they consider ligand and protein
smooth convex, concave, and saddle shape surfaces.
                                                                              flexibility during the docking process (Halperin et al.,
These features are generated by mapping part of van
                                                                              2002; Dias and de Azevedo, 2008). Rigid body docking
der Waals surface of atoms that is accessible to probe
                                                                              methods consider only static geometric/physiochemical
a sphere (Connolly, 1983). Docking is then guided by
                                                                              complementarities between ligand and target and ig-
a complementary alignment of ligand and binding site
                                                                              nore flexibility and induced-fit (Halperin et al., 2002)
                                                                              binding models. More advanced algorithms consider se-
                                                                              veral possible conformations of ligand or receptor or
                                                                              both at the same time according to the conformational
                                                                              selection paradigm (Changeux and Edelstein, 2011). Rigid
                                                                              docking simulations are generally preferred when time is
                                                                              critical, i.e., when a large number of compounds are to be
                                                                              docked during an initial vHTS. However, flexible docking
                                                                              methods are still needed for refinement and optimization
                                                                              of poses obtained from an initial rigid docking procedure.
                                                                              With the evolution of computational resources and ef-
                                                                              ficiency, flexible docking methods are becoming more
                                                                              commonplace. Some of the most popular approaches in-
                                                                              clude systematic enumeration of conformations, molecular
                                                                              dynamic simulations, Monte Carlo search algorithms with
                                                                              Metropolis criterion (MCM), and genetic algorithms.
                                                                                 1. Systematic Methods. Systematic algorithms in-
                                                                              corporate ligand flexibility through a comprehensive
Fig. 4. Discovery of novel binding trench in HIV-1 IN. Ligand in green is
similar to the crystal structure binding pose while the one in yellow is in   exploration of a molecule’s degrees of freedom. In sys-
the novel trench. Adapted from Schames et al. (2004).                         tematic algorithms, the current state of the system
348                                                     Sliwoski et al.

determines the next state. Starting from the same exact       complexes in the Directory of Useful Decoys (Cross
state and same set of parameters, systematic methods          et al., 2009).
will yield exactly the same final state. Systematic meth-        a. Example application in computer-aided drug design.
ods can be categorized into (1) exhaustive search algo-       Human Pim-1 kinase, responsible for cell survival/
rithms and (2) fragmentation algorithms.                      apoptosis, differentiation, and proliferation, is a valu-
   Exhaustive searches elucidate ligand conformations         able anticancer target as it is overexpressed in a variety
by systematically rotating all possible rotatable bonds       of leukemia. Pierce et al. (2008) used GLIDE to dock
at a given interval. Large conformational space often         approximately 700,000 commercially available com-
prohibits an exhaustive systematic search. Algorithms         pounds and identified four compounds with Ki values
such as GLIDE (Friesner et al., 2004) use heuristics to       less than 5 mM. Chiu et al. (2009) used SURFLEX to
focus on regions of conformational space that are likely      identify novel inhibitors of anthrax toxin lethal factor
to contain good scoring ligand poses. GLIDE precom-           responsible for anthrax-related cytotoxicity. Docking
putes a grid representation of target’s shape and pro-        study of a compound library derived from seven data
perties. Next, an initial set of low-energy ligand            bases, including DrugBank (Wishart et al., 2006),
conformations in ligand torsion-angle space is cre-           ZINC (Irwin and Shoichet, 2005), National Cancer
ated. Initial favorable ligand poses are identified by        Institute data base (Milne et al., 1994), etc., identified
approximate positioning and scoring methods (shape            lead compounds that eventually led to the develop-
and geometric complementarities). This initial screen         ment of nanomolar inhibitors upon optimization.
reduces the conformational space over which the high-         Table 2 illustrates some examples of drug discovery
resolution docking search is applied. High-resolution         campaigns in which systematic docking algorithms have
search involves the minimization of the ligand using          been used.
standard molecular mechanics energy function followed            2. Molecular Dynamics Simulations. Molecular
by a Monte Carlo procedure for examining nearby               dynamics (MD) simulation calculates the trajectory of
torsional minima.                                             a system by the application of Newtonian mechanics.
   Fragmentation methods sample ligand conformation           However, standard MD methods depend heavily on the
                                                              starting conformation and are not readily appropriate
by incremental construction of ligand conformations
                                                              for simulation of ligand-target interactions. Because of
from fragments obtained by dividing the ligand of in-
                                                              its nature, MD is not able to cross high-energy barriers
terest. Ligand conformations are obtained by docking
                                                              within the simulation’s lifetime and is not efficient for
fragments in the binding site one at a time and in-
                                                              traversing the rugged hyper surface of protein-ligand
crementally growing them or by docking all fragments
                                                              interactions. Strategies like simulated annealing have
into the binding site and linking them covalently.
                                                              been applied for more efficient use of MD in docking.
Desjarlais et al. (1986) modified the DOCK algorithm
                                                              Mangoni et al. (1999) described a MD protocol for
to allow for ligand flexibility by separately docking
                                                              docking small flexible ligands to flexible targets in
fragments into the binding site and subsequently
                                                              water. They separated the center of mass movement
joining them. FLEXX (Rarey et al., 1996) uses the             of ligand from its internal and rotational motions.
“anchor and grow method” for ligand conformational
sampling. A base fragment has to be interactively
selected by the user, which is followed by automatic
determination of placements for the fragment that                                             TABLE 2
                                                                Successful docking applications of some widely used docking software
maximize favorable interactions with the target protein.         The table lists some of the most widely used docking softwares along with some
The base fragment is grown incrementally by adding            successful applications in drug-discovery campaigns

new fragments in all possible conformations, and the            Algorithm                                  Target
extended fragment is selected if no significant steric           SEED          Plasmepsin (Friedman and Caflisch, 2009), target for
clashes (overlap volume # 4.5 Å3) are observed be-                               malaria
                                                                               Flavivirus Proteases (Ekonomiuk et al., 2009a,b), target
tween ligand and target atoms. Extended ligands are                              for WNV and Dengue virus
optimized (1) if new interactions are found and (2) if                         Tyrosine kinase erythropoietin-producing human
                                                                                 hepatocellular carcinoma receptor B4 (EphB4)
minor steric interactions exist (Rarey et al., 1996). Fully                      (Lafleur et al., 2009)
automated “anchor and grow” methods have been                    FlexX         Plasmepsin II and IV inhibitors (Luksch et al., 2008),
                                                                                 malaria
implemented in several methods such as FLOG (Miller                            Anthrax edema factor (Chen et al., 2008)
et al., 1994), SURFLEX (Jain, 2003), and SEED (Majeux                          Pneumococcal peptidoglycan deacetylase inhibitors (Bui
et al., 2001). In a benchmark study in which perfor-                             et al., 2011)
                                                                 Glide         Aurora kinases inhibitors (Warner et al., 2006)
mance of eight docking algorithm was compared on 100                           Falcipain inhibitors (Shah et al., 2011)
protein-ligand complex, GLIDE and SURFLEX were among                           Cytochrome P450 inhibitors (Caporuscioi et al., 2011)
                                                                 Surflex       Topoisomerase I, anticancer (optimization)
the methods that showed best accuracy (Kellenberger              DOCK          FK506 immunophilin (Zhao et al., 2006)
et al., 2004). GLIDE and SURFLEX generated poses                               BCL6, oncogene in B-cell lymphomas (Cerchietti et al.,
                                                                                 2010)
close to X-ray conformation for 68 protein-ligand
                                        Computational Methods in Drug Discovery                                         349

The center of mass motion and internal motions were            function evaluation and not the derivative of the energy
coupled to different temperature baths, allowing in-           functions. Although traditional MD drives a system to-
dependent control to the different motions. Appropriate        ward a local energy minimum, the randomness intro-
values of temperature and coupling constants allowed           duced with Monte Carlo allows hopping over the energy
flexible or rigid ligand and/or receptor.                      barriers, preventing the system from getting stuck in
   The McCammon group developed a “relaxed-complex”            local energy minima. A disadvantage is that any in-
approach that explores binding conformations that may          formation about the timescale of the motions is lost.
occur only rarely in the unbound target protein. A 2-ns           ROSETTALIGAND (Kaufmann et al., 2010; Roset-
MD simulation of ligand free target is carried out to          taCommons, 2013) uses a knowledge-based scoring
extensively sample its conformations. Docking of ligands       procedure with a Monte Carlo-based energy minimiza-
is then performed in target conformation snapshots             tion scheme that reduces the number of conformations
taken at different time points of the MD run. This re-         that must be sampled while providing a more rapid
laxed complex method was used to discover novel modes          scoring system than offered through molecular me-
of inhibition for HIV integrase and led to the discovery       chanics force fields. ROSETTALIGAND incorporates
of the first clinically approved HIV integrase inhibitor,      side-chain and ligand flexibility during a high-resolution
raltegravir. This MD method was also used in several           refinement step through a Monte Carlo-based sampling of
other campaigns to identify inhibitors of target of            torsional angles. All torsion angles of protein and ligand
interest (Amaro et al., 2008; Durrant et al., 2010a,b).        are optimized through gradient-based minimization, mi-
   Metadynamics is a MD-based technique for predict-           micking an induced fit scenario (Davis and Baker, 2009).
ing and scoring ligand binding. The method maps the            MCDOCK uses two stages of docking and a final energy
entire free energy landscape in an accelerated way as it       minimization step for generating target-ligand structure.
keeps track of history of already sampled regions.             In the first docking stage, the ligand and docking site are
During the MD simulation of a protein-ligand complex,          held rigid while the ligand is placed randomly into the
a Gaussian repulsive potential are added on explored           binding site. Scoring is done completely on the basis of
regions, steering the simulation toward new-free energy        short contacts. This allows identification of nonclashing
regions (Durrant and McCammon, 2010; Leone et al.,             binding poses. In the next stage, energy-based Metrop-
2010; Biarnes et al., 2011).                                   olis sampling is done to sample the binding pocket (Liu
   Millisecond timescale MD simulations are now                and Wang, 1999). QXP (McMartin and Bohacek, 1997)
possible with special purpose machines like Anton              optimizes grid map energy and internal ligand energy for
(Shaw et al., 2008). Such long simulations have allowed        searching ligand-target structure. The algorithm per-
study of drug binding events to their protein target           forms a rigid body alignment of ligand-target complex
(Shan et al., 2011). Anton has been used successfully for      followed by MCM translation and rotation of ligand. This
full atomic resolution protein folding (Lindorff-Larsen        step is followed by another rigid body alignment and
et al., 2011). Advances in computer hardware capabil-          scoring using energy grid map. ICM (Totrov and Abagyan,
ities mean protein flexibility can be accessed more            1997) relies on a stochastic algorithm for global optimiza-
routinely on longer timescales. This would allow better        tion of entire flexible ligand in receptor potential grid. The
descriptions of conformational flexibility in future.          relative positions of ligand and target molecule make up
   3. Monte Carlo Search with Metropolis Criterion.            the internal variables of the method. Internal variables
Stochastic algorithms make random changes to either            are subject to random change followed by local energy
ligand being docked or to its target binding site. These       minimization and selection by Metropolis criterion. ICM
random changes could be translational or rotational in         performed satisfactorily in generating protein-ligand com-
the case of ligand or random conformational sampling           plexes for 68 diverse, high-resolution X-ray complexes
of residue side-chains in the target binding site. Whether     found in DUD (Cross et al., 2009).
a step is accepted or rejected in such a stochastic search        a. Example application in computer-aided drug
is decided based on the Metropolis criterion, which ge-        design. ROSETTALIGAND was used by Kaufmann
nerally accepts steps that lower the overall energy and        et al. (2009) to predict the binding mode of serotonin
occasionally accepts steps that increase energy to enable      with serotonin transporters. The binding site predicted
departure from a local energy minimum. The probability         to be deep within the binding pocket was consistent with
of acceptance of an uphill step decreases with increasing      mutagenesis studies. QXP has been used to optimize
energy gap and depends on the "temperature" of the             inhibitors of human b-secretase (BACE1) (Malamas
MCM simulation (Sousa et al., 2006). MCM simulations           et al., 2009, 2010; Nowak et al., 2010), which is an
have been adopted for flexible docking applications such       important therapeutic target for treating Alzheimer’s
as in MCDOCK (Liu and Wang, 1999), Internal Co-                disease by diminishing b-amyloid deposit formation.
ordinate Mechanics (ICM) (Abagyan et al., 1994), and           ICM was used successfully to identify inhibitors for
ROSETTALIGAND (Meiler and Baker, 2006; Davis and               a number of targets, including tumor necrosis factor-a
Baker, 2009). MCM samples conformational space faster          (Chan et al., 2010), dysregulation of which is implicated
than molecular dynamics in that it requires only energy        in tumorigenesis and autoinflammatory diseases like
350                                                     Sliwoski et al.

rheumatoid arthritis and psoriatic arthritis. Computa-        et al., 2013). It is widely believed that the ligand-bound
tional screening of 230,000 compounds from the NCI            state is selected from an ensemble of protein con-
data base against neuraminidase using ICM identified          formations by the ligand (Carlson, 2002). Accounting
4-{4-[(3-(2-amino-4-hydroxy-6-methyl-5-pyrimidinyl)propyl)    for receptor flexibility in the form of protein side-chain
amino]phenyl}-1-chloro-3-buten-2-one, which inhibited in-     and backbone movement is essential for predicting
fluenza virus replication at a level comparable to known      correct binding pose. An ensemble of nonredundant low
neuraminidase inhibitor oseltamivir (An et al., 2009).        energy target structures will cover a large conforma-
   4. Genetic Algorithms. Genetic algorithms intro-           tional space as against a single conformation, resulting
duce molecular flexibility through recombination of           in more realistic target-ligand bound states. Methods
parent conformations to child conformations. In this          for inducing receptor flexibility include induced-fit
simulated evolutionary process, the “fittest” or best         docking and ensemble generated from MD simulation
scoring conformations are kept for another round of           snapshots. Induced-fit algorithms allow small overlap
recombination. In this way, the best possible set of          between the ligand and the target along with side-
solutions evolves by retaining favorable features from one    chain movements, resulting in elasticity. GLIDE uses an
generation to the next. In docking, a set of values that      induced fit model in which all side-chain residues are
describe the ligand pose in the protein are state variable,   changed to alanine before initial docking. Side-chain
i.e., the genotype. State variables may include set of        sampling is followed by energy minimization of the
values describing translation, orientation, conformation,     binding site and ligand. ROSETTALIGAND allows for
number of hydrogen bonds, etc. The state corresponds to       full protein backbone and side-chain flexibility in the
the genotype; the resulting structural model of the ligand    active site. Multiple fix receptor conformations are
in the protein corresponds to the phenotype, and binding      used in docking protocols, known as ensemble-based
energy corresponds to the fitness of the individual.          screening, to incorporate receptor flexibility (Abagyan
Genetic operators may swap large regions of parent’s          et al., 2006). Receptor conformations may either be
genes or randomly change (mutate) the value of certain        experimentally determined by crystallography or NMR
ligand states to give rise to new individuals.                or computationally generated from MD simulations,
   Genetic Optimization for Ligand Docking (GOLD)             normal mode analysis, and MC sampling (Cozzini et al.,
(Jones et al., 1997) explores full ligand flexibility with    2008). Schames et al., (2004) used the relaxed complex
partial target flexibility using a genetic algorithm. The     scheme (RCS) to describe a novel trench in HIV
GOLD algorithm optimizes rotatable dihedrals and              integrase, which led to the discovery of the integrase
ligand-target hydrogen bonds. The fitness of a genera-        inhibitor raltegravir. In RCS, multiple conformations
tion is evaluated based on a maximization of intermo-         are determined from MD simulations to perform dock-
lecular hydrogen bonds. The fitness function is the sum       ing studies against. Other sampling methods include
of a hydrogen bonding term, a term for steric energy          umbrella sampling, metadynamics, accelerated MD, etc.
interaction between the protein and the ligand and a          (Sinko et al., 2013).
Lennard-Jones potential for internal energy of ligand.
AutoDock (Morris et al., 1998) uses the Lamarckian            D. Scoring Functions for Evaluation Protein-
genetic algorithm, which allows favorable phenotypic          Ligand Complexes
characteristics to become inheritable. GOLD has dem-             Docking applications need to rapidly and accurately
onstrated better accuracy than most docking algo-             assess protein-ligand complexes, i.e., approximate the
rithms, except GLIDE, in various benchmark studies            energy of the interaction. A ligand docking experiment
(Kellenberger et al., 2004; Kontoyianni et al., 2004;         may generate hundreds of thousands of target-ligand
Li et al.,2010b).                                             complex conformations, and an efficient scoring func-
   a. Example application in computer-aided drug design.      tion is necessary to rank these complexes and differ-
Inhibition of a-glucosidase has shown to retard glucose       entiate valid binding mode predictions from invalid
absorption and decrease postprandial blood glucose            predictions. More complex scoring functions attempt to
level, which makes it an attractive target for curing         predict target-ligand binding affinities for hit-to-lead
diabetes and obesity. Park et al. (2008) used AUTODOCK        and lead-to-drug optimization. Scoring functions can be
to identify four novel inhibitors of a-glucosidase by         grouped into four types: (1) force-field or molecular
screening a library of 85,000 compounds obtained from         mechanics-based scoring functions, (2) empirical scor-
INTERBIOSCREEN chemical data base (http://www.                ing functions, (3) knowledge-based scoring functions,
ibscreen.com). AUTODOCK was also used to identify             and (4) consensus scoring functions.
inhibitors of RNA Editing Ligase-1 enzyme of T. brucei,          1. Force-Field or Molecular Mechanics-Based Scoring
the causative agent of human African trypanosomniasis         Functions. Force-field scoring functions use classic
(Durrant et al., 2010a).                                      molecular mechanics for energy calculations. These
   5. Incorporating Target Flexibility in Docking.            functions use parameters derived from experimental
Conformational variability is seen in unbound form            data and ab initio quantum mechanical calculations. The
and different apo structures (B-Rao et al., 2009; Sinko       parameters for various force terms including prefactor
                                        Computational Methods in Drug Discovery                                        351

variables are obtained by fitting to high-quality ab initio    ranks each compound by its average normalized score
data on intermolecular interactions (Halgren, 1996). The       values, and (4) a rank by rank method sorts compounds
binding free energy of protein-ligand complexes are            based on average rank determined by individual scoring
estimated by the sum of van der Waals and electrostatic        functions. O’Boyle et al. (2009) evaluated consensus
interactions. DOCK uses the AMBER force fields in              scoring strategies to investigate the parameters for the
which van der Waals energy terms are represented by            success of properly combined rescoring strategies. It
the Lennard-Jones potential function while electrostatic       turns out that combining scoring functions that have
terms are accounted for by coulomb interaction with            complementary strengths leads to better results over
a distance-dependent dielectric function. Standard force       those that have consensus in their predictions. For ex-
fields are however biased to select highly charged             ample, scoring functions whose strengths are distinguish-
ligands. This can be corrected by handling ligand              ing actives from inactive compounds are complemented
solvation during calculations (Shoichet et al., 1999;          by scoring functions that can distinguish correct from
Kukic and Nielsen, 2010). Terms from empirical scoring         incorrect binding poses. A disadvantage of consensus
functions (discussed below) are often added to force-field     scoring methods could be a possible loss of active com-
functions to treat solvation and electronic polarizability.    pound if poorly scored by one of the scoring functions.
A semi-empirical force field has been implemented in              a. Example application in computer-aided drug design.
AUTODOCK to evaluate the contribution of water sur-            Okamoto et al. (2009) have used consensus scoring
rounding the receptor-ligand complex in the form of            technique for identifying inhibitors of death-associated
empirical enthalpic and entropic terms, for example            protein kinases that are targets for ischemic diseases
(Huey et al., 2007).                                           in the brain, kidney, and other organs. The consensus
   2. Empirical Scoring Functions. Empirical scoring           scoring function used in the study was implemented in
functions fit parameters to experimental data. An ex-          DOCK4.0 program and included three scoring func-
ample is binding energy, which is expressed as a weighted      tions: (1) empirical scoring function (implemented in
sum of explicit hydrogen bond interactions, hydrophobic        FLEXX), (2) a knowledge-based scoring function (Muegge
contact terms, desolvation effects, and entropy. Empirical     and Martin, 1999), and (3) a force-field function from
function terms are simple to evaluate and are based on         DOCK4.0. Approximately 400,000 compounds from a
approximations. The weights for different parameters are       corporate compound library were docked followed by
obtained from regression analysis using experimental           simultaneous scoring with the three functions. The con-
data obtained from molecular data. Empirical functions         sensus score was defined as the score that was highest
have been used in several commercially available docking       among the three. In another successful application of
suits like LUDI (Bohm, 1992), FLEXX (Rarey et al., 1996),      consensus scoring scheme, Friedman and Caflisch (2009)
and SURFLEX (Jain, 2003).                                      discovered plasmepsin inhibitors for use as antimalarial
   3. Knowledge-Based Scoring Function. Knowledge-             agents using a scoring based on median ranking of four
based scoring functions use the information contained          field-based scoring functions.
in experimentally determined complex structures. They
are formulated under the assumption that inter-                E. Structure-Based Virtual High-Throughput
atomic distances occurring more often than average             Screening
distances represent favorable contacts. On the other              Structure-based virtual high-throughput screening
hand, interactions that are found to occur with lower          (SB-vHTS), the in silico method for identifying putative
frequencies are likely to decrease affinity. Several           hits out of hundreds of thousands of compounds to
knowledge based potentials have been developed to              targets of known structure, relies on a comparison of
predict binding affinity like potential of mean force          the 3D structure of the small molecule with the
(Shimada et al., 2000), DRUGSCORE (Velec et al.,               putative binding pocket. SB-vHTS selects for ligands
2005), SMOG (DeWitte and Shakhnovich, 1997), and               predicted to bind a particular binding site as opposed
BLEEP (Mitchell et al., 1999).                                 to traditional HTS that experimentally asserts general
   4. Consensus-Scoring Functions. More recently,              ability of a ligand to bind, inhibit, or allosterically alter
consensus-scoring functions have been demonstrated to          the protein’s function. To make screening of large
achieve improved accuracies through a combination of           compounds libraries in finite time feasible, SB-vHTS
advantages of basic scoring functions. Consensus               often uses limited conformational sampling of protein
approaches rescore predicted poses several times using         and ligand and a simplified approximation of binding
different scoring functions. These results can then be         energy that can be rapidly computed. The inaccuracies
combined in different ways to rank solutions (Feher,           introduced by these approximations lead to false-
2006). Some strategies for combining scores include (1)        positive hits that ideally can at least in part be re-
weighted combinations of scoring functions, (2) a voting       moved by subsequent refinement of the best ranking
strategy in which cutoffs established for each scoring         molecules and binding poses with more sophisticated
method is followed by decision based on number of              methods involving iterative docking and clustering of
passes a molecule has, (3) a rank by number strategy           ligand poses. The key steps in SB-vHTS are as follows:
352                                                     Sliwoski et al.

(1) preparation of the target protein and compound
library for docking, (2) determining a favorable binding
pose for each compound, and (3) ranking the docked
structures. SB-vHTS has been used successfully in
identifying novel and potent hits in several drug dis-
covery campaigns (Becker et al., 2006; Lu et al., 2006;
Zhao et al., 2006; Ruiz et al., 2008; Triballeau et al.,
2008; Li et al., 2009; Budzik et al., 2010; Izuhara et al.,
2010; Simmons et al., 2010; Roughley et al., 2012). We
discuss two examples in which SB-vHTS played pivotal
role in discovery of lead compounds.
   1. Inhibitors of Hsp90. Hsp90 is a molecular chap-
erone that modulates the activity of multiple oncogenic       Fig. 5. Lead compound obtained through virtual screening of a library of
                                                              compounds against M1 mAChR. Adapted from Budzik et al. (2010).
processes, which makes it an important therapeutic
target for oncology. Roughley et al. (2012) virtually
screened 0.7 million compounds from rCat (Baurin              implicit electrostatic solvation model is achieved by
et al., 2004) with Hsp90 to identify leads that led to the    assuming the solvent as a continuum high-dielectric-
development of potent inhibitors of Hsp90. Crystal            constant medium through the use of numerical solu-
structures of Hsp90 bound to previously known in-             tions of Poisson equation (Honig and Nicholls, 1995) or a
hibitors were used in the docking-based virtual screen.       generalized-Born approximation (Bashford and Case,
From over 9000 nonredundant hits identified after             2000). Realistic conformational sampling, for example,
screen, a set of 719 compounds were purchased after           through the inclusion of protein conformational changes
culling based on chemical diversity analysis. A total of      is often done for lead compounds. The objective of this
13 compounds with IC50 , 100 mM and seven with IC50           atomic-detail refinement of initial docking poses is
, 10 mM was identified. Determination of structure of         threefold: (1) improved judgment if ligand will actually
hit-protein complex identified resorcinol-pyrazole se-        engage the target, (2) accurate prediction of complex con-
ries of compounds as lead compounds for further               formation, and (3) accurate prediction of binding affinity.
optimization. Compound AUY922, which was obtained             We describe some recent studies to highlight the success
after lead optimization, was evaluated for multiple           of high-resolution docking in identifying therapeutically
myeloma, breast, lung, and gastric cancers.                   important compounds.
   2. Discovery of M1 Acetylcholine Receptor Agonists.           1. Inhibitors of Casein Kinase by Hierarchical
Selective agonism of M1 mAChR, which belong to the            Docking. Casein kinase 2 (CK2), a target for antineo-
GPCR family A, has therapeutic potential for treating
                                                              plastic and anti-infectious drugs, is involved in a large
dementia, including Alzheimer’s disease and cognitive
                                                              variety of important cell functions, and many viruses
impairment associated with schizophrenia. Budzik
                                                              exploit CK2 as phosphorylating agent of proteins
et al. (2010) used a homology model of M1 mAChR based
                                                              essential to their life cycle. Cozza et al. (2006, 2009)
on crystal structure of bovine rhodopsin for virtual
                                                              used a hierarchical docking process to identify a potent
screening of a corporate compound collection. The
                                                              inhibitor from an in-house molecular data base con-
docking of compounds into a previously known alloste-
                                                              taining approximately 2000 compounds that included
ric binding site yielded approximately 1000 putative
hits. In vitro testing of these hits identified a lead        several families of polyphenolic compounds like cat-
compound, which is shown in Fig. 5. Optimization for          echins, coumarins, etc. A rigid body docking step using
improving potency and selectivity for M1 mAChR led to         FRED was used to dock ligand conformations gener-
development of a series of novel 1-(N-substituted             ated by OMEGA v.1.1. The top 50% of poses ranked by
piperidin-4-yl) benzimidazolones, which resulted in           FRED score were selected, and one unique pose for
compounds that were potent, central nervous system            each of the best-scored compounds was used for sub-
penetrant, and orally active M1 mAChR agonists.               sequent steps. The selected poses were optimized via
                                                              a flexible ligand-docking protocol with three different
F. Atomic-Detail/High-Resolution Docking                      programs: MOE-DOCK, GLIDE, and GOLD. A consen-
   The goal of SB-vHTS is to identify most probable hits      sus scoring scheme was developed in which each docked
that can bind to a target structure. As mentioned, scoring    set, i.e., FRED-DOCK, FRED-GLIDE, and FRED-
function and sampling algorithms are kept simple to           GOLD, was scored by five different scoring functions:
evaluate large libraries of compounds in realistic time       MOE-Score, GlideScore, GoldScore, ChemScore, and
frames. The most promising hit compounds often are            Xscore, leading to three docking/scoring sets. Common
evaluated with more sophisticated scoring functions, for      compounds among the top 5% of compounds ranked by
example, using an electrostatic solvation model for ev-       consensus scores from each list were prioritized for in
aluating energetics of protein-ligand interaction. The        vitro testing. The hierarchical docking process allowed
                                          Computational Methods in Drug Discovery                                          353

identification of nanomolar CK2 inhibitors like ellagic             PPARg with no activity to PPARa or PPARd. Adminis-
acid (IC50 = 40 nM) and quinalizarin (IC50 = 50 nM),                tration at a daily dose of 30 mg/kg for 5 days to KKAg
which are shown in Fig. 6. Segers et al. (2007) applied             mice, which exhibit obesity, insulin resistance, and type 2
the same hierarchical docking process to identify in-               diabetes-like symptoms, decreased the blood glucose level
hibitors of protein-membrane interaction. The C2 do-                by 35.7%, demonstrating its glucose-lowering efficacy.
main of coagulation factor V, a cofactor in blood                      3. Discovery of Novel Serotonin Receptor Agonists.
coagulation, interacts with platelet membrane to cause              Becker et al. (2006) used virtual screening tools to
platelet aggregation. Inhibitors of the protein-membrane            guide a drug design campaign for novel serotonin
interaction could be used for treating thrombotic disease,          receptor subtype 1A (5-HT1A) agonists. 5-HT1A ago-
which is excessive blood coagulation due to overexpres-             nists have been clinically demonstrated to be effective
sion of thrombin. A virtual screening of 300,000 com-               in treatment of anxiety and depression. The 3D
pounds at the interface of C2 domain of coagulation                 structure of 5-HT1A was modeled using PREDICT
factor V and the membrane identified four low micromo-              (Becker et al., 2004; Shacham et al., 2004), a de novo
lar inhibitors (IC50 , 10 mM).                                      modeling method for packing transmembrane helical
   2. Discovery of Peroxisome Proliferator-Activated                bundles. A screening library of 150,000 compounds
Receptor g Agonists. Lu et al. (2006) successfully                  was selected from PREDIX corporate compound data
combined a docking study and analog search for de-                  base containing approximately 2,100,000 drug-like
signing agonists of peroxisome proliferator-activated               compounds. The selection was based on desired pro-
receptor (PPAR) g, the receptor of thiazolidinedione                perties such as molecular weight range, compound
antidiabetic drugs. A shape-based screening of the                  diversity, and conformity to binding site character-
Maybridge data base using the shape of the bound                    istics. A docking study of a subset of screening library
conformation of a previously known agonist (PDB                     containing 40,000 compounds using DOCK4.0 was
code 1K74) yielded 163 compounds. Screening of                      followed by ranking based on a rank-by-vote and rank-
these compound in an in vitro binding assay identified              by-number consensus scoring approach (Bar-Haim
[N-[1-(4-fluorophenyl)-3-(2-thienyl)-1H-pyrazol-5-yl]-              et al., 2009). The top 10% of the library based on the
5-[5-(tri-fluoromethyl) isoxazol-3-yl] thiophene-2-                 best DOCK scores was filtered using a consensus score
sulfonamide] (Compound 7) with an IC50 value of 175                 method using DOCK, CSCORE, and CHARMM. The hit
nM, which is shown in Fig. 7. The binding mode of                   list was clustered for diverse scaffolds and best-scored
compound 7 was predicted by high-resolution docking                 representatives of clusters yielded 78 compounds, which
using GOLD. With the exception of isoxazole group, all              were further tested in vitro. The in vitro 5-HT1A id-
other four aromatic rings and the sulfonamide group                 entified 16 hits with binding affinities less than 5 mM,
of compound 7 made significant interactions with the                reflecting a hit rate of 21%. Nine hits had a Ki , 1 mM
protein. Thus, the scaffold containing the four aromatic            and the best hit, arylpiperazinylsulfonamide, which had
rings along with the sulfonamide moiety was used for                a binding affinity of 1 nM was selected as the lead
further analog search. The analog search in the May-                compound for further optimization. Further evaluation
bridge compound data base yielded 37 compounds that                 of arylpiperazinylsulfonamide (compound 8 in Table 3)
were tested in an in vitro binding assay. Compound 1                revealed that it was suboptimal in both its DMPK/
shown in Fig. 6 exhibited the strongest binding affinity,           ADMET properties and selectivity profile. Thus, the
with an IC50 of 22.7 nM. Compound 1 is selective for                goal of optimization process was to introduce selectivity




                          Fig. 6. Potent inhibitors of protein kinase CK2—ellagic acid and quinalizarin.
354                                                                   Sliwoski et al.




Fig. 7. Outline of discovery process of novel family of PPAR-g partial agonists. A, Conformation of compound 6 bound to active site of PPAR-g was used
as a pharmacophore. B, The bound conformation of compound 6 was used to screen the compound library. Compound 7 identified as a hit in the
compound library screen. The binding mode of compound 7 obtained through docking study was used to define a core structure that was used for
further similarity search which identified compound 1 as a potent agonist of PPAR-g. From Lu et al. (2006).

for serotonin receptor (5-HT1A) over a1- and a2-adren-                      is based on the observation that stressful events cause a
ergic receptors. Analysis and comparison of docked po-                      rise in core body temperature in mammals and an-
ses of compound 8 with 5-HT1A and a1-adrenergic                             xiolytics. In silico approaches used in the study allowed
receptor models (obtained using PREDICT) shown in                           the discovery of a phase three clinical trial drug
Fig. 8 was used to design the optimization strategy for                     candidate in fewer than 2 years.
compound 8. Prior to synthesis, each proposed com-                             4. Molecular Dynamics for High-Resolution Docking.
pound was analyzed for (1) selectivity for 5-HT1A by                        Human African trypanosomiasis caused by T. brucei
docking with 5-HT1A and a1 adrenergic receptors, (2)                        affects approximately 70,000 people living in sub-
potency of inhibition of hERG (human ether-a-go-go-                         Saharan Africa. Durrant et al. (2010a) used a virtual
related gene) K+ channel by docking to assess cardio-                       screening method that accounts for full protein flexibil-
vascular safety, (3) ADME-related properties like brain                     ity to identify low micromolar inhibitors of RNA editing
penetration predictions and physiochemical parameters                       ligase 1 (TbREL1). A substructure search for previously
such as polar surface area, cLogP, and more. The first                      known inhibitors of TbREL1 in several compound data
round of optimization for 5-HT1A and ADME-related                           bases such as ZINC, Hit2Lead, National Cancer In-
properties led to discovery of compounds shown in                           stitute, and Sigma-Aldrich was used to generate a
Table 3. Compound 20d, shown in Table 3, exhibited                          library of compounds. These compounds were docked
excellent DMPK/ADMET profile, but it was identified                         into the ATP-binding pocket of a 1.20-Å resolution
as a potent hERG blocker inhibiting the channel with                        TbREL1 crystal structure. The docked poses were
IC50 of 300 nM compared with compound 8 with IC50 .                         clustered at a tolerance of 2.0 Å, and the lowest-
5000 nM. The structural analysis of the binding modes                       energy pose of the most populated cluster was judged
of the two compounds docked into a hERG channel model                       to be the correct docked pose. A 2-ns explicit solvent
(based on the 3D structure of a related bacterial channel)
was used for further optimization of compound 20d.
Figure 9 illustrates the optimization strategy for reducing
hERG affinity of compound 20d that led to identification                                                    TABLE 3
of a preclinical candidate compound 20m as shown in                              Novel serotonin receptor agonists, which were identified during
                                                                                                       optimization stage
Table 3. The greater hERG affinity of compound 20d is                          The chemical structure in the table represents the basic scaffolds of the receptor
probably due to its interaction with the Ser660 region,                     agonists. Derivatives of this structure were tested for affinity to 5-HT1A and hERG
                                                                            receptors. Some derivatives are listed in table below the structure. For example,
which is not formed by compound 8. However, removing                        compound 8 is derivative that has 2-OMe as the R group and 4-Me-Ph as the R2
this interaction would annul previous optimization                          group. Compound 8 exhibits a Ki value of 1 nM for 5-HT1A with an IC50 value of .
                                                                            5000 nM for hERG receptor.
strategies. The authors thus decided to focus on the p-
toluenesulfonyl region of compound 20d to reduce affinity
of compound 20d for hERG. An optimization strategy
that replaced p-toluenesulfonyl group with a nonaromatic
hydrophobic group led to identification of compound 20m,                      Compound            R                  R2             5-HT1A Ki       hERG: IC50
which had lower affinity to hERG, while maintaining                                                                                    nM            nM (%)
substantial binding affinity to 5-HT1A. Compound 20m                             8        2-OMe                  4-Me-Ph               1         .5000 (11%)
was found to decrease the hyperthermic response to                               20d      3-MeCONH               4-Me-Ph               6.8         300 (73%)
                                                                                 20m      3-MeCONH              CH2-chexyl             5.1        3800 (21%)
stress in the stress-induced hyperthermia model, which
                                                     Computational Methods in Drug Discovery                                                           355




Fig. 8. Optimization of compound 8 for selective binding to 5-HT1A over a1-adrenergic receptor. 1a and 1b, Interactions of compound 8 with 5-HT and
a1, respectively. The dotted box represents the structural differences between the two target molecules. The authors leveraged this difference between
the protein molecules to design a virtual analog of compound 8, identified as 20h. 2b and 2b, docking models of 20h into 5-HT and a1. These docking
modes indicate that the piperazine atom and aspartic acid interaction is maintained for 20h-5-HT complex and not for 20h-a1 complex. An optimization
strategy based on this observation was used to design the novel agonist PRX-00023 for treatment of anxiety and depression. Adapted from Becker et al. (2006).


MD simulation was used to generate 400 target                                   G. Binding Site Characterization
conformations, one every 50 ps. A total of 33                                     The success of SB-CADD methods depends on the
conformations obtained after removing redundant                                 understanding of physiochemical interactions be-
conformations were used for further studies. The top                            tween molecules. Optimization of lead molecules into
7.5% of the screening library by score was redocked                             high-affinity compounds that are worth studying in
into the full MD ensemble using AutoDock and                                    vivo often requires optimization of its binding affinity
rescored. This hybrid method of combining docking                               along with pharmacological properties. This process of
method with dynamic approach provided by MD                                     optimization requires a deep understanding of the
simulations is called the relaxed complex scheme                                molecular interactions between ligand and target.
(RCS). The RCS rescoring scheme involved compu-                                 Structural studies to understand binding modes are
tation of simple mean of ensemble-average binding                               commonly done using experimental methods such as X-
energy of each ligand predicted by AutoDock. Experi-                            ray and NMR. However, because of long turnover time
mental evaluation of top 12 compounds ranked by RCS                             for generating samples and structure determination,
scoring scheme identified four low micromolar binders                           these methods are often unsuitable for repetitive cycles
of TbREL1. RCS was also successfully used in identi-                            of lead optimization. The optimization process can be
fying low micromolar inhibitors of T. brucei uridine                            accelerated by the use of computational methods like
diphosphate galactose 49-epimerase (Durrant et al.,                             molecular docking, molecular dynamics simulation, and
2010b).                                                                         quantum-mechanical simulations.
356                                                                     Sliwoski et al.




Fig. 9. A comparison of the hERG binding modes of compounds 8 and 20d.
Shown are a detailed 3D view of the binding of compounds 8 in the hERG
pore, as well as two schematic views of the binding of compounds 8 and 20d
next to each other. The four main interaction regions are highlighted in all
views: an aromatic region formed by the four Tyr652 residues, a K+ pocket,
an aromatic region formed by the four Phe656 residues, and a polar region
formed by four Ser660 residues (shown only schematically).



   Experimentally determined protein structures in
complex with ligand often serve as starting point for
SB-CADD campaigns. For example, the cocrystal
structure (PDB code 2BEL) of 11b-hydroxysteroid
dehydrogenase (11b-HSD1) and its inhibitor, a semi-
synthetic derivative of 18b-glycyrrhetnic acid (carbe-
noxolone, shown in Fig. 10), were used to generate                             Fig. 10. Carboxynoxolone and 10j2. Overlap of carenoxolone (yellow) and
a model of the binding site. Increased expression of                           urea 10j2 (green) in binding site of 11b-HSD1.
11b-HSD1 in liver and adipose tissue has been linked
to obesity, insulin resistance, diabetes, and cardio-
vascular diseases in humans. The crystal structure                             a starting point for de novo design of inhibitors that
illustrates interaction of carbenoxolone with active                           could compete with nucleic acid strand for binding. The
site residues Ser170, Tyr183, and Lys187, as shown in                          authors identified two residues with which ligands
Fig. 10. In addition, two hydrophobic pockets exist on                         could interact to inhibit helicase activity: (1) Arg393,
either side of the catalytic site, which is exploited by                       which interacts with DNA strand, and (2) Cys431,
a number of adamantine containing 11b-HSD1 inhib-                              which is situated 10 Å away from Arg393, whose sulfur
itors. A proprietary structure-based drug design pro-                          atom could anchor ligand to the DNA binding site. A de
gram, Contour, was used to develop binding models of                           novo designed inhibitor, structure B shown in Fig. 11,
inhibitors containing an N-(2-adamantyl) amide moi-                            was able to interact with Arg393 but could not interact
ety. Structural insight of binding site allowed the                            with Cys431 because of lack of any functional group.
investigators to apply ligands containing an N-(2-                             For optimization of compound B, virtual libraries were
adamantyl) amide moiety in a drug design program.                              generated using MOE by varying linkers between the
With the help of the model and modeling studies, the                           two aromatic rings, whereas replacing one carboxylic
authors discovered an 11b-HSD1 inhibitor that is orally                        acid group with acceptors that have the ability to react
bioavailable in three species and is active in a primate                       with thiol. MD simulation was performed on these
pharmacodynamic model (Tice et al., 2010).                                     ligand/target complexes to evaluate stability of binding.
   1. Helicase Inhibitor. Hepatitis C virus (HCV)                              The 1-ns simulation revealed slow drifting of compound
infection affects 180 million people worldwide and is                          3 away from Cys431, which was attributed to steric
implicated in serious life-threatening liver diseases,                         hindrance of the aromatic ring. Smaller heterocycles in
including cirrhosis, which may progress to hepatocel-                          place of the aromatic ring were investigated, and linker
lular carcinoma. Kandil et al. (2009) used docking and                         chains were removed in subsequent molecules after MD
MD simulations to design selective inhibitors of HCV                           simulations showed that they provided no particular
NS3 helicase. A helicase domain cocrystallized with                            advantage. Stable interactions with Arg481 and Cys431
a strand of DNA (PDB code 1A1V) was used as                                    during MD simulations prompted synthesis and evaluation
                                                 Computational Methods in Drug Discovery                                      357

                                                                        complex data to map interactions between ligand and
                                                                        target. A knowledge based rule set obtained from the
                                                                        PDB is used to automatically detect and classify in-
                                                                        teractions into hydrogen bond interactions, charge
                                                                        transfers, and lipophilic regions (Wolber and Langer,
                                                                        2005). The Pocket v.2 (Chen and Lai, 2006) algorithm
                                                                        is capable of automatically developing a pharmaco-
                                                                        phore model from a target-ligand complex. The algo-
                                                                        rithm creates regularly spaced grids around the ligand
                                                                        and the surrounding residues. Probe atoms that re-
                                                                        present a hydrogen bond donor, a hydrogen bond ac-
                                                                        ceptor, and a hydrophobic group are used to scan the
                                                                        grids. An empirical scoring function, SCORE, is used to
                                                                        describe the binding constant between probe atoms and
                                                                        the target. SCORE includes terms to account for van der
                                                                        Waals interactions, metal-ligand bonding, hydrogen
                                                                        bonding, and desolvation effects upon binding (Wang
                                                                        et al., 1998). A pharmacophore model is developed by
                                                                        rescoring the grids followed by clustering and sorting to
                                                                        extract features essential for protein-ligand interaction.
                                                                        During rescoring, hydrogen bond donor/acceptor scores
                                                                        lower than 0.2 and hydrophobic scores lower than 0.47
                                                                        are reset to zero. Grids with three zero scores are
                                                                        filtered out, and the “neighbor number” for each grid is
                                                                        determined by counting the number of grids within 2 Å
                                                                        having non-zero score for a particular type. Grids with
                                                                        less than 50 donor neighbors, 30 acceptor neighbors, and
                                                                        40 hydrophobic neighbors are reset to zero for their donor
                                                                        score, acceptor score, and hydrophobic scores, respec-
                                                                        tively. Grids are filtered by eliminating those with three
 Fig. 11. Evolution of the design of novel HCV helicase inhibitor.      zero scores, leaving only those grids that represent key
                                                                        interaction sites. The algorithm then superimposes the
                                                                        ligand on the grid, and a given grid is selected as
of compound 4, shown in Fig. 11, in helicase assay, and it              a candidate if it is close to an atom type that can
exhibited an IC50 of 0.26 mM.                                           mediate the same interaction. Candidates with non-
                                                                        zero donor, acceptor, or hydrophobic scores are gathered
H. Pharmacophore Model                                                  into separate clusters, and the grid with highest score is
   A pharmacophore model of the target binding site                     defined as the center of donor, acceptor, or hydrophobic
summarizes steric and electronic features needed for                    property.
optimal interaction of a ligand with a target. Most                        1. Virtual Screening Using a Pharmacophore Model.
common properties that are used to define pharmaco-                     17b-Hydroxysteroid dehydrogenase type 1 (17b-HSD1)
phores are hydrogen bond acceptors, hydrogen bond                       plays an important role in the synthesis of the most
donors, basic groups, acidic groups, partial charge,                    potent estrogen estradiol. Its inhibition could be im-
aliphatic hydrophobic moieties, and aromatic hydro-                     portant for breast cancer prevention and treatment.
phobic moieties. Pharmacophore features have been                       Schuster et al. (2008) used LigandScout2.0 to generate
used extensively in drug discovery for virtual screen-                  pharmacophore models of 17b-HSD1 from cocrystalli-
ing, de novo design, and lead optimization (Yang,                       zation complexes with inhibitors (PDB codes 1EQU
2010). A pharmacophore model of the target binding                      and 1I5R). These pharmacophore models represent the
site can be used to virtually screen a compound library                 binding mode of a steroidal compound and small hybrid
for putative hits. Apart from querying data base for                    compounds (consisting of a steroidal part and an
active compounds, pharmacophore models can also be                      adenosine), respectively. The 1I5R-based pharmacophore
used by de novo design algorithms to guide the design                   model was used to screen the NCI and SPECS data
of new compounds.                                                       bases for new inhibitors using CATALYST. Best
   Structure-based pharmacophore methods are devel-                     scoring hit compounds were docked into the binding
oped based on an analysis of the target binding site or                 pocket of 1EQU using GOLD, and final selection for in
based on a target-ligand complex structure. LigandSc-                   vitro testing was performed according to the best fit
out (Wolber and Langer, 2005) uses protein-ligand                       value, visual inspection of predicted docking pose and
358                                                 Sliwoski et al.

the ChemScore (GOLD scoring function) value. Four
of 14 compounds tested in vitro showed an IC50 value
of less than 50 mM, with the most potent being 5.7 mM.
Brvar et al. (2010) applied pharmacophore models to
discover novel inhibitors of bacterial DNA gyrase B,
a bacterial type II topoisomerase originating from
gyrase and a target for antibacterial drugs. A pharma-
cophore model obtained using LigandScout was used
to screen the ZINC data base, which yielded a novel
class of thiazole-based inhibitors with IC50 value of
25 mM.
   2. Multitarget Inhibitors Using Common Pharmaco-
phore Models. Wei et al. (2008) used Pocket v.2 to
identify a common pharmacophore for two targets
involved in inflammatory signaling, human leukotri-
ene A4 hydrolase (LTA4H-h) and human nonpancre-
atic secretory phospholipase A2 (PLA2). The cocrystal
structure (PDB code 1HS6) of LTA4H-h with 2-(3-
                                                          Fig. 12. Extracting common pharmacophores of LTA4H-h and human-
amino-2-hydroxy- 4-phenylbutyrylamino)-4-methyl-          PLA2. Cyan spheres depict hydrophobic centers, red spheres represent H-
pentanoic acid (bestatin) and the structure (PDB code     bond acceptor while yellow spheres stand for feature that coordinates
                                                          with a metal. Adapted from Wei et al. (2008).
1DB4) of PLA2 with [3-(1-benzyl-3-carbamoylmethyl-2-
methyl-1H-indol-5-yloxy)propyl]phosphonic acid (in-
dole 8) were used to derive pharmacophores of the         at every 100 ps from a 2-ns MD simulation of MDM3
two targets. For LTA4H-h, six pharmacophore centers       bound to p53. The resulting 21 structures for MDM2
were identified that included four hydrophobic centers,   were used to generate a six-site pharmacophore model
one hydrogen bond acceptor, and one zinc metal            of the active site, which included three aromatic/
coordination pharmacophore. In the binding pocket of      hydrophobic sites and three hydrogen-bond donor sites. A
PLA2, three hydrophobic centers, one hydrogen bond        virtual screening of a library of 35,000 compounds
acceptor, and two calcium ion coordination centers        identified 27 hits, 23 of which were tested in a competitive
were identified. The comparison of two sets of            binding assay. Four of the tested compounds were
pharmacophore models revealed that two hydrophobic        identified as true hits, with the best inhibitor having a Ki
pharmacophores and a pharmacophore that coordi-           value of 110 6 30 nM. The dynamic pharmacophore model
nated with metal, shown in Fig. 12, was common to         was also used successfully to identify low micromolar
both proteins. The authors hypothesized that com-         inhibitors of HIV-1 integrase (Deng et al., 2005).
pounds that satisfy the common pharmacophores
would inhibit both the proteins. The MDL chemical         I. Automated De Novo Design of Ligands
data base was screened virtually with LTA4H-h and            De novo structure-based ligand design can be
PLA2 using Dock4.0 and binding conformation of the        accomplished by either a ligand-growing or ligand-
top 150,000 compounds (60% of data base) ranked by        linking approach. With the ligand-growing approach,
Dock score was extracted and checked for conformity to    a fragment is docked into the binding site and the ligand
common pharmacophores. This identified 163 com-
pounds whose binding conformations were reanalyzed
using Autodock3.5 followed by comparison with com-
mon pharmacophores. Finally, nine compounds whose
conformations matched the common pharmacophores
were tested in vitro for binding with PLA2 and LTA4H-
h. The best inhibitor, compound 10, shown in Fig. 13,
inhibited LTA4H-h at submicromolar range and PLA2
with an IC50 value of 7.3 mM.
   3. Dynamic Pharmacophore Models That Account for
Protein Flexibility. The overexpression of murine
double minute 2 oncoprotein (MDM2), which inhibits
p53 tumor suppressor, is responsible for approximately
one-half of all human cancers. Reactivation of p53-
MDM2 integration has been shown to be a novel
approach for enhancing cancer cell death (Bowman
et al., 2007). Bowman et al. (2007) extracted snapshots      Fig. 13. (A) A reported inhibitor of LTA4H-h. (B) Compound 11.
                                       Computational Methods in Drug Discovery                                        359

is extended by adding functional groups to the fragment.      contains a set of 70 reaction types that are selected
The linking method is similar in that multiple small          based on the presence of different functional groups in
fragments are docked into adjacent binding pockets of         the evolving molecule. SYNOPSIS also provides addi-
the target. Subsequently, the fragments are linked to         tional restraints for desired properties such as solubil-
each other to form a single compound. This approach is        ity. Krier et al. (2005) proposed an approach called the
a computational version of the popular structure-activity     Scaffold-Linker-Functional Group (SLF) approach,
relationship by NMR technique introduced by Shuker et         which has been implemented in de novo strategies.
al. (1996).                                                   This method is designed to create a de novo scaffold-
   Several methods have been developed that imple-            focused library that maximizes diversity and minimizes
ment both ligand-growing and ligand-linking strate-           size. A limited number of nonoverlapping functional
gies for designing ligands that can bind to a given           groups were selected that are added or removed from
target. LigBuilder (Wang et al., 2000b) builds ligands        the static scaffold core. The linker plays the role of
in a step by step fashion using a library of fragments.       varying the distances between the scaffold and func-
The design process can be carried out by various              tional groups. RECAP (Retrosynthetic Combinatorial
operations like ligand growing and linking and the            Analysis Procedure) was the first fragment generation
construction process is controlled by a genetic algo-         method to incorporate rules that limit the chemical
rithm. The target-ligand complex binding affinity is          reactions to ones used in typical combinatorial chemis-
evaluated by using an empirical scoring function. The         try techniques, thereby limiting the possible fragments
program first reads the target protein and analyzes the       as well as possible recombination patterns (Lewell et al.,
binding pocket. Depending on the choice of the user, it       1998; Degen et al., 2008).
can then either use a growing or a linking strategy. In          1. Example Application in Computer-Aided Drug
the growing strategy, a seed structure is placed in           Design. De novo design by linking fragments has
a binding pocket and then the program replaces user-          been successfully applied in the design of inhibitors of
defined growing sites with candidate fragments. This          p38 MAPK (Cogan et al., 2008), which is a key reg-
gives rise to a new seed structure that can then be used
                                                              ulator in signaling pathways that control the pro-
in further rounds of growing. For the linking strategy,
                                                              duction of cytokines such as tumor necrosis factor-a
several fragments placed at different locations on the
                                                              and interleukin-1b. Inhibitors of MAPK can potentially
target protein serve as seed structure. The growing
                                                              be used for the treatment of various autoimmune
scheme happens simultaneously on each fragment. In
                                                              diseases. Figure 14A shows four classes of interactions of
the process, the program seeks to link these fragments.
                                                              a clinical compound BIRB 796 with MAPK: (1) in-
The LUDI (Bohm, 1992) algorithm, which precedes
                                                              teraction with residues in ATP binding site (Met109), (2)
LigBuilder, primarily uses a linking strategy for ligand
                                                              interaction with the “Phe pocket” (dotted arc), (3)
design. It positions seed fragments into binding pockets
                                                              hydrophobic interaction with the kinase specificity
of the target structure, optimizing their interactions
individually. This step is followed by linking the frag-      pocket (solid arc), and (4) interaction of the urea with
ments into a single molecule. The synthetic accessibility     backbone NH-bond of Asp168 and carboxylate of Glu71.
of ligands can be taken into account. For example,            A design strategy for exploring structurally distinct
LigBuilder 2.0 analyzes designed using a chemical             scaffolds by leveraging the interactions of BIRB 796
reaction data base and a retrosynthesis analyzer              [1-(5-tert-butyl-2-p-tolyl-2H-pyrazol-3-yl)-3-[4-(2-morpho-
(Yuan et al., 2011).                                          lin-4-yl-ethoxy)naphthalen-1-yl] urea] was devised as
   The biggest challenge of de novo drug design is            follows: (1) a tert-butyl group was used as “Phe pocket”
inseparable from its greatest advantage. By defining          seed structure in place of pyrazole ring of BIRB 796, (2)
compounds that have never been seen before, one is            an N-formyl group was appended to tert-butyl fragment
invariably necessitating synthetic effort for acquisition     to access the hydrogen bonds with Glu71 and Asp168,
prior to testing. This forces any de novo protocol to         and (3) a carbonyl group was used as the second seed
incorporate synthesizability metrics into its scoring.        fragment to access the hydrogen bond with Met109 as
This increases the effort required in terms of cost,          shown in Fig. 14B. LigandBuilder software was used
yield, time, and expertise necessary. Synthesizability        to link the two seed fragments, the tert-butyl linked to
thus becomes increasingly important when designing            N-formyl group, and the carbonyl group. The program
a large number of different compounds and scaffolds.          consistently introduced a 4-tolyl group in the kinase
Tools have been designed and used to approach syn-            specificity pocket. However, LigandBuilder failed to
thesizability constraints. SYNOPSIS (SYNthesize and           predict favorable rigid linkers for connecting the tolyl
OPtimize System in Silico) (Vinkers et al., 2003) is a        group to carbonyl group, which would be essential for
commonly used tool that enforces synthesizability             carbonyl display at the proper distance to interact
throughout the design process by starting with avail-         with Met109. Modeling indicated N-linked azoles con-
able compounds and creating novel compounds by vir-           nected to tolyl group via an N-linkage as a suitable linker.
tually using known chemical reactions. This tool              Derivatives of this designed molecule were synthesized,
360                                                                   Sliwoski et al.

                                                                            The inhibitor was successful in inhibiting angiogenic
                                                                            processes in zebrafish embryo and athymic mice with
                                                                            human tumor xenografts.

                                                                            J. Strategies for Important Classes of Drug Targets
                                                                              Protein kinases and GPCRs are the most frequently
                                                                            targeted classes in drug discovery. About a dozen drugs
                                                                            that target kinases have been approved for clinical use
                                                                            in the field of cancer and more than a hundred are
                                                                            undergoing clinical trials. Kinase inhibitors have been
                                                                            found to be useful in several other conditions like
                                                                            inflammatory diseases, treatment of hypertension, and
                                                                            Parkinson’s disease (Cohen and Alessi, 2013). Modu-
                                                                            lators of GPCRs represent 27% of all clinically ap-
                                                                            proved drugs. Diseases associated with loss of function
                                                                            include congenital hypothyroidism, congenital bowel
                                                                            obstruction, abnormal breast and bone development,
                                                                            and loss of function mutation in type 5 chemokine
                                                                            receptor leading to resistance to HIV infection. In ad-
                                                                            dition, there are several gain-of-function disorders such
Fig. 14. Design strategy for inhibitors of p38 MAPK. (A) Key interactions
of BIRB-796 inhibitor with MAPK. (B) A fragment linking strategy to link    as night blindness due to constitutive active rhodopsin,
two seed structures was applied using LigBuilder. A tert-butyl phenyl       hyperthyrodism, neonatal hyperparathyroidism, etc. In
fragment was used in the first pocket, whereas a carbonyl fragment was
used to access the hydrogen bond with Met109 in the second site. An N-      general, drugs targeting GPCRs come under two ca-
formyl group was attached to the first seed fragment to access hydrogen     tegories: (1) agonists stimulate GPCRs and (2) anta-
bonds with Glu71 and Asp168. (C) General structure of optimized
structures which showed potent activity. (D) R group for compound 28,
                                                                            gonists that block the activation.
which showed IC50 value of 83 nM. Adapted from Cogan et al. (2008).           Kinase 3D structures are abundantly available in the
                                                                            PDB. A large number of 3D structures have also been
                                                                            developed by means of homology modeling based on
leading to the discovery of compound 28 shown in Fig.                       templates having highest sequence similarity with
14D, which exhibited an IC50 value of 83 nM.                                targets. Docking studies with kinases, however, indicate
  The fragment extension approach was used by Zhang                         that similarity of binding site influences docking pre-
et al. (2011) in the discovery of inhibitors of vascular                    diction (Tuccinardi et al., 2010). In addition, kinases’
endothelial growth factor (VEGF) receptor 2 (VEGFR2),                       binding sites have high plasticity, allowing adaptation
a therapeutic target for tumor-induced angiogenesis.                        to interact with ligands (Rabiller et al., 2010). This
The authors used quinazoline as the seed fragment,                          makes for a good argument to go for ligand-induced
because three of the nine clinically approved kinase                        homology modeling. A straightforward approach is to
inhibitor drugs are 4-anilinoquinazoline derivatives (Li                    use homology models created from a template cocrys-
et al., 2010a). These inhibitors bind the active site of                    tallized with a ligand similar to the one of interest.
their respective targets such that the quinazoline ring is                  Tuccinardi et al. (2010) found that this approach
located at the front of ATP binding pocket. The ligand                      yielded models that could be reliable for docking
building process involved placing the quinazoline                           studies. Ideally homology models based on multiple-
fragment in the binding pocket in the same orientation                      templates may be used in docking and selected on the
as found for known inhibitors. The design strategy                          ability to generate conserved interactions. ATP-
sought to create a ligand that would extend to fit a                        competing inhibitors typically form at least one hydro-
specific hydrophobic pocket at the back of the ATP                          gen bond with a backbone amide or carbonyl group in
binding cleft. An NH2, OH, or SH group was added in                         the hinge region (Cheng et al., 2012). Docking results
the C4 position of the quinazoline ring to allow for a                      can be improved by keeping constraints to preserve
turn owing to orientation of quinazoline and the spatial                    conserved interactions (Ravindranathan et al., 2010).
arrangement of the hydrophobic pocket. A fragment-                          Kinases undergo receptor rearrangement upon ligand
growth-based de novo method was applied in which                            binding (Rabiller et al., 2010). The ATP binding pocket
various fragments (approximately 1200 fragments)                            has highly conserved residues, which is an obstacle for
were allowed to grow on the turn fragment to extend                         development selective kinase inhibitors and requires
into the hydrophobic pocket. Designed molecules were                        the exploitation of an adjacent “allosteric pocket.”
then rescored and ranked using GOLD. The design process                     Mimicking conformational change of kinases, and not just
led to the development of a potent and specific VEGFR2                      side-chain flexibility, improves the success of kinase
inhibitor, SKLB1002 [2-((6,7-dimethoxyquinazolin-4-                         inhibitor docking (Cavasotto and Abagyan, 2004; Rabiller
yl)thio)-5-methyl-1,3,4-thiadiazole], shown in Fig. 15.                     et al., 2010). Cavasotto and Abagyan (2004) reported
                                               Computational Methods in Drug Discovery                                                  361




Fig. 15. (A) Chemical structure of SKLB1002. (B) SKLB1002 is docked into the active site of VEGFR2, showing interactions between SKLB1002 and
VEGFR2 by using the in silico model. (C) A 2D interaction map of SKLB1002 and VEGFR2. Adapted from Zhang et al. (2011).


that incorporating protein flexibility in ligand docking                progress has been made in de novo loop modeling,
is essential.                                                           loopless models provide practical alternatives in cases
   GPCRs play a central role in human physiology and                    where de novo modeling fails. de Graaf et al. (2008) re-
are prime targets for drug discovery for different                      commended loopless models of GPCRs for virtual
indications such as cardiovascular, metabolic, neuro-                   screening unless high homology targets or receptor
degenerative, and oncologic diseases. High-resolution                   specific data were available. Finally, receptor ensemble
crystal structures of GPCRs have become available                       docking studies have shown promising results compared
only recently and are sparse. de Graaf and Rognan                       with one binding site conformation in terms of signifi-
(2009) studied the effect of template choice on docking.                cant improvement in virtual screening yields (Vilar
The results indicate that multiple-template-based mod-                  et al., 2011).
els performed slightly better than single-template
models if all templates shared low sequence identity
                                                                        III. Ligand-Based Computer-Aided Drug Design
with the target. Fragment-based methods like
I-TASSER (Zhang, 2008) have performed well in CASP.                       The ligand-based computer-aided drug discovery
I-TASSER takes a hierarchical approach to homology                      (LB-CADD) approach involves the analysis of ligands
modeling by using fragments from template structures                    known to interact with a target of interest. These
and assembling multiple fragments based on threading                    methods use a set of reference structures collected from
alignment. Ligand-induced homology modeling using                       compounds known to interact with the target of
LiBERO (Katritch et al., 2010) has shown promise in                     interest and analyze their 2D or 3D structures. The
terms of percentage of correctly predicted native con-                  overall goal is to represent these compounds in such
tacts. MD refinement of homology models of GPCRs has                    a way that the physicochemical properties most im-
demonstrated benefits (Yarnitzky et al., 2010). The                     portant for their desired interactions are retained,
accurate modeling of extracellular loops is essential                   whereas extraneous information not relevant to the
because they are important for ligand recognition as has                interactions is discarded. It is considered an indirect
been demonstrated by several site-directed mutagenesis                  approach to drug discovery in that it does not necessitate
studies (Bokoch et al., 2010). Although considerable                    knowledge of the structure of the target of interest. The
362                                                     Sliwoski et al.

two fundamental approaches of LB-CADD are (1) se-             incorporating information from the simpler ones. For
lection of compounds based on chemical similarity to          example, many 2D and 3D descriptors use physicochem-
known actives using some similarity measure or (2) the        ical properties to weight their functions and to describe
construction of a QSAR model that predicts biologic           the overall distribution of these properties.
activity from chemical structure. The difference between         1. Functional Groups. Functional groups are de-
the two approaches is that the latter weights the features    fined by the International Union of Pure and Applied
of the chemical structure according to their influence on     Chemistry as atoms or groups of atoms that have
the biologic activity of interest, whereas the former does    similar chemical properties across different compounds.
not. The methods are applied for in silico screening for      These groups are attached to a central backbone of the
novel compounds possessing the biologic activity of           molecule, also called scaffold or chemotype. The spatial
interest, hit-to-lead and lead-to drug optimization, and      positioning of the functional groups achieved by the
also for the optimization of DMPK/ADMET properties.           backbone defines the physical and chemical properties
LB-CADD is based on the Similar Property Principle,           of compounds. Therefore, the location and nature of
published by Johnson et al. (1990), which states that         functional groups for a given compound contain key
molecules that are structurally similar are likely to have    information for most ligand-based CADD methods.
similar properties. LB-CADD approaches in contrast to         There are many different kinds of functional groups
SB-CADD approaches can also be applied when the               including those that contain hydrocarbons, halogens,
structure of the biologic target is unknown. Addition-        oxygens, nitrogens, sulfur, phosphorous, etc. Func-
ally, active compounds identified by ligand-based vir-        tional groups include alcohols, esters, amides, carbox-
tual high-throughput screening (LB-vHTS) methods are          ylates, ethers, nitro group, thiols, etc. (March, 1977)
often more potent than those identified in SB-vHTS               Functional groups can either be described explicitly
(Stumpfe et al., 2012).                                       by their atomic composition and bonding or may be
                                                              implicitly encoded by their general properties. For
A. Molecular Descriptors/Features                             example, under physiologic conditions carboxyl groups
   LB-CADD techniques use different methods for               are often negatively charged, whereas amine groups
describing features of small molecules using computa-         are positively charged. This property is accurately
tional algorithms that balance efficiency and informa-        reflected in the structure of the functional group but
tion content. The optimal descriptor set depends on the       also in the charge computed from that structure.
biologic function predicted as well as on the LB-CADD         Because it is the properties conferred by the functional
technique used, and therefore many different algo-            groups that are most important to the biochemical
rithms for deriving chemical information have been            activity of a given compound, many CADD applications
developed and used. Molecular descriptors can be struc-       treat functional groups containing different atoms
tural as well as physicochemical and can be described on      but conferring the same properties as similar or even
multiple levels of increasing complexity. Information         identical. For example, the capacity for hydrogen
described can include properties such as molecular            bonding can heavily influence a molecule’s properties.
weight, geometry, volume, surface areas, ring content,        These interactions frequently occur between a hydro-
rotatable bonds, interatomic distances, bond distan-          gen atom and an electron donor such as oxygen or
ces, atom types, planar and nonplanar systems, mole-          nitrogen. Hydrogen bonding interactions influence the
cular walk counts, electronegativities, polarizabilities,     electron distribution of neighboring atoms and the
symmetry, atom distribution, topological charge in-           site’s reactivity, making it an important functional
dices, functional group composition, aromaticity in-          property for therapeutic design. Commonly, hydrogen
dices, solvation properties, and many others (Cramer          bonding groups are separated as hydrogen bond donors
et al., 1988; Randic, 1995; Schuur et al., 1996; Bravi        with strong electron-withdrawing substituents (OH,
et al., 1997; Hemmer et al., 1999; Pearlman and               NH, SH, and CH) and hydrogen bond acceptor groups
Smith, 1999; Hong et al., 2008; Roberto Todeschini,           (PO, SO, CO, N, O, and S) (Pimentel and McClellan,
2010). These descriptors are generated through                1960; Vinogradov and Linnell, 1971). The applications
knowledge-based, graph-theoretical methods, molecular-        Phase, Catalyst, DISCO, and GASP (Genetic Algo-
mechanical, or quantum-mechanical tools (Acharya et al.,      rithm Superposition Program) as well as Pharmaco-
2011; Marrero-Ponce et al., 2012) and are classified          phore mapping algorithms discussed in greater detail
according to the “dimensionality” of the chemical re-         below focus primarily on hydrogen-bond donors,
presentation from which they are computed (Ekins et al.,      hydrogen-bond acceptors, hydrophobic regions, ion-
2007): 1D, scalar physicochemical properties such as          izable groups, and aromatic rings.
molecular weight; 2D, molecular constitution-derived             2. Prediction of Psychochemical Properties. Descriptors
descriptors; 2.5D, molecular configuration-derived descrip-   within the same dimensionality can show a range of
tors; 3D, molecular conformation-derived descriptors.         complexity. The simplest ones, such as molecular
These different levels of complexity, however, are over-      weight and number of hydrogen bond donors, are
lapping with the more complex descriptors, often              relatively simple to compute. These can be rapidly
                                        Computational Methods in Drug Discovery                                      363

and accurately computed. More complex descriptors              total transfer dropped below a cutoff. The total charge of
such as solubility and partial charge are more difficult       an atom is then calculated as the sum of the individual
to compute. However, the higher information content            charge transfers after the iteration.
provided by these descriptors makes them extremely                For small-member rings, special bonds based on the
useful for model development. (Zhou et al., 2010).             valence bond model (Coulson and Moffitt, 1947) were
Therefore, prediction of physicochemical properties            used as additional parameters in the PEOE method
is a critical step in developing effective molecular           (Guillen and Gasteiger, 1983). The valence bond model
descriptors. The trade-off in computing such descriptors       states that the bonds of three- and four-membered ring
is between the high speed needed to encode thousands           systems arise from orbitals with varying amounts of s
of molecules and sufficient accuracy.                          and p character depending on the type and number of
   a. Electronegativity and partial charge. Electron           rings involved and whether exo- or endocyclic bonds
distribution plays an important role in a molecule’s           are considered. The extra coefficients provided charge
properties and activities. Therefore, it was important         dependence for the different hybridization states in-
to develop a descriptor that is capable of modeling the        terpolated from the values of electronegativities for
charge distribution over an entire molecule. A useful          sp3, sp2, sp, and p states (Hinze and Jaffe, 1962).
form of this descriptor was to assign a partial charge to         Gasteiger and Saller (1985) introduced a method for
all atoms in a molecule. Initially, electron distribution      applying the PEOE method to molecules with multiple
could be assigned to individual atoms through quan-            resonance structures. Charge distribution in p systems
tum mechanical calculations. However, when screen-             could be calculated on the basis of resonance structure
ing thousands or millions of compounds, a much faster          weights. These weights were calculated by including
and more efficient method is necessary. Gasteiger and          a topological weight and electronic weight. The topolog-
Marsili (1980) developed a method for assigning partial        ical weight was based on whether resonance structures
charges to individual atoms called the Partial Equal-          involved the loss of covalent bonds, decrease in aromatic
ization of Orbital Electronegativity (PEOE). This              systems, or charge separation. The electronic weight was
method is based on a definition of electronegativity in-       based on the idea that resonance structures are more
troduced by Mulliken (1934) that relates electronega-          important when a negative charge is localized on the
tivity of an atom to its ionization potential I and            more strongly electronegative atom. Therefore, it was
electron affinity E with the equation electronegativity        a measure of how well the donor atom can donate its lone
= 1/2(I + E). The values for E and I depend on the             pair of electrons and how stable is a negative charge on
valence state of the atom, and Hinze and Jaffe (1962)          the acceptor atom. To calculate this weight, the el-
and Hinze et al. (1963) introduced the concept of orbital      ectronegativity concept is applied. Finally, by adding the
electronegativity, which was capable of defining elec-         changes in charge of the individual resonance structures
tronegativity of a specific orbital in a given valence         to the scaling factor the charge distribution could be
state. Orbital electronegativities depend on hybridiza-        calculated. Orbital electronegatives are often imple-
tion and occupation number of the orbital.                     mented into s and p bond systems. Standard connection
   Electronegativity equalization was proposed by              tables describe localized connections between two atoms
Sanderson (1951, 1960) and stated that bonded atoms            that contain twice the number of electrons per bond
changed electron density until total equalization of           order (single bonds contain two electrons, double bonds
electronegativity was reached. However, this simple            contain four, etc.). This valence bond structure, however,
model led to chemically unacceptable calculations. The         is insufficient to describe some compounds and to
PEOE method is an improvement to this electroneg-              distinguish between the different excited states of a
ativity equalization model that produces more ap-              molecule. Separating s and p electrons has been
propriate results by adding some complexity to the             shown to be advantageous to this representation scheme
equalization of electronegativities. Gasteiger and Mar-        (Gasteiger, 1979). Bauershmidt and Gasteiger (1997)
sili (1980) first introduced an approximation function         describe computational representation of chemical spe-
that joins the electronegativity values of an atom in its      cies using three electron systems: s-electron systems,
anionic, neutral, and cationic state with appropriate          p-electron systems, and coordinative bonds.
ionization potentials and electron affinities and relates         s-Electron systems contain electrons localized in the
orbital occupation with orbital electronegativity. They        s part of a bond and single bond electrons. These
also added a damping function to account for the fact          systems may consist of more than two atoms when
that when charge transfer is occurring an electrostatic        multicenter bonds are described, including overlapping
field is generated, inhibiting further electron transfer       orbitals that point into a central region between bonded
and preventing a complete equalization. Finally, they          atoms and open bridging a-electron systems where one
introduced an iterative procedure to account for the fact      atom is located between the other atoms part of the
that modified electronegativities after charge transfer        same system. p-Electron systems encode free electrons.
give rise to new charge separations. Progressive iterations    One p-electron system is generated for each electron
included wider spheres of neighboring atoms until the          pair. For example, the electrons of a triple bond are
364                                                     Sliwoski et al.

distributed into one s-electron system and two p-elec-        water) is an important molecular descriptor that has
tron systems, each with two electrons. Properties such        been widely used in QSAR since the work of Leo et al.
as orbital electronegativity and partial charges are more     (1971). Lipinksi’s rule of five, a class set of rules des-
accurately described using the s- and p-electron sys-         cribing the “druggability” of a compound, includes mea-
tems. Therefore, it is common to implement descriptors        surement of the compound’s logP. Traditionally, logP can
separated as s charges, p charges, s electronegativity,       be calculated experimentally by measuring its partition-
and p electronegativity.                                      ing behavior in the insoluble mixture of n-octanol and
   These methods provide a means to quantitatively            water and reflects the molecule’s hydrophobicity. This
calculate electronegativity and partial charge on a per-      molecular property has been shown to be important in
atom basis without the need for quantum mechanics.            solubility, oral availability, transport, penetration of
PEOE charges have been shown to be useful in-                 the blood-brain-barrier, receptor binding, and toxicity
formation for predicting chemical properties such as          (Hansch et al., 1962, 1987). For virtual screening
taste (Belitz et al., 1979). Additionally, these properties   applications, several methods for calculating logP based
are often used to weight three-dimensional descriptors        on molecular constitution have been established.
that would, on their own, only capture purely struc-            LogP calculations largely rely on an additive method
tural information. By weighting these descriptors with        introduced by Rekker and Mannhold (1992) in which
these properties, information regarding the three-            the contributions to logP by basic fragments of a mo-
dimensional distribution of electrons is available.           lecule (atoms and functional groups) are summed. Ad-
   b. Polarizability. Effective polarizability or mean        ditivity methods improved with the incorporation of
molecular polarizability is another widely used molec-        molecular properties have also been used to calculate
ular descriptor. It quantifies the response of electron       logP (Kellogg et al., 1991; Meng et al., 1994).
density to an external field to give an induced dipole          Wang et al. (1997) developed the very popular
moment (Le Fèvre, 1965). Polarizability contributes to        additivity method called XLOGP. This method origi-
dispersion forces and influences intermolecular inter-        nally defined 80 basic atom types for carbon, nitrogen,
actions (a fast empirical method for the calculation of       oxygen, sulfur, phosphorous, and halogen atoms. Hy-
molecular polarizability). Brauman and Blair (1968)           drogen atoms are implicitly included in the different
described stabilization effects of substituent polariz-       atom types. Additionally, correction factors were applied
ability. For example, induced dipole moments in un-           to account for specific intramolecular interactions that
substituted alkyl groups are believed to stabilize            can affect a molecule’s logP beyond each of the frag-
charges in gaseous ions formed by protonation or de-          ments on their own. This method was later improved to
protonation (Gasteiger and Hutchings, 1984). The              include 90 atom types and 10 correction factors (Wang
magnitude of the induced dipole is calculated as the          et al., 2000a).
product of the electric field operator and the polariz-         Correction factors were necessary and determined
ability tensor of the molecule. The average polarizabil-      empirically due to the fact that many logP calculations
ity of a molecule is calculated as the average of the         based on simple summations were incorrect. For
three principal components of this tensor (Glen, 1994).       example, compounds with long hydrocarbon chains
   Miller and Savchik (1979) introduced a formula for         had underestimated logP because of their flexibility and
calculation of mean molecular polarizabilities using          aggregation behavior, atoms bonded to two or more
a polarizability contribution for each atom based on its      halogen atoms had altered properties due to dipole
atom type and hybridization state and the total number        shielding, internal hydrogen bonding, the unusually
of electrons in the molecule. Gasteiger and Hutchings         strong internal hydrogen bonding with salicylic acids,
(1983) improved this formula to account for the at-           and the existence of a-amino acids as zwitterions. Ad-
tenuation of substituent influence. This was accom-           ditionally, correction factors are included for aromatic
plished through the introduction of a damping factor          nitrogen pairs, ortho sp 3 oxygen pairs, para donor
dependent on the distance in bonds between the atom           pairs, sp2 oxygen pairs, and amino sulfonic acids.
and the charged reaction center.                                Xing and Glen (2002) introduced an alternative logP
   Glen (1994) defined a method for calculating static        calculation that was based on the evidence that
molecular polarizability using a modified calculation of      molecular size and hydrogen-bonding ability account
atomic nuclear screening constants based on effective         for a major part of logP. They created a statistical model
nuclear charge described by Slater (1930). This calcula-      by combining molecular size and dispersion interactions
tion divides electrons into different groups with different   using molecular polarizability and the sum of squared
shielding constants. These shielding constants reflect        partial atomic charges on oxygen and nitrogen atoms.
the fact that inner-shell electrons modify the view of the    The final model showed that molecular polarizability is
nucleus for outer-shell electrons and adjust the field of     more significant than atomic charges and that an in-
nuclear charge for each group of electrons.                   crease in polarizability is correlated with an increase in
   c. Octanol/water partition coefficient. LogP (loga-        logP, whereas a decrease in charge densities on nitrogen
rithm of partition coefficient between n-octanol and          and oxygen correlated with a decrease in logP. They
                                        Computational Methods in Drug Discovery                                      365

theorized that the importance of molecular polarizabil-           Commonly used fingerprints include the ISIS (In-
ity on logP was due in part to the relative energy             tegrated Scientific Information System) keys with 166
required for a larger molecule to create a cavity in water     bits and the MDL (Molecular Design Limited) MACCS
or octanol.                                                    (Molecular ACCess System) keys (Durant et al., 2002)
   3. Converting Properties into Descriptors. Molecule         with 960 bits. The ISIS keys are small topological
properties are converted into numerical vectors of             substructure fragments, whereas the MACCS keys
descriptors for analysis. This conversion is needed to         consist of the ISIS keys plus algorithmically generated
ensure that descriptions of molecules have a constant          more abstract atom-pair descriptors. MDL keys are
length independent of size. Each position in the vector        commonly used when optimizing diversity (McGregor
of descriptors encodes a well-defined property or              and Pallai, 1997; Roberto Todeschini, 2010). For exam-
feature that facilitates comparison by mathematical            ple, the PubChem data base uses a fingerprint that is
algorithms.                                                    881 bits long to rank substances against a query
   a. Binary molecular fingerprints. Fingerprints are          compound. This fingerprint is comprised of the number
bit string representations of molecular structure and/or       and type of elements, ring systems (saturated and un-
properties (Bajorath 2001, 2002). They encode various          saturated up to a size of 10), pairwise atom combina-
molecular descriptors as predefined bit settings (Auer         tions, sequences, and substructures (Hutter, 2011).
and Bajorath, 2008), i.e., representation as 1 or 0, where        b. 2D description of molecular constitution. 2D
1 means descriptor is present or 0 if not. This allows         descriptors can be computed solely from the constitution
chemical identity to be unambiguously assigned by the          or topology of a molecule, whereas 3D descriptors are
presence or absence of features (Hutter, 2011). The            obtained from the 3D structure of the molecule (Ekins
features described in a molecular fingerprint can vary in      et al., 2007). Many 2D molecular descriptors are based
number and complexity (from hundreds of bits for               on molecular topology derived from graph-theoretical
structural fragments to thousands for connectivity finger-     methods. Topological indices treat all atoms in a mole-
prints and millions for the complex pharmacophore-like         cule as vertices and index-specific information for all
fingerprints) (Auer and Bajorath, 2008), depending on          pairs of vertices. A simple topological index, for ex-
the computational resources available and the intended         ample, will contain only constitutional information such
application. Fingerprints that rely solely on interatomic      as which atoms are directly bound to each other. This is
connectivity, i.e., molecular constitution, are known as       known as an adjacency matrix and an entry of 1 for
2D fingerprints (Hutter, 2011). In the prototypic 2D           vertices vi and vj if their corresponding atoms are
keyed fingerprint design, each bit position is associated      bonded, and an entry of 0 for vi and vi indicates that the
with the presence or absence of a specific substructure        corresponding atoms are not directly bonded (Trinajstic,
pattern, for example carbonyl group attached to sp3            1992). For an adjacency matrix, the sum of all entries is
carbon, hydroxyl group attached to sp3 carbon, etc.            equal to twice the total number of bonds in the molecule.
(Barnard and Downs, 1997).                                        Complex topological indices are created by performing
   Molecular structure itself comprises several levels of      specific operations to an adjacency matrix that allow for
organization between the atoms within a molecule,              the encoding of more complex constitutional information.
and, therefore, fingerprints may differ in their levels of     These indices are based on local graph invariants that
organization too. For example, the simplest fingerprint        can represent atoms independent of their initial vertex
may contain the information that a given compound              numbering (Devillers and Balaban, 1999). For example,
contains six carbon atoms and six hydrogen atoms.              topological indices may contain entries for the number of
However, up to 217 different isomers can contain this          bonds linking the vertices. Information gathered from
fingerprint. Adding connectivity increases the specific-       such an index can include the number of bonds linking
ity of the fingerprints but does not necessarily provide       all pairs of atoms and the number of distinct ways a path
discrimination between stereoisomers. These molecules          can be superimposed on the molecular graph. A topo-
are not identical despite having equal constitutions and       logical index that includes information such as heter-
2D fingerprints that are insufficient to describe their        oatoms and multiple bonds through the weighting of
structures. Therefore, considerable effort is taken to         vertices and edges was introduced by Bertz (1983).
ensure the efficient application of fingerprints without       Randic and Basak (2001) introduced an augmented
sacrificing important molecular characteristics. One ex-       adjacency matrix by replacing the zero diagonal entries
tension to fingerprints is the use of hash codes. These        (where vi = vj) with empirically obtained atomic
are bit strings of fixed length that contain information       properties. This adjacency matrix includes atom type
about connectivity, stereo centers, isotope labeling, and      information as well as connectivity (Randic and Basak,
further properties. This information is then compressed        2001). Topological indices that describe the molecular
to avoid redundancies (Ihlenfeldt and Gasteiger, 1994).        charge distribution as evaluated by charge transfers
Unfortunately, it is not always obvious which of these         between pairs of atoms and global charge transfers have
characteristics are important in a given context and           also been developed (Galvez et al., 1994, 1995). Addi-
which are not (Hutter, 2011).                                  tionally, topological indices known as geometrical indices
366                                                       Sliwoski et al.

have been derived to describe molecular shape. For              extends the width of all peaks to allow for small changes
example, the shape index E measures how elongated is            in interatomic distances.
the molecular graph (Galvez et al., 1995, 1998).                   GRIND (Grid-Independent Descriptor) is another
Statistical methods such as linear discriminant analysis        3D descriptor that does not require prior alignment
are often applied to topological indices and biologic pro-      (Pastor et al., 2000). This set of descriptors was designed
perties to create predictive descriptors relating indices to    to retain characteristics that could be directly traced to
molecular activity (Galvez et al., 1994, 1995).                 the molecules themselves, rather than producing purely
   Topological autocorrelation (2D autocorrelation) is          mathematical descriptors that are not obviously related
designed to represent the structural information of             to the molecular structures they describe. GRIND is
a molecular diagram as a fixed-length vector that can be        comprised of three steps. The first step is to calculate
applied to molecules of any shape or size. It encodes the       a molecular-interaction field (MIF). The MIF is calcu-
constitutional information as well as atom property             lated using probes with different chemical properties to
distribution by analyzing the distances between all             scan the molecule and identify regions showing favor-
pairs of atoms. Topological autocorrelations are inde-          able interaction energy (Goodford, 1985).
pendent of conformational flexibility because all dis-             The initial MIFs generated may contain up to
tances are measured as the shortest path of bonds               100,000 nodes. Therefore, the second step of GRIND
between the two atoms. The autocorrelation vector is            reduces this set of nodes to focused regions of greatest
created by summing all products for atom pairs within           favorable interaction energies. Initial implementation
increasing distance intervals in terms of number of             of GRIND used a Fedorov-like optimization algorithm
bonds. In other words, it creates a frequency plot for          (Fedorov, 1972) to reduce the number of nodes to
a specific range of atom pair distances. By including           several hundred by considering both the intensity of a
atom property coefficients for all atom pairs, autocorre-       field and the mutual node-node distances between the
lations are capable of plotting the arrangement of              selected nodes. In the second iteration of GRIND
specific atom properties. For example, information such         (GRIND-2), this method was replaced with a new
as the frequency at which two negatively charged atoms          algorithm called AMANDA (Duran et al., 2008).
are three bonds apart versus four bonds apart is stored         Although the original GRIND requires users to define
in an autocorrelation plot that has been weighted by            the number of nodes to extract per molecule, AMANDA
partial atomic charge (Moreau and Broto, 1980).                 allows GRIND-2 to automatically adjust the number of
   c. 3D Description of molecular configuration and             nodes per compound. After a prefiltering step in which
conformation. The physicochemical meaning of topo-              all nodes failing an energy cutoff are removed, every
logical indices and autocorrelations is unclear and             atom in the molecule is assigned a set of nodes and the
incapable of representing some qualities that are in-           number of nodes to extract per atom is calculated
herently three-dimensional (stereochemistry). 3D molec-         using a weighting factor and function that automatically
ular descriptors were developed to address some of these        assigns more nodes to larger regions. The node selection
issues (Kubinyi., 1998).                                        uses a recursive technique that is designed to initially
   The 3D autocorrelation is similar to the 2D autocor-         assign selection weight to energy values. As the
relation but measures distances between atoms as                iterations continue through lower energy nodes, how-
Euclidian distances between their 3D coordinates in             ever, the internode distances become more important
space. This allows a continuous measure of distances            than the individual energy score of each node.
and encodes the spatial distribution of physicochemical            The final step of GRIND-2 (and GRIND) encodes this
properties. Instead of summing all pairs within discrete        set of nodes into descriptors using auto- and cross-
shortest path differences, the pairs are summed into            correlation methods. Pairs of interaction energies are
interval steps (Broto et al., 1984).                            multiplied and only the greatest product is retained for
   Radial distribution functions (RDFs) is another very         each internode distance. This is called maximum auto-
popular 3D descriptor. It maps the probability distri-          and cross-correlation and allows for GRIND-2 (and
bution to find an atom in a spherical volume of radius          GRIND) to contain information that directly correlates
r. In its simplest form, the RDF maps the interatomic           with the initial molecular structure.
distances within the entire molecule. Often it is com-             GRIND-PP (Duran et al., 2009) improves GRIND-2 by
bined with characteristic atom properties to fit the re-        removing much of the inherent repetition in the cal-
quirements of the information to be represented                 culated descriptors. Structural features are repeated
(Hemmer et al., 1999). RDFs not only provide informa-           across many GRIND-2 variables and this can artificially
tion regarding interatomic distances between atoms and          assign importance to some structural features while
properties, they reflect other information such as bond         reducing computational efficiency (Pastor, 2006). Prin-
distances, ring types, and planar versus nonplanar              ciple properties replace the original variables in GRIND
molecules. These functions allow estimation of molecular        and are calculated using principle component analysis.
flexibility through the use of a “fuzziness” coefficient that   These variables are linear combinations of the original
                                        Computational Methods in Drug Discovery                                      367

variables selected to explain as much of the variance in       extended collection of compounds that can be tested
the original set of variables as possible.                     for improved activity over the lead. In many sit-
   Comparative field molecular analysis (CoMFA)                uations, 2D similarity searches of data bases are
(Cramer et al., 1988) is a 3D-QSAR technique that              performed using chemotype information from first
aligns molecules and extracts aligned features that can        generation hits, leading to modifications that can be
be related to biologic activity. This method focuses on        evaluated computationally or ordered for in vitro
the alignment of molecular interaction fields rather           testing (Talele et al., 2010). Bologa et al. (2006) used
than the features of each individual atom. CoMFA was           2D fingerprint and 3D shape-similarity searches to
established over 20 years ago as a standard technique          identify novel agonists of the estradiol receptor family
for constructing 3D models in the absence of direct            receptor GPR30. Estrogen is an important hormone
structural data of the target. In this method, molecules       responsible for many aspects of development of physi-
are aligned based on their 3D structures on a grid and         ology of tissues (Hall et al., 2001; Osborne and Schiff,
the values of steric (Van der Waals interactions) and          2005). The GPCR GPR30 has recently been shown to
electrostatic potential energies (Coulombic interactions)      bind estrogen with high affinity and its specific role in
are calculated at each grid point. Comparative molec-          estrogen-regulated signaling is being studied (Revankar
ular similarity indices (CoMSIA) is an important               et al., 2005). This group used virtual screening to
extension to CoMFA. In CoMSIA, the molecular field             identify compounds selective for GPR30 that could be
includes hydrophobic and hydrogen-bonding terms in             used to study this target. 10,000 molecules provided by
addition to the steric and Coulombic contributions.            Chemical Diversity Laboratories were enriched with
Similarity indices are calculated instead of interaction       GPCR binding ligands and screened for fingerprint-
energies by comparing each ligand with a common                based similarity to the reference molecule 17b-estradiol.
probe and Gaussian-type functions are used to avoid            Fingerprints used were Daylight and MDL and simi-
extreme values (Klebe et al., 1994). One important             larities were scored using Tanimoto and Tversky
limitation to these methods, however, is that their            scores. The top 100 ranked hits were selected for
applicability is limited to static structures of similar       biologic testing and a first-in-class selective agonist
scaffolds while neglecting the dynamical nature of the         with a Ki of 11 nM for GPR30 was discovered (Bologa
ligands (Acharya et al., 2011).                                et al., 2006).
                                                                  Stumpfe et al. (2010) used SecinH3 and analogs as
B. Molecular Fingerprint and Similarity Searches               reference compounds for a combined fingerprint and
   Molecular fingerprint-based techniques attempt to           fingerprint-based support vector machine modeling
represent molecules in such a way as to allow rapid            screen aimed at inhibitors targeting the multifunc-
structural comparison in an effort to identify structur-       tional cytohesins. Cytohesins are small guanine nucle-
ally similar molecules or to cluster collections based on      otide exchange factors that stimulate Ras-like GTPases,
structural similarity. These methods are less hypoth-          which control various regulatory networks implicated in
esis driven and less computationally expensive than            a variety of diseases (Klarlund et al., 1997; Ogasawara
pharmacophore mapping or QSAR models (see sections             et al., 2000; Fuss et al., 2006). For example, cytohesin-1
III.C and III.E). They rely entirely on chemical structure     has been shown to be involved in MAPK signaling in
and omit compound known biologic activity, making the          tumor cell proliferation and T-helper cell activation
approach more qualitative in nature than other LB-             (Kliche et al., 2001; Perez et al., 2003), and cytohesin-3
CADD approaches (Auer and Bajorath, 2008). Addition-           was identified as an essential component of the pho-
ally, fingerprint-based methods consider all parts of the      sphatidylinositol 3-kinase-based insulin signaling in
molecule equally and avoid focusing only on parts of           liver cells (Fuss et al., 2006; Hafner et al., 2006). The
a molecule that are thought to be most important for           group screened approximately 2.6 million compounds in
activity. This is less error prone to overfitting and          the ZINC data base (Irwin and Shoichet, 2005), and the
requires smaller datasets to begin with. However, model        top 145 candidates were selected for biologic testing. Of
performance suffers from the influence of unnecessary          those tested, 40 compounds showed measurable activ-
features and the often narrow chemical space evaluated         ity, and 26 were more potent than SecinH3 (Stumpfe
(Auer and Bajorath, 2008). Despite this drawback, 2D           et al., 2010).
fingerprints continue to be the representation of choice          Ijjaali et al. (2007) created 2D pharmacophoric fin-
for similarity-based virtual screening (Willett, 2006). Not    gerprints using a query dataset of 19 published T-type
only are these methods the computationally least ex-           calcium channel blockers. T-type calcium channels
pensive way to compare molecular structures (Hutter,           underlie the generation of rhythmical firing patters
2011), but their effectiveness has been demonstrated in        in the central nervous system and have been impli-
many comparative studies (Willett, 2006).                      cated in the pathologies of epilepsy and neuropathic
   1. Similarity Searches in LB-CADD. Fingerprint              pain (Huguenard and Prince, 1992; Perez-Reyes, 2003;
methods may be used to search data bases for compounds         Bourinet and Zamponi, 2005). Specifically, T-type
similar in structure to a lead query, providing an             calcium channel 3.2 has been identified as a promising
368                                                     Sliwoski et al.

target for novel analgesic drugs for pathologic pain          ligand sets into a clustered map. Keiser et al. (2007,
syndromes (Bourinet and Zamponi, 2005). A data base           2009) collected over 900,000 drug-target comparisons
of two million compounds was collected from various           from 65,241 ligands and 246 targets in the MDL Drug
commercial catalogs and filtered for drug-like quali-         Data Report data base (Schuffenhauer et al., 2002) to
ties, uniqueness, and standardization. The group used         generate a target similarity network. Another drug
ChemAxon’s PF and CGC GpiDAPH3 fingerprints and               data base, WOMBAT (Olah et al., 2005), included
tested a subset of 38 unique hits biologically. Sixteen       interactions not listed in the MDDR data base, and
hits showed more than 50% blockade of CaV3.2-                 the authors tested the predictability of their networks
mediated T-type current. These compounds proved to            by searching their networks for interactions found in
be an interesting collection of T-type calcium channel        WOMBAT but not MDDR. They found that 19% of the
blockers. Some showed reversible inhibition, whereas          off-target effects listed in WOMBAT but not in MDDR
others resulted in irreversible inhibition, and one of        were captured in their network. In addition to those
the compounds caused alterations in depolarization/           found in MDDR and WOMBAT, 257 additional drug-
repolarization kinetics (Ijjaali et al., 2007).               target predictions were captured in their network,
   In addition to the enrichment of lead compound             184 of which had not been documented. The authors
population, fingerprints are also used to increase            tested 30 of these undocumented predictions using
molecular diversity of test compounds. Fingerprints           radioligand competition assays and verified 23 inter-
can be used to cluster large libraries of hits to allow the   actions with binding constants less than 15 mM. Some
sampling of a wide range of compounds without the             of these interactions may help to explain well-known
need to sample the entire library. In this case, fin-         side effects. For example, the authors discovered an
gerprints are being used to optimize the sampling of          interaction between b-adrenergic receptors and selec-
diversity space. The Jarvis-Patrick method that calcu-        tive serotonin reuptake inhibitors Prozac (fluoxetine)
lates a list of nearest neighbors for each molecule has       and Paxil (paroxetine). This may explain the selective
been shown to perform well for chemical clustering.           serotonin reuptake inhibitors discontinuation syn-
Two structures cluster together if they are in each           drome seen with these drugs that are analogous to
other’s list of nearest neighbors, and they have at least     discontinuation syndrome seen with b-blockers.
K of their J nearest neighbors in common. The MDL                Lounkine et al. (2012) used the SEA approach
keys also provide a way to eliminate compounds that           combined with adverse drug reaction (ADR) information
are least likely to satisfy the drug-likeness criterion       to generate a drug-target-ADR network. This network
(McGregor and Pallai, 1997).                                  was then used to predict off-target interactions that may
   2. Polypharmacology: Similarity Networks and Off-          explain specific ADRs. The authors experimentally
Target Predictions. Recently, chemical similarity             tested 694 predictions and verified that 151 interactions
measures such as Tanimoto coefficients are being used         showed IC50 values less than 30 mM. The clinical
to generate networks capable of clustering drugs that         relevance of these off-target interactions was explored
bind to multiple targets in an effort to predict novel off-   through the enrichment of target-ADR pairs within their
target effects. Keiser et al. (2009) used a similarity        network. For example, abdominal pain has been reported
ensemble approach (SEA) (Keiser et al., 2007) to              for 45 drugs that interact with COX-1, and based on their
compare drug targets based on the similarity of their         network, the ADR-target pair abdominal pain-COX-1
ligands. SEA predicts whether a ligand and target             was enriched (represented in a greater degree within the
will interact using a statistical model to control for        network than average) 2.3-fold, reflecting a predicted
chemical similarity due to chance. Sets of ligands that       correlation between abdominal pain and COX-1 interac-
interact with each target are compared by calculating         tion. Another target-ADR correlation is predicted for
Tanimoto coefficients based on standard 2D Daylight           sedation and H1 interaction with an enrichment of 4.9.
fingerprints (Daylight Chemical Information Systems,             3. Fingerprint Extensions. Current research focuses
2013) for each pair of molecules between two sets.            improving fingerprint-based LB-CADD methods. As
Raw similarity scores between all pairs of ligand sets        mentioned, one drawback is that all features of a query
are calculated as the sum of all Tanimoto coefficients        molecule are equally important for ranking candidate
between the sets greater than 0.57. Because the               molecules, regardless of any effect of these features on
probability of achieving Tanimoto coefficients greater        the biologic activity at a target. Hessler et al. (2005)
than 0.57 increases with set size, this is normalized by      proposed a method that combines the advantages of
expected similarity due entirely to chance. This model        similarity and pharmacophore searching on the basis
for random chemical similarity is achieved by ran-            of 2D structural representations only. In their pro-
domly generating 300,000 pairs of molecule sets               posed method, a set of query molecules is converted
spanning logarithmic size intervals from 10 to 1000           into a topological model (MTree) based on chemically
molecules. Expectation scores are calculated based on         reasonable matching of corresponding functional
raw scores and the probability of achieving the raw           groups. This creates a topological map of the most
score by random chance and used to sequentially link          similar fragments from a set of structurally diverse but
                                        Computational Methods in Drug Discovery                                       369

active molecules, and conserved features are charac-              1. Multidimensional QSAR: 4D and 5D Descriptors.
terized by high similarity scores of the corresponding         Multidimensional QSAR (mQSAR) seeks to quantify
nodes in the MTree model (Hessler et al., 2005).               all energy contributions of ligand binding including
Because of the low dependence on chemical substruc-            removal of solvent molecules, loss of conformational
tures, they argue that the MTree model is especially           entropy, and binding pocket adaptation.
useful for identification of alternative novel molecular          4D-QSAR is an extension of 3D-QSAR that treats each
scaffolds or chemotypes. Methods for forming multiple          molecule as an ensemble of different conformations, ori-
feature tree models and multiple feature tree scoring          entations, tautomers, stereoisomers, and protonation
schemes are also presented.                                    states. The fourth dimension in 4D-QSAR refers to the
                                                               ensemble sampling of spatial features of each molecule.
C. Quantitative Structure-Activity                             A receptor-independent (RI) 4D-QSAR method was
Relationship Models                                            proposed by Hopfinger et al. (1997). This method begins
   Quantitative structure-activity relationship (QSAR)         by placing all molecules into a grid and assigning in-
models describe the mathematical relation between              teraction pharmacophore elements to each atom in the
structural attributes and target response of a set of          molecule (polar, nonpolar, hydrogen bond donor, etc.).
chemicals (Zhang, 2011). Classic QSAR is known as the          Molecular dynamic simulations are used to generate
Hansch-Fujita approach and involves the correlation of         a Boltzmann weighted conformational ensemble of each
various electronic, hydrophobic, and steric features with      molecule within the grid. Trial alignments are performed
biologic activity. In the 1960s, Hansch (1964) and others      within the grid across the different molecules, and
began to establish QSAR models using various molec-            descriptors are defined based on occupancy frequencies
ular descriptors to physical, chemical, and biologic           within each of these alignments. These descriptors are
properties focused on providing computational esti-            called grid cell occupancy descriptors. A conformational
mates for the bioactivity of molecules. In 1964, Free          ensemble of each compound is used to generate the
and Wilson (1964) developed a mathematical model               grid cell occupancy descriptors rather than a single
relating the presence of various chemical substituents         conformation.
to biologic activity (each type of chemical group                 5D-QSAR has been developed to account for local
was assigned an activity contribution), and the two            changes in the binding site that contribute to an
methods were later combined to create the Hansch/              induced fit model of ligand binding. In a method de-
Free-Wilson method (Free and Wilson, 1964; Tmej                veloped by Vedani and Dobler (2002), induced fit is
et al., 1998).                                                 simulated by mapping a “mean envelope” for all ligands
   The general workflow of a QSAR-based drug discov-           in a training set on to an “inner envelope” for each
ery project is to first collect a group of active and          individual molecule. Their method involves several
inactive ligands and then create a set of mathematical         protocols for evaluating induced-fit models including a
descriptors that describe the physicochemical and              linear scale based on the adaptation of topology, ada-
structural properties of those compounds. A model is           ptations based on property fields, energy minimization,
then generated to identify the relationship between            and lipophilicity potential. By using this information, the
those descriptors and their experimental activity, max-        energetic cost for adaptation of the ligand to the binding
imizing the predictive power. Finally, the model is            site geometry is calculated.
applied to predict activity for a library of test compounds       2. Receptor-Dependent 3D/4D-QSAR. Although
that were encoded with the same descriptors. Success           QSAR methods are especially useful when structural
of QSAR, therefore, depends not only on the quality of         information regarding target binding site is not available,
the initial set of active/inactive compounds but also on       QSAR methods that specifically include such information
the choice of descriptors and the ability to generate the      have been developed. One method, known as free energy
appropriate mathematical relationship. One of the most         force field 3D-QSAR trains a ligand-receptor force field
important considerations regarding this method is the          QSAR model that describes all thermodynamic contribu-
fact that all models generated will be dependent on the        tions for binding (Pan et al., 2003). A 4D-QSAR version of
sampling space of the initial set of compounds with            free energy force-field has also been developed to apply
known activity, the chemical diversity. In other               this method to the RI-4D-QSAR methods described above
words, divergent scaffolds or functional groups not            (Pan et al., 2003). Structurally, the analysis is focused
represented within this “training” set of compounds            solely on the site of interaction between the ligand and
will not be represented in the final model, and any            target, and all atoms of interest are assigned partial
potential hits within the library to be screened that          charges. Molecular dynamic simulations are applied to
contain these groups will likely be missed. Therefore,         these structures to generate a conformational ensemble
it is advantageous to cover a wide chemical space              following energy minimization. This approach avoids
within the training set. For a comprehensive guide on          any alignment issues present in the RI-4D-QSAR
performing a QSAR-based virtual screen, please see             method, because the binding site constrains the three-
the review by Zhang (2011).                                    dimensional orientations of the ligands. The conformation
370                                                       Sliwoski et al.

ensembles of receptor-ligand complexes generated are            with the two classes clustered in opposite corners of the
placed in a similar grid-cell lattice as used in RI-4D-         graph. Because there are many different lines that can
QSAR, and occupancy profiles are calculated to generate         be defined to separate these classes, SVM is described as
receptor-dependent 4D-QSAR models. When tested                  a maximal margin classifier as it seeks to define the
alongside RI-4D-QSAR against a set of glucose analog            hyperplane with the widest margin between these two
inhibitors of glycogen phosphorylase, predictability of         classes. The patterns (compounds) that line the closest
receptor-dependent 4D-QSAR models outperformed                  border of each class define the two hyperplanes se-
those of RI-4D-QSAR (Pan et al., 2003).                         parated by that margin. These patterns (molecules) are
   3. Linear Regression and Related Methods.                    known as support vectors and represent the maximal
Linear models used include multivariable linear re-             margin solution and are used to predict classes for novel
gression analysis (MLR), principal component analysis           unclassified patterns. All patterns that lie further from
(PCA), or partial least square analysis (PLS) (Acharya          these boundaries are not support vectors and have no
et al., 2011). MLR computes biologic activity as                influence on the classification of novel patterns. Hyper-
a weighted sum of descriptors or features. The method           planes defined by the lowest number of support vectors
requires typically 4 or 5 data points for every de-             are preferred. The solution is a parallel decision
scriptor used. PCA increases the efficiency of MLR by           boundary that lies equidistant from the two hyperplanes
extracting information from multiple variables into             defined by their respective support vectors (Ivanciuc,
a smaller number of uncorrelated variables. Analysis of         2007; Boyle, 2011; Liang, 2011).
results is, however, not always straightforward (Wold              Ideally, the margin between hyperplanes contains no
et al., 1987; Kubinyi, 1997). It can be applied with            patterns (molecules). However, to account for noise
smaller sets of compounds than MLR. PLS combines                within datasets and other issues that prevent a linear
MLR and PCA and extracts the dependent variable                 solution from being reached, a soft-margin classifier is
(biologic activity) into new components to optimize             used that allows for misclassification of some data and
correlations (Zheng and Tropsha, 2000). PCA or PLS              the existence of patterns within the margin between hy-
are commonly used for developing models for the mo-             perplanes. In this approach, a penalization constant can
lecular interaction field algorithm CoMFA and CoM-              be adjusted, with higher values stressing classification
SIA (Acharya et al., 2011). Advantage of these models           accuracy and lower values providing more flexibility.
is that they can be trained rapidly using the tools of             SVM was initially designed for datasets that could be
linear algebra. The major drawback is that chemical             separated linearly. However, especially in CADD
structure often relates with biologic activity in a non-        application, this is not always possible. Therefore,
linear fashion.                                                 SVM incorporated a high-dimensional space in which
   4. Nonlinear Models Using Machine Learning                   linear classification was once again possible. This
Algorithms. Artificial neural networks (ANNs) are               involves the preprocessing of input data using feature
one of the most popular nonlinear regression models             functions where the input variables are mapped into a
applied to QSAR-based drug discovery (Livingstone,              Hilbert space of finite or infinite dimension (Ivanciuc,
2008). These models belong to the class of self-                2007). Although it cannot be predicted which feature
organizing algorithms in which the neural network               functions will allow for linear classification because
learns the relationship between descriptors and bi-             the input vector is mapped into higher space, this
ologic activity through iterative prediction and im-            becomes more possible. This strategy, however, must
provement cycles (Acharya et al., 2011). A major                be offset by the fact that higher dimensional space
drawback of neural networks is the fact that they are           creates more computational burden and contributes to
sensitive to overtraining, resulting in excellent per-          overfitting (Cristianini and Shawe-Taylor, 2000).
formance within the training set but reduced ability               SVM utilizes kernel functions to ease the computa-
to assess novel compounds. Therefore, care is taken to          tional demand imposed by the existence of higher
always measure ANN performance on “independent”                 dimensional data. These special nonlinear functions
datasets not used for model generation.                         combine the feature functions in a way that avoids
   SVM is a kernel-based supervised learning method             explicit transformation and preprocessing using feature
that was introduced by Vapnik and Lerner (Vapnik and            functions (Ivanciuc, 2007). In other words, the higher
Lerner, 1963; Boser et al., 1992). It is based on statistical   dimensional space that allows for linear separation does
learning theory and the Vapnik-Chervonenkis dimension           not need to be dealt with directly.
(Blumer et al., 1989; Vapnik, 1999) and seeks to divide            A kernel is essentially a function in which the
sets of patterns (molecules described with descriptors)         solution for two inputs is equal to the dot product of
based on their classification (biologic function). Once this    their mapping from input space to Hilbert space. Based
separation is performed on a training dataset, novel            on this fact, any novel kernels a researcher seeks to
patterns can be classified based on which side of the           develop must be a dot product in a mapped feature
boundary they fall. The simplest form of separation can         space. This can be tested mathematically applying
be imagined as a straight line down the center of a graph       Mercer’s condition (Cristianini and Shawe-Taylor,
                                        Computational Methods in Drug Discovery                                       371

2000). The definition of new kernels, however, is not             Decision tree learning is a supervised learning
usually necessary because multiple useful kernels have         algorithm that works by iteratively grouping the
already been well established for different problem            training dataset into small and more specific groups.
types. Which kernel is necessary for any given problem         The resulting classification resembles a tree in which
cannot be predicted but is generally best selected a priori    each feature is broken into different values and each of
by researching which kernels have been successfully            these values is subsequently divided based on values of
used in similar applications. It is not recommended to         a different feature. The order in which features are
select the best kernel based on performance with the           divided is usually based on an information gain
dataset being researched, because this can often lead to       (difference between information before and after the
overfitting and poor generalizability. Some of the most        branching) parameter with the highest valued features
commonly used kernels include the linear (dot) kernel,         appearing first (Mitchell, 1997; Han and Kamber,
used mainly as a test of nonlinearity and reference for        2006). Various methods are used to sort the features,
classification improvement after the application of non-       with the overall goal of the smallest possible decision
linear kernels; the polynomial kernel, which can be ad-        tree providing the best performance. C4.5 is a widely
justed based on its degree to allow for larger feature         used decision tree algorithm that calculates informa-
space; radial basis function kernel; analysis of variance      tion gain based on information entropy (Quinlan, 1993;
kernel; Fourier series kernel; spline kernel; additive         Fukunishi, 2009). The information entropy of a given
kernel; and tensor product kernel. Addition, multiplica-       classification that can divide the dataset into two
tion, and composition of these kernels all result in valid     classes is calculated based on the number of com-
kernels (Ivanciuc, 2007). When implementing a novel            pounds in either class. The information entropy of the
kernel function, however, the researcher must ensure           system when dividing the dataset into two subsets
that it is the dot product in a feature space for some         using a specific feature is calculated based on the
mapping. This condition can be tested by applying              number of compounds from each class in either of the
Mercer’s condition (Cristianini and Shawe-Taylor,              feature subsets. Finally, the information gain for that
2000). It should be considered, however, that overfitting      specific feature is calculated as the difference between
can be induced with more complex kernel functions.             the information entropy of the classification and the
   Several methods of SVM optimization have been               information entropy of the system.
considered. SVM parameter optimization is accom-                  Once the decision tree has been optimized for the
plished by solving the quadratic programming problem           training set, new compounds can be classified by
with a termination condition called the Klarush-Kuhn-          applying their descriptors to the decision tree and
Tucker condition that defines when parameters are at           activities can be predicted based on which subset they
their minima. This can be computationally demanding            fall into and the activities of the training compounds
and difficult to implement. Therefore, decompositional         that are contained in that subset.
methods have been used to discard all zero parameters             5. Quantitative Structure-Activity Relationship Ap-
(Vapnik, 2006). The sequential minimization optimi-            plication in Ligand-Based Computer-Aided Drug
zation algorithm is a commonly used alternative                Design. QSAR has been used to screen for novel
introduced by Platt (1999). This method breaks the             therapeutics in the same way both pharmacophore
overall quadratic programming problem into subpro-             models and fingerprint similarity methods have been
blems and solves the smallest possible optimization            applied to virtual libraries. Casañola-Martin et al. (2007)
problem at every stop involving only two parameters.           used Dragon (Talete S.R.L., Italy) software to define
One problem with the sequential minimization opti-             descriptors for tyrosinase inhibitors. Tyrosinase is a
mization, however, is that it can result in selection of       copper-containing enzyme that catalyzes two reactions in
support vectors that include more than those necessary         the melanin biosynthesis pathway (Sanchezferrer et al.,
for the optimal model. Researchers have found that             1995; Briganti et al., 2003). Altered melanin synthesis is
identical solutions can be achieved even after several of      found in multiple disease states including hyperpigmen-
these support vectors have been removed (Zhan and              tation, melisma, and age spots. Additionally, this protein
Shen, 2005). Because the time needed to predict a              has been implicated in dopamine neurotoxicity in dis-
pattern classification with an SVM model is dependent          eases such as Parkinson’s disease (Xu et al., 1997).
on the number of support vectors, it is beneficial to          Descriptors were generated using a highly variable
eliminate unnecessary or redundant support vectors.            training set of 245 active tyrosinase inhibitors and 408
Zhan and Shen (2005) describe a four-step method for           inactive molecules. These descriptors include constitu-
removing unnecessary support vectors. Once the SVM             tional, topological, BCUT, Galvez, topological charge, 2D
has completed training, the support vectors that               autocorrelations, and empirical properties and descrip-
contribute to the most curvature along the hypersur-           tors. Seven models were created using linear discrimi-
face are removed. The SVM model is then retrained              nant analysis. In vitro testing revealed their most potent
and the hypersurface is further approximated with              inhibitor with an IC50 of 1.72 mM. This presents a more
a subset of support vectors.                                   potent inhibition of tyrosinase than the current reference
372                                                     Sliwoski et al.

drug L-mimosine (IC50 = 3.68 mM) (Casañola-Martin
et al., 2007).
   Mueller et al. (2012) used ANN QSAR models to
identify novel positive and negative allosteric modu-
lators of mGlu5. This receptor has been implicated in
neurologic disorders including anxiety, Parkinson’s
disease, and schizophrenia (Gasparini et al., 2008;
Conn et al., 2009). For the identification of positive
allosteric modulators, they first performed a traditional
high-throughput screen of approximately 144,000
compounds. This screen yielded a total of 1356 hits,
a hit rate of 0.94%. The dataset from this HTS was
then used to develop a QSAR model that could be
used in a virtual screen. To generate the QSAR
model, a set of 1252 different descriptors across 35 ca-
tegories was calculated using the ADRIANA (Molecular
Networks GmbH, Erlangen, Germany) software package.
The descriptors included scalar, 2D, and 3D descriptor
categories. The authors iteratively removed the least-
sensitive descriptors to create the optimal set. This final
set included 276 different descriptors, including scalar
descriptors such as molecular weight up to 3D descrip-
tors, including the radial distribution function weighted
by lone-pair electronegativity and p electronegativity. A
virtual screen was performed against approximately
450,000 commercially available compounds in the Chem-
Bridge data base. Eight hundred twenty-four compounds
were tested experimentally for the potentiation of mGlu5      Fig. 16. QSAR-based virtual screening of mGlu5 negative allosteric
                                                              modulators yields lead compounds that contain substructure combina-
signaling. Of these compounds, 232 were confirmed as          tions taken across several known actives used for model generation.
potentiators or partial agonists. This hit rate of 28.2%      Adapted from Mueller et al. (2012).
was approximately 30 times greater than that of the
original HTS, and the virtual screen took approximately
                                                              bedding (Deacon, 2006). Both behaviors were found to
1 hour to complete once the model had been optimized
                                                              be inhibited given intraperitoneal administration of
(Fig. 16) (Mueller et al., 2012).
                                                              their lead analog.
   In a separate study, Mueller et al. (2010) used
                                                                 In addition to predicting the behavior of novel
a similar approach to identify negative allosteric
                                                              compounds within a virtual library, QSAR has been
modulators for mGlu5. Rodriguez et al. (2010) pre-
                                                              used to improve compound libraries used in traditional
viously performed a traditional HTS screen of 160,000
                                                              HTS. Although many chemical libraries are con-
compounds for allosteric modulators of mGlu5 and
found 624 antagonists. The QSAR model was used to             structed in a combinatorial manner, it was reported
virtually screen over 700,000 commercially available          that the chemical space covered by combinatorially
compounds in the ChemDiv Discovery data base. Hits            synthesized libraries is different from the chemical space
were filtered for drug-like properties, and fingerprint       of known drugs and natural products. Because of this,
techniques were used to remove hits that were highly          along with the overall chemical space estimated to be
similar to known actives to identify new chemotypes.          more than 1060, it is critical to design HTS compound
Seven hundred forty-nine compounds were tested in             collections to cover the widest possible space of drug-like
vitro, and 27 compounds were found to modulate                chemicals (Bohacek et al., 1996). QSAR can be used to
mGlu5 signaling. This hit rate of 3.6% was a significant      direct combinatorial library synthesis for constructing
increase over the 0.2% hit rate of the traditional HTS        libraries that will later be screened against targets of
screen. The most potent of the compounds showed in            a particular class or classes. This allows the researcher to
vitro IC50 values of 75 and 124 nM, respectively, and         cover a wide range of chemical space that has been
contained a previously unidentified scaffold. After           enriched with compounds more likely to be hits for their
analog synthesis and stability optimization, the experi-      target of interest. This strategy has been used to create
menters tested the effect of their best lead in vivo          several libraries directed at particular target types. For
against two behaviors known to involve mGlu5:                 example, Erickson et al. (2010) generated seven libraries
operant sensation seeking behavior (Olsen et al.,             meant to be screened for kinase inhibitors. The group
2010) and the burying of foreign objects in deep              initially generated a fragment library from over 1400
                                        Computational Methods in Drug Discovery                                      373

known kinase inhibitors. Potential scaffold fragments          crossover and mutation operations randomly applied to
were identified using substructure and similarity search-      candidates. All generated molecules are scored based on
ing, and break points for fragment generation were             the QSAR model, and predicted property values and the
guided with structure-based pharmacophores. These              highest scoring molecules are retained for new rounds
data were also used to train SVM-based QSAR models.            of evolution. Two hundred seventy-two CPEs were used
Compounds were generated from this fragment library,           to both generate the QSAR model and provide seed
and their activity was predicted using the QSAR model.         molecules for the genetic algorithm. The QSAR model
The final library included compounds predicted to have         was created using sequential regression analysis and
some activity against kinase targets and showed good hit       heuristic analysis using CODESSA and contained a final
rates against six different kinases. These compounds,          set of 40 descriptors that optimally predicted properties,
however, did not exhibit the desirable specificity, and the    including skin penetration coefficient, logP, melting
authors suggested that more specific pharmacophores            point, skin sensitization, and irritation. The top scoring
may be necessary (Erickson et al., 2010). Rolland et al.       molecules were validated experimentally for permeation
(2005) used a similar strategy to design a library that        and toxicity using Franz Cell with porcine skin and
could be screened with GPCR targets. They collected            HPLC analysis as well as toxicity effects on human
binding profiles for 1939 compounds against 40 GPCR            foreskin fibroblasts and porcine abdominal skin. The
targets and used this information to train a global QSAR       study resulted in the identification of 18 novel CPEs,
model. The model was used to screen for putative GPCR          four of which showed minimal or no toxic effects (Golla
active compounds within a library of 16,000 compounds.         et al., 2012).
Additionally, 50 focused libraries of 200 compounds each          Hoeglund et al. (2010) used QSAR modeling com-
were generated using medicinal-chemistry-based scaf-           bined with synthetic optimization in a follow up to
folds guided by the QSAR model. The researchers found          their most potent hit from a 2008 in silico screen for
significant hit rates within these libraries not only          inhibitors of autotaxin. Autotaxin is an autocrine
among the original panel of GPCRs but against pre-             motility factor and has been linked to cancer pro-
viously untested GPCR targets (Rolland et al., 2005).          gression, multiple sclerosis, obesity, diabetes, Alz-
   QSAR has also been applied to de novo drug design           heimer’s disease, and chronic pain through the
techniques when structural information regarding the           production of lysophosphatidic acid (LPA) (Kawagoe
target is unknown. Descriptor and model generation is          et al., 1997; Euer et al., 2002; Baumforth et al., 2005;
performed and is used to score the de novo-generated           Boucher et al., 2005; Umemura et al., 2006; Inoue
molecules in place of other structure-based scoring            et al., 2008). Analogs of the lead compound were tested,
techniques such as docking. Most commonly, com-                and 4 of the 30 exhibited IC50 less than or equal to the
pound generation involves iterative algorithms in              lead. The most potent compound showed 3-fold higher
which structures are repeatedly modified and their             affinity for autotaxin than the lead, whereas another
biologic activities are estimated using QSAR models.           compound showed twofold higher affinity (Hoeglund
In the simplest case, modifications can be achieved by         et al., 2010).
randomly swapping parts of the structure such as                  CoMFA and CoMSIA 3D-QSAR methods have also
functional groups. Ligand-based de novo drug design,           been used to predict novel therapeutic compounds for
however, is less practiced than structure-based de novo        a variety of disease targets. Ke et al. (2013) generated
design because of the inherent challenges of accurately        CoMFA and CoMSIA models using 66 previously
evaluating a new molecule in the absence of the                discovered pyrazole- and furanopyrimidine-based au-
receptor structure. To address the challenge of scoring        rora kinase inhibitors (Coumar et al., 2009, 2010a,b).
the newly generated molecules, similarity based meth-          Aurora kinase A is a serine/threonine kinase involved in
ods have been applied in addition to QSAR models               mitosis (Li et al., 2010) that has been shown to be
(Brown et al., 2004).                                          involved in various different forms of cancer (Agnese
   Feher et al. (2008) used five selective norepinephrine      et al., 2007; Fu et al., 2007). By using the model that
reuptake inhibitors as a training set to generate 2200         showed the best predictive performance, the group
molecules using a combination of structural similarity,        synthesized a novel compound (compound 67). This com-
2D pharmacophore similarity, and properties to drive           pound was tested in vitro and displayed an IC50 of 25 nM
the evolution. One of the top scoring compounds was            against aurora kinase A. Additionally, compound 67
found to be highly active and has been selected as             displayed antiproliferative activity with an IC50 of 23 nM
a lead compound in a project at Neurocrine (Feher              against the HCT-116 colon cancer cell line.
et al., 2008).                                                    Chai et al. (2011) used 26 previously identified anti-
   Golla et al. (2012) applied QSAR-based methods to           hepatitis B (HBV) compounds (Chai et al., 2006; Zhao
the design of novel chemical penetration enhancers             et al., 2006a,b) to generate CoMFA models based on
(CPEs) to be used in transdermal drug delivery. This           steric and electrostatic fields and CoMSIA models
group used a genetic algorithm to design novel CPEs. In        based on steric, electrostatic, hydrophobic, and H-bond
this paradigm, new molecules are generated based on            acceptor fields. Three compounds were designed using
374                                                  Sliwoski et al.

these models and subsequently tested against replica-      while giving similar results, covered different parts of
tion of HBV DNA in HBV-infected 2.2.15 cells. The          the activity spaces under investigation (Hristozov et al.,
most potent compound displayed an IC50 of 3.1 mM,          2007). As a result, it is not possible to choose a small
whereas the other two showed IC50 values of 5.1 and        optimal set of descriptors independent of the problem;
3.3 mM. These compounds were comparatively more            a custom-optimized descriptor set is needed for optimal
potent than the control lamivudine, which displays an      performance of LB-CADD.
IC50 of 994 mM.                                               Excessive numbers of descriptors or features can add
   Jiao et al. (2010) generated CoMFA models using 38      noise to a model, reducing its predictive power. Feature
styrylquinoline derivatives in an effort to understand     selection techniques remove unnecessary features to
and design potential HIV integrase inhibitors. Their       minimize the number of degrees of freedom of the
model suggested that a bulky group near the carboxyl       model. Thus, the ratio of data points versus degrees of
group at C-7 in the quinolone ring may confer in-          freedom increases, leading to models of increased
creased inhibition. Additionally, the presence of an       predictive power. Techniques that have proven suc-
H-bonding donor is favorable near the C-7 atom. On the     cessful in QSAR modeling include selecting features by
basis of these predictions, they designed several com-     measures such as information gain (Kent, 1983) and
pounds that were tested against purified HIV Integrase     F-score (Chen and Lin, 2006), sequential feature for-
to determine inhibitory activity on the strand transfer    ward selection or feature backward elimination (Mao,
reaction of integrase. Four of these compounds showed      2004), genetic algorithm (Davis, 1991; Goodarzi et al.,
higher inhibitory activity than their positive control     2009), swarm optimization (Goodarzi et al., 2009), and
baicalein (Sigma-Aldrich, St. Louis, MO).                  input sensitivity analysis (Mueller et al., 2010).
   Over the past several decades, over 18,000 QSAR            Information gain measures the change of informa-
models have been reported for a variety of targets with    tion entropy from the data distribution of two classes
a variety of descriptors. C-QSAR was used to generate      (active and inactive compounds) of one feature com-
a comprehensive database of QSAR models (Kurup,            pared with the entropy of the feature overall. Thus,
2003). This collection has provided not only access to
                                                           discriminatory power of the individual feature in-
models for novel applications, but allows the analysis
                                                           creases with information gain. An F-score is calculated
of QSAR models to identify challenges for the field.
                                                           that considers the mean and standard deviation of
Kim (2007) examined the C-QSAR data base for outlier
                                                           each feature across data classes. The higher the f-score
patterns, i.e., compounds that showed poor prediction
                                                           value, the greater discriminatory power of that feature.
when the average prediction for the model was good.
                                                           Selecting features by individual benchmarks has the
They found that of over 47 QSAR models examined, the
                                                           disadvantage that correlation between features is
number of compounds scoring as outliers ranged from 3
                                                           ignored. For example, let us assume a feature has
to 36%. Twenty-six of the 47 datasets showed 20% or
                                                           a high information gain. However, if a second feature
more compound outliers (Kim, 2007). They presented
several theories as to why QSAR models are so              highly correlated is already part of the model, no im-
sensitive to the generation of outliers. One possibility   proved model will result from adding the feature.
came from analysis of the RCSB protein databank            More complex feature selection schemes address this
(RCSB 2013) where they discovered examples where           limitation:
related analogs were shown to bind in very different          Sequential feature forward selection is a determinis-
poses. Another explanation offered was protein flexibil-   tic, greedy search algorithm. In each round, the best
ity, leading to multiple binding modes and or binding      feature set from the previous round N appends a single
sites on the same protein. These different binding         feature from the pool of M remaining features and
modes/sites may reflect different structure-activity       trains the M models using the N + 1 features. The best
relationships for molecules within a given dataset. In     performing feature set from this round then advances
other words, analogous compounds that do not share         to the next round. This continues until all features are
the same binding mode can present difficulties in the      used in a final feature set. The best performing model
classifications of ligands (Kim, 2007).                    over all iterations is then chosen as the best feature
                                                           set. This process is time consuming and not guaranteed
D. Selection of Optimal Descriptors/Features               to yield the optimal feature set; the single best per-
   Hristozov et al. (2007) analyzed the performance of     forming feature will always be part of the model.
different descriptors across a range of benchmarking       However, there is no guarantee that it is needed. Feature
datasets and found that the performance of a particular    backward elimination inverts the process starting from
descriptor was often dependent on the activity class. It   a model trained from all features, eliminating one after
was found that topological autocorrelation usually         the other. Although the process is more robust in terms
offers the best dimensionality/performance ratio. The      of identifying the optimal model, it also requires sub-
fusion of the ranked lists obtained with RDF codes and     stantial computer time. Therefore, alternative approaches
2D descriptor improved results because RDF codes,          have been explored to optimize feature sets.
                                         Computational Methods in Drug Discovery                                       375

   Genetic algorithms mimic the process of evolution to         and will not be discussed in more detail here. We focus
create an efficient search heuristic. This method uses          on the latter, more challenging problem.
a population of individuals (distinct feature sets) to             To generate a ligand-based pharmacophore, multiple
encode candidate solutions. The initial individuals can         active compounds are overlaid in such a way that
be generated randomly. In each iteration, or genera-            a maximum number of chemical features overlap
tion, the fitness of each individual is evaluated, i.e., the    geometrically (Wolber et al., 2008). This can involve
predictive power of the derived LB-CADD model. This             rigid 2D or 3D structural representations or, in more
fitness function is the performance metric of a model           precise applications, incorporate molecular flexibility
trained using that individual as the feature set. Indi-         to determine overlapping sites. This conformational
viduals are then selected based on the fitness and              flexibility can be incorporated by precomputing the
undergo recombination and/or mutation to form the next          conformational space of each ligand and creating a
generation. The algorithm continues until a desired             general-purpose conformational model or conformations
fitness score is achieved or a set number of generations        can be explored by changing molecule coordinates as
has been completed.                                             needed by the alignment algorithm (Wolber et al., 2008).
   Swarm optimization algorithms, such as ant colony            For example, one popular pharmacophore-generating
optimization (Zhou et al., 2012), particle swarm optimi-        software package, Catalyst (Accelrys, Inc., San Diego,
zation, and artificial bee colony optimization (Lv et al.,      CA), uses the “polling” algorithm (Smellie et al., 1995) to
2012), are optimization techniques based on the orga-           generate approximately 250 conformers that it uses in
nized behavior of social animals such as birds. The             its pharmacophore generation algorithm (Acharya et al.,
algorithm iteratively searches for a best solution by           2011). In a study targeting HSP90a, Al-Sha’er and Taha
moving individuals around the search space guided by            (2010) used 83 known reference molecules to generate
both the local best solution as well as the best solutions      pharmacophore queries and identified 25 diverse inhib-
found so far in the entire population. The best overall         itors including three with IC50 values below 10 nM.
solution is constantly updated, letting the swarm                  1. Superimposing Active Compounds to Create a
converge toward the optimal solutions.                          Pharmacophore. Molecules are commonly aligned
   Input sensitivity analysis seeks to combine speed of         through either a point-based or property-based tech-
individual benchmark values with accuracy of methods            nique. The point-based technique involves superposing
that take correlation into account. First, a model is           pairs of points (atoms or chemical features) by mini-
constructed using all features. Next, the influence of          mizing Euclidean distances. These alignment methods
each feature on the model output is determined: Each            typically use a root-mean-square distance to maximize
feature xi is perturbed, and the change in output y is          overlap (Poptodorov et al., 2006). Property-based align-
computed. This procedure numerically estimates the              ment techniques, on the other hand, use molecular field
partial derivative of the output with respect to each           descriptors to generate alignments (Wolber et al., 2008).
input, a measure that is effective in selecting optimal         These fields define 3D grids around compounds and
descriptor sets (Mueller et al., 2010).                         calculate the interaction energy for a specific probe at
                                                                each point. The distribution of interaction energies is
                                                                represented by Gaussian functions, and the degree of
E. Pharmacophore Mapping
                                                                overlap between Gaussian functions of two aligned com-
   In 1998, the International Union of Pure and                 pounds is used as the objective scoring function to maxi-
Applied Chemistry formally defined a pharmacophore              mize alignment (Poptodorov et al., 2006). One popular
as “the ensemble of steric and electronic features that         field generation method for property-based alignments is
is necessary to ensure the optimal supramolecular in-           GRID (Goodford, 1985).
teractions with a specific biological target structure             Molecular flexibility is always an important consid-
and to trigger (or to block) its biological response”           eration when aligning compounds of interest, and
(Wermuth, 2006). In terms of drug activity, it is the           several approaches are used to most efficiently sample
spatial arrangement of functional groups that a com-            conformational space. These approaches include rigid,
pound or drug must contain to evoke a desired biologic          flexible, and semiflexible methods. Rigid methods re-
response. Therefore, an effective pharmacophore will            quire knowledge of the active conformation of known
contain information about functional groups that in-            ligands and align only the active conformations. This is
teract with the target, as well as information regarding        only applicable, however, when the active conformation
the type of noncovalent interactions and interatomic            is known with confidence. Semiflexible methods begin
distances between these functional groups/interactions.         with pregenerated ensembles of static conformations to
This arrangement can be derived either in a structure-          overlay, and flexible methods, being the most computa-
based manner by mapping the sites of contact between            tionally expensive, perform conformational search dur-
a ligand and binding site or in a ligand-based approach.        ing the alignment process, often using molecular dynamics
The former can be achieved by analyzing one or several          or randomly sampling of rotatable bonds. Because
cocrystal structures with lead or drug compounds bound          the conformational space can increase substantially
376                                                     Sliwoski et al.

with an increase in the number of rotatable bonds,            well as a set of inactive compounds. Initial pharmaco-
strategies are often used to limit the exploration of         phore construction in HypoGen is identical to HipHop
conformational space through the use of reference             but includes additional algorithms that incorporate
geometry (often an active ligand with low flexibility).       inactive compounds and experimental values. These
This method is known as the active analog approach            algorithms compare the best pharmacophore from the
(Marshall et al., 1979).                                      "HipHop" stage with the inactive compounds and features
   2. Pharmacophore Feature Extraction. A pharmaco-           common to the inactive set are removed. Finally,
phore feature map is carefully constructed so as to           HypoGen performs an optimization routine that attempts
balance generalizability with specificity. A general de-      to improve the predictive power of the pharmacophore by
finition might categorize all functional groups having        making adjustments and scoring the accuracy in predict-
similar physiochemical properties (i.e., similar hydrogen-    ing the specific experimental activities (Güner, 2000;
bonding behavior, ionizability) into one group, whereas       Kurogi and Guner, 2001). This results in models that
specific feature definitions may include specific atom        are capable of quantitative predictions that can predict
types at specific locations. More general feature defini-     specific levels of activity. Ten different models are
tions increase the population of compounds that match         created following a simulated annealing optimization
the pharmacophore. They allow the identification of           (Chang and Swaan, 2006). Both Catalyst methods
novel scaffolds but also increase the ratio of false-         incorporate molecular flexibility by storing compounds
positives. The level of feature definition generalizability   as multiple conformations per molecule. The Poling
is usually determined by the algorithm used to extract        algorithm published by Smellie et al. (1995) is used to
feature maps and through user-specified parameters.           increase the conformational variation within the set of
The most common features used to define pharmaco-             conformations per molecule. This allows Catalyst to
phore maps are hydrogen bond acceptors and donors,            cover the greatest extent of conformational space while
acidic and basic groups, aliphatic hydrophobic moieties,      keeping the number of conformations at a minimum.
and aromatic hydrophobic moieties (Acharya et al.,               Phase approaches alignment and feature extraction
2011). Features are commonly implemented as spheres           using a tree-based partitioning algorithm and an RMS
with a certain tolerance radius for pharmacophore             deviation-based scoring function that considers the
matching (Wolber et al., 2008).                               volume of heavy atom overlap. It incorporates molec-
   3. Pharmacophore Algorithms and Software Packages.         ular flexibility through a preparation step where confor-
The most common software packages used for ligand-            mational space is sampled using a Monte Carlo or
based pharmacophore generation include Phase                  torsional search (Poptodorov et al., 2006).
(Dixon, Smondyrev et al., 2006), MOE (Chemical                   DISCO regards compounds as sets of interpoint
Computing Group, Quebec, Canada), Catalyst (Kurogi            distances between heavy atoms containing features of
and Güner, 2001), LigandScout (Inte:Ligand, Vienna,           interest. Alignments are based on the spatial orientation
Austria), DISCO (Martin et al., 1993), and GASP               of common point among all active compounds. DISCO
(Jones et al., 1995). These packages use different ap-        considers multiple conformations that have been pre-
proaches to molecular alignment, flexibility, and feature     specified by the user during the alignments and uses
extraction. Catalyst approaches alignment and feature         a clique-detection algorithm for scoring alignments
extraction by identifying common chemical features            (Güner, 2000).
arranged in certain positions in three-dimensional               GASP uses a genetic algorithm with iterative gen-
space. These chemical features focus on those expected        erations of the best models for pharmacophore con-
to be important for interaction between ligand and            struction (Jones et al., 1995). Flexibility is handled
protein and include hydrophobic regions, hydrogen-bond        during the alignment process through random rotations
donors, hydrogen-bond acceptors, positive ionizable, and      and translations. Conformations are optimized by
negative ionizable regions. Chemical groups that par-         fitting them to similarity constraints and weighing the
ticipate in the same type of interaction are treated as       conformations that fit these constraints more than
identical. Catalyst contains two algorithms that can be       conformations that do not (Chang and Swaan, 2006).
used for pharmacophore construction. HipHop is the               Different software packages can produce different
simpler of the two algorithms and looks for common 3D         results for the same datasets, and their strengths
arrangements of features only for compounds with a            and weaknesses should be considered prior to any
threshold activity against the target. It begins with best    application. For example, Catalyst only permits a single
alignment of only two features (scored by RMS devia-          bonding feature per heavy atom, whereas LigandScout
tions) and continues expanding the model to include           allows a hydrogen-bond donor or acceptor to be
more features until no further improvements are               involved in more than one hydrogen-bonding interac-
possible. This method is only capable of producing a          tion (Wolber et al., 2008). MOE, on the other hand,
qualitative distinction between active and inactive pre-      allows a more customizable approach to hydrogen-
dictions. HypoGen, on the other hand, uses biologic           bonding features. Lipophilic areas are generally repre-
assay data such as IC50 values for active compounds as        sented as spheres located on hydrophobic atom chains,
                                        Computational Methods in Drug Discovery                                      377

branches, or groups in a similar manner across software        on a training set of compounds with IC50 , 100 nM
packages but with slight nuances. Although subtle,             against IKK-b as potential anti-inflammatory and
these differences have important consequences on pre-          chemosensitizing agents. The authors used 128 active
diction models. Additionally, software packages that do        and 44 inactive compounds to develop a pharmacophore
not attach a hydrophobic feature to an aromatic ring are       model (Noha et al., 2011). Their model was further
unable to predict that an aromatic group may be                refined with exclusion volume spheres and shape
positioned in a lipophilic binding pocket (Wolber et al.,      constraints to improve the scoring of compounds in their
2008). The level of customizability also differs across        virtual high-throughput screen against the National
pharmacophore software packages and can influence              Cancer Institute molecular data base. Ten compounds
predictions. Catalyst allows the specification of one or       were selected, and the most potent compound
more chemical groups that satisfy a particular feature,        (NSC719177, C26H31NO4) showed inhibitory activity
whereas Phase allows not only matching chemical                against IKK-b in a cell-free in vitro assay with IC50 of
groups but also a list of exclusions for a given feature.      6.95 mM. Additionally, this compound inhibited NF-kB
MOE offers a level of customization that allows the user       activation induced by tumor necrosis factor-a in HEK293
to implement entirely novel pharmacophore schemes              cells with an IC50 of 5.85 mM (Noha et al., 2011).
as well as modification of existing schemes. However,             Chiang et al. (2009) used the HypoGen module of
this requires additional levels of expertise to program        Catalyst to generate four-feature pharmacophore mod-
(Wolber et al., 2008). For a comprehensive analysis of         els based on an indole series of 21 compounds that
the differences between commercial pharmacophore               showed antiproliferative activity through the inhibi-
software packages, please see the 2008 review by               tion of tubulin polymerization/microtubule depolymer-
Wolber et al. (2008) and a 2002 comparison of Catalyst,        ization. Disruption of microtubules during the mitotic
DISCO, and GASP by Patel et al. (2002).                        phase of the cell cycle can induce cell-cycle arrest and
  Ligand-based pharmacophore methods have been                 apoptosis (Valiron et al., 2001). Therefore, inhibitors of
used for the discovery of novel compounds across               tubulin polymerization are useful cancer treatments.
a variety of targets. New compounds can have activity          One hundred thirty thousand compounds of the Chem-
in the micromolar and nanomolar range and reflect              Div data base and in-house compound collection were
proof of concept with in vivo disease models. Al-Sha’er        screened, and the top 142 hits were tested in vitro. Four
and Taha (2010) used a diverse set of 83 known Hsp90-          novel compounds were discovered with antiproliferative
a inhibitors and the HypoGen module of Catalyst to             activity. The most potent compound displayed antipro-
generate a pharmacophore model. Hsp90-a is a molec-            liferative activity in human cancer KB cells with an IC50
ular chaperone that is involved in protein folding,            of 187 nM. This compound also inhibited the pro-
stability, and function (Prodromou and Pearl, 2003). By        liferation of other cancer cell types, including MCF-7,
interacting with many oncogenic proteins, it has been          NCI-H460, and SF-268, and demonstrated anticancer
shown to be a valid anticancer drug target (Chiosis            effects in a histoculture system. In vitro assays revealed
et al., 2006; Solit and Rosen, 2006). The pharmaco-            that this compound inhibited tubulin polymerization
phore model was used to screen the NCI list of                 with an IC50 of 4.4 mM (Chiang et al., 2009).
compounds (238,000) using the “best flexible” search              Doddareddy et al. (2007) generated a pharmacophore
option. The top 100 hits were evaluated in vitro, and          model containing three hydrophobic regions, one
their most potent compound had an IC50 of 25 nM (Al-           positive ionizable center, and two hydrogen bond acceptor
Sha’er and Taha, 2010).                                        groups for the identification of novel selective T-type
  Schuster et al. (2011) used three steroidal inhibitors       calcium channel blockers. The most potent hit showed an
and two nonsteroidal inhibitors of 17b-HSD3 and                IC50 of 100 nM (Annoura et al., 2002; Doddareddy et al.,
Catalyst to create a pharmacophore model that was              2007). T-type calcium channels are involved in rhythmical
used to screen for novel 17b-HSD3 inhibitors. Hydrox-          firing patterns in the central nervous system and present
ysteroid dehydrogenases (HSD3) catalyze the oxidor-            therapeutic targets for the treatment of epilepsy and
eduction of alcohols or carbonyls and the final step in        neuropathic pain (Ijjaali et al., 2007).
male and female sex hormone biosynthesis. Therefore,              Lanier et al. (2007) generated pharmacophores con-
these enzymes are suggested therapeutic targets for            taining five feature points using Catalyst and Combi-
control of estrogen- and androgen-dependent diseases           Code (Deltagen Research Laboratories, San Diego CA)
such as breast and prostate cancer, acne, and hair loss        software and an exclusion sphere generated in MOE
(Poirier, 2009). Eight commercial data bases were              based on a training set of 100 active and 1000 inactive
screened, and the 15 top scoring hits were tested in           compounds. This model was used to guide and evaluate
vitro at 2 mM; five were verified to be inhibitors of 17b-     variations of a core molecule, leading them to a gonad-
HSD3. The most potent compound was able to inhibit             otropin releasing hormone GnRH receptor antagonist
17b-HSD3 by 67.1% at 2 mM (Schuster et al., 2011).             with receptor affinity below 10 nM (Lanier et al., 2007).
  Noha et al. (2011) developed 5-point pharmacophore           GnRH is involved in the regulatory pathways of follicle
models using the HipHop algorithm of Catalyst based            stimulating hormone and luteinizing hormone. It is
378                                                     Sliwoski et al.

a target for disease therapeutics, including endometri-
osis, uterine fibroids, and prostate cancer (Cheng and
Leung, 2000; Huirne and Lambalk, 2001).
   Roche and Rodriguez Sarmiento (2007) used known
H3 antagonists to generate a pharmacophore model with
four features including a distal positive charge, an
electron-rich position, a central aromatic ring, and either
a second basic amine or another aromatic. Histamine is
a central modulator in the central and peripheral ner-
vous systems through four receptors (H1–H4) (Hough,
2001). H3 is a presynaptic autoreceptor that modulates
production and release of histamine and other neuro-
transmitters (Alguacil and Perez-Garcia, 2003). H3
antagonists have been studied in Alzheimer’s disease,
attention deficit disorder, and schizophrenia (Witkin and
Nelson, 2004). Additionally, it has been suggested to be
involved in appetite and obesity (Hancock and Brune,
2005). This model was used in a de novo approach with
the Skelgen software (Stahl et al., 2002) to generate
novel compounds from fragment libraries that match the
pharmacophoric restraints. They found a series of four
compounds with high potency and selectivity for H3.
Their most potent compound showed inverse agonist
activity with an EC50 of 200 pM in a guanosine 5[prime]-
O-(3-thio)triphosphate functional assay and a binding
affinity Ki toward H3 of 9.8 nM (Roche and Rodriguez
Sarmiento, 2007).                                             Fig. 17. SR13668, an anticancer therapeutic was discovered using
                                                              ligand-based pharmacophore screening based on active components of
   Chao et al. used (2007) pharmacophore-based design         indole-3-carbinol. Adapted from Chao et al. (2007).
to take advantage of the therapeutic benefits of indole-3-
carbinol (I3C) in the treatment of cancer. I3C is known       transfer (Gordon et al., 2007; Palmisano, 2007). This
to suppress proliferation and induce apoptosis of various     model was created with the HipHop algorithm within
cancer cells through the inhibition of Akt activation         Catalyst and was based on the quinolone 3-carboxylic
(Howells et al., 2002; Li et al., 2005). I3C, however, has    acid class of IN inhibitors that show IC50 values ranging
a poor metabolic profile and low potency, likely due to       from 43.5 to 7.2 nM and EC50 against HIV-1 replication
the fact that its therapeutic behavior comes from only        of 805 to 0.9 nM (Sato et al., 2006). The final
four of its metabolites. By overlaying these low-energy       pharmacophore hypothesis consisted of four features
conformers of these four metabolites, Chao et al. (2007)      including a negatively ionizable feature, hydrogen-bond
was able to identify similar N-N9 distances and over-         acceptor, and two hydrophobic aromatic features (Fig.
lapping indole rings. This led them to design SR13650,        18). Three hundred sixty-two thousand two hundred
which showed an IC50 of 80 nM. Tumor xenograft                sixty commercially available compounds were screened
studies using MCF-7 cells revealed antitumor effects at       and 56 selected for in vitro evaluation. Eleven of those
10 mg/kg for 30 days. Computational analysis was also         tested inhibited the IN catalytic activity with an IC50
applied to increase the bioavailability, and three com-       value , 100 mM. Five compounds had an IC50 less than
pounds showed 45–60% tumor growth inhibition in vivo          20 mM, and the most potent compound inhibited both
compared with the 26% growth inhibition of SR13650.           the 39-processing (IC50 14 mM) as well as strand transfer
SR13668 was the most potent compound and also dis-            activities (IC50 5 mM) of IN (Dayam et al., 2008).
played antitumor effects in other xenograft models. In        Mugnaini et al. (2007) created a pharmacophore model
vitro, SR13668 was shown to inhibit Akt activation by         using 30 known inhibitors of the 39-processing step of
blocking growth-factor stimulated phosphorylation and         HIV-1 IN and screened the ASINEX gold data base of
showed favorable toxicological profiles (Chao et al.,         over 200,000 compounds for inhibitors of IN. Twelve
2007). This drug is currently in phase 0 trials for the       hits were tested in vitro and one compound was dis-
treatment of cancer (Reid et al., 2011) (Fig. 17).            covered with a novel scaffold and anti-integrase activity
   Dayam et al. (2008) used pharmacophore modeling            with IC50 of 164 mM. Further improvement of this
in an effort to identify novel HIV-1 integrase (IN)           compound yielded an analog with IC50 of 12 mM
inhibitors. IN is the third viral enzyme in HIV and           (Mugnaini et al., 2007).
is responsible for integration of viral DNA into host            Noeske et al. (2007) used 2D-pharmacophore-based
cell chromosomes through 39-processing and strand             virtual screening to identify novel mGlu1 antagonists.
                                                  Computational Methods in Drug Discovery                                                       379




Fig. 18. (I, A) Novel HIV-1 Integrase inhibitor using ligand-based virtual screening with a pharmacophore model of quinolone 3-carboxylic acid IN
inhibitors [from Dayam et al. (2008)]. (B) Pharmacophore query generated from the quinolone 3-carboxylic acid IN inhibitors accompanied with an
overlay onto a known HIV-1 integrase inhibitor. Features are color-coded, and their 3D arrangement/distances are shown in angstroms. Green sphere
represent H-bond acceptor regions, blue spheres represent negatively ionizable regions, and cyan spheres represent hydrophobic aromatic regions. (II)
Pharmacophore query overlayed with 3 potent hits from the ligand-based virtual screen: compounds 8 (A), 9 (B), and 17 (C).


Antagonism of this receptor has been studied in regards                     IC50 of 360 nM and was further optimized to a compound
to therapeutic potential in neurodegenerative diseases,                     with an IC50 of 123 nM.
anxiety, pain, and schizophrenia (Bordi and Ugolini,
1999; Spooren et al., 2003). Six reference mGlu1 an-                            IV. Prediction and Optimization of Drug
tagonists were used to construct 2D-pharmacophores                           Metabolism and Pharmacokinetics Properties
with the CATS software package (Schneider et al., 1999).                    Including Absorption, Distribution, Metabolism,
This software assigns all atoms in a compound as either a                            Excretion, and the Potential for
hydrogen-bond donor, hydrogen-bond acceptor, positively                                    Toxicity Properties
charged, negatively charged, lipophilic, or noninterest
                                                                               In addition to high biologic activity and selectivity
atom type. Then, all compounds of a library are com-
                                                                            for the target of interest, drug metabolism and
pared with the distances between these different atom
                                                                            pharmacokinetics (DMPK) properties including absorp-
types in the reference molecule, and similarity scores are                  tion, distribution, metabolism, excretion, and the poten-
calculated to rank molecules that most closely fit this 2D-                 tial for toxicity (ADMET) in humans are critical to the
pharmacophore. Screening the Gold Collection of Asinex                      success of any candidate therapeutic. After lead discov-
Ltd. yielded six different hit lists (one for each reference                ery or design, there is considerable attention given to
molecule). The top hits were collected from all lists as                    improving the compounds’ in vivo DMPK/ADMET
well as hits that appeared in three or more different lists,                properties without losing its biologic activity. It is
and 23 compounds were tested experimentally for mGlu1                       common to apply some DMPK/ADMET-based restric-
antagonism. Their most potent compound yielded an                           tions early on in the discovery process to reduce the
380                                                      Sliwoski et al.

number of compounds necessary to evaluate and save             discrimination beyond a binary pass or fail. Any com-
time and resources. Therefore, computational techniques        pound that violates two or more criteria is treated as an
extend to predicting this very important aspect of drug        equal fail, whereas any compound that does not is
design and discovery. Methods used are structure-based         treated as an equal pass.
to study the interaction of candidate compounds with key          On the basis of its shortcomings, several improve-
proteins involved in DMPK/ADMET and ligand-based to            ments and replacements have been proposed for the rule
predict of key properties using quantitative structure         of 5. For example, two additional criteria have been
property relation (QSPR) models.                               suggested that include the number of rotatable bonds
                                                               being less than or equal to ten and the polar surface area
A. Compound Library Filters
                                                               being less than 140 Å2 (Veber et al., 2002). Bickerton
   Computational tools are routinely used to filter large      et al. (2012) introduced the quantitative estimate of
data bases so that compounds predicted to have poor            drug-likeness that is a score ranging from 0 (all pro-
DMPK/ADMET profiles may be avoided. One of the                 perties unfavorable) to 1 (all properties favorable). This
earliest and still the most popular filters to apply to        score is taken as a geometric mean of individual de-
any compound data base when performing a vHTS is               sirability functions, each of which corresponds to a dif-
Lipinski’s rule of five. These rules are: (1) molecular        ferent molecular descriptor. These descriptors include
weight of 500 or less, (2) logP coefficient less than 5, (3)   molecular weight, logP, hydrogen bond donors and ac-
5 or fewer hydrogen-bond donor sites, (4) 25 or fewer         ceptors, rotatable bonds, aromatic rings, and the number
hydrogen-bond accepting sites (Lipinski et al., 1997).         of structural alerts (Brenk et al., 2008).
The rule set is based on an analysis of 2245 compounds            However, the simple application of filters such as these
from the World Drug Index that had reached phase II            during a lead compound search can be problematic by
trials or higher. The rules were based on distributions        nature of the limitation of these descriptors and the
for molecular weight, logP, hydrogen bond donors, and          evolution of lead compound to drug. For example, Hann
hydrogen bond acceptors for the top percentile of these        et al. (2001) found that, on average over a set of 470 lead-
compounds (Lipinski et al., 1997). This set of rules
                                                               drug pairs, lead compounds had lower molecular weight,
suggests the necessary properties for good oral bio-
                                                               lower logP, fewer aromatic rings, and fewer hydrogen-
availability (Lajiness et al., 2004) and reflects the
                                                               bond acceptors compared with their eventual drugs.
notion that pharmacokinetics, toxicity, and other adverse
                                                               Therefore, it can be problematic to apply filters designed
effects are directly linked to the chemical structure of
                                                               around the average properties of drugs to libraries that
a drug. Although this criteria is well established and
                                                               are intended for the discovery of lead compounds.
offers a relatively fast and simple way to apply DMPK/
                                                                  Additionally, some of the properties used in these
ADMET filters before any sort of screening is per-
                                                               filters can depend on conformation and environment.
formed, it is incapable of predicting with any certainty
                                                               Kulkarni et al. (2002) state that permeability and
whether a compound will make an appropriate thera-
peutic. It has been estimated that almost 69% of               hydrophobicity can change depending on the free energy
available compounds in the Available Chemical                  of solvation, interaction of the drug with a phospholipid
Directory (ACD) Screening Database (2.4 million                monolayer, and the drug’s flexibility. Vistoli et al. (2008)
compounds) and 55% of the compounds in the ACD                 state that hydrophobicity and hydrogen bonding are
(240,000) do not violate this rule of 5 (Hou et al., 2006).    both dependent on the dynamic nature of molecules and
Accordingly, this rule set has always been intended to         that chemical information is limited without the use of
be a guide and not necessarily a hard-set filter. It is        dynamic descriptors. For a comprehensive review on the
expected that such a simple rule of thumb will remove          concept of drug likeness, please see the 2011 review by
lead compounds; for example, many peptidomimetics,             Ursu et al. (2011).
transporter substrates, and natural products will                 The same computational tools used to predict activity
violate Lipinski’s rule. Approximately 16% of oral             can be applied to predict a more detailed DMPK/
drugs violate at least one criterion and 6% fail two or        ADMET profile, including solubility, membrane perme-
more criteria, and multiple examples exist of highly           ability, metabolism, interaction with influx/efflux trans-
successful drugs that fail one or more of Lipinksi’s           porter proteins, interaction with transcription proteins,
criteria including Lipitor and Singulair (Bickerton et al.,    and different aspects of toxicity. For example, QSAR-
2012). At the same time the Lipinski’s rule will not, for      based techniques have been especially important in
example, recognize and remove compounds with struc-            predicting the toxicology profiles for drugs very early on
tural features that give rise to toxicity. It is limited to    in their development. These tools collect information
evaluating oral bioavailability through passive transport      regarding known toxins such as carcinogens, neuro-
only. When used to train models with machine learning,         toxins, and skin irritating agents, and create statistical
Lipinski’s rule failed to provide better than random           models that can predict the likelihood that a particular
classification of drugs and nondrugs (Frimurer et al.,         compound will reflect these undesirable properties
2000). Additionally, it is not designed to provide any         (Schnecke and Bostrom, 2006).
                                          Computational Methods in Drug Discovery                                        381

B. Lead Improvement: Metabolism and Distribution                    Structure-based methods are the most popular com-
   Aside from general filters applied to compound libraries      putational tools for predicting the interaction between
preceding a screen, computational tools can be used to           a compound and P450 enzymes. Binding poses predicted
guide hit-to-lead optimization where a compound’s met-           through docking studies may provide further insight
                                                                 into the specific sites of metabolism within the com-
abolic profile is fine tuned. This requires a precise
                                                                 pound. For example, structure-based methods success-
balancing act as the changes necessary to improve a
                                                                 fully predicted the metabolism of celecoxib and its 13
compound’s metabolic profile may also significantly
                                                                 analogs through CYP2C9 (Ahlstrom et al., 2007a,b). In
reduce its target affinity. During this stage of drug
                                                                 addition to some P450 isoforms, X-ray structures of the
development, efforts are made in changing the com-
                                                                 ligand-binding domain of prenane X receptor (Xue et al.,
pound’s structure not only to improve affinity but also          2007), the transcription regulator of CYP3A4 (Yano
to improve its metabolism. Therefore, although com-              et al., 2004), glutathione S-transferases (Udomsinpra-
putational tools are useful in predicting the effects on         sert et al., 2005), and drug transporters such as P-
target affinity from any proposed changes to the lead            glycoprotein (Aller et al., 2009) have been determined.
structure, they can be used in parallel to predict the           Structural information about prenane X receptor and
affinity and interactions the compound may have with             drug transporters can be used to predict drug-drug
metabolizing enzymes and their regulators (Sun and               interactions through the induction of CYP3A4 or trans-
Scott, 2010). The metabolism of a drug can have                  port channels.
significant impacts not only on its bioavailability but             One of the major challenges in modeling P450
also on its half-life and generation of harmful metab-           binding is the dynamic nature of the binding site that
olites. When metabolic stability is lowered, a drug can          accommodates a wide variety of ligands. Another
lose its efficacy. Increasing stability can amplify harmful      challenge with docking studies involving P450 enzymes
side effects attributed to a long half-life. Physiologically,    is the fact that the goal is often fundamentally opposite
there are two important phases in drug metabolism that           to that of most docking studies in that weaker binding is
have been studied extensively. The phase I reactions             usually preferred over stronger binding. Monte Carlo
include hydrolysis, reduction, and oxidation and are             and stochastic simulations of a wide variety of cocrystal
primarily performed by cytrochrome P450 enzymes.                 structures have allowed development of several dy-
Phase II reactions are more diverse and include glucur-          namic models of P450 binding sites exploring the
onidation, sulfation, acetylation, methylation, and gluta-       different orientations amino acid side chains (Sun and
thione conjugation (Goldstein, 1974). These reactions            Scott, 2010). GOLD, FlexX, DOCK, AutoDock, and the
accelerate the drug’s elimination from the body but can          scoring function C-Score are most commonly used for
result in toxic products like highly reactive electrophiles      structure-based methods with P450 predictions (de
or free radicals (Sun and Scott, 2010).                          Graaf et al., 2005). For modeling the catalytic reaction
   Computational tools have been developed to address            encountered when the ligand binds to the P450 enzyme,
the phase I metabolism reactions performed by cy-                ab initio calculations using Hartree-Fock or density
trochrome P450 enzymes, mainly through docking and               functional theory have been used (Sun and Scott, 2010).
QSAR procedures to predict the likelihood that a                    For example, the formation of the hydroquinone
                                                                 metabolite and electrophilic quinonone from remox-
particular compound will bind to a cytochrome P450.
                                                                 ipride was calculated using hybrid density functional
At least 57 P450 isoforms exist in the human body, but
                                                                 theory. This information was then used to redesign
phase I metabolism is dominated by the isoforms 1A2,
                                                                 remoxipride (Erve et al., 2004). Density functional
2C9, 2C19, 2D6, and 3A4 (Ortiz de Montellano, 2005)
                                                                 theory calculations were used to eliminate the forma-
and computational methods are routinely directed
                                                                 tion of reactive metabolites from a series of tyrosine
against these particular P450 isoforms. In addition to           kinase-2 inhibitors. These calculations correctly pre-
the elimination of the drug and generation of metab-             dicted the necessary changes that avoided the formation
olites, P450s can also be the source of drug-drug in-            of these harmful metabolites (Sun et al., 2009). Park and
teractions in that one drug can reduce the elimination           Harris (2003) used DFT on CYP2E1 homology models
of another drug by blocking access to metabolizing               along with docking and MD to predict the metabolism
enzymes or can increase elimination by upregulating              profiles for seven compounds. Li et al. (2008) used
expression of those enzymes. For example, in the early           homology modeling and MD to dock ligands into CYP2J2
development of CCR5 antagonists, experimenters dis-              in an effort to describe the binding characteristics of this
covered hits that contained functional groups that are           enzyme. CYP2J2 is involved in the creation of eicosa-
common among CYP2D6 inhibitors. By modeling the                  trienoic acids from arachidonic acid. They were able to
binding of these ligands to CYP2D6, imidazopyridines             identify key residues that were important for the sub-
were replaced with benzimidazoles so that possible               strate specificity of CYP2J2. Additionally, they dis-
drug-drug interactions arising from inhibition of CYP2D6         covered that different ligands, although sharing the
were avoided early on (Armour et al., 2006).                     same scaffold, show different binding modes (Li et al.,
382                                                      Sliwoski et al.

2008). Bazeley et al. (2006) used structural information       bioavailability as well as volume of distribution and
of CYP2D6 to identify invariant segments and performed         penetration of the blood-brain barrier and blood
conformational sampling with MD. Combining this data           plasma protein binding, involved in a drug’s volume
with neural-network based feature selection they found         of distribution and effective plasma concentrations. The
that only three out of 20 conformations are relevant for       evolution of predictive models for blood-brain barrier
CYP2D6 binding. They also analyzed the docking of 82           penetration is reviewed in detail by Norinder and
compounds and showed that the most important at-               Haeberlein (2002). Additionally, the structure of human
tributes that conferred a compound’s affinity for CYP2D6       serum albumin is used to predict plasma protein
was the number of hydrogen-bonding sites, molecular            binding and volume of distribution changes (Davis and
weight, the number of rotatable bonds, AlogP, formal           Riley, 2004).
charge, number of aromatic rings, and the number of po-
sitive atoms. With these findings, they were able to           C. Prediction of Human Ether-a-go-go Rrelated
achieve a prediction accuracy of 85% (Bazeley et al., 2006).   Gene Binding
   In addition to these structural methods, reactivity           The human ether-a-go-go related gene (hERG) pro-
rules are also used to predict the metabolism of small         tein is a voltage-gated potassium channel expressed in
molecules. Data bases such as Accelrys Metabolite              the heart and nervous system. The tetramer has six
(Accelrys, 2013) contain curated metabolic transforma-         transmembrane spanning regions per protamer and is
tions from the literature. This information can be used to     important for repolarization during the cardiac action
predict the various metabolic transformations that will        potential (Mitcheson and Perry, 2003; Recanatini et al.,
be produced from an input structure. META (Talafous            2005; Sanguinetti and Tristani-Firouzi, 2006). The
et al., 1994) is a model of mammalian xenobiotic meta-         delayed rectifier repolarizing current, an outward
bolism that incorporates metabolic data from literature,       potassium current comprised of a rapid and slow
textbooks, and monographs to define chemical trans-            component, is involved in plateau repolarization and
formation rules called transforms, which can identify          the configuration of the action potential. Alterations in
and substitute functional groups. These focus on both          this channel’s conductance, especially blockade of the
phase 1 and phase 2 metabolism.                                channel, can lead to an altered refractory period and
   Another method uses electronics and intramolecular          action potential duration (Recanatini et al., 2005),
sterics to predict sits of CYP3A4 metabolism. This             often resulting in what is known as drug-induced QT
approach focuses on the rate-limiting step of the hy-          syndrome and a severe cardiac side effect called
droxylation by CYP3A4, namely the removal of the               torsades de points (Hancox and Mitcheson, 2006).
hydrogen-atom (Shaik et al., 2002). The model assumes          The QT interval is the period of a cardiac cycle where
that the susceptibility for removal depends mainly on          ventricular repolarization occurs (Sanguinetti and
the electronic environment surrounding the hydrogen.           Tristani-Firouzi, 2006), and drug-induced QT syn-
Therefore, the method calculates a hydrogen abstraction        drome can lead to sudden death (Keating and Sangui-
energy for each hydrogen atom and this information is          netti, 1996). Because of its importance in the proper
used to predict sites of metabolism (Singh et al., 2003b).     regulation of cardiac action potential, off-target inter-
   SMARTCyp (Rydberg et al., 2010) is another rule-            actions with hERG have caused several drugs to be
based method that determines the reactivity of mo-             removed from the market and/or linked to arrhythmias
lecular fragments based on activation energies calculated      and sudden death (Mitcheson and Perry, 2003). hERG
by quantum mechanical methods. It combines a reactiv-          has been termed an “antitarget” in the pharmaceutical
ity descriptor and accessibility descriptor. The reactivity    industry (Aronov, 2005). It has been estimated that 2–
descriptor estimates energy required for P450 metabo-          3% of prescribed medications include some unintended
lism at a given site by looking up fragments in an energy      QT elongation (Recanatini et al., 2005). Although most
table for each atom. The accessibility descriptor is           drugs have been shown to inhibit the rapid component
a calculation that determines the 2D distance from the         of the outward potassium current (Garg et al., 2008),
center of the molecule a given atom is and always ranges       interaction between drugs and hERG is not completely
between 0.5 and 1.                                             understood, and high-affinity ligands tend to interact
   The activation energy table used for the reactivity         with the inactivated channel with low voltage-
descriptor combines 11 previously defined rules for            dependency, whereas low-affinity ligands tend to
aliphatic, aromatic, and alkene carbon atoms for 50            interact with the activated state with high voltage-
carbon sites (Rydberg et al., 2009) with new data              dependent kinetics (Ficker et al., 2002). However, key
generated by the authors. This produced a collection of        residues involved in the interaction between hERG and
139 transition states that can represent different types       at least some ligands have been identified. For example,
of P450 reactions.                                             Phe656 and Tyr652 in the channel pore may engage in
   Other aspects of a drug’s DMPK/ADMET profile                p-p and cation-p interactions with the ligand. Thr623
that are predicted with computational tools include            and Ser624 are thought to interact with the polar tails
membrane permeability, which is a large part of                of some ligands and some evidence exists of a second
                                        Computational Methods in Drug Discovery                                      383

binding site (Aronov, 2005; Recanatini et al., 2005; Choe      resistant to overtraining. It uses Bayesian inference to
et al., 2006; Sanguinetti and Tristani-Firouzi, 2006). In      link the descriptors of a molecule with the probability of
vitro and in vivo methods are commonly used to                 the molecule falling into a specific class. Eventually, a
evaluate drug candidates for potential hERG blockade           posterior probability distribution is created over func-
activity, especially patch clamp techniques and radio-         tions that identify those that best describe the observed
ligand binding assays (Wood et al., 2004; Polak et al.,        data. The mean value over all functions can provide the
2009). However, these methods are difficult to scale           prediction, whereas the full distribution can provide
to high-throughput candidate evaluation, making the            a measure of uncertainty for each prediction. The hERG
computational approach attractive for this aspect of           inhibitor model was trained on 117 active and 51
drug discovery.                                                inactive compounds evaluated through patch clamp in
   SB-CADD and LB-CADD have both been used to                  mammalian cells with descriptors generated in Star-
develop models to discriminate hERG blockers and               Drop’s Auto-Modeler (Obrezanova et al., 2008). These
nonblockers (Bridgland-Taylor et al., 2006; Thai and           2D descriptors were based on SMARTS and included
Ecker, 2007). Currently, LB-CADD is more popular for           atom type counts, functionality, and molecular proper-
hERG predictions because of the fact that there is             ties such as logP, molecular weight, and polar surface
currently no crystal structure for the hERG potassium          areas. Datasets were also clustered using 2D finger-
channel (Wang et al., 2012). Therefore, SB-CADD                prints and tanimoto similarity.
techniques have mainly relied on docking with homology            Nisius and Goller (2009) used the Tripos Topomer
models, and this method has not been validated with            Search technology (Cramer et al., 2002) to design a
large, highly diverse datasets (Wang et al., 2012). LB-        modeling approach termed topoHERG. This method
CADD-based hERG models have been created using tools           screens reference datasets for molecules similar to a
including ligand-based pharmacophore (Ekins et al.,            query compound and returns pharmacophore and shape-
2002a; Cianchetta et al., 2005), CoMFA (Cavalli et al.,        based distances between a query molecule and its
2002), Bayesian classification with QSAR (Sun, 2006), and      neighbors. The dataset contained 115 inactive com-
2D fragment-based descriptors (Song and Clark, 2006).          pounds, 90 moderately active hERG blockers, and 70
   Wang et al. (2012) developed discrimination models          highly active hERG blockers. The topomer is defined
based on molecular property descriptors and finger-            as a 3D representation of a molecular fragment that
prints. Descriptors were calculated using Discovery            is based on 2D topology and a rule set that generates an
Studio molecular simulation package (Accelrys) and             absolute conformation (Jilek and Cramer, 2004) so that
included several variations on logP, molecular weight,         distances between topomers of different molecules in
hydrogen-bonding, the number of rotatable bonds, rings,        large data bases can be calculated. To differentiate be-
and aromatic rings, the sum of oxygen and nitrogen             tween hERG active and inactive neighbors, the inverse of
atoms, and fractional polar surface area. The finger-          the topomer search distance was multiplied by one if the
prints included SciTegic extended-connectivity finger-         topomor search neighbor was active and negative one if it
prints and Daylight-style path-based fingerprints using        was inactive. A molecule was predicted to be an active
the Morgan algorithm (Rogers and Hahn, 2010). Bayesian         hERG blocker if its overall sum was greater than zero. A
classifiers and decision tree methods were used to create      two-stage approach using two optimized models yielded
models based on these descriptors.                             a prediction accuracy of 76–81% (Nisius and Goller, 2009).
   Wang et al. (2012) analyzed the results of their               Garg et al. (2008) used a genetic function approxi-
models and found that increased hydrophobicity was             mation to generate quantitative structure-toxicity
correlated with increased hERG binding. Additionally,          relationship (QSTR) models using 2D descriptors gener-
molecular weight showed a significant, although lesser         ated using the QSAR+ module of Cerius (Accelrys).
impact on hERG binding, with molecules having a                These models were trained with 56 hERG blockers and
molecular weight under 250 being less likely to be a           descriptors included electrotopological descriptors that
hERG blocker. Additionally, analysis of their finger-          contained information regarding the topological environ-
prints revealed that most hERG-binding fragments con-          ments for all atoms in the molecule as well as electronic
tained nitrogen atoms, with four of the top five containing    interactions with other atoms in the molecule. To per-
positively charged nitrogen atoms. These top five              form genetic function approximation, the authors gener-
fragments also contained at least one oxygen atom or           ated a number of random equations that were randomly
a carboxylic acid. Despite these correlations, the authors     selected as pairs. These parent pairs underwent random
stressed that no single molecular property can be used to      crossover operations to generate new equations, and
discriminate between hERG blockers and nonblockers.            those that showed improved fitness scores were kept
   Obrezanova and Segall (2010) used the Gaussian              (Rogers and Hopfinger, 1994). In parallel, the authors
process to build models for hERG inhibition as well as         generated a toxicophore (pharmacophore-based toxicity
other ADMET properties. The Gaussian process method            model) using Catalyst’s HypoGen that included hydrogen-
(Gibbs and MacKay, 2000; Rasmussen and Williams,               bonding, hydrophobic, aromatic, and positive ionizable
2006) is a nonlinear regression technique that is              features. Upon analysis of their models, the authors noted
384                                                    Sliwoski et al.

that both basic and neutral hERG blockers had highly         trials to avoid the waste resources inherent in testing
flexible linkers and various molecular fragments.            drugs with poor ADMET profiles. This is a prevalent
                                                             problem in drug development because up to 90% of
D. Drug Metabolism and Pharmacokinetics/                     drugs fail during clinical development, and the time
Absorption, Distribution, Metabolism, and Excretion          between reaching clinical trials and approval is up to
and the Potential for Toxicity Prediction Software           8 years (Holford et al., 2010). These simulations aim
Packages and Algorithms                                      at modeling the pathophysiology of biologic systems
   There is currently a great deal of models available       and the pharmacology of treatments and can often
for predicting absorption, bioavailability, transporter      incorporate things such as disease progression, pla-
binding, metabolism, volume of distribution, and P450        cebo response, and dropout rates.
interactions (Yoshida and Topliss, 2000; de Groot and           For example, clinical trial simulation was used by Laer
Ekins, 2002; Ekins et al., 2002a,b; Lewis, 2003; Pintore     et al. (2005) to propose appropriate doses for Sotalol
et al., 2003; Turner et al., 2003; Lombardo et al., 2004).   [CAS 959-24-0; N-[4-[1-hydroxy-2-[(1-methylethyl)ami-
Comprehensive software packages have been devel-             no]ethyl]phenyl]methanesulfonamide hydrochloride] in
oped such as QikProp, which can be used to predict an        children and the Food and Drug Administration approved
array of ADMET-related properties such as solubility,        dosing changes for Etanercept (Immunex Corporation,
membrane permeability, partition coefficients, blood-        Thousand Oaks CA) in juvenile rheumatoid arthritis
brain barrier penetration, plasma protein binding, and       due to clinical trial simulations performed by Yim et al.
the formation of metabolites (Jorgensen and Duffy,           (2005). SimCYP (Simcyp Ltd, Sheffield UK) is a soft-
2002). These predictions mainly come from statistical        ware package that creates virtual populations of
models such as regression and neural networks that           participants with specifiable genetic and physiologic
are trained on known ADMET properties for many               characteristics using literature data. In vitro me-
compounds. The OSIRIS Property Explorer allows scien-        tabolism data can be applied to the in vitro-in vivo
tists to draw chemical structures and predict ADMET          extrapolation process to simulate whole-live and hepatic
profile (Mandal et al., 2009). The software package          clearances for these virtual populations (Jamei et al.,
MetaSite (Molecular Discovery Ltd, Middlesex UK) is          2009). Kowalski et al. (2008) used the NONMEM
used to predict the site of metabolism using structural      software package (ICON plc, Dublin, Ireland) and
information from both the ligand and the enzyme. A           PK/PD modeling to suggest a dosing regimen for
probability function is created for the site(s) of me-       SC-75416, a selective COX-2 inhibitor that would be
tabolism using the free energy of P450-ligand binding        comparable to the pain relief afforded from 50 mg
and reactivity. This software uses structure-based           of rofecoxib. This simulation saved an estimated
techniques to identify the relevant amino acids and          9 months of development.
proposes compound modifications that can optimize
its metabolism profile (Cruciani et al., 2005). Ahl-
                                                                                 V. Conclusions
strom et al. (2007) proposed a three-step procedure
using MetaSite to identify metabolic sites, in silico           The extensive variety of computational tools used in
modification of these sites, and docking of new com-         drug discovery campaigns suggests that there are no
pounds. These software packages aim at predicting            fundamentally superior techniques. The performance
overall ADMET properties with convenient and ac-             of methods varies greatly with target protein, available
cessible tools and have shown great benefit in drug          data, and available resources. For example, Kruger
development. For example, computational modeling of          and Evers (2010) completed a performance benchmark
ADMET properties prevented a potential blood pressure-       between structure- and ligand-based vHTS tools across
lowering drug from being lost early in the development       four different targets, including angiotensin-converting
process. The proposed compound showed low EC50               enzyme, cyclooxygenase-2, thrombin, and HIV-1 pro-
values, indicating that it was less potent than another      tease. Docking methods including Glide, GOLD, Sur-
compound of consideration. However, pharmacokinetic          flex, and FlexX were used to dock ligands into rigid
modeling showed that this compound would actually            target crystal structures obtained from PDB. A single
have greater efficacy than the one that showed higher        ligand was used as a reference for ligand-based si-
potency. This compound did indeed show superior ef-          milarity search strategies such as 2D (fingerprints and
ficacy in the clinic (Rajman, 2008).                         feature trees) and 3D [rapid overlay of chemical
                                                             structures (ROCS; OpenEye Scientific Software, Santa
E. Drug Metabolism and Pharmacokinetics/                     Fe, NM)], a similarity algorithm that calculates maxi-
Absorption, Distribution, Metabolism, and Excretion          mum volume overlap of two 3D structures (Rush et al.,
and the Potential for Toxicity: Clinical Trial               2005). In general the authors found that docking
Prediction and Dosing                                        methods performed poorly for HIV-1 protease and
  Computational tools are also being developed to            thrombin attributable to the flexible nature of the
address the possibility of simulating early clinical         targets and the fact that the known ligands for these
                                      Computational Methods in Drug Discovery                                    385

proteins have large molecular weight and peptidomi-          functions that can efficiently and accurately predict
metic character.                                             binding affinities (Warren et al., 2006).
   Enrichments based on 3D similarity searches were             Improvements in scoring functions involve the use of
poor for HIV-1 protease and thrombin datasets com-           consensus scoring methods and free energy scoring
pared with ACE, which is likely due to the higher level      with docking techniques. Consensus scoring methods
of diversity in the HIV-1 protease and thrombin ligand       have been shown to improve enrichments and pre-
datasets. Similarity scoring algorithms like Shape-          diction of bound conformations and poses by balancing
Tanimoto, ColorScore, and ComboScore were compared           out errors of individual scoring functions. In 2008,
with the performance of ROCS (Kruger and Evers,              Enyedy and Egan (2008) compared docking scores of
2010). It was found that even within the scoring,            ligands with known IC50 and found that docking scores
algorithm performance varied across targets. For ex-         were incapable of correctly ranking compounds and
ample, ColorScore performed best for ACE and HIV-1           were sometimes unable to differentiate active from
protease, whereas ShapeTanimoto for COX-2 and                inactive compounds. They concluded that individual
ComboScore was the method of choice for thrombin.            scoring methods can be used successfully to enrich a
All vHTS tools performed comparatively well for ACE,         dataset with increased population of actives but are
but ligand-based 2D fingerprint approach generally           insufficient to identify actives against inactives. Page
outperformed docking methods. The authors also note          and Bates (2006) concluded that although binding
an important observation in that, especially for HIV-1       energy calculations such as MM-PBSA are one of the
protease, the structure-based and ligand-based ap-           more successful methods of estimating free energy of
proaches yielded complimentary hit lists. Therefore,         complexes, these techniques are more applicable to
performance metrics are not the only benchmark to            providing insights into the nature of interactions
consider when comparing CADD techniques. In some             rather than prediction or screening. Consensus scoring
cases, discovery of novel chemotypes is more important       functions where free energy scores of different algo-
than high hit rates or high activity. In the current         rithms have been combined or averaged have been
study, Kruger and Evers (2010) found that ROCS               shown to substantially improve performance (Fukunishi
and feature trees were more successful in retrieving         et al., 2008; Teramoto and Fukunishi, 2008; Bar-Haim
compounds with novel scaffolds compared with other           et al., 2009; Plewczynski et al., 2011).
fingerprints.                                                   In their literature survey, Ripphausen et al. (2010)
   Warren et al. (2006) published an in-depth assess-        reported that structure-based virtual screening was
ment of the capabilities and shortcomings for docking        used much more frequently than ligand-based virtual
programs and their scoring techniques against eight          screening (322 to 107 studies). Despite a preference for
proteins of seven evolutionarily diverse target types.       structure-based methods, ligand-based methods on
They found that docking programs were well adept at          average yield hits with higher potency than structure-
generating poses that included ones similar to those         based methods. Most ligand-based hits had activities
found in complex crystal structures. In general, al-         better than 1 mM, whereas structure-based hits fall
though the molecular conformation was less precise           frequently in the range of 1–100 mM. Scoring algorithms
across docking programs, they were fairly accurate in        in docking functions have been found to be biased to-
terms of the ligand’s overall positioning. With regards      ward known protein ligand complexes; for example,
to scoring, their findings agree with others that            more potent hits against protein kinase targets are
docking programs lack reliable scoring algorithms. So        discovered when compared with other target classes
while the tools were able to predict a set of poses that     (Stumpfe et al., 2012) (Fig. 19).
included those that were seen in the crystal structure,         One CADD approach that has been gaining consider-
the preference for the crystal structure pose was not        able momentum is the combination of structure-based
necessarily reflected in the scoring. For five of the        and ligand-based computation techniques (Nicolotti
seven targets that were evaluated, the success rate,         et al., 2008). For example, the GRID-GOLPE method
however, was greater than 40%. It was found that the         docks a set of ligands at a common binding site using
enrichment of hits could be increased by applying            GRID and then calculates descriptors for the binding
previous knowledge regarding the target. However,            interactions by probing these docking poses with
there was little statistically significant correlation       GOLPE (Baroni et al., 1993). Multivariate regression
between docking scores and ligand affinity across the        is then used to create a statistical model that can ex-
targets. The study concluded that a docking program’s        plain the biologic activity of these ligands. Structure-
ability to reproduce accurate binding poses did not          based interactions between a ligand and target can
necessarily mean that the program could accurately           also be used in similarity-based searches to find com-
predict binding affinities. This analysis underscores        pounds that are similar only in the regions that
the necessity not only to re-rank the top hits from          participate in binding rather than cross the entire
a docking-based vHTS using computationally expen-            ligand. LigandScout uses such a technique to define a
sive tools but also to continue evaluating novel scoring     pharmacophore based on hydrogen bonding and
386                                                                 Sliwoski et al.

                                                                          software packages using a combination of ligand-
                                                                          and structure-based techniques as well as several case
                                                                          studies testing the performance of these tools.
                                                                             As discussed earlier, these methods are often used in
                                                                          serial where ligand-based methods are first used to
                                                                          enrich libraries that will subsequently be used in
                                                                          structure-based vHTS. The most common application
                                                                          is at the ligand library creation stage through the use
                                                                          of QSAR techniques to filter out compounds with low
                                                                          similarity to a query compound or no predicted activity
                                                                          based on a statistical model. QSAR has also been used
                                                                          as a means to refine the docking scores of a structure-
                                                                          based virtual screen. 2D and 3D QSAR can also be used
                                                                          to track docking errors. This method has been used by
                                                                          Novartis where a QSAR model is built from docking
                                                                          scores rather than observed activities, and this model
                                                                          is applied to that set to provide additional score weights
                                                                          for each compound (Klon et al., 2004).
                                                                             Although CADD has been applied quite extensively in
                                                                          drug discovery campaigns, certain lucrative therapeutic
                                                                          targets like protein-protein interaction and protein-DNA
                                                                          interactions are still formidable problems, mainly be-
                                                                          cause of the relatively massive size of interaction sites (in
                                                                          excess of 1500 Å2) (Van Drie, 2007). Lastly, accessibility
                                                                          has also been a problem with CADD as many tools are
                                                                          not designed with a friendly user interface in mind. In
                                                                          many cases, there can be an overwhelming number of
Fig. 19. Ripphausen et al. (2010) report that ligand-based computation-
                                                                          variables that must be configured on a case-by-case basis
ally approaches yield compounds with higher affinity than structure-      and the interfaces are not always straightforward. A
based computationally approaches. Adapted from Ripphausen et al.          great deal of expertise is often required to use these tools
(2010).
                                                                          to get desired measure of success. Increasingly, efforts
                                                                          are being made to develop user friendly interfaces, es-
                                                                          pecially in commercially available tools. For example,
charge-transfer interactions between a ligand and its                     ICM-Pro (MolSoft L.L.C., San Diego, CA) is a software
target. Another technique known as the pseudoreceptor                     package that is designed to be a user friendly docking
technique (Tanrikulu and Schneider, 2008) uses phar-                      tool and replaces the front-end of current docking
macophore mapping-like overlaying techniques for a                        algorithms with an interface that is manageable to
collection of ligands that bind to the same binding site to               a wider audience (Abagyan et al., 2006). More recently,
establish a virtual representation of the binding site’s                  gamification of the ROSETTA folding program, known
structure, which is then used as a template for docking                   as Foldit (Khatib et al., 2011), has allowed individuals
and other structure-based vHTS. This approach has                         from nonscientific community to help solve the struc-
been used by VirtualToxLab (Vedani et al., 2007) for the                  ture of M-PMV retroviral protease (Khatib et al., 2012)
creation of nuclear receptors and cytochrome P450                         and for predicting backbone remodeling of computa-
binding site models in ADMET prediction tools and by                      tionally designed biomolecular Diels-Alderase that
Tanrikulu et al. (2009). in the modeling of the H4                        increased its activity (Eiben et al., 2012). The success-
receptor binding site subsequently used to identify novel                 ful application of crowd-sourced biomolecule design
active scaffolds (Tanrikulu et al., 2009). In a recent re-                and prediction suggests further potential of CADD
view by Wilson and Lill (2011), these methods are                         methods in drug discovery.
grouped into a major class of combined techniques
called interaction based methods. A second major class
involves the use of QSAR and similarity methods to                        Authorship Contributions

enrich a library of virtual compounds prior to a molec-                    Wrote or contributed to the writing of the manuscript: Sliwoski,
                                                                          Kothiwale, Meiler, Lowe.
ular docking project. This can increase the efficiency of
the project by reducing the number of compounds to be
docked. This is similar to the application of CADD to                     References
enrich libraries prior to traditional HTS projects. This                  Abagyan R, Lee WH, Raush E, Budagyan L, Totrov M, Sundstrom M, and Marsden
                                                                            BD (2006) Disseminating structural genomics data to the public: from a data dump
review also presents comprehensive descriptions of                          to an animated story. Trends Biochem Sci 31:76–78.
                                                          Computational Methods in Drug Discovery                                                                      387
Abagyan R, Totrov M,, and Kuznetsov D (1994) ICM - a new method for protein            Bazeley PS, Prithivi S, Struble CA, Povinelli RJ, and Sem DS (2006) Synergistic use of
  modeling and design–applications to docking and structure prediction from the          compound properties and docking scores in neural network modeling of CYP2D6 binding:
  distorted native conformation. J Comput Chem 15:488–506.                               predicting affinity and conformational sampling. J Chem Inf Model 46:2698–2708.
Abrams CF and Vanden-Eijnden E (2010) Large-scale conformational sampling of           Becker OM, Dhanoa DS, Marantz Y, Chen D, Shacham S, Cheruku S, Heifetz A,
  proteins using temperature-accelerated molecular dynamics. Proc Natl Acad Sci          Mohanty P, Fichman M, and Sharadendu A, et al. (2006) An integrated in silico 3D
  USA 107:4961–4966.                                                                     model-driven discovery of a novel, potent, and selective amidosulfonamide 5-HT1A
Accelrys (2013) Accelrys metabolite. Available from http://accelrys.com/products/        agonist (PRX-00023) for the treatment of anxiety and depression. J Med Chem 49:
  databases/bioactivity/metabolite.html.                                                 3116–3135.
Acharya C, Coop A, Polli JE, and Mackerell AD Jr (2011) Recent advances in ligand-     Becker OM, Marantz Y, Shacham S, Inbal B, Heifetz A, Kalid O, Bar-Haim S,
  based drug design: relevance and utility of the conformationally sampled phar-         Warshaviak D, Fichman M, and Noiman S (2004) G protein-coupled receptors: in
  macophore approach. Curr Comput Aided Drug Des 7:10–22.                                silico drug discovery in 3D. Proc Natl Acad Sci USA 101:11304–11309.
Agarwal AK and Fishwick CW (2010) Structure-based design of anti-infectives. Ann       Belitz HD, Chen W, Jugel H, Treleano R, Wieser H, Gasteiger J, and Marsili M (1979)
  N Y Acad Sci 1213:20–45.                                                               Sweet and bitter compounds: structure and taste relationship. Food Taste Chem-
Agnese V, Bazan V, Fiorentino FP, Fanale D, Badalamenti G, Colucci G, Adamo V,           istry 115:93–131.
  Santini D, and Russo A (2007) The role of Aurora-A inhibitors in cancer therapy.     Bertz SH (1983) On the complexity of graphs and molecules. Bull Math Biol 45:
  Ann Oncol 18 (Suppl 6):vi47–vi52.                                                      849–855.
Ahlström MM, Ridderström M, and Zamora I (2007a) CYP2C9 structure-metabolism           Biarnés X, Bongarzone S, Vargiu AV, Carloni P, and Ruggerone P (2011) Molecular
  relationships: substrates, inhibitors, and metabolites. J Med Chem 50:5382–5391.       motions in drug design: the coming age of the metadynamics method. J Comput
Ahlström MM, Ridderström M, Zamora I, and Luthman K (2007b) CYP2C9                       Aided Mol Des 25:395–402.
  structure-metabolism relationships: optimizing the metabolic stability of COX-2      Bickerton GR, Paolini GV, Besnard J, Muresan S, and Hopkins AL (2012) Quanti-
  inhibitors. J Med Chem 50:4444–4452.                                                   fying the chemical beauty of drugs. Nat Chem 4:90–98.
Al-Sha’er MA and Taha MO (2010) Elaborate ligand-based modeling reveals new            Blum LC and Reymond JL (2009) 970 million druglike small molecules for virtual
  nanomolar heat shock protein 90a inhibitors. J Chem Inf Model 50:1706–1723.            screening in the chemical universe database GDB-13. J Am Chem Soc 131:
Alguacil LF and Pérez-García C (2003) Histamine H3 receptor: a potential drug            8732–8733.
  target for the treatment of central nervous system disorders. Curr Drug Targets      Blumer A, Ehrenfeucht A, Haussler D, and Warmutii MD (1989) Learnability and the
  CNS Neurol Disord 2:303–313.                                                           Vapnik-Chervonenkis dimension. J ACM 36:929–965.
Aller SG, Yu J, Ward A, Weng Y, Chittaboina S, Zhuo R, Harrell PM, Trinh YT,           Bohacek RS, McMartin C, and Guida WC (1996) The art and practice of structure-
  Zhang Q, and Urbatsch IL, et al. (2009) Structure of P-glycoprotein reveals a mo-      based drug design: a molecular modeling perspective. Med Res Rev 16:3–50.
  lecular basis for poly-specific drug binding. Science 323:1718–1722.                 Böhm HJ (1992) The computer program LUDI: a new method for the de novo design
Altschul SF, Gish W, Miller W, Myers EW, and Lipman DJ (1990) Basic local                of enzyme inhibitors. J Comput Aided Mol Des 6:61–78.
  alignment search tool. J Mol Biol 215:403–410.                                       Bokoch MP, Zou YZ, Rasmussen SG, Liu CW, Nygaard R, Rosenbaum DM, Fung
Amaro RE, Schnaufer A, Interthal H, Hol W, Stuart KD, and McCammon JA (2008)             JJ, Choi HJ, Thian FS, and Kobilka TS, et al. (2010) Ligand-specific regulation
  Discovery of drug-like inhibitors of an essential RNA-editing ligase in Trypano-       of the extracellular surface of a G-protein-coupled receptor. Nature 463:
  soma brucei. Proc Natl Acad Sci USA 105:17278–17283.                                   108–112.
An JH, Lee DCW, Law AH, Yang CL, Poon LL, Lau AS, and Jones SJ (2009) A novel          Bologa CG, Revankar CM, Young SM, Edwards BS, Arterburn JB, Kiselyov AS,
  small-molecule inhibitor of the avian influenza H5N1 virus determined through          Parker MA, Tkachenko SE, Savchuck NP, and Sklar LA, et al. (2006) Virtual and
  computational screening against the neuraminidase. J Med Chem 52:2667–2672.            biomolecular screening converge on a selective agonist for GPR30. Nat Chem Biol
Anderson AC (2012) Structure-based functional design of drugs: from target to lead       2:207–212.
  compound. Methods Mol Biol 823:359–366.                                              Bordi F and Ugolini A (1999) Group I metabotropic glutamate receptors: implications
Annoura H, Nakanishi K, Uesugi M, Fukunaga A, Imajo S, Miyajima A, Tamura-               for brain diseases. Prog Neurobiol 59:55–79.
  Horikawa Y, and Tamura S (2002) Synthesis and biological evaluation of new 4-        Boser BE, Guyon IM, and Vapnik VN (1992) A training algorithm for optimal margin
  arylpiperidines and 4-aryl-4-piperidinols: dual Na(+) and Ca(2+) channel blockers      classifiers, in Proceedings of the Fifth Annual Workshop on Computational
  with reduced affinity for dopamine D(2) receptors. Bioorg Med Chem 10:371–383.         Learning Theory; Association for Computing Machinery; 27–29 July 1992; Pitts-
Arakaki AK, Zhang Y, and Skolnick J (2004) Large-scale assessment of the utility of      burgh, PA, pp. 144–152.
  low-resolution protein structures for biochemical function assignment. Bio-          Boucher J, Quilliot D, Pradères JP, Simon MF, Grès S, Guigné C, Prévot D, Ferry G,
  informatics 20:1087–1096.                                                              Boutin JA, and Carpéné C, et al. (2005) Potential involvement of adipocyte insulin
Armour D, de Groot MJ, Edwards M, Perros M, Price DA, Stammen BL, and Wood A             resistance in obesity-associated up-regulation of adipocyte lysophospholipase D/
  (2006) The discovery of CCR5 receptor antagonists for the treatment of HIV in-         autotaxin expression. Diabetologia 48:569–577.
  fection: hit-to-lead studies. ChemMedChem 1:706–709.                                 Bourinet E and Zamponi GW (2005) Voltage gated calcium channels as targets for
Arnold K, Bordoli L, Kopp J, and Schwede T (2006) The SWISS-MODEL workspace:             analgesics. Curr Top Med Chem 5:539–546.
  a web-based environment for protein structure homology modelling. Bioinformatics     Bower MJ, Cohen FE, and Dunbrack RL Jr (1997) Prediction of protein side-chain
  22:195–201.                                                                            rotamers from a backbone-dependent rotamer library: a new homology modeling
Aronov AM (2005) Predictive in silico modeling for hERG channel blockers. Drug           tool. J Mol Biol 267:1268–1282.
  Discov Today 10:149–155.                                                             Bowman AL, Nikolovska-Coleska Z, Zhong H, Wang S, and Carlson HA (2007) Small
Auer J and Bajorath J (2008) Molecular similarity concepts and search calculations.      molecule inhibitors of the MDM2-p53 interaction discovered by ensemble-based
  Methods Mol Biol 453:327–347.                                                          receptor models. J Am Chem Soc 129:12809–12814.
B-Rao C, Subramanian J, and Sharma SD (2009) Managing protein flexibility in           Boyle BH (2011) Support Vector Machines: Data Analysis, Machine Learning, and
  docking and its applications. Drug Discov Today 14:394–400.                            Applications, Nova Science Publishers, New York.
Bajorath J (2001) Selected concepts and investigations in compound classification,     Brauman JI and Blair LK (1968) Gas-phase acidities of alcohols. Effects of alkyl
  molecular descriptor analysis, and virtual screening. J Chem Inf Comput Sci 41:        groups. J Am Chem Soc 90:6561–6562.
  233–245.                                                                             Bravi G, Gancia E, Mascagni P, Pegna M, Todeschini R, and Zaliani A (1997) MS-
Bajorath J (2002) Integration of virtual and high-throughput screening. Nat Rev          WHIM, new 3D theoretical descriptors derived from molecular surface properties:
  Drug Discov 1:882–894.                                                                 a comparative 3D QSAR study in a series of steroids. J Comput Aided Mol Des 11:
Ball P (2008) Water as an active constituent in cell biology. Chem Rev 108:74–108.       79–92.
Bambini S and Rappuoli R (2009) The use of genomics in microbial vaccine de-           Brenk R, Schipani A, James D, Krasowski A, Gilbert IH, Frearson J, and Wyatt PG
  velopment. Drug Discov Today 14:252–260.                                               (2008) Lessons learnt from assembling screening libraries for drug discovery for
Bar-Haim S, Aharon A, Ben-Moshe T, Marantz Y, and Senderowitz H (2009) SeleX-            neglected diseases. ChemMedChem 3:435–444.
  CS: a new consensus scoring algorithm for hit discovery and lead optimization. J     Bridgland-Taylor MH, Hargreaves AC, Easter A, Orme A, Henthorn DC, Ding M,
  Chem Inf Model 49:623–633.                                                             Davis AM, Small BG, Heapy CG, and Abi-Gerges N, et al. (2006) Optimisation and
Barnard JM and Downs GM (1997) Chemical fragment generation and clustering               validation of a medium-throughput electrophysiology-based hERG assay using
  software. J Chem Inf Comput Sci 37:141–142.                                            IonWorks HT. J Pharmacol Toxicol Methods 54:189–199.
Baroni M, Costantino G, Cruciani G, Riganelli D, Valigi R, and Clementi S (1993)       Briganti S, Camera E, and Picardo M (2003) Chemical and instrumental approaches
  Generating optimal linear PLS estimations (GOLPE)–an advanced chemometric              to treat hyperpigmentation. Pigment Cell Res 16:101–110.
  tool for handling 3d-QSAR problems. Quantitative Struct-Activity Relation 12:9–20.   Broto P, Moreau G, and Vandycke C (1984) Molecular-structures—perception, auto-
Basak SC (2012) Chemobioinformatics: the advancing frontier of computer-aided            correlation descriptor, and SAR studies—perception of molecule-topological structure
  drug design in the post-genomic era. Curr Comput Aided Drug Des 8:1–2.                 and 3-dimensional structure. Eur J Med Chem 19:71–78.
Bashford D and Case DA (2000) Generalized born models of macromolecular solva-         Brown N, McKay B, Gilardoni F, and Gasteiger J (2004) A graph-based genetic
  tion effects. Annu Rev Phys Chem 51:129–152.                                           algorithm and its application to the multiobjective evolution of median molecules.
Bauerschmidt S and Gasteiger J (1997) Overcoming the limitations of a connection         J Chem Inf Comput Sci 44:1079–1087.
  table description: a universal representation of chemical species. J Chem Inf        Brvar M, Perdih A, Oblak M, Masic LP, and Solmajer T (2010) In silico discovery of 2-
  Comput Sci 37:705–714.                                                                 amino-4-(2,4-dihydroxyphenyl)thiazoles as novel inhibitors of DNA gyrase B. Bio-
Baumforth KR, Flavell JR, Reynolds GM, Davies G, Pettit TR, Wei W, Morgan S,             org Med Chem Lett 20:958–962.
  Stankovic T, Kishi Y, and Arai H, et al. (2005) Induction of autotaxin by the        Buchan DW, Ward SM, Lobley AE, Nugent TC, Bryson K, and Jones DT (2010)
  Epstein-Barr virus promotes the growth and survival of Hodgkin lymphoma cells.         Protein annotation and modelling servers at University College London. Nucleic
  Blood 106:2138–2146.                                                                   Acids Res 38: W563–568.
Baurin N, Baker R, Richardson C, Chen I, Foloppe N, Potter A, Jordan A, Roughley       Budzik B, Garzya V, Walker G, Woolley-Roberts M, Pardoe J, Lucas A, Tehan B,
  S, Parratt M, and Greaney P, et al. (2004) Drug-like annotation and duplicate          Rivero RA, and Langmead CJ, et al. (2010) Novel N-substituted benzimidazolones
  analysis of a 23-supplier chemical database totalling 2.7 million compounds. J         as potent, selective, CNS-penetrant, and orally active M(1) mAChR agonists. Acs
  Chem Inf Comput Sci 44:643–651.                                                        Medicinal Chemistry Letters 1:244–248.
388                                                                              Sliwoski et al.

Bui NK, Turk S, Buckenmaier S, Stevenson-Jones F, Zeuch B, Gobec S, and Vollmer         Coulson CA and Moffitt WE (1947) Strain in Non-Tetrahedral Carbon Atoms. J Chem
  W (2011) Development of screening assays and discovery of initial inhibitors of         Phys 15:151.
  pneumococcal peptidoglycan deacetylase PgdA. Biochem Pharmacol 82:43–52.              Coumar MS, Chu CY, Lin CW, Shiao HY, Ho YL, Reddy R, Lin WH, Chen CH, Peng
Canutescu AA and Dunbrack RL Jr (2003) Cyclic coordinate descent: A robotics              YH, and Leou JS, et al. (2010a) Fast-forwarding hit to lead: aurora and epidermal
  algorithm for protein loop closure. Protein Sci 12:963–972.                             growth factor receptor kinase inhibitor lead identification. J Med Chem 53:
Caporuscio F, Rastelli G, Imbriano C, and Del Rio A (2011) Structure-based design of      4980–4988.
  potent aromatase inhibitors by high-throughput docking. J Med Chem 54:                Coumar MS, Leou JS, Shukla P, Wu JS, Dixit AK, Lin WH, Chang CY, Lien TW, Tan
  4006–4017.                                                                              UK, and Chen CH, et al. (2009) Structure-based drug design of novel Aurora kinase
Carlson HA (2002) Protein flexibility and drug design: how to hit a moving target.        A inhibitors: structural basis for potency and specificity. J Med Chem 52:
  Curr Opin Chem Biol 6:447–452.                                                          1050–1062.
Casañola-Martín GM, Marrero-Ponce Y, Khan MT, Ather A, Khan KM, Torrens F,              Coumar MS, Tsai MT, Chu CY, Uang BJ, Lin WH, Chang CY, Chang TY, Leou JS,
  and Rotondo R (2007) Dragon method for finding novel tyrosinase inhibitors:             Teng CH, and Wu JS, et al. (2010b) Identification, SAR studies, and X-ray co-
  Biosilico identification and experimental in vitro assays. Eur J Med Chem 42:           crystallographic analysis of a novel furanopyrimidine aurora kinase A inhibitor.
  1370–1381.                                                                              ChemMedChem 5:255–267.
Cavalli A, Poluzzi E, De Ponti F, and Recanatini M (2002) Toward a pharmacophore        Coutsias EA, Seok C, Jacobson MP, and Dill KA (2004) A kinematic view of loop
  for drugs inducing the long QT syndrome: insights from a CoMFA study of HERG K          closure. J Comput Chem 25:510–528.
  (+) channel blockers. J Med Chem 45:3844–3853.                                        Cozza G, Bonvini P, Zorzi E, Poletto G, Pagano MA, Sarno S, Donella-Deana A,
Cavasotto CN and Abagyan RA (2004) Protein flexibility in ligand docking and vir-         Zagotto G, Rosolen A, and Pinna LA, et al. (2006) Identification of ellagic acid as
  tual screening to protein kinases. J Mol Biol 337:209–225.                              potent inhibitor of protein kinase CK2: a successful example of a virtual screening
Cavasotto CN and Phatak SS (2011) Docking methods for structure-based library             application. J Med Chem 49:2363–2366.
  design. Methods Mol Biol 685:155–174.                                                 Cozza G, Mazzorana M, Papinutto E, Bain J, Elliott M, di Maira G, Gianoncelli A,
Cerchietti LC, Ghetu AF, Zhu X, Da Silva GF, Zhong S, Matthews M, Bunting KL,             Pagano MA, Sarno S, and Ruzzene M, et al. (2009) Quinalizarin as a potent, se-
  Polo JM, Farès C, and Arrowsmith CH, et al. (2010) A small-molecule inhibitor of        lective and cell-permeable inhibitor of protein kinase CK2. Biochem J 421:
  BCL6 kills DLBCL cells in vitro and in vivo. Cancer Cell 17:400–411.                    387–395.
Chai HF, Liang XX, Li L, Zhao CS, Gong P, Liang ZJ, Zhu WL, Jiang HL, and Luo C         Cozzetto D, Kryshtafovych A, Fidelis K, Moult J, Rost B, and Tramontano A (2009)
  (2011) Identification of novel 5-hydroxy-1H-indole-3-carboxylates with anti-HBV         Evaluation of template-based models in CASP8 with standard measures. Proteins
  activities based on 3D QSAR studies. J Mol Model 17:1831–1840.                          77 (Suppl 9):18–28.
Chai HF, Zhao YF, Zhao C, and Gong P (2006) Synthesis and in vitro anti-hepatitis B     Cozzini P, Kellogg GE, Spyrakis F, Abraham DJ, Costantino G, Emerson A, Fanelli
  virus activities of some ethyl 6-bromo-5-hydroxy-1H-indole-3-carboxylates. Bioorg       F, Gohlke H, Kuhn LA, and Morris GM, et al. (2008) Target flexibility: an emerging
  Med Chem 14:911–917.                                                                    consideration in drug discovery and design. J Med Chem 51:6237–6255.
Chan DSH, Lee HM, Yang F, Che CM, Wong CC, Abagyan R, Leung CH, and Ma DL               Cramer RD, Jilek RJ, and Andrews KM (2002) Dbtop: topomer similarity searching of
  (2010) Structure-based discovery of natural-product-like TNF-a inhibitors. Angew        conventional structure databases. J Mol Graph Model 20:447–462.
  Chem Int Ed Engl 49:2860–2864.                                                        Cramer RD, Patterson DE, and Bunce JD (1988) Comparative molecular field anal-
Chang C and Swaan PW (2006) Computational approaches to modeling drug trans-              ysis (CoMFA). 1. Effect of shape on binding of steroids to carrier proteins. J Am
  porters. Eur J Pharm Sci 27:411–424.                                                    Chem Soc 110:5959–5967.
Changeux JP and Edelstein S (2011). Conformational selection or induced fit? 50         Cristianini N and Shawe-Taylor J (2000) An Introduction to Support Vector
  years of debate resolved. F1000 Biol Rep 3: 19.                                         Machines: and Other Kernel-Based Learning Methods, Cambridge University
Chao WR, Yean D, Amin K, Green C, and Jong L (2007) Computer-aided rational drug          Press, Cambridge, New York.
  design: a novel agent (SR13668) designed to mimic the unique anticancer mecha-        Cross JB, Thompson DC, Rai BK, Baber JC, Fan KY, Hu Y, and Humblet C (2009)
  nisms of dietary indole-3-carbinol to block Akt signaling. J Med Chem 50:3412–3415.     Comparison of several molecular docking programs: pose prediction and virtual
Chen D, Misra M, Sower L, Peterson JW, Kellogg GE, and Schein CH (2008) Novel             screening accuracy. J Chem Inf Model 49:1455–1474.
  inhibitors of anthrax edema factor. Bioorg Med Chem 16:7225–7233.                     Cruciani G, Carosati E, De Boeck B, Ethirajulu K, Mackie C, Howe T, and Vianello R
Chen J and Lai LH (2006) Pocket v.2: further developments on receptor-based               (2005) MetaSite: understanding metabolism in human cytochromes from the per-
  pharmacophore modeling. J Chem Inf Model 46:2684–2691.                                  spective of the chemist. J Med Chem 48:6970–6979.
Chen J, Swamidass SJ, Dou Y, Bruand J, and Baldi P (2005) ChemDB: a public              Davis AM and Riley RJ (2004) Predictive ADMET studies, the challenges and the
  database of small molecules and related chemoinformatics resources. Bio-                opportunities. Curr Opin Chem Biol 8:378–386.
  informatics 21:4133–4139.                                                             Davis IW and Baker D (2009) RosettaLigand docking with full ligand and receptor
Chen JH, Linstead E, Swamidass SJ, Wang D, and Baldi P (2007) ChemDB update—              flexibility. J Mol Biol 385:381–392.
  full-text search and virtual chemical space. Bioinformatics 23:2348–2351.             Davis L (1991) Handbook of Genetic Algorithms, Van Nostrand Reinhold, New York.
Chen Y-W and Lin C-J (2006) Combining SVMs with various feature selection               Dayam R, Al-Mawsawi LQ, Zawahir Z, Witvrouw M, Debyser Z, and Neamati N
  strategies. Studies in Fuzziness and Soft Computing 207:315–324.                        (2008) Quinolone 3-carboxylic acid pharmacophore: design of second generation
Cheng KW and Leung PC (2000) The expression, regulation and signal transduction           HIV-1 integrase inhibitors. J Med Chem 51:1136–1144.
  pathways of the mammalian gonadotropin-releasing hormone receptor. Can J              Daylight Chemical Information Systems (2008) Daylight Theory: SMARTS—A lan-
  Physiol Pharmacol 78:1029–1052.                                                         guage for describing molecular patterns. Available from http://www.daylight.com/
Cheng TJ, Li QL, Zhou Z, Wang Y, and Bryant SH (2012) Structure-based virtual             dayhtml/doc/theory/theory.smarts.html#RTFToC35.
  screening for drug discovery: a problem-centric review. AAPS J 14:133–141.            Daylight Chemical Information Systems (2013) Daylight theory manual. Available
Chiang YK, Kuo CC, Wu YS, Chen CT, Coumar MS, Wu JS, Hsieh HP, Chang CY,                  from http://www.daylight.com/dayhtml/doc/theory/.
  Jseng HY, and Wu MH, et al. (2009) Generation of ligand-based pharmacophore           de Beer SB, Vermeulen NP, and Oostenbrink C (2010) The role of water molecules in
  model and virtual screening for identification of novel tubulin inhibitors with po-     computational drug design. Curr Top Med Chem 10:55–66.
  tent anticancer activity. J Med Chem 52:4221–4233.                                    de Graaf C, Foata N, Engkvist O, and Rognan D (2008) Molecular modeling of the
Chikhi R, Sael L, and Kihara D (2010) Real-time ligand binding pocket database            second extracellular loop of G-protein coupled receptors and its implication on
  search using local surface descriptors. Proteins 78:2007–2028.                          structure-based virtual screening. Proteins 71:599–620.
Chiosis G, Rodina A, and Moulick K (2006) Emerging Hsp90 inhibitors: from dis-          de Graaf C, Pospisil P, Pos W, Folkers G, and Vermeulen NP (2005) Binding mode
  covery to clinic. Anticancer Agents Med Chem 6:1–8.                                     prediction of cytochrome P450 and thymidine kinase protein-ligand complexes by
Chiu TL, Solberg J, Patil S, Geders TW, Zhang X, Rangarajan S, Francis R, Finzel          consideration of water and rescoring in automated docking. J Med Chem 48:
  BC, Walters MA, and Hook DJ, et al. (2009) Identification of novel non-                 2308–2318.
  hydroxamate anthrax toxin lethal factor inhibitors by topomeric searching, dock-      de Graaf C and Rognan D (2009) Customizing G protein-coupled receptor models for
  ing and scoring, and in vitro screening. J Chem Inf Model 49:2726–2734.                 structure-based virtual screening. Curr Pharm Des 15:4026–4048.
Chivian D and Baker D (2006) Homology modeling using parametric alignment en-           de Groot MJ and Ekins S (2002) Pharmacophore modeling of cytochromes P450. Adv
  semble generation with consensus and energy-based model selection. Nucleic Acids        Drug Deliv Rev 54:367–383.
  Res 34:1–18.                                                                          Deacon RM (2006) Digging and marble burying in mice: simple methods for in vivo
Choe H, Nah KH, Lee SN, Lee HS, Lee HS, Jo SH, Leem CH, and Jang YJ (2006) A              identification of biological impacts. Nat Protoc 1:122–124.
  novel hypothesis for the binding mode of HERG channel blockers. Biochem Biophys       Degen J, Wegscheid-Gerlach C, Zaliani A, and Rarey M (2008) On the art of com-
  Res Commun 344:72–78.                                                                   piling and using ‘drug-like’ chemical fragment spaces. ChemMedChem 3:
Cianchetta G, Li Y, Kang J, Rampe D, Fravolini A, Cruciani G, and Vaz RJ (2005)           1503–1507.
  Predictive models for hERG potassium channel blockers. Bioorg Med Chem Lett 15:       Deng JX, Lee KW, Sanchez T, Cui M, Neamati N, and Briggs JM (2005) Dynamic
  3637–3642.                                                                              receptor-based pharmacophore model development and its application in designing
Cleves AE and Jain AN (2006) Robust ligand-based modeling of the biological targets       novel HIV-1 integrase inhibitors. J Med Chem 48:1496–1505.
  of known drugs. J Med Chem 49:2921–2938.                                              DesJarlais RL, Sheridan RP, Dixon JS, Kuntz ID, and Venkataraghavan R (1986)
Cogan DA, Aungst R, Breinlinger EC, Fadra T, Goldberg DR, Hao MH, Kroe R, Moss            Docking flexible ligands to macromolecular receptors by molecular shape. J Med
  N, Pargellis C, and Qian KC, et al. (2008) Structure-based design and subsequent        Chem 29:2149–2153.
  optimization of 2-tolyl-(1,2,3-triazol-1-yl-4-carboxamide) inhibitors of p38 MAP      DesJarlais RL, Sheridan RP, Seibel GL, Dixon JS, Kuntz ID, and Venkataraghavan
  kinase. Bioorg Med Chem Lett 18:3251–3255.                                              R (1988) Using shape complementarity as an initial screen in designing ligands for
Cohen P and Alessi DR (2013) Kinase drug discovery—what’s next in the field? ACS          a receptor binding site of known three-dimensional structure. J Med Chem 31:
  Chem Biol 8:96–104.                                                                     722–729.
Conn PJ, Christopoulos A, and Lindsley CW (2009) Allosteric modulators of GPCRs:        Desmet J, De Maeyer M, Hazes B, and Lasters I (1992) The dead-end elimination
  a novel approach for the treatment of CNS disorders. Nat Rev Drug Discov 8:41–54.       theorem and its use in protein side-chain positioning. Nature 356:539–542.
Connolly ML (1983) Analytical molecular-surface calculation. J Appl Cryst 16:           Devillers J and Balaban AT (1999) Topological Indices and Related Descriptors in
  548–558.                                                                                QSAR and QSPR, Gordon and Breach, Amsterdam.
                                                              Computational Methods in Drug Discovery                                                                           389
DeWitte RS and Shakhnovich E (1997) SMoG: De novo design method based on                     Fink T, Bruggesser H, and Reymond JL (2005) Virtual exploration of the small-
  simple, fast and accurate free energy estimates. J Am Chem Soc 119:4608–4617.                molecule chemical universe below 160 Daltons. Angew Chem Int Ed Engl 44:
Dias R and de Azevedo WF Jr (2008) Molecular docking algorithms. Curr Drug                     1504–1508.
  Targets 9:1040–1047.                                                                       Fink T and Reymond JL (2007) Virtual exploration of the chemical universe up to 11
Dimitropoulos D, Ionides J, and Henrick K (2006) Using PDBeChem to Search the                  atoms of C, N, O, F: assembly of 26.4 million structures (110.9 million stereo-
  PDB Ligand Dictionary, in Current Protocols in Bioinformatics; John Wiley & Sons,            isomers) and analysis for new ring systems, stereochemistry, physicochemical
  14.13.11-14.13.13.                                                                           properties, compound classes, and drug discovery. J Chem Inf Model 47:342–353.
Dixon SL, Smondyrev AM, Knoll EH, Rao SN, Shaw DE, and Friesner RA (2006)                    Foloppe N and Chen IJ (2009) Conformational sampling and energetics of drug-like
  PHASE: a new engine for pharmacophore perception, 3D QSAR model de-                          molecules. Curr Med Chem 16:3381–3413.
  velopment, and 3D database screening: 1. Methodology and preliminary results. J            Free SM and Wilson JW Jr (1964) A mathematical contribution to structure-activity
  Comput Aided Mol Des 20:647–671.                                                             studies. J Med Chem 7:395–399.
Doddareddy MR, Choo H, Cho YS, Rhim H, Koh HY, Lee JH, Jeong SW, and Pae AN                  Frembgen-Kesner T and Elcock AH (2006) Computational sampling of a cryptic drug
  (2007) 3D pharmacophore based virtual screening of T-type calcium channel                    binding site in a protein receptor: explicit solvent molecular dynamics and inhibitor
  blockers. Bioorg Med Chem 15:1091–1105.                                                      docking to p38 MAP kinase. J Mol Biol 359:202–214.
Doman TN, McGovern SL, Witherbee BJ, Kasten TP, Kurumbail R, Stallings WC,                   Friedman R and Caflisch A (2009) Discovery of plasmepsin inhibitors by fragment-
  Connolly DT, and Shoichet BK (2002) Molecular docking and high-throughput                    based docking and consensus scoring. ChemMedChem 4:1317–1326.
  screening for novel inhibitors of protein tyrosine phosphatase-1B. J Med Chem 45:          Friesner RA, Banks JL, Murphy RB, Halgren TA, Klicic JJ, Mainz DT, Repasky MP,
  2213–2221.                                                                                   Knoll EH, Shelley M, and Perry JK, et al. (2004) Glide: a new approach for rapid,
Dunbrack RL and Karplus M Jr (1993) Backbone-dependent rotamer library for                     accurate docking and scoring. 1. Method and assessment of docking accuracy. J
  proteins. Application to side-chain prediction. J Mol Biol 230:543–574.                      Med Chem 47:1739–1749.
Dunbrack RL and Karplus M Jr (1994) Conformational analysis of the backbone-                 Frimurer TM, Bywater R, Naerum L, Lauritsen LN, and Brunak S (2000) Improving
  dependent rotamer preferences of protein sidechains. Nat Struct Biol 1:334–340.              the odds in discriminating “drug-like” from “non drug-like” compounds. J Chem Inf
Durán A, Martínez GC, and Pastor M (2008) Development and validation of                        Comput Sci 40:1315–1324.
  AMANDA, a new algorithm for selecting highly relevant regions in Molecular In-             Fu J, Bian M, Jiang Q, and Zhang C (2007) Roles of Aurora kinases in mitosis and
  teraction Fields. J Chem Inf Model 48:1813–1823.                                             tumorigenesis. Mol Cancer Res 5:1–10.
Durán A, Zamora I, and Pastor M (2009) Suitability of GRIND-based principal                  Fukunishi H, Teramoto R, Takada T, and Shimada J (2008) Bootstrap-based con-
  properties for the description of molecular similarity and ligand-based virtual              sensus scoring method for protein-ligand docking. J Chem Inf Model 48:988–996.
  screening. J Chem Inf Model 49:2129–2138.                                                  Fukunishi Y (2009) Structure-based drug screening and ligand-based drug screening
Durant JL, Leland BA, Henry DR, and Nourse JG (2002) Reoptimization of MDL                     with machine learning. Comb Chem High Throughput Screen 12:397–408.
  keys for use in drug discovery. J Chem Inf Comput Sci 42:1273–1280.                        Fuss B, Becker T, Zinke I, and Hoch M (2006) The cytohesin Steppke is essential for
Durrant JD, Hall L, Swift RV, Landon M, Schnaufer A, and Amaro RE (2010a) Novel                insulin signalling in Drosophila. Nature 444:945–948.
  naphthalene-based inhibitors of Trypanosoma brucei RNA editing ligase 1. PLoS              Galvez J, Garcia-Domenech RY, and de Julian-Oritz JV (1998) Design of new anti-
  Negl Trop Dis 4:e803;1–10.                                                                   neoplastic lead drugs by molecular topology. Expert Opin Ther Targets 2:265–268.
Durrant JD and McCammon JA (2010) Computer-aided drug-discovery techniques                   Galvez J, Garcia R, Salabert MT, and Soler R (1994) Charge indexes. New topological
  that account for receptor flexibility. Curr Opin Pharmacol 10:770–774.                       descriptors. J Chem Inf Comput Sci 34:520–525.
Durrant JD, Urbaniak MD, Ferguson MA, and McCammon JA (2010b) Computer-                      Gálvez J, García-Domenech R, de Julián-Ortiz JV, and Soler R (1995) Topological
  aided identification of Trypanosoma brucei uridine diphosphate galactose 49-                 approach to drug design. J Chem Inf Comput Sci 35:272–284.
  epimerase inhibitors: toward the development of novel therapies for African                Gálvez J, Garcia-Domenech R, De Julián-Ortiz V, and Soler R (1994) Topological
  sleeping sickness. J Med Chem 53:5025–5032.                                                  approach to analgesia. J Chem Inf Comput Sci 34:1198–1203.
Eiben CB, Siegel JB, Bale JB, Cooper S, Khatib F, Shen BW, Players F, Stoddard BL,           Garg D, Gandhi T, and Gopi Mohan C (2008) Exploring QSTR and toxicophore of
  Popovic Z, and Baker D (2012) Increased Diels-Alderase activity through backbone             hERG K+ channel blockers using GFA and HypoGen techniques. J Mol Graph
  remodeling guided by Foldit players. Nat Biotechnol 30:190–192.                              Model 26:966–976.
Ekins S, Crumb WJ, Sarazan RD, Wikel JH, and Wrighton SA (2002a) Three-                      Gasparini F, Bilbe G, Gomez-Mancilla B, and Spooren W (2008) mGluR5 antagonists:
  dimensional quantitative structure-activity relationship for inhibition of human             discovery, characterization and drug development. Curr Opin Drug Discov Devel
  ether-a-go-go-related gene potassium channel. J Pharmacol Exp Ther 301:427–434.              11:655–665.
Ekins S, Kim RB, Leake BF, Dantzig AH, Schuetz EG, Lan LB, Yasuda K, Shepard                 Gasteiger J (1979) A representation of p systems for efficient computer manipulation.
  RL, Winter MA, and Schuetz JD, et al. (2002b) Application of three-dimensional               J Chem Inf Comput Sci 19:111–115.
  quantitative structure-activity relationships of P-glycoprotein inhibitors and sub-        Gasteiger J and Hutchings MG (1983) New empirical-models of substituent polar-
  strates. Mol Pharmacol 61:974–981.                                                           izability and their application to stabilization effects in positively charged species.
Ekins S, Mestres J, and Testa B (2007) In silico pharmacology for drug discovery:              Tetrahedron Lett 24:2537–2540.
  methods for virtual ligand screening and profiling. Br J Pharmacol 152:9–20.               Gasteiger J and Hutchings MG (1984) Quantitative models of gas-phase proton-
Ekonomiuk D, Su XC, Ozawa K, Bodenreider C, Lim SP, Otting G, Huang D,                         transfer reactions involving alcohols, ethers, and their thio analogs - correlation
  and Caflisch A (2009a) Flaviviral protease inhibitors identified by fragment-based           analyses based on residual electronegativity and effective polarizability. J Am
  library docking into a structure generated by molecular dynamics. J Med Chem 52:             Chem Soc 106:6489–6495.
  4860–4868.                                                                                 Gasteiger J and Marsili M (1980) Iterative partial equalization of orbital electro-
Ekonomiuk D, Su XC, Ozawa K, Bodenreider C, Lim SP, Yin Z, Keller TH, Beer D,                  negativity - a rapid access to atomic charges. Tetrahedron 36:3219–3228.
  Patel V, and Otting G, et al. (2009b) Discovery of a non-peptidic inhibitor of West Nile   Gasteiger J and Saller H (1985) Calculation of the charge distribution in conjugated
  virus NS3 protease by high-throughput docking. PLoS Negl Trop Dis 3:e356:1–9.                systems by a quantification of the resonance concept. Angew Chem Int Ed Engl 24:
Enyedy IJ and Egan WJ (2008) Can we use docking and scoring for hit-to-lead op-                687–689.
  timization? J Comput Aided Mol Des 22:161–168.                                             Gibbs MN and MacKay DC (2000) Variational Gaussian process classifiers. IEEE
Erickson JA, Mader MM, Watson IA, Webster YW, Higgs RE, Bell MA, and Vieth M                   Trans Neural Netw 11:1458–1464.
  (2010) Structure-guided expansion of kinase fragment libraries driven by support           Glen RC (1994) A fast empirical method for the calculation of molecular polariz-
  vector machine models. Biochim Biophys Acta 1804:642–652.                                    ability. J Comput Aided Mol Des 8:457–466.
Erve JC, Svensson MA, von Euler-Chelpin H, and Klasson-Wehler E (2004) Char-                 Goldstein A (1974) Principles of Drug Action; the Basis of Pharmacology, Wiley, New
  acterization of glutathione conjugates of the remoxipride hydroquinone metabolite            York.
  NCQ-344 formed in vitro and detection following oxidation by human neutrophils.            Golla S, Neely BJ, Whitebay E, Madihally S, Robinson RL Jr, and Gasem KA (2012)
  Chem Res Toxicol 17:564–571.                                                                 Virtual design of chemical penetration enhancers for transdermal drug delivery.
Euer N, Schwirzke M, Evtimova V, Burtscher H, Jarsch M, Tarin D, and Weidle UH                 Chem Biol Drug Des 79:478–487.
  (2002) Identification of genes associated with metastasis of mammary carcinoma in          Good AC and Oprea TI (2008) Optimization of CAMD techniques 3. Virtual screening
  metastatic versus non-metastatic cell lines. Anticancer Res 22 (Suppl. 2A):733–740.          enrichment studies: a help or hindrance in tool selection? J Comput Aided Mol Des
Evers A, Gohlke H, and Klebe G (2003) Ligand-supported homology modelling of                   22:169–178.
  protein binding-sites using knowledge-based potentials. J Mol Biol 334:327–345.            Goodarzi M, Freitas MP, and Jensen R (2009) Feature selection and linear/nonlinear
Evers A and Klebe G (2004) Successful virtual screening for a submicromolar an-                regression methods for the accurate prediction of glycogen synthase kinase-3beta
  tagonist of the neurokinin-1 receptor based on a ligand-supported homology model.            inhibitory activities. J Chem Inf Model 49:824–832.
  J Med Chem 47:5381–5392.                                                                   Goodford PJ (1985) A computational procedure for determining energetically favor-
Fauman EB, Rai BK, and Huang ES (2011) Structure-based druggability assessment                 able binding sites on biologically important macromolecules. J Med Chem 28:
  —identifying suitable targets for small molecule therapeutics. Curr Opin Chem                849–857.
  Biol 15:463–468.                                                                           Gordon CP, Griffith R, and Keller PA (2007) Control of HIV through the inhibition of
Fedorov VV (1972) Theory of Optimal Experiments, Academic Press, New York.                     HIV-1 integrase: a medicinal chemistry perspective. Med Chem 3:199–220.
Feher M (2006) Consensus scoring for protein-ligand interactions. Drug Discov Today          Goto S, Okuno Y, Hattori M, Nishioka T, and Kanehisa M (2002) LIGAND: database
  11:421–428.                                                                                  of chemical compounds and reactions in biological pathways. Nucleic Acids Res 30:
Feher M, Gao Y, Baber JC, Shirley WA, and Saunders J (2008) The use of ligand-                 402–404.
  based de novo design for scaffold hopping and sidechain optimization: two case             Grubmüller H (1995) Predicting slow structural transitions in macromolecular sys-
  studies. Bioorg Med Chem 16:422–427.                                                         tems: Conformational flooding. Phys Rev E Stat Phys Plasmas Fluids Relat
Ferrè F, Ausiello G, Zanzoni A, and Helmer-Citterich M (2004) SURFACE: a data-                 Interdiscip Topics 52:2893–2906.
  base of protein surface regions for functional annotation. Nucleic Acids Res 32            Guillen MD and Gasteiger J (1983) Extension of the method of iterative partial
  (Database issue):D240–D244.                                                                  equalization of orbital electronegativity to small ring-systems. Tetrahedron 39:
Ficker E, Obejero-Paz CA, Zhao S, and Brown AM (2002) The binding site for channel             1331–1335.
  blockers that rescue misprocessed human long QT syndrome type 2 ether-a-gogo-              Güner OF (2000) Pharmacophore Perception, Development, and Use in Drug Ddesign,
  related gene (HERG) mutations. J Biol Chem 277:4989–4998.                                    International University Line, LaJolla, CA.
390                                                                               Sliwoski et al.

Hafner M, Schmitz A, Grüne I, Srivatsan SG, Paul B, Kolanus W, Quast T, Kremmer          Huirne JA and Lambalk CB (2001) Gonadotropin-releasing-hormone-receptor
  E, Bauer I, and Famulok M (2006) Inhibition of cytohesins by SecinH3 leads to             antagonists. Lancet 358:1793–1803.
  hepatic insulin resistance. Nature 444:941–944.                                        Hutter MC (2011) Graph-based similarity concepts in virtual screening. Future Med
Hajduk PJ, Huth JR, and Tse C (2005) Predicting protein druggability. Drug Discov           Chem 3: 485–501.
  Today 10:1675–1682.                                                                    Ihlenfeldt WD and Gasteiger J (1994) Hash codes for the identification and classi-
Halgren TA (1996) Merck molecular force field. 1. Basis, form, scope, parameteriza-         fication of molecular structure elements. J Comput Chem 15:793–813.
  tion, and performance of MMFF94. J Comput Chem 17:490–519.                             Ijjaali I, Barrere C, Nargeot J, Petitet F, and Bourinet E (2007) Ligand-based virtual
Hall JM, Couse JF, and Korach KS (2001) The multifaceted mechanisms of estradiol            screening to identify new T-type calcium channel blockers. Channels (Austin) 1:
  and estrogen receptor signaling. J Biol Chem 276:36869–36872.                             300–304.
Halperin I, Ma B, Wolfson H, and Nussinov R (2002) Principles of docking: An overview    InChITRUST (2013) InChI FAQ. Available from http://www.inchi-trust.org/fil-
  of search algorithms and a guide to scoring functions. Proteins 47:409–443.               eadmin/user_upload/html/inchifaq/inchi-faq.html.
Han J and Kamber M (2006) Data mining: concepts and techniques. Amsterdam;               Inoue M, Ma L, Aoki J, and Ueda H (2008) Simultaneous stimulation of spinal NK1
  Boston                                                                                    and NMDA receptors produces LPC which undergoes ATX-mediated conversion to
Hancock AA and Brune ME (2005) Assessment of pharmacology and potential anti-               LPA, an initiator of neuropathic pain. J Neurochem 107:1556–1565.
  obesity properties of H3 receptor antagonists/inverse agonists. Expert Opin            Irwin JJ (2008) Community benchmarks for virtual screening. J Comput Aided Mol
  Investig Drugs 14:223–241.                                                                Des 22:193–199.
Hancox JC and Mitcheson JS (2006) Combined hERG channel inhibition and dis-              Irwin JJ and Shoichet BK (2005) ZINC—a free database of commercially available
  ruption of trafficking in drug-induced long QT syndrome by fluoxetine: a case-study       compounds for virtual screening. J Chem Inf Model 45:177–182.
  in cardiac safety pharmacology. Br J Pharmacol 149:457–459.                            Ivanciuc O (2007) Applications of support vector machines in chemistry, in Reviews in
Hann MM, Leach AR, and Harper G (2001) Molecular complexity and its impact on               Computational Chemistry pp 291–400, John Wiley & Sons, Inc., Hoboken, NJ.
  the probability of finding leads for drug discovery. J Chem Inf Comput Sci 41:         Izuhara Y, Yamaoka N, Kodama H, Dan T, Takizawa S, Hirayama N, Meguro K, van
  856–864.                                                                                  Ypersele de Strihou C, and Miyata T (2010) A novel inhibitor of plasminogen
Hansch C (1964) Rho-Sigma-Pi-analysis—a method for the correlation of biological-           activator inhibitor-1 provides antithrombotic benefits devoid of bleeding effect in
  activity and chemical-structure. J Amer Chem Soc 86:1616–1626.                            nonhuman primates. J Cereb Blood Flow Metab 30:904–912.
Hansch C, Björkroth JP, and Leo A (1987) Hydrophobicity and central nervous sys-         Jain AN (2003) Surflex: fully automatic flexible molecular docking using a molecular
  tem agents: on the principle of minimal hydrophobicity in drug design. J Pharm Sci        similarity-based search engine. J Med Chem 46:499–511.
  76:663–687.                                                                            Jamei M, Marciniak S, Feng K, Barnett A, Tucker G, and Rostami-Hodjegan A (2009)
Hansch C, Maloney PP, Fujita T, and Muir RM (1962) Correlation of biological ac-            The SimCYP population-based ADME simulator. Expert Opin Drug Metab Toxicol
  tivity of phenoxyacetic acids with Hammett substituent constants and partition            5:211–223.
  coefficients. Nature 194:178–180.                                                      Jiao ZG, He HQ, Zeng CC, Tan JJ, Hu LM, and Wang CX (2010) Design, synthesis
Harris CJ, Hill RD, Sheppard DW, Slater MJ, and Stouten PF (2011) The design and            and anti-HIV integrase evaluation of N-(5-chloro-8-hydroxy-2-styrylquinolin-7-yl)
  application of target-focused compound libraries. Comb Chem High Throughput               benzenesulfonamide derivatives. Molecules 15:1903–1917.
  Screen 14:521–531.                                                                     Jilek RJ and Cramer RD (2004) Topomers: a validated protocol for their self-
Hartman GD, Egbertson MS, Halczenko W, Laswell WL, Duggan ME, Smith RL,                     consistent generation. J Chem Inf Comput Sci 44:1221–1227.
  Naylor AM, Manno PD, Lynch RJ, and Zhang G, et al. (1992) Non-peptide fibrin-          Joffe E (1991) Complication during root canal therapy following accidental extrusion
  ogen receptor antagonists. 1. Discovery and design of exosite inhibitors. J Med           of sodium hypochlorite through the apical foramen. Gen Dent 39:460–461.
  Chem 35:4640–4642.                                                                     Johnson MA and Maggiora GM (1990) Concepts and Applications of Molecular
Hemmer MC, Steinhauer V, and Gasteiger J (1999) Deriving the 3D structure of                Similarity, Wiley, New York.
  organic molecules from their infrared spectra. Vib Spectrosc 19:151–164.               Jones G, Willett P, and Glen RC (1995) A genetic algorithm for flexible molecular
Hendlich M, Rippmann F, and Barnickel G (1997) LIGSITE: automatic and efficient             overlay and pharmacophore elucidation. J Comput Aided Mol Des 9:532–549.
  detection of potential small molecule-binding sites in proteins. J Mol Graph Model     Jones G, Willett P, Glen RC, Leach AR, and Taylor R (1997) Development and val-
  15:359–363, 389.                                                                          idation of a genetic algorithm for flexible docking. J Mol Biol 267:727–748.
Henrich S, Salo-Ahen OMH, Huang B, Rippmann FF, Cruciani G, and Wade RC                  Jorgensen WL (2004) The many roles of computation in drug discovery. Science 303:
  (2010) Computational approaches to identifying and characterizing protein binding         1813–1818.
  sites for ligand design. J Mol Recognit 23:209–219.                                    Jorgensen WL (2010) Drug discovery: Pulled from a protein’s embrace. Nature 466:
Hessler G, Zimmermann M, Matter H, Evers A, Naumann T, Lengauer T, and Rarey                42–43.
  M (2005) Multiple-ligand-based virtual screening: methods and applications of the      Jorgensen WL and Duffy EM (2002) Prediction of drug solubility from structure. Adv
  MTree approach. J Med Chem 48:6575–6584.                                                  Drug Deliv Rev 54:355–366.
Hillisch A, Pineda LF, and Hilgenfeld R (2004) Utility of homology models in the drug    Kalyaanamoorthy S and Chen YP (2011) Structure-based drug design to augment hit
  discovery process. Drug Discov Today 9:659–669.                                           discovery. Drug Discov Today 16:831–839.
Hinze J and Jaffe HH (1962) Electronegativity. I. Orbital electronegativity of neutral   Kandil S, Biondaro S, Vlachakis D, Cummins AC, Coluccia A, Berry C, Leyssen P,
  atoms. J Am Chem Soc 84:540–546.                                                          Neyts J, and Brancale A (2009) Discovery of a novel HCV helicase inhibitor by a de
Hinze J, Whitehead MA, and Jaffe HH (1963) Electronegativity. II. Bond and orbital          novo drug design approach. Bioorg Med Chem Lett 19:2935–2937.
  electronegativities. J Am Chem Soc 85:148–154.                                         Katchalski-Katzir E, Shariv I, Eisenstein M, Friesem AA, Aflalo C, and Vakser IA
Hoeglund AB, Bostic HE, Howard AL, Wanjala IW, Best MD, Baker DL, and Parrill               (1992) Molecular surface recognition: determination of geometric fit between pro-
  AL (2010) Optimization of a pipemidic acid autotaxin inhibitor. J Med Chem 53:            teins and their ligands by correlation techniques. Proc Natl Acad Sci USA 89:
  1056–1066.                                                                                2195–2199.
Holford N, Ma SC, and Ploeger BA (2010) Clinical trial simulation: a review. Clin        Katritch V, Rueda M, Lam PC, Yeager M, and Abagyan R (2010) GPCR 3D homology
  Pharmacol Ther 88:166–182.                                                                models for ligand screening: lessons learned from blind predictions of adenosine
Hong H, Xie Q, Ge W, Qian F, Fang H, Shi L, Su Z, Perkins R, and Tong W (2008)              A2a receptor complex. Proteins 78:197–211.
  Mold(2), molecular descriptors from 2D structures for chemoinformatics and tox-        Kaufmann KW, Dawson ES, Henry LK, Field JR, Blakely RD, and Meiler J (2009)
  icoinformatics. J Chem Inf Model 48:1337–1344.                                            Structural determinants of species-selective substrate recognition in human and
Honig B and Nicholls A (1995) Classical electrostatics in biology and chemistry.            Drosophila serotonin transporters revealed through computational docking stud-
  Science 268:1144–1149.                                                                    ies. Proteins 74:630–642.
Hopfinger AJ, Wang S, Tokarski JS, Jin B, Albuquerque M, Madhav PR,                      Kaufmann KW, Lemmon GH, Deluca SL, Sheehan JH, and Meiler J (2010) Practi-
  and Duraiswami C (1997) Construction of 3D-QSAR models using the 4D-QSAR                  cally useful: what the Rosetta protein modeling suite can do for you. Biochemistry
  analysis formalism. J Am Chem Soc 119:10509–10524.                                        49:2987–2998.
Horvath D (1997) A virtual screening approach applied to the search for trypano-         Kawagoe H, Stracke ML, Nakamura H, and Sano K (1997) Expression and tran-
  thione reductase inhibitors. J Med Chem 40:2412–2423.                                     scriptional regulation of the PD-Ialpha/autotaxin gene in neuroblastoma. Cancer
Hou T, Wang J, Zhang W, Wang W, and Xu X (2006) Recent advances in computa-                 Res 57:2516–2521.
  tional prediction of drug absorption and permeability in drug discovery. Curr Med      Ke YY, Shiao HY, Hsu YC, Chu CY, Wang WC, Lee YC, Lin WH, Chen CH, Hsu JT,
  Chem 13:2653–2667.                                                                        and Chang CW, et al. (2013) 3D-QSAR-assisted drug design: identification of
Hough LB (2001) Genomics meets histamine receptors: new subtypes, new receptors.            a potent quinazoline-based Aurora kinase inhibitor. ChemMedChem 8:136–148.
  Mol Pharmacol 59:415–419.                                                              Keating MT and Sanguinetti MC (1996) Molecular genetic insights into cardiovas-
Howells LM, Gallacher-Horley B, Houghton CE, Manson MM, and Hudson EA (2002)                cular disease. Science 272:681–685.
  Indole-3-carbinol inhibits protein kinase B/Akt and induces apoptosis in the hu-       Keiser MJ, Roth BL, Armbruster BN, Ernsberger P, Irwin JJ, and Shoichet BK (2007)
  man breast tumor cell line MDA MB468 but not in the nontumorigenic HBL100                 Relating protein pharmacology by ligand chemistry. Nat Biotechnol 25:197–206.
  line. Mol Cancer Ther 1:1161–1172.                                                     Keiser MJ, Setola V, Irwin JJ, Laggner C, Abbas AI, Hufeisen SJ, Jensen NH, Kuijer
Hristozov DP, Oprea TI, and Gasteiger J (2007) Virtual screening applications:              MB, Matos RC, and Tran TB, et al. (2009) Predicting new molecular targets for
  a study of ligand-based methods and different structure representations in four           known drugs. Nature 462:175–181.
  different scenarios. J Comput Aided Mol Des 21:617–640.                                Kelder J, Grootenhuis PDJ, Bayada DM, Delbressine LP, and Ploemen JP (1999)
Huang N, Shoichet BK, and Irwin JJ (2006) Benchmarking sets for molecular                   Polar molecular surface as a dominating determinant for oral absorption and brain
  docking. J Med Chem 49:6789–6801.                                                         penetration of drugs. Pharm Res 16:1514–1519.
Huber T and van Gunsteren WF (1998) SWARM-MD: Searching conformational                   Kellenberger E, Rodrigo J, Muller P, and Rognan D (2004) Comparative evaluation of
  space by cooperative molecular dynamics. J Phys Chem A 102:5937–5943.                     eight docking tools for docking and virtual screening accuracy. Proteins 57:
Huey R, Morris GM, Olson AJ, and Goodsell DS (2007) A semiempirical free energy             225–242.
  force field with charge-based desolvation. J Comput Chem 28:1145–1152.                 Kelley LA and Sternberg MJE (2009) Protein structure prediction on the Web: a case
Huguenard JR and Prince DA (1992) A novel T-type current underlies prolonged Ca             study using the Phyre server. Nat Protoc 4:363–371.
  (2+)-dependent burst firing in GABAergic neurons of rat thalamic reticular nu-         Kellogg GE, Semus SF, and Abraham DJ (1991) HINT: a new method of empirical
  cleus. J Neurosci 12:3804–3817.                                                           hydrophobic field calculation for CoMFA. J Comput Aided Mol Des 5:545–552.
                                                            Computational Methods in Drug Discovery                                                                      391
Kent JT (1983) Information gain and a general measure of correlation. Biometrika          Le Fèvre RJW (1965) Molecular refractivity and polarizability, in Advances in
  70:163–173.                                                                               Physical Organic Chemistry (Gold V ed.), Academic Press, New York.
Khatib F, Cooper S, Tyka MD, Xu K, Makedon I, Popovic Z, Baker D, and Players F           Leo A and Hansch C (1971) Partition coefficients and their uses. Chem Rev 71:
  (2011) Algorithm discovery by protein folding game players. Proc Natl Acad Sci            525–616.
  USA 108:18949–18953.                                                                    Leone V, Marinelli F, Carloni P, and Parrinello M (2010) Targeting biomolecular
Khatib F, DiMaio F, Cooper S, Kazmierczyk M, Gilski M, Krzywda S, Zabranska H,              flexibility with metadynamics. Curr Opin Struct Biol 20:148–154.
  and Pichova I, et al. (2012) Crystal structure of a monomeric retroviral protease       Levitt DG and Banaszak LJ (1992) POCKET: a computer graphics method for
  solved by protein folding game players. Nat Struct Mol Biol 18:1175–1177.                 identifying and displaying protein cavities and their surrounding amino acids. J
Kiefer F, Arnold K, Künzli M, Bordoli L, and Schwede T (2009) The SWISS-MODEL               Mol Graph 10:229–234.
  Repository and associated resources. Nucleic Acids Res 37 (Database issue):             Levitt M and Park BH (1993) Water: now you see it, now you don’t. Structure 1:
  D387–D392.                                                                                223–226.
Kim D, Cho CH, Cho Y, Ryu J, Bhak J, and Kim DS (2008) Pocket extraction on               Lewell XQ, Judd DB, Watson SP, and Hann MM (1998) RECAP—retrosynthetic
  proteins via the Voronoi diagram of spheres. J Mol Graph Model 26:1104–1112.              combinatorial analysis procedure: a powerful new technique for identifying privi-
Kim KH (2007) Outliers in SAR and QSAR: 2. Is a flexible binding site a possible            leged molecular fragments with useful applications in combinatorial chemistry. J
  source of outliers? J Comput Aided Mol Des 21:421–435.                                    Chem Inf Comput Sci 38:511–522.
Kitchen DB, Decornez H, Furr JR, and Bajorath J (2004) Docking and scoring in             Lewis DF (2003) Quantitative structure-activity relationships (QSARs) within the
  virtual screening for drug discovery: methods and applications. Nat Rev Drug              cytochrome P450 system: QSARs describing substrate binding, inhibition and in-
  Discov 3:935–949.                                                                         duction of P450s. Inflammopharmacology 11:43–73.
Klarlund JK, Guilherme A, Holik JJ, Virbasius JV, Chawla A, and Czech MP (1997)           Li M, Jung A, Ganswindt U, Marini P, Friedl A, Daniel PT, Lauber K, Jendrossek V,
  Signaling by phosphoinositide-3,4,5-trisphosphate through proteins containing             and Belka C (2010) Aurora kinase inhibitor ZM447439 induces apoptosis via mi-
  pleckstrin and Sec7 homology domains. Science 275:1927–1930.                              tochondrial pathways. Biochem Pharmacol 79:122–129.
Klebe G, Abraham U, and Mietzner T (1994) Molecular similarity indices in a com-          Li N, Wang F, Niu S, Cao J, Wu K, Li Y, Yin N, Zhang X, Zhu W, and Yin Y (2009)
  parative analysis (CoMSIA) of drug molecules to correlate and predict their bi-           Discovery of novel inhibitors of Streptococcus pneumoniae based on the virtual
  ological activity. J Med Chem 37:4130–4146.                                               screening with the homology-modeled structure of histidine kinase (VicK). BMC
Kliche S, Nagel W, Kremmer E, Atzler C, Ege A, Knorr T, Koszinowski U, Kolanus W,           Microbiol 9:129.
  and Haas J (2001) Signaling by human herpesvirus 8 kaposin A through direct             Li W, Tang Y, Liu H, Cheng J, Zhu W, and Jiang H (2008) Probing ligand binding
  membrane recruitment of cytohesin-1. Mol Cell 7:833–843.                                  modes of human cytochrome P450 2J2 by homology modeling, molecular dynamics
Klon AE, Glick M, Thoma M, Acklin P, and Davies JW (2004) Finding more needles              simulation, and flexible molecular docking. Proteins 71:938–949.
  in the haystack: A simple and efficient method for improving high-throughput            Li WW, Chen JJ, Zheng RL, Zhang WQ, Cao ZX, Yang LL, Qing XY, Zhou LX, Yang
  docking results. J Med Chem 47:2743–2749.                                                 L, and Yu LD, et al. (2010a) Taking quinazoline as a general support-Nog to design
Kontoyianni M, McClellan LM, and Sokol GS (2004) Evaluation of docking perfor-              potent and selective kinase inhibitors: application to FMS-like tyrosine kinase 3.
  mance: comparative data on docking algorithms. J Med Chem 47:558–565.                     ChemMedChem 5:513–516.
Kortvelyesi T, Dennis S, Silberstein M, Brown L 3rd, and Vajda S (2003) Algorithms        Li X, Li Y, Cheng T, Liu Z, and Wang R (2010b) Evaluation of the performance of four
  for computational solvent mapping of proteins. Proteins 51:340–351.                       molecular docking programs on a diverse set of protein-ligand complexes. J Com-
Kowalski KG, Olson S, Remmers AE, and Hutmacher MM (2008) Modeling and                      put Chem 31:2109–2125.
  simulation to support dose selection and clinical development of SC-75416, a se-        Li Y, Chinni SR, and Sarkar FH (2005) Selective growth regulatory and pro-apoptotic
  lective COX-2 inhibitor for the treatment of acute and chronic pain. Clin Phar-           effects of DIM is mediated by AKT and NF-kappaB pathways in prostate cancer
  macol Ther 83:857–866.                                                                    cells. Front Biosci 10:236–243.
Krier M, Araújo-Júnior JX, Schmitt M, Duranton J, Justiano-Basaran H, Lugnier C,          Li Z and Lazaridis T (2007) Water at biomolecular binding interfaces. Phys Chem
  Bourguignon JJ, and Rognan D (2005) Design of small-sized libraries by combi-             Chem Phys 9:573–581.
  natorial assembly of linkers and functional groups to a given scaffold: application     Liang Y (2011) Support Vector Machines and Their Application in Chemistry and
  to the structure-based optimization of a phosphodiesterase 4 inhibitor. J Med             Biotechnology, CRC Press, Boca Raton.
  Chem 48:3816–3822.                                                                      Lindorff-Larsen K, Piana S, Dror RO, and Shaw DE (2011) How fast-folding proteins
Krivov GG, Shapovalov MV, and Dunbrack RL Jr (2009) Improved prediction of                  fold. Science 334:517–520.
  protein side-chain conformations with SCWRL4. Proteins 77:778–795.                      Lipinski CA, Lombardo F, Dominy BW, and Feeney PJ (2001) Experimental and
Krüger DM and Evers A (2010) Comparison of structure- and ligand-based virtual              computational approaches to estimate solubility and permeability in drug discov-
  screening protocols considering hit list complementarity and enrichment factors.          ery and development settings. Adv Drug Deliv Rev 46:3–26.
  ChemMedChem 5:148–158.                                                                  Liu M and Wang SM (1999) MCDOCK: a Monte Carlo simulation approach to the
Kubinyi H (1997) QSAR and 3D QSAR in drug design. 1. methodology. Drug Discov               molecular docking problem. J Comput Aided Mol Des 13:435–451.
  Today 2:457–467.                                                                        Livingstone D (2008) Artificial Neural Networks: Methods and Applications, Humana
Kubinyi H (1998) 3D QSAR in Drug Design, Kluwer Academic, Dordrecht.                        Press, Totowa, NJ.
Kukic P and Nielsen JE (2010) Electrostatics in proteins and protein-ligand com-         Liwo A, Czaplewski C, Ołdziej S, and Scheraga HA (2008) Computational techniques
  plexes. Future Med Chem 2:647–666.                                                        for efficient conformational sampling of proteins. Curr Opin Struct Biol 18:
Kulkarni A, Han Y, and Hopfinger AJ (2002) Predicting Caco-2 cell permeation                134–139.
  coefficients of organic molecules using membrane-interaction QSAR analysis. J           Lombardo F, Obach RS, Shalaeva MY, and Gao F (2004) Prediction of human volume
  Chem Inf Comput Sci 42:331–342.                                                           of distribution values for neutral and basic drugs. 2. Extended data set and leave-
Kuntz ID, Blaney JM, Oatley SJ, Langridge R, and Ferrin TE (1982) A geometric               class-out statistics. J Med Chem 47:1242–1250.
  approach to macromolecule-ligand interactions. J Mol Biol 161:269–288.                  Lounkine E, Keiser MJ, Whitebread S, Mikhailov D, Hamon J, Jenkins JL, Lavan P,
Kurogi Y and Güner OF (2001) Pharmacophore modeling and three-dimensional                   Weber E, Doak AK, and Côté S, et al. (2012) Large-scale prediction and testing of
  database searching for drug design using catalyst. Curr Med Chem 8:1035–1055.             drug activity on side-effect targets. Nature 486:361–367.
Kurup A (2003) C-QSAR: a database of 18,000 QSARs and associated biological and           Lu IL, Huang CF, Peng YH, Lin YT, Hsieh HP, Chen CT, Lien TW, Lee HJ,
  physical data. J Comput Aided Mol Des 17:187–196.                                         Mahindroo N, and Prakash E, et al. (2006) Structure-based drug design of a novel
Ladbury JE (1996) Just add water! The effect of water on the specificity of protein-        family of PPARgamma partial agonists: virtual screening, X-ray crystallography,
  ligand binding sites and its potential application to drug design. Chem Biol 3:           and in vitro/in vivo biological activities. J Med Chem 49:2703–2712.
  973–980.                                                                                Luksch T, Chan NS, Brass S, Sotriffer CA, Klebe G, and Diederich WE (2008)
Läer S, Elshoff JP, Meibohm B, Weil J, Mir TS, Zhang W, and Hulpke-Wette M                  Computer-aided design and synthesis of nonpeptidic plasmepsin II and IV inhib-
  (2005) Development of a safe and effective pediatric dosing regimen for sotalol           itors. ChemMedChem 3:1323–1336.
  based on population pharmacokinetics and pharmacodynamics in children with              Lundstrom K (2011) Genomics and drug discovery. Future Med Chem 3:1855–1858.
  supraventricular tachycardia. J Am Coll Cardiol 46:1322–1330.                           Lv J, Wang Y, Zhu L, and Ma Y (2012) Particle-swarm structure prediction on
Lafleur K, Huang DZ, Zhou T, Caflisch A, and Nevado C (2009) Structure-based                clusters. J Chem Phys 137:084104.
  optimization of potent and selective inhibitors of the tyrosine kinase erythropoietin   Majeux N, Scarsi M, and Caflisch A (2001) Efficient electrostatic solvation model for
  producing human hepatocellular carcinoma receptor B4 (EphB4). J Med Chem 52:              protein-fragment docking. Proteins 42:256–268.
  6433–6446.                                                                              Malamas MS, Barnes K, Hui Y, Johnson M, Lovering F, Condon J, Fobare W, Sol-
Lajiness MS, Vieth M, and Erickson J (2004) Molecular properties that influence oral        vibile W, Turner J, and Hu Y, et al. (2010) Novel pyrrolyl 2-aminopyridines as
  drug-like behavior. Curr Opin Drug Discov Devel 7:470–477.                                potent and selective human beta-secretase (BACE1) inhibitors. Bioorg Med Chem
Landon MR, Amaro RE, Baron R, Ngan CH, Ozonoff D, McCammon JA, and Vajda S                  Lett 20:2068–2073.
  (2008) Novel druggable hot spots in avian influenza neuraminidase H5N1 revealed         Malamas MS, Erdei J, Gunawan I, Barnes K, Johnson M, Hui Y, Turner J, Hu Y,
  by computational solvent mapping of a reduced and representative receptor en-             Wagner E, and Fan K, et al. (2009) Aminoimidazoles as potent and selective hu-
  semble. Chem Biol Drug Des 71:106–116.                                                    man beta-secretase (BACE1) inhibitors. J Med Chem 52:6314–6323.
Lanier MC, Feher M, Ashweek NJ, Loweth CJ, Rueter JK, Slee DH, Williams JP,               Mandal S, Moudgil M, and Mandal SK (2009) Rational drug design. Eur J Pharmacol
  Zhu YF, Sullivan SK, and Brown MS (2007) Selection, synthesis, and structure-             625:90–100.
  activity relationship of tetrahydropyrido[4,3-d]pyrimidine-2,4-diones as human          Mandell DJ, Coutsias EA, and Kortemme T (2009) Sub-angstrom accuracy in protein
  GnRH receptor antagonists. Bioorg Med Chem 15:5590–5603.                                  loop reconstruction by robotics-inspired conformational sampling. Nat Methods 6:
Laskowski RA (1995) SURFNET: a program for visualizing molecular surfaces,                  551–552.
  cavities, and intermolecular interactions. J Mol Graph 13:323–330, 307–308.             Mangoni M, Roccatano D, and Di Nola A (1999) Docking of flexible ligands to flexible
Laurie ATR and Jackson RM (2005) Q-SiteFinder: an energy-based method for the               receptors in solution by molecular dynamics simulation. Proteins 35:153–162.
  prediction of protein-ligand binding sites. Bioinformatics 21:1908–1916.                Mao KZ (2004) Orthogonal forward selection and backward elimination algorithms
Laurie ATR and Jackson RM (2006) Methods for the prediction of protein-ligand               for feature subset selection. IEEE Trans Syst Man Cybern B Cybern 34:629–634.
  binding sites for structure-based drug design and virtual ligand screening. Curr        March J (1977) Advanced Organic Chemistry: Reactions, Mechanisms, and Structure,
  Protein Pept Sci 7:395–406.                                                               McGraw-Hill, New York.
392                                                                                Sliwoski et al.

Marrero-Ponce Y, Santiago OM, López YM, Barigye SJ, and Torrens F (2012)                  Obrezanova O, Gola JM, Champness EJ, and Segall MD (2008) Automatic QSAR
  Derivatives in discrete mathematics: a novel graph-theoretical invariant for gen-         modeling of ADME properties: blood-brain barrier penetration and aqueous solu-
  erating new 2/3D molecular descriptors. I. Theory and QSPR application. J Comput          bility. J Comput Aided Mol Des 22:431–440.
  Aided Mol Des 26:1229–1246.                                                             Obrezanova O and Segall MD (2010) Gaussian processes for classification: QSAR
Marshall GR, Barry CD, Bosshard H, Dammkoehler R, and Dunn D (1979) Confor-                 modeling of ADMET and target activity. J Chem Inf Model 50:1053–1061.
  mational parameter in drug design - active analog approach. in Computer Assisted        Ogasawara M, Kim SC, Adamik R, Togawa A, Ferrans VJ, Takeda K, Kirby M, Moss
  Drug Design. pp. 205–226, ACS Publications, Washington DC.                                J, and Vaughan M (2000) Similarities in function and gene structure of cytohesin-4
Martí-Renom MA, Stuart AC, Fiser A, Sánchez R, Melo F, and Sali A (2000) Com-               and cytohesin-1, guanine nucleotide-exchange proteins for ADP-ribosylation fac-
  parative protein structure modeling of genes and genomes. Annu Rev Biophys                tors. J Biol Chem 275:3221–3230.
  Biomol Struct 29:291–325.                                                               Okamoto M, Takayama K, Shimizu T, Ishida K, Takahashi O, and Furuya T (2009)
Martin YC, Bures MG, Danaher EA, DeLazzer J, Lico I, and Pavlik PA (1993) A fast            Identification of death-associated protein kinases inhibitors using structure-based
  new approach to pharmacophore mapping and its application to dopaminergic and             virtual screening. J Med Chem 52:7323–7327.
  benzodiazepine agonists. J Comput Aided Mol Des 7:83–102.                               Olah M, Mracec M, Ostopouici L, Rad R, Bora A, Hadaruga N, Olah I, Banda M,
McGregor MJ and Pallai PV (1997) Clustering of large databases of compounds:                Simon Z, and Mracec M, et al. (2005) WOMBAT: World of Molecular Bioactivity,
  Using the MDL ’’keys’’ as structural descriptors. J Chem Inf Comput Sci 37:               in Chemoinformatics in Drug Discovery, pp 221–239, Wiley-VCH Verlag GmbH,
  443–448.                                                                                  Weinheim, Germany.
McMartin C and Bohacek RS (1997) QXP: powerful, rapid computer algorithms for             Olsen CM, Childs DS, Stanwood GD, and Winder DG (2010) Operant sensation seeking
  structure-based drug design. J Comput Aided Mol Des 11:333–344.                           requires metabotropic glutamate receptor 5 (mGluR5). PLoS ONE 5:e15085.
Meiler J and Baker D (2006) ROSETTALIGAND: protein-small molecule docking                 Orry AJW, Abagyan RA, and Cavasotto CN (2006) Structure-based development of
  with full side-chain flexibility. Proteins 65:538–548.                                    target-specific compound libraries. Drug Discov Today 11:261–266.
Melo F and Sali A (2007) Fold assessment for comparative protein structure mod-           Ortholand JY and Ganesan A (2004) Natural products and combinatorial chemistry:
  eling. Protein Sci 16:2412–2426.                                                          back to the future. Curr Opin Chem Biol 8:271–280.
Meng EC, Kuntz ID, Abraham DJ, and Kellogg GE (1994) Evaluating docked com-               Ortiz de Montellano PR (2005) Cytochrome P450: Structure, Mechanism, and Bio-
  plexes with the HINT exponential function and empirical atomic hydrophobicities.          chemistry. Springer Publishing, New York.
  J Comput Aided Mol Des 8:299–306.                                                       Osborne CK and Schiff R (2005) Estrogen-receptor biology: continuing progress and
Miller KJ and Savchik J (1979) A new empirical method to calculate average mo-              therapeutic implications. J Clin Oncol 23:1616–1622.
  lecular polarizabilities. J Am Chem Soc 101:7206–7213.                                  Page CS and Bates PA (2006) Can MM-PBSA calculations predict the specificities of
Miller MD, Kearsley SK, Underwood DJ, and Sheridan RP (1994) FLOG: a system to              protein kinase inhibitors? J Comput Chem 27:1990–2007.
  select ‘quasi-flexible’ ligands complementary to a receptor of known three-             Palmisano L (2007) Role of integrase inhibitors in the treatment of HIV disease.
  dimensional structure. J Comput Aided Mol Des 8:153–174.                                  Expert Rev Anti Infect Ther 5:67–75.
Milne GWA, Nicklaus MC, Driscoll JS, Wang S, and Zaharevitz D (1994) National             Pan D, Tseng Y, and Hopfinger AJ (2003) Quantitative structure-based design: for-
  Cancer Institute Drug Information System 3D database. J Chem Inf Comput Sci               malism and application of receptor-dependent RD-4D-QSAR analysis to a set of
  34:1219–1224.                                                                             glucose analogue inhibitors of glycogen phosphorylase. J Chem Inf Comput Sci 43:
Misura KMS and Baker D (2005) Progress and challenges in high-resolution re-                1591–1607.
  finement of protein structure models. Proteins 59:15–29.                                Park H, Bahn YJ, and Ryu SE (2009) Structure-based de novo design and bio-
Misura KMS, Chivian D, Rohl CA, Kim DE, and Baker D (2006) Physically realistic             chemical evaluation of novel Cdc25 phosphatase inhibitors. Bioorg Med Chem Lett
  homology models built with ROSETTA can be more accurate than their templates.             19:4330–4334.
  Proc Natl Acad Sci USA 103:5361–5366.                                                   Park H, Hwang KY, Kim YH, Oh KH, Lee JY, and Kim K (2008) Discovery and
Mitchell JBO, Laskowski RA, Alex A, Forster MJ, and Thornton JM (1999) BLEEP -              biological evaluation of novel alpha-glucosidase inhibitors with in vivo antidiabetic
  Potential of mean force describing protein-ligand interactions: II. Calculation of        effect. Bioorg Med Chem Lett 18:3711–3715.
  binding energies and comparison with experimental data. J Comput Chem 20:               Park JY and Harris D (2003) Construction and assessment of models of CYP2E1:
  1177–1185.                                                                                predictions of metabolism from docking, molecular dynamics, and density func-
Mitchell TM (1997) Machine Learning, McGraw-Hill, New York.                                 tional theoretical calculations. J Med Chem 46:1645–1660.
Mitcheson JS and Perry MD (2003) Molecular determinants of high-affinity drug             Pastor M (2006) Alignment-independent descriptors from molecular interaction
  binding to HERG channels. Curr Opin Drug Discov Devel 6:667–674.                          fields, in Molecular Interaction Fields, pp 117–143, Wiley-VCH Verlag GmbH,
Moreau G and Broto P (1980) The auto-correlation of a topological-structure - a new Mo-     Weinheim, Germany.
  lecular Descriptor. Nouveau Journal De Chimie-New Journal of Chemistry 4:359–360.       Pastor M, Cruciani G, McLay I, Pickett S, and Clementi S (2000) GRid-INdependent
Morris GM, Goodsell DS, Halliday RS, Huey R, Hart WE, Belew RK, and Olsen                   descriptors (GRIND): a novel class of alignment-independent three-dimensional
  AJ (1998) Automated docking using a Lamarckian genetic algorithm and an em-               molecular descriptors. J Med Chem 43:3233–3243.
  pirical binding free energy function. J Comp Chem 19: 1639–1662.                        Patel Y, Gillet VJ, Bravi G, and Leach AR (2002) A comparison of the pharmacophore
Muegge I and Martin YC (1999) A general and fast scoring function for protein-ligand        identification programs: Catalyst, DISCO and GASP. J Comput Aided Mol Des 16:
  interactions: a simplified potential approach. J Med Chem 42:791–804.                     653–681.
Mueller R, Dawson ES, Meiler J, Rodriguez AL, Chauder BA, Bates BS, Felts AS,             Pearlman RS and Smith KM (1999) Metric validation and the receptor-relevant
  Lamb JP, Menon UN, and Jadhav SB, et al. (2012) Discovery of 2-(2-benzoxazoyl             subspace concept. J Chem Inf Comput Sci 39:28–35.
  amino)-4-aryl-5-cyanopyrimidine as negative allosteric modulators (NAMs) of             Perez-Reyes E (2003) Molecular physiology of low-voltage-activated t-type calcium
  metabotropic glutamate receptor 5 (mGlu₅): from an artificial neural network vir-         channels. Physiol Rev 83:117–161.
  tual screen to an in vivo tool compound. ChemMedChem 7:406–414.                         Perez OD, Mitchell D, Jager GC, South S, Murriel C, McBride J, Herzenberg LA,
Mueller R, Rodriguez AL, Dawson ES, Butkiewicz M, Nguyen TT, Oleszkiewicz S,                Kinoshita S, and Nolan GP (2003) Leukocyte functional antigen 1 lowers T cell
  Bleckmann A, Weaver CD, Lindsley CW, and Conn PJ, et al. (2010) Identification            activation thresholds and signaling through cytohesin-1 and Jun-activating bind-
  of metabotropic glutamate receptor subtype 5 potentiators using virtual high-             ing protein 1. Nat Immunol 4:1083–1092.
  throughput screening. ACS Chem Neurosci 1:288–305.                                      Pieper U, Eswar N, Webb BM, Eramian D, Kelly L, Barkan DT, Carter H, Mankoo P,
Mugnaini C, Rajamaki S, Tintori C, Corelli F, Massa S, Witvrouw M, Debyser Z,               Karchin R, and Marti-Renom MA, et al. (2009) MODBASE, a database of anno-
  Veljkovic V, and Botta M (2007) Toward novel HIV-1 integrase binding inhibitors:          tated comparative protein structure models and associated resources. Nucleic
  molecular modeling, synthesis, and biological studies. Bioorg Med Chem Lett 17:           Acids Res 37 (Database issue):D347–D354.
  5370–5373.                                                                              Pierce AC, Jacobs M, and Stuver-Moody C (2008) Docking study yields four novel
Mulliken RS (1934) A new electroaffinity scale; together with data on valence states        inhibitors of the protooncogene Pim-1 kinase. J Med Chem 51:1972–1975.
  and on valence ionization potentials and electron affinities. J Chem Phys 2:            Pimentel GC and McClellan AL (1960) The Hydrogen Bond, W.H. Freeman, San
  782–793.                                                                                  Francisco, CA.
Nicolotti O, Miscioscia TF, Carotti A, Leonetti F, and Carotti A (2008) An integrated     Pintore M, van de Waterbeemd H, Piclin N, and Chrétien JR (2003) Prediction of oral
  approach to ligand- and structure-based drug design: development and application          bioavailability by adaptive fuzzy partitioning. Eur J Med Chem 38:427–431.
  to a series of serine protease inhibitors. J Chem Inf Model 48:1211–1226.               Platt JC (1999) Fast training of support vector machines using sequential minimal op-
Nisius B and Göller AH (2009) Similarity-based classifier using topomers to provide         timization, in Advances in Kernel Methods, pp 185–208, MIT Press, Cambridge, MA.
  a knowledge base for hERG channel inhibition. J Chem Inf Model 49:247–256.              Plewczynski D, Łazniewski M, von Grotthuss M, Rychlewski L, and Ginalski K (2011)
Noeske T, Jirgensons A, Starchenkovs I, Renner S, Jaunzeme I, Trifanova D,                  VoteDock: consensus docking method for prediction of protein-ligand interactions.
  Hechenberger M, Bauer T, Kauss V, and Parsons CG, et al. (2007) Virtual                   J Comput Chem 32:568–581.
  screening for selective allosteric mGluR1 antagonists and structure-activity re-        Poirier D (2009) Advances in development of inhibitors of 17beta hydroxysteroid
  lationship investigations for coumarine derivatives. ChemMedChem 2:1763–1773.             dehydrogenases. Anticancer Agents Med Chem 9:642–660.
Noha SM, Atanasov AG, Schuster D, Markt P, Fakhrudin N, Heiss EH, Schrammel               Polak S, Wisniowska B, and Brandys J (2009) Collation, assessment and analysis of
  O, Rollinger JM, Stuppner H, and Dirsch VM, et al. (2011) Discovery of a novel            literature in vitro data on hERG receptor blocking potency for subsequent mod-
  IKK-b inhibitor by ligand-based virtual screening techniques. Bioorg Med Chem             eling of drugs’ cardiotoxic properties. J Appl Toxicol 29:183–206.
  Lett 21:577–583.                                                                        Poptodorov K, Luu T, and Hoffmann R (2006) Pharmacophore model generation
Norinder U and Haeberlein M (2002) Computational approaches to the prediction of            software tools, in Pharmacophores and Pharmacophore Searches, pp 15–47, Wiley-
  the blood-brain distribution. Adv Drug Deliv Rev 54:291–313.                              VCH Verlag GmbH & Co, Weinheim, Germany.
Nowak P, Cole DC, Aulabaugh A, Bard J, Chopra R, Cowling R, Fan KY, Hu B,                 Porter CT, Bartlett GJ, and Thornton JM (2004) The Catalytic Site Atlas: a resource
  Jacobsen S, and Jani M, et al. (2010) Discovery and initial optimization of 5,59-         of catalytic sites and residues identified in enzymes using structural data. Nucleic
  disubstituted aminohydantoins as potent beta-secretase (BACE1) inhibitors. Bio-           Acids Res 32 (Database issue):D129–D133.
  org Med Chem Lett 20:632–635.                                                           Prodromou C and Pearl LH (2003) Structure and functional relationships of Hsp90.
O’Boyle NM, Liebeschuetz JW, and Cole JC (2009) Testing assumptions and hy-                 Curr Cancer Drug Targets 3:301–323.
  potheses for rescoring success in protein-ligand docking. J Chem Inf Model 49:          Quinlan JR (1993) C4.5: Programs for Machine Learning, Morgan Kaufmann Pub-
  1871–1878.                                                                                lishers, San Mateo, CA.
                                                          Computational Methods in Drug Discovery                                                                        393
Rabiller M, Getlik M, Klüter S, Richters A, Tückmantel S, Simard JR, and Rauh D         Sawyer JS, Anderson BD, Beight DW, Campbell RM, Jones ML, Herron DK, Lampe
  (2010) Proteus in the world of proteins: conformational changes in protein kinases.     JW, McCowan JR, McMillen WT, and Mort N, et al. (2003) Synthesis and activity of
  Arch Pharm (Weinheim) 343:193–206.                                                      new aryl- and heteroaryl-substituted pyrazole inhibitors of the transforming
Rai BK and Fiser A (2006) Multiple mapping method: a novel approach to the                growth factor-beta type I receptor kinase domain. J Med Chem 46:3953–3956.
  sequence-to-structure alignment problem in comparative protein structure mod-         Sayle RA and Milner-White EJ (1995) RASMOL: biomolecular graphics for all.
  eling. Proteins 63:644–661.                                                             Trends Biochem Sci 20:374.
Rajman I (2008) PK/PD modelling and simulations: utility in drug development.           Schames JR, Henchman RH, Siegel JS, Sotriffer CA, Ni H, and McCammon JA (2004)
  Drug Discov Today 13:341–346.                                                           Discovery of a novel binding trench in HIV integrase. J Med Chem 47:1879–1881.
Randic M (1995) Molecular shape profiles. J Chem Inf Comput Sci 35:373–382.             Schlitter J, Engels M, and Krüger P (1994) Targeted molecular dynamics: a new
Randic M and Basak SC (2001) Characterization of DNA primary sequences based on          approach for searching pathways of conformational transitions. J Mol Graph 12:
  the average distances between bases. J Chem Inf Comput Sci 41:561–568.                  84–89.
Rarey M, Kramer B, Lengauer T, and Klebe G (1996) A fast flexible docking method        Schnecke V and Boström J (2006) Computational chemistry-driven decision making
  using an incremental construction algorithm. J Mol Biol 261:470–489.                    in lead generation. Drug Discov Today 11:43–50.
Rasmussen CE and Williams CKI (2006) Gaussian Processes for Machine Learning,           Schneider G, Hartenfeller M, Reutlinger M, Tanrikulu Y, Proschak E, and Schneider
  MIT Press, Cambridge, MA.                                                               P (2009) Voyages to the (un)known: adaptive design of bioactive compounds.
Raval A, Piana S, Eastwood MP, Dror RO, and Shaw DE (2012) Refinement of protein          Trends Biotechnol 27:18–26.
  structure homology models via long, all-atom molecular dynamics simulations.          Schneider G, Neidhart W, Giller T, and Schmid G (1999) “Scaffold-hopping” by to-
  Proteins-Structure Function and Genetics 80:2071–2079.                                  pological pharmacophore search: a contribution to virtual screening. Angew Chem
Ravindranathan KP, Mandiyan V, Ekkati AR, Bae JH, Schlessinger J, and Jorgensen           Int Ed Engl 38:2894–2896.
  WL (2010) Discovery of novel fibroblast growth factor receptor 1 kinase inhibitors    Schuffenhauer A, Zimmermann J, Stoop R, van der Vyver JJ, Lecchini S, and Jacoby
  by structure-based virtual screening. J Med Chem 53:1662–1672.                          E (2002) An ontology for pharmaceutical ligands and its application for in silico
RCSB (2013) RCSB protein data bank. Available from http://www.rcsb.org/pdb/home/          screening and library design. J Chem Inf Comput Sci 42:947–955.
  home.do.                                                                              Schuster D, Kowalik D, Kirchmair J, Laggner C, Markt P, Aebischer-Gumy C, Ströhle
Recanatini M, Poluzzi E, Masetti M, Cavalli A, and De Ponti F (2005) QT pro-              F, Möller G, Wolber G, and Wilckens T, et al. (2011) Identification of chemically
  longation through hERG K(+) channel blockade: current knowledge and strategies          diverse, novel inhibitors of 17b-hydroxysteroid dehydrogenase type 3 and 5 by
  for the early prediction during drug development. Med Res Rev 25:133–166.               pharmacophore-based virtual screening. J Steroid Biochem Mol Biol 125:148–161.
Reid JM, Walden CA, Qin R, Ziegler KL, Haslam JL, Rajewski RA, Warndahl R,              Schuster D, Nashev LG, Kirchmair J, Laggner C, Wolber G, Langer T, and Odermatt
  Fitting CL, Boring D, and Szabo E, et al.; Cancer Prevention Network (2011) Phase       A (2008) Discovery of nonsteroidal 17beta-hydroxysteroid dehydrogenase 1 inhib-
  0 clinical chemoprevention trial of the Akt inhibitor SR13668. Cancer Prev Res          itors by pharmacophore-based screening of virtual compound libraries. J Med
  (Phila) 4:347–353.                                                                      Chem 51:4188–4199.
Rekker RF and Mannhold R (1992) Calculation of Drug Lipophilicity: The Hydro-           Schuur JH, Selzer P, and Gasteiger J (1996) The coding of the three-dimensional
  phobic Fragmental Constant Approach, VCH, Weinheim, New York.                           structure of molecules by molecular transforms and its application to structure-
Revankar CM, Cimino DF, Sklar LA, Arterburn JB, and Prossnitz ER (2005) A                 spectra correlations and studies of biological activity. J Chem Inf Comput Sci 36:
  transmembrane intracellular estrogen receptor mediates rapid cell signaling.            334–344.
  Science 307:1625–1630.                                                                Segers K, Sperandio O, Sack M, Fischer R, Miteva MA, Rosing J, Nicolaes GA,
Reynolds CA, Wade RC, and Goodford PJ (1989) Identifying targets for bioreductive         and Villoutreix BO (2007) Design of protein membrane interaction inhibitors by
  agents: using GRID to predict selective binding regions of proteins. J Mol Graph 7:     virtual ligand screening, proof of concept with the C2 domain of factor V. Proc Natl
  103–108, 100.                                                                           Acad Sci USA 104:12697–12702.
Ripphausen P, Nisius B, Peltason L, and Bajorath J (2010) Quo vadis, virtual            Serrano ML, Pérez HA, and Medina JD (2006) Structure of C-terminal fragment
  screening? A comprehensive survey of prospective applications. J Med Chem 53:           of merozoite surface protein-1 from Plasmodium vivax determined by homol-
  8461–8467.                                                                              ogy modeling and molecular dynamics refinement. Bioorg Med Chem 14:
Roberto Todeschini VC (2010) Molecular Descriptors for ChemoinformaticsWiley-             8359–8365.
  VCH Verlag GmbH & Co, Weinheim, Germany.                                              Shacham S, Marantz Y, Bar-Haim S, Kalid O, Warshaviak D, Avisar N, Inbal B,
Roche O and Rodríguez Sarmiento RM (2007) A new class of histamine H3 receptor            Heifetz A, Fichman M, and Topf M, et al. (2004) PREDICT modeling and in-silico
  antagonists derived from ligand based design. Bioorg Med Chem Lett 17:                  screening for G-protein coupled receptors. Proteins 57:51–86.
  3670–3675.                                                                            Shah F, Wu YS, and Gut J,Pedduri Y and Legac J,Rosenthal PJ and Avery MA (2011)
Rodriguez AL, Grier MD, Jones CK, Herman EJ, Kane AS, Smith RL, Williams R,               Design, synthesis and biological evaluation of novel benzothiazole and triazole
  Zhou Y, Marlo JE, and Days EL, et al. (2010) Discovery of novel allosteric modu-        analogs as falcipain inhibitors. Medchemcomm 2:1201–1207.
  lators of metabotropic glutamate receptor subtype 5 reveals chemical and func-        Shaik S, de Visser SP, Ogliaro F, Schwarz H, and Schröder D (2002) Two-state
  tional diversity and in vivo activity in rat behavioral models of anxiolytic and        reactivity mechanisms of hydroxylation and epoxidation by cytochrome P-450
  antipsychotic activity. Mol Pharmacol 78:1105–1123.                                     revealed by theory. Curr Opin Chem Biol 6:556–567.
Rogers D and Hahn M (2010) Extended-connectivity fingerprints. J Chem Inf Model         Shan YB, Kim ET, Eastwood MP, Dror RO, Seeliger MA, and Shaw DE (2011) How
  50:742–754.                                                                             does a drug molecule find its target binding site? J Am Chem Soc 133:9181–9183.
Rogers D and Hopfinger AJ (1994) Application of genetic function approximation to       Shaw DE, Deneroff MM, Dror RO, Kuskin JS, Larson RH, Salmon JK, Young C,
  quantitative structure-activity-relationships and quantitative structure-property       Batson B, Bowers KJ, and Chao JC, et al. (2008) Anton, a special-purpose machine
  relationships. J Chem Inf Comput Sci 34:854–866.                                        for molecular dynamics simulation. Commun ACM 51:91–97.
Rohl CA, Strauss CEM, Misura KM, and Baker D (2004) Protein structure prediction        Shekhar C (2008) In silico pharmacology: computer-aided methods could transform
  using Rosetta. Methods Enzymol 383 (Pt D):66–93.                                        drug development. Chem Biol 15:413–414.
Rolland C, Gozalbes R, Nicolaï E, Paugam MF, Coussy L, Barbosa F, Horvath D,            Shimada J, Ishchenko AV, and Shakhnovich EI (2000) Analysis of knowledge-based
  and Revah F (2005) G-protein-coupled receptor affinity prediction based on the use      protein-ligand potentials using a self-consistent method. Protein Sci 9:765–775.
  of a profiling dataset: QSAR design, synthesis, and experimental validation. J Med    Shoichet BK, Leach AR, and Kuntz ID (1999) Ligand solvation in molecular docking.
  Chem 48:6563–6574.                                                                      Proteins 34:4–16.
RosettaCommons (2013) Rosetta–The premier software suite for macromolecular             Shuker SB, Hajduk PJ, Meadows RP, and Fesik SW (1996) Discovering high-affinity
  modeling. Available from http://www.rosettacommons.org/.                                ligands for proteins: SAR by NMR. Science 274:1531–1534.
Roughley S, Wright L, Brough P, Massey A, and Hubbard RE (2012) Hsp90 inhibitors        Simmons KJ, Chopra I, and Fishwick CW (2010) Structure-based discovery of anti-
  and drugs from fragment and virtual screening. Top Curr Chem 317:61–82.                 bacterial drugs. Nat Rev Microbiol 8:501–510.
Ruiz FM, Gil-Redondo R, Morreale A, Ortiz AR, Fábrega C, and Bravo J (2008)             Singh J, Chuaqui CE, Boriack-Sjodin PA, Lee WC, Pontz T, Corbley MJ, Cheung HK,
  Structure-based discovery of novel non-nucleosidic DNA alkyltransferase inhibitors:     Arduini RM, Mead JN, and Newman MN, et al. (2003a) Successful shape-based
  virtual screening and in vitro and in vivo activities. J Chem Inf Model 48:844–854.     virtual screening: the discovery of a potent inhibitor of the type I TGFbeta receptor
Rush TS 3rd, Grant JA, Mosyak L, and Nicholls A (2005) A shape-based 3-D scaffold         kinase (TbetaRI). Bioorg Med Chem Lett 13:4355–4359.
  hopping method and its application to a bacterial protein-protein interaction. J      Singh SB, Shen LQ, Walker MJ, and Sheridan RP (2003b) A model for predicting
  Med Chem 48:1489–1495.                                                                  likely sites of CYP3A4-mediated metabolism on drug-like molecules. J Med Chem
Rydberg P, Gloriam DE, Zaretzki J, Breneman C, and Olsen L (2010) SMARTCyp:               46:1330–1336.
  a 2D method for prediction of cytochrome P450-mediated drug metabolism. Acs           Sinko W, Lindert S, and McCammon JA (2013) Accounting for receptor flexibility and
  Medicinal Chemistry Letters 1:96–100.                                                   enhanced sampling methods in computer-aided drug design. Chem Biol Drug Des
Rydberg P, Vasanthanathan P, Oostenbrink C, and Olsen L (2009) Fast prediction of         81:41–49.
  cytochrome P450 mediated drug metabolism. ChemMedChem 4:2070–2079.                    Slater JC (1930) Atomic shielding constants. Physiol Rev 36:57–64.
Sael L and Kihara D (2012) Detecting local ligand-binding site similarity in non-       Smellie A, Teig SL, and Towbin P (1995) Poling - promoting conformational variation.
  homologous proteins by surface patch comparison. Proteins 80:1177–1195.                 J Comput Chem 16:171–187.
Sánchez-Ferrer A, Rodríguez-López JN, García-Cánovas F, and García-Carmona F            Smithson DC, Lee J, Shelat AA, Phillips MA, and Guy RK (2010) Discovery of potent
  (1995) Tyrosinase: a comprehensive review of its mechanism. Biochim Biophys             and selective inhibitors of Trypanosoma brucei ornithine decarboxylase. J Biol
  Acta 1247:1–11.                                                                         Chem 285:16771–16781.
Sanderson RT (1951) An interpretation of bond lengths and a classification of bonds.    Söding J and Remmert M (2011) Protein sequence comparison and fold recognition:
  Science 114:670–672.                                                                    progress and good-practice benchmarking. Curr Opin Struct Biol 21:404–411.
Sanderson RT (1960) Chemical Periodicity, Reinhold Pub. Corp., New York.                Solit DB and Rosen N (2006) Hsp90: a novel target for cancer therapy. Curr Top Med
Sanguinetti MC and Tristani-Firouzi M (2006) hERG potassium channels and car-             Chem 6:1205–1214.
  diac arrhythmia. Nature 440:463–469.                                                  Song CM, Lim SJ, and Tong JC (2009) Recent advances in computer-aided drug
Sato M, Motomura T, Aramaki H, Matsuda T, Yamashita M, Ito Y, Kawakami H,                 design. Brief Bioinform 10:579–591.
  Matsuzaki Y, Watanabe W, and Yamataka K, et al. (2006) Novel HIV-1 integrase          Song MH and Clark M (2006) Development and evaluation of an in silico model for
  inhibitors derived from quinolone antibiotics. J Med Chem 49:1506–1508.                 hERG binding. J Chem Inf Model 46:392–400.
394                                                                               Sliwoski et al.

Sousa SF, Fernandes PA, and Ramos MJ (2006) Protein-ligand docking: current              Vangunsteren WF and Berendsen HJC (1990) Computer-simulation of molecular-
  status and future challenges. Proteins 65:15–26.                                         dynamics - methodology, applications, and perspectives in chemistry. Angew Chem
Southan C (2013) InChI in the wild: an assessment of InChIKey searching in Google.         Int Ed Engl 29:992–1023.
  J Cheminform 5:10.                                                                     Vapnik VN (1999) An overview of statistical learning theory. IEEE Trans Neural
Spooren W, Ballard T, Gasparini F, Amalric M, Mutel V, and Schreiber R (2003)              Netw 10:988–999.
  Insight into the function of Group I and Group II metabotropic glutamate (mGlu)        Vapnik VN (2006) Estimation of Dependences Based on Empirical Data; Empirical
  receptors: behavioural characterization and implications for the treatment of CNS        Inference Science: Afterword of 2006, Springer, New York.
  disorders. Behav Pharmacol 14:257–277.                                                 Vapnik V and Lerner A (1963) Pattern recognition using generalized portrait
Stahl M, Todorov NP, James T, Mauser H, Boehm HJ, and Dean PM (2002) A vali-               method. Autom Remote Control 24:774–780.
  dation study on the practical use of automated de novo design. J Comput Aided Mol      Veber DF, Johnson SR, Cheng HY, Smith BR, Ward KW, and Kopple KD (2002)
  Des 16:459–478.                                                                          Molecular properties that influence the oral bioavailability of drug candidates. J
Stumpfe D, Bill A, Novak N, Loch G, Blockus H, Geppert H, Becker T, Schmitz A,             Med Chem 45:2615–2623.
  Hoch M, and Kolanus W, et al. (2010) Targeting multifunctional proteins by virtual     Vedani A and Dobler M (2002) 5D-QSAR: the key for simulating induced fit? J Med
  screening: structurally diverse cytohesin inhibitors with differentiated biological      Chem 45:2139–2149.
  functions. ACS Chem Biol 5:839–849.                                                    Vedani A, Dobler M, Spreafico M, Peristera O, and Smiesko M (2007) VirtualToxLab -
Stumpfe D, Ripphausen P, and Bajorath J (2012) Virtual compound screening in drug          in silico prediction of the toxic potential of drugs and environmental chemicals:
  discovery. Future Med Chem 4:593–602.                                                    evaluation status and internet access protocol. ALTEX 24:153–161.
Sugita Y and Okamoto Y (1999) Replica-exchange molecular dynamics method for             Velec HFG, Gohlke H, and Klebe G (2005) DrugScore(CSD)-knowledge-based scoring
  protein folding. Chem Phys Lett 314:141–151.                                             function derived from small molecule crystal data with superior recognition rate of
Summa V, Petrocchi A, Bonelli F, Crescenzi B, Donghi M, Ferrara M, Fiore F,                near-native ligand poses and better affinity prediction. J Med Chem 48:6296–6303.
  Gardelli C, Gonzalez Paz O, and Hazuda DJ, et al. (2008) Discovery of raltegravir,     Vijayakrishnan R (2009) Structure-based drug design and modern medicine. J
  a potent, selective orally bioavailable HIV-integrase inhibitor for the treatment of     Postgrad Med 55:301–304.
  HIV-AIDS infection. J Med Chem 51:5843–5855.                                           Vilar S, Ferino G, Phatak SS, Berk B, Cavasotto CN, and Costanzi S (2011)
Sun HM (2006) An accurate and interpretable bayesian classification model for              Docking-based virtual screening for ligands of G protein-coupled receptors: not
  prediction of HERG liability. ChemMedChem 1:315–322.                                     only crystal structures but also in silico models. J Mol Graph Model 29:
Sun H and Scott DO (2010) Structure-based drug metabolism predictions for drug             614–623.
  design. Chem Biol Drug Des 75:3–17.                                                    Vinkers HM, de Jonge MR, Daeyaert FF, Heeres J, Koymans LM, van Lenthe JH,
Sun H, Sharma R, Bauman J, Walker DP, Aspnes GE, Zawistoski MP, and Kalgutkar              Lewi PJ, Timmerman H, Van Aken K, and Janssen PA (2003) SYNOPSIS: SYN-
  AS (2009) Differences in CYP3A4 catalyzed bioactivation of 5-aminooxindole and 5-        thesize and OPtimize System in Silico. J Med Chem 46:2765–2773.
  aminobenzsultam scaffolds in proline-rich tyrosine kinase 2 (PYK2) inhibitors:         Vinogradov SN and Linnell RH (1971) Hydrogen Bonding, Van Nostrand Reinhold,
  retrospective analysis by CYP3A4 molecular docking, quantum chemical calcu-              New York.
  lations and glutathione adduct detection using linear ion trap/orbitrap mass           Vistoli G, Pedretti A, and Testa B (2008) Assessing drug-likeness—what are we
  spectrometry. Bioorg Med Chem Lett 19:3177–3182.                                         missing? Drug Discov Today 13:285–294.
Takahashi T, Zhou SY, Nakamura K, Tanino R, Furuichi A, Kido M, Kawasaki Y,              Wade RC and Goodford PJ (1993) Further development of hydrogen bond functions
  Noguchi K, Seto H, and Kurachi M, et al. (2011) A follow-up MRI study of the             for use in determining energetically favorable binding sites on molecules of known
  fusiform gyrus and middle and inferior temporal gyri in schizophrenia spectrum.          structure. 2. Ligand probe groups with the ability to form more than two hydrogen
  Prog Neuropsychopharmacol Biol Psychiatry 35:1957–1964.                                  bonds. J Med Chem 36:148–156.
Talafous J, Sayre LM, Mieyal JJ, and Klopman G (1994) META. 2. A dictionary              Wang RX, Fang XL, Lu Y, and Wang S (2004) The PDBbind database: collection of
  model of mammalian xenobiotic metabolism. J Chem Inf Comput Sci 34:                      binding affinities for protein-ligand complexes with known three-dimensional
  1326–1333.                                                                               structures. J Med Chem 47:2977–2980.
Talele TT, Khedkar SA, and Rigby AC (2010) Successful applications of computer           Wang RX, Fu Y, and Lai L (1997) A new atom-additive method for calculating par-
  aided drug discovery: moving drugs from concept to the clinic. Curr Top Med Chem         tition coefficients. J Chem Inf Comput Sci 37:615–621.
  10:127–141.                                                                            Wang RX, Gao Y, and Lai L (2000a) Calculating partition coefficient by atom-additive
Tanrikulu Y, Proschak E, Werner T, Geppert T, Todoroff N, Klenner A, Kottke T,             method. Perspect Drug Discov Des 19:47–66.
  Sander K, Schneider E, and Seifert R, et al. (2009) Homology model adjustment          Wang RX, Gao Y, and Lai L (2000b) LigBuilder: A multi-purpose program for
  and ligand screening with a pseudoreceptor of the human histamine H4 receptor.           structure-based drug design. J Mol Model 6:498–516.
  ChemMedChem 4:820–827.                                                                 Wang RX, Liu L, Lai L, and Tang Y (1998) SCORE: A new empirical method for
Tanrikulu Y and Schneider G (2008) Pseudoreceptor models in drug design: bridging          estimating the binding affinity of a protein-ligand complex. J Mol Model 4:379–394.
  ligand- and receptor-based virtual screening. Nat Rev Drug Discov 7:667–677.           Wang S, Li Y, Wang J, Chen L, Zhang L, Yu H, and Hou T (2012) ADMET evaluation
Taylor JS and Burnett RM (2000) DARWIN: a program for docking flexible mole-               in drug discovery. 12. Development of binary classification models for prediction of
  cules. Proteins 41:173–191.                                                              hERG potassium channel blockage. Mol Pharm 9:996–1010.
Teramoto R and Fukunishi H (2008) Consensus scoring with feature selection for           Warner SL, Bashyam S, Vankayalapati H, Bearss DJ, Han H, Mahadevan D, Von
  structure-based virtual screening. J Chem Inf Model 48:288–295.                          Hoff DD, and Hurley LH (2006) Identification of a lead small-molecule inhibitor of
Thai KM and Ecker GF (2007) Predictive models for HERG channel blockers: ligand-           the Aurora kinases using a structure-assisted, fragment-based approach. Mol
  based and structure-based approaches. Curr Med Chem 14:3003–3026.                        Cancer Ther 5:1764–1773.
Thompson JD, Higgins DG, and Gibson TJ (1994) CLUSTAL W: improving the                   Warren GL, Andrews CW, Capelli AM, Clarke B, LaLonde J, Lambert MH, Lindvall
  sensitivity of progressive multiple sequence alignment through sequence weight-          M, Nevins N, Semus SF, and Senger S, et al. (2006) A critical assessment of
  ing, position-specific gap penalties and weight matrix choice. Nucleic Acids Res 22:     docking programs and scoring functions. J Med Chem 49:5912–5931.
  4673–4680.                                                                             Wei DG, Jiang XL, Zhou L, Chen J, Chen Z, He C, Yang K, Liu Y, Pei J, and Lai L
Tice CM, Zhao W, Xu Z, Cacatian ST, Simpson RD, Ye YJ, Singh SB, McKeever BM,              (2008) Discovery of multitarget inhibitors by combining molecular docking with
  Lindblom P, and Guo J, et al. (2010) Spirocyclic ureas: orally bioavailable 11 beta-     common pharmacophore matching. J Med Chem 51:7882–7888.
  HSD1 inhibitors identified by computer-aided drug design. Bioorg Med Chem Lett         Weininger D (1988) Smiles, a chemical language and information-system. 1. In-
  20:881–886.                                                                              troduction to methodology and encoding rules. J Chem Inf Comput Sci 28:31–36.
Tmej C, Chiba P, Huber M, Richter E, Hitzler M, Schaper KJ, and Ecker G (1998) A         Weininger SJ and Stermitz FR (1984) Organic Chemistry, Academic Press, Orlando.
  combined Hansch/Free-Wilson approach as predictive tool in QSAR studies on             Weisel M, Proschak E, and Schneider G (2007) PocketPicker: analysis of ligand
  propafenone-type modulators of multidrug resistance. Arch Pharm (Weinheim)               binding-sites with shape descriptors. Chem Cent J 1:7.
  331:233–240.                                                                           Wermuth CG (2006) Pharmacophores: historical perspective and viewpoint from
Totrov M and Abagyan R (1997) Flexible protein-ligand docking by global energy             a medicinal chemist, in Pharmacophores and Pharmacophore Searches pp 1–13,
  optimization in internal coordinates. Proteins (Suppl 1):215–220.                        Wiley-VCH Verlag GmbH & Co, Weinheim, Germany.
Triballeau N, Van Name E, Laslier G, Cai D, Paillard G, Sorensen PW, Hoffmann R,         Wheeler DL, Barrett T, Benson DA, Bryant SH, Canese K, Chetvernin V, Church
  Bertrand HO, Ngai J, and Acher FC (2008) High-potency olfactory receptor ago-            DM, DiCuccio M, Edgar R, and Federhen S, et al. (2006) Database resources of the
  nists discovered by virtual high-throughput screening: molecular probes for re-          National Center for Biotechnology Information. Nucleic Acids Res 34 (Database
  ceptor structure and olfactory function. Neuron 60:767–774.                              issue):D173–D180.
Trinajstic N (1992) Chemical Graph Theory, CRC Press, Boca Raton.                       Willett P (2006) Similarity-based virtual screening using 2D fingerprints. Drug
Tuccinardi T, Botta M, Giordano A, and Martinelli A (2010) Protein kinases: docking        Discov Today 11:1046–1053.
  and homology modeling reliability. J Chem Inf Model 50:1432–1441.                      Wilson GL and Lill MA (2011) Integrating structure-based and ligand-based
Turner JV, Glass BD, and Agatonovic-Kustrinc S (2003) Prediction of drug bio-              approaches for computational drug design. Future Med Chem 3:735–750.
  availability based on molecular structure. Anal Chim Acta 485:89–102.                  Wishart DS, Knox C, Guo AC, Shrivastava S, Hassanali M, Stothard P, Chang
Udomsinprasert R, Pongjaroenkit S, Wongsantichon J, Oakley AJ, Prapanthadara LA,           Z, and Woolsey J (2006) DrugBank: a comprehensive resource for in silico
  Wilce MC, and Ketterman AJ (2005) Identification, characterization and structure of      drug discovery and exploration. Nucleic Acids Res 34 (Database issue):
  a new Delta class glutathione transferase isoenzyme. Biochem J 388:763–771.              D668–D672.
Umemura K, Yamashita N, Yu X, Arima K, Asada T, Makifuchi T, Murayama S,                 Wiswesser WJ (1954) A Line-Formula Chemical Notation, Crowell, New York.
  Saito Y, Kanamaru K, and Goto Y, et al. (2006) Autotaxin expression is enhanced        Wiswesser WJ (1985) Historic development of chemical notations. J Chem Inf
  in frontal cortex of Alzheimer-type dementia patients. Neurosci Lett 400:97–100.         Comput Sci 25:258–263.
Ursu O, Rayan A, Goldblum A, and Oprea TI (2011) Understanding drug-likeness.            Witkin JM and Nelson DL (2004) Selective histamine H3 receptor antagonists for
  WIREs Comput Mol Sci 1:760–781.                                                          treatment of cognitive deficiencies and other disorders of the central nervous
Valiron O, Caudron N, and Job D (2001) Microtubule dynamics. Cell Mol Life Sci 58:         system. Pharmacol Ther 103:1–20.
  2069–2084.                                                                             Wolber G and Langer T (2005) LigandScout: 3-D pharmacophores derived from
Van Drie JH (2007) Computer-aided drug design: the next 20 years. J Comput Aided           protein-bound ligands and their use as virtual screening filters. J Chem Inf Model
  Mol Des 21:591–601.                                                                      45:160–169.
                                                             Computational Methods in Drug Discovery                                                                     395
Wolber G, Seidel T, Bendix F, and Langer T (2008) Molecule-pharmacophore superpositioning   Yuan YX, Pei JF, and Lai L (2011) LigBuilder 2: A Practical de Novo Drug Design
  and pattern matching in computational drug design. Drug Discov Today 13:23–29.              Approach. J Chem Inf Model 51:1083–1091.
Wold S, Esbensen K, and Geladi P (1987) Principal component analysis. Chemom                Zhan Y and Shen D (2005) Design efficient support vector machine for fast classifi-
  Intell Lab Syst 2:37–52.                                                                    cation. Pattern Recognit 38:157–161.
Wood C, Williams C, and Waldron GJ (2004) Patch clamping by numbers. Drug                   Zhang S (2011) Computer-aided drug discovery and development. Methods Mol Biol
  Discov Today 9:434–441.                                                                     716:23–38.
Xiang Z (2006) Advances in homology protein structure modeling. Curr Protein Pept           Zhang S, Cao ZX, Tian H, Shen G, Ma Y, Xie H, Liu Y, Zhao C, Deng S, and Yang
  Sci 7:217–227.                                                                              Y, et al. (2011) SKLB1002, a novel potent inhibitor of VEGF receptor 2 sig-
Xing L and Glen RC (2002) Novel methods for the prediction of logP, pK(a), and logD.          naling, inhibits angiogenesis and tumor growth in vivo. Clin Cancer Res 17:
  J Chem Inf Comput Sci 42:796–805.                                                           4439–4450.
Xu Y, Stokes AH, Freeman WM, Kumer SC, Vogt BA, and Vrana KE (1997) Tyrosinase              Zhang Y (2008) I-TASSER server for protein 3D structure prediction. BMC Bio-
  mRNA is expressed in human substantia nigra. Brain Res Mol Brain Res 45:159–162.            informatics 9:40.
Xue Y, Chao E, Zuercher WJ, Willson TM, Collins JL, and Redinbo MR (2007) Crystal           Zhao CS, Zhao YF, Chai H, and Gong P (2006a) Synthesis and in vitro anti-hepatitis
  structure of the PXR-T1317 complex provides a scaffold to examine the potential             B virus activities of some ethyl 5-hydroxy-1H-indole-3-carboxylates. Bioorg Med
  for receptor antagonism. Bioorg Med Chem 15:2156–2166.                                      Chem 14:2552–2558.
Yang SY (2010) Pharmacophore modeling and applications in drug discovery: chal-             Zhao L, Huang W, Liu H, Wang L, Zhong W, Xiao J, Hu Y, and Li S (2006b) FK506-
  lenges and recent advances. Drug Discov Today 15:444–450.                                   binding protein ligands: structure-based design, synthesis, and neurotrophic/
Yano JK, Wester MR, Schoch GA, Griffin KJ, Stout CD, and Johnson EF (2004) The                neuroprotective properties of substituted 5,5-dimethyl-2-(4-thiazolidine)carbox-
  structure of human microsomal cytochrome P450 3A4 determined by X-ray crys-                 ylates. J Med Chem 49:4059–4071.
  tallography to 2.05-A resolution. J Biol Chem 279:38091–38094.                            Zheng W and Tropsha A (2000) Novel variable selection quantitative structure—
Yarnitzky T, Levit A, and Niv MY (2010) Homology modeling of G-protein-coupled                property relationship approach based on the k-nearest-neighbor principle. J Chem
  receptors with X-ray structures on the rise. Curr Opin Drug Discov Devel 13:317–325.        Inf Comput Sci 40:185–194.
Yim DS, Zhou H, Buckwalter M, Nestorov I, Peck CC, and Lee H (2005) Population              Zhou T, Huang D, and Caflisch A (2010) Quantum mechanical methods for drug
  pharmacokinetic analysis and simulation of the time-concentration profile of etanercept     design. Curr Top Med Chem 10:33–45.
  in pediatric patients with juvenile rheumatoid arthritis. J Clin Pharmacol 45:246–256.    Zhou Y, Lai X, Li Y, and Dong W (2012) Ant colony optimization with combining
Yoshida F and Topliss JG (2000) QSAR model for drug human oral bioavailability. J             Gaussian eliminations for matrix multiplication. IEEE Trans Syst Man Cybern B
  Med Chem 43:2575–2585.                                                                      Cybern 43:347–357.
