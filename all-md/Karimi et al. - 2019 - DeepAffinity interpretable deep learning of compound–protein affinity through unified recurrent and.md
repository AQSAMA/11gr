                                                                                                                                                            Bioinformatics
                                                                                                                           Advance Access Publication Date: Day Month Year
                                                                                                                                                      Manuscript Category




                                           Structural Bioinformatics

                                           DeepAffinity: Interpretable Deep Learning of
                                           Compound-Protein Affinity through Unified
                                           Recurrent and Convolutional Neural Networks
                                           Mostafa Karimi 1,2, Di Wu 1 , Zhangyang Wang 3 and Yang shen 1,2,*
                                           1
                                            Department of Electrical and Computer Engineering, 2 TEES–AgriLife Center for Bioinformatics and Genomic Systems Engineering,
                                           and 3 Department of Computer Science and Engineering, Texas A&M University, College Station, 77843, USA.
                                           ∗ To whom correspondence should be addressed.

                                           Associate Editor: XXXXXXX
                                           Received on XXXXX; revised on XXXXX; accepted on XXXXX




arXiv:1806.07537v2 [q-bio.BM] 8 Dec 2018
                                           Abstract
                                           Motivation: Drug discovery demands rapid quantification of compound-protein interaction (CPI). However,
                                           there is a lack of methods that can predict compound-protein affinity from sequences alone with high
                                           applicability, accuracy, and interpretability.
                                           Results: We present a seamless integration of domain knowledges and learning-based approaches.
                                           Under novel representations of structurally-annotated protein sequences, a semi-supervised deep learning
                                           model that unifies recurrent and convolutional neural networks has been proposed to exploit both
                                           unlabeled and labeled data, for jointly encoding molecular representations and predicting affinities. Our
                                           representations and models outperform conventional options in achieving relative error in IC50 within 5-fold
                                           for test cases and 20-fold for protein classes not included for training. Performances for new protein classes
                                           with few labeled data are further improved by transfer learning. Furthermore, separate and joint attention
                                           mechanisms are developed and embedded to our model to add to its interpretability, as illustrated in case
                                           studies for predicting and explaining selective drug-target interactions. Lastly, alternative representations
                                           using protein sequences or compound graphs and a unified RNN/GCNN-CNN model using graph CNN
                                           (GCNN) are also explored to reveal algorithmic challenges ahead.
                                           Availability: Data and source codes are available at https://github.com/Shen-Lab/DeepAffinity
                                           Contact: yshen@tamu.edu
                                           Supplementary information: Supplementary data are available at
                                           http://shen-lab.github.io/deep-affinity-bioinf18-supp-rev.pdf.



                                           1 Introduction                                                              anticipating compound side-effects or even toxicity due to interactions
                                                                                                                       with off-targets or other drugs (Chang et al., 2010; Mayr et al., 2016).
                                           Drugs are often developed to target proteins that participate in many
                                           cellular processes. Among almost 900 FDA-approved drugs as of year              Structure-based methods can predict compound-protein affinity, i.e.,
                                           2016, over 80% are small-molecule compounds that act on proteins for        how active or tight-binding a compound is to a protein; and their
                                                                                                                       results are highly interpretable. This is enabled by evaluating energy
                                           drug effects (Santos et al., 2017). Clearly, it is of critical importance
                                           to characterize compound-protein interaction for drug discovery and         models (Gilson and Zhou, 2007) on 3D structures of protein-compound
                                           development, whether screening compound libraries for given protein         complexes. As these structures are often unavailable, they often need
                                                                                                                       to be first predicted by “docking" individual structures of proteins and
                                           targets to achieve desired effects or testing given compounds against
                                           possible off-target proteins to avoid undesired effects. However,           compounds together before their energies can be evaluated, which tends
                                           experimental characterization of every possible compound-protein pair       to be a bottleneck for computational speed and accuracy (Leach et al.,
                                           can be daunting, if not impossible, considering the enormous chemical       2006). Machine learning has been used to improve scoring accuracy based
                                           and proteomic spaces. Computational prediction of compound-protein          on energy features (Ain et al., 2015).
                                           interaction (CPI) has therefore made much progress recently, especially         More recently, deep learning has been introduced to predict compound
                                           for repurposing and repositioning known drugs for previously unknown        activity or binding-affinity from 3D structures directly. Wallach et al.
                                           but desired new targets (Keiser et al., 2009; Power et al., 2014) and for   developed AtomNet, a deep convolutional neural network (CNN), for
                                                                                                                       modeling bioactivity and chemical interactions (Wallach et al., 2015).
                                                                                                                       Gomes et al. (Gomes et al., 2017) developed atomic convolutional neural

                                                                                                                                                                                              1
2                                                                                                                            Karimi, Wu, Wang and Shen


network (ACNN) for binding affinity by generating new pooling and                     To tackle the problem, we have designed interpretable yet compact
convolutional layers specific to atoms. Jimenez et al. (Jimenez et al., 2018)     data representations and introduced a novel and interpretable deep
also used 3D CNN with molecular representation of 3D voxels assigned              learning framework that takes advantage of both unlabeled and labeled
to various physicochemical property channels. Besides these 3D CNN                data. Specifically, we first have represented compound sequences
methods, Cang and Wei represented 3D structures in novel 1D topology              in the Simplified Molecular-Input Line-Entry System (SMILES)
invariants in multiple channels for CNN (Cang and Wei, 2017). These deep          format (Weininger, 1988) and protein sequences in novel alphabets of
learning methods often improve scoring thanks to modeling long-range and          structural and physicochemical properties. These representations are
multi-body atomic interactions. Nevertheless, they still rely on actual 3D        much lower-dimensional and more informative compared to previously-
structures of CPI and remain largely untested on lower-quality structures         adopted small-molecule substructure fingerprints or protein Pfam
predicted from docking, which prevents large-scale applications.                  domains (Tian et al., 2016). We then leverage the wealth of abundant
    Sequence-based methods overcome the limited availability of                   unlabeled data to distill representations capturing long-term, nonlinear
structural data and the costly need of molecular docking. Rather,                 dependencies among residues/atoms in proteins/compounds, by pre-
they exploit rich omics-scale data of protein sequences, compound                 training bidirectional recurrent neural networks (RNNs) as part of the
sequences (e.g. 1D binary substructure fingerprints (Wang et al., 2009))          seq2seq auto-encoder that finds much success in modeling sequence data in
and beyond (e.g. biological networks). However, they have been                    natural language processing (Kalchbrenner and Blunsom, 2013). And we
restricted to classifying CPIs (Chen et al., 2016) mainly into two types          develop a novel deep learning model unifying RNNs and convolutional
(binding or not) and occasionally more (e.g., binding, activating,                neural networks (CNNs), to be trained from end to end (Wang et al.,
or inhibiting (Wang and Zeng, 2013)). And more importantly, their                 2016b) using labeled data for task-specific representations and predictions.
interpretablity is rather limited due to high-level features. Earlier sequence-   Furthermore, we introduce several attention mechanisms to interpret
based machine learning methods are based on shallow models for                    predictions by isolating main contributors of molecular fragments or their
supervised learning, such as support vector machines, logistic regression,        pairs, which is further exploited for predicting binding sites and origins of
random forest, and shallow neural networks (Cheng et al., 2012; Yu et al.,        binding specificity. Lastly, we explore alternative representations using
2012; Tabei and Yamanishi, 2013; Shi et al., 2013; Cheng et al., 2016).           protein sequences or compound graphs (structural formulae), develop
These shallow models are not lack of interpretability per se, but the             graph CNN (GCNN) in our unified RNN/GCNN-CNN model, and discuss
sequence-based high-level features do not provide enough interpretability         remaining challenges.
for mechanistic insights on why a compound–protein pair interacts or not.             The overall pipeline of our unified RNN-CNN method for semi-
    Deep learning has been introduced to improve CPI identification               supervised learning (data representation, unsupervised learning, and joint
from sequence data and shown to outperform shallow models. Wang                   supervised learning) is illustrated in Fig. 1 with details given next.
and Zeng developed a method to predict three types of CPI based on
                                                                                  2 Materials and Methods
