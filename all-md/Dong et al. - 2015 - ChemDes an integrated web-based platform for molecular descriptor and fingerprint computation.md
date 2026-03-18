Dong et al. J Cheminform (2015) 7:60
DOI 10.1186/s13321-015-0109-z




 SOFTWARE                                                                                                                                        Open Access

ChemDes: an integrated web‑based
platform for molecular descriptor
and fingerprint computation
Jie Dong1, Dong‑Sheng Cao1*, Hong‑Yu Miao2, Shao Liu3, Bai‑Chuan Deng4, Yong‑Huan Yun4,
Ning‑Ning Wang1, Ai‑Ping Lu5, Wen‑Bin Zeng1* and Alex F. Chen1


  Abstract
  Background: Molecular descriptors and fingerprints have been routinely used in QSAR/SAR analysis, virtual drug
  screening, compound search/ranking, drug ADME/T prediction and other drug discovery processes. Since the calcula‑
  tion of such quantitative representations of molecules may require substantial computational skills and efforts, several
  tools have been previously developed to make an attempt to ease the process. However, there are still several hurdles
  for users to overcome to fully harness the power of these tools. First, most of the tools are distributed as standalone
  software or packages that require necessary configuration or programming efforts of users. Second, many of the
  tools can only calculate a subset of molecular descriptors, and the results from multiple tools need to be manually
  merged to generate a comprehensive set of descriptors. Third, some packages only provide application programming
  interfaces and are implemented in different computer languages, which pose additional challenges to the integration
  of these tools.
  Results: A freely available web-based platform, named ChemDes, is developed in this study. It integrates multiple
  state-of-the-art packages (i.e., Pybel, CDK, RDKit, BlueDesc, Chemopy, PaDEL and jCompoundMapper) for comput‑
  ing molecular descriptors and fingerprints. ChemDes not only provides friendly web interfaces to relieve users from
  burdensome programming work, but also offers three useful and convenient auxiliary tools for format converting,
  MOPAC optimization and fingerprint similarity calculation. Currently, ChemDes has the capability of computing 3679
  molecular descriptors and 59 types of molecular fingerprints.
  Conclusion: ChemDes provides users an integrated and friendly tool to calculate various molecular descriptors and
  fingerprints. It is freely available at http://www.scbdd.com/chemdes. The source code of the project is also available as
  a supplementary file.
  Keywords: Molecular descriptors, Molecular fingerprints, Online descriptor calculation, QSAR/QSPR,
  Molecular representation, Chemoinformatics


Background                                                                              molecular structure and activity from different aspects.
Molecular descriptors are experimentally-measured or                                    Molecular fingerprints are property profiles of a mol-
theoretically-derived properties of a molecule [1]. More                                ecule, usually in forms of bit or count vectors with the
specifically, they are quantitative representations of phys-                            vector elements indicating the existence or the frequen-
ical, chemical or topological characteristics of molecules                              cies of certain properties, respectively. Both molecular
that summarize our knowledge and understanding of                                       descriptors and fingerprints play a fundamental role in
                                                                                        QSAR/SAR analysis, virtual molecule screening, simi-
                                                                                        larity-based compound search, target molecule ranking,
*Correspondence: oriental‑cds@163.com; wbzeng@hotmail.com
1
  School of Pharmaceutical Sciences, Central South University,                          drug ADME/T prediction and the other drug discovery
