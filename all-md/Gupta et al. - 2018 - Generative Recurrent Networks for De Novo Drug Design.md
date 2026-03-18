     Full Paper                                               www.molinf.com

 1   DOI: 10.1002/minf.201700111
 2
 3
 4
     Generative Recurrent Networks for De Novo Drug Design
 5   Anvita Gupta,[a, b] Alex T. Müller,[a] Berend J. H. Huisman,[a] Jens A. Fuchs,[a] Petra Schneider,[a, c] and
 6
     Gisbert Schneider*[a]
 7
 8
 9
     Abstract: Generative artificial intelligence models present a        design concept eliminates the need for virtual compound
10
     fresh approach to chemogenomics and de novo drug                     library enumeration. By employing transfer learning, we
11
     design, as they provide researchers with the ability to              fine-tuned the RNN’s predictions for specific molecular
12
     narrow down their search of the chemical space and focus             targets. This approach enables virtual compound design
13
     on regions of interest. We present a method for molecular            without requiring secondary or external activity prediction,
14
     de novo design that utilizes generative recurrent neural             which could introduce error or unwanted bias. The results
15
     networks (RNN) containing long short-term memory (LSTM)              obtained advocate this generative RNN-LSTM system for
16
     cells. This computational model captured the syntax of               high-impact use cases, such as low-data drug discovery,
17
     molecular representation in terms of SMILES strings with             fragment based molecular design, and hit-to-lead optimiza-
18
     close to perfect accuracy. The learned pattern probabilities         tion for diverse drug targets.
19
     can be used for de novo SMILES generation. This molecular
20
21   Keywords: Chemogenomics · deep learning · drug discovery · machine learning · medicinal chemistry
22
23
24   1 Introduction                                                        preferred regions of chemical space.[9] Importantly, several
25                                                                         research groups have recently demonstrated that RNNs can
26   Compound repositories of pharmaceutical companies con-                be employed to generate canonical SMILES strings, and can
27   tain up to a few million compounds. Even accounting for               be fine-tuned by transfer learning.[10,11] In transfer learning,
28   growth over time, these readily screenable libraries cover            the machine learning model tries to keep information from
29   only a miniscule fraction of the synthetically accessible,            a previously learned task to solve a different but related, yet
30   druglike chemical space, which is estimated to contain                unseen task.[12] Researchers at AstraZeneca have extended
31   > 1030 molecules.[1] Because chemical space is too large to           SMILES-generating RNNs by using this concept for reinforce-
32   be screened in its entirety for drugs active against a                ment learning. The model’s parameters were optimized to
33   particular target, automated design and screening of                  produce strings that scored highly according to an external
34   selected compounds with desired properties and likelihood             scoring function. They applied this approach to generate
35   of activity presents itself as a complementary approach.              sets of structures with low sulfur content, high predicted
36   Computational de novo drug design involves exploring this             target activity, and other desirable properties.[13]
37   vast chemical space for such compounds which may not                      We here present a new approach to de novo drug
38   have been synthesized before, and “deep learning” meth-               design using RNN deep learning methodology (Figure 1). In
39   ods present concepts for chemical space navigation.[2] Here,
40   we present a generative deep learning model based on
41   recurrent neural networks (RNNs) for de novo drug design.             [a] A. Gupta, A. T. Mller, B. J. H. Huisman, J. A. Fuchs, P. Schneider,
42   We demonstrate the model’s efficacy in three main use                     G. Schneider
43   cases of de novo design: generating libraries for high-                   Swiss Federal Institute of Technology (ETH), Department of Chem-
44   throughput screening, hit-to-lead optimization, and frag-                 istry and Applied Biosciences, Vladimir–Prelog–Weg 4, 8093 Zurich,
45   ment-based hit discovery.                                                 Switzerland
                                                                               E-mail: gisbert@ethz.ch
46        RNNs successfully solve machine learning tasks, such as          [b] A. Gupta
47   natural language processing[3] and translation,[4] and com-               Stanford University, Department of Computer Science, 450 Sierra
48   posing music,[5] to name only a few domains. In particular,               Mall, Stanford, CA, 94305, USA
49   much of this success has been achieved by the use of                  [c] P. Schneider
50   recurrent networks of LSTM (long short-term memory) cells,                inSili.com GmbH, 8049 Zurich, Switzerland
51   first introduced by Hochreiter and Schmidhuber in 1997.[6]                © 2017 The Authors. Published by Wiley-VCH Verlag GmbH & Co.
52   In the field of molecular informatics, RNNs based on LSTMs                KGaA.
                                                                               This is an open access article under the terms of the Creative
