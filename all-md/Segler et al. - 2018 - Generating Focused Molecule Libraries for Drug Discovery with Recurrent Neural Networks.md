                                                                                                                                                                  This is an open access article published under an ACS AuthorChoice License, which permits
                                                                                                                                                                  copying and redistribution of the article or any adaptations for non-commercial purposes.




                                                                                                                                                                                                                                                      Research Article

                                                                                                                                                                   Cite This: ACS Cent. Sci. 2018, 4, 120−131




                                                                                                          Generating Focused Molecule Libraries for Drug Discovery with
                                                                                                          Recurrent Neural Networks
                                                                                                          Marwin H. S. Segler,*,† Thierry Kogej,‡ Christian Tyrchan,§ and Mark P. Waller*,∥
                                                                                                          †
                                                                                                           Institute of Organic Chemistry & Center for Multiscale Theory and Computation, Westfälische Wilhelms-Universität Münster,
                                                                                                           48149 Münster, Germany
                                                                                                          ‡
                                                                                                           Hit Discovery, Discovery Sciences, AstraZeneca R&D, Gothenburg, Sweden
                                                                                                          §
                                                                                                           Department of Medicinal Chemistry, IMED RIA, AstraZeneca R&D, Gothenburg, Sweden
                                                                                                          ∥
                                                                                                            Department of Physics & International Centre for Quantum and Molecular Structures, Shanghai University, Shanghai, China




               Downloaded via 45.128.121.112 on March 16, 2026 at 03:00:35 (UTC).
                                                                                                              *
                                                                                                              S Supporting Information



                                                                                                              ABSTRACT: In de novo drug design, computational strategies are used to generate
                                                                                                              novel molecules with good aﬃnity to the desired biological target. In this work, we
                                                                                                              show that recurrent neural networks can be trained as generative models for
                                                                                                              molecular structures, similar to statistical language models in natural language
                                                                                                              processing. We demonstrate that the properties of the generated molecules correlate
                                                                                                              very well with the properties of the molecules used to train the model. In order to
                                                                                                              enrich libraries with molecules active toward a given biological target, we propose to
                                                                                                              ﬁne-tune the model with small sets of molecules, which are known to be active
                                                                                                              against that target. Against Staphylococcus aureus, the model reproduced 14% of 6051 hold-out test molecules that medicinal
                                                                                                              chemists designed, whereas against Plasmodium falciparum (Malaria), it reproduced 28% of 1240 test molecules. When coupled
                                                                                                              with a scoring function, our model can perform the complete de novo drug design cycle to generate large sets of novel molecules
                                                                                                              for drug discovery.


                                                                                                          ■

See https://pubs.acs.org/sharingguidelines for options on how to legitimately share published articles.
                                                                                                               INTRODUCTION                                                                   (ii) score and ﬁlter them, and
                                                                                                          Chemistry is the language of nature. Chemists speak it ﬂuently                     (iii) search for better molecules, building on the knowledge
                                                                                                          and have made their discipline one of the true contributors to                           gained in the previous steps.
                                                                                                          human well-being, which has “change[d] the way you live and                         Task i, the generation of novel molecules, is usually solved
                                                                                                          die”.1 This is particularly true for medicinal chemistry.                        with one of two diﬀerent protocols.7 One strategy is to build
                                                                                                          However, creating novel drugs is an extraordinarily hard and                     molecules from predeﬁned groups of atoms or fragments.
                                                                                                          complex problem.2 One of the many challenges in drug design                      Unfortunately, these approaches often lead to molecules that
                                                                                                          is the sheer size of the search space for novel molecules. It has                are very hard to synthesize.8 Therefore, another established
                                                                                                          been estimated that 1060 drug-like molecules could possibly be                   approach is to conduct virtual chemical reactions based on
                                                                                                          synthetically accessible.3 Chemists have to select and examine                   expert coded rules, with the hope that these reactions could
                                                                                                          molecules from this large space to ﬁnd molecules that are active                 then also be applied in practice to make the molecules in the
                                                                                                          toward a biological target. Active means for example that a                      laboratory.9 These systems give reasonable drug-like molecules
                                                                                                          molecule binds to a biomolecule, which causes an eﬀect in the                    and are considered as “the solution” to the structure generation
                                                                                                          living organism, or inhibits replication of bacteria. Modern                     problem.2 We generally share this view. However, we have
                                                                                                          high-throughput screening techniques allow testing of mole-                      recently shown that the predicted reactions from these rule-
                                                                                                          cules on the order of 106 in the lab.4 However, larger                           based expert systems can sometimes fail.10−12 Also, focusing on
                                                                                                          experiments will get prohibitively expensive. Given this practical               a small set of robust reactions can unnecessarily restrict the
                                                                                                          limitation of in vitro experiments, it is desirable to have                      possibly accessible chemical space.
                                                                                                          computational tools to narrow down the enormous search                              Task ii, scoring molecules and ﬁltering out undesired
                                                                                                          space. Virtual screening is a commonly used strategy to search                   structures, can be solved with substructure ﬁlters for
                                                                                                          for promising molecules among millions of existing or billions                   undesirable reactive groups in conjunction with established
                                                                                                          of virtual molecules.5 Searching can be carried out using                        approaches such as docking13 or machine learning (ML)
                                                                                                          similarity-based metrics, which provides a quantiﬁable numer-                    approaches.7,14,15 The ML approaches are split into two
                                                                                                          ical indicator of closeness between molecules. In contrast, in de                branches: Target prediction classiﬁes molecules into active
                                                                                                          novo drug design, one aims to directly create novel molecules                    and inactive, and quantitative structure−activity relationships
                                                                                                          that are active toward the desired biological target.6,7 Here, like
                                                                                                          in any molecular design task, the computer has to
                                                                                                                                                                                           Received: October 24, 2017
                                                                                                              (i) create molecules,                                                        Published: December 28, 2017

                                                                                                                                        © 2017 American Chemical Society             120                                                       DOI: 10.1021/acscentsci.7b00512
                                                                                                                                                                                                                                               ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                           Research Article




Figure 1. Examples of molecules and their SMILES representation. To correctly create smiles, the model has to learn long-term dependencies, for
example, to close rings (indicated by numbers) and brackets.

(QSAR) seek to quantitatively predict a real-valued measure for            generative model for molecules trained on drug molecules
the eﬀectiveness of a substance (as a regression problem). As              would “know” how valid and reasonable drug-like molecules
molecular descriptors, signature ﬁngerprints, extended-con-                look and could be used to generate more drug-like molecules.
nectivity (ECFP), and atom pair (APFP) ﬁngerprints and their               However, for molecules, these models have been studied rarely,
fuzzy variants are the de facto standard today.16−18 Convolu-              and rigorously only with traditional models such as Gaussian
tional networks on graphs are a more recent addition to the                mixture models (GMM).41,45,46 Recently, recurrent neural
ﬁeld of molecular descriptors.19−22 Jastrzebski et al. proposed to         networks (RNNs) have emerged as powerful generative models
use convolutional neural networks to learn descriptors directly            in very diﬀerent domains, such as natural language processing,47
from SMILES strings.23 Random forests, support vector                      speech,48 images,49 video,50 formal languages,51 computer code
machines, and neural networks are currently the most widely                generation,52 and music scores.53 In this work, we highlight the
used machine learning models for target prediction.24−35                   analogy of language and chemistry, and show that RNNs can
   This leads to task iii, the search for molecules with the right         also generate reasonable molecules. Furthermore, we demon-
