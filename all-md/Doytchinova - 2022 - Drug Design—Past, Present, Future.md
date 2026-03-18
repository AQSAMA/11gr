              molecules
Editorial
Drug Design—Past, Present, Future
Irini Doytchinova


                                          Drug Design and Bioinformatics Lab, Faculty of Pharmacy, Medical University of Sofia, 1000 Sofia, Bulgaria;
                                          idoytchinova@pharmfac.mu-sofia.bg


                                          Abstract: Drug design is a complex pharmaceutical science with a long history. Many achievements
                                          have been made in the field of drug design since the end of 19th century, when Emil Fisher suggested
                                          that the drug–receptor interaction resembles the key and lock interplay. Gradually, drug design has
                                          been transformed into a coherent and well-organized science with a solid theoretical background
                                          and practical applications. Now, drug design is the most advanced approach for drug discovery. It
                                          utilizes the innovations in science and technology and includes them in its wide-ranging arsenal of
                                          methods and tools in order to achieve the main goal: discovery of effective, specific, non-toxic, safe
                                          and well-tolerated drugs. Drug design is one of the most intensively developing modern sciences
                                          and its progress is accelerated by the implication of artificial intelligence. The present review aims to
                                          capture some of the most important milestones in the development of drug design, to outline some of
                                          the most used current methods and to sketch the future perspective according to the author’s point of
                                          view. Without pretending to cover fully the wide range of drug design topics, the review introduces
                                          the reader to the content of Molecules’ Special Issue “Drug Design—Science and Practice”.

                                          Keywords: drug design; drug discovery and development; QSAR; molecular docking; molecular
                                          dynamics; virtual screening; artificial intelligence




                                          1. Introduction
         
                                        A drug is a foreign molecule that affects biological processes and is used to prevent,
Citation: Doytchinova, I. Drug            diagnose or treat a disease [1]. Drugs can be of natural origin or produced synthetically.
Design—Past, Present, Future.             The ideal drug should have a specific action, be safe, non-toxic, without side effects or as
Molecules 2022, 27, 1496.                 few as possible, be chemically and metabolically stable, be synthetically feasible, be soluble
https://doi.org/10.3390/                  in water in therapeutic concentrations in order to avoid precipitation in the blood stream,
molecules27051496                         be soluble in lipids as well, in order to be able to cross the lipid membranes and distribute
Received: 20 February 2022
                                          around the body, and finally, be a unique molecule [2,3].
Accepted: 21 February 2022
                                               In order to exert their effects, drugs interact with specific targets in the human body.
Published: 23 February 2022
                                          As a result of these interactions, two types of effects are produced: effects of the drug on the
                                          human body, and effects of the human body on the drug. These effects are considered by
Publisher’s Note: MDPI stays neutral
                                          Pharmacodynamics and Pharmacokinetics, respectively. [4]. Pharmacodynamics focuses
with regard to jurisdictional claims in
                                          on the mechanisms of drug action, the relationships between drug concentration and
published maps and institutional affil-
                                          effect, and the adverse reactions. Pharmacokinetics studies the absorption, distribution,
iations.
                                          metabolism and excretion of the drug over time, the so-called ADME processes or ADME
                                          properties of drugs.
                                               The process of drug discovery and development consists of three main stages: drug
Copyright:     © 2022 by the author.
                                          discovery, preclinical development and clinical trials. The drug discovery starts with the
Licensee MDPI, Basel, Switzerland.        finding of a hit molecule. A hit is a molecule that elicits a desired activity in a screening
This article is an open access article    assay [5,6]. Then, the structure of this molecule is optimized in terms of improving affinity
distributed under the terms and           and selectivity, reducing toxicity, improving water and lipid solubility, improving ADME
conditions of the Creative Commons        properties in general and converting the hit molecule into a lead molecule. The further
Attribution (CC BY) license (https://     optimization of the lead molecule delivers the drug candidate. Next, the preclinical studies
creativecommons.org/licenses/by/          are focused on clarifying the mode of action of the drug candidate, its pharmacokinetics
4.0/).                                    in animals such as bioavailability, toxic metabolites, if any, routes of excretion, efficacy on



Molecules 2022, 27, 1496. https://doi.org/10.3390/molecules27051496                                         https://www.mdpi.com/journal/molecules
                           optimization of the lead molecule delivers the drug candidate. Next, the preclinical stud-
                           ies are focused on clarifying the mode of action of the drug candidate, its pharmacokinet-