Changsha 410013, Hunan, People’s Republic of China                                      processes [2–12].
Full list of author information is available at the end of the article

                                            © 2015 Dong et al. This article is distributed under the terms of the Creative Commons Attribution 4.0 International License
                                            (http://creativecommons.org/licenses/by/4.0/), which permits unrestricted use, distribution, and reproduction in any medium,
                                            provided you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license,
                                            and indicate if changes were made. The Creative Commons Public Domain Dedication waiver (http://creativecommons.org/
                                            publicdomain/zero/1.0/) applies to the data made available in this article, unless otherwise stated.
Dong et al. J Cheminform (2015) 7:60                                                                             Page 2 of 10




   Various molecular descriptors and fingerprints have          and more complex three-dimensional (3-D) descriptors.
been developed in previous studies for quantitative             Additionally, ChemDes provides three useful auxiliary
molecular representation. Besides their extensive usage         tools, named ChemCONV, ChemMOP and ChemFPS,
in the aforementioned regular applications (e.g., QSAR/         for convenient format converting, MOPAC optimiza-
QSPR modeling based on machine learning techniques              tion and fingerprint similarity calculation, respectively.
[13–16]), molecular descriptors and fingerprints are also       We thus believe ChemDes is a useful platform that better
shown to have a significant potential to play a critical role   suits the needs in related chemoinformatics and bioinfor-
in studies of current scientific interests, such as the iden-   matics studies.
tification of biomolecular targets and the network anal-
ysis of protein–ligand interactions. For example, Bork          Implementation
et al. [17] successfully identified certain potential targets   Development environment
by combining the chemical similarity and side-effect            Python programming language has been becoming very
similarity. Keiser et al. [18] investigated the relationships   active in the research community because of its scal-
between protein function similarity and ligand structure        ability and rich library functions. In ChemDes, Python
similarity to predict new high-potential drug targets. Fur-     is chosen as the main development language because it
thermore, several studies employed molecular descrip-           could work well with other tools or packages developed
tors or fingerprints to predict drug-target interactions or     by different programming languages, and they have good
understand the action mechanisms of drugs [19–23]. In           interaction and compatibility with each other. There are
addition, molecular descriptors or fingerprints were also       also plenty of libraries for the scientific computation
used to characterize the structural information of amino        such as Numpy, scikit-learn and Pandas. Moreover, some
acids or nucleotides for developing more effective protein      packages or tools used in ChemDes such as Pybel and
or RNA/DNA descriptors [24–26].                                 RDKit all provide the Python application program inter-
   Existing tools for molecular descriptor and finger-          faces (APIs). This makes it possible to integrate these dif-
print calculation include DRAGON [27], BlueDesc [28],           ferent resources in the Python language framework.
CDK Descriptor Calculator [29], PaDEL [30], Mold2                 The whole system runs on an ECS (elastic compute
[31], ChemAxon JChem [32], ADMEWORKS Model-                     service) server of Aliyun. The number of CPU cores
Builder [33], CDK [34], RDKit [35], Chemopy [36], etc.          and memory are automatically allocated to the run-
Several generic drug design software such as MOE [37],          ning instances on demand, which ensures the elastically
SYBYL-X [38] and Discovery Studio [39] also provide the         stretchable computing capability. Django is chosen as a
descriptor calculation functionalities. However, many           high-level Python web framework to encourage the rapid
of these tools only covers a subset of molecular descrip-       development and clear design. According to its model-
tors and/or fingerprints such that users need to manu-          visualization-control (MVC) design pattern, the whole
ally merge the outcomes from multiple tools to obtain a         system is divided into three main components: the back-
comprehensive set of results, which inevitably take a cer-      end calculating program, the back-end control program
tain degree of unnecessary and tedious efforts. Also, as        and the front-end visualization program. At the back-
standalone packages, the deployment of these tools may          end, the authors use uWSGI + Nginx as the web server,
require users to go through a sophisticated installation        and use MySQL database for data storage and retrieval.
and configuration process, which could be challenging           At the front end, the website is designed in accord-
for entry-level users. More importantly, some of the tools      ance with W3C standards. In addition, the JavaScript
mentioned above (e.g., RDKit) only provide application          and jQuery are also utilized to accomplish some com-
programming interfaces to users and different tools are         plex interaction processes which could effectively avoid
implemented in different computer languages, which sig-         potential problems of some strict runtime environment
nificantly hamper the broader applications of these tools.      and security risks.
It is therefore useful to integrate and provide these tools
to end users in a more friendly way.                            Input/output system
   In this study, we developed a freely-available web-based     The Input/output system, as the basic part of the Chem-
platform called ChemDes, which provides an online ser-          Des platform, is mainly responsible for the input or out-
vice to the public for calculating a variety of molecular       put of the strings, commands and files. ChemDes uses
descriptors and fingerprints conveniently and instantly.        the functions like input, file, open, write, getcwd and
More specifically, ChemDes can compute 3679 descrip-            setcwd from Python I/O system to accomplish the file
tors and 59 types of molecular fingerprints, including,         reads and writes. In order to rapidly handle large files,
e.g., the one-dimensional bulk properties of compounds,         the other methods like Chunks are used to make sure the
the two-dimensional topological and charge indices,             success of uploading and storing large files. In addition,
Dong et al. J Cheminform (2015) 7:60                                                                          Page 3 of 10




relative paths instead of absolute paths are also used to     optimizing method such as Gaussian program. This is
enhance the transportability of the platform. Herein,         very important for the computation of 3-D molecular
ChemDes only accepts molecular file types in the for-         descriptors, especially for an instant computing platform.
mats of SMILES and SDF. However, before transferred           It should be noted that the MOPAC optimization module
to the back-end calculating program, these inputs must        will only be activated when users submit a job to com-
be validated by the format authentication and the for-        pute 3-D molecular descriptors. Additionally, a full-time
mat validation programs. Moreover, the SDF format             molecular optimization module called ChemMOP was
input will accept an extra validation of format legiti-       also developed to perform the molecular optimization
macy through a piece of JavaScript program at the front       operation conveniently.
end. After the structure identification, molecules will be
parsed and instantiated as different molecular objects        Integration of APIs
such as pybel.Molecule, rdk.Molecule (myMol) and Mol-         ChemDes integrates seven toolkits to calculate a large
ecule (myCDKMolecule). Different molecular objects            number of molecular descriptors and fingerprints,
have different attributes and methods, which is the main      including Pybel [43], RDKit, CDK, Chemopy, BlueDesc
premise of calling the corresponding calculating func-        PaDEL, jCompoundMapper [44]. To perform these oper-
tions. Herein, the authors integrated the corresponding       ations, we need to integrate all the related APIs in the
molecular wrappers and realized the molecular informa-        back-end calculating program. A brief list of these APIs
tion exchange between different molecular objects. Once       is summarized in Fig. 1. Because these seven toolkits are
these molecular objects are successfully obtained, the        written and called in different program languages, it is
back end calculating program could call them to calculate     very difficult to integrate them into a unified platform.
the corresponding molecular descriptors.                      However, ChemDes integrates various APIs in different
  To facilitate the user’s application to the ChemDes         program languages. Some packages such as Chemopy,
platform, a useful auxiliary tool called ChemCONV was         Pyebl and RDKit are written in Python language or have
developed to realize the format conversion between            support for Python script. In other words, they all have
dozens formats of molecular files. ChemCONV allows            ready-for-use Python APIs. Take RDKit for an example,
users to import 7 types of formats and export 11 types        we choose its 7 functionalities related with molecular
for extensive applications, and it also realized the batch    descriptors and 11 functionalities related with molecular
computing by submitting a molecular file with multiple        fingerprints. However, these functionalities have different
molecules. We suggest that all formats of molecular files     specifications and implementations. Some of these func-
should be firstly converted to SMILES or SDF in these sit-    tionalities are rooted in the modules and some are calla-
uations. This will be an effective way to avoid the excep-    ble functions; in some cases, the functions require default
tion caused by these situations.                              parameters; different functions may generate different
                                                              object types; the results of fingerprints of count version
MOPAC optimization                                            contain frequency information while the bit version does
When 3-D molecular descriptors are calculated, chemi-         not. In order to realize the efficient and unified compu-
cal structures should be optimized in advance to obtain       tation, particular modules with corresponding classes or
3-D coordinates or atom charge information. Herein, the       functions have been developed to handle these situations.
authors choose MOPAC [40] to accomplish this work.            A calc_fun module is developed to reorganize the related
MOPAC is a general-purpose semi-empirical molecu-             APIs and assure a unified way to call the functions. It
lar orbital package. Molecular optimization driven by         also responds to work out the corresponding descrip-
MOPAC is widely employed to optimize the molecular            tor names and their types. For example, it picks out the
structure in QSAR/QSPR and the other applications in          functions like CalcChi0n, CalcChi0v and CalcChi1n
chemoinformatics. Compared with the other molecular           from the rdkit.rdMolDescriptors and puts them into con-
optimization programs, MOPAC includes more built-in           nectivity descriptors, the functions like CalcNumRings,
molecular force fields, which will give us multiple choices   CalcNumAmideBonds and CalcNumRotatableBonds into
to perform the optimization and reduce the risks that         constitutional descriptors. A result_wash module is also
may arise from a single method. Consequently, ChemDes         developed to deal with different results and to allow for
provides seven semi-empirical methods for the molecu-         uniform access to the descriptor values via the methods
lar optimization, including AM1,PM3, MNDO, MNDO-              from the alternative logical branches. Obviously, it is a
d, RM1, PM6, and PM7 [41, 42]. Users can choose one           barrier to interoperability that one programming lan-
particular molecular force field to perform the optimi-       guage usually cannot simultaneously access more than
zation according to their needs. Additionally, it will be     one toolkit. Among these toolkits, CDK, BlueDesc and
less time consuming than the other traditional ab initio      PaDEL are Java software and do not have exactly APIs
Dong et al. J Cheminform (2015) 7:60                                                                                                      Page 4 of 10




 Fig. 1 The APIs integrated in ChemDes. ChemDes integrated all the APIs related to molecular descriptors and fingerprints from six toolkits. The APIs
 from each toolkit are divided into two main parts: the APIs for molecular descriptors and the APIs for fingerprints




for Python. In order to access Java libraries from CPy-                      optimized some related parameters of Nginx and uWSGI
thon, the Python library JPype is needed. This starts an                     such as max-requests, harakiri and keepalive_timeout. By
instance of the Java virtual machine and uses the Java                       employing the certain architectures, the balance between
native interface to communicate back and forth. By using                     system resource occupation and computational efficiency
JPype, we are allowed to obtain the Java class or call the                   is maintained; the good independence and safety of a
Java functions related to the APIs listed here.                              long time data operation and file access from different
                                                                             requests are also guaranteed.
Multitasking server architectures
A web-based platform must have robust multitasking                           Results
architectures to enable different users to obtain services                   User interface
at the same time. To meet this need, the Nginx + uWSGI                       To provide an online computing service based on web,
architecture is used. We use the preforking operational                      the user interface should be convenient and easy-to-use
mode of uWSGI with the multiply interpreters. uWSGI                          for the users. Herein, the user interface of ChemDes
serves responses to the Nginx via the WSGI protocol.                         consists of four main modules: “Webserver”, “Library”,
The dynamic data from interaction between Python com-                        “Tools” and “Help”. The “Webserver” is the main entrance
putational program and uWSGI will then interact with                         for users to calculate molecular descriptors. It provides
Nginx, and the latter will serves results to the clients in                  different entrances according to the sources and types
form of static contents. Additionally, in order to meet                      of molecular descriptors. The “Library” module provides
time requirement for data operation, the authors have                        the detailed definitions and references for all molecular
Dong et al. J Cheminform (2015) 7:60                                                                            Page 5 of 10




descriptors and fingerprints that can be calculated by          ChemDes provides an integrated approach to access all
ChemDes. It would be very convenient to check and               these molecular descriptors.
interpret the meaning of each molecular descriptor. The
“Tools” module provides the entrance for the three aux-         Computation of molecular fingerprints
iliary tools (ChemCONV, ChemMOP and ChemFPS).                   Molecular fingerprint is a frequently-used abstract repre-
These three useful auxiliary tools help the users conveni-      sentation which allows the computationally efficient han-
ently perform format converting, MOPAC optimization             dling and comparison of chemical structures. It plays an
and fingerprint similarity, respectively. At last, the “Help”   important role in database search/clustering, similarity
module provides detailed instructions of all the major          screening and molecular diversity analysis. Several tool-
functions of this platform, and some frequently asked           kits provide a few fingerprinting algorithms, however,
questions and the solutions are also listed there. The          these algorithms are dispersive and do not have uniform
users could also ask more questions and provide some            inputs and outputs sometimes. Besides, it is not easy to
suggestions to help us improve the ChemDes platform. In         use them for users without programming skills. In con-
addition to the four main parts mentioned above, there          text of this, ChemDes is developed to compute 59 types
are also some other functions that will not be described        of fingerprints without these limitations. Likewise, we
in details here. For example, the functions of structural       have organized and classified the molecular fingerprints.
examination and visualization from JSDraw [45]. These           A list of molecular fingerprints covered by ChemDes is
functions may be triggered in related stages, and then fin-     summarized in Table 2. The table shows us that plenty of
ish their missions.                                             the fingerprinting algorithms are implanted in ChemDes.
                                                                Each toolkit has its representative implementation of fin-
Computation of molecular descriptors                            gerprints, for example, the FP2 fingerprints, FP3 finger-
ChemDes computes 1-D/2-D descriptors representing               prints from Pybel and the RDK fingerprints from RDKit.
molecular properties and structural information from            At the same time, some fingerprints are covered by differ-
the molecular graph. Most of them have garnered con-            ent toolkits such as the MACCS fingerprints. It should be
siderable interest because of the ease of generation and        noted that the ChemDes platform mainly incorporated
the fast speed with which these computations can be             jCompoundMapper developed by Hinselmann et al. It
completed. They have been extensively used in modeling          provides dozens of popular fingerprinting algorithms for
various physicochemical properties as well as biologi-          chemical graphs. By providing plenty of fingerprinting
cal activities. Currently, ChemDes allows users to com-         algorithms, ChemDes enables users to calculate finger-
pute 2618 1-D/2-D molecular descriptors conveniently.           prints with diversified choices.
As we know, 1-D/2-D molecular representations, how-
ever, do not contain any stereo chemical information,           Customized computation
which limits the applications that require the properties       In order to make the calculation of molecular descrip-
depending on internal coordinates or absolute orienta-          tors more sophisticated, a customized calculation mod-
tion or different conformations. Therefore, we incorpo-         ule is developed. As described above, we have analyzed
rated the 3-D descriptors to represent the 3-D structural       and classified all the molecular descriptors that Chem-
features of chemicals. This platform can be used to com-        Des covers, and then divided these descriptors into sev-
pute 1053 3-D molecular descriptors. In particular, each        eral subsets. On the basis of this, we designed and added
molecule will be pre-optimized by MOPAC to obtain the           this module to allow users to calculate certain types of
3D coordinates essential for this calculation. According        descriptors according to their requirements. This mod-
to the different molecular representations, the molecu-         ule, firstly, meets the requirements of selecting different
lar descriptors are divided into 20 logical blocks. A list      types of molecular descriptors to calculate. Secondly,
of all molecular descriptors covered by ChemDes is              users can also customize different kinds of optimization
summarized in Table 1. From Table 1, one can see that           for 3-D molecular structure information. Thirdly, this
ChemDes covers a wide range of molecular descriptors            module makes it convenient to achieve a study or com-
and the 2-D descriptors make up most of them. Among             parison of the performance of various molecular descrip-
all the descriptors, the number of E-state descriptors is       tors. For example, using different types of molecular
obviously more than the others. Moreover, some of the           descriptors with their detailed definitions would be very
descriptors have been implemented in every toolkit              helpful to variable selection and model explanation when
such as the constitutional descriptors, while some oth-         the users establish QSAR models. Besides, it should be
ers are just implemented in one certain toolkit such as         an efficient way to save system resources and to make
the MoRSE descriptors. This indicates that the struc-           a better user experience that users choose this kind of
tural features are dispersive in these toolkits while the       computation.
Dong et al. J Cheminform (2015) 7:60                                                                                                          Page 6 of 10




Table 1 The list of molecular descriptors covered by ChemDes
Type of descriptors                                      Dimension                          Number of descriptors             The origin of features

Constitutional descriptors                               1                                  309                               A, B, C, D, E, F
Molecular format descriptors                             1                                    6                               A
Autocorrelation descriptors                              2                                  467                               C, B, E, F
Basak descriptors                                        2                                   63                               B, E
BCUT descriptors                                         2                                   12                               C, E
Burden descriptors                                       2                                  160                               B, E
Connectivity descriptors                                 2                                  194                               C, B, D, E, F
E-state descriptors                                      2                                  734                               B, E
Kappa descriptors                                        2                                   92                               C, B, E
Molecular property descriptors                           2                                   55                               A, B, C, D, E, F
Quantum chemical descriptors                             2                                    7                               C, E
Topological descriptors                                  2                                  376                               B, C, D, E, F
MOE-type descriptors                                     2                                  118                               B, D
Charge descriptors                                       2                                   25                               B
3D Autocorrelation descriptors                           3                                   80                               E
CPSA descriptors                                         3                                  116                               B, C, E, F
RDF descriptors                                          3                                  390                               B, E
Geometrical descriptors                                  3                                   62                               B, C, E, F
MoRSE descriptors                                        3                                  210                               B
WHIM descriptors                                         3                                  195                               B, C, E, F
A, B, C, D, E, F stands for Pybel, Chemopy, CDK, RDKit, PaDEL, and BlueDesc, respectively



Analysis and discussion                                                                may indicate a bug in one or the other toolkit while the
Molecular descriptors can be categorized according to                                  calculated values are not highly correlated.
different angles and situations. The main basis that we                                   In order to give a clear and meaningful visualization
divide these molecular descriptors into 20 logical blocks                              of the relationship between the descriptors covered by
is as follows: (a) the elaboration of molecular descrip-                               ChemDes and those calculated by the other toolkits,
tors from Handbook of Molecular Descriptors [1]; (b)                                   the full comparison is performed using a Venn dia-
the definition of molecular descriptors from the source                                gram [46], as shown in Fig. 2. The Pybel is not included
code of each toolkit; (c) the definition from the API docu-                            here, just because the number of descriptor covered by
mentation of each toolkit. In addition, for those descrip-                             it is too small compared with the others. We consider
tors that do not have a clear classification, we categorize                            the descriptors from each toolkit as a set whether there
some commonly used molecular properties as molecular                                   exist ones from other toolkits having the same names
property descriptors, and categorize some ones that are                                with them. The intersection set represents the molecu-
associated with quantum chemistry as quantum chemical                                  lar descriptors two toolkits both include. Of course,
descriptors. Some molecular descriptors that are associ-                               there’s one point that should be mentioned: the common
ated with molecular formats are categorized as molecular                               descriptors of two toolkits means that they have same
format descriptors. The definition and related references                              names and common basic definitions. But this do not
for each descriptor are all available in “Library” module                              mean that they are totally the same descriptors, because
mentioned above.                                                                       the implementation of the origin algorithms in differ-
  For the purpose of further comparison and study, we                                  ent toolkits maybe slightly different from each other. For
retain descriptors that have the same names and come                                   example, the values of “fmf ” (a descriptor characterizing
from different toolkits. ChemDes makes it easy to com-                                 complexity of a molecule) separately calculated by PaDEL
pare the results obtained by different toolkits for the                                and CDK are usually not consistent. From Fig. 2, one
same descriptors. This could be useful when identifying                                can clearly see that ChemDes has integrated most of the
bugs, applying a test suite, or finding the strengths and                              commonly used toolkits for the calculation of molecular
weaknesses of particular implementations. For example,                                 descriptors and fingerprints, and the number of descrip-
when different toolkits calculate the same descriptors, it                             tors it covers is also more than the number from other
Dong et al. J Cheminform (2015) 7:60                                                                                                               Page 7 of 10




Table 2 The list           of    molecular         fingerprints          covered
by ChemDes
Type of molecular fingerprints                        The origin of algorithm

FP2 fingerprints                                      A
FP3 fingerprints                                      A
FP4 fingerprints                                      A, B
MACCS fingerprints                                    A, B, C, D, E, F
Daylight-type fingerprints                            B
E-state fingerprints                                  B, C, D, E
Atom Paris fingerprints                               B, D, E
Torsions fingerprints                                 B, D
Morgan fingerprints                                   B, D
CDK fingerprints                                      C, E
Pubchem fingerprints                                  C, E
CDK extended fingerprints                             C, E
Klekota-Roth fingerprints                             C, E
GraphOnly fingerprints                                C, E
Hybridization fingerprints                            C
Substructure fingerprints                             C, E                          Fig. 2 The relationship between the descriptors calculated by dif‑
RDK fingerprints                                      D                             ferent toolkits. The circles in different colors represent the descriptors
Layered fingerprints                                  D                             from different toolkits. The area size of each circle is proportional to
                                                                                    the number of descriptors, and the area size of the intersection set is
Pattern fingerprints                                  D
                                                                                    proportional to the number of descriptors they both include
Klekota-Roth fingerprint count                        E
Substructure fingerprint count                        E
2D atom pairs count                                   E
Othersa                                               F                            fingerprints. Compared with the other similar dedicated
A, B, C, D, E, F stands for Pybel, Chemopy, CDK, RDKit, PaDEL, and                 software instead of with general QSAR software that have
jCompoundMapper, respectively                                                      descriptor calculation features or programming librar-
a
  Fingerprints from jCompoundMapper: DFS, ASP, AP2D, AT2D, AP3D,                   ies, ChemDes has several significant advantages: (a)
AT3D, CATS2D, CATS3D, PHAP2POINT2D, PHAP3POINT2D, PHAP2POINT3D,
PHAP3POINT3D, ECFP, ECFPVariant, LSTAR, SHED, RAD2D, RAD3D, MACCS                  ChemDes is freely available to the public and requires no
                                                                                   programming skills. In some cases, molecular descrip-
                                                                                   tor calculation can usually be an important step at the
toolkits. Meanwhile, the types of the descriptors are                              whole project such as QSAR/QSPR, similarity search-
of high diversity. Applying different kinds of molecu-                             ing, and virtual screening. Researchers just need a freely
lar descriptors are very necessary for a specific research                         and easily accessible way to obtain the values, so being
problem. For example, molecular volume descriptors or                              free is very helpful. Furthermore, for some pharmacolo-
those characterizing molecular polarity would be more                              gists and biological scientists, they usually focus more on
relevant to study the LogD. As another example, hydro-                             practical results and data rather than tedious deployment
gen bonding related descriptors may be more needed to                              or programming process. Their major focus is rather dif-
study drug-target interaction. In the diagram, however,                            ferent from the focus from computational chemistry or
most of toolkits computes several specific molecular                               chemoinformatics scientists. By using ChemDes they can
descriptors which results in limited types of descriptors.                         achieve their goals more rapidly and directly. (b) Chem-
This indicates that descriptors from these toolkits are                            Des has integrated various molecular descriptors and
incomprehensive. Herein, the authors have finally inte-                            fingerprints from the toolkits written in different pro-
grated these current toolkits by developing ChemDes to                             gramming languages. As we can see that three types of
work around this limitation and to give more diversified                           popular programming languages are used in these tool-
choices to researchers.                                                            kits, including C++, Python and Java. On the one hand,
                                                                                   limited features represented by a single toolkit will be not
Features                                                                           so good for users to do a comprehensive comparison and
As described above, we have detailedly presented the                               selection. On the other hand, in some cases, it is very dif-
ChemDes platform that covers 3679 molecular descrip-                               ficult or infeasible to restore to a runtime environment
tors with diverse types and 59 types of molecular                                  with the same configuration of the authors, because most
Dong et al. J Cheminform (2015) 7:60                                                                             Page 8 of 10




of the toolkits are in form of software or packages which      a model in a routing way. It can be applied to a broad
probably have a certain dependence on the operation            range of scientific fields such as QSAR/SAR, similarity
system and some third-part procedures to a large extent.       search, absorption, distribution, metabolism, elimina-
ChemDes overcomes these problems by accomplishing              tion and toxicity (ADMET) prediction, virtual screening,
these complicated tasks on the server side. (c) Chem-          and various interaction data analysis [47]. We expect that
Des integrates MOPAC software and incorporates three           ChemDes will better assist chemists, pharmacologists
useful tools (ChemCONV, ChemMOP and ChemFPS).                  and biologists in characterizing, analyzing, and compar-
ChemDes innovatively combines MOPAC software in                ing complex molecular objects.
a web-based platform to optimize chemical structures.             The current version of ChemDes has a number of
ChemCONV realizes the conversion between various               strengths that make them useful for a wide variety of
molecular formats conveniently. It allows users to import      applications in chemoinformatics and computational
7 types of formats and export 11 types for extensive           biology. The usefulness of the features covered by Chem-
applications, such as *.mop for MOPAC software, *.c3d1         Des has been extensively tested by a number of pub-
for Chem3D, *.sy2 for Sybyl. ChemMOP supplies geom-            lished studies of the development of statistical learning
etry and energy information by optimizing molecules            algorithms for analyzing various chemical and biological
using MOPAC. ChemMOP enables users to export 6                 problems. The similarity principle is prominent in medic-
types of formats containing 3-D coordinates and provides       inal chemistry, although it is well known as the similar-
charge and energy information for wide applications,           ity paradox, i.e., those very minor changes in chemical
such as molecular orbital descriptors for the analysis of      structure can result in total loss of activity. Based on dif-
electron transition in some chemical reactions. ChemFPS        ferent similarities, various molecular fingerprint systems
provides nine types of similarity measures for users to        were used for identifying novel drug targets. Campillos
compare chemical structures. (d) ChemDes possesses             et al. proposed a novel method to identify new targets
advantages of cross-platform and interoperability. Users       based on the similarity of side effects by Daylight-type
can access this platform via almost all the operation sys-     topological fingerprints. A method to predict protein
tem types (Microsoft windows, Linux, Mac OS, Android)          targets based on chemical similarity of their ligands was
and client types (PC clients, mobile clients); The cal-        proposed by Keiser et al. [18]. using Daylight-type topo-
culating results and input/output files from ChemDes           logical fingerprints and extended-connectivity finger-
can be directly used in other calculations or studies. Of      prints. A number of studies have been performed on the
course, such a web-based platform may also have its dis-       modeling of the interaction of GPCR with a diverse set
advantages. It’s probably much more difficult to calculate     of ligands using a proteochemometrics approach [48, 49],
molecular descriptors of a large numbers of chemicals at       which aims at finding an empirical relation that describes
one time, because a webserver must meet the require-           the interaction activities of the biopolymer-molecule
ments of a robust system and requests from multiple            pairs as accurately as possible, based on a unified descrip-
users. It has been shown, however, that these problems         tion of the physicochemical properties of the primary
can be overcome by cutting down on the number of               amino acid sequences of proteins, and the description of
chemicals submitted at once and optimizing some related        the physicochemical properties of the ligands that may
parameters like timeout at the back end.                       interact with the proteins. The results show that building
                                                               accurate, robust, and interpretable models for predicting
Conclusions                                                    the affinity data is totally possible, provided that suitable
Considering the amazing rate at which data are accu-           representations for proteins and ligands are used.
mulated in chemistry and biology fields, new tools that           The main advantages of our proposed webserver are
process and interpret large and complex data are increas-      summarized as follows: (1) ChemDes contains a selection
ingly important. The proposed webserver makes a step in        of molecular features to analyze, classify, and compare
this direction providing a way to fully integrate molecu-      complex molecular objects. They facilitate the exploita-
lar representation information into an easy-to-use web         tion of machine learning techniques to drive hypothesis
platform. ChemDes provides a convenient and online             from complex small molecule datasets, and interaction
way to calculate various molecular descriptors and fin-        datasets. The comparative wide coverage of descriptors
gerprints. It does not require the time-consuming pro-         ensures users to choose the suitable descriptor types
cess of deploying or programming. After representation,        relevant to the subject they are studying. (2) Chem-
different statistical learning tools can be applied for fur-   Des provides the detailed information about molecular
ther analysis and visualization of the data. Several stud-     descriptors and how to calculate them in the ‘Library’
ies from different applications show how ChemDes was           and ‘Help’ sections. This helps the researcher to under-
used to describe various molecular features and establish      stand the meaning of each descriptor and to interpret the
Dong et al. J Cheminform (2015) 7:60                                                                                                                 Page 9 of 10




model. (3) ChemDes integrates MOPAC software and                                        new application areas, and performance evaluation. J Chem Inf Model
                                                                                        50(2):205–216
incorporates three useful tools (ChemCONV, Chem-                                  3.    Roy K, Mitra I (2012) Electrotopological state atom (E-state) index in drug
MOP and ChemFPS). This helps the researchers to apply                                   design, QSAR, property prediction and toxicity assessment. Curr Comput
ChemDes to perform molecular structure optimization,                                    Aided Drug Des 8(2):135–158
                                                                                  4.    Berenger F, Voet A, Lee XY, Zhang KYJ (2014) A rotation-translation invari‑
molecular format conversion, and similarity calculation.                                ant molecular descriptor of partial charges and its use in ligand-based
  Owing to the modular structure of ChemDes, exten-                                     virtual screening. J Cheminformatics 6:23
sions or new functionalities can be implemented easily                            5.    Viswanadhan VN, Rajesh H, Balaji VN (2011) Atom type preferences,
                                                                                        structural diversity, and property profiles of known drugs, leads, and
without complex and time-consuming alterations of the                                   nondrugs: a comparative assessment. Acs Comb Sci 13(3):327–336
website backstage code. In future work, we plan to apply                          6.    Cao D, Zhou G, Liu S, Zhang L, Xu Q, He M, Liang Y (2013) Large-scale pre‑
the integrated features on various biological research                                  diction of human kinase-inhibitor interactions using protein sequences
                                                                                        and molecular topological structures. Anal Chim Acta 792:10–18
questions, and to extend the range of functions with                              7.    Khan MTH (2010) Predictions of the ADMET properties of candidate drug
new promising descriptors for the coming versions of                                    molecules utilizing different QSAR/QSPR modelling approaches. Curr
ChemDes.                                                                                Drug Metab 11(4):285–295
                                                                                  8.    Cheng F, Li W, Zhou Y, Shen J, Wu Z, Liu G, Lee PW, Tang Y (2012) admet‑
                                                                                        SAR: a comprehensive source and free tool for assessment of chemical
Availability and requirements                                                           ADMET properties. J Chem Inf Model 52(11):3099–3105
Project name: ChemDes. Project home page: http://                                 9.    Willett P (2006) Similarity-based virtual screening using 2D fingerprints.
                                                                                        Drug Discov Today 11(23–24):1046–1053
www.scbdd.com/chemdes. Operating system(s): Plat-                                 10.   Cereto-Massague A, Jose Ojeda M, Valls C, Mulero M, Garcia-Vallve S, Puja‑
form independent. Programming language: Python, Java,                                   das G (2015) Molecular fingerprint similarity search in virtual screening.
JavaScript, HTML, CSS. Other requirements: Modern                                       Methods 71:58–63
                                                                                  11.   Heikamp K, Bajorath J (2012) Fingerprint design and engineering strate‑
internet browser supporting HTML5 and JavaScript.                                       gies: rationalizing and improving similarity search performance. Future
The recommended browsers: Safari, Firefox, Chrome, IE                                   Med Chem 4(15SI):1945–1959
(Ver. >8). License: MIT. Any restrictions to use by non-                          12.   Cao D, Dong J, Wang N, Wen M, Deng B, Zeng W, Xu Q, Liang Y, Lu A,
                                                                                        Chen AF (2015) In silico toxicity prediction of chemicals from EPA toxicity
academics: None                                                                         database by kernel fusion-based support vector machines. Chemometr
                                                                                        Intell Lab 146:494–502
Authors’ contributions
                                                                                  13.   Cao D, Yang Y, Zhao J, Yan J, Liu S, Hu Q, Xu Q, Liang Y (2012) Computer-
JD and DSC designed and implemented the platform. JD, DSC, and HYM
                                                                                        aided prediction of toxicity with substructure pattern and random forest.
wrote and revised the manuscript. SH, BCD, YHY and NNW helped in preparing
                                                                                        J Chemometr 26(1):7–15
figures and tables, testing and validating the results. APL, WBZ and AFC helped
                                                                                  14.   Nantasenamat C, Isarankura-Na-Ayudhya C, Prachayasittikul V (2010)
in giving suggestions to improve the platform. All authors read and approved
                                                                                        Advances in computational methods to predict the biological activity of
the final manuscript.
                                                                                        compounds. Expert Opin Drug Dis 5(7):633–654
                                                                                  15.   Lv W, Xue Y (2010) Prediction of acetylcholinesterase inhibitors and
Author details
1                                                                                       characterization of correlative molecular descriptors by machine learning
  School of Pharmaceutical Sciences, Central South University, Chang‑
                                                                                        methods. Eur J Med Chem 45(3):1167–1172
sha 410013, Hunan, People’s Republic of China. 2 Department of Biostatistics,
                                                                                  16.   Kombo DC, Tallapragada K, Jain R, Chewning J, Mazurov AA, Speake JD,
School of Public Health, University of Texas Health Science Center at Houston,
                                                                                        Hauser TA, Toler S (2013) 3D molecular descriptors important for clinical
Houston, USA. 3 Xiangya Hospital, Central South University, Changsha 410008,
                                                                                        success. J Chem Inf Model 53(2):327–342
Hunan, People’s Republic of China. 4 College of Chemistry and Chemical
                                                                                  17.   Campillos M, Kuhn M, Gavin AC, Jensen LJ, Bork P (2008) Drug target
Engineering, Central South University, Changsha 410083, People’s Republic
                                                                                        identification using side-effect similarity. Science 321(5886):263–266
of China. 5 Institute of Advancing Translational Medicine in Bone & Joint
                                                                                  18.   Keiser MJ, Roth BL, Armbruster BN, Ernsberger P, Irwin JJ, Shoichet BK
Diseases, School of Chinese Medicine, Hong Kong Baptist University, Kowloon
                                                                                        (2007) Relating protein pharmacology by ligand chemistry. Nat Biotech‑
Tong, Hong Kong SAR, People’s Republic of China.
                                                                                        nol 25(2):197–206
                                                                                  19.   He Z, Zhang J, Shi X, Hu L, Kong X, Cai Y, Chou K (2010) Predicting drug-
Acknowledgements
                                                                                        target interaction networks based on functional groups and biological
This work is financially supported by grants from the Project of Innovation-
                                                                                        features. Plos One 5(3):e9603
driven Plan in Central South University, the National Natural Science Founda‑
                                                                                  20.   van Westen GJP, Wegner JK, IJzerman AP, van Vlijmen HWT, Bender A (2011)
tion of China (Grants No. 81402853), and the Postdoctoral Science Foundation
                                                                                        Proteochemometric modeling as a tool to design selective compounds
of Central South University, the Chinese Postdoctoral Science Foundation
                                                                                        and for extrapolating to novel targets. Medchemcomm 2(1):16–30
(2014T70794, 2014M562142). The studies meet with the approval of the
                                                                                  21.   Strombergsson H, Lapins M, Kleywegt GJ, Wikberg JLES (2010) Towards
university’s review board.
                                                                                        proteome-wide interaction models using the proteochemometrics
                                                                                        approach. Mol Inform 29(6–7):499–508
Competing interests
                                                                                  22.   Dakshanamurthy S, Issa NT, Assefnia S, Seshasayee A, Peters OJ, Mad‑
The authors declare that they have no conflict of interest.
                                                                                        havan S, Uren A, Brown ML, Byers SW (2012) Predicting new indications
                                                                                        for approved drugs using a proteochemometric method. J Med Chem
Received: 5 July 2015 Accepted: 26 November 2015
                                                                                        55(15):6832–6848
                                                                                  23.   Perot S, Sperandio O, Miteva MA, Camproux A, Villoutreix BO (2010) Drug‑
                                                                                        gable pockets and binding site centric chemical space: a paradigm shift
                                                                                        in drug discovery. Drug Discov Today 15(15–16):656–667
                                                                                  24.   Cao D, Xiao N, Xu Q, Chen AF (2015) Rcpi: R/Bioconductor package to
References                                                                              generate various descriptors of proteins, compounds and their interac‑
1. Todeschini R, Consonni V (2008) Handbook of molecular descriptors, vol               tions. Bioinformatics 31(2):279–281
    11. Wiley, New Jersey                                                         25.   Gonzalez-Diaz H, Vilar S, Santana L, Uriarte E (2007) Medicinal chemistry
2. Geppert H, Vogt M, Bajorath J (2010) Current trends in ligand-based                  and bioinformatics-current trends in drugs discovery with networks
    virtual screening: molecular representations, data mining methods,                  topological indices. Curr Top Med Chem 7(10):1015–1029
Dong et al. J Cheminform (2015) 7:60                                                                                                           Page 10 of 10




26. Dimitrov I, Naneva L, Doytchinova I, Bangov I (2014) AllergenFP:           41. Stewart JJP (2013) Optimization of parameters for semiempirical meth‑
    allergenicity prediction by descriptor fingerprints. Bioinformatics            ods VI: more modifications to the NDDO approximations and re-optimi‑
    30(6):846–851                                                                  zation of parameters. J Mol Model 19(1):1–32
27. DRAGON (http://www.talete.mi.it/products/dragon_description.htm).          42. Stewart JJP (2012) Mopac 2012. Colorado Springs, CO
    Accessed 1 Dec 2015                                                        43. O’Boyle NM, Banck M, James CA, Morley C, Vandermeersch T, Hutchison
28. BlueDesc (http://www.ra.cs.uni-tuebingen.de/software/bluedesc/                 GR (2011) Open babel: An open chemical toolbox. J Cheminformatics
    welcome_e.html). Accessed 1 Dec 2015                                           3:33
29. CDK Descriptor Calculator (http://www.rguha.net/code/java/cdkdesc.         44. Hinselmann G, Rosenbaum L, Jahn A, Fechner N, Zell A (2011) jCom‑
    html). Accessed 1 Dec 2015                                                     poundMapper: An open source Java library and command-line tool for
30. Yap CW (2011) PaDEL-descriptor: an open source software to calculate           chemical fingerprints. J Cheminformatics 3:3
    molecular descriptors and fingerprints. J Comput Chem 32(7):1466–1474      45. JSDraw (http://www.scilligence.com/web/jsdraw.aspx). Accessed 1 Dec
31. Mold2 (http://www.fda.gov/ScienceResearch/BioinformaticsTools/                 2015
    Mold2/default.htm). Accessed 1 Dec 2015                                    46. Venn Diagram (https://github.com/benfred/venn.js)
32. ChemAxon JChem (https://www.chemaxon.com/). Accessed 1 Dec 2015            47. Cao D, Liang Y, Yan J, Tan G, Xu Q, Liu S (2013) PyDPI: freely available
33. ADMEWORKS ModelBuilder (http://www.fqs.pl/                                     python package for chemoinformatics, bioinformatics, and chemog‑
    chemistry_materials_life_science/products/)                                    enomics studies. J Chem Inf Model 53(11):3086–3096
34. CDK [http://sourceforge.net/projects/cdk]                                  48. Cortes-Ciriano I, van Westen GJP, Lenselink EB, Murrell DS, Bender A, Mal‑
35. RDKit (http://sourceforge.net/projects/rdkit/)                                 liavin T (2014) Proteochemometric modeling in a Bayesian framework. J
36. Cao D, Xu Q, Hu Q, Liang Y (2013) ChemoPy: freely available python pack‑       Cheminformatics 6:35
    age for computational biology and chemoinformatics. Bioinformatics         49. Gao J, Huang Q, Wu D, Zhang Q, Zhang Y, Chen T, Liu Q, Zhu R, Cao Z, He
    29(8):1092–1094                                                                Y (2013) Study on human GPCR-inhibitor interactions by proteochemo‑
37. MOE (http://www.chemcomp.com/)                                                 metric modeling. Gene 518(1SI):124–131
38. SYBYL-X [http://www.certara.com/products/molmod/sybyl-x]
39. Discovery Studio (http://accelrys.com/products/discovery-studio/)
40. Mopac (http://openmopac.net/)




                                                                                Publish with ChemistryCentral and every
                                                                                scientist can read your work free of charge
                                                                                          Open access provides opportunities to our
                                                                                      colleagues in other parts of the globe, by allowing
                                                                                          anyone to view the content free of charge.
                                                                                                             W. Jeffery Hurst, The Hershey Company.
                                                                                  available free of charge to the entire scientific community
                                                                                  peer reviewed and published immediately upon acceptance
                                                                                  cited in PubMed and archived on PubMed Central
                                                                                  yours you keep the copyright
                                                                                Submit your manuscript here:
                                                                                http://www.chemistrycentral.com/manuscript/
