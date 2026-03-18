Olivecrona et al. J Cheminform (2017) 9:48
DOI 10.1186/s13321-017-0235-x




 RESEARCH ARTICLE                                                                                                                              Open Access

Molecular de‑novo design through deep
reinforcement learning
Marcus Olivecrona* , Thomas Blaschke, Ola Engkvist and Hongming Chen


  Abstract
  This work introduces a method to tune a sequence-based generative model for molecular de novo design that
  through augmented episodic likelihood can learn to generate structures with certain specified desirable properties.
  We demonstrate how this model can execute a range of tasks such as generating analogues to a query structure and
  generating compounds predicted to be active against a biological target. As a proof of principle, the model is first
  trained to generate molecules that do not contain sulphur. As a second example, the model is trained to generate
  analogues to the drug Celecoxib, a technique that could be used for scaffold hopping or library expansion start-
  ing from a single molecule. Finally, when tuning the model towards generating compounds predicted to be active
  against the dopamine receptor type 2, the model generates structures of which more than 95% are predicted to be
  active, including experimentally confirmed actives that have not been included in either the generative model nor
  the activity prediction model.
  Keywords: De novo design, Recurrent neural networks, Reinforcement learning


Background                                                                            approach is to generate a large virtual library of chemi-
Drug discovery is often described using the metaphor                                  cal structures, and search this chemical space using a
of finding a needle in a haystack. In this case, the hay-                             scoring function that typically takes into account sev-
stack comprises on the order of 1060 −10100 syntheti-                                 eral properties such as DMPK profiles, synthetic acces-
cally feasible molecules [1], out of which we need to find                            sibility, bioactivity, and query structure similarity [4, 5].
a compound which satisfies the plethora of criteria such                              One way to create such a virtual library is to use known
as bioactivity, drug metabolism and pharmacokinetic                                   chemical reactions alongside a set of available chemical
(DMPK) profile, synthetic accessibility, etc. The fraction                            building blocks, resulting in a large number of syntheti-
of this space that we can synthesize and test at all—let                              cally accessible structures [6]; another possibility is to use
alone efficiently—is negligible. By using algorithms to vir-                          transformational rules based on the expertise of medici-
tually design and assess molecules, de novo design offers                             nal chemists to design analogues to a query structure. For
ways to reduce the chemical space into something more                                 example, Besnard et al. [7] applied a transformation rule
manageable for the search of the needle.                                              approach to the design of novel dopamine receptor type
  Early de novo design algorithms [1] used structure                                  2 (DRD2) receptor active compounds with specific poly-
based approaches to grow ligands to sterically and elec-                              pharmacological profiles and appropriate DMPK profiles
tronically fit the binding pocket of the target of interest                           for a central nervous system indication. Although using
[2, 3]. A limitation of these methods is that the molecules                           either transformation or reaction rules can reliably and
created often possess poor DMPK properties and can be                                 effectively generate novel structures, they are limited by
synthetically intractable. In contrast, the ligand based                              the inherent rigidness and scope of the predefined rules
                                                                                      and reactions.
                                                                                        A third approach, known as inverse Quantitative Struc-
