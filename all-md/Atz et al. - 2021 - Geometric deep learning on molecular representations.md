                                                               Geometric Deep Learning on Molecular Representations
                                                                                 Kenneth Atz1,† , Francesca Grisoni2,1,†∗ , Gisbert Schneider1,3∗
                                                        1 ETH Zurich, Dept. Chemistry and Applied Biosciences, RETHINK, Vladimir-Prelog-Weg 4, 8093 Zurich, Switzerland.
                                                        2 Eindhoven University of Technology, Dept. Biomedical Engineering, Groene Loper 7, 5612AZ Eindhoven, Netherlands.
                                                                    3 ETH Singapore SEC Ltd, 1 CREATE Way, #06-01 CREATE Tower, Singapore, Singapore.

                                                                                          † these authors contributed equally to this work
                                                                                                 *f.grisoni@tue.nl, gisbert@ethz.ch

                                                                                                            Abstract
                                                         Geometric deep learning (GDL), which is based on neural network architectures that incorporate and process
                                                         symmetry information, has emerged as a recent paradigm in artificial intelligence. GDL bears particular
                                                         promise in molecular modeling applications, in which various molecular representations with different symme-
                                                         try properties and levels of abstraction exist. This review provides a structured and harmonized overview of
                                                         molecular GDL, highlighting its applications in drug discovery, chemical synthesis prediction, and quantum




