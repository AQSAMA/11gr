David et al. J Cheminform    (2020) 12:56
https://doi.org/10.1186/s13321-020-00460-5                                                            Journal of Cheminformatics


 REVIEW                                                                                                                                                   Open Access

Molecular representations in AI‑driven drug
discovery: a review and practical guide
Laurianne David1* , Amol Thakkar1,2 , Rocío Mercado1                                        and Ola Engkvist1



  Abstract
  The technological advances of the past century, marked by the computer revolution and the advent of high-through-
  put screening technologies in drug discovery, opened the path to the computational analysis and visualization of
  bioactive molecules. For this purpose, it became necessary to represent molecules in a syntax that would be readable
  by computers and understandable by scientists of various fields. A large number of chemical representations have
  been developed over the years, their numerosity being due to the fast development of computers and the complex-
  ity of producing a representation that encompasses all structural and chemical characteristics. We present here some
  of the most popular electronic molecular and macromolecular representations used in drug discovery, many of which
  are based on graph representations. Furthermore, we describe applications of these representations in AI-driven drug
  discovery. Our aim is to provide a brief guide on structural representations that are essential to the practice of AI in
  drug discovery. This review serves as a guide for researchers who have little experience with the handling of chemical
  representations and plan to work on applications at the interface of these fields.
  Keywords: Molecular representation, Cheminformatics, Drug discovery, Small molecules, Macromolecules, Linear
  notation, Molecular graphs, Reaction prediction, Artificial intelligence


Introduction                                                                              the empirical formula of alanine, ­   C3H7NO2, exempli-
The representation of molecules has been of interest to                                   fies the complexity of building a notation. Indeed, while
scientists since the nineteenth century [1, 2]. Tradition-                                information about the atoms is available, it is not possi-
ally, molecules are represented as structure diagrams                                     ble to know how the atoms are linked from the molecular
with bonds and atoms, and this is likely the representa-                                  formula which, moreover, does not encode information
tion most people think of when they think of molecules.                                   related to the molecular geometry. As such, the molecu-
However, other representations are required for the com-                                  lar formula above can be associated to alanine as well as
putational processing of chemical structures in chemin-                                   to sarcosine and lactamide. Variants of empirical formu-
formatics. Here, we define a chemical representation as                                   las emphasizing any functional groups also exist but are
any encoding of a chemical compound; linear representa-                                   loosely defined. In these group-centric representations,
tions are referred to as notations.                                                       elements are grouped in the formula as they would be in
  Over the years, scientists have developed many nota-                                    the molecule so as to highlight any functional groups pre-
tions depicting various properties of a compound. A                                       sent e.g. ­CH3CH(NH2)COOH to represent alanine.
classic notation is the empirical formula, a non-standard                                    The advent of computers led to the development of a
form of Hill notation. Seemingly simple at first glance,                                  wide variety of machine-readable chemical representa-
                                                                                          tions. Computers allowed for the rapid digital storage
                                                                                          and querying of compounds and their structures, swift
*Correspondence: laurianne.david1@gmail.com
1
  Hit Discovery, Discovery Sciences, BioPharmaceuticals R&D, Astrazeneca                  modifications of digital information, and greater physi-
Gothenburg, Sweden                                                                        cal storage efficiency. Algorithms were implemented
Full list of author information is available at the end of the article                    to visualize compounds as 2D depictions [3, 4] and the

                                        © The Author(s) 2020. This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing,
                                        adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and
                                        the source, provide a link to the Creative Commons licence, and indicate if changes were made. The images or other third party material
                                        in this article are included in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If material
                                        is not included in the article’s Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the
                                        permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit http://creat​iveco​
                                        mmons​.org/licen​ses/by/4.0/. The Creative Commons Public Domain Dedication waiver (http://creat​iveco​mmons​.org/publi​cdoma​in/
                                        zero/1.0/) applies to the data made available in this article, unless otherwise stated in a credit line to the data.
David et al. J Cheminform   (2020) 12:56                                                                                          Page 2 of 22




computational visualization of compounds in 3D space            could not consider other mappings. In typical graph rep-
was popularized with the development of specialized             resentations, the nodes are represented using circles or
programs [5–7].                                                 spheres, and the edges using lines. In the case of molecu-
  Many precursors to computer-readable notations were           lar graphs, the nodes are instead often represented using
introduced between 1947 and 1964 and were dedicated             letters indicating the atom type (as on the periodic table),
to small organic molecules [2, 8]. At the time, memory          or simply using points where the bonds meet (for carbon
efficiency was an important factor impacting the devel-         atoms).
opment of chemical notations. Popular representations             A molecular graph representation is formally a 2D
used nowadays, however, were largely developed in and           object that can be used to represent 3D information (e.g.
since the 70′s to represent small molecules [9–11], mac-        atomic coordinates, bond angles, chirality). However, any
romolecules [12–17] and chemical reactions [18–21].             spatial relationships between the nodes must be encoded
  In this review, we focus on chemical representations          as node and/or edge attributes, as nodes in a graph (the
in cheminformatics and drug discovery. We first intro-          mathematical object) do not formally have spatial posi-
duce the concept of a molecular graph, which is the             tions, only pairwise relationships. There are of course
most common machine-readable representation, and we             limitations to this representation, which are discussed in
give a brief overview of the main notations which paved         a later section. The 2D and 3D representations of graphs
the way for the current cheminformatics notations. We           can easily be visualized by many software packages,
then focus on the representations that are used nowa-           including ChemDraw [30], Mercury [31], Avogadro [32],
days in the field of applying artificial intelligence (AI) to   VESTA [33], PyMOL [34], and VMD [35] (the latter 5 are
cheminformatics and drug discovery. Finally, we provide         suitable for small- and macro-molecules, and either free
examples of AI-related applications using the chemical          or open-source).
representations discussed in this review. This review is
intended to provide an overview of basic cheminformat-          Mathematical definition of a graph
ics knowledge to practising cheminformaticians, students        A graph1 is formally defined as a tuple G = (V, E) of a set
in chemistry, cheminformatics, bioinformatics, and com-         of nodes V and a set of edges E, where each edge e ∊ E
puter science, and anyone interested to learn more about        connects pairs of nodes in V. In a molecular graph, V is
molecular representations in drug discovery. While the          intuitively the set of all atoms in a molecule, and E is the
coverage of representations introduced herein is not            set of all bonds linking the atoms, although this does not
intended to be exhaustive, we emphasise that the repre-         have to be the case. Molecular graphs are generally undi-
sentation used to solve a problem is always dependent           rected, meaning that the pairs in E are unordered. [36].
on the task. Thus, the coverage is limited to areas where         To map a graph from an abstract mathematical con-
there is active research in applying machine learning           cept to a concrete representation that can be handled
(ML) and AI to cheminformatics and drug discovery. For          on a computer, one needs to map the sets of nodes and
readers interested in further reading on these topics we        edges to linear data structures; a common way to do this
recommend references [22–29], in addition to the refer-         is using data structures such as matrices or arrays. Lin-
ences cited in each section.                                    ear data structures are necessary in order to specify the
                                                                connectivity of the nodes. To do so, an artificial node-
Graph representations for small molecules                       ordering must first be calculated for encoding a molecule
Introduction to the molecular graph representation              using arrays, even though V and E are formally sets and
In order to understand the chemical representations pre-        the order of elements in sets is irrelevant. The informa-
sented in this review, it is important that the reader first    tion to be mapped can include (1) how the atoms in the
has a solid understanding of molecular graphs, as most          molecule are connected, (2) the identity of the atoms, and
molecular representations discussed in this work are            (3) the identity of the bonds.
built on the molecular graph representation. However,             How the atoms are connected is commonly repre-
there is a distinction between the notations and file for-      sented in the form of an adjacency matrix A; given that
mats built using molecular graphs (e.g. SMILES strings,
Molfiles), and the abstract mathematical structure/data
structure of a graph itself. The latter is introduced here.     1
                                                                  Note that throughout this section, using the typical convention, bold itali-
  The idea behind the molecular graph representa-               cized symbols are used to represent matrices and vectors, where an uppercase
                                                                symbol specifically denotes a matrix (e.g. X) and a lowercase symbol specifi-
tion lies in mapping the atoms and bonds that make up           cally denotes a vector (e.g. xi). Furthermore, uppercase symbols that are ital-
a molecule into sets of nodes and edges. Intuitively, one       icized but not bolded are used to represent sets (e.g. V), whereas lowercase
could imagine treating the atoms in a molecule as nodes         symbols that are italicized but not bolded are used to represent either a) items
                                                                from a set (e.g. vi) or b) elements of a matrix (e.g. aij), depending on context.
and the bonds as edges, although there is no reason one
David et al. J Cheminform        (2020) 12:56                                                                                                  Page 3 of 22




    Fig. 1 Example graph representation for acetic acid. a Graph representation of acetic acid with nodes numbered from one to four. b Example
    adjacency matrix, A, for an acetic acid graph with the corresponding node ordering on the left. c Example node features matrix, X, which one-hot
    encodes a few selected properties. d Example edge features matrix, E, where each edge feature vector is a one-hot encoding of single, double, or
    triple bonds. “Implicit Hs” stands for the number of implicit hydrogens on a given node




    Fig. 2 Graph traversal algorithms. Three widespread graph traversal algorithms are illustrated above for an example branched graph. The numbers
    correspond to the order in which the nodes are explored, starting at node 1. a A depth-first search first explores each “branch” of a graph to the
    fullest extent, then goes back and explores branches at the last branched node, until all branches have been explored. b A breadth-first search first
    explores all nearest neighbours of a node, and then the nearest neighbours of the nearest neighbours, and so on, until the whole graph has been
    explored. c A random search explores nodes in the graph in an arbitrary order, regardless of how they are connected



aij is an element of A, aij = 1 means that there exists a                        as the edge feature vector eij for that edge. The length of eij
bond between nodes vi and vj in molecular graph G,                               corresponds to the number of edge features one has cho-
whereas aij = 0 means that there exists no bond between                          sen to encode (e.g. a one-hot encoding of possible bond
them (Fig. 1b). The adjacency matrix is also sometimes                           types {single, double, triple, aromatic}).
referred to as the connectivity matrix. Note that the adja-                        Although common in AI applications, we would like to
cency matrix does not necessarily specify what type of                           point out that it is not necessary to one-hot encode the
bond is connecting each pair of nodes.                                           various node and edge features. For example, the node
  The identity of the atoms can be represented in the                            features matrix shown in Fig. 1c could instead have only 3
form of a node features matrix X (Fig. 1c). Each row of                          columns using integers to represent the same three prop-
X corresponds to a node vi (i.e. an atom in the molecule)                        erties (atom type, formal charge, and number of implicit
in G; this row is also referred to as the node feature vec-                      Hs).
tor xi for that atom. The length of xi corresponds to the
number of atom features one has chosen to encode (e.g. a                         Graph traversal algorithms
one-hot2 encoding of atom type and formal charge).                               Although, formally, graphs are non-linear data structures
  The identity of the bonds can be represented in the                            made up of sets of nodes and edges, in practice, matrix
form of an edge features matrix E (Fig. 1d). Each row of E                       representations of graphs are node order dependent. The
corresponds to an edge eij = (vi, vj) in G, and is referred to                   node order used in a matrix representation is determined
                                                                                 by a graph traversal algorithm (Fig. 2). Depending on
                                                                                 the application, it can be desirable to consistently gen-
                                                                                 erate the exact same representation for the same mol-
2
 One-hot encoding is a widely used technique in AI to convert categorical        ecule. Reliably generating the same representation for a
data into numerical data using binary vectors, where a 1 indicates the pres-
ence of a quality and a 0 indicates the absence. See Fig. 1c; the rows of the
                                                                                 molecule is dependent on getting the same node order
node features matrix are examples of one-hot encodings.                          every time. To this end, one can use methods such as
David et al. J Cheminform   (2020) 12:56                                                                         Page 4 of 22




a depth-first or breadth-first search to generate graph        compounds such as metallocenes or metal carbonyl com-
matrix representations. The graph traversal algorithm          plexes are difficult to describe using molecular graphs
needs to include a consistent way to break ties when a         because their bonding scheme cannot be explained by
node branches off and must therefore consistently select       valence bond theory. In other words, it would be difficult
the same branch traversal order. In fact, the way in which     to describe the bonds using only pairwise relationships
different software packages break ties in traversing a         between atoms.
graph is often what sets them apart. However, if consist-         Solutions to the handling of multi-valent bonds have
ency is not important (and, indeed, for some deep learn-       been introduced via the use of hypergraphs; in a hyper-
ing applications, one might want noisier data), a random       graph, edges are sets of at least two atoms (hyperedges)
search can be used.                                            instead of tuples of atoms [37]. However, the use of
                                                               hypergraphs is not further discussed here as they are not