53   have been used to predict protein function from sequence[7]               Commons Attribution Non-Commercial NoDerivs License, which
54   and successfully predict aqueous solubility of drug-like                  permits use and distribution in any medium, provided the ori-
55   compounds.[8] RNNs were used as autoencoders to provide                   ginal work is properly cited, the use is non-commercial and no
56   a latent representation of molecular structure for sampling               modifications or adaptations are made.


                                 © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim         Mol. Inf. 2018, 37, 1700111         (1 of 9) 1700111
                                                                                                                                               18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                               www.molinf.com

 1   the first part of this study, we train an LSTM-based RNN              information the RNN has seen previously. Additional
 2   model to generate libraries of valid SMILES strings with high         recurrent connections allow RNNs to learn complex tempo-
 3   accuracy. We then use transfer learning to fine-tune our              ral dependencies. In our model, the cells of the RNN belong
 4   model, generating molecules that are structurally similar to          to the class of LSTMs. LSTMs possess an input gate, a forget
 5   drugs with known activities against particular targets,               gate, and an output gate. Accordingly, LSTMs are able to
 6   demonstrating for the first time that this approach is                specifically control what information passes to the next cell
 7   successful for “low-data” situations in early-phase drug              through the hidden state hi . Important information can pass
 8   design. Even with just a few representative molecules for             through successive cells unchanged. In this way, LSTMs
 9   model training, our approach yielded structures with similar          solve the vanishing- or exploding-gradient-problem that
10   chemical characteristics to known ligands.                            RNNs experience due to backpropagation over long
11       In the second part of this study, we applied our                  sequences.[14]
12   generative model to fragment-based drug discovery by                      RNN models can be used to generate sequences one
13   growing a library of leads starting from a known active               token at a time, as these models can output a probability
14   fragment. To our knowledge, this represents the first time            distribution over all possible tokens at each time step.
15   generative RNNs have been used for molecular design by                Typically, the RNN aims to predict the next token of a given
16   fragment growing. Our deep learning model thus provides               input. It is worth noting that the input can be one or more
17   a fresh concept of generating general compound libraries,             tokens in length; if the input has m tokens then the model
18   target-specific libraries (with both low and high amounts of          predicts the (m + 1)st token. We trained the RNNs by
19   training data), and bespoke focused libraries for fragment-           maximum likelihood estimation. The target vector y i is an
20   based drug discovery.                                                 array of one-hot encoded vectors, where each vector
21                                                                         represents one token, and the output vector ybi is a
22                                                                         probability distribution over the possible tokens In one-hot
23   2 Methods                                                             encoding, only one bit of a zero vector of the length of
24                                                                         number of tokens in the dataset is set (“hot”). The model
25   2.1 Datasets                                                          aims to maximize the probability assigned to the correct
26                                                                         token for every vector in the array.
27   For training the RNN model, we compiled a dataset of                      The structure of our model is shown in Figure 2. It
28   677,044 SMILES strings with annotated nanomolar activities            consists of two LSTM layers, each with a hidden state vector
29   (Kd/i/B, IC/EC50) from ChEMBL22 (www.ebi.ac.uk/chembl). The           of size 256, regularized with dropout. These two layers are
30   dataset was then pre-processed to remove duplicates, salts            followed by a dense output layer and a neuron unit with a
31   and stereochemical information. In addition, pre-processing           softmax activation function. The input to the LSTM is a one-
32   filtered out nucleic acids and long peptides which lay                hot-encoded sequence of a molecule’s SMILES string, where
33   outside of the chemical space from which we sought to                 each string is split up into tokens. Each SMILES string is
34   sample. The RNN was ultimately trained on 541,555 SMILES              given a ‘G’ token (for “go”) at the beginning, and an ‘E’ is
35   strings, with lengths from 34 to 74 SMILES characters
36   (tokens).
37
38
39
40
41
42
43
44
     Figure 1. Schematic of model training (left) and compound design
45   by sampling (right).
46
47
48
49
50   2.2 Model Structure
51
                                                                           Figure 2. Model of the RNN–LSTM producing SMILES strings, token
