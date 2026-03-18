                                                                                     Brief Communication
                                                                                                           https://doi.org/10.1038/s41592-022-01488-1




ColabFold: making protein folding accessible to all
Milot Mirdita 1,10 ✉, Konstantin Schütze 2, Yoshitaka Moriwaki                                       3,4
                                                                                                        , Lim Heo        5
                                                                                                                          ,
Sergey Ovchinnikov 6,7,10 ✉ and Martin Steinegger 2,8,9,10 ✉

ColabFold offers accelerated prediction of protein struc-                      protein sizes of ~1,000 residues. For these, however, the MSA gen-
tures and complexes by combining the fast homology search                      eration dominates the overall run time.
of MMseqs2 with AlphaFold2 or RoseTTAFold. ColabFold’s                            To enable researchers without these resources to use AlphaFold2,
40−60-fold faster search and optimized model utilization                       independent solutions based on Google Colaboratory were devel-
enables prediction of close to 1,000 structures per day on a                   oped. Colaboratory is a proprietary version of Jupyter Notebook
server with one graphics processing unit. Coupled with Google                  hosted by Google. It is accessible for free to logged-in users and
Colaboratory, ColabFold becomes a free and accessible plat-                    includes access to powerful GPUs. Concurrently, Tunyasuvunakool
form for protein folding. ColabFold is open-source software                    et al.9 developed an AlphaFold2 Jupyter Notebook for Google
available at https://github.com/sokrypton/ColabFold and its                    Colaboratory (referred to as AlphaFold-Colab), for which the
novel environmental databases are available at https://colab-                  input MSA is built by searching with HMMer against the UniProt
fold.mmseqs.com.                                                               Reference Clusters (UniRef90) and an eightfold-reduced environ-
    Predicting the three-dimensional (3D) structure of a protein               mental database. This results in less accurate predictions while still
from its sequence alone remains an unsolved problem. However,                  requiring long search times.
by exploiting the information in multiple sequence align-                         Here, we present ColabFold, a fast and easy-to-use software for
ments (MSAs) of related proteins as the raw input features for                 the prediction of protein structures and homo- and heteromer com-
end-to-end training, AlphaFold2 (ref. 1) was able to predict the               plexes, for use as a Jupyter Notebook inside Google Colaboratory, on
3D atomic coordinates of folded protein structures at a median                 researchers’ local computers as a notebook or through a command
global distance test total score (GDT_TS) of 92.4% in the latest               line interface. ColabFold speeds up single predictions by replacing
round of the protein folding competition by the international                  AlphaFold2’s homology search with the 40–60-fold faster MMseqs2
community, CASP14 (Critical Assessment of protein Structure                    (Many-against-Many sequence searching) (refs. 10,11), and speeds up
Prediction, round 14) (ref. 2). The accuracy of many of the pre-               batch predictions by ~90-fold by avoiding recompilation and add-
dicted structures was within the error margin of experimental                  ing an early stop criterion. We show that ColabFold outperforms
structure determination methods. Many ideas of AlphaFold2 were                 AlphaFold-Colab and matches AlphaFold2 on CASP14 targets
independently reproduced and implemented in RoseTTAFold                        and also matches AlphaFold-multimer on the ClusPro4,12 dataset in
(ref. 3). In addition to predictions for single chains, RoseTTAFold            prediction quality.
and, later, AlphaFold, were also shown to generalize to protein                   ColabFold (Fig. 1) consists of three parts. The first is an
complexes. Evans et al.4 have since released AlphaFold-multimer,               MMseqs2-based homology search server to build diverse MSAs and
a refined version of AlphaFold2 for the prediction of protein                  to find templates. The server efficiently aligns input sequence(s)
complexes. Thus, two highly accurate open-source prediction                    against the databanks UniRef100, PDB70 and an environmental
methods for single chains and one for protein complexes are now                sequence set. The second part is a Python library that communi-
publicly available.                                                            cates with the MMseqs2 search server, prepares the input features
    To leverage the power of these methods, researchers require                for structure inference (single chains or complexes), and visualizes
powerful computing capabilities. First, to build diverse MSAs, large           the results. This library also implements a command line interface.
collections of protein sequences from public reference5 and environ-           The last part consists of the Jupyter notebooks for basic, advanced
mental1,6 databases are searched using the most sensitive homology             and batch use (Methods 2.1.1) using the Python library.
detection methods, HMMer7 and HHblits8, both of which use pro-                    In ColabFold we replace the sensitive search methods HMMer
file hidden Markov models (HMMs). These environmental data-                    and HHblits by MMseqs2. We optimized the MSA generation by
bases contain billions of proteins extracted from metagenomic and              MMseqs2 to have the following three properties: MSA generation
transcriptomic experiments, which often complement databases                   should be fast; the MSA has to capture diversity well; and it has to be
dominated by isolated genomes. Due to their large size, searches can           small enough to run on computers with limited RAM. Reducing the
take up to hours for a single protein while requiring more than 2 TB           memory requirement is especially helpful in Google Colaboratory,
of storage space alone. Second, to execute the deep neural networks,           where the provided system is selected from a pool with widely dif-
graphics processing units (GPUs) with a large amount of GPU RAM                fering capabilities. While the first requirement is achieved through
(random access memory) are required even for relatively common                 the fast MMseqs2 prefilter, for the second and third requirements


1
 Quantitative and Computational Biology, Max Planck Institute for Multidisciplinary Sciences, Göttingen, Germany. 2School of Biological Sciences, Seoul
National University, Seoul, South Korea. 3Department of Biotechnology, Graduate School of Agricultural and Life Sciences, The University of Tokyo, Tokyo,
Japan. 4Collaborative Research Institute for Innovative Microbiology, The University of Tokyo, Tokyo, Japan. 5Department of Biochemistry and Molecular
Biology, Michigan State University, East Lansing, MI, USA. 6JHDSF Program, Harvard University, Cambridge, MA, USA. 7FAS Division of Science, Harvard
University, Cambridge, MA, USA. 8Artificial Intelligence Institute, Seoul National University, Seoul, South Korea. 9Institute of Molecular Biology and
Genetics, Seoul National University, Seoul, South Korea. 10These authors contributed equally: Milot Mirdita, Sergey Ovchinnikov and Martin Steinegger.
✉e-mail: milot.mirdita@mpinat.mpg.de; so@fas.harvard.edu; martin.steinegger@snu.ac.kr

Nature Methods | VOL 19 | June 2022 | 679–682 | www.nature.com/naturemethods                                                                           679
Brief Communication                                                                                                                                                                       NATuRe MeThods

a                                           b                                       ci                                                            To compare the accuracy of predicted structures we
    Interface                                           MSA generation                    Structure prediction                                compared AlphaFold2 (default settings with templates),
                                                                                    UniRef30 + environmental                                  AlphaFold-Colab (no templates), ColabFold-RoseTTAFold-BFD/
    Web browser
                                                                                                                                              MGnify, ColabFold-AlphaFold2-BFD/MGnify and ColabFold-
                                                  3x
                                                                                                                                              AlphaFold2-ColabFoldDB on template modeling scores (TM-
                                                                                                                                              scores) for all targets from the CASP14 competition (Fig. 2a).
                                                                                                                                              All three ColabFold modes were executed without templates. We
                                                                                      Model 1     Model 2    Model 3    Model 4    Model 5
  Command line
                                                               UniRef100 &
    >
                                                              environmental                                                                   show the targets split by free modeling on the left and the remain-
                                en         ce
                           Sequ                                                                                                               ing ones on the right, given that we used the free-modeling targets
                                                                                       Sort by pLDDT                                          for optimization of search workflow parameters. ColabFold is on
                                                                                                                                              average fivefold faster for single predictions than AlphaFold2 and