*Correspondence: m.olivecrona@gmail.com                                               ture Activity Relationship (inverse QSAR), tackles the
Hit Discovery, Discovery Sciences, Innovative Medicines and Early                     problem from a different angle: rather than first gener-
Development Biotech Unit, AstraZeneca R&D Gothenburg,                                 ating a virtual library and then using a QSAR model to
43183 Mölndal, Sweden

                                         © The Author(s) 2017. This article is distributed under the terms of the Creative Commons Attribution 4.0 International License
                                         (http://creativecommons.org/licenses/by/4.0/), which permits unrestricted use, distribution, and reproduction in any medium,
                                         provided you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license,
                                         and indicate if changes were made. The Creative Commons Public Domain Dedication waiver (http://creativecommons.org/
                                         publicdomain/zero/1.0/) applies to the data made available in this article, unless otherwise stated.
Olivecrona et al. J Cheminform (2017) 9:48                                                                                  Page 2 of 14




score and search this library, inverse QSAR aims to map        that are more likely to satisfy the optimization require-
a favourable region in terms of predicted activity to the      ments than more complex structures [17].
corresponding molecular structures [8–10]. This is not a         In this study we propose a policy based RL approach
trivial problem: first the solutions of molecular descrip-     to tune RNNs for episodic tasks [16], in this case the
tors corresponding to the region need to be resolved           task of generating molecules with given desirable prop-
using the QSAR model, and these then need be mapped            erties. Through learning an augmented episodic likeli-
back to the corresponding molecular structures. The fact       hood which is a composite of prior likelihood [17] and a
that the molecular descriptors chosen need to be suitable      user defined scoring function, the method aims to fine-
both for building a forward predictive QSAR model as           tune an RNN pre-trained on the ChEMBL database [20]
well as for translation back to molecular structure is one     towards generating desirable compounds. Compared
of the major obstacles for this type of approach.              to maximum likelihood estimation finetuning [13], this
  The Recurrent Neural Network (RNN) is commonly               method can make use of negative as well as continuous
used as a generative model for data of sequential nature,      scores, and may reduce the risk of catastrophic forgetting
and have been used successfully for tasks such as natu-        [21]. The method is applied to several different tasks of
ral language processing [11] and music generation [12].        molecular de novo design, and an investigation was car-
Recently, there has been an increasing interest in using       ried out to illustrate how the method affects the behav-
this type of generative model for the de novo design of        iour of the generative model on a mechanistic level.
molecules [13–15]. By using a data-driven method that
attempts to learn the underlying probability distribution      Methods
over a large set of chemical structures, the search over the   Recurrent neural networks
chemical space can be reduced to only molecules seen as        A recurrent neural network is an architecture of neural
reasonable, without introducing the rigidity of rule based     networks designed to make use of the symmetry across
approaches. Segler et al. [13] demonstrated that an RNN        steps in sequential data while simultaneously at every
trained on the canonicalized SMILES representation of          step keeping track of the most salient information of pre-
molecules can learn both the syntax of the language as well    viously seen steps, which may affect the interpretation of
as the distribution in chemical space. They also show how      the current one [22]. It does so by introducing the con-
further training of the model using a focused set of actives   cept of a cell (Fig. 1). For any given step t, the cellt is a
towards a biological target can produce a fine-tuned model     result of the previous cellt−1 and the current input xt−1.
which generates a high fraction of predicted actives.          The content of cellt will determine both the output at
  In two recent studies, reinforcement learning (RL) [16]      the current step as well as influence the next cell state.
was used to fine tune pre-trained RNNs. Yu et al. [15] use     The cell thus enables the network to have a memory of
an adversarial network to estimate the expected return         past events, which can be used when deciding how to
for state-action pairs sampled from the RNN, and by            interpret new data. These properties make an RNN par-
increasing the likelihood of highly rated pairs improves       ticularly well suited for problems in the domain of natu-
the generative network for tasks such as poem genera-          ral language processing. In this setting, a sequence of
tion. Jaques et al. [17] use Deep Q-learning to improve a      words can be encoded into one-hot vectors the length of
pre-trained generative RNN by introducing two ways to          our vocabulary X. Two additional tokens, GO and EOS,
score the sequences generated: one is a measure of how         may be added to denote the beginning and end of the
well the sequences adhere to music theory, and one is          sequence respectively.
the likelihood of sequences according to the initial pre-
trained RNN. Using this concept of prior likelihood they       Learning the data
reduce the risk of forgetting what was initially learnt by     Training an RNN for sequence modeling is typically done
the RNN, compared to a reward based only on the adher-         by maximum likelihood estimation of the next token xt
ence to music theory. The authors demonstrate significant
improvements over both the initial RNN as well as an RL
                                                                    P (x1 )            P (x2 )           P (x3 )          P (EOS)
only approach. They later extend this method to several
other tasks including the generation of chemical struc-
tures, and optimize toward molecular properties such as            Cellt=1            Cellt=2           Cellt=3           Cellt=4
cLogP [18] and QED drug-likeness [19]. However, they
report that the method is dependent on a reward function              GO                 x1                x2                x3
incorporating handwritten rules to penalize undesirable         Fig. 1 Learning the data. Depiction of maximum likelihood training
types of sequences, and even then can lead to exploitation      of an RNN. x t are the target sequence tokens we are trying to learn by
of the reward resulting in unrealistically simple molecules     maximizing P(x t ) for each step
Olivecrona et al. J Cheminform (2017) 9:48                                                                                      Page 3 of 14




in the target sequence given tokens for the previous steps
                                                                      x1                  x2               x3                    EOS
(Fig. 1). At every step the model will produce a probabil-
ity distribution over what the next character is likely to
be, and the aim is to maximize the likelihood assigned to          Cellt=1           Cellt=2             Cellt=3                Cellt=4
the correct token:
                                                                       GO
                   T
                   
                                t      t−1         1            Fig. 2 Generating sequences. Sequence generation by a trained
      J (�) = −          log P(x | x         ,...,x )           RNN. Every timestep t we sample the next token of the sequence x t
                   t=1                                          from the probability distribution given by the RNN, which is then fed
                                                                in as the next input
The cost function J (�), often applied to a subset of all
training examples known as a batch, is minimized with
respect to the network parameters . Given a predicted
log likelihood log P of the target at step t, the gradient     based on a single character, except for atom types which
of the prediction with respect to  is used to make an         comprise two characters such as “Cl” and “Br” and spe-
update of . This method of fitting a neural network is        cial environments denoted by square brackets (e.g [nH]),
called back-propagation. Due to the architecture of the        where they are considered as one token. This method of
RNN, changing the network parameters will not only             tokenization resulted in 86 tokens present in the train-
affect the direct output at time t, but also affect the flow   ing data. Figure 3 exemplifies how a chemical structure
of information from the previous cell into the current         is translated to both the SMILES and one-hot encoded
one iteratively. This domino-like effect that the recur-       representations.
rence has on back-propagation gives rise to some par-            There are many different ways to represent a single
ticular problems, and back-propagation applied to RNNs         molecule using SMILES. Algorithms that always rep-
is referred to as back-propagation through time (BPTT).        resent a certain molecule with the same SMILES are
   BPTT is dealing with gradients that through the chain-      referred to as canonicalization algorithms [26]. However,
rule contains terms which are multiplied by themselves         different implementations of the algorithms can still pro-
many times, and this can lead to a phenomenon known            duce different SMILES.
as exploding and vanishing gradients. If these terms are
not unity, the gradients quickly become either very large      Reinforcement learning
or very small. In order to combat this issue, Hochreiter       Consider an Agent, that given a certain state s ∈ S has to
et al. introduced the Long-Short-Term Memory cell [23],        choose which action a ∈ A(s) to take, where S is the set
which through a more controlled flow of information can        of possible states and A(s) is the set of possible actions
decide what information to keep and what to discard. The       for that state. The policy π(a | s) of an Agent maps a
Gated Recurrent Unit is a simplified implementation of         state to the probability of each action taken therein.
the Long-Short-Term Memory architecture that achieves
much of the same effect at a reduced computational cost
[24].
                                                                 Graph:                             Cl                          NH

Generating new samples                                                                                              N
Once an RNN has been trained on target sequences, it
can then be used to generate new sequences that follow           SMILES:                                 ClCc1c[nH]cn1
the conditional probability distributions learned from
the training set. The first input—the GO token—is given                                    Cl   C   c     1     c   nH      c     n    1
and at every timestep after we sample an output token xt                             C     0    1    0    0     0       0   0     0    0

from the predicted probability distribution P(X t ) over                              c    0    0   1     0     1       0   1     0    0

our vocabulary X and use xt as our next input. Once the          One-hot             n     0    0    0    0     0       0   0     1    0

EOS token is sampled, the sequence is considered fin-            encoding:            1    0    0    0    1     0       0   0     0    1

ished (Fig. 2).                                                                     nH     0    0    0    0     0       1   0     0    0

                                                                                     Cl    1    0    0    0     0       0   0     0    0

Tokenizing and one‑hot encoding SMILES                          Fig. 3 Three representations of 4-(chloromethyl)-1H-imidazole.
A SMILES [25] represents a molecule as a sequence               Depiction of a one-hot representation derived from the SMILES of a
of characters corresponding to atoms as well as spe-            molecule. Here a reduced vocabulary is shown, while in practice a
                                                                much larger vocabulary that covers all tokens present in the training
cial characters denoting opening and closure of rings
                                                                data is used
and branches. The SMILES is, in most cases, tokenized
Olivecrona et al. J Cheminform (2017) 9:48                                                                        Page 4 of 14




Many problems in reinforcement learning are framed as           In “Target activity guided structure generation“ section
Markov decision processes, which means that the cur-            the change in policy between the prior and the finetuned
rent state contains all information necessary to guide our      model is investigated, providing justification for the sec-
choice of action, and that nothing more is gained by also       ond point.
knowing the history of past states. For most real prob-
lems, this is an approximation rather than a truth; how-        The prior network
ever, we can generalize this concept to that of a partially     Maximum likelihood estimation was employed to
observable Markov decision process, in which the Agent          train the initial RNN composed of 3 layers with 1024
can interact with an incomplete representation of the           Gated Recurrent Units (forget bias 5) in each layer.
environment. Let r(a | s) be the reward which acts as a         The RNN was trained on the RDKit [27] canoni-
measurement of how good it was to take an action       at a    cal SMILES of 1.5 million structures from ChEMBL
certain state, and the long-term return G(at , St = Tt rt )     [20] where the molecules were restrained to contain-
as the cumulative rewards starting from t collected up          ing between 10 and 50 heavy atoms and elements
to time T. Since molecular desirability in general is only      ∈ {H, B, C, N , O, F , Si, P, S, Cl, Br, I}. The model was
sensible for a completed SMILES, we will refer only to          trained with stochastic gradient descent for 50,000 steps
the return of a complete sequence.                              using a batch size of 128, utilizing the Adam optimizer
  What reinforcement learning concerns, given a set             [28] (β1 = 0.9, β2 = 0.999, and ǫ = 10−8) with an initial
of actions taken from some states and the rewards thus          learning rate of 0.001 and a 0.02 learning rate decay every
received, is how to improve the Agent policy in such a          100 steps. Gradients were clipped to [−3, 3]. Tensorflow
way as to increase the expected return E[G]. A task which       [29] was used to implement the Prior as well as the RL
has a clear endpoint at step T is referred to as an episodic    Agent.
task [16], where T corresponds to the length of the epi-
sode. Generating a SMILES is an example of an episodic          The agent network
task, which ends once the EOS token is sampled.                 We now frame the problem of generating a SMILES
  The states and actions used to train the agent can be         representation of a molecule with specified desirable
generated both by the agent itself or by some other             properties via an RNN as a partially observable Markov
means. If they are generated by the agent itself the learn-     decision process, where the agent must make a decision
ing is referred to as on-policy, and if they are generated by   of what character to choose next given the current cell
some other means the learning is referred to as off-policy      state. We use the probability distributions learnt by the
[16].                                                           previously described prior model as our initial prior pol-
  There are two different approaches often used in rein-        icy. We will refer to the network using the prior policy
forcement learning to obtain a policy: value based RL,          simply as the Prior, and the network whose policy has
and policy based RL [16]. In value based RL, the goal is to     since been modified as the Agent. The Agent is thus
learn a value function that describes the expected return       also an RNN with the same architecture as the Prior.
from a given state. Having learnt this function, a policy       The task is episodic, starting with the first step of the
can be determined in such a way as to maximize the              RNN and ending when the EOS token is sampled. The
expected value of the state that a certain action will lead     sequence of actions A = a1 , a2 , . . . , aT during this epi-
to. In policy based RL on the other hand, the goal is to        sode represents the SMILES generated   and the product
directly learn a policy. For the problem addressed in this      of the action probabilities P(A) = Tt=1 π(at | st ) repre-
study, we believe that policy based methods is the natural      sents the model likelihood of the sequence formed. Let
choice for three reasons:                                       S(A) ∈ [−1, 1] be a scoring function that rates the desir-
                                                                ability of the sequences formed using some arbitrary
  ••  Policy based methods can learn explicitly an optimal      method. The goal now is to update the agent policy π
      stochastic policy [16], which is our goal.                from the prior policy πPrior in such a way as to increase
  ••  The method used starts with a prior sequence model.       the expected score for the generated sequences. How-
      The goal is to finetune this model according to some      ever, we would like our new policy to be anchored to the
      specified scoring function. Since the prior model         prior policy, which has learnt both the syntax of SMILES
      already constitutes a policy, learning a finetuned        and distribution of molecular structure in ChEMBL [13].
      policy might require only small changes to the prior      We therefore denote an augmented likelihood log P(A)U
      model.                                                    as a prior likelihood modulated by the desirability of a
  ••  The episodes in this case are short and fast to sample,   sequence:
      reducing the impact of the variance in the estimate of
                                                                     log P(A)U = log P(A)Prior + σ S(A)
      the gradients.
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                Page 5 of 14




where σ is a scalar coefficient. The return G(A) of a                          In all the tasks investigated below, the scoring func-
sequence A can in this case be seen as the agreement                         tion is fixed during the training of the Agent. If instead
between the Agent likelihood log P(A)A and the aug-                          the scoring function used is defined by a discriminator
mented likelihood:                                                           network whose task is to distinguish sequences generated
                                                                             by the Agent from ‘real’ SMILES (e.g. a set of actives),
     G(A) = −[log P(A)U − log P(A)A ]2                                       the method could be described as a type of Generative
The goal of the Agent is to learn a policy which maxi-                       Adversarial Network [31], where the Agent and the dis-
mizes the expected return, achieved by minimiz-                              criminator would be jointly trained in a game where they
ing the cost function J (�) = −G. The fact that we                           both strive to beat the other. This is the approach taken
describe the target policy using the policy of the                           by Yu et al. [15] to finetune a pretrained sequence model
Prior and the scoring function enables us to formu-                          for poem generation. Guimaraes et al. demonstrates how
late this cost function. In the Additional file 1 we show                    such a method can be combined with a fixed scoring
how this approach can be described using a REIN-                             function for molecular de novo design [32].
FORCE [30] algorithm with a final step reward of
r(t) = [log P(A)U − log P(A)A ]2 / log P(A)A. We believe                     The DRD2 activity model
this is a more natural approach to the problem than                          In one of our studies the objective of the Agent is to gen-
REINFORCE algorithms directly using rewards of S(A)                          erate molecules that are predicted to be active against a
or log P(A)Prior + σ S(A). In “Learning to avoid sulphur”                    biological target. The dopamine type 2 receptor DRD2
section we compare our approach to these methods. The                        was chosen as the target, and corresponding bioactiv-
Agent is trained in an on-policy fashion on batches of                       ity data was extracted from ExCAPE-DB [33]. In this
128 generated sequences, making an update to π after                         dataset there are 7218 actives (pIC50 > 5) and 343204
every batch has been generated and scored. A standard                        inactives (pIC50 < 5). A subset of 100,000 inactive com-
gradient descent optimizer with a learning rate of 0.0005                    pounds was randomly selected. In order to decrease the
was used and gradients were clipped to [−3, 3].                              nearest neighbour similarity between the training and
  Figure 4 shows an illustration of how the Agent, ini-                      testing structures [34–36], the actives were grouped in
tially identical to the Prior, is trained using reinforcement                clusters based on their molecular similarity. The Jaccard
learning. The training shifts the probability distribution                   [37] index, for binary vectors also known as the Tani-
from that of the Prior towards a distribution modulated                      moto similarity, based on the RDKit implementation of
by the desirability of the structures. This method adopts                    binary Extended Connectivity Molecular Fingerprints
a similar concept to Jaques et al. [17], while using a pol-                  with a diameter of 6 (ECFP6 [38]) was used as a simi-
icy based RL method that introduces a novel cost func-                       larity measure and the actives were clustered using the
tion with the aim of addressing the need for handwritten                     Butina clustering algorithm [39] in RDKit with a cluster-
rules and the issues of generating structures that are too                   ing cutoff of 0.4. In this algorithm, centroid molecules
simple.                                                                      will be selected, and everything with a similarity higher



                                                        SMILES from ChEMBL




                                                              Prior network                  Scoring function


                                                                         Augmented Likelihood


                                             Update Agent
                                              Likelihood


                                                                           Generate sequences
               Initialize Agent              Agent network                                                      SMILES strings

 Fig. 4 The Agent. Illustration of how the model is constructed. Starting from a Prior network trained on ChEMBL, the Agent is trained using the
 augmented likelihood of the SMILES generated
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                                   Page 6 of 14




than 0.4 to these centroids will be assigned to the same                                     halogens were all likely as well. Corresponding log likeli-
cluster. The centroids are chosen such as to maximize the                                    hoods were −0.3 for “C”, −2.7 for “N”, −1.8 for “O”, and
number of molecules that are assigned to any cluster. The                                    −5.0 for “F” and “Cl”.
clusters were sorted by size and iteratively assigned to the                                   A few (unsurprising) observations:
test, validation, and training sets (assigned 4 clusters each
iteration) to give a distribution of 16, 16, and 46 of the clusters                            ••  Once the aromatic “n” has been sampled, the model
respectively. The inactive compounds, of which less than                                           has come to expect a ring opening (i.e. a number),
0.5% were found to belong to any of the clusters formed                                            since aromatic moieties by definition are cyclic.
by the actives, were split randomly into the three sets                                        ••  Once an aromatic ring has been opened, the aromatic
using the same ratios.                                                                             atoms “c”, “n”, “o”, and “s” become probable, until 5 or
  A support vector machine (SVM) classifier with a                                                 6 steps later when the model thinks it is time to close
Gaussian kernel was built in Scikit-learn [40] on the                                              the ring.
training set as a predictive model for DRD2 activity. The                                      ••  The model has learnt the RDKit canonicalized
optimal C and Gamma values utilized in the final model                                             SMILES format of increasing ring numbers, and
were obtained from a grid search for the highest ROC-                                              expects the first ring to be numbered “1”. Ring num-
AUC performance on the validation set.                                                             bers can be reused, as in the two first rings in this
                                                                                                   example. Only once “1” has been sampled does it
Results and discussion                                                                             expect a ring to be numbered “2” and so on.
Structure generation by the Prior
After the initial training, 94% of the sequences gener-                                      Learning to avoid sulphur
ated by the Prior as described in “Generating new sam-                                       As a proof of principle the Agent was first trained to gen-
ples” section corresponded to valid molecular structures                                     erate molecules which do not contain sulphur. The method
according to RDKit [27] parsing, out of which 90% are                                        described in “The Agent network” is compared with three
novel structures outside of the training set. A set of ran-                                  other policy gradient based methods. The first alternative
domly chosen structures generated by the Prior, as well                                      method is the same as the Agent method, with the only
as by Agents trained in the subsequent examples, are                                         difference that the loss is defined on an action basis rather
shown in the Additional file 2. The process of generating                                    than on an episodic one, resulting in the cost function:
a SMILES by the Prior is illustrated in Fig. 5. For every
                                                                                                                                                                        2
token in the generated SMILES sequence, the conditional
                                                                                                        T
                                                                                                        
probability distribution over the vocabulary at this step                                    J (�) =             (log πPrior (at , st ) − log π� (at , st )) + σ S(A)
according to the Prior is displayed. The sequence of dis-                                                t=0

tributions are depicted in Fig. 5. For the first step, when                                  We refer to this method as ‘Action basis’. The second alter-
no information other than the initial GO token is present,                                   native is a REINFORCE algorithm with a reward of S(A)
the distribution is an approximation of the distribution                                     given at the last step. This method is similar to the one
of first tokens for the SMILES in the ChEMBL training                                        used by Silver et al. to train the policy network in AlphaGo
set. In this case “O” was sampled, but “C”, “N”, and the                                     [41], as well as the method used by Yu et al. [15]. We refer



                     E
                                                                                                                         0
                     =
                      4
                      3
                      2
                      1




        Characters
                      )
                                                                                                                       −5
                      (
                     Cl
                      F
                      s
                      S
                      o                                                                                              −10
                     O
                      n
                     N
                      c
                     C
                                                                                                                     −15
                          O=C ( N C 1 C C 1 ) C 1 C C C N ( C C n 2 c c ( C ( F ) ( F ) F ) c c c 2 =O ) C 1 E

                                                       Sampled SMILES                                        loge P                      Structure
 Fig. 5 How the model thinks while generating the molecule on the right. Conditional probability over the next token as a function of previously
 chosen ones according to the model. On the y-axis is shown the probability distribution for the character to be choosen at the current step, and on
 the x-axis is shown the character that in this instance was sampled. E = EOS
Olivecrona et al. J Cheminform (2017) 9:48                                                                                      Page 7 of 14




to this method as ‘REINFORCE’. The corresponding cost                         All the models were trained for 1000 steps starting from
function can be written as:                                                   the Prior and 12,800 SMILES sequences were sampled
                                                                              from all the models as well as the Prior. A learning rate of
                       T
                                                                             0.0005 was used for the Agent and Action basis methods,
      J (�) = S(A)            log π� (at , st )
                                                                              and 0.0001 for the two REINFORCE methods. The val-
                        t=0
                                                                              ues of σ used were 2 for the Agent and ‘REINFORCE +
A variation of this method that considers prior likeli-                       Prior’, and 8 for ‘Action basis’. To explore what effect the
hood is defined by changing the reward from S(A) to                           training has on the structures generated, relevant prop-
S(A) + log P(A)Prior. This method is referred to as ‘REIN-                    erties for non sulphur containing structures generated
FORCE + Prior’, with the cost function:                                       by both the Prior and the other models were compared.
                                                                              The molecular weight, cLogP, the number of rotatable
                                                  T
                                                                             bonds, and the number of aromatic rings were all calcu-
      J (�) = [log P(A)Prior + σ S(A)]                  log π� (at , st )
                                                                              lated using RDKit. The experiment was repeated three
                                                  t=0
                                                                              times with different random seeds. The results are shown
Note that the last method by nature strives to generate                       in Table 1 and randomly selected SMILES generated by
only the putative sequence with the highest reward. In                        the Prior and the different models can be seen in Table 2.
contrast to the Agent, the optimal policy for this method is                  For the ‘REINFORCE’ method, where the sole aim is to
not stochastic. This tendency could be restrained by intro-                   generate valid SMILES that do not contain sulphur, the
ducing a regularizing policy entropy term. However, it was                    model quickly learns to exploit the reward funtion by
found that such regularization undermined the models                          generating sequences containing predominately ‘C’. This
ability to produce valid SMILES. This method is therefor                      is not surprising, since any sequence consisting only of
dependent on only training sufficiently long for the model                    this token always gets rewarded. For the ‘REINFORCE
to reach a point where highly scored sequences are gener-                     + Prior’ method, the inclusion of the prior likelihood in
ated, without being settled in a local minima. The experi-                    the reward function means that this is no longer a viable
ment aims to answer the following questions:                                  strategy (the sequences would be given a low prior prob-
                                                                              ability). The model instead tries to find the structure with
  •• Can the models achieve the task of generating valid                      the best combination of score and prior likelihood, but as
      SMILES corresponding to structures that do not con-                     is evident from the SMILES generated and the statistics
      tain sulphur?                                                           shown in Table 1, this results in small, simplistic struc-
  •• Will the models exploit the reward function by converg-                  tures being generated. Thus, both REINFORCE algo-
      ing on naïve solutions such as ‘C’ if not imposed hand-                 rithms managed to achieve high scores according to the
      written rules?                                                          scoring function, but poorly represented the Prior. Both
  •• Are the distributions of physical chemical properties for                the Agent and the ‘Action basis’ methods have explicitly
      the generated structures similar to those of sulphur                    specified target policies. For the ‘Action basis’ method the
      free structures generated by the Prior?                                 policy is specified exactly on a stepwise level, while for
                                                                              the Agent the target policy is only specified to the like-
The task is defined by the following scoring function:                        lihoods of entire sequences. Although the ‘Action basis’
                                                                             method generates structures that are more similar to the
             1        if valid and no S                                      Prior than the two REINFORCE methods, it performed
     S(A) = 0          if not valid                                           worse than the Agent despite the higher value of σ used
              −1 if contains S
                                                                              while also being slower to learn. This may be due to the

Table 1 Comparison of model performance and properties for non-sulphur containing structures generated by the two
models
Model                                   Prior                   Agent             Action basis       REINFORCE           REINFORCE + Prior

Fraction of valid SMILES                0.94 ± 0.01             0.95 ± 0.01       0.95 ± 0.01        0.98 ± 0.00         0.98 ± 0.00
Fraction without sulphur                0.66 ± 0.01             0.98 ± 0.00       0.92 ± 0.02        0.98 ± 0.00         0.92 ± 0.01
Average molecular weight                371 ± 1.70               367 ± 3.30       372 ± 0.94          585 ± 27.4         232 ± 5.25
Average cLogP                           3.36 ± 0.04             3.37 ± 0.09       3.39 ± 0.02        11.3 ± 0.85         3.05 ± 0.02
Average NumRotBonds                     5.39 ± 0.04             5.41 ± 0.07       6.08 ± 0.04        30.0 ± 2.17          2.8 ± 0.11
Average NumAromRings                    2.26 ± 0.02             2.26 ± 0.02       2.09 ± 0.02        0.57 ± 0.04         2.11 ± 0.02
Properties reported as Mean ± SD
Olivecrona et al. J Cheminform (2017) 9:48                                                                               Page 8 of 14




Table 2 Randomly selected SMILES generated by the different models
Model                                                             Sampled SMILES

Prior                                                             CCOC(=O)C1=C(C)OC(N)=C(C#N)C1c1ccccc1C(F)(F)F
                                                                  COC(=O)CC(C)=NNc1ccc(N(C)C)cc1[N+](=O)[O-]
                                                                  Cc1ccccc1CNS(=O)(=O)c1ccc2c(c1)C(=O)C(=O)N2
Agent                                                             CC(C)(C)NC(=O)c1ccc(OCc2ccccc2C(F)(F)F)nc1-c1ccccc1
                                                                  CC(=O)NCC1OC(=O)N2c3ccc(-c4cccnc4)cc3OCC12
                                                                  OCCCNCc1cccc(-c2cccc(-c3nc4ccccc4[nH]3)c2OCCOc2ncc(Cl)cc2Br)c1
Action level                                                      CCN1CC(C)(C)OC(=O)c2cc(-c3ccc(Cl)cc3)ccc21
                                                                  CCC(CC)C(=O)Nc1ccc2cnn(-c3ccc(C(C)=O)cc3)c2c1
                                                                  CCCCN1C(=O)c2ccccc2NC1c1ccc(OC)cc1
REINFORCE                                                         CC1CCCCC12NC(=O)N(CC(=O)Nc1ccccc1C(=O)O)C2=O
                                                                  CCCCCCCCCCCCCCCCCCCCCCCCCCCCNC(=O)OCCCCCC
                                                                  CCCCCCCCCCCCCCCCCCCCCC1CCC(O)C1(CCC)CCCCCCCCCCCCCCC
REINFORCE + Prior                                                 Nc1ccccc1C(=O)Oc1ccccc1
                                                                  O=c1cccccc1Oc1ccccc1
                                                                  Nc1ccc(-c2ccccc2O)cc1



less restricted target policy of the Agent, which could
facilitate optimization. The Agent achieved the same                            1
fraction of sulphur free structures as the REINFORCE
algorithms, while seemingly doing a much better job of

                                                                  Average J
representing the Prior. This is indicated by the similar-                      0.7
ity of the properties of the generated structures shown
in Table 1 as well as the SMILES themselves shown in
Table 2.
                                                                              0.25
Similarity guided structure generation                                               0   200    400      600       800     1,000
The second task investigated was that of generating                                            Training steps
structures similar to a query structure. The Jaccard index
[37] Ji,j of the RDKit implementation of FCFP4 [38] fin-                                 Canonical prior k = 1      σ = 15
gerprints was used as a similarity measure between mol-                                  Canonical prior k = 0.7    σ = 12
ecules i and j. Compared to the DRD2 activity model                                      Reduced prior k = 1        σ = 15
                                                                                         Reduced prior k = 0.7      σ = 12
(“The DRD2 activity model” section), the feature invari-
                                                                                         Reduced prior k = 0.7      σ = 15
ant version of the fingerprints and the smaller diameter 4
was used in order to get a more fuzzy similarity measure.        Fig. 6 Average similarity J of generated structures as a function
                                                                 of training steps. Difference in learning dynamics for the Agents
The scoring function was defined as:
                                                                 based on the canonical Prior, and those based on a reduced Prior
                             min{Ji,j , k}                       where everything more similar than J = 0.5 to Celecoxib have been
        S(A) = −1 + 2 ×                                          removed
                                 k
This definition means that an increase in similarity is
only rewarded up to the point of k ∈ [0, 1], as well as scal-     Celecoxib itself as well as many other similar struc-
ing the reward from −1 (no overlap in the fingerprints          tures appear in the ChEMBL training set used to build
between query and generated structure) to 1 (at least k         the Prior. An interesting question is whether the Agent
degree of overlap). Celecoxib was chosen as our query           could succeed in generating Celecoxib when these struc-
structure, and we first investigated whether Celecoxib          tures are not part of the chemical space covered by the
itself could be generated by using the high values of k = 1     Prior. To investigate this, all structures with a similar-
and σ = 15. The Agent was trained for 1000 steps. After a       ity to Celecoxib higher than 0.5 (corresponding to 1804
100 training steps the Agent starts to generate Celecoxib,      molecules) were removed from the training set and a
and after 200 steps it predominately generates this struc-      new reduced Prior was trained. The prior likelihood
ture (Fig. 6).                                                  of Celecoxib for the canonical and reduced Priors was
Olivecrona et al. J Cheminform (2017) 9:48                                                                      Page 9 of 14




compared, as well as the ability of the models to gener-       applications, we might be more interested in finding
ate structures similar to Celecoxib. As expected, the          structures with modest similarity to our query mol-
prior probability of Celecoxib decreased when similar          ecules rather than very close analogues. For example,
compounds were removed from the training set from              one of the structures sampled after 200 steps shown
loge P = −12.7 to loge P = −19.2, representing a reduc-        in Fig. 7 displays a type of scaffold hopping where the
tion in likelihood of a factor of 700. An Agent was then       sulphur functional group on one of the outer aromatic
trained using the same hyperparameters as before, but on       rings has been fused to the central pyrazole. The simi-
the reduced Prior. After 400 steps, the Agent again man-       larity to Celecoxib of this structure is 0.4, which may be
aged to find Celecoxib, albeit requiring more time to do       a more interesting solution for scaffold-hopping pur-
so. After 1000 steps, Celecoxib was the most commonly          poses. One can choose hyperparameters and similarity
generated structure (about a third of the generated struc-     criterion tailored to the desired output. Other types of
tures), followed by demethylated Celecoxib (also a third)      similarity measures such as pharmacophoric finger-
whose SMILES is more likely according to the Prior with        prints [42], Tversky substructure similarity [43], or
loge P = −15.2 but has a lower similarity ( J = 0.87),         presence/absence of certain pharmacophores could also
resulting in an augmented likelihood equal to that of          be explored.
Celecoxib.
   These experiments demonstrate that the Agent can be         Target activity guided structure generation
optimized using fingerprint based Jaccard similarity as        The third example, perhaps the one most interesting
the objective, but making copies of the query structure is     and relevant for drug discovery, is to optimize the Agent
hardly useful. A more useful example is that of generating     towards generating structures with predicted biologi-
structures that are moderately to the query structure. The     cal activity. This can be seen as a form of inverse QSAR,
Agent was therefore trained for 3000 steps, starting from      where the Agent is used to implicitly map high predicted
both the canonical as well as the reduced Prior, using         probability of activity to molecular structure. DRD2 was
k = 0.7 and σ = 12. The Agents based on the canonical          chosen as the biological target. The clustering split of the
Prior quickly converge to their targets, while the Agents      DRD2 activity dataset as described in “The DRD2 activity
based on the reduced Prior converged more slowly. For          model” section resulted in 1405, 1287, and 4526 actives
the Agent based on the reduced Prior where k = 1, the          in the test, validation, and training sets respectively. The
fact that Celecoxib and demethylated Celecoxib are given       average similarity to the nearest neighbour in the train-
similar augmented likelihoods means that the average           ing set for the test set compounds was 0.53. For a random
similarity converges to around 0.9 rather than 1.0. For        split of actives in sets of the same sizes this similarity
the Agent based on the reduced Prior where k = 0.7, the        was 0.69, indicating that the clustering had significantly
lower prior likelihood of compounds similar to Celecoxib       decreased training-test set similarity which mimics the
translates to a lower augmented likelihood, which lowers       hit finding practice in drug discovery to identify diverse
the average similarity of the structures generated by the      hits to the training set. Most of the DRD2 actives are also
Agent.                                                         included in the ChEMBL dataset used to train the Prior.
   To explore whether this reduced prior likelihood could      To explore the effect of not having the known actives
be offset with a higher value of σ, an Agent starting from     included in the Prior, a reduced Prior was trained on a
the reduced Prior was trained using σ = 15. Though tak-        reduced subset of the ChEMBL training set where all
ing slightly more time to converge than the Agent based        DRD2 actives had been removed.
on the canonical Prior, this Agent too could converge to          The optimal hyperparameters found for the SVM activ-
the target similarity. The learning curves for the different   ity model were C = 27 , γ = 2−6, resulting in a model
model is shown in Fig. 6.                                      whose performance is shown in Table 3. The good per-
   An illustration of how the type of structures generated     formance in general can be explained by the apparent dif-
by the Agent evolves during training is shown in Fig. 7.       ference between actives and inactive compounds as seen
For the Agent based on the reduced Prior with k = 0.7          during the clustering, and the better performance on the
and σ = 15, three structures were randomly sampled             test set compared to the validation set could be due to
every 100 training steps from step 0 up to step 400. At        slightly higher nearest neighbour similarity to the train-
first, the structures are not similar to Celecoxib. After      ing actives (0.53 for test actives and 0.48 for validation
200 steps, some features from Celecoxib have started to        actives).
emerge, and after 300 steps the model generates mostly            The output of the DRD2 model for a given structure
close analogues of Celecoxib.                                  is an uncalibrated predicted probability of being active
   We have investigated how various factors affect the         Pactive. This value is used to formulate the following scor-
learning behaviour of the Agent. In real drug discovery        ing function:
Olivecrona et al. J Cheminform (2017) 9:48                                                                                              Page 10 of 14




                                                                    Celecoxib




                 0                           100                           200                       300                         400
                                                                  Training steps
  Fig. 7 Evolution of generated structures during training Structures sampled every 100 training steps during the training of the Agent towards
  similarity to Celecoxib with k = 0.7 and σ = 15




                                                                                 generated by the reduced Prior to 0.96 for structures gen-
         S(A) = −1 + 2 × Pactive
                                                                                 erated by the corresponding Agent network (Table 4). To
The model was trained for 3000 steps using σ = 7. After                          see how well the structure-activity-relationship learnt by
training, the fraction of predicted actives according to                         the activity model is transferred to the type of structures
the DRD2 model increased from 0.02 for structures                                generated by the Agent RNN, the fraction of compounds
                                                                                 with an ECFP6 Jaccard similarity greater than 0.4 to any
                                                                                 active in the training and test sets was calculated.
                                                                                   In some cases, the model recovered exact matches
Table 3 Performance of the DRD2 activity model                                   from the training and test sets (c.f. Segler et al. [13]). The
Set                    Training              Validation             Test         fraction of recovered test actives recovered by the canon-
                                                                                 ical and reduced Prior were 1.3 and 0.3% respectively.
Accuracy               1.00                  0.98                   0.98
                                                                                 The Agent derived from the canonical Prior managed
ROC-AUC                1.00                  0.99                   1.00
                                                                                 to recover 13% test actives; the Agent derived from the
Precision              1.00                  0.96                   0.97
                                                                                 reduced Prior recovered 7%. For the Agent derived from
Recall                 1.00                  0.73                   0.82
                                                                                 the reduced Prior, where the DRD2 actives were excluded
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                   Page 11 of 14




Table 4 Comparison of properties for structures gener-                             generating a test set active: the difference between the
ated by the canonical Prior, the reduced Prior, and corre-                         two Priors is directly mirrored by their corresponding
sponding Agents                                                                    Agents. Apart from generating a higher fraction of struc-
Model                                          Prior Agent Priora Agenta           tures that are predicted to be active, both Agents also
                                                                                   generate a significantly higher fraction of valid SMILES
Fraction valid SMILES                            0.94     0.99   0.94    0.99
                                                                                   (Table 4). Sequences that are not valid SMILES receive a
Fraction predicted actives                       0.03     0.97   0.02    0.96
                                                                                   score of −1, which means that the scoring function natu-
Fraction similar to train active                 0.02     0.79   0.02    0.75
                                                                                   rally encourages valid SMILES.
Fraction similar to test active                  0.01     0.46   0.01    0.38
                                                                                     A few of the test set actives generated by the Agent
Fraction of test actives recovered             13.5       126    2.85   72.6       based on the reduced Prior along with a few randomly
  (×10−3)
                                                                                   selected generated structures are shown together with
Probability of generating a test set             0.17 40.2       0.05   15.0
  active (×10−3)                                                                   their predicted probability of activity in Fig. 8. Encourag-
a                                                                                  ingly, the recovered test set actives vary considerably in
    DRD2 actives witheld from the training of the Prior
                                                                                   their structure, which would not have been the case had
                                                                                   the Agent converged to generating only a certain type of
from the Prior training set, this means that the model has                         very similar predicted active compounds.
learnt to generate “novel” structures that have been seen                            Removing the known actives from the training set of
neither by the DRD2 activity model nor the Prior, and are                          the Prior resulted in an Agent which shows a decrease
experimentally confirmed actives. We can formalize this                            in all metrics measuring the overlap between the known
observation by calculating the probability of a given gen-                         actives and the structures generated, compared to the
erated sequence belonging to the set of test actives. For                          Agent derived from the canonical Prior. Interestingly, the
the canonical and reduced Priors, this probability was                             fraction of predicted actives did not change significantly.
0.17 × 10−3 and 0.05 × 10−3 respectively. Removing the                             This indicates that the Agent derived from the reduced
actives from the Prior thus resulted in a threefold reduc-                         Prior has managed to find a similar chemical space to
tion in the probability of generating a structure from the                         that of the canonical Agent, with structures that are
set of test actives. For the Agents, the probabilities rose to                     equally likely to be predicted as active, but are less similar
15.0 × 10−3 and 40.2 × 10−3 respectively, corresponding                            to the known actives. Whether or not these compounds
to an enrichment of a factor of 250 over the Prior mod-                            are active will be dependent on the accuracy of the target
els. Again the consequence of removing the actives from                            activity model. Ideally, any predictive model to be used
the Prior was a threefold reduction in the probability of                          in conjunction with the generative model should cover a




           Pactive                  0.95                                0.95                            0.73                          0.66

                                                                          Recovered test actives




           Pactive                  1.00                                0.99                            0.98                          1.00

                                                                                Randomly selected
    Fig. 8 Structures designed by the Agent to target DRD2. Molecules generated by the Agent based on the reduced Prior. On the top are four of the
    test set actives that were recovered, and below are four randomly selected structures. The structures are annotated with the predicted probability of
    being active
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                                        Page 12 of 14




                                                    Prior                                                                  Agent
                 E                                                                                                                                                        0
                 =
                  4
                  3
                  2




    Characters
                  1
                  )                                                                                                                                                     −5
                  (
                 Cl
                  F
                  s
                  S
                  o                                                                                                                                                   −10
                 O
                  n
                 N
                  c
                 C
                                                                                                                                                                      −15
                      CO c 1 c c c c c 1 N 1 CCN ( CCCCNC ( =O ) c 2 c c c c c 2 I ) CC 1 E   CO c 1 c c c c c 1 N 1 CCN ( CCCCNC ( =O ) c 2 c c c c c 2 I ) CC 1 E

                                           Sampled SMILES                                                          Sampled SMILES                                loge P
 Fig. 9 A (small) change of mind. The conditional probability distributions when the DRD2 test set active ‘COc1ccccc1N1CCN(CCCCNC(=O)
 c2ccccc2I)CC1’ is generated by the Prior and an Agent trained using the DRD2 activity model, for the case where all actives used to build the
 activity model have been removed from the Prior. E = EOS




broad chemical space within its domain of applicability,                                       intended region of chemical space which was not part of
since it initially has to assess representative structures of                                  the Prior. Further more, when trained towards generat-
the dataset used to build the Prior [13].                                                      ing predicted actives against the dopamine receptor type
  Figure 9 shows a comparison of the conditional prob-                                         2 (DRD2), the Agent generates structures of which more
ability distributions for the reduced Prior and its cor-                                       than 95% are predicted to be active, and could recover
responding Agent when a molecule from the set of test                                          test set actives even in the case where they were not
actives is generated. It can be seen that the changes are                                      included in either the activity model nor the Prior. Our
not drastic with most of the trends learnt by the Prior                                        results indicate that the method could be a useful tool for
being carried over to the Agent. However, a big change                                         drug discovery.
in the probability distribution even only at one step can                                        It is clear that the qualities of the Prior are reflected
have a large impact on the likelihood of the sequence and                                      in the corresponding Agents it produces. An exhaustive
could significantly alter the type of structures generated.                                    study which explores how parameters such as training set
                                                                                               size, model size, regularization [44, 45], and training time
Conclusion                                                                                     would influence the quality and variety of structures gen-
To summarize, we believe that an RNN operating on                                              erated by the Prior would be interesting. Another inter-
the SMILES representation of molecules is a promising                                          esting avenue for future research might be that of token
method for molecular de novo design. It is a data-driven                                       embeddings [46]. The method was found to be robust
generative model that does not rely on pre-defined build-                                      with respect to the hyperparameters σ and the learning
ing blocks and rules, which makes it clearly differentiated                                    rate.
from traditional methods. In this study we extend upon                                           All of the aforementioned examples used single param-
previous work [13–15, 17] by introducing a reinforce-                                          eter based scoring functions. In a typical drug discov-
ment learning method which can be used to tune the                                             ery project, multiple parameters such as target activity,
RNN to generate structures with certain desirable prop-                                        DMPK profile, synthetic accessibility etc. all need to be
erties through augmented episodic likelihood.                                                  taken into account simultaneously. Applying this type of
  The model was tested on the task of generating sulphur                                       multi-parametric scoring functions to the model is an
free molecules as a proof of principle, and the method                                         area requiring further research.
using augmented episodic likelihood was compared with
traditional policy gradient methods. The results indicate                                      Additional files
that the Agent can find solutions reflecting the underly-
ing probability distribution of the Prior, representing a                                        Additional file 1. Equivalence to REINFORCE. Proof that the method
                                                                                                 used can be described as a REINFORCE type algorithm.
significant improvement over both traditional REIN-
                                                                                                 Additional file 2. Generated structures. Structures generated by the
FORCE [30] algorithms as well as previously reported                                             canonical Prior and different Agents.
methods [17]. To evaluate if the model could be used
to generate analogues to a query structure, the Agent
was trained to generate structures similar to the drug                                         Abbreviations
Celecoxib. Even when all analogues of Celecoxib were                                           DMPK: drug metabolism and pharmacokinetics; DRD2: dopamine receptor D2;
removed from the Prior, the Agent could still locate the                                       QSAR: quantitive structure activity relationship; RNN: recurrent neural network;
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                            Page 13 of 14




RL: reinforcement Learning; Log: natural logarithm; BPTT: back-propagation        5.    Hartenfeller M, Zettl H, Walter M, Rupp M, Reisen F, Proschak E, Weggen
through time; A: sequence of tokens constituting a SMILES; Prior: an RNN                S, Stark H, Schneider G (2012) Dogs: reaction-driven de novo design of
trained on SMILES from ChEMBL used as a starting point for the Agent; Agent:            bioactive compounds. PLOS Comput Biol 8:1–12. doi:10.1371/journal.
an RNN derived from a Prior, trained using reinforcement learning; J: Jaccard           pcbi.1002380
index; ECFP6: Extended Molecular Fingerprints with diameter 6; SVM: support       6.    Schneider G, Geppert T, Hartenfeller M, Reisen F, Klenner A, Reutlinger
vector machine; FCFP4: Extended Molecular Fingerprints with diameter 4 and              M, Hähnke V, Hiss JA, Zettl H, Keppner S, Spänkuch B, Schneider P (2011)
feature invariants.                                                                     Reaction-driven de novo design, synthesis and testing of potential type II
                                                                                        kinase inhibitors. Future Med Chem 3(4):415–424. doi:10.4155/fmc.11.8
Authors’ contributions                                                            7.    Besnard J, Ruda GF, Setola V, Abecassis K, Rodriguiz RM, Huang X-P, Norval
MO contributed concept and implementation. All authors co-designed                      S, Sassano MF, Shin AI, Webster LA, Simeons FRC, Stojanovski L, Prat A,
experiments. All authors contributed to the interpretation of results. MO               Seidah NG, Constam DB, Bickerton GR, Read KD, Wetsel WC, Gilbert IH,
wrote the manuscript. HC, TB, and OE reviewed and edited the manuscript. All            Roth BL, Hopkins AL (2012) Automated design of ligands to polypharma-
authors read and approved the final manuscript.                                         cological profiles. Nature 492(7428):215–220. doi:10.1038/nature11691
                                                                                  8.    Miyao T, Kaneko H, Funatsu K (2016) Inverse qspr/qsar analysis for chemi-
Acknowledgements                                                                        cal structure generation (from y to x). J Chem Inf Model 56(2):286–299.
The authors thank Thierry Kogej and Christian Tyrchan for general assistance            doi:10.1021/acs.jcim.5b00628
and discussion, and Dominik Peters for his expertise in LATEX.                    9.    Churchwell CJ, Rintoul MD, Martin S Jr, Visco DP, Kotu A, Larson RS, Sillerud
                                                                                        LO, Brown DC, Faulon J-L (2004) The signature molecular descriptor: 3.
Competing interests                                                                     Inverse-quantitative structure-activity relationship of icam-1 inhibitory pep-
The authors declare that they have no competing interests.                              tides. J Mol Graph Model 22(4):263–273. doi:10.1016/j.jmgm.2003.10.002
                                                                                  10.   Wong WW, Burkowski FJ (2009) A constructive approach for discovering
Availability of data and materials                                                      new drug leads: using a kernel methodology for the inverse-qsar prob-
The source code and data supporting the conclusions of this article is                  lem. J Cheminform 1:44. doi:10.1186/1758-2946-1-4
available at https://github.com/MarcusOlivecrona/REINVENT, doi:10.5281/           11.   Mikolov T, Karafiát M, Burget L, Cernock‘y J, Khudanpur S (2010) Recur-
zenodo.572576.                                                                          rent neural network based language model. In: Kobayashi T, Hirose K,
Project name: REINVENT                                                                  Nakamura S (eds) 11th annual conference of the international speech
Project home page: https://github.com/MarcusOlivecrona/REINVENT                         communication association (INTERSPEECH 2010), Makuhari, Chiba, Japan.
Archived version: http://doi.org/10.5281/zenodo.572576                                  ISCA, 26–30 Sept 2010
Operating system: Platform independent                                            12.   Eck D, Schmidhuber J (2002) A first look at music composition using lstm
Programming language: Python                                                            recurrent neural networks. Technical report, Istituto Dalle Molle Di Studi
Other requirements: Python2.7, Tensorflow, RDKit, Scikit-learn                          Sull Intelligenza Artificiale
License: MIT.                                                                     13.   Segler MHS, Kogej T, Tyrchan C, Waller MP (2017) Generating focussed
                                                                                        molecule libraries for drug discovery with recurrent neural networks.
                                                                                        arXiv:1701.01329
Consent for publication                                                           14.   Gómez-Bombarelli R, Duvenaud DK, Hernáandez-Lobato JM, Aguilera-
Not applicable.                                                                         Iparraguirre J, Hirzel TD, Adams RP, Aspuru-Guzik A (2016) Automatic
                                                                                        chemical design using a data-driven continuous representation of
Ethics approval and consent to participate                                              molecules. CoRR. arXiv:1610.02415
Not applicable.                                                                   15.   Yu L, Zhang W, Wang J, Yu Y (2016) Seqgan: sequence generative adver-
                                                                                        sarial nets with policy gradient. CoRR. arXiv:1609.05473
Funding                                                                           16.   Sutton R, Barton A (1998) Reinforcement learning: an introduction, 1st
MO, HC, and OE are employed by AstraZeneca. TB has received funding from                edn. MIT Press, Cambridge
the European Union’s Horizon 2020 research and innovation program under the       17.   Jaques N, Gu S, Turner RE, Eck D (2016) Tuning recurrent neural networks
Marie Sklodowska-Curie grant agreement No 676434, “Big Data in Chemistry”               with reinforcement learning. CoRR. arXiv:1611.02796
(“BIGCHEM”, http://bigchem.eu). The article reflects only the authors’ view and   18.   Leo A, Hansch C, Elkins D (1971) Partition coefficients and their uses.
neither the European Commission nor the Research Executive Agency (REA) are             Chem Rev 71(6):525–616. doi:10.1021/cr60274a001
responsible for any use that may be made of the information it contains.          19.   Bickerton GR, Paolini GV, Besnard J, Muresan S, Hopkins AL (2012) Quantifying
                                                                                        the chemical beauty of drugs. Nat Chem 4:90–98. doi:10.1038/nchem.1243
                                                                                  20.   Gaulton A, Bellis LJ, Bento AP, Chambers J, Davies M, Hersey A, Light Y,
Publisher’s Note                                                                        McGlinchey S, Michalovich D, Al-Lazikani B, Overington JP (2012) Chembl:
Springer Nature remains neutral with regard to jurisdictional claims in pub-            a large-scale bioactivity database for drug discovery. Nucleic Acids Res
lished maps and institutional affiliations.                                             40:1100–1107. doi:10.1093/nar/gkr777 Version 22
                                                                                  21.   Goodfellow IJ, Mirza M, Xiao D, Courville A, Bengio Y (2013) An empirical
Received: 14 May 2017 Accepted: 23 August 2017                                          investigation of catastrophic forgetting in gradient-based neural net-
                                                                                        works. arXiv:1312.6211
                                                                                  22.   Goodfellow I, Bengio Y, Courville A (2016) Deep learning, 1st edn. MIT
                                                                                        Press, Cambridge
                                                                                  23.   Hochreiter S, Schmidhuber J (1997) Long short-term memory. Neural
                                                                                        Comput 9(8):1735–1780. doi:10.1162/neco.1997.9.8.1735
References
                                                                                  24.   Chung J, Gulcehre C, Cho K, Bengio Y (2014) Empirical evaluation of
1. Schneider G, Fechner U (2005) Computer-based de novo design of drug-
                                                                                        gated recurrent neural networks on sequence modeling. arXiv:1412.3555
    like molecules. Nat Rev Drug Discov 4(8):649–663. doi:10.1038/nrd1799
                                                                                  25.   SMILES. http://www.daylight.com/dayhtml/doc/theory/theory.smiles.
2. Böhm HJ (1992) The computer program ludi: a new method for the de
                                                                                        html. Accessed 7 Apr 2017
    novo design of enzyme inhibitors. J Comput Aided Mol Des 6(1):61–78.
                                                                                  26.   Weininger D, Weininger A, Weininger JL (1989) Smiles. 2. Algorithm for
    doi:10.1007/BF00124387
                                                                                        generation of unique smiles notation. J Chem Inf Comput Sci 29(2):97–
3. Gillet VJ, Newell W, Mata P, Myatt G, Sike S, Zsoldos Z, Johnson AP (1994)
                                                                                        101. doi:10.1021/ci00062a008
    Sprout: recent developments in the de novo design of molecules. J
                                                                                  27.   RDKit: open source cheminformatics. Version: 2016-09-3. http://www.
    Chem Inf Comput Sci 34(1):207–217. doi:10.1021/ci00017a027
                                                                                        rdkit.org/
4. Ruddigkeit L, Blum LC, Reymond JL (2013) Visualization and virtual
                                                                                  28.   Kingma DP, Ba J: Adam (2014) A method for stochastic optimization.
    screening of the chemical universe database gdb-17. J Chem Inf Model
                                                                                        CoRR. arXiv:1412.6980
    53(1):56–65. doi:10.1021/ci300535x
                                                                                  29.   Tensorflow. Version: 1.0.1. http://www.tensorflow.org
Olivecrona et al. J Cheminform (2017) 9:48                                                                                                       Page 14 of 14




30. Williams RJ (1992) Simple statistical gradient-following algorithms for           cluster small and large data sets. J Chem Inf Comput Sci 39(4):747–750.
    connectionist reinforcement learning. Mach Learn 8(3):229–256                     doi:10.1021/ci9803381
31. Goodfellow I, Pouget-Abadie J, Mirza M, Xu B, Warde-Farley D, Ozair S,      40.   Pedregosa F, Varoquaux G, Gramfort A, Michel V, Thirion B, Grisel O,
    Courville A, Bengio Y (2014) Generative adversarial nets. In: Ghahramani          Blondel M, Prettenhofer P, Weiss R, Dubourg V, Vanderplas J, Passos A,
    Z, Welling M, Cortes C, Lawrence ND, Weinberger KQ (eds) Advances in              Cournapeau D, Brucher M, Perrot M, Duchesnay E (2011) Scikit-learn:
    neural information processing systems 27 (NIPS 2014), Montreal, Quebec,           machine learning in Python. J Mach Learn Res 12:2825–2830 Version 0.17
    Canada. NIPS foundation, 8–13 Dec 2014                                      41.   Silver D, Huang A, Maddison CJ, Guez A, Sifre L, Van Den Driessche G,
32. Lima Guimaraes G, Sanchez-Lengeling B, Cunha Farias PL, Aspuru-Guzik A            Schrittwieser J, Antonoglou I, Panneershelvam V, Lanctot M et al (2016)
    (2017) Objective-reinforced generative adversarial networks (ORGAN) for           Mastering the game of go with deep neural networks and tree search.
    sequence generation models. arXiv:1705.10843                                      Nature 529(7587):484–489
33. Sun J, Jeliazkova N, Chupakin V, Golib-Dzib J-F, Engkvist O, Carlsson L,    42.   Reutlinger M, Koch CP, Reker D, Todoroff N, Schneider P, Rodrigues T, Sch-
    Wegner J, Ceulemans H, Georgiev I, Jeliazkov V, Kochev N, Ashby TJ,               neider G (2013) Chemically advanced template search (CATS) for scaffold-
    Chen H (2017) Excape-db: an integrated large scale dataset facilitating           hopping and prospective target prediction for ’orphan’ molecules. Mol
    big data analysis in chemogenomics. J Cheminform 9(1):17. doi:10.1186/            Inform 32(2):133–138
    s13321-017-0203-5                                                           43.   Senger S (2009) Using Tversky similarity searches for core hopping: find-
34. Sheridan RP (2013) Time-split cross-validation as a method for estimating         ing the needles in the haystack. J Chem Inf Model 49(6):1514–1524
    the goodness of prospective prediction. J Chem Inf Model 53(4):783–790      44.   Zaremba W, Sutskever I, Vinyals O (2014) Recurrent neural network regu-
35. Unterthiner T, Mayr A, Steijaert M, Wegner JK, Ceulemans H, Hochreiter            larization. CoRR. arXiv:1409.2329
    S (2014) Deep learning as an opportunity in virtual screening. In: Deep     45.   Wan L, Zeiler M, Zhang S, LeCun Y, Fergus R (2013) Regularization of neu-
    learning and representation learning workshop. NIPS, pp 1058–1066                 ral networks using dropconnect. In: Proceedings of the 30th international
36. Mayr A, Klambauer G, Unterthiner T, Hochreiter S (2016) Deeptox: toxicity         conference on international conference on machine learning, Vol 28.
    prediction using deep learning. Front Environ Sci 3:80                            ICML’13, pp 1058–1066
37. Jaccard P (1901) Étude comparative de la distribution florale dans une      46.   Bengio Y, Ducharme R, Vincent P, Janvin C (2003) A neural probabilistic
    portion des Alpes et des Jura. Bull Soc Vaud Sci Nat 37:547–579                   language model. J Mach Learn Res 3:1137–1155
38. Rogers D, Hahn M (2010) Extended-connectivity fingerprints. J Chem Inf
    Model 50(5):742–754. doi:10.1021/ci100050t
39. Butina D (1999) Unsupervised data base clustering based on daylight’s
    fingerprint and tanimoto similarity: a fast and automated way to
