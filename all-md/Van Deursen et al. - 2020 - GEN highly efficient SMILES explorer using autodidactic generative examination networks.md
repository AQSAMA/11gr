van Deursen et al. J Cheminform    (2020) 12:22
https://doi.org/10.1186/s13321-020-00425-8                                                                Journal of Cheminformatics


 RESEARCH ARTICLE                                                                                                                                             Open Access

GEN: highly efficient SMILES explorer using
autodidactic generative examination networks
Ruud van Deursen1*, Peter Ertl2, Igor V. Tetko3,4 and Guillaume Godin1*


  Abstract
  Recurrent neural networks have been widely used to generate millions of de novo molecules in defined chemical
  spaces. Reported deep generative models are exclusively based on LSTM and/or GRU units and frequently trained
  using canonical SMILES. In this study, we introduce Generative Examination Networks (GEN) as a new approach to
  train deep generative networks for SMILES generation. In our GENs, we have used an architecture based on multiple
  concatenated bidirectional RNN units to enhance the validity of generated SMILES. GENs autonomously learn the
  target space in a few epochs and are stopped early using an independent online examination mechanism, measur-
  ing the quality of the generated set. Herein we have used online statistical quality control (SQC) on the percentage of
  valid molecular SMILES as examination measure to select the earliest available stable model weights. Very high levels
  of valid SMILES (95–98%) can be generated using multiple parallel encoding layers in combination with SMILES aug-
  mentation using unrestricted SMILES randomization. Our trained models combine an excellent novelty rate (85–90%)
  while generating SMILES with strong conservation of the property space (95–99%). In GENs, both the generative
  network and the examination mechanism are open to other architectures and quality criteria.
  Keywords: Autonomous learning, GEN, GAN, RNN, LSTM, GRU​, biLSTM, biGRU​, AI, SMILES, Generator, Quality control,
  SQC


Introduction                                                                                  have been emerging rapidly and have proven successful
Exploration of chemical space for the discovery of new                                        for text learning [4] and applications in drug discovery
molecules is a key challenge for the chemical commu-                                          [5]. Deep generative models based on the SMILES syn-
nity, e.g. pharmaceutical and olfactive industries [1, 2].                                    tax were reported as highly successful for the discov-
Previously, exhaustive enumeration has been introduced                                        ery of new molecules [6]. A recent publication shows
with the creation of 26 M, 1G and 1.7G molecules in the                                       that the architecture with a classical recurrent network
databases GDB11, GDB13 and GDB17, respectively [3].                                           introduces a bias to the generated space. These results
Exhaustive enumeration critically depends on knowl-                                           were confirmed in a recently published work on GDB13,
edge rules specified by chemists to restrict the combi-                                       showing that about 68% of GDB-13 [3] was reproduced
natorial explosion of possible molecules. Consequently,                                       using a deep generative model [7]. SMILES [8] is a very
exhaustive enumeration may generate a realistic but                                           simple text representation of molecules. It is “readable”
more biased chemical space. More recently, AI methods                                         by chemists and is quickly translated into molecules
                                                                                              with RDKit [9] or other cheminformatics toolkits. Other
                                                                                              1D string encoders like InChI [10] or DeepSmiles [11]
                                                                                              were reported with lower performance in deep genera-
*Correspondence: ruud.van.deursen@firmenich.com; guillaume.                                   tive models [3, 12]. Since 2016, SMILES-based machine-
godin@firmenich.com
1
                                                                                              learned methods are used to produce de novo molecules.
  Firmenich SA, Research and Development, Rue des Jeunes 1, Les
Acacias, 1227 Geneva, Switzerland
                                                                                              These methods include Variational AutoEncoders (VAEs)
Full list of author information is available at the end of the article


                                            © The Author(s) 2020. This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing,
                                            adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and
                                            the source, provide a link to the Creative Commons licence, and indicate if changes were made. The images or other third party material
                                            in this article are included in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If material
                                            is not included in the article’s Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the
                                            permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit http://creat​iveco​
                                            mmons​.org/licen​ses/by/4.0/. The Creative Commons Public Domain Dedication waiver (http://creat​iveco​mmons​.org/publi​cdoma​in/
                                            zero/1.0/) applies to the data made available in this article, unless otherwise stated in a credit line to the data.
van Deursen et al. J Cheminform   (2020) 12:22                                                                     Page 2 of 14




[12], Recurrent Neural Network (RNN) [6, 13–15], Gen-           were either converted to the canonical form or aug-
erative Adversarial Networks (GANs) [16] and reinforce-         mented as detailed in the results. Double character atoms
ment learning (RL) [17] or generate molecules based             were replaced by single characters: The characters Cl, Br
on molecular graph representation [18] as well as other         and [nH] were modified to L, R and A, respectively. Ste-
many approaches as reviewed by [19]. Contrary to these          reochemistry was removed, replacing [C@H], [C@@H],
earlier reports, we demonstrate herein that text learn-         [C@@] and [C@] by C as well as removing the charac-
ing on SMILES is highly efficient to explore the train-         ters/and\ used for double bond stereochemistry. The
ing space with a high degree of novelty. Herein we have         molecules were tokenized by making an inventory of
modified a previously reported algorithm [6] and use            observed characters followed by decoding the molecules.
bidirectional RNN layers for better generation results.         The generated text corpus was converted to a training set
The neural network of the generator is subsequently con-        pairing the next available characters (labels) to the pre-
verted into a generative examination network (GEN). In          viously observed sentence, which were presented as one-
GENs, the deep generative models autonomously learn             hot encoded feature matrices to the network.
to write valid molecular SMILES. GENs are thus free
to extract text-based rules to reconstruct the chemical         Architecture
space without being subjected to expert constraints. Dur-       Modeling was performed using the open source librar-
ing training of the models, the learning progress of the        ies Tensorflow [28] and Keras [29]. The method was
generators is periodically examined using an independ-          programmed in Python [30] and code is freely available
ent online examination mechanism without feedback to            [31] under a clause-3 BSD license. Architectures used
the learning rate of the student. In this GEN we use an         for GENs were composed of an embedding biLSTM- or
online generator that applies a statistical quality control     LSTM-layer, followed by a second encoding biLSTM- or
after every training epoch, measuring the percentage of         LSTM-layer, a dropout layer (0.3) and a dense layer to
validity for a statistical set of generated SMILES. This        predict the next character in the sequence (Fig. 1). For
mechanism is an early stopping function and prevents            Architecture A and B, we also tested biGRU and GRU-
the network from overfitting [20] the training set to keep      layers for embedding and encoding. For consistency of
the highest degree of generativity. In GENs, the generator      the architecture, LSTM and GRU units were not mixed.
and examination methods are open to any other genera-           Several runs were evaluated to reduce the set of hyperpa-
tive network and examination methods, including sim-            rameters. Here we have evaluated LSTM and GRU units
ple metrics or more advanced models. Our calculations           with layer sizes of 64 and 256. The Dense layer had a size
based on the publicly available dataset PubChem [21],           equal to the number of unique characters observed in the
clearly demonstrate that the use of bidirectional layers        training set. Architectures C and D with multiple parallel
systematically improves the capability of the GEN to gen-       encoding layers were evaluated using merging by concat-
erate a vast set of new SMILES within the property space        enation, averaging or learnable weighted average (Fig. 1).
of the training set. Following excellent results of SMILES      The code for the layer of the learnable weighted average
augmentation for smaller datasets to predict physico-           can be downloaded [31].
chemical properties [22–24] and generators [25], we have
used SMILES augmentation to increase both the number            Training of architecture with on‑line statistical quality
and diversity of SMILES in the training set.                    control
                                                                It is widely known that LSTM is based on conservative