52   RNNs process a sequence of data X ¼ x 1 x 2 x n by taking as          by token. The token ‘G’ denotes “GO” at the beginning of the
53   input each item x i in the sequence. The RNN passes the               SMILES string. During training, the model predicts the next token
54   input through a series of gates and returns some hidden               for each input token in the sequence. The loss L is calculated at
55   state hi and (optionally) an output vector ybi. The hidden            each position as the categorical cross-entropy between the
56   state hi is passed from cell to cell, and reflects which              predicted and actual next token.



                                 © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim       Mol. Inf. 2018, 37, 1700111      (2 of 9) 1700111
                                                                                                                                                18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                   www.molinf.com

 1                                                                             2.4 Fine-tuning for Specific Ligand Subsets
 2
 3                                                                             After the model was trained to produce valid SMILES
 4                                                                             strings, we experimented with fine–tuning the model by
 5                                                                             further training on smaller subsets of selected compounds.
 6                                                                             The objective was to adapt the model to produce SMILES
 7                                                                             strings with higher similarity to these target-focused data-
 8                                                                             sets. To simulate different early drug discovery scenarios, we
 9                                                                             tested the model’s fine-tuning capabilities on three datasets
10                                                                             of varying sizes: i) 4367 peroxisome proliferator-activated
11                                                                             receptor gamma (PPARg) inhibitors, ii) 1490 trypsin inhib-
12                                                                             itors, and iii) five structurally diverse transient receptor
13                                                                             potential M8 (TRPM8) blockers. Ligands for each target were
14   Figure 3. A) The training procedure for the final LSTM model. Each        drawn from the ChEMBL data set. The sets of both trypsin
     molecule was padded to the length n of the longest SMILES string
15                                                                             and PPARg inhibitors were pre-processed by removing
     (padding denoted by the token ‘A’). The first n-1 characters were
16   taken as the input, and the last n-1 characters were the target. B)       stereochemistry and salts, and the central eighty percent of
17   Sampling procedure. The sentinel token ‘G’ was given to start. At         the molecules were selected by the length of their
18   every step of sampling, the last sampled character is taken as the        corresponding canonical SMILES strings. For TRPM8, the
19   next character in the generated sequence. Sampling continues until        dataset of known inhibitors consisted of 448 compounds.
20   the token ‘E’ denoting “end of sequence” is generated. C) Equations       These molecular structures were clustered by their Tanimoto
21   for the calculation of the loss error L, and the softmax function P(yi)   similarity (MACCS keys; Molecular Operating Environment,
     with temperature factor T.
22                                                                             The Chemical Computing Group, Montreal, Canada), yield-
23                                                                             ing five clusters with distinct scaffolds. The most active
24                                                                             compound was chosen as the representative molecule from
25   added to denote the end of the SMILES string. The token ‘A’               each cluster. The network model was then fine–tuned on
26   was used for padding where needed.                                        these five molecules.
27                                                                                 After each training epoch, a sampled set of 100
28                                                                             molecules was generated. We measured the average
29   2.3 Model Training and Sampling                                           Tanimoto similarity, comparing the sampled molecules and
30                                                                             training data. The user was given the average and the
31   We explored two methods for training the RNN. The first                   percentage of duplicates in the sampled molecules. These
32   method was to break each input into overlapping windows                   two properties, distance and percentage duplicates, are
33   of some length l, and predict the l + 1st token of each                   often a trade-off. For trypsin and PPARg, the model was
34   window (Model 1). The loss was calculated from the like-                  fine-tuned for five epochs. For TRPM8, we fine-tuned for
35   lihood of the l + 1st token. The second method for training               twelve epochs to compensate for the much smaller dataset.
36   that we used, as shown in Figure 3a, pads every input string              After tuning, we sampled 1000 SMILES for PPARg and
37   to n tokens, where n is the length of the longest SMILES                  trypsin, and 100 SMILES for TRPM8, all at T = 0.75.
38   string. For each token, the model predicts the next token in
39   the sequence (Model 2). The loss was averaged over all the
40   target tokens in all molecules.                                           2.5 Fragment Growing Procedure
41       When sampling from the model trained with method
42   two, we fed the RNN only the sentinel token ‘G’ and                       Instead of beginning sampling with the sentinel token ‘G’, we
43   sampled the next character from the predicted distribution.               allowed the user to enter a fragment which they wish to be
44   This next character was concatenated with the ‘G’. Each                   present in all SMILES generated. The RNN model will then
45   time, we concatenated the last predicted letter to the                    read in and extend (“grow”) the fragment SMILES, based on
46   hitherto generated sequence until the end token ‘E’ was                   which tokens are likely to follow. It is worth noting that the
47   produced (Figure 3b). When sampling characters from the                   fragment itself remains unmodified; we specifically tested the
48   model, we introduced an additional temperature parameter                  case where the fragment was at one end of the molecule, and
49   into the softmax function (Figure 3c). Higher sampling                    provided exit vectors for the model to build upon.
50   temperatures lead to greater structural diversity of the
51   generated molecular structures but at the same time
52   decrease the fraction of chemically valid SMILES strings,                 2.6 Technical implementation
53   while lower temperatures lead to lower structural diversity
54   but more conservative (“safer”) predictions.[15]                          All deep learning models were implemented using Tensor-
55                                                                             flow (v1.2, www.tensorflow.org) and Keras (v2.0, https://
56                                                                             keras.io) in Python (v3.6, www.python.org). SMILES string


                                    © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim        Mol. Inf. 2018, 37, 1700111    (3 of 9) 1700111
                                                                                                                                                18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                www.molinf.com

 1   validity and molecular feature calculation were carried out            SMILES were valid SMILES. In order to compare the
 2   in RDkit (www.rdkit.org). The analysis of generated SMILES             generated molecules to the original molecules used for
 3   strings was performed using an iPython Notebook (v2.0,                 RNN training, we calculated 24 common physiochemical
 4   https://ipython.org). PCA was performed using the scikit-              features for the data. We performed a principal component
 5   learn libraries (www.scikit-learn.org). We used MOE                    analysis (PCA) on the features of the training data, and the
 6   (v2016.08, Molecular Operating Environment, The Chemical               newly generated molecules were transformed accordingly.
 7   Computing Group, Montreal) for clustering molecules for                Figure 5a shows the original and generated molecules
 8   the low-data portion of this project.                                  plotted with respect to these principal components; we see
 9                                                                          that the generated molecules lie in the same space as the
10                                                                          original molecules. Figure 5b specifically compares the
11   3 Results and Discussion                                               distributions of molecular weight and clogP for the
12                                                                          generated and original molecules. We see that the medians
13   3.1 Molecular Structure Generation                                     and distributions are similar, although the generated
14                                                                          molecules are skewed towards higher clogP than the
15   Based on the results of our preliminary experiment (Fig-               original molecules.
16   ure 4), we exclusively relied on RNN Model 2 for the
17   productive runs. After training for twenty-two epochs,
18   Model 2 (as described in section 2.2) produced an average              3.2 Target-specific Fine-tuning
19   of 98 % valid SMILES strings at temperature T = 0.5 and an
20   average of 70 % valid SMILES strings at T = 1.2. Model 1               After the model training on the 550,000 SMILES strings of
21   produced an average of 58 % valid smiles strings at T = 0.5,           bioactive compounds from ChEMBL, the trained Model 2
22   and 30 % valid structures at T = 1.2. Model 2 was thus
23   selected for the productive runs.
24       Using Model 2, we sampled 30,107 SMILES, at T = 0.75.
25   93 % of these SMILES were unique, and 92 % of the unique
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46                                                                          Figure 5. A set of 25,923 valid SMILES strings was generated from
47                                                                          the trained Model 2, and 24 physiochemical features were calcu-
48                                                                          lated for the generated virtual molecules and the set of 550,000
49                                                                          original training molecules. A) PCA was performed on these 24
50                                                                          generated features from the training molecules, and the first two
                                                                            principal components (PC1, PC2) were selected. The coordinates of