There are many ways to represent a graph                       currently widespread in the field.
The matrix representations discussed above are not the            For molecules where the arrangement of atoms is con-
only way to represent graphs, as there are multiple ways       stantly changing in 3D space, the graph representation
to represent the same information. For example, as has         might not be meaningful, especially if pairwise bonds
been already mentioned, depending on what graph tra-           are breaking and forming or if the structure is frequently
versal algorithm is used, the order of the rows in the adja-   rearranging. That is, for applications where one is limited
cency matrix (or atom/bond block) will be different.           to using a single static representation for a molecule that
   Furthermore, when working with molecular graphs, there      is in fact rearranging on the timescale of the problem (e.g.
is not one correct way to represent any molecule, and the      tautomers), then a single molecular graph representation
representation chosen must be appropriate for the task.        would not be appropriate and could even be detrimental
                                                               to solving the problem.
Advantages of molecular graph representations
Graphs are formally 2D data structures with no spatial         Challenges of working directly with the graph representation
relationships between elements; nonetheless, 3D infor-         Another difficulty of working directly with graph repre-
mation (and information that is the “result” of a 3D struc-    sentations is that they are not compact (both memory-
ture e.g. stereochemistry) can be encoded into a graph         wise and literally). To represent a molecular graph one
representation. One natural place to put this data is in the   would need, for example: an image, a tuple of matrices,
node features matrix, X, for node information (such as if      lists, or tables; all these representations are generally
a chiral node is R or S), or in the edge features matrix, E,   more difficult to search through than a more compact
for edge information (such as the length of a bond).           linear representation (compare this to a string encoding
  The fact that one can naturally encode 3D information in     a structure ID). They also become more and more cum-
a graph representation gives graphs many advantages over       bersome the bigger the graphs get, and their memory
various linear notations, although some linear notations       requirement would increase with the square of the num-
(such as SYBYL Line Notation) can also encode atomic           ber of nodes, at least.
3D information. Additionally, the fact that all molecular         This is not a problem with linear notations, which build
subgraphs (i.e. subsets of G) are interpretable can confer a   upon the graph framework to create more compact and
particular advantage to graph notations over certain string    memory-efficient representations for molecules [38].
notations, where, for example, substrings of a SMILES string   Linear notations have the advantage that they can be,
(which we describe in the next section), do not necessarily    for example, entries in a table, as well as easily search-
correspond to a valid graph. In other words, all subgraphs     able (for identity search, not substructure search), when a
are interpretable whereas all substrings are not. Nonethe-     matrix representation is not convenient.
less, there are also disadvantages to working directly with
the molecular graph representation for many applications.      Connection tables and the MDL file formats
                                                               Below we discuss two formats closely related to the
Limitations of molecular graph representations                 molecular graph representation: connection tables and
Breakdown of graph model                                       the MDL (now BIOVIA) file format.
There are many types of molecules which cannot be
described by the graph model. This is any structure con-       Connection tables
taining any form of delocalized bonds, such as coordi-         Whilst graphs underlie the representation of mole-
nation compounds, as well as any molecule containing           cules, the matrices by which they are described are not
any of the following: polycentric bonds, ionic bonds,          a compact representation, and scale as the square of the
or metal–metal bonds. For example, organometallic              number of atoms. The connection table (Ctab) [39] is
David et al. J Cheminform   (2020) 12:56                                                                        Page 5 of 22




composed of six parts: (1) Counts line, (2) Atom block,         structural information and additional property data for
(3) Bond block, (4) Atom list block, (5) Stext block, and (6)   any number of molecules.
Properties block. Readers are referred to the referenced          Similarly, the RXNfile contains the description of sin-
material for a detailed description of each component.          gle reactions and the RDfile enables storage of reactions
The counts line is always the first line, and as such gives     or molecules as well as their associated data. RGfiles on
an overview of the structure by specifying the number of        the other hand have been designed for handling queries
atoms, bonds, and atom lists, as well as the presence or        and the XDfile is an XML based format for the transfer
absence of chirality. The version (V2000 or V3000) is also      of structures or reactions along with their associated
specified on this line. The atom block describes the iden-      metadata. Further details about each of the files and their
tities of the atoms as a list with arbitrary index values,      structure can be found in the MDL documentation and
as well as the atomic symbols, mass differences, charge,        various textbooks introducing the field of cheminformat-
stereochemistry, and associated hydrogens. Note that it         ics [40].
is often practical to treat any hydrogens in a molecule as
implicit—that is, not storing hydrogens as atom objects         Linear notations for small molecules
and instead implicitly defining the hydrogen count using        Matrix representations require a large amount of disk
a valence model. Treating hydrogens as properties of the        space and are not well adapted for basic cheminformatic
heavy atoms rather than as explicit nodes significantly         analysis (i.e. generation of list of compounds, online
reduces the size of the atom and bond block, making the         query of compounds). As a result, molecules nowadays
format more compact. These can be recalculated based            are often represented as strings of characters encoding
on valence rules if required; in such cases, valency infor-     the Ctab and that can be interpreted by systematic sets
mation must be given explicitly in the atom block. The          of rules. For example, using implicit hydrogen, repre-
bond block describes the connectivity of the atoms as well      senting d-alanine using a Molfile takes 612 bytes, while
as the identity of the bonds connecting them. The atoms         using linear notations such as SMILES or InChI, which
may be fully or partially connected by bonds, thereby           are described in this section, takes 15 and 59 bytes,
supporting the description of fragments and uncon-              respectively. As mentioned above, linear notations have
nected atoms. The bond block is composed of the atom            the advantage of being compact and easy to manipulate
indices and bond types; the bond order is also provided         (e.g. to use as command-line option or copy in an Excel
as an additional column. There is no requirement for            spreadsheet). The main linear notations introduced in
the bond block of the connection table to be ordered in         this section are exemplified in Table 1.
a particular way. The two blocks are combined to form
the core of the Ctab. Similarly to a matrix representation,     The IUPAC quest for a universal notation
the Ctab is extensible, meaning that lists describing sup-      Over time, the way scientists name molecules has varied
ported properties may be added to the properties block.         following the capabilities and needs of the scientific com-
Notably, any entries associated with charges, radicals, or      munity. In the ages of alchemy, compounds and elements
isotopes supersede those in the atom block, if present. As      were named based on their properties; for example, aqua
a result of backwards compatibility to previous versions        fortis and sweet oil of vitriol referred to nitric acid and
and the prevalence programs utilising them, connection          diethyl ether, respectively. In the nineteenth century, the
tables have become one of the standard formats for han-         need for a systematic nomenclature of organic chemis-
dling chemical structural information and underlie the          try grew stronger, and a terminology was developed by
widely used Molfile formats. It should be noted that con-       the International Union of Pure and Applied Chemistry
nection tables are in themselves not a file format but are      (IUPAC) [41]. This terminology is described at length
the core building block around which CT files are built.        in the IUPAC Color Books [42] and is universally used
                                                                in the literature, patents, and government legislation.
The Molfile format                                              Nonetheless, this nomenclature is not ideal for chemin-
The Molfile format family developed by MDL are collec-          formatics applications and, in 1949, the IUPAC requested
tively known as CTfiles (chemical table files) as they use      an international standard for electronic chemical nota-
connection tables to describe molecular structures. In          tions requiring 11 desirable properties or “desiderata”
addition, CTfiles are highly extensible and as such have        [28]: simplicity of use, ease of printing and typewriting,
formed a series of file formats that have been widely used      conciseness, recognizability, ability to generate a unique
for chemical information transfer. The series is shown in       chemical nomenclature, compatibility with the accepted
Fig. 3, which shows how the connection table is wrapped         practices of inorganic chemical nomenclature, unique-
within the Molfile format, which can be subsequently            ness, generation of an unambiguous and useful enumera-
wrapped into a structure/data (SD) file, containing both        tion pattern, ease of manipulation by machine methods,
David et al. J Cheminform       (2020) 12:56                                                                                                     Page 6 of 22




  Fig. 3 The MDL family of file formats are collectively known as CTfiles (chemical table files) as they are built upon connection tables (Ctab), shown
  at the top of the figure. The connection table is split into an atom and bond block, describing the atoms and their corresponding connectivity.
  The Ctab is built upon to form the Molfile for the description of single molecules, RGfile for handling queries, SDfile for structure and associated
  data, RXNfile for the description of single reactions, RDfile for either a series of molecules/reactions and their associated data, and the XDfile for the
  transfer of structure or reaction data based on the XML format



exhibition of associations, and ability to deal with partial                     only the original compound). This formalism is used to
indeterminates.                                                                  describe notations in this section.
  According to the IUPAC formalism set in 1964 [28],                               Although seven notations3 were proposed to IUPAC as
