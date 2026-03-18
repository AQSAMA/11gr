                                    nature communications

                                    Article                                                                                                  https://doi.org/10.1038/s41467-022-32007-7


                                    ProtGPT2 is a deep unsupervised language
                                    model for protein design
                                                                                                         1,3                            2                      1
                                    Received: 1 April 2022                            Noelia Ferruz             , Steffen Schmidt           & Birte Höcker

                                    Accepted: 13 July 2022

                                                                                      Protein design aims to build novel proteins customized for speciﬁc purposes,
                                                                                      thereby holding the potential to tackle many environmental and biomedical
                                        Check for updates                             problems. Recent progress in Transformer-based architectures has enabled
                                                                                      the implementation of language models capable of generating text with


1234567890():,;   1234567890():,;
                                                                                      human-like capabilities. Here, motivated by this success, we describe
                                                                                      ProtGPT2, a language model trained on the protein space that generates de
                                                                                      novo protein sequences following the principles of natural ones. The gener-
                                                                                      ated proteins display natural amino acid propensities, while disorder predic-
                                                                                      tions indicate that 88% of ProtGPT2-generated proteins are globular, in line
                                                                                      with natural sequences. Sensitive sequence searches in protein databases
                                                                                      show that ProtGPT2 sequences are distantly related to natural ones, and
                                                                                      similarity networks further demonstrate that ProtGPT2 is sampling unex-
                                                                                      plored regions of protein space. AlphaFold prediction of ProtGPT2-sequences
                                                                                      yields well-folded non-idealized structures with embodiments and large loops
                                                                                      and reveals topologies not captured in current structure databases. ProtGPT2
                                                                                      generates sequences in a matter of seconds and is freely available.



                                    Natural language processing (NLP) has seen extraordinary advances in        methods to solve protein research problems for decades2. Supervised
                                    recent years. Large pre-trained language models have drastically            NLP methods, where the input sequences are trained jointly with their
                                    transformed the NLP ﬁeld and with it, many of the tools we use in our       labels to produce predictive models, have been applied to various
                                    daily lives, such as chatbots, smart assistants, or translation machines.   tasks, such as detecting structural similarity or predicting stability3,4. A
                                    Analogies between protein sequences and human languages have long           remarkable collection of supervised language models applied to bio-
                                    been noted by us and others1,2. Protein sequences can be described as a     molecules is available in the BioSeq-BLM platform5,6. Nevertheless,
                                    concatenation of letters from a chemically deﬁned alphabet, the nat-        since the inception of the Transformer7, unsupervised learning, where
                                    ural amino acids, and like human languages, these letters arrange to        the training occurs on unlabeled data, has emerged as a versatile tool
                                    form secondary structural elements (“words”), which assemble to form        for language modeling. Several Transformer-based models, such as
                                    domains (“sentences”) that undertake a function (“meaning”). One of         TCR-BERT8, epiBERTope9, ESM10, ProtTrans11, or ProteinBERT12, have
                                    the most attractive similarities is that protein sequences, like natural    shown to be very competitive with other methods13,14. Most of these
                                    languages, are information-complete: they store structure and func-         models use BERT-like15 architectures and denoising autoencoding
                                    tion entirely in their amino acid order with extreme efﬁciency. With the    training objectives, i.e., they are pre-trained by corrupting the input
                                    extraordinary advances in the NLP ﬁeld in understanding and gen-            tokens in some way and trying to reconstruct the original sentence2.
                                    erating language with near-human capabilities, we hypothesized that         Although these models could be adjusted for generation16, their most
                                    these methods open a new door to approach protein-related problems          direct application is sequence embedding.
                                    from sequence alone, such as protein design.                                     Another important branch of language models beneﬁts from
                                         Although protein sequences and human languages are not with-           autoregressive training, i.e., models are trained to predict subsequent
                                    out dissimilarities, their analogies have stimulated applying NLP           words given a context. These models, the most well-known of which


                                    1
                                    Department of Biochemistry, University of Bayreuth, Bayreuth, Germany. 2Computational Biochemistry, University of Bayreuth, 95447 Bayreuth, Germany.
                                    3
                                    Present address: Institute of Informatics and Applications, University of Girona, Girona, Spain. e-mail: noelia.ferruz-capapey@uni-bayreuth.de


                                    Nature Communications | (2022)13:4348                                                                                                                 1
Article                                                                                              https://doi.org/10.1038/s41467-022-32007-7


are possibly the GPT-x series17, excel at generating long, coherent text—   previous ones in the sequence, and must do so for each sequence k in
sometimes to the extent that much debate has been raised about their        dataset (D):
potential misuse18. Protein autoregressive language models, such as
ProGen19–21, RITA22, and DARK23 have also been studied, and show the
potential of autoregressive Transformers for protein design. Moti-                                       D                 
vated by these works and the ever-increasing capabilities of English-                           LCLM =  ∑ log pθ wki ∣wk<i                      ð2Þ
                                                                                                           k =1
speaking models such as the GPT-x series, we wondered whether we
could train a generative model to (i) effectively learn the protein lan-
guage, (ii) generate ﬁt, stable proteins, and (iii) understand how these
sequences relate to natural ones, including whether they sample                  To learn the protein language, we used UniRef50 (UR50) (version
unseen regions of the protein space.                                        2021_04), a clustering of UniProt at 50% identity. We chose this dataset
     Here, we introduce ProtGPT2, an autoregressive Transformer             versus larger versions of UniParc (such as UR100) as it was previously
model with 738 million parameters capable of generating de novo             shown to improve generalization and performance for the ESM
protein sequences in a high-throughput fashion. ProtGPT2 has effec-         Transformers10. Uniref50’s sequences populate the entire protein
tively learned the protein language upon being trained on about 50          space, including the dark proteome, regions of the protein space
non-annotated million sequences spanning the entire protein space.          whose structure is not accessible via experimental methods or
ProtGPT2 generates protein sequences with amino acid and disorder           homology modeling28,29. For evaluation, we randomly excluded 10% of
propensities on par with natural ones while being “evolutionarily”          the dataset sequences—these sequences are not seen by ProtGPT2
distant from the current protein space. Secondary structure prediction      during the training process. The ﬁnal training datasets contained 44.9
calculates 88% of the sequences to be globular, in line with natural        and 4.9 million sequences for training and evaluation, respectively. We
proteins. Representation of the protein space using similarity networks     tokenized our dataset using the BPE algorithm30. The ﬁnal model is a
reveals that ProtGPT2 sequences explore ‘dark’ areas of the protein         decoder-only architecture of 36 layers and 738 million parameters.
space by expanding natural superfamilies. The generated sequences                Analogous to the GLUE benchmark31—a collection of tools that
show predicted stabilities and dynamic properties akin to their natural     computational linguists use to evaluate language models on different
counterparts. Since ProtGPT2 has been already pre-trained, it can be        tasks such as question answering or translation—we also developed a
used to generate sequences on standard workstations in a matter of          series of extrinsic tests to assess the quality of ProtGPT2-generated
seconds or be further ﬁnetuned on sequence sets of a user’s choice to       sequences. The following sections elaborate on how ProtGPT2 gen-
augment speciﬁc protein families. The model and datasets are avail-         erates de novo sequences with properties that resemble modern
able in the HuggingFace repository24 at (https://huggingface.co/            protein space.
nferruz/ProtGPT2). Since protein design has an enormous potential
to solve problems in ﬁelds ranging from biomedical to environmental         Statistical sampling of natural amino acid propensities
sciences25,26, we believe that ProtGPT2 is a timely advance towards         Autoregressive language generation is based on the assumption that
efﬁcient high-throughput protein engineering and design.                    the probability distribution of a sequence can be decomposed into the
                                                                            product of conditional next-word distributions (Eq. 1). However, there
