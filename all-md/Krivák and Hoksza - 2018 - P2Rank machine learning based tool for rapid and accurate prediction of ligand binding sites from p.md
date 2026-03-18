Krivák and Hoksza ﻿J Cheminform (2018) 10:39
https://doi.org/10.1186/s13321-018-0285-8




 SOFTWARE                                                                                                                                      Open Access

P2Rank: machine learning based tool
for rapid and accurate prediction of ligand
binding sites from protein structure
Radoslav Krivák*          and David Hoksza*



  Abstract
  Background: Ligand binding site prediction from protein structure has many applications related to elucidation of
  protein function and structure based drug discovery. It often represents only one step of many in complex compu-
  tational drug design efforts. Although many methods have been published to date, only few of them are suitable
  for use in automated pipelines or for processing large datasets. These use cases require stability and speed, which
  disqualifies many of the recently introduced tools that are either template based or available only as web servers.
  Results: We present P2Rank, a stand-alone template-free tool for prediction of ligand binding sites based on
  machine learning. It is based on prediction of ligandability of local chemical neighbourhoods that are centered on
  points placed on the solvent accessible surface of a protein. We show that P2Rank outperforms several existing tools,
  which include two widely used stand-alone tools (Fpocket, SiteHound), a comprehensive consensus based tool
  (MetaPocket 2.0), and a recent deep learning based method (DeepSite). P2Rank belongs to the fastest available tools
  (requires under 1 s for prediction on one protein), with additional advantage of multi-threaded implementation.
  Conclusions: P2Rank is a new open source software package for ligand binding site prediction from protein struc-
  ture. It is available as a user-friendly stand-alone command line program and a Java library. P2Rank has a lightweight
  installation and does not depend on other bioinformatics tools or large structural or sequence databases. Thanks to its
  speed and ability to make fully automated predictions, it is particularly well suited for processing large datasets or as a
  component of scalable structural bioinformatics pipelines.
  Keywords: Ligand binding sites, Protein pockets, Binding site prediction, Protein surface descriptors, Machine
  learning, Random forests


Background                                                                           prediction is being used in large-scale structural studies
Motivation                                                                           that try to analyze and compare all known and putative
Prediction of ligand binding sites (LBS, or simply pock-                             binding sites on a genome-wide level [11–15]. In prac-
ets1) from protein structure has many applications in                                tice, it is often the case that predicting ligand binding
elucidation of protein function [1] and rational drug                                sites is not an end in itself but it represents only a step in
design [2–4]. It has been employed in drug side-effects                              larger automated solution or pipeline. For example, drug-
prediction [5], fragment-based drug discovery [6], dock-                             gability prediction server PockDrug-Server [16] relies on
ing prioritization [7, 8], structure based virtual screen-                           LBS prediction internally. Similarly, allosteric site predic-
ing [9] and structure-based target prediction (or so                                 tion tools Allosite [17] and AlloPred [17] both employ
called inverse virtual screening) [10]. Increasingly, LBS                            pocket prediction tool Fpocket [18] as the first step of
                                                                                     their algorithms.

*Correspondence: krivak@ksi.mff.cuni.cz; hoksza@ksi.mff.cuni.cz                      1
                                                                                        We use the term ‘pocket’ liberally as a convenient one word synonym for