notations can be classified as being unique (i.e. one nota-                      potential standards, only two retained the interest of the
tion for a given compound), non-unique (i.e. more than                           committee: the Dyson cyphering [43] and the Wiswesser
one notation for a given compound), ambiguous (i.e.                              Line Notation (WLN) [44]. Descriptions and related ref-
the notation will regenerate more than one compound),                            erences for the remaining five notations can be found in
or/and unambiguous (i.e. the notation will regenerate                            two notable publications [2, 45] which detail many chem-
                                                                                 ical notations introduced until 1984, and in a report by


                                                                                 3
                                                                                  List of scientists who proposed seven notation to IUPAC: M. Gordon, C. E.
                                                                                 Kendall and W. H. T. Davson, W. Gruber, J. A. Silk, E. S. Cockburn, G. M.
                                                                                 Dyson, G. K. Zipf and W. J. Wiswesser.
David et al. J Cheminform           (2020) 12:56                                                                                             Page 7 of 22




Table 1 Examples of chemical representations of alanine
Notation system                                                    Handles stereochemistry?                        Representation

2D depiction                                                       Yes




Generic name                                                       Yes                                             d-Alanine

IUPAC name                                                         Yes                                             (2R)-2-aminopropanoic acid (English)
                                                                                                                   acide (2R)-2-aminopropanoïque (French)
                                                                                                                   (2R)-2-aминoпpoпaнoвaя (Russian)
WLNa                                                               No                                              QVYZ [46]
SMILES                                                             No                                              CC(C(=O)O)N
                                                                   Yes                                             C[C@H](C(=O)O)N
InChI                                                              No                                              InChI = 1S/C3H7NO2/c1-2(4)3(5)6/
                                                                   Yes                                               h2H,4H2,1H3,(H,5,6)
                                                                                                                   InChI = 1S/C3H7NO2/c1-2(4)3(5)6/
                                                                                                                     h2H,4H2,1H3,(H,5,6)/t2-/m1/s1
InChI Key                                                          Yes                                             QNAYBMKLOCPYGJ-UWTATZPHSA-N
HELM                                                               Yes                                             PEPTIDE1{[dA]}$$$$
Three-letter symbol                                                Yes                                             D-Ala
Protein Line Notation (PLN)                                        Yes                                             H-{d}A-OH
Colour coding on the alanine 2D depiction matches the one of SMILES representations
a
    Q = OH, V = carbonyl, Y = branching, Z = NH2, < digits > = unbranched alkyl chain(s)



Alan Gelberg [8]. After many revisions, Dyson’s notation,                                  [9] and has been the most popular line notation ever
originally developed in 1947, was adopted in 1961 as an                                    since. SMILES notation system was then incorporated
international notation by IUPAC. The Dyson cypher-                                         into the Daylight Chemical Information Systems [48]
ing was not very popular among the scientific commu-                                       toolkit; the company is still currently maintaining it.
nity as it could not be handled on standard typewriters                                    The SMILES representation, non-unique and unam-
or ordinary punched-card machines and contained many                                       biguous, is obtained by assigning a number to each
arbitrary rules. The most used notation by the commu-                                      atom in the molecule and then traversing the molecular
nity was WLN, which was created in 1949 and did not                                        graph using that order; in the case of RDKit [49], the
present the drawbacks of the Dyson cyphering. For a                                        graph traversal algorithm used is depth-first search.
detailed comparison between WLN and Dyson cypher-                                            There can be multiple atom numberings for a given
ing, we refer the readers to the Survey of Chemical Nota-                                  molecule, leading to different SMILES. SMILES can
tions [28]. We do not provide further details on WLN                                       thus be enumerated for data augmentation [50]. The
and IUPAC-Dyson as the notations have fallen into desu-                                    ensemble of SMILES representing one molecule can be
etude; however, we feel that the competition between                                       referred to as enumerated or randomized SMILES and
both notations illustrate the technological and technical                                  are obtained by, for each molecule, randomly select-
aspects that were under consideration for the selection of                                 ing an initial node for graph traversal while keeping
a universal notation.                                                                      the same graph traversal algorithm, thus leading to dif-
                                                                                           ferent atom orderings [51]. For clarity, we emphasize
The advent of contemporary notations                                                       that randomized SMILES do not use a random search
Simplified Molecular Input Line Entry System                                               to generate representations, they rely on a depth-first
WLN requires an extensive knowledge and under-                                             search. To avoid conflicting SMILES representations
standing of the notation’s rule. A more intuitive nota-                                    for the same molecule, a unique SMILES can be des-
tion, the Simplified Molecular Input Line Entry System                                     ignated, and several canonicalization methods exist
(SMILES), was developed in 1988 by Weininger et al.                                        to this end [38, 52, 53]. A schematic illustrating the
David et al. J Cheminform      (2020) 12:56                                                                                                  Page 8 of 22




  Fig. 4 Canonical (a) and randomized (b) SMILES representations of aspirin. Randomized SMILES correspond to the various representations of
  a molecule obtained by randomly selecting the starting node in the graph traversal algorithm, thus changing the order of the nodes traversed
  in the molecular graph (still using depth-first search). Numbers represent the order of graph traversal, where 1 is the initial node (user defined).
  Considering a as being the canonical representation of aspirin, b shows a different ordering of the atoms of the molecule. The final SMILES is one
  possible SMILES among all the randomized SMILES which can be generated. Green arrows indicate how the molecular graph is traversed. Both
  SMILES strings shown represent the same molecule but, as the atom numberings are different, the generated SMILES strings are, too. The original
  figure can be found in [47]



difference between two SMILES variants is shown in                             grouped together using a list of fragment indexes; this aids
Fig. 4.                                                                        in the grouping of ions and salts. Additional specifications
   Initially, SMILES did not encode for stereochemistry. A                     of ligand order and coordinate bonds aid in the descrip-
specification, referred to as isomeric SMILES, was intro-                      tion of organometallic compounds and are supported by
duced later on and is now the default SMILES in many                           CXSMILES. The atom-to-atom coordinate bonds are rep-
software. SMILES can thus encode isomeric specifica-                           resented by single bonds in the SMILES but corrected by
tions, configurations around double bonds (Z or E), and                        the additional information CXSMILES provides in the
configurations around tetrahedral centres as well as many                      extension.
other types of chiral centres which are rarely supported                          The OpenSMILES [56] specification was developed in
(e.g. allene-like, octahedral). Nonetheless, a problematic                     2007 to provide a SMILES standard form and to clarify
set of structures to describe using SMILES notation is                         some interpretations of corner cases present in the Day-
those which cannot be easily described using molecular                         light’s SMILES system. A major issue with Daylight’s
graphs (see “Limitations of molecular graph representa-                        SMILES is that its canonicalization algorithm is propri-
tions” section), such as organometallic compounds and                          etary, and as such implementations vary between com-
ionic salts.                                                                   panies and research teams. A novel open source method
   Generally, if the total sum of bond orders is not equal                     to generate canonical SMILES was developed in 2012
to one of the standard valences for a given atom in a mol-                     [38]. Such SMILES are generated using the canonical
ecule, this is addressed in the corresponding SMILES nota-                     label provided by the InChI representation [10], which
tion using square brackets. When the molecules involved                        is described later in this section. Using such “univer-
in bonding are also aromatic, lowercase tokens may be                          sal” SMILES seeks to facilitate the comparison between
used, though this becomes problematic with some chem-                          chemical models used by different toolkits.
informatics software which do not allow “extra” bonds
for aromatic atoms [54]. ChemAxon Extended SMILES                              SMILES Arbitrary Target Specification (SMARTS)
(CXSMILES) can overcome some of these issues by stor-                          There exists an extension of SMILES developed for sub-
ing special features [55]. These are stored after the SMILES                   structure searching, named SMILES Arbitrary Target
string separated by a space or tab and can be ignored when                     Specification (SMARTS) [57]. In SMILES there exist
parsing SMILES if necessary. In addition, several fields can                   two types of symbols to signify atoms and bonds which
be stored for any given SMILES string. One such feature is                     describe the underlying connectivity of a given molecular
fragment grouping, which specifies which components are                        graph. However, in SMARTS, the available symbols allow
David et al. J Cheminform      (2020) 12:56                                                                                                Page 9 of 22




  Fig. 5 InChI notation of aspirin. Red letters are the standard beginning of the notation. The following 1 corresponds to the InChI version number,
  and S states that the notation is a standard InChI. Slashes (blue) are delimiters



for a more general specification of the molecular graph.                      be decodable back to the molecular graphs from which
This can be likened to the use of regular expressions in                      they originate, and SMILES have the advantage of being
computer science. Classical SMARTS can describe an                            more human-readable. For a detailed overview of the
ensemble of molecules that differ at one atom or bond                         applications of InChIs and the underlying algorithm,
position. It is also possible to include logical operators                    readers are referred to the works of Heller [10] and Warr
such as “OR” and “NOT”. Contrary to SMILES, SMARTS                            [60].
can specify different isotopes or bonds types (aromatic
or aliphatic). Detailed information about an atom envi-                       Using chemical descriptors to represent molecules
ronment can be given using Recursive SMARTS (e.g.                             The representations presented above are atom-based,
ortho, meta, or para substitution patterns in arenes). All                    meaning it is possible to rebuild the molecule based on
SMILES can be valid SMARTS, however the reverse is                            the representation. There exist, however, other types of
not true, and decoding a SMILES as a SMARTS will gen-                         notations which, rather than encoding the exact struc-
erally not yield the same decoded pattern.                                    ture of a compound, instead encode the physicochemical,
                                                                              structural, topological, and/or electronic properties of a
International chemistry identifier                                            compound. These are referred to as molecular descriptors
The best example of open-source canonical notation is                         [11] among which two main classes are structural keys
the InChI (International Chemistry Identifier) represen-                      and the hashed fingerprints. Descriptors are unique and
tation [10], which was introduced in 2006 by NIST, under                      ambiguous notations widely used in cheminformatics,
the auspices of the IUPAC, as a standard and freely avail-                    and their complete descriptions would require a review
able formula representation. InChI are composed of mul-                       of their own. A non-exhaustive list can be found in asso-
tiple layers, such as the Main, Charge, Stereochemical,                       ciation with the Dragon software [61], which can calcu-
and Isotopic layers, to name a few, which are themselves                      late 4885 descriptors.
constituted of sublayers. For example, the Main layer is
composed of the Chemical formula, Atom connections,                           Structural keys
and Hydrogen atoms sublayers (Fig. 5).                                        Structural keys are bit strings, encoding for the absence
   A hashed version of the InChI, the InChIKey, is used                       (using a 0) and the presence (using a 1) of a specific
for open-web searching and library searching [58]. The                        chemical group. To provide a general understanding of
first block of an InChIKey represents the molecular                           the structural keys concept, we present here a few widely
skeleton, and the second block encodes for isomerism.                         used keys.
InChIKeys are designed to be unique representations of                          MACCS Keys The first set of keys is referred to as
their corresponding parent InChI representations. How-                        MACCS (Molecular ACCess System) keys or MDL keyset
ever, an InChIKey can sometimes map to more than one                          [62, 63] and is frequently used for similarity searching. In
InChI, the situation being referred to as an InChIKey col-                    MACCS keys, each bit indicates the presence or absence
lision [59]. Unlike SMILES, InChIs are not guaranteed to                      of a particular structural fragment. Many variants of the
David et al. J Cheminform   (2020) 12:56                                                                     Page 10 of 22




MACCS keys exist [64], with the most commonly used           reactions recorded from 1840 to the present day accord-
being 166 and 960-bits long. thus encoding for the pres-     ing to the Chemical Abstracts Service (CAS) [67].
ence or absence of 166 and 960 structural fragments. It        In recent years, there has been a resurgence of interest
should be noted that there are many software implemen-       in the development of models for the prediction of out-
tations of the 166-bit MACCS keys, thus one should be        comes of chemical reactions, synthetic routes, and analy-
cautious as one substructure will not be assigned to the     sis of reaction networks, to name a few application areas.
same bit from one software to the other.                     For a more comprehensive coverage of the representa-
   CATS For application in scaffold hopping, a topological   tions of chemical reactions in databases and computer-
pharmacophore descriptor, Chemically Advanced Tem-           aided synthesis design, we refer the reader to a review by
plate Search (CATS) [65], was developed. It can encode       Warr and the bibliography therein [68]. In addition, for
for six potential pharmacophore points: H-bond donor/        a more comprehensive coverage of applications within
acceptor, positively/negatively charged, aromaticity, and    autonomous discovery, we refer the reader to an exten-
lipophilicity.                                               sive review by Jensen et al. [69].
                                                               Many of the representations described in the previ-
Hashed fingerprints                                          ous sections natively allow for, can be extended, or have
Chemical fingerprints are vectors which contain indexed      analogous representations for describing chemical reac-
(ordered) elements encoding for physicochemical or           tions. As the description of reactions is that of a set of
structural properties. Hashed fingerprints differ from       molecules, limitations in each of the previously described
other descriptors by the fact that each feature is gener-    representations are inherited in the description of chemi-
ated from the molecule itself, while in keys, patterns are   cal reactions. A reaction is often represented graphically
pre-defined. Their lengths can be set prior to their gen-    with the reactants written to the left of a reaction arrow,
eration and a hash function assigns molecular patterns to    and a set of resulting products written to the right of this
(non-unique) bits, hence the name. Topological or path-      arrow. The conditions under which the transformation
based fingerprints are represented by Daylight finger-       occurs are written above or below the arrow, including
prints, which usually consist of 512, 1024, or 2048 bits.    information such as reagents, catalysts, solvents, temper-
The Daylight fingerprint encodes for every connectivity      ature, and so forth. The graphical illustrations of reaction
pathway within a molecule up to a given length. Circular     schemes often found in publications are, however, not
fingerprints are representations of chemical structures      easily machine-readable. Therefore, there exist a series of
by atom neighbourhoods and have been widely applied          reaction data exchange formats that enable reactions to
in Quantitative Structure–Activity Relationship (QSAR)       be represented in a machine-readable format. There is no
analysis. A widely used class of circular fingerprints is    inherent requirement for one format or another, as this is
ECFP (Extended Connectivity Fingerprints) [66], based        dependent on the application, toolkit, or software pack-
on the Morgan algorithm. In ECFPs, heavy (i.e. non-          age used. Commonly used formats include the RXN and
hydrogen) atoms are encoded into multiple circular lay-      RD files described in an earlier section.
ers up to a given diameter.
  Whether fingerprints can be called a chemical notation     Reaction SMILES and SMIRKS
per say is debatable and comes down to a matter of opin-     The SMILES format used for describing molecules has
ion between experts. Regardless, chemical fingerprints       been extended to so-called Reaction SMILES by Day-
are widely used in cheminformatics and drug discovery        light Chemical Information Systems. Each molecule in
as they provide a quick and direct mapping from a graph      the reactants, agents, and products is represented by a
to a vector representation that can be used as input to      SMILES string, and disconnected structures are sepa-
numerical models, such as QSAR models. It should be          rated by a period; this includes the individual molecules,
noted that fingerprints are flexible representations and     ions and ligands, which are listed in an arbitrary manner.
can also encode physicochemical properties as inte-          Reactants, agents, and products are separated by either
gers (e.g. the hydrogen count) and floats (e.g. molecular    the ‘>’ or ‘≫’ symbol (the latter used when agents are not
weight).                                                     given). Atom-mappings (i.e. mappings of atoms in the
                                                             reactants to their equivalent atoms in the products) can
Representations for chemical reactions                       be stored in Reaction SMILES as a non-negative integer
Harnessing reaction data for drug discovery                  following the character ‘:’ within an atom expression.
Chemical reactions represent the interconversion of one      Atom mappings do not apply to agents. Furthermore, the
set of molecules into another related set, under a set of    storage of additional textual information such as the reac-
specified conditions. A vast body of reaction data has       tion centre (i.e. the atom and bonds that change during a
been amassed to date, with approximately 127 million         transformation) or reaction conditions is not supported.
David et al. J Cheminform      (2020) 12:56                                                                                                 Page 11 of 22




  Fig. 6 A selection of representations for a simple esterification reaction. The atom mapped reaction is shown in the top left as a structural diagram.
  The atom maps are consistent between reactant and product as shown. The atom maps in the SMIRKS do not correspond to the atom maps in the
  full reaction. Rather, they are used to keep track of the atoms within the SMIRKS. The condensed reaction graph and corresponding signature was
  generated using CGRtools [73]




Nonetheless, formats such as the RXN and RD file for-                          that SMIRKS patterns can be applied. The two sides of
mats, especially the latter, can store this additional meta-                   the transformation, the reactant(s) and product(s), must
data, as can other file formats or databases.                                  contain the same number of mapped atoms, and they
  SMIRKS belong to the same family as SMILES and                               must correspond on either side of the reaction. Addi-
SMARTS. Where SMARTS describe molecular patterns                               tionally, any explicit hydrogens must appear explicitly on
or substructures generically, SMIRKS patterns can be                           either side of the reaction and have corresponding atom
used to define generic reaction transformations. They                          mapping numbers. SMIRKS are converted into a reaction
can be used to describe the reaction centre, to enumer-                        graph for their subsequent use. The reaction SMILES and
ate virtual libraries, and to form the knowledge base for                      corresponding SMIRKS are shown in Fig. 6.
reaction and retrosynthetic prediction systems. If one
considers that a reaction is a set of atoms and bonds that                     RInChI
change during a reaction and the reactant or substrate                         An extension of the InChI, RInChI [18, 70], was devel-
upon which that change occurs, then SMIRKS must                                oped between 2008 and 2018 and introduced a unique,
encode the same set of atoms and bonds that change dur-                        order invariant identifier for reactions. It was developed
ing the reaction, and the site at which that change occurs                     in response to the growing size of reaction data to aid
in the substrate as specified by a SMARTS pattern.                             reproducibility, to consider more information than just
The SMARTS pattern is used to specify both the site at                         the participating molecules, and to provide enough infor-
which the atom and bond changes occur, and to capture                          mation such that practically identical reactions would be
any indirect effects that may influence the reaction. The                      represented the same way. RInChI grammar, however, is
atomic expressions must be defined such that (a) for any                       relatively more complicated than that of Reaction SMILES.
part of a molecule that is to be considered in a generic                         RInChIs use InChIs to describe each molecule. Where
transformation for which the bonding does not change,                          InChIs cannot be generated for a molecule, the RInChI
SMARTS are to be used, and (b) in cases where bonds                            tracks the number of “structureless” entities that are pre-
change, SMILES are to be used. In this sense, SMIRKS is                        sent in each of the reactants, agents, and products. In
a hybrid approach between SMILES and SMARTS. There                             addition to specifying each molecule and reaction role,
are some rules that must be followed in order to ensure                        the RInChI must include information about equilibrium,
David et al. J Cheminform   (2020) 12:56                                                                       Page 12 of 22




unbalanced, or multi-step reactions. The RInChI employs       is the number of atoms in a molecule, and the diagonal
a layering system, whereby each layer can describe a dif-     entries specify the number of free valence electrons. The
ferent aspect of the chemical reaction. Solvents and          off-diagonals specify the bond orders between atoms as
catalysts may be accounted for in a similar manner as in      found in the bond matrix. The reaction is represented
Reaction SMILES; however, RInChIs additionally allow          by an “R-matrix” which corresponds to bond changes or
for the direction of the reaction to be described. This is    changes of non-bonded valence electrons. Positive val-
particularly useful, as different labs may conduct the        ues indicate bond formation, whereas negative values
same reaction under slightly different conditions, poten-     indicate bond breakage. Adding the “R-matrix” to the
tially reaching different conclusions about the direction     BE-matrix of a reactant gives the BE-matrix of a prod-
of the reaction. The RInChI generated in this case would      uct. The “R-matrix” is therefore an alternate method for
be the same, except for the direction flag. This aids in      representation of the reaction centre [20]. The BE-matrix
the identification of reactions that are in practical terms   illustrates the concept of adding additional information
identical.                                                    into the matrix representation.
   A proposed further extension to RInChI, ProcAuxInfo,
enables the storage of metadata relating to yields, tem-      Hierarchical organization of reactions through attribute
perature, concentration, and other reaction conditions        and education (HORACE)
[71]. RInChI offers an alternative to Reaction SMILES         HORACE [21] employs a machine learning algorithm for
that enables the identification of duplicate reactions,       the classification of chemical reactions and is mentioned
as the order in which molecules are listed in Reaction        here because of the hierarchical description of chemical
SMILES is arbitrary. Hashing the RInChI to yield the          reactions that it uses. It was developed to describe spe-
RInChI key provides a powerful tool for efficiently index-    cific reaction instances as well as abstractions of reaction
ing and searching reaction data [18, 71]. However, there      types. Three levels of abstraction are employed. The low-
is no SMARTS or SMIRKS equivalent for RInChI, lim-            est level describes the partial order of atom types, which
iting its use in substructure searching and in encoding       gives an explicit hierarchy at the atom level by specify-
generic chemical transformations. The RInChI and cor-         ing the degree of similarity between atoms. Following the
responding keys are shown in Fig. 6.                          atom level description is the structural level description.
                                                              This uses a list of functional groups as structural fea-
Condensed graph of reaction (CGR)                             tures by which to characterize individual molecules. The
Varnek and co-workers have developed the CGR                  structural characterization is then used to specify which
approach [19], whereby molecular structures are encoded       molecules correspond to atoms in the reaction centre.
in a matrix containing the occurrence of fragments of a       The highest level of abstraction specifies physiochemi-
given type. The CGR is a superposition of the reactant        cal properties, which describe the function of the cor-
and product molecules, and additionally defines what          responding structure. The hierarchy therefore enables a
atoms and bonds have changed as well as their proper-         richer description of a chemical reaction than a purely
ties. This builds on the description of organic reactions     structural one (as with SMILES).
using imaginary transition states as described by Fujita
[72]. In analogy to SMIRKS, the CGR can be used to            InfoChem CLASSIFY
describe a reaction transformation. An example CGR is         The approaches used by Saller and co-workers to repre-
shown in Fig. 6.                                              sent reactions underlies [75] and has inspired many of
  With the renewed interest in chemical reactions within      the approaches used for rule-based synthesis planning
cheminformatics in recent years, Varnek and co-workers        [76, 77]. The first step is to identify and extract the reac-
have developed an open source toolkit enabling the wider      tion centre, defined as a set of atoms that have changed
use of CGR [73].                                              their number of implicit hydrogens, valency, number of
                                                              π-electrons, atomic charges, or if at least one connecting
Bond electron matrices (BE‑matrix)                            bond belongs to the reaction centre. Bonds are defined as
To exemplify the representation of reactions as matrices,     belonging to the reaction centre if they are made or bro-
the bond-electron matrix developed by Dugundji and Ugi        ken. In order to identify such changing atoms and bonds,
was previously employed for reaction classification and       a mapping is used to identify equivalent atoms in the
has also been used as an inspiration for the representation   reactants and products.
used in programs such as the Elaboration of Reactions           Regardless of the representation used, a key problem in
for Organic Synthesis (EROS) [74], and the Workbench          the representation of chemical reactions is the identifica-
for the Organisation of Data for Chemical Applications        tion of the reaction centre. One approach to reaction cen-
(WODCA). The BE-matrix is an N by N matrix, where N           tre detection and atom mapping is finding the maximum
David et al. J Cheminform     (2020) 12:56                                                                                               Page 13 of 22




  Fig. 7 Atomic environments included in the description of the reaction centre. The reaction centre is used in calculations of atom hash codes for
  varying degrees of specificity




common substructure (MCS) between reactant and                                Reaction fingerprints
product molecules. The determination of the MCS is an                         Reaction fingerprints are vector representations of reac-
NP-complete problem, meaning that the solution is non-                        tions. They specifically represent the structural changes
deterministic in polynomial time. Several reviews discuss                     taking place in the reaction centre. This information is
these approaches and have been referenced for the inter-                      captured by constructing fingerprints, such as the ECFP
ested reader [78–80].                                                         variant described previously, and taking the difference
   Having identified the reaction centre, atom hash codes                     between the product and reactant vectors, optionally
are calculated for all atoms belonging to the reaction cen-                   considering the agent. Schneider et al. [81] have used
tre using a modified Morgan algorithm [53]. The hash                          the difference fingerprint with the atom-pair variant to
codes include the following atom properties: atom type,                       build a machine learning system for a 50-class reaction
valence state, total number of bonded hydrogen atoms                          classification model. A similar approach to the computa-
(implicit and explicit), number of π-electrons, aromatic-                     tion of reaction vectors was described by Patel et al. [82]
ity, and formal charges as per the reaction centre defi-                      and has been used in de novo design and classification
nition. The hash codes generated for each atom in the                         approaches [83]. The reaction fingerprint highlights an
reaction centre are summed for all reactants and one                          alternate approach to reaction centre detection and rep-
product of a reaction to provide a unique representation                      resentation; however, it cannot be easily converted to a
of the reaction centre.                                                       reaction graph. Lastly, the handling of stereochemistry
   The description of the reaction centre can be extended                     has not been mentioned but is an active area of research
to include the neighbouring chemical environment                              [84].
depending on the level of specificity required (Fig. 7). The
reaction centre alone corresponds to a “broad” or more
general description of the reaction, whereas inclusion                        Representations for macromolecules
of alpha atoms (atoms adjacent to those in the reaction                       While there have been many advances in the representa-
centre) corresponds to a “medium” description of the                          tion of small molecules, in comparison very few studies
reaction centre. Expanding the description to include the                     [85] have addressed the representation of macromol-
next set of adjacent atoms “narrows” the description of                       ecules, which are polymeric structures. In this section,
the reaction owing to increased specificity. The generated                    we present representations made for biopolymers and
hash codes have been used in reaction classification and                      bio-oligomers, like proteins and oligosaccharides, and
the approaches for reaction centre extraction utilized in a                   synthetic polymers. The process of representing macro-
variety of synthetic planning tools.                                          molecules can be hindered by the fact that, while many
                                                                              polymers are monodisperse (i.e. constituting monomers
David et al. J Cheminform      (2020) 12:56                                                                                               Page 14 of 22




  Fig. 8 Example of linear notations for different types of macromolecules. Cyclosporin is an immunosuppressant medication and natural product.
  Lactose is a disaccharide used in the food industry. Insulin is a peptide hormone which regulates the metabolism of carbohydrates, fats, and protein.
  pHEMA or poly(2-hydroxyethyl methacrylate) is a polymer that forms hydrogel in water. Copolymers of pHEMA are used to make contact lenses




have the same chain length), others can be polydisperse,                      Peptides
such that their stochastic nature results in an undefined                     Peptides are chains of 2 to 50 AAs linked by peptide
chain length. Examples of macromolecules and their                            bonds. They can be antibiotics, immunosuppressants, or
notations are shown on Fig. 8.                                                antitumor agents. This broad range of biological activity
  This section places itself at the interface between bioin-                  sparked the interest of the community.
formatics and cheminformatics. While in cheminformat-                           A method named CHUCKLES [12] was developed in
ics small molecules are described on the atomic-level, in                     1994 to infer SMILES of polymers from their sequences
bioinformatics, polymers, such as a proteins or polynu-                       and vice versa. In cheminformatics, this method is par-
cleotide molecules, are more commonly defined using                           ticularly useful in inferring the SMILES from the peptide
their nucleotide and amino acid sequences. Representa-                        sequence, which is referred to as Forward Translation
tions which combine atomic and sequence information                           (FT). In FT, monomers sequences and SMILES are stored
are presented here.                                                           in a lookup table, with the SMILES excluding any atoms
                                                                              which would be involved in monomer bonding. For linear
                                                                              structures, SMILES corresponding to each residue are
Amino acid‑based structures                                                   concatenated. In branched and cyclized structures, mon-
The building blocks of peptides and proteins are amino                        omer indices are mapped to the SMILES, thus encoding
acids (AAs), which are each made up of an amine group,                        for structures such as disulfide bridges. CHUCKLES is
a carboxyl group, and a side chain specific to each AA.                       applicable to oligomeric structures and is used in BIO-
AAs are commonly represented by a one-letter symbol,                          PEP-UWM [87]. An extension of CHUCKLES, CHOR-
which commonly imply the L configuration for chiral                           TLES, was designed to handle oligomeric mixtures. Two
AAs, or a three-letter abbreviation [86]. A limitation of                     notations are well known for their ability to describe a
the one-letter symbol is that while the Latin alphabet                        broad range of macromolecules: the Hierarchical Edit-
is large enough to describe the 20 AAs which appear in                        ing Language for macromolecules (HELM) [14, 88] and
known genetic code, there are far more naturally occur-                       the Self-Contained Sequence Representation (SCSR)
ring AAs.                                                                     [89]. Both representations were developed concurrently,
David et al. J Cheminform     (2020) 12:56                                                                                               Page 15 of 22




  Fig. 9 Graph and HELM representation of a biphalin analog. Amino acids are coloured coded as followed: blue, green, red, and pink for tyrosine (Y),
  alanine (A), glycine (G), and phenylalanine (F), respectively)