d                                                                                   c ii
                 Sequence                                  Sequence coverage                     Complexes prediction
                                                                                                                                              AlphaFold-Colab, when taking both MSA generation (Fig. 2b) and
1,200
                  coverage                                     complexes            UniRef30 paired                                           model inference into account.
1,000                                                                                                                                             The mean TM-scores for the free-modeling targets are 0.826,
 800
 600                                                                                 Unpaired                  +                              0.818, 0.79, 0.744 and 0.62 for ColabFold-AlphaFold2-BFD/
 400                                                                                                                                          MGnify,       ColabFold-AlphaFold2-ColabFoldDB,           AlphaFold2,
 200                                                                                                                                          AlphaFold-Colab and ColabFold-RoseTTAFold-BFD/MGnify,
    0
        0   25   50   75       100   125    150
                                                  175
                                                    0
                                                   20
                                                   40
                                                   60                                                                                         respectively. Over all CASP14 targets (excluding AlphaFold-Colab
                                                                                                                                              because it cannot be used as a standalone) the TM-scores are 0.887,
                                                   80
                                                  100
                                                  120
                                                  140
                                                  160
                                                  180
                                                                  Positions

                      pLDDT                                         PAE                                                                       0.886, 0.888 and 0.754 for the respective methods. The predic-
                                                                                       Model 1     Model 2    Model 3    Model 4    Model 5   tion of target T1084 can be improved from a TM-score of 0.457 to
100                                                                            30
                                                                               25
 80
 60                        Model_1
                                                          A
                                                                               20                                                             0.872 by ColabFold if MMseqs2’s compositional filter is disabled
 40
                           Model_2
                           Model_3
                                                                               15
                                                                               10       Sort by pTM-score                                     (Supplementary Fig. 3). Supplementary Table 1 lists the additional
 20                        Model_4
                           Model_5
                                                          B
                                                                               5                                                              targets for which ColabFold differed significantly from AlphaFold2.
    0
                                                              0   50 100 150
                                                                               0
                                                                                                                                                  AlphaFold2 was initially released without the capability to
                                     125   150    175
        0   25   50   75   100
                                                                                                                                              model protein complexes. However, we found that by combining
                                                                                                                                              two sequences with a glycine linker20 it could often successfully
Fig. 1 | Schematic diagram of ColabFold. a,b, ColabFold has a web and                                                                         model complexes. Shortly afterwards, Baek21 found that increasing
a command line interface (a) that send FASTA input sequence(s) to an                                                                          the model's internal parameter, residue-index (the method that was
MMseqs2 server (b) searching two databases, UniRef100 and a database                                                                          used in RoseTTAFold), could also be done in AlphaFold2.
of environmental sequences, with three profile-search iterations each.                                                                            For high-quality predictions it was shown that sequences should
The second database is searched using a sequence profile generated from                                                                       be provided in paired form to AlphaFold2 (ref. 22). We implemented
the UniRef100 search as input. The server generates two MSAs in A3M                                                                           a similar pairing procedure (Methods 2.4.2) and show the predic-
format containing all detected sequences. c, For predictions of single                                                                        tion capabilities of ColabFold for complexes in Fig. 2c. ColabFold
structures (i) we filter both A3Ms using a diversity-aware filter and return                                                                  achieves the highest accuracy in the prediction of complexes on the
this to be provided as the MSA input feature to the AlphaFold2 models. For                                                                    ClusPro4,12 dataset with the AlphaFold-multimer model, however,
predictions of complexes (ii) we pair the top hits within the same species                                                                    some targets performed better using the residue-index mode.
to resolve the inter-chain contacts and additionally add two unpaired MSAs                                                                        Supplementary Fig. 4a,b show two examples of ColabFold’s pre-
(same as i) to guide the structure prediction. Single chain predictions                                                                       diction capabilities for complexes. Supplementary Fig. 4a shows a
are ranked by pLDDT and complexes by predicted TM-score. d, To help                                                                           homo-six-mer and Supplementary Fig. 4b shows a d-methionine
researchers judge the prediction quality we visualize MSA depth and                                                                           transport system composed of three different proteins. The
diversity and show the AlphaFold2 confidence measures (pLDDT and PAE).                                                                        inter-chain predicted alignment error (inter-PAE) provided by
                                                                                                                                              AlphaFold2 helps to rank the complexes. Plots of PAE and com-
                                                                                                                                              plex conformation are given to help users judge the prediction
we developed a search workflow to maximize sensitivity (Methods                                                                               quality of a complex. An example for heteromer complex predic-
2.2.1) and a new filter that samples the sequence space evenly                                                                                tion is shown in Supplementary Fig. 4c with its PAE plot. ColabFold
(Methods 2.2.2 and Supplementary Fig. 1). Prediction qual-                                                                                    complexes were successfully used to aid in the determination of the
ity depends on the input MSA, however, often an MSA with only                                                                                 structure of the 120 MDa human nucleopore complex on cryogenic
a few (~30) sufficiently diverse sequences is enough to produce                                                                               electron microscopy23.
high-quality predictions (see fig. 5a in ref. 1).                                                                                                 ColabFold exposes many internal parameters of AlphaFold2
    Additionally, we combined the Big Fantastic Database (BFD) and                                                                            such as the recycle count (default 3), which controls the number of
the MGnify database, which are used in AlphaFold2 by HHblits and                                                                              times the prediction is repeatedly fed through the model. For dif-
HMMer, respectively, into a combined redundancy-reduced version                                                                               ficult targets as well as for designed proteins without known homo-
that we refer to as BFD/MGnify (Methods 2.3.1). The environmen-                                                                               logs, additional recycling iterations can result in a high-quality
tal search database presented an opportunity to improve structure                                                                             prediction (Supplementary Fig. 5). Rerunning the CASP14 bench-
predictions of non-bacterial sequences given that, for example,                                                                               mark with a recycle count of 12 resulted in an improvement of tar-
eukaryotic protein diversity is not well represented in the databases                                                                         gets with little MSA information, resulting in an increased average
BFD and MGnify. Limitations in assembly and gene calling due to                                                                               TM-score of 0.898 (Supplementary Fig. 6).
complex intron and exon structures result in underrepresentation                                                                                  For high-throughput structure prediction, we introduced several
in reference databases. We therefore extended BFD/MGnify with                                                                                 features in ColabFold. First, MSA generation can be executed in
additional metagenomic protein catalogs containing eukaryotic pro-                                                                            batch mode independently from model batch-inference. Second, we
teins13–15, phage catalogs16,17 and an updated version of MetaClust18.                                                                        compile only one of the five AlphaFold2 models and reuse weights.
We refer to this database as ColabFoldDB (Methods 2.3.2). In                                                                                  Third, we avoid recompilation for sequences of similar length.
Supplementary Fig. 2 we show that ColabFoldDB, in comparison                                                                                  Fourth, we implement early stop criteria, to avoid additional recycles
with BFD/MGnify, produces more diverse MSAs for domains in the                                                                                or models if a sufficiently accurate structure was already found. And
protein families database (Pfam)19 with <30 members.                                                                                          last, we developed the command line tool colabfold_batch to