51
     Figure 4. A) Training and Validation loss for Model 1 vs. Model 2.     the generated molecules were transformed accordingly. We see
52   Model 2 was selected as the final model, and its sampling              overlap in the chemical subspace between these two sets of
53   procedure is shown in Figure 2b. B) Percentage of valid molecules      molecules. B) Violin–plots for molecular weight (MW) and clogP
54   generated by Model 2 at different sampling temperatures (T). As        distributions, with the medians shown as dashed lines. Visual
55   the temperature increases, the percentage of valid molecules           inspection reveals a close match of the generated and original
56   decreases.                                                             molecules.



                                  © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim       Mol. Inf. 2018, 37, 1700111      (4 of 9) 1700111
                                                                                                                                             18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                  www.molinf.com

 1   was further fine-tuned for five epochs on 4367 PPARg                    the set of known trypsin inhibitors. Figure 6a shows that
 2   ligands. A set of 1000 molecules was generated after fine-              the fine-tuned molecules lie in the space of the known
 3   tuning; 96 % of these SMILES were valid. 90 % of the valid              trypsin inhibitors, and Figure 6b illustrates that the gener-
 4   SMILES strings were unique from each other, and 88 % of                 ated molecules shifted in the space due to fine-tuning. All
 5   the structures were unique from the known PPARg ligands.                molecules are plotted with respect to the first two
 6   Figure 6a shows that the generated PPARg inhibitors lie in              components from PCA of the known trypsin inhibitors.
 7   the same physicochemical subspace as the known PPARg                    Without fine-tuning, the dissimilarity between the gener-
 8   ligands. Here, the molecules are plotted with respect to the            ated molecules and the known trypsin inhibitors was
 9   two highest components from PCA on the known ligands.                   0.440  0.003 (mean  stderr.). With fine-tuning, the dissim-