Methods                                                         long-range memory. Architectures A and B produced
Preparation of datasets and encoding                            mostly canonical SMILES (> 92%) when trained with a
The PubChem database was downloaded in March 2019               set of canonical SMILES [32]. In order to improve the
as SDF. The canonical SMILES string PUBCHEM_OPEN-               explorative nature of the GENs, we used a set of ran-
EYE_CAN_SMILES was extracted, split into fragments              domized SMILES with varying levels of augmenta-
and converted into canonical SMILES using RDKit ver-            tion. Early stopping was used to avoid overfitting and
sion 2019.03.3 [9, 26]. Only organic molecules, i.e. those      memorization of the training set [20]. In neural net-
that contain at least one carbon and all other atoms are        works based on Keras, early stopping is applied using
a subset of {H, B, C, N, O, F, S, Cl, Br or I} were retained.   Callback functions (keras.callbacks.Callbacks). In our
The remaining organic SMILES were de-duplicated to              workflow (Fig. 2), we have modified the existing Ear-
produce a set of unique SMILES. From this dataset, we           lyStopping function to generate a small sample of gen-
extracted a representative set of 225k fragment-sized           erated SMILES to measure the number of valid SMILES
molecules typically explored in the pharmaceutical and          at every epoch [33]. On training start, the Callback
olfactive industries [6, 27]. Prior to training, the SMILES     function was parameterized with a target percentage,
van Deursen et al. J Cheminform       (2020) 12:22                                                                                             Page 3 of 14




 Fig. 1 Tested architecture for SMILES generation. Architecture with two consecutive biLSTM layers used for deep-generative models for SMILES
 generation. a Original architecture with two consecutive LSTM layers, followed by a Dense output layer to predict the next character. b Modified
 architecture with two consecutive bidirectional LSTM layers. c Advanced architecture with one embedding biLSTM layers followed by multiple
 parallel bidirectional encoding layers and a merging layer (concatenated, averaged or learnable average). d Advanced architecture using
 parallel-concatenated architectures with multiplication of embedding and encoding layers. These layers are merge by concatenation, averaging or
 learnable weighted average




 Fig. 2 Modeling workflow used for every architecture/hyperparameter search. The autodidactic generator models learn independently a
 probability for the next logical character. At every epoch, i.e. online the generator generates a statistical sample of 300 SMILES Strings with are
 examined using statistical quality control as examination criteria. Upon completion of the training, the earliest stable model that satisfies the quality
 criteria is selected and evaluated based on a generated sample
van Deursen et al. J Cheminform   (2020) 12:22                                                             Page 4 of 14




e.g. 97%, along with the sample size (Nsample = 300).       compared using the number of rotatable bonds, frac-
Optionally, the size of the population (Npop) was           tion of cyclic, conjugated or aromatic atoms; A compar-
specified in the callback method. If no value Npop was      ison on elemental composition was performed based

very large i.e. Npop ≫ Nsample. Based on the specified
specified, the size of the population is assumed to be      on fractions of carbon, nitrogen or oxygen atoms in the
                                                            molecules. All distributions are displayed in Fig. 3 and
parameters, the upper and lower margins were com-           the percentage match for the distributions of the gener-
puted using a 95% confidence interval (CI) [34]. The        ated space A and training space B was computed using
callback function stopped training early, if the trained    the continuous Tanimoto coefficient T(A,B) Eq. 1 [36].
model showed stable generation results within the 95%                                 
                                                                                          Ai Bi
CI for 10 consecutive epochs to exclude incidental               T (A, B) =  2 i 2                   × 100%    (1)
bad results (variable patience) [35]. The EarlyStopping                        i Ai +   i Bi −  i Ai Bi
counter was reset if the percentage of valid structures
                                                            The Jensen-Shannon divergence JSD(A,B) between the
fell below the lower margin of the computed stabil-
                                                            normalized distributions A and B was computed apply-
ity interval. Upon completion of training, the earliest
                                                            ing Eq. 2: [37, 38].
available model was selected and used to generate 2k
SMILES strings for evaluation. All evaluations were
                                                                                                            
performed using three independently trained models
                                                                                   �                 �
                                                                 JSD(A, B) = H         ai d i  −    ai Hd i 
and reported as average ± standard deviation. To have                               d∈{A,B}          d∈{A,B}
an objective assessment of quality, SMILES with easy-                                                              (2)
detectable errors, i.e. a mismatch for ring and branch
closure characters, were included in the evaluation.
                                                            Novelty analysis
Percentage of valid molecules, uniqueness and training
                                                            For architectures A (LSTM–LSTM 256/256), B (biL-
compounds
                                                            STM–biLSTM 256/256) and C (biLSTM–biLSTM
For all generated molecules, the molecules were con-        256/256 with 4 concatenated encoding layers), 200 sets
sidered as valid if they were successfully converted to     of 10 k molecules were generated to create a total of 2M
an InChIKey using RDKit [9, 10]. The percentage of          SMILES strings for each model. Every set of 10k mole-
valid molecules, Validity%, was measured as the ratio       cules was considered a time point t in the analysis. For
of the number of valid molecules to the number of gen-      every set, all molecules were compared against all previ-
erated SMILES. All valid molecules were reduced to          ously generated molecules and duplicates with the same
unique compounds. The uniqueness, Uniqueness%, was          InChIKey were excluded. The percentage of new mole-
expressed as a number of unique molecules divided by        cules was subsequently expressed as number of new mol-
the number of valid molecules. The percentage of known      ecules divided by the number of valid molecules (Fig. 4a).
training compound, Training%, was computing dividing        All unique molecules were summed over time (Fig. 4b).
the number of generated SMILES known in the training        An overall percentage of efficiency was expressed as
set, by the number of unique SMILES.                        number of valid unique molecules divided by the number
                                                            of generated SMILES strings (Fig. 4b). The novelty was
                                                            also analyzed by number of heavy atoms (Fig. 5).
Property distributions and percentage match
For the model with architecture C (biLSTM–biLSTM            Size analysis of the training set
256/256 with four concatenated encoding layers), 200        The impact of the size of the training set on the GENs
sets of 10k molecules were generated to create 2M mol-      was evaluated using random fragments subsets from
ecules. For three sets of 10 k molecules at the beginning   PubChem [21], Zinc15 [39] and ChEMBL24 [40]. We
(early) and end (late) of generation process, we calcu-     have evaluated the sizes 225k, 45k and 9k with a random
lated property distributions for a set of 12 properties     SMILES augmentation of five SMILES per molecule. The
and compared to the property distributions of the train-    augmented smiles were deduplicated and the number of
ing set (Fig. 3). Four classes of properties have been      real augmentations may vary for each dataset. The data-
evaluated: A size comparison was performed using            sets for ChEMBL and Zinc were subjected to the data
SMILES length (measured as number of characters),           preparation as described earlier for PubChem. The data-
heavy atom count (HAC, counting all non-hydrogen            sets were evaluated using architecture C with a biLSTM
atoms) and molecular weight; Polarity was evaluated         embedding layer of size 128 and 4 concatenated paral-
using LogP and TPSA; Topological properties were            lel biLSTM encoding layers of size 64. The datasets for
van Deursen et al. J Cheminform      (2020) 12:22                                                                                          Page 5 of 14




 Fig. 3 Property distributions for analyzed properties including size, topology, polarity and atom compositions. The data are shown for the training
 set (blue), early generation (orange) and late generation (green). The observed property shifts are due to the saturation for generation of molecules
 with smaller sizes (see also Fig. 4)