restricted Boltzmann machines, a two-layer probabilistic graphical model
and a type of building block for deep neural networks (Wang and Zeng,             2.1 Data
2013). Tian et al. boosted the performance of traditional shallow-                We used molecular data from three public datasets: labeled compound-
learning methods by a deep learning-based algorithm for CPI (Tian et al.,         protein binding data from BindingDB (Liu et al., 2006), compound data in
2016). Wan et al. exploited feature embedding algorithm such as                   the SMILES format from STITCH (Kuhn et al., 2007) and protein amino-
latent semantic algorithm (Deerwester et al., 1990) and word2vec                  acid sequences from UniRef (Suzek et al., 2014).
(Mikolov et al., 2013) to automatically learn low-dimensional feature                 From 489,280 IC50 -labeled samples collected from BindingDB, we
vectors of compounds and proteins from the corresponding large-scale              completely excluded four classes of proteins from the training set:
unlabeled data (Wan and Zeng, 2016). Later, they trained deep learning            nuclear estrogen receptors (ER; 3,374 samples), ion channels (14,599
to predict the likelihood of their interaction by exploiting the learned          samples), receptor tyrosine kinases (34,318 samples), and G-protein-
low-dimensional feature space. However, these deep-learning methods               coupled receptors (GPCR; 60,238 samples), to test the generalizability of
inherit from sequence-based methods two limitations: simplified task of           our framework. And we randomly split the rest into the training (263,583
predicting whether rather than how active CPIs occur as well as low               samples including 10% held out for validation) and the default test set
interpretability due to the lack of fine-resolution structures. In addition,      (113,168 samples) without the aforementioned four classes of protein
interpretability for deep learning models remains a challenge albeit with         targets. Similarly, we split a Ki (Kd ) labeled dataset into 101,134 (8,778)
fast progress especially in a model-agnostic setting (Ribeiro et al., 2016;       samples for training, 43,391 (3,811) for testing, 516 (4) for ERs, 8,101
Koh and Liang, 2017) .                                                            (366) for ion channels, 3,355 (2,306) for tyrosine kinases, and 77,994
    As has been reviewed, structure-based methods predict quantitative            (2,554) for GPCRs. All labels are in logarithm forms: pIC50 , pKi , and
levels of CPI in a realistic setting and are highly interpretable with            pKd . More details can be found in Sec. 1.1 of Supplementary Data.
structural details. But their applicability is restricted by the availability         For unlabeled compound data from STITCH, we randomly chose 500K
of structure data, and the molecular docking step makes the bottleneck of         samples for training and 500K samples for validation (sizes were restricted
their efficiency. Meanwhile, sequence-based methods often only predict            due to computing resources) and then removed those whose SMILES
binary outcomes of CPI in a simplified setting and are less interpretable         string lengths are above 100, resulting in 499,429 samples for training and
in lack of mechanism-revealing features or representations; but they are          484,481 for validation. For unlabeled protein data from UniRef, we used
broadly applicable with access to large-scale omics data and generally fast       all UniRef50 samples (50% sequence-identity level) less those of lengths
with no need of molecular docking.                                                above 1,500, resulting in 120,000 for training and 50,525 for validation.
    Our goal is to, realistically, predict quantitative levels of CPIs
(compound-protein affinity measured in IC50 , Ki , or Kd ) from sequence          2.2 Input data representation
data alone and to balance the trade-offs of previous structure- or                Only 1D sequence data are assumed available. 3D structures of proteins,
sequence-based methods for broad applicability, high throughput and               compounds, or their complexes are not used.
more interpretability. From the perspective of machine learning, this is a
                                                                                  2.2.1 Compound data representation
much more challenging regression problem compared to the classification
problem seen in previous sequence-based methods.                                     Baseline representation. A popular compound representation is based
DeepAffinity: Interpretable Deep Learning of Compound–Protein Affinity                                                                                                                                                                                                                                            3

                                                                                                                                                                                                                       O       O       C          C
                                                                                                                                                                                                                           C       C       C                      C
                                                                                      MGR PLHLVLLSASLAG LLLLGES LFIRREQANNILARVTRANSFLEEM KKGHL                                 C
                                                                                                                                                                N                                                  C
                                 Data Representation                                  ERECMEET .....                                                                C                                                      C       C       C                      C       N
                                                                                                                                                                                                               C       C       C       C       C                      C
                                                                                                                                                                              N                C
                                                                                                                                                                        C                          C           C       C                                              N
                                                                                                                                                                                          C                O       C
                                                                               Structural property
                                                                                              CEKS, ANGM, CNGS, AEKL, CEKS, AEDS .....
                                                                                                                                                                                                                   SMILES
                                                                               Coil                                                          CC(=N)N1CCC(C1)OC2=CC=C(C=C2)C(CC3=CC4=C(C=C3)C=CC(=C4)C(=N)N)C(=O)O.O.O.O.O.O.Cl
                                                                                       Exposed Basic Small




                                                        Unlabeled datasets: Stitch, Uniref                                                                    Labeled datasets: BindingDB


                                                 Seq2seq Auto-encoders                                                                                                                                                                                                        Prediction
                                                                                                                                     Initialization
                                                             Attention layer                                       Embedding layer                                      Embedding layer                                                        Attention layer
                            Compounds     RNN decoder                           RNN encoder                                                                                                                        RNN encoder                                                1D CNN



                                                                                                                                                                                                                                                                                       Concat
                                                                                                                                                                                                                                                                                                Fully connected

                                                                                                                                     Initialization
                                                             Attention layer                                       Embedding layer                                           Embedding layer                                                    Attention layer
                              Proteins    RNN decoder                           RNN encoder                                                                                                                        RNN encoder                                                1D CNN




                                                                                                                                                                                               Attention




                                                                                                                                             Interpretation
                                                                                                                                                                                                       Structurally annotated protein components

                                                                                                                                                               Predicting binding site/mode




Fig. 1. The pipeline of our unified RNN-CNN method to predict and interpret compound-protein affinity.

on 1D binary substructure fingerprints from PubChem (Wang et al., 2009).                                                                                                                                   (SSEs). The details and the pseudo-code for SSE are in Algorithm 1
Mainly, basic substructures of compounds are used as fingerprints by                                                                                                                                       (Supplementary Data).
creating binary vectors of 881 dimensions.                                                                                                                                                                     Each SSE is further classified: solvent exposed if at least 30% of
    SMILES representation. We used SMILES (Weininger, 1988) that                                                                                                                                           residues are and buried otherwise; polar, non-polar, basic or acidic based
are short ASCII strings to represent compound chemical structures based                                                                                                                                    on the highest odds (for each type, occurrence frequency in the SSE is
on bonds and rings between atoms. 64 symbols are used for SMILES                                                                                                                                           normalized by background frequency seen in all protein sequences to
strings in our data. 4 more special symbols are introduced for the beginning                                                                                                                               remove the effect from group-size difference); short if length L ⩽ 7,
or the end of a sequence, padding (to align sequences in the same                                                                                                                                          medium if 7 < L ⩽ 15, and long if L > 15. In this way, we defined
batch), or not-used ones. Therefore, we defined a compound “alphabet"                                                                                                                                      4 separate alphabets of 3, 2, 4 and 3 letters, respectively to characterize
of 68 “letters". Compared to the baseline representation which uses k-                                                                                                                                     SSE category, solvent accessibility, physicochemical characteristics, and
hot encoding, canonical SMILES strings fully and uniquely determine                                                                                                                                        length (Table S1) and combined letters from the 4 alphabets in the order
chemical structures and are yet much more compact.                                                                                                                                                         above to create 72 “words” (4-tuples) to describe SSEs. Pseudo-code for
                                                                                                                                                                                                           the protein representation is shown as Algorithm 2 in Supplementary
                                                                                                                                                                                                           Data. Considering the 4 more special symbols introduced similarly for
2.2.2 Protein data representation                                                                                                                                                                          compound SMILES strings, we flattened the 4-tuples and thus defined a
                                                                                                                                                                                                           protein SPS “alphabet" of 76 “letters".
    Baseline representation. Previously the most common protein                                                                                                                                                The SPS representation overcomes drawbacks of Pfam-based baseline
representation for CPI classification was a 1D binary vector whose                                                                                                                                         representation: it provides higher resolution of sequence and structural
dimensions correspond to thousands of (5,523 in (Tian et al., 2016)) Pfam                                                                                                                                  details for more challenging regression tasks, more distinguishability
domains (Finn et al., 2014) (structural units) and 1’s are assigned based                                                                                                                                  among proteins in the same family, and more interpretability on which
on k-hot encoding (Tabei and Yamanishi, 2013; Cheng et al., 2016). We                                                                                                                                      protein segments (SSEs here) are responsible for predicted affinity. All
considered all types of Pfam entries (family, domain, motif, repeat,                                                                                                                                       these are achieved with a much smaller alphabet of size 76 , which leads to
disorder, and coiled coil) for better coverage of structural descriptions,                                                                                                                                 around 100-times more compact representation of a protein sequence than
which leads to 16,712 entries (Pfam 31.0) as features. Protein sequences                                                                                                                                   the baseline. In addition, the SPS sequences are much shorter than amino-
are queried in batches against Pfam using the web server HMMER                                                                                                                                             acid sequences and prevents convergence issues when training RNN and
(hmmscan) (Finn et al., 2015) with the default gathering threshold.                                                                                                                                        LSTM for sequences longer than 1,000 (Li et al., 2018).
    Structural property sequence (SPS) representation. Although