Molecules 2022, 27, 1496   ics in animals such as bioavailability, toxic metabolites, if any, routes of excretion, efficacy 2 of 9
                           on animals, drug formulation and stability tests of this formulation. The clinical trials are
                           the longest and the most expensive stage of the process, consisting of three phases. In the
                           first phase, up to 100 healthy volunteers are involved. The aim of this phase is to evaluate
                                   animals, drug formulation and stability tests of this formulation. The clinical trials are the
                           the safety of the drug on human, its pharmacokinetics in the human body and immediate
                                   longest and the most expensive stage of the process, consisting of three phases. In the first
                           side effects if there are any. In the second phase, the drug is administered to several hun-
                                   phase, up to 100 healthy volunteers are involved. The aim of this phase is to evaluate the
                           dred patients
                                   safety ofsuffering
                                              the drugfrom   the target
                                                        on human,         disease. At this phase,
                                                                      its pharmacokinetics       in thethe  efficacy
                                                                                                         human     bodyof and
                                                                                                                          the drug   and side
                                                                                                                                immediate
                           its short-term    safety are tested. In the   third phase,   several    thousand    patients    from
                                   effects if there are any. In the second phase, the drug is administered to several hundred     several
                           clinicalpatients
                                    centres suffering
                                              around the   world
                                                         from  theare   involved.
                                                                    target  disease.TheAtaim   ofphase,
                                                                                            this   this phase   is to collect
                                                                                                           the efficacy        sufficient
                                                                                                                           of the  drug and its
                           data for   the efficacy  and  safety of the   drug.  If the drug    passes   this phase
                                   short-term safety are tested. In the third phase, several thousand patients from  successfully,    it isseveral
                           ready for   registration  and   marketing.
                                   clinical centres around the world are involved. The aim of this phase is to collect sufficient
                                 However,     theefficacy
                                   data for the   surveillance   of theof
                                                           and safety     drug   does not
                                                                           the drug.         stop
                                                                                        If the     here.
                                                                                                drug      The drug
                                                                                                       passes          continues
                                                                                                                this phase          to be it is
                                                                                                                              successfully,
                           observed    for safety  and  side effects.  This
                                   ready for registration and marketing.     last  phase  is known     as a  post-marketing      surveil-
                           lance and itHowever,
                                          is practically
                                                     the endless,  it continues
                                                          surveillance              until does
                                                                          of the drug     the drugnot is on the
                                                                                                       stop       market.
                                                                                                              here.  The drug continues to
                                 be observed for safety and side effects. This last phase is known as a post-marketing
                           2. Drugs Are High and it is
                                 surveillance Value-Added     Products
                                                       practically endless, it continues until the drug is on the market.
                                 The pharmaceutical industry is one of the most successful businesses in the world. It
                                  2. Drugs
                           is affected         Areby
                                         neither    High     Value-Added
                                                        financial   crises nor Products
                                                                                  by political ones, because sick people always
                           exist, and The
                                        unfortunately,      their number
                                               pharmaceutical                increases
                                                                    industry is          during
                                                                                   one of the     crises. If
                                                                                               most           we look at
                                                                                                      successful           the in
                                                                                                                    businesses financial
                                                                                                                                      the world.
                           reportsItof
                                     is5 of
                                        affected   neither
                                             the top 10   Bigby   financial
                                                               Pharma         crises nor by
                                                                          companies          political
                                                                                        (Pfizer, GSK, ones,     becauseand
                                                                                                       Roche, Sanofi      sick people
                                                                                                                              Novartis)always
                           for theexist,  and
                                    last 10     unfortunately,
                                              years, we    can seetheir    number
                                                                     several    quiteincreases
                                                                                      interestingduring
                                                                                                    facts crises.
                                                                                                           (FigureIf1)
                                                                                                                     we[7].
                                                                                                                         look
                                                                                                                            Theatcost
                                                                                                                                    the of
                                                                                                                                        financial
                                  reports   of  5 of  the top  10  Big  Pharma     companies   (Pfizer, GSK,    Roche,
                           goods sold is only 23% of the total income of the companies, on average. Almost half of      Sanofi   and   Novartis)
                                  for the
                           the income       last is
                                         (43%)    10spent
                                                      years,onwe   can see
                                                                selling,     several
                                                                          general   andquite interesting expenses.
                                                                                         administrative     facts (Figure   1) [7].16%
                                                                                                                       In total,     Theofcost of
                                  goods
                           the total       soldisis only
                                      income               23% ofinthe
                                                   reinvested            total and
                                                                     research  income of the   companies,
                                                                                      development,     whichonisaverage.    Almost
                                                                                                                  significantly       half of the
                                                                                                                                  higher
                                  income
                           than the   average(43%)   is of
                                                 value  spent7%onforselling,
                                                                      other general    andThus,
                                                                             businesses.    administrative
                                                                                                   drugs areexpenses.
                                                                                                                definitelyIn total,   16% of the
                                                                                                                            high-value-
                           addedtotal    income
                                   products.       is net
                                                 The   reinvested
                                                            incomeinis 18%.
                                                                        research   andputs the
                                                                                 This   development,
                                                                                                 pharmawhich     is in
                                                                                                            industrysignificantly    higher than
                                                                                                                          the top three
                                  the  average    value   of  7%  for
                           most profitable industries in the world.    other  businesses.   Thus,  drugs    are definitely  high-value-added
                                  products. The net income is 18%. This puts the pharma industry in the top three most
                                  profitable industries in the world.




                                  Figure 1. Average costs for five Big Pharma companies (Pfizer, GSK, Roche, Sanofi and Novartis)
                           Figureover
                                  1. Average     costs
                                       the last 10     foraccording
                                                   years,  five Big to
                                                                    Pharma     companies
                                                                       their financial      (Pfizer,
                                                                                       reports       GSK,
                                                                                               published inRoche,
                                                                                                            FactSet Sanofi and [7].
                                                                                                                    fundamentals
                           Novartis) over the last 10 years, according to their financial reports published in FactSet
                           fundamentalsThe[7].
                                             cost of developing a drug increases exponentially—it doubles every 10 years.
                                 It has been estimated that the cost of a new drug is around USD 2.6 billion in average
                                The  cost[8].
                                 (2013)   of developing     a drug increases
                                              The cost of biologics             exponentially—it
                                                                       is especially   high—proteins,doubles   every 10
                                                                                                        monoclonal       years. It diag-
                                                                                                                       antibodies,
                           has been estimated     that the cost of
                                 nostic products and vaccines [9]. a new   drug  is around   USD   2.6 billion in average  (2013)
                                       Why the process of drug discovery and development is so expensive? One of the
                                 possible answers is because of its low efficiency. From ten thousand synthesised and tested
                                 compounds, around 100 show some activity and safety, 10 of them enter the clinical trials
                                 and only 1 is approved for medical use [2]. Recent studies show that the initial number
                                 of tested compounds even passes one million [10]. Additionally, this process takes up to