binding aﬃnity combined with optimal molecular properties. In              strate that RNNs can also transfer their learned knowledge
earlier work, this was performed (among others) with classical             from large molecule sets to directly produce novel molecules
global optimization techniques, for example genetic algorithms             that are biologically active by retraining the models on small
or ant-colony optimization.7,36 Furthermore, de novo design is             sets of already known actives. We test our models by
related to inverse QSAR.37−40 While in de novo design a regular            reproducing hold-out test sets of known biologically active
QSAR mapping X → y from molecular descriptor space X to                    molecules.
properties y is used as the scoring function for the global
optimizer, in inverse QSAR one aims to ﬁnd an explicit inverse
mapping y → X, and then maps back from optimal points in
                                                                           ■    METHODS
                                                                              Representing Molecules. To connect chemistry with
descriptor space X to valid molecules. However, this is not well-          language, it is important to understand how molecules are
deﬁned, because molecules are inherently discrete (the space is            represented. Usually, they are modeled by molecular graphs,
not continuously populated), and the mapping from a target                 also called Lewis structures in chemistry. In molecular graphs,
property value y to possible structures X is one-to-many, as               atoms are labeled nodes. The edges are the bonds between
usually several diﬀerent structures with very similar properties           atoms, which are labeled with the bond order (e.g., single,
can be found. Several protocols have been developed to address             double, or triple). One could therefore envision having a model
this, for example enumerating all structures within the                    that reads and outputs graphs. Several common chemistry
constraints of hyper-rectangles in the descriptor space.37−42              formats store molecules in such a manner. However, in models
Gómez-Bombarelli et al. proposed to learn continuous                      for natural language processing, the input and output of the
representations of molecules with variational autoencoders,                model are usually sequences of single letters, strings or words.
based on the model by Bowman et al.,43 and to perform                      We therefore employ the SMILES format, which encodes
Bayesian optimization in this vector space to optimize                     molecular graphs compactly as human-readable strings.
molecular properties.44 While promising, this approach was                 SMILES is a formal grammar which describes molecules with
not applied to create active drug molecules and often produced             an alphabet of characters, for example c and C for aromatic and
syntactically invalid molecules and highly strained or reactive            aliphatic carbon atoms, O for oxygen, and −, =, and # for single,
structures, for example cyclobutadienes.44                                 double, and triple bonds (see Figure 1).54 To indicate rings, a
   In this work, we suggest a complementary, completely data-              number is introduced at the two atoms where the ring is closed.
driven de novo drug design approach. It relies only on a                   For example, benzene in aromatic SMILES notation would be
generative model for molecular structures, based on a recurrent            c1ccccc1. Side chains are denoted by round brackets. To
neural network, that is trained on large sets of molecules.                generate valid SMILES, the generative model would have to
Generative models learn a probability distribution over the                learn the SMILES grammar, which includes keeping track of
training examples; sampling from this distribution generates               rings and brackets to eventually close them. In morphine, a
new examples similar to the training data. Intuitively, a                  complex natural product, the number of steps between the ﬁrst
                                                                     121                                               DOI: 10.1021/acscentsci.7b00512
                                                                                                                       ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                                Research Article




Figure 2. (a) Recursively deﬁned RNN. (b) The same RNN, unrolled. The parameters θ (the weight matrices of the neural network) are shared over
all time steps.




Figure 3. Symbol generation and sampling process. We start with a random seed symbol s1, here c, which gets converted into a one-hot vector x1 and
input into the model. The model then updates its internal state h0 to h1 and outputs y1, which is the probability distribution over the next symbols.
Here, sampling yields s2 = 1. Converting s2 to x2 and feeding it to the model leads to updated hidden state h2 and output y2, from which we can
sample again. This iterative symbol-by-symbol procedure can be continued as long as desired. In this example, we stop it after observing an EOL
(\n) symbol, and obtain the SMILES for benzene. The hidden state hi allows the model to keep track of opened brackets and rings, to ensure that
they will be closed again later.

1 and the second 1, indicating a ring, is 32. Having established a             feedforward neural networks, RNNs maintain state, which is
link between molecules and (formal) language, we can now                       needed to keep track of the symbols seen earlier in the
discuss language models.                                                       sequence. In abstract terms, an RNN takes a sequence of input
   Language Models and Recurrent Neural Networks.                              vectors x1:n = (x1, ..., xn) and an initial state vector h0, and
Given a sequence of words (w1, ..., wi), language models predict               returns a sequence of state vectors h1:n = (h1, ..., hn) and a
the distribution of the (i+1)th word wi+1.55 For example, if a                 sequence of output vectors y1:n = (y1, ..., yn). The RNN consists
language model received the sequence “Chemistry is”, it would                  of a recursively deﬁned function R, which takes a state vector hi
assign diﬀerent probabilities to possible next words: “fascinat-               and input vector xi+1 and returns a new state vector hi+1.
ing”, “important”, or “challenging” would receive high                         Another function O maps a state vector hi to an output vector
probabilities, while “runs” or “potato” would receive very low                 yi.55
probabilities. Language models can both capture the
grammatical correctness (“runs” in this sentence is wrong)                        RNN(h 0, x1: n) = h1: n, y1: n                                      (2)
and the meaning (“potato” does not make sense). Language
models are implemented, for example, in message autocorrec-                       hi = R(hi − 1, x i)                                                 (3)
tion in many modern smartphones. Interestingly, language
models do not have to use words. They can also be based on                        yi = O(hi)                                                          (4)
characters or letters.55 In that case, when receiving the sequence
                                                                                  The state vector hi stores a representation of the information
of characters chemistr, it would assign a high probability to y,
                                                                               about all symbols seen in the sequence so far. As an alternative
but a low probability to q. To model molecules instead of
                                                                               to the recursive deﬁnition, the recurrent network can also be
language, we simply swap words or letters with atoms, or, more
                                                                               unrolled for ﬁnite sequences (see Figure 2). An unrolled RNN
practically, characters in the SMILES alphabet, which form a
                                                                               can be seen as a very deep neural network, in which the
(formal) language. For example, if the model receives the
                                                                               parameters θ are shared among the layers, and the hidden state
sequence c1ccccc, there is a high probability that the next
                                                                               ht is passed as an additional input to the next layer. Training the
symbol would be a “1”, which closes the ring, and yields
                                                                               unrolled RNN to ﬁt the parameters θ can then simply be done
benzene.
                                                                               by using backpropagation to compute the gradients with
   More formally, to a sequence S of symbols si at steps ti ∈ T,
                                                                               respect to the loss function, which is categorical cross-entropy
the language model assigns a probability of
                                                                               in this work.55
                      T                                                           As the speciﬁc RNN function, in this work, we use the long
   Pθ(S) = Pθ(s1) ·∏ Pθ(st |st − 1 , ..., s1)                                  short-term memory (LSTM), which was introduced by
                     t=2                                           (1)         Hochreiter and Schmidhuber.56 It has been used successfully
                                                                               in many natural language processing tasks,47 for example in