Results                                                                     is still considerable debate about the best decoding strategy to emit
Learning the protein language                                               sequences from a model32. It is not uncommon that well-trained gen-
The major advances in the NLP ﬁeld can be partially attributed to the       eric language models that perform well in GLUE tasks generate inco-
scale-up of unsupervised language models. Unlike supervised learning,       herent gibberish or repetitive text depending on the sampling
which requires the labeling of each data point, self-supervised (or         procedure32. We brieﬂy summarize here the most used sampling
often named unsupervised) methods do not require annotated data,            strategies for language generation that we applied in this study.
thus promoting the use of ever-growing datasets such as Wikipedia or              Greedy search strategy selects the word with the highest prob-
the C4 Corpus27. Given both the growth of protein sequence databases        ability at each timestep. Although algorithmically simple, the gener-
and the lack of annotation for a signiﬁcant part of the protein space,      ated sequences are deterministic and soon also become repetitive
protein sequences have become great candidates for unsupervised             (Fig. 1a). Beam search tries to alleviate this problem by retaining the
training4,10,11 and now offer the opportunity to encode and generate        most probable candidates, although the resulting texts still suffer from
protein sequences.                                                          repetitiveness and are not as surprising as those from humans, which
     To achieve this goal, we trained a Transformer7 to produce a           tend to alternate low and high probability tokens32 (Fig. 1b). Lastly,
model that generates protein sequences. Language models are                 random sampling moves away from deterministic sampling by ran-
statistical models that assign probabilities to words and sentences.        domly picking a word out of the top-k most probable ones (Fig. 1c, d).
We are interested in a model that assigns high probability to sen-                In a recent study, Holtzman et al.32 investigated several sampling
tences (W) that are semantically and syntactically correct or ﬁt and        strategies to ﬁnd the best parameters for text generation. Inspired by
functional, in the case of proteins. Because we are interested in a         this work, we systematically generated sequences following different
generative language model, we trained the model using an auto-              sampling strategies and parameters (Fig. 1). To assess what sampling
regressive strategy. In autoregressive models, the probability of a         procedure generates the most natural-like sequences, we compared
particular token or word (wi) in a sequence depends solely on its           the amino acid propensities of the generated set to that found in
context, namely the previous tokens in the sequence. The total              natural protein sequences (Methods). As stated by Hoffmann et al., we
probability of a sentence (W) is the combination of the individual          also observe greedy and beam search to produce repetitive, determi-
probabilities for each word (wi):                                           nistic sequences, while random sampling dramatically improves the
                                                                            generated propensities (Fig. 1). Moreover, we also observe that high
                                    Y
                                    n                                     values of k are needed to generate sequences that resemble natural
                         p ðW Þ =     p wi ∣w<i                       ð1Þ   ones, i.e., our best results occur in the range of k > 800 and we speci-
                                     i
                                                                            ﬁcally chose k = 950 in this work (Fig. 1h). As observed with other
      We trained the Transformer by minimizing the negative log-            generative models33,34, our sampling improves when applying a repe-
likelihood over the entire dataset. More intuitively, the model must        tition penalty of 1.2. Consequently, we used these sampling parameters
learn the relationships between a word wi —or amino acid—and all the        for the rest of this work.


Nature Communications | (2022)13:4348                                                                                                             2
Article                                                                                                           https://doi.org/10.1038/s41467-022-32007-7




Fig. 1 | Examples with different sampling parameters for GPT2-large after the      can be degenerate (c) or not sample natural sequence propensities (g) for small
context input: ‘ten best things to do in Lisbon’ (a–d) and ProtGPT2 without        values of k. Larger values of k produce quality text (d) and sequences whose pro-
context (e–h). While greedy and beam search produce repetitive sentences (a, b)    pensities match natural ones. Repetitive and degenerative text are shown in blue
and protein sequences (e, f), sampling generates creative texts, which, however,   and orange, respectively.



ProtGPT2 sequences encode globular proteins                                        Table 1 | Disorder and secondary structure predictions of the
In order to evaluate ProtGPT2’s generated sequences in the context of              natural and ProtGPT2 dataset
sequence and structural properties, we created two datasets, one with
                                                                                                                            Natural dataset      ProtGPT2 dataset
sequences generated from ProtGPT2 using the previously described
                                                                                   IUPred3 (globular domains)               88.40%               87.59%
inference parameters, and the other with randomly chosen sequences
from UR50. Each dataset consists of 10,000 sequences. Since                        Ordered content                           79.71%              82.59%

ProtGPT2 was trained in an unsupervised manner, i.e., without                      Alpha-helical content                    45.19%               48.64%
including functional annotations, our analyses focus on validating the             Beta-sheet content                        41.87%              39.70%
structural and biochemical properties of ProtGPT2 sequences.                       Coil content                              12.93%               11.66%
     We ﬁrst studied disordered and secondary structural content in                (n = 10,000 independent sequences/dataset).
the datasets. It has been previously shown that approximately 14% of
the proteins found in bacteria and archaea are disordered28. To this
end, we ran IUPred335 to analyze if the ProtGPT2-generated sequences
are more prone to be disordered than a set of natural sequences.                   ProtGPT2 sequences are similar yet distant to natural ones
Interestingly, our analysis shows a similar number of globular domains             Proteins have diversiﬁed immensely in the course of evolution via
among the ProtGPT2-generated sequences (87.59%) and natural                        point mutations as well as duplication and recombination. Using
sequences (88.40%). Several methods have been reported that detect                 sequence comparisons, it is, however, possible to detect similarities
short intrinsically disorder regions36. Since our goal is to provide high-         between two proteins even when their sequences have signiﬁcantly
level comparisons of globularity and prevalent disorder across data-               diverged. We wondered how related ProtGPT2 sequences are to nat-
sets, we further performed an analysis of the protein sequences at the             ural ones. To this end, we utilized HHblits, a sensitive remote homol-
amino acid level using IUPred3. Remarkably, our results show a similar             ogy detection tool that uses proﬁle hidden Markov models to search
distribution of ordered/disordered regions for the two datasets, with              query sequences against a database38. We searched for homologs of
79.71 and 82.59% of ordered amino acids in the ProtGPT2 and natural                the 10,000 sequences in ProtGPT2’s dataset against the Uniclust30
datasets, respectively (Table 1).                                                  database39. For comparison purposes, we also performed the same
     We next investigated whether the similarities in disorder are a               search with the natural dataset using the same settings. In addition, to
