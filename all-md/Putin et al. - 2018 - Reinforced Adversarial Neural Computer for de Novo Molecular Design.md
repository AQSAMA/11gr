                                                                                                                                                                  This is an open access article published under an ACS AuthorChoice License, which permits
                                                                                                                                                                  copying and redistribution of the article or any adaptations for non-commercial purposes.




                                                                                                                                                                                                                                                                     Article

                                                                                                                                                                   Cite This: J. Chem. Inf. Model. 2018, 58, 1194−1204                                   pubs.acs.org/jcim




                                                                                                          Reinforced Adversarial Neural Computer for de Novo Molecular
                                                                                                          Design
                                                                                                          Evgeny Putin,*,†,‡ Arip Asadulaev,‡ Yan Ivanenkov,†,¶,§ Vladimir Aladinskiy,†,¶
                                                                                                          Benjamin Sanchez-Lengeling,∥ Alán Aspuru-Guzik,∥,⊥ and Alex Zhavoronkov*,†,#
                                                                                                          †
                                                                                                           Pharma.AI Department, Insilico Medicine, Inc, Baltimore, Maryland 21218, United States
                                                                                                          ‡
                                                                                                           Computer Technologies Lab, ITMO University, St. Petersburg 197101, Russia
                                                                                                          ¶
                                                                                                            Moscow Institute of Physics and Technology (State University), 9 Institutskiy lane, Dolgoprudny City, Moscow Region, 141700,
                                                                                                           Russian Federation




               Downloaded via 45.128.121.112 on March 16, 2026 at 03:01:04 (UTC).
                                                                                                          §
                                                                                                           Institute of Biochemistry and Genetics Russian Academy of Science (IBG RAS), Ufa Scientiﬁc Centre, Oktyabrya Prospekt 71,
                                                                                                           450054, Ufa, Russian Federation
                                                                                                          ∥
                                                                                                            Chemistry and Chemical Biology Department, Harvard University, 12 Oxford Street, Cambridge, Massachusetts 02143, United
                                                                                                           States
                                                                                                          ⊥
                                                                                                            Biologically-Inspired Solar Energy Program, Canadian Institute for Advanced Research (CIFAR), Toronto, Ontario M5S 1M1,
                                                                                                           Canada
                                                                                                          #
                                                                                                           The Buck Institute for Research on Aging, 8001 Redwood Boulevard, Novato, California 94945, United States
                                                                                                              *
                                                                                                              S Supporting Information



                                                                                                              ABSTRACT: In silico modeling is a crucial milestone in
                                                                                                              modern drug design and development. Although computer-
                                                                                                              aided approaches in this ﬁeld are well-studied, the application
                                                                                                              of deep learning methods in this research area is at the
                                                                                                              beginning. In this work, we present an original deep neural
                                                                                                              network (DNN) architecture named RANC (Reinforced




See https://pubs.acs.org/sharingguidelines for options on how to legitimately share published articles.
                                                                                                              Adversarial Neural Computer) for the de novo design of
                                                                                                              novel small-molecule organic structures based on the
                                                                                                              generative adversarial network (GAN) paradigm and reinforce-
                                                                                                              ment learning (RL). As a generator RANC uses a diﬀerentiable
                                                                                                              neural computer (DNC), a category of neural networks, with increased generation capabilities due to the addition of an explicit
                                                                                                              memory bank, which can mitigate common problems found in adversarial settings. The comparative results have shown that
                                                                                                              RANC trained on the SMILES string representation of the molecules outperforms its ﬁrst DNN-based counterpart ORGANIC
                                                                                                              by several metrics relevant to drug discovery: the number of unique structures, passing medicinal chemistry ﬁlters (MCFs),
                                                                                                              Muegge criteria, and high QED scores. RANC is able to generate structures that match the distributions of the key chemical
                                                                                                              features/descriptors (e.g., MW, logP, TPSA) and lengths of the SMILES strings in the training data set. Therefore, RANC can be
                                                                                                              reasonably regarded as a promising starting point to develop novel molecules with activity against diﬀerent biological targets or
                                                                                                              pathways. In addition, this approach allows scientists to save time and covers a broad chemical space populated with novel and
                                                                                                              diverse compounds.


                                                                                                          ■    INTRODUCTION
                                                                                                          Early stages of modern drug design and development (DDD)
                                                                                                                                                                                           cules are also ﬁltered by expert opinion, to be ﬁnally considered
                                                                                                                                                                                           as potential lead compounds for organic synthesis, to be further
                                                                                                          are commonly based on three crucial scientiﬁc disciplines: in                    investigated in an appropriate protein or cell-based assay.
                                                                                                          silico modeling, combinatorial organic synthesis, and high-                         Based on their performance, structures and motifs are
                                                                                                          throughput biological screening (HTS).1 A huge number of                         incorporated into subsequent HTS cycles where other
                                                                                                          novel small-molecule drug molecules [molecule, structure,                        properties might be the focus of the optimization: selectivity
                                                                                                          compound, and molecular structure are used interchangeably in
                                                                                                                                                                                           proﬁle, metabolic stability, surrogate ADME properties,
                                                                                                          the manuscript] with high diversity in structure have been
                                                                                                          discovered via this cumulative approach.2−6                                      potential toxicity (for instance, hERG channels inhibition),
                                                                                                              At the modeling and HTS stages, in silico techniques are                     solubility, permeability, and stability. The best candidates are
                                                                                                          utilized to characterize desired molecular qualities for a focused
                                                                                                          target,7 such as activity, selectivity, pharmacokinetic proﬁle,                  Received: December 2, 2017
                                                                                                          toxicity, solubility, stability, and synthetic accessibility. Mole-              Published: May 15, 2018

                                                                                                                                        © 2018 American Chemical Society            1194                                                           DOI: 10.1021/acs.jcim.7b00690
                                                                                                                                                                                                                                        J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                 Article

incorporated to preclinical in vivo evaluation programs and                potential problem can arise in the adversarial component in
clinical trials.                                                           the ORGANIC paradigm, leading to a collapse during training,
   Recently due to advances in machine learning (ML) and                   and thus becoming a naive RL approach.24 When generating
artiﬁcial intelligence (AI) techniques, de novo structure                  SMILES, the perfect discriminator problem might translate to
generation has been adapted as a data-driven approach to                   producing structures with much shorter string lengths when
provide novel good molecules either targeted on a particular               compared to the initial training set. This can lead to chemical
target or on a class of targets with the ultimate goal of being            characteristics such as molecular weight, the number of atoms,
able to suggest structures smartly, ﬁnding interesting                     logP, and TPSA that diﬀer substantially from the initial
compounds suitable for further developement as an expert                   distribution of the training set. Such a degenerative process in
medicinal chemist would.                                                   the generated molecules is undesirable and can prevent
   While these approaches can be quite fast and generate a large           discovery of novel, eﬀective, and diverse compounds.