Molecules 2022, 27, 1496                                                                                             3 of 9




                           12 years. However, as with the COVID-19 vaccines last year, we have seen that the time for
                           drug development can be significantly reduced.
                                Drug discovery and development is a high-risk business. In average, 7 out of 10 projects
                           are cancelled preliminary because of different reasons [11]. The main reason is the lack
                           of efficacy, i.e., the drug is effective on animals but when administered to humans the
                           therapeutic effect is absent or is negligibly small [12]. The second main reason in the past
                           was the pharmacokinetics of the new drug—low bioavailability, toxic metabolites, short
                           or extremely long half-lives. However, during the last 20 years many in silico tools and
                           models have been developed to assess the physicochemical and ADME properties of drug
                           candidates during the experimental stage and the attrition rate due to decreases in phar-
                           macokinetics from 39% in the past [13] to the current negligible 1% [11]. Animal toxicity,
                           adverse reactions, commercial and other issues are among the other attrition reasons.
                                Based on the reasons described above, it is obvious that drugs are high-value-added
                           products and the new drugs are highly expensive. Unfortunately, even nowadays drugs
                           are non-affordable products for most people on this planet.

                           3. Drug Discovery
                                 There are different approaches for drug discovery. The oldest one is by serendipity.
                           Serendipity means discovery by chance—trial and error. There are many examples in
                           the history of pharmacy for drugs discovered by serendipity [14], starting with the most
                           popular—the story about penicillin, a drug which saved millions of lives during the Second
                           World War and for which Fleming, Florey and Chain received the Nobel Prize in 1945.
                           This drug is still in use. Chlordiazepoxide, the first benzodiazepine, was also discovered
                           by serendipity. In the 1930s, Leo Sternbach from the University in Cracow synthesized
                           several heptoxdiazines in order to develop synthetic dyes. Cyclosporin was testing as an
                           anti-tubercular antibiotic but became the first immunosuppressive drug that changed the
                           science and practice of organ transplantation [15]. Additionally, the latest story is about
                           sildenafil (Viagra), which was developing as an antihypertensive drug but is becoming
                           one of the best-selling drugs ever, leading to an entirely new pharmacological group in
                           modern pharmacology.
                                 Another approach for drug discovery is by chemical modifications of known drugs
                           or natural products [2,16]. Aspirin was discovered by chemical modification [17]. The
                           natural product salicylic acid was acetylated in order to increase the stability and reduce
                           the irritating effect on stomach mucosa. Small chemical modifications lead to improved
                           therapeutic profiles in drugs of different generations. For example, ranitidine is a chemical
                           modification of cimetidine with higher potency and prolonged half-life [18], pindolol
                           originates from propranolol but avoids the first-pass effect in the liver and shows a higher
                           degree of bioavailability [19].
                                 Screening of databases, virtually or by high throughput (HTS) assays, is another way
                           to discover new drugs [20–22]. The first sulphonamide drug Prontosil was discovered by
                           random in vitro screening, when a great number of colorants were screened for antibacterial
                           activity [2,23]. Paclitaxel, a novel anti-tumour agent, was discovered by HTS as well [24].
                                 Nowadays, the most advanced method for drug discovery is the rational drug de-
                           sign [3,25]. This is the smartest and the cheapest approach of drug discovery. Drug design
                           begins with an identification of a biological target (a biomacromolecule involved in the
                           disease). Then, a ligand interacting with this macromolecule, known as a hit molecule, has
                           to be discovered. It follows an iterative process of structure optimization until a compound
                           is derived with optimal affinity, selectivity, non-toxicity, solubility, permeability, bioavail-
                           ability, etc., properties which are needed for a molecule to become a drug [3]. There are
                           two main approaches in drug design: ligand-based and structure-based [26]. When the
                           structure of the target macromolecule is unknown, the structure of the ligand is designed
                           and optimised based on the relationship between structure and activity. In the structure-
                           based drug design, the 3D structure of the target macromolecule is known and the ligand is
Molecules 2022, 27, 1496                                                                                          4 of 9




                           designed to be complementary to the binding site on the macromolecule. Complementarity
                           means a steric, electrostatic and hydrophobic fit between the ligand and the target.

                           4. Drug Design—Historical Notes
                                 There were several major achievements in the science of drug design that made it the
                           main approach in the current and the future drug discovery [2]. The first of them is the
                           understanding of drug–receptor recognition. In the early 1890s, Emil Fisher compared the
                           drug–receptor interaction to the key and lock interplay. He considered that both the drug
                           and the receptor interact as solid bodies without changing their conformations. Lately,
                           Daniel Koshland suggested that both molecules do undergo conformational changes during
                           interaction and adopt the most suitable conformation in order to connect each other. This
                           hypothesis has been proven many times by X-ray structures and in silico simulations and
                           now it is known that ligands indeed change their conformations during the interaction and
                           adopt conformations that optimally fit the contact surfaces.
                                 The target macromolecule is an internal molecule which is involved in the disease.
                           Affecting the functions of target macromolecule could change the etiology of the disease,
                           the pathophysiology or simply improve the symptoms. Of the 20,000 protein-coding
                           genes in the human genome, about 3 000 have been estimated to be part of the so-called
                           druggable genome or druggable proteins [27]. These are proteins that have the ability to
                           bind drug-like molecules. Oprea et al. [28] divided the whole proteome into four groups
                           according to the target development level, i.e., how much we know about a given protein
                           (Figure 2). Clinically known targets include macromolecules linked to at least one approved
                           drug. Theirnumber is 659, i.e., 3% of the human proteome. Of them, 25% are enzymes,
                           21% are ion channels, 16% are gamma-protein-coupled receptors, 9% are different types
                           of kinases, 4% are transporter proteins, 3% are nuclear receptors and the remaining 22%
                           include other protein families and orphan receptors. Chemically known targets include
                           proteins known to bind with high potency small molecules that are not yet drugs. They
                           constitute 6% of the human proteome. Biologically known targets refer to proteins that
                           have a link to any disease but have not been studied for binding to small molecules. More
                           than half of the human proteome (53%) belongs here. The “dark” targets include the
                           unstudied proteins. They are 38% of the whole proteome. Obviously, there is a huge field
                           for future discoveries. Since 2014, there has been an initiative funded by the NIH aiming
                           to illuminate the druggable genome. All new data discovered are collected on the Pharos
                           website (pharos.nih.gov, accessed on 20 February 2022) [29].
                                 The 3D structures of proteins are resolved by X-ray crystallography, NMR spectroscopy
                           and more recently by the modern cryogenic electron microscopy, and collected in the
                           Protein Data Bank (PDB). PDB currently contains more than 180 thousand structures [30].
                           Most of them are single proteins, in apo-form, without a ligand. However, some of
                           them are in complexes with ligands and this information is more valuable. It locates the
                           protein-binding site.
                                 The major achievement in the modern drug design is the development of in silico
                           modelling technologies, applied for virtual screening, compound design, energy calcula-
                           tions, SAR and QSAR analysis, ADME modelling, modelling of drug–target interactions.
                           In order to be applied all these advanced technologies, the molecular structure should be
                           encoded numerically [31]. The encoded structures can be analysed, searched, visualized
                           and compared with other structures. The structures could be encoded by binary strings,
                           smiles strings, 2D graphs and 3D structures. The 3D molecular modelling and visualisation
                           also are considered among the greatest achievements in drug design technologies.
                                 The molecular properties also should be encoded. Different types of descriptors have
                           been developed over the years. The 1D descriptors are derived from the 1D structure such
                           as element composition and molecular weight. The 2D descriptors are generated from the
                           molecular graph such as the number of hydrogen bond acceptors and donors, the partition
                           coefficients logP and logD, water solubility, etc. The 3D descriptors are extracted from the
                           3D structures. These are molecular surface area or polar surface area, molecular volume,
   Molecules 2022, 27, 1496                                                                                                                    5 of 9




                                      etc. Carracedo-Reboredo et al. define 4D descriptors, providing information about the
                                      interactions between ligands and protein-binding sites [32]. Apart from single numbers,