consequence of equivalent secondary structure element content.                     analyze how completely random sequences would compare against
To this end, we computed PSIPRED37 predictions for the ProtGPT2                    ProtGPT2 ones, we also crafted a third dataset by randomly con-
and natural sequence datasets. The natural sequences display alpha-                catenating the 25 letters in the vocabulary.
helical, beta-sheet, and coil contents of 45.19, 41.87, and 12.93%,                     Because we want to provide a quantitative comparison of the
respectively. The ProtGPT2 dataset presented percentages of 48.64,                 datasets’ relatedness to modern protein space, we produced identity
39.70, and 11.66%, respectively.                                                   vs sequence length plots (Fig. 2). In detail, for each of the alignments
     These results indicate that ProtGPT2 generates sequences that                 found in Uniclust30, we depict the one with the highest identity and
resemble globular domains whose secondary structure contents are                   length. As a reference point in this sequence identity-length space, we
comparable to those found in the natural space.                                    use the HSSP curve40, a boundary set to deﬁne the conﬁdence of



Nature Communications | (2022)13:4348                                                                                                                             3
Article                                                                                                        https://doi.org/10.1038/s41467-022-32007-7




Fig. 2 | Pairwise sequence identities vs. alignment length for each of the data-   scoring identities and their distributions. While natural (a) and protGPT2 (b)
sets (a: natural (yellow), b: ProtGPT2 (green), and c: random (red)) as com-       sequences show similar percentages below the curve, 93% of the sequences in the
puted with HHblits against the Uniclust30 database. The lines depicted in red on   random dataset (c) do not have signiﬁcantly similar sequences in the Uniclust30
each plot represent the HSSP curve, which we use as a reference to compare the     database. Natural and ProtGPT2 datasets show signiﬁcant differences in the high-
three datasets40. Each plot shows a hexbin compartmentalization of the best-       identity range (n = 10,000 independent sequences/dataset).



protein sequence relatedness. Proteins whose identity falls below this             Here we produced ﬁve structure predictions per sequence. The mean
curve, an area known as the “twilight zone”, do not necessarily have               pLDDT of the dataset is 63.2 when taking the best-scoring structure
similar 3D structures nor are likely homologous. Since the sequences in            per sequence and 59.6 when averaging across all ﬁve predictions
the ProtGPT2 and random datasets are not the consequence of protein                per sequence. Moreover, 37% of sequences show pLDDT values over
evolution, we use the curve as a well-known threshold to compare the               70, in agreement with other recent studies23. A representation of all
datasets.                                                                          data points is shown in Supplementary Fig. 2a. Since pLDDT scores are
     When looking at the distribution of hits above and below the                  a proxy for structural order, we turned to the natural and random
curve, we observe that HHblits ﬁnds many hits in the Uniclust30                    datasets to see how they compare to ProtGPT2 sequences. In agree-
database that are related to the dataset of natural sequences (Fig. 2a).           ment with previous works, 66% of the sequences in the natural dataset
Speciﬁcally, out of the 10,000 dataset sequences, 9621 (96.2%) showed              were predicted with pLDDT values greater than 7043, giving an average
identities above the HSSP curve. Similarly, 9295 ProtGPT2-generated                value of 75.3 for the whole dataset (Supplementary Fig. 2b). In contrast,
sequences (93%) also have counterparts in the Uniclust30 database                  the predictions in the random dataset revealed a mean pLDDT value of
that align above the HSSP curve (Fig. 2b). Conversely, 93% of the ran-             44, with only 7.4% of sequences with pLDDT values over 70 (Supple-
domly generated sequences fall below this threshold (Fig. 2c). Despite             mentary Fig. 2c).
these similar patterns for the natural and ProtGPT2 datasets, the two                   To further validate the quality of the model, we performed
datasets show differences in their distribution of hits. With a one-               Rosetta-RelaxBB runs on the three datasets44. Rosetta Relax performs a
standard-deviation range of 31.5–69.7%, the natural dataset has a                  Monte Carlo optimization over the Rosetta energy function, which
higher mean identity than the ProtGPT2 set, with a range of 32.9–64.1%             results in different backbone and rotamer conformations. Lower
(Fig. 2a, b). The differences between the natural and ProtGPT2 se-                 Rosetta Energy conformers correlate with more relaxed structures45.
quence distributions are not statistically signiﬁcant (p value <0.05               The most recent Rosetta Energy Forceﬁeld (REF2015) strongly corre-
Kolmogorov–Smirnoff). However, substantial differences between the                 lates with experimental variables such as heat capacity, density, and
natural and ProtGPT2 datasets occur in the high-identity range (>90%).             enthalpy46. This scoring function reﬂects the thermodynamic stability
Although 365 sequences in the ProtGPT2 dataset have high-identity                  of one static protein conformation. Here we have performed Rosetta
sequences in Uniclust30, they correspond in all cases to alignments                Relax experiments for the 30,000 sequences of the three datasets
below 15 amino acids, whereas the natural dataset displays                         (Fig. 3a). A broad rule of thumb is that the total score (Rosetta Energy
760 sequences over 90% with an alignment length in the one-standard-               Units, REU) should lie between −1 and −3 per residue47. We observe
deviation range of 14.8–77.3 amino acids. These results suggest that               such distribution in the natural and ProtGPT2 datasets, with averages
ProtGPT2 effectively generates sequences that are distantly related to             of 1.90 and 1.73 REU/residue, respectively. As expected, the dataset of
natural ones but are not a consequence of memorization and                         random sequences showed an average value of 0.13 REU/residue.
repetition.                                                                             We further tested if ProtGPT2 sequences show similar dynamic
                                                                                   properties as natural sequences. Proteins are dynamic entities; without
ProtGPT2 generates ordered structures                                              their inherent ﬂexibility, they would not be capable of interacting with
One of the most important features when designing de novo sequen-                  other biomolecules and performing their functions in the cell48. To
ces is their ability to fold into stable ordered structures. We have               evaluate whether ProtGPT2 sequences show ﬂexibility patterns in the
evaluated the potential ﬁtness of ProtGPT2 sequences in comparison                 same range as natural proteins, we randomly selected 12 sequences per
to natural and random sequences in the context of AlphaFold pre-                   dataset and ran three replicas of molecular dynamics (MD) of 100 ns
dictions, Rosetta Relax scores, and molecular dynamics (MD)                        each, totaling 108 trajectories and an aggregate time of 10.8 micro-
simulations.                                                                       seconds (Methods). To ensure that the dynamics observed during the
     AlphaFold41,42 produces a per-residue estimate of its conﬁdence               simulations were not an artifact of different pLDDT values—and hence
on a scale from 0–100 (pLDDT). This score has been shown to correlate              possible different disorder predictions—we made sure that differences
with order43: Low scores (pLDDT > 50) tend to appear in disordered                 among dataset-pLDDT mean values were not statistically different
regions, while excellent scores (pLDDT > 90) appear in ordered ones43.             (Supplementary Fig. 3). The Root Mean Square Deviation means for


Nature Communications | (2022)13:4348                                                                                                                            4
Article                                                                                                          https://doi.org/10.1038/s41467-022-32007-7


                                                                                       number signiﬁcantly higher than the number observed in a network
                                                                                       produced with the same settings but excluding ProtGPT2 sequences
                                                                                       (Supplementary Fig. 6)— strongly suggesting that ProtGPT2 generates
                                                                                       sequences that bridge separate islands in protein space. We select six
                                                                                       examples across different areas of the network from topologically
                                                                                       different SCOPe classes to showcase ProtGPT2 sequences at the
                                                                                       structural level (Fig. 4). In particular, we report an all-β (751), two α/β
                                                                                       (4266, 1068), one membrane protein (4307), an α + β (486) and all-α
                                                                                       (785) structures. These structures illustrate ProtGPT2’s versatility at
                                                                                       generating de novo structures. For each case, we searched the most
                                                                                       similar protein structure found in the PDB database using FoldSeek58.
                                                                                       ProtGPT2 generates well-folded all-β structures (751, 4307), which
                                                                                       despite recent impressive advances59, have for long remained very
                                                                                       challenging60. ProtGPT2 also produces membrane proteins (4307),
