Lim et al. J Cheminform (2018) 10:31
https://doi.org/10.1186/s13321-018-0286-7




 RESEARCH ARTICLE                                                                                                                                  Open Access

Molecular generative model based
on conditional variational autoencoder for de
novo molecular design
Jaechang Lim1, Seongok Ryu1, Jin Woo Kim1 and Woo Youn Kim1,2*



  Abstract
  We propose a molecular generative model based on the conditional variational autoencoder for de novo molecular
  design. It is specialized to control multiple molecular properties simultaneously by imposing them on a latent space.
  As a proof of concept, we demonstrate that it can be used to generate drug-like molecules with five target properties.
  We were also able to adjust a single property without changing the others and to manipulate it beyond the range of
  the dataset.
  Keywords: Molecular design, Conditional variational autoencoder, Deep learning


Background                                                                               as a genetic algorithm can be used to further improve
The ultimate goal of molecular design for new materi-                                    molecular properties beyond the criteria by structural
als and drugs is to directly generate molecules with the                                 modifications [7–9]. However, they have a fundamental
desired properties. This is apparently challenging work                                  limitation in terms of efficiency because many trials and
because a molecular space is extraordinarily vast, dis-                                  errors are inevitable to optimize molecular properties in
crete, and disorganized with diverse types of molecules.                                 a huge molecular space.
For instance, 108 molecules have been synthesized [1],                                     Recently emerging generative models based on deep
whereas it is estimated that there are 1023–1060 drug-like                               learning techniques may offer a viable solution for more
molecules [2]. Despite advances in experimental tech-                                    efficient molecular design. Gómez-Bombarelli et al.
niques, it is too demanding to find molecules suitable for                               adopted a variational autoencoder [10] to optimize the
specific applications only through experiments.                                          molecular properties in a latent space in which mole-
  Computer-aided molecular design has attracted much                                     cules are expressed as a real vector [11]. The key advan-
attention as a promising solution to overcome the experi-                                tage of this method is that a gradient-based optimization
mental limitation [3–6]. Fast calculation methods along                                  becomes feasible because the latent space is continuous
with reasonable accuracy and very low cost enable high-                                  and differentiable. It has been successfully applied to
throughput virtual screening to find molecules with                                      improving the partition coefficient of drug candidates
target properties. A common strategy is to select com-                                   and the delayed fluorescent emission rate of organic light
putationally top molecules out of millions of molecules                                  emitting diode candidates. Blaschke et al. employed the
in a virtual library and then verify them experimentally,                                adversarial autoencoder [12] (AAE) and the Bayesian
leading to a significant reduction in time and efforts.                                  optimization to generate ligands specific to the dopamine
Molecules in the library may not meet the given crite-                                   type 2 receptor [13]. Kadurin et al. [14] compared the
ria. In this case, traditional optimization methods such                                 VAE and AAE as a molecular generation model in terms
                                                                                         of the reconstruction error and variability of the output
                                                                                         molecular fingerprints. In addition to those autoencoder-
*Correspondence: wooyoun@kaist.ac.kr
1
  Department of Chemistry, KAIST, 291 Daehak‑ro, Daejeon 34141,                          based models, a generative model developed for natural