where the parameters θ are learned from the training set.55 In                 Google’s neural machine translation system.57 For excellent in-
this work, we use a recurrent neural network (RNN) to                          depth discussions of the LSTM, we refer to the articles by
estimate the probabilities of eq 1. In contrast to regular                     Goldberg,55 Graves,58 Olah,59 and Greﬀ et al.60
                                                                         122                                                DOI: 10.1021/acscentsci.7b00512
                                                                                                                            ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                            Research Article

   To encode the SMILES symbols as input vectors xt, we                       (TPMs) were trained for all the tested targets (5-HT2A,
employ the “one-hot” representation.58 This means that if there               Plasmodium falciparum and Staphylococcus aureus). We
are K symbols, and k is the symbol to be input at step t, then we             evaluated random forest, logistic regression, (deep) neural
can construct an input vector xt with length K, whose entries                 networks, and gradient boosting trees (GBT) as models with
are all zero except the kth entry, which is one. If we assume a               ECFP4 (extended connectivity ﬁngerprint with a diameter of 4)
very restricted set of symbols {c, 1, \n}, input c would                      as the molecular descriptor.16,17 We found that GBTs slightly
correspond to xt = (1, 0, 0), 1 to xt = (0, 1, 0), and \n to xt = (0,         outperformed all other models and used these as our virtual
0, 1).                                                                        assay in all studies (AUC[5-HT2A] = 0.877, AUC[Staph. aur.] =
   The probability distribution Pθ(st+1|st, ..., s1) of the next              0.916). ECFP4 ﬁngerprints were generated with CDK version
symbol given the already seen sequence is thus a multinomial                  1.5.13.64,65 scikit-learn,66 XGBoost,67 and Keras61 were used as
distribution, which is estimated using the output vector yt of the            the machine learning libraries. For 5-HT2A and Plasmodium,
recurrent neural network at time step t by                                    molecules are considered as active for the TPM if their IC50
                                                                              reported in ChEMBL is <100 nM, which translates to a pIC50 >
                                       exp(ytk )                              7, whereas for Staphylococcus, we used pMIC > 3.
   Pθ(st + 1 = k|st , ..., s1) =     K                                           Data. The chemical language model was trained on a
                                   ∑k ′= 1 exp(ytk ′)            (5)          SMILES ﬁle containing 1.4 million molecules from the
where yt corresponds to the kth element of vector yt.58
          k                                                                   ChEMBL database, which contains molecules and measured
Sampling from this distribution would then allow generating                   biological activity data. The SMILES strings of the molecules
novel molecules: After sampling a SMILES symbol st+1 for the                  were canonicalized (which means ﬁnding a unique representa-
next time step t + 1, we can construct a new input vector xt+1,               tion that is the same for isomorphic molecular graphs)68,69
which is fed into the model, and via yt+1 and eq 5 yields Pθ(st+2|            before training with the CDK chemoinformatics library,
st+1, ..., s1). Sampling from the latter generates st+2, which serves         yielding a SMILES ﬁle that contained one molecule per
again also as the model’s input for the next step (see Figure 3).             line.64,65 It has to be noted that ChEMBL contains many
This symbol-by-symbol sampling procedure is repeated until                    peptides, natural products with complex scaﬀolds, Michael
the desired number of characters have been generated.58                       acceptors, benzoquinones, hydroxylamines, hydrazines, etc.,
   To indicate that a molecule is “completed”, each molecule in               which is reﬂected in the generated structures (see below). This
our training data ﬁnishes with an “end of line” (EOL) symbol,                 corresponds to 72 million individual characters, with a
in our case the single character \n (which means that the                     vocabulary size of 51 unique characters. 51 characters is only
training data is just a simple SMILES ﬁle). Thus, when the                    a subset of all SMILES symbols, since the molecules in
system outputs an EOL, a generated molecule is ﬁnished.                       ChEMBL do not contain many of the heavy elements. As we
However, we simply continue sampling, thus generating a                       have to set the number of symbols as a hyperparameter during
regular SMILES ﬁle that contains one molecule per line.                       model construction, and the model can only learn the
   In this work, we used a network with three stacked LSTM                    distribution over the symbols present in the training data,
layers, using the Keras library.61 The model was trained with                 this implies that only molecules with these 51 SMILES symbols
back-propagation through time,58 using the ADAM optimizer at                  seen during training can be generated during sampling.
standard settings.62 To mitigate the problem of exploding                        The 5-HT2A, the Plasmodium falciparum, and the Staph-
gradients during training, a gradient norm clipping of 5 is                   ylococcus aureus data sets were also obtained from ChEMBL. As
applied.58                                                                    these molecules were intended to be used in the rediscovery
    Transfer Learning. For many machine learning tasks, only                  studies, they were removed from the training data before ﬁtting
small data sets are available, which might lead to overﬁtting                 the chemical language model.
with powerful models such as neural networks. In this situation,                 Model Evaluation. To evaluate the models for a test set T,
transfer learning can help.63 Here, a model is ﬁrst trained on a              and a set of molecules GN generated from the model by
large data set for a diﬀerent task. Then, the model is retrained              sampling, we report the ratio of reproduced molecules |GN ∩ T | ,
                                                                                                                                         |T |
on the smaller data set, which is also called f ine-tuning. The aim           and enrichment over random (EOR), which is deﬁned as
of transfer learning is to learn general features on the bigger
                                                                                            n
data set, which also might be useful for the second task in the                           |GN |
smaller data regime. To generate focused molecule libraries, we                   EOR =    m
ﬁrst train on a large, general set of molecules, then perform                             |R M |                                                  (6)
ﬁne-tuning on a smaller set of speciﬁc molecules, and after that
start the sampling procedure.                                                 where n = |GN ∩ T| is the number of reproduced molecules
    Target Prediction. To verify whether the generated                        from T by sampling a set GN of |GN| = N molecules from the
molecules are active on the desired targets, standard target                  ﬁne-tuned generative model, and m = |RM ∩ T| is the number of
prediction was employed. Machine learning based target                        reproduced molecules from T by sampling a set RM of |RM| = M
prediction aims to learn a classiﬁer c: M → {1, 0} to decide                  molecules from the generic, unbiased generative model trained
whether a molecule m ∈ molecular descriptor space M is active                 only on the large data set. Intuitively, EOR indicates how much
or not against a target.14,15 The molecules are split into actives            better the ﬁne-tuned models work when compared to the
                                                                              general model.

                                                                              ■
and inactives using a threshold on a measure for the substance
eﬀectiveness. pIC50 = −log10(IC50) is one of the most widely
used metrics for this purpose. IC50 is the half maximal inhibitory                 RESULTS AND DISCUSSION
concentration, that is, the concentration of drug that is required            In this work, we address two points: First, we want to generate
to inhibit 50% of a biological target’s function in vitro.                    large sets of diverse molecules for virtual screening campaigns.
   To predict whether the generated molecules are active                      Second, we want to generate smaller, focused libraries enriched
toward the biological target of interest, target prediction models            with possibly active molecules for a speciﬁc target. For the ﬁrst
                                                                        123                                             DOI: 10.1021/acscentsci.7b00512
                                                                                                                        ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                        Research Article