680                                                                                                                                           Nature Methods | VOL 19 | June 2022 | 679–682 | www.nature.com/naturemethods
NATuRe MeThods                                                                                                                                                                                                                                                                                                                                                                                                                                                            Brief Communication
 a
                                        FM targets CASP14                                                                                                                                                                                                                                                                                             Other targets
                              1.0




                              0.8




TM-score
                              0.6
                                                                                                                                                                                                                                                                                                                                                                                                AlphaFold2

                                                                                                                                                                                                                                                                                                                                                                                                AlphaFold-Colab

                                                                                                                                                                                                                                                                                                                                                                                                ColabFold-AlphaFold2-BFD/MGnify
                              0.4
                                                                                                                                                                                                                                                                                                                                                                                                ColabFold-AlphaFold2-ColabFoldDB

                                                                                                                                                                                                                                                                                                                                                                                                ColabFold-RoseTTAFold-BFD/MGnify

                                          T1070-D2
                                          T1094-D2
                                          T1037-D1
                                          T1061-D3
                                          T1070-D4
                                          T1096-D1
                                          T1061-D1
                                          T1049-D1
                                          T1041-D1
                                          T1074-D1
                                          T1090-D1
                                          T1038-D1
                                          T1038-D2
                                          T1039-D1
                                          T1094-D1
                                          T1031-D1
                                          T1096-D2
                                          T1042-D1
                                          T1061-D2
                                          T1070-D3
                                          T1070-D1
                                          T1027-D1
                                          T1040-D1
                                        T1047s1-D1
                                          T1029-D1
                                          T1064-D1
                                          T1033-D1
                                          T1043-D1
                                          T1076-D1
                                          T1052-D2
                                          T1089-D1
                                          T1053-D1
                                          T1050-D1
                                        T1046s2-D1
                                          T1024-D1
                                        T1036s1-D1
                                          T1052-D3
                                          T1079-D1
                                          T1100-D2
                                          T1050-D2
                                          T1056-D1
                                        T1065s2-D1
                                          T1024-D2
                                          T1068-D1
                                        T1045s1-D1
                                          T1091-D4
                                          T1091-D1
                                          T1028-D1
                                          T1034-D1
                                          T1050-D3
                                          T1058-D2
                                          T1057-D1
                                        T1046s1-D1
                                        T1060s3-D1
                                          T1078-D1
                                        T1047s2-D1
                                          T1052-D1
                                          T1092-D2
                                        T1065s1-D1
                                          T1091-D2
                                          T1087-D1
                                          T1026-D1
                                          T1025-D1
                                          T1101-D1
                                        T1045s2-D1
                                          T1095-D1
                                          T1101-D2
                                          T1082-D1
                                          T1058-D1
                                        T1047s2-D2
                                          T1053-D2
                                        T1060s2-D1
                                          T1067-D1
                                          T1093-D2
                                          T1093-D3
                                          T1054-D1
                                          T1091-D3
                                          T1035-D1
                                          T1084-D1
                                          T1055-D1
                                          T1099-D1
                                          T1030-D2
                                          T1092-D1
                                          T1093-D1
                                          T1083-D1
                                          T1030-D1
                                          T1100-D1
                                          T1073-D1
                                          T1080-D1
                                          T1032-D1
                                        T1047s2-D3


 b                                                                                                                                                                                                                                                                                                                                                       c                                                                                                                                      d
                                                                                                                                                                                                                                                                                                                                                                         ClusPro (Kozakov et al.12)
                                                                      Model inference                                                                                                                                                                                                                                                                            1.00                                                                                                                                                                                                           ≈ 4,200 h
                              1,000
                                                                      MSA generation

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    1,000




Single-query run time (min)
                                                                                                                                                                                                                                                                                                                                                                 0.75
                               100




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               Batch run time (h)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    242 h

                                                                                                                                                                                                                                                                                                                                                         DockQ   0.50                                                                                                                                                100
                                10                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  174 h

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        48 h
                                                                                                                                                                                                                                                                                                                                                                 0.25                                                                                                                                                 10
                                    1

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      ColabFold MSAs: 113 min
                                                                                                                                                                                                                                                                                                                                                                   0
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       1




                                                                                                                                                                                                                            T1047s1 232 aa
                                                                                                                                                                                                                                                                                                                                                                                                                                                     6ono   6pnq   6gs2
                                                                                                                                                                                                                                                                                                                                                                                                                                              6ii6                        7nlj
                                                                                                                                                                                                                                                                                                                                                                        6u08   6q76   7m5f   7aye   7n10   7p8k   6h4b   6zbk   7d2t   6if2                                      6a6i   5zng
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            0                500              1,000             1,500


                                         T1031 95 aa   T1033 100 aa   T1064 106 aa   T1029 125 aa   T1040 130 aa   T1049 141 aa   T1043 148 aa   T1039 161 aa   T1027 168 aa   T1090 193 aa   T1038 199 aa   T1074 202 aa                    T1041 242 aa   T1042 289 aa   T1070 335 aa   T1037 404 aa   T1096 464 aa   T1094 496 aa   T1061 949 aa
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    M. jannaschii query
                                                                                                                                                                                                                                                                                                                                                                        ColabFold-unpaired + paired-multimer                                                   AlphaFold-multimer
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                ColabFold Stop ≥ 85        ColabFold Recompile
                                                                                                                                                                                                                                                                                                                                                                        ColabFold-unpaired + paired-residue-index
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                ColabFold Default          AlphaFold2 reduced_dbs (sampled)



Fig. 2 | Comparison of predictions for single chains and complexes. a, Structure prediction comparison of AlphaFold2, AlphaFold-Colab and ColabFold-
AlphaFold2 with BFD/MGnify and with the ColabFoldDB, and ColabFold-RoseTTAFold with BFD/MGnify using predictions of 91 domains of 65 CASP14
targets. The 28 domains from the 20 free-modeling (FM) targets are shown first. FM targets were used to optimize MMseqs2 search parameters. Each
target was evaluated for each individual domain (in total 91 domains). b, MSA generation and model inference times for each CASP14 FM target sorted
by protein length (same colors as before). Blue shows MSA run times for ColabFold-AlphaFold2-BFD/MGnify and ColabFold-RoseTTAFold-BFD/MGnify.
c, Comparison of multimeric prediction modes in ColabFold and AlphaFold-multimer. The ColabFold modes include residue-index modification with models
originally trained for single-chain predictions and those for multimeric prediction from AlphaFold-multimer, using DockQ (a quality measure for protein–
protein docking models). d, Run time of colabfold_batch proteome prediction at three optimization levels: always recompile, default, and stop model/recycle
evaluation after first prediction with a pLDDT of ≥85. The yellow dashed line represents an extrapolation on the basis of the 50 AlphaFold2 predictions.


predict structures on local machines. All together, we show that the                                                                                                                                                                                                                                                                                                                                                      References
Methanocaldococcus jannaschii proteome of 1,762 proteins shorter                                                                                                                                                                                                                                                                                                                                                          1. Jumper, J. et al. Highly accurate protein structure prediction with AlphaFold.
                                                                                                                                                                                                                                                                                                                                                                                                                              Nature 596, 583–589 (2021).