Department of Software Engineering, Charles University, Prague, Czech                ‘ligand binding site’, although not all ligand binding sites are necessarily
Republic                                                                             located in concave pockets.

                                        © The Author(s) 2018. This article is distributed under the terms of the Creative Commons Attribution 4.0 International License
                                        (http://creat​iveco​mmons​.org/licen​ses/by/4.0/), which permits unrestricted use, distribution, and reproduction in any medium,
                                        provided you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license,
                                        and indicate if changes were made. The Creative Commons Public Domain Dedication waiver (http://creat​iveco​mmons​.org/
                                        publi​cdoma​in/zero/1.0/) applies to the data made available in this article, unless otherwise stated.
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                            Page 2 of 12




  In the rest of this section we will summarize existing                           Methods based on consensus of results of other algo-
methods and available tools. We will introduce categori-                           rithms have also emerged. Table 1 lists available tools
zation along several lines:                                                        for LBS prediction from protein structure introduced
                                                                                   since 2009 (to cover most recent and still widely used
      (1) web servers/stand-alone tools,                                           methods). In the following paragraphs we will introduce
      (2) template based/template-free methods,                                    the tools that we have used to comparatively evaluate
      (3) residue-centric/pocket-centric prediction,                               the performance of P2Rank. More details on existing
                                                                                   approaches, including older ones, can be found in numer-
and we will discuss strengths and weaknesses of tools                              ous reviews and surveys [3, 7, 19–25].
in these categories. We will also discuss an overlooked                              Fpocket is a fast geometric stand-alone tool based
aspect of the speed of available tools. We will try to con-                        on filtering and clustering of alpha spheres found by
vey that there is a strong case for new fast stand-alone                           way of Voronoi tessellation [18]. It has been one of the
user-friendly tool that is not based on search in a large                          most widely used methods in recent years, especially in
template library of known protein-ligand complexes.                                large scale applications. Fpocket typically produces rela-
                                                                                   tively high number of predicted pockets for one protein.
Existing approaches                                                                Among them, Fpocket finds most of the known binding
Existing methods for LBS prediction are based on vari-                             sites, but they are not always ranked at the top. To address
ety of algorithmic approaches. Traditionally, methods                              this problem, we have previously developed a method
have been categorized based on their main algorithmic                              called PRANK [26] that is able to re-score binding site
strategy into geometric, energetic, conservation based,                            predicted by Fpocket and thus improve relevance of its
template based (the last two also sometimes referred to                            results (i.e. improve identification success rate among
as evolutionary) and machine learning/knowledge based.                             Top-n pockets). Usage simplicity of Fpocket together
In reality, many of the state-of-the-art tools are based                           with its computational efficiency contribute to the fact
on some combination of the mentioned approaches.                                   that it remains a popular choice for LBS prediction, as

Table 1 Availability of existing tools for ligand binding site prediction from protein structure introduced since 2009
Name                            Year         Type                              Web server           Stand-alone       Fully ­automated† Source Code

SiteMap [35]                    2009         Geometric                         –                    Yes               Yes              –
Fpocket [18]                    2009         Geometric                         Yes                  Yes               Yes              Yes
SiteHound [28]                  2009         Energetic                         Yes                  Yes               Yes              Yes
ConCavity [36]                  2009         Conservation                      Yes                  Yes               –                Yes
3DLigandSite [37]               2010         Template                          Yes                  –                 –                –
POCASA [38]                     2010         Geometric                         Yes                  –                 –                –
DoGSite [39]                    2010         Geometric                         Yes                  –                 –                –
MetaPocket 2.0 [27]             2011         consensus                         Yes                  –                 –                –
MSPocket [81]                   2011         Geometric                         –                    Yes               Yes              Yes
FTSite [40]                     2012         Energetic                         Yes                  –                 –                –
LISE [41]                       2012         Knowledge/conservation            Yes                  Yes               –                –
COFACTOR [42]                   2012         Template                          Yes                  Yes               Yes              –
COACH [43]                      2013         Template† †                       Yes                  Yes               Yes              –
G-LoSA [44]                     2013         Template                          –                    Yes               –                Yes
eFindSite [45]                  2013         Template                          Yes                  Yes               –                Yes
GalaxySite [46]                 2014         Template/docking                  Yes                  –                 –                –
LIBRA [47]                      2015         Template                          Yes                  Yes               –                –
P2Rank (this work)              2015*        Machine learning                  –**                  Yes               Yes              Yes
bSiteFinder [48]                2016         Template                          Yes                  –                 –                –
ISMBLab-LIG [32]                2016         Machine learning                  Yes                  –                 –                –
DeepSite [33]                   2017         Machine learning                  Yes                  –                 –                –
†
     Applies to stand-alone versions
††
     Consensus of template based methods: TM-SITE, S-SITE and COFACTOR (also FINDSITE and ConCavity in web version)
*Algorithm introduced in conference proceedings [49]
**In development
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                   Page 3 of 12




can be illustrated by its employment in recent large-scale      of the published methods are available as a stand-alone
structural studies [11–15]. Overall good user experience        software that can be used locally (in contrast to web-
with Fpocket in contrast with other available methods           only methods), and most of those that are are unnec-
has been an inspiration for designing our tool.                 essarily complicated to use (i.e. users are required to
  MetaPocket 2.0 is a prominent example of a consensus          perform preprocessing tasks that could have been auto-
based method [27]. It aggregates results produced by 8          mated by the authors of the software). Even fewer of
different previously published algorithms by taking top 3       them are available as open source software.
sites predicted by each method. It was shown to perform           The recent trend has been to make methods available
better that any single one of those individual methods.         only as a web server. Contrary to that, we believe that
MetaPocket 2.0 is only available as a web server.               there is still a strong case for stand-alone tools. Online
  SiteHound is one of the latest energetic methods, and         methods with a web interface have many advantages
the latest one with stand-alone version [28]. It works by       including usage simplicity, visual presentation and the
placing a probe on a grid points around a protein sur-          fact that they are ready to be used without installa-
face and calculating interaction energies with the help         tion. They are best suited for use cases when research-
of underlying force field software. It is available as a web    ers want to manually examine one or a small number
server and as a fully automated stand-alone tool.               of proteins. However, for many other use cases, such
  Fpocket, SiteHound and MetaPocket 2.0 belong to the           as those that involve processing of large datasets, tools
most cited and widely used template-free methods intro-         need to be used in automated mode. Web-only tools
duced in the last decade.                                       are intended for interactive use and unfortunately, as
  The tool presented in this article is based on machine        a rule, do not provide stable and documented APIs.
learning from examples. As a main approach, machine             Thus, the only way how to use those tools in auto-
learning has been under-utilized among published meth-          mated mode is to write patchy web scraping scripts that
ods. Although some studies that applied machine learn-          upload proteins and parse the result pages, which for-
ing to the problem have been published, their focus was         mat is not well defined and can change without notice.
mainly on classification of binding residues rather than        This approach is far from ideal since it leads to fragile
on predicting binding sites as such [29–31]. Machine            implementations and potentially irreproducible results.
learning has been also employed to solve partial tasks in       Another consideration when using web-only tools is a
complex eFindSite and COACH methods. Tools based                lack of control over employed computational resources
primarily on machine learning have been introduced              and consequently over speed, stability and availability.
only very recently [32, 33] (with notable earlier excep-        Locally executable tools are therefore more suitable in
tion [34]). The latest one of them is DeepSite, a method        many use cases such as batch processing of large data-
based on multi-layer (for different atom types) voxelized       sets, or in cases where LBS prediction is needed as a
representation of 3D space and deep convolutional neu-          stable part of a larger software solution or pipeline.
ral networks. It is available only as a web server, but it is     We believe that from the user perspective, predict-
reasonably fast and has usable, although undocumented           ing LBS with a stand-alone tool should be as simple as
web API.                                                        running a single command. With notable exception of
  Studies that introduced existing methods reported             Fpocket (fpocket -f protein.pdb), SiteHound
relatively high identification success rates, usually on tra-   and COACH, this is rarely the case. All other methods
ditional small datasets. However, the results of the only       we examined were not able to produce predictions in
independent benchmark [21] suggest that existing meth-          fully automated manner, and required a manual multi-
ods may not be as accurate as previously believed when          step procedure for either generating secondary data or
applied to new datasets. It showed that there is still a        data preprocessing of some sort. For example, meth-
need for more accurate methods, and that nominally high         ods based on sequence conservation like ConCavity
results reported by the authors of respective methods           or LigsiteCSC [50] ask user to calculate or download
may not be always indicative of their true performance          sequence conservation scores for a given protein first.
on unseen proteins.                                             Similarly, some template based methods like eFindSite
                                                                (and also LISE) require pre-calculated sequence align-
Stand‑alone tools versus web servers                            ments as an input (in addition to other preprocessing
Relatively many methods for LBS prediction have been            steps).
published to date, and it may seem that the field is              Such requirements pose additional work to users and
crowded with tools available for researchers. However,          sometimes put them in front of decisions that they may
after closer survey (see Table 1) we found that only few        not be ready to make (e.g. what is the best way to cal-
                                                                culate conservation scores or which algorithm/database
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                          Page 4 of 12




should be used to generate alignments). Tools that are          Table 2 Prediction speed
not fully automated thus pose unnecessary usability             Method                                            Time†
barriers that can hinder their widespread adoption.
                                                                COACH (web server)                                15 h (self reported estimate)
Template based versus template‑free methods                     eFindSite (web server)                            6.9 ± 0 h
A substantial effort in the recent decade has been              COACH (stand-alone)                               6.4 ± 2 h
devoted to the development of template based methods,           GalaxySite (web server)                           2 h (self reported estimate)
which exploit the general tendency of certain protein           3DLigandSite (web server)                         1–3 h (self reported estimate)
families to bind ligands at similar locations [45]. From        ISMBLab-LIG (web server)                          71 ± 2 min
earlier methods like ProFunc [51] and FINDSITE [52,             FTSite (web server)                               39 ± 3 min
53] to the recent, more complex methods, their defining         LISE (web server)                                 39 ± 0.1min
feature is that they all rely on a large databases of know      MetaPocket 2.0 (web server)                       2.8 ± 0.4 min
protein-ligand complexes. This template database typi-          DeepSite (web server)                             38 ± 0.03 s
cally consists of a substantial portion of all protein-ligand   SiteHound (stand-alone)                           12 ± 0.5 s
complexes in the PDB. The difference between methods            P2Rank (stand-alone)                              6.8 ± 0.2 s (cold start*)
is in the sophistication by which they search in their tem-                                                       0.9 s (in larger dataset*)
plate library and then align and aggregate results to form      Fpocket (stand-alone)                             0.2 ± 0.01s
predictions. This search is usually done in a sequential        †
                                                                  Average time required for LBS prediction on a single protein. Displayed is
manner, which accounts for the fact that they are typi-         self reported estimate or a result of our test on a small dataset of 5 proteins á ∼
                                                                2500 atoms. Stand-alone tools were tested on a single 3.7 GHz CPU core. For
cally much slower than template-free methods.                   web servers the wall time from submitting a job to receiving the result was
   Template based methods belong to the most success-           measured.
ful and practically useful of currently available methods.      *Difference is due to JVM initialization and model loading cost
This is because for any unannotated protein, regardless of
the use case, we would probably like to know the answer
to the question: Are there any known examples of con-             Another concern related to template based meth-
firmed binding sites on related proteins? Template based        ods is how to meaningfully compare their performance
methods can give (to some extent) definitive answer to          to template-free methods. It is obvious that the query
this question, which can be very informative either way.        protein structure (for which we want to predict LBS)
They are able to produce high confidence predictions            should be excluded from the template library during
(especially when closely related proteins are found) sup-       evaluation, otherwise the problem is reduced to a sim-
ported by examples from the template library.                   ple search. What, then, about very close homologs? To
   However, apart from slow speed, template based meth-         achieve realistic results, authors of eFindSite suggest [45]
ods have a fundamental theoretical limitation. Since they       using sequence identity threshold t = 40% (35% in earlier
are all based on search in a template library, by defini-       work [52]) and excluding templates with higher sequence
tion, they are unable to predict truly novel sites that have    identity to the query protein when doing benchmark-
no analogues in their template library (more precisely:         ing predictions. This seems reasonable, albeit any par-
in the template database there is no related protein that       ticular choice of threshold t is inevitably arbitrary. For
has a known binding site at a similar location). Tem-           any method other than eFindSite we can find a particu-
plate-free methods, on the other hand, rely on intrinsic        lar value T for which it will perform roughly the same as
local properties of protein surface patches or 3D chemi-        eFindSite at t = T .
cal neighourhoods. As such, they can at least potentially         For those reasons we see the two categories of meth-
predict truly novel binding sites. Whether this limitation      ods as complementary and ideally used in combination
will become more or less relevant in the future is an open      where possible; template based methods for their ability
question. On the one hand, the number of experimentally         to give potentially very high confidence predictions, and
solved structures grows steadily. Consequently, template        template-free methods for the ability to potentially pre-
databases will improve their coverage of the space of           dict truly novel binding sites.
all possible binding sites with time. On the other hand,
advances in ab initio protein modeling [54], de novo pro-       Prediction speed
tein design [55, 56], directed in silico protein evolution      Discussion about running times of existing methods has
[57] and the fact that LBS prediction is being applied to       been largely missing in published studies and reviews.
MD trajectories [58] will offer ever more opportunities         See Table 2 for our survey of running times of several
for novel binding sites to occur.                               web based and stand-alone tools. As it turns out, the
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                     Page 5 of 12




differences between times required for prediction by           surface defined by this known ligand (similar situation
individual methods can be in orders of magnitude.              can be seen in Fig. 1). How should be this prediction eval-
  But is the speed of prediction even relevant? For use        uated? From the pocket-centric point of view, it is consid-
cases involving only a few proteins probably not; after        ered a successful prediction and therefore a net positive.
all, it is worth to wait for potentially better predictions.   From the residue classification point of view, this adds
There are use cases, however, for which high computa-          around twice as much false positives than true positives
tional requirements might be prohibitive. Those include        (2/3 of predicted residues are not contact residues with
genome-wide structural studies and prediction on trajec-       known ligand) to the confusion matrix, and that will have
tories from MD simulations. For illustration, predictions      mostly negative impact toward chosen performance met-
for 40,000 proteins by a stand-alone version of COACH          ric. Ligand binding site is a fuzzy concept, even more so
method would take roughly 30 years on a single CPU             is the notion of its exact borders. It is not unreasonable to
core (whereas here introduced P2Rank would need only           assume that considered binding site could harbor a larger
under 12 h).                                                   ligand [61] (perhaps a superstructure of the known small
                                                               one). It may be objected that this just means that residue-
Residue‑centric versus pocket‑centric perspective              centric view favours more precise predictions. However,
Available tools differ also in the way they represent pre-     by the same token, a residue-centric evaluation method-
diction results. Most of the methods produce a ranked          ology will favour spatially precise prediction of one larger
list of pockets, which are usually represented as a pocket     binding site over few correct smaller ones.
center and/or as a set of points in the empty space around        We believe that pocket-centric point of view better rep-
the protein surface that characterize the shape of the         resents a common sense associated with LBS prediction,
pocket. These could be regularly spaced grid points (most      and as an evaluation methodology awards those methods
of the methods), alpha sphere centers (Fpocket) or points      that fail to predict the least amount of potentially inter-
on a solvent accessible surface (P2Rank). These pocket-        esting binding sites. In this context, P2Rank is a pocket-
centric methods are typically evaluated and compared in        centric method.
terms of the identification success rate considering Top-
k pockets from the ranked list of predicted binding sites      Other limitations and advantages of available tools
(where k is usually 1, 3 or 5).                                Available tools have other practical and theoretical limi-
   A subset of published methods is focused primarily on       tations. For instance COACH web server limits 3 jobs per
predicting ligand binding residues. Many of those meth-        user (IP address) and ISMBLab-LIG and eFindSite web
ods do not produce a ranked list of binding sites as such,     servers asks for entering captcha-like code with every
nor do they pinpoint their locations and shapes. Those         prediction request. Some methods are able to predict
residue-centric methods look at the problem of LBS pre-        LBS only on single-chain proteins or they work with sin-
diction as to the problem of binary classification of sol-     gle-chain structures internally (this is true for most of the
vent exposed residues to binding and non-binding. This         template based methods). This could be a usability incon-
is also the way how they are evaluated and compared,           venience as preprocessing step of splitting structures by
usually in terms of standard binary classification met-        chains is needed first. More importantly, it means that
rics: MCC, AUC or F-measure. This point of view origi-         those tools will not be able to predict potential binding
nated with earlier methods for LBS prediction directly         sites that emerge around places, where chains connect in
from sequence. It is also prevalent as a main evaluation       multimers and biological assemblies.
methodology among methods that compete in CASP                   It should be acknowledged that some tools offer func-
[59] and CAMEO [60] competitions, where prediction of          tionality that goes beyond simple LBS prediction from
ligand binding residues on homology models is one of the       structure. Some tools are able to perform prediction
disciplines.                                                   just from sequence by automatically building a homol-
   This residue-centric view represents not only a dif-        ogy model first (GalaxySite, 3DLigandSite, FunFold [23]).
ferent way of looking at the problem, but also a differ-       Another useful function of some methods is the ability
ent and in some cases conflicting objective. Methods           to suggest possible binding ligands (GalaxySite and tem-
that are optimized to achieve the best results in binding      plate based methods). Other tools are able to directly
residue prediction will not necessarily be best at ranked      predict druggability of predicted pockets (Fpocket, Dog-
pocket prediction and vice versa. To illustrate where are      Site) or predict transient pockets in molecular simulation
those objectives misaligned, consider the following case:      trajectories [62, 63]. That being said, in the present work
a method predicts a large binding site centered around a       we assess other tools only by their ability to predict LBS
small known ligand, such that predicted pocket defines         from structure.
three times larger protein surface than is the contact
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                                Page 6 of 12




 Fig. 1 Visualization of ligand binding sites predicted by P2Rank for structure 1FBL. Protein is covered in a layer of points lying on the Solvent
 Accessible Surface of the protein. Each point represents its local chemical neighborhood and is colored according to its predicted ligandability
 score (from 0 = green to 1 = red). Points with high ligandablity score are clustered to form predicted binding sites (marked by coloring adjacent
 protein surface). In this case, the largest predicted pocket (shown in the close-up) is indeed a correctly predicted true binding site that binds a
 known ligand (magenta). Visualization is based on a PyMOL script produced by P2Rank




Implementation and usage                                                      and evaluate new models on custom datasets and then
P2Rank is a command line program written in Groovy                            use them for predictions. This approach can be used to
and Java distributed as a binary package that requires                        create models that are specialized for specific types of
no dependencies except Java Runtime Environment.                              proteins or ligands.
It is lightweight in the sense that (unlike many alterna-                        P2Rank has an efficient well optimized implementa-
tive stand-alone tools) it specifically does not depend on                    tion: required running time averages to less than 1 s for
other bioinformatics tools or large structural or sequence                    a protein of ∼2500 atoms on a single 3.7 GHz CPU core.
databases that would need to be installed on a local                          On multi-core machines datasets can be processed in
machine. It is platform independent (to the extent Java is)                   parallel with a configurable number of working threads.
and has been tested on Linux and Windows.                                     Memory footprint is around 1GB but grows only slowly
  Input is a PDB file or a dataset file that contains a list                  with additional working threads. Additionally, P2Rank
of PDB files. P2Rank is able to automatically produce                         has a clean internal Java API and apart from being used
predictions for any PDB file (single or multi chained)                        as a command line tool it can be easily employed as a
by running a single command (prank predict -f                                 library for LBS prediction by programs running on JVM.
protein.pdb). No preprocessing steps on part of the
user are needed. For each input protein, P2Rank pro-                          Results and discussion
duces an output CSV file which contains an ordered list                       Results
of predicted pockets and their scores. Pockets are char-                      We have extensively evaluated prediction performance
acterized by coordinates of their centers, by a list of sol-                  of P2Rank and compared it against several widely used
vent exposed protein atoms and by a list of amino acid                        and state-of-the art methods. Those include geomet-
residues that constitute the binding site. PDB file with                      ric Fpocket, energetic SiteHound, consensus based
labeled SAS points (which form a primary internal repre-                      MetaPocket 2.0 and deep learning based DeepSite. In
sentation of predicted pockets) can be also produced. The                     the comparison we focused mainly on tools that P2Rank
program can optionally generate a PyMOL [64] script                           directly competes with: that is template-free stand-alone
that produces 3D visualizations such as the one shown in                      fully automated tools that are freely available.
Fig. 1. In addition to that, P2Rank allows to easily train
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                                           Page 7 of 12




Table 3 Comparison  of    predictive                            performance          Table 4 Average number of predicted binding sites
on COACH420 and HOLO4K datasets
                                                                                                                           COACH420                        HOLO4K
                              COACH420                   HOLO4K
                                                                                     avg. protein atoms                    2179                            3908
                              Top-n     Top-(n+2)        Top-n       Top-(n+2)       avg. true sites                       1.2                             2.4
Fpocket                       56.4      68.9             52.4        63.1            Fpocket                               14.6                            27
Fpocket+PRANK         a
                              63.6      76.5             62.0        71.0            SiteHound                             66.2                            99.5
SiteHound†                    53.0      69.3             50.1        62.1            MetaPocket 2.0                        6.3                             6.4
MetaPocket 2.0    †
                              63.4      74.6             57.9        68.6            DeepSite                              3.2                             2.8
DeepSite†                     56.4      63.4             45.6        48.2            P2Rank                                6.3                             12.6
                          b
P2Rank[protrusion]            64.2      73.0             59.3        67.7            Displayed is the average total number of binding sites predicted per protein by
                                                                                     each method on a given dataset
P2Rank                        72.0      78.3             68.6        74.0
The numbers represent identification success rate [%] measured by DCCcriterion
(distance from pocket center to closest ligand atom) with 4 Å threshold
considering only pockets ranked at the top of the list (n is the number of ligands     Furthermore, we have compared prediction speed with
in considered structure)                                                             aforementioned and several additional tools. Results in
†
  These methods failed to produce predictions for some portion of input              Table 2 show that P2Rank is faster than other tools with
proteins. Here we display success rates calculated only based on subsets of
proteins, on which they finished successfully. Detailed, pairwise comparison
                                                                                     the exception of Fpocket.
with P2Rank on the exact subsets can be found in the Additional file 1.                Differences in average total number of predicted sites
a
  Predictions of Fpocket re-scored by PRANK algorithm (which is included in          are shown in Table 4. The table also shows that HOLO4K
P2Rank software package)                                                             dataset contains larger proteins with more binding sites
b
    Reduced version of P2Rank that uses only single geometric feature: protrusion
                                                                                     than COACH420. This is due to the fact that HOLO4K
                                                                                     contains mainly multimers and COACH420 only single-
   It should be noted that our prediction model was                                  chain proteins. Interestingly, Fpocket and P2Rank seem
trained on CHEN11 dataset and some arbitrary param-                                  to scale the number of predicted sites with protein size,
eters of the algorithm were tweaked with respect to the                              while MetaPocket 2.0 and DeepSite do not. SiteHound
performance on JOINED dataset (see “Datasets” section).                              produced significantly more small pockets that other
We want to emphasize that only results on CHEN420                                    tools.
and HOLO4K datasets represent an unbiased estimate of
P2Rank’s performance.
                                                                                     Discussion
   Results in Table 3 show that P2Rank clearly outper-
                                                                                     DeepSite is the only other machine learning based
forms other tools in Top-n and Top-(n+2) categories on
                                                                                     method in our benchmark and we shall discuss how it
both datasets. P2Rank also achieves higher success rates
                                                                                     relates to our method and offer possible explanation for
that were possible to achieve just by re-scoring predic-
                                                                                     its lower performance. Predictive model of DeepSite is
tions of Fpocket by PRANK algorithm (PRANK is part
                                                                                     deep convolutional neural network trained on a large
of P2Rank software package and works on similar princi-
                                                                                     dataset of 7622 structures derived from sc-PDB [65] data-
ples). Still, Fpocket+PRANK performed better than any
                                                                                     base. DeepSite is based on learning from relatively large
of the other tools with the exception of P2Rank.
                                                                                     instance representations (i.e. model input; 8 × 163 slid-
   We have also evaluated performance of a reduced ver-
                                                                                     ing box) and a large dataset, whereas P2Rank is based on
sion of P2Rank that uses only single geometric feature
                                                                                     smaller representations (1D feature vector) and smaller
(descriptor): protrusion. Surprisingly, even this simpli-
                                                                                     training dataset. Voxelized representation used by Deep-
fied, purely geometric version of P2Rank slightly outper-
                                                                                     Site, in related works also referred to as atomic grid [66,
forms other tools in most cases (with the exception of
                                                                                     67], is closer to the raw structural data (atomic coordi-
MetaPocket 2.0 in Top-(n+2) category).
                                                                                     nates and types) and as such it holds more information.
   Some of the evaluated tools failed to produce predic-
                                                                                     It potentially allows trained model to capture more inter-
tions on some portion of inputs. Since we wanted to
                                                                                     actions than our feature based representation. In the
compare the viability of the methods, not just robustness
                                                                                     light of our results, however, we suspect that even larger
of their implementations, we considered success rates
                                                                                     training datasets may be needed for such voxelized rep-
only on subsets of original datasets on which given tools
                                                                                     resentations to perform well. Another possible reason for
finished successfully and produced predictions. Detailed,
                                                                                     relatively poor performance of DeepSite in our bench-
pairwise breakdown of the results is included in Addi-
                                                                                     mark may be that our respective training sets come form
tional file 1.
                                                                                     different distributions, more specifically the fact that the
                                                                                     relevant ligands (and therefore binding sites) are defined
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                      Page 8 of 12




differently. More work is needed to compare respective          suspicious when we see reported success rates that are
approaches, ideally using the same training and test data-      unrealistically high, say close to or above 95% in Top-1/
sets and evaluation methodology. This discussion only           Top-n category (which seem to be above optimal achiev-
highlights prevalent and recognized [21, 26, 68] prob-          able rate on noisy datasets). This can be indicative of a
lem of the field: the lack of standardized protocols and        data leakage (in machine learning and knowledge based
benchmarks.                                                     methods) or overfitting on a given dataset (i.e. data-
   Another general problem in the field is the over-reli-       set was used to optimize parameters during develop-
ance on the ground truth as defined by known protein-           ment) or, in case of template based methods, of the fact
ligand complexes from PDB. It is naive to assume that in        that the query protein was not removed from the tem-
our datasets all possible binding sites are demarked by         plate library during evaluation (as we have seen in some
bound ligands. That is to say that many locations labeled       recent papers). We believe that if some method seem to
as negatives (non-binding sites) in the datasets may be         achieve such high success rates, especially on small data-
binding sites yet to be discovered, or they are already         sets, it may not be indicative of its true performance and
known, but the particular ligand binding is captured in a       researchers should check for mentioned pitfalls and try
different PDB entry. Due to protein flexibility and allos-      to evaluate it on larger datasets. More research is, how-
teric effects, in some cases it may not even be possible        ever, needed to support our conjecture and to provide
for a protein to bind two ligands at two known binging          better estimates.
sites at the same time. We conjecture that between 1/3             In the introduction, we have argued that template
and 1/2 of true ligand binding sites are not demarked by        based methods are not able to predict truly novel sites
ligands in structures directly taken from the PDB. This is      (with respect to their template library), implying that our
particularly problematic for machine learning and knowl-        method should be better in this regard. A question that
edge based methods which use such datasets for train-           can be raised here is, that since our method is based on
ing their models or constructing their knowledge bases.         machine learning from examples, whether that means
From their perspective it means that training datasets are      that it is also only as good as is the training set, and
extremely noisy.                                                therefore subject to similar limitations as template based
   There is no perfect solution, but the best effort to miti-   methods. The answer is yes, to some extent this is true
gate this issue we have encountered is expressed in the         for any machine learning based method. However, the
way CHEN11 dataset was constructed. For all proteins            premise of our method is that the model is not learning
in this dataset, close homologs were found in the PDB,          to remember particular binding sites, but rather learns
aligned with them and ligands from homologs were                what makes local neighbourhoods around the protein
superimposed to those structures. Consequently, it is           surface intrinsically ligandable. Algorithm should then be
less likely that CHEN11 dataset contains unmarked true          able to apply this learned generalized knowledge to pre-
binding sites (although some risk that some of those            dict novel sites. But this is exactly what can be illustrated
additional binding sites are false is introduced). We           by the performance of our method on a large dataset like
believe that this dataset serves as a better source for the     HOLO4K.
ground truth than raw structures taken directly from               The unique feature of our method is that we predict
PDB (therefore we use it as a training set despite its rela-    ligandability of points on a solvent accessible surface.
tively small size). The way this dataset was constructed        Other related machine learning approaches were focused
is akin to the working of template based methods, and           on predicting ligandability of residues, solvent exposed
we believe that, in a similar way, template based meth-         atoms or points on a regular grid. In our preliminary
ods can help to construct better training datasets in the       experiments, focusing on grid points or atoms led to
future (by adding very high confidence predictions based        significantly worse results. We mention it as this insight
on close homologs as binding sites).                            might be helpful for authors of related methods in the
   Furthermore, when such noisy datasets are used for           future.
evaluation (of all, not just machine learning based meth-
ods), there is a theoretical performance limit that can         Future work
be achieved even by an optimal predictor (i.e. predictor        One limitation of our tool is that it does not produce
that achieves Bayes optimal rate). Even optimal predic-         exact shapes and volumes of predicted binding sites. For
tor would sometimes predict (on top of the ranked list)         each predicted pocket, P2Rank can produce a set of its
fundamentally true binding site that is not correctly           SAS points that somewhat define its shape, but they are
labeled in the evaluation dataset, with the effect that a       not regularly spaced in 3D. This is something we would
100% success rate would not be achieved on this protein         like to address in the future versions of the software, and
and consequently on the dataset. For this reason we are         improve it to produce volumetrically exactly defined,
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                       Page 9 of 12




geometrically feasible binding sites. As a consequence, in       3. Predict ligandability score of SAS points by Random
our evaluation we did not use volumetric overlap identi-            Forest classifier.
fication criteria sometimes employed in other studies [18,       4. Cluster points with high ligandability score and thus
33]. It is possible that other methods produce predictions          form pocket predictions (single-linkage clustering
with more accurate shapes (where those binding sites are            with 3Å cut-off ).
found in the first place). However, given the large margin       5. Rank predicted pockets by cumulative ligandability
with which P2Rank outperformed other compared meth-                 score of their points (sum of squared ligandability
ods, it is very unlikely that the conclusions of the bench-         scores of all points in the cluster).
mark would be different using volumetric criteria.
   Currently, P2Rank still does not use all available infor-   Initial step of our approach relates our method to the
mation that is possible to derive from protein structure.      energetic method by Morita et al. [71], where points on
Sequence conservation and energetic calculations (using        a solvent accessible surface were used to discretize space
different probes) could be used to further enrich the          around the protein (in contrast with a typical approach of
feature vector. Our present research is also focused on        using points on a regular grid).
applying rotation invariant geometric 3D descriptors as           Feature vector that represents SAS points and their
well as more powerful machine learning methods to the          neighbourhoods contains 35 numerical features, some
problem.                                                       of which were inspired by other studies [72–76]. For the
                                                               complete list of features and analysis of their importance,
Materials and methods                                          see Additional file 1. The single most important feature
P2Rank algorithm                                               turned out to be a geometric feature termed protrusion.
The P2Rank algorithm (which principles we introduced           It is defined simply as a number of protein atoms within
previously in [49]) is based on classification of points       a sphere of 10 Å around a SAS point, and as such can be
evenly spread on protein’s Solvent Accessible Surface          seen as a proxy for point’s “buriedness”. In the “Results”
(referred to as SAS points). These points represent local      section we show that even a simplified version of the
spherical 3D neighbourhoods that are centered on them.         algorithm, based only on this feature alone, seem to out-
At the same time, they can be seen as potential locations      perform many of the other methods.
of contact atoms of potential ligands. Initially, SAS points      P2Rank is distributed with a pre-trained model based
are described by a vector of physico-chemical, geometric       on Random Forests algorithm that was trained on a rela-
and statistical features calculated from its local geometric   tively small but diverse CHEN11 dataset (see “Datasets”
neighbourhood. Consecutively, a predicted ligandability        section). Various arbitrary parameters of the algorithm
score is assigned to each SAS point by a machine learn-        (cut-offs, thresholds, protrusion radius, etc.) and hyper-
ing based model. Finally, the points with high predicted       parameters of Random Forest were optimized with
ligandability score are clustered to form predicted ligand     respect to the performance on JOINED dataset. The final
binding sites (see Fig. 1).                                    default model has 200 trees, each grown with no depth
   To generate predictions for a given protein using a         limit using 6 features.
pre-trained classification model P2Rank follows these
instructions:
                                                               Datasets
  1. Generate a set of regularly spaced points lying on a      To train and evaluate P2Rank we were working with fol-
     protein’s Solvent Accessible Surface (SAS points).        lowing datasets of protein-ligand complexes:
     Positions of the points are calculated by a fast numer-
     ical algorithm [69] implemented in CDK library [70].        ••  CHEN11—a dataset of 251 proteins harboring 476
  2. Calculate feature descriptors of SAS points based on            ligands introduced in LBS prediction benchmarking
     their local chemical neighborhood:                              study [21]. A non-redundant dataset designed in a
                                                                     way so that every SCOP family [77] has at most one
     (a) compute property vectors for protein’s solvent              typical representative and to minimize the number of
         exposed atoms,                                              unannotated binding sites (by superimposing ligands
     (b) project distance weighted properties of nearby              from very close homologs). As such it serves as a
         protein atoms onto SAS points (6Å neighbour-                good source for the ground truth and we employ it
         hood is considered, w(d) = 1 − d/6),                        as a training set. See [21] for the details on how it was
     (c) compute additional features describing SAS                  constructed.
         points’ neighborhoods and assign them directly          ••  JOINED—consists of structures from several smaller
         to SAS points.                                              datasets used in previous studies (B48/U48, B210,
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                  Page 10 of 12




     DT198, ASTEX) joined into one larger dataset. We        Conclusion
     use it as a development set (i.e. validation set).      We have presented P2Rank, a novel machine learning
                                                             based tool for prediction of ligand binding sites from
      •• B48/U48—Datasets that contain a set of 48 pro-      protein structure. We have shown that P2Rank outper-
          teins in a bound and unbound state [50].           forms several alternative tools on two large datasets
      ••  B210—a benchmarking dataset of 210 proteins in     and that it belongs to the fastest available tools. P2Rank
          bound state [50].                                  is able to work directly with multi-chain structures and
      ••  DT198—a dataset of 198 drug-target complexes       thus find potential binding sites that consist of residues
          [27].                                              from multiple chains. Among other advantages is the fact
      ••  ASTEX—Astex Diverse set [78] is a collection of    that P2Rank works out of the box, as it does not depend
          85 proteins that was introduced as a benchmark-    on other bioinformatics tools or databases. Unlike many
          ing dataset for molecular docking methods.         alternative stand-alone tools, P2Rank is able to make
  ••  COACH420—consists of 420 single chain structures       fully automated predictions from the command line (no
      that contain a mix of drug targets and naturally       manual preprocessing steps are needed).
      occurring ligands (we have taken COACH test set          P2Rank is, therefore, well suited to be used as a stable
      [42, 43] and removed proteins contained in CHEN11      component in structural bioinformatics pipelines, where
      and JOINED).                                           fast and accurate prediction is required. We believe that
  ••  HOLO4K—large dataset of protein-ligand complexes       P2Rank should be particularly beneficial for predicting
      based on the list published in [79]. Contains larger   novel allosteric sites, for which template based methods
      multi-chain structures downloaded directly from        would generally be less effective. P2Rank is available as
      PDB. Disjunct with CHEN11 and JOINED.                  an open source command line tool and a Java library.

Evaluation methodology
To evaluate predictive performance of P2Rank and com-        Availability and requirements
pare it with other methods we have used methodology           ••  Project name: P2Rank
based on ligand-centric counting and DCC(distance             ••  Project home page: http://siret​.ms.mff.cuni.cz/p2ran​
between the center of the pocket and any ligand atom)             k
pocket identification criterion with 4 Å threshold. Bind-     ••  Operating system(s): Platform independent
ing sites are defined by ligands present in evaluation        ••  Programming language: Groovy, Java
datasets. Every structure in a dataset can have more than     ••  Other requirements: JRE 8 or higher (Java 1.8)
one relevant ligand (see below) and for every relevant        ••  Source code: http://githu​b.com/rdk/p2ran​k
ligand, its binding site must be correctly predicted for a    ••  License: MIT
method to achieve 100% identification success rate on
the given dataset. Every relevant ligand contributes with
equal weight toward the final success rate. The output of    Additional file
prediction methods is a ranked list of several putative
binding sites, but during evaluation only those ranked         Additional file 1.
at the top are considered. We use Top-n and Top-(n+2)
rank cutoffs where n is the number of relevant ligands in    Abbreviations
the evaluated target protein structure (for proteins with    LBS: ligand binding site(s); MD: molecular dynamics; PDB: the Protein Data
                                                             Bank; SAS: solvent accessible surface; MCC: Matthews correlation coefficient;
only one ligand this corresponds to the usual Top-1 and      AUC​: area under the ROC curve (receiver operating characteristic); JVM: Java
Top-3 cutoffs). This evaluation methodology is the same      virtual machine.
as the one that was used in independent benchmarking
                                                             Authors’ contributions
study [21]. P2Rank is focused on predicting binding sites    DH suggested pocket representation based on aggregated local features.
for biologically relevant ligands and PDB files in consid-   RK introduced a machine learning approach, designed and implemented
ered datasets often contain ligands (or HET groups) that     the algorithm and preformed the experiments. DH supervised the project.
                                                             Both authors contributed to the writing of the paper. Both authors read and
are not relevant. To determine which ligands are rele-       approved the final manuscript.
vant we use a custom filter and alternatively the binding
MOAD [80] database. For more details on how we deter-        Acknowledgements
                                                             We would like to thank Michal Brylinski (author of eFindSite) for helping us to
mine which ligands are relevant, see Additional file 1.      clarify our view on template based methods.
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                                        Page 11 of 12




Competing interests                                                                18. Le Guilloux V, Schmidtke P, Tuffery P (2009) Fpocket: an open source
The authors declare that they have no competing interests.                             platform for ligand pocket detection. BMC Bioinform 10(1):168
                                                                                   19. Henrich S, Outi S, Huang B, Rippmann F, Cruciani G, Wade R (2010) Com-
Availability of data and materials                                                     putational approaches to identifying and characterizing protein binding
Datasets used in our benchmarks (together with predictions produced by all             sites for ligand design. J Mol Recognit JMR 23(2):209–219
evaluated methods) are available at http://githu​b.com/rdk/p2ran​k-datas​ets.      20. Leis S, Schneider S, Zacharias M (2010) In silico prediction of binding sites
                                                                                       on proteins. Curr Med Chem 17(15):1550–1562
Funding                                                                            21. Chen K, Mizianty M, Gao J, Kurgan L (2011) A critical comparative assess-
This work was supported by the project SVV 260451 and by the Grant Agency              ment of predictions of protein-binding sites for biologically relevant
of Charles University (project Nr. 1556217).                                           organic compounds. Structure (London, England : 1993) 19(5):613–621
                                                                                   22. Fauman EB, Rai BK, Huang ES (2011) Structure-based druggability
                                                                                       assessment-identifying suitable targets for small molecule therapeutics.
Publisher’s Note                                                                       Curr Opin Chem Biol 15(4):463–468 (Next Generation Therapeutics)
Springer Nature remains neutral with regard to jurisdictional claims in pub-       23. Roche DB, Brackenridge DA, McGuffin LJ (2015) Proteins and their inter-
lished maps and institutional affiliations.                                            acting partners: an introduction to protein-ligand binding site prediction
                                                                                       methods. Int J Mol Sci 16(12):29829–29842
Received: 12 November 2017 Accepted: 29 June 2018                                  24. Broomhead NK, Soliman ME (2017) Can we rely on computational predic-
                                                                                       tions to correctly identify ligand binding sites on novel protein drug tar-
                                                                                       gets? Assessment of binding site prediction methods and a protocol for
                                                                                       validation of predicted binding sites. Cell Biochem Biophys 75(1):15–23
                                                                                   25. Simões T, Lopes D, Dias S, Fernandes F, Pereira J, Jorge J, Bajaj C, Gomes A
References                                                                             (2017) Geometric detection algorithms for cavities on protein surfaces in
1. Konc J, Janežiž D (2014) Binding site comparison for function prediction            molecular graphics: a survey. In: Computer graphics forum
    and pharmaceutical discovery. Curr Opin Struct Biol 25:34–9                    26. Krivak R, Hoksza D (2015) Improving protein-ligand binding site predic-
2. Zheng X, Gan L, Wang E, Wang J (2013) Pocket-based drug design:                     tion accuracy by classification of inner pocket points using local features.
    exploring pocket space. AAPS J 15:228–241                                          J Cheminform 7(1):12
3. Pérot S, Sperandio O, Miteva M, Camproux A, Villoutreix B (2010) Drug-          27. Zhang Z, Li Y, Lin B, Schroeder M, Huang B (2011) Identification of
    gable pockets and binding site centric chemical space: a paradigm shift            cavities on protein surface using multiple computational approaches
    in drug discovery. Drug Discov Today 15(15–16):656–667                             for drug binding site prediction. Bioinformatics (Oxford, England)
4. Tibaut T, Borišek J, Novič M, Turk D (2016) Comparison of in silico tools for       27(15):2083–2088
    binding site prediction applied for structure-based design of autolysin        28. Ghersi D, Sanchez R (2009) EasyMIFS and SiteHound: a toolkit for the
    inhibitors. SAR QSAR Environ Res 27(7):573–587 (PMID: 27686112)                    identification of ligand-binding sites in protein structures. Bioinformatics
5. Xie L, Xie L, Bourne PE (2011) Structure-based systems biology for analyz-          (Oxford, England) 25(23):3185–3186
    ing off-target binding. Curr Opin Struct Biol 21(2):189–99                     29. Kauffman C, Karypis G (2009) Librus: combined machine learning and
6. Grove Laurie E, Sandor Vajda DK (2016) Computational methods to sup-                homology information for sequence-based ligand-binding residue
    port fragment-based drug discovery. In: Fagerberg J, Mowery DC, Nelson             prediction. Bioinformatics (Oxford, England) 25(23):3099–107
    RR (eds) Fragment-based drug discovery: lessons and outlook. Wiley,            30. Qiu Z, Wang X (2011) Improved prediction of protein ligand-binding sites
    Weinheim, pp 197–222 (Chap. 9)                                                     using random forests. Protein Peptide Lett 18(12):1212–1218
7. Laurie A, Jackson R (2006) Methods for the prediction of protein-ligand         31. Chen P, Huang JZ, Gao X (2014) Ligandrfs: random forest ensemble to
    binding sites for structure-based drug design and virtual ligand screen-           identify ligand-binding residues from sequence information alone. BMC
    ing. Curr Protein Peptide Sci 7(5):395–406                                         Bioinform 15(Suppl 15):4
8. Feinstein WP, Brylinski M (2015) Calculating an optimal box size for ligand     32. Jian JW, Elumalai P, Pitti T, Wu CY, Tsai KC, Chang JY, Peng HP, Yang AS
    docking and virtual screening against experimental and predicted bind-             (2016) Predicting ligand binding sites on protein surfaces by 3-Dimen-
    ing pockets. J Cheminform 7(1):1–10                                                sional probability density distributions of interacting atoms. PLoS ONE
9. Lionta E, Spyrou G, Cournia DKV (2014) Zoe: structure-based virtual                 11(8):0160315
    screening for drug discovery: principles, applications and recent              33. Jiménez J, Doerr S, Martínez-Rosell G, Rose AS, De Fabritiis G (2017)
    advances. Curr Top Med Chem 14(16):1923–1938                                       Deepsite: protein-binding site predictor using 3D-convolutional neural
10. Schomburg K, Bietz S, Briem H, Henzler A, Urbaczek S, Rarey M (2014) Fac-          networks. Bioinformatics 33(19):3036–3042
    ing the challenges of structure-based target prediction by inverse virtual     34. Nayal M, Honig B (2006) On the nature of cavities on protein sur-
    screening. J Chem Inf Model 54(6):1676–86                                          faces: application to the identification of drug-binding sites. Proteins
11. Degac J, Winter U, Helms V (2015) Graph-based clustering of pre-                   63(4):892–906
    dicted ligand-binding pockets on protein surfaces. J Chem Inf Model            35. Halgren TA (2009) Identifying and characterizing binding sites and assess-
    55(9):1944–1952 (PMID: 26325445)                                                   ing druggability. J Chem Inf Model 49(2):377–389 (PMID: 19154148)
12. Meyers J, Brown N, Blagg J (2016) Mapping the 3D structures of small           36. Capra JA, Laskowski RA, Thornton JM, Singh M, Funkhouser TA (2009) Pre-
    molecule binding sites. J Cheminform 8(1):70                                       dicting protein ligand binding sites by combining evolutionary sequence
13. Monzon AM, Zea DJ, Fornasari MS, Saldaño TE, Fernandez-Alberti S,                  conservation and 3D structure. PLoS Comput Biol 5(12):1000585
    Tosatto SCE, Parisi G (2017) Conformational diversity analysis reveals three   37. Wass MN, Kelley LA, Sternberg MJ (2017) 3DLigandSite: predicting ligand-
    functional mechanisms in proteins. PLOS Comput Biol 13(2):1–18                     binding sites using similar structures. Nucleic Acids Res 38(Web Server
14. Shen Q, Cheng F, Song H, Lu W, Zhao J, An X, Liu M, Chen G, Zhao Z,                issue):469–73
    Zhang J (2017) Proteome-scale investigation of protein allosteric regula-      38. Yu J, Zhou Y, Tanaka I, Yao M (2010) Roll: a new algorithm for the detec-
    tion perturbed by somatic mutations in 7000 cancer genomes. Am J                   tion of protein pockets and cavities with a rolling probe sphere. Bioinfor-
    Hum Genet 100(1):5–20                                                              matics 26(1):46–52
15. Bhagavat R, Sankar S, Srinivasan N, Chandra N (2018) An augmented              39. Volkamer A, Griewel A, Grombacher T, Rarey M (2010) Analyzing the
    pocketome: detection and analysis of small-molecule binding pockets in             topology of active sites: on the prediction of pockets and subpockets. J
    proteins of known 3D structure. Structure 26(3):499–5122                           Chem Inf Model 50(11):2041–52
16. Hussein H, Borrel A, Geneix C, Petitjean M, Regad L, Camproux A (2015)         40. Ngan CH, Hall DR, Zerbe B, Grove LE, Kozakov D, Vajda S (2012) FTSite:
    PockDrug-Server: a new web server for predicting pocket druggability on            high accuracy detection of ligand binding sites on unbound protein
    holo and apo proteins. Nucleic Acids Res 43(W1):436–442                            structures. Bioinformatics 28(2):286–7
17. Huang W, Lu S, Huang Z, Liu X, Mou L, Luo Y, Zhao Y, Liu Y, Chen Z, Hou T,     41. Xie Z, Hwang M (2012) Ligand-binding site prediction using ligand-
    Zhang J (2013) Allosite: a method for predicting allosteric sites. Bioinfor-       interacting and binding site-enriched protein triangles. Bioinformatics
    matics 29(18):2357–2359                                                            28(12):1579–1585
Krivák and Hoksza ﻿J Cheminform (2018) 10:39                                                                                                            Page 12 of 12




42. Roy A, Yang J, Zhang Y (2012) Cofactor: an accurate comparative algo-              63. Stank A, Kokh DB, Horn M, Sizikova E, Neil R, Panecka J, Richter S, Wade
    rithm for structure-based protein function annotation. Nucleic Acids Res               RC (2017) Trapp webserver: predicting protein binding site flexibility and
    40(W1):471–477                                                                         detecting transient binding pockets. Nucleic Acids Res 45(W1):325–330
43. Yang J, Roy A, Zhang Y (2013) Protein-ligand binding site recognition              64. Schrödinger LLC (2015) The PyMOL molecular graphics system,
    using complementary binding-specific substructure comparison and                       version 1.8
    sequence profile alignment. Bioinformatics 29(20):2588–2595                        65. Desaphy J, Bret G, Rognan D, Kellenberger E (2015) sc-PDB: a 3D-database
44. Lee HS, Im W (2013) Ligand binding site detection by local structure                   of ligandable binding sites-10 years on. Nucleic Acids Res 43(D1):399–404
    alignment and its performance complementarity. J Chem Inf Model                    66. Ragoza M, Hochuli J, Idrobo E, Sunseri J, Koes DR (2017) Protein-ligand
    53(9):2462–2470 (PMID: 23957286)                                                       scoring with convolutional neural networks. J Chem Inf Model 57(4):942–
45. Brylinski M, Feinstein WP (2013) eFindSite: improved prediction of ligand              957 (PMID: 28368587)
    binding sites in protein models using meta-threading, machine learning             67. Ragoza M, Turner L, Koes DR (2017) Ligand pose optimization with
    and auxiliary ligands. J Comput Aided Mol Des 27(6):551–567                            atomic grid-based convolutional neural networks. ArXiv e-prints
46. Heo L, Shin W, Lee M, Seok C (2014) GalaxySite: ligand-binding-site pre-           68. Schmidtke P (2011) Protein-ligand binding sites. Identification, characteri-
    diction by using molecular docking. Nucleic Acids Res 42(W1):210–214                   zation and interrelations. Ph.D. thesis, University of Barcelona
47. Viet Hung L, Caprari S, Bizai M, Toti D, Polticelli F (2015) Libra: ligand bind-   69. Eisenhaber F, Lijnzaad P, Argos P, Sander C, Scharf M (1995) The double
    ing site recognition application. Bioinformatics 31(24):4020–4022                      cubic lattice method: Efficient approaches to numerical integration of
48. Gao J, Zhang Q, Liu M, Zhu L, Wu D, Cao Z, Zhu R (2016) bSiteFinder, an                surface area and volume and to dot surface contouring of molecular
    improved protein-binding sites prediction server based on structural                   assemblies. J Comput Chem 16(3):273–284
    alignment: more accurate and less time-consuming. J Cheminform                     70. Steinbeck C, Han Y, Kuhn S, Horlacher O, Luttmann E, Willighagen E (2003)
    8(1):38                                                                                The chemistry development kit (CDK): An open-source Java library for
49. Krivák R, Hoksza D (2015) In: Dediu A-H, Hernández-Quiroz F, Martín-Vide               chemo- and bioinformatics. J Chem Inf Comput Sci 43(2):493–500 (PMID:
    C, Rosenblueth AD (eds) P2RANK: knowledge-based ligand binding site                    12653513)
    prediction using aggregated local features. Springer, Cham, pp 41–52               71. Morita M, Nakamura S, Shimizu K (2008) Highly accurate method for
50. Huang B, Schroeder M (2006) Ligsitecsc: predicting ligand binding sites                ligand-binding site prediction in unbound state (apo) protein structures.
    using the connolly surface and degree of conservation. BMC Struct Biol                 Proteins 73(2):468–79
    6(1):19                                                                            72. Kyte J, Doolittle RF (1982) A simple method for displaying the hydro-
51. Laskowski RA, Watson JD, Thornton JM (2005) Profunc: a server for pre-                 pathic character of a protein. J Mol Biol 157(1):105–132
    dicting protein function from 3D structure. Nucleic Acids Res 33:89–93             73. Desaphy J, Azdimousa K, Kellenberger E, Rognan D (2012) Comparison
52. Brylinski M, Skolnick J (2008) A threading-based method (FINDSITE) for                 and druggability prediction of protein-ligand binding sites from pharma-
    ligand-binding site prediction and functional annotation. Proc Natl Acad               cophore-annotated cavity shapes. J Chem Inf Model 52(8):2287–2299
    Sci USA 105(1):129–134                                                             74. Kapcha LH, Rossky PJ (2014) A simple atomic-level hydrophobicity scale
53. Skolnick J, Brylinski M (2009) FINDSITE: a combined evolution/structure-               reveals protein interfacial structure. J Mol Biol 426(2):484–498
    based approach to protein function prediction. Briefings Bioinform                 75. Khazanov NA, Carlson HA (2013) Exploring the composition of protein-
    10(4):378–391                                                                          ligand binding sites on a large scale. PLoS Comput Biol 9(11):1003321
54. Lee J, Freddolino PL, Zhang Y (2017) In: Rigden DJ (ed) Ab initio protein          76. Pintar A, Carugo O, Pongor S (2002) Cx, an algorithm that identifies
    structure prediction. Springer, Dordrecht, pp 3–35                                     protruding atoms in proteins. Bioinformatics 18(7):980–984
55. Karanicolas J, Corn J et al (2011) A de novo protein binding pair by com-          77. Murzin AG, Brenner SE, Hubbard T, Chothia C (1995) Scop: a structural
    putational design and directed evolution. Mol Cell 42(2):250–260                       classification of proteins database for the investigation of sequences and
56. Damborsky J, Brezovsky J (2014) Computational tools for designing and                  structures. J Mol Biol 247(4):536–540
    engineering enzymes. Curr Opin Chem Biol 19(Supplement C):8–16                     78. Hartshorn M, Verdonk M, Chessari G, Brewerton S, Mooij W, Mortenson P,
    (Biocatalysis and biotransformation Bioinorganic chemistry)                            Murray C (2007) Diverse, high-quality test set for the validation of protein-
57. Wang M, Zhao H (2016) In: Stoddard BL (ed) Combined and iterative use                  ligand docking performance. J Med Chem 50(4):726–741
    of computational design and directed evolution for protein–ligand bind-            79. Schmidtke P, Souaille C, Estienne F, Baurin N, Kroemer R (2010) Large-
    ing design. Springer, New York, pp 139–153                                             scale comparison of four binding site detection algorithms. J Chem Inf
58. Di Pietro O, Juárez-Jiménez J, Muñoz-Torrero D, Laughton CA, Luque FJ                  Model 50(12):2191–200
    (2017) Unveiling a novel transient druggable pocket in bace-1 through              80. Hu L, Benson ML, Smith RD, Lerner MG, Carlson HA (2005) Binding moad
    molecular simulations: conformational analysis and binding mode of                     (mother of all databases). Proteins Struct Funct Bioinform 60(3):333–340
    multisite inhibitors. PLOS ONE 12(5):1–22                                          81. Zhu H, Pisabarro MT (2011) MSPocket: an orientation-independent
59. Gallo Cassarino T, Bordoli L, Schwede T (2014) Assessment of ligand                    algorithm for the detection of ligand binding pockets. Bioinformatics
    binding site predictions in CASP10. Proteins Struct Funct Bioinform                    27(3):351–358
    82:154–163
60. Haas J, Roth S, Arnold K, Kiefer F, Schmidt T, Bordoli L, Schwede T (2013)
    The protein model portal-a comprehensive resource for protein structure
    and model information. Database 2013:031
61. Ma B, Shatsky M, Wolfson HJ, Nussinov R (2002) Multiple diverse ligands
    binding at a single protein site: a matter of pre-existing populations.
    Protein Sci 11(2):184–197
62. Schmidtke P, Axel B, Luque F, Barril X (2011) MDpocket: open-source
    cavity detection and characterization on molecular dynamics trajectories.
    Bioinformatics (Oxford, England) 27(23):3276–3285