3D structure data of proteins is often a luxury and their prediction
remains a challenge without templates, it has been of much                                                                                                                                                 2.3 RNN for unsupervised pre-training
progress to predict protein structural properties from sequences                                                                                                                                           We encode compound SMILES or protein SPS into representations,
(Cheng et al., 2005; Magnan and Baldi, 2014; Wang et al., 2016a). We                                                                                                                                       first by unsupervised deep learning from abundant unlabeled data. We
used SSPro/ACCPro (Magnan and Baldi, 2014) to predict secondary                                                                                                                                            used a recurrent neural network (RNN) model, seq2seq (Sutskever et al.,
structure class (α-helix, β-strand, and coil) and solvent accessibility                                                                                                                                    2014), that has seen much success in natural language processing and
(exposed or not) for each residue and group neighboring residues of                                                                                                                                        was recently applied to embedding compound SMILES strings into
the same secondary structure class into secondary structure elements                                                                                                                                       fingerprints (Xu et al., 2017). A Seq2seq model is an auto-encoder that
4                                                                                                                                         Karimi, Wu, Wang and Shen


consists of two recurrent units known as the encoder and the decoder,           3 Results and Discussion
respectively (see the corresponding box in Fig. 1). The encoder maps an
                                                                                3.1 Compound and protein representations
input sequence (SMILES/SPS in our case) to a fixed-dimension vector
known as the thought vector. Then the decoder maps the thought vector to        We compared the auto-encoding performances of our vanilla seq2seq
the target sequence (again, SMILES/SPS here). We choose gated recurrent         model and 4 variants: bucketing, bi-directional GRU (“fw+bw”), attention
unit (GRU) (Cho et al., 2014) as our default seq2seq model and treat            mechanism, and attention mechanism with fw+bw, respectively, in Tables
the thought vectors as the representations learned from the SMILES/SPS          S3 and S4 (Supplementary Data). We used the common assessment metric
inputs. The detailed GRU configuration and advanced variants (bucketing,        in language models, perplexity, which is related to the entropy H of
bidirectional GRU, and attention mechanism which provides a way to              modeled probability distribution P (Perp(P ) = 2H(P ) ⩾ 1). First,
“focus” for encoders) can be found in Sec. 1.4 of Supplementary Data.           the vanilla seq2seq model had lower test-set perplexity for compound
    Through unsupervised pre-training, the learned representations capture      SMILES than protein SPS (7.07 versus 41.03), which echoes the fact that,
nonlinear joint dependencies among protein residues or compound atoms           compared to protein SPS strings, compound SMILES strings are defined
that are far from each other in sequence. Such “long-term” dependencies         in an alphabet of less letters (68 versus 76) and are of shorter lengths (100
are very important to CPIs since corresponding residues or atoms can be         versus 152), thus their RNN models are easier to learn. Second, bucketing,
close in 3D structures and jointly contribute to intermolecular interactions.   the most ad-hoc option among all, did not improve the results much. Third,
                                                                                whereas bi-directional GRUs lowered perplexity by about 2∼3.5 folds and
2.4 Unified RNN-CNN for supervised learning                                     the default attention mechanism did much more for compounds or proteins,
                                                                                they together achieved the best performances (perplexity being 1.0002 for
With compound and protein representations learned from the above
                                                                                compound SMILES and 1.001 for protein SPS).
unsupervised learning, we solve the regression problem of compound-
                                                                                    Therefore, the last seq2seq variant, bidirectional GRUs with
protein affinity prediction using supervised learning. For either proteins
                                                                                attention mechanism, is regarded the most appropriate one for learning
or compounds, we append a CNN after the RNN (encoders and attention
                                                                                compound/protein representations and adopted thereinafter.
models only) that we just trained. The CNN model consists of a one-
dimensional (1D) convolution layer followed by a max-pooling layer. The
outputs of the two CNNs (one for proteins and the other for compounds)          3.2 Compound-protein affinity prediction
are concatenated and fed into two more fully connected layers.
                                                                                3.2.1 Comparing novel representations to baseline ones
     The entire RNN-CNN pipeline is trained from end to end (Wang et al.,
                                                                                To assess how useful the learned/encoded protein and compound
2016b), with the pre-trained RNNs serving as warm initializations, for
                                                                                representations are for predicting compound-protein affinity, we compared
improved performance over two-step training. The pre-trained RNN
                                                                                the novel and baseline representations in affinity regression using the
initializations prove to be very important for the non-convex training
                                                                                labeled datasets. The representations were compared under the same
process (Sutskever et al., 2013). In comparison to such a “unified” model,
                                                                                shallow machine learning models — ridge regression, lasso regression
we also include the “separate" RNN-CNN baseline for comparison, in
                                                                                and random forest (RF).
which we fixed the learned RNN part and train CNN on top of its outputs.

                                                                                                           Baseline representations              Novel representations
2.5 Attention mechanisms in unified RNN-CNN                                                               Ridge        Lasso         RF       Ridge        Lasso         RF
                                                                                 Training            1.16 (0.60) 1.16 (0.60) 0.76 (0.86) 1.23 (0.54) 1.22 (0.55) 0.63 (0.91)
We have also introduced three attention mechanisms to unified RNN-CNN            Testing             1.16 (0.60) 1.16 (0.60) 0.91 (0.78) 1.23 (0.54) 1.22 (0.55) 0.91 (0.78)
models. The goal is to both improve predictive performances and enable           ER                  1.43 (0.30)   1.43 (0.30)   1.44 (0.37)   1.46 (0.18)   1.48 (0.18)   1.41 (0.26)
model interpretability at the level of “letters" (SSEs in proteins and atoms     Ion Channel         1.32 (0.22)   1.34 (0.20)   1.30 (0.22)   1.26 (0.23)   1.32 (0.17)   1.24 (0.30)
in compounds) and their pairs.                                                   GPCR                1.28 (0.22)   1.30 (0.22)   1.32 (0.28)   1.34 (0.20)   1.37 (0.17)   1.40 (0.25)
                                                                                 Tyrosine Kinase     1.16 (0.38)   1.16 (0.38)   1.18 (0.42)   1.50 (0.11)   1.51 (0.10)   1.58 (0.11)
     1) Separate attention. This default attention mechanism is applied to
                                                                                 Time (core hours)          3.5           7.4        1239.8          0.47          2.78         668.7
the compound and the protein separately so the attention learned on each         Memory (GB)                7.6           7.6           8.3           7.3           7.3           6.3
side is non-specific to a compound-protein pair. However, it has the least
                                                                                Table 1. Comparing the novel representations to the baseline based on RMSE
parameters among the three mechanisms.
                                                                                (and Pearson correlation coefficient r) of pIC50 shallow regression.
     2) Marginalized attention. To introduce pair-specific attentions, we
first use a pairwise “interaction” matrix for a pair and then marginalize it
based on maximization over rows or columns for separate compound or
                                                                                    From Table 1 we found that our novel representations learned
protein attention models, which is motivated by Lu et al. (2016).
                                                                                from SMILES/SPS strings by seq2seq models outperform baseline
     3) Joint attention. We have developed this novel attention model to
                                                                                representations of k-hot encoding of molecular/Pfam features. For the best
fully explain the pairwise interactions between components (compound
                                                                                performing random forest models, using 46% less training time and 24%
atoms and protein SSEs). Specifically, we use the same pairwise interaction
                                                                                less memory, the novel representations achieved the same performance
matrix but learn to represent the pairwise space and consider attentions on
                                                                                over the default test set as the baseline ones and lowered root mean
pairwise interactions rather than “interfaces" on each side. Among the three
                                                                                squared errors (RMSE) for two of the four generalization sets whose
attention mechanisms, joint attention provides the best interpretability
                                                                                target protein classes (nuclear estrogen receptors / ER and ion channels)
albeit with the most parameters.
                                                                                are not included in the training set. Similar improvements were observed
     These attention models (for proteins, compounds, or their pairs)
                                                                                on pKi , pKd , and pEC50 predictions in Tables S5–7 (Supplementary
are jointly trained with the RNN encoder and the CNN part. Learned
                                                                                Data), respectively. These results show that learning protein and compound