van Deursen et al. J Cheminform     (2020) 12:22                                                                                      Page 6 of 14




 Fig. 4 Global novelty analysis. For all sets of 2M generated compounds, the dataset has been split into 10k time points. a Plot showing the
 percentage of molecules at every time point t. b Cumulated number of unique molecules generated during the process. The final values for the
 three tested architectures are 1470,543 (73.5% efficiency) for LSTM–LSTM, 1566,535 (78.3% efficiency) for biLSTM–biLSTM and 1602,018 (80.1%
 efficiency) for biLSTM–biLSTM with 4 parallel-concatenated encoding layers




 Fig. 5 Novelty analysis by atom count. The winning architecture is highlighted in bold (See “Methods”)
van Deursen et al. J Cheminform               (2020) 12:22                                                                                           Page 7 of 14




ChEMBL and Zinc are available with the download of the                                with LSTM or biLSTM layers. These architectures were
source code [31].                                                                     discontinued in this study.
                                                                                        We extended our analysis to all four architectures
Results                                                                               A–D, followed by an evaluation using the same qual-
We evaluated the performance of LSTM and GRU layers                                   ity metrics (Table 2). Several important results were
on architectures A and B (Table 1). For both architec-                                observed. Firstly, the increase of the layer size in archi-
tures, the use of LSTM units led to higher percentages of                             tecture A and B led to a lower and more stable num-
valid SMILES strings and generated a very high percent-                               ber of epochs needed to complete training. The use
age of valid SMILES (97%). All other computed metrics,                                of larger RNN layers did not significantly improve the
i.e. percentage uniqueness and percentage training com-                               generative performance of the model. Indeed, the prop-
pounds, showed only minor fluctuations between the                                    erty match between the distributions of the generated
tested architectures. The use of GRU and biGRU layers                                 set and the training set remained stable at 98% and 94%
consistently showed weaker results than architectures                                 for SMILES length and HAC, respectively. Secondly,
                                                                                      parallelization of the encoding layers (architecture C)



Table 1 Comparison architecture A and B and comparing LSTM to GRU​
Architecture              Layer size          Best model epoch#        Validity%     Uniqueness%         Training%         Length match %a       HAC match %b

A: LSTM–LSTM              256/256             12, 17, 20               96.7 ± 0.4     99.9 ± 0.1          15.0 ± 0.7       98.2 ± 0.9            94.0 ± 1.8
A: GRU–GRU​               256/256             15, 15, 15               91.8 ± 0.7     99.9 ± 0.1          12.6 ± 0.8       98.3 ± 0.4            94.6 ± 1.3
B: biLSTM–biLSTM          256/256             6, 7, 10                 97.1 ± 0.4     99.9 ± 0.1          13.1 ± 0.5       98.2 ± 0.6            93.9 ± 0.8
B: biGRU–biGRU​           256/256             11, 11, 11               95.6 ± 0.6     99.9 ± 0.1          15.0 ± 0.5       98.3 ± 0.3            93.1 ± 1.4
a
    Length match for SMILES length distributions of the training set and generated set (See “Methods”)
b
    HAC match for the atom count distributions of the generated set and training set (See “Methods”)



Table 2 Comparison architectures A, B, C and D
Architecture        Merge mode        Layer count Layer size Best model              Validity% Uniqueness%             Training% Length           HAC match%b
                                                             epoch#                                                              match%a

A: LSTM–LSTM –                        1/1                  64/64     54, 72, 63      95.4 ± 0.4    99.9 ± 0.1          12.0 ± 0.9   98.2 ± 0.3    94.0 ± 0.9
B: biLSTM–biL- –                      1/1                  64/64     20, 22, 28      96.5 ± 0.5    99.9 ± 0.1          12.5 ± 0.9   97.9 ± 0.5    94.9 ± 0.8
  STM
A: LSTM–LSTM –                        1/1                  256/256   17, 17, 20      96.7 ± 0.4    99.9 ± 0.1          15.0 ± 0.7   98.2 ± 0.9    94.0 ± 1.8
B: biLSTM–biL- –                      1/1                  256/256   6, 7, 10        97.1 ± 0.4    99.9 ± 0.1          13.1 ± 0.5   98.2 +/0.6    93.9 ± 0. 8
  STM
C: biLSTM–biL-      Concatenated      1/4                  64/64     10, 14, 16       97.0 ± 0.3   99.9 ± 0.0          11.9 ± 0.6   98.5 ± 0.3    97.4 ± 0.5
  STM
C: biLSTM–          Average           1/4                  64/64     11, 15, 15      97.2 ± 0.3    99.9 ± 0.1          12.5 ± 0.3   98.6 ± 0.2    96.1 ± 0.7
  biLSTM
C: biLSTM–          Learnable         1/4                  64/64     15, 17, 23      97.6 ± 0.2    99.9 ± 0.0          14.6 ± 0.2   97.4 ± 0.4    94.8 ± 1.2
  biLSTM              average
D: biLSTM–          Concatenated 4/4                       64/64     11, 11, 9       96.9 ± 0.3    99.9 ± 0.0          14.4 ± 0.5   97.4 ± 0.2    95.6 ± 1.2
  biLSTM
D: biLSTM–          Average           4/4                  64/64     15, 17, 14      96.7 ± 0.1    99.9 ± 0.0          11.9 ± 0.2   98.1 ± 0.5    95.3 ± 1.1
  biLSTM
D: biLSTM–          Learnable         4/4                  64/64     12, 25, 18      95.6 ± 0.1    99.9 ± 0.0          10.4 ± 0.5   98.0 ± 0.2    96.2 ± 0.6
  biLSTM              average
Influence of bidirectionality
    LSTM–LSTM       Concatenated 1/4                       64/64     20,17,31        96.8 ± 0.4    99.9 ± 0.1          13.4 ± 0.5   97.6 ± 0.8    94.8 ± 1.3
    biLSTM-         Concatenated 1/4                       64/64     9, 14, 9        97.1 ± 0.3    99.9 ± 0.1          13.2 ± 0.5   97.7 ± 0.9    95.5 ± 1.4
      LSTM
Best architecture is highlighted in italics
a
    Length match for SMILES length distributions of the training set and generated set (See “Methods”)
b
    HAC match for the atom count distributions of the generated set and training set (See “Methods”)
van Deursen et al. J Cheminform             (2020) 12:22                                                                                    Page 8 of 14