Fig. 3 | Comparison of Rosetta and molecular dynamics calculations among the
                                                                                       which pose a difﬁcult target for protein design due to the challenges at
three datasets. a Average Rosetta energy units per residue for the three datasets.
                                                                                       specifying structure within the membrane and the laborious experi-
AlphaFold prediction structures were used as input for the Rosetta RelaxBB pro-
                                                                                       mental characterizations61. Besides the generation of natural fold
tocol. 10,000 structures were run per dataset, one replica per system. b Root mean
square deviation (RMSD) distribution for each MD dataset as computed by aver-
                                                                                       representatives, ProtGPT2 also produces previously unreported
aging RMSDs independently for each trajectory, represented as a boxplot. Twelve        topologies. For example, we report protein 4266, whose topology
structures were simulated per dataset, three replicas per system. In both plots, the   does not match any of the currently reported structures in the PDB,
median is indicated as a black line; boxes depict the interquartile range (IQR), and   with a low DALI Z-score of 5.4 and an RMSD of 3.0 Å to PDB 5B48 over
whiskers represent 1.5 x IQR. Points outside this range are displayed as individual    67 residues (identity 9%).
data points.                                                                                Nevertheless, possibly the most remarkable property of
                                                                                       ProtGPT2 sequences is their signiﬁcant deviation from all previously
                                                                                       designed de novo structures, which often feature idealized topologies
each of the trajectories in the natural and ProtGPT2 datasets resulted                 with loops and minimal structural elements. De novo proteins have the
in average values of 2.93 and 3.12 Å, respectively (Fig. 3b). As expected,             advantage of not carrying any evolutionary history and are thus
the random sequences showed signiﬁcant deviations during the tra-                      amenable as a scaffold for virtually any function, but in practice, the
jectories, with an average of 9.41 Å. While ProtGPT2 sequences showed                  lack of embodiments and longer loops hamper the design of crevices,
higher values than the natural ones, the distributions are not sig-                    surfaces, and cavities—necessary for the interaction with other mole-
niﬁcantly different (Mann–Whitney U-test, p value 0.39). The results                   cules and function realization. ProtGPT2 sequences resemble the
indicate that ProtGPT2 sequences might have similar dynamic prop-                      complexity of natural proteins, with multifaceted surfaces capable of
erties as proteins found in nature. The complete list of the trajectories’             allocating interacting molecules and substrates, thus paving the way
RMSD is presented in Supplementary Figs. 4, 5.                                         for functionalization. In Fig. 4, we show structures 486 and 1060, two
                                                                                       examples of such complex structures. In particular, 1068 shows a TIM-
ProtGPT2 transcends the boundaries of the current pro-                                 barrel fold, a topology which to date has met impressive success in de
tein space                                                                             novo design62–64, but whose idealized structure has nevertheless pro-
Several studies tried to reduce the large dimensionality of protein                    ven challenging to extend via additional secondary elements and
sequences into a few discernible dimensions for their analysis. Most                   longer loops65,66.
representation methods consist of (i) hierarchical classiﬁcations of
protein structures such as the ECOD and CATH databases49,50, (ii)                      Preserved functional hotspots
Cartesian representations51, and similarity networks52,53. We recently                 Visual inspection of the structural superimposition of the best hits
represented the structural space in a network that showed proteins as                  found with FoldSeek revealed several instances where the sidechains
nodes, linked when they have a homologous and structurally-similar                     of ligand-interacting residues are conserved. Two examples are shown
fragment in common54 and made the results available in the Fuzzle                      in Fig. 5. The natural structure most similar to sequence 357 (Fig. 5a)
database55. The network represented 25,000 domains from the seven                      corresponds to PDB code 1X0P (chain A), a blue-light sensor domain
major SCOP classes and showed that the modern known protein space                      that binds FAD. When superimposing the structures, we observe that
has both connected and “island-like” regions.                                          357 has retained the sidechain binding hotspots, with three residues
     It is implausible that evolution has explored all possible                        identical (D169, Q150, and N131) and two different but capable of
protein sequences56. Therefore, the challenge has been posed                           forming the same interactions, Lysine at position R165 and Histidine at
whether we can design proteins that populate unexplored—or                             position K127. Sequence 475 (Fig. 5b) is most similar to PDB code 5M1T
dark—regions of the protein space and if, by doing so, we can design                   (chain A), a phosphodiesterase that folds into a TIM-barrel and binds to
novel topologies and functions56. Here, we integrated the                              the bacterial second messenger cyclic di-3′,5′-guanosine monopho-
ProtGPT2 sequences into our network representation of the protein                      sphate (PDB three-letter code C2E). Out of the ﬁve sidechain-
space. To this end, we generated an HMM proﬁle for each                                interacting residues, the ProtGPT2 sequence preserves three resi-
SCOPe2.07 and ProtGPT2 sequence, compared them in an all-                              dues (Q455, R473, and E469), and includes one substitution for
against-all fashion using HHsearch and represented the networks                        another residue capable of hydrogen-bonding (aspartic acid for Q513).
with Protlego57. To avoid that speciﬁc sequences with several                          It is remarkable to note that ProtGPT2 has generated these sequences
alignments end up represented by the same node in the network, we                      in a zero-shot fashion, i.e., without further ﬁnetuning in these two
duplicate entries with two non-overlapping alignments, as pre-                         particular folds. These results have impactful consequences for pro-
viously described54.                                                                   tein engineering because ProtGPT2 appears to preserve binding
     The network contains 59,612 vertices and 427,378 edges, com-                      positions in the generated sequences, despite the low identities (31.1
prising 1847 components or ‘island-like’ clusters (Fig. 4). The major                  and 29.2% for 357 and 45, respectively), and can be used to augment
component accumulates more than half of the nodes (30,690)—a                           the repertoires of speciﬁc folds and families.



Nature Communications | (2022)13:4348                                                                                                                           5
Article                                                                                                              https://doi.org/10.1038/s41467-022-32007-7




              785
          6EOU_A (26 %)
           pLDDT: 94.8




                                                                                                                                                 751
                                                                                                                                             4GZV_H (13 %)
                                                                                                                                              pLDDT: 81.4




                  1068
              3CT7_A (28%)
               pLDDT: 90.2




                                                                                                                                                  4266
                                                                                                                                            *5B48_C (9%, 67aa)
                                                                                                                                               pLDDT: 72.5




                                           486                                                            4307
                                      2HIY_B (23.2 %)                                                 3QRC_B (18 %)
                                        pLDDT: 94.8                                                    pLDDT: 70.4


                      a: All alpha proteins              c: ( / ) proteins              e: Multi-domain proteins                        g: Small proteins
                      b: All beta proteins               d: ( + ) proteins              f: Membrane/cell surface proteins               ProtGPT2