parameters of theirs include attention weights on all “letters” for a given
                                                                                representations from even unlabeled datasets alone could improve their
string (or those on all letter-pairs for a given string-pair). Compared to
                                                                                context-relevance for various labels. We also note that, unlike Pfam-based
that in unsupervised learning, each attention model here outputs a single
                                                                                protein representations that exploit curated information only available
vector as the input to its corresponding subsequent 1D-CNN model.
                                                                                to some proteins and their homologs, our SPS representations do not
     More details on unified RNN-CNN and attention mechanisms can be
                                                                                assume such information and can apply to uncharacterized proteins lacking
found in Sec. 1.5 of Supplementary Data.
                                                                                annotated homologs.
DeepAffinity: Interpretable Deep Learning of Compound–Protein Affinity                                                                                                                         5


3.2.2 Comparing shallow and deep models                                           classes of targets often have few labeled data that might be adequate for
Using the novel representations we next compared the performances of              re-training class-specific shallow models from scratch but not for deep
affinity regression between the best shallow model (random forest) and            models with much more parameters.
various deep models. For both separate and unified RNN-CNN models,                    As shown in Fig. 2, deep transfer learning models increasingly
we tested results from a single model with (hyper)parameters optimized            improved the predictive performance compared to the original deep
over the training/validation set, averaging a “parameter ensemble” of 10          learning models, when increasing amount of labeled data for new protein
models derived in the last 10 epochs, and averaging a “parameter+NN”              classes are made available. The improvement was significant even with
ensemble of models with varying number of neurons in the fully connected          1% training coverage for each new protein class. Notably, deep transfer
layers ((300,100), (400,200) and (600,300)) trained in the last 10 epochs.        learning models outperformed random forest models that were re-trained
The attention mechanism used here is the default, separate attention.             specifically for each new protein class.
    From Table 2 we noticed that unified RNN-CNN models outperform
both random forest and separate RNN-CNN models (the similar
performances between RF and separate RNN-CNN indicated a potential                3.3 Predicting target selectivity of drugs
to further improve RNN-CNN models with deeper models). By using a                 We went on to test how well our unified RNN-CNN models could predict
relatively small amount of labeled data (which are usually expensive and          certain drugs’ target selectivity, using 3 sets of drug-target interactions
limited), protein and compound representations learned from abundant              of increasing prediction difficulty. Our novel representations and models
unlabeled data can be tuned to be more task-specific. We also noticed that        successfully predicted target selectivity for 6 of 7 drugs whereas baseline
averaging an ensemble of unified RNN-CNN models further improves                  representations and shallow models (random forest) failed for most drugs.
the performances especially for some generalization sets of ion channels
and GPCRs. As anticipated, averaging ensembles of models reduces the              3.3.1 Factor Xa versus Thrombin
variance originating from network architecture and parameter optimization         Thrombin and factor X (Xa) are important proteins in the blood
thus reduces expected generalization errors. Similar observations were            coagulation cascade. Antithrombotics, inhibitors for such proteins, have
made for pKi predictions as well (Table S8 in Supplementary Data) even            been developed to treat cardiovascular diseases. Due to thrombin’s other
when their hyper-parameters were not particularly optimized and simply            significant roles in cellular functions and neurological processes, it is
borrowed from pIC50 models. Impressively, unified RNN-CNN models                  desirable to develop inhibitors specifically for factor Xa. DX-9065a is
without very deep architecture could predict IC50 values with relative            such a selective inhibitor (pKi value being 7.39 for Xa and <2.70 for
errors below 100.7 =5 fold (or 1.0 kcal/mol) for the test set and even around     thrombin) (Brandstetter et al., 1996).
101.3 = 20 fold (or 1.8 kcal/mol) on average for protein classes not seen
in the training set. Interestingly, GPCRs and ion channels had similar
                                                                                               Baseline rep. + RF Novel rep. + RF Novel rep. + DL (sep. attn.) Novel rep. + DL (joint attn.)
RMSE but more different Pearson’s r, which is further described by the             Thrombin           6.36             6.71                  5.68                          4.77
distributions of predicted versus measured pIC50 values for various sets           Factor Xa          6.87             6.54                  8.08                          8.64

(Fig. S5 in Supplementary Data).                                                  Table 4. Predicted pKi values and target specificity for compound DX-9065a
                                                                                  interacting with human factor Xa and thrombin.
3.2.3 Comparing attention mechanisms in prediction
To assess the predictive powers of the three attention mechanisms
introduced, we compared their pIC50 predictions in Table 3 using the same
                                                                                      We used the learned pKi models in this study. Both proteins (thrombin
dataset and the same unified RNN-CNN models as before. All attention
                                                                                  and factor Xa) were included in the Ki training set with 2,294 and
mechanisms had similar performances on the training and test sets.
                                                                                  2,331 samples, respectively, but their interactions with the compound DX-
However, as we anticipated, separate attention with the least parameters
                                                                                  9065a were not.. Table 4 suggested that random forest correctly predicted
edged joint attention in generalization (especially for receptor tyrosine
                                                                                  the target selectivity (albeit with smaller than 0.5-unit difference) using
kinases). Meanwhile, joint attention had similar predictive performances
                                                                                  baseline representations but failed to do so using novel representations.
and much better interpretability, thus will be further examined in all
                                                                                  In contrast, our models with separate and joint attention mechanisms
interpretability studies in case studies for selective drugs.
                                                                                  both correctly predicted the compound’s favoring Xa. Moreover, our
3.2.4 Deep transfer learning for new classes of protein targets                   models predicted selectivity levels being 2.4 (separate attention) and 3.9
Using the generalization sets, we proceed to explain and address our unified      (joint attention) in pKi difference (∆pKi ), where the joint attention
RNN-CNN models’ relatively worse performances for new classes of                  model produced predictions very close to the known selectivity margin
protein targets without any training data. We chose to analyze separate           (∆pKi ⩾4.7).
attention models with the best generalization results and first noticed
that proteins in various sets have different distributions in the SPS             3.3.2 Cyclooxygenase (COX) protein family
alphabet (4-tuples). In particular, the test set, ion channels/GPCRs/tyrosine     COX protein family represents an important class of drug targets for
kinases, and estrogen receptors are increasingly different from the               inflammatory diseases. These enzymes responsible for prostaglandin
training set (measured by Jensen-Shannon distances in SPS letter or SPS           biosynthesis include COX-1 and COX-2 in human, both of which can be
length distribution) (Fig. S3 in Supplementary Data), which correlated            inhibited by nonsteroidal anti-inflammatory drugs (NSAIDs). We chose
with increasingly deteriorating performance relative to the training set          three common NSAIDs known for human COX-1/2 selectivity: celecoxib
(measured by the relative difference in RMSE) with a Pearson correlation          (pIC50 for COX-1: 4.09; COX-2: 5.17), ibuprofen (COX-1: 4.92, COX-2:
coefficient of 0.68 (SPS letter distribution) or 0.96 (SPS length distribution)   4.10) and rofecoxib (COX-1: <4; COX-2: 4.6) (Luo et al., 2017). This is
(Fig. S4 in Supplementary Data).                                                  a very challenging case for selectivity prediction because selectivity levels
     To improve the performances for new classes of proteins, we compare          of all NSAIDs are close to or within 1 unit of pIC50 .
two strategies: re-training shallow models (random forest) from scratch               We used the learned pIC50 ensemble models in this study. COX-
based on new training data alone and “transferring” original deep models          1 and COX-2 both exist in our IC50 training set with 959 and 2,006
(unified parameter+NN ensemble with the default separate attention) to            binding examples, respectively, including 2 of the 6 compound-protein
fit new data (see details in Supplementary Data). The reason is that new          pairs (ibuprofen and celecoxib with COX-1 individually).
6                                                                                                                                                           Karimi, Wu, Wang and Shen


                                                                                      Separate RNN-CNN Models                                 Unified RNN-CNN Models
                                                             RF                 single      parameter parameter+NN                     single       parameter parameter+NN
                                                                                            ensemble ensemble                                       ensemble ensemble
          Training                                           0.63 (0.91)        0.68 (0.88) 0.67 (0.90) 0.68 (0.89)                    0.47 (0.94) 0.45 (0.95) 0.44 (0.95)
          Testing                                            0.91 (0.78)        0.94 (0.76) 0.92 (0.77) 0.90 (0.79)                    0.78 (0.84) 0.77 (0.84) 0.73 (0.86)
          Generalization – ER                                1.41 (0.26)        1.45 (0.24) 1.44 (0.26) 1.43 (0.28)                    1.53 (0.16) 1.52 (0.19) 1.46 (0.30)
          Generalization – Ion Channel                       1.24 (0.30)        1.36 (0.18) 1.33 (0.18) 1.29 (0.25)                    1.34 (0.17) 1.33 (0.18) 1.30 (0.18)
          Generalization – GPCR                              1.40 (0.25)        1.44 (0.19) 1.41 (0.20) 1.37 (0.23)                    1.40 (0.24) 1.40 (0.24) 1.36 (0.30)
          Generalization – Tyrosine Kinase                   1.58 (0.11)        1.66 (0.09) 1.62 (0.10) 1.54 (0.12)                    1.24 (0.39) 1.25 (0.38) 1.23 (0.42)