Republic of Korea                                                                        language processing has also been used for molecular
Full list of author information is available at the end of the article                   design [15–18]. Molecular structures can be expressed

                                            © The Author(s) 2018. This article is distributed under the terms of the Creative Commons Attribution 4.0 International License
                                            (http://creat​iveco​mmons​.org/licen​ses/by/4.0/), which permits unrestricted use, distribution, and reproduction in any medium,
                                            provided you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license,
                                            and indicate if changes were made. The Creative Commons Public Domain Dedication waiver (http://creat​iveco​mmons​.org/
                                            publi​cdoma​in/zero/1.0/) applies to the data made available in this article, unless otherwise stated.
Lim et al. J Cheminform (2018) 10:31                                                                              Page 2 of 9




with SMILES. Then, this model learns the probabil-             respectively. The first and second terms are often called
ity distribution of the next character of a given piece of     the reconstruction error and the KL term, respectively. In
SMILES. Yuan et al. [16] designed potential inhibitors         an autoencoder, Q(z|X) and P(X|z) are approximated by
for a target protein and tested them in experiments.           an encoder and a decoder, respectively. A key difference
Based on the natural language processing model, Segler         of the CVAE from the VAE is to embed the conditional
et al. [17] and Gupta et al. [18] applied transfer learning    information in the objective function of the VAE, leading
to molecular design for certain biological activities. This    to the revised objective function as follow:
approach is especially useful when there is not enough
                                                                    E[logP(X|z, c)] − DKL [Q(z|X, c) � P(z|c)],
data to train artificial neural networks in the normal way.
Olivecrona et al. [19], Guimaraes et al. [20], and Jaques      where c denotes a condition vector. The condition vector
et al. [21] proposed a reinforcement learning method to        c is directly involved in the encoding and decoding pro-
modify a pre-trained molecular generative model so as to       cesses. In our model, the molecular properties we want
impose several properties in molecules generated from          to control were represented as the condition vector. As a
the generative model.                                          result, the CVAE can generate molecules with the target
  We note that various molecular properties are cor-           properties imposed by the condition vector.
related with each other. Therefore, adjusting one target          Incorporating molecular properties in the VAE to
property by structural modifications may cause an unde-        generate molecules with desirable properties are also
sired change in other properties. To avoid this problem        possible through a two-step model proposed by Gómez-
in rational molecular design, one has to control several       Bombarelli et al. In this method, the VAE is trained
properties at the same time. Here, we propose a molec-         jointly with an additional neural network for property
ular generative model using the conditional variational        prediction. Subsequently, a Gaussian process model cre-
autoencoder (CVAE) [22] suitable for multivariable con-        ates a mapping from the resulting latent space to the
trol. In addition to the advantages of using the latent        associated molecular properties. Finally, property opti-
space, our method can incorporate the information of           mization in the resulting latent space is performed by a
molecular properties in the encoding process and manip-        gradient descent optimization method.
ulate them in the decoding process.                               The key difference of our CVAE model from the jointly
  As a proof of concept, we used the CVAE to generate          trained VAE model is that the molecular properties are
drug-like molecules satisfying five target properties at the   directly incorporated into both the encoder and decoder.
same time: molecular weight (MW), partition coefficient        The resulting latent vector is composed of two parts: the
(LogP), number of hydrogen bond donor (HBD), number            first part is for the target molecular properties, while the
of hydrogen acceptor (HBA), and topological polar sur-         second part involves the molecular structures and the
face area (TPSA). We were able to produce a number of          other properties. Therefore, the desired molecular prop-
molecules with the specific values of the five target prop-    erties can be embedded in a target molecular structure
erties within a given range. It was also possible to adjust    simply by setting a condition vector. In other words,
a single target property without changing the others. Fur-     one can control the structure and the properties inde-
thermore, we were able to generate molecules with prop-        pendently except for some cases in which the proper-
erties beyond the range of the database.                       ties are strongly coupled to a molecular scaffold. This is
                                                               particularly useful to incorporate a certain property in a
Method                                                         given molecule just with a marginal structure modifica-
Conditional variational autoencoder (CVAE)                     tion. After all, the CVAE is less sensitive to the continu-
We selected the CVAE as a molecular generator. It is one       ity and smoothness of the latent space, because it does
of the most popular generative models which generates          not require the derivative of the latent space with respect
objects similar to but not identical to a given dataset. In    to the latent vector of the molecular structure. Another
particular, it is distinguished from the VAE in that it can    technical difference of the CVAE from the jointly trained
impose certain conditions in the encoding and decoding         VAE is that it does not need any further optimization
processes. To elucidate the difference between VAE and         process, which is inevitable in the jointly trained VAE for
CVAE, we compared their objective functions with one           each different property value.
another. The objective function of the VAE is given by
                                                               Molecular representation and model construction
      E[logP(X|z)] − DKL [Q(z|X) � P(z)],
                                                               We represented molecules with SMILES codes to take
where E denotes an expectation value, P and Q are prob-        advantage of state-of-the-art deep learning techniques
ability distributions, DKL is the Kullback-Leibler diver-      that are specialized in dealing with texts and sequences.
gence, and X and z indicate the data and latent spaces,        Each SMILES code was canonicalized for a unique
Lim et al. J Cheminform (2018) 10:31                                                                                      Page 3 of 9




molecular representation. One ‘E’ was padded on the           even a single wrong character in the resulting SMILES
end of the SMILES code to indicate the end of the string.     code gives rise to an invalid molecule. To increase the
Subsequently, each character including ‘E’ is represented     rate of valid SMILES codes, we used the stochastic write-
with a one-hot vector, resulting in an input matrix. Each     out method which samples each character of SMILES
one-hot vector of the input matrix is transformed to an       according to a probability distribution. As a result, a sin-
embedding vector with the size of 300, and then the input     gle set of latent and condition vectors may give a number
matrix is concatenated with a predefined condition vec-       of different molecules. We performed 100 times the sto-
tor. The first, second, and last entries of the condition     chastic write-out per one latent vector and took all valid
vector are filled with information consisting of the MW,      molecules except duplicated ones for later analysis.
LogP, and TPSA, respectively, while the remaining two
entries are labeled by the HBD and HBA as shown in
Fig. 1. The values of MW, logP, and TPSA are normalized       Dataset and hyperparameters
from -1.0 to 1.0. HBD and HBA are expressed with a one-       RDKit [24], an open source cheminformatics package,
hot vector, because they are integer numbers.                 was used for checking out the validity of the generated
  The resulting matrix is subjected to the encoder of the     SMILES codes and calculating the five target properties
CVAE to generate a latent vector. We adopted the so-          of the molecules.
called recurrent neural network (RNN) with an LSTM              The total dataset is made of molecules randomly
cell for both the encoder and decoder of the CVAE [23].       selected from the ZINC dataset [25]. Generally, with
They are made of a 3-layer RNN with 500 hidden nodes          more data, the performance becomes better. Typical deep
on each layer. A softmax layer was used in each output of     learning models need hundreds of thousands of data
the decoder cell, and a cross entropy was used as the cost    points. We checked out the convergence of the results
function of the reconstruction error. The latent vector       with respect to the size of the data in our case. The use of
concatenated with the condition vector becomes an input       5,000,000 ZINC molecules did not increase both the vali-
of the decoder at each time step of the RNN cell. Finally,    dation and the success rates of generating molecules with
the output vector of each decoder cell is transformed to      the target properties compared to those from 500,000
a vector whose size is equal to that of the one-hot vec-      ZINC molecules. Thus, we adopted the dataset of the
tor of the input matrix. The softmax activation function      500,000 molecules, 80% of which were used for train-
is applied to each transformed vector. The encoder and        ing, and the rest was used for the test. The distribution
decoder are optimized to minimize the cost function of        of the five target properties in the total dataset is shown
the CVAE. To generate a molecule with the target prop-        in Fig. 2. The learning rate was set to 0.0001 and expo-
erties imposed by the condition vector, the cell of the       nentially decayed at a rate of 0.97. The model was trained
RNN decoder are unrolled for 120 times. All characters        until converged. In the performance evaluation of the
before ‘E’ were taken in the stochastic write-out process,    CVAE, if each target property of the generated molecules
and if ‘E’ did not appear in the 120 characters, the result   was different from the given target value with the 10%
was considered as invalid. Each output vector of the
decoder cell represents the probability distribution of the
SMILES code characters and ‘E’. Finally, the output vector
is converted to a SMILES code. It should be noted that




 Fig. 1 Schematic representation of conditional variational    Fig. 2 Distribution of molecular weight, LogP, HBD, HBA, and TPSA in
 autoencoder for molecular design                              the total dataset (500,000)
Lim et al. J Cheminform (2018) 10:31                                                                                       Page 4 of 9




error range of the average value of the total dataset, we
regarded those molecules as successful. The source code
is available from GitHub (https​://githu​b.com/jaech​angli​
m/CVAE).

Result
As the first application, we demonstrated that the CVAE
method can generate molecules with specific values
for the five target properties by applying it to Aspirin
and Tamiflu. The values of the (MW, LogP, HBD, HBA,
and TPSA) for Aspirin and Tamiflu are (180.04, 1.31, 1,
3, and 63.6) and (312.2, 1.285, 2, 5, and 90.64), respec-
tively. The condition vector of each molecule was made
by those values. Latent vectors to be concatenated with
the condition vector were sampled by adding a Gauss-
ian type noise to the latent vector of a molecule selected
randomly in the training set. Figure 3a, b show nine mol-
ecules produced with the condition vector of Aspirin and
Tamiflu, respectively. All of them had similar properties
to those of Aspirin and Tamiflu within an error range of
10%, respectively. However, the molecular structures in
Fig. 3 are considerably different from those of the original
molecules because of the latent vectors chosen randomly
from the training set.
  The second application was to generate molecules
similar in both properties and structure to the mother
molecule by sampling latent vectors around that of the
mother. Figure 4 shows the molecules generated in such
a way from Aspirin. They look very similar to Aspirin and
also have similar properties with those of Aspirin within
an error range of 10%.
  As the third case study, we tested whether the CVAE
method can change only a single property without chang-
ing the others. The condition vector was constructed
with the MW, HBD, HBA, and TPSA of Tamiflu, and we
varied LogP from 0.0 to 3.0. Latent vectors were sampled
around that of Tamiflu. Figure 5 shows the result. All the
molecules have similar properties to the original ones
except LogP as desired. The molecules from the top left        Fig. 3 Molecules generated by the CVAE with the condition vector
to the bottom right have gradually increasing LogP val-        made of the five target properties of a Aspirin and b Tamiflu
ues from − 0.23 to 3.55. In some cases, however, such a
delicate control of individual properties was not possi-
ble. For instance, we could not generate molecules with a
LogP beyond 4.0. It is probably because LogP is not com-
pletly independent from the other four properties, so a
substantial change in LogP entails a change in the other
properties. Moreover, it was difficult to adjust the MW
and TPSA independently because the MW and TPSA are
highly correlated with one another.
  Finally, we investigated the possibility to change a
                                                               Fig. 4 Molecules generated by the CVAE with the condition vector
specific molecular property beyond the range of a train-
                                                               made of the five target properties of Aspirin and the latent vector
ing set. Latent vectors were sampled around molecules          slightly modified from that of Aspirin
in the training set. In the condition vector, the four
Lim et al. J Cheminform (2018) 10:31                                                                                              Page 5 of 9




 Fig. 5 Molecules generated by the CVAE with the condition vector made of MW, HBD, HBA, and TPSA of Tamiflu and continuously changing LogP




properties were given randomly except for a single tar-                 LogP and 165 for TPSA). Figure 6 shows the resulting
get property. The target property was set to 10% larger                 molecules. Indeed, it was able to generate molecules
than its maximum value in the training set (e.g., 5.5 for               with a LogP larger than 5.5 (Fig. 6a) and molecules with
Lim et al. J Cheminform (2018) 10:31                                                                                   Page 6 of 9




                                                                       component analysis. Figure 8 shows the two compo-
                                                                       nents of the latent vectors of 1000 randomly selected
                                                                       molecules from the test set with their MW, LogP and
                                                                       TPSA values. Molecules with similar properties are
                                                                       likely located around a same region of the latent space
                                                                       in the jointly trained VAE. In our CVAE model, the
                                                                       latent vector is comprised of two parts as explained in
                                                                       the method section. Therefore, a specific region in the
                                                                       latent space does not necessarily have a correlation with
                                                                       the target molecular properties which are controlled by
                                                                       the condition vector. This is good because the separa-
                                                                       tion of information enables a more flexible control of
                                                                       the molecular structure and properties when generat-
                                                                       ing new molecules.
                                                                          Apart from the successful applications of the CVAE
                                                                       method, it has a drawback that should be resolved. The
                                                                       success rate of generating desirable molecules is very
                                                                       low. We tested how many attempts were required to
                                                                       generate 100 molecules with the five desired properties
                                                                       and how many valid molecules were generated during
                                                                       those attempts. We also compared when the condition
                                                                       vector is set randomly or to target properties to show
                                                                       the effect of the condition vector for generating desir-
                                                                       able molecules.
                                                                          Table 1 summarizes the number of attempts for gen-
                                                                       erating 100 molecules whose five properties are same
                                                                       as those of aspirin, Tamiflu, Lenalidomide, Rivaroxa-
                                                                       ban, and Pregabalin, respectively. Lenalidomide, Rivar-
                                                                       oxaban, and Pregabalin are top selling small molecule
                                                                       drugs in 2016 [26]. In Table 1, ‘condition’ means that
                                                                       the condition vector was set as the five properties of
                                                                       the target molecules, whereas ‘random’ means that the
                                                                       condition vector was randomly made. The number of
                                                                       valid molecules in Table 1 indicates the number of valid
                                                                       molecules generated during the attempts to create mol-
                                                                       ecules with the five desired properties. For example,
 Fig. 6 a Molecules with LogP larger than 5.5. b Molecules with TPSA   100 aspirin-like molecules and 32,567 valid moleculces
 larger than 165
                                                                       were obtained from 28,840 attempts to create aspirin-
                                                                       like molecules. The reason why the number of valid
                                                                       molecules is larger than the number of attempts is that
a TPSA larger than 165 (Fig. 6b). We compared the                      the stochastic write-out process is performed 100 times
distribution of the LogP and TPSA for 1000 randomly                    for each attempt. All successful molecules (100 per
selected molecules from the training set and 1000 gen-                 each target molecule) are reported in the Supporting
erated molecules with property values outside of the                   Information. It should be noted that the success rate
range of the dataset (toward larger values). Figure 7                  dramatically dropped when the condition vector is ran-
shows that the distribution of the target properties are               domly set. It clearly manifests that the successful mol-
shifted to larger values, leading to an increased ratio of             ecules generated by the CVAE in the example studies
molecules with property values outside of the range.                   were not the result of many random trials.
The rate of valid molecules is relatively low compared                    We further analyzed the performance of the CVAE by
to the case of generating molecules with property val-                 investigating the change in the success rate and the num-
ues in the range of the dataset.                                       ber of valid molecules according to latent vector sam-
  We analyzed the latent space constructed by the                      pling methods. We employed three different sampling
CVAE. Two principle axes were extracted by principal                   methods: random, around the latent vectors of known
Lim et al. J Cheminform (2018) 10:31                                                                                                  Page 7 of 9




 Fig. 7 Distribution of a LogP and b TPSA for 1000 randomly selected molecules in training set and 1000 generated molecules with LogP and TPSA
 outside of the range of the dataset, respectively




Table 1 Numbers of attempts and valid molecules for generating 100 molecules whose five properties are the same
with those of Aspirin, Tamiflu, Lenalidomide, Rivaroxaban, and Pregabalin
                      Condition                                                        Random
                      Attempts         Number of valid        Success rate (100/       Attempts           Number of valid        Success rate
                                       molecules              attempts, %)                                molecules              (100/attempts,
                                                                                                                                 %)

Aspirin               28,840           32,567                 0.34                     758,199            711,660                0.014
Tamiflu               15,960           34,696                 0.62                     798,183            741,960                0.013
Lenalidomide          50,200           89,230                 0.19                     865,695            822,060                0.012
Rivaroxaban           92,620           47,574                 0.11                     866,205            817,800                0.012
Pregabalin            77,680           84,371                 0.13                     782,010            723,360                0.014




 Fig. 8 The latent space of 1000 randomly selected molecules with MW, LogP and TPSA values




molecules, and around the latent vectors of target mol-                   100 molecules with the five target properties were suc-
ecules. For all the sampling methods, the condition vec-                  cessfully created from a single target molecule, and it was
tor was constructed using the five properties of the target               repeated for 100 different target molecules selected ran-
molecules. The generation process was continued until                     domly from the ZINC dataset. Table 2 shows the average
Lim et al. J Cheminform (2018) 10:31                                                                                                                        Page 8 of 9




Table 2 Number of generation attempts and number of valid molecules for three different sampling methods of latent
vectors
Sampling method                                        Average number of valid molecules               Average number of attempts                    Success rate
                                                                                                                                                     (100/attempts,
                                                                                                                                                     %)

Around target molecules                                67640.5                                         199340.1                                      0.05
Around known molecules                                 31799.4                                         21659.9                                       0.46
Random                                                 50316.4                                         78888.2                                       0.12
The generation process was continued until 100 molecules with the five target properties were successfully created from a single target molecule, and it was repeated
for 100 target molecules selected randomly from the ZINC dataset. The table shows the average values over the 100 target molecules


values for the success rate and the number of valid mol-                             Conclusion
ecules over the 100 target molecules. It was unexpected                              We proposed a new molecular design strategy based on
that sampling latent vectors around a target molecule                                the conditional variational autoencoder. Instead of high-
was the most ineffective in terms of the success rate and                            throughput virtual screening, our method as one of the
valid molecules because of the high rate of duplicated                               deep learning-based generative models directly produces
molecules. In this case, the structure of the generated                              molecules with desirable target properties. In particu-
molecules was very similar to that of the target mole-                               lar, its strength is controlling multiple target properties
cule as shown in Fig. 4. Sampling latent vectors around                              simultaneously by imposing them on a condition vector.
those of known molecules performed best. Because the                                 We demonstrated that it was possible to generate drug-
known molecules were randomly selected from the ZINC                                 like molecules with specific values for the five target
set, their structures and properties would be consider-                              properties (MW, LogP, HBD, HBA, and TPSA) within
ably different from those of a target molecule. Nonethe-                             an error range of 10%. In addition, we were able to selec-
less, we were able to generate molecules with the desired                            tively control LogP without changing the other proper-
properties from those latent vectors with a relatively high                          ties and to increase a specific property beyond the range
success rate. It manifests that the condition vector appro-                          of the training set. Thus, this new method has attractive
priately modified the molecular structures to have the                               applicability for efficient molecular design.
target properties. Finally, it was also possible to generate
                                                                                     Author’s contributions
desirable molecules from completely random latent vec-                               Jaechang Lim, Seongok Ryu, Jin Woo Kim, and Woo Youn Kim organized this
tors but with a low success rate.                                                    work. Jaechang Lim and Woo Youn Kim wrote the paper. All authors read and
  We suspect that at some part the overall low success                               approved the final manuscript.
rates regardless of the latent vector sampling methods are                           Author details
due to the strong correlation between the five target prop-                          1
                                                                                       Department of Chemistry, KAIST, 291 Daehak‑ro, Daejeon 34141, Republic
erties. In addition, it is known that the discrete nature of                         of Korea. 2 KI for Artificial Intelligence, KAIST, 291 Daehak‑ro, Daejeon 34141,
                                                                                     Republic of Korea.
SMILES causes a high rate of invalid molecules in the
decoding process from latent vectors to molecules [27].                              Acknowledgements
The stochastic write-out method circumvents this prob-                               This work was supported by Basic Science Research Programs through the
                                                                                     National Research Foundation of Korea (NRF) funded by the Ministry of Sci-
lem, but more fundamental solutions should be devised.                               ence, ICT and Future Planning (NRF-2017R1E1A1A01078109).
More severely, SMILES does not have the 3D conforma-
tional information of molecular structures. Therefore, it                            Competing interests
                                                                                     The authors declare that they have no competing interests.
must have limitations in applications in which confor-
mational effects are critical. Molecular graph representa-
                                                                                     Publisher’s Note
tion incorporating conformational information can be a                               Springer Nature remains neutral with regard to jurisdictional claims in pub-
promising alternative. Encoding molecular graphs seems                               lished maps and institutional affiliations.
to be straightforward, but decoding from a latent space to
                                                                                     Received: 14 March 2018 Accepted: 29 June 2018
molecular graphs is still an open problem. Recently, sig-
nificant progress along this line has been made [28–30].
Such a better molecular representation may also improve
the success rate of molecular generation. We expect that                             References
the success rate may be further improved by using the                                1. Kim S, Thiessen PA, Bolton EE, Chen J, Fu G, Gindulyte A, Han L, He J, He
grammar variational autoencoder [27] and the reinforce-                                  S, Shoemaker BA, Wang J, Yu B, Zhang J, Bryant SH (2016) PubChem
                                                                                         substance and compound databases. Nucl Acids Res 44(D1):D1202
ment learning [19, 20].
Lim et al. J Cheminform (2018) 10:31                                                                                                                      Page 9 of 9




2.    Polishchuk PG, Madzhidov TI, Varnek A (2013) Estimation of the size of            16. Yuan W, Jiang D, Nambiar DK, Liew LP, Hay MP, Bloomstein J, Lu P, Turner
      drug-like chemical space based on GDB-17 data. J Comput Aided Mol                     B, Le QT, Tibshirani R, Khatri P, Moloney MG, Koong AC (2017) Chemical
      Des 27(8):675                                                                         space mimicry for drug discovery. J Chem Inf Model 57(4):875. https​://
3.    Shoichet BK (2004) Virtual screening of chemical libraries. Nature                    doi.org/10.1021/acs.jcim.6b007​54. arXiv​:1611.02796​
      432(7019):862. https​://doi.org/10.1038/natur​e0319​7                             17. Segler MHS, Kogej T, Tyrchan C, Waller MP (2018) Generating focused
4.    Scior T, Bender A, Tresadern G, Medina-Franco JL, Martínez-Mayorga K,                 molecule libraries for drug discovery with recurrent neural networks. ACS
      Langer T, Cuanalo-Contreras K, Agrafiotis DK (2012) Recognizing pitfalls in           Cent Sci 4(1):120–131. arXiv​:1701.01329​
      virtual screening: a critical review. J Chem Inf Model 52(4):867. https​://doi.   18. Gupta A, Müller AT, Huisman BJH, Fuchs JA, Schneider P, Schneider G
      org/10.1021/ci200​528d                                                                (2017) Generative recurrent networks for de novo drug design. Mol Inf.
5.    Cheng T, Li Q, Zhou Z, Wang Y, Bryant SH (2012) Structure-based virtual               https​://doi.org/10.1002/minf.20170​0111
      screening for drug discovery: a problem-centric review. AAPS J 14(1):133.         19. Olivecrona M, Blaschke T, Engkvist O, Chen H (2017) Molecular de novo
      https​://doi.org/10.1208/s1224​8-012-9322-0                                           design through deep reinforcement learning. J Cheminform 9(1):1. arXiv​
6.    Reymond JL, van Deursen R, Blum LC, Ruddigkeit L (2010) Chemical                      :1704.07555​
      space as a source for new drugs. MedChemComm 1(1):30                              20. Guimaraes GL, Sanchez-Lengeling B, Outeiral C, Farias PLC, Aspuru-Guzik
7.    Miyao T, Kaneko H, Funatsu K (2014) Ring-system-based exhaustive                      A (2017) Objective-reinforced generative adversarial networks (ORGAN)
      structure generation for inverse-QSPR/QSAR. Mol Inf 33(11–12):764                     for sequence generation models. arXiv​:1705.10843​
8.    Hartenfeller M, Schneider G (2011) Enabling future drug discovery by de           21. Jaques N, Gu S, Bahdanau D, Hernández-Lobato JM, Turner RE, Eck D
      novo design. Wiley Interdiscip Rev Computat Mol Sci 1(5):742. https​://doi.           (2016) Sequence tutor: conservative fine-tuning of sequence generation
      org/10.1002/wcms.49                                                                   models with KL-control. arXiv​:1611.02796​
9.    Rupakheti C, Virshup A, Yang W, Beratan DN (2015) Strategy to discover            22. D.P Kingma, D.J Rezende, S Mohamed, M Welling, (2014) Semi-supervised
      diverse optimal molecules in the small molecule universe. J Chem Inf                  learning with deep generative models, pp 1–9. arXiv​:1406.5298
      Model 55(3):529. https​://doi.org/10.1021/ci500​749q                              23. Hochreiter S, Urgen Schmidhuber J (1997) Long short-term memory.
10.   Kingma DP, Welling M (2013) Auto-encoding variational bayes. arXiv​                   Neural Comput 9(8):1735
      :1312.6114                                                                        24. RDKit. http://www.rdkit​.org/. Accessed Sept 2017
11.   Gómez-Bombarelli R, Wei JN, Duvenaud D, Hernández-Lobato JM,                      25. Irwin JJ, Sterling T, Mysinger MM, Bolstad ES, Coleman RG (2012) ZINC: a
      Sánchez-Lengeling B, Sheberla D, Aguilera-Iparraguirre J, Hirzel TD,                  free tool to discover chemistry for biology. J Chem Inf Model 52(7):1757.
      Adams RP, Aspuru-Guzik A (2018) Automatic chemical design using                       https​://doi.org/10.1021/ci300​1277
      a data-driven continuous representation of molecules. ACS Cent Sci                26. Top selling small molecule drugs in 2016. https​://www.genen​gnews​
      4(2):268–276. arXiv​:1610.02415​                                                      .com/the-lists​/the-top-15-best-selli​ng-drugs​-of-2016/77900​868.
12.   Makhzani A, Shlens J, Jaitly N, Goodfellow I, Frey B (2015) Adversarial               Accessed Jan 2018
      autoencoders. arXiv​:1511.05644​                                                  27. Kusner MJ, Paige B, Hernández-Lobato JM (2017) Grammar variational
13.   Blaschke T, Olivecrona M, Engkvist O, Bajorath J, Chen H (2017) Applica-              autoencoder. arXiv​:1703.01925​
      tion of generative autoencoder in de novo molecular design. arXiv​                28. Wang H, Wang J, Wang J, Zhao M, Zhang W, Zhang F, Xie X, Guo M (2017)
      :1711.07839​                                                                          GraphGAN: graph representation learning with generative adversarial
14.   Kadurin A, Nikolenko S, Khrabrov K, Aliper A, Zhavoronkov A (2017)                    nets. arXiv​:1711.08267​
      druGAN: an advanced generative adversarial autoencoder model for de               29. You J, Ying R, Ren X, Hamilton WL, Leskovec J (2018) GraphRNN: a deep
      novo generation of new molecules with desired molecular properties                    generative model for graphs. arXiv​:1802.08773​
      in silico. Mol Pharm 14(9):3098. https​://doi.org/10.1021/acs.molph​armac​        30. W Jin, R Barzilay, T Jaakkola (2018) Junction tree variational autoencoder
      eut.7b003​46                                                                          for molecular graph generation. arXiv​:1802.04364​
15.   Bjerrum EJ, Threlfall R (2017) Molecular generation with recurrent neural
      networks (RNNs). arXiv​:1705.04612​