task, we can train a model on a large, general set of molecules           (if ﬂagged as “core” or “backup”) or should be restricted for
to learn the SMILES grammar. Sampling from this model                     particular use (ﬂagged as “undesirable” since it contains one or
would generate sets of diverse, but unfocused molecules. To               several unwanted substructures, e.g., undesired reactive func-
address the second task, and to obtain novel active drug                  tional groups). The ﬁlters were applied to the generated set of
molecules for a target of interest, we perform transfer learning:         848 k molecules, and they ﬂagged most of them, 640 k (75%),
We select a small set of known actives for that target and we             as either core or backup. Since the same ratio (75%) of core
reﬁt our pretrained chemical language model with this small               and backup compounds has been observed for the ChEMBL
data set. After each epoch, we sample from the model to                   collection, we therefore conclude that the algorithm generates
generate novel actives. Furthermore, we investigate if the model          preponderantly valid screening molecules and faithfully
actually beneﬁts from transfer learning, by comparing it to a             reproduces the distribution of the training data.
model trained from scratch on the small sets without                         To determine whether the properties of the generated
pretraining.                                                              molecules match the properties of the training data from
   Training the Recurrent Network. We employed a                          ChEMBL, we followed the procedure of Kolb:72 We computed
recurrent neural network with three stacked LSTM layers,                  several molecular properties, namely, molecular weight,
each with 1024 dimensions, and each one followed by a                     BertzCT, the number of H-donors, H-acceptors, and rotatable
dropout70 layer, with a dropout ratio of 0.2, to regularize the           bonds, logP, and total polar surface area for randomly selected
neural network. The model was trained until convergence,                  subsets from both sets with the RDKit73 library version
using a batch size of 128. The RNN was unrolled for 64 steps.             2016.03.1. Then, we performed dimensionality reduction to 2D
It had 21.3 × 106 parameters.                                             with t-SNE (t-distributed stochastic neighbor embedding, a
   During training, we sampled a few molecules from the model             technique analogous to PCA), which is shown in Figure 5.74
every 1000 minibatches to inspect progress. Within a few 1000             Both sets overlap almost completely, which indicates that the
steps, the model starts to output valid molecules (see Table 1).          generated molecules very well recreate the properties of the
                                                                          training molecules.
Table 1. Molecules Sampled during Training                                   Furthermore, we analyzed the Bemis−Murcko scaﬀolds of
                                                                          the training molecules and the sampled molecules.75 Bemis−
                                                                          Murcko scaﬀolds contain the ring systems of a molecule and
                                                                          the moieties that link these ring systems, while removing any
                                                                          side chains. They represent the scaﬀold, or “core” of a molecule,
                                                                          which series of drug molecules often have in common. The
                                                                          number of common scaﬀolds in both sets divided by the union
                                                                          of all scaﬀolds in both sets (Jaccard index) is 0.12, which
   Generating Novel Molecules. To generate novel                          indicates that the language model does not just modify side
molecules, 50,000,000 SMILES symbols were sampled from                    chain substituents but also introduces modiﬁcations at the
the model symbol-by-symbol. This corresponded to 976,327                  molecular core.
lines, from which 97.7% were valid molecules after parsing with              Generating Active Drug Molecules and Focused
the CDK toolkit. Removing all molecules already seen during               Libraries. Targeting the 5-HT2A Receptor. To generate
training yielded 864,880 structures. After ﬁltering out                   novel ligands for the 5-HT2A receptor, we ﬁrst selected all
duplicates, we obtained 847,955 novel molecules. A few                    molecules with pIC50 > 7 which were tested on 5-HT2A from
generated molecules were randomly selected and depicted in                ChEMBL (732 molecules), and then ﬁne-tuned our pretrained
Figure 4. The Supporting Information contains more                        chemical language model on this set. After each epoch, we
structures. The created structures are not just formally valid            sampled 100,000 chars, canonicalized the molecules, and
but also mostly chemically reasonable.                                    removed any sampled molecules that were already contained
   In order to check if the de novo compounds could be                    in the training set. Following this, we evaluated the generated
considered as valid starting points for a drug discovery program,         molecules of each round of retraining with our 5-HT2A target
we applied the internal AstraZeneca ﬁlters.71 At AstraZeneca,             prediction model (TPM). In Figure 6, the ratio of molecules
this ﬂagging system is used to determine if a compound is                 predicted to be active by the TPM after each round of ﬁne-
suitable to be part of the high-throughput screening collection           tuning is shown. Before ﬁne-tuning (corresponding to epoch




Figure 4. A few randomly selected, generated molecules. Ad = Adamantyl.

                                                                    124                                             DOI: 10.1021/acscentsci.7b00512
                                                                                                                    ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                       Research Article




Figure 5. t-SNE projection of 7 physicochemical descriptors of random molecules from ChEMBL (blue) and molecules generated with the neural
network trained on ChEMBL (green), to two unitless dimensions. The distributions of both sets overlap signiﬁcantly.




Figure 6. Epochs of ﬁne-tuning vs ratio of actives.

0), the model generates almost exclusively inactive molecules.           the nearest neighbor Tanimoto index generated by comparing
Already after 4 epochs of ﬁne-tuning the model produced a set            all the novel molecules and the training molecules before and
in which 50% of the molecules are predicted to be active.                after n epochs of ﬁne-tuning. For each bin, the white bars
   Diversity Analysis. In order to assess the novelty of the de          indicate the molecules generated from the unbiased, general
novo molecules generated with the ﬁne-tuned model, a nearest             model, while the darker bars indicate the molecules after several
neighbor similarity/diversity analysis has been conducted using          epochs of ﬁne-tuning. Within the bins corresponding to lower
a commonly used 2D ﬁngerprint (ECFP4) based similarity                   similarity, the number of molecules decreases, while the bins of
method (Tanimoto index).72 Figure 7 shows the distribution of            higher similarity get populated with increasing numbers of
                                                                   125                                             DOI: 10.1021/acscentsci.7b00512
                                                                                                                   ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                                Research Article




Figure 7. Nearest-neighbor Tanimoto similarity distribution of the generated molecules for 5-HT2A after n epochs of ﬁne-tuning against the known
actives. The generated molecules are distributed over the whole similarity range. Generated molecules with a medium similarity can be interesting for
scaﬀold-hopping.5

molecules. The plot thus shows that the model starts to output                from the unspeciﬁc, untuned model, an enrichment over
more and more similar molecules to the target-speciﬁc training                random (EOR) of 66.9 is obtained. With a smaller training set
set. Notably, after a few rounds of training not only are highly              of 100 molecules, the model can still reproduce 7% of the test
similar molecules produced but also molecules covering the                    set, with an EOR of 19.0. To test the reliance on pIC50 we
whole range of similarity, indicating that our method could                   chose to use another cutoﬀ of pIC50 > 9, and took 100
deliver not only close analogues but also new chemotypes or                   molecules in the training set and 1022 in the test set. 11% of
scaﬀold ideas to a drug discovery project.5 To have the best of               the test set could be recreated, with an EOR of 35.7. To visually
both worlds, that is, diverse and focused molecules, we                       explore how the model populates chemical space, Figure 8
therefore suggest to sample after each epoch of retraining                    shows a t-SNE plot of the ECFP4 ﬁngerprints of the test
and not just after the ﬁnal epoch.                                            molecules and 2000 generated molecules that were predicted to
   Targeting Plasmodium falciparum (Malaria). Plasmodium                      be active by the target prediction model for Plasmodium