the first one relying on SMILES and the second one on                        these methods constitute a step forward to a better
the v3000 Molfile format. SCSR was developed by BIO-                         understanding and unification of cheminformatics and
VIA which provides automated interconversion between                         bioinformatics, errors in the translation of peptide nota-
HELM and SCSR.                                                               tion from biological into chemical language have been
   In the following lines, we provide further details on                     detected and practical solutions proposed [93].
HELM, which was developed by Pfizer under the aus-
pices of the Pistoia Alliance. The objective of the pro-
ject was to design a system representing combinations                        Proteins
of component structure types (e.g. peptides, antibod-                        Proteins are polypeptides made up of 50 or more amino
ies, chemical modifiers). An example of HELM notation                        acids. They are generally biological targets; however,
is shown in Fig. 9. Initially, HELM was limited to well-                     therapeutic protein drugs have been engineered [94].
defined structures; however, HELM2 overcame this limi-                       The largest repository of 3D structures of proteins and
tation and can describe polymer mixtures and free-form                       nucleic acids is the Protein Data Bank (PDB) [17], which
annotations. HELM represents monomers in a SMILES-                           contains more than 150,000 structures. PDB entries
like format, simple polymers using a simplified version                      contain the atomic coordinates of every atom in a pro-
of CHUCKLES and complex polymers using graphs. Its                           tein structure as well as solvent molecules (if applicable).
structure hierarchy follows the granularity of the struc-                    Each atom is identified by a sequential number, a specific
tures: Complex Polymer, Simple Polymer, Monomer, and                         atom name, the name and number of its corresponding
Atom. HELM is implemented in many pharmaceutical                             residue, a one-letter code specifying the chain, its spatial
companies [90], in public databases (in 2016, ChEMBL21                       coordinates (x, y, and z), and an occupancy and tempera-
contained 20,000 peptides annotated with HELM [91]),                         ture factor. Furthermore, any notations mentioned in the
as well as in various packages and software such as                          Peptide section can be used for protein representations.
RDKit (limited to peptides), ChemDraw, the Biomolecule                       In 2008, the Protein Line Notation (PLN) [16] was cre-
Toolkit, ChemAxon, and Sugar&Splice, which can all                           ated by Biochemfusion and is implemented in PubChem.
encode for peptides, DNA, and RNA.                                           Pseudo-atoms were used to represent a simplified version
   In comparison with purely atomic-based notations                          of a residue structure, which enabled a lossless conver-
