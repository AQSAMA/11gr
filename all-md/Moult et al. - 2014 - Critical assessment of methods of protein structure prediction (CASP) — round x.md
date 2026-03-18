                                                                                                                             proteins
                                                                                                                               STRUCTURE O FUNCTION O BIOINFORMATICS




Critical assessment of methods of protein
structure prediction (CASP) — round x
John Moult,1* Krzysztof Fidelis,2 Andriy Kryshtafovych,2 Torsten Schwede,3
and Anna Tramontano4
1 Institute for Bioscience and Biotechnology Research, and Department of Cell Biology and Molecular Genetics, University of Maryland, Rockville, Maryland 20850
2 Genome Center, University of California, Davis, California 95616
3 University of Basel, Biozentrum & SIB Swiss Institute of Bioinformatics, Basel, Switzerland
4 Department of Physics and Istituto Pasteur-Fondazione Cenci Bolognetti, Sapienza University of Rome, 00185 Rome, Italy




ABSTRACT

This article is an introduction to the special issue of the journal PROTEINS, dedicated to the tenth Critical Assessment of
Structure Prediction (CASP) experiment to assess the state of the art in protein structure modeling. The article describes
the conduct of the experiment, the categories of prediction included, and outlines the evaluation and assessment procedures.
The 10 CASP experiments span almost 20 years of progress in the field of protein structure modeling, and there have been
enormous advances in methods and model accuracy in that period. Notable in this round is the first sustained improvement
of models with refinement methods, using molecular dynamics. For the first time, we tested the ability of modeling methods
to make use of sparse experimental three-dimensional contact information, such as may be obtained from new experimental
techniques, with encouraging results. On the other hand, new contact prediction methods, though holding considerable
promise, have yet to make an impact in CASP testing. The nature of CASP targets has been changing in recent CASPs,
reflecting shifts in experimental structural biology, with more irregular structures, more multi-domain and multi-subunit
structures, and less standard versions of known folds. When allowance is made for these factors, we continue to see steady
progress in the overall accuracy of models, particularly resulting from improvement of non-template regions.

Proteins 2014; 82(Suppl 2):1–6.
V 2013 Wiley Periodicals, Inc.
C




Key words: CASP; community wide experiment; protein structure prediction.




INTRODUCTION                                                                              Experimental structures are currently available for
                                                                                       less than 1/1000th of the proteins for which sequence is
   This article is an introduction to the special issue of the                         known, so modeling has a major role to play in provid-