falciparum is a parasite that causes the most dangerous form of               falciparum. It indicates that the model has generated many
malaria.76 To probe our model on this important target, we                    similar molecules around the test examples.
used a more challenging validation strategy. We wanted to                        Targeting Staphylococcus aureus (Golden Staph). To
investigate whether the model could also propose the same                     evaluate a diﬀerent target, we furthermore conducted a series of
molecules that medicinal chemists chose to evaluate in                        experiments to reproduce known active molecules against
published studies. To test this, ﬁrst, the known actives against              Staphylococcus aureus. Here, we used actives with a pMIC > 3.
Plasmodium falciparum with a pIC50 > 8 were selected from                     MIC is the mean inhibitory concentration, the lowest
ChEMBL (Table 2). Then, this set was split randomly into a                    concentration of a compound that prevents visible growth of
                                                                              a microorganism. As above, the actives were split into a training
Table 2. Reproducing Known Actives in the Plasmodium                          and a test set. However, here, the availability of the data allows
Test Set                                                                      larger test sets to be used. After ﬁne-tuning on the training set
    no.   pIC50   training   test    gen mols     reprod (%)    EORa          of 1000 molecules (Table 3, entry 1), our model could retrieve
    1      >8      1239      1240     128,256         28         66.9
                                                                              14% of the 6051 test molecules. When scaling down to a
    2      >8       100      1240      93,721          7         19.0
                                                                              smaller training set of 50 molecules (the model gets trained on
    3      >9       100      1022      91,034         11         35.7         less than 1% of the data!), it can still reproduce 2.5% of the test
a                                                                             set, and performs 21.6 times better than the unbiased model
    EOR: Enrichment over random.
                                                                              (Table 3, entry 2). Using a lower learning rate (0.0001, entry 3)
                                                                              for ﬁne-tuning, which is often done in transfer learning, does
training (1239 molecules) and a test set (1240 molecules). The                not work as well as the standard learning rate (0.001, entry 2).
chemical language model was then ﬁne-tuned on the training                    We additionally examined whether the model beneﬁts from
set. 7500 molecules were sampled after each of the 20 epochs of               transfer learning. When trained from scratch, the model
reﬁtting.                                                                     performs much worse than the pretrained and subsequently
   This yielded 128,256 unique molecules. Interestingly, we                   ﬁne-tuned model (see Figure 9 and Table 3, entry 4).
found that our model was able to “redesign” 28% of the unseen                 Pretraining on the large data set is thus crucial to achieve
molecules of the test set. In comparison to molecules sampled                 good performance against Staphylococcus aureus.
                                                                        126                                                 DOI: 10.1021/acscentsci.7b00512
                                                                                                                            ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                         Research Article




Figure 8. t-SNE plot of the pIC50 > 9 test set (blue) and the de novo molecules predicted to be active (green). The language model populates
chemical space around the test molecules.

Table 3. Reproducing Known Actives in the Staphylococcus                  model, and the new actives appended to the actives from the
Test Set                                                                  previous round, closing the loop.
                                                                             Already after 8 iterations, the model reproduced 416 of the
 entry   pMIC    training   test   gen mols    reprod (%)   EORa
                                                                          7001 test molecules from the previous task, which is 6% (Table
    1     >3      1000      6051    51,052        14        155.9         3, entry 5), and exhibits an EOR of 59.6. This EOR is higher
    2     >3        50      7001    70,891         2.5       21.6         than if the model is retrained directly on a set of 50 actives
    3b    >3        50      7001    85,755         1.8        6.3         (entry 2). Additionally, we obtained 60,988 unique molecules
    4c    >3        50      7001       285         0                      that the target prediction model classiﬁed as active. This
    5d    >3         0      7001    60,988         6         59.6         suggests that, in combination with a target prediction or scoring
a
  EOR: Enrichment over random. bFine-tuning learning rate = 10−4.         model, our model can at least simulate the complete de novo
c
  No pretraining. d8 generate-test cycles.                                design cycle.
                                                                             Why Does the Model Work? Our results indicate that the
                                                                          general model trained on a large molecule set has learned the
   Simulating Design-Synthesis-Test Cycles. The experi-                   SMILES rules and can output valid, drug-like molecules, which
ments we conducted so far are applicable if one already knows             resemble the training data. However, sampling from this model
several actives. However, in drug discovery, one often does not           does not help much if we want to generate actives for a speciﬁc
have such a set to start with. Therefore, high throughput                 target: We would have to generate very large sets to ﬁnd actives
screenings are conducted to identify a few hits, which serve as a         for that target among the diverse range of molecules the model
starting point for the typical cyclical drug discovery process:           creates, which is indicated by the high EOR scores in our
Molecules get designed, synthesized, and then tested in assays.           experiments.
Then, the best molecules are selected, and based on the gained               When ﬁne-tuned to a set of actives, the probability
knowledge new molecules are designed, which closes the cycle.             distribution over the molecules captured by our model is
Therefore, as a ﬁnal challenge for our model, we simulated this           shifted toward molecules active toward our target. To study
cycle by iterating molecule generation (“synthesis”), selection           this, we compare the Levenshtein (string edit) distance of the
of the best molecules with the machine learning based target              generated SMILES to their nearest neighbors in the training set
prediction (“virtual assay”), and retraining the language model           in Figure 11. The Levenshtein distance of, e.g., benzene
with the best molecules (“design”) with Staphylococcus aureus as          c1ccccc1 and pyridine c1ccncc1 would be 1. Figure 11 shows
the target. We thus do not use a set of known actives to start            that while the model often seems to have made small
the structure generation procedure (see Figure 10).                       replacements in the underlying SMILES, in many cases it
   We started with 100,000 sampled molecules from the                     also made more complex modiﬁcations or even generated
unbiased chemical language model. Then, using our target                  completely diﬀerent SMILES. This is supported also by the
prediction model, we extracted the molecules classiﬁed as                 distribution of the nearest neighbor ﬁngerprint similarities of
actives. After that, the RNN was ﬁne-tuned for 5 epochs on the            training and rediscovered molecules (ECFP4, Tanimoto, Figure
actives, sampling ≈10,000 molecules after each epoch. The                 12). Many rediscovered molecules are in the medium similarity
resulting molecules were ﬁltered with the target prediction               regime.
                                                                    127                                              DOI: 10.1021/acscentsci.7b00512
                                                                                                                     ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                              Research Article




Figure 9. Diﬀerent training strategies on the Staphylococcus aureus data set with 1000 training and 6051 test examples. Fine-tuning the pretrained
model performs better than training from scratch (lower test loss [cross entropy] is better).




Figure 10. Scheme of our de novo design cycle. Molecules are generated by the chemical language model and then scored with the target prediction
model (TPM). The inactives are ﬁltered out, and the RNN is retrained. Here, the TPM is a machine learning model, but it could also be a robot
conducting synthesis and biological assays, or a docking program.

   Because we perform transfer learning, during ﬁne-tuning, the              that we do not even need a set of known active molecules to