10   The shift due to fine-tuning is visible in Figure 6b; as fine-          ilarity decreased to 0.409  0.003, again a statistically
11   tuning occurs, the generated molecules shift towards the                significant reduction (p < 0.0001, one-sided t-test).
12   part of the space that is most densely populated by known                    Modifications to known inhibitors are a key part of hit-
13   PPARg ligands. As a quantitative measure of this shift, we              to-lead optimization, as even small structural modifications
14   calculated the average Tanimoto dissimilarity between the               can considerably affect the biological activity of known
15   known PPARg ligands and the generated molecules. With-                  leads.[16] Figure 7 shows a selection of the five closest
16   out fine tuning, the dissimilarity between the generated                neighbors and five farthest neighbors from one known
17   and known inhibitors was 0.425  0.003 (mean  stderr.).                trypsin inhibitor. The closest molecules display small
18   With fine-tuning, the dissimilarity between the generated               modifications along the rightmost aromatic ring. In addi-
19   and known molecules was 0.375  0.003, a statistically                  tion, it is worth noting that these neighbors are displayed
20   significant decrease (p < 0.0001, one-sided t-test).                    by Tanimoto similarity, which gives equal weight to all parts
21       In order to test the model’s ability to be optimized on             of the molecule. For practical applications, one may want to
22   datasets of diverse size, we then trained Model 2 (which                give higher weight to molecules that contain the same
23   had been given a warm-start on 550k SMILES strings) on                  active fragment as the original lead, rather than generated
24   1490 known trypsin inhibitors. Again, we generated 1000                 molecules which are structurally similar in general.
25   SMILES strings from the fine–tuned model; 93 % of the                        These hypothetical use cases advocate our generative
26   SMILES were valid. 87 % of the generated molecules were                 model as potentially useful for hit-to-lead optimization. We
27   unique from each other, and 93 % were not contained in                  could demonstrate the ability of the approach to generate
28                                                                           chemically valid structures within the models’ respective
29                                                                           applicability domain (as given by the properties of the
30                                                                           training data).[17] Importantly, in contrast to other related
31                                                                           RNN models,[10,11,13] ours does not rely on an explicit but
32                                                                           limited SMILES vocabulary, which renders this new approach
33                                                                           theoretically unlimited with regard to the chemical diversity
34                                                                           of the training data. Model fine-tuning enabled the
35                                                                           automated de novo design of target-focused compound
36                                                                           sets, without the need of dedicated target prediction tools
37                                                                           or other external scoring functions.
38
39
40                                                                           3.3 Fragment-growing
41
42                                                                           One main and novel use case of this generative RNN model
43                                                                           is in fragment-based drug discovery (FBDD).[18] Instead of
44                                                                           starting sampling with the sentinel token ‘G’, drug designers
45   Figure 6. 1000 molecule structures were sampled after fine-tuning       might want to start from a fragment known to bind to the
46   on sets of inhibitors of PPARg (left) and trypsin (right). A) PCA was   target of interest. Our model can take the SMILES string of
47   carried out on 24 physiochemical descriptors and fit to the set of      this fragment as input while sampling, and successively
48   original target inhibitors. The first two principal components (PC1,    grow the remaining molecule.
49   PC2) were selected for visualization. The molecules generated after         For the minimalist thrombin–binding start fragment
50   RNN model fine-tuning are plotted together with the original            benzamidine (12)[19] shown in Figure 8, we illustrate how
     ligands from ChEMBL. An analysis of the plots provides an idea of
51                                                                           our generative model can be applied to FBDD. The
     whether the fine-tuned molecules cover the space occupied by the