such as SMILES, biocheminformatics representations                           sion between chemistry and sequence formats.
can facilitate the development of modified drug pep-
tides. For example, the substitution of natural L-AA with
                                                                             Key macromolecules
D-AA can improve the oral bioavailability of a peptide
[92]. Such modifications would be intuitive with HELM,                       Most drugs are small organic molecules. However, drugs
which provides readability at the polymer level, whereas                     can also be macromolecular in nature, such as glycans
SMILES provides descriptions on the atomic level. While                      (also referred to as carbohydrates) [95] or synthetic poly-
                                                                             mers [96].
David et al. J Cheminform   (2020) 12:56                                                                     Page 16 of 22




Glycans                                                      however, the development of polymeric drugs is expected
Oligosaccharides and polysaccharides are glycans con-        to flourish [96], and ML models could be applied to aid in
taining more than 3 and 20 monosaccharides (the small-       related studies.
est sugar unit), respectively. In drug discovery, glycans
are interesting as receptors, small molecule glycomi-        Graphical representations for molecules
metics, therapeutic glycopeptides, and vaccines. Glycan      and macromolecules
databases are used by carbohydrate researchers and           The representations presented in the previous sections
structures are generally recorded using monosaccharide-      are designed for the storage and the cheminformatics
based notations [97–100]. These representations do not       analysis of compounds. In this section, representations
allow for the analysis of the interactions between glycans   which are made for direct visualization of compounds or/
and proteins using docking techniques, which require         and their physicochemical properties are introduced.
atom-based representations. Converter tools have been
developed [101, 102] that translate these notations to       2D depictions
atom-based representations. With the aim of creating a       Molecules as raster or vector images are very often rep-
linear and unique notation for glycan data, compatible       resented by their skeletal structures, which are referred
with the usage of the semantic web, the Web3 Unique          to as 2D depictions (Fig. 10a). Many difficulties can be
Representation of Carbohydrate Structures (WURCS)            encountered when generating 2D depictions related to
[15] was developed and combined bioinformatics               the layout (e.g. orientation, overlap) and rendering (e.g.
and cheminformatics features. The newest version of          font, abbreviations, atom labels alignment) of the image.
WURCS [103], used by the International Glycan Struc-         In 2008, the IUPAC issued recommendations for the
ture Repository GlyTouCan [104], encodes the following       standard display (typography, orientation of structure,
features: the main carbon backbone of a monosaccharide       etc.) of 2D depictions [108]. Such obstacles are over-
residue, the backbone modifications (i.e. atoms belonging    come by a range of algorithms; however, as of now, none
to a monosaccharide which are not part of the backbone),     of them can perfectly display every chemical structure.
and the linkage information between the backbone and         This was exemplified in 2008 in a comparative study of
a modification. The notation provides explicit anomeric      2 proprietary toolkits (Cactvs [109], used by PubChem,
information and can handle ambiguous monosaccharide          and Molinspiration [110]), and 3 open-source toolkits:
structures (e.g. unknown ring closure or anomeric infor-     RDKit, OASA [111], and CDK [112]. In 2017, improve-
mation). Currently, WURCS is implemented in many             ments were done in CDK to depict stereochemistry more
databases but unsupported by most cheminformatics            accurately and to solve atomic overlap [112]; on the lat-
software.                                                    ter point, the algorithm went from a heuristic approach
   Independent representations have been developed to        to a refinement process. For more up-to-date details and
address specific challenges. Pillong and Schneider [105]     examples of 2D depiction algorithms and their limita-
published a representation of monosaccharides based on       tions, we refer the readers to a 2016 presentation by John
pharmacophoric properties. Bojar et al. [106] developed      Mayfield [113].
a language model based on natural language processing           Apart from the 2D depictions of the structures them-
(NLP) providing information on glycans connectivity and      selves, molecules can be depicted in various ways for
composition.                                                 reactions and interaction studies (Fig. 10e). In the latter,
                                                             the aim is to investigate the environment or the behav-
Polymeric drugs                                              iour of a molecule rather than its structure. A specific
In the context of drug discovery, polymers are primar-       2D depiction worth mentioning is the Markush struc-
ily used as drug deliverers. Nonetheless, some poly-         ture, especially useful in patents, which depicts a specific
mers have been used as active ingredients. Recently, the     series of compounds. A Markush structure possesses a
BigSMILES [107] syntax was introduced to encode for          fixed core with one or several variable parts which can
homopolymers, random- and block co-polymers, and             be described by -R groups, bonds, atoms, etc. For mac-
molecules with different degrees of complexity in con-       romolecules, different types of depictions are needed as
nectivity, such as linear polymers, ring polymers, and       the visualization often focuses on the polymer or peptide
branched polymers. The stochastic unit of these poly-        structures rather than the atomic structure. Associated
mers is identified by a pair of curly brackets. Repeated     to HELM, the Pfizer Macromolecule Editor (PME) was
units are delimited by a comma and listed inside these       developed to visualize polymer structures and calculate
brackets. Although BigSMILES are currently not canoni-       molecular properties. A notable nomenclature for the
cal, a canonicalization scheme is under development.         depiction of glycans is provided by the Consortium for
No application of this notation is available to this date;   Functional Glycomics [114].
David et al. J Cheminform     (2020) 12:56                                                                                             Page 17 of 22




  Fig. 10 Examples of various molecules drawn using different display types. b–d Generated with Avogadro [32]. a Skeletal structure of the
  Fe-porphyrin subunit of haem B. b Ribbon diagram of haemoglobin. c Space-filling model of the Fe-porphyrin subunit of haem B. d Ball-and-stick
  model of the Fe-porphyrin subunit of haem B. Note the different orientations. e 2D visualization of protein–ligand interactions (PDB code: 2HPS).
  Reprinted with permission from [115]. Copyright 2020 American Chemical Society. f 3D visualization of protein–ligand interactions (PDB code: 6KYA)




3D depictions                                                                AI applications within drug discovery using
Before the advent of computers, various molecular mod-                       molecular representations
els were developed to visualize and manipulate mole-                         Most of the representations we have discussed above
cules in 3D and were built by assembling balls and sticks                    have seen widespread use within the fields of drug dis-
made of materials such as plastics or metals. Nowadays,                      covery and artificial intelligence. If there are any molec-
while physical molecular modelling kits are still used in                    ular representations which the reader feels were not
educational environment to represent basic structures,                       discussed, it is because we, the authors, were not aware
visualization software has become a tool of choice for                       of the widespread use of that representation within our
3D graphical displays of molecules (examples of visu-                        specialized fields of research. The omission of some rep-
alization software have been provided in the subsection                      resentations may have been intentional, or it may have
Introduction to the molecular graph representation). The                     been due to the fast rate of change and developments in
software Avogadro, PyMOL, and VMD all offer the pop-                         this field as the availability of useful datasets for drug dis-
ular representations ball-and-stick, cartoon, and van der                    covery applications grows. Lastly, several concepts that
Waals (vdW), as well as many independent representa-                         were historically used may see a resurgence as they are
tions. Each representation is useful for the visualization                   adapted to suit current methods.
of specific properties, be it the structure coloured by
atom types (Fig. 10d), the secondary biological structure                    Graph representations for small molecules
(Fig. 10b), or the space-filling vdW spheres (Fig. 10c). The                 Despite this being a review of molecular representations,
vdW spheres help visualize the surface on which the mol-                     many of these representations are themselves used in rep-
ecule can build interactions; using this depiction, inter-                   resentation learning applications within deep learning.
actions between proteins and ligands can be visualized                       Representation learning is the idea of learning an inter-
in 3D (Fig. 10f ). 3D depictions are especially useful in                    nal representation (e.g. a vector) for a given object (e.g.
docking and mechanistic studies, while 2D depictions are                     a molecule) and then using that internal representation
standard in structure–activity investigations.                               for a predictive task. These internal representations are
David et al. J Cheminform   (2020) 12:56                                                                       Page 18 of 22




learned, meaning models can be trained to create them          Linear notations for small molecules
using classic techniques such as backpropagation in neu-       Popular applications of linear notations such as SMILES
ral networks. With representation learning tasks, it is key    and molecular fingerprints are in molecular property
to first identify a suitable input representation of a mole-   prediction and QSAR. SMARTS patterns have been
cule that contains as much of the desired/necessary infor-     used to define substructures with the aim of selecting or
mation to solve a problem as possible. Of the applications     eliminating associated compounds [135–137]. Addition-
described below, any using deep neural network (DNN)           ally, the use of string representations such as SMILES has
architectures are essentially carrying out representa-         seen a lot of unexpected success in the field of de novo
tion learning tasks, whereas classical ML methods such         molecular design using tools from NLP. Data augmenta-
as random forests (RFs) and support vector machines do         tion can be done for many applications using randomized
not operate by learning internal representations.              SMILES [51, 138]. String representations have also seen
   With the development of graph neural networks, a            success in property prediction using the learned latent
wave of recent work in drug discovery has focused on           space representations obtained using autoencoder frame-
using the molecular graph representation directly for          works [139]. As mentioned above, many of the afore-
both property prediction and de novo design. As such,          mentioned neural network models work by learning a
the molecular graph representation can be used for vari-       vector representation for molecules in the training set,
ous applications within AI, and there is a large body of       and using that learned representation to predict proper-
work discussing its use for molecular property prediction      ties [116, 118, 140]; this is analogous to the older use of
[26, 116–119], and, more recently, molecular graph gen-        hashed fingerprint representations for molecular prop-
eration [120–125] and synthesis prediction [126]. In most      erty prediction using traditional ML approaches, hence
cases this is done through graph representation learning,      the term learned fingerprints.
by which a graph embedding is obtained from the full
graph representation using a graph network [127, 128];         Representations for chemical reactions
the learned graph embedding can be used as input to a          Common applications of the reaction representations
property prediction model, such as a RF or DNN, in the         are in retrosynthesis and reaction prediction. This is an
same way a classic molecular fingerprint [66, 129, 130] is     important field of research, as the synthesizability of pro-
used. Until recently, more compact linear notations such       posed compounds is key to computational drug design
as SMILES strings were favoured for many ML applica-           and having suitable retrosynthesis tools would allow sci-
tions involving molecules, in part due to the larger mem-      entists to “close the loop” of AI-driven drug discovery.
ory requirement of molecular graph representations; this       Many of these applications are also discussed in [26, 69].
is, however, slowly changing. For two excellent reviews of
deep learning applications in chemistry and drug discov-       Representations for macromolecules
ery, we recommend [26] and [131]. For a good review on         Popular applications of the macromolecular represen-
molecular generative models using AI, we recommend             tations introduced in this work are in protein structure
[132].                                                         prediction, as having an accurate picture of a protein and
   Another popular use of molecular graphs both within         the role it plays in a given disease can help scientists to