provided a very good coverage of chemical space by                                    (HAC +1.9%). In conclusion, architecture C, a model
generating a large number of new molecules. In par-                                   based on a single bidirectional embedding layer followed
ticular, merging by concatenation improved the per-                                   by multiple concatenated bidirectional encoding layers,
formance of the generative model. The match between                                   provided the best performance (in italics in Table 2).
the property distributions for SMILES length and HAC                                    Lastly, we evaluated the influence of the number
improved to 98.5% and 97.4%, respectively. Merging by                                 of parallel-concatenated layers in architecture C (see
averaging or a learnable weighted average moderately                                  Table 3). Increasing the number of parallel encoding lay-
improved the results of the HAC match by 0.8–1.5%                                     ers reduced the number of epochs required to converge
compared to the architecture B. These results suggest                                 the generator. Parallelization simultaneously improved
that merging by concatenation is preferred.                                           the ability of the generator to reproduce the property dis-
   Thirdly, architecture D with parallel embedding-encod-                             tribution of the training space. However, after reaching
ing layers (architecture D) displayed moderately inferior                             a plateau (at 4–5 layers) the introduction of new paral-
results in comparison with architecture C (HAC−1.9%).                                 lel layers did not further improve the model. Eventually a
However, the results were still moderately better than for                            performance drop can be observed.
architecture B (HAC +1.5%), suggesting the use of mul-                                  Overall, the best results were achieved with architec-
tiple parallel encoding layers is beneficial to train a stable                        ture C using one biLSTM embedding layer and 4 paral-
generator. These results also suggested that a single bidi-                           lel concatenated biLSTM encoding layers. Using this
rectional embedding layer was sufficient to describe the                              architecture, an augmentation study was performed.
SMILES strings in the training space.                                                 Augmentation was done offline prior to training the net-
   We have also tested two alternative architectures to bet-                          work. Randomized SMILES were generated using RDKit
ter understand the importance of the bidirectional nature                             by setting option doRandom = True, which was recently
of the embedding and encoding layers (Table 2, last two                               introduced to improve regression and classification mod-
lines). Modification of the embedding layer from LSTM                                 els for physico-chemical properties [22, 23]. As expected,
to biLSTM significantly reduces the number of epochs                                  the augmentation improved the percentage of generated
needed to obtain a stable generator. Indeed, when com-                                valid SMILES while lowering the number of training
paring the architectures LSTM–LSTM and biLSTM–biL-                                    epochs. The performed analysis indicated that a four-
STM (Table 2, last two lines), the number of epochs was                               fold augmentation provided the optimal result (Table 4).
decreased by half, from an average of 23 to 12 epochs.                                Additional augmentations only moderately improved the
Introduction of bidirectional encoding layers improved the                            capability of the model to better reproduce the property
ability of the model to better reproduce the training space                           space of the training set.


Table 3 Optimal number of parallel encoding layers in architecture C
Architecture         Merge mode # Layers Layer sizes Best model                     Validity% Uniqueness% Training% Length                HAC Match%b
                                                     epoch#                                                         match%a

B: biLSTM–biL-       –                1/1         64/64          20, 22, 28          97.1 ± 0.4   99.9 ± 0.1   13.1 ± 0.5   98.2 ± 0. 6   93.9 ± 0. 8
  STM
C: biLSTM–biL-       Concatenated 1/2             64/64          19, 19, 19          97.8 ± 0.4   99.9 ± 0.1   12.5 ± 0.4   97.3 ± 0.4    96.1 ± 0.1
  STM
C: biLSTM–biL-       Concatenated 1/3             64/64          12, 12, 12          97.2 ± 0.2   99.9 ± 0.0   12.2 ± 0.4   98.6 ± 0.3    96.9 ± 0.8
  STM
C: biLSTM–biL-       Concatenated 1/4             64/64          10, 14, 16          97.0 ± 0.3   99.9 ± 0.0   11.9 ± 0.6   98.5 ± 0.3    97.4 ± 0.5
  STM
C: biLSTM–biL-       Concatenated 1/5             64/64                       8      95.9 ± 0.3   99.9 ± 0.0   13.5 ± 1.0   97.6 ± 0.2    97.2 ± 0.3
  STM
C: biLSTM–biL-       Concatenated 1/6             64/64                       8      95.9 ± 0.2   99.9 ± 0.1   10.1 ± 0.4   96.3 ± 0.3    93.9 ± 0.7
  STM
C: biLSTM–biL-       Concatenated 1/7             64/64                       7      96.8 ± 0.4   99.9 ± 0.0   14.0 ± 1.0   97.6 ± 0.6    95.9 ± 0.5
  STM
C: biLSTM–biL-       Concatenated 1/8             64/64          6, 6, 6             96.2 ± 0.7   99.9 ± 0.0   13.6 ± 0.1   98.0 ± 0.7    94.8 ± 0.8
  STM
C: biLSTM–biL-       Concatenated 1/16            64/64          5, 5, 5             95.9 ± 0.3   99.9 ± 0.0   13.5 ± 1.0   96.6 ± 0.7    93.1 ± 0.7
  STM
a
    Length match for SMILES length distributions of the training set and generated set (See “Methods”)
b
    HAC match for the atom count distributions of the generated set and training set (See “Methods”)
van Deursen et al. J Cheminform            (2020) 12:22                                                                                         Page 9 of 14




Table 4 Augmentation effect on architecture C biLSTM–biLSTM with layer sizes 64/64 and 4 concatenated encoding
layers
Smiles                Augm.      Best model epoch#               Validity%      Uniqueness%              Training%          Length match%a   HAC match%b

Canonical             1          9, 9, 7                         96.6 ± 0.5      99.9 ± 0.1              16.2 ± 1.5         93.3 ± 0.3       92.0 ± 0.5
Random                1          10, 14, 16                      97.0 ± 0.3      99.9 ± 0.0              11.9 ± 0.6         98.5 ± 0.3       97.4 ± 0.5
Random                2          5, 5, 5                         97.3 ± 0.1      99.9 ± 0.0              13.9 ± 0.5         97.7 ± 0.4       94.5 ± 0.8
Random                3          4, 6, 4                         97.9 ± 0.3      99.9 ± 0.0              13.6 ± 0.5         98.8 ± 0.1       96.5 ± 0.2
Random                 4         4, 3, 4                         98.2 ± 0.4      99.9 ± 0.0              11.6 ± 0.5         98.8 ± 0.3       97.1 ± 0.2
Random                5          4, 4, 4                         98.3 ± 0.3      99.9 ± 0.0              11.2 ± 0.5         97.3 ± 0.7       96.6 ± 0.3
Random                10         4, 4, 4                         98.3 ± 0.3      99.9 ± 0.0              14.2 ± 0.5         98.4 ± 0.4       98.2 ± 0.5
a
    Length match for SMILES length distributions of the training set and generated set (See “Methods”)