Molecules 2022, 27, x FOR PEER REVIEW                                                                               5 of 10
                                      descriptors could be composed of several numbers. These are the descriptor sets which
                                      describe a complex property or a set of properties.




                                   Figure 2. The human druggable proteome divided according to the target development level [28].
                                   Clinically
                              Figure           known druggable
                                       2. The human   targets includes  proteins
                                                                   proteome       linked
                                                                             divided      to at leasttoone
                                                                                        according       theapproved   drug. Chemically
                                                                                                            target development            known
                                                                                                                                  level [28].
                                   targets  includes proteins  known   to bind  with  high   potency   small  molecules  that are
                              Clinically known targets includes proteins linked to at least one approved drug. Chemically known    not yet drugs.
                                   Biologically  known  targets refer to proteins  that have  a link  to any disease but have
                              targets includes proteins known to bind with high potency small molecules that are not yet drugs.not  been studied
                                   for binding
                              Biologically      to small
                                             known       molecules.
                                                    targets refer to The  “dark”
                                                                    proteins       proteome
                                                                             that have         includes
                                                                                         a link to any the    unstudied
                                                                                                         disease but     proteins.
                                                                                                                     have not been studied
                              for binding to small molecules. The “dark” proteome includes the unstudied proteins.
                                        Once there is a quantitative description of a set of structures and a quantitative mea-
                                   surement
                                    The major  of achievement
                                                  their activitiesinsuch
                                                                      the as   IC50 , EC
                                                                            modern       50 , Kd
                                                                                       drug      , etc., is
                                                                                              design      then
                                                                                                            thedifferent    types of quantitative
                                                                                                                  development          in silico
                                   analyses   can   be applied.    Corwin     Hansch    conducted       this
                              modelling technologies, applied for virtual screening, compound design, energy  for  the  first time incalcula-
                                                                                                                                         1964 when
                                   correlating   the  antimicrobial    activity   of penicillin    derivatives
                              tions, SAR and QSAR analysis, ADME modelling, modelling of drug–target interactions. with   descriptors     relating to
                                   the to be
                              In order hydrophobic
                                               appliedand     electronic
                                                          all these        properties of
                                                                     advanced              the
                                                                                  technologies, molecules
                                                                                                    the         [33]. The
                                                                                                           molecular        correlations
                                                                                                                        structure           between
                                                                                                                                    should be
                                   molecular
                              encoded           descriptors
                                         numerically     [31].ofThe
                                                                  a series
                                                                     encodedof compounds
                                                                                 structures canand betheir   activities are
                                                                                                          analysed,           assigned
                                                                                                                        earched,          as Quanti-
                                                                                                                                   visualized
                              andtative   Structure
                                    compared     withActivity    Relationships
                                                       other structures.            (QSAR). Corwin
                                                                              The structures     could be  Hansch
                                                                                                              encoded (1918–2011)
                                                                                                                          by binary  is strings,
                                                                                                                                         considered
                                   the father  of  drug  design    [34].
                              smiles strings, 2D graphs and 3D structures. The 3D molecular modelling and visualisa-
                              tion also Lately,   in the analyses
                                         are considered     among the have    been involved
                                                                           greatest   achievementsmethodsin drugsuch   as principal
                                                                                                                    design              component
                                                                                                                             technologies.
                                   analysis  [35]  and  partial  least  squares   [36].  Chemometrics         evolved
                                    The molecular properties also should be encoded. Different types of descriptors have into  chemoinformatics
                              beenincluding
                                     developed molecular
                                                  over the modelling,
                                                             years. The 1D chemical    information
                                                                               descriptors    are derivedand tools
                                                                                                               from and    algorithms
                                                                                                                      the 1D   structuretosuchhandle
                              as element composition and molecular weight. The 2D descriptors are generated from the At
                                   the enormous      amount    of data   coming    from  the   combinatorial       chemistry    and   HTS    [37].
                                   the same
                              molecular       time,
                                           graph      bioinformatics
                                                    such  as the number   alsoofemerged
                                                                                 hydrogen   tobond
                                                                                               organise     and analyse
                                                                                                      acceptors               biological
                                                                                                                    and donors,             data, the
                                                                                                                                     the parti-
                                   amount    of which   increased    dramatically,     especially    after   deciphering
                              tion coefficients logP and logD, water solubility, etc. The 3D descriptors are extracted from  the  human     genome.
                                   Nowadays, the structure–activity relationships are analysed by machine learning methods
                              the 3D structures. These are molecular surface area or polar surface area, molecular vol-
                                   such as random forest, decision trees, neural networks, k nearest neighbours, etc. [38,39].
                              ume, etc. Carracedo-Reboredo et al. define 4D descriptors, providing information about
                                   Many authors classify these methods as “black box” methods because they are not able to
                              the interactions between ligands and protein-binding sites [32]. Apart from single num-
                                   distinguish immediately between relevant and irrelevant for the activity descriptors as the
                              bers, descriptors could be composed of several numbers. These are the descriptor sets
                                   regression methods do [39]. However, they are very good in predictions and classifications,
                              which describe a complex property or a set of properties.
                                   significantly better than the statistical analyses and regression models. Both types of
                                    Once there is a quantitative description of a set of structures and a quantitative meas-
                                   methods do not replace each other, nor contradict. They are complimentary and most
                              urement of their activities such as IC50, EC50, Kd, etc., then different types of quantitative
                                   effective when are used in combination.
                              analyses can be applied. Corwin Hansch conducted this for the first time in 1964 when
                              correlating
                                   5.       the Methods
                                      Current    antimicrobial     activity
                                                             for Drug        of penicillin derivatives with descriptors relating to
                                                                         Design
                              the hydrophobic and electronic properties of the molecules [33]. The correlations between
                                        Currently, artificial intelligence (AI) has invaded drug discovery in all aspects of this
                              molecular descriptors of a series of compounds and their activities are assigned as Quan-
                                   process [40–42]. In drug design, AI is used to predict the 3D structure of proteins, drug–
                              titative Structure
                                   protein          Activity
                                            interactions   andRelationships
                                                                 drug activity,(QSAR).
                                                                                   constructs Corwin
                                                                                                molecules Hansch    (1918–2011)
                                                                                                                de novo.            is consid- AI
                                                                                                                            In pharmacology,
                              ered the father of drug design [34].
                                    Lately, in the analyses have been involved methods such as principal component
                              analysis [35] and partial least squares [36]. Chemometrics evolved into chemoinformatics
                              including molecular modelling, chemical information and tools and algorithms to handle
                              the enormous amount of data coming from the combinatorial chemistry and HTS [37]. At