and outside drug discovery lies in part outside AI, where      develop molecules for the right target. Pillong and Sch-
graphs are used as input for atomistic simulations (e.g.       neider [141] successfully applied their pseudo-receptor
molecular dynamics) where atomic coordinates and peri-         model in a virtual screening study aiming to identify
odic boundary conditions are used as the starting point        aminoglycoside scaffolds with antibacterial potential.
for program-specific file formats which contain not only       The interactions between glycans and proteins have been
all atom coordinates, but also detailed bond informa-          investigated [142, 143] using ML. An important field of
tion (e.g. bond length, dihedral angles, torsional angles)     investigation linked to glycans is the prediction of glyco-
necessary to calculate the energy of a given molecular         sylation sites. Many tools were developed to infer such
configuration using force fields. As such, the molecular       predictions and have been applied recently in the pipe-
graph representation has widespread use in molecular           line for the prediction of oncology drug targets [144]
dynamics applications within drug discovery, such as           and the characterisation of the novel coronavirus (2019-
docking, protein folding, and free energy perturbation         nCoV) [145].
calculations. These applications have been assisted by
recent developments in AI [133, 134].                          Graphical representations for molecules
                                                               and macromolecules
                                                               We previously showed how the process of visualizing
                                                               molecules has become faster, more practical, and more
David et al. J Cheminform   (2020) 12:56                                                                                         Page 19 of 22




enjoyable thanks to better computational tools. This           do not is that within different fields and subfields (e.g.
process is still an important field of research for which      cheminformatics, bioinformatics, or AI), different nota-
virtual reality and 3D printing techniques have been           tions are often preferred for either historical or continu-
developed. Moreover, as the need for harvesting the large      ity reasons within groups.
amounts of published data grows, the demand for meth-
ods for easily mining structures from papers and pat-          Conclusions
ent data is also growing. Optical Character Recognition        Molecules are complex structures and their representa-
(OCR) systems, relying on a variety of ML and proba-           tions must account not only for a wide variety of prop-
bilistic pattern recognition techniques, were created to       erties, such as stereochemistry and valence, but also
translate 2D depictions of chemical structures to stand-       for the different nature of these small molecules and
ard chemical representations [146–148]. Nonetheless,           macromolecules. The rise of cheminformatics and bio-
the development of OCR systems can be hindered by the          informatics has led to a faster and more efficient drug
images’ resolutions, the computational interpretations of      discovery process as well as to a better understanding
chemical abbreviations, and the nature of the image rep-       of molecular behaviour. In this review, we presented
resentation, which can be embedded in text, in figures         various popular notations and representations for small
containing multiple structures, or in reaction pathways,       molecules, polymers, and proteins and their most com-
and can be represented as either a skeletal formula or a       mon uses related to AI within computational drug dis-
Markush structure.                                             covery. We hope that this review will benefit practising
                                                               cheminformaticians, students, and anyone else inter-
Discussion
                                                               ested to learn more about the underlying molecular
At this point, it might become clear to the reader that        representations in cheminformatics that can be used in
many applications within drug discovery require mul-           AI-driven drug discovery applications.
tiple representations to be used simultaneously to solve
a problem. For example, in protein structure predic-           Abbreviations
tion, one might start with the protein sequence, create        2D: 2-dimensional; 3D: 3-dimensional; AA: Amino acids; AI: Artificial intel-
                                                               ligence; CATS: Chemically Advanced Template Search; Ctab: Connection
a rudimentary 3D model of the structure, and then use          tables; CXSMILES: ChemAxon Extended SMILES; ECFPs: Extended Connectivity
advanced molecular dynamics methods to understand              Fingerprints; FT: Forward Translation; HELM: Hierarchical Editing Language for
how the protein folds and what the final configuration/        Macromolecules; InChI: International Chemistry Identifier; IUPAC: International
                                                               Union of Pure and Applied Chemistry; MDL: Molecular Design Limited, Inc; ML:
structure for the protein might be. The coordinates of the     Machine-learning; NLP: Natural Language Processing; OCR: Optical character
optimized protein structure (e.g. a PDB file) might then       recognition; PLN: Protein Line Notation; QSAR: Quantitative structure activity
go on to be used in docking calculation, etc. Technical        relationship; RDfiles: Reaction-Data Files; RInChI: Reaction InChI; RXN: Reaction;
                                                               SMARTS: SMILES Arbitrary Target Specification; SMILES: Simplified Molecu-
aspects may factor into the choice of representation(s)        lar Input Line Entry System; SMIRKS: SMILES ReaKtion Specification; WLN:
a researcher might make, such as the complexity of the         Wiswesser Line Notation; WURCS: Web Unique Representation of Carbohy-
method(s) for generating the representation(s), and if         drate Structures.
they are openly accessible.                                    Acknowledgements
  It is interesting to note that some representations have     L.D. and A.T. would like to thank the European Union’s Horizon 2020 research
held the test of time better than others. This can be partly   and innovation program. R.M. would like to thank the AstraZeneca Postdoc
                                                               Program. Third-party materials used in figures [149–157] are licensed under
explained by the evolution of computer technologies,           CC BY [158]. The authors would like to thank the editor and the reviewers, two
which have improved in terms of storage capabilities,          anonymous and Dr. Noel O’Boyle, for their extensive comments, suggestions,
processor qualities, and parallel programming capabili-        and patience throughout the many rounds of review.
ties. Standard representations such as IUPAC-Dyson and         Authors’ contributions
WLN were sensible during their times and were made             RM and AT wrote the section entitled “Graph representations for small
to be manipulated by humans, but difficult to work with        molecules”. All the authors contributed to the sections “Notations for small
                                                               molecules” and “AI applications within drug-discovery using molecular representa-
on a computer. Computationally simpler representations         tions”. The section “Representations for chemical reactions” was written by AT; LD
are now frequently used. Furthermore, detailed repre-          wrote the sections “Notations for macromolecules” and “Graphical representa-
sentations which require greater computational time to         tions for molecules and macromolecules”. All authors read and approved the
                                                               final manuscript.
compute (compared to molecular string representations)
can nowadays be used; this is the case for hashed finger-      Funding
prints. Another possible explanation for the endurance         L.D. and A.T. have received funding from the European Union’s Horizon 2020
                                                               research and innovation program under the Marie Sklodowska Curie grant
of certain molecular representation is that they are more      agreement No 676434, “Big Data in Chemistry” (“BIGCHEM”, http://bigch​
human readable than others, and thus have been bet-            em.eu). The article reflects only the authors view and neither the European
ter received by the cheminformatics community. Lastly,         Commission nor the Research Executive Agency (REA) are responsible for any
                                                               use that may be made of the information it contains.
another reason why some notations persist and others
David et al. J Cheminform        (2020) 12:56                                                                                                      Page 20 of 22




Availability of data and materials                                                 22. Ertl P (2010) Molecular structure input on the web. J Cheminform.
Not applicable.                                                                        2(1):1–9
                                                                                   23. Guha R, Wiggins GD, Wild DJ, Baik MH, Pierce ME, Fox GC (2011) Improving
Competing interests                                                                    usability and accessibility of cheminformatics tools for chemists through
All the authors were employed by AstraZeneca and declare no competing                  cyberinfrastructure and education. Silico Biol. 11(12):41–60
interests.                                                                         24. Varnek A, Baskin II (2011) Chemoinformatics as a theoretical chemistry
                                                                                       discipline. Mol Inform. 30(1):20–32
Author details                                                                     25. Vazquez M, Krallinger M, Leitner F, Valencia A (2011) Text mining for
1
  Hit Discovery, Discovery Sciences, BioPharmaceuticals R&D, Astrazeneca               drugs and chemical compounds: methods, tools and applications. Mol
Gothenburg, Sweden. 2 Department of Chemistry and Biochemistry, University             Inform. 30(6–7):506–519
of Bern, Bern, Switzerland.                                                        26. Mater AC, Coote ML (2019) Deep learning in chemistry. J Chem Inf
                                                                                       Model 59:2545–2559
Received: 11 January 2020 Accepted: 5 September 2020                               27. Warr WA (2011) Representation of chemical structures. Wiley Interdiscip
                                                                                       Rev Comput Mol Sci. 1(4):557–579
                                                                                   28. National Academy of Sciences UNRC. In: Survey of chemical notations
                                                                                       systems. 1964. p. 1–467
                                                                                   29. Leach AR, Gillet VJ (2007) An introduction to chemoinformatics.