model does not “forget” what it has learned. A plausible                     start our procedure with, as the TPM could also be a docking
explanation why the model works is therefore that it can                     program, or a robot conducting synthesis77 and biological
transfer the modiﬁcations that are regularly applied when series             testing.
of molecules are studied, to the molecules it has seen during                   We see three main advantages of our method. First, it is
ﬁne-tuning.                                                                  conceptually orthogonal to established molecule generation

■   CONCLUSION
In this work, we have shown that recurrent neural networks
                                                                             approaches, as it learns a generative model for molecular
                                                                             structures. Second, our method is very simple to set up, to train,
                                                                             and to use; it can be adapted to diﬀerent data sets without any
based on the long short-term memory (LSTM) can be applied                    modiﬁcations to the model architecture; and it does not depend
to learn a statistical chemical language model. The model can                on hand-encoded expert knowledge. Furthermore, it merges
generate large sets of novel molecules with similar phys-                    structure generation and optimization in one model. A
icochemical properties to the training molecules. This can be                weakness of our model is interpretability. In contrast, existing
used to generate libraries for virtual screening. Furthermore, we            de novo design methods settled on virtual reactions to generate
demonstrated that the model performs transfer learning when                  molecules, which has advantages as it minimizes the chance of
ﬁne-tuned to smaller sets of molecules active toward a speciﬁc               obtaining “overﬁt”, weird molecules, and increases the chances
biological target, which enables the creation of novel molecules             to ﬁnd synthesizable compounds.2,7
with the desired activity. By iterating cycles of structure                     To extend our work, it is just a small step to cast molecule
generation with the language model, scoring with a target                    generation as a reinforcement learning problem, where the
prediction model (TPM) and retraining of the model with                      pretrained LSTM generator could be seen as a policy, which
increasingly larger sets of highly scored molecules, we showed               can be encouraged to create better molecules with a reward
                                                                       128                                                DOI: 10.1021/acscentsci.7b00512
                                                                                                                          ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                               Research Article




Figure 11. Histogram of Levenshtein (string edit) distances of the SMILES of the reproduced molecules to their nearest neighbor in the training set
(Staphylococcus aureus, model retrained on 50 actives). While in many cases the model makes changes of a few symbols in the SMILES, resembling
the typical modiﬁcations applied when exploring series of compounds, the distribution of the distances indicates that the RNN also performs more
complex changes by introducing larger moieties or generating molecules that are structurally diﬀerent, but isofunctional to the training set.

                                                                              ■
                                                                              *
                                                                                  ASSOCIATED CONTENT
                                                                              S Supporting Information
                                                                              The Supporting Information is available free of charge on the
                                                                              ACS Publications website at DOI: 10.1021/acscentsci.7b00512.
                                                                                   A set of molecules sampled from our model (PDF)
                                                                                   400000 molecules as SMILES (ZIP)

                                                                              ■   AUTHOR INFORMATION
                                                                              Corresponding Authors
                                                                              *E-mail: marwin.segler@wwu.de.
                                                                              *E-mail: waller@shu.edu.cn.
                                                                              ORCID
                                                                              Marwin H. S. Segler: 0000-0001-8008-0546
                                                                              Mark P. Waller: 0000-0003-1650-5161
Figure 12. Violin plot of the nearest-neighbor ECFP4-Tanimoto
similarity distribution of the 50 training molecules against the              Funding
rediscovered molecules in Table 3, entry 2. The distribution suggests         M.H.S.S. and M.P.W. acknowledge funding by Deutsche
that the model has learned to make typical small functional group             Forschungsgemeinschaft (DFG, SFB 858). M.P.W. would like
replacements, but can also reproduce molecules which are not too              to acknowledge support from the Shanghai Eastern Scholar
similar to the training data.                                                 Program. T.K. and C.T. are employees of AstraZeneca.
                                                                              Notes
signal obtained from a target prediction model.78 In addition,                The authors declare no competing ﬁnancial interest.
diﬀerent approaches for target prediction, for example, docking,
could be evaluated.7,13
   Deep learning is not a panacea, and we join Gawehn et al. in
                                                                              ■   ACKNOWLEDGMENTS
                                                                              The project was conducted during a research stay of M.H.S.S.
expressing “some healthy skepticism” regarding its application                at AstraZeneca R&D Gothenburg. We thank H. Chen and O.
in drug discovery.31 Generating molecules that are almost right               Engkvist for valuable discussions and feedback on the
is not enough, because in chemistry, a miss is as good as a mile,             manuscript, and G. Klambauer for helpful suggestions.

                                                                              ■
and drug discovery is a “needle in the haystack” problemin
which also the needle looks like hay. Nevertheless, given that                    REFERENCES
we have shown in this work that our model can rediscover
                                                                               (1) Whitesides, G. M. Reinventing chemistry. Angew. Chem., Int. Ed.
those needles, and other recent developments,31,79 we believe                 2015, 54, 3196−3209.
that deep neural networks can be complementary to established                  (2) Schneider, P.; Schneider, G. De Novo Design at the Edge of
approaches in drug discovery. The complexity of the problem                   Chaos: Miniperspective. J. Med. Chem. 2016, 59, 4077−4086.
certainly warrants the investigation of novel approaches.                      (3) Reymond, J.-L.; Ruddigkeit, L.; Blum, L.; van Deursen, R. The
Eventually, success in the wet lab will determine if the new                  enumeration of chemical space. Wiley Interdisc. Rev. Comp. Mol. Sci.
wave26 of neural networks will prevail.                                       2012, 2, 717−733.

                                                                        129                                                DOI: 10.1021/acscentsci.7b00512
                                                                                                                           ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                                         Research Article

  (4) Schneider, G.; Baringhaus, K.-H. Molecular design: concepts and                 (29) Unterthiner, T.; Mayr, A.; Klambauer, G.; Hochreiter, S.
applications; John Wiley & Sons: 2008.                                              Toxicity prediction using deep learning. ArXiv 2015, 1503.01445.
  (5) Stumpfe, D.; Bajorath, J. Similarity searching. Wiley Interdisc. Rev.           (30) Schneider, P.; Müller, A. T.; Gabernet, G.; Button, A. L.; Posselt,
Comp. Mol. Sci. 2011, 1, 260−282.                                                   G.; Wessler, S.; Hiss, J. A.; Schneider, G. Hybrid Network Model for
  (6) Schneider, G.; Fechner, U. Computer-based de novo design of                   “Deep Learning” of Chemical Data: Application to Antimicrobial
drug-like molecules. Nat. Rev. Drug Discovery 2005, 4, 649−663.                     Peptides. Mol. Inf. 2017, 36, 1600011.
  (7) Hartenfeller, M.; Schneider, G. Enabling future drug discovery by               (31) Gawehn, E.; Hiss, J. A.; Schneider, G. Deep learning in drug
de novo design. Wiley Interdisc. Rev. Comp. Mol. Sci. 2011, 1, 742−759.             discovery. Mol. Inf. 2016, 35, 3−14.
  (8) Hartenfeller, M.; Zettl, H.; Walter, M.; Rupp, M.; Reisen, F.;                  (32) Ramsundar, B.; Kearnes, S.; Riley, P.; Webster, D.; Konerding,