b
    HAC match for the atom count distributions of the generated set and training set (See “Methods”)



  After selection of the best architecture (C/BiLSTM–                                 the created SMILES were stable after 2M generated
BiLSTM/256-256/4 concatenated), we generated 2M                                       SMILES (Table 5).
SMILES strings. We computed 12 molecular proper-                                         We have also analyzed the ability of the models to
ties (See “Methods”) at the beginning and end of the                                  generate new molecules. For all datasets, the number of
generation process. The computed distributions were                                   new molecules decreases slowly over time. The novelty
compared to the distributions of the training space                                   rates after generating 2 M compounds are 66.3, 73.3%
(Fig. 3). The distributions for the generated sets show                               and 75.4% for architectures A (LSTM–LSTM 256/256),
a strong match to the distributions of the training set.                              B (biLSTM–biLSTM 256/256) and C (biLSTM–biLSTM
As expected, we observed a shift for all distributions                                256/256 1/4), respectively. We observed further that the
correlated to molecular size. This observation suggests                               novelty rate for architecture A was systematically lower
that the generator starts to saturate the chemical space                              than the novelty rate for architectures B and C. These
of smaller molecules with increasing number of gener-                                 results suggest that the use of bidirectional LSTM units
ated molecules. Indeed, the distributions of molecules                                is beneficial to maintain a high degree of generativity for
with sizes 5 and 6 were close to 0 after generation of                                the trained model. We also evaluated the total number
250k and 1M SMILES, respectively. The reduced error                                   of generated molecules over time (Fig. 4b). The genera-
observed for the Jensen-Shannon divergence on all dis-                                tion efficiency of the model was as percentage of valid
tributions suggested that the property distributions of                               unique molecules. After 2M, architecture A with two

Table 5 Percentage match measured as continuous Tanimoto (Tan; Eq. 1) or Jensen-Shannon Divergence (JSD; Eq. 2)
between the distributions of the training space and generated compounds at early (10k) and late stage (2M) generation
                                                   Tan 10k                         Tan 2M                             JSD 10k                 JSD 2M

Size:
    SMILES length                                   94.1 ± 0.4                     84.6 ± 0.1                         0.170 ± 0.004            0.252 ± 0.000
    Heavy atom count (HAC)                          98.8 ± 0.2                     94.1 ± 0.1                         0.058 ± 0.004            0.142 ± 0.000
    Molecular Weight (MW)                           97.4 ± 0.2                     92.7 ± 0.1                         0.124 ± 0.002            0.187 ± 0.000
Polarity:
    logP                                            99.6 ± 0.0                     99.1 ± 0.0                         0.042 ± 0.002            0.055 ± 0.001
    TPSA                                            99.6 ± 0.1                     95.7 ± 0.1                         0.044 ± 0.001            0.097 ± 0.000
Topology:
    Rotatable bond count                            99.5 ± 0.1                     96.5 ± 0.0                         0.042 ± 0.002            0.099 ± 0.001
    Fraction cyclic                                 99.2 ± 0.2                     95.6 ± 0.1                         0.051 ± 0.002            0.106 ± 0.000
    Fraction conjugated                             99.6 ± 0.1                     99.7 ± 0.1                         0.047 ± 0.003            0.084 ± 0.000
    Fraction aromatic                               99.7 ± 0.1                     99.5 ± 0.1                         0.060 ± 0.002            0.109 ± 0.001
Composition:
    Fraction carbon                                 98.6 ± 0.2                     97.0 ± 0.0                         0.061 ± 0.003            0.106 ± 0.000
    Fraction nitrogen                               99.6 ± 0.2                     96.1 ± 0.1                         0.097 ± 0.004            0.132 ± 0.000
    Fraction oxygen                                 99.4 ± 0.1                     99.4 ± 0.1                         0.050 ± 0.003            0.058 ± 0.001
van Deursen et al. J Cheminform            (2020) 12:22                                                                                           Page 10 of 14




Table 6 Impact of the training set size on GENs performance
Dataset               Augmented size          Best model epoch #         Validity%      Uniqueness%      Training%       Length match%b         HAC match%c
and evaluated         with real ­factora
size

PubChem225k
    9k                    54,624 (4.8)        10, 10, 10                 81.3 ± 0.9      100.0 ± 0.0       0.3 ± 0.1     97.7 ± 0.0             90.5 ± 0.0
    45k                  218,124 (4.8)        5, 5, 5                    95.6 ± 0.7       99.9 ± 0.1       2.6 ± 0.5     99.0 ± 0.0             94.7 ± 0.0
    225k               1088,864 (4.8)         4, 4, 4                    98.3 ± 0.3       99.9 ± 0.0     11.2 ± 0.5      97.3 ± 0.7             96.6 ± 0.3
Chembl24
    9k                    35,928 (4.0)        44, 43, 45                 74.2 ± 1.9       99.0 ± 0.2       0.2 ± 0.2     81.9 ± 5.4             95.9 ± 1.0
    45k                  179,888 (4.0)        5, 6, 5                    91.9 ± 1.9      100.0 ± 0.0       0.2 ± 0.1     90.6 ± 2.8             97.6 ± 1.4
    225k                 896,214 (4.0)        9, 6, 6                    94.6 ± 0.1      100.0 ± 0.0       1.4 ± 0.3     88.4 ± 1.6             98.1 ± 0.6
Zinc15
    9k                    32,546 (3.6)        24, 21, 21                 77.2 ± 1.0      100.0 ± 0.0       0.0 ± 0.0     82.2 ± 3.3             91.2 ± 1.1
    45k                  163,929 (3.6)        10, 7, 11                  90.4 ± 1.1      100.0 ± 0.0       0.1 ± 0.1     87.6 ± 1.2             92.6 ± 1.1
    225k                 820,747 (3.6)        4, 6, 6                    95.2 ± 0.3      100.0 ± 0.0       0.3 ± 0.1     90.4 ± 1.2             93.5 ± 1.2
a
    Size of the augmented dataset after 5 random attempts per SMILES and de-duplication to unique SMILES. Real augmentation factor varies depending on dataset
b
    Length match for SMILES length distributions of the training set and generated set (See “Methods”)
c
    HAC match for the atom count distributions of the generated set and training set (See “Methods”)




consecutive LSTM–LSTM produced 1470,543 unique                                        datasets was expected and can be explained by the fact
molecules with an efficiency of 73.5%. Architectures B                                that we used a focused library for the PubChem data-
and C with bidirectional embedding and encoding layers                                set while the training sets of ChEMBL and Zinc were
have generated 1566,535 (78.5% efficiency) and 1602,018                               selected by chance. Measures for other properties are rel-
(80.1% efficiency) unique molecules, respectively. The                                atively stable with increasing size. These results confirm
use of bidirectional layers was thus highly beneficial to                             the hypothesis that a large training set is beneficial to
improve the efficiency of the generation process.                                     learn the SMILES alphabet and grammar of the training
  As expected, the novelty decreased over time as a                                   data. Large datasets also significantly shortened the num-
result of saturation of the chemical space and gradually                              ber of epochs needed to train a GEN. Examples of gener-
moves from smaller to larger molecules (Fig. 5). Addi-                                ated molecules for the models trained with ChEMBL 24
tionally, the results for the novelty rate showed a subtle                            and Zinc15 are displayed in Fig. 6a, b, respectively. The
shift when moving from architecture A to architectures                                small set of selected examples clearly demonstrates that
B and C. These results are in line with earlier observa-                              the autonomously learning generator can easily handle
tions that bidirectional RNN layers improve the perfor-                               complex SMILES and generates SMILES with a vivid
mance of the deep generative models.                                                  curiosity and open-mindedness. Consequently, the gen-
  Lastly, we measured the impact of the training set size                             erators are well equipped to explore new areas of chemi-
