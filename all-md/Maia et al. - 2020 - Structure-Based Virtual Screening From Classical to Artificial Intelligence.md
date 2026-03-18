                                                                                                                                                                   REVIEW
                                                                                                                                                    published: 28 April 2020
                                                                                                                                           doi: 10.3389/fchem.2020.00343




                                               Structure-Based Virtual Screening:
                                               From Classical to Artificial
                                               Intelligence
                                               Eduardo Habib Bechelane Maia 1,2*, Letícia Cristina Assis 1 , Tiago Alves de Oliveira 2 ,
                                               Alisson Marques da Silva 2 and Alex Gutterres Taranto 1
                                               1
                                                Laboratory of Pharmaceutical Medicinal Chemistry, Federal University of São João Del Rei, Divinópolis, Brazil, 2 Federal
                                               Center for Technological Education of Minas Gerais—CEFET-MG, Belo Horizonte, Brazil



                                               The drug development process is a major challenge in the pharmaceutical industry
                                               since it takes a substantial amount of time and money to move through all the phases
                                               of developing of a new drug. One extensively used method to minimize the cost and
                                               time for the drug development process is computer-aided drug design (CADD). CADD
                                               allows better focusing on experiments, which can reduce the time and cost involved
                                               in researching new drugs. In this context, structure-based virtual screening (SBVS) is
                          Edited by:
          Teodorico Castro Ramalho,
                                               robust and useful and is one of the most promising in silico techniques for drug design.
Universidade Federal de Lavras, Brazil         SBVS attempts to predict the best interaction mode between two molecules to form
                        Reviewed by:           a stable complex, and it uses scoring functions to estimate the force of non-covalent
     Manoelito Coelho Santos Junior,           interactions between a ligand and molecular target. Thus, scoring functions are the main
           State University of Feira de
                        Santana, Brazil        reason for the success or failure of SBVS software. Many software programs are used to
       Daniel Henriques Soares Leal,           perform SBVS, and since they use different algorithms, it is possible to obtain different
    Federal University of Itajubá, Brazil
                                               results from different software using the same input. In the last decade, a new technique
                *Correspondence:
      Eduardo Habib Bechelane Maia
                                               of SBVS called consensus virtual screening (CVS) has been used in some studies to
                 habib@cefetmg.br              increase the accuracy of SBVS and to reduce the false positives obtained in these
                                               experiments. An indispensable condition to be able to utilize SBVS is the availability of
                   Specialty section:
                                               a 3D structure of the target protein. Some virtual databases, such as the Protein Data
         This article was submitted to
        Medicinal and Pharmaceutical           Bank, have been created to store the 3D structures of molecules. However, sometimes
                            Chemistry,         it is not possible to experimentally obtain the 3D structure. In this situation, the homology
               a section of the journal
                Frontiers in Chemistry
                                               modeling methodology allows the prediction of the 3D structure of a protein from its
             Received: 27 June 2019
                                               amino acid sequence. This review presents an overview of the challenges involved
             Accepted: 01 April 2020           in the use of CADD to perform SBVS, the areas where CADD tools support SBVS,
             Published: 28 April 2020
                                               a comparison between the most commonly used tools, and the techniques currently
                                Citation:
                                               used in an attempt to reduce the time and cost in the drug development process.
Maia EHB, Assis LC, Oliveira TA, Silva
           AM and Taranto AG (2020)            Finally, the final considerations demonstrate the importance of using SBVS in the drug
   Structure-Based Virtual Screening:          development process.
From Classical to Artificial Intelligence.
                  Front. Chem. 8:343.          Keywords: SBVS, homology modeling, consensus virtual screening, scoring functions, computer-aided drug
     doi: 10.3389/fchem.2020.00343             design




Frontiers in Chemistry | www.frontiersin.org                                          1                                                   April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                 Methods in Computer-Aided Drug Design



INTRODUCTION                                                              active compounds are transformed into appropriate drugs
                                                                          by improving their physicochemical properties). Finally these
In the past, the discovery of new drugs was made through random           optimized leads will undergo preclinical and clinical trials to
screening and empirical observations of the effects of natural            ultimately be approved by regulatory bodies (Lima et al., 2016).
products for known diseases.                                                  In general, this process is time-consuming, laborious and
    This random screening process, although inefficient, led              expensive. The development of a new drug has an average
to the identification of several important compounds until                cost between 1 and 2 billion USD and could take 10–17 years
the 1980s. Currently, this process is improved by high-                   (Leelananda and Lindert, 2016), since it has to move through
throughput screening (HTS), which is suitable for automating              all phases for new drug development, from target discovery to
the screening process of many thousands of compounds against              drug registration. Even so, Arrowsmith (2012) showed that the
a molecular target or cellular assay very quickly. The milestone          probability of a drug candidate reaching the market after entering
of HTS was used in the identification of cyclosporine A                   Phase I clinical trials fell from 10% in the 2002–2004 period to
as a immunosuppressant (von Wartburg and Traber, 1988).                   approximately 5% between 2006 and 2008, which represents a
Subsequently, several drugs such as nevirapine (Merluzzi et al.,          50% decrease in just 4 years.
1990), gefitinib (Ward et al., 1994), and maraviroc (Wood and                 Thus, researchers are constantly investing in the development
Armour, 2005) have reached the market. Notably, gefitinib was             of new methods to increase the efficiency of the drug discovery
discovered by computational methods through a collection of               process (Hillisch et al., 2004). The computer-aided drug
1500 compounds by ALLADIN (Martin, 1992) software. In                     design (CADD) approach, which employs molecular modeling
addition, computational methods have been used to search                  techniques, has been used by researchers to increase the
successful compounds against malaria disease (Nunes et al.,               efficacy in the development of new drugs since it uses in
2019). The structures of these molecules are in Figure 1.                 silico simulations. Molecular modeling allows the analysis of
    Alternatively, the increased cost and evolution of medicines          many molecules in a short period of time, demonstrating how
available in the last century have led to an improvement in               they interact with targets of pharmacological interest even
the quality of life of the world population. However, while               before their synthesis. The technique allows the simulation
the average quality of life has been improved, a third of the             and prediction of several essential factors, such as toxicity,
population is still without access to essential medicines, which          activity, bioavailability and efficacy, even before the compound
means that more than 2 billion people cannot afford to buy basic          undergoes in vitro testing, thus allowing better planning and
medicines (Leisinger et al., 2012). This problem is even worse            direction of the research (Ferreira et al., 2011). Better planning
in some places in Africa and Asia, where more than 50% of                 of the research means, in this case, fewer in vitro and in vivo
the people face problems obtaining medicines (Leisinger et al.,           experiments. Therefore, it reduces the run time and overall
2012). Moreover, throughout the world, more than 18 million               research costs.
deaths that occur every year could be avoided, as well as tens                In this context, virtual screening (VS) is a promising in silico
of millions of deaths related to poverty and lack of access to            technique used in the drug discovery process. An indispensable
essential medicines (Sridhar, 2008). The price of many medicines          condition in performing virtual screening is the availability
is inaccessible to limited-income populations and middle-income           of a 3D structure of the target protein (Cavasotto, 2011).
countries (Stevens and Huys, 2017).                                       Therefore, some virtual databases were created to store 3D
    While there is a need to increase the population’s access to          structures of molecules. Virtual screening is now widely applied
medicines, the pharmaceutical industry is facing unprecedented            in the development of new drugs and has already contributed
challenges in its business model (Paul et al., 2010). The current         to compounds on the market. Examples of drugs that came
process of developing new drugs began to mature only in                   to the market with the assistance of VS include captopril
the second half of the twentieth century. The process evolved             (antihypertensive drug), saquinavir, ritonavir, and indinavir
from observations made in the correlation of certain physical-            (three drugs for the treatment of human immunodeficiency
chemical properties of organic molecules with biological potency.         virus), tirofiban (fibrinogen antagonist), dorzolamide (used to
Optimization of these compounds by the incorporation of                   treat glaucoma), zanamivir (a selective antiviral for influenza
more favorable substituents resulted in more potent drugs. X-             virus), aliskiren (antihypertensive drug), boceprevir (protease
ray crystallography and nuclear magnetic resonance (NMR)                  inhibitor used for the treatment of hepatitis C), nolatrexed (in
techniques have provided information on the structures of                 phase III clinical trial for the treatment of liver cancer) (Talele
enzymes and drug receptors. Many drugs, such as angiotensin-              et al., 2010; Sliwoski et al., 2013; Devi et al., 2015; Nunes et al.,
converting-enzyme (ACE) inhibitors, have been introduced to               2019). The structures of these molecules are in Figures 3, 4.
the clinical practice from this structural information.                       This review will present an overview of the challenges
    The drug development process aims to identify bioactive               involved in the development of new drugs. Section Computer-