52   original inhibitors. B) We plot the set of molecules generated          fragment’s exit vectors are shown as arrows. 1000 molecules
53   without fine-tuning against the set of fine-tuned molecules. The        were generated from the pre-trained RNN model which had
54   axes are the same principal components as in panel a). We see a         been given a warm-start, of which 97 % molecules were
55   clear shift in the distributions of compounds generated with and        valid. All of these molecules contained the benzamidine
56   without fine-tuning.                                                    fragment. Selected molecules are shown in Figure 8. As can


                                   © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim      Mol. Inf. 2018, 37, 1700111    (5 of 9) 1700111
                                                                                                                                                       18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                  www.molinf.com

 1   be seen, these generated molecules display structural                    pound libraries based on a single receptor-binding frag-
 2   diversity, and could be attractive for synthesis and testing.            ment. Furthermore, this approach could be fine-tuned
 3   Consequently, our model can be used to generate com-
 4
 5
 6
 7
 8
 9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40   Figure 7. Left: Generated structures (2–6) with highest Tanimoto similarity to the known trypsin inhibitor (1). Right: Generated structures (7–
41   11) with lowest Tanimoto similarity.
42
43
44
45
46
47
48
49
50
51
52
53
54   Figure 8. Molecules 13–16 were generated starting from two exit vectors (arrows) of the boxed fragment (benzamidine, 12). 12 has been
55   shown to bind to the thrombin active site and may hence be well–suited for fragment–growing. 1000 molecules were sampled, and a
56   collection of de novo generated molecules is shown on the right.



                                   © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim          Mol. Inf. 2018, 37, 1700111        (6 of 9) 1700111
                                                                                                                                                18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                www.molinf.com

 1   toward specific scaffolds or proprietary scaffold-centric              not based on which molecules lay in the center of their
 2   compound libraries.                                                    clusters.
 3                                                                              We also see points that lie between two different
 4                                                                          clusters; indeed, several generated molecules combine
 5   3.4 Low-data Drug Design                                               structural motifs from different training ligands. Figure 10
 6                                                                          shows each compound from the training set along with its
 7   For several targets only a few ligands are known. This                 closest generated neighbor. For instance, molecule 24
 8   situation is characteristic for early-stage drug discovery             features the trifluoromethyl motif from compound 19 along
 9   projects, where de novo design may be especially useful.               with several structural motifs from compound 23. Again,
10   For this reason, we extended our generative model to the
11   problem of molecular design in the presence of limited
12   training data availability (“low-data”). Not only was the
13   selected dataset small (five compounds), but the com-
14   pounds were specifically chosen for the diversity of their
15   scaffolds.
16       The five reference molecules were chosen by clustering
17   the set of 448 known TRPM8 antagonists from ChEMBL22
18   by structural similarity, and choosing the most active ligand
19   from each of the five clusters. Since TRPM8 had more
20   actives than the ones taken in our full training set, we were
21   able to examine how closely the generated structures
22   approximated those of true TRPM8 inhibitors. Figure 9
23   shows the set of known TRPM8 antagonists, selected
24   training compounds, and 100 de novo generated fine-tuned
25   molecules in a PCA projection. All chemical structures are
26   plotted by their scores of the first two principal components
27   from PCA conducted on the known TRPM8 inhibitors. As
28   can be seen, the generated molecules closely approximate
29   four of the five reference compounds used for fine-tuning,
30   and three of the existing TRPM8 clusters. However, one of
31   the training compounds lies relatively far from the cluster of
32   molecules it is supposed to represent. This is because the
33   training compounds were chosen based on their activity,
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
     Figure 9. A principal component analysis was conducted on 24
51
     physiochemical features calculated on the full dataset of 448 known
52   TRPM8 inhibitors. The five molecules that were chosen for fine-        Figure 10. The five TRPM8 inhibitors (17, 19, 21, 23, 25) used to
53   tuning the model are represented as stars in the coordinate system     fine-tune the RNN model are shown on the left. The respective
54   spanned by the first (PC 1) and second (PC 2) principal components.    generated molecule with highest Tanimoto similarity (nearest
55   100 molecules were sampled, and the positions of the valid             neighbor (18, 20, 22, 24, 26)), is shown on the right of every
56   molecules are indicated by green crosses.                              reference compound.



                                  © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim       Mol. Inf. 2018, 37, 1700111      (7 of 9) 1700111
                                                                                                                                               18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                              www.molinf.com

 1   the closest neighbors were chosen by Tanimoto similarity             from chemical structures possessing some desirable prop-
 2   (ECFP4 fingerprints). Out of the 100 generated fine-tuned            erty, thereby avoiding the risk of potentially error-prone
 3   molecules, 94 were not identical to one of five target               scoring. A downside of this method is the necessity for
 4   molecules, even after 12 epochs of fine-tuning. 81 % of the          available active ligands for parameter optimization. A
 5   generated molecules were unique.                                     further limitation of our current approach is the necessity
 6                                                                        for model fine-tuning over a particular number of epochs,
 7                                                                        in order to avoid generating compound duplicates. We
 8   4 Conclusions and Outlook                                            attempted to circumvent this issue by allowing the user to
 9                                                                        make the decision on when to stop training; after every