References                                                                             Springer, Netherlands, pp 1–255
  1. Lawlor B (2016) The chemical structure association trust. Chem Int.           30. ChemDraw. PerkinElmer Informatics.
      38(2):12–15                                                                  31. MacRae CF, Sovago I, Cottrell SJ, Galek PTA, McCabe P, Pidcock E et al
  2. Wiswesser WJ (1968) 107 years of line-formula notations (1861–968). J             (2020) Mercury 40: from visualization to analysis, design and prediction.
      Chem Doc. 8(3):146–150                                                           J Appl Crystallogr. 53(Pt 1):226–235
  3. Zhou P, Shang Z. 2D molecular graphics: a flattened world of chemistry        32. Marcus DH, Donald EC, David CL, Tim EZ, Vandermeersch GRH (2012)
      and biology                                                                      Avogadro: an advanced semantic chemical editor, visualization, and
  4. Clark AM, Labute P, Santavy M (2006) 2D structure depiction. J Chem Inf           analysis platform. J Cheminform. 4:17
      Model 46(3):1107–1123                                                        33. Momma K, Izumi F (2011) VESTA 3 for three-dimensional visualiza-
  5. RasMol and OpenRasMol. http://www.openr​asmol​.org/. Accessed 27                  tion of crystal, volumetric and morphology data. J Appl Crystallogr
      Apr 2020.                                                                        44(6):1272–1276
  6. Francoeur E (2002) Cyrus Levinthal, the Kluge and the origins of interac-     34. Delano WL. PyMOL: An Open-Source Molecular Graphics Tool. https​://www.
      tive molecular graphics. Endeavour 26(4):127–131                                 ccp4.ac.uk/newsl​etter​s/newsl​etter​40/11_pymol​.pdf. Accessed May 27 2020.
  7. Feldmann RJ, Heller SR, Bacon CRT (1972) An interactive, versatile,           35. Humphrey W, Dalke A, Schulten K (1996) VMD: visual molecular dynam-
      three-dimensional display, manipulation and plotting system for                  ics. J Mol Graph 14(1):33–38
      biomedical research. J Chem Doc. 12(4):234–237                               36. Kay E, Bondy JA, Murty USR. Graph Theory with Applications. Vol. 28,
  8. Gelberg A. Chemical notations. In: Encyclopedia of library and informa-           Operational Research Quarterly (1970-1977). 1977. p. 237
      tion science. 1970. p. 510–28                                                37. Dietz A (1995) Yet another representation of molecular structure. J
  9. Weininger D (1988) SMILES, a Chemical Language And Information                    Chem Inf Comput Sci 35(5):787–802
      System: 1: introduction to methodology and encoding rules. J Chem Inf        38. O’Boyle NM (2012) Towards a Universal SMILES representation - A
      Comput Sci 28(1):31–36                                                           standard method to generate canonical SMILES based on the InChI. J
 10. Heller SR, McNaught A, Pletnev I, Stein S, Tchekhovskoi D (2015) InChI,           Cheminform. 4:9
      the IUPAC International Chemical Identifier. J Cheminform. 7(1):23           39. Dalby A, Nourse JG, Hounshell WD, Gushurst AKI, Grier DL, Leland BA
 11. Cereto-Massagué A, Ojeda MJ, Valls C, Mulero M, Garcia-Vallvé S, Puja-            et al (1992) Description of several chemical structure file formats used
      das G (2015) Molecular fingerprint similarity search in virtual screening.       by computer programs developed at molecular design limited. J Chem
      Methods 71:58–63                                                                 Inf Comput Sci 32(3):244–255
 12. Siani MA, Weininger D, Blaney JM (1994) CHUCKLES: a method for                40. Engel T, Gasteiger J (2018) Chemoinformatics: basic concepts and
      representing and searching peptide and peptoid sequences on both                 methods. Wiley, New York
      monomer and atomic levels. J Chem Inf Comput Sci 34(3):588–593               41. Leigh GJ, Favre HA, Metanomski WV. Principles of chemical nomen-
 13. Siani MA, Weininger D, James CA, Blaney JM (1995) CHORTLES: a                     clature: a guide to IUPAC recommendations. Blackwell Science Ltd,
      method for representing oligomeric and template-based mixtures. J                editor. European Journal of Medicinal Chemistry. The Royal Society of
      Chem Inf Comput Sci 35:1026–1033                                                 Chemistry; 1998
 14. Zhang T, Li H, Xi H, Stanton RV, Rotstein SH (2012) HELM: a hierarchical      42. Color Books - IUPAC | International Union of Pure and Applied Chemistry.
      notation language for complex biomolecule structure representation. J            https​://iupac​.org/what-we-do/books​/color​-books​/. Accessed 15 Dec 2019
      Chem Inf Model 52(10):2796–2806                                              43. Dyson GM, Lynch MF, Morgan HL (1968) A modified IUPAC-Dyson nota-
 15. Tanaka K, Aoki-Kinoshita KF, Kotera M, Sawaki H, Tsuchiya S, Fujita N             tion system for chemical structures. Inf Storage Retr 4(1):27–83
      et al (2014) WURCS: the Web3 Unique Representation Of Carbohydrate           44. Wiswesser WJ (1982) How the WLN began in 1949 and how it might be
      Structures. J Chem Inf Model 54(6):1558–1566                                     in 1999. J Chem Inf Comput Sci 22(2):88–93
 16. Jensen JH, Hoeg-Jensen T, Padkjær SB (2008) Building a biochemfor-            45. Wiswesser WJ (1985) Historic development of chemical notations. J
      matics database. J Chem Inf Model 48(12):2404–2413                               Chem Inf Comput Sci 25(3):258–263
 17. Berman HM, Westbrook J, Feng Z, Gilliland G, Bhat TN, Weissig H et al         46. Wiswesser WJ (1955) Molecular structure and taste simulation. Va J Sci.
      (2000) The protein data bank. Nucleic Acids Res 28(1):235–242                    6:16–21
 18. Grethe G, Blanke G, Kraut H, Goodman JM (2018) International chemical         47. David L, Arús-Pous J, Karlsson J, Engkvist O, Bjerrum EJ, Kogej T et al
      identifier for reactions (RInChI). J Cheminform. 10(1):22                        (2019) Applications of deep-learning in exploiting large-scale and
 19. Varnek A, Fourches D, Hoonakker F, Solovev VP (2005) Substructural                heterogeneous compound data in industrial pharmaceutical research,
      fragments: an universal language to encode reactions, molecular and              vol 10. Frontiers in Pharmacology, Frontiers Media SA, New York
      supramolecular structures. J Comput Aided Mol Des. 19(910):693–703           48. Daylight. https​://www.dayli​ght.com/. Accessed 23 Apr 2020
 20. Dugundji J, Ugi I. An algebraic model of constitutional chemistry as          49. RDKit, Open-Source Cheminformatics. http://www.rdkit​.org
      a basis for chemical computer programs. In: Computers in chemistry.          50. Bjerrum E, Sattarov B (2018) Improving chemical autoencoder latent
      Springer; 2006. p. 19–64                                                         space and molecular de novo generation diversity with heteroencod-
 21. Rose JR, Gasteiger J (1994) HORACE: an automatic system for the                   ers. Biomolecules. 8(4):131
      hierarchical classification of chemical reactions. J Chem Inf Comput Sci     51. Bjerrum EJ. SMILES Enumeration as Data Augmentation for Neural
      34(1):74–90                                                                      Network Modeling of Molecules. arXiv Prepr. 2017
David et al. J Cheminform       (2020) 12:56                                                                                                        Page 21 of 22




 52. Schneider N, Sayle RA, Landrum GA (2015) Get your atoms in order-an           79. Ehrlich H, Rarey M (2011) Maximum common subgraph isomorphism
     open-source implementation of a novel and robust molecular canoni-                algorithms and their applications in molecular science: a review. WIREs
     calization algorithm. J Chem Inf Model 55(10):2111–2120                           Comput Mol Sci 1(1):68–79
 53. Morgan HL (1965) The generation of a unique machine description for           80. Raymond JW, Willett P (2002) Maximum common subgraph isomor-
     chemical structures—a technique developed at chemical abstracts                   phism algorithms for the matching of chemical structures. J Comput
     service. J Chem Doc. 5(2):107–113                                                 Aided Mol Design 16:521–533
 54. Quirós M, Gražulis S, Girdzijauskaitė S, Merkys A, Vaitkus A (2018) Using     81. Schneider N, Lowe DM, Sayle RA, Landrum GA (2015) Development of
     SMILES strings for the description of chemical connectivity in the                a novel fingerprint for chemical reactions and its application to large-
     Crystallography Open Database. J Cheminform 10(1):1–17                            scale reaction classification and similarity. J Chem Inf Model 55(1):39–53
 55. ChemAxon Extended SMILES and SMARTS - CXSMILES and CXSMARTS                   82. Patel H, Bodkin MJ, Chen B, Gillet VJ (2009) Knowledge-based
     - Documentation. https​://docs.chema​xon.com/displ​ay/docs/ChemA​                 approach to de novo design using reaction vectors. J Chem Inf Model
     xon_Exten​ded_SMILE​S_and_SMART​S_-_CXSMI​LES_and_CXSMA​RTS.                      49(5):1163–1184
     html#src-18066​33_ChemA​xonEx​tende​dSMIL​ESand​SMART​S-CXSMI​                83. Ghiandoni GM, Bodkin MJ, Chen B, Hristozov D, Wallace JEA, Webster
     LESan​dCXSM​ARTS-Fragm​entgr​oupin​g. Accessed 8 Apr 2020                         J et al (2019) Development and application of a data-driven reaction
 56. OpenSMILES Home Page. http://opens​miles​.org/. Accessed 23 Apr                   classification model: comparison of an electronic lab notebook and
     2020                                                                              medicinal chemistry literature. J Chem Inf Model 59(10):4167–4187
 57. Daylight Theory: SMARTS - A Language for Describing Molecular Pat-            84. Coley CW, Green WH, Jensen KF (2019) RDChiral: an RDKit wrapper for
     terns. https​://www.dayli​ght.com/dayht​ml/doc/theor​y/theor​y.smart​             handling stereochemistry in retrosynthetic template extraction and
     s.html. Accessed 15 Nov 2020                                                      application. J Chem Inf Model 59(6):2529–2537
 58. Southan C (2013) InChI in the wild: an assessment of InChIKey search-         85. Peerless JS, Milliken NJB, Oweida TJ, Manning MD, Yingling YG (2019)
     ing in Google. J Cheminform. 5(1):10                                              Soft matter informatics: current progress and challenges. Adv Theory
 59. Pletnev I, Erin A, McNaught A, Blinov K, Tchekhovskoi D, Heller S (2012)          Simulations. 2(1):1800129
     InChIKey collision resistance: an experimental testing. J Cheminform.         86. Nomenclature and symbolism for amino acids and peptides (1984)
     4:12                                                                              Pure Appl Chem 56(5):595–624
 60. Warr WA (2015) Many InChIs and quite some feat. J Comput Aided Mol            87. Minkiewicz P, Iwaniak A, Darewicz M (2019) BIOPEP-UWM database of
     Des 29(8):681–694                                                                 bioactive peptides: current opportunities. Int J Mol Sci. 20:23
 61. Kode-Chemoinformatics. https​://chm.kode-solut​ions.net/produ​                88. Milton J, Zhang T, Bellamy C, Swayze E, Hart C, Weisser M et al (2017)
     cts_drago​n.php. Accessed 23 Apr 2020                                             HELM Software for Biopolymers. J Chem Inf Model 57(6):1233–1239
 62. Dalke A. MACCS key 44. http://www.dalke​scien​tific​.com/writi​ngs/diary​/    89. Chen WL, Leland BA, Durant JL, Grier DL, Christie BD, Nourse JG et al
     archi​ve/2014/10/17/maccs​_key_44.html. Accessed 28 Mar 2020                      (2011) Self-contained sequence representation: bridging the gap
 63. MDL Information Systems I. MACCS keys                                             between bioinformatics and cheminformatics. J Chem Inf Model
 64. Durant JL, Leland BA, Henry DR, Nourse JG (2002) Reoptimiza-                      51(9):2186–2208
     tion of MDL keys for use in drug discovery. J Chem Inf Comput Sci             90. HELM - Pistoia Alliance. https​://www.pisto​iaall​iance​.org/proje​cts/curre​
     42(6):1273–1280                                                                   nt-proje​cts/helm/. Accessed 23 Apr 2020
 65. Schneider G, Neidhart W, Giller T, Schmid G (1999) “Scaffold-Hopping”         91. Knispel R, Büki E, Hornyák G, Mihala N, Tomin A, Keresztes G, et al. Infor-
     by topological pharmacophore search: a contribution to virtual screen-            matics tools leveraging the open HELM standard for managing and
     ing. Angew Chemie Int Ed. 38(19):2894–2896                                        exploring databases of chemically modified complex biomolecules.
 66. Rogers D, Hahn M (2010) Extended-Connectivity Fingerprints. J Chem                https​://chema​xon.com/app/uploa​ds/2016/04/bioto​olkit​_2016-
     Inf Model 50(5):742–754                                                           04_102_A4.pdf. Accessed 27 May 2020
 67. CAS Content | CAS. https​://www.cas.org/about​/cas-conte​nt. Accessed         92. Bruno BJ, Miller GD, Lim CS (2013) Basics and recent advances in pep-
     8 Apr 2020                                                                        tide and protein drug delivery. Ther Deliv. 4(11):1443–1467
 68. Warr WA (2014) A short review of chemical reaction database systems,          93. Minkiewicz P, Iwaniak A, Darewicz M (2017) Annotation of peptide
     computer-aided synthesis design, reaction prediction and synthetic                structures using SMILES and other chemical codes-practical solutions.
     feasibility. Mol Inform. 33(6–7):469–476                                          Molecules 22(2075):1–17
 69. Jensen KF, Coley CW, Eyke NS (2019) Autonomous discovery in the               94. Sauna ZE, Lagassé HAD, Alexaki A, Simhadri VL, Katagiri NH, Jankowski
     chemical sciences part I: Progress. Angew Chemie Int Ed                           W et al (2017) Recent advances in (therapeutic protein) drug develop-
 70. Grethe G, Goodman JM, Allen CH (2013) International chemical identi-              ment. F1000 Research. 6:F1000
     fier for reactions (RInChI). J Cheminform. 5(1):45                            95. Valverde P, Ardá A, Reichardt NC, Jiménez-Barbero J, Gimeno A (2019)
 71. Jacob PM, Lan T, Goodman JM, Lapkin AA (2017) A possible extension                Glycans in drug discovery. Medchemcomm. 10(10):1678–1691
     to the RInChI as a means of providing machine readable process data. J        96. Connor EF, Lees I, Maclean D (2017) Polymers as drugs-Advances in
     Cheminform. 9:1                                                                   therapeutic applications of polymer binding agents. J Polym Sci Part A:
 72. Fujita S (1986) Description of organic reactions based on imaginary               Polym Chem 55(18):3146–3157
     transition structures. 1. introduction of new concepts. J Chem Inf Com-       97. Bohne-Lang A, Lang E, Förster T, Von der Lieth CW (2001) LINUCS: LInear
     put Sci. 26(4):205–212                                                            notation for unique description of carbohydrate sequences. Carbohydr
 73. Nugmanov RI, Mukhametgaleev RN, Akhmetshin T, Gimadiev TR,                        Res 336(1):1–11
     Afonina VA, Madzhidov TI et al (2019) CGRtools: Python library for mol-       98. Herget S, Ranzinger R, Maass K, Lieth CW (2008) GlycoCT-a unifying
     ecule, reaction, and condensed graph of reaction processing. J Chem               sequence format for carbohydrates. Carbohydr Res. 343(12):2162–2171
     Inf Model 59(6):2516–2521                                                     99. Ranzinger R, Kochut KJ, Miller JA, Eavenson M, Lütteke T, York WS (2017)
 74. Gasteiger J, Jochum C (2006) EROS A computer program for generating               GLYDE-II: the GLYcan data exchange format. Perspect Sci 11:24–30
     sequences of reactions. In: Organic Compunds. Springer, pp 93–126            100. Toukach PV, Egorova KS (2020) New features of carbohydrate structure
 75. Kraut H, Eiblmaier J, Grethe G, Löw P, Matuszczyk H, Saller H (2013) Algo-        database notation (CSDB Linear), as compared to other carbohydrate
     rithm for reaction classification. J Chem Inf Model 53(11):2884–2895              notations. J Chem Inf Model 60(3):1276–1289
 76. Bøgevig A, Federsel HJ, Huerta F, Hutchings MG, Kraut H, Langer T et al      101. Tsuchiya S, Yamada I, Aoki-Kinoshita KF (2019) GlycanFormatConverter:
     (2015) Route design in the 21st century: the IC SYNTH software tool               a conversion tool for translating the complexities of glycans. Bioinfor-
     as an idea generator for synthesis prediction. Org Process Res Dev                matics 35(14):2434–2440
     19(2):357–368                                                                102. Chernyshov IY, Toukach PV (2018) REStLESS: automated translation of
 77. Segler MHS, Preuss M, Waller MP (2018) Planning chemical syntheses                glycan sequences from residue-based notation to SMILES and atomic
     with deep neural networks and symbolic AI. Nature 555(7698):604–610               coordinates. Bioinformatics 34(15):2679–2681
 78. Chen WL, Chen DZ, Taylor KT (2013) Automatic reaction mapping                103. Matsubara M, Aoki-Kinoshita KF, Aoki NP, Yamada I, Narimatsu H (2017)
     and reaction center detection. Wiley Interdiscip Rev Comput Mol Sci               WURCS 2.0 update to encapsulate ambiguous carbohydrate structures.
     3(6):560–593                                                                      J Chem Inf Model. 57(4):632–637