Fig. 4 | An overview of the protein space and examples of proteins generated by        (751), α/β (4266 and 1068), membrane protein (4307), α+β (486), and all-α (785).
ProtGPT2. Each node represents a sequence. Two nodes are linked when they have         The selected structures are colored according to the class of their most similar hit.
an alignment of at least 20 amino acids and 70% HHsearch probability. Colors           The structures were predicted with AlphaFold, and we indicate the code of the
depict the different SCOPe classes, and ProtGPT2 sequences are shown in white. As      most similar structure in the PDB as found by FoldSeek58, except for protein 4266,
examples, we select proteins of each of the major ﬁve SCOP classes: all-β structures   where no structures were found.




Discussion                                                                             the dark proteome and areas traditionally regarded as very challenging
The design of de novo proteins harnessing artiﬁcial intelligence                       in the protein design ﬁeld, such as all-β structures and membrane
methods has been meeting incredible success in the last 2 years10,67,68.               proteins. Visual superimposition of ProtGPT2 proteins with distantly
Motivated by the unprecedented advances in NLP, we have imple-                         related natural protein structures reveals that ProtGPT2 has also cap-
mented a generative language model, ProtGPT2, which has effectively                    tured functional determinants, preserving ligand-binding interactions.
learned the protein language. ProtGPT2 can generate sequences that                     As the design of artiﬁcial proteins can solve many biomedical and
are distantly related to natural ones and whose structures resemble the                environmental problems, we see extraordinary potential in our protein
known structural space, with non-idealized complex structures. Since                   language model. ProtGPT2 designs ﬁt globular proteins in a matter of
ProtGPT2 has been trained on the entire sequence space, the                            seconds without requiring further training on a standard workstation.
sequences produced by the model can sample any region, including                       ProtGPT2 can be conditioned towards a particular family, function, or


Nature Communications | (2022)13:4348                                                                                                                                     6
Article                                                                                                            https://doi.org/10.1038/s41467-022-32007-7


                                  a                                                   b
                                                                                           475

                                   357                                                5M1T_A

                                 1X0P_A




                                                     FAD                                                 Q513

                                D169                        Q150                                   C2E

                                                                                            R614
                                                                                                                              R473
                                                                           K127


                                                                                          E469
                                 R165                                                                                    Q455
                                                                      N131