journal Proteins reporting the results of the tenth Critical                           ing structural information for a wide range of biological
Assessment of Structure Prediction (CASP) experiment.                                  problems.1,2 During the almost 20 years of the CASP
CASP is an organization that conducts community-wide                                   experiments the structure modeling field has changed
experiments to measure the state-of-the-art in modeling                                enormously. In 1994, there were only 229 unique pro-
of protein structure from amino acid sequence. The core                                tein folds known (http://www.pdb.org), so that most
principle of CASP is fully blinded testing of structure pre-                           sequences of interest had no detectable homology to
diction methods, and that is what CASP has been doing                                  known structures, and could only be modeled by
every 2 years, since 1994. The experiment covers an                                    “ab initio” methods. Such modeling was regarded as a
approximately 9-month period. Sequences of proteins for
which the structure is about to be solved by X-ray or
                                                                                       Grant sponsor: the US National Institute of General Medical Sciences (NIGMS/
NMR methods are first solicited from the experimental                                  NIH); Grant number: R01GM100482 (to KF); Grant sponsors: KAUST Award
community. These sequences are distributed to registered                               KUK-I1-012-43 (to AT) and by EMBO.
                                                                                       *Corresponding author: John Moult, Institute for Bioscience and Biotechnology
members of the modeling community, who submit mod-                                     Research and Department of Cell Biology and Molecular Genetics, University of
els before there is any release of the experimental data.                              Maryland, 9600 Gudelsky Drive, Rockville, MD 20850. E-mail: jmoult@umd.edu
                                                                                       Received 16 October 2013; Accepted 21 October 2013
Models are then evaluated by a battery of automated                                    Published online 29 October 2013 in Wiley Online Library (wileyonlinelibrary.
methods and assessed by independent assessors.                                         com). DOI: 10.1002/prot.24452



C 2013 WILEY PERIODICALS, INC.
V                                                                                                                                                  PROTEINS        1
                                                                                                                              10970134, 2014, S2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/prot.24452 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
                                                     J. Moult et al.



“grand challenge” problem in computational biology3              This article outlines the structure and conduct of the
and it was expected that physics methods, together with       CASP10 experiment. It is followed by a paper describing
a better understanding of the process by which proteins       the procedures and model evaluation methods used by
fold, would lead to a solution. At that time it was           the CASP Prediction Center.24 Next is a paper25
already very clear that, since structures with detectably     describing the CASP10 target proteins, guidelines for
similar sequences have closely related structures, model-     splitting these into domain-based evaluation units, and
ing by homology would be important, but there were            general principles for assigning the relative difficulty of
relatively few cases where an accurate model could be         constructing an accurate model in each case. Then there
obtained, and therefore, the field was regarded as            is a paper highlighting some of the most challenging
largely of academic interest. At present, there are about     CASP10 targets from the perspective of members of the
87,000 structures in the Protein databank, and these          experimental community who submitted targets.26
span about 1393 folds, so that a homology model can              As is standard for four CASPs now, targets are divided
be produced for in excess of half of all protein domains      into two categories of difficulty. One category is for
of known sequence.4,5 Homology models vary greatly            template-based modeling (TBM), where a relationship to
in accuracy depending on a number of factors, and for         one or more experimentally determined structures could
that reason CASP has encouraged the development of            be identified, providing at least one modeling template
methods that can estimate the likely overall accuracy of      and often more. There is a paper from the assessment
a model and accuracy at the individual amino acid             team for that class of models.27 The second category is
level. That, together with testing of modeling methods        free modeling (FM), where there are either no usefully
themselves, has led to wide acceptance of models as           related structures, or the relationship is so distant that it
legitimate and well-characterized sources of information      cannot be detected. As fewer and fewer new folds are
on structure. Also important has been the emergence of        discovered experimentally, targets in the FM category
robust on-line6 and off-line7–9 user-friendly modeling        have become increasingly difficult to obtain. To address
software packages, and the provision of databases of          this problem, starting in December 2011, CASP intro-
models.10–12 The accuracy of homology models, as              duced a mechanism by which FM targets are continu-
monitored by CASP, has improved dramatically,                 ously solicited from the experimental community and
through a combination of improved methods, larger             immediately presented to the prediction community, in a
databases of structure and sequence, and feedback from        procedure known as CASP ROLL. The CASP10 FM
the CASP process. Ab initio modeling methods have             assessment team evaluated models for these targets
also improved substantially, from a very low base in the      together with the CASP FM targets from the CASP10
first CASP experiment. It is now not unusual to see           prediction season and there is a paper describing their
topologically accurate models for small (<100 residues),      findings.28
regular, and single domain non-template proteins.13              Six other categories of modeling were evaluated. New
Very few new structures of such proteins are now              in this CASP is a “contact-assisted” category. Modeling
appearing, so this capability in itself does not find wide    methods have proven to be instrumental in solving struc-
application. However, these methods have become use-          tures based on NMR data in the form of distance
ful in building those parts of homology models that           restraints or only chemical shift information,29 and new
were not easily obtained from a template, a key model-        experimental methods, using cross-linking30 and surface
ing area which has seen considerable advance in recent        labeling,31 are also beginning to provide sparse structural
CASPs.13 Physics and knowledge of the protein folding         information. The idea in the CASP contact-assisted cate-
process have not played a major role in these advances.       gory is to investigate how much experimental informa-
Refinement of initial models is also an area where more       tion is needed to deliver what level of model accuracy,
physics-based approaches are expected to contribute.          and to encourage the development of new methods for
CASP has focused on the issue of refinement and               this purpose. A separate article describes the outcome of
encouraged members of the physics community to                the assessment of the 3D models built with the assistance
become involved, and these efforts bore fruit in              of sparse contact information.32
CASP10, as outlined later, and reported more in                  As in three recent CASPs, refinement of initial models
Ref. 14. CASP also monitors progress in several other         was also included as a category. Relatively fine scale tun-
areas, particularly identification of disordered regions in   ing of models is the end game in modeling33 and is crit-
proteins, and the ability to predict three-dimensional        ical to the production of final structures that rival
(3D) contacts that can be used as restraints in con-          experiment in accuracy. For this reason, refinement
structing 3D models. Specifics are outlined below, and        receives special emphasis in CASP, including evaluation
reported more fully in other articles in this issue.          of the outcome by an independent assessment team. In
Particulars of the previous nine CASP experiments can         this category, selected best models submitted in the TBM
be found in the corresponding Proteins special                category were provided as starting structures, and partic-
issues.15–23                                                  ipants were invited to see if they could improve these.


2 PROTEINS
                                                                                                                               10970134, 2014, S2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/prot.24452 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
                                         Critical Assessment of Structure Prediction



There is an article reporting the work of the assessment         of computational methods and investigator expertise may
team in this category also.14                                    be used; or as servers, where methods are only computa-
   In experimental work of any kind, one is almost               tional and fully automated, so that a target sequence is
always obliged to provide estimates of accuracy. In com-         sent directly to a machine. Investigators may register in
puter modeling of protein structures, in spite of very           both categories and limited additional groups may be
widely varying accuracy, historically, that was not the          registered by the same igroups to allow for testing of dif-
case. Emphasis on this aspect of modeling over the last          ferent methods. The expert groups are allowed a longer
four CASP experiments has led to development and test-           time period (typically 3 weeks vs. 72 hours for servers)
ing of a number of quite effective methods. An article           between the release of a target and submitting a predic-
describes the evaluation of these in CASP10.34                   tion. There are now very few groups where significant
   CASP continues to evaluate the effectiveness of meth-         human expertise is brought to bear, and the longer
ods for predicting which parts of a protein do not               period is primarily utilized in two ways—to make use of
exhibit a single 3D structure—that is, they are in some          initial models produced by the rapid server stage, and to
sense disordered.35 Although there has been little change        perform longer calculations.
in the accuracy of methods for six rounds of CASP, their            Information about “soon to be solved” structures was
importance in the real world of modeling continues to            collected from the experimental community and passed
increase. An article 36 describes results for CASP10.            on to the modeling community. As is customary, the
   The identification of amino acid residues in proteins         main CASP prediction season lasted for 3 months, from
involved in binding small molecule ligands can provide           May through July. The new ROLL arrangements for tem-
valuable hints for their functional characterization, as the     plate FM targets ran longer, from December 2011 until
function of a protein often depends on specific interac-         the end of the CASP prediction season. Continuing the
tions with other molecules. An article reports on the            trend of recent CASPs, about 80% of regular CASP tar-
evaluation of binding site prediction methods in                 gets were obtained from the structural genomics commu-
CASP10.37                                                        nity, primarily the NIH Protein Structure Initiative
   Finally, there is an article38 on the effectiveness of        centers (the PSI, http://www.nigms.nih.gov/Initiatives/
methods for predicting 3D contacts in protein structures.        PSI). ROLL targets had a higher fraction contributed by
These methods have always been considered potentially            the broader structural biology community (11 out of
important in structure modeling, though performance              18). The ROLL experiment is continuing. The PDB now
has not changed much recently. In the last 3 years a             provides an ongoing system for depositors to identify a
number of new methods have been published,39 and the             structure as a CASP target, greatly helping the flow of
explosion of sequence data has also facilitated the use of       the process.
deeper alignments, the core input to most methods, lead-            Groups were limited to a maximum of five models per
ing to strong renewed interest in the possibilities.             target, and were instructed that most emphasis in assess-
   The assessment papers are followed by five papers             ment would be placed on the model they designated as
from some of the more successful modeling groups. As             the most accurate (referred to as “model 1”), particularly
in CASP9, contributing modeling groups were asked to             for TBM. The models were compared with experiment,
concentrate on details of the methods rather than                using numerical evaluation techniques and expert assess-
describing the results.                                          ment, and a meeting was held to discuss the significance
   An additional article40 describes a method developed          of the results.
by the TBM assessment team to objectively determine
which parts of NMR experimental structures are suffi-
ciently well determined that it is reasonable to evaluate        MANAGEMENT AND
the accuracy of models.                                          ORGANIZATION
   The last article in the issue considers the results of this
CASP experiment in the context of the previous ones,                The CASP organization was essentially unchanged
and discusses progress.13 As always, the assessors’ articles     from CASP9, and fuller details can be found in Ref. 23.
are the most important in the issue, and describe the            The organizers are the authors of this article. One
state-of-the-art as they found it in CASP10.                     important change is the addition of Torsten Schwede to
                                                                 the organization team, who joined immediately after the
                                                                 CASP9 meeting. A discussion site (FORCASP) provides a
THE CASP10 EXPERIMENT                                            forum for participants (www.FORCASP.org). There is an
                                                                 advisory board composed of senior members of the
   The structure of the experiment was very similar to           modeling community who advise the organizers on
that of the earlier ones, described in previous articles in      aspects of the CASP experiments and related activities. A
this series.23 Participants registered for the experiment in     participants’ meeting during each CASP conference
two ways: as human-expert teams, where a combination             allows for more direct interaction, including votes on

                                                                                                              PROTEINS    3
                                                                                                                             10970134, 2014, S2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/prot.24452 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
                                                      J. Moult et al.



issues of CASP policy. The Protein Structure Prediction        for all metrics were provided to assessors and subse-
Center is responsible for all data management aspects of       quently released through the Center web site.
the experiment, including the distribution of target infor-       As always, assessors were encouraged to develop their
mation, collection of predictions, generation of numeri-       own additional measures to complement the established
cal evaluation data, developing tools for data analysis,       CASP ones, a process that has led to many new and use-
data security, and maintenance of a web site where all         ful approaches over the course of the experiments. In
data are available. A corner stone of the CASP system is       this experiment, a new metric was introduced by the
the use of independent assessors to judge the quality of       template-based assessment team, based on their previous
the models received, and interpretation in terms of pro-       work comparing NMR structures. The template FM
gress and bottlenecks.                                         assessment team built on procedures introduced in previ-
                                                               ous CASPs to provide a well-integrated and tested pack-
                                                               age. Collaboration with the UCSF Chimera team47 also
TARGETS AND PARTICIPATION                                      resulted in a useful graphics tool for rapidly inspecting
                                                               large numbers of models, a very labor intensive part of
   In the main CASP experiment 114 protein sequences           the assessment process.
were released as modeling targets, of which 53 were des-          The key principle of CASP has always been that pri-
ignated “all groups” (human and server) targets, 18 tar-       mary responsibility for assessing the significance of the
gets were cancelled, leaving 96 where the experimental         results is placed in the hands of independent assessors.
structures were available for evaluation and assessment.       This continues to be a major source of insight and inno-
In cases where significant domain movements where              vation in CASP, as well as ensuring that organizer biases
observed, or individual domains were classified in differ-     are not imposed on the outcome. In CASP10, the TBM
ent categories (FM, TBM), the targets were divided into        assessment team was led by Gaetano Montelione (Rutgers
separate evaluation units. In all, 131 evaluation units        University, NJ); for Template free modeling, BK Lee
were included. For 28 TBM domains, selected models             (NCI/NIH, BD) and for Refinement and physics-based
were released as starting points for the refinement exer-      prediction methods, David Jones (University College
cise, and for 15 FM or harder TBM domains, sets of con-        London, UK).
tacts were released after the initial models had been
collected, to test the extent to which these could guide
modeling.32
   The level of participation in the CASP experiment           MEETINGS, WEB SITE, AND
remains high, with 217 registered groups representing a        PUBLICATIONS
large fraction of the relevant community.                         A planning workshop was held before the start of the
                                                               CASP10 experiment, attended by the CASP9 and
                                                               CASP10 assessors and the organizers, with the goal of
COLLECTION AND VALIDATION                                      briefing the new assessors, and deciding on procedures
OF MODELS                                                      and rules to be followed. A second planning workshop
   There were a total of 66,297 models deposited in            was held about 2 months after the close of the modeling
CASP10, of which 45,836 were 3D co-ordinate sets. The          season, at which the assessors presented their results to
remaining submissions are for residue–residue contacts         each other and to the organizers. As always, the identities
(2514), structural disorder (3136), binding site identifica-   of participating groups were hidden from the assessors
tion (1817), and estimation of 3D model quality (7679).        until after those presentations, to avoid ranking bias.
About 4320 3D structures were refinements of initial              The meeting to discuss the outcome of the experiment
models and 1005 were structures contact-assisted models.       was held in Gaeta (Italy) in December 2012. To celebrate
All predictions were submitted to the Prediction Center        10 successful CASP experiments, the meeting included
in a machine-readable format. Accepted submissions             eight keynote talks from members of the modeling com-
were issued an accession number, serving as the record         munity who have made major contributions both to the
that a prediction had been made by a particular group          field and to CASP. The speakers were Janet Thornton
on a particular target.                                        (EBI, Hinxton, UK), David Jones (University College
                                                               London, UK), Michael Levitt (Stanford), David Baker
                                                               (University of Washington, Seattle, WA), Joel Sussman
NUMERICAL EVALUATION OF                                        (Weizmann Institute, Israel), Nick Grishin (University of
PREDICTIONS                                                    Texas, Southwestern Medical Center, Dallas, TX), and
                                                               Roland Dunbrack (Fox Chase Cancer Center, Philadel-
  The well evolved standard CASP numerical evaluation          phia, PA). In addition to sessions devoted to the out-
methods were again used,41–44 and two new measures,            come of the experiment in each of the modeling
CAD45 and IDDT46 were added. For each model, values            categories, the meeting again emphasized discussion of


4 PROTEINS
                                                                                                                                        10970134, 2014, S2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/prot.24452 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
                                       Critical Assessment of Structure Prediction



methods, with talks selected by the participants on the        CASP10. To better address the specific needs of the ligand
basis of the abstracts. In addition to talks by representa-    binding site prediction category the evaluation procedure
tives of some of the more successful prediction groups,        has been changed: instead of making binary predictions,
there were several round table discussions to further          the new format allows for predicting continuous probabil-
probe methods and to discuss directions for future pro-        ity values, including the specification of ligand type/ligand
gress. The full program can be found on the Prediction         identity. In order to increase the number of prediction
Center web site.                                               targets, ligand binding site prediction servers are now
   This issue of PROTEINS is the official report of the        evaluated continuously using an automated system called
CASP10 experiment and the outcome of the meeting. All          Continuous Automated Model Evaluation (CAMEO,
the modeling and assessment papers in this issue have          http://www.cameo3d.org/), which is based on weekly pre-
been peer reviewed. The CASP web site (http://predic-          released sequences from the PDB.
tioncenter.org) provides extensive details of the targets,        A CASP11 experiment is planned, beginning of spring
the predictions, and the numerical analyses.                   2014, and culminating in a meeting in December of that
                                                               year. The meeting is expected to take place in the United
PROGRESS IN CASP10                                             States. Those interested should check the CASP web site
                                                               for further announcements.
   The most significant improvement seen in CASP10 was
in the Refinement category, where for the first time, one
prediction group succeeded in improving the accuracy of
                                                               ACKNOWLEDGMENTS
all the targets.48 Although the overall average improve-
ment was not large, there are impressive examples for par-        We are grateful to the members of the experimental
ticular targets. Encouragingly, this result was achieved       community, particularly the structural genomics centers,
with molecular dynamics methods, showing that the more         who agreed to provide targets. Taking part required
physics-derived approaches are finally making a contribu-      courage and commitment on the part of all the modeling
tion in modeling. Results in the new category of contact-      groups. The assessment teams worked extremely hard
assisted modeling confirmed that these methods can             and effectively to extract major insights from the results.
indeed produce substantially more accurate models with         We again thank PROTEINS for providing a mechanism
moderate amounts of extra information.32 On the other          for peer reviewed publication of the outcome of the
hand, the new contact prediction methods39 did not             experiment. We are also grateful to Wiley and PRO-
result in detectable improvements.38 Two factors may           TEINS for agreeing to make these special issues open
account for that. First, only one group made a serious         access, so that all scientists may easily make use of the
effort to use these. Second, those approaches are expected     results. We thank Helen Berman and the PDB staff for
to yield most improvement when a deep, well-balanced           their key role in target processing.
sequence alignment is available. That was not the case for
most targets. We look forward to more representative           REFERENCES
results in CASP11. Over the last few CASP experiments
there has been little obvious overall improvement in            1. Bazker D, Sali A. Protein structure prediction and structural
model accuracy, for both TBM and template FM. That                 genomics. Science 2001;294:93–96.
                                                                2. Moult J. Comparative modeling in structural genomics. Structure
appeared to be the case in this round using the established        2008;16:14–16.
scale of target difficulty.49 A more thorough analysis of       3. Kennedy D, Norman C. What don’t we know? Science 2005;309:75.
target properties showed that these are increasing in diffi-    4. Levitt M. Nature of the protein universe. Proc Natl Acad Sci U S A
culty in ways not well reflected by the standard scale. Par-       2009;106:11079–11084.
ticularly for template FM, folds are less regular (e.g.,        5. Schwede T. Protein modeling: what happened to the “protein struc-
                                                                   ture gap”? Structure 2013;21:1531–1540.
exhibiting a larger radius of gyration) than in earlier         6. Bordoli L, Schwede T. Automated protein structure modeling with
CASPs, and more likely to be domains of larger proteins            SWISS-MODEL Workspace and the Protein Model Portal. Methods
and parts of multi-molecular complexes. For TBM, dis-              Mol Biol 2012;857:107–136.
coverable templates for CASP10 targets on average pro-          7. Wang Q, Canutescu AA, Dunbrack RL, Jr. SCWRL and MolIDE:
                                                                   computer programs for side-chain conformation prediction and
vided about 10% less coverage than those in CASP5. The
                                                                   homology modeling. Nat Protoc 2008;3:1832–1847.
resulting loss of main chain accuracy has been off-set by       8. Yang Z, Lasker K, Schneidman-Duhovny D, Webb B, Huang CC,
notably improved methods of modeling regions of the tar-           Pettersen EF, Goddard TD, Meng EC, Sali A, Ferrin TE. UCSF Chi-
get not covered by the best template.13                            mera, |MODELLER, #and IMP: an integrated modeling system. J
                                                                   Struct Biol 2012;179:269–278.
                                                                9. Das R, Baker D. Macromolecular modeling with rosetta. Annu Rev
FUTURE DEVELOPMENTS                                                Biochem 2008;77:363–382.
                                                               10. Arnold K, Kiefer F, Kopp J, Battey JN, Podvinec M, Westbrook JD,
  The contact-assisted modeling category will be included          Berman HM, Bordoli L, Schwede T. The protein model portal. J
in the next experiment, enhanced based on experience in            Struct Funct Genom 2009;10:1–8.


                                                                                                                    PROTEINS       5
                                                                                                                                                      10970134, 2014, S2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/prot.24452 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
                                                                J. Moult et al.



11. Pieper U, Webb BM, Barkan DT, Schneidman-Duhovny D,                   29. Lange OF, Rossi P, Sgourakis NG, Song Y, Lee HW, Aramini JM,
    Schlessinger A, Braberg H, Yang Z, Meng EC, Pettersen EF, Huang           Ertekin A, Xiao R, Acton TB, Montelione GT, Baker D. Determina-
    CC, Datta RS, Sampathkumar P, Madhusudhan MS, Sjolander K,                tion of solution structures of proteins up to 40 kDa using CS-
    Ferrin TE, Burley SK, Sali A. ModBase, a database of annotated            Rosetta with sparse NMR data from deuterated samples. Proc Natl
    comparative protein structure models, and associated resources.           Acad Sci U S A 2012;109:10873–10878.
    Nucleic Acids Res 2011;39:D465–D474.                                  30. Petrotchenko EV, Borchers CH. Crosslinking combined with mass
12. Kiefer F, Arnold K, Kunzli M, Bordoli L, Schwede T. The SWISS-            spectrometry for structural proteomics. Mass Spectrom Rev 2010;
    MODEL repository and associated resources. Nucleic Acids Res              29:862–876.
    2009;37:D387–D392.                                                    31. Kiselar JG, Chance MR. Future directions of structural mass spec-
13. Kryshtafovych A, Fidelis K, Moult J. CASP10 results compared to           trometry using hydroxyl radical footprinting. J Mass Spectrom
    those of previous CASP experiments. Proteins CASP-00384-2013.             2010;45:1373–1382.
14. Nugent T, Cozzetto D, Jones DT. Evaluation of predictions in the      32. Taylor TJ, Hongjun B, Chin-Hsien T, Byungkook L. Assessment of
    CASP10 model refinement category. Proteins CASP-00147-2013.R1.            CASP10 contact-assisted predictions. Proteins CASP-00235-2013.
15. Moult J, Pedersen JT, Judson R, Fidelis K. A large-scale experiment   33. Levitt M, Gerstein M, Huang E, Subbiah S, Tsai J. Protein folding:
    to assess protein structure prediction methods. Proteins 1995;23:         the endgame. Annu Rev Biochem 1997;66:549–579.
    ii–v.                                                                 34. Kryshtafovych A, Barbato A, Fidelis K, Monastyrskyy B, Schwede T,
16. Moult J, Hubbard T, Bryant SH, Fidelis K, Pedersen JT. Critical           Tramontano A. Assessment of the assessment: evaluation of the
    assessment of methods of protein structure prediction (CASP):             model quality estimates in CASP10. Proteins CASP-00093-2013.R3.
    round II. Proteins 1997;Suppl 1:2–6.                                  35. Uversky VN. A decade and a half of protein intrinsic disorder: biol-
17. Moult J, Hubbard T, Fidelis K, Pedersen JT. Critical assessment of        ogy still waits for physics. Protein Sci 2003;22:693–724.
    methods of protein structure prediction (CASP): round III. Proteins   36. Monastyrskyy B, Kryshtafovych A, Moult J, Tramontano A, Fidelis
    1999;Suppl 3:2–6.                                                         K. Assessment of protein disorder region predictions in CASP10.
18. Moult J, Fidelis K, Zemla A, Hubbard T. Critical assessment of            Proteins CASP-00229-2013.R1.
    methods of protein structure prediction (CASP): round IV. Proteins    37. Cassarino TC, Bordoli L, Schwede T. Assessment of ligand binding
    2001;Suppl 5:2–7.                                                         site predictions in CASP10. Proteins CASP-00260-2013.
19. Moult J, Fidelis K, Zemla A, Hubbard T. Critical assessment of        38. Monastyrskyy B, D’Andrea D, Fidelis K, Tramontano A,
    methods of protein structure prediction (CASP)-round V. Proteins          Kryshtafovych A. Evaluation of residue-residue contact prediction in
    2003;53 Suppl 6:334–339.                                                  CASP10. Proteins CASP-00169-2013.R1.
20. Moult J, Fidelis K, Rost B, Hubbard T, Tramontano A. Critical         39. de Juan D, Pazos F, Valencia A. Emerging methods in protein co-
    assessment of methods of protein structure prediction (CASP)—             evolution. Nat Rev Genet 2013;14:249–261.
    round 6. Proteins 2005;61 Suppl 7:3–7.                                40. Snyder DA, Grullon J, Huang YJ, Tejero R, Montelione GT. The
21. Moult J, Fidelis K, Kryshtafovych A, Rost B, Hubbard T,                   expanded findcore method for identification of a core atom set for
    Tramontano A. Critical assessment of methods of protein structure         assessment of protein structure prediction. Proteins CASP-00262-
    prediction-Round VII. Proteins 2007;69:3–9.                               2013.
22. Moult J, Fidelis K, Kryshtafovych A, Rost B, Tramontano A. Critical   41. Cozzetto D, Kryshtafovych A, Fidelis K, Moult J, Rost B,
    assessment of methods of protein structure prediction—Round               Tramontano A. Evaluation of template-based models in CASP8 with
    VIII. Proteins 2009;77 Suppl 9:1–4.                                       standard measures. Proteins 2009;77 Suppl 9:18–28.
23. Moult J, Fidelis K, Kryshtafovych A, Tramontano A. Critical assess-   42. Kryshtafovych A, Fidelis K, Moult J. CASP8 results in context of
    ment of methods of protein structure prediction (CASP)—round              previous experiments. Proteins 2009;77 Suppl 9:217–228.
    IX. Proteins 2011;79 Suppl 10:1–5.                                    43. Kryshtafovych A, Fidelis K, Moult J. Progress from CASP6 to
24. Kryshtafovych A, Monastyrskyy B, Fidelis K. CASP prediction center        CASP7. Proteins 2007;69:194–207.
    infrastructure and evaluation measures in CASP10 and CASP roll.       44. Kryshtafovych A, Venclovas C, Fidelis K, Moult J. Progress over the
    Proteins 2014;82 (Suppl 2):7–13.                                          first decade of CASP experiments. Proteins 2005;61 Suppl 7:225–236.
25. Kinch LN, Shi S, Cheng H, Cong Q, Pei J, Mariani V, Schwede T,        45. Olechnovic K, Kulberkyte E, Venclovas C. CAD-score: a new contact
    Grishin NV. CASP9 target classification. Proteins 2011;79 Suppl 10:       area difference-based function for evaluation of protein structural
    21–36.                                                                    models. Proteins 2013;81:149–162.
26. Kryshtafovych A, Moult J, Bales P, Bazan JF, Biasini M, Burgin A,     46. Mariani V, Biasini M, Barbato A, Schwede T. lDDT: a local
    Chen C, Cochran FV, Craig TK, Das R, Fass D, Garcia-Doval C,              superposition-free score for comparing protein structures and
    Herzber O, Lorimer D, Luecke H, Ma X, Nelson DC, van Raaij MJ,            models using distance difference tests. Bioinformatics 2013;29(2):
    Rohwer F, Segall A, Seguritan V, Zeth K, Schwede T. Challenging           2722–2728.
    the state-of-the-art in protein structure prediction: Highlights of   47. Pettersen EF, Goddard TD, Huang CC, Couch GS, Greenblatt DM,
    experimental target structures for the 10th Critical Assessment of        Meng EC, Ferrin TE. UCSF Chimera—a visualization system for
    Techniques for Protein Structure Prediction Experiment CASP10.            exploratory research and analysis. J Comput Chem 2004;25:1605–
    Proteins 2014; (Suppl 2):26–42.                                           1612.
27. Huang YJ, Mao B, Aramini JM, Montelione GT. Assessment of tem-        48. Mirjalili V, Noyes K, Feig M. Physics based protein structure refine-
    plate based protein structure predictions in CASP10. Proteins 2014;       ment through multiple molecular dynamics trajectories and struc-
    82 (Suppl 2):43–56.                                                       ture averaging. Proteins CASP-00115-2013.R1.
28. Tai C.-H., Bai H, Taylor TJ, Lee B. Assessment of template free       49. Venclovas C, Zemla A, Fidelis K, Moult J. Comparison of perform-
    modeling in CASP10 and ROLL. Proteins 2014; (Suppl 2):57–83.              ance in successive CASP experiments. Proteins 2001;Suppl 5:163–170.




6 PROTEINS