amount of samples, the complete drug discovery cycle is many                  There are many ongoing eﬀorts to study and improve the
orders of magnitude slower and more expensive. For instance,               convergence properties in GANs. Some rely on modifying the
from development to market, a new drug can take 10 years and               loss functions;28 other paths of improvement rely on larger
cost 2.6 billion dollars.8                                                 training sets or altering the discriminator or generator network.
   For a known target, a medicinal chemist is usually faced with           Our approach lies in utilizing a more powerful generator
a very tight chemical space around the reported candidate                  network to make better artiﬁcial samples to prevent the
molecule, it is estimated the patent landscape of the                      discriminator model from overcoming the generator during
pharmaceutical industry covers up to 70% of all possible                   training. Previous eﬀorts have utilized less powerful architec-
structural modiﬁcations and analogues.9 It should be noted that            tures such as long short-term memory (LSTM)29 and gated
the space of all organic synthetically available drug-like                 recurrent units in recurrent neural networks (RNNs) for
molecules is estimated to be 1060−10100 compounds.10                       sequence generation. With this purpose we utilize a diﬀer-
Coverage of candidates should take into account desired                    entiable neural computer (DNC) 30 architecture which
features and be clear of intellectual property (IP) conﬂicts.              incorporates a memory bank to account for short and long-
Moreover, diversity and novelty to existing chemistry should be            term patterns of sequences. It should be noted that Popova et
taken into account. However, these challenges can be eﬀectively            al.31 have also previously utilized memory-augmented LSTM
tackled with joint in silico techniques and ML.                            networks coupled with RL.
   AI-based methods and particularly deep neural networks                     The introduced architecture called RANC (Reinforced
(DNNs) recently have made tremendous progress in pattern                   Adversarial Neural Computer) meets the mentioned problem
recognition, nature language processing,11 biomedicine,12                  and demonstrates performance superior to ORGANIC in
bioinformatics,13,14 and particularly in DDD.15−19 We have                 several metrics key to drug discovery. Our engine generates
recently described the application of DNNs for drug                        more unique and diverse structures as well as clusters with the
repurposing and for the prediction of key pharmacological                  lengths close to the reference samples, keeping the distributions
properties.20 In addition, DNNs have been actively used to                 of key molecular descriptors as in the training sets. As a result,
generate chemical structures de novo, thereby providing a really           many of the resulting structures meet the crucial criteria used in
extensive chemical space ﬁlled with a number of various                    medicinal chemistry of today and are able to pass medicinal
molecules.21−24 Nevertheless, as mentioned above, such                     chemistry ﬁlters (MCFs). Such analysis has also been
networks still need to be able to tackle the constrains for real           performed for two training data sets to estimate how the
world applications. Current models need to be able to                      quality of the reference molecules impacts the properties of the
recognize interesting and attractive scaﬀolds, easily synthesiz-           generated structures. Our approach is the ﬁrst that combines a
able products and potential patterns relevant to medicinal                 DNC architecture with RL and adversarial training.
chemistry. Several attempts are currently underway to address                 Our contribution in the work is as follows:
these issues;17,24 however, this problem has not been solved yet.              1. We tackle current problems with adversarial training by
   One of the most successful attempts to address the                             proposing a generator architecture with external memory.
aforementioned issues is an ORGANIC (Objective-Reinforced                         An analysis of the generated molecules showed that
Generative Adversarial Network for Inverse-design Chemistry)                      RANC molecules match the distributions of the lengths
architecture25 that combines adversarial training26 and deep                      and the key molecular descriptors of the training
reinforcement learning (RL). Based on the SMILES string                           molecules. We compare with ORGANIC and report
representation of the molecules, ORGANIC trains a generator                       improvements in generation with these parameters.
model to create molecular structures that are penalized or                     2. Second, we perform extensive chemical analysis of the
rewarded by a discriminator model and a reward function                           training molecules as well as of molecules generated by
which quantiﬁes desired properties such as drug-likeliness. The                   the ORGANIC and RANC models which had not been
discriminator attempts to classify proposed molecules as fake or                  previously reported. By this analysis we assess how a
real, based on a data distribution, essentially incentivizing the                 preﬁltered training set inﬂuences the quality of the
generator to create realistic samples. This allows scientists to                  generated structures and compare molecules generated
generate targeted molecules with predeﬁned desired properties                     by both models from the medicinal chemistry
what can potentially be very useful in in silico DDD process.                     perspective.

                                                                           ■
   On the other hand, generative adversarial networks (GANs)
can be problematic to train, often suﬀering from mode-collapse,
when the generator ends up exploiting repetitious patterns in                  METHOD
samples. Or from the perfect discriminator problem,27 when a               The generation of discrete data using RNNs, in particular,
discriminator overwhelms the generator, preventing the                     LSTMs29 with maximum likelihood estimation (MLE), has
generator from learning or improving its capacity. This                    been shown to work well in practice. However, this often
                                                                    1195                                                   DOI: 10.1021/acs.jcim.7b00690
                                                                                                                J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                             Article

suﬀers from the so-called exposure bias, lacking some of the                   ance in sequence classiﬁcation tasks.36 The objective of Dϕ is to
multiscale structures or salient features of the data.                         minimize the cross entropy between the ground truth and the
   Graves et al.30 proposed an extension of the neural Turing                  generated sequences. We also applied discriminator pretraining
machine32 called DNC. DNC comprises a controller which                         with the ﬁxed generator Gθ after MLE pretraining, where
could be any type of DNN, with external memory trained in the                  parameter ζ regulates for how many epochs the discriminator
end-to-end manner. In graph experiments, after almost two                      should be pretrained only on valid SMILES sequences Y′.
million training samples, LSTM reached an average of only
37%, while DNCs reached up to 98.8% accuracy after one                             ▽ϕJ(ϕ) =
million training samples. During synthetic question answering                         ⎧ min E
trials using the bAbI data set,33 DNC has also outperformed                           ⎪ ϕ Y ∼ pdata (Y )[log D(Y )]
LSTM by a signiﬁcant margin.30 Coupled with RL, DNC are                               ⎪
able to read and write sequence structures that are relevant for                      ⎪ + EY ∼ pGθ (Y )[log(1 − D(Y ))], if epoch < ζ
                                                                                      ⎪
the reward.                                                                           ⎨
   As well as in question answering task, in automatic molecule                       ⎪ min EY ′∼ p (Y )[log D(Y ′)]
                                                                                         ϕ         data ′
generation, the capacity and strength of the model play key                           ⎪
                                                                                      ⎪   + E Y ∼ pG (Y )[log(1
roles and serve as the main argument for the selection of the                                        θ  ′
                                                                                      ⎪ − D(Y ′))],