Fig. 5 | Superimposition of the predicted structures for sequences 357 and 475        lysine and Q150 to histidine). b Structural alignment of 475 with pdb 5M1T (chain A)
and the respective top scoring proteins in FoldSeek. a Structural alignment of        depicting ﬁve sidechain-interacting residues with ligand C2E. All amino acids in 475
357 with pdb 1X0P (chain A, blue). Shown are ﬁve residues in 1X0P that interact via   are conserved except for residue R614, which was substituted by a glycine. The PDB
their sidechains with the ligand FAD. Of these, three are identical in 357, and       structures are shown in color with their sidechains in a thinner representation.
another two correspond to substitutions to the same amino acid type (R165 to




fold by ﬁnetuning the model on a set of sequences of a user’s choice. In              respectively. We produced two datasets, one using a block size
this context, ProtGPT2 will enable the screening for proteins with                    of 512 tokens, and another one with 1024 tokens. The results shown
similarities to natural proteins in order to improve, ﬁne-tune or alter a             in this work correspond to a model trained with a block size of
speciﬁc biochemical function of a natural protein. Large-scale                        512 tokens.
screening of ProtGPT2-designed protein libraries might identify pro-
teins with folds not captured in structural databases and functions that              Model pre-training
have no related counterpart in the natural space. ProtGPT2 constitutes                We use a Transformer decoder model as architecture for our training
a big step forward towards efﬁcient protein design and generation, and                which processes input sequences tokenized with a BPE strategy. The
lays the groundwork for future experimental studies exploring the                     model uses during training the original dot-scale self-attention as
structural and functional parameters of designed proteins, and their                  introduced by ref. 7. The model consist of 36 layers with a model
subsequent real-world applications. Future efforts include the inclu-                 dimensionality of 1280. The architecture matches that of the pre-
sion of conditional tags, which will enable the controlled generation of              viously released GPT2-large Transformer17, which was downloaded
speciﬁc functions.                                                                    from HuggingFace24. Model weights were reinitialized prior to training.
                                                                                      The model was optimized using Adam (β1 = 0.9, β2 = 0.999) with a
Methods                                                                               learning rate of 1e-03. For our main model, we trained 65,536 tokens
Vocabulary encoding                                                                   per batch (128 GPUs × 512 tokens). A batch size of 8 per device was
We use a BPE30 tokenizer to train the vocabulary of our dataset. BPE is a             used, totaling 1024. The model trained on 128 NVIDIA A100s in 4 days.
sub-word tokenization algorithm that ﬁnds the most frequently used                    Parallelism of the model was handled with DeepSpeed69.
word roots, ensuring better performance than one-hot tokenization
and avoiding the out-of-vocabulary problem. Given the size of Uni-                    Model inference
ref50, we used Swiss-Prot (2021_04) containing >0.5 M sequences to                    We systematically sampled sequences using our main model using
train our tokenizer. Following the training strategy of GPT217, our ﬁnal              different inference parameters. In particular, we varied the repetition
vocabulary contained 50,256 tokens that correspond to the most                        penalty from a range of 1.1 to 3.0 at each 0.1 units, top_k from 250 to
widely reused oligomers in protein space, with an average size of four                1000 sampling every 50 units, and a top_p from 0.7 to 1.0 with a
amino acids per token (Supplementary Fig. 1). Learned positional                      window of 0.05 units. 100 sequences were produced for each sam-
embeddings were used as in the original GPT2.                                         pling parameter set and the frequency of their amino acids compared
                                                                                      to natural sequences. We observed which parameters produced
Dataset preparation                                                                   fewer differences in the set of the seven most common amino acids in
We took Uniref50 version 2021_04 as the dataset for training, con-                    natural sequences. We also explored the beam search algorithm for
taining 49,874,565 sequences. 10% of the sequences were randomly                      beams in the range 50 to 100 using a window of 1 unit but it produced
selected to produce the validation dataset. The ﬁnal training and                     worse matches in all cases. To determine amino acid frequencies in
validation datasets contained 44.88 and 4.99 million sequences,                       natural sequences for comparison to ProtGPT2 samples, we


Nature Communications | (2022)13:4348                                                                                                                                   7
Article                                                                                             https://doi.org/10.1038/s41467-022-32007-7


randomly picked 1 million sequences from the Uniref50 dataset. The        previous works Fuzzle54,55 and Protlego57. Detection of similar topolo-
best matching parameters were further downsampled with ﬁner               gies was determined with FoldSeek58.
windows and their frequencies compared with radar plots, as shown
in Fig. 1 in the main text. The best performing parameters in our         Molecular dynamics simulations
dataset were top_k 950, repetition penalty of 1.2, and default tem-       Simulation systems were built and run with the software HTMD71. In all
perature and top_p values of 1.                                           cases, systems comprised solvated all-atom cubic boxes. Simulation
                                                                          boxes consisted of a protein centered at the origin of coordinates and
Sequence dataset generation                                               explicit solvent molecules and neutralizing NaCl ions were added to
Three sequence datasets were produced to compare their properties.        each box. The Amber 19SB forceﬁeld was used72. Three replicas were
The ProtGPT2 dataset was generated by sampling 1000 batches of            constructed per sequence. All systems were minimized, equilibrated,
100 sequences, each with the selected inference parameters and a          and run with ACEMD73 using default parameters: each system was
window context of 250 tokens. This step produced 100,000 sequen-          minimized and relaxed under NPT conditions for 1 ns at 1 atm and
ces. We ﬁltered from this set those sequences whose length had            300 K using a time-step of 4 fs, rigid bonds, cutoff of 9 Å, and PME for
been cut due to the window context, giving a total of 29,876 sequen-      long-range electrostatics. Heavy protein and ligand atoms were con-
ces. From this set, we randomly selected 10,000 sequences.                strained by a 10 kcal/mol/Å2 spring constant. Production simulations
Their average length is 149.2 ± 50.9 amino acids. The natural dataset     were run in the NVT ensemble using a Langevin thermostat with a
was created by randomly sampling 100,000 sequences from Uni-              damping of 0.1 ps−1 and a hydrogen mass repartitioning scheme to
ref50. 10,000 of these sequences were further chosen to ensure their      achieve timesteps of 4 fs74.
average and standard deviation lengths matched that of the ProtGPT2
dataset sequences. The random dataset was created by concatenating        Rosetta calculations
the 25 amino acids that appear in UniRef50, which includes the            Rosetta Relax runs were produced with the Rosetta Software Suite
20 standard amino acids and other IUPAC codes such as “X”, “B”, “U”,      v3.1244 using as input structure the best-scoring prediction from
“O”, and “Z”, by randomly concatenating them into sequences with a        AlphaFold.
length taken from a normal distribution between 5 and 267
amino acids.                                                              Reporting summary
                                                                          Further information on research design is available in the Nature
Homology detection                                                        Research Reporting Summary linked to this article.
Each sequence in the three 10k datasets was searched for similarity
against the PDB70 and uniclust30 databases using HHblits70. We used       Data availability
the Uniclust30 database version 2018_08 and the pdb70 version             The model weights are publicly available in the HuggingFace
2021_04. As HHblits produces a list of alignments we selected all those   repository: https://huggingface.co/nferruz/ProtGPT2 and Zenodo:
over the HSSP curve as possible matches, and from these, selected the     https://doi.org/10.5281/zenodo.6796843 [https://zenodo.org/record/
largest alignment. Thus, for each sequence in each dataset, the longest   6796843#.YswB9XbMIVA]. The dataset for training is available at:
and the highest identity scoring alignment was selected and repre-        https://huggingface.co/datasets/nferruz/UR50_2021_04. The three
sented in Fig. 2.                                                         sequence datasets in this work are available at: https://huggingface.co/
                                                                          datasets/nferruz/dataset_fastas. The AlphaFold predictions for the
Disorder prediction                                                       three datasets are available at https://huggingface.co/datasets/
IUPred3 was run on ProtGPT2 and natural datasets using all                nferruz/dataset_alphafold. The Uniref50 original database version
three possible options to detect shorter (“short”) or longer (“longer”)   21_04 is available at https://ftp.uniprot.org/pub/databases/uniprot/
unstructured regions, as well as structured regions (“glob”)35. Ordered   previous_releases/release-2021_04/. The Uniclust30 database version
content was determined with the “short” option. The output of the         2018_08 is available at http://gwdu111.gwdg.de/~compbiol/uniclust/
“glob” analysis also reports if any structured, globular domain was       2018_08/uniclust30_2018_08_hhsuite.tar.gz.
found, as shown in Table 1. We ran secondary structure prediction
using PSIPRED v4.0 for each sequence in natural and ProtGPT2              Code availability
datasets37. The alignments of the abovementioned HHblits searches         The model was trained with the HugginFace transformers Trainer
were used as multiple sequence alignments. We computed the per-           version 4.14.1. The code and documentation are available here: https://
centages for each secondary element by dividing the number of amino       huggingface.co/docs/transformers/main_classes/trainer.
acids with a certain prediction by the total number of amino acids with
a conﬁdence value of 5 or more.                                           References
                                                                          1.   Yang, K. K., Wu, Z. & Arnold, F. H. Machine-learning-guided directed
AlphaFold2 structure prediction                                                evolution for protein engineering. Nat. Methods 16, 687–694 (2019).
We predicted ﬁve structures for each sequence in the ProtGPT2             2.   Ferruz, N. & Höcker, B. Controllable protein design with language
dataset using AlphaFold ColabFold batch v1.241.                                models. Nat. Mach. Intell. 4, 521–532 (2022).
                                                                          3.   Bepler, T. & Berger, B. Learning the protein language: evolution,
Network construction                                                           structure, and function. Cell Syst. 12, 654–669.e3 (2021).
Sequences in the ProtGPT2 and SCOP 2.07 ﬁltered at 95% datasets were      4.   Alley, E. C., Khimulya, G., Biswas, S., AlQuraishi, M. & Church, G. M.
joined. For each sequence, we produced a multiple sequence align-              Uniﬁed rational protein engineering with sequence-based deep
ment (MSA) using HHblits against the database Uniclust 2018_08.                representation learning. Nat. Methods 16, 1315–1322 (2019).
Hidden Markov model proﬁles were produced for each MSA using              5.   Li, H. L., Pang, Y. H. & Liu, B. BioSeq-BLM: a platform for analyzing
HHblits70, and an all-against-all search for each proﬁle was performed         DNA, RNA and protein sequences based on biological language
using HHsearch38. The network was constructed by representing every            models. Nucleic Acids Res. 49, e129–e129 (2021).
sequence as a node, and linking two nodes whenever they have an           6.   Liu, B., Gao, X. & Zhang, H. BioSeq-Analysis2.0: an updated plat-
alignment of at least 20 amino acids with 70% HHsearch probability.            form for analyzing DNA, RNA and protein sequences at sequence
Extensive details on the all-against-all comparison and network con-           level and residue level based on machine learning approaches.
struction, and tools to generate the networks can be found in our              Nucleic Acids Res. 47, e127–e127 (2019).


Nature Communications | (2022)13:4348                                                                                                              8
Article                                                                                                  https://doi.org/10.1038/s41467-022-32007-7


7.  Vaswani, A. et al. Transformer: attention is all you need. In Advances    31.   Wang, A. et al. GLUE: a multi-task benchmark and analysis platform
    in Neural Information Processing Systems 5999–6009 (2017).                      for natural language understanding. Preprint at arXiv (2018).
8. Wu, K. et al. TCR-BERT: learning the grammar of T-cell receptors for       32.    Holtzman, A., Buys, J., Du, L., Forbes, M. & Choi, Y. The curious case
     ﬂexible antigen-xbinding analyses. Preprint at bioRxiv https://doi.             of neural text degeneration. CEUR Workshop Proc. 2540, (2019).
     org/10.1101/2021.11.18.469186 (2021).                                    33.    Keskar, N. S., McCann, B., Varshney, L. R., Xiong, C. & Socher, R.
9. Park, M., Seo, S., Park, E. & Kim, J. EpiBERTope: a sequence-based                CTRL: a conditional transformer language model for controllable
     pre-trained BERT model improves linear and structural epitope                   generation. Preprint at arxiv (2019).
     prediction by learning long-distance protein interactions effec-         34.    Madani, A. et al. ProGen: language modeling for protein genera-
     tively. Preprint at bioRxiv https://doi.org/10.1101/2022.02.27.                 tion. Preprint at bioRxiv https://doi.org/10.1101/2020.03.07.
     481241 (2022).                                                                  982272 (2020).
10. Rives, A. et al. Biological structure and function emerge from scal-      35.    Abor Erd, G. ´, Os, ˝, Atyásaty´atyás Pajkos, M. ´, Dosztányi, Z. &
    ing unsupervised learning to 250 million protein sequences. Proc.                Dosztányi, D. IUPred3: prediction of protein disorder enhanced
    Natl. Acad. Sci. 118, e2016239118 (2021).                                        with unambiguous experimental annotation and visualization of
11. Elnaggar, A. et al. ProtTrans: Towards Cracking the Language of                  evolutionary conservation. Nucleic Acids Res. 49,
    Lifes Code Through Self-Supervised Deep Learning and High Per-                   W297–W303 (2021).
    formance Computing. In IEEE Transactions on Pattern Analysis and          36.    Tang, Y. J., Pang, Y. H. & Liu, B. DeepIDP-2L: protein intrinsically
    Machine Intelligence. https://doi.org/10.1109/TPAMI.2021.3095381.                disordered region prediction by combining convolutional atten-
12. Brandes, N., Ofer, D., Peleg, Y., Rappoport, N. & Linial, M. Pro-                tion network and hierarchical attention network. Bioinformatics 38,
     teinBERT: a universal deep-learning model of protein sequence and               1252–1260 (2022).
     function. Bioinformatics 38, 2102–2110 (2022).                           37.   Buchan, D. W. A. & Jones, D. T. The PSIPRED protein analysis
13. Yang, K. K., Lu, A. X. & Fusi, N. K. Convolutions are competitive with          workbench: 20 years on. Nucleic Acids Res. 47,
     transformers for protein sequence pretraining. Preprint at bioRxiv             W402–W407 (2019).
     https://doi.org/10.1101/2022.05.19.492714 (2022).                        38.    Söding, J. Protein homology detection by HMM-HMM comparison.
14. Rao, R. et al. Evaluating protein transfer learning with TAPE. Adv.              Bioinformatics 21, 951–960 (2005).
     Neural Inf. Process. Syst. 32, 9689–9701 (2019).                         39.    Mirdita, M. et al. Uniclust databases of clustered and deeply
15. Devlin, J., Chang, M.-W., Lee, K. & Toutanova, K. BERT: pre-training             annotated protein sequences and alignments. Nucleic Acids Res.
     of deep bidirectional transformers for language understanding.                  45, D170 (2017).
     Preprint at arXiv:1810.04805 (2018).                                     40.    Rost, B. Twilight zone of protein sequence alignments. Protein Eng.
16. Johnson, S. R., Monaco, S., Massie, K. & Syed, Z. Generating novel               Des. Sel. 12, 85–94 (1999).
     protein sequences using Gibbs sampling of masked language                41.   Mirdita, M. et al. ColabFold: making protein folding accessible to
     models. Preprint at bioRxiv https://doi.org/10.1101/2021.01.26.                all. Nat. Methods 19, 679–682 (2022).
     428322 (2021).                                                           42.    Jumper, J. et al. Highly accurate protein structure prediction with
17. Radford, A. et al. Language models are unsupervised multitask                    AlphaFold. Nature 596, 583–589 (2021).
     learners. https://github.com/codelucas/newspaper (2018).                 43.    Tunyasuvunakool, K. et al. Highly accurate protein structure pre-
18. OpenAI says its text-generating algorithm GPT-2 is too dangerous                 diction for the human proteome. Nature 596, 590–596 (2021).
     to release. https://slate.com/technology/2019/02/openai-gpt2-            44.    DiMaio, F., Leaver-Fay, A., Bradley, P., Baker, D. & André, I. Mod-
     text-generating-algorithm-ai-dangerous.html (2019).                             eling symmetric macromolecular structures in Rosetta3. PLoS
19. Madani, A. et al. ProGen: language modeling for protein genera-                  ONE 6, e20450 (2011).
     tion. (2020).                                                            45.    Sauer, M. F., Sevy, A. M., Crowe, J. E. & Meiler, J. Multi-state design
20. Madani, A. et al. Deep neural language modeling enables func-                    of ﬂexible proteins predicts sequences optimal for conformational
      tional protein generation across families. Preprint at bioRxiv                 change. PLOS Comput. Biol. 16, e1007339 (2020).
      https://doi.org/10.1101/2021.07.18.452833 (2021).                       46.    Alford, R. F. et al. The Rosetta all-atom energy function for mac-
21. Nijkamp, E. et al. ProGen2: exploring the boundaries of protein                  romolecular modeling and design. J. Chem. Theory Comput. 13,
     language models. Preprint at arxiv https://doi.org/10.48550/arxiv.              3031 (2017).
     2206.13517 (2022).                                                       47.   Wedemeyer, M. J., Mueller, B. K., Bender, B. J., Meiler, J. & Volkman,
22. Hesslow, D. et al. RITA: a Study on Scaling Up Generative Protein               B. F. Modeling the complete chemokine-receptor interaction.
      Sequence Models. Preprint at arXiv 2205.05789 (2022).                         Methods Cell Biol. 149, 289–314 (2019).
23. Moffat, L., Kandathil, S. M. & Jones, D. T. Design in the DARK:           48.    Miller, M. D. & Phillips, G. N. Moving beyond static snapshots:
      learning deep generative models for de novo protein design. Pre-               protein dynamics and the protein Data Bank. J. Biol. Chem. 296,
      print at bioRxiv https://doi.org/10.1101/2022.01.27.478087 (2022).             100749 (2021).
24. Wolf, T. et al. HuggingFace’s transformers: state-of-the-art natural      49.    Cheng, H. et al. ECOD: an evolutionary classiﬁcation of protein
      language processing. Preprint at arXiv 1910.03771 (2019).                      domains. PLoS Comput. Biol. 10, e1003926 (2014).
25. Campeotto, I. et al. One-step design of a stable variant of the           50.    Sillitoe, I. et al. CATH: increased structural coverage of functional
      malaria invasion protein RH5 for use as a vaccine immunogen.                   space. Nucleic Acids Res. 49, D266–D273 (2021).
      Proc. Natl Acad. Sci. USA 114, 998–1002 (2017).                         51.   Osadchy, M. & Kolodny, R. Maps of protein structure space reveal a
26. Lu, H. et al. Machine learning-aided engineering of hydrolases for              fundamental relationship between protein structure and function.
      PET depolymerization. Nature 604, 662–667 (2022).                             Proc. Natl Acad. Sci. USA 108, 12301–12306 (2011).
27. Raffel, C. et al. Exploring the limits of transfer learning with a uni-   52.   Alva, V., Remmert, M., Biegert, A., Lupas, A. N. & Söding, J. A galaxy
      ﬁed text-to-text transformer. J. Mach. Learn. Res. 21, 1–67 (2020).           of folds. Protein Sci. 19, 124–130 (2010).
28. Perdigão, N. et al. Unexpected features of the dark proteome. Proc.       53.    Nepomnyachiy, S., Ben-Tal, N. & Kolodny, R. Global view of the
      Natl Acad. Sci. USA 112, 15898–15903 (2015).                                   protein universe. Proc. Natl Acad. Sci. USA 111, 11691–11696
29. Perdigão, N., Rosa, A. C. & O’Donoghue, S. I. The Dark Proteome                  (2014).
      Database. BioData Min. 10, 24 (2017).                                   54.    Ferruz, N. et al. Identiﬁcation and analysis of natural building
30. Gage, P. A new algorithm for data compression. https://doi.org/10.               blocks for evolution-guided fragment-based protein design. J. Mol.
      5555/177910.177914.                                                            Biol. 432, 3898–3914 (2020).


Nature Communications | (2022)13:4348                                                                                                                     9
Article                                                                                                   https://doi.org/10.1038/s41467-022-32007-7


55.    Ferruz, N., Michel, F., Lobos, F., Schmidt, S. & Höcker, B. Fuzzle 2.0:   Acknowledgements
       ligand binding in natural protein building blocks. Front. Mol. Biosci.    The authors gratefully acknowledge the scientiﬁc support and HPC
       8, 805 (2021).                                                            resources provided by the Erlangen National High-Performance Com-
56.    Huang, P. S., Boyken, S. E. & Baker, D. The coming of age of de novo      puting Center (NHR@FAU) of the Friedrich-Alexander-Universität
       protein design. Nature 537, 320–327 (2016).                               Erlangen-Nürnberg (FAU) under an early-access NHR project. NHR
57.    Ferruz, N., Noske, J. & Höcker, B. Protlego: a Python package for the     funding is provided by federal and Bavarian state authorities. NHR@FAU
       analysis and design of chimeric proteins. Bioinformatics https://         hardware is partially funded by the German Research Foundation (DFG)
       doi.org/10.1093/bioinformatics/btab253 (2021).                            —440719683. We thank Thomas Zeiser for his considerate support and
58.    Kempen, M. van et al. Foldseek: fast and accurate protein structure       Surbhi Dhingra for feedback on the manuscript. N.F. acknowledges
       search. Preprint at bioRxiv https://doi.org/10.1101/2022.02.07.           support from an AGAUR Beatriu de Pinós MSCA-COFUND Fellowship
       479398 (2022).                                                            (project 2020-BP-00130). The authors thank funding from the German
59.    Marcos, E. et al. De novo design of a non-local β-sheet protein with      Research Foundation (DFG) - 491183248 and the Open Access Publish-
       high stability and accuracy. Nat. Struct. Mol. Biol. 25,                  ing Fund of the University of Bayreuth.
       1028–1034 (2018).
60.    Pan, X. & Kortemme, T. Recent advances in de novo protein design:         Author contributions
       Principles, methods, and applications. J. Biol. Chem. 296,                N.F conceived the work, trained the model, analyzed the data, and wrote
       100558 (2021).                                                            the manuscript. S.S produced the IUPred3 disorder predictions and
61.   Xu, C. et al. Computational design of transmembrane pores. Nature          analysis and wrote the manuscript. B.H analyzed the data and wrote the
      585, 129–134 (2020).                                                       manuscript. The three authors discussed the results and supervised
62.    Romero-Romero, S. et al. The Stability Landscape of de novo TIM           the work.
       Barrels Explored by a Modular Design Approach. J. Mol. Biol. 433,
       167153 (2021).                                                            Funding
63.    Huang, P. S. et al. De novo design of a four-fold symmetric TIM-          Open Access funding enabled and organized by Projekt DEAL.
       barrel protein with atomic-level accuracy. Nat. Chem. Biol. 12,
       29–34 (2016).                                                             Competing interests
64.    Anand, N. et al. Protein sequence design with a learned potential.        The authors declare no competing interests.
       Nat. Commun. 13, 1–11 (2022).
65.    Kordes, S., Romero-Romero, S., Lutz, L. & Höcker, B. A newly              Additional information
       introduced salt bridge cluster improves structural and biophysical        Supplementary information The online version contains supplementary
       properties of de novo TIM barrels. Protein Sci. 31, 513–527               material available at
       (2022).                                                                   https://doi.org/10.1038/s41467-022-32007-7.
66.    Wiese, J. G., Shanmugaratnam, S. & Höcker, B. Extension of a de
       novo TIM barrel with a rationally designed secondary structure            Correspondence and requests for materials should be addressed to
       element. Protein Sci. 30, 982–989 (2021).                                 Noelia Ferruz.
67.    Senior, A. W. et al. Improved protein structure prediction using
       potentials from deep learning. Nature 577, 706–710 (2020).                Peer review information Nature Communications thanks the anon-
68.    Ferruz, N. & Höcker, B. Dreaming ideal protein structures. Nat.           ymous reviewer(s) for their contribution to the peer review of this
       Biotechnol. 40, 171–172 (2022).                                           work. Peer reviewer reports are available.
69.    Rasley, J., Rajbhandari, S., Ruwase, O. & He, Y. DeepSpeed:
       system optimizations enable training deep learning models                 Reprints and permission information is available at
       with over 100 billion parameters. In Proc. 26th ACM SIGKDD                http://www.nature.com/reprints
       International Conference on Knowledge Discovery & Data
       Mining. 3505–3506 (Association for Computing Machin-                      Publisher’s note Springer Nature remains neutral with regard to jur-
       ery, 2020).                                                               isdictional claims in published maps and institutional afﬁliations.
70.    Remmert, M., Biegert, A., Hauser, A. & Söding, J. HHblits: lightning-
       fast iterative protein sequence searching by HMM-HMM align-               Open Access This article is licensed under a Creative Commons
       ment. Nat. Methods 9, 173–175 (2011).                                     Attribution 4.0 International License, which permits use, sharing,
71.   Doerr, S., Harvey, M. J., Noé, F. & De Fabritiis, G. HTMD: high-           adaptation, distribution and reproduction in any medium or format, as
      throughput molecular dynamics for molecular discovery. J. Chem.            long as you give appropriate credit to the original author(s) and the
      Theory Comput. 12, 1845–1852 (2016).                                       source, provide a link to the Creative Commons license, and indicate if
72.   Tian, C. et al. Ff19SB: amino-acid-speciﬁc protein backbone para-          changes were made. The images or other third party material in this
      meters trained against quantum mechanics energy surfaces in                article are included in the article’s Creative Commons license, unless
      solution. J. Chem. Theory Comput. 16, 528–552 (2020).                      indicated otherwise in a credit line to the material. If material is not
73.    Harvey, M. J., Giupponi, G. & De Fabritiis, G. ACEMD: accelerating        included in the article’s Creative Commons license and your intended
       biomolecular dynamics in the microsecond time scale. J. Chem.             use is not permitted by statutory regulation or exceeds the permitted
       Theory Comput. 5, 1632–1639 (2009).                                       use, you will need to obtain permission directly from the copyright
74.    Ferruz, N., Harvey, M. J., Mestres, J. & De Fabritiis, G. Insights from   holder. To view a copy of this license, visit http://creativecommons.org/
       fragment hit binding assays by molecular simulations. J. Chem. Inf.       licenses/by/4.0/.
       Model. 55, 2200–2205 (2015).
                                                                                 © The Author(s) 2022




Nature Communications | (2022)13:4348                                                                                                                   10