arXiv:2107.12375v4 [physics.chem-ph] 31 Dec 2021
                                                         chemistry. Emphasis is placed on the relevance of the learned molecular features and their complementar-
                                                         ity to well-established molecular descriptors. This review provides an overview of current challenges and
                                                         opportunities, and presents a forecast of the future of GDL for molecular sciences.

                                                   1   Introduction                                                     a        O               b
                                                   Recent advances in deep learning, which is an instance
                                                                                                                                       OH
                                                   of artificial intelligence (AI) based on neural networks
                                                   [1, 2], have led to numerous applications in the molec-                   N
                                                   ular sciences, e.g., in drug discovery [3, 4], quantum
                                                   chemistry [5], and structural biology [6, 7]. Two charac-                     S
                                                   teristics of deep learning render it particularly promis-
                                                   ing when applied to molecules. First, deep learning                 c
                                                   methods can cope with "unstructured" data represen-                     CC1(C)[C@H](C(O)=O)N2[C@@H](CC2)S1
                                                   tations, such as text sequences [8, 9], speech signals [10,
                                                   11], images [12–14], and graphs [15, 16]. This ability
                                                   is particularly useful for molecular systems, for which             d                            e
                                                   chemists have developed many models (i.e., "molecu-
                                                   lar representations") that capture molecular properties
                                                   at varying levels of abstraction (Figure 1). The sec-
                                                   ond key characteristic is that deep learning can per-
                                                   form feature extraction (or feature learning) from the
                                                   input data, that is, produce data-driven features from
                                                   the input data without the need for manual interven-
                                                   tion. These two characteristics are promising for deep
                                                   learning as a complement to “classical” machine learning          Figure 1: Exemplary molecular representations for a
                                                   applications (e.g., Quantitative Structure-Activity Re-           selected molecule (i.e., the penam substructure of peni-
                                                   lationship [QSAR]), in which molecular features (i.e.,            cillin)
                                                   "molecular descriptors" [17]) are encoded a priori with           a. Two-dimensional (2D) depiction (Kekulé structure).
                                                   rule-based algorithms. The capability to learn from un-           b. Molecular graph (2D), composed of vertices (atoms)
                                                   structured data and obtain data-driven molecular fea-             and edges (bonds).
                                                   tures has led to unprecedented applications of AI in the          c. SMILES string [20], in which atom type, bond type
                                                   molecular sciences.                                               and connectivity are specified by alphanumerical char-
                                                       One of the most promising advances in deep learn-             acters.
                                                   ing is geometric deep learning (GDL). Geometric deep              d. Three-dimensional (3D) graph, composed of vertices
                                                   learning is an umbrella term encompassing emerging                (atoms), their position (x, y, z coordinates) in 3D space,
                                                   techniques which generalize neural networks to Eu-                and edges (bonds).
                                                   clidean and non-Euclidean domains, such as graphs,                e. Molecular surface represented as a mesh colored ac-
                                                   manifolds, meshes, or string representations [15]. In             cording to the respective atom types.
                                                   general, GDL encompasses approaches that incorpo-
                                                   rate a geometric prior, i.e., information on the structure            The aim of this review is to (i) provide a structured
                                                   space and symmetry properties of the input variables.             and harmonized overview of the applications of GDL
                                                   Such a geometric prior is leveraged to improve the qual-          on molecular systems, (ii) delineate the main research
                                                   ity of the information captured by the model. Although            directions in the field, and (iii) provide a forecast of
                                                   GDL has been increasingly applied to molecular mod-               the future impact of GDL. Three fields of application
                                                   eling [5, 18, 19], its full potential in the field is still       are highlighted, namely drug discovery, quantum chem-
                                                   untapped.                                                         istry, and computer-aided synthesis planning (CASP),


                                                                                                                 1
with particular attention to the data-driven molecular X . For instance, many molecular descriptors are invari-
features learned by GDL methods. A glossary of se- ant to the rotation and translation of the molecular rep-
lected terms can be found in Box 1.                         resentation by design [17], e.g., the Moriguchi octanol-
                                                            water partitioning coefficient [27], which relies only on
2 Principles of geometric deep learning                     the occurrence of specific molecular substructures for
                                                            calculation. The symmetry properties of molecular fea-
The term geometric deep learning was coined in 2017 tures extracted by a neural network depend on both the
[15]. Although GDL was originally used for methods symmetry properties of the input molecular representa-
applied to non-Euclidean data [15], it now extends to tion and of the utilized neural network.
all deep learning methods that incorporate geometric            Many relevant molecular properties (e.g., equilib-
priors [21], that is, information about the structure and   rium   energies, atomic charges, or physicochemical prop-
symmetry of the system of interest. Symmetry is a cru-      erties  such as permeability, lipophilicity or solubility)
cial concept in GDL, as it encompasses the properties of    are  invariant   to certain symmetry operations (Box 2).
the system with respect to manipulations (transforma-       In many     tasks  in chemistry, it is thus desirable to de-
tions), such as translation, reflection, rotation, scaling, sign  neural  networks   that transform equivariantly under
or permutation (Box 2).                                     the actions   of pre-defined  symmetry groups. Exceptions
    Symmetry is often recast in terms of invariance and     occur   if the  targeted  property  changes upon a symme-
equivariance to express the behavior of any mathemati-      try transformation      of the molecules  (e.g., chiral prop-
cal function with respect to a transformation T (e.g. ro-   erties  which   change  under  inversion of the molecule, or
tation, translation, reflection or permutation) of an act-  vector   properties   which  change   under  rotation of the
ing symmetry group [22]. Here, the mathematical func-       molecule).     In such  cases,  the inductive bias (learning
tion is a neural network F applied to a given molecular bias) of equivariant neural networks would not allow for
input X . F(X ) can therein transform equivariantly, the differentiation of symmetry-transformed molecules.
invariantly or neither with respect to T , as described         While neural networks can be considered as uni-
below:                                                      versal function approximators [28], incorporating prior
                                                            knowledge such as reasonable geometric information
    • Equivariance. A neural network F applied to (geometric priors) has evolved as a core design principle
       an input X is equivariant to a transformation T of neural network modeling [21]. By incorporating geo-
       if the transformation of the input X commutes metric priors, GDL allows to increase the quality of the
       with the transformation of F(X ), via a trans- model and bypasses several bottlenecks related to the
       formation T 0 of the same symmetry group, such need to force the data into Euclidean geometries (e.g.,
       that: F(T (X )) = T 0 F(X ). Neural networks are by feature engineering). Moreover, GDL provides novel
       therefore equivariant to the actions of a symmetry modeling opportunities, such as data augmentation in
       group on their inputs if and only if each layer of low data regimes [29, 30].
       the network “equivalently" transforms under any
       transformation of that group.                        3 Molecular GDL
    • Invariance. Invariance is a special case of equiv-
                                                           The application of GDL to molecular systems is chal-
      ariance, where F(X ) is invariant to T if T 0 is the
                                                           lenging, in part because there are multiple valid ways of
      trivial group action (i.e., identity): F(T (X )) =
                                                           representing the same molecular entity. Molecular rep-
      T 0 F(X ) = F(X ).
                                                           resentations1 can be categorized based on their different
    • F(X ) is neither equivariant nor invariant to T levels of abstraction and the physicochemical and geo-
      when the transformation of the input X does metrical aspects they capture. Importantly, all of these
      not commute with the transformation of F(X ): representations are models of the same reality and are
      F(T (X )) 6= T 0 F(X ).                              thus "suitable for some purposes, not for others" [60].
                                                           GDL provides the opportunity to experiment with dif-
    The symmetry properties of a neural network archi- ferent representations of the same molecule and lever-
tecture vary depending on the network type and the ages their intrinsic geometrical features to increase the
symmetry group of interest and are individually dis- quality of the model. Moreover, GDL has repeatedly
cussed in the following sections. Readers can find an proven useful in providing insights into relevant molecu-
in-depth treatment of equivariance and group equivari- lar properties for the task at hand, thanks to its feature
ant layers in neural networks elsewhere [23–26].           extraction (feature learning) capabilities. In the follow-
    The concept of equivariance and invariance can also ing sections, we delineate the most prevalent molecular
be used in reference to the molecular features obtained GDL approaches and their applications in chemistry,
from a given molecular representation (X ), depending grouped according to the respective molecular represen-
on their behaviour when a transformation is applied to tations used for deep learning: molecular graphs, grids,
                                                           strings, and surfaces.

   1 Note that in this review the term "representation" is used solely to denote human-made models of molecules (e.g., molecular

graphs, 3D conformers, SMILES strings). To avoid confusion with other usages of the word "representation" in deep learning, we
will use the term "feature" whenever referring to any numerical description of molecules, obtained either with rule-based algorithms
(molecular descriptors) or learned (extracted) by neural networks.


                                                                 2
      Box 1: Glossary of selected terms
      CoMFA and CoMSIA. Comparative Molecular Field Analysis (CoMFA) [31] and Comparative Molecu-
      lar Similarity Indices Analysis (CoMSIA) [32] are popular 3D QSAR methods developed in the 1980s and
      1990s, in which three-dimensional grids are used to capture the distributions of molecular features (e.g.,
      steric, hydrophobic, and electrostatic properties). The obtained molecular descriptors serve as inputs to
      a regression model for quantitative bioactivity prediction.
      Convolution. Operation within a neural network that transforms a feature space into a new feature
      space and thereby captures the local information found in the data. Convolutions were first introduced
      for pixels in images [33, 34] but the term "convolution" is now used for neural network architectures
      covering a variety of data structures such as graphs, point clouds, spheres, grids, or manifolds.
      Density Functional Theory (DFT). A quantum mechanical modeling approach used to investigate
      the electronic structure of molecules.
      Data augmentation. Artificial increase of the data volume available for model training, often achieved
      by leveraging symmetrical properties of the input data which are not captured by the model (e.g., rotation
      or permutation).
      Feature. An individually measurable or computationally obtainable characteristic of a given sample
      (e.g., molecule), in the form of a scalar. In this review, the term refers to a numeric value characterizing
      a molecule. Such molecular features can be computed with rule-based algorithms ("molecular descrip-
      tors") or generated automatically by deep learning from a molecular representation ("hidden" or "learned"
      features).
      Geometric prior. An inductive bias incorporating information on the symmetric nature of the system
      of interest into the neural network architecture. Also known as symmetry prior.
      Inductive bias. Set of assumptions that a learning algorithm (e.g., a neural network) uses to learn the
      target function and to make predictions on previously unseen data points.
      One-hot encoding. Method for representing categorical variables as numerical arrays by obtaining a
      binary variable (0, 1) for each category. It is often used to convert sequences (e.g., SMILES strings) into
      numerical matrices, suitable as inputs and/or outputs of deep learning models (e.g., chemical language
      models).
      Quantitative Structure-Activity Relationship (QSAR). Machine learning techniques aimed at find-
      ing an empirical relationship between the molecular structure (usually encoded as molecular descriptors)
      and experimentally determined molecular properties, such as pharmacological activity or toxicity.
      Reinforcement learning. A technique used to steer the output of a machine learning algorithm toward
      user-defined regions of optimality via a predefined reward function [35].
      Transfer learning. Transfer of knowledge from an existing deep learning model to a related task for
      which fewer training samples are available [36].
      Unstructured data. Data that are not arranged as vectors of (typically handcrafted) features. Examples
      of unstructured data include graphs, images, and meshes. Molecular representations are typically unstruc-
      tured, whereas numerical molecular descriptors (e.g., molecular properties, molecular "fingerprints") are
      examples of structured data.
      Voxel. Element of a regularly spaced, 3D grid (equivalent to a pixel in 2D space).



3.1     Learning on molecular graphs                           ments (Figure 2a, [63, 64]). Different architectures of
                                                               GNNs have been introduced [65], the most popular of
3.1.1     Molecular graphs
                                                               which fall under the umbrella term of message passing
Graphs are among the most intuitive ways to represent          neural networks [5, 66, 67]. Such networks iteratively
molecular structures [62]. Any molecule can be thought         update the vertex features of the l -th network layer
of as a mathematical graph G = (V, E), whose vertices          (vli → vl+1
                                                                         i ) via graph convolutional operations, em-
(vi ∈ V) represent atoms, and whose edges (ei,j ∈ E)           ploying at least two learnable functions ψ and φ, and a
constitute their connection (Figure 3.1). In many deep         local permutation-invariant  aggregation operator (e.g.,
learning applications, molecular graphs can be further
                                                                                 L
                                                               sum): vi = φ vi , j∈N (i) ψ vli , vlj .
                                                                        l+1        l
                                                                                                       
characterized by a set of vertex and edge features.                Since their introduction as a means to predict quan-
                                                               tum chemical properties of small molecules at the den-
3.1.2     Graph neural networks                                sity functional theory (DFT) level [5], GNNs have found
Deep learning methods devoted to handling graphs as            many applications in quantum chemistry [68–72], drug
input are commonly referred to as graph neural net-            discovery [37, 73, 74], CASP [75], and molecular prop-
works (GNNs). When applied to molecules, GNNs al-              erty prediction [76, 77]. When applied to quantum
low for feature extraction by progressively aggregating        chemistry tasks, GNNs often use E(3)-invariant 3D in-
information from atoms and their molecular environ-            formation by including radial and angular information


                                                           3
Table 1: Summary of selected geometric deep learning (GDL) approaches for molecular modeling. For each ap-
proach, the utilized molecular representation(s) and selected applications are reported. 1D, one-dimensional; 2D,
two-dimensional; 3D, three-dimensional.
 GDL approach              Molecular representation(s) Applications
 Graph neural networks     2D and 3D molecular graph, and           Molecular property prediction in drug dis-
 (GNNs)                    3D point cloud.                          covery [37, 38] and in quantum chemistry
                                                                    for energies [39–41], forces [41–43] and wave-
                                                                    functions [44], CASP [45, 46], and generative
                                                                    molecular design [47, 48].
 3D       convolutional    3D grid.                                 Structure-based drug design and property pre-
 neural networks (3D                                                diction [49, 50].
 CNNs)
 Mesh     convolutional    Surface (mesh) encoded as a 2D           Protein-protein interaction prediction and
 neural       networks     grid or 3D graph.                        ligand-pocket fingerprinting [18].
 (geodesic CNNs or 3D
 GNNs)
 Recurrent neural net-     String notation (1D grid).               Generative molecular design [19, 51], synthe-
 works (RNNs)                                                       sis planning [52], protein structure prediction
                                                                    [53] and prediction of properties in drug dis-
                                                                    covery [54, 55].
 Transformers              String notation encoded as a             Synthesis planning [56], prediction of reaction
                           graph.                                   yields [57], generative molecular design [58],
                                                                    prediction of properties in drug discovery [59],
                                                                    and protein structure prediction [6, 7].


into the edge features of the graph [43, 68, 69, 72, 78],       3.1.3   Equivariant message passing
thereby improving the prediction accuracy of quantum
                                                                A recent area of development of graph-based meth-
chemical forces and energies for equilibrium and non-
                                                                ods are SE(3)- and E(3)-equivariant GNNs (equivariant
equilibrium molecular conformations, as in the case of
                                                                message passing networks) which deal with the absolute
SchNet [79, 80] and PaiNN [43]. SchNet-like architec-
                                                                coordinate systems of 3D graphs [94, 95] (Figure 2b).
tures were used to predict quantum mechanical wave-
                                                                Thus, these networks may be particularly well-suited to
functions in the form of Hartree-Fock and DFT density
                                                                be applied to 3D molecular representations. Such net-
matrices [81], and differences in quantum properties ob-
                                                                works exploit Euclidean symmetries of the system (Box
tained by DFT and coupled cluster level-of-theory cal-
                                                                2).
culations [82].
                                                                    3D molecular graphs G3D = (V, E, R), in addition to
    GNNs for molecular property prediction have been
                                                                their vertex and edge features (vi ∈ V and eij ∈ E, re-
shown to outperform human-engineered molecular de-
                                                                spectively), also encode information on the vertex posi-
scriptors for several biologically relevant properties
                                                                tion in a 3D coordinate system (ri ∈ R). By employing
[83]. Although including 3D information into molec-
                                                                E(3)- [41] and SE(3)-equivariant [94] convolutions, such
ular graphs generally improved the prediction of drug-
                                                                networks have shown high accuracy for predicting sev-
relevant properties, no marked difference was observed
                                                                eral quantum chemical properties such as energies [39,
between using a single or multiple molecular conform-
                                                                40, 42, 43, 96–98], interatomic potentials for molecular
ers for network training [84]. Because of their natural
                                                                dynamics simulations [41, 42, 99], and wave-functions
connection with molecular representations, GNNs seem
                                                                [44]. SE(3) equivariant neural networks do not com-
particularly suitable in the context of explainable AI
                                                                mute with reflections of the input (i.e. non-equivariant
(XAI) [85], where they have been used to interpret mod-
                                                                to reflections), and thereby enable SE(3) equivariant
els predicting molecular properties of preclinical rele-
                                                                models to distinguish between stereoisomers of chiral
vance [38] and quantum chemical properties [86].
                                                                molecules including enantiomers [94]. E(3) equivariant
    GNNs have been used for de novo molecule genera-
                                                                neural networks on the other side transform equivari-
tion [47, 87–89], for example by performing vertex and
                                                                antly with refelctions, which allows E(3) equivariant
edge addition from an initial vertex [87] (Figure 2b).
                                                                models only to distinguish between diastereomers and
GNNs have also been combined with variational au-
                                                                not eneantiomers. SE(3) neural networks are compu-
toencoders [48, 88–90] and reinforcement learning [47,
                                                                tationally expensive due to their use of spherical har-
91, 92]. Finally, GNNs have been applied to CASP [45,
                                                                monics [100] and Wigner D-functions [101] to com-
75, 93]; however, the current approaches are limited to
                                                                pute learnable weight kernels. E(3)-equivariant neu-
reactions in which one bond is removed between the
                                                                ral networks are computationally more efficient and
products and the reactants.
                                                                have shown to perform equal to, or better than, SE(3)-
                                                                equivariant networks, e.g., for the modeling of quantum



                                                            4
   Box 2: Euclidean symmetries in molecular systems
   Molecular systems (and three-dimensional representations thereof) can be considered as objects in Eu-
   clidean space. In such a space, one can apply several symmetry operations (transformations) that are (i)
   performed with respect to three symmetry elements (i.e., line, plane, point), and (ii) rigid, that is, they
   preserve the Euclidean distance between all pairs of atoms (i.e., isometry). The Euclidean transformations
   are as follows:
       • Rotation. Movement of an object with respect to the radial orientation to a given point.
       • Translation. Movement of every point of an object by the same distance in a given direction.
      • Reflection. Mapping of an object to itself through a point (inversion), a line or a plane (mirroring).
   All three transformations and their arbitrary finite combinations are included in the Euclidean group
   [E(3)]. The special Euclidean group [SE(3)] comprises only translations and rotations.
   Molecules are always symmetric in the SE(3) group, i.e., their intrinsic properties (e.g., biological and
   physicochemical properties, and equilibrium energy) are invariant to coordinate rotation and translation,
   and combinations thereof. Several molecules are chiral, that is, some of their (chiral) properties depend on
   the absolute configuration of their stereogenic centers, and are thus non-invariant to molecule reflection.
   Chirality plays a key role in chemical biology; relevant examples of chiral molecules are DNA, and several
   drugs whose enantiomers exhibit markedly different pharmacological and toxicological properties [61].




                                                   original




                              rotation                               translation




                       reflection (inversion)                  reflection (mirroring)



chemical properties and dynamic systems [41]. Equiv-     cial adjacency, where (i) the vertices have a fixed or-
ariant message passing networks have been applied to     dering that is defined by the spatial dimensions of the
predict the quantum mechanical wave-function of nu-      grid, and (ii) each vertex has an identical number of ad-
clei and electron-based representations in an end-to-    jacent edges and is therefore indistinguishable from all
end fashion [102–104]. However, such networks are cur-   other vertices structure-wise [21]. These two properties
rently limited to small molecular systems because of the render local convolutions applied to a grid inherently
large size of the learned matrices, which scale quadrat- permutation invariant, and provide a strong geometric
ically with the number of electrons in the system.       prior for translation invariance (e.g. by weight sharing
                                                         in convolutions). These grid properties have critically
3.2 Learning on grids                                    determined the success of convolutional neural networks
                                                         (CNNs), e.g., in computer vision [33, 34], natural lan-
Grids capture the properties of a system at regularly guage processing [9, 105], and speech recognition [10,
spaced intervals. Based on the number of dimensions in- 11].
cluded in the system, grids can be 1D (e.g., sequences),
2D (e.g., RGB images), 3D (e.g., cubic lattices), or
higher-dimensional. Grids are defined by a Euclidean
geometry and can be considered as a graph with a spe-


                                                           5
a            Feature labeling                   Feature updates                  Aggregation         Molecular property

                                                message passing

                                                                                                      Atomic property




                                                                                                       Bond property




b            Feature labeling                   Feature updates                  Aggregation         Molecular property


                                         equivariant message passing


                                                                                                     Atomic property




Figure 2: Deep learning on molecular graphs.
a. Message passing graph neural networks applied to two-dimensional (2D) molecular graphs: 2D molecular
graph G = (V, E) with its labeled vertex (atom) features (vi ∈ Rdv ), and edge (bond) features (eij ∈ Rde ).
Vertex features are updated by iterative message passing for a defined number of time steps T across each pair
of vertices vi and vj , connected via an edge ej,i . After the last message passing convolution, the final vertex vti
can be (i) mapped to a bond (yij ) or atom (yi ) property, or (ii) aggregated to form molecular features (that can
be mapped to a molecular property y).
b. E(3)-equivariant message passing graph neural networks applied to three-dimensional (3D) molecular graphs:
3D graphs G3 = (V, E, R) that are labeled with atom features (vi ∈ Rdv ), their absolute coordinates in 3D
space (ri ∈ R3 ) and their edge features (eij ∈ Rde ). Iterative spherical convolutions are used to obtain data-
driven atomic features (vti ), which can be mapped to atomic properties or aggregated, and mapped to molecular
properties (yi and y, respectively).


3.2.1   Molecular grids                                          3.3   Learning on molecular surfaces
Molecules can be represented as grids in different ways.         Molecular surfaces can be defined by the surface en-
2D grids (e.g., molecular structure drawings) are gener-         closing the 3D structure of a molecule at a certain
ally more useful for visualization rather than prediction,       distance from each atom center. Each point on such
with few exceptions [106]. Analogous with some popu-             a continuous surface can be further characterized by
lar pre-deep learning approaches, for example Compar-            its chemical (e.g., hydrophobic, electrostatic) and ge-
ative molecular field analysis (CoMFA) [31], and com-            ometric features (e.g., local shape, curvature). From
parative molecular similarity indices analysis (CoM-             a geometrical perspective, molecular surfaces are con-
SIA) [32], 3D grids are often used to capture the spa-           sidered as 3D meshes, i.e., a set of polygons (faces)
tial distribution of the properties within one (or more)         that describe how the mesh coordinates exist in the 3D
molecular conformer. Such representations are then               space [111]. Their vertices can be represented by a 2D
used as inputs to the 3D CNNs. 3D CNNs are char-                 grid structure (where four vertices on the mesh define
acterized by a greater resource efficiency than equiv-           a pixel) or by a 3D graph structure. The grid- and
ariant GNNs, which until now have mainly been ap-                graph-based structures of meshes enable applications
plied to molecules with fewer than approximately 1000            of 2D CNNs, geodesic CNNs and GNNs to learn on
atoms. Thus, 3D CNNs have often been the method of               mesh-based molecular surfaces. Recently, geodesic (2D)
choice when the protein structure has to be considered,          CNNs have been applied to learn on mesh-based repre-
e.g., for protein-ligand binding affinity prediction [49,        sentations of protein surfaces to predict protein-protein
50, 107–109], or active site recognition [110].                  interactions and recognize corresponding binding sites
                                                                 [18]. This approach generated data-driven fingerprints
                                                                 that are relevant for specific biomolecular interactions.
                                                                 Approaches like 2D CNNs applied to meshes come with


                                                             6
certain limitations, such as the need for rotational data and/or outputs. The most common algorithms for
augmentation (due to their non-equivariance to rota- chemical language modeling are Recurrent neural net-
tions) and for enforcing a homogeneous mesh resolution works (RNNs) and Transformers:
(i.e., uniform spacing of all the points in the mesh).
                                                               • RNNs (Figure 3b) [126] are neural networks that
Recently introduced GNNs for mesh-based representa-
                                                                 process sequence data as Euclidean structures,
tions have been shown to incorporate rotational equiv-
                                                                 usually via one-hot-encoding. RNNs model a dy-
ariance into their network architecture and allow for
                                                                 namic system in which the hidden state (ht ) of
heterogeneous mesh resolution [112]. Such GNNs are
                                                                 the network at any t-th time point (i.e., at any t-
computationally efficient and have potential for mod-
                                                                 th position in the sequence) depends on both the
eling macromolecular structures; however, they have
                                                                 current observation (st ) and the previous hidden
not yet found applications to molecular systems. Other
                                                                 state (ht−1 ). RNNs can process sequence inputs
studies have used 3D voxel-based surface representa-
                                                                 of arbitrary lengths and provide outputs of arbi-
tions of (macro)molecules as inputs to 3D CNNs, e.g.,
                                                                 trary lengths. RNNs are often used in an "auto-
for protein-ligand affinity [113] and protein binding-site
                                                                 regressive" fashion, i.e., to predict the probability
[114] prediction.
                                                                 distribution over the next possible elements (to-
                                                                 kens) at the time step t + 1, given the current hid-
3.4 Learning on string representations                           den state (ht ) and the preceding portions of the
3.4.1 Molecular strings                                          sequence. Several RNN architectures have been
                                                                 proposed to solve the gradient vanishing or ex-
Molecules can be represented as molecular strings, i.e.,         ploding problems of "vanilla" RNNs [127, 128],
linear sequences of alphanumeric symbols. Molecu-                such as long short-term memory [105] and gated
lar strings were originally developed as manual cipher-          recurrent units [129].
ing tools to complement systematic chemical nomen-
clature [115, 116] and later became suitable for data          • Transformers (Figure 3c) process sequence data
storage and retrieval. Some of the most popular string-          as non-Euclidean structures, by encoding se-
based representations are the Wiswesser Line Notation            quences as either (i) a fully connected graph, or
[117], the Sybyl line notation [118], the International          (ii) a sequentially connected graph, where each
Chemical Identifier (InChI) [119], Hierarchical Editing          token is only connected to the previous tokens
Language for Macromolecules [120], and the Simplified            in the sequence. The former approach is of-
Molecular Input Line Entry System (SMILES) [20].                 ten used for feature extraction in general (e.g.,
    Each type of linear representation can be considered         in a Transformer-encoder), whereas the latter is
as a "chemical language." In fact, such notations pos-           employed for next-token prediction e.g. in a
sess a defined syntax, i.e., not all possible combinations       Transformer-decoder).       The positional informa-
of alphanumerical characters will lead to a “chemically          tion  of tokens   is usually  encoded by positional
valid” molecule. Furthermore, these notations possess            embedding    or  sinusoidal  positional encoding [8].
semantic properties: depending on how the elements               Transformers    combine  graph-like  processing  with
of the string are combined, the corresponding molecule           the  so-called  attention  layers.  Attention  layers
will have different physicochemical and biological prop-         allow Transformers to focus on ("pay attention
erties. These characteristics make it possible to extend         to") the perceived relevant tokens for each pre-
the deep learning methods developed for language and             diction. Transformers have been particularly suc-
sequence modeling to the analysis of molecular strings           cessful in sequence-to-sequence tasks, such as lan-
for "chemical language modeling" [121, 122].                     guage translation.
    SMILES strings – in which letters are used to              Extending early studies [19, 132, 133], RNNs for
represent atoms, and symbols and numbers are used next-token prediction have been routinely applied to
to encode bond types, connectivity, branching, and the de novo generation of molecules with desired bi-
stereochemistry (Figure 3a) – have become the most ological or physicochemical properties, in combination
frequently employed data representation method for with transfer [19, 134–136] or reinforcement learning
sequence-based deep learning [19, 52]. Whereas sev- [137, 138]. In this context, RNNs have shown re-
eral other string representations have been tested in markable capability to learn the SMILES syntax [19,
combination with deep learning, e.g., InChI [123], 134], and capture high-level molecular features ("se-
DeepSMILES [124], and self-referencing embedded mantics"), such as physicochemical [19, 134] and bio-
strings (SELFIES) [125], SMILES remains the de facto logical properties [132, 135, 136, 139]. In this context,
representation of choice for chemical language model- data augmentation based on SMILES randomization
ing [30]. The following text introduces the most promi- [133, 140] or bidirectional learning [141] have proven
nent chemical language modeling methods, along with to be efficient for improving the quality of the chemi-
selected examples of their application to chemistry.       cal language learned by RNNs. Most published studies
                                                    have used SMILES strings or derivative representations.
3.4.2   Chemical language models                    In a few studies, one-letter amino acid sequences were
Chemical language models are machine learning meth- employed for peptide design [51, 142–145]. RNNs have
ods that can handle molecular sequences as inputs also been applied to predict ligand–protein interactions
                                                    and the pharmacokinetic properties of drugs [54, 55],

                                                          7
a                                                                b   s               s         s                  s
        O
              OH N12[C@@H](CC1)SC(C)(C)[C@@H]2(C(O)=O)

    N              CC1(C)[C@H](C(O)=O)N2[C@@H](CC2)S1

                   O=C(O)C[C@@H]1N2[C@@H](CC2)SC1(C)(C)
        S
                                                                      s              s         s                 s

c           Sequence                     Graph             Feature labeling           Feature updates

                                     s             s                               residual attention blocks
                                               s       s
    s s s          s             s                                                                               s
                                           s
                                     s             s

Figure 3: Chemical language modeling.
a. SMILES strings, in which atom types are represented by their element symbols, and bond types and branching
are indicated by other predefined alphanumeric symbols. For each molecule, via the SMILES algorithm a string
of T symbols ("tokens") is obtained (s = {s1 , s2 , . . . , sT }), which encodes the molecular connectivity, herein
illustrated via the color that indicates the corresponding atomic position in the graph (left) and string (right).
A molecule can be encoded via different SMILES strings depending on the chosen starting atom. Three random
permutations incorporating identical molecular information are presented.
b. Recurrent neural networks, at any sequence position t, learn to predict the next token st+1 of a sequence s
given the current sequence ({s1 , s2 , . . . , st }) and hidden state ht .
c. Transformer-based language models, in which the input sequence is structured as a graph. Vertices are featur-
ized according to their token identity (e.g., via token embedding, vi ∈ Rdv ) and their position in the sequence
(e.g., via sinusoidal positional encoding, pi ∈ Rdv ). During transformer learning, the vertices are updated via
residual attention blocks. After passing T attention layers, an individual feature representation sTt for each token
is obtained.

protein secondary structure [53, 146], and the tempo-            for property prediction in low-data regimes [157]. Fur-
ral evolution of molecular trajectories [147]. RNNs have         thermore, Transformers have recently been combined
been applied for molecular feature extraction [148, 149],        with E(3) and SE(3) equivariant layers to learn the 3D
showing that the learned features outperformed both              structures of proteins from their amino-acid sequence
traditional molecular descriptors and graph-convolution          [6, 7]. These equivariant Transformers achieve state-of-
methods for virtual screening and property prediction            the-art performance in protein structure prediction.
[148]. The Fréchet ChemNet distance [150], which is                  Other deep learning approaches have relied on
based on the physicochemical and biological features             string-based representations for de novo design, e.g.,
learned by an RNN model, has become the de facto                 conditional generative adversarial networks [158–160]
reference method to capture molecular similarity in this         and variational autoencoders [161, 162]. Most of these
context.                                                         models, however, have limited or equivalent ability to
    Molecular Transformers have been applied to CASP,            automatically learn SMILES syntax, as compared to
which can be cast as a sequence-to-sequence translation          RNNs. 1D CNNs [163, 164] and self-attention networks
task, in which the string representations of the reactants       [165–167] have been used with SMILES for property
are mapped to those of the corresponding product, or             prediction. Recently, deep learning on amino acid se-
vice versa. Since their initial applications [56], Trans-        quences for property prediction was shown to perform
formers have been employed to predict multi-step syn-            on par with approaches based on human-engineered fea-
theses [151], regio- and stereoselective reactions [152],        tures [168].
enzymatic reaction outcomes [153], and reaction yields
and classes [57, 154]. Recently, Transformers have been          4   Conclusions and outlook
applied to molecular property prediction [59, 155] and
optimization [156]. Transformers have also been used             Geometric deep learning in chemistry has allowed re-
for de novo molecule design by learning to translate the         searchers to leverage the symmetries of different un-
target protein sequence into SMILES strings of the cor-          structured molecular representations, resulting in a
responding ligands [58]. Representations learned from            greater flexibility and versatility of the available com-
SMILES strings by Transformers have shown promise                putational models for molecular structure generation


                                                             8
   Box 3: Structure-activity landscape modeling with geometric deep learning
   This worked example shows how geometric deep learning (GDL) can be used to interpret the structure-
   activity landscape learned by a trained model. Starting from a publicly available molecular dataset
   containing estrogen receptor binding information [130], we trained an E(3)-equivariant graph neural
   network (six hidden layers, 128 hidden neurons per layer) and analyzed the learned features and their
   relationship to ligand binding to the estrogen receptor. The figure shows an analysis of the learned
   molecular features (third hidden layer, analyzed via principal component analysis; the first two principal
   components are shown), and how these features relate to the density of active and inactive molecules in
   the chemical space. The network successfully separated the molecules based on both their experimental
   bioactivity and their structural features (e.g., atom scaffolds [131]) and might offer novel opportunities
   for explainable AI with GDL.

                                                          ..
            HO                                                                       ..
                             F
                                                                                                        HO
                                 OH                                                                              S
                                                                                                                          OH
                         O
        N
                O



                                                                                                             O
                                                                                                   HO
                    HO

                             S        OH                                                                             OH


                             O
            N
                                           low density                              high density
                    O                        of actives                             of actives
                                                               Atom scaffold




and property prediction. Such approaches represent                 for 3D representations of large molecular systems, due
a valid alternative to classical chemoinformatics ap-              to (i) their ability to capture information at a user-
proaches that are based on molecular descriptors or                defined resolution (voxel density) and (ii) the Euclidean
other human-engineered features. For modeling tasks                structure of the input grid.
that are usually characterized by the need for highly                  Finally, molecular surfaces are currently at the fore-
engineered rules (e.g., chemical transformations for de            front of GDL. We expect many interesting applications
novo design, and reactive site specification for CASP),            of GDL on molecular surfaces in the near future.
the benefits of GDL have been consistently shown. In                   To further the application and impact of GDL in
published applications of GDL, each molecular repre-               chemistry, an evaluation of the optimal trade-off be-
sentation has shown characteristic strengths and weak-             tween algorithmic complexity, performance, and model
nesses.                                                            interpretability will be required. These aspects are cru-
    Molecular strings, like SMILES, have proven partic-            cial for reconciling the “two QSARs” [170] and connect
ularly suited for generative deep learning tasks, such as          computer science and chemistry communities. We en-
de novo design and CASP. This success may be due to                courage GDL practitioners to include aspects of inter-
the relatively easy syntax of such a chemical language,            pretability in their models (e.g., via XAI [85]) whenever
which facilitates next-token and sequence-to-sequence              possible and transparently communicate with domain
prediction. For molecular property prediction, SMILES              experts. The feedback from domain experts will also
strings could be limited due to their non-univocity.               be crucial to develop new "chemistry-aware" architec-
    Molecular graphs have shown particular usefulness              tures, and further the potential of molecular GDL for
for property prediction, partly because of their human             concrete prospective applications.
interpretability and ease of inclusion of desired edge                 The potential of GDL for molecular feature extrac-
and node features. The incorporation of 3D informa-                tion has not yet been fully explored. Several studies
tion (e.g., with equivariant message passing) is useful            have shown the benefits of learned representations com-
for quantum chemistry related modeling, whereas in                 pared to classical molecular descriptors, but in other
drug discovery applications, this approach has often               cases, GDL failed to live up to its promise in terms of
failed to clearly outbalance the increased complexity              superior learned features. Although there are several
of the model. E(3)-equivariant graph neural networks               benchmarks for evaluating machine learning models for
have also been applied for conformation-aware de novo              property prediction [171, 172] and molecule generation
design [169], but prospective experimental validation              [173, 174], at present, there is no such framework to en-
studies have not yet been published.                               able the systematic evaluation of the usefulness of data-
    Molecular grids have become the de facto standard              driven features learned by AI. Such benchmarks and


                                                               9
systematic studies are key to obtaining an unvarnished         6    Competing interest
assessment of deep representation learning. Moreover,
investigating the relationships between the learned fea-       G.S. declares a potential financial conflict of interest as
tures and the physicochemical and biological properties        co-founder of inSili.com LLC, Zurich, and in his role as
of the input molecules will augment the interpretability       scientific consultant to the pharmaceutical industry.
and applicability of GDL, e.g., to modeling structure-
function relationships like structure-activity landscapes      7    List of abbreviations
(Box 3).
    Compared to conventional QSAR approaches, in               AI: Artificial Intelligence
which the assessment of the applicability domain (i.e.,        CASP: Computer-aided Synthesis Planning
the region of the chemical space where model predic-           CNN: Convolutional Neural Network
                                                               DFT: Density Functional Theory
tions are considered reliable) has been routinely per-
                                                               E(3): Euclidean Symmetry Group
formed, contemporary GDL studies lack such an as-              GDL: Geometric Deep Learning
sessment. This systematic gap might constitute one of          GNN: Graph Neural Network
the limiting factors to the more widespread use of GDL         QSAR: Quantitative Structure-Activity Relationship
approaches for prospective studies, as it could lead to        RNN: Recurrent Neural Network
unreliable predictions, e.g., for molecules with different     SE(3): Special Euclidean Symmetry Group
mechanisms of action, functional groups, or physico-           SMILES: Simplified Molecular Input Line Entry Systems
chemical properties than the training data. In the fu-         XAI: Explainable Artificial Intelligence
ture, it will be necessary to devise “geometry-aware”          1D: One-dimensional
approaches for applicability domain assessment.                2D: Two-dimensional
    Another opportunity will be to leverage less ex-           3D: Three-dimensional
plored molecular representations for GDL. For instance,
the electronic structure of molecules has vast poten-          References
tial for tasks such as CASP, molecular property pre-
diction, and prediction of macromolecular interactions             1.   LeCun, Y., Bengio, Y. & Hinton, G. Deep learn-
(e.g. protein-protein interactions). Although accu-                     ing. Nature 521, 436–444 (2015).
rate statistical and quantum mechanical simulations are            2.   Schmidhuber, J. Deep learning in neural net-
computationally expensive, modern quantum machine                       works: An overview. Neural Networks 61, 85–117
learning models [175, 176] trained on large quantum                     (2015).
data collections [177–179] allow quantum information               3.   Gawehn, E., Hiss, J. A. & Schneider, G. Deep
to be accessed much faster with high accuracy. This                     learning in drug discovery. Molecular Informat-
aspect could enable quantum and electronic featuriza-                   ics 35, 3–14 (2016).
tion of extensive molecular datasets, to be used as input
molecular representations for the task of interest.                4.   Jiménez-Luna, J., Grisoni, F., Weskamp, N. &
    Deep learning can be applied to a multitude of bio-                 Schneider, G. Artificial intelligence in drug dis-
logical and chemical representations. The correspond-                   covery: Recent advances and future perspectives.
ing deep neural network models have the potential to                    Expert Opinion on Drug Discovery, 1–11 (2021).
augment human creativity, paving the way for new sci-              5.   Gilmer, J., Schoenholz, S. S., Riley, P. F.,
entific studies that were previously unfeasible. How-                   Vinyals, O. & Dahl, G. E. Neural message passing
ever, research has only explored the tip of the iceberg.                for quantum chemistry in International Confer-
One of the most significant catalysts for the integra-                  ence on Machine Learning (2017), 1263–1272.
tion of deep learning in molecular sciences may be the             6.   Jumper, J. et al. Highly accurate protein struc-
responsibility of academic institutions to foster interdis-             ture prediction with AlphaFold. Nature, 1–11
ciplinary collaboration, communication, and education.                  (2021).
Picking the "high hanging fruits" will only be possible
with a deep understanding of both chemistry and com-               7.   Baek, M. et al. Accurate prediction of protein
puter science, along with out-of-the-box thinking and                   structures and interactions using a three-track
collaborative creativity. In such a setting, we expect                  neural network. Science (2021).
molecular GDL to increase the understanding of molec-              8.   Vaswani, A. et al. Attention is all you need.
ular systems and biological phenomena.                                  Advances in Neural Information Processing Sys-
                                                                        tems, 5998–6008 (2017).
5   Acknowledgements                                               9.   Brown, T. B. et al. Language models are few-shot
                                                                        learners. arXiv:2005.14165 (2020).
This research was supported by the Swiss National Sci-
ence Foundation (SNSF, grant no. 205321_182176)                 10.     Hinton, G. et al. Deep neural networks for acous-
and the ETH RETHINK initiative.                                         tic modeling in speech recognition: The shared
                                                                        views of four research groups. IEEE Signal Pro-
                                                                        cessing Magazine 29, 82–97 (2012).




                                                          10
11.   Mikolov, T., Deoras, A., Povey, D., Burget, L. &         25.   Cohen, T. S., Geiger, M., Köhler, J. & Welling,
      Černocky, J. Strategies for training large scale               M. Spherical CNNs in International Conference
      neural network language models. 2011 IEEE                      on Learning Representations (2018).
      Workshop on Automatic Speech Recognition &               26.   Kondor, R. & Trivedi, S. On the generalization
      Understanding, 196–201 (2011).                                 of equivariance and convolution in neural net-
12.   Krizhevsky, A., Sutskever, I. & Hinton, G. E. Im-              works to the action of compact groups. Interna-
      agenet classification with deep convolutional neu-             tional Conference on Machine Learning, 2747–
      ral networks. Communications of the ACM 60,                    2755 (2018).
      84–90 (2017).                                            27.   Moriguchi, I., Hirono, S., Liu, Q., Nakagome, I.
13.   Farabet, C., Couprie, C., Najman, L. & LeCun,                  & Matsushita, Y. Simple method of calculating
      Y. Learning hierarchical features for scene label-             octanol/water partition coefficient. Chemical and
      ing. IEEE transactions on pattern analysis and                 pharmaceutical bulletin 40, 127–130 (1992).
      machine intelligence 35, 1915–1929 (2012).               28.   Cybenko, G. Approximation by superpositions of
14.   Tompson, J. J., Jain, A., LeCun, Y. & Bregler,                 a sigmoidal function. Mathematics of control, sig-
      C. Joint training of a convolutional network and               nals and systems 2, 303–314 (1989).
      a graphical model for human pose estimation.             29.   Tetko, I. V., Karpov, P., Van Deursen, R.
      Advances in Neural Information Processing Sys-                 & Godin, G. State-of-the-art augmented NLP
      tems, 1799–1807 (2014).                                        transformer models for direct and single-step
15.   Bronstein, M. M., Bruna, J., LeCun, Y., Szlam,                 retrosynthesis. Nature communications 11, 1–11
      A. & Vandergheynst, P. Geometric deep learn-                   (2020).
      ing: going beyond euclidean data. IEEE Signal            30.   Skinnider, M. A., Stacey, R. G., Wishart, D. S.
      Processing Magazine 34, 18–42 (2017).                          & Foster, L. J. Chemical language models enable
16.   Monti, F., Frasca, F., Eynard, D., Mannion,                    navigation in sparsely populated chemical space.
      D. & Bronstein, M. M. Fake news detection                      Nature Machine Intelligence, 1–12 (2021).
      on social media using geometric deep learning.           31.   Cramer, R. D., Patterson, D. E. & Bunce, J. D.
      arXiv:1902.06673 (2019).                                       Comparative molecular field analysis (CoMFA).
17.   Todeschini, R. & Consonni, V. Molecular descrip-               1. Effect of shape on binding of steroids to car-
      tors for chemoinformatics: volume I: alphabetical              rier proteins. Journal of the American Chemical
      listing/volume II: appendices, references (John                Society 110, 5959–5967 (1988).
      Wiley & Sons, 2009).                                     32.   Klebe, G. Comparative molecular similarity in-
18.   Gainza, P. et al. Deciphering interaction finger-              dices analysis: CoMSIA. 3D QSAR in drug de-
      prints from protein molecular surfaces using ge-               sign, 87–104 (1998).
      ometric deep learning. Nature Methods 17, 184–           33.   LeCun, Y., Bengio, Y., et al. Convolutional net-
      192 (2020).                                                    works for images, speech, and time series. The
19.   Segler, M. H., Kogej, T., Tyrchan, C. & Waller,                handbook of brain theory and neural networks
      M. P. Generating focused molecule libraries for                3361, 1995 (1995).
      drug discovery with recurrent neural networks.           34.   LeCun, Y., Bottou, L., Bengio, Y. & Haffner,
      ACS Central Science 4, 120–131 (2018).                         P. Gradient-based learning applied to document
20.   Weininger, D. SMILES, a chemical language and                  recognition. Proceedings of the IEEE 86, 2278–
      information system. 1. Introduction to method-                 2324 (1998).
      ology and encoding rules. Journal of Chemical            35.   Sutton, R. S. & Barto, A. G. Reinforcement
      Information and Computer Sciences 28, 31–36                    learning: An introduction (MIT press, 2018).
      (1988).
                                                               36.   Pan, S. J. & Yang, Q. A survey on transfer learn-
21.   Bronstein, M. M., Bruna, J., Cohen, T.                         ing. IEEE Transactions on knowledge and data
      & Veličković, P. Geometric deep learning:                      engineering 22, 1345–1359 (2009).
      Grids, groups, graphs, geodesics, and gauges.
                                                               37.   Feinberg, E. N. et al. PotentialNet for molecu-
      arXiv:2104.13478 (2021).
                                                                     lar property prediction. ACS Central Science 4,
22.   Marsden, J. & Weinstein, A. Reduction of sym-                  1520–1530 (2018).
      plectic manifolds with symmetry. Reports on
                                                               38.   Jiménez-Luna, J., Skalic, M., Weskamp, N. &
      mathematical physics 5, 121–130 (1974).
                                                                     Schneider, G. Coloring molecules with explain-
23.   Cohen, T. S. & Welling, M. Group equivariant                   able artificial intelligence for preclinical relevance
      convolutional networks in Proceedings of the 33rd              assessment. Journal of Chemical Information and
      International Conference on International Con-                 Modeling 61, 1083–1094 (2021).
      ference on Machine Learning-Volume 48 (2016),
                                                               39.   Miller, B. K., Geiger, M., Smidt, T. E. & Noé,
      2990–2999.
                                                                     F. Relevance of rotationally equivariant con-
24.   Cohen, T. S. & Welling, M. Steerable cnns.                     volutions for predicting molecular properties.
      arXiv:1612.08498 (2016).                                       arXiv:2008.08461 (2020).


                                                          11
40.   Anderson, B., Hy, T. S. & Kondor, R. Cormorant:         54.   Wang, X. et al. Optimizing Pharmacoki-
      Covariant Molecular Neural Networks. Advances                 netic Property Prediction Based on Integrated
      in Neural Information Processing Systems 32,                  Datasets and a Deep Learning Approach. Jour-
      14537–14546 (2019).                                           nal of Chemical Information and Modeling 60,
41.   Satorras, V. G., Hoogeboom, E. & Welling,                     4603–4613 (2020).
      M. E (n) Equivariant Graph Neural Networks.             55.   Zheng, S., Li, Y., Chen, S., Xu, J. & Yang, Y.
      arXiv:2102.09844 (2021).                                      Predicting drug–protein interaction using quasi-
42.   Fuchs, F., Worrall, D., Fischer, V. & Welling,                visual question answering system. Nature Ma-
      M. SE (3)-Transformers: 3D Roto-Translation                   chine Intelligence 2, 134–140 (2020).
      Equivariant Attention Networks. Advances in             56.   Schwaller, P. et al. Molecular transformer: A
      Neural Information Processing Systems 33                      model for uncertainty-calibrated chemical reac-
      (2020).                                                       tion prediction. ACS Central Science 5, 1572–
43.   Schütt, K. T., Unke, O. T. & Gastegger, M.                    1583 (2019).
      Equivariant message passing for the prediction          57.   Schwaller, P., Vaucher, A. C., Laino, T. & Rey-
      of tensorial properties and molecular spectra.                mond, J.-L. Prediction of chemical reaction yields
      arXiv:2102.03150 (2021).                                      using deep learning. Machine Learning: Science
44.   Unke, O. T. et al. SE (3)-equivariant prediction              and Technology 2, 015016 (2021).
      of molecular wavefunctions and electronic densi-        58.   Grechishnikova, D. Transformer neural network
      ties. arXiv:2106.02347 (2021).                                for protein-specific de novo drug generation as a
45.   Coley, C. W. et al. A graph-convolutional neu-                machine translation problem. Scientific Reports
      ral network model for the prediction of chemical              11, 1–13 (2021).
      reactivity. Chemical Science 10, 370–377 (2019).        59.   Morris, P., St. Clair, R., Hahn, W. E. & Baren-
46.   Jin, W., Coley, C., Barzilay, R. & Jaakkola,                  holtz, E. Predicting Binding from Screening As-
      T. Predicting organic reaction outcomes with                  says with Transformer Network Embeddings.
      weisfeiler-lehman network. Advances in Neu-                   Journal of Chemical Information and Modeling
      ral Information Processing Systems, 2607–2616                 60, 4191–4199 (2020).
      (2017).                                                 60.   Hoffmann, R. & Laszlo, P. Representation in
47.   Zhou, Z., Kearnes, S., Li, L., Zare, R. N. & Riley,           chemistry. Angewandte Chemie International
      P. Optimization of molecules via deep reinforce-              Edition in English 30, 1–16 (1991).
      ment learning. Scientific Reports 9, 1–10 (2019).       61.   Nguyen, L. A., He, H. & Pham-Huy, C. Chi-
48.   Jin, W., Barzilay, R. & Jaakkola, T. Junction tree            ral drugs: an overview. International Journal of
      variational autoencoder for molecular graph gen-              Biomedical Science: IJBS 2, 85 (2006).
      eration in International Conference on Machine          62.   Kipf, T. N. & Welling, M. Semi-supervised clas-
      Learning (2018), 2323–2332.                                   sification with graph convolutional networks.
49.   Jiménez, J., Skalic, M., Martinez-Rosell, G. &                arXiv:1609.02907 (2016).
      De Fabritiis, G. K deep: Protein–ligand absolute        63.   Battaglia, P., Pascanu, R., Lai, M., Rezende,
      binding affinity prediction via 3d-convolutional              D. J., et al. Interaction Networks for Learn-
      neural networks. Journal of Chemical Informa-                 ing about Objects, Relations and Physics in Ad-
      tion and Modeling 58, 287–296 (2018).                         vances in Neural Information Processing Systems
50.   Ragoza, M., Hochuli, J., Idrobo, E., Sunseri, J.              (2016), 4502–4510.
      & Koes, D. R. Protein–ligand scoring with con-          64.   Battaglia, P. W. et al. Relational inductive
      volutional neural networks. Journal of Chemical               biases, deep learning, and graph networks.
      Information and Modeling 57, 942–957 (2017).                  arXiv:1806.01261 (2018).
51.   Grisoni, F. et al. Designing anticancer peptides        65.   Zhou, J. et al. Graph neural networks: A review
      by constructive machine learning. ChemMed-                    of methods and applications. AI Open 1, 57–81
      Chem 13, 1300–1302 (2018).                                    (2020).
52.   Schwaller, P., Gaudin, T., Lanyi, D., Bekas, C. &       66.   Geerts, F., Mazowiecki, F. & Pérez, G. A. Let’s
      Laino, T. Found in Translation: predicting out-               Agree to Degree: Comparing Graph Convolu-
      comes of complex organic chemistry reactions us-              tional Networks in the Message-Passing Frame-
      ing neural sequence-to-sequence models. Chemi-                work. arXiv:2004.02593 (2020).
      cal Science 9, 6091–6098 (2018).                        67.   Duvenaud, D. et al. Convolutional networks on
53.   Senior, A. W. et al. Protein structure prediction             graphs for learning molecular fingerprints in Pro-
      using multiple deep neural networks in the 13th               ceedings of the 28th International Conference on
      Critical Assessment of Protein Structure Predic-              Neural Information Processing Systems-Volume
      tion (CASP13). Proteins: Structure, Function,                 2 (2015), 2224–2232.
      and Bioinformatics 87, 1141–1148 (2019).



                                                         12
68.   Klicpera, J., Groß, J. & Günnemann, S. Direc-           82.   Bogojeski, M., Vogt-Maranto, L., Tuckerman,
      tional Message Passing for Molecular Graphs in                M. E., Müller, K.-R. & Burke, K. Quantum
      International Conference on Learning Represen-                chemical accuracy from density functional ap-
      tations (2019).                                               proximations via machine learning. Nature Com-
69.   Zhang, S., Liu, Y. & Xie, L. Molecular                        munications 11, 1–11 (2020).
      Mechanics-Driven Graph Neural Network with              83.   Yang, K. et al. Analyzing learned molecular rep-
      Multiplex Graph for Molecular Structures.                     resentations for property prediction. Journal of
      arXiv:2011.07457 (2020).                                      Chemical Information and Modeling 59, 3370–
70.   Withnall, M., Lindelöf, E., Engkvist, O. & Chen,              3388 (2019).
      H. Building attention and edge message pass-            84.   Axelrod, S. & Gomez-Bombarelli, R. Molecu-
      ing neural networks for bioactivity and physical–             lar machine learning with conformer ensembles.
      chemical property prediction. Journal of Chem-                arXiv:2012.08452 (2020).
      informatics 12, 1 (2020).                               85.   Jiménez-Luna, J., Grisoni, F. & Schneider, G.
71.   Tang, B. et al. A self-attention based message                Drug discovery with explainable artificial intel-
      passing neural network for predicting molecular               ligence. Nature Machine Intelligence 2, 573–584
      lipophilicity and aqueous solubility. Journal of              (2020).
      Cheminformatics 12, 1–9 (2020).                         86.   Schnake, T. et al. XAI for Graphs: Explaining
72.   Liu, Y. et al. Spherical message passing for 3d               Graph Neural Network Predictions by Identify-
      graph networks. arXiv:2102.05013 (2021).                      ing Relevant Walks. arXiv:2006.03589 (2020).
73.   Stokes, J. M. et al. A deep learning approach to        87.   Li, Y., Vinyals, O., Dyer, C., Pascanu, R. &
      antibiotic discovery. Cell 180, 688–702 (2020).               Battaglia, P. Learning deep generative models of
                                                                    graphs. arXiv:1803.03324 (2018).
74.   Torng, W. & Altman, R. B. Graph convolutional
      neural networks for predicting drug-target in-          88.   Simonovsky, M. & Komodakis, N. Graphvae: To-
      teractions. Journal of Chemical Information and               wards generation of small graphs using varia-
      Modeling 59, 4131–4149 (2019).                                tional autoencoders. International Conference on
                                                                    Artificial Neural Networks, 412–422 (2018).
75.   Somnath, V. R., Bunne, C., Coley, C. W.,
      Krause, A. & Barzilay, R. Learning                      89.   De Cao, N. & Kipf, T. MolGAN: An implicit
      Graph Models for Retrosynthesis Prediction.                   generative model for small molecular graphs.
      arXiv:2006.07038 (2020).                                      arXiv:1805.11973 (2018).
76.   Li, J., Cai, D. & He, X. Learning graph-level rep-      90.   Flam-Shepherd, D., Wu, T. C. & Aspuru-Guzik,
      resentation for drug discovery. arXiv:1709.03741              A. MPGVAE: Improved Generation of Small Or-
      (2017).                                                       ganic Molecules using Message Passing Neural
                                                                    Nets. Machine Learning: Science and Technology
77.   Liu, K. et al. Chemi-Net: a molecular graph con-
                                                                    (2021).
      volutional network for accurate drug property
      prediction. International Journal of Molecular          91.   You, J., Liu, B., Ying, Z., Pande, V. & Leskovec,
      Sciences 20, 3389 (2019).                                     J. Graph convolutional policy network for goal-
                                                                    directed molecular graph generation. Advances
78.   Unke, O. T. & Meuwly, M. PhysNet: a neural net-
                                                                    in Neural Information Processing Systems, 6410–
      work for predicting energies, forces, dipole mo-
                                                                    6421 (2018).
      ments, and partial charges. Journal of Chemical
      Theory and Computation 15, 3678–3693 (2019).            92.   Jin, W., Barzilay, R. & Jaakkola, T. Multi-
                                                                    objective molecule generation using interpretable
79.   Schütt, K. T., Sauceda, H. E., Kindermans, P.-J.,
                                                                    substructures. International Conference on Ma-
      Tkatchenko, A. & Müller, K.-R. SchNet–A deep
                                                                    chine Learning, 4849–4859 (2020).
      learning architecture for molecules and materials.
      The Journal of Chemical Physics 148, 241722             93.   Lei, T., Jin, W., Barzilay, R. & Jaakkola, T.
      (2018).                                                       Deriving neural architectures from sequence and
                                                                    graph kernels. arXiv:1705.09037 (2017).
80.   Schütt, K. T., Arbabzadah, F., Chmiela, S.,
      Müller, K. R. & Tkatchenko, A. Quantum-                 94.   Thomas, N. et al. Tensor field networks:
      chemical insights from deep tensor neural net-                Rotation-and translation-equivariant neural net-
      works. Nature Communications 8, 1–8 (2017).                   works for 3d point clouds. arXiv:1802.08219
                                                                    (2018).
81.   Schütt, K., Gastegger, M., Tkatchenko, A.,
      Müller, K.-R. & Maurer, R. J. Unifying machine          95.   Smidt, T. E., Geiger, M. & Miller, B. K. Find-
      learning and quantum chemistry with a deep neu-               ing symmetry breaking order parameters with
      ral network for molecular wavefunctions. Nature               Euclidean neural networks. Physical Review Re-
      Communications 10, 1–10 (2019).                               search 3, L012002 (2021).
                                                              96.   Smidt, T. E. Euclidean symmetry and equivari-
                                                                    ance in machine learning. Trends in Chemistry
                                                                    (2020).


                                                         13
 97. Hutchinson, M. et al.               LieTransformer: 112. Pfaff, T., Fortunato, M., Sanchez-Gonzalez, A.
     Equivariant self-attention for Lie Groups.               & Battaglia, P. Learning Mesh-Based Simulation
     arXiv:2012.10885 (2020).                                 with Graph Networks in International Conference
 98. Unke, O. T. et al. Spookynet: Learning force             on Learning Representations (2020).
     fields with electronic degrees of freedom and non- 113. Liu, Q. et al. OctSurf: Efficient hierarchical
     local effects. arXiv:2105.00304 (2021).                  voxel-based molecular surface representation for
 99. Batzner, S. et al. SE (3)-Equivariant Graph Neu-         protein-ligand affinity prediction. Journal of
     ral Networks for Data-Efficient and Accurate In-         Molecular Graphics and Modelling 105, 107865
     teratomic Potentials. arXiv:2101.03164 (2021).           (2021).

100.   Müller, C. Spherical harmonics (Springer, 2006).        114.   Mylonas, S. K., Axenopoulos, A. & Daras, P.
                                                                      DeepSurf: A surface-based deep learning ap-
101.   Dray, T. A unified treatment of Wigner D func-                 proach for the prediction of ligand binding sites
       tions, spin-weighted spherical harmonics, and                  on proteins. arXiv:2002.05643 (2020).
       monopole harmonics. Journal of mathematical
       physics 27, 781–792 (1986).                    115.            Barnard, J. M. Representation of Molecular
                                                                      Structures-Overview. Handbook of Chemoinfor-
102.   Hermann, J., Schätzle, Z. & Noé, F. Deep-neural-               matics: From Data to Knowledge in 4 Volumes,
       network solution of the electronic Schrödinger                 27–50 (2003).
       equation. Nature Chemistry 12, 891–897 (2020).
                                                          116. Wiswesser, W. J. Historic development of chem-
103.   Pfau, D., Spencer, J. S., Matthews, A. G. &             ical notations. Journal of Chemical Information
       Foulkes, W. M. C. Ab initio solution of the many-       and Computer Sciences 25, 258–263 (1985).
       electron Schrödinger equation with deep neural
       networks. Physical Review Research 2, 033429 117. Wiswesser, W. J. The Wiswesser Line Formula
       (2020).                                                 Notation. Chemical & Engineering News Archive
                                                               30, 3523–3526 (1952).
104.   Choo, K., Mezzacapo, A. & Carleo, G. Fermionic
       neural-network states for ab-initio electronic 118. Ash, S., Cline, M. A., Homer, R. W., Hurst, T.
       structure. Nature Communications 11, 1–7                & Smith, G. B. SYBYL line notation (SLN): A
       (2020).                                                 versatile language for chemical structure repre-
                                                               sentation. Journal of Chemical Information and
105.   Hochreiter, S. & Schmidhuber, J. Long short-            Computer Sciences 37, 71–79 (1997).
       term memory. Neural Computation 9, 1735–1780
       (1997).                                            119. Heller, S., McNaught, A., Stein, S., Tchekhovskoi,
                                                               D. & Pletnev, I. InChI the worldwide chemical
106.   Rajan, K., Zielesny, A. & Steinbeck, C. DEC-            structure identifier standard. Journal of Chem-
       IMER: towards deep learning for chemical image          informatics 5, 1–9 (2013).
       recognition. Journal of Cheminformatics 12, 1–9
       (2020).                                            120. Zhang, T., Li, H., Xi, H., Stanton, R. V. & Rot-
                                                               stein, S. H. HELM: A Hierarchical Notation Lan-
107.   Li, Y., Rezaei, M. A., Li, C. & Li, X. Deepatom:        guage for Complex Biomolecule Structure Repre-
       A framework for protein-ligand binding affinity         sentation. Journal of Chemical Information and
       prediction. 2019 IEEE International Conference          Modeling 52, 2796–2806 (2012).
       on Bioinformatics and Biomedicine (BIBM),
       303–310 (2019).                                    121. Öztürk, H., Özgür, A., Schwaller, P., Laino, T.
                                                               & Ozkirimli, E. Exploring chemical space using
108.   Karimi, M., Wu, D., Wang, Z. & Shen, Y.                 natural language processing methodologies for
       DeepAffinity: interpretable deep learning of            drug discovery. Drug Discovery Today 25, 689–
       compound–protein affinity through unified recur-        705 (2020).
       rent and convolutional neural networks. Bioinfor-
       matics 35, 3329–3338 (2019).                       122. Cadeddu, A., Wylie, E. K., Jurczak, J., Wampler-
                                                               Doty, M. & Grzybowski, B. A. Organic Chem-
109.   Jiménez, J. et al. DeltaDelta neural networks           istry as a Language and the Implications of
       for lead optimization of small molecule potency.        Chemical Linguistics for Structural and Ret-
       Chemical Science 10, 10911–10918 (2019).                rosynthetic Analyses. Angewandte Chemie Inter-
110.   Jiménez, J., Doerr, S., Martinez-Rosell, G., Rose,      national Edition 53, 8108–8112 (2014).
       A. S. & De Fabritiis, G. DeepSite: protein- 123. Gómez-Bombarelli, R. et al. Automatic chemical
       binding site predictor using 3D-convolutional           design using a data-driven continuous represen-
       neural networks. Bioinformatics 33, 3036–3042           tation of molecules. ACS Central Science 4, 268–
       (2017).                                                 276 (2018).
111.   Ahmed, E. et al. A survey on deep learning 124. O’Boyle, N. & Dalke, A. DeepSMILES: An Adap-
       advances on different 3D data representations.  tation of SMILES for Use in Machine-Learning of
       arXiv:1808.01462 (2018).                        Chemical Structures. chemrxiv.7097960.v1.




                                                          14
125. Krenn, M., Häse, F., Nigam, A., Friederich, P. 140. Arús-Pous, J. et al. Randomized SMILES strings
     & Aspuru-Guzik, A. Self-Referencing Embedded           improve the quality of molecular generative mod-
     Strings (SELFIES): A 100% robust molecular             els. Journal of Cheminformatics 11, 1–13 (2019).
     string representation. Machine Learning: Science 141. Grisoni, F., Moret, M., Lingwood, R. & Schnei-
     and Technology 1, 045024 (2020).                       der, G. Bidirectional Molecule Generation with
126. Rumelhart, D. E., Hinton, G. E. & Williams,            Recurrent Neural Networks. Journal of Chemical
     R. J. Learning internal representations by error       Information and Modeling (2020).
     propagation tech. rep. (California Univ San Diego 142. Müller, A. T., Hiss, J. A. & Schneider, G. Recur-
     La Jolla Inst for Cognitive Science, 1985).            rent neural network model for constructive pep-
127. Hochreiter, S. The vanishing gradient problem       tide design. Journal of Chemical Information and
     during learning recurrent neural nets and prob-     Modeling 58, 472–479 (2018).
     lem solutions. International Journal of Uncer- 143. Nagarajan, D. et al. Computational antimi-
     tainty, Fuzziness and Knowledge-Based Systems       crobial peptide design and evaluation against
     6, 107–116 (1998).                                  multidrug-resistant clinical isolates of bacteria.
128. Pascanu, R., Mikolov, T. & Bengio, Y. On the        Journal of Biological Chemistry 293, 3492–3509
     difficulty of training recurrent neural networks.   (2018).
     International Conference on Machine Learning, 144. Hamid, M.-N. & Friedberg, I. Identifying antimi-
     1310–1318 (2013).                                   crobial peptides using word embedding with deep
129.   Chung, J., Gulcehre, C., Cho, K. & Bengio, Y.           recurrent neural networks. Bioinformatics 35,
       Empirical evaluation of gated recurrent neural          2009–2016. issn: 1367-4803 (Nov. 2018).
       networks on sequence modeling. arXiv:1412.3555 145. Das, P. et al. Accelerated antimicrobial discov-
       (2014).                                                 ery via deep generative models and molecular
130.   Valsecchi, C., Grisoni, F., Motta, S., Bonati, L.       dynamics simulations. Nature Biomedical Engi-
       & Ballabio, D. NURA: A curated dataset of nu-           neering 5, 613–623 (2021).
       clear receptor modulators. Toxicology and Ap-
                                                          146. Zhou, S., Zou, H., Liu, C., Zang, M. & Liu, T.
       plied Pharmacology 407, 115244 (2020).
                                                               Combining Deep Neural Networks for Protein
131.   Bemis, G. W. & Murcko, M. A. The properties of          Secondary Structure Prediction. IEEE Access 8,
       known drugs. 1. Molecular frameworks. Journal           84362–84370 (2020).
       of Medicinal Chemistry 39, 2887–2893 (1996).
                                                          147. Tsai, S.-T., Kuo, E.-J. & Tiwary, P. Learning
132.   Yuan, W. et al. Chemical Space Mimicry for Drug         molecular dynamics with simple language model
       Discovery. Journal of Chemical Information and          built upon long short-term memory neural net-
       Modeling 57. PMID: 28257191, 875–882 (2017).            work. Nature Communications 11, 1–11 (2020).
133.   Bjerrum, E. J. & Threlfall, R. Molecular gen- 148. Gomez-Bombarelli, R. et al. Automatic Chemical
       eration with recurrent neural networks (RNNs).          Design Using a Data-Driven Continuous Repre-
       arXiv:1705.04612 (2017).                                sentation of Molecules. ACS Central Science 4,
134.   Gupta, A. et al. Generative recurrent networks          268–276 (2018).
       for de novo drug design. Molecular Informatics 149. Lin, X., Quan, Z., Wang, Z.-J., Huang, H. &
       37, 1700111 (2018).                                     Zeng, X. A novel molecular representation with
135.   Merk, D., Friedrich, L., Grisoni, F. & Schneider,       BiGRU neural networks for learning atom. Brief-
       G. De novo design of bioactive small molecules by       ings in Bioinformatics 21, 2099–2111 (2019).
       artificial intelligence. Molecular Informatics 37, 150. Preuer, K., Renz, P., Unterthiner, T., Hochreiter,
       1700153 (2018).                                         S. & Klambauer, G. Fréchet ChemNet distance:
136.   Merk, D., Grisoni, F., Friedrich, L. & Schneider,       a metric for generative models for molecules in
       G. Tuning artificial intelligence on the de novo        drug discovery. Journal of Chemical Information
       design of natural-product-inspired retinoid X re-       and Modeling 58, 1736–1741 (2018).
       ceptor modulators. Communications Chemistry 151. Schwaller, P. et al. Predicting retrosynthetic
       1, 1–9 (2018).                                          pathways using transformer-based models and a
137.   Olivecrona, M., Blaschke, T., Engkvist, O. &            hyper-graph exploration strategy. Chemical Sci-
       Chen, H. Molecular de-novo design through deep          ence 11, 3316–3325 (2020).
       reinforcement learning. Journal of Cheminfor- 152. Pesciullesi, G., Schwaller, P., Laino, T. & Rey-
       matics 9, 1–14 (2017).                                  mond, J.-L. Transfer learning enables the molec-
138.   Popova, M., Isayev, O. & Tropsha, A. Deep rein-         ular transformer to predict regio-and stereoselec-
       forcement learning for de novo drug design. Sci-        tive reactions on carbohydrates. Nature Commu-
       ence Advances 4, eaap7885 (2018).                       nications 11, 1–8 (2020).
139.   Grisoni, F. et al. Combining generative artifi- 153. Kreutter, D., Schwaller, P. & Reymond, J.-L.
       cial intelligence and on-chip synthesis for de novo  Predicting Enzymatic Reactions with a Molec-
       drug design. Science Advances 7 (2021).              ular Transformer. Chemical Science (2021).


                                                       15
154. Schwaller, P. et al. Mapping the space of chemical 167. Shin, B., Park, S., Kang, K. & Ho, J. C. Self-
     reactions using attention-based neural networks.        attention based molecule representation for pre-
     Nature Machine Intelligence, 1–9 (2021).                dicting drug-target interaction. Machine Learn-
155. Chithrananda, S., Grand, G. & Ramsundar,                ing for Healthcare Conference, 230–248 (2019).
     B. ChemBERTa: Large-Scale Self-Supervised 168. ElAbd, H. et al. Amino acid encoding for deep
     Pretraining for Molecular Property Prediction.          learning applications. BMC bioinformatics 21,
     arXiv:2010.09885 (2020).                                1–14 (2020).
156. He, J. et al. Molecular Optimization by Captur- 169. Satorras, V. G., Hoogeboom, E., Fuchs, F. B.,
     ing Chemist’s Intuition Using Deep Neural Net-          Posner, I. & Welling, M. E (n) Equivariant Nor-
     works (2020).                                           malizing Flows for Molecule Generation in 3D.
157. Honda, S., Shi, S. & Ueda, H. R. SMILES trans-          arXiv:2105.09016 (2021).
     former: pre-trained molecular fingerprint for low 170. Fujita, T. & Winkler, D. A. Understanding the
     data drug discovery. arXiv:1911.04738 (2019).           roles of the “two QSARs”. Journal of Chemical
158. Mirza, M. & Osindero, S. Conditional generative         Information and Modeling 56, 269–274 (2016).
     adversarial nets. arXiv:1411.1784 (2014).          171. Hu, W. et al. Open graph benchmark:
159.   Arjovsky, M., Chintala, S. & Bottou, L. Wasser-         Datasets for machine learning on graphs.
       stein generative adversarial networks. Interna-         arXiv:2005.00687 (2020).
       tional Conference on Machine Learning, 214–223 172. Wu, Z. et al. MoleculeNet: a benchmark for
       (2017).                                                 molecular machine learning. Chemical Science 9,
160.   Méndez-Lucio, O., Baillif, B., Clevert, D.-A.,          513–530 (2018).
       Rouquié, D. & Wichard, J. De novo generation
                                                          173. Polykovskiy, D. et al. Molecular sets (MOSES): a
       of hit-like molecules from gene expression signa-
                                                               benchmarking platform for molecular generation
       tures using artificial intelligence. Nature Commu-
                                                               models. Frontiers in Pharmacology 11 (2020).
       nications 11, 1–10 (2020).
                                                          174. Brown, N., Fiscato, M., Segler, M. H. & Vaucher,
161.   Griffiths, R.-R. & Hernández-Lobato, J. M. Con-
                                                               A. C. GuacaMol: benchmarking models for de
       strained Bayesian optimization for automatic
                                                               novo molecular design. Journal of Chemical In-
       chemical design using variational autoencoders.
                                                               formation and Modeling 59, 1096–1108 (2019).
       Chemical Science 11, 577–586 (2020).
                                                          175. Von Lilienfeld, O. A., Müller, K.-R. &
162.   Alperstein, Z., Cherkasov, A. & Rolfe,
                                                               Tkatchenko, A. Exploring chemical compound
       J. T. All smiles variational autoencoder.
                                                               space with quantum-based machine learning. Na-
       arXiv:1905.13343 (2019).
                                                               ture Reviews Chemistry, 1–12 (2020).
163.   Hirohara, M., Saito, Y., Koda, Y., Sato, K.
       & Sakakibara, Y. Convolutional neural network 176. Unke, O. T. et al. Machine learning force fields.
       based on SMILES representation of compounds             Chemical Reviews 121, 10142–10186 (2021).
       for detecting chemical motif. BMC bioinformat- 177. Ramakrishnan, R., Dral, P. O., Rupp, M. & Von
       ics 19, 83–94 (2018).                                   Lilienfeld, O. A. Quantum chemistry structures
164.   Kimber, T. B., Engelke, S., Tetko, I. V., Bruno,        and properties of 134 kilo molecules. Scientific
       E. & Godin, G. Synergy effect between convo-            Data 1, 1–7 (2014).
     lutional neural networks and the multiplicity of 178. Isert, C., Atz, K., Jiménez-Luna, J. & Schneider,
     SMILES for improvement of molecular predic-           G. QMugs: Quantum Mechanical Properties of
     tion. arXiv:1812.04439 (2018).                        Drug-like Molecules. arXiv:2107.00367 (2021).
165. Zheng, S., Yan, X., Yang, Y. & Xu, J. Iden- 179. Von Rudorff, G. F., Heinen, S. N., Bragato, M. &
     tifying structure–property relationships through      von Lilienfeld, O. A. Thousands of reactants and
     SMILES syntax analysis with self-attention            transition states for competing E2 and S2 reac-
     mechanism. Journal of Chemical Information            tions. Machine Learning: Science and Technology
     and Modeling 59, 914–923 (2019).                      1, 045026 (2020).
166. Lim, S. & Lee, Y. O. Predicting Chemi-
     cal Properties using Self-Attention Multi-task
     Learning based on SMILES Representation.
     arXiv:2010.11272 (2020).




                                                      16