Table 2. Under novel representations learned from seq2seq, comparing random forest and variants of separate RNN-CNN and unified RNN-CNN models based on
RMSE (and Pearson correlation coefficient r ) for pIC50 prediction.


                                                Separate attention                                               Marginalized attention                         Joint attention
                                                single
                                                 parameter parameter+NN                                 single      parameter parameter+NN        single        parameter parameter+NN
                                                 ensemble ensemble                                                  ensemble ensemble                           ensemble ensemble
    Training                         0.47 (0.94) 0.45 (0.95) 0.44 (0.95)                                0.50 (0.94) 0.47 (0.95) 0.42 (0.96)       0.48 (0.94)   0.44 (0.94) 0.40 (0.95)
    Testing                          0.78 (0.84) 0.77 (0.84) 0.73 (0.86)                                0.81 (0.83) 0.79 (0.84) 0.73 (0.86)       0.84 (0.82)   0.80 (0.83) 0.73 (0.86)
    Generalization – ER              1.53 (0.16) 1.52 (0.19) 1.46 (0.30)                                1.69 (0.20) 1.67 (0.20) 1.53 (0.30)       1.78 (0.03)   1.68 (0.04) 1.37 (0.23)
    Generalization – Ion Channel     1.34 (0.17) 1.33 (0.18) 1.30 (0.18)                                1.63 (0.01) 1.64 (0.06) 1.41 (0.13)       1.54 (0.25)   1.53 (0.26) 1.42 (0.26)
    Generalization – GPCR            1.40 (0.24) 1.40 (0.24) 1.36 (0.30)                                1.59 (0.17) 1.57 (0.18) 1.42 (0.24)       1.53 (0.19)   1.53 (0.19) 1.38 (0.25)
    Generalization – Tyrosine Kinase 1.24 (0.39) 1.25 (0.38) 1.23 (0.42)                                1.69 (0.22) 1.62 (0.25) 1.50 (0.32)       2.22 (0.18)   2.17 (0.21) 2.04 (0.17)
Table 3. Under novel representations learned from seq2seq, comparing different attention mechanisms of unified RNN-CNN models based on RMSE (and Pearson
correlation coefficient r ) for pIC50 prediction.

         Nuclear Estrogen Receptor                                         Ion Channel                                         GPCR                         Receptor Tyrosine Kinase




Fig. 2. Comparing strategies to generalize predictions for four sets of new protein classes: original random forest (RF), original param.+NN ensemble of unified RNN-CNN models (DL
for deep learning with the default attention), and re-trained RF or transfer DL using incremental amounts of labeled data in each set.



        Baseline rep. + RF Novel rep. + RF Novel rep. + DL (sep. attn.) Novel rep. + DL (joint attn.)
                                                                                                                 3.3.3 Protein-tyrosine phosphatase (PTP) family
        CEL IBU ROF CEL IBU ROF CEL IBU                     ROF         CEL IBU           ROF
 COX-1 6.06 5.32    5.71   6.41 6.12 6.13 5.11 6.06            5.67       5.18 5.94        6.00
                                                                                                                 Protein-tyrosine kinases and protein-tyrosine phosphatases (PTPs) are
 COX-2 6.06 5.32    5.71   6.57 6.19 6.21 7.60 5.96            6.51       7.46 5.62        6.03                  controlling reversible tyrosine phosphorylation reactions which are critical
Table 5. Predicted pIC50 values and target specificity for three NSAIDs (CEL:                                    for regulating metabolic and mitogenic signal transduction processes.
celecoxib, IBU: ibuprofen and ROF: rofecoxib) interacting with human COX-1                                       Selective PTP inhibitors are sought for the treatment of various diseases
and COX-2.                                                                                                       including cancer, autoimmunity, and diabetes. Compound 1 [2- (oxalyl-
                                                                                                                 amino)-benzoic acid or OBA] and its derivatives, compounds 2 and 3
                                                                                                                 (PubChem CID: 44359299 and 90765696) , are highly selective toward
                                                                                                                 PTP1B rather than other proteins in the family such as PTPRA, PTPRE,
                                                                                                                 PTPRC and SHP1 (Iversen et al., 2000). Specifically, the pKi values of
    From Table 5, we noticed that, using the baseline representations,                                           OBA, compound 2, and compound 3 against PTP1B are 4.63, 4.25, and
random forest incorrectly predicted COX-1 and COX-2 to be equally                                                6.69, respectively; and their pKi differences to the closest PTP family
favorable targets for each drug. This is because the two proteins are                                            protein are 0.75, 0.7, and 2.47, respectively (Iversen et al., 2000).
from the same family and their representations in Pfam domains are                                                   We used the learned pKi ensemble models in this study. PTP1B,
indistinguishable. Using the novel representations, random forest correctly                                      PTPRA, PTPRC, PTPRE and SHP1 were included in the Ki training
predicted target selectivity for two of the three drugs (celecoxib and                                           set with 343, 33, 16, 6 and 5 samples respectively. These examples just
rofecoxib), whereas our unified RNN-CNN models (both attention                                                   included OBA binding to all but SHP1 and compound 2 binding to PTPRC.
mechanisms) did so for all three. Even though the selectivity levels of the                                          Results in Table 6 showed that random forest using baseline
NSAIDs are very challenging to predict, our models were able to predict                                          representations cannot tell binding affinity differences within the PTP
all selectivities correctly with the caveat that few predicted differences                                       family as the proteins’ Pfam descriptions are almost indistinguishable.
might not be statistically significant (for instance, the 0.03-unit difference                                   Using novel representations, random forest incorrectly predicted target
for rofecoxib using joint attention).
DeepAffinity: Interpretable Deep Learning of Compound–Protein Affinity                                                                                                                                        7

            Baseline rep. + RF Novel rep. + RF Novel rep. + DL (sep. attn.) Novel rep. + DL (joint attn.)
Protein   Comp1 Comp2 Comp3 Comp1 Comp2 Comp3 Comp1 Comp2 Comp3             Comp1 Comp2 Comp3                        (resi. 162-170; red helix at the bottom) and is near the ligand. In fact,
PTP1B     4.15   3.87    5.17    6.70      6.55   6.71     3.76    3.84     3.92       2.84     4.10    4.04         as mentioned before, when the binding site definition is relaxed, all top
PTPRA     4.15   3.87    5.17    6.29      6.59   6.27     2.73    2.90     3.44       2.39     2.62    2.12
PTPRC     4.15   3.87    5.17    6.86      6.73   6.87     3.37    3.25     3.19       3.36     3.49    2.97         10% SSEs were at the binding site. Therefore, in the current unified
PTPRE     4.15   3.87    5.17    6.79      6.68   6.81             3.75     3.85       2.75     2.93    2.61
SHP1      4.15   3.87    5.17    6.71      6.74   6.73
                                                           3.83
                                                           3.37    3.38     3.89       3.42     3.52    3.22
                                                                                                                     RNN-CNN model with attention mechanism, wrong attention could be
Table 6. Predicted pKi values and target specificity for three PTP1B-selective                                       paid to sequence neighbors of ground truth; and additional information
compounds interacting with five proteins in the human PTP family.                                                    (for instance, 2D contact maps or 3D structures of proteins, if available)
                                                                                                                     could be used as additional inputs to reduce false negatives.
selectivity for all 3 compounds, whereas unified RNN-CNN models with                                                     We also max-marginalized βij over protein SSE i for βj – attention
both attention mechanisms correctly did so for all but one (compound                                                 score on atom j of the compound. Many high attention scores were
1 – OBA). We also noticed that, although the separate attention model                                                observed for compound atoms (Fig. S7), which is somewhat intuitive as
predicted likely insignificant selectivity levels for compounds 2 (∆pKi =                                            small-molecule compounds usually fit in protein pockets or grooves almost
0.09) and 3 (∆pKi = 0.03), the joint attention model much improved the                                               entirely. The top-ranked atom happened to be a nitrogen atom forming a
prediction of selectivity margins (∆pKi = 0.58 and 0.82 for compounds                                                hydrogen bond with an aspartate (Asp189) of factor Xa, although more
2 and 3, respectively) and their statistical significances.                                                          cases need to be studied more thoroughly for a conclusion.