than 1,000 amino acids can be predicted in 48 h with early stopping                                                                                                                                                                                                                                                                                                                                                       2. Kryshtafovych, A., Schwede, T., Topf, M., Fidelis, K. & Moult, J. Critical
at a pLDDT (predicted local distance difference test; a per-residue                                                                                                                                                                                                                                                                                                                                                           assessment of methods of protein structure prediction (CASP): round XIV.
confidence metric) of ≥85 on one Nvidia Titan RTX (Fig. 2d), while                                                                                                                                                                                                                                                                                                                                                            Proteins 89, 1607–1617 (2021).
sacrificing little or no prediction accuracy (Methods 2.7.4). The                                                                                                                                                                                                                                                                                                                                                         3. Baek, M. et al. Accurate prediction of protein structures and
                                                                                                                                                                                                                                                                                                                                                                                                                              interactions using a three-track neural network. Science 373,
average pLDDTs of AlphaFold2 and ColabFold Stop ≥ 85 were 89.75
                                                                                                                                                                                                                                                                                                                                                                                                                              871–876 (2021).
and 88.78 in a subsampled set of 50 proteins.                                                                                                                                                                                                                                                                                                                                                                             4. Evans, R. et al. Protein complex prediction with AlphaFold-Multimer.
   ColabFold builds beyond the initial offerings of Alphafold2                                                                                                                                                                                                                                                                                                                                                                Preprint at bioRxiv https://doi.org/10.1101/2021.10.04.463034 (2021).
by improving its sequence search, providing tools for modeling                                                                                                                                                                                                                                                                                                                                                            5. UniProt Consortium UniProt: a worldwide hub of protein knowledge. Nucleic
homo- and heteromer complexes, exposing advanced functionality,                                                                                                                                                                                                                                                                                                                                                               Acids Res. 47, D506–D515 (2019).
                                                                                                                                                                                                                                                                                                                                                                                                                          6. Mitchell, A. L. et al. MGnify: the microbiome analysis resource in 2020.
expanding the environmental databases and enabling large-scale                                                                                                                                                                                                                                                                                                                                                                Nucleic Acids Res. 48, D570–D578 (2020).
batch prediction of protein structures, at an approximately 90-fold                                                                                                                                                                                                                                                                                                                                                       7. Eddy, S. R. Accelerated profile HMM searches. PLoS Comput. Biol. 7,
speed-up over AlphaFold2.                                                                                                                                                                                                                                                                                                                                                                                                     e1002195 (2011).
                                                                                                                                                                                                                                                                                                                                                                                                                          8. Steinegger, M. et al. HH-suite 3 for fast remote homology
Online content                                                                                                                                                                                                                                                                                                                                                                                                                detection and deep protein annotation. BMC Bioinformatics 20,
                                                                                                                                                                                                                                                                                                                                                                                                                              473 (2019).
Any methods, additional references, Nature Research report-                                                                                                                                                                                                                                                                                                                                                               9. Tunyasuvunakool, K. et al. Highly accurate protein structure prediction for
ing summaries, source data, extended data, supplementary infor-                                                                                                                                                                                                                                                                                                                                                               the human proteome. Nature 596, 590–596 (2021).
mation, acknowledgements, peer review information; details of                                                                                                                                                                                                                                                                                                                                                             10. Steinegger, M. & Söding, J. MMseqs2 enables sensitive protein sequence
author contributions and competing interests; and statements of                                                                                                                                                                                                                                                                                                                                                               searching for the analysis of massive data sets. Nat. Biotechnol. 35,
data and code availability are available at https://doi.org/10.1038/                                                                                                                                                                                                                                                                                                                                                          1026–1028 (2017).
                                                                                                                                                                                                                                                                                                                                                                                                                          11. Mirdita, M., Steinegger, M. & Söding, J. MMseqs2 desktop and local web
s41592-022-01488-1.                                                                                                                                                                                                                                                                                                                                                                                                           server app for fast, interactive sequence searches. Bioinformatics 35,
                                                                                                                                                                                                                                                                                                                                                                                                                              2856–2858 (2019).
Received: 29 October 2021; Accepted: 11 April 2022;                                                                                                                                                                                                                                                                                                                                                                       12. Kozakov, D. et al. The ClusPro web server for protein–protein docking.
Published online: 30 May 2022                                                                                                                                                                                                                                                                                                                                                                                                 Nat. Protoc. 12, 255–278 (2017).

Nature Methods | VOL 19 | June 2022 | 679–682 | www.nature.com/naturemethods                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              681
Brief Communication                                                                                                                          NATuRe MeThods
13. Levy Karin, E., Mirdita, M. & Söding, J. MetaEuk-sensitive, high-throughput         21. Baek, M. Adding a big enough number for ‘residue_index’ feature is enough
    gene discovery, and annotation for large-scale eukaryotic metagenomics.                 to model hetero-complex using AlphaFold. Twitter https://twitter.com/
    Microbiome 8, 48 (2020).                                                                minkbaek/status/1417538291709071362 (2021).
14. Delmont, T. O. et al. Functional repertoire convergence of distantly related        22. Bryant, P., Pozzati, G. & Elofsson, A. Improved prediction of protein–protein
    eukaryotic plankton lineages abundant in the sunlit ocean. Cell Genomics 2,             interactions using AlphaFold2. Nat. Commun. 13, 1265 (2022).
    100123 (2022).                                                                      23. Mosalaganti, S. et al. Artificial intelligence reveals nuclear pore complexity.
15. Alexander, H. et al. Eukaryotic genomes from a global metagenomic dataset               Preprint at bioRxiv https://doi.org/10.1101/2021.10.26.465776 (2021).
    illuminate trophic modes and biogeography of ocean plankton. Preprint at
    bioRxiv https://doi.org/10.1101/2021.07.25.453713 (2021).                           Publisher’s note Springer Nature remains neutral with regard to jurisdictional claims in
16. Nayfach, S. et al. Metagenomic compendium of 189,680 DNA viruses from               published maps and institutional affiliations.
    the human gut microbiome. Nat. Microbiol. 6, 960–970 (2021).                                           Open Access This article is licensed under a Creative Commons
17. Camarillo-Guerrero, L. F., Almeida, A., Rangel-Pineros, G., Finn, R. D. &                              Attribution 4.0 International License, which permits use, sharing, adap-
    Lawley, T. D. Massive expansion of human gut bacteriophage diversity. Cell                             tation, distribution and reproduction in any medium or format, as long
    184, 1098–1109 (2021).                                                              as you give appropriate credit to the original author(s) and the source, provide a link to
18. Steinegger, M. & Söding, J. Clustering huge protein sequence sets in linear         the Creative Commons license, and indicate if changes were made. The images or other
    time. Nat. Commun. 9, 2542 (2018).                                                  third party material in this article are included in the article’s Creative Commons license,
19. Mistry, J. et al. Pfam: the protein families database in 2021. Nucleic Acids Res.   unless indicated otherwise in a credit line to the material. If material is not included in
    49, D412–D419 (2021).                                                               the article’s Creative Commons license and your intended use is not permitted by statu-
20. Moriwaki, Y. AlphaFold2 can also predict heterocomplexes. all you have to           tory regulation or exceeds the permitted use, you will need to obtain permission directly
    do is input the two sequences you want to predict and connect them with a           from the copyright holder. To view a copy of this license, visit http://creativecommons.
    long linker. Twitter https://twitter.com/Ag_smith/status/1417063635000598528        org/licenses/by/4.0/.
    (2021).                                                                             © The Author(s) 2022