on the performance of the GENs. This evaluation was                                   cal space.
done to investigate whether a well-defined architecture
could autonomously learn the alphabet and grammar of                                  Discussion
the SMILES strings without the need for didactic feed-                                Our goal was to obtain powerful SMILES based molecu-
back from either a discriminator or through reinforce-                                lar generator, which can generate a high degree of valid
ment learning. In this comparison we tested models                                    novel molecules within the property space of the train-
developed with PubChem, ChEMBL 24 and Zinc15 data-                                    ing set. To obtain such a generator, we modified an ear-
sets using 9k, 45k and 225k unique molecules (Table 6).                               lier LSTM-based architecture [6]. Key modification is
The results for all datasets showed clear improve-                                    the introduction of an EarlyStopping mechanism with an
ments for the number of valid molecules and moderate                                  online generator used to perform a statistical quality con-
improvements for the percentage match of heavy atom                                   trol at every epoch. This new feature allowed us to bet-
count with increasing training set size. Indeed, the per-                             ter monitor the learning process of the generator and to
centage of valid molecules for PubChem increased from                                 apply an overfit control [20]. Using this method, we can
81.3 to 98.3%, from 74.2 to 94.6% for ChEMBL and from                                 now select the earliest stable model capable of generat-
77.2 to 95.2% for Zinc. The small differences between the                             ing a very high percentage of valid molecules. Indeed,
van Deursen et al. J Cheminform    (2020) 12:22                                                                                    Page 11 of 14




 Fig. 6 Generated SMILES strings for Selected examples from ChEMBL24 and Zinc evaluated in Table 6. a 12 molecules generated by the model
 after training with 225k randomly selected ChEMBL24 molecules. b 10 selected examples of SMILES generated after training the model with 225k
 randomly selected molecules from Zinc15
van Deursen et al. J Cheminform   (2020) 12:22                                                                  Page 12 of 14




within a few training epochs, we reached very high per-        to perform a sound evaluation. The proposed examina-
centages of valid SMILES produced by the generator             tion mechanism is based on a single generative model
(95.9–98.3%). Our analysis showed that the decision to         for SMILES string generation. Its generator mechanism
stop training early based on the percentage of valid mol-      is autonomously learning the training set and it is not
ecules, did not affect the capability of the model to gener-   influenced by the feedback from the examiner. This also
ate SMILES with a high degree of novelty. The use of this      differentiates GENs from GANs or models with rein-
EarlyStopping-mechanism may also be beneficial for use         forcement learning (RL), which both require a feedback
with RNN-based predictive models to partially freeze lay-      mechanism. Nevertheless, as demonstrated in this work,
ers from further optimization.                                 GENs achieve spectacular results on the reconstruction
   Selection of LSTM in architecture with parallel encod-      of the chemical space of the training set with a vivid curi-
ing layers, allowed us to reduce the number of hyper-          osity and open-mindedness. The latter is expected to be
parameters in the network, while maintaining a stable          the result of the GEN methodology allowing the gen-
generator with excellent generation results. We also           erator to acquire the knowledge by self-directed learn-
explored the merging of the parallel layers using concat-      ing while being independently examined and stopped as
enation, averaging or by learnable average. The results        soon as it has acquired a sound level of knowledge [20].
were clearly in favor of concatenation. A comparison             GENs are open to accommodate any neural network
between the results for architectures C and D shows that       and early-stopping mechanism and can be used for other
a single biLSTM embedding layer is sufficient to describe      modeling questions. Additionally, training can be easily
the training set.                                              continued in GENs and are thus open to transfer learning
   Using the best architecture, we tested the effect of        (TL) [45].
SMILES augmentation to further improve the ability of            If we treat SMILES as text, one can notice that SMILES
the model to generate a higher percentage of valid mol-        contain two major graph conversion challenges, ring and
ecules and/or better reconstruct the property space. Our       branch representation in 1D. They can be considered
results demonstrated that augmentation increased the           as analogs of grammar and conjugation in natural lan-
percentage of valid molecules from 97.0 to 98.3%. The          guages. However, SMILES only contain a small amount
models developed using high augmentation provided              of unique characters, i.e. chemical “words”. Based on the
nearly perfect reconstruction of the property space (97.1      excellent results we observed using GENs, we believe that
to 98.2%). Increasing augmentation affected, however,          this limiting number of words, can be deciphered very
the novelty rate in the generated molecules.                   quickly by neural networks when selecting an appropri-
   The herein introduced GENs generated SMILES strings         ate architecture. Moreover, over-training deep generative
with equal or better quality when compared to the              models will even lead to the loss of the novelty of gen-
recently published RNN-based SMILES generator [7, 14,          erated structures. The latter problem is also a classical
25, 41]. Contrary to the earlier work, GENs reached these      issue known to GANs. In our opinion, a generator should
results using a significantly smaller training sets and a      learn the domain space but at the same time it must also
small number of training epochs. Using an examination          have sufficient freedom to apply the extracted rules and
mechanism as EarlyStopping method [20] thus proves             maintain diversity of generated answers. The latter has
highly advantageous to control the training of deep gen-       been proposed by introducing the examination mecha-
erative models.                                                nism in GENs. The optimal examination mechanism in
   In a typical GAN architecture two networks compete,         GEN needs to be defined and fine-tuned on a case-by-