compounds to assist in the treatment of diseases. In summary              aided drug design (CADD) will describe CADD while section
(Figure 2), the process starts with the identification of molecular       3 will demonstrate how VS has been used as an agent in the
targets for a given compound (natural or synthetic) and is                process of developing of new drugs. Section Virtual screening
followed by their validation. Then, virtual screening (VS)                (VS), in turn, will explain the main scoring functions used
can be used to assist in hit identification (identification of            in recent scientific research. Section Consensus docking will
active drug candidates) and lead optimization (biologically               explain consensus docking, which is a relatively unexplored


Frontiers in Chemistry | www.frontiersin.org                          2                                           April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                     Methods in Computer-Aided Drug Design




 FIGURE 1 | Examples of structures identified by HTS. (A) cyclosporine A, (B) Neviparine, (C) Gefitinib, (D) Clioquinol, and (E) Maraviroc.




 FIGURE 2 | Drug development timeline.



topic in the virtual screening process. Section Virtual Databases                       software currently used. Section Final considerations will present
will list the main virtual databases used in this task. Section                         final considerations.
Virtual screening algorithms presents the main VS algorithms
used. Section Methods of evaluating the quality of a simulation                         COMPUTER-AIDED DRUG DESIGN (CADD)
will present some evaluation methods used to verify if the
quality of the performed model/simulation is good. Section                              One approach used to increase the effectiveness in the
VS software programs, in turn, will present the main VS                                 development of new drugs is the use of computer-aided


Frontiers in Chemistry | www.frontiersin.org                                        3                                                   April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                       Methods in Computer-Aided Drug Design




 FIGURE 3 | Drugs that came to the market with the assistance of VS: (A) Captopril, (B) Saquinavir, (C) Tirofiban, (D) Indinavir, (E) Ritonavir.




drug design (CADD, well known as an in silico method)                                    discover chemical and biological information about possible
techniques, which uses a computational chemistry approach                                ligands and/or molecular targets; and (iii) using simulations
for the drug discovery process. CADD is a cyclic process for                             to eliminate compounds with undesirable properties and
developing new drugs, in which all stages of design and analysis                         selecting candidates with more chances for success. Recent
are performed by computer programs, operated by medicinal                                software uses empirical molecular mechanics, quantum
chemists (Oglic et al., 2018).                                                           mechanics and, more recently, statistical mechanics. This
   Strategies for CADD may vary, depending on what                                       last advancement allows the explicit effects of solvents to be
information about the target and ligand are available.                                   incorporated (Das and Saha, 2017).
In the early stage of the drug development process, it                                       CADD gained prominence, as it allows obtaining information
is normal for little or no information to exist about the                                about the specific properties of a molecule, which can
target, ligands, or their structures. CADD techniques are                                influence its interaction with the receptor. Thus, it has
able to obtain this information, such as which proteins                                  been considered a useful tool in rational planning and
can be targeted in pathogenesis and what are the possible                                the discovery of new bioactive compounds. Alternatively,
active ligands that can inhibit these proteins. Kapetanovic                              CADD simulations require a high computational cost,
(2008) briefly notes that CADD comprises (i) making the                                  taking up to weeks if long jobs are used for molecular
drug discovery and development process faster with the                                   dynamics simulations. Therefore, it is a continuous
contribution of in silico simulations; (ii) optimizing and                               challenge to find viable solutions that reduce the simulation
identifying new drugs using the computational approach to                                runtime and simultaneously increase the accuracy of the


Frontiers in Chemistry | www.frontiersin.org                                         4                                                    April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                    Methods in Computer-Aided Drug Design




 FIGURE 4 | Drugs that came to the market with the assistance of VS. (A) Dorzolamide, (B) Zanamivir, (C) Aliskiren, (D) Boceprevir, (E) Nolatrexid.




simulations (Ripphausen et al., 2011). In this context, VS is a                        times, the use of VS techniques has been shown to be an excellent
promising approach.                                                                    alternative to high throughput screening, especially in terms of
                                                                                       cost-effectiveness and probability of finding the most appropriate
                                                                                       result through a large virtual database (Surabhi and Singh, 2018).
VIRTUAL SCREENING (VS)                                                                     VS is an in silico technique used in the drug
                                                                                       discovery process. During VS, large databases of known
Popular VS techniques originated in the 1980s, but the first                           3D structures are automatically evaluated using computational
publication about VS appeared in 1997 (Horvath, 1997). In recent                       methods (Maia et al., 2017). VS works like a funnel, by selecting


Frontiers in Chemistry | www.frontiersin.org                                       5                                                  April 2020 | Volume 8 | Article 343
Maia et al.                                                                                               Methods in Computer-Aided Drug Design



                                                                            Structure based virtual screening (SBVS) is a robust, useful
                                                                         and promising in silico technique for drug design (Lionta et al.,
                                                                         2014). Therefore, this review will address SBVS, although there
                                                                         are other types of VS such as ligand-based virtual screening
                                                                         (Banegas-Luna et al., 2018) and fragment-based virtual screening
                                                                         (Wang et al., 2015).


                                                                         4-Structure-Based Virtual Screening
                                                                         (SBVS)
                                                                         Structure-based virtual screening (SBVS), also known as target-
                                                                         based virtual screening (TBVS), attempts to predict the best
                                                                         interaction between ligands against a molecular target to form a
 FIGURE 5 | VS scheme.
                                                                         complex. As a result, the ligands are ranked according to their
                                                                         affinity to the target, and the most promising compounds are
                                                                         shown at the top of the list. SBVS methods require that the 3D
                                                                         structure of the target protein be known so that the interactions
                                                                         between the target and each chemical compound can be predicted
more promising molecules for in vitro assays to be performed.
                                                                         in silico (Liu et al., 2018). In this strategy, the compounds are
In the example shown in Figure 5, it is assumed that a virtual
                                                                         selected from a database and classified according to their affinity
screening will be performed on 500 possible active ligands for a
                                                                         for the receptor site.
target. Then, VS with AutoDock Vina (Trott and Olson, 2009)
                                                                             Among the techniques of SBVS, molecular docking is
was carried out and the top 50 ligands were selected. Then, a
                                                                         noteworthy due to its low computational cost and good results
VS using DOCK 6 (Allen et al., 2015) with the Amber scoring
                                                                         achieved (Meng et al., 2011). This technique emerged in the
function was performed. DOCK 6 with Amber scoring function
                                                                         1980s, when Kuntz et al. (1982) designed and tested a set
takes longer, because it performs molecular dynamics, but it
                                                                         of algorithms that could explore the geometrically feasible
promises better results. Finally, after VS with DOCK 6, the
                                                                         alignments of a ligand and target. However, although the
top 5 active compounds are selected to be purchased and then
                                                                         approach was promising, it was only in the 1990s that it became
tested in vitro. With the use of VS, it is expected that those
                                                                         widely used after there was an improvement in the techniques
identified molecules are more susceptible to binding to the
                                                                         used in conjunction with an increase in the computational power
molecular target, which is typically a protein or enzyme receptor.
                                                                         and a greater access to the structural data of target molecules.
Therefore, VS assists in identifying the most promising hits
                                                                         During the execution of SBVS, the evaluated molecules are
able to bind to the target protein or enzyme receptor, and only
                                                                         sorted according to their affinity to the receptor site. Hence, it
the most promising molecules are synthesized. In addition, VS
                                                                         is possible to identify ligands that are more likely to present
identifies compounds that may be toxic or have unfavorable
                                                                         some pharmacological activity with the molecular target. Score
pharmacodynamic (for example, potency, affinity, selectivity)
                                                                         functions are used to verify the likelihood of a binding site
and pharmacokinetic (for example, absorption, metabolism,
                                                                         describing the affinity between the ligand and target. In this
bioavailability) properties. Thus, VS techniques play a prominent
                                                                         process, a reliable scoring function is the critical component of
role among strategies for the identification of new bioactive
                                                                         the docking process (Leelananda and Lindert, 2016).
substances (Berman et al., 2013).
                                                                             The use of SBVS has advantages and disadvantages. Among
   VS for drug discovery is becoming an essential tool to assist
                                                                         the advantages are the following:
in fast and cost-effective lead discovery and drug optimization
(Maia et al., 2017). This technique can aid in the discovery of          I   There is a decrease in the time and cost involved in the
bioactive molecules, since they allow the selection of compounds             screening of millions of small molecules.
in a structure database that are most likely to show biological          II There is no need for the physical existence of the
activity against a target of interest. After identification, these           molecule, so it can be tested computationally even before
bioactive molecules undergo biological assays. In addition, there            being synthesized.
are VS techniques using machine learning methods that predict            III There are several tools available to assist SBVS.
compounds with specific pharmacodynamic, pharmacokinetic
                                                                         The disadvantages can be highlighted as the following:
or toxicological properties based on their structural and
physicochemical properties that are derived from the ligand              I   Some tools work best in specific cases, but not in more
structure (Ma et al., 2009). Hence, VS tools play a prominent                general cases (Lionta et al., 2014).
role among the strategies used for the identification of new             II It is difficult to accurately predict the correct binding
bioactive substances, since they increase the speed of the drug              position and classification of compounds due to the
discovery process as long as they automatically evaluate large               difficulty of parameterizing the complexity of ligand-receptor
compound libraries through computational simulations (Maithri                binding interactions.
and Narendra, 2016).                                                     III It can generate false positives and false negatives.


Frontiers in Chemistry | www.frontiersin.org                         6                                          April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                Methods in Computer-Aided Drug Design



Despite the disadvantages noted above, many studies using SBVS           and genetic algorithms used by GOLD (Verdonk et al., 2003) and
have been developed in recent years (Carregal et al., 2017;              AutoDock4 (Morris et al., 2009).
Mugumbate et al., 2017; Wójcikowski et al., 2017; Carpenter                 During the execution of a deterministic search algorithm, the
et al., 2018; Dutkiewicz and Mikstacka, 2018; Surabhi and Singh,         initial state is responsible for determining the movement that can
2018; Nunes et al., 2019), which shows that although SBVS has            be made to generate the next state, which generally must be equal
disadvantages, it is still wide used for developing drugs due            to or less in the energy from the initial state. One problem with
to the reduction of time and cost. However, docking protocols            deterministic algorithms is that they are often trapped in local
are essential for achieving accurate SBVS. These protocols are           minima because they cannot cross barriers; there are approaches,
composed of two main components: the search algorithm and the            such as increasing the simulation temperature, that can be
score function.                                                          implemented to circumvent this problem. Energy minimization
                                                                         methods are an example of deterministic algorithms. Molecular
                                                                         dynamics (MD) is also an example of a deterministic search
Search Algorithms                                                        algorithm and is used by DOCK 6 (Allen et al., 2015). However,
Search algorithms are used to systematically search for                  MD computational demands are very high, and while MD
ligand orientations and conformations at the binding site. A             promises to have better results and ensures full-system flexibility,
good docking protocol will achieve the most viable ligand                the runtime becomes a limiting factor for simulations because
conformations, in addition the most realistic position of the            structure databases can have millions of ligands and targets.
ligand at the binding site.
    Thus, the search algorithm explores different positions              Scoring Functions
of ligands at the active binding site using translational                Molecular docking software uses scoring functions to estimate
and rotational degrees of freedom in the case of rigid                   the force of non-covalent interactions between a ligand and
docking, while flexible docking adds conformational degrees              molecular target using mathematical methods. A scoring
of freedom to translations and rotations of the ligands.                 function is one of the most important components in SBVS
To predict the correct conformation of ligands, search                   (Huang et al., 2010) as it is primarily responsible for predicting
algorithms adopt various techniques, such as checking the                the binding affinity between a target and its ligand candidate.
chemistry and geometry of the atoms involved [DOCK 6                     Thus, the scoring functions are the main reason for the success or
(Allen et al., 2015), FLEXX (Rarey et al., 1996)], genetic               failure of docking tools (ten Brink and Exner, 2009). Therefore,
algorithm [GOLD (Verdonk et al., 2003)] and incremental                  despite the wide use, the estimation of the interaction force
construction (Friesner et al., 2004). Algorithms that consider           between a ligand and molecular target remains a major challenge
ligand flexibility can be divided into three types: systematic,          in VS. Figure 6 illustrates docking using Autodock Vina between
stochastic and deterministic (Ruiz-Tagle et al., 2018). Some             cyclooxygenase-2 (PDB ID: 4PH9) and two ligands (a) an inactive
software uses more than one of these approaches to obtain                ligand and (b) celecoxib (an anti-inflammatory). Compared to
better results.                                                          the inactive ligand, celecoxib is observed to have much more
    Systematic search algorithms exploit the degrees of freedom          interactions with the protein, which causes celecoxib to form a
of the molecules, usually through their incremental construction         more stable binding in the VS. This result causes the AutoDock
at the binding site. Increasing the degree of freedom (rotatable         Vina scoring function to see a binding energy of −10.4 kcal/mol
bonds) increases the number of evaluations needed to be                  for celecoxib and −5.4 kcal/mol for the inactive compound.
performed by the algorithm. Increasing the degree of freedom             The ligand with the highest binding affinity to the target can
(rotary links) increases the number of evaluations required              be selected for further testing. Therefore, in this case celecoxib
to be performed by the algorithm, causing an increase in                 would be chosen.
the time required for its execution. To reduce the time                      In general, there are three important applications of scoring
it takes to execute, termination criteria are inserted that              functions in molecular docking. First, they can be used to
prevent the algorithm from trying solutions that are in the              determine the ligand binding site and the conformation between
space known to lead to wrong solutions. DOCK 6 (Allen                    a target and ligand. This approach can be used to search for
et al., 2015), FLEXX (Rarey et al., 1996), and Glide (Friesner           allosteric sites. Second, they can be used to predict the binding
et al., 2004) are examples of software that uses systematic              affinity between a protein and ligand. Third, they can also be used
search algorithms.                                                       in lead optimization (Li et al., 2013).
    Stochastic search algorithms perform random changes in                   Most authors define the scoring functions as three types
the spatial conformation of the ligand, usually changing one             (Huang et al., 2010; Ferreira et al., 2015; Haga et al., 2016): force
system degree of freedom at a time, which leads to the                   field (FF), empirical and knowledge-based. Liu and Wang (2015)
exploration of several possible conformations (Ruiz-Tagle et al.,        define two more types of scoring functions as: machine-learning-
2018). The main problem of stochastic algorithms is the                  based and hybrid methods.
uncertainty of converging to a good solution. For this reason,               The force field scoring functions are based on the
to minimize this problem, several independent executions                 intermolecular interactions between the ligand and target
of stochastic algorithms are usually performed. Examples of              atoms, such as the van der Waals, electrostatic and bond
stochastic research algorithms are Monte Carlo (MC) methods              stretching/bending/torsional force interactions, obtained from
used by Glide (Friesner et al., 2004) and MOE (Vilar et al., 2008)       experimental data and in accordance with the principles of


Frontiers in Chemistry | www.frontiersin.org                         7                                           April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                       Methods in Computer-Aided Drug Design




 FIGURE 6 | Identification of a ligand candidate by using a typical scoring function. The hydrogens were omitted for better visualization. (A) Inactive ligand, (B)
 celecoxib.




molecular mechanics (Ferreira et al., 2015). Some published                              databases (Ferreira et al., 2015). The method uses pairwise energy
force-field scoring functions include the ones described in Li                           potentials extracted from known ligand-receptor complexes to
et al. (2015), Goldscore (Verdonk et al., 2003), and Sybyl/D-Score                       obtain a general scoring function. These methods assume that
(Ash et al., 1997).                                                                      intermolecular interactions occurring near certain types of atoms
    Empirical scoring functions estimate the binding free energy                         or functional groups that occur more frequently are more likely
based on weighted structural parameters by adjusting the scoring                         to contribute favorably to the binding affinity. The final score
functions to experimentally determine the binding constants of                           is given as a sum of the score of all individual interactions.
a set of complexes (Ferreira et al., 2015). To create an empirical                       One example of software that uses a knowledge-based scoring
scoring function, a set of data from protein-binding complexes                           function is ParaDockS (Meier et al., 2010).
whose affinities are known is initially used for training. A linear                          In addition, machine-learning-based methods (Liu and Wang,
regression is then performed as a way of predicting the values                           2015) have been considered as a fourth type of scoring function.
of some variables (Huang et al., 2010). The weight constants                             Machine learning-based methods have gained attention for their
generated by the empirical function are used as coefficients to                          reliable prediction (Pereira et al., 2016; Chen et al., 2018).
adjust the equation terms. Each term of the function describes a                         Many researchers have used machine learning to improve
type of physical event involved in the formation of the ligand-                          SBVS algorithms, but we do not know any drugs developed
receptor complex. Thus, hydrogen bonding, ionic bonding,                                 after combining SBVS with machine learning. However, some
non-polar interactions, desolvation and entropic effects are                             researchers applied machine learning techniques to discover
considered. Some popular empirical, scoring functions include                            a new antibiotic capable of inhibiting the growth of E. coli
Glide-Score (Friesner et al., 2004), Sybyl-X/F-score (Certara,                           bacteria (Stokes et al., 2020). These techniques have been used
2016) and DOCK 6 empirical force field (Allen et al., 2015).                             in quantitative structure-activity relationship (QSAR) analysis to
    In the knowledge-based scoring functions, the binding affinity                       predict various physical-chemical (for example, hydrophobicity,
is calculated by summing the binding interactions of the atoms of                        and stereochemistry of the molecule), biological (for example,
a protein and the molecular target (Ferreira et al., 2015). These                        activity and selectivity), and pharmaceutical (for example,
functions consider statistical observations performed on large                           absorption, and metabolism) properties of small molecule



Frontiers in Chemistry | www.frontiersin.org                                         8                                                    April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                           Methods in Computer-Aided Drug Design



compounds. In these types of scoring functions, modern QSAR                       Park et al. (2014) use an approach in which they used a
analyses can be applied to derive statistical models that calculate           combination of the programs AutoDock 4.2 (Morris et al., 2009)
protein-ligand binding scores. Some scoring functions of this                 and FlexX (Rarey et al., 1996) programs. These programs were
type are NNScore 2.0 (Durrant and McCammon, 2011), RF-                        chosen because both use different types of score functions (force
Score-VS (Wójcikowski et al., 2017), SFCscoreRF (Zilian and                   field in AutoDock and empirical in FlexX). In this study, they
Sotriffer, 2013), SVR-KB (Li et al., 2011), SVR-EP (Li et al., 2011),         achieved superior performance with the application of consensus
ID-Score (Li et al., 2013) and CScore (Ouyang et al., 2011).                  docking than using each of the programs alone.
    There are some hybridized scoring functions that cannot                       Alternatively, when using two different VS programs, there is
easily be classified into any of the categories listed above                  extra time to run the two different tools and combine the results.
because they combine two or more of the previously defined                    However, Houston and Walkinshaw (2013) showed that the
scoring function types [force field (FF), empirical, knowledge                increased runtime may be advantageous; using AutoDock Vina
based and machine-learning-based] into one scoring function.                  (Trott and Olson, 2009) in a VS approach along with AutoDock4
Therefore, they are called hybrid scoring functions. In general,              (Morris et al., 2009) increased the final runtime by ∼10%. This
the hybrid scoring function is a linear combination of the two                combination is interesting given the potential gains from its use.
or more scoring function components derived from a multiple                       Therefore, the use of consensus docking is a recent technique,
linear regression fitting procedure (Tanchuk et al., 2016). For               and although there are few papers in the literature on the subject,
example, the GalaxyDock score function is a hybrid of physics-                it seems to be a promising approach for further VS studies.
based, empirical, and knowledge-based score terms that has the
advantages of each component. As a result, the performance was
improved in decoy pose discrimination tests (Baek et al., 2017). A            VIRTUAL DATABASES
few recently published examples of this type of scoring function
include the hybrid scoring function developed by Tanchuk et                   An indispensable condition in performing VS is the availability
al. (Tanchuk et al., 2016), which combines force field machine                of a 3D structure of the target protein (Cavasotto, 2011) and
learning scoring functions; SMoG2016 (Geng et al., 2019), which               ligands to be docked. Some databases were created to store
combines knowledge-based and an empirical scoring functions;                  3D structures of molecules. Some of the free databases include
GalaxyDock BP2 (Baek et al., 2017), which combines force field,               Protein Data Bank (PDB) (Berman et al., 2013), PubChem
empirical, and knowledge-based scoring functions and iScore                   (Kim et al., 2016), ChEMBL (Bento et al., 2014), ChemSpider
(Geng et al., 2019), which combines empirical and force-field                 (Pence and Williams, 2010), Zinc (Sterling and Irwin, 2015),
scoring functions.                                                            Brazilian Malaria Molecular Targets (BraMMT) (Nunes et al.,
                                                                              2019), Drugbank (Wishart et al., 2018), and Our Own Molecular
                                                                              Targets (OOMT) (Carregal et al., 2013). In addition, there are
Consensus Docking                                                             some commercially available databases such as the MDL Drug
In the last decade, a new technique of VS called consensus                    Data Report1 Below we are going to present a brief explanation
docking (CD) has been used in some studies (Park et al., 2014;                of each of these databases:
Tuccinardi et al., 2014; Chermak et al., 2016; Poli et al., 2016;
Aliebrahimi et al., 2017) to increase the accuracy of VS studies              • Protein Data Bank (PDB) (Berman et al., 2013): PDB is
and to reduce the false positives obtained in VS experiments                    the public database where three-dimensional structures of
(Aliebrahimi et al., 2017).                                                     proteins, nucleic acids, and complex molecules have been
   This technique is a combination of two different approaches,                 deposited since 1971. The worldwide PDB organization
in which the resultant combination is better than a single                      ensures that PDB files are publicly available to the global
approach alone. However, Poli et al. (2016) reported that there                 community. It is widely used by the academic community and
are few studies that evaluate the possibility of combining the                  has grown consistently in recent years. In the last 10 years, the
results from different VS methods to achieve higher success rates               number of 3D structures of the PDB increased from 48,169 at
in VS studies.                                                                  the end of 2008 to 147,604 in the end of 2018, an increase of
   Houston and Walkinshaw (2013) described the main reason                      nearly 207%. This implies that in the last 10 years, almost 9,943
for using this combination: the individual program may                          new structures have been added to the PDB every year, just
present incorrect results and these errors are mostly random.                   over 27 structures per day, on average. The pace of this growth
Therefore, even when two programs present different results,                    has increased. At the beginning of this decade approximately
the combination of these results may, in principle, be much                     25 new entries were added per day on average. In 2018, over 31
closer to the correct answer than even the best program alone.                  new structures were added per day, an average daily growth of
Houston and Walkinshaw also suggest that CD approaches using                    24% compared to 2010.
two different docking programs improve the precision of the                   • PubChem (Kim et al., 2016): PubChem is a public database,
predicted binding mode for any VS study. The same study also                    aggregating information from smaller, more specific databases.
verified that a greater level of consensus in a given pose indicates            It has more than 97 million compounds available.
a greater reliability in this result. Finally, the results presented by
the authors suggest that the CD approach works as well as the                 1 http://accelrys.com/products/collaborative-science/databases/bioactivity-

best VS approaches available in the literature.                               databases/mddr.html



Frontiers in Chemistry | www.frontiersin.org                              9                                                   April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                Methods in Computer-Aided Drug Design



• ChEMBL (Bento et al., 2014): ChEMBL is a database of                    two classes: structure-based and ligand-based. In structure-
  bioactive molecules with medicinal properties maintained                based virtual screening, a 3D structure of the target protein
  by the European Institute of Bioinformatics (EBI) of the                is known, and the goal is to identify ligands from a database
  European Molecular Biology Laboratory (EMBL). Currently,                of candidates that will have better affinity with the 3D
  it has almost 2.3 million compounds and 15.2 million known              structure of the target. VS can be performed using molecular
  biological activities.                                                  docking, a computational process where ligands are moved
• Zinc (Sterling and Irwin, 2015): Zinc is a free database of             in 3D space to find a configuration of the target and ligand
  commercially available compounds for VS. Zinc has more                  that maximizes the scoring function. The ligands in the
  than 230 million commercially available compounds in the 3D             database are ranked according to their maximum score, and
  format. Zinc is maintained by Irwin and Shoichet Laboratories           the best ones can be investigated further, e.g., by examining
  of the Department of Pharmaceutical Chemistry at the                    the mode and type of interaction that occurs. Additionally,
  University of California, San Francisco (UCSF).                         VS techniques can be divided according to the algorithms
• NatProDB (Paixão and Pita, 2016): The State University                  used as follows:
  of Feira de Santana has made NatProDB available. This
  database stores 3D structures of the semiarid biome. The                • Machine Learning-based Algorithms
  pharmacological profile of compounds from the semiarid                    • Artificial neural networks (ANNs) (Ashtawy and
  flora have not yet been studied, which has motivated our                    Mahapatra, 2018);
  research group to deepen the research by their molecular                  • Support vector machines (Sengupta and Bandyopadhyay,
  targets (Taranto et al., 2015).                                             2014);
• Our Own Molecular Target (OOMT) (Carregal et al., 2013):                  • Bayesian techniques (Abdo et al., 2010);
  OOMT is a special molecular target database because it has                • Decision tree (Ho, 1998);
  the biological assay for all its molecular targets, and includes          • k-nearest neighbors (kNN) (Peterson et al., 2009);
  specific targets for cancer, dengue, and malaria. OOMT was                • Kohonen’s SOMs and counterpropagation ANNs
  created by a group of researchers from Federal University of                (Schneider et al., 2009);
  São João del-Rei (UFSJ).                                                  • Ensemble methods using machine learning (Korkmaz et al.,
• Brazilian Malaria Molecular Targets (BraMMT) (Nunes                         2015);
  et al., 2019): The BRAMMT database comprises thirty-five
  molecular targets for Plasmodium falciparum retrieved from              • Evolutionary Algorithms
  the PDB database. This database allows in silico virtual high             • Genetic algorithms (Xia et al., 2017);
  throughput screening (vHTS) experiments against a pool of P.              • Differential evolution (Friesner et al., 2004), Gold (Verdonk
  falciparum molecular targets.                                               et al., 2003), Surflex (Spitzer and Jain, 2012) and FlexX
• Drugbank (Wishart et al., 2018): DrugBank is a database that                (Hui-fang et al., 2010);
  contains comprehensive molecular information about drugs,                 • Ant colony optimization (Korb et al., 2009);
  their mechanisms, their interactions, and their targets. The              • Tabu search (Baxter et al., 1998);
  database contains more than 11,900 drug entries, including                • Particle swarm optimization (Gowthaman et al., 2015) and
  nearly 2,538 FDA-approved small molecule drugs, 1,670                       PSOVina (Ng et al., 2015);
  biotechnology (protein / peptide) drugs approved by the FDA,
  129 nutraceuticals and nearly 6,000 investigational drugs.              • Local search such as Autodock Vina (Trott and Olson, 2009),
                                                                            SwissDock/EADock (Grosdidier et al., 2011) and GlamDock
Commercially available Databases:
                                                                            (Tietze and Apostolakis, 2007);
• MDL Drug Data Report (MDDR) (Sci Tegic Accelrys Inc,                    • Exhaustive search such as eHiTS (Zsoldos et al., 2007);
  2019): MDDR is a commercial database built from patent                  • Linear programming methods such as Simplex Method (Ruiz-
  databases, publications and congresses. It has more than                  Carmona et al., 2014);
  260,000 biologically relevant compounds and approximately               • Systematic methods such as incremental construction used by
  10,000 compounds are added every year.                                    FlexX (Rarey et al., 1996), Surflex (Spitzer and Jain, 2012), and
• ChemSpider (Pence and Williams, 2010): ChemSpider is a                    Sybyl-X (Certara, 2016);
  database of chemical substances owned by the Royal Society              • Statistical methods
  of Chemistry. It has more than 71 million chemical structures
  from over 250 data sources. ChemSpider allows downloading                 • Monte Carlo (Harrison, 2010);
  up to 1000 structures per day. Previous contact is needed for             • Simulated annealing (SA) (Doucet and Pelletier, 2007),
  the download of more structures, and ChemSpider is therefore                Hatmal and Taha (Hatmal and Taha, 2017);
  not a totally free database.                                              • Conformational space annealing (CSA) (Shin et al., 2011);
                                                                          • Similarity-based algorithms

VIRTUAL SCREENING ALGORITHMS                                                • Based on substructures (Tresadern et al., 2009);
                                                                            • Pharmacochemical (Cruz-Monteagudo et al., 2014);
In VS, we are targeting proteins in the human body to find                  • Overlapping volumes (Leach et al., 2010);
novel ligands that will bind to them. VS can be divided into                • Molecular interaction fields (MIFs) (Willett, 2006);


Frontiers in Chemistry | www.frontiersin.org                         10                                          April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                   Methods in Computer-Aided Drug Design



   • Hybrid approach (Morris et al., 2009; Haga et al., 2016);               ligands with several dihedral angles, an RMSD value of 2.5 Å is
                                                                             considered acceptable (De Magalhães et al., 2004). In the case of
After performing a VS simulation, it is necessary to verify
                                                                             binding a large ligand, some authors generally relax this criterion
whether the quality of the generated protein-ligand complexes
                                                                             (Méndez et al., 2003; Verschueren et al., 2013). For a model
can represent a complex that could be reproduced in
                                                                             generated by homology modeling, evaluating the RMSD value is
experiments. There are several methods that can perform
                                                                             important, although visual inspection of the generated model is
this assessment, which will be explained in the next section.
                                                                             also essential.
                                                                                 However, RMSD has some important limitations:
METHODS OF EVALUATING THE QUALITY
                                                                             • RMSD can only compare structures with the same number
OF A SIMULATION
                                                                               of atoms;
To verify the quality of a docking approach, some methods                    • A small perturbation in just one part of the structure can create
are used to evaluate generated complexes and to verify if the                  large RMSD values, suggesting that the two structures are very
protein generated by the docking can reproduce the experimental                different, although they are not (Carugo, 2007);
data results of the ligand-receptor complex. The most common                 • It has also been observed that RMSD values depend on the
evaluation methods are root mean square deviation (RMSD)                       resolution of structures that are compared (Carugo, 2003);
(Hawkins et al., 2008), receiver operating characteristic (ROC),             • RMSD does not distinguish between a structure with some
area under the curve ROC (AUC-ROC) (Flach and Wu, 2005;                        very rigid regions and some very flexible regions from a
Trott and Olson, 2009) enrichment factors (EFs) (Truchon and                   molecule in which all regions are semiflexible (Sargsyan et al.,
Bayly, 2007) and Boltzmann-enhanced discrimination of ROC                      2017);
(BEDROC) (Truchon and Bayly, 2007).                                          Comparing the RMSD value of large structures may be
                                                                             significantly distorted from the commonly used 2Å threshold
Root-Mean-Square Deviation (RMSD)
                                                                             (Méndez et al., 2003). Despite these limitations, RMSD remains
One of the aspects evaluated in docking programs is the accuracy
of the generated geometry (Jain, 2008). Docking programs                     one of the most commonly used metrics to quantify differences
attempt to reproduce the conformation of the ligand-receptor                 between structures (Sargsyan et al., 2017).
complex in a crystallographic structure. The metric root-mean-                  Figure 7 shows the visualization of the FCP ligand superposed
square deviation (RMSD) of atomic coordinates after the ideal                with its conformation after redocking to a protein (PDB
superposition of rigid bodies of two structures is popular. Its              ID: 1VZK, A Thiophene Based Diamidine Forms a “Super”
popularity is because it allows the quantification of the differences        AT Binding Minor Groove Agent). The RMSD between the
between two structures, and these can be structures with the                 crystallographic ligand and the same ligand after the redocking
same and different amino acid sequences (Sargsyan et al., 2017).             using DOCK6 is 0.97 Å. In the figure below, red represents the
RMSD is widely used to evaluate the quality of a docking process             crystallographic ligand FCP and yellow represents FCP ligand
performed by a program (Ding et al., 2016). The RMSD between                 after redocking using DOCK 6.
two structures can be calculated according to the following
equation (Sargsyan et al., 2017):
                                                                             ROC Curve and AUC
                                               n                             One of the great challenges of VS methods is the ability to
                                       1 X 2                                 differentiate true positive compounds (TPCs) against the target
                         RMSD (A, B) =    di
                                       N                                     from false positive compounds (FPCs) (Awuni and Mu, 2015).
                                               i=1
                                                                             Thus, it is important that VS tools have ways to assist their users
where d is the distance between atom i in the two structures and             in distinguishing TPCs from FPCs. The ROC curve and the area
N is the total number of equivalent atoms. Since the calculation of          under the ROC curve (AUC-ROC) (Lätti et al., 2016) are widely
RMSD requires the same number of atoms in both structures, it is             used methodologies for this purpose.
often used in the calculation of only the heavy atoms or backbone               TPC and decoys are used to create a ROC curve and AUC-
of each amino acid residue.                                                  ROC. TPCs are those with known biological activity for the
   Using the RMSD calculation, it is possible to evaluate                    molecular target of interest. Some databases, such as ChEMBL
if a program was able to reliably reproduce a known                          (Gaulton et al., 2012; Bento et al., 2014), allows users to search
crystallographic conformation, as well as their respective                   for these compounds. Alternatively, decoys are compounds that,
intramolecular interactions. To verify if a given program can                although possessing physical properties similar to a TPC (such
accomplish this task, ligand-targets complexes are subjected                 as molecular mass, number of rotatable bonds, and logP), have
to a redocking process. After redocking, the overlap of the                  different chemical structures that make them inactive. They are
crystallographic ligand with the conformation of the ligand                  generated from random molecular modifications in the structure
obtained with the docking program is then performed. Then, the               of a TPC (Huang et al., 2006). Some databases, such as DUD-
RMSD calculation is used to check the average distance between               E (Mysinger et al., 2012) and Zinc (Sterling and Irwin, 2015),
the corresponding atoms (usually backbone atoms).                            provide decoys for compounds of interest. DUD-E generates 50
   Generally, the RMSD threshold value is 2.0 Å (Jain, 2008;                 different decoys for each TPC. The idea of using DUD-E decoys
Meier et al., 2010; Gowthaman et al., 2015). However, for                    in VS is that the result of VS is more reliable if the program can


Frontiers in Chemistry | www.frontiersin.org                            11                                          April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                    Methods in Computer-Aided Drug Design



                                                                             sensitivity of a VS experiment in relation to its specificity. The
                                                                             larger the area under the curve, the better the ability to have a
                                                                             TPC and fewer FPC.
                                                                                The AUC value can vary between 0 and 1. Hamza (Hamza
                                                                             et al., 2012) showed a practical way of interpreting the
                                                                             AUC values:
                                                                             • AUC between 0.90 and 1.00: Excellent
                                                                             • AUC between 0.80 and 0.90: Good
                                                                             • AUC between 0.70 and 0.80: Fair
                                                                             • AUC between 0.60 and 0.70: Poor
                                                                             • AUC between 0.50 and 0.60: Failure
                                                                             Therefore, the closer the AUC is to 1, the greater the ability of the
                                                                             VS tool to separate between TPCs and FPCs. AUC-ROC values
 FIGURE 7 | RMSD between the ligand FCP with a protein (PDB ID: 1VZK)        close to 0.5 indicate a random process (Ogrizek et al., 2015).
 after redocking using DOCK6.
                                                                             Acceptable values should be >0.7.
                                                                                Figure 8 shows an example of an ROC curve generated in a
                                                                             VS performed with cyclooxygenase-1 complexed with meloxicam
                                                                             (PDB ID: 4O1Z) protein using five TPCs and 250 decoys. The
                                                                             VS tool was able to distinguish well between TPCs and FPCs
                                                                             with the generated ROC curve and its respective AUC, which
                                                                             was 0.8628.

                                                                             Boltzmann-Enhanced Discrimination of
                                                                             ROC (BEDROC)
                                                                             There is much criticism in the use of the ROC curve as
                                                                             a method to measure virtual screening performance because
                                                                             it does not highlight the best ranked active compounds that
                                                                             would be used in in vitro experiments, which is called early
                                                                             recognition. Thus, Tuchon and Bayly (Truchon and Bayly,
                                                                             2007) proposed Boltzmann-Enhanced Discrimination of ROC
                                                                             (BEDROC), which uses exponential weighting to give early
                                                                             rankings of active compounds more weight than late rankings
                                                                             of active compounds. However, Nicholls (Nicholls, 2008) say
                                                                             that AUC-ROC and BEDROC correlate when considering virtual
                                                                             screening simulations, and therefore, the ROC curve is a
                                                                             sufficient metric for performance measurements.

                                                                             Enrichment Factors (EFs)
 FIGURE 8 | ROC curve example.
                                                                             The enrichment factor (EF) consists of the number of active
                                                                             compounds found in a fraction of 0 < χ <1 in relation to
                                                                             the number of active compounds that would be found after
                                                                             a random search (Truchon and Bayly, 2007). EFs are often
separate TPCs from FPCs generated by DUD-E because FPCs
                                                                             calculated against a given percentage of the database. For
have many TPC-like physical properties but are known to be
                                                                             example, EF10% represents the value obtained when 10% of
inactive. A small number (>2) of known TPCs have to be used
                                                                             the database is screened. EFs can be defined by the following
to calculate an AUC-ROC (Lätti et al., 2016).
                                                                             formula (1):
    After generating decoys, a VS process is performed using
known TPCs and decoys against a target of interest (Yuriev                              Pn
                                                                                                                     1, ri ≤ χN
                                                                                                                 
and Ramsland, 2013). For each ligand-target complex, an affinity                           1 δi
                                                                                 EF =               where δi =                                        (1)
energy is then calculated. TPCs are expected to have lower                                χn                         0, ri > χN
affinity energy than inactive compounds. The ROC curve plots
the distribution of true and false results on a graph, while AUC-            ri is the rank of the ith active compound in the list, N is the
ROC allows the evaluation of the probability of a result to be false.        total number of compounds and n is the number corresponding
Hence, AUC-ROC reflects the probability of recovering an active              to the selected compounds. The maximum value of EF is 1 /
compound preferentially to inactive compounds (Triballeau                    χ if x ≥ n / N and N / n if χ < n / N. The minimum value
et al., 2005; Zhao et al., 2009), allowing verification of the               for EF is 0.


Frontiers in Chemistry | www.frontiersin.org                            12                                             April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                          Methods in Computer-Aided Drug Design



TABLE 1 | Virtual screening software.

Software                           License             Platform          Protein       Docking algorithm                             Scoring function
                                                                         flexibility

AutoDock4 (Morris et al.,          Free for academic   Windows, Linux    Yes           Genetic algorithm                             Hybrid (Force-field and
2009)                              use                 and Mac                         Simulated annealing                           empirical)
Autodock Vina (Trott and           Open- source        Windows, Linux    Yes           Genetic algorithm                             Hybrid (Empirical and
Olson, 2009)                                           and Mac                         Simulated annealing                           knowledge-based)
                                                                                       Local search
                                                                                       Particle swarm optimization
DOCK 6 (Allen et al., 2015)        Free for academic   Windows, Linux    Yes           Shape fitting (sphere sets)                   Force-Field
                                   use                 and Mac                         Lowest energy binding                         Empirical
SwissDock/EADock DSS               Free for academic   Web               No            Stochastic (Tabu search based)                Force-field
(Grosdidier et al., 2011)          use                                                 Local search
                                                                                       Combination of broad and local
                                                                                       search of the conformational space
eHiTS (Zsoldos et al., 2007)       Freeware for        Unix              No            Exhaustive search                             Hybrid (Empirical and
                                   academic use                                                                                      knowledge-based)
FITTED (Corbeil et al., 2007,      Commercial          Linux, Windows    Yes           Genetic algorithm                             Force-field
2008)                                                  and Mac
FlexX (Rarey et al., 1996)         Commercial          Windows and       No            Incremental construction                      Empirical
                                                       Linux
FLIPDock (Zhao and                 Freeware for        Linux e Windows   Yes           Genetic algorithm                             Force-field
Sanner, 2007)                      academic Use
Fred (McGann, 2011)                Free for academic   Windows, Linux    No            Exhaustive search algorithm                   Hybrid
                                   use                 and Mac
GalaxyDock2 (Shin et al.,          Freeware            Linux             Yes           Conformational analysis                       Force-field
2013)                                                                                  Genetic algorithm
GeauxDock (Fang et al.,            Open-source         Linux             Yes           Monte Carlo                                   Hybrid (Empirical and
2016)                                                                                                                                knowledge-based)
GlamDock (Tietze and               Freeware            Windows, Linux    No            Monte Carlo                                   Empirical
Apostolakis, 2007)                                     and Mac                         Simulated annealing
                                                                                       Local search
                                                                                       Conformational analysis
Glide (Friesner et al., 2004)      Commercial          Windows, Linux    Yes           Conformational analysis                       Empirical
                                                                                       Monte Carlo sampling
GOLD (Verdonk et al., 2003)        Commercial          Linux and         Yes           Genetic algorithm                             Force-field
                                                       Windows
ICM (Abagyan et al., 1994)         Commercial          Windows, Linux    Yes           Monte Carlo minimization                      Force-field
                                                       and Mac
iGEMDOCK/GEMDOCK                   Freeware            Windows and       Yes           Genetic algorithm                             Empirical
(Hsu et al., 2011)                                     Linux
LigandFit (Montes et al.,          Commercial          Linux             Yes           Monte Carlo                                   Force-field
2007)
LigDockCSA (Shin et al.,           –                   –                 Yes           Conformational space annealing                Hybrid (Empirical and
2011)                                                                                  Global optimization                           Force-field)
MOE (Vilar et al., 2008)           Commercial          Windows, Linux    Yes           Conformational                                Empirical, Force-field
                                                       and Mac                         analysis
ParaDockS (Meier et al.,           Freeware            Linux             No            Genetic algorithm                             Hybrid
2010)                                                                                                                                (Knowledge-based and
                                                                                                                                     empirical)
rDOCK (Ruiz-Carmona                Open-source         Linux             Yes           Genetic algorithm,                            Hybrid (Empirical and
et al., 2014)                                                                          Monte CarloSimplex minimization               force-field)
SLIDE (Schnecke and Kuhn,          Free for academic   Linux             Yes           Conformational                                Empirical
2000)                              use                                                 analysis
Surflex (Spitzer and Jain,         Commercial          Windows, Linux    Yes           Incremental xonstruction                      Empirical
2012)                                                  and Mac
Sybyl-X (Certara, 2016)            Commercial          Windows           Yes           Incremental construction                      Force field
vLifeDock (Chopade, 2015)          Commercial          Windows, Linux    Yes           Genetic algorithm                             Empirical
                                                       and Mac




Frontiers in Chemistry | www.frontiersin.org                             13                                                April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                Methods in Computer-Aided Drug Design



    EF is quite simple, but it has some disadvantages. The EF,             FINAL CONSIDERATIONS
in addition to depending on the value set for χ, depends
on the number of true positives and true negatives, which                  CADD has been used to improve the drug development
makes it another measure of experiment performance rather                  process. In the past, the discovery of new drugs was often
than measuring method performance (Nicholls, 2011). Another                conducted through the empirical observation of the effect of
disadvantage of EF is that it weighs active compounds equally              natural products in known diseases. Thus, several possible
within the cutoff, so it is not possible to distinguish the best           drug candidates were tested without efficacy, and thereby
ranking algorithm in which all active compounds are ranked at              wasted resources. The use of CADD allows for improving
the beginning of the ordered list of a worse algorithm and they            the development of new biologically active compounds and
are sorted immediately before the cutoff value [saturation effect          decreasing the time and cost for the development of a new drug.
(Lopes et al., 2017)].                                                     Thus, the emergence of SBVS has improved the drug discovery
    The relative enrichment factor (REF) proposed by von                   process and was established as one of the most promising in silico
Korff et al. (2009) eliminates the problem associated with the             techniques for drug design.
saturation effect by normalizing the EF by the maximum possible               This review verified that CADD approaches can contribute to
enrichment. Consequently, REF has well-defined boundaries and              many stages of the drug discovery process, notably to perform a
is less subject to the saturation effect.                                  search for active compounds by VS.
                                                                              The use of techniques, such as SBVS, has limitations, such as
VS SOFTWARE PROGRAMS                                                       the possibility of generating false positives and correct ranking
                                                                           of ligands docked. Moreover, there are several CADD methods
There are several VS software programs using different docking             and it is possible to obtain different results for the same input
algorithms that make a VS process easier for the researchers               in different software. However, reducing the time and cost of
to execute by avoiding the need to have advanced knowledge                 the new drug development process as well as the constant
of computer science and on how to implement the algorithms                 improvement of existing docking tools indicates that CADD
used in this task. In this regard, VS software can act as a                techniques will be one of the most promising techniques in the
possible cost reducer, since they function as filters that select          drug discovery process over the next years.
from a database with thousands of molecules that are more                     In the last decade, many studies have applied artificial
likely to present biological activity against a target of interest.        intelligence in CADD to obtain more accurate models. Thus,
VS programs measure the affinity energy of a small molecule                most studies and future innovations will benefit from the
(ligand) to a molecular target of interest to determine the                application of AI in CADD.
interaction energy of the resulting complex (Carregal et al.,                 Finally, the use of CADD tools requires a variety of expertise
2017).                                                                     of researchers to perform all of the steps of the process, such as
    Table 1 summarizes the main characteristics of the most                selecting and preparing targets and ligands, analyzing the results
used software in VS. The first column contains the software                and having broad knowledge of computation, chemistry and
used and its reference. The second column contains the type of             biology. Thus, the researcher’s background is important for the
software license: free for academic use, freeware, open-source,            selection of new hits and to enrich high throughput experiments.
or commercial. The free for academic use license indicates
that the software in question can be used for teaching and                 AUTHOR CONTRIBUTIONS
research in the academic world without a fee. However, it
implies that the software has restrictions for commercial use.             All authors of this review have made a great contribution to the
A freeware license indicates that the software is free. Thus,              work. All authors wrote the paper and approved the final version.
users can use it without a fee, and all the functions of the
program are available to be used without any restrictions. An              FUNDING
open-source license indicates that the software source code
is accessible so users can study, change, and distribute the               Funding sources for this project include FAPEMIG (APQ-
software to anyone and for any purpose. Software developed                 02742-17 and APQ-00557-14), CNPq (449984/2014-1), CNPq
under a commercial license indicates that it is designed and               Universal (426261/2018-6), and UFSJ/PPGBiotec. AT and LA
developed for a commercial purpose. Thus, in general, it is                are grateful to CNPq (305117/2017-3) and CAPES for their
necessary to pay some licensing fee for its use. The third column          research fellowships.
indicates on which platforms the software can be used (Windows,
Linux, or Mac). The next column indicates whether or not                   ACKNOWLEDGMENTS
the software may consider protein flexibility during anchoring.
The docking algorithm column lists the algorithms used by the              The authors would like to thank the Federal Univesity of São
software to perform the docking. The sixth column, called the              João del-Rei (UFSJ) and the Federal Center for Technological
scoring function, indicates which scoring functions are used by            Education of Minas Gerais (CEFET-MG) for providing the
the software.                                                              physical infrastructure.




Frontiers in Chemistry | www.frontiersin.org                          14                                         April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                                Methods in Computer-Aided Drug Design



REFERENCES                                                                                       Chermak, E., De Donato, R., Lensink, M. F., Petta, A., Serra, L., Scarano,
                                                                                                    V., et al. (2016). Introducing a clustering step in a consensus approach
Abagyan, R., Totrov, M., and Kuznetsov, D. (1994). ICM - a new method                               for the scoring of protein-protein docking models. PLoS ONE 11:e0166460.
   for protein modeling and design: applications to docking and structure                           doi: 10.1371/journal.pone.0166460
   prediction from distorted native conformation. J. Comput. Chem. 15, 488–506.                  Chopade, A. R. (2015). Molecular docking studies of phytocompounds from
   doi: 10.1002/jcc.540150503                                                                       phyllanthus species as potential chronic pain modulators. Sci. Pharm. 83,
Abdo, A., Chen, B., Mueller, C., Salim, N., and Willett, P. (2010). Ligand-based                    243–267. doi: 10.3797/scipharm.1408-10
   virtual screening using bayesian networks. J. Chem. Inf. Model. 50, 1012–1020.                Corbeil, C. R., Englebienne, P., and Moitessier, N. (2007). Docking ligands
   doi: 10.1021/ci100090p                                                                           into flexible and solvated macromolecules. 1. development and validation of
Aliebrahimi, S., Montasser Kouhsari, S., Ostad, S. N., Arab, S. S., and Karami, L.                  FITTED 1.0. J. Chem. Inf. Model. 47, 435–449. doi: 10.1021/ci6002637
   (2017). Identification of phytochemicals targeting c-Met kinase domain using                  Corbeil, C. R., Englebienne, P., Yannopoulos, C. G., Chan, L., Das, S. K., Bilimoria,
   consensus docking and molecular dynamics simulation studies. Cell Biochem.                       D., et al. (2008). Docking ligands into flexible and solvated macromolecules
   Biophys. 76, 135–145. doi: 10.1007/s12013-017-0821-6                                             2 development and application of F ITTED 1. 5 to the virtual screening
Allen, W. J., Balius, T. E., Mukherjee, S., Brozell, S. R., Moustakas, D. T.,                       of potential HCV polymerase inhibitors. J. Chem. Inf. Model., 902–909.
   Lang, P. T., et al. (2015). DOCK 6: impact of new features and current                           doi: 10.1021/ci700398h
   docking performance. J. Comput. Chem. 36, 1132–1156. doi: 10.1002/jcc.                        Cruz-Monteagudo, M., Medina-Franco, J. L., Pérez-Castillo, Y., Nicolotti, O.,
   23905                                                                                            Cordeiro, M. N. D. S., and Borges, F. (2014). Activity cliffs in drug
Arrowsmith, J. (2012). A decade of change. Nat. Rev. Drug Discov. 11, 17–18.                        discovery: Dr Jekyll or Mr Hyde? Drug Discov. Today 19, 1069–1080.
   doi: 10.1038/nrd3630                                                                             doi: 10.1016/j.drudis.2014.02.003
Ash, S., Cline, M. A., Homer, R. W., Hurst, T., and Smith, G. B. (1997). SYBYL                   Das, P. S., and Saha, P. (2017). A review on computer aided drug
   line notation (SLN): a versatile language for chemical structure representation.                 design in drug discovery. World J. Pharm. Pharm. Sci. 6, 279–291.
   J. Chem. Inf. Model. 37, 71–79. doi: 10.1021/ci960109j                                           doi: 10.20959/wjpps20177-9450
Ashtawy, H. M., and Mahapatra, N. R. (2018). Task-specific scoring functions for                 De Magalhães, C. S., Barbosa, H. J. C., and Dardenne, L. E. (2004). “Selection-
   predicting ligand binding poses and affinity and for screening enrichment. J.                    insertion schemes in genetic algorithms for the flexible ligand docking
   Chem. Inf. Model. 58, 119–133. doi: 10.1021/acs.jcim.7b00309                                     problem,” In: Genetic and Evolutionary Computation – GECCO 2004. GECCO
Awuni, Y., and Mu, Y. (2015). Reduction of false positives in structure-                            2004. Lecture Notes in Computer Science, ed K. Deb (Berlin, Heidelberg:
   based virtual screening when receptor plasticity is considered. Molecules 20,                    Springer), 368–379. doi: 10.1007/978-3-540-24854-5_38
   5152–5164. doi: 10.3390/molecules20035152                                                     Devi, R. V., Sathya, S. S., and Coumar, M. S. (2015). Evolutionary algorithms
Baek, M., Shin, W-H., Chung, H. W., and Seok, C. (2017). GalaxyDock BP2 score: a                    for de novo drug design - a survey. Appl. Soft Comput. J. 27, 543–552.
   hybrid scoring function for accurate protein–ligand docking. J. Comput. Aided.                   doi: 10.1016/j.asoc.2014.09.042
   Mol. Des. 31, 653–666. doi: 10.1007/s10822-017-0030-9                                         Ding, Y., Fang, Y., Moreno, J., Ramanujam, J., Jarrell, M., and Brylinski,
Banegas-Luna, A.-J., Cerón-Carrasco, J. P., and Pérez-Sánchez, H. (2018). A review                  M. (2016). Assessing the similarity of ligand binding conformations
   of ligand-based virtual screening web tools and screening algorithms in large                    with the contact mode score. Comput. Biol. Chem. 64, 403–413.
   molecular databases in the age of big data. Future Med. Chem. 10, 2641–2658.                     doi: 10.1016/j.compbiolchem.2016.08.007
   doi: 10.4155/fmc-2018-0076                                                                    Doucet, N., and Pelletier, J. N. (2007). Simulated annealing exploration of
Baxter, C. A., Murray, C. W., Clark, D. E., Westhead, D. R., and Eldridge,                          an active-site tyrosine in TEM-1β-lactamase suggests the existence of
   M. D. (1998). Flexible docking using Tabu search and an empirical                                alternate conformations. Proteins Struct. Funct. Bioinforma. 69, 340–348.
   estimate of binding affinity. Proteins Struct. Funct. Genet. 33, 367–382.                        doi: 10.1002/prot.21485
   doi: 10.1002/(SICI)1097-0134(19981115)33:3<367::AID-PROT6>3.0.CO;2-W                          Durrant, J. D., and McCammon, J. A. (2011). NNScore 2.0: a neural-network
Bento, A. P., Gaulton, A., Hersey, A., Bellis, L. J., Chambers, J., Davies, M., et al.              receptor-ligand scoring function. J. Chem. Inf. Model. 51, 2897–2903.
   (2014). The ChEMBL bioactivity database: an update. Nucleic Acids Res. 42,                       doi: 10.1021/ci2003889
   D1083–D1090. doi: 10.1093/nar/gkt1031                                                         Dutkiewicz, Z., and Mikstacka, R. (2018). Structure-based drug design for
Berman, H. M., Kleywegt, G. J., Nakamura, H., and Markley, J. L. (2013). The future                 cytochrome P450 family 1 inhibitors. Bioinorg. Chem. Appl. 2018:3924608.
   of the protein data bank. Biopolymers 99, 218–222. doi: 10.1002/bip.22132                        doi: 10.1155/2018/3924608
Carpenter, K. A., Cohen, D. S., Jarrell, J. T., and Huang, X. (2018). Deep                       Fang, Y., Ding, Y., Feinstein, W. P., Koppelman, D. M., Moreno, J.,
   learning and virtual drug screening. Future Med. Chem. 10, 2557–2567.                            Jarrell, M., et al. (2016). Geauxdock: accelerating structure-based virtual
   doi: 10.4155/fmc-2018-0314                                                                       screening with heterogeneous computing. PLoS ONE 11:e0158898.
Carregal, A. P., Maciel, F. V., Carregal, J. B., dos Reis Santos, B., da Silva, A. M.,              doi: 10.1371/journal.pone.0158898
   and Taranto, A. G. (2017). Docking-based virtual screening of Brazilian natural               Ferreira, L., dos Santos, R., Oliva, G., and Andricopulo, A. (2015). Molecular
   compounds using the OOMT as the pharmacological target database. J. Mol.                         docking and structure-based drug design strategies. Molecules 20, 13384–13421.
   Model. 23:111. doi: 10.1007/s00894-017-3253-8                                                    doi: 10.3390/molecules200713384
Carregal, A. P. Jr., Comar, M., and Taranto, A. G. (2013). Our own                               Ferreira, R. S., Glaucius, O., and Andricopulo, A. D. (2011). Integração
   molecular targets data bank (OOMT). Biochem. Biotechnol. Reports 2, 14–16.                       das técnicas de triagem virtual e triagem biológica automatizada em alta
   doi: 10.5433/2316-5200.2013v2n2espp14                                                            escala: oportunidades e desafios em P&amp;D de fármacos. Quim. Nova 34,
Carugo, O. (2003). How root-mean-square distance (r.m.s.d.) values depend on                        1770–1778. doi: 10.1590/S0100-40422011001000010
   the resolution of protein structures that are compared. J. Appl. Crystallogr. 36,             Flach, P. A., and Wu, S. (2005). Repairing concavities in ROC curves. IJCAI Int.
   125–128. doi: 10.1107/S0021889802020502                                                          Joint Conf. Arti. Intell. 702–707. doi: 10.5555/1642293.1642406
Carugo, O. (2007). Statistical validation of the root-mean-square-distance, a                    Friesner, R. A., Banks, J. L., Murphy, R. B., Halgren, T. A., Klicic, J. J., Mainz, D.
   measure of protein structural proximity. Protein Eng. Des. Sel. 20, 33–37.                       T., et al. (2004). Glide: a new approach for rapid, accurate docking and scoring.
   doi: 10.1093/protein/gzl051                                                                      1. method and assessment of docking accuracy. J. Med. Chem. 47, 1739–1749.
Cavasotto, C. N. (2011). Homology models in docking and high-                                       doi: 10.1021/jm0306430
   throughput docking. Curr. Top. Med. Chem. 11, 1528–1534.                                      Gaulton, A., Bellis, L. J., Bento, A. P., Chambers, J., Davies, M., Hersey,
   doi: 10.2174/156802611795860951                                                                  A., et al. (2012). ChEMBL: a large-scale bioactivity database for drug
Certara (2016). SYBYL-X Suite 2.1. Available online at: https://support.certara.                    discovery. Nucleic Acids Res. 40, D1100–D1107. doi: 10.1093/nar/g
   com/software/molecular-modeling-and-simulation/sybyl-x/ (accessed August                         kr777
   23, 2017).                                                                                    Geng, C., Jung, Y., Renaud, N., Honavar, V., Bonvin, A. M. J. J., and Xue, L. C.
Chen, R., Liu, X., Jin, S., Lin, J., and Liu, J. (2018). Machine learning for drug-target           (2019). iScore: a novel graph kernel-based function for scoring protein-protein
   interaction prediction. Molecules 23:2205. doi: 10.3390/molecules23092208                        docking models. Bioinformatics 36, 112–121. doi: 10.1101/498584




Frontiers in Chemistry | www.frontiersin.org                                                15                                                     April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                               Methods in Computer-Aided Drug Design



Gowthaman, R., Lyskov, S., and Karanicolas, J. (2015). DARC 2.0: improved                      Leelananda, S. P., and Lindert, S. (2016). Computational methods in drug
    docking and virtual screening at protein interaction sites. PLoS ONE                           discovery. Beilstein J. Org. Chem. 12, 2694–2718. doi: 10.3762/bjoc.12.267
    10:e0131612. doi: 10.1371/journal.pone.0131612                                             Leisinger, K. M., Garabedian, L. F., and Wagner, A. K. (2012). Improving access
Grosdidier, A., Zoete, V., and Michielin, O. (2011). SwissDock, a protein-small                    to medicines in low and middle income countries: corporate responsibilities in
    molecule docking web service based on EADock DSS. Nucleic Acids Res. 39,                       context. South. Med Rev. 5, 3–8.
    270–277. doi: 10.1093/nar/gkr366                                                           Li, G. B., Yang, L. L., Wang, W. J., Li, L. L., and Yang, S. Y. (2013). ID-
Haga, J. H., Ichikawa, K., and Date, S. (2016). Virtual screening techniques                       score: a new empirical scoring function based on a comprehensive set of
    and current computational infrastructures. Curr. Pharm. Des. 22, 3576–3584.                    descriptors related to protein-ligand interactions. J. Chem. Inf. Model. 53,
    doi: 10.2174/1381612822666160414142530                                                         592–600. doi: 10.1021/ci300493w
Hamza, A., Wei, N-N., and Zhan, C-G. (2012). Ligand-based virtual screening                    Li, L., Wang, B., and Meroueh, S. O. (2011). Support vector regression scoring of
    approach using a new scoring function. J. Chem. Inf. Model. 52, 963–974.                       receptor-ligand complexes for rank-ordering and virtual screening of chemical
    doi: 10.1021/ci200617d                                                                         libraries. J. Chem. Inf. Model. 51, 2132–2138. doi: 10.1021/ci200078f
Harrison, R. L. (2010). Introduction to monte carlo simulation. AIP Conf. Proc.                Li, Z., Gu, J., Zhuang, H., Kang, L., Zhao, X., and Guo, Q. (2015). Adaptive
    1204, 17–21. doi: 10.1063/1.3295638                                                            molecular docking method based on information entropy genetic algorithm.
Hatmal, M. M., and Taha, M. O. (2017). Simulated annealing molecular dynamics                      Appl. Soft Comput. 26, 299–302. doi: 10.1016/j.asoc.2014.10.008
    and ligand–receptor contacts analysis for pharmacophore modeling. Future                   Lima, A. N., Philot, E. A., Trossini, G. H. G., Scott, L. P. B., Maltarollo,
    Med. Chem. 9, 1141–1159. doi: 10.4155/fmc-2017-0061                                            V. G., and Honorio, K. M. (2016). Use of machine learning approaches
Hawkins, P. C. D., Warren, G. L., Skillman, A. G., and Nicholls, A. (2008). How                    for novel drug discovery. Expert Opin. Drug Discov. 11, 225–239.
    to do an evaluation: pitfalls and traps. J. Comput. Aided. Mol. Des. 22, 179–190.              doi: 10.1517/17460441.2016.1146250
    doi: 10.1007/s10822-007-9166-3                                                             Lionta, E., Spyrou, G., Vassilatis, D., and Cournia, Z. (2014). Structure-
Hillisch, A., Pineda, L. F., and Hilgenfeld, R. (2004). Utility of homology                        based virtual screening for drug discovery: principles, applications
    models in the drug discovery process. Drug Discov. Today 9, 659–669.                           and recent advances. Curr. Top. Med. Chem. 14, 1923–1938.
    doi: 10.1016/S1359-6446(04)03196-4                                                             doi: 10.2174/1568026614666140929124445
Ho, T. K. (1998). The random subspace method for constructing decision forests.                Liu, J., and Wang, R. (2015). On classification of current scoring functions. J. Chem.
    IEEE Trans. Pattern Anal. Mach. Intell. 20, 832–844. doi: 10.1109/34.709601                    Inf. Model. 55, 475–482. doi: 10.1021/ci500731a
Horvath, D. (1997). A virtual screening approach applied to the search                         Liu, S., Alnammi, M., Ericksen, S. S., Voter, A. F., Ananiev, G. E., Keck, J. L., et al.
    for trypanothione reductase inhibitors. J. Med. Chem. 2623, 2412–2423.                         (2018). Practical model selection for prospective virtual screening. J. Chem. Inf.
    doi: 10.1021/jm9603781                                                                         Model. 59, 282–293. doi: 10.1101/337956
Houston, D. R., and Walkinshaw, M. D. (2013). Consensus docking: improving                     Lopes, J. C. D., Dos Santos, F. M., Martins-José, A., Augustyns, K., and De Winter,
    the reliability of docking in a virtual screening context. J. Chem. Inf. Model. 53,            H. (2017). The power metric: a new statistically robust enrichment-type metric
    384–390. doi: 10.1021/ci300399w                                                                for virtual screening applications with early recovery capability. J. Cheminform.
Hsu, K-C., Chen, Y-F., Lin, S-R., and Yang, J-M. (2011). iGEMDOCK: a                               9:7. doi: 10.1186/s13321-016-0189-4
    graphical environment of enhancing GEMDOCK using pharmacological                           Ma, X., Jia, J., Zhu, F., Xue, Y., Li, Z., and Chen, Y. (2009). Comparative
    interactions and post-screening analysis. BMC Bioinformatics 12(Suppl. 1):S33.                 analysis of machine learning methods in ligand-based virtual screening of
    doi: 10.1186/1471-2105-12-S1-S33                                                               large compound libraries. Comb. Chem. High Throughput Screen. 12, 344–357.
Huang, N., Shoichet, B. K., and Irwin, J. J. (2006). Benchmarking sets for molecular               doi: 10.2174/138620709788167944
    docking. J. Med. Chem. 49, 6789–6801. doi: 10.1021/jm0608356                               Maia, E. H. B., Campos, V. A., dos Reis Santos, B., Costa, M. S., Lima, I. G., Greco,
Huang, S-Y., Grinter, S. Z., and Zou, X. (2010). Scoring functions and their                       S. J., et al. (2017). Octopus: a platform for the virtual high-throughput screening
    evaluation methods for protein–ligand docking: recent advances and future                      of a pool of compounds against a set of molecular targets. J. Mol. Model. 23:26.
    directions. Phys. Chem. Chem. Phys. 12, 12899–12908. doi: 10.1039/c0cp0                        doi: 10.1007/s00894-016-3184-9
    0151a                                                                                      Maithri, G, Manasa, B, Vani, S. S., Narendra, A, and Harshita, T (2016).
Hui-fang, L., Qing, S., Jian, Z., and Wei, F. (2010). Evaluation of various inverse                Computational drug design and molecular dynamic studies-a review. Int. J.
    docking schemes in multiple targets identification. J. Mol. Graph. Model. 29,                  Biomed. Data Min. 6:123. doi: 10.4172/2090-4924.1000123
    326–330. doi: 10.1016/j.jmgm.2010.09.004                                                   Martin, Y. C. (1992). 3D database searching in drug design. J. Med. Chem. 35,
Jain, A. N. (2008). Bias, reporting, and sharing: computational evaluations                        2145–2154. doi: 10.1021/jm00090a001
    of docking methods. J. Comput. Aided. Mol. Des. 22, 201–212.                               McGann, M. (2011). FRED pose prediction and virtual screening accuracy. J.
    doi: 10.1007/s10822-007-9151-x                                                                 Chem. Inf. Model. 51, 578–596. doi: 10.1021/ci100436p
Kapetanovic, I. M. (2008). Computer aided darug discovery and development:                     Meier, R., Pippel, M., Brandt, F., Sippl, W., and Baldauf, C. (2010). ParaDockS:
    in silico-chemico-biological approach. Chem. Biol. Interact. 171, 165–176.                     a framework for molecular docking with population-based metaheuristics. J.
    doi: 10.1016/j.cbi.2006.12.006                                                                 Chem. Inf. Model. 50, 879–889. doi: 10.1021/ci900467x
Kim, S., Thiessen, P. A., Bolton, E. E., Chen, J., Fu, G., Gindulyte, A., et al.               Méndez, R., Leplae, R., De Maria, L., and Wodak, S. J. (2003). Assessment
    (2016). PubChem substance and compound databases. Nucleic Acids Res. 44,                       of blind predictions of protein-protein interactions: current status of
    D1202–D1213. doi: 10.1093/nar/gkv951                                                           docking methods. Proteins Struct. Funct. Genet. 52, 51–67. doi: 10.1002/prot.
Korb, O., Stutzle, T., and Exner, T. E. (2009). PLANTS: application of ant colony                  10393
    optimization to structure-based drug design. Theor. Comput. Sci. 49, 84–96.                Meng, X-Y., Zhang, H-X., Mezei, M., and Cui, M. (2011). Molecular docking: a
    doi: 10.1007/11839088_22                                                                       powerful approach for structure-based drug discovery. Curr. Comput. Aided.
Korkmaz, S., Zararsiz, G., and Goksuluk, D. (2015). MLViS: a web tool for                          Drug Des. 7, 146–157. doi: 10.2174/157340911795677602
    machine learning-based virtual screening in early-phase of drug discovery and              Merluzzi, V., Hargrave, K., Labadia, M., Grozinger, K., Skoog, M., Wu, J.,
    development. PLoS ONE 10:e0124600. doi: 10.1371/journal.pone.0124600                           et al. (1990). Inhibition of HIV-1 replication by a nonnucleoside reverse
Kuntz, I. D., Blaney, J. M., Oatley, S. J., Langridge, R., and Ferrin, T. E. (1982).               transcriptase inhibitor. Science 250, 1411–1413. doi: 10.1126/science.1701568
    A geometric approach to macromolecule-ligand interactions. J. Mol. Biol. 161,              Montes, M., Miteva, M. A., and Villoutreix, B. O. (2007). Structure-based
    269–288. doi: 10.1016/0022-2836(82)90153-X                                                     virtual ligand screening with LigandFit: pose prediction and enrichment
Lätti, S., Niinivehmas, S., and Pentikäinen, O. T. (2016). Rocker: open source, easy-              of compound collections. Proteins Struct. Funct. Bioinforma 68, 712–725.
    to-use tool for AUC and enrichment calculations and ROC visualization. J.                      doi: 10.1002/prot.21405
    Cheminform. 8:45. doi: 10.1186/s13321-016-0158-y                                           Morris, G. M., Huey, R., Lindstrom, W., Sanner, M. F., Belew, R. K.,
Leach, A. R., Gillet, V. J., Lewis, R. A., and Taylor, R. (2010). Three-dimensional                Goodsell, D. S., et al. (2009). AutoDock4 and AutoDockTools4: automated
    pharmacophore methods in drug discovery. J. Med. Chem. 53, 539–558.                            docking with selective receptor flexibility. J. Comput. Chem. 30, 2785–2791.
    doi: 10.1021/jm900817u                                                                         doi: 10.1002/jcc.21256




Frontiers in Chemistry | www.frontiersin.org                                              16                                                      April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                               Methods in Computer-Aided Drug Design



Mugumbate, G., Mendes, V., Blaszczyk, M., Sabbah, M., Papadatos, G., Lelievre,                      Conference of the Chilean Computer Science Society (SCCC) (Arica), 1–12.
   J., et al. (2017). Target identification of Mycobacterium tuberculosis phenotypic                doi: 10.1109/SCCC.2017.8405141
   hits using a concerted chemogenomic, biophysical, and structural approach.                    Sargsyan, K., Grauffel, C., and Lim, C. (2017). How molecular size impacts RMSD
   Front. Pharmacol. 8:681. doi: 10.3389/fphar.2017.00681                                           applications in molecular dynamics simulations. J. Chem. Theory Comput. 13,
Mysinger, M. M., Carchia, M., Irwin, J. J., and Shoichet, B. K. (2012). Directory                   1518–1524. doi: 10.1021/acs.jctc.7b00028
   of useful decoys, enhanced (DUD-E): better ligands and decoys for better                      Schnecke, V., and Kuhn, L. A. (2000). Virtual screening with solvation and
   benchmarking. J. Med. Chem. 55, 6582–6594. doi: 10.1021/jm300687e                                ligand-induced complementarity. Perspect. Drug Discov. Des. 20, 171–190.
Ng, M. C. K., Fong, S., and Siu, S. W. I. (2015). PSOVina: the hybrid particle swarm                doi: 10.1023/A:1008737207775
   optimization algorithm for protein-ligand docking. J. Bioinform. Comput. Biol.                Schneider, P., Tanrikulu, Y., and Schneider, G. (2009). Self-organizing maps in drug
   13:1541007. doi: 10.1142/S0219720015410073                                                       discovery: compound library design, scaffold-hopping, repurposing. Curr. Med.
Nicholls, A. (2008). What do we know and when do we know it? J. Comput. Aided.                      Chem. 16, 258–266. doi: 10.2174/092986709787002655
   Mol. Des. 22, 239–255. doi: 10.1007/s10822-008-9170-2                                         Sci Tegic Accelrys Inc (2019). The MDL Drug Data Report (MDDR)
Nicholls, A. (2011). What do we know?: Simple statistical techniques                                database. Available online at: http://accelrys.com/products/collaborative-
   that help. Chemoinform. Comput. Chem. Biol. 672, 531–581.                                        science/databases/bioactivity-databases/mddr.html (accessed March 22, 2019).
   doi: 10.1007/978-1-60761-839-3_22                                                             Sengupta, S., and Bandyopadhyay, S. (2014). Application of support
Nunes, R. R., da Fonseca, A. L., Pinto, A. C. D. S., Maia, E. H. B., da Silva, A. M.,               vector machines in virtual screening. Int. J. Comput. Biol. 1, 56–62.
   Varotti, F. de P., et al. (2019). Brazilian malaria molecular targets (BraMMT):                  doi: 10.34040/IJCB.1.1.2012.20
   selected receptors for virtual high-throughput screening experiments. Mem.                    Shin, W. H., Heo, L., Lee, J., Ko, J., Seok, C., and Lee, J. (2011). LigDockCSA:
   Inst. Oswaldo Cruz. 114, 1–10. doi: 10.1590/0074-02760180465                                     protein-ligand docking using conformational space annealing. J. Comput.
Oglic, D., Oatley, S. A., Macdonald, S. J. F., Mcinally, T., Garnett, R., Hirst, J.                 Chem. 32, 3226–3232. doi: 10.1002/jcc.21905
   D., et al. (2018). Active search for computer-aided drug design. Mol. Inform.                 Shin, W. H., Kim, J. K., Kim, D. S., and Seok, C. (2013). GalaxyDock2: protein-
   37:1700130. doi: 10.1002/minf.201700130                                                          ligand docking using beta-complex and global optimization. J. Comput. Chem.
Ogrizek, M., Turk, S., Lešnik, S., Sosic, I., Hodošcek, M., Mirković, B., et al. (2015).           34, 2647–2656. doi: 10.1002/jcc.23438
   Molecular dynamics to enhance structure-based virtual screening on cathepsin                  Sliwoski, G., Kothiwale, S., Meiler, J., and Edward, W., Lowe, J. (2013).
   B. J. Comput. Aided. Mol. Des. 29, 707–712. doi: 10.1007/s10822-015-9                            Computational methods in drug discovery. Pharmacol. Rev. 66, 334–395.
   847-2                                                                                            doi: 10.1124/pr.112.007336
Ouyang, X., Handoko, S. D., and Kwoh, C. K. (2011). Cscore : a simple yet                        Spitzer, R., and Jain, A. N. (2012). Surflex-Dock: docking benchmarks
   effective scoring function for protein – ligand binding affinity prediction using                and real-world application. J. Comput. Aided. Mol. Des. 26, 687–699.
   modified cmac learning architecture. J. Bioinform. Comput. Biol. 9(Suppl. 1),                    doi: 10.1007/s10822-011-9533-y
   1–14. doi: 10.1142/S021972001100577X                                                          Sridhar, D. (2008). Improving access to essential medicines: how health concerns
Paixão, V. G., and Pita, S. S. R. (2016). Virtual Screening applied to search                       can be prioritised in the global governance system. Public Health Ethics 1,
   of inhibitors of trypanosoma cruzi trypanothione reductase employing the                         83–88. doi: 10.1093/phe/phn012
   Natural Products Database from Bahia state (NatProDB). Rev. Virtual Química                   Sterling, T., and Irwin, J. J. (2015). ZINC15–ligand discovery for everyone. J. Chem.
   8, 1289–1310. doi: 10.21577/1984-6835.20160093                                                   Inf. Model. 55, 2324–2337. doi: 10.1021/acs.jcim.5b00559
Park, H., Eom, J. W., and Kim, Y. H. (2014). Consensus scoring approach                          Stevens, H., and Huys, I. (2017). Innovative approaches to increase
   to identify the inhibitors of AMP-activated protein kinase α2 with virtual                       access to medicines in developing countries. Front. Med. 4:218.
   screening. J. Chem. Inf. Model. 54, 2139–2146. doi: 10.1021/ci500214e                            doi: 10.3389/fmed.2017.00218
Paul, S. M., Mytelka, D. S., Dunwiddie, C. T., Persinger, C. C., Munos, B.                       Stokes, J. M., Yang, K., Swanson, K., Jin, W., Cubillos-Ruiz, A., Donghia, N.
   H., Lindborg, S. R., et al. (2010). How to improve R&D productivity: the                         M., et al. (2020). A deep learning approach to antibiotic discovery. Cell 180,
   pharmaceutical industry’s grand challenge. Nat. Rev. Drug Discov. 9, 203–214.                    688-702.e13. doi: 10.1016/j.cell.2020.01.021
   doi: 10.1038/nrd3078                                                                          Surabhi, S., and Singh, B. (2018). Computer aided drug design: an overview. J. Drug
Pence, H. E., and Williams, A. (2010). ChemSpider: an online chemical                               Deliv. Ther. 8, 504–509. doi: 10.22270/jddt.v8i5.1894
   information resource. J. Chem. Educ. 87, 1123–1124. doi: 10.1021/ed100697w                    Talele, T. T., Khedkar, S. A., and Rigby, A. C. (2010). Successful applications of
Pereira, J. C., Caffarena, E. R., and Dos Santos, C. N. (2016). Boosting docking-                   computer aided drug discovery: moving drugs from concept to the clinic. Curr.
   based virtual screening with deep learning. J. Chem. Inf. Model. 56, 2495–2506.                  Top. Med. Chem. 10, 127–41. doi: 10.2174/156802610790232251
   doi: 10.1021/acs.jcim.6b00355                                                                 Tanchuk, V. Y., Tanin, V. O., Vovk, A. I., and Poda, G. (2016). A new,
Peterson, Y. K., Wang, X. S., Casey, P. J., and Tropsha, A. (2009). The discovery                   improved hybrid scoring function for molecular docking and scoring based
   of geranylgeranyltransferase-i inhibitors with novel scaffolds by the means                      on AutoDock and AutoDock vina. Chem. Biol. Drug Des. 87, 618–625.
   of quantitative structure-activity relationship modeling, virtual screening, and                 doi: 10.1111/cbdd.12697
   experimental validation. J. Med. Chem. 52, 83–88. doi: 10.1021/jm8013772                      Taranto, A. G., dos R., Santos, B., Costa, M. S., Campos, V. A., Lima, I. G.,
Poli, G., Martinelli, A., and Tuccinardi, T. (2016). Reliability analysis and                       et al. (2015). “Octopus: a virtual high thoughput screening plataform for
   optimization of the consensus docking approach for the development                               multi-compouds and targets,” in: XVIIISimpósio Brasileiro de Química Teórica
   of virtual screening studies. J. Enzyme Inhib. Med. Chem. 31, 167–173.                           (Pirenópolis - GO -Brasil: Editora da UnB), 266.
   doi: 10.1080/14756366.2016.1193736                                                            ten Brink, T., and Exner, T. E. (2009). Influence of protonation, tautomeric, and
Rarey, M., Kramer, B., Lengauer, T., and Klebe, G. (1996). A fast flexible                          stereoisomeric states on protein–ligand docking results. J. Chem. Inf. Model.
   docking method using an incremental construction algorithm. J. Mol. Biol. 261,                   49, 1535–1546. doi: 10.1021/ci800420z
   470–489. doi: 10.1006/jmbi.1996.0477                                                          Tietze, S., and Apostolakis, J. (2007). GlamDock: development and validation of a
Ripphausen, P., Nisius, B., and Bajorath, J. J. (2011). State-of-the-art                            new docking tool on several thousand protein-ligand complexes. J. Chem. Inf.
   in ligand-based virtual screening. Drug Discov. Today 16, 372–376.                               Model. 47, 1657–1672. doi: 10.1021/ci7001236
   doi: 10.1016/j.drudis.2011.02.011                                                             Tresadern, G., Bemporad, D., and Howe, T. (2009). A comparison of ligand based
Ruiz-Carmona, S., Alvarez-Garcia, D., Foloppe, N., Garmendia-Doval, A. B.,                          virtual screening methods and application to corticotropin releasing factor 1
   Juhos, S., Schmidtke, P., et al. (2014). rDock: a fast, versatile and open source                receptor. J. Mol. Graph. Model. 27, 860–870. doi: 10.1016/j.jmgm.2009.01.003
   program for docking ligands to proteins and nucleic acids. PLoS Comput. Biol.                 Triballeau, N., Acher, F., Brabet, I., Pin, J., and Bertrand, H. (2005).
   10:e1003571. doi: 10.1371/journal.pcbi.1003571                                                   Virtual screening workflow development guided by the “receiver operating
Ruiz-Tagle, B., Villalobos-Cid, M., Dorn, M., and Inostroza-Ponta, M.                               characteristic” curve approach. application to high-throughput docking on
   (2018). “Evaluating the use of local search strategies for a memetic                             metabotropic glutamate receptor subtype 4. J. Med. Chem. 48, 2534–2547.
   algorithm for the protein-ligand docking problem,” 2017 36th International                       doi: 10.1021/jm049092j




Frontiers in Chemistry | www.frontiersin.org                                                17                                                    April 2020 | Volume 8 | Article 343
Maia et al.                                                                                                                         Methods in Computer-Aided Drug Design



Trott, O., and Olson, A. J. (2009). AutoDock vina: improving the speed and                 Wójcikowski, M., Ballester, P. J., and Siedlecki, P. (2017). Performance of machine-
   accuracy of docking with a new scoring function, efficient optimization, and                learning scoring functions in structure-based virtual screening. Sci. Rep.
   multithreading. J. Comput. Chem. 31, 455–461. doi: 10.1002/jcc.21334                        7:46710. doi: 10.1038/srep46710
Truchon, J. F., and Bayly, C. I. (2007). Evaluating virtual screening methods: good        Wood, A., and Armour, D. (2005). The discovery of the CCR5 receptor antagonist,
   and bad metrics for the “early recognition” problem. J. Chem. Inf. Model. 47,               UK-427,857, a new agent for the treatment of HIV infection and AIDS. Progress
   488–508. doi: 10.1021/ci600426e                                                             Med Chem. 43, 239–271. doi: 10.1016/S0079-6468(05)43007-6
Tuccinardi, T., Poli, G., Romboli, V., Giordano, A., and Martinelli, A. (2014).            Xia, J., Feng, B., Shao, Q., Yuan, Y., Wang, X. S., Chen, N., et al.
   Extensive consensus docking evaluation for ligand pose prediction and virtual               (2017). Virtual screening against phosphoglycerate kinase 1 in quest of
   screening studies. J. Chem. Inf. Model. 54, 2980–2986. doi: 10.1021/ci500424n               novel apoptosis inhibitors. Molecules 22:1029. doi: 10.3390/molecules22
Verdonk, M. L., Cole, J. C., Hartshorn, M. J., Murray, C. W., and Taylor, R. D.                061029
   (2003). Improved protein-ligand docking using GOLD. Proteins Struct. Funct.             Yuriev, E., and Ramsland, P. A. (2013). Latest developments in molecular docking:
   Genet. 52, 609–623. doi: 10.1002/prot.10465                                                 2010-2011 in review. J. Mol. Recognit. 26, 215–239. doi: 10.1002/jmr.2266
Verschueren, E., Vanhee, P., Rousseau, F., Schymkowitz, J., and Serrano, L. (2013).        Zhao, W., Hevener, K. E., White, S. W., Lee, R. E., and Boyett, J. M. (2009). A
   Protein-peptide complex prediction through fragment interaction patterns.                   statistical framework to evaluate virtual screening. BMC Bioinform. 10:225.
   Structure 21, 789–797. doi: 10.1016/j.str.2013.02.023                                       doi: 10.1186/1471-2105-10-225
Vilar, S., Cozza, G., and Moro, S. (2008). Medicinal chemistry and the                     Zhao, Y., and Sanner, M. F. (2007). FLIPDock: docking flexible ligands
   molecular operating environment (MOE): application of QSAR and                              into flexible receptors. Proteins Struct. Funct. Bioinforma 68, 726–737.
   molecular docking to drug discovery. Curr. Top. Med. Chem. 8, 1555–1572.                    doi: 10.1002/prot.21423
   doi: 10.2174/156802608786786624                                                         Zilian, D., and Sotriffer, C. A. (2013). SFCscoreRF: a random forest-based scoring
von Korff, M., Freyss, J., and Sander, T. (2009). Comparison of ligand- and                    function for improved affinity prediction of protein-ligand complexes. J. Chem.
   structure-based virtual screening on the DUD data set. J. Chem. Inf. Model. 49,             Inf. Model. 53, 1923–1933. doi: 10.1021/ci400120b
   209–231. doi: 10.1021/ci800303k                                                         Zsoldos, Z., Reid, D., Simon, A., Sadjad, S. B., and Johnson, A. P. (2007). eHiTS:
von Wartburg, A., and Traber, R. (1988). 1 cyclosporins, fungal metabolites                    a new fast, exhaustive flexible ligand docking system. J. Mol. Graph. Model. 26,
   with immunosuppressive activities. Prog. Med. Chem. 25, 1–33.                               198–212. doi: 10.1016/j.jmgm.2006.06.002
   doi: 10.1016/S0079-6468(08)70276-5
Wang, T., Wu, M., Chen, Z., Chen, H., Lin, J., and Yang, L. (2015). Fragment-based         Conflict of Interest: The authors declare that the research was conducted in the
   drug discovery and molecular docking in drug design. Curr. Pharm. Biotechnol.           absence of any commercial or financial relationships that could be construed as a
   16, 11–25. doi: 10.2174/1389201015666141122204532                                       potential conflict of interest.
Ward, W. H. J., Cook, P. N., Slater, A. M., Davies, D. H., Holdgate, G.
   A., and Green, L. R. (1994). Epidermal growth factor receptor tyrosine                  The handling editor declared a past co-authorship with the author LA.
   kinase. Investigation of catalytic mechanism, structure-based searching
   and discovery of a potent inhibitor. Biochem. Pharmacol. 48, 659–666.                   Copyright © 2020 Maia, Assis, de Oliveira, da Silva and Taranto. This is an open-
   doi: 10.1016/0006-2952(94)90042-6                                                       access article distributed under the terms of the Creative Commons Attribution
Willett, P. (2006). Similarity-based virtual screening using 2D fingerprints. Drug         License (CC BY). The use, distribution or reproduction in other forums is permitted,
   Discov. Today 11, 1046–1053. doi: 10.1016/j.drudis.2006.10.005                          provided the original author(s) and the copyright owner(s) are credited and that the
Wishart, D. S., Feunang, Y. D., Guo, A. C., Lo, E. J., Marcu, A., Grant, R., et al.        original publication in this journal is cited, in accordance with accepted academic
   (2018). DrugBank 5.0: a major update to the DrugBank database for 2018.                 practice. No use, distribution or reproduction is permitted which does not comply
   Nucleic Acids Res. 46, 1074–1082. doi: 10.1093/nar/gkx1037                              with these terms.




Frontiers in Chemistry | www.frontiersin.org                                          18                                                    April 2020 | Volume 8 | Article 343