3.4 Explaining target selectivity of drugs
After successfully predicting target selectivity for some drugs, we proceed
to explain using attention scores how our deep learning models did so and
what they reveal about those compound-protein interactions.
3.4.1 How do the compound-protein pairs interact?
Given that SPS and SMILES strings are interpretable and attention models
between RNN encoders and 1D convolution layers can report their focus,
we pinpoint SSEs in proteins and atoms in compounds with high attention
scores, which are potentially responsible for CPIs. To assess the idea, we
chose 3 compound-protein pairs that have 3D crystal complex structures
from the Protein Data Bank; and extracted residues in direct contacts with
ligands (their SSEs are regarded ground truth for binding site) for each
protein from ligplot diagrams provided through PDBsum (De Beer et al.,
2013). Based on joint attention scores αij ’s on pairs of protein SSE i and
compound atom j from the single unified RNN-CNN model, we picked the
top 10% (4) SSEs as predicted binding sites. Specifically, we 
                                                              first corrected
                                                                                                                     Fig. 3. Interpreting deep learning models for factor Xa binding-site prediction based on
                                               P
                                                    I
joint attention scores to be βij = αij −            k=1 αkj /I (∀i =                                                 joint attention: 3D structure of factor Xa (colored cartoons including helices, sheets, and
1, . . . , I, j = 1, . . . , J) to offset the contribution of any compound                                           coils) in complex with DX-9065a (black sticks) (PDB ID:1FAX) where protein SSEs are
atom j with promiscuous attentions over all protein SSEs. We then                                                    color-coded by attention scores (βi ) where warmer colors indicate higher attentions.
calculated the attention score βi for protein SSE i by max-marginalization
(βi = maxj βij ). No negative βi was found in this case thus no further
                                                                                                                     3.4.2 How are targets selectively interacted?
treatment was adopted.
                                                                                                                     To predictively explain the selectivity origin of compounds, we designed
                                        Number of SSEs   Top 10% (4) SSEs predicted as binding site by joint attn.
                                                                                                                     an approach to compare attention scores between pairs of CPIs and tested
    Target–Drug Pair    PDB ID total binding site # of TP Enrichment Best rank                     P value           it using factor Xa-selective DX-9065a with known specificity origin.
  Human COX2–rofecoxib   5KIR   40        6          1       1.68        4                         1.1e-2                  For selective compounds that interact with factor Xa over thrombin,
   Human PTP1B–OBA       1C85   34        5          1       1.70        1                         1.1e-10
 Human factor Xa–DX9065 1FAX    31        4          3       5.81        2                         2.2e-16           position 192 has been identified: it is a charge-neutral polar glutamine
                                                                                                                     (Gln192) in Xa but a negatively-charged glutamate (Glu192) in
Table 7. Interpreting deep learning models: predicting binding sites based on                                        thrombin (Huggins et al., 2012). DX-9065a exploited this difference
joint attentions.
                                                                                                                     with a carboxylate group forming unfavorable electrostatic repulsion
                                                                                                                     with Glu192 in thrombin but favorable hydrogen bond with Gln192
    Table 7 shows that, compared to randomly ranking the SSEs, our                                                   in Xa. To compare DX-9065a interacting with the two proteins, we
approach can enrich binding site prediction by 1.7∼5.8 fold for the                                                  performed amino-acid sequence alignment between the proteins and split
three CPIs. Consistent with the case of target selectivity prediction, joint                                         two sequences of mis-matched SSEs (count: 31 and 38) into those of
attention performed better than separate attention did (Table S9). One-                                              perfectly matched segments (count: 50 and 50). In the end, segment 42,
sided paired t-tests (see details in Sec. 1.7 of Supplementary Data)                                                 where SSE 26 of Xa and SSE 31 of thrombin align, is the ground truth
suggested that binding sites enjoyed higher attention scores than non-                                               containing position 192 for target selectivity.
binding sites in a statistically significant way. When the strict definition                                               For DX-9065a interacting with either factor Xa or thrombin, we ranked
of binding sites is relaxed to residues within 5Å of any heavy atom of the                                           the SSEs based on the attention scores from the unified RNN-CNN single
ligand, results were further improved with all top 10% SSEs of factor Xa                                             model and assigned each segment the same rank as its parent SSE. Due to
being at the binding site (Table S10).                                                                               the different SSE counts between thrombin and factor Xa, we normalized
    We delved into the predictions for factor Xa–DX-9065a interaction                                                each rank for segment i by the corresponding SSE count for a rank ratio
in Fig. 3 (the other 2 are in Fig. S6 of Supplementary Data). Warmer                                                 r i . For each segment we then substracted from 1 the average of rank
colors (higher attentions) are clearly focused near the ligand. The red loops                                        ratios between factor Xa and thrombin interactions so that highly attended
connected through a β strand (resi. 171–196) were correctly predicted to                                             segments in both proteins can be scored higher. Fig. 4 shows that the
be at the binding site with a high rank 2, thus a true positive (TP). The                                            ground-truth segment in red was ranked the 2nd among 50 segments albeit
SSE ranked first, a false positive, is its immediate neighbor in sequence                                            with narrow margins over the next 3 segments.
8                                                                                                                                                                 Karimi, Wu, Wang and Shen


                                                                                                 strings can still correspond to valid chemical structures. Therefore, we
                                                                                                 also explore chemical formulae (2D graphs) for compound representation.
                                                                                                     We replaced RNN layers for compound sequences with graph CNN
                     0.8                                                                         (GCNN) in our unified model (separate attention) and kept the rest of the
                                                                                                 architecture. This new architecture is named unified RNN/GCNN-CNN.
                                                                                                 The GCNN part is adopting a very recently-developed method (Gao et al.,
                     0.6
                                                                                                 2018) for compound-protein interactions. More details can be found in

    1 - avg(ra,rb)
                                                                                                 Sec. 1.9 of Supplementary Data.
                     0.4
                                                                                                                                                   SMILES rep.                              Graph rep.
                                                                                                                                    single        parameter parameter+NN    single        parameter parameter+NN
                                                                                                                                                  ensemble ensemble                       ensemble ensemble
                                                                                                 Training                           0.47 (0.94)   0.45 (0.95) 0.44 (0.95)   0.55 (0.92)   0.54 (0.92) 0.55 (0.92)
                     0.2
                                                                                                 Testing                            0.78 (0.84)   0.77 (0.84) 0.73 (0.86)   1.50 (0.35)   1.50 (0.35) 1.34 (0.45)
                                                                                                 Generalization – ER                1.53 (0.16)   1.52 (0.19) 1.46 (0.30)   1.68 (0.05)   1.67 (0.03) 1.67 (0.07)
                                                                                                 Generalization – Ion Channel       1.34 (0.17)   1.33 (0.18) 1.30 (0.18)   1.43 (0.10)   1.41 (0.13) 1.35 (0.12)
                                                                                                 Generalization – GPCR              1.40 (0.24)   1.40 (0.24) 1.36 (0.30)   1.63 (0.04)   1.61 (0.04) 1.49 (0.07)
                     0.0
                                                                                                 Generalization – Tyrosine Kinase   1.24 (0.39)   1.25 (0.38) 1.23 (0.42)   1.74 (0.01)   1.71 (0.03) 1.70 (0.03)
                           1   6   11    16    21    26    31   36    41    46
                                          Pairwise SSE alignment                                 Table 9. Comparing unified RNN-CNN (SMILES strings for compound
                                                                                                 representation) and unified RNN/GCNN-CNN (graphs for compound
Fig. 4. Interpreting deep learning models for factor Xa specificity based on joint attentions.   representation) based on RMSE (and Pearson’s correlation coefficient) for
Pairwise alignment of amino-acid sequences of factor Xa and thrombin decomposed both             pIC50 prediction.
sequences into 50 segments (labeled by indices). These segments are scored by one less the
average of the corrected attention rank ratios for the two compound-protein interactions.            Results in Table 9 indicate that the unified RNN/GCNN-CNN model
The ground truth of specificity origin is in red.                                                using compound graphs did not outperform the unified RNN-CNN model
                                                                                                 using compound SMILES in RMSE and did a lot worse in Pearson’s
4 Discussion                                                                                     correlation coefficient. These results did not show the superiority of
                                                                                                 SMILES versus graphs for compound representations per se. Rather, they