i.e. a Generator and a Discriminant. To our knowledge          case basis. It is important to highlight, that the inde-
the closest method to our GEN is SeqGAN [42]. Seq-             pendent quality mechanism introduced in this work does
GAN is modeling the generator as a stochastic policy.          not influence the generator. In summary, the introduced
The reward signal coming from the discriminator is             GENs are a welcome addition to recent developments in
judged on a complete sequence, and gradient is passed          artificial intelligence (AI). GEN can learn by itself and its
back to the intermediate state-action steps using Monte        ability to generalize the knowledge is checked by a quality
Carlo search. Recent introduction of the Wasserstein           test. This is very similar to IBM’s Watson [46] passing the
distance in GAN (WGAN) improves the generator [43,             physician exams, proving that AI can acquire the same
44] by using a smooth metric for measuring the distance        level of knowledge as any other Homo Sapiens student of
between two probability distributions.                         a college (http://ibm.com/watso​n).
   In GENs, a discriminator is absent and is replaced by
an independent examiner. The examiner applies a sta-
tistical assessment on the quality of the generator out-
put after every epoch. GANs typically need full datasets
van Deursen et al. J Cheminform         (2020) 12:22                                                                                              Page 13 of 14




Conclusion                                                                       Availability of data and materials
                                                                                 The written code and public datasets used for this research is available on
The main goal of a generator is to produce a set of                              https​://githu​b.com/RuudF​irsa/Smile​s-GEN.
SMILES with a high degree of novelty while staying
focused on the property space of the training set. By                            Competing interests
                                                                                 The authors declare no competing interests.
small adjustments to an existing architecture we obtained
remarkable results for both these goals. Our GENs auton-                         Author details
                                                                                 1
omously learn the alphabet and grammar of SMILES                                   Firmenich SA, Research and Development, Rue des Jeunes 1, Les Acacias,
                                                                                 1227 Geneva, Switzerland. 2 Novartis Institutes for BioMedical Research,
strings to generate valid molecular SMILES within the                            Novartis Campus, 4056 Basel, Switzerland. 3 Institute of Structural Biology,
property space defined by the training set. The exami-                           Helmholtz Zentrum München-German Research Center for Environmental
nation mechanism allows us to stop training after a few                          Health (GmbH), Ingolstädter Landstraße 1, 85764 Neuherberg, Germany.
                                                                                 4
                                                                                   BIGCHEM GmbH, Valerystr. 49, 85716 Unterschleißheim, Germany.
epochs. The winning architecture used an ensemble of
smaller networks, capable of achieving similar results as a                      Received: 22 September 2019 Accepted: 23 March 2020
large network [47]. The analysis of different architectures
showed that the use of a bidirectional embedding layer
followed by multiple parallel encoding layers is essen-
tial for stable generation results. SMILES augmentation                          References
                                                                                 1. Reymond J-L, van Deursen R, Blum LC, Ruddigkeit L (2010) Chemical
increased the volume of the training set and accuracy
                                                                                     space as a source for new drugs. MedChemComm 1(1):30–38. https​://doi.
of produced models without the need for a larger set of                              org/10.1039/C0MD0​0020E​
diverse molecules. In this study we analyzed performance                         2. Hoffmann T, Gastreich M (2019) The next level in chemical space naviga-
                                                                                     tion: going far beyond enumerable compound libraries. Drug Discov
of global generation models by focusing on their valid-
                                                                                     Today 24(5):1148–1156. https​://doi.org/10.1016/j.drudi​s.2019.02.013
ity, novelty and coverage of the generators. The proposed                        3. Reymond JL (2015) The chemical space project. Acc Chem Res 48(3):722–
approach can be also used via transfer learning to gener-                            730. https​://doi.org/10.1021/ar500​432k
                                                                                 4. Young T, Hazarika D, Poria S, Cambria E (2017) Recent trends in deep
ate compounds for specific scaffolds (see e.g. [14–17]).
                                                                                     learning based natural language processing. arXiv e-prints: arXiv​
   The introduced early-stopping mechanism of the                                    :1708.02709​
generators allows maintaining a high degree of nov-                              5. Chen H, Engkvist O, Wang Y, Olivecrona M, Blaschke T (2018) The rise of
                                                                                     deep learning in drug discovery. Drug Discov Today 23(6):1241–1250.
elty thanks to online statistical quality control, measur-
                                                                                     https​://doi.org/10.1016/j.drudi​s.2018.01.039
ing the percentage of valid SMILES. The EarlyStopping                            6. Ertl P, Lewis R, Martin E, Polyakov V (2017) In silico generation of novel,
mechanism is easily adaptable and open to accommodate                                drug-like chemical matter using the LSTM neural network. arXiv
                                                                                     e-prints:arXiv​:1712.07449​
other quality metrics such as distribution overlap, multi-
                                                                                 7. Arús-Pous J, Blaschke T, Ulander S, Reymond JL, Chen H, Engkvist O (2019)
objective targets or other models. GENs can thus be eas-                             Exploring the GDB-13 chemical space using deep generative models. J
ily adapted to address other tasks. After EarlyStopping,                             Cheminform 11(1):20. https​://doi.org/10.1186/s1332​1-019-0341-z
                                                                                 8. Weininger D (1988) Smiles, a chemical language and information-
training of the GENs can be continued to tackle new
                                                                                     system.1. Introduction to methodology and encoding rules. J Chem Inf
challenges [45]. The code including example notebooks                                Comput Sci 28(1):31–36. https​://doi.org/10.1021/ci000​57a00​5
is distributed freely [31] under a Clause-3 BSD License                          9. Landrum GA (2020) RDKit, Open-source cheminformatics. http://www.
                                                                                     rdkit​.org
(https​://opens​ource​.org/licen​ses/BSD-3-Claus​e).
                                                                                 10. Heller SR, McNaught A, Pletnev I, Stein S, Tchekhovskoi D (2015) InChI, the
                                                                                     IUPAC International Chemical Identifier. J Cheminform 7:23. https​://doi.
Acknowledgements
                                                                                     org/10.1186/s1332​1-015-0068-4
The authors thank Sven Jeanrenaud, Firmenich SA, Geneva for critical reading
                                                                                 11. O’Boyle N, Dalke A (2018) DeepSMILES: an adaptation of SMILES for use in
of the manuscript.
                                                                                     machine-learning of chemical structures. https​://doi.org/10.26434​/chemr​
                                                                                     xiv.70979​60.v1
Authors’ contributions
                                                                                 12. Gomez-Bombarelli R, Wei JN, Duvenaud D, Hernandez-Lobato JM,
The initial architecture has been provided PE. RvD, GG and IT modified the
                                                                                     Sanchez-Lengeling B, Sheberla D, Aguilera-Iparraguirre J, Hirzel TD,
architecture for improvements of the validity for generated SMILES. RvD intro-
                                                                                     Adams RP, Aspuru-Guzik A (2018) Automatic chemical design using
duced the statistical examination mechanism for the Generative Examination
                                                                                     a data-driven continuous representation of molecules. ACS Cent Sci
network. All authors contributed equally to the manuscript. All authors read
                                                                                     4(2):268–276. https​://doi.org/10.1021/acsce​ntsci​.7b005​72
and approved the final manuscript.
                                                                                 13. Olivecrona M, Blaschke T, Engkvist O, Chen H (2017) Molecular de-novo
                                                                                     design through deep reinforcement learning. J Cheminform 9(1):48. https​
Funding
                                                                                     ://doi.org/10.1186/s1332​1-017-0235-x
RvD and GG are employed by Firmenich SA, Geneva. PE is a full-time
                                                                                 14. Gupta A, Muller AT, Huisman BJH, Fuchs JA, Schneider P, Schneider G
employee at Novartis AG, Basel. All are financed by internal company sources.
                                                                                     (2018) Generative recurrent networks for de novo drug design. Mol
IVT was partially supported by the European Union’s Horizon 2020 research
                                                                                     Inform 37:1–2. https​://doi.org/10.1002/minf.20170​0111
and innovation program under the Marie Skłodowska-Curie Innovative Train-
                                                                                 15. Xia Z, Karpov P, Popowicz G, Tetko IV (2019) Focused library genera-
ing Network European Industrial Doctorate grant agreement No. 676434, “Big
                                                                                     tor: case of Mdmx inhibitors. J Comput Aided Mol Des. https​://doi.
Data in Chemistry (http://bigch​em.eu). The article reflects only the author’s
                                                                                     org/10.1007/s1082​2-019-00242​-8
view and neither the European Commission nor the Research Executive
                                                                                 16. Blaschke T, Olivecrona M, Engkvist O, Bajorath J, Chen H (2018) Applica-
Agency (REA) are responsible for any use that may be made of the information
                                                                                     tion of generative autoencoder in De Novo molecular design. Mol Inform
it contains.
                                                                                     37:1–2. https​://doi.org/10.1002/minf.20170​0123
van Deursen et al. J Cheminform          (2020) 12:22                                                                                                  Page 14 of 14




17. Popova M, Isayev O, Tropsha A (2018) Deep reinforcement learning for de        33. Brownlee J (2018) Use early stopping to halt the training of neural
    novo drug design. Sci Adv 4(7):eaap7885. https​://doi.org/10.1126/sciad​           networks at the right time. https​://machi​nelea​rning​maste​r y.com/how-to-
    v.aap78​85                                                                         stop-train​ing-deep-neura​l-netwo​rks-at-the-right​-time-using​-early​-stopp​
18. Li Y, Zhang L, Liu Z (2018) Multi-objective de novo drug design with               ing/
    conditional graph generative model. J Cheminform 10(1):33. https​://doi.       34. Neyman J, Jeffreys H (1937) X—outline of a theory of statistical estima-
    org/10.1186/s1332​1-018-0287-6                                                     tion based on the classical theory of probability. Philos Transactions
19. Elton DC, Boukouvalas Z, Fuge MD, Chung PW (2019) Deep learning for                R Soc London Series A, Math Phys Sci 236(767):333–380. https​://doi.
    molecular design—a review of the state of the art. Mol Syst Des Eng                org/10.1098/rsta.1937.0005
    4(4):828–849. https​://doi.org/10.1039/C9ME0​0039A​                            35. Montgomery DC (2013) Introduction to statistical quality control, 7th
20. Tetko IV, Livingstone DJ, Luik AI (1995) Neural network studies. 1.                edn. Wiley, Hoboken
    Comparison of overfitting and overtraining. J Chem Inf Comput Sci              36. Willett P, Barnard JM, Downs GM (1998) Chemical similarity searching. J
    35(5):826–833. https​://doi.org/10.1021/ci000​27a00​6                              Chem Inf Comput Sci 38(6):983–996. https​://doi.org/10.1021/ci980​0211
21. Kim S, Chen J, Cheng T, Gindulyte A, He J, He S, Li Q, Shoemaker BA,           37. Lin J (1991) Divergence measures based on the Shannon entropy. IEEE
    Thiessen PA, Yu B, Zaslavsky L, Zhang J, Bolton EE (2019) PubChem                  Trans Inf Theory 37(1):145–151. https​://doi.org/10.1109/18.61115​
    2019 update: improved access to chemical data. Nucleic Acids Res               38. Endres DM, Schindelin JE (2003) A new metric for probability distribu-
    47(D1):D1102–D1109. https​://doi.org/10.1093/nar/gky10​33                          tions. IEEE Trans Inf Theory 49(7):1858–1860. https​://doi.org/10.1109/
22. Karpov P, Godin G, Tetko IV (2020) Transformer-CNN: swiss knife for                TIT.2003.81350​6
    QSAR modeling and interpretation. J Cheminform 12(1):17. https​://doi.         39. Sterling T, Irwin JJ (2015) ZINC 15–ligand discovery for everyone. J Chem
    org/10.1186/s1332​1-020-00423​-w                                                   Inf Model 55(11):2324–2337. https​://doi.org/10.1021/acs.jcim.5b005​59
23. Tetko IV, Karpov P, Bruno E, Kimber TB, Godin G Augmentation is what           40. Gaulton A, Hersey A, Nowotka M, Bento AP, Chambers J, Mendez D,
    you need! In: Tetko IV, Kůrková V, Karpov P, Theis F (eds) Artificial neural       Mutowo P, Atkinson F, Bellis LJ, Cibrian-Uhalte E, Davies M, Dedman N,
    networks and machine learning—ICANN 2019: workshop and special                     Karlsson A, Magarinos MP, Overington JP, Papadatos G, Smit I, Leach AR
    sessions, Münich, 17th–19th September 2019. Springer International                 (2017) The ChEMBL database in 2017. Nucleic Acids Res 45(D1):D945–
    Publishing, pp 831–835. https​://doi.org/10.1007/978-3-030-30493​-5_79             D954. https​://doi.org/10.1093/nar/gkw10​74
24. Bjerrum JE (2017) SMILES enumeration as data augmentation for neural           41. Brown N, Fiscato M, Segler MHS, Vaucher AC (2019) GuacaMol: bench-
    network modeling of molecules. eprint arXiv​:1703.07076​                           marking models for de Novo molecular design. J Chem Inf Model
25. Arús-Pous J, Johansson SV, Prykhodko O, Bjerrum EJ, Tyrchan C, Reymond             59(3):1096–1108. https​://doi.org/10.1021/acs.jcim.8b008​39
    J-L, Chen H, Engkvist O (2019) Randomized SMILES strings improve the           42. Yu L, Zhang W, Wang J, Yu Y (2017) SeqGAN: sequence generative adver-
    quality of molecular generative models. J Cheminform 11(1):71. https​://           sarial nets with policy gradient. 2017
    doi.org/10.1186/s1332​1-019-0393-0                                             43. Weng L (2019) From GAN to WGAN. arXiv e-prints:arXiv​:1904.08994​
26. Schneider N, Sayle RA, Landrum GA (2015) Get your atoms in order–an            44. Arjovsky M, Chintala S, Bottou L (2017) Wasserstein GAN. arXiv e-prints:
    open-source implementation of a novel and robust molecular canoni-                 arXiv​:1701.07875​
    calization algorithm. J Chem Inf Model 55(10):2111–2120. https​://doi.         45. Tan C, Sun F, Kong T, Zhang W, Yang C, Liu C (2018) A survey on deep
    org/10.1021/acs.jcim.5b005​43                                                      transfer learning. In: Kurkova V, Manolopoulos Y, Hammer B, Iliadis L,
27. Ruddigkeit L, Awale M, Reymond JL (2014) Expanding the fragrance                   Maglogiannis I (eds) Artificial neural networks and machine learning—
    chemical space for virtual screening. J Cheminform 6:27. https​://doi.             ICANN. Springer International Publishing, Cham, pp 270–279
    org/10.1186/1758-2946-6-27                                                     46. David F, Eric B, Jennifer C-C, James F, David G, Aditya AK, Adam L,
28. Abadi M, Barham P, Chen J, Chen Z, Davis A, Dean J, Devin M, Ghemawat              Murdock JW, Eric N, John P, Nico S, Chris W (2010) Building watson: an
    S, Irving G, Isard M, Kudlur M, Levenberg J, Monga R, Moore S, Murray DG,          overview of the DeepQA project. AI Mag. https​://doi.org/10.1609/aimag​
    Steiner B, Tucker P, Vasudevan V, Warden P, Wicke M, Yu Y, Zheng X (2016)          .v31i3​.2303
    TensorFlow: a system for large-scale machine learning. Paper presented         47. Frankle J, Carbin M (2018) The lottery ticket hypothesis: finding sparse,
    at the Proceedings of the 12th USENIX conference on operating systems              trainable neural networks. arXiv e-prints:arXiv​:1803.03635​
    design and implementation, Savannah, GA
29. Keras Library. (2020). https​://githu​b.com/fchol​let/keras​
30. Rossum G (1995) Python reference manual. CWI (centre for mathematics           Publisher’s Note
    and computer science)                                                          Springer Nature remains neutral with regard to jurisdictional claims in pub-
31. Smiles-GEN. (2019). https​://githu​b.com/RuudF​irsa/Smile​s-GEN                lished maps and institutional affiliations.
32. Weininger D, Weininger A, Weininger JL (1989) Smiles. 2. algorithm for
    generation of unique smiles notation. J Chem Inf Comput Sci 29(2):97–
    101. https​://doi.org/10.1021/ci000​62a00​8




                                                                                       Ready to submit your research ? Choose BMC and benefit from:

                                                                                         • fast, convenient online submission
                                                                                         • thorough peer review by experienced researchers in your field
                                                                                         • rapid publication on acceptance
                                                                                         • support for research data, including large and complex data types
                                                                                         • gold Open Access which fosters wider collaboration and increased citations
                                                                                         • maximum visibility for your research: over 100M website views per year

                                                                                       At BMC, research is always in progress.

                                                                                       Learn more biomedcentral.com/submissions