Proschak, E.; Weggen, S.; Stark, H.; Schneider, G. DOGS: reaction-                  D.; Pande, V. Massively multitask networks for drug discovery. ArXiv
driven de novo design of bioactive compounds. PLoS Comput. Biol.                    2015, 1502.02072.
2012, 8, e1002380.                                                                    (33) Behler, J. Constructing high-dimensional neural network
  (9) Hartenfeller, M.; Eberle, M.; Meier, P.; Nieto-Oberhuber, C.;                 potentials: A tutorial review. Int. J. Quantum Chem. 2015, 115,
Altmann, K.-H.; Schneider, G.; Jacoby, E.; Renner, S. A collection of               1032−1050.
robust organic synthesis reactions for in silico molecule design. J.                  (34) Behler, J.; Parrinello, M. Generalized neural-network
Chem. Inf. Model. 2011, 51, 3093−3098.                                              representation of high-dimensional potential-energy surfaces. Phys.
  (10) Segler, M. H.; Waller, M. P. Modelling chemical reasoning to                 Rev. Lett. 2007, 98, 146401.
predict and invent reactions. Chem. - Eur. J. 2017, 23, 6118−6128.                    (35) Ma, J.; Sheridan, R. P.; Liaw, A.; Dahl, G. E.; Svetnik, V. Deep
  (11) Segler, M. H.; Waller, M. P. Neural-Symbolic Machine Learning                neural nets as a method for quantitative structure−activity relation-
for Retrosynthesis and Reaction Prediction. Chem. - Eur. J. 2017, 23,               ships. J. Chem. Inf. Model. 2015, 55, 263−274.
5966−5971.                                                                            (36) Reutlinger, M.; Rodrigues, T.; Schneider, P.; Schneider, G.
  (12) Segler, M. H.; Preuss, M.; Waller, M. P. Learning to Plan                    Multi-Objective Molecular De Novo Design by Adaptive Fragment
Chemical Syntheses. ArXiv 2017, 1708.04202.                                         Prioritization. Angew. Chem., Int. Ed. 2014, 53, 4244−4248.
  (13) Kitchen, D. B.; Decornez, H.; Furr, J. R.; Bajorath, J. Docking                (37) Miyao, T.; Arakawa, M.; Funatsu, K. Exhaustive Structure
and scoring in virtual screening for drug discovery: methods and                    Generation for Inverse-QSPR/QSAR. Mol. Inf. 2010, 29, 111−125.
applications. Nat. Rev. Drug Discovery 2004, 3, 935−949.                              (38) Miyao, T.; Kaneko, H.; Funatsu, K. Inverse QSPR/QSAR
  (14) Varnek, A.; Baskin, I. Machine learning methods for property                 Analysis for Chemical Structure Generation (from y to x). J. Chem. Inf.
prediction in chemoinformatics: quo vadis? J. Chem. Inf. Model. 2012,               Model. 2016, 56, 286−299.
52, 1413−1437.                                                                        (39) Takeda, S.; Kaneko, H.; Funatsu, K. Chemical-Space-Based de
  (15) Mitchell, J. B. Machine learning methods in chemoinformatics.                Novo Design Method To Generate Drug-Like Molecules. J. Chem. Inf.
Wiley Interdisc. Rev. Comp. Mol. Sci. 2014, 4, 468−481.                             Model. 2016, 56, 1885−1893.
  (16) Riniker, S.; Landrum, G. A. Open-source platform to benchmark                  (40) Mishima, K.; Kaneko, H.; Funatsu, K. Development of a new de
fingerprints for ligand-based virtual screening. J. Cheminf. 2013, 5, 26.           novo design algorithm for exploring chemical space. Mol. Inf. 2014, 33,
  (17) Rogers, D.; Hahn, M. Extended-connectivity fingerprints. J.                  779−789.
Chem. Inf. Model. 2010, 50, 742−754.                                                  (41) White, D.; Wilson, R. C. Generative models for chemical
  (18) Alvarsson, J.; Eklund, M.; Engkvist, O.; Spjuth, O.; Carlsson, L.;           structures. J. Chem. Inf. Model. 2010, 50, 1257−1274.
Wikberg, J. E.; Noeske, T. Ligand-based target prediction with                        (42) Patel, H.; Bodkin, M. J.; Chen, B.; Gillet, V. J. Knowledge-based
signature fingerprints. J. Chem. Inf. Model. 2014, 54, 2647−2653.                   approach to de novo design using reaction vectors. J. Chem. Inf. Model.
  (19) Baskin, I. I.; Palyulin, V. A.; Zefirov, N. S. A neural device for           2009, 49, 1163−1184.
searching direct correlations between structures and properties of                    (43) Bowman, S. R.; Vilnis, L.; Vinyals, O.; Dai, A. M.; Jozefowicz, R.;
chemical compounds. J. Chem. Inf. Comp. Sci. 1997, 37, 715−721.                     Bengio, S. Generating sentences from a continuous space. In SIGNLL
  (20) Merkwirth, C.; Lengauer, T. Automatic generation of                          Conference on Computational Natural Language Learning (CONLL);
complementary descriptors with molecular graph networks. J. Chem.                   2016.
Inf. Model. 2005, 45, 1159−1168.                                                      (44) Gómez-Bombarelli, R.; Duvenaud, D.; Hernández-Lobato, J. M.;
  (21) Duvenaud, D. K.; Maclaurin, D.; Iparraguirre, J.; Bombarell, R.;             Aguilera-Iparraguirre, J.; Hirzel, T. D.; Adams, R. P.; Aspuru-Guzik, A.
Hirzel, T.; Aspuru-Guzik, A.; Adams, R. P. Convolutional networks on                Automatic chemical design using a data-driven continuous representa-
graphs for learning molecular fingerprints. Adv. Neural Inf. Proc. Syst.            tion of molecules. ArXiv 2016, 1610.02415.
2015, 2224−2232.                                                                      (45) Voss, C. Modeling Molecules with Recurrent Neural Networks;
  (22) Altae-Tran, H.; Ramsundar, B.; Pappu, A. S.; Pande, V. Low                   2015; http://csvoss.github.io/projects/2015/10/08/rnns-and-
Data Drug Discovery with One-Shot Learning. ACS Cent. Sci. 2017, 3,                 chemistry.html.
283−293.                                                                              (46) Firth, N. de novo Design Without the Chemistry; 2016;
  (23) Jastrzebski, S.; Lesniak, D.; Czarnecki, W. M. Learning to                   https://medium.com/@nf508/de-novo-design-without-the-chemistry-
SMILE(S). In International Conference on Learning Representations;                  d183e8a9f150.
2016.                                                                                 (47) Jozefowicz, R.; Vinyals, O.; Schuster, M.; Shazeer, N.; Wu, Y.
  (24) Zupan, J.; Gasteiger, J. Neural networks: A new method for                   Exploring the limits of language modeling. ArXiv 2016, 1602.02410.
solving chemical problems or just a passing phase? Anal. Chim. Acta                   (48) Graves, A.; Eck, D.; Beringer, N.; Schmidhuber, J. Biologically
1991, 248, 1−30.                                                                    plausible speech recognition with LSTM neural nets. In International
  (25) Gasteiger, J.; Zupan, J. Neural networks in chemistry. Angew.                Workshop on Biologically Inspired Approaches to Advanced Information