We lastly explore alternative representations of proteins and compounds                          show that graph models need new architectures and further developments
and discuss remaining challenges.                                                                to address the challenge. We note recent advancements in deep graph
                                                                                                 models (Gilmer et al., 2017; Coley et al., 2017; Jin et al., 2018).
4.1 Protein representations using amino acid sequences
As shown earlier, our SPS representations integrate both sequence and
structure information of proteins and are much more compact compared                             5 Conclusion
to the original amino acid sequences. That being said, there is a value                          We have developed accurate and interpretable deep learning models for
to consider a protein sequence representation with the resolution of                             predicting compound-protein affinity using only compound identities and
residues rather than SSEs: potentially higher-resolution precision and                           protein sequences. By taking advantage of massive unlabeled compound
interpretability. We started with unsupervised learning to encode the                            and protein data besides labeled data in semi-supervised learning, we
protein sequence representation with seq2seq. More details are given in                          have jointly trained unified RNN-CNN models for learning context- and
Sec. 1.8 of Supplementary Data.                                                                  task-specific protein/compound representations and predicting compound-
                                                                                                 protein affinity. These models outperform baseline machine-learning
                                        SPS rep. +attention+fw/bw seq. rep. +attention+fw/bw
                                                                                                 models. And impressively, they achieve the relative error of IC50 within
 Training error (Perplexity)                      1.003                      11.46
 Testing error (Perplexity)                       1.001                      12.69
                                                                                                 5-fold for a comprehensive test set and even that within 10-fold for
          Time (h)                                  96                        192                generalization sets of protein classes unknown to the training set. Deeper
                                                                                                 models would further improve the results. Moreover, for the generalization
Table 8. Comparing the auto-encoding performances between amino acid and
                                                                                                 sets, we have devised transfer-learning strategies to significantly improve
SPS sequences using the best seq2seq model (bidirectional GRUs with attention
                                                                                                 model performance using as few as 40 labeled samples.
mechanism).
                                                                                                     Compared to conventional compound or protein representations using
                                                                                                 molecular descriptors or Pfam domains, the encoded representations
    Compared to SPS representations, protein sequences are 10-times
                                                                                                 learned from novel structurally-annotated SPS sequences and SMILES
longer and demanded 10-times more GRUs in seq2seq, which suggests
                                                                                                 strings improve both predictive power and training efficiency for various
much more expensive training. Under the limited computational budget,
                                                                                                 machine learning models. Given the novel representations with better
we trained the protein sequence seq2seq models using twice the time limit
                                                                                                 interpretability, we have included attention mechanism in the unified RNN-
on the SPS ones. The perplexity for the test set turned out to be over 12,
                                                                                                 CNN models to quantify how much each part of proteins or compounds
which is much worse than 1.001 in the SPS case (see Sec. 3.1) and deemed
                                                                                                 are focused while the models are making the specific prediction for each
inadequate for subsequent (semi-)supervised learning. Learning very long
                                                                                                 compound-protein pair.
sequences is challenging in general and calls for advanced architectures
                                                                                                     When applied to case studies on drugs of known target-selectivity,
of sequence models.
                                                                                                 our models have successfully predicted target selectivity in all cases
                                                                                                 whereas conventional compound/protein representations and machine
4.2 Unified RNN/GCNN-CNN for protein SPS strings and
                                                                                                 learning models have failed some. Furthermore, our analyses on attention
    compound graphs                                                                              weights have shown promising results for predicting protein binding sites
We have chosen SMILES representations for compounds partly due to                                as well as the origins of binding selectivity, thus calling for further method
recent advancements of sequence models especially in the field of natural                        development for better interpretability.
language processing. Meanwhile, the descriptive power of SMILES strings                              For protein representation, we have chosen SSE as the resolution
can have limitations. For instance, some syntactically invalid SMILES                            for interpretability due to the known sequence-size limitation of RNN
DeepAffinity: Interpretable Deep Learning of Compound–Protein Affinity                                                                                        9


models (Li et al., 2018). One can easily increase the resolution to residue-      E. L. L., Tate, J., and Punta, M. (2014). Pfam: the protein families
level by simply feeding to our models amino-acid sequences (preferentially        database. Nucleic Acids Research, 42(D1), D222–D230.
of length below 1,000) instead of SPS sequences, but needs to be aware of       Finn, R. D., Clements, J., Arndt, W., Miller, B. L., Wheeler, T. J.,
the much increased computational burden and much worse convergence                Schreiber, F., Bateman, A., and Eddy, S. R. (2015). Hmmer web server:
when training RNNs. For compound representation, we have started with             2015 update. Nucleic acids research, 43(W1), W30–W38.
1D SMILES strings and have also explored 2D graph representations               Gao, K. Y., Fokoue, A., Luo, H., Iyengar, A., Dey, S., and Zhang, P. (2018).
using graph CNN (GCNN). Although the resulting unified RNN/GCNN-                  Interpretable drug target prediction using deep neural representation. In
CNN model did not improve against unified RNN-CNN, graphs are more                IJCAI, pages 3371–3377.
descriptive for compounds and more developments in graph models are             Gilmer, J., Schoenholz, S. S., Riley, P. F., Vinyals, O., and Dahl,
needed to address remaining challenges.                                           G. E. (2017). Neural message passing for quantum chemistry. CoRR,
                                                                                  abs/1704.01212.
                                                                                Gilson, M. K. and Zhou, H.-X. (2007). Calculation of protein-ligand
                                                                                  binding affinities. Annual review of biophysics and biomolecular
Acknowledgments                                                                   structure, 36.
This project is in part supported by the National Institute of General          Gomes, J., Ramsundar, B., Feinberg, E. N., and Pande, V. S. (2017).
Medical Sciences of the National Institutes of Health (R35GM124952                Atomic convolutional networks for predicting protein-ligand binding
to YS) and the Defense Advanced Research Projects Agency (FA8750-                 affinity. arXiv preprint arXiv:1703.10603.
18-2-0027 to ZW). Part of the computing time is provided by the Texas           Huggins, D. J., Sherman, W., and Tidor, B. (2012). Rational approaches
A&M High Performance Research Computing.                                          to improving selectivity in drug design. Journal of medicinal chemistry,
                                                                                  55(4), 1424–1444.
                                                                                Iversen, L. F., Andersen, H. S., Branner, S., Mortensen, S. B., Peters,
References                                                                        G. H., Norris, K., Olsen, O. H., Jeppesen, C. B., Lundt, B. F., Ripka,
Ain, Q. U., Aleksandrova, A., Roessler, F. D., and Ballester, P. J. (2015).       W., et al. (2000). Structure-based design of a low molecular weight,
  Machine-learning scoring functions to improve structure-based binding           nonphosphorus, nonpeptide, and highly selective inhibitor of protein-
  affinity prediction and virtual screening. Wiley Interdiscip Rev Comput         tyrosine phosphatase 1b. Journal of Biological Chemistry, 275(14),
  Mol Sci, 5(6), 405–424.                                                         10300–10307.
Brandstetter, H., Kühne, A., Bode, W., Huber, R., von der Saal, W.,             Jimenez, J., Skalic, M., Martinez-Rosell, G., and De Fabritiis, G. (2018).
  Wirthensohn, K., and Engh, R. A. (1996). X-ray structure of active site-        KDEEP: Protein-Ligand Absolute Binding Affinity Prediction via 3D-
  inhibited clotting factor xa implications for drug design and substrate         Convolutional Neural Networks. J Chem Inf Model, 58(2), 287–296.
  recognition. Journal of Biological Chemistry, 271(47), 29988–29992.           Jin, W., Barzilay, R., and Jaakkola, T. S. (2018). Junction tree variational
Cang, Z. and Wei, G. W. (2017). TopologyNet: Topology based deep                  autoencoder for molecular graph generation. CoRR, abs/1802.04364.
  convolutional and multi-task neural networks for biomolecular property        Kalchbrenner, N. and Blunsom, P. (2013). Recurrent continuous
  predictions. PLoS Comput. Biol., 13(7), e1005690.                               translation models. In EMNLP, volume 3, page 413.
Chang, R. L., Xie, L., Xie, L., Bourne, P. E., and Palsson, B. P. (2010).       Keiser, M. J., Setola, V., Irwin, J. J., Laggner, C., Abbas, A., Hufeisen,
  Drug off-target effects predicted using structural analysis in the context      S. J., Jensen, N. H., Kuijer, M. B., Matos, R. C., Tran, T. B., et al. (2009).
  of a metabolic network model. PLoS Comput. Biol., 6(9), e1000938.               Predicting new molecular targets for known drugs. Nature, 462(7270),