682                                                                                     Nature Methods | VOL 19 | June 2022 | 679–682 | www.nature.com/naturemethods
NATuRe MeThods                                                                                             Brief Communication
Methods                                                                                  filter keeps the 3,000 most diverse sequences in the identity buckets [0.0–0.2],
Executing ColabFold. ColabFold is available as a set of Jupyter notebooks that can       (0.2–0.4], (0.4–0.6], (0.6–0.8] and (0.8–1.0]. In buckets containing less than 1,000
be used on Google Colaboratory or on users’ local machines, as well as an easily         hits we disable the filtering.
installable command line application.
                                                                                         New MMseqs2 pre-computed index to support expanding cluster members. MMseqs2
ColabFold notebooks. ColabFold has four main Jupyter notebooks24. The first is           was initially built to perform fast many-against-many sequence searches. Mirdita
AlphaFold2_mmseqs2 for basic use, which supports protein structure prediction            et al.11 improved it to also support fast single-against-many searches. This type
using MSAs generated by MMseqs2 (version edb822), custom MSA upload, use                 of search requires the database to be indexed and stored in memory. mmseqs
of template information, relaxing of the predicted structures using amber force          createindex indexes the sequences and stores all time-consuming-to-compute
fields25, and prediction of complexes. The second, AlphaFold2_advanced, for              data structures used for MMseqs2 searches to disk. We load the index into the
advanced users, additionally supports MSA generation using HMMer (same as                operating systems cache using vmtouch (https://github.com/hoytech/vmtouch) to
AlphaFold-Colab), the sampling of diverse structures by iterating through a series       enable calls to the different MMseqs2 modules to become nearly overhead free.
of random seeds (num_samples), and control of AlphaFold2 model internal                  We extended the index to store, in addition to the already present cluster consensus
parameters, such as changing the number of recycles (max_recycle), the                   sequences, all member sequences and the pairwise alignments of the cluster
number of ensembles (num_ensemble), and the is_training option. The                      representatives to the cluster members. With these resident in cache, we eliminate
use of the is_training option enables dropout during inference. This activates           the overhead of the remaining module calls.
the stochastic part of the model and can result in different predictions. Thus by
iterating through different seeds, one can sample different structures predictions       ColabFold databases. AlphaFold2 requires more than 2 TB of storage space for
from the uncertainty of the model26 or the ambiguity of co-evolution constraints         its databases, which is a significant hurdle for many researchers. We optimized its
derived from the input MSA. The third main type of Jupyter notebook is                   databases and additionally created another large environmental sequence database.
AlphaFold2_batch, for batch prediction of multiple sequences or MSAs. The batch
notebook saves time by avoiding recompilation of the AlphaFold2 models (section          Reducing the size of BFD/MGnify. To keep all required sequences and data
2.5.2) for each individual input sequence. The fourth type is RoseTTAFold, for           structures in memory we needed to reduce the size of the environmental databases
basic use of RoseTTAFold, and which supports protein structure prediction using          BFD and MGnify, given that both databases together would have required ~517 GB
MSAs generated by MMseqs2, and custom MSAs, and sidechain prediction using               RAM for headers and sequences alone.
SCWRL4 (ref. 27). The RoseTTAFold notebook also has an option to use a slower                 BFD is a clustered protein database consisting of ~2.2 billion proteins organized
but more accurate PyRosetta28 folding protocol for structure prediction, using           in 64 million clusters. MGnify (2019_05) contains ~300 million environmental
constraints predicted by RoseTTAFold’s neural network.                                   proteins. We merged both databases by searching the MGnify sequences against
                                                                                         the BFD cluster-representative sequences using MMseqs2. Each MGnify sequence
ColabFold command line interface. We initially focused on making ColabFold               with a sequence identity of >30% and a local alignment that covers at least 90% of
as widely available as possible through our Notebooks running in Google                  its length is assigned to the respective BFD cluster. All unassigned sequences are
Colaboratory. To meet the demand for a version that runs on local users’ machines,       clustered at 30% sequence identity and 90% coverage (--min-seq-id 0.3
we released ‘LocalColabFold’. LocalColabFold can take command line arguments             -c 0.3 --cov-mode 1 -s 3) and merged with the BFD clusters, resulting
to specify an input FASTA file, an output directory, and various options to tweak        in 182 million clusters. To reduce the size of the database we filtered each cluster,
structure predictions. LocalColabFold runs on a wide range of operating systems,         keeping only the 10 most diverse sequences using mmseqs filterresult
such as Windows 10 or later (using Windows Subsystem for Linux 2), macOS                 --diff 10. This reduced the total number of sequences from 2.5 billion to
and Linux. The structure inference and energy minimization are accelerated if a          513 million, thus requiring only 84 GB RAM for headers and sequences.
CUDA 11.1 or later compatible GPU is present. LocalColabFold is available as free
open-source software at https://github.com/YoshitakaMo/localcolabfold                    ColabFoldDB. We built ColabFoldDB by expanding BFD/MGnify with metagenomic
     Recognizing the limitations of Google Colaboratory, we provide the                  sequences from various environments. To update the database we searched
colabfold_batch command line tool through the colabfold python                           the proteins from the SMAG (eukaryotes)14, MetaEuk (eukaryotes)13, TOPAZ
package. This enables the computing of tasks on the user’s own computer that             (eukaryotes)15, MGV (DNA viruses)16, GPD (bacteriophages)17 and an updated
would have been too large for Google Colab, for example, predicting an entire            version of MetaClust18 against the BFD/MGnify centroids using MMseqs2 and
proteome (Methods 2.7.4). It can be installed using Python's pip package                 assigned each sequence to the respective cluster if they have a 30% sequence identity
manager following the instructions at https://github.com/sokrypton/ColabFold.            at a 90% sequence overlap (-c 0.9 --cov-mode 1 --min-seq-id
It can be used as colabfold_batch input_file_or_directory                                0.3). All remaining sequences were clustered using MMseqs2 cluster -c
output_directory, supporting FASTA, A3M and CSV files as input.                          0.9 --cov-mode 1 --min-seq-id 0.3 and appended to the database.
                                                                                         We remove redundancy per cluster by keeping the most 10 diverse sequences
Faster MSA generation with MMseqs2. Generating MSAs for AlphaFold2                       using mmseqs filterresult --diff 10. The final database consists of
and RoseTTAFold is a time-consuming task. To improve their run time while                209,335,865 million representative sequences and 738,695,580 members (see the Data
maintaining a high prediction accuracy, we implemented optimized workflows               Availability section for the input files). We provide the MMseqs2 search workflow
using MMseqs2.                                                                           used in the server (Methods 2.2.1) as a standalone script (colabfold_search).