Chem., Int. Ed. Engl. 1993, 32, 503−527.                                            Technology; 2004; pp 127−136.
  (26) Zupan, J.; Gasteiger, J. Neural networks in chemistry and drug                 (49) van den Oord, A.; Kalchbrenner, N.; Kavukcuoglu, K. Pixel
design; John Wiley & Sons, Inc: 1999.                                               Recurrent Neural Networks. In International Conference on Machine
  (27) Lusci, A.; Pollastri, G.; Baldi, P. Deep architectures and deep              Learning; 2016.
learning in chemoinformatics: the prediction of aqueous solubility for                (50) Srivastava, N.; Mansimov, E.; Salakhutdinov, R. Unsupervised
drug-like molecules. J. Chem. Inf. Model. 2013, 53, 1563−1575.                      learning of video representations using LSTMs. In Proceedings of the
  (28) Unterthiner, T.; Mayr, A.; Klambauer, G.; Steijaert, M.; Wegner,             32nd International Conference on Machine Learning; 2015; pp 843−852.
J. K.; Ceulemans, H.; Hochreiter, S. Deep learning as an opportunity                  (51) Gers, F. A.; Schmidhuber, E. LSTM recurrent networks learn
in virtual screening. In Proceedings of the Deep Learning Workshop at               simple context-free and context-sensitive languages. IEEE Transactions
NIPS; 2014; Vol. 27, pp 1−9.                                                        on Neural Networks 2001, 12, 1333−1340.

                                                                              130                                                    DOI: 10.1021/acscentsci.7b00512
                                                                                                                                     ACS Cent. Sci. 2018, 4, 120−131
ACS Central Science                                                                                                                    Research Article

  (52) Bhoopchand, A.; Rocktäschel, T.; Barr, E.; Riedel, S. Learning             (77) Ley, S. V.; Fitzpatrick, D. E.; Ingham, R.; Myers, R. M. Organic
Python Code Suggestion with a Sparse Pointer Network. ArXiv 2016,                 synthesis: march of the machines. Angew. Chem., Int. Ed. 2015, 54,
1611.08307.                                                                       3449−3464.
  (53) Eck, D.; Schmidhuber, J. Finding temporal structure in music:               (78) Sutton, R. S.; Barto, A. G. Reinforcement learning: An
Blues improvisation with LSTM recurrent networks. In Proc. 12th                   introduction; MIT Press Cambridge; 1998; Vol. 1.
IEEE Workshop Neural Networks for Signal Processing; 2002; pp 747−                 (79) Ching, T.; Himmelstein, D. S.; et al. Opportunities And
756.                                                                              Obstacles For Deep Learning In Biology And Medicine. bioRxiv 2017,
  (54) Weininger, D. SMILES, a chemical language and information                  142760.
system. 1. Introduction to methodology and encoding rules. J. Chem.
Inf. Model. 1988, 28, 31−36.
  (55) Goldberg, Y. A Primer on Neural Network Models for Natural
Language Processing. J. Artif. Intell. Res. 2016, 57, 345−420.
  (56) Hochreiter, S.; Schmidhuber, J. Long short-term memory.
Neural computation 1997, 9, 1735−1780.
  (57) Johnson, M.; Schuster, M.; Le, Q. V.; Krikun, M.; Wu, Y.; Chen,
Z.; Thorat, N.; Viégas, F.; Wattenberg, M.; Corrado, G. Google’s
Multilingual Neural Machine Translation System: Enabling Zero-Shot
Translation. ArXiv 2016, 1611.04558.
  (58) Graves, A. Generating sequences with recurrent neural
networks. ArXiv 2013, 1308.0850.
  (59) Olah, C. Understanding LSTM Networks; http://colah.github.
io/posts/2015-08-Understanding-LSTMs/.
  (60) Greff, K.; Srivastava, R. K.; Koutník, J.; Steunebrink, B. R.;
Schmidhuber, J. LSTM: A search space odyssey. IEEE transactions on
neural networks and learning systems 2017, 28, 2222−2232.
  (61) Chollet, F. Keras; https://github.com/fchollet/keras; retrieved
on 2016-10−-24.
  (62) Kingma, D.; Ba, J. Adam: A method for stochastic optimization.
In International Conference for Learning Representations; 2015.
  (63) Cireşan, D. C.; Meier, U.; Schmidhuber, J. Transfer learning for
Latin and Chinese characters with deep neural networks. In The 2012
International Joint Conference on Neural Networks (IJCNN); 2012; pp
1−6.
  (64) Steinbeck, C.; Hoppe, C.; Kuhn, S.; Floris, M.; Guha, R.;
Willighagen, E. L. Recent developments of the chemistry development
kit (CDK)-an open-source java library for chemo-and bioinformatics.
Curr. Pharm. Des. 2006, 12, 2111−2120.
  (65) Steinbeck, C.; Han, Y.; Kuhn, S.; Horlacher, O.; Luttmann, E.;
Willighagen, E. The Chemistry Development Kit (CDK): An open-
source Java library for chemo-and bioinformatics. J. Chem. Inf. Comp.
Sci. 2003, 43, 493−500.
  (66) Pedregosa, F.; et al. Scikit-learn: Machine Learning in Python. J.
Mach. Learn. Res. 2011, 12, 2825−2830.
  (67) Chen, T.; Guestrin, C. XGBoost: A scalable tree boosting
system. 22nd ACM SIGKDD Int. Conf. 2016, 785.
  (68) Weininger, D.; Weininger, A.; Weininger, J. L. SMILES. 2.
Algorithm for generation of unique SMILES notation. J. Chem. Inf.
Model. 1989, 29, 97−101.
  (69) https://en.wikipedia.org/wiki/Graph_canonization.
  (70) Srivastava, N.; Hinton, G. E.; Krizhevsky, A.; Sutskever, I.;
Salakhutdinov, R. Dropout: a simple way to prevent neural networks
from overfitting. J. Mach. Learn. Res. 2014, 15, 1929−1958.
  (71) Cumming, J. G.; Davis, A. M.; Muresan, S.; Haeberlein, M.;
Chen, H. Chemical predictive modelling to improve compound
quality. Nat. Rev. Drug Discovery 2013, 12, 948−962.
  (72) Chevillard, F.; Kolb, P. SCUBIDOO: A Large yet Screenable
and Easily Searchable Database of Computationally Created Chemical
Compounds Optimized toward High Likelihood of Synthetic
Tractability. J. Chem. Inf. Model. 2015, 55, 1824−1835.
  (73) RDKit: Open-source cheminformatics; http://www.rdkit.org.
  (74) Maaten, L. v. d.; Hinton, G. Visualizing data using t-SNE. J.
Mach. Learn. Res. 2008, 9, 2579−2605.
  (75) Bemis, G. W.; Murcko, M. A. The properties of known drugs. 1.
Molecular frameworks. J. Med. Chem. 1996, 39, 2887−2893.
  (76) Williamson, A. E.; Todd, M. H.; et al. Open source drug
discovery: highly potent antimalarial compounds derived from the
Tres Cantos arylpyrroles. ACS Cent. Sci. 2016, 2, 687−701.

                                                                            131                                                 DOI: 10.1021/acscentsci.7b00512
                                                                                                                                ACS Cent. Sci. 2018, 4, 120−131