Molecules 2022, 27, 1496                                                                                             6 of 9




                           is used to design specific molecules as well as multitarget drugs. In chemical synthesis, AI
                           is able to design synthetic route, to predict reaction yield, to clarify reaction mechanisms.
                           AI is quite good at repurposing old drugs to new therapeutic targets. Undoubtedly, AI
                           is irreplaceable in drug screening for predicting toxicity, bioactivity, ADME properties,
                           physicochemical properties, etc.
                                 Among the most popular AI platforms used in drug design is the SwissDrugDesign
                           system developed by the Swiss Institute of Bioinformatics [43]. The platform is freely
                           accessible via the Expasy portal (https://www.expasy.org, accessed on 20 February 2022)
                           and consists of several modules: molecular docking (SwissDock) [44], pharmacokinetics
                           and drug likeness prediction (SwissADME) [45], virtual screening (SwissSimilarity) [46],
                           lead optimisation (SwissBioisostere) [47] and target prediction of small molecules (Swis-
                           sTargetPrediction) [48].
                                 AlphaFold is the first computational method for predicting the 3D protein structute
                           based solely on its amino acid sequence developed by DeepMind and EMBL-EBI [49].
                           AlphaFold incorporates a neural network architecture trained on PDB by implicating
                           evolutionary, physical and geometric constraints of protein structures. A recent CASP14
                           assessment shows that AlphaFold demostrates the most accurate prediction of 3D protein
                           structures with median backbone RMSD = 0.96 Å [49].
                                 Merck’s Synthia (enhanced Chematica) proposes possible synthesis routes for a given
                           compound. The AI tool allows by customizing the search parameters such as rules, filters,
                           scoring functions and stop conditions to generate several synthetic pathways for a molecule
                           of interest. Klucznik et al. used Chematica to design the synthetic routes of 8 known
                           compounds and then experimentally tested them. Yield improvements and cost saving
                           over previous approaches have been observed for all compounds [50].
                                 Cyclica’s Ligand Express finds possible protein targets for a given small molecule.
                           Opposite to screening a database of small molecules to find the proper ligand for a given
                           protein, this cloud-based platform screens the human proteome in order to find the proper
                           target protein or proteins for a given small molecule [51].
                                 AstraZeneca’s AI platform for de novo design of small molecules, named REINVENT
                           is able to generate small molecules that satisfy a diverse set of criteria defined by the
                           use [52]. It is an open-source Python application and the code is freely available at https:
                           //github.com/MolecularAI/Reinvent (accessed on 20 February 2022) for downloading.
                                 Many other AI tools and platforms for drug discovery and development are available
                           in the web and new ones are inconstantly appearing. The detailed presentation of all of
                           them is out of the scope of the current review but they are analysed and compared in
                           several good reviews [40–42,52–55].
                                 The data visualization is of great importance for drug design. Here, among the great
                           achievements are the techniques of molecular dynamics and molecular docking. Both of
                           them were possible because of the invention of molecular mechanics [56]. The molecular
                           mechanics is based on a set of empirical energy functions called a force field. The force field
                           is able to compute the conformational energy of the system, consisting of several terms
                           such as bond stretch energy term, bond angle energy term, torsional energy, van der Waals
                           interactions, intramolecular as well as intermolecular interactions, electrostatic interactions
                           and hydrogen bond formation [57].
                                 Molecular dynamics (MD) is a method for simulating the movements of molecules and
                           their interactions in different media based on the force field [58]. MD provides information
                           that cannot be obtained by any experimental method for 3D structure resolution such
                           as crystallography, spectroscopy and microscopy. These methods give a snapshot of the
                           ligand-protein complex, whereas MD mimics the movements of the molecules and their
                           interactions over time.
                                 Molecular docking predicts the mode of binding between two molecules, the mutual
                           orientation of the molecules, the conformation of each molecule and estimates the energy of
                           the complex. The lower is the energy, the more stable the complex. Through docking-based
                           virtual screening, hit structures can be identified among huge datasets binding to a given
Molecules 2022, 27, 1496                                                                                                             7 of 9




                                  binding site [20]. Another type of virtual screening is pharmacophore-based screening [59].
                                  The pharmacophore is a 3D ensample of functional groups in the active molecules necessary
                                  for binding to a given receptor. For the best performance, both approaches for virtual
                                  screening are complimentarily used [59,60].
                                       The cherry-top of the automation and current application of artificial intelligence
                                  in drug design are the robots Adam and Eve, constructed by Ross King and Stephen
                                  Oliver from the University of Manchester. Adam was constructed to run microbiological
                                  experiments, analyse the results itself, define hypotheses, design experiments to test these
                                  hypotheses and repeat this cycle until a validated hypothesis is derived [61]. Eve is a more
                                  advanced robot. She is able to screen experimentally thousands of compounds per day, to
                                  discover specific hits, to engineer a specific cell line to test the hits and then to optimize
                                  their structures to deliver lead compounds [62].

                                  6. Future Trends in Drug Design
                                        Any advance in science and technology finds immediately its application in medicine,
                                  in pharmacy, in drug discovery and development. Investments in drug design are worth-
                                  while because as better is designed a given drug candidate during the experimental stage,
                                  as less likely is for the drug to fail in the late stages where the tests are more expensive,
                                  especially in the clinical trials. The COVID pandemic forced us to rethink how to accelerate
                                  the timelines of discovery and development of drugs and vaccines. New, effective, and less
                                  costly methods for drug discovery are required and AI has the potential to provide them.
                                  AI is able to gather and analyse large amounts of data in a short time, to select appropriate
                                  targets and complimentary ligands, to design tests and to perform them. The ultimate goal
                                  of the future drug design is to be able to design and develop a specific, non-toxic, effective
                                  and patient-tailored drug over a period of several hours. Although this goal seems fantastic
                                  at the moment, it is completely achievable in the near future.

                                  Acknowledgments: The work of the Drug Design and Bioinformatics Lab, part of the Centre of
                                  Excellence for Informatics and ICT, is supported by the Science and Education for Smart Growth
                                  Operational Program and co-financed by the European Union through the European Structural and
                                  Investment funds (Grant No BG05M2OP001-1.001-0003).
                                  Conflicts of Interest: The author declares no conflict of interest. The funder had no role in the design
                                  of this review; in the collection, analyses, or interpretation of data; in the writing of the manuscript,
                                  or in the decision to publish it.

References
1.    Drugs@FDA Glossary of Terms; US Food & Drug Administration: Silver Spring, MD, USA, 2022.
2.    Molecular Conceptor Learning Series; Synergix Ltd.: Singapore, 2012.
3.    Young, D.C. (Ed.) Properties that make a molecule a good drug. In Computational Drug Design; John Wiley & Sons, Inc.: Hoboken,
      NJ, USA, 2009; pp. 9–39.
4.    Rowland, M.; Tozer, T.N. (Eds.) Fundamental concepts and terminology. In Clinical Pharmacokinetics and Pharmacodynamics,
      4th ed.; Lippincott Williams & Wilkins: Baltimore, MD, USA, 2011; pp. 17–45.
5.    Sinha, S.; Vohora, D. (Eds.) Drug discovery and development: An overview. In Pharmaceutical Medicine and Translational Clinical
      Research; Elsevier Inc.: Amsterdam, The Netherlands, 2018.
6.    Hughes, J.P.; Rees, S.; Kalindjian, S.B.; Philpott, K.L. Principles of early drug discovery. Br. J. Pharmacol. 2011, 162, 1239–1249.
      [CrossRef] [PubMed]
7.    FactSet Fundamentals; FactSet Research Systems Inc.: Connecticut, CT, USA, 2021.
8.    DiMasi, J.A.; Grabowski, H.G.; Hansen, R.W. Innovation in the pharmaceutical industry: New estimates of R&D costs. J. Health
      Econ. 2016, 47, 20–33. [PubMed]
9.    McGrail, S. Key differences in small molecule, biologics drug development. Pharma News Intelligence. 20 August 2021.
      Available online:       https://pharmanewsintel.com/news/key-differences-in-small-molecule-biologics-drug-development
      (accessed on 20 February 2022).
10.   Doytchinova, I.; Atanasova, M.; Valkova, I.; Stavrakov, G.; Philipova, I.; Zhivkova, Z.; Zheleva-Dimitrova, D.; Konstantinov, S.;
      Dimitrov, I. Novel hits for acetylcholinesterase inhibition derived by docking-based screening on ZINC database. J. Enzym. Inhib.
      Med. Chem. 2018, 33, 768–776. [CrossRef] [PubMed]
Molecules 2022, 27, 1496                                                                                                             8 of 9




11.   Waring, M.J.; Arrowsmith, J.; Leach, A.R.; Leeson, P.D.; Mandrell, S.; Owen, R.M.; Pairaudeau, G.; Pennie, W.D.; Pickett, S.D.;
      Wang, J.; et al. An analysis of the attrition of drug candidates from four major pharmaceutical companies. Nat. Rev. Drug Discov.
      2015, 14, 475–486. [CrossRef]
12.   Fogel, D.B. Factors associated with clinical trials that fail and opportunities for improving the likelihood of success: A review.
      Contemp. Clin. Trials Commun. 2018, 11, 156–164. [CrossRef]
13.   Prentis, R.A.; Lis, Y.; Walker, S.R. Pharmaceutical innovation by the seven UK-owned pharmaceutical companies (1964–1985). Br.
      J. Clin. Pharmacol. 1988, 25, 387–396. [CrossRef]
14.   Ban, T.A. The role of serendipity in drug discovery. Dialogues Clin. Neurosci. 2006, 8, 335–344.
15.   Cheng, M. Hartmann Stahelin (1925–2011) and the contested history of cyclosporin A. Clin. Transplant. 2013, 27, 326–329.
      [CrossRef]
16.   Guo, Z. The modification of natural products for medical use. Acta Pharm. Sin. B 2017, 7, 119–136. [CrossRef]
17.   Montinari, M.R.; Minelli, S.; De Caterina, R. The first 3500 years of aspirin history from its roots—A concise summary. Vascul.
      Pharmacol. 2019, 113, 1–8. [CrossRef]
18.   Roberts, C.J. Clinical pharmacokinetics of ranitidine. Clin. Pharmacokinet. 1984, 9, 211–221. [CrossRef] [PubMed]
19.   Meier, J. Pharmacokinetic comparison of pindolol with other beta-adrenoceptor-blocking agents. Am. Heart J. 1982, 104, 364–373.
      [CrossRef]
20.   Shoichet, B.K. Virtual screening of chemical libraries. Nature 2004, 432, 862–865. [CrossRef] [PubMed]
21.   Butkiewicz, M.; Wang, Y.; Bryant, S.H.; Lowe, E.W., Jr.; Weaver, D.C.; Meiler, J. High-throughput screening assay datasets from
      the PubChem database. Chem. Inform. 2017, 3, 1. [CrossRef]
22.   Smith, A. Screening for drug discovery: The leading question. Nature 2002, 418, 453–455. [CrossRef]
23.   Bentley, R. Different roads to discovery; Prontosil (hence sulfa drugs) and penicillin (hence beta-lactams). J. Ind. Microbiol.
      Biotechnol. 2009, 36, 775–786. [CrossRef] [PubMed]
24.   Wall, M.E.; Wani, M.C. Camptothecin and taxol: Discovery to clinic—Thirteenth Bruce F. Cain Memorial Award Lecture. Cancer
      Res. 1995, 55, 753–760. [PubMed]
25.   Flower, D.R. (Ed.) Molecular informatics: Sharpening drug desisign’s cutting edge. In Drug Design: Cutting Edge Approaches; RSC:
      Cambridge, UK, 2002; pp. 1–52.
26.   Wilson, G.L.; Lill, M.A. Integrating structure-based and ligand-based approaches for computational drug design. Future Med.
      Chem. 2011, 3, 735–750. [CrossRef]
27.   Hopkins, A.L.; Groom, C.R. The druggable genome. Nat. Rev. Drug Discov. 2002, 1, 727–730. [CrossRef]
28.   Oprea, T.I.; Bologa, C.G.; Brunak, S.; Campbell, A.; Gan, G.N.; Gaulton, A.; Gomez, S.M.; Guha, R.; Hersey, A.; Holmes, J.; et al.
      Unexplored therapeutic opportunities in the human genome. Nat. Rev. Drug Discov. 2018, 17, 317–332. [CrossRef]
29.   Sheils, T.K.; Mathias, S.L.; Kelleher, K.J.; Siramshetty, V.B.; Nguyen, D.T.; Bologa, C.G.; Jensen, L.J.; Vidović, D.; Koleti, A.;
      Schürer, S.C.; et al. TCRD and Pharos 2021: Mining the human proteome for disease biology. Nucleic Acids Res. 2021, 49,
      D1334–D1346. [CrossRef] [PubMed]
30.   Berman, H.; Henrick, K.; Nakamura, H.; Markley, J.L. The worldwide Protein Data Bank (wwPDB): Ensuring a single, uniform
      archive of PDB data. Nucleic Acids Res. 2007, 35, D301–D303. [CrossRef] [PubMed]
31.   David, L.; Thakkar, A.; Mercado, R.; Engkvist, O. Molecular representations in AI-driven drug discovery: A review and practical
      guide. J. Cheminform. 2020, 12, 56. [CrossRef] [PubMed]
32.   Carracedo-Reboredo, P.; Liñares-Blanco, J.; Rodríguez-Fernández, N.; Cedrón, F.; Novoa, F.J.; Carballal, A.; Maojo, V.; Pazos, A.;
      Fernandez-Lozano, C. A review on machine learning approaches and trends in drug discovery. Comput. Struct. Biotechnol. J. 2021,
      19, 4538–4558. [CrossRef] [PubMed]
33.   Hansch, C.; Steward, A.R. The use of substitutent constants in the analysis of the structure-activity relationship in penicillin
      derivatives. J. Med. Chem. 1964, 7, 691–694. [CrossRef]
34.   Martin, Y.; Stouch, T. In tribute to Corwin Hansch, father of QSAR. J. Comput. Aided Mol. Des. 2011, 25, 491. [CrossRef]
35.   Wold, S.; Dunn III, W.J. Multivariate quantitative structure-activity relationships (QSAR): Conditions for their applicability.
      J. Chem. Inf. Comput. Sci. 1983, 23, 6–13. [CrossRef]
36.   Wold, S.; Gelada, P.; Esbensen, K.; Öhman, J. Multiway principal components and PLS-analysis. J. Chemometr. 1987, 1, 41–56.
      [CrossRef]
37.   Xu, J.; Hagler, A. Chemoinformatics and drug discovery. Molecules 2002, 7, 566–600. [CrossRef]
38.   Mitchell, J.B. Machine learning methods in chemoinformatics. Wiley Interdiscip. Rev. Comput. Mol. Sci. 2014, 4, 468–481. [CrossRef]
39.   Lo, Y.C.; Rensi, S.E.; Torng, W.; Altman, R.B. Machine learning in chemoinformatics and drug discovery. Drug Discov. Today 2018,
      23, 1538–1546. [CrossRef] [PubMed]
40.   Hessler, G.; Baringhaus, K.-H. Artificial Intelligence in Drug Design. Molecules 2018, 23, 2520. [CrossRef] [PubMed]
41.   Schneider, P.; Walters, W.P.; Plowright, A.T.; Sieroka, N.; Listgarten, J.; Goodnow, R.A., Jr.; Fisher, J.; Jansen, J.M.; Duca, J.S.;
      Rush, T.S.; et al. Rethinking drug design in the artificial intelligence era. Nat. Rev. Drug Discov. 2020, 19, 353–364. [CrossRef]
42.   Paul, D.; Sanap, G.; Shenoy, S.; Kalyane, D.; Kalia, K.; Tekade, R.K. Artificial intelligence in drug discovery and development.
      Drug Discov. Today 2021, 26, 80–93. [CrossRef]
43.   Duvaud, S.; Gabella, C.; Lisacek, F.; Stockinger, H.; Ioannidis, V.; Durinx, C. Expasy, the Swiss Bioinformatics Resource Portal, as
      designed by its users. Nucleic Acids Res. 2021, 49, W216–W227. [CrossRef]
Molecules 2022, 27, 1496                                                                                                                       9 of 9




44.   Grosdidier, A.; Zoete, V.; Michielin, O. SwissDock, a protein-small molecule docking web service based on EADock DSS. Nucleic
      Acids Res. 2011, 39, W270–W277. [CrossRef]
45.   Daina, A.; Michielin, O.; Zoete, V. SwissADME: A free web tool to evaluate pharmacokinetics, drug-likeness and medicinal
      chemistry friendliness of small molecules. Sci. Rep. 2017, 7, 42717. [CrossRef]
46.   Bragina, M.E.; Daina, A.; Perez, M.A.S.; Michielin, O.; Zoete, V. SwissSimilarity 2021 web tool: Novel chemical libraries and
      additional methods for an enhanced ligand-based virtual screening experience. Int. J. Mol. Sci. 2022, 23, 811. [CrossRef]
47.   Cuizzo, A.; Daina, A.; Perez, M.A.S.; Michielin, O.; Zoete, V. SwissBioisostere 2021: Updated structural, bioactivity and
      physicochemical data delivered by a reshaped web interface. Nucleic Acids Res. 2022, 50, D1382–D1390. [CrossRef]
48.   Daina, A.; Michielin, O.; Zoete, V. SwissTargetPrediction: Updated data and new features for efficient prediction of protein targets
      of small molecules. Nucleic Acids Res. 2019, 47, W357–W364. [CrossRef]
49.   Jumper, J.; Evans, R.; Pritzel, A.; Green, T.; Figurnov, M.; Ronneberger, O.; Tunyasuvunakool, K.; Bates, R.; Žídek, A.;
      Potapenko, A.; et al. Highly accurate protein structure prediction with AlphaFold. Nature 2021, 596, 583–589. [CrossRef]
      [PubMed]
50.   Klucznik, T.; Mikulak-Klucznik, B.; McCormack, M.P.; Lima, H.; Szymkuć, S.; Bhowmick, M.; Molga, K.; Zhou, Y.;
      Rickershauser, L.; Gajewska, E.P.; et al. Efficient syntheses of diverse, medicinally relevant targets planned by computer and
      executed in the laboratory. Chem 2018, 4, 522–532. [CrossRef]
51.   MacKinnon, S.S.; Madani Tonekaboni, S.A.; Windemuth, A. Proteome-scale drug-target interaction predictions: Approaches and
      applications. Curr. Protoc. 2021, 1, e302. [CrossRef] [PubMed]
52.   Zhong, F.; Xing, J.; Li, X.; Liu, X.; Fu, Z.; Xiong, Z.; Lu, D.; Wu, X.; Zhao, J.; Tan, X.; et al. Artificial intelligence in drug design. Sci.
      China Life Sci. 2018, 61, 1191–1204. [CrossRef]
53.   Jiménez-Luna, J.; Grisoni, F.; Weskamp, N.; Schneider, G. Artificial intelligence in drug discovery: Recent advances and future
      perspectives. Expert Opin. Drug Discov. 2021, 16, 949–959. [CrossRef]
54.   Cavasotto, C.N.; Di Filippo, J.I. Artificial intelligence in the early stages of drug discovery. Arch. Biochem. Biophys. 2021,
      698, 108730. [CrossRef]
55.   Chan, H.; Shan, H.; Dahoun, T.; Vogel, H.; Yuan, S. Advancing drug discovery via artificial intelligence. Trends Pharmacol. Sci.
      2019, 40, 592–604. [CrossRef]
56.   Zimmer, M. Bioorganic molecular mechanics. Chem. Rev. 1995, 95, 2629–2649. [CrossRef]
57.   Young, D.C. (Ed.) Molecular Mechanics. In Computational Drug Design; John Wiley & Sons, Inc.: Hoboken, NJ, USA, 2009;
      pp. 119–123.
58.   Ganesan, A.; Coote, M.L.; Barakat, K. Molecular dynamics-driven drug discovery: Leaping forward with confidence. Drug Discov.
      Today 2017, 22, 249–269. [CrossRef]
59.   Chen, Z.; Li, H.L.; Zhang, Q.J.; Bao, X.G.; Yu, K.Q.; Luo, X.M.; Zhu, W.L.; Jiang, H.L. Pharmacophore-based virtual screening
      versus docking-based virtual screening: A benchmark comparison against eight targets. Acta Pharmacol. Sin. 2009, 30, 1694–1708.
      [CrossRef]
60.   Muthas, D.; Sabnis, Y.A.; Lundborg, M.; Karlén, A. Is it possible to increase hit rates in structure-based virtual screening by
      pharmacophore filtering? An investigation of the advantages and pitfalls of post-filtering. J. Mol. Graph. Model. 2008, 26,
      1237–1251. [CrossRef] [PubMed]
61.   King, R.D.; Whelan, K.E.; Jones, F.M.; Reiser, P.G.; Bryant, C.H.; Muggleton, S.H.; Kell, D.B.; Oliver, S.G. Functional genomic
      hypothesis generation and experimentation by a robot scientist. Nature 2004, 427, 247–252. [CrossRef] [PubMed]
62.   Williams, K.; Bilsland, E.; Sparkes, A.; Aubrey, W.; Young, M.; Soldatova, L.N.; De Grave, K.; Ramon, J.; de Clare, M.;
      Sirawaraporn, W.; et al. Cheaper faster drug development validated by the repositioning of drugs against neglected tropi-
      cal diseases. J. R. Soc. Interface 2015, 12, 20141289. [CrossRef] [PubMed]