Chen, X., Yan, C. C., Zhang, X., Zhang, X., Dai, F., Yin, J., and Zhang, Y.       175.
  (2016). Drug-target interaction prediction: databases, web servers and        Koh, P. W. and Liang, P. (2017). Understanding black-box predictions via
  computational models. Brief. Bioinformatics, 17(4), 696–712.                    influence functions. In D. Precup and Y. W. Teh, editors, Proceedings of
Cheng, F., Zhou, Y., Li, J., Li, W., Liu, G., and Tang, Y. (2012). Prediction     the 34th International Conference on Machine Learning, volume 70
  of chemical–protein interactions: multitarget-qsar versus computational         of Proceedings of Machine Learning Research, pages 1885–1894,
  chemogenomic methods. Molecular BioSystems, 8(9), 2373–2384.                    International Convention Centre, Sydney, Australia. PMLR.
Cheng, J., Randall, A. Z., Sweredoski, M. J., and Baldi, P. (2005). Scratch:    Kuhn, M., von Mering, C., Campillos, M., Jensen, L. J., and Bork, P.
  a protein structure and structural feature prediction server. Nucleic acids     (2007). Stitch: interaction networks of chemicals and proteins. Nucleic
  research, 33(suppl_2), W72–W76.                                                 acids research, 36(suppl_1), D684–D688.
Cheng, Z., Zhou, S., Wang, Y., Liu, H., Guan, J., and Chen, Y.-                 Leach, A. R., Shoichet, B. K., and Peishoff, C. E. (2006). Prediction of
  P. P. (2016). Effectively identifying compound-protein interactions by          protein-ligand interactions. Docking and scoring: successes and gaps. J.
  learning from positive and unlabeled examples. IEEE/ACM transactions            Med. Chem., 49(20), 5851–5855.
  on computational biology and bioinformatics.                                  Li, S., Li, W., Cook, C., Zhu, C., and Gao, Y. (2018). Independently
Cho, K., Van Merriënboer, B., Bahdanau, D., and Bengio, Y. (2014).                recurrent neural network (indrnn): Building A longer and deeper RNN.
  On the properties of neural machine translation: Encoder-decoder                CoRR, abs/1803.04831.
  approaches. arXiv preprint arXiv:1409.1259.                                   Liu, T., Lin, Y., Wen, X., Jorissen, R. N., and Gilson, M. K. (2006).
Coley, C. W., Barzilay, R., Green, W. H., Jaakkola, T. S., and Jensen, K. F.      Bindingdb: a web-accessible database of experimentally determined
  (2017). Convolutional Embedding of Attributed Molecular Graphs for              protein–ligand binding affinities. Nucleic acids research, 35(suppl_1),
  Physical Property Prediction. J Chem Inf Model, 57(8), 1757–1772.               D198–D201.
De Beer, T. A., Berka, K., Thornton, J. M., and Laskowski, R. A. (2013).        Lu, J., Yang, J., Batra, D., and Parikh, D. (2016). Hierarchical question-
  Pdbsum additions. Nucleic acids research, 42(D1), D292–D296.                    image co-attention for visual question answering. In Advances In Neural
Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K., and                Information Processing Systems, pages 289–297.
  Harshman, R. (1990). Indexing by latent semantic analysis. Journal            Luo, Y., Zhao, X., Zhou, J., Yang, J., Zhang, Y., Kuang, W., Peng, J.,
  of the American society for information science, 41(6), 391.                    Chen, L., and Zeng, J. (2017). A network integration approach for drug-
Finn, R. D., Bateman, A., Clements, J., Coggill, P., Eberhardt, R. Y., Eddy,      target interaction prediction and computational drug repositioning from
  S. R., Heger, A., Hetherington, K., Holm, L., Mistry, J., Sonnhammer,           heterogeneous information. Nature communications, 8(1), 573.
10                                                                                                                       Karimi, Wu, Wang and Shen


Magnan, C. N. and Baldi, P. (2014).              Sspro/accpro 5: almost          S3.
  perfect prediction of protein secondary structure and relative solvent       Tian, K., Shao, M., Wang, Y., Guan, J., and Zhou, S. (2016). Boosting
  accessibility using profiles, machine learning and structural similarity.      compound-protein interaction prediction by deep learning. Methods,
  Bioinformatics, 30(18), 2592–2597.                                             110, 64–72.
Mayr, A., Klambauer, G., Unterthiner, T., and Hochreiter, S. (2016).           Wallach, I., Dzamba, M., and Heifets, A. (2015). Atomnet: a deep
  Deeptox: Toxicity prediction using deep learning.            Frontiers in      convolutional neural network for bioactivity prediction in structure-
  Environmental Science, 3, 80.                                                  based drug discovery. arXiv preprint arXiv:1510.02855.
Mikolov, T., Chen, K., Corrado, G., and Dean, J. (2013). Efficient             Wan, F. and Zeng, J. (2016). Deep learning with feature embedding for
  estimation of word representations in vector space. arXiv preprint             compound-protein interaction prediction. bioRxiv, page 086033.
  arXiv:1301.3781.                                                             Wang, S., Li, W., Liu, S., and Xu, J. (2016a). Raptorx-property: a web
Power, A., Berger, A. C., and Ginsburg, G. S. (2014). Genomics-enabled           server for protein structure property prediction. Nucleic Acids Research,
  drug repositioning and repurposing: insights from an IOM Roundtable            44(W1), W430–W435.
  activity. JAMA, 311(20), 2063–2064.                                          Wang, Y. and Zeng, J. (2013). Predicting drug-target interactions using
Ribeiro, M. T., Singh, S., and Guestrin, C. (2016). "why should i trust          restricted Boltzmann machines. Bioinformatics, 29(13), i126–134.
  you?": Explaining the predictions of any classifier. In Proceedings of the   Wang, Y., Xiao, J., Suzek, T. O., Zhang, J., Wang, J., and Bryant,
  22Nd ACM SIGKDD International Conference on Knowledge Discovery                S. H. (2009). Pubchem: a public information system for analyzing
  and Data Mining, KDD ’16, pages 1135–1144, New York, NY, USA.                  bioactivities of small molecules. Nucleic acids research, 37(suppl_2),
  ACM.                                                                           W623–W633.
Santos, R., Ursu, O., Gaulton, A., Bento, A. P., Donadi, R. S., Bologa,        Wang, Z., Chang, S., Yang, Y., Liu, D., and Huang, T. S. (2016b). Studying
  C. G., Karlsson, A., Al-Lazikani, B., Hersey, A., Oprea, T. I., and            very low resolution recognition using deep networks. In Proceedings
  Overington, J. P. (2017). A comprehensive map of molecular drug                of the IEEE Conference on Computer Vision and Pattern Recognition,
  targets. Nat Rev Drug Discov, 16(1), 19–34.                                    pages 4792–4800.
Shi, Y., Zhang, X., Liao, X., Lin, G., and Schuurmans, D. (2013). Protein-     Weininger, D. (1988). Smiles, a chemical language and information
  chemical interaction prediction via kernelized sparse learning svm. In         system. 1. introduction to methodology and encoding rules. Journal
  Pacific Symposium on Biocomputing, pages 41–52.                                of chemical information and computer sciences, 28(1), 31–36.
Sutskever, I., Martens, J., Dahl, G., and Hinton, G. (2013). On                Xu, Z., Wang, S., Zhu, F., and Huang, J. (2017).                   Seq2seq
  the importance of initialization and momentum in deep learning. In             fingerprint: An unsupervised deep molecular embedding for drug
  International conference on machine learning, pages 1139–1147.                 discovery. In Proceedings of the 8th ACM International Conference on
Sutskever, I., Vinyals, O., and Le, Q. V. (2014). Sequence to sequence           Bioinformatics, Computational Biology, and Health Informatics, pages
  learning with neural networks. In Advances in neural information               285–294. ACM.
  processing systems, pages 3104–3112.                                         Yu, H., Chen, J., Xu, X., Li, Y., Zhao, H., Fang, Y., Li, X., Zhou, W.,
Suzek, B. E., Wang, Y., Huang, H., McGarvey, P. B., Wu, C. H., and               Wang, W., and Wang, Y. (2012). A systematic prediction of multiple
  Consortium, U. (2014). Uniref clusters: a comprehensive and scalable           drug-target interactions from chemical, genomic, and pharmacological
  alternative for improving sequence similarity searches. Bioinformatics,        data. PloS one, 7(5), e37608.
  31(6), 926–932.
Tabei, Y. and Yamanishi, Y. (2013). Scalable prediction of compound-
  protein interactions using minwise hashing. BMC systems biology, 7(6),