David et al. J Cheminform           (2020) 12:56                                                                                                                 Page 22 of 22




104. Tiemeyer M, Aoki K, Paulson J, Cummings RD, York WS, Karlsson NG et al                134. Liu B, He H, Luo H, Zhang T, Jiang J (2019) Artificial intelligence and big data
     (2017) GlyTouCan: an accessible glycan structure repository. Glycobiology                  facilitated targeted drug discovery. Stroke Vasc Neurol. 4:290
     27(10):915–919                                                                        135. SureChEMBL: Non MedChem-Friendly SMARTS. https​://www.surec​hembl​
105. Pillong M, Schneider G (2012) Representing carbohydrates by pseudorecep-                   .org/knowl​edgeb​ase/16948​5-non-medch​em-frien​dly-smart​s. Accessed 5
     tor models for virtual screening in drug discovery. pp 131–46                              Dec 2019
106. Bojar D, Camacho DM, Collins JJ (2020) Using Natural Language Processing              136. Sushko I, Salmina E, Potemkin VA, Poda G, Tetko IV (2012) ToxAlerts: a web
     to Learn the Grammar of Glycans. bioRxiv                                                   server of structural alerts for toxic chemicals and compounds with poten-
107. Lin TS, Coley CW, Mochigase H, Beech HK, Wang W, Wang Z et al (2019)                       tial adverse reactions. J Chem Inf Model 52(8):2310–2316
     BigSMILES: a structurally-based line notation for describing macromol-                137. Baell JB, Holloway GA (2010) New substructure filters for removal of pan
     ecules. ACS Cent Sci. 5(9):1523–1531                                                       assay interference compounds (PAINS) from screening libraries and for
108. Brecher J (2008) Graphical representation standards for chemical struc-                    their exclusion in bioassays. J Med Chem 53(7):2719–2740
     ture diagrams: (IUPAC Recommendations 2008). Pure Appl Chem                           138. Arús-Pous J, Johansson SV, Prykhodko O, Bjerrum EJ, Tyrchan C, Reymond JL
     80(2):277–410                                                                              et al (2019) Randomized SMILES strings improve the quality of molecular
109. Xemistry Chemoinformatics. https​://www.xemis​try.com/. Accessed 10 Jun                    generative models. J Cheminform. 11:1
     2020                                                                                  139. Kadurin A, Aliper A, Kazennov A, Mamoshina P, Vanhaelen Q, Khrabrov K et al
110. Molinspiration Cheminformatics. https​://www.molin​spira​tion.com/.                        (2017) The cornucopia of meaningful leads: applying deep adversarial
     Accessed 10 Jun 2020                                                                       autoencoders for new molecule development in oncology. Oncotarget.
111. OASA. http://bkche​m.zirae​l.org/oasa_en.html. Accessed 10 Jun 2020                        8(7):10883–10890
112. Willighagen EL, Mayfield JW, Alvarsson J, Berg A, Carlsson L, Jeliazkova N et al      140. Duvenaud D, Maclaurin D, Aguilera-Iparraguirre J, Gómez-Bombarelli R, Hirzel
     (2017) The Chemistry Development Kit (CDK) v2.0: atom typing, depiction,                   T, Aspuru-Guzik A, et al. Convolutional networks on graphs for learning
     molecular formulas, and substructure searching. J Cheminform. 9(1):1–19                    molecular fingerprints. In: Advances in neural information processing
113. Mayfield J (2016) Higher quality chemical depictions: lessons learned and                  systems. 2015. pp 2224–32
     advice                                                                                141. Urbanek DA, Proschak E, Tanrikulu Y, Becker S, Karas M, Schneider G (2011)
114. The Consortium for Functional Glycomics. http://www.funct​ional​glyco​mics.                Scaffold-hopping from aminoglycosides to small synthetic inhibitors of
     org/stati​c/conso​rtium​/conso​rtium​.shtml​. Accessed 27 May 2020                         bacterial protein biosynthesis using a pseudoreceptor model. Medchem-
115. Stierand K, Rarey M (2010) Drawing the PDB: protein-ligand complexes in                    comm. 2(3):181–184
     two dimensions. ACS Med Chem Lett. 1(9):540–545                                       142. Nassif H, Al-Ali H, Khuri S, Keirouz W (2009) Prediction of protein-glucose
116. Gilmer J, Schoenholz SS, Riley PF, Vinyals O, Dahl GE (2017) Neural Message                binding sites using support vector machines. Proteins Struct Funct Bioin-
     Passing for Quantum Chemistry. arXiv Prepr                                                 forma. 77(1):121–132
117. Withnall M, Lindelöf E, Engkvist O, Chen H (2019) Building attention and              143. Pai PP, Mondal S (2016) MOWGLI: prediction of protein–MannOse interacting
     edge convolution neural networks for bioactivity and physical-chemical                     residues With ensemble classifiers usinG evoLutionary Information. J
     property prediction building attention and edge convolution neural                         Biomol Struct Dyn 34(10):2069–2083
     networks for. p 2                                                                     144. Dezso Z, Ceccarelli M (2020) Machine learning prediction of oncology drug
118. Yang K, Swanson K, Jin W, Coley C, Eiden P, Gao H et al (2019) Analyzing                   targets based on protein and network properties. BMC Bioinf. 21:1
     learned molecular representations for property prediction. J Chem Inf                 145. Kumar S, Maurya VK, Prasad AK, Bhatt MLB, Saxena SK (2020) Structural,
     Model 59(8):3370–3388                                                                      glycosylation and antigenic variation between 2019 novel coronavirus
119. Coley CW, Barzilay R, Green WH, Jaakkola TS, Jensen KF (2017) Convolutional                (2019-nCoV) and SARS coronavirus (SARS-CoV). VirusDisease. 31(1):13–21
     embedding of attributed molecular graphs for physical property predic-                146. Nguyen A, Huang YC, Tremouilhac P, Jung N, Bräse S (2019) ChemScanner:
     tion. J Chem Inf Model 57(8):1757–1772                                                     extraction and re-use(ability) of chemical information from common
120. Li Y, Vinyals O, Dyer C, Pascanu R, Battaglia P (2018) Learning Deep Generative            scientific documents containing ChemDraw files. J Cheminform. 11(1):1–9
     Models of Graphs. arXiv Prepr                                                         147. Frasconi P, Gabbrielli F, Lippi M, Marinai S (2014) Markov logic networks for
121. Li Y, Zhang L, Liu Z (2018) Multi-objective de novo drug design with condi-                optical chemical structure recognition. J Chem Inf Model 54:37
     tional graph generative model. J Cheminform. 10(1):1–24                               148. Staker J, Marshall K, Abel R, McQuaw CM (2019) Molecular structure
122. Jin W, Barzilay R, Jaakkola T (2018) Junction Tree Variational Autoencoder for             extraction from documents using deep learning. J Chem Inf Model
     Molecular Graph Generation. arXiv Prepr                                                    59(3):1017–1029
123. Popova M, Shvets M, Oliva J, Isayev O (2019) MolecularRNN: Generating                 149. Picture - 5Y6N Zika virus helicase in complex with ADP. http://www.rcsb.
     realistic molecular graphs with optimized properties. arXiv Prepr                          org/3d-view/5Y6N. Accessed 8 Jan 2020
124. Jin W, Barzilay R, Jaakkola T (2019) Multi-Resolution Autoregressive Graph-to-        150. Picture - Lemon. https​://pixab​ay.com/sv/vecto​rs/citro​n-citru​s-mat-frukt​
     Graph Translation for Molecules. chemArXiv. p 8266745                                      -orang​e-14811​9/. Accessed 8 Jan 2020
125. Jin W, Yang K, Barzilay R, Jaakkola T (2018) Learning multimodal graph-to-            151. Picture-Orange.https​://pixab​ay.com/sv/vecto​rs/apels​iner-frukt​-safti​ga-citru​
     graph translation for molecular optimization. arXiv Prepr. pp 1–14                         s-42394​/. Accessed 8 Jan 2020
126. Coley CW, Jin W, Rogers L, Jamison TF, Jaakkola TS, Green WH, et al (2018) A graph-   152. Picture-Pills.https​://pixab​ay.com/fr/photo​s/therm​omètre-maux-de-tête-la-
     convolutional neural network model for the prediction of chemical reactivity               doule​ur-15391​91/. Accessed 30 Dec 2019
127. Xu K, Hu W, Leskovec J, Jegelka S (2019) How powerful are graph neural                153. Picture - Rose Graphic Flower. https​://pixab​ay.com/vecto​rs/rose-graph​ic-
     networks? pp 1–16                                                                          flowe​r-deco-39857​6/. Accessed 31 Dec 2019
128. Battaglia PW, Hamrick JB, Bapst V, Sanchez-Gonzalez A, Zambaldi V, Malinow-           154. Picture - Red contact lens. https​://unspl​ash.com/photo​s/R5CX8​XDQLV​0.
     ski M, et al. Relational inductive biases, deep learning, and graph networks.              Accessed 14 Jul 2020
     2018;1–40                                                                             155. Picture - Insulin. https​://www.flick​r.com/photo​s/10264​2344@N02/10083​
129. Hassan M, Brown RD, Varma-OBrien S, Rogers D (2006) Cheminformat-                          63305​3/. Accessed 26 Dec 2019
     ics analysis and learning in a data pipelining environment. Mol Divers.               156. Picture-CyclosporinA.https​://pubch​em.ncbi.nlm.nih.gov/compo​und/Cyclo​
     10(3):283–299                                                                              spori​n-A#secti​on=2D-Struc​ture. Accessed 6 Dec 2019
130. Todeschini R, Consonni V (2007) Methods and principles in medicinal chem-             157. Picture - Milk Bottle. https​://pixab​ay.com/vecto​rs/milk-bottl​e-glass​-dairy​
     istry. pp 438–438                                                                          -break​fast-20128​00/. Accessed 26 Dec 2019
131. Chen H, Engkvist O, Wang Y, Olivecrona M, Blaschke T (2018) The rise of deep          158. Creative Commons—Attribution 3.0 Unported—CC BY 3.0. https​://creat​
     learning in drug discovery. Drug Discov Today. 23(6):1241–1250                             iveco​mmons​.org/licen​ses/by/3.0/. Accessed 5 Dec 2019
132. Sanchez-Lengeling B, Aspuru-Guzik A (2018) Inverse molecular design using
     machine learning: generative models for matter engineering. Science.
     361(6400):360–365                                                                     Publisher’s Note
133. Senior AW, Evans R, Jumper J, Kirkpatrick J, Sifre L, Green T et al (2020)            Springer Nature remains neutral with regard to jurisdictional claims in pub-
     Improved protein structure prediction using potentials from deep learn-               lished maps and institutional affiliations.
     ing. Nature 577(7792):706–710