10   We have successfully applied a generative RNN-LSTM model             epoch of fine-tuning, the software tool provides the user
11   for de novo design of chemical structures, and have                  with the percentage of duplicates in the molecules
12   demonstrated the model’s applicability to (i) generating             generated, and how similar the generated molecules are to
13   compound libraries for high-throughput screening, (ii) hit-          the provided subset. These two quantities are often a trade-
14   to-lead optimization for targets, even with a small amount           off, and we currently request the user to make the final
15   of data, and (iii) fragment-based drug discovery. The model          decision, rather than applying an arbitrary rule to all fine-
16   successfully exhibited transfer learning; given a “warm-             tuning sets.
17   start”, the model was able to be fine-tuned for specific                 Our approach might be particularly useful when
18   subsets of compounds, with only a few epochs of additional           combined with some a priori knowledge of a specific active
19   training required. The structures generated with fine-tuning         fragment that should be kept constant. However, this
20   display significantly higher similarity to the respective            current method cannot grow molecules in more than one
21   reference molecules than the structures generated without            direction (exit vector) from the start fragment. The RNN-
22   fine-tuning. These molecule structures are largely unique            LSTM model was originally trained on the SMILES of
23   and avoid overfitting the fine-tuning set of reference               bioactive, synthesizable molecules from ChEMBL, and the
24   compounds.                                                           introduced solutions appear to be intrinsically informed by
25        We extend previous studies in several key ways,                 synthesizability. We sought to avoid the need for a scoring
26   particularly in low-data drug design and fragment-based              function based on synthesizability that would introduce
27   drug discovery. Transfer learning was shown to be success-           additional error to the model. We are currently evaluating
28   ful for our approach, even when only a few known ligands             the prospective practical applicability of the new design
29   were used for model fine-tuning. Although only a small               approach in hit- and lead-finding projects, contributing to
30   number of representative molecules were chosen from the              exploring the opportunities and limitations of automated
31   set of TRPM8 antagonists, the model generated molecules              drug discovery.[20]
32   that lay within the chemical space of all TRPM8 antagonists,
33   not only the ones used to train the model. In several cases,
34   the generated molecules combine motifs from multiple                 Conflict of Interest
35   known TRPM8 inhibitors. The model introduced several
36   chemical modifications into these new compounds that                 P. S. and G. S. declare a potential financial conflict of interest
37   could be useful for hit-to-lead optimization.                        in their role as life–science industry consultants and
38        The application of the RNN model to fragment-growing            cofounders of inSili.com GmbH, Zurich.
39   could be useful in several situations. We demonstrated the
40   usefulness of our model by on-the-fly generating a library
41   of molecules containing a key fragment binding to                    Acknowledgements
42   thrombin. Importantly, this generative de novo design
43   approach does not require extensive similarity searching or          We thank the modlab research group at ETH Zurich for
44   external scoring. The new molecular structures are gener-            inspiring discussions and support. This research was
45   ated instantly, which might be attractive for real-time in situ      financially supported by the Swiss National Science Founda-
46   molecular modeling.                                                  tion (grant no. 200021_157190), and a ThinkSwiss Research
47        Our generative model itself contains fewer parameters           Scholarship to A.G.
48   than existing models, while achieving the same or improved
49   percentage of valid molecules. Smaller models are often              Note: Several references point to non–peer–reviewed texts
50   preferable to larger ones in deep learning because they              and preprints. These partly inspired this present work and
51   have a reduced risk of overfitting. Indeed, our model shows          are cited to account for the actuality of the topic of this
52   little tendency of overfitting, even when trained for many           article.
53   epochs on low amounts of data.
54        This present approach does not strictly require an
55   external scoring function for fine-tuning the parameters of
56   the model. Instead, we optimize the parameters directly


                                © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim       Mol. Inf. 2018, 37, 1700111       (8 of 9) 1700111
                                                                                                                                                          18681751, 2018, 1-2, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/minf.201700111 by Iraq Hinari NPL, Wiley Online Library on [15/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
     Full Paper                                                     www.molinf.com

 1   References                                                                    [9] R. Gmez–Bombarelli, D. Duvenaud, J. Miguel Hernndez-
 2                                                                                     Lobato, J. Aguilera-Iparraguirre, T. D. Hirzel, R. P. Adams, A.
 3   [1] a) C. Lipinski, A. Hopkins, Nature 2004, 432, 855–861; b) G.                  Aspuru-Guzik, Automatic Chemical Design Using a Data-driven
         Schneider, U. Fechner, Nat. Rev. Drug Discov. 2005, 4, 649–663;               Continuous Representation of Molecules, arXiv:1610.02415,
 4
         c) H. J. Verheij, Mol. Divers. 2006, 10, 377–388; d) J. L. Reymond,           2016.
 5                                                                               [10] M. H. S. Segler, T. Kogej, C. Tyrchan, M. P. Waller, Generating
         Acc. Chem. Res. 2015, 48, 722–730.
 6                                                                                     Focussed Molecule Libraries for Drug Discovery with Recurrent
     [2] a) Y. LeCun, Y. Bengio, G. Hinton, Nature 2015, 521, 436–444;
 7       b) S. Ekins, Pharm. Res. 2016, 33, 2594–2603.; c) E. Gawehn, J. A.            Neural Networks, arXiv:1701.01329, 2017.
 8       Hiss, G. Schneider, Mol. Inf. 2016, 35, 3–14; d) I. I. Baskin, D.       [11] E. J. Bjerrum, R. Threlfall, Molecular Generation with Recurrent
 9       Winkler, I. V. Tetko, Expert Opin. Drug Discov. 2016, 11, 785–795.            Neural Networks (RNN, arXiv:1705.04612, 2017.
10   [3] A. Veliz-Cuba, H. Z. Shouval, K. Josić, Z. P. Kilpatrick, J. Comput.   [12] M. E. Taylor, P. Stone, J. Machine Learning Res. 2009, 10, 1633–
         Neurosci. 2015, 39, 235–254.                                                  1685.
11
     [4] Y. Wu, M. Schuster, Z. Chen, Q. V. Le, M. Norouzi, W. Macherey,         [13] M. Olivecrona, T. Blaschke, O. Engkvist, H. Chen, J. Cheminform.
12                                                                                     2017, 9, 48.
         M. Krikun, Y. Cao, Q. Gao, K. Macherey, J. Klingner, A. Shah, M.
13                                                                               [14] J. Wang, L. Zhang, Q. Guo, Z. Yi, IEEE Trans. Neural Netw. Learn.
         Johnson, X. Liu, Ł. Kaiser, S. Gouws, Y. Kato, T. Kudo, H. Kazawa,
14       K. Stevens, G. Kurian, N. Patil, W. Wang, C. Young, J. Smith, J.              Syst. 2017, doi: 10.1109/TNNLS.2017.2677968.
15       Riesa, A. Rudnick, O. Vinyals, G. Corrado, M. Hughes, J. Dean,          [15] P. Reverdy, N. E. Leonard, IEEE Trans. Autom. Sci. Eng. 2016, 13,
16       Google’s Neural Machine Translation System: Bridging the Gap                  54–67.
         between Human and Machine Translation, arXiv:1609.08144,                [16] J. P. Hughes, S. Rees, S. B. Kalindjian, K. L. Philpott, Br. J.
17
         2016.                                                                         Pharmacol. 2011, 162, 1239–1249.
18
     [5] Y. C. Subakan, P. Smaragdis, Diagonal RNNs in Symbolic Music            [17] M. Mathea, W. Klingspohn, K. Baumann, Mol. Inf. 2016, 35, 160–
19                                                                                     180.
         Modeling, in: EEE Workshop on Applications of Signal Processing
20       to Audio and Acoustics (WASPAA) 2017, arXiv:1704.05420, 2017.           [18] D. A. Erlanson, S. W. Fesik, R. E. Hubbard, W. Jahnke, H. Jhoti,
21   [6] S. Hochreiter, J. Schmidhuber, Neural Comput. 1997, 9, 1735–                  Nat. Rev. Drug Discov. 2016, 15, 605–619.
22       1780.                                                                   [19] J. Strzebecher, H. Vieweg, P. Wikstrçm, D. Turk, W. Bode, Biol.
23   [7] a) J. Lanchantin, R. Singh, B. Wang, Y. Qi, Pac. Symp. Biocomput.             Chem. Hoppe Seyler 1992, 373, 491–496.
         2016, 22, 254–265; b) X. L. Liu, C. A. Xueliang, L. Liu, Deep           [20] P. Schneider, G. Schneider, J. Med. Chem. 2016, 59, 4077–4086.
24
25       Recurrent Neural Network for Protein Function Prediction from
         Sequence, bioRxiv 2017, doi.org/10.1101/103994.                                                                    Received: August 29, 2017
26
     [8] A. Lusci, G. Pollastri, P. Baldi, J. Chem. Inf. Model. 2013, 53,                                                  Accepted: October 16, 2017
27       1563–1575.                                                                                             Published online on November 2, 2017
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56


                                    © 2018 Wiley-VCH Verlag GmbH & Co. KGaA, Weinheim           Mol. Inf. 2018, 37, 1700111        (9 of 9) 1700111