MSA generation by MMseqs2. ColabFold sends the query sequence to an MMseqs2              Template information. AlphaFold2 searches with HHsearch through a clustered
server11. It searches the sequence(s) with three iterations against the consensus        version of the PDB (PDB70, ref. 8) to find the 20 top ranked templates. To save
sequences of the UniRef30, a clustered version of the UniRef100 (ref. 29). We accept     time, we use MMseqs2 (ref. 10) to search against the PDB70 cluster representatives
hits with an E-value lower than 0.1. For each hit we realign its respective UniRef100    as a prefiltering step to find candidate templates. This search is also done as part
cluster member using the profile generated by the last iterative search, filter them     of the MMseqs2 API call on our server. Only the top 20 target templates according
(Methods 2.2.2) and add these to the MSA. This expanding search results in a             to E-value are then aligned by HHsearch. The accepted templates are given to
speed-up of ~10-fold given that only 29.3 million cluster consensus sequences are        AlphaFold2 as input features. This alignment step is done in the ColabFold client
searched instead of all 277.5 million UniRef100 sequences. Additionally, it has the      and therefore it requires the subset of the PDB70 containing the respective HMMs.
advantage of being more sensitive given that the cluster consensus sequences are used.   The PDB70 subset and the PDB mmCIF files are fetched from our server. For
We use the UniRef30 sequence profile to perform an iterative search against the BFD/     benchmarking, no templates are given to ColabFold.
MGnify or ColabFoldDB using the same parameters, filters and expansion strategy.
                                                                                         Modeling protein complexes with ColabFold. ColabFold offers protein complex
New diversity aware filter. To limit the number of hits in the final MSA we use          folding through the specialized AlphaFold-multimer model and through
the HHblits (v3.3.0) diversity filtering algorithm8 implemented in MMseqs2               manipulation of the residue index3. Here, we show the steps that we took for
in multiple stages. In the first stage, during UniRef cluster expansion, we filter       ColabFold to produce accurate protein complex predictions.
each individual UniRef30 cluster before adding the cluster members to the
MSA, such that no cluster pair has a higher maximum sequence identity than               Modeling of protein–protein complexes. We implemented two protein complex
95% (--max-seq-id 0.95). In the second stage, after realignment we                       prediction modes in ColabFold. One is based on AlphaFold-multimer4 and the
enable only the --qsc 0.8 threshold and disable all other thresholds (--qid              other is based on the manipulation of residue index in the original AlphaFold2
0 --diff 0 --max-seq-id 1.0). Additionally, the qsc filtering is                         model. Baek et al.3 show that RoseTTAFold is able to model complexes despite
used only if at least 100 hits are found (--filter-min-enable 100).                      being trained only on single chains. This is done by providing a paired alignment
In the last stage, during MSA construction we filter again with the following            and modifying the residue index. The residue index is used as an input to the
parameters: --filter-min-enable 1000 --diff 3000 --qid                                   models to compute positional embedding. In AlphaFold2 we find the same to be
0.0,0.2,0.4,0.6,0.8,1.0 --qsc 0 --max-seq-id 0.95. Here,                                 true, although surprisingly the paired alignment is often not needed (Fig. 2c).
we extended the HHblits filtering algorithm to filter within a given sequence            AlphaFold2 uses relative positional encoding with a cap at |i − j| ≥ 32, meaning
identity bucket such that it cannot eliminate redundancy across filter buckets. Our      that any pair of residues separated by 32 or more are given the same relative


Nature Methods | www.nature.com/naturemethods
Brief Communication                                                                                                                       NATuRe MeThods
positional encoding. By offsetting the residue index between two proteins to             Sampling of diverse structures. To reduce memory requirements, only a subset
be > 32, AlphaFold2 treats them as separate polypeptide chains. ColabFold                of the MSA is used as input to the model. Alphafold2, depending on model
integrates this for modeling complexes.                                                  configuration, subsamples the MSA to a maximum of 512 cluster centers and 1,024
    For homo-oligomeric complexes (Supplementary Fig. 4a) the MSA is copied              extra sequences. Changing the random seed can result in different cluster centers
multiple times for each component. Interestingly, it was found that providing a          and thus different structure predictions. ColabFold provides an option to iterate
separate MSA copy (padding by gap characters to extend to other copies) works            through a series of random seeds, resulting in structure diversity. Further structure
significantly better than concatenating from left to right.                              diversity can be generated by using the original or fine-tuned (use_ptm) model
    For hetero-oligomeric complexes (Supplementary Fig. 4b), a separate MSA is           parameters and/or enabling is_training to activate the stochastic (dropout)
generated for each component. The MSA is paired according to the chosen pair_            part of the model. Enabling the latter can be used to sample an ensemble of models
mode (section 2.4.2). Given that pLDDT is useful only for assessing local structure      for the uncertain parts of the structure prediction.
confidence, we use the fine-tuned model parameters to return the PAE for each
prediction. As illustrated in Supplementary Fig. 4c, the inter-PAE, the predicted        Custom MSAs. ColabFold enables researchers to upload their own MSAs. Any kind
TM-score or interface TM-score (both derived from PAE) can be used to rank and           of alignment tool can be used to generate the MSA. The uploaded MSA can be
assess the confidence of the predicted protein–protein interaction.                      provided in aligned FASTA, A3M, STOCKHOLM or Clustal format. We convert
                                                                                         the respective MSA format into A3M format using the reformat.pl script from
MSA pairing for complex prediction. A paired MSA helps AlphaFold2 to predict             the HH-suite8.
complexes more accurately only if orthologous genes are paired with each other.
We followed a similar strategy as Bryant et al.22 to pair sequences according to their   Lightweight 2D structure renderer. For visualization, we developed a matplotlib32
taxonomic identifier. For the pairing we search each distinct sequence of a complex      compatible module for displaying the 3D ribbon diagram of a protein structure
against the UniRef100 using the same procedure as described in section 2.2.1. We         or complex. The ribbon can be colored by residue index (N to C terminus)
return only hits that cover all complex proteins within one species and pair only        or by a predicted confidence metric (such as pLDDT). For complexes, each
the best hit (smallest E-value) with an alignment that covers the query to at least      protein can be colored by chain ID. Instead of using a 3D renderer, we instead
50%. The pairing is implemented in the new MMseqs2 module pairaln.                       use a 2D line plotting based technique. The lines that make up the ribbon are
    For prokaryotic protein prediction we additionally implemented the protocol          plotted in the order in which they appear along the z-axis. Furthermore, we
described in ref. 3 to pair sequences based on their distances in the genome as          add shade to the lines according to the z-axis. This creates the illusion of a
predicted from the UniProt accession numbers.                                            3D rendered graphic. The advantage over a 3D renderer is that the images are
                                                                                         very lightweight, can be used in animations and saved as vector graphics for
Taxonomic labels for MSA pairing. To pair MSAs for complex prediction, we                lossless inclusion in documents. Given that the 2D renderer is not interactive,
retrieve for each found UniRef100 member sequence the taxonomic identifier               we additionally included a 3D visualization option using py3Dmol33 in the
from the NCBI (National Center for Biotechnology Information) Taxonomy                   ColabFold notebooks.
database30. The taxonomic labels are extracted from the lowest common ancestor
field (‘common taxon ID’) of each UniRef100 sequence from the uniref100.                 Benchmarking ColabFold. We show with multiple datasets that ColabFold does
xml (2021_03) file.                                                                      not sacrifice accuracy for its much faster run times.