DNC architecture for the generation of molecular structures.                          ⎩                                  if epoch > ζ                          (2)
   The RANC (see Figure 1) method is based on the
ORGANIC paradigm, where DNC is applied instead of an                           To calculate Q(s0, y1) for partial sequences at intermediate
                                                                               states and also to avoid long-term reward problem, N-time
                                                                               Monte Carlo search MCGθ has been applied. Following the roll-
                                                                               out policy Gβ, MCGθ starts to roll out from some state until it
                                                                               reaches the end of the sequence.
                                                                                   MCGθ (Y1: t ; N ) = {Y1:1 T , ..., Y1:NT }                                  (3)
                                                                               Then we are able to compute Q(s, a) for every intermediate
                                                                               state using MCGθ, and thus, we can present an approximation of
                                                                               the rewards for the state s and the action a per every generated
                                                                               sample in a batch.
                                                                                                                 ⎧    N
                                                                                                                 ⎪ 1 ∑ R(Y1:n T ), Y1:n T if t < T
                                                                                                                 ⎪ N n=1
                                                                                   Q (s = Y1: t − 1 , a = yt ) = ⎨            G
                                                                                                                 ⎪ ∈ MC θ (Y1: T ; N ),
                                                                                                                 ⎪
                                                                                                                 ⎩ R(Y1: T ),             if t = T
Figure 1. Schematic view of the RANC model. The generator’s                                                                                                    (4)
controller generates samples and also produces vectors that para-
metrize one write head (green) and read heads (orange). The write              where, following the original ORGANIC concept, the reward is
and erase vectors, deﬁned by the write head, are used to edit the N·W          a sum of the discriminator probability Dϕ(Y1:T) (which
external memory matrix. Then, generated and real samples are used to           measures how close the generated sequences Y1:T are to the
train the discriminator. After training, the discriminator returns             ground truth sequences) and the objective reward functions O
rewards which are estimated as a likelihood of fooling the                     (which is equal to 1, when the sequence meets to the
discriminator, and the sum of these rewards multiplied by the lambda           requirements of the ﬁlter, and 0 otherwise).
coeﬃcient, applies to the training of the generator.
                                                                                   R(Y1: T ) = λ ·Dϕ(Y1: T ) + (1 − λ) ·O(Y1: T )                              (5)
LSTM. The use of DNC as a SMILES-based θ-parametrized                             Finally, the DNC generator Gθ parameters θ can be derived
molecule generator Gθ has several advantages, all of them are                  following SeqGAN34 unbiased estimation.
rooted in the availability of diﬀerentiable external memory and                                        T
attention mechanisms. The ﬁrst advantage is the ability of DNC                                   1
to remember very complex sequences. The second one is that                         ▽θ J(θ ) ≃      ∑ E y ∼ G (y | Y )[▽θ log Gθ(yt |Y1:t− 1)·
                                                                                                 T t = 1 t θ t 1:t−1
DNC allows generation of much longer sequences Y1:T = (y1, ...,
yT) compared to LSTM, where T is the length of the sequence.                                     Q (Y1: t − 1 , yt )]                                          (6)
   We used the MLE for pretraining the generator Gθ34 and RL
for training it via in an adversarial setting. The objective of the               After the generated sequences become closer to the original
RANC generator Gθ is to simultaneously fool ϕ-parametrized                     ones, the discriminator Dϕ should be retrained using eq 2. The
discriminator Dϕ and maximize the objective reward function                    overall training procedure of the RANC model is summarized
O, based on the policy gradient technique.35                                   in Algorithm 1.

   J(θ ) = ∑ Gθ (y1|s0) ·Q (s0 , y1)
            y1 ∈ Y                                               (1)
                                                                               ■    RESULTS
                                                                                   Data. We have used two diﬀerent data sets:
where Q(s, a) is an expected total reward starting from state s,                   1. Drugs data set: a subset of 15 000 drug-like compounds
taking action a. We used a convolutional neural network                               from the ZINC37 database of 35 million commercially
(CNN) as discriminator Dϕ, because it showed high perform-                            available compounds. The selected samples were
                                                                        1196                                                           DOI: 10.1021/acs.jcim.7b00690
                                                                                                                            J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                     Article

                                                                             proprietary ChemoSoft Software by the ChemDiv company.
                                                                             The results of such analysis are presented in Table 1.

                                                                             Table 1. Key Chemical Statistical Parameters for the CD and
                                                                             Drugs Data Sets
                                                                                       data set                  CD                        Drugs
                                                                                    size                        15000                      15000
                                                                                    diversity                   0.87                       0.86
                                                                                    fragmentsa                  8510                       21773
                                                                                    clusters                    793                        223
                                                                                    singletons                  3035                       13554
                                                                                    heterocyclesb               644                        1052
                                                                                    cluster sizec               18.9                       67.2
                                                                                    MCF (%)                     0.14                       32.6
        identical in structure to that used by Sanchez-Lengeling                    RO5 (%)                     77.9                       89.7
        and colleagues.25                                                    a
                                                                               Number of unique fragments considered to be diverse. bNumber of
     2. ChemDiv (CD) data set: a collected subset of 15 000                  unique heterocycles. cAverage cluster size. Percentages are taken over
        drug-like molecules available within the ChemDiv                     the entire data set.
        [http://www.chemdiv.com/] stock collection.
   One of the most reliable ways to generate more adequate                      As shown in Table 1, the CD and Drugs data sets have a
structures appropriate for subsequent synthesis and biological               similar diversity coeﬃcient; however, the remaining features are
evaluation, in terms of rationality and drug discovery success, is           notably diﬀerent. Thus, the number of structural clusters in the
a training database that contains a suﬃcient number of                       CD data set is almost four times higher in contrast to the Drugs
reference molecules to approximate and cover the chemical                    data set. On the contrary, the number of singletons is four
space we wish to optimize. These samples should meet several                 times lower vs the CD data set. Keeping in mind that the
criteria important for further development. One of our goals is              diversity of both data sets is almost identical, this clearly
to estimate how a preﬁltered training set inﬂuences the quality              indicates that the CD molecules are distributed more normally
of the generated structures.                                                 and the related chemical space is more structured and well-
   As an exploratory analysis, we studied chemical statistical               organized to avoid undesired outliers. However, heterocyclic
features of the training data sets. For each data set, we have               diversity of the CD data set is slightly lower than that of the
calculated internal diversity, the number of unique diverse                  Drugs data set. In our opinion, from the medicinal chemistry
fragments, the number of clusters, singletons, the number of                 perspective, the number of molecules, which successfully passed
unique heterocycles, average cluster size, the number of                     MCFs, is one of the crucial milestones for the development of
compounds that have not passed MCFs, number of molecules                     novel drug molecules with low rate of toxicity and side-eﬀects.
that satisﬁed drug-likeness criteria, for example, Lipinski rule of          To our satisfaction, CD pool is much more abundant with good
ﬁve (RO5).                                                                   compounds in contrast to Drugs molecules. This issue can be of
   One of the most important statistical features for medicinal              critical signiﬁcance for the generation of novel structures using
chemistry is the presence or absence of some substructures or                deep learning engines.
fragments in a compound. For this case the Fragments metric                     Settings. To perform an objective comparison between
looks at the number of unique fragments that are identiﬁed as                RANC and ORGANIC all the trials were performed with
diverse in a set. Details for selection are describe by Trepalin et          almost the same hyper-parameters and settings, except for the
al. 38 Additionally, MCFs allow scientists to eliminate                      number of training epochs, because these algorithms train at
compounds that contain “alert” substructures. For instance,                  diﬀerent rates. As an input for the RANC/ORGANIC model
the presence of 1,4-Michael acceptors fragment in the                        we use a SMILES string encoded as a one-hot vector. For each
compound could potentially lead to toxicity39 and cause                      data set, we create a dictionary based on unique characters that
various side eﬀects. Herein, we have applied 150 MCFs (for                   are used for encoding the SMILES. The sizes of the dictionaries
more details see the work of Kalgutkar et al.40): 1,4-Michael                for the CD and Drugs data sets were 29 and 34, accordingly.
acceptors, electrophilic spices, strained heterocycles, undesir-                The DNC generator Gθ in the RANC model consisted of
able elements (P, Si, B, etc.), metabolically unstable                       LSTM controller with 256 neurons, with one read head R, and
compounds, alkylators and intercalators, sugars, nucleosides,                memory size of N·W, where N is a length of train data
hemiacetal and aminals, Schiﬀ bases, reactive groups, chelators.             dictionary, and W is a max length (90) of train data sequences.
   The internal diversity of the compounds included in the                   A depth search of 16 was utilized for the Monte Carlo policy
reference data set was calculated based on extended-                         rollout. RMSprop was applied to optimize the controller with
connectivity ﬁngerprints41 using Tanimoto similarity.42 Cluster-             1× 10−3 leaning rate and 0.9 momentum. Coeﬃcient λ for the
ing analysis was performed as follows. Molecules were                        reward function was set to optimal value of 0.5 and coeﬃcient ζ
distributed in diﬀerent clusters by the similarity in structure              was set to 0.8. The settings of the discriminator Dϕ remained
using a routine Tanimoto approach. Compounds with a                          the same as in the ORGANIC model. The batch size was set to
similarity coeﬃcient over 0.6 were assigned to the same cluster.             64 for both the generator and the discriminator.23
The minimum number of structures per cluster (5) was                            The RANC model was implemented in Tensorﬂow.43 We
selected empirically to reduce the number of singletons and to               used the ORGANIC implementation as made available by
adequately assort compounds among clusters thereby minimiz-                  August 2017 [available at https://github.com/aspuru-guzik-
ing overlapping. All the calculations were performed using                   group/ORGANIC]. RDKit software was used to preprocess
                                                                      1197                                                     DOI: 10.1021/acs.jcim.7b00690
                                                                                                                    J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                           Article




Figure 2. (left) Classiﬁcation accuracies of the discriminators by pretraining epochs. (right) Mean values of the adversarial rewards of the generators
by pretraining epochs. Numbers after names of the models in the legends correspond to pretraining epochs of the generators.

and analyze molecules.44 Training of the models was conducted                      Training and Evaluation. Here the RANC and ORGAN-
using NVIDIA Titan Pascal GPUs with 128 Gb of RAM.                              IC models were trained on the CD and Drugs data sets with
   Perfect Discriminator Problem. In adversarial training,                      RO5 as objective-reinforced reward function. To perform an
the goal is to obtain a generator distribution that is able to                  honest comparison of the models we restricted the length of
match the real data distribution perfectly then the discriminator               the training SMILES strings up to 90 characters. For
will be maximally confused, predicting 0.5 for all inputs. A                    ORGANIC, we used 240 and 100 epochs to pretrain the
perfect discriminator would be able to discriminate between                     generator and the discriminator, accordingly, and 100 epochs to
generated and real data perfectly. In this scenario the loss of the             train the model. All other settings of the model remained as
discriminator approaches zero. As a result, the gradient of the                 reported by Guimaraes et al.23 Meanwhile, the RANC model
generator vanishes, making it almost impossible for the                         was trained with only 20 and 15 generator and discriminator
generator to continue improving.                                                pretraining epochs, correspondingly, and solely with 50 RL
   We investigated this issue in the ORGANIC and RANC                           epochs.
models on the CD data set. Generators were pretrained using                        At the end of each epoch, ORGANIC sampled 6400
MLE loss and two instances of the generators were ﬁxed at 50                    molecules as well as RANC. However, ORGANIC sampled
and 100 epochs. Discriminators were pretrained for 100 epochs                   32 000 molecules every tenth epoch. Thus, after 100 RL epochs
to detect fake samples. Mean accuracies and mean adversarial                    of training ORGANIC and 50 epochs of RANC training, we
rewards are shown in Figure 2.                                                  got 896 000 and 320 000 generated SMILES strings of
   Figure 2 shows that accuracy for the ORGANIC                                 molecules, respectively. The statistical analysis of the generated
discriminators is very close to perfect after 15 pretraining                    structures by both models on the CD and Drugs data sets is
epochs. After the MLE pretraining of the generators,                            shown in Table 2.
ORGANIC generates a relatively low percent (24%) of the
valid SMILES strings and the generated molecules contain                        Table 2. Statistics for the Generated SMILES Strings by
noncharacteristic substructures from the training data set. As a                RANC and ORGANIC Models on the CD and Drugs Data
result, after few pretraining epochs of the discriminator, it can               Sets
easily detect fake samples. This could be an issue of a weak
                                                                                                               CD                              Drugs
generator or a too powerful discriminator. This greatly aﬀects
the quality of RL; the rewards from the discriminator become                     data set approach   RANC        ORGANIC            RANC           ORGANIC
much smaller than the objective-reinforced rewards (they are 1                      ave. length        46            23                40               23
if the molecules pass RO5 and 0 otherwise), converting the                          valid (%)          58            87                76               92
process to naive RL. However, the ORGANIC model has a λ                             unique (%)         48            18                76               24
parameter, which regulates the contribution of the rewards, but
even when the λ parameter is set to 0.9, the rewards of the                        RANC generates SMILES stings almost twice as long as
discriminators can be smaller than the objective-reinforced                     ORGANIC (see Table 2). Furthermore, RANC has three times
rewards (see Figure 2).                                                         higher percentage of the unique generated SMILES stings than
   Meanwhile, the RANC discriminators do not reach                              ORGANIC. Although ORGANIC has very good generation
accuracies that are close to 1 even on the hundredth epoch                      rate of the valid SMILES strings on both data sets, such
of the pretraining. Consequently, the adversarial rewards of the                circumstances are explained by the fact that it is much easier for
generators are much bigger compared to ORGANIC. Such                            the model to generate short valid SMILES stings than long
behavior is explained by the fact that the DNC generators have                  ones. RANC is able to preserve the average length of the
a high rate (76%) of generation valid SMILES strings. In                        training SMILES strings.
addition to strengthening the generator and improving the                          Figure 3 shows the changes observed in the average lengths
quality of the generation, we found it useful to apply a special                of generated SMILES strings depending on the training epochs
parameter ζ (see Algorithm 1) which controls how many                           of the models and the distributions of the lengths of the
epochs the discriminator should be pretrained only on the valid                 molecules generated by the models in comparison with training
SMILES strings.                                                                 molecules. RANC stably generates SMILES strings which are
   For molecule generation that retains the properties of the                   close in length to the training molecules. In contrast,
reference molecules it is important to supply adversarial                       ORGANIC generates much shorter SMILES strings after
rewards for the generator. And from the above analysis we                       several RL epochs. This more evidence that the ORGANIC
claim that the RANC model does not suﬀer from the perfect                       model suﬀers from the perfect discriminator problem.
discriminator problem.                                                          Gradients of the discriminator quickly vanishe, and only the
                                                                         1198                                                        DOI: 10.1021/acs.jcim.7b00690
                                                                                                                          J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                   Article




Figure 3. (top) Mean lengths of the generated SMILES strings on each training epoch by ORGANIC and RANC models for the CD and Drugs data
sets using RO5 as objective reward function. Red lines are means in the original data sets. (bottom) Length distribution of the generated SMILES
strings by both models on the CD and Drugs data sets.




Figure 4. Distributions of the representative molecular descriptors calculated for the generated molecules.

RL component suﬃciently contributes to the learning process                  better than longer ones, because it will constantly get the
of the generator.                                                            reward from them.
   In this scenario, it is not very hard for ORGANIC to get                     The same behavior was also observed when using the
some predetermined reward from the RL component by                           Muegge metric,45 a selection criteria for drug-like compounds
generating molecules that could successfully pass RO5, because               that is stronger than RO5 since it utilizes more information
                                                                             about the compounds (see SI Figure 1 and SI Table 1).
the rule does not have lower boundaries for all the chemical
                                                                             Potentially, optimizing with harsher constraints, could help to
properties that are calculated for a molecule. If a sample satisﬁes          alleviate this issue. Further research into the interplay between
the rule, the generator will get a predeﬁned reward, no matter if            the complexity of the rewards in the RL setting and generated
this molecule is a short or long SMILES string. Thus, in                     samples is needed to understand if this degradation can be
general, shorter SMILES strings would improve the generator                  avoided in other ways.
                                                                      1199                                                   DOI: 10.1021/acs.jcim.7b00690
                                                                                                                  J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                       Article

   Nevertheless RANC improves over several of the problems                        mainly achieved by compounds which have not passed MCFs
found in adversarial training, displaying very stable and                         (6952 compounds, 34.7%). In the case of the Drugs data set, a
consistent behavior during training while generating structures                   more similar distribution is observed.
that match the distributions of the training molecules in several                    Additionally we have investigated the distribution of the
key descriptors: length of SMILES strings, molecular weight,                      generated structures by similarity to the compounds from the
logP, TPSA, etc. (see Figure 4). This observation is evidence                     training data sets (see Figure 5 and SI Figure 3). ORGANIC
that the generative component is working, since the samples                       has generated less similar virtual compounds in contrast to
that are created have properties similar to the initial data                      RANC. Thus, only 0.2% and 0.3% of the structures have
distribution. It is of particular importance in a modern DDD                      similarity index more than 0.7 for both CD and Drugs training
process.                                                                          sets. The ORGANIC model has generated about 25% and 15%
   Chemical Analysis of Generated Molecules. To further                           of structures matching the similarity of 0.5−0.7% for the CD
understand the applicability of RANC and ORGANIC in                               and Drugs data sets. In contrast, with the same similarity index
modern in silico molecular design we investigated the generated                   range, the RANC model has generated 45% and 48% of
molecules by both models. We have randomly selected 20 000                        structures, respectively. The number of structures produced by
structures from each pool and for each data set that met to the                   RANC with a similarity index of 0.5−0.7 which apparently
Muegge drug-likeness ﬁlter. Instead of using RO5 as a selection                   exceeds the ORGANIC results. It should be noted that the
criteria we decided to use more rigid one that imposes more                       structures from this range are especially interesting in the case
restrictions on the molecules. For instance, a molecule with                      of a target-speciﬁc generation. On the one hand, compounds
molecular weight less than 200 will not pass the Muegge ﬁlter                     with moderate similarity index retain some crucial structural
but will successfully pass RO5. Thus, the purpose of using the                    patterns of known molecules (privileged scaﬀolds and their
Muegge ﬁlter was to further reﬁne molecules based on                              isosteres); in other words, they are suﬃciently diﬀerent from
medicinal chemistry principals.                                                   the reference compounds.
   The results of the performed analysis are summarized in                           Moreover, Figures 5 and SI Figure 3 show the quality of the
Table 3. The structures generated by RANC are more attractive
                                                                                  generation in orthodox medicinal chemistry terms. The number
                                                                                  of structures which did not pass MCFs are also highlighted.
Table 3. Key Chemical Statistics for the Generated                                Obviously, the RANC model has generated virtual structures
Molecules by RANC and ORGANIC on the CD and Drugs                                 which have more appropriate substructures for drug discovery.
Data Sets
                                                                                  Although the cheminformatics parameters listed in Table 3 do
                                 CD                       Drugs                   not allow us to clearly deﬁne strengths and weaknesses of the
    data set approach   RANC      ORGANIC        RANC        ORGANIC              models, a comparative analysis of the similarity distributions
                                                                                  (see Figure 5 and SI Figure 3) has revealed key diﬀerences
            size        20000         20000      20000            20000
         diversity       0.86          0.89       0.85             0.86
                                                                                  described above. It is also worth mentioning that the proﬁles of
       fragmentsa       256000        428000     341000           324000
                                                                                  similarity distribution for ORGANIC remain almost the same if
          clusters       704            559       434              697
                                                                                  considering two distinguished training sets, while proﬁles for
        singletons      12797         14202      16330            11340           RANC are rather diﬀerent. This is clearly demonstrated by the
      heterocyclesb      2286          3805       1277             1215           number of structures with a similarity index range of 0.7−1. It
       cluster sizec     10.2          10.4        8.5             12.4           can be explained by diﬀerences in the training sets. For
        MCF (%)           7.1          34.7       23.7             39.6           instance, in the case of RANC the average length of produced
a
 Number of unique fragments considered to be diverse. bNumber of
                                                                                  SMILES is 46 and 40 symbols for the CD and Drugs data sets,
unique heterocycles. cAverage cluster size. Percentage values are taken           respectively, while for ORGANIC it is the same (see Table 2).
over entire data set. Shaded values represent best values for parameters          Likewise, another representative example is the percentage of
that are directly comparable.                                                     valid and unique SMILES (see Table 2). Finally, it can be
                                                                                  speculated, that the RANC model is more sensitive to the
in terms of DDD since the number of compounds successfully                        diﬀerences in training sets in comparison to ORGANIC in
passed the MCFs is almost ﬁve and 1.7 times higher for the CD                     terms of diversity.
and Drugs data sets than ORGANIC, respectively. The more                             Additionally, we also looked at QED (Quantitative Estimate
favorable results have been obtained using CD training data set.                  of Drug-likeliness), as an alternative metric for drug-like
The structures generated by RANC are well clustered with an                       compounds. QED is a measure ranging from 0 to 1 that
acceptable number of singletons. Although in some cases                           captures the abstract notion of aesthetics in medicinal
ORGANIC does have higher number of singletons or clusters.                        chemistry,46 penalizing molecular patterns commonly found
   Next, we have studied whenever or not, common diversity                        in common drugs and penalizing patterns that lead to toxicity
and heterocyclic diversity of the generated molecules by both                     or diﬃculty in synthesizability. We computed QED scores for
models are comparable (see SI Figure 2). The slope and                            the molecules from both models and analyzed their
distribution of the structures, for example, in SI Figure 2a are                  distributions, as can be observed in Figure 6. On the CD set,
diﬀerent from that depicted in 2b. Thus, for 10 000 structures                    we can see that both models are able to improve on the initial
(50%) the diversity coeﬃcients are 0.893 and 0.926,                               distribution of the data and get comparable performance. The
respectively (dotted line). The solid line box highlights the                     starkest diﬀerence lies in the Drugs set on which RANC was
number of compounds with a half of diversity scale.                               able to emulate the same distribution of QED scores with
Considering the presented distribution proﬁle, we conclude                        higher mass around the larger values, while ORGANIC has a
that, in general, structures generated by ORGANIC using the                       visibly lower-value shift in its distribution. Overall RANC
CD data set have higher diversity in structure in contrast to                     demonstrates a larger count of molecules with high QED scores
RANC. However, we also speculate that this high diversity is                      in both settings.
                                                                           1200                                                  DOI: 10.1021/acs.jcim.7b00690
                                                                                                                      J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                     Article




Figure 5. Distribution of the generated structures by similarity to the compounds included in the CD training data set; the colorless area in bars
corresponds to compounds which did not pass MCFs.




Figure 6. QED scores of the generated molecules with respect to the training data sets.

  The representative examples of the structures generated by                 adversarial training. Our approach improves over ORGANIC,
the models on the CD and Drugs data sets are shown in                        showing very eﬃcient and stable learning using SMILES strings
Figures 7 and 8, respectively.                                               without any signiﬁcant losses in the length of the generated
  As clearly shown in Figures 7 and 8, the structures generated              structures meanwhile taking into account the distributions of
by RANC (1a−10a and 11a−20a) are more complex and                            the underlying chemical features of the training molecules. In
contain very attractive moieties, e.g. sp3-rich fragments, spiro-,           addition, RANC excels at generating unique and adequate
and PPI frames. These include: annelated benzodiazepinone                    structures.
(12a) which can be attributed, for instance, to β-turn mimetics                 An extensive analysis of relevant metrics to DDD has
category, spiro-dipyrrolidine equipped by Trp-like side-chain                revealed that many structures generated by RANC successfully
(18a), or 2,3-dihydroindole (16a) which can be classiﬁed as α-               passed MCFs and include a considerable number of unique
helix mimetic, as well as compounds with basic nitrogen (pH =                heterocycles and privileged substructures. These parameters are
7.4) and aromatic moiety (e.g., 1a−3a, 17a, 19a) which can be                vital for modern DDD process, as they assist a medicinal
regarded as potential CNS-active molecules, regulators of ion                chemist to select the most attractive molecules and ﬁnd out if
channel activity, or biogenic amine receptors binders, like                  they contain toxic or undesirable fragments, and what about
androgen or serotonin ligands. Anyhow, we, therefore,                        their solubility in the water or DMSO, etc. Therefore, RANC
speculate that the RANC model produces pretty structures                     can be used as a starting point to discover novel small-molecule
quite suitable for organic synthesis and subsequent biological
                                                                             organic molecules with potential biological activity.
evaluation.

■
                                                                                There are many future research directions to improve our
                                                                             framework and tackling DDD challenges in general. One is
    CONCLUSION                                                               integrating more complex reward functions in a multiobjective
In this work, we introduced RANC architecture for de novo                    constrained optimization fashion. Another is exploring addi-
molecular design. Utilizing a DNC controller as a generator                  tional metrics such as natural product-likeliness, synthesiz-
model helps to balance the generator and discriminator during                ability, toxicity, or PAINS scores. There are some better
                                                                      1201                                                     DOI: 10.1021/acs.jcim.7b00690
                                                                                                                    J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                              Article




Figure 7. Structures generated using Drugs data set with ORGANIC model (structures 1−10) and RANC model (structures 1a−10a).




Figure 8. Structures generated using CD data set with ORGANIC model (structures 11−20) and RANC model (structures 11a−20a).

methods in understanding and stabilizing convergence of
adversarial training; some work already lies in Wasserstein
                                                                         ■
                                                                         *
                                                                             ASSOCIATED CONTENT
                                                                         S Supporting Information
distances and actor-critic methods. New RL paradigms such as
evolutionary strategies might allow increasing our capacity and          The Supporting Information is available free of charge on the
speciﬁcity in the optimization of properties. From a medicinal
chemistry perspective, it would be very interesting to                   ACS Publications website at DOI: 10.1021/acs.jcim.7b00690.
investigate how the results of modeling depend on the carefully
                                                                               Figures on SMILES average string length, RO5 and
selected reference compounds as well as the application of the
model for the generation of structures with biological activity                Muegge metrics, diversity plots, and analysis of similarity
toward speciﬁc targets.                                                        (PDF)
                                                                  1202                                                  DOI: 10.1021/acs.jcim.7b00690
                                                                                                             J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                                                          Article


■   AUTHOR INFORMATION
Corresponding Authors
                                                                               Patent Review (2010−2015). Expert Opin. Ther. Pat. 2017, 27, 401−
                                                                               414.
                                                                                (10) Schneider, G.; Fechner, U. Computer-Based De Novo Design of
*E-mail: putin@insilicomedicine.com (E.P.).                                    Drug-Like Molecules. Nat. Rev. Drug Discovery 2005, 4, 649.
*E-mail: alex@insilicomedicine.com (A.Z.).                                      (11) LeCun, Y.; Bengio, Y.; Hinton, G. Deep Learning. Nature 2015,
ORCID                                                                          521, 436−444.
Evgeny Putin: 0000-0002-3012-9708                                               (12) Mamoshina, P.; Vieira, A.; Putin, E.; Zhavoronkov, A.
                                                                               Applications of Deep Learning in Biomedicine. Mol. Pharmaceutics
Alán Aspuru-Guzik: 0000-0002-8277-4434                                        2016, 13, 1445−1454.
Alex Zhavoronkov: 0000-0001-7067-8966                                           (13) Min, S.; Lee, B.; Yoon, S. Deep Learning in Bioinformatics.
Notes                                                                          Briefings Bioinf. 2016, bbw068.
The authors declare the following competing ﬁnancial                            (14) Pastur-Romay, L. A.; Cedrón, F.; Pazos, A.; Porto-Pazos, A. B.
interest(s): E.P., A.A., Y.I., V.A., and A.Z. are associated with              Deep Artificial Neural Networks and Neuromorphic Chips for Big
the company, Insilico Medicine, Inc, engaged in drug discovery                 Data Analysis: Pharmaceutical and Bioinformatics Applications. Int. J.
and aging research.                                                            Mol. Sci. 2016, 17, 1313.


■
                                                                                (15) Zhang, L.; Tan, J.; Han, D.; Zhu, H. From Machine Learning to
                                                                               Deep Learning: Progress in Machine Intelligence for Rational Drug
    ACKNOWLEDGMENTS                                                            Discovery. Drug Discovery Today 2017, 22, 1680.
The authors would like to acknowledge Government of the                         (16) Gawehn, E.; Hiss, J. A.; Schneider, G. Deep Learning in Drug
Russian Federation (grant 074-U01), Ministry of Education                      Discovery. Mol. Inf. 2016, 35, 3−14.
and Science of the Russian Federation, government grant                         (17) Gupta, A.; Müller, A. T.; Huisman, B. J.; Fuchs, J. A.; Schneider,
20.9907.2017/VU (for valuable expert opinion, discussion and                   P.; Schneider, G. Generative Recurrent Networks for De Novo Drug
manuscript preparation), and Russian Science Foundation 17-                    Design. Mol. Inf. 2018, 37, 1700111.
74-30012, IBG RAS Ufa (for training sets preparation and                        (18) Yuan, W.; Jiang, D.; Nambiar, D. K.; Liew, L. P.; Hay, M. P.;
                                                                               Bloomstein, J.; Lu, P.; Turner, B.; Le, Q.-T.; Tibshirani, R.; Khatri, P.;
analysis). B.S.-L. and A.A.-G. thank Tata Steel and Dr. Anders
                                                                               Moloney, M. G.; Koong, A. Chemical Space Mimicry for Drug
Froseth for support.

■
                                                                               Discovery. J. Chem. Inf. Model. 2017, 57, 875−882.
                                                                                (19) Korotcov, A.; Tkachenko, V.; Russo, D. P.; Ekins, S.
    ABBREVIATIONS                                                              Comparison of Deep Learning With Multiple Machine Learning
AI, artiﬁcial intelligence; CD, ChemDiv data set; CNN,                         Methods and Metrics Using Diverse Drug Discovery Datasets. Mol.
convolutional neural network; DDD, drug design and develop-                    Pharmaceutics 2017, 14, 4462.
ment; DNC, diﬀerential neural computer; DNN, deep neural                        (20) Aliper, A.; Plis, S.; Artemov, A.; Ulloa, A.; Mamoshina, P.;
network; Drugs, ZINC data set; GAN, generative adversarial                     Zhavoronkov, A. Deep Learning Applications for Predicting
network; HTS, high-throughput screening; LSTM, long short-                     Pharmacological Properties of Drugs and Drug Repurposing Using
                                                                               Transcriptomic Data. Mol. Pharmaceutics 2016, 13, 2524−2530.
term memory; MCF, medicinal chemistry ﬁlter; MLE,                               (21) Bjerrum, E. J.; Threlfall, R. Molecular Generation With
maximum likelihood estimation; ML, machine learning;                           Recurrent Neural Networks (RNNs). arXiv.org 2017,
ORGANIC, Objective-Reinforced GAN for Inverse-design                           No. 1705.04612v2.
Chemistry; QED, Quantitative Estimate of Drug-likeliness;                       (22) Gómez-Bombarelli, R.; Duvenaud, D.; Hernández-Lobato, J. M.;
RANC, Reinforced Adversarial Neural Computer; RL,                              Aguilera-Iparraguirre, J.; Hirzel, T. D.; Adams, R. P.; Aspuru-Guzik, A.
reinforcement learning; RNN, recurrent neural network;                         Automatic Chemical Design Using a Data-Driven Continuous
RO5, Lipinski’s Rule of Five; SMILES, Simpliﬁed Molecular                      Representation of Molecules. arXiv.org 2016, No. 1610.02415.
Input Line Entry System                                                         (23) Guimaraes, G. L.; Sanchez-Lengeling, B.; Farias, P. L. C.;

■
                                                                               Aspuru-Guzik, A. Objective-Reinforced Generative Adversarial Net-
    REFERENCES                                                                 works (ORGAN) for Sequence Generation Models. arXiv.org 2017,
                                                                               No. 1705.10843.
 (1) Holenz, J.; Mannhold, R.; Kubinyi, H.; Folkers, G. Lead
                                                                                (24) Olivecrona, M.; Blaschke, T.; Engkvist, O.; Chen, H. Molecular
Generation, Vol. 68: Methods and Strategies; John Wiley & Sons, 2016;
                                                                               De-Novo Design Through Deep Reinforcement Learning. J. Cheminf.
Vol. 2.
                                                                               2017, DOI: 10.1186/s13321-017-0235-x.
 (2) Zhang, R.; Xie, X. Tools for GPCR Drug Discovery. Acta
                                                                                (25) Sanchez-Lengeling, B.; Outeiral, C.; L, G.; Aspuru-Guzik, A.
Pharmacol. Sin. 2012, 33, 372−384.
 (3) Fradera, X.; Babaoglu, K. Overview of Methods and Strategies for          Optimizing distributions over molecular space. An Objective-
Conducting Virtual Small Molecule Screening. Current Protocols in              Reinforced Generative Adversarial Network for Inverse-design
Chemical Biology 2017, 196−212.                                                Chemistry (ORGANIC). ChemRxiv.org 2017, 5309668.
 (4) Yu, H.-b.; Li, M.; Wang, W.-p.; Wang, X.-l. High Throughput                (26) Goodfellow, I.; Pouget-Abadie, J.; Mirza, M.; Xu, B.; Warde-
Screening Technologies for Ion Channels. Acta Pharmacol. Sin. 2016,            Farley, D.; Ozair, S.; Courville, A.; Bengio, Y. Generative Adversarial
37, 34−43.                                                                     Nets. Adv. Neural Inf. Proc. Syst. 2014, 2672−2680.
 (5) Mannhold, R.; Kubinyi, H.; Folkers, G. Drug Metabolism                     (27) Arjovsky, M.; Bottou, L. Towards Principled Methods for
Prediction; John Wiley & Sons, 2014; Vol. 63.                                  Training Generative Adversarial Networks. arXiv.org 2017,
 (6) Balakin, K. V. Pharmaceutical Data Mining: Approaches and                 No. 1701.04862.
Applications for Drug Discovery; John Wiley & Sons, 2009; Vol. 6.               (28) Arjovsky, M.; Chintala, S.; Bottou, L. Wasserstein gan. arXiv.org
 (7) Balakin, K.; Ivanenkov, Y.; Savchuk, N. Compound Library                  2017, No. 1701.07875.
Design for Target Families. Methods Mol. Biol. 2009, 575, 21−46.                (29) Hochreiter, S.; Schmidhuber, J. Long Short-Term Memory.
 (8) DiMasi, J. A.; Grabowski, H. G.; Hansen, R. W. Innovation in the          Neural computation 1997, 9, 1735−1780.
Pharmaceutical Industry: New Estimates of R&D Costs. Journal of                 (30) Graves, A.; Wayne, G.; Reynolds, M.; Harley, T.; Danihelka, I.;
health economics 2016, 47, 20−33.                                              Grabska-Barwińska, A.; Colmenarejo, S. G.; Grefenstette, E.; Ramalho,
 (9) Ivanenkov, Y. A.; Aladinskiy, V. A.; Bushkov, N. A.; Ayginin, A.          T.; Agapiou, J.; Puigdomémech Badia, A.; Moritz Hermann, K.; Zwols,
A.; Majouga, A. G.; Ivachtchenko, A. V. Small-Molecule Inhibitors of           Y.; Ostrovski, G.; Cain, A.; King, H.; Summerfield, C.; Blunsom, P.;
Hepatitis C Virus (HCV) Non-Structural Protein 5A (NS5A): A                    Kavukcuoglu, K.; Hassabis, D. Hybrid Computing Using a Neural

                                                                        1203                                                        DOI: 10.1021/acs.jcim.7b00690
                                                                                                                         J. Chem. Inf. Model. 2018, 58, 1194−1204
Journal of Chemical Information and Modeling                                                                    Article

Network With Dynamic External Memory. Nature 2016, 538, 471−
476.
  (31) Popova, M.; Isayev, O.; Tropsha, A. Deep Reinforcement
Learning for De-Novo Drug Design. arXiv.org 2017, No. 1711.10907.
  (32) Graves, A.; Wayne, G.; Danihelka, I. Neural Turing Machines.
arXiv.org 2014, No. 1410.5401.
  (33) Weston, J.; Bordes, A.; Chopra, S.; Rush, A. M.; van
Merriënboer, B.; Joulin, A.; Mikolov, T. Towards Ai-Complete
Question Answering: A Set of Prerequisite Toy Tasks. arXiv.org
2015, No. 1502.05698.
  (34) Yu, L.; Zhang, W.; Wang, J.; Yu, Y. SeqGAN: Sequence
Generative Adversarial Nets With Policy Gradient. Proceedings of the
Thirty-First AAAI Conference on Artiﬁcial Intelligence (AAAI-17); 2017;
pp 2852−2858.
  (35) Sutton, R. S.; McAllester, D. A.; Singh, S. P.; Mansour, Y. Policy
Gradient Methods for Reinforcement Learning With Function
Approximation. Adv. Neural Inf. Process. Syst. 2000, 1057−1063.
  (36) Zhang, X.; LeCun, Y. Text Understanding From Scratch.
arXiv.org 2015, No. 1502.01710.
  (37) Irwin, J. J.; Sterling, T.; Mysinger, M. M.; Bolstad, E. S.;
Coleman, R. G. ZINC: A Free Tool to Discover Chemistry for
Biology. J. Chem. Inf. Model. 2012, 52, 1757−1768.
  (38) Trepalin, S. V.; Gerasimenko, V. A.; Kozyukov, A. V.; Savchuk,
N. P.; Ivaschenko, A. A. New diversity calculations algorithms used for
compound selection. Journal of chemical information and computer
sciences 2002, 42, 249−258.
  (39) Mulliner, D.; Wondrousch, D.; Schüürmann, G. Predicting
Michael-Acceptor Reactivity and Toxicity Through Quantum
Chemical Transition-State Calculations. Org. Biomol. Chem. 2011, 9,
8400−8412.
  (40) Kalgutkar, A. S.; Gardner, I.; Obach, R. S.; Shaffer, C. L.;
Callegari, E.; Henne, K. R.; Mutlib, A. E.; Dalvie, D. K.; Lee, J. S.;
Nakai, Y.; O’Donnell, J.; Boer, J.; Harriman, S. A Comprehensive
Listing of Bioactivation Pathways of Organic Functional Groups. Curr.
Drug Metab. 2005, 6, 161−225.
  (41) Rogers, D.; Hahn, M. Extended-Connectivity Fingerprints. J.
Chem. Inf. Model. 2010, 50, 742−754.
  (42) Zhang, B.; Vogt, M.; Maggiora, G. M.; Bajorath, J. Design of
Chemical Space Networks Using a Tanimoto Similarity Variant Based
Upon Maximum Common Substructures. J. Comput.-Aided Mol. Des.
2015, 29, 937−950.
  (43) Abadi, M.; Barham, P.; Chen, J.; Chen, Z.; Davis, A.; Dean, J.;
Devin, M.; Ghemawat, S.; Irving, G.; Isard, M.; Kudlur, M.; Levenberg,
j.; Monga, R.; Moore, S.; G Murray, D.; Steiner, B.; Tucker, P.;
Vasudevan, V.; Warden, P.; Wicke, M.; Yu, Y.; Zheng, X. TensorFlow:
A System for Large-Scale Machine Learning. arxiv.org 2016,
No. 1605.08695.
  (44) Landrum, G. RDKit: Open-Source Cheminformatics. http://www.
rdkit.org (accessed 2012).
  (45) Muegge, I. Selection Criteria for Drug-Like Compounds. Med.
Res. Rev. 2003, 23, 302−321.
  (46) Bickerton, G. R.; Paolini, G. V.; Besnard, J.; Muresan, S.;
Hopkins, A. L. Quantifying the chemical beauty of drugs. Nat. Chem.
2012, 4, 90.




                                                                            1204              DOI: 10.1021/acs.jcim.7b00690
                                                                                   J. Chem. Inf. Model. 2018, 58, 1194−1204