Speeding up AlphaFold2’s model evaluation. Our efforts in speeding up                    Benchmark with CASP14 targets. We compared AlphaFold-Colab and AlphaFold2
AlphaFold2’s MSA generation yielded large improvements in its run time.                  (commit b88f8da) against ColabFold using all CASP14 (ref. 2) targets.
However, we discovered multiple opportunities within AlphaFold2 to speed up its          ColabFold-AlphaFold2 (commit 2b49880) used UniRef30 (2021_03) (ref. 34)
model inference without sacrificing (or only sacrificing very little of) its accuracy.   and the BFD/MGnify or ColabFoldDB. ColabFold-RoseTTAFold (commit
                                                                                         ae2b519) was executed with papermill (https://github.com/nteract/papermill)
Avoid recompiling AlphaFold2 models. The AlphaFold2 models are compiled using            using the PyRosetta protocol28. ColabFold-RoseTTAFold-BFD/MGnify and
JAX31 to optimize the model for specific MSA or template input sizes. When no            ColabFold-AlphaFold2-BFD/MGnify used the same MSAs. AlphaFold-Colab
templates are provided, we compile once and, during inference, replace the weights       used the UniRef90 (2021_03), MGnify (2019_05) and the small BFD. AlphaFold2
from the other models, using the configuration of model 5. This saves 7 min of           used the full_dbs preset and default databases downloaded with the
compile time. When templates are enabled, model 1 is compiled and weights from           download_all_data.sh script. The 65 targets contain 91 domains, among
model 2 are used, model 3 is compiled and weights from models 4 and 5 are used.          these are 20 free-modeling targets with 28 domains. We compared the predictions
This saves 5 min of compile time. If the user changes the sequence or settings           against the experimental structures using TMalign (downloaded on 24 February
without changing the length or number of sequences in the MSA, the compiled              2021) (ref. 35).
models are reused without triggering recompilation.
                                                                                         Measuring run times for CASP14 benchmark. To provide more accurate run times
Avoid recompiling during batch computation. To avoid AlphaFold2 model                    we split the MSA generation and model inference measurements. MSA generation
recompilation for every protein AlphaFold2 provides a function to add padding            was repeated five times and the MSA generation times were averaged.
to the input MSA and templates called make_fixed_size. However, this                          ColabFold was executed using colabfold_batch. The MMseqs2 server
is not exposed in AlphaFold2. We used the function in our batch notebook                 that computes MSAs for ColabFold has 2 × 14 core Intel E5-2680v4 central
as well as in our command line tool colabfold_batch, to maximize GPU use                 processing units (CPUs) and 768 GB RAM. Each generated MSA was processed by
and minimize the need for model recompilation. We sort the input queries                 a single CPU core. Run times were computed from server logs.
by sequence length and process them in ascending order. We pad the input                      AlphaFold2 MSA generation run times were measured by running AlphaFold2
features by 10% (by default). All sequences that lie within the query length and         without models (providing an empty string to the --model_names parameter)
an additional 10% margin are not required to be recompiled, resulting in a large         on the same 2 × 14 core Intel E5-2680v4 CPUs and 768 GB RAM system. The
speed-up for short proteins.                                                             AlphaFold2 databases were stored on a software-RAID5 as implemented in Linux
                                                                                         (mdadm) composed of six Samsung 970 EVO Plus 1 TB NVMe drives. Run times
Recycle count. AlphaFold2 improves the predicted protein structure by recycling          for AlphaFold2 were taken from the features entry of the timings.json
(by default) three times, meaning that the prediction is fed multiple times through      file. For a fair comparison, AlphaFold2 was modified to allow HMMer and HHblits
the model. We exposed the recycle count as a customizable parameter given that           to access one CPU core.
additional recycles can often improve a model (Supplementary Fig. 6) at the cost of           All ColabFold and AlphaFold2 model inference run-time measurements were
a longer run time. We also implemented an option to specify a tolerance threshold        done on systems with 2 × 16 core Intel Gold 6242 CPUs with 192 GB RAM and 4x
to stop early. For some designed proteins without known homologous sequences,            Nvidia Quadro RTX5000 GPUs. Only one GPU was used in each run.
this helped to fold the final protein (Supplementary Fig. 5).                                 ColabFold-RoseTTAFold-BFD/MGnify and ColabFold-AlphaFold2-BFD/
                                                                                         MGnify used the same MSAs, and run times are shown only once.
Speed-up of predictions through early stop. AlphaFold2 computes five models                   AlphaFold-Colab was executed in the browser using a Google Colab Pro
through multiple recycles. We noted that for prediction of high certainty (pLDDT         account. The times for the homology search were taken from the notebook output
>85), all five models would often produce structures of very similar confidence, for     cell ‘Search against genetic databases’. The JackHMMer search uses eight threads.
some even without or with less than three recycles. To speed up the computation
we added a parameter to define an early stop criterion that halts additional model       Complex benchmark. We compare predictions of 17 ClusPro4,12 targets to their
inferences and stops recycling if a given pLDDT or (interface) predicted TM-score        native structures using DockQ (commit 3735c16) (ref. 36). We used colabfold_
threshold is reached.                                                                    batch (commit 45ad0e9) with BFD/MGnify in residue index manipulation
                                                                                         and AlphaFold-multimer mode to predict structures. We use MSA pairing as
Advanced features. In our investigation of AlphaFold2’s internal parameters we           described in section 2.4.2 and also add unpaired sequences. Models are ranked
realized that we could expose many of the internal parameters that might be useful       by predicted interface TM-score as returned by AlphaFold-multimer. The DockQ
to researchers trying to explore AlphaFold2’s full potential.                            AlphaFold-multimer reference numbers were provided by R. Evans.


                                                                                                                        Nature Methods | www.nature.com/naturemethods
NATuRe MeThods                                                                                            Brief Communication
Proteome benchmark. We predict the proteome of M. jannaschii. Of the 1,787             28. Chaudhury, S., Lyskov, S. & Gray, J. J. PyRosetta: a script-based interface for
proteins, we exclude the 25 proteins longer than 1,000 residues, leaving 1,762             implementing molecular modeling algorithms using Rosetta. Bioinformatics
proteins of 268 amino acids in average length. With the colabfold_search                   26, 689–691 (2010).
wrapper to MMseqs2 we search against the ColabFoldDB (section 2.3.2) in                29. Suzek, B. E. et al. UniRef clusters: a comprehensive and scalable alternative for
113 min on a system with an AMD EPYC 7402P 24-core CPU (no hyperthreading)                 improving sequence similarity searches. Bioinformatics 31, 926–932 (2015).
and 512 GB RAM. MMseqs2 had a maximum resident set size of 308 GB during               30. Federhen, S. The NCBI Taxonomy database. Nucleic Acids Res. 40,
the search. We then predict the structures on a single Nvidia Titan RTX with               D136–D143 (2012).
24 GB RAM in 46 h using only MSAs (no templates). For each query we stop early         31. Bradbury, J. et al. JAX: composable transformations of Python+NumPy
if any recycle iteration reaches a pLDDT of at least 85. Early stopping results in a       programs. Github https://github.com/google/jax (2018).
speed-up of 3.7-fold compared with the default and 4.8-fold compared with always       32. Hunter, J. D. Matplotlib: a 2D graphics environment. Comput. Sci. Eng. 9,
recompiling. AlphaFold2 (reduced_dbs) was run with the reduced_dbs preset and              90–95 (2007).
no template information was used. We changed the AlphaFold2 source code to             33. Rego, N. & Koes, D. 3Dmol.js: molecular visualization with WebGL.
utilize all CPU cores during the homology search.                                          Bioinformatics 31, 1322–1324 (2015).
     AlphaFold2 (reduced_dbs, v2.1.1), ColabFold (commit f5d0cec) default              34. Mirdita, M. et al. Uniclust databases of clustered and deeply annotated
and ColabFold Stop ≥ 85 have an average pLDDT of 90.68, 90.22 and 89.33,                   protein sequences and alignments. Nucleic Acids Res. 45, D170–D176 (2017).
respectively, for 50 randomly sampled proteins. These are the same proteins that       35. Zhang, Y. & Skolnick, J. TM-align: a protein structure alignment algorithm
were used to extrapolate the run time of AlphaFold2. Over all predictions, the             based on the TM-score. Nucleic Acids Res. 33, 2302–2309 (2005).
pLDDTs for the M. jannaschii proteome downloaded from the AlphaFoldDB,                 36. Basu, S. & Wallner, B. DockQ: a quality measure for protein–protein docking
ColabFold default and ColabFold Stop ≥ 85 are 89.75, 89.38 and 88.77, respectively.        models. PLoS One 11, e0161879 (2016).

Software used for analysis. Benchmark data analysis and visualization were done
with R/4.1.1, ggplot/3.3.5, cowplot/1.1.1 and lubridate/1.7.10. ColabFold-generated
                                                                                       Acknowledgements
                                                                                       The authors thank J. Söding for providing computational resources; R. Evans, J. Jumper
plots were made using matplotlib/3.1.3. TM-score analysis was done with
                                                                                       and T. Green for answering questions regarding AF2; M. Baek for the complex residue
TMalign/2021/02/24 and DockQ/3735c16.
                                                                                       trick; D.-Y. Kim for creating the ColabFold logo; P. Wang, J. Kosinski, S. Cha,
                                                                                       E. Guerrero-Araya, K. Dalton, K. Pan, Y. Eliaz, J. Kaczmarzyk, A. Ljubetič and J. Bard for
Reporting summary. Further information on research design is available in the
                                                                                       contributions and bug fixes; H. Onoda, K. Yamamoto, R. Kojima, Y. Peng and M. Ohue for
Nature Research Reporting Summary linked to this article.
                                                                                       contributions and bug fixes to localcolabfold; A. Markovich and J. Varga for notifying us
                                                                                       about MSA quality issues; and H. Alexander for providing the TOPAZ proteins as a single
Data availability                                                                      file to download. The authors also thank all users for using ColabFold and reporting issues.
ColabFold databases are freely (CC-BY-SA 4.0) available at https://colabfold.          This work used the Scientific Compute Cluster at GWDG, the joint data center of the
mmseqs.com. MSAs and structures produced during benchmarking: https://                 Max Planck Society for the Advancement of Science (MPG) and University of Göttingen.
wwwuser.gwdg.de/~compbiol/colabfold/manuscript. Input databases used                   M.M. acknowledges the BMBF CompLifeSci project horizontal4meta. M.S. acknowledges
for building ColabFold databases: UniRef30, https://uniclust.mmseqs.com;               support from the National Research Foundation of Korea grant [2019R1A6A1A10073437,
BFD, https://bfd.mmseqs.com; MGnify, http://ftp.ebi.ac.uk/pub/databases/               2020M3A9G7103933, 2021R1C1C102065, 2021M3A9I4021220]; New Faculty Startup
metagenomics/peptide_database/2019_05; PDB70, https://wwwuser.gwdg.                    Fund and the Creative-Pioneering Researchers Program through Seoul National
de/~compbiol/data/hhsuite/databases/hhsuite_dbs; MetaEuk, https://wwwuser.             University. Y.M. acknowledges support from Platform Project for Supporting Drug
gwdg.de/~compbiol/metaeuk/2019_11/MetaEuk_preds_Tara_vs_euk_profiles_                  Discovery and Life Science Research (Basis for Supporting Innovative Drug Discovery and
uniqs.fas.gz; SMAG, https://www.genoscope.cns.fr/tara/localdata/data/SMAGs-v1/         Life Science Research (BINDS)) from AMED under grant number JP21am0101107. S.O.
SMAGs_v1_concat.faa.tar.gz; TOPAZ, https://osf.io/gm564; MGV, https://portal.          is supported by NIH grants DP5OD026389 and R21AI156595, NSF grant MCB2032259
nersc.gov/MGV/MGV_v1.0_2021_07_08/mgv_proteins.faa; and GPD, http://                   and the Moore-Simons Project on the Origin of the Eukaryotic Cell, Simons Foundation
ftp.ebi.ac.uk/pub/databases/metagenomics/genome_sets/gut_phage_database/               735929LPI (https://doi.org/10.46714/735929LPI). Any opinions, findings and conclusions
GPD_proteome.faa.gz. Further datasets used for benchmarking ColabFold:                 or recommendations expressed in this material are those of the author(s) and do not
PFAM (Pfam-A.seed.gz and Pfam-A.full.gz), http://ftp.ebi.ac.uk/pub/databases/          necessarily reflect the views of the National Science Foundation.
Pfam/releases/Pfam34.0; and M. jannaschii proteome, https://uniprot.org/
proteomes/UP000000805 and https://ftp.ebi.ac.uk/pub/databases/alphafold/v1/            Author contributions
UP000000805_243232_METJA_v1.tar. Source data are provided with this paper.             M.M., K.S., S.O. and M.S. performed research and programming, M.M., S.O. and
                                                                                       M.S. jointly designed the research and wrote the manuscript. Y.M. provided the initial
Code availability                                                                      methodology for hetero-complex modeling and created an installer for use on local
ColabFold is free open-source software (MIT) and available at https://github.          servers. L.H. provided the initial benchmarking.
com/sokrypton/ColabFold. A locally installable version is available at https://
github.com/YoshitakaMo/localcolabfold. The ColabFold development version               Funding
shown in this manuscript is available at https://github.com/konstin/ColabFold.         Open access funding provided by Max Planck Society
The ColabFold server components are free open-source software (GPLv3) and
are available at https://github.com/soedinglab/mmseqs2-app. MMseqs2 is free
open-source software (GPLv3) and is available at https://mmseqs.com.                   Competing interests
                                                                                       The authors declare no competing interests.

References
24. Kluyver, T. et al. Jupyter Notebooks: a publishing format for reproducible         Additional information
    computational workflows. In Positioning and Power in Academic Publishing:          Supplementary information The online version contains supplementary material
    Players, Agents and Agendas (eds Loizides, F. & Schmidt, B.) 87–90 (IOS Press,     available at https://doi.org/10.1038/s41592-022-01488-1.
    2016).                                                                             Correspondence and requests for materials should be addressed to Milot Mirdita,
25. Eastman, P. et al. OpenMM7: rapid development of high performance                  Sergey Ovchinnikov or Martin Steinegger.
    algorithms for molecular dynamics. PLoS Comput. Biol. 13, e1005659 (2017).
26. Gal, Y. & Ghahramani, Z. Dropout as a Bayesian approximation: representing         Peer review information Nature Methods thanks David Jones and the other, anonymous,
    model uncertainty in deep learning. Preprint at arXiv https://doi.                 reviewer(s) for their contribution to the peer review of this work. Primary Handling
    org/10.48550/arxiv.1506.02142 (2016).                                              Editor: Arunima Singh in collaboration with the Nature Methods team. Peer reviewer
27. Krivov, G. G., Shapovalov, M. V. & Dunbrack Jr, R. L. Improved prediction of       reports are available.
    protein side-chain conformations with SCWRL4. Proteins 77, 778–795 (2009).         Reprints and permissions information is available at www.nature.com/reprints.




Nature Methods | www.nature.com/naturemethods
