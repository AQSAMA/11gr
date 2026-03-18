                                                     Explaining Explanations: An Overview of
                                                       Interpretability of Machine Learning
                                                   Leilani H. Gilpin, David Bau, Ben Z. Yuan, Ayesha Bajwa, Michael Specter and Lalana Kagal
                                                                             Computer Science and Artificial Intelligence Laboratory
                                                                                       Massachusetts Institute of Technology
                                                                                              Cambridge, MA 02139
                                                                            {lgilpin, davidbau, bzy, abajwa, specter, lkagal}@ mit.edu




arXiv:1806.00069v3 [cs.AI] 3 Feb 2019
                                           Abstract—There has recently been a surge of work in ex-               As a first step towards creating explanation mechanisms,
                                        planatory artificial intelligence (XAI). This research area tackles   there is a new line of research in interpretability, loosely
                                        the important problem that complex machines and algorithms            defined as the science of comprehending what a model did (or
                                        often cannot provide insights into their behavior and thought
                                        processes. XAI allows users and parts of the internal system to       might have done). Interpretable models and learning methods
                                        be more transparent, providing explanations of their decisions        show great promise; examples include visual cues to find
                                        in some level of detail. These explanations are important to          the “focus” of deep neural networks in image recognition
                                        ensure algorithmic fairness, identify potential bias/problems in      and proxy methods to simplify the output of complex sys-
                                        the training data, and to ensure that the algorithms perform as       tems. However, there is ample room for improvement, since
                                        expected. However, explanations produced by these systems is
                                        neither standardized nor systematically assessed. In an effort to     identifying dominant classifiers and simplifying the problem
                                        create best practices and identify open challenges, we describe       space does not solve all possible problems associated with
                                        foundational concepts of explainability and show how they can         understanding opaque models.
                                        be used to classify existing literature. We discuss why current          We take the stance that interpretability alone is insufficient.
                                        approaches to explanatory methods especially for deep neural          In order for humans to trust black-box methods, we need
                                        networks are insufficient. Finally, based on our survey, we con-
                                        clude with suggested future research directions for explanatory       explainability – models that are able to summarize the reasons
                                        artificial intelligence.                                              for neural network behavior, gain the trust of users, or produce
                                                                                                              insights about the causes of their decisions. While interpetabil-
                                                               I. I NTRODUCTION                               ity is a substantial first step, these mechanisms need to also
                                                                                                              be complete, with the capacity to defend their actions, provide
                                           As autonomous machines and black-box algorithms begin              relevant responses to questions, and be audited. Although
                                        making decisions previously entrusted to humans, it becomes           interpretability and explainability have been used interchange-
                                        necessary for these mechanisms to explain themselves. Despite         ably, we argue there are important reasons to distinguish
                                        their success in a broad range of tasks including advertising,        between them. Explainable models are interpretable by default,
                                        movie and book recommendations, and mortgage qualification,           but the reverse is not always true.
                                        there is general mistrust about their results. In 2016, Angwin et        Some existing deployed systems and regulations make
                                        al. [1] analyzed Correctional Offender Management Profiling           the need for explanatory systems urgent and timely. With
                                        for Alternative Sanctions (COMPAS), a widely used criminal            impending regulations like the European Union’s “Right to
                                        risk assessment tool, and found that its predictions were             Explanation” [12], calls for diversity and inclusion in AI
                                        unreliable and racially biased. Along with this, deep neural          systems [13], findings that some automated systems may
                                        networks (DNNs) have been shown to be easily fooled into              reinforce inequality and bias [14], and requirements for safe
                                        misclassifying inputs with no resemblance to the true category        and secure AI in safety-critical tasks [15], there has been a
                                        [2]. Extending this observation, a number of techniques have          recent explosion of interest in interpreting the representations
                                        been shown for changing a network’s classification of any             and decisions of black-box models. These models are every-
                                        image to any target class by making imperceptible alterations         where, and the development of interpretable and explainable
                                        to the pixels [3], [4], [5]. Adversarial examples are not             models is scattered throughout various disciplines. Exam-
                                        confined to images; natural language networks can also be             ples of general “explainable systems” include interpretable
                                        fooled [6]. Trojaning attacks have been demonstrated [7] in           AI, explainable ML, causality, safe AI, computational social
                                        which inputs remain unchanged, but imperceptible changes              science, and automatic scientific discovery. Further, research
                                        are hidden in deep networks to cause them to make targeted            in explanations and their evaluation are found in machine
                                        errors. While some defense methods have been developed,               learning, human computer interaction (HCI), crowd sourcing,
                                        more attack methods have also emerged [8], [9], [10], [11], and       machine teaching, AI ethics, technology policy, and many
                                        susceptibility to unintuitive errors remains a pervasive problem      other disciplines. This paper aims to broadly engage the
                                        in DNNs. The potential for such unexpected behavior and un-           greater machine learning community on the intersection of
                                        intentional discrimination highlights the need for explanations.      these topics, to set best practices, to define key concepts, and
to propose evaluation criteria for standardizing explanatory        descriptions that are simple enough for a person to understand
systems often considered in isolation.                              using a vocabulary that is meaningful to the user.
   In this survey, we present a set of definitions, construct a        The goal of completeness is to describe the operation of a
taxonomy, and present best practices to start to standardize        system in an accurate way. An explanation is more complete
interpretability and explanatory work in AI. We review a num-       when it allows the behavior of the system to be anticipated in
ber of approaches towards explainable AI systems and provide        more situations. When explaining a self-contained computer
a taxonomy of how one can think about diverse approaches            program such as a deep neural network, a perfectly complete
towards explainability. In Section 2, we define key terms in-       explanation can always be given by revealing all the mathe-
cluding “explanation”, “interpretability”, and “explainability”.    matical operations and parameters in the system.
We compare and contrast our definitions with those accepted            The challenge facing explainable AI is in creating explana-
in the literature. In Section 3, we review some classical           tions that are both complete and interpretable: it is difficult
AI approaches (e.g., causal modeling, constraint reasoning,         to achieve interpretability and completeness simultaneously.
intelligent user interfaces, planning) but focus mainly on          The most accurate explanations are not easily interpretable
explainable models for deep learning. We provide a summary          to people; and conversely the most interpretable descriptions
of related work papers in Section 4, highlighting differences       often do not provide predictive power.
between definitions of key terms including “explanation”, “in-         Herman [18] notes that we should be wary of evaluat-
terpretability”, and “explainability”. In Section 5, we present     ing interpretable systems using merely human evaluations of
a novel taxonomy that examines what is being explained by           interpretability, because human evaluations imply a strong
these explanations. We conclude with a discussion addressing        and specific bias towards simpler descriptions. He cautions
open questions and recommend a path to the development and          that reliance on human evaluations can lead researchers to
adoption of explainable methods for safety-critical or mission-     create persuasive systems rather than transparent systems. He
critical applications.                                              presents the following ethical dilemmas that are a central
                                                                    concern when building interpretable systems:
    II. BACKGROUND AND F OUNDATIONAL C ONCEPTS
                                                                       1) When is it unethical to manipulate an explanation
  In this section, we provide background information about
                                                                                     to better persuade users?
the key concepts of interpretability and explanability, and
                                                                     2) How do we balance our concerns for transparency and
describe the meaningful differences between them.
                                                                            ethics with our desire for interpretability?
A. What is an Explanation?                                             We believe that it is fundamentally unethical to present a
   Philosophical texts show much debate over what constitutes       simplified description of a complex system in order to increase
an explanation. Of particular interest is what makes an expla-      trust if the limitations of the simplified description cannot be
nation “good enough” or what really defines an explanation.         understood by users, and worse if the explanation is optimized
Some say a good explanation depends on the question [16].           to hide undesirable attributes of the system. Such explanations
This set of essays discusses the nature of explanation, theory,     are inherently misleading, and may result in the user justifiably
and the foundations of linguistics. Although for our work, the      making dangerous or unfounded conclusions.
most important and interesting work is on “Why questions.” In          To avoid this trap, explanations should allow a tradeoff be-
particular, when you can phrase what you want to know from          tween interpretability and completeness. Rather than providing
an algorithm as a why question, there is a natural qualitative      only simple descriptions, systems should allow for descriptions
representation of when you have answered said question–when         with higher detail and completeness at the possible cost of
you can no longer keep asking why. There are two why-               interpretability. Explanation methods should not be evaluated
questions of interest; why and why-should. Similarly to the         on a single point on this tradeoff, but according to how
explainable planning literature, philosophers wonder about the      they behave on the curve from maximum interpretability to
why-shouldn’t and why-should questions, which can give the          maximum completeness.
kinds of explainability requirements we want.
   There is also discussion in philosophy about what makes the      C. Explainability of Deep Networks
best explanation. While many say it is inference [17], similar         Explanations of the operation of deep networks have fo-
views point to the use of abductive reasoning to explain all        cused on either explaining the processing of the data by a
the possible outcomes.                                              network, or explaining the representation of data inside a
                                                                    network. An explanation of processing answers “Why does
B. Interpretability vs. Completeness                                this particular input lead to that particular output?” and is
   An explanation can be evaluated in two ways: according to        analogous to explaining the execution trace of a program. An
its interpretability, and according to its completeness.            explanation about representation answers “What information
   The goal of interpretability is to describe the internals of a   does the network contain?” and can be compared to explaining
system in a way that is understandable to humans. The success       the internal data structures of a program.
of this goal is tied to the cognition, knowledge, and biases           A third approach to interpretability is to create explanation-
of the user: for a system to be interpretable, it must produce      producing systems with architectures that are designed to
simplify interpretation of their own behavior. Such archi-              Another decision tree method is ANN-DT [25] which uses
tectures can be designed to make either their processing,            sampling to create a decision tree: the key idea is to use
representations, or other aspects of their operation easier for      sampling to expand training using a nearest neighbor method.
people to understand.                                                   3) Automatic-Rule Extraction: Automatic rule extraction
                                                                     is another well-studied approach for summarizing decisions.
                         III. R EVIEW                                Andrews et al [26] outlines existing rule extraction techniques,
  Due to the growing number of subfields, as well as the             and provides a useful taxonomy of five dimensions of rule-
policy and legal ramifications [12] of opaque systems, the           extraction methods including their expressive power, translu-
volume of research in interpretability is quickly expanding.         cency and the quality of rules. Another useful survey can be
Since it is intractable to review all the papers in the space,       found in the master’s thesis by Zilke [27].
we focus on explainable methods in deep neural architectures,           Decompositional approaches work on the neuron-level to
and briefly highlight review papers from other subfields.            extract rules to mimic the behavior of individual units. The
                                                                     KT method [28] goes through each neuron, layer-by-layer
A. Explanations of Deep Network Processing                           and applies an if-then rule by finding a threshold. Similar
   Commonly used deep networks derive their decisions using          to DeepRED, there is a merging step which creates rules in
a large number of elementary operations: for example, ResNet         terms of the inputs rather than the outputs of the preceding
[19], a popular architecture for image classification, incorpo-      layer. This is an exponential approach which is not tangible for
rates about 5×107 learned parameters and executes about 1010         deep neural networks. However, a similar approach proposed
floating point operations to classify a single image. Thus the       by Tsukimoto [29] achieves polynomial-time complexity, and
fundamental problem facing explanations of such processing is        may be more tangible. There has also been work on trans-
to find ways to reduce the complexity of all these operations.       forming neural network to fuzzy rules [30], by transforming
This can be done by either creating a proxy model which              each neuron into an approximate rule.
behaves similarly to the original model, but in a way that is           Pedagogical approaches aim to extract rules by directly
easier to explain, or by creating a salience map to highlight a      mapping inputs to outputs rather than considering the inner
small portion of the computation which is most relevant.             workings of a neural network. These treat the network as a
   1) Linear Proxy Models: The proxy model approach is               black box, and find trends and functions from the inputs to
exemplified well by the LIME method by Ribeiro [20]. With            the outputs. Validity Interval Analysis is a type of sensitivity
LIME, a black-box system is explained by probing behavior on         analysis to mimic neural network behavior [31]. This method
perturbations of an input, and then that data is used to construct   finds stable intervals, where there is some correlation between
a local linear model that serves as a simplified proxy for the       the input and the predicted class. Another way to extract rules
full model in the neighborhood of the input. Ribeiro shows that      using sampling methods [32], [33]. Some of these sampling
the method can be used to identify regions of the input that         approaches only work on binary input [34] or use genetic
are most influential for a decision across a variety of types of     algorithms to produce new training examples [35]. Other ap-
models and problem domains. Proxy models such as LIME are            proaches aim to reverse engineer the neural network, notably,
predictive: the proxy can be run and evaluated according to its      the RxREN algorithm, which is used in DeepRED[21].
faithfulness to the original system. Proxy models can also be           Other notable rule-extraction techniques include the MofN
measured according to their model complexity, for example,           algorithm [36], which tries to find rules that explain single
number of nonzero dimensions in a LIME model. Because                neurons by clustering and ignoring insignificant neurons. Simi-
the proxy model provides a quantifiable relationship between         larly, The FERNN [37] algorithm uses the C4.5 algorithm [24]
complexity and faithfulness, methods can be benchmarked              and tries to identify the meaningful hidden neurons and inputs
against each other, making this approach attractive.                 to a particular network.
   2) Decision Trees: Another appealing type of proxy model             Although rule-extraction techniques increase the trans-
is the decision tree. Efforts to decompose neural networks into      parency of neural networks, they may not be truly faithful to
decision trees have recently extended work from the 1990s,           the model. With that, there are other methods that are focused
which focused on shallow networks, to generalizing the pro-          on creating trust between the user and the model, even if the
cess for deep neural networks. One such method is DeepRED            model is not “sophisicated.”
[21], which demonstrates a way of extending the CRED [22]               4) Salience Mapping: The salience map approach is ex-
algorithm (designed for shallow networks) to arbitrarily many        emplified by occlusion procedure by Zeiler [38], where a
hidden layers. DeepRED utilizes several strategies to simplify       network is repeatedly tested with portions of the input oc-
its decision trees: it uses RxREN [23] to prune unnecessary          cluded to create a map showing which parts of the data
input, and it applies algorithm C4.5 [24], a statistical method      actually have influence on the network output. When deep
for creating a parsimonious decision tree. Although DeepRED          network parameters can be inspected directly, a salience map
is able to construct complete trees that are closely faithful to     can be created more efficiently by directly computing the
the original network, the generated trees can be quite large,        input gradient (Simonyan [39]). Since such derivatives can
and the implementation of the method takes substantial time          miss important aspects of the information that flows through a
and memory and is therefore limited in scalability.                  network, a number of other approaches have been designed to
propagate quantities other than gradients through the network.         problem over a broad set of labeled visual concepts. By
Examples are LRP [40], DeepLIFT [41], CAM [42], Grad-                  quantifying the ability of individual units to locate emergent
CAM [43], Integrated gradients [44], and SmoothGrad [45].              concepts such as objects, parts, textures, and colors that are
Each technique strikes a balance between showing areas of              not explicit in the original training set, network dissection can
high network activation, where neurons fire strongest, and             be used characterize the kind of information represented by
areas of high network sensitivity, where changes would most            visual networks at each unit of a network.
affect the output. A comparison of some of these methods can              A review of explanatory methods focused on understanding
be found in Ancona [46].                                               unit representations used by visual CNNs can be found in
                                                                       [52], which examines methods for visualization of CNN
B. Explanations of Deep Network Representations                        representations in intermediate network layers, diagnosis of
   While the number of individual operations in a network is           these representations, disentanglement representation units, the
vast, deep networks are internally organized into a smaller            creation of explainable models, and semantic middle-to-end
number of subcomponents: for example, the billions of op-              learning via human-computer interaction.
erations of ResNet are organized into about 100 layers, each              Pruning of networks [53] has also been shown to be a
computing between 64 and 2048 channels of information per              step towards understanding the role of individual neurons in
pixel. The explanation of deep network representations aims to         networks. In particular, large networks that train successfully
understand the role and structure of the data flowing through          contain small subnetworks with initializations conducive to
these bottlenecks. This work can be divided by the granularity         optimization. This demonstrates that there exist training strate-
examined: representations can be understood by layer, where            gies that make it possible to solve the same problems with
all the information flowing through a layer is considered              much smaller networks that may be more interpretable.
together, and by unit, where single neurons or single filter              3) Role of Representation Vectors: Closely related to the
channels are considered individually, and by vector, where             approach of characterizing individual units is characterizing
other vector directions in representation space are considered         other directions in the representation vector space formed by
individually.                                                          linear combinations of individual units. Concept Activation
   1) Role of Layers: Layers can be understood by testing              Vectors (CAVs) [54] are a framework for interpretation of a
their ability to help solve different problems from the problems       neural nets representations by identifying and probing direc-
the network was originally trained on. For example Razavian            tions that align with human-interpretable concepts.
[47] found that the output of an internal layer of a network
trained to classify images of objects in the ImageNet dataset          C. Explanation-Producing Systems
produced a feature vector that could be directly reused to                Several different approaches can be taken to create networks
solve a number of other difficult image processing problems            that are designed to be easier to explain: networks can be
including fine-grained classification of different species of          trained to use explicit attention as part of their architecture;
birds, classification of scene images, attribute detection, and        they can be trained to learn disentangled representations; or
object localization. In each case, a simple model such as an           they can be directly trained to create generative explanations.
SVM was able to directly apply the deep representation to the             1) Attention Networks: Attention-based networks learn
target problem, beating state-of-the-art performance without           functions that provide a weighting over inputs or internal
training a whole new deep network. This method of using                features to steer the information visible to other parts of a
a layer from one network to solve a new problem is called              network. Attention-based approaches have shown remarkable
transfer learning, and it is of immense practical importance,          success in solving problems such as allowing natural language
allowing many new problems to be solved without developing             translation models to process words in an appropriate non-
new datasets and networks for each new problem. Yosinksi               sequential order [55], and they have also been applied in
[48] described a framework for quantifying transfer learning           domains such as fine-grained image classification [56] and
capabilities in other contexts.                                        visual question answering [57]. Although units that control
   2) Role of Individual Units: The information within a layer         attention are not trained for the purpose of creating human-
can be further subdivided into individual neurons or individual        readable explanations, they do directly reveal a map of which
convolutional filters. The role of such individual units can           information passes through the network, which can serve
be understood qualitatively, by creating visualizations of the         as a form of explanation. Datasets of human attention have
input patterns that maximize the response of a single unit, or         been created [58], [59]; these allow systems to be evaluated
quantitatively, by testing the ability of a unit to solve a transfer   according to how closely and their internal attention resembles
problem. Visualizations can be created by optimizing an input          human attention.
image using gradient descent [39], by sampling images that                While attention can be observed as a way of extracting
maximize activation [49], or by training a generative network          explanations, another interesting approach is to train attention
to create such images [50]. Units can also be characterized            explicitly in order to create a network that has behavior
quantitatively by testing their ability to solve a task. One           that conforms to desired explanations. This is the technique
example of a such a method is network dissection [51], which           proposed by Ross [60], where input sensitivity of a network
measures the ability of individual units solve a segmentation          is adjusted and measured in order to create networks that are
“right for the right reasons;” the method can be used to steer                           IV. R ELATED W ORK
the internal reasoning learned by a network. They also propose       We provide a summary of related review papers, and an
that the method can be used to learn a sequence of models that     overview of interpretability and explainability in other do-
discover new ways to solve a problem that may not have been        mains.
discovered by previous instances.
                                                                   A. Interpretability
   2) Disentangled Representations: Disentangled representa-
tions have individual dimensions that describe meaningful and         A previous survey has attempted to define taxonomies and
independent factors of variation. The problem of separating la-    best practices for a “strong science” of interpretability [74].
tent factors is an old problem that has previously been attacked   The motivation of this paper is similar to ours, noting that “the
using a variety of techniques such as Principal Component          volume of research on interpretability is rapidly growing” and
Analysis [61], Independent Component Analysis [62], and            that there is no clear existing definition or evaluation criteria
Nonnegative Matrix Factorization [63]. Deep networks can be        for interpretability. The authors define interpretability as “the
trained to explicitly learn disentangled representations. One      ability to explain or to present in understandable terms to a
approach that shows promise is Variational Autoencoding [64],      human” and suggest a variety of definitions for explainability,
which trains a network to optimize a model to match the in-        converging on the notion that interpretation is the act of
put probability distribution according to information-theoretic    discovering the evaluations of an explanation. The authors
measures. Beta-VAE [65] is a tuning of the method that has         attempt to reach consensus on the definition of interpretable
been observed to disentangle factors remarkably well. Another      machine learning and how it should be measured. While we
approach is InfoGAN [66], which trains generative adversarial      are inspired by the taxonomy of this paper, we focus on the
networks with an objective that reduces entanglement between       explainability aspect rather than interpretability.
latent factors. Special loss functions have been suggested            The main contribution of this paper is a taxonomy of
for encouraging feed-forward networks to also disentangle          modes for interpretability evaluations: application-grounded,
their units; this can be used to create interpretable CNNs         human-grounded, and functionally grounded. The authors state
that have individual units that detect coherent meaningful         interpretability is required when a problem formulation is
patches instead of difficult-to-interpret mixtures of patterns     incomplete, when the optimization problem – the key defi-
[67]. Disentangled units can enable the construction of graphs     nition to solve the majority of machine learning problems – is
[68] and decision trees [69] to elucidate the reasoning of a       disconnected from evaluation. Since their problem statement is
network. Architectural alternatives such as capsule networks       the incompleteness criteria of models, resulting in a disconnect
[70] can also organize the information in a network into pieces    between the user and the optimization problem, evaluation
that disentangle and represent higher-level concepts.              approaches are key.
                                                                      The first evaluation approach is application-grounded, in-
   3) Generated Explanations: Finally, deep networks can           volving real humans on real tasks. This evaluation measures
also be designed to generate their own human-understandable        how well human-generated explanations can aid other humans
explanations as part of the explicit training of the system.       in particular tasks, with explanation quality assessed in the true
Explanation generation has been demonstrated as part of            context of the explanation’s end tasks. For instance, a doctor
systems for visual question answering [71] as well as in fine-     should evaluate diagnosis systems in medicine.
grained image classification [72]. In addition to solving their       The second evaluation approach is human-grounded, us-
primary task, these systems synthesize a “because” sentence        ing human evaluation metrics on simplified tasks. The key
that explains the decision in natural language. The genera-        motivation is the difficulty of finding target communities for
tors for these explanations are trained on large data sets of      application testing. Human-grounded approaches may also be
human-written explanations, and they explain decisions using       used when specific end-goals, such as identifying errors in
language that a person would use.                                  safety-critical tasks, are not possible to realize fully.
   Multimodal explanations that incorporate both visual point-        The final evaluation metric is functionally grounded eval-
ing and textual explanations can be generated; this is the         uation, without human subjects. In this experimental setup,
approach taken in [59]. This system builds upon the winner of      proxy or simplified tasks are used to prove some formal
the 2016 VQA challenge [73], with several simplification and       definition of interpretability. The authors acknowledge that
additions. In addition to the question answering task and the      choosing which proxy to use is a challenge inherent to this
internal attention map, the system trains an additional long-      approach. There lies a delicate tradeoff between choosing an
form explanation generator together with a second attention        interpretable model and a less interpretable proxy method
map optimized as a visual pointing explanation. Both visual        which is more representative of model behavior; the authors
and textual explanations score well individually and together      acknowledge this point and briefly mention decision trees as
on evaluations of user trust and explanation quality. Interest-    a highly interpretable model.
ingly, the generation of these highly readable explanations is        The authors then discuss open problems, best practices and
conditioned on the output of the network: the explanations         future work in interpretability research, while heavily encour-
are generated based on the decision, after the decision of the     aging data-driven approaches for discovery in interpretability.
network has already been made.                                     Although the contribution of the interpretability definition,
we distinguish our taxonomy by defining different focuses of         note a lack of classical AI methods being applied to inter-
explanations a model can provide, and how those explanations         pretability, encouraging broader application of those methods
should be evaluated.                                                 to current research. Though this paper focused mainly on
                                                                     setting an HCI research agenda in explainability, it raises many
B. Explainable AI for HCI                                            points relevant to our work. Notably, the literature analysis
                                                                     discovered subtopics and subdisciplines in psychology and
   One previous review paper of explainable AI performed a           social science, not yet identified as related in our analysis.
sizable data-driven literature analysis of explainable systems
[75]. In this work, the authors move beyond the classical AI         C. Explanations for Black-Box Models
interpretability argument, focusing instead on how to create            A recent survey on methods for explaining black-box mod-
practical systems with efficacy for real users. The authors          els [76] outlined a taxonomy to provide classifications of the
motivate AI systems that are “explainable by design” and             main problems with opaque algorithms. Most of the methods
present their findings with three contributions: a data-driven       surveyed are applied to neural-network based algorithms, and
network analysis of 289 core papers and 12,412 citing papers         therefore related to our work.
for an overview of explainable AI research, a perspective on            The authors provide an overview of methods that explaining
trends using network analysis, and a proposal for best practices     decision systems based on opaque and obscure machine learn-
and future work in HCI research pertaining to explainablity.         ing models. Their taxonomy is detailed, distinguishing small
   Since most of the paper focuses on the literature analysis,       differing components in explanation approaches (e.g. Decision
the authors highlight only three large areas in their related        tree vs. single tree, neuron activation, SVM, etc.) Their classi-
work section: explainable artificial intelligence (XAI), intelli-    fication examines four features for each explanation method:
gibility and interpretability in HCI, and analysis methods for          1) The type of the problem faced.
trends in research topics.                                              2) The explanatory capability used to open the black box.
   The major contribution of this paper is a sizable literature         3) The type of black box model that can be explained.
analysis of explainable research, enabled by the citation net-          4) The type of input data provided to the black box model.
work the authors constructed. Papers were aggregated based           They primarily divide the explanation methods according to
on a keyword search on variations of the terms “intelligi-           the types of problem faced, and identify four groups of
ble,” “interpretable,” “transparency,” “glass box,” “black box,”     explanation methods: methods to explain black box models;
“scrutable,” “counterfacutals,” and “explainable,” and then          methods to explain black box outcomes; methods to inspect
pruned down to 289 core papers and 12,412 citing papers.             black boxes; and methods to design transparent boxes. Using
Using network analysis, the authors identified 28 signifi-           their classification features and these problem definitions, they
cant clusters and 9 distinct research communities, including         discuss and further categorize methods according to the type of
early artificial intelligence, intelligent systems/agents/user in-   explanatory capability adopted, the black box model “opened”,
terfaces, ambient intelligence, interaction design and learn-        and the input data. Their goal is to review and classify the main
ability, interpretable ML and classifier explainers, algorithmic     black box explanation architectures, so their classifications
fairness/accountability/transparency/policy/journalism, causal-      can serve as a guide to identifying similar problems and
ity, psychological theories of explanations, and cognitive tu-       approaches. We find this work a meaningful contribution
tors. In contrast, our work is focused on the research in            that is useful for exploring the design space of explanation
interpretable ML and classifier explainers for deep learning.        methods. Our classification is less finely-divided; rather than
   With the same sets of core and citing papers, the authors         subdividing implementation techniques, we examine the focus
performed LDA-based topic modeling on the abstract text              of the explanatory capability and what each approach can
to determine which communities are related. The authors              explain, with an emphasis on understanding how different
found the largest, most central and well-studied network to be       types of explainability methods can be evaluated.
intelligence and ambient systems. In our research, the most im-
portant subnetworks are the Explainable AI: Fair, Accountable,       D. Explainability in Other Domains
and Transparent (FAT) algorithms and Interpretable Machine             Explainable planning [77] is an emerging discipline that
Learning (iML) subnetwork and the theories of explanations           exploits the model-based representations that exist in the
subnetworks. In particular, the authors provide a distinction        planning community. Some of the key ideas were proposed
between FATML and interpretability; while FATML is focused           years ago in plan recognition [78]. Explainable planning urges
on societal issues, interpretability is focused on methods. The-     the familiar and common basis for communication with users,
ory of explanations joins causality and cognitive psychology         while acknowledging the gap between planning algorithms and
with the common threads of counterfactual reasoning and              human problem-solving. In this paper, the authors outline and
causal explanations. Both these threads are important factors        provide examples of a number of different types of questions
in our taxonomy analysis.                                            that explanations could answer, like “Why did you do A” or
   In the final section of their paper, the authors name two         ”Why DIDN’T you do B”, ”Why CAN’T you do C”, etc.
trends of particular interest to us: ML production rules and         In addition, the authors emphasize that articulating a plan in
a road map to rigorous and usable intelligibility. The authors       natural language is NOT usually the same thing as explaining
the plan. A request for explanation is “an attempt to uncover         We show the classifications of our reviewed methods per
a piece of knowledge that the questioner believes must be          category in Table I. Notice that the processing and explanation-
available to the system and that the questioner does not have”.    producing roles are much more populated than the represen-
We discuss the questions an explanation can and should answer      tation role. We believe that this disparity is largely due to the
in our conclusion.                                                 fact that it is difficult to evaluate representation-based mod-
   Automatic explanation generation is also closely related to     els. User-study evaluations are not always appropriate. Other
computers and machines that can tell stories. In John Reeves’      numerical methods, like demonstrating better performance by
thesis [79], he created the THUNDER program to read stories,       adding or removing representations, are difficult to facilitate.
construct character summaries, infer beliefs, and understand          The position of our taxonomy is to promote research and
conflict and resolution. Other work examines how to represent      evaluation across categories. Instead of other explanatory and
the necessary structures to do story understanding [80]. The       interpretability taxonomies that assess the purpose of explana-
Genesis Story-Understanding System [81] is a working system        tions [74] and their connection to the user [75], we instead
that understands, uses, and composes stories using higher-level    assess the focus on the method, whether the method tries
concept patterns and commonsense rules. Explanation rules are      to explain the processing of the data by a network, explain
used to supply missing causal or logical connections.              the representation of data inside a network or to be a self-
   At the intersection of human robot interaction and story-       explaining architecture to gain additional meta predictions and
telling is verbalization; generating explanations for human-       insights about the method.
robot interaction [82]. Similar approaches are found in abduc-        We promote this taxonomy, particularly the explanation-
tive reasoning; using a case-based model [83] or explanatory       producing sub-category, as a way to consider designing neural
coherence [84]. This is also a well-studied field in brain and     network architectures and systems. We also highlight the
cognitive science by filling in the gaps of knowledge by           lack of standardized evaluation metrics, and propose research
imagining new ideas [85] or using statistical approaches [86].     crossing areas of the taxonomy as future research directions.

                                                                                                                        Explanation
                       V. TAXONOMY                                          Processing           Representation
                                                                                                                         Producing
   The approaches from the literature that we have exam-                 Proxy Methods            Role of layers   Scripted conversations
                                                                         Decision Trees          Role of neurons      Attention-based
ined fall into three different categories. Some papers propose
                                                                        Salience mapping         Role of vectors     Disentangled rep.
explanations that, while admittedly non-representative of the        Automatic-rule extraction                       Human evaluation
underlying decision processes, provide some degree of justi-
                                                                                                TABLE I
fication for emitted choices that may be used as response to        T HE CLASSIFICATIONS OF TOP LEVEL METHODS INTO OUR TAXONOMY.
demands for explanation in order to build human trust in the
system’s accuracy and reasonableness. These systems emulate
the processing of the data to draw connections between the
inputs and outputs of the system.                                                            VI. E VALUATION
   The second purpose of an explanation is to explain the rep-        Although we outline three different focuses of explanations
resentation of data inside the network. These provide insight      for deep networks, they do not share the same evaluation
about the internal operation of the network and can be used        criteria. Most of the work surveyed conducts one of the
to facilitate explanations or interpretations of activation data   following types of evaluation of their explanations.
within a network. This is comparative to explaining the internal      1) Completeness compared to the original model. A proxy
data structures of the program, to start to gain insights about           model can be evaluated directly according to how closely
why certain intermediate representations provide information              it approximates the original model being explained.
that enables specific choices.                                        2) Completeness as measured on a substitute task. Some
   The final type of explanation is explanation-producing                 explanations do not directly explain a model’s decisions,
networks. These networks are specifically built to explain                but rather some other attribute that can be evaluated. For
themselves, and they are designed to simplify the interpretation          example, a salience explanation that is intended to reveal
of an opaque subsystem. They are steps towards improving the              model sensitivity can be evaluated against a brute-force
transparency of these subsystems; where processing, represen-             measurement of the model sensitivity.
tations, or other parts are justified and easier to understand.       3) Ability to detect models with biases. An explanation that
   The taxonomy we present is useful given the broad set                  reveals sensitivity to a specific phenomenon (such as
of existing approaches for achieving varying degrees of in-               a presence of a specific pattern in the input) can be
terpretability and completeness in machine learning systems.              tested for its ability to reveal models with the presence or
Two distinct methods claiming to address the same overall                 absence of a relevant bias (such as reliance or ignorance
problem may, in fact, be answering very different questions.              of the specific pattern).
Our taxonomy attempts to subdivide the problem space, based           4) Human evaluation. Humans can evaluate explanations
on existing approaches, to more precisely categorize what has             for reasonableness, that is how well an explanation
already been accomplished.                                                matches human expectations. Human evaluation can also
       evaluate completeness or substitute-task completeness          Dissection representation units and Concept Activation Vectors
       from the point of view of enabling a person to predict         are measured according to their ability to detect or correlate
       behavior of the original model; or according to helpful-       with specific human-understandable concepts.
       ness in revealing model biases to a person.                       Once individual portions of a representation are character-
  As we can see in Table II, the tradeoff between inter-              ized, they can be tested for explanatory power by evaluating
pretability and its completeness can be seen not only as a            whether their activations can faithfully reveal a specific bias in
balance between simplicity and accuracy in a proxy model.             a network. For example, Concept Activation Vectors [54] are
The tradeoff can also be made by anchoring explanations to            evaluated by training several versions of the same network on
substitute tasks or evaluating explanations in terms of their         datasets that are synthesized to contain two different types of
ability to surface important model biases. Each of the three          signals that can be used to determine the class (the image
types of explanation methods can provide explanations that            itself, and an overlaid piece of text which gives the class
can be evaluated for completeness (on those critical model            name with varying reliability). The faithfulness of CAVs to
characteristics), while still being easier to interpret than a full   the network behavior can be verified by evaluating whether
accounting for every detailed decision of the model.                  classifiers that are known to depend on the text (as evidenced
                                                                      by performance on synthesized tests) exhibit high activations
                                                 Explanation          of CAV vectors corresponding to the text, and that classifiers
         Processing         Representation
                                                  Producing           that do not depend on the text exhibits low CAV vectors.
    Completeness to Model   Completeness on
                                               Human evaluation
      Completeness on        substitute task                          C. Explanation-Producing
                                                 Detect biases
       substitute task        Detect biases
                                                                         Explanation-producing systems can be evaluated according
                             TABLE II
S UGGESTED EVALUATIONS FOR THE CLASSIFICATIONS IN OUR TAXONOMY        to how well they match user expectations. For example,
                                                                      network attention can be compared to human attention [58],
                                                                      and disentangled representations can be tested on synthetic
A. Processing                                                         datasets that have known latent variables, to determine whether
   Processing models can also be regarded as emulation-based          those variables are recovered. Finally, systems that are trained
methods. Proxy methods should be evaluated on their faith-            explicitly to generate human-readable explanations can be
fulness to the original model. A handful of these metrics are         tested by similarity to test sets, or by human evaluation.
described in [20]. The key idea is that evaluating completeness          One of the difficulties of evaluating explanatory power of
to a model should be local. Even if a model, in our case, a           explanation-producing systems is that, since the system itself
deep neural network, is too complex globally, you can still           produces the explanation, evaluations necessarily couple eval-
explain in a way that makes sense locally by approximating            uation of the system along with evaluation of the explanation.
local behavior. Therefore, processing model explanations want         An explanation that seems unreasonable could indicate either
to minimize the “complexity” of explanations (essentially,            a failure of the system to process information in a reason-
minimize length) as well as “local completeness” (error of            able way, or it could indicate the failure of the explanation
interpretable representation relative to actual classifier, near      generator to create a reasonable description. Conversely, an
instance being explained).                                            explanation system that is not faithful to the decisionmaking
   Salience methods that highlight sensitive regions for pro-         process could produce a reasonable description even if the
cessing are often evaluated qualitatively. Although they do not       underlying system is using unreasonable rules to make the
directly predict the output of the original method, these meth-       decision. An evaluation of explanations based on their reason-
ods can also be evaluated for faithfulness, since their intent        ableness alone can miss these distinctions. In [74], a number
is to explain model sensitivity. For example, [46] conducts an        of user-study designs are outlined that can help bridge the gap
occlusion experiment as ground truth, in the model is tested          between the model and the user.
on many version of an input image where each portion of
                                                                                           VII. C ONCLUSIONS
the image is occluded. This test determines in a brute-force
but computationally inefficient way which parts of an input              One common viewpoint in the deep neural network com-
cause a model to change its outputs the most. Then each               munity is that the level of interpretability and theoretical
salience method can be evaluated according to how closely             understanding needed to for transparent explanations of large
the method produces salience maps that correlate with this            DNNs remains out of reach; for example, as a response to Ali
occlusion-based sensitivity.                                          Rahimi’s Test of Time NIPS address, Yann LeCunn responded
                                                                      that “The engineering artifacts have almost always preceded
B. Representation                                                     the theoretical understanding” [87]. However, we assert that,
   Representation-based methods typically characterize the            for machine learning systems to achieve wider acceptance
role of portions of the representation by testing the rep-            among a skeptical populace, it is crucial that such systems
resentations on a transfer task. For example, representation          be able to provide or permit satisfactory explanations of their
layers are characterized according to their ability to serve          decisions. The progress made so far has been promising, with
as feature input for a transfer problem, and both Network             efforts in explanation of deep network processing, explanation
of deep network representation, and system-level explanation                   [14] A. Caliskan, J. J. Bryson, and A. Narayanan, “Semantics derived au-
production yielding encouraging results.                                             tomatically from language corpora contain human-like biases,” Science,
                                                                                     vol. 356, no. 6334, pp. 183–186, 2017.
   We find, though, that the various approaches taken to                       [15] S. Russell, D. Dewey, and M. Tegmark, “Research priorities for robust
address different facets of explainability are siloed. Work in                       and beneficial artificial intelligence,” Ai Magazine, vol. 36, no. 4, pp.
the explainability space tends to advance a particular category                      105–114, 2015.
                                                                               [16] S. Bromberger, On what we know we don’t know: Explanation, theory,
of technique, with comparatively little attention given to                           linguistics, and how questions shape them. University of Chicago Press,
approaches that merge different categories of techniques to                          1992.
achieve more effective explanation. Given the purpose and                      [17] P. R. Thagard, “The best explanation: Criteria for theory choice,” The
                                                                                     journal of philosophy, vol. 75, no. 2, pp. 76–92, 1978.
type of explanation, it is not obvious what the best type of                   [18] B. Herman, “The promise and peril of human evaluation for model
explanation metric is and should be. We encourage the use of                         interpretability,” arXiv preprint arXiv:1711.07414, 2017.
diverse metrics that align with the purpose and completeness                   [19] K. He, X. Zhang, S. Ren, and J. Sun, “Deep residual learning for image
                                                                                     recognition,” in Proceedings of the IEEE conference on computer vision
of the targeted explanation. Our view is that, as the community                      and pattern recognition, 2016, pp. 770–778.
learns to advance its work collaboratively by combining ideas                  [20] M. T. Ribeiro, S. Singh, and C. Guestrin, “Why should i trust you?:
from different fields, the overall state of system explanation                       Explaining the predictions of any classifier,” in Proceedings of the 22nd
                                                                                     ACM SIGKDD International Conference on Knowledge Discovery and
will improve dramatically, resulting in methods that provide                         Data Mining. ACM, 2016, pp. 1135–1144.
behavioral extrapolation, build trust in deep learning systems,                [21] J. R. Zilke, E. L. Mencı́a, and F. Janssen, “Deepred–rule extraction
and provide usable insight into deep network operation en-                           from deep neural networks,” in International Conference on Discovery
                                                                                     Science. Springer, 2016, pp. 457–473.
abling system behavior understanding and improvement.                          [22] M. Sato and H. Tsukimoto, “Rule extraction from neural networks
                                                                                     via decision tree induction,” in Neural Networks, 2001. Proceedings.
                        ACKNOWLEDGEMENTS                                             IJCNN’01. International Joint Conference on, vol. 3. IEEE, 2001, pp.
   The work was partially funded by DARPA XAI program [23] 1870–1875.                M. G. Augasta and T. Kathirvalavakumar, “Reverse engineering the
FA8750-18-C0004, the National Science Foundation under                               neural networks for rule extraction in classification problems,” Neural
Grants No. 1524817, the MIT-IBM Watson AI Lab, and the                               processing letters, vol. 35, no. 2, pp. 131–150, 2012.
Toyota Research Institute (TRI). The authors also wish to [24] S.                       L. Salzberg, “C4. 5: Programs for machine learning by j. ross quinlan.
                                                                                     morgan kaufmann publishers, inc., 1993,” Machine Learning, vol. 16,
express their appreciation for Jonathan Frankle for sharing his                      no. 3, pp. 235–240, 1994.
insightful feedback on earlier versions of the manuscript.                     [25] G. P. Schmitz, C. Aldrich, and F. S. Gouws, “Ann-dt: an algorithm
                                                                                     for extraction of decision trees from artificial neural networks,” IEEE
                               R EFERENCES                                           Transactions on Neural Networks, vol. 10, no. 6, pp. 1392–1401, 1999.
                                                                               [26] R. Andrews, J. Diederich, and A. B. Tickle, “Survey and critique of
 [1] J. Angwin, J. Larson, S. Mattu, and L. Kirchner, “Machine bias,”                techniques for extracting rules from trained artificial neural networks,”
                                                                                     Knowledge-based systems, vol. 8, no. 6, pp. 373–389, 1995.
     https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing
     [Accessed May 24, 2019], 2016.                                            [27] J. R. Zilke, “Extracting Rules from Deep Neural Networks,” Master’s
 [2] A. Nguyen, J. Yosinski, and J. Clune, “Deep neural networks are                 thesis, Technische Universitat Darmstadt, 2016.
     easily fooled: High confidence predictions for unrecognizable images,”    [28] L. Fu, “Rule generation from neural networks,” IEEE Transactions on
     in Proceedings of the IEEE Conference on Computer Vision and Pattern            Systems, Man, and Cybernetics, vol. 24, no. 8, pp. 1114–1124, 1994.
     Recognition, 2015, pp. 427–436.                                           [29] H. Tsukimoto, “Extracting rules from trained neural networks,” IEEE
 [3] C. Szegedy, W. Zaremba, I. Sutskever, J. Bruna, D. Erhan, I. Goodfellow,        Transactions on Neural Networks, vol. 11, no. 2, pp. 377–389, 2000.
     and R. Fergus, “Intriguing properties of neural networks,” arXiv preprint [30] J. M. Benı́tez, J. L. Castro, and I. Requena, “Are artificial neural
     arXiv:1312.6199, 2013.                                                          networks black boxes?” IEEE Transactions on neural networks, vol. 8,
 [4] S.-M. Moosavi-Dezfooli, A. Fawzi, O. Fawzi, and P. Frossard, “Univer-           no. 5, pp. 1156–1164, 1997.
     sal adversarial perturbations,” in Proceedings of the IEEE Conference     [31] S. Thrun, “Extracting rules from artificial neural networks with dis-
     on Computer Vision and Pattern Recognition, 2017, pp. 86–94.                    tributed representations,” in Advances in neural information processing
 [5] N. Papernot, P. McDaniel, S. Jha, M. Fredrikson, Z. B. Celik, and               systems, 1995, pp. 505–512.
     A. Swami, “The limitations of deep learning in adversarial settings,” in  [32] U. Johansson, R. Konig, and L. Niklasson, “Automatically balancing
     IEEE European Symposium on Security and Privacy (EuroS&P), 2016,                accuracy and comprehensibility in predictive modeling,” in Information
     pp. 372–387.                                                                    Fusion, 2005 8th International Conference on, vol. 2. IEEE, 2005, pp.
 [6] R. Jia and P. Liang, “Adversarial examples for evaluating reading               7–pp.
     comprehension systems,” CoRR, vol. abs/1707.07328, 2017. [Online].        [33] M. W. Craven, “Extracting comprehensible models from trained neural
     Available: http://arxiv.org/abs/1707.07328                                      networks,” Ph.D. dissertation, University of Wisconsin, Madison, 1996.
 [7] Y. Liu, S. Ma, Y. Aafer, W.-C. Lee, J. Zhai, W. Wang, and X. Zhang,       [34] I. A. Taha and J. Ghosh, “Symbolic interpretation of artificial neural
     “Trojaning attack on neural networks,” 2017.                                    networks,” IEEE Transactions on knowledge and data engineering,
 [8] I. J. Goodfellow, J. Shlens, and C. Szegedy, “Explaining and harnessing         vol. 11, no. 3, pp. 448–463, 1999.
     adversarial examples,” arXiv preprint arXiv:1412.6572, 2014.              [35] T. Hailesilassie, “Rule extraction algorithm for deep neural networks: A
 [9] A. Madry, A. Makelov, L. Schmidt, D. Tsipras, and A. Vladu, “Towards            review,” arXiv preprint arXiv:1610.05267, 2016.
     deep learning models resistant to adversarial attacks,” 2018.             [36] G. G. Towell and J. W. Shavlik, “Extracting refined rules from
[10] A. D. Kraft, “Vision by alignment,” Ph.D. dissertation, MIT, 77 Mas-            knowledge-based neural networks,” Machine learning, vol. 13, no. 1,
     sachusetts Ave., 2 2018, an optional note.                                      pp. 71–101, 1993.
[11] N. Carlini and D. Wagner, “Adversarial examples are not easily detected:  [37] R. Setiono and W. K. Leow, “Fernn: An algorithm for fast extraction of
     Bypassing ten detection methods,” in Proceedings of the 10th ACM                rules from neural networks,” Applied Intelligence, vol. 12, no. 1-2, pp.
     Workshop on Artificial Intelligence and Security, 2017, pp. 3–14.               15–25, 2000.
[12] B. Goodman and S. Flaxman, “European union regulations on algo-           [38] M. D. Zeiler and R. Fergus, “Visualizing and understanding convolu-
     rithmic decision-making and a” right to explanation”,” arXiv preprint           tional networks,” in European conference on computer vision. Springer,
     arXiv:1606.08813, 2016.                                                         2014, pp. 818–833.
[13] D. Boyd and K. Crawford, “Critical questions for big data: Provocations   [39] K. Simonyan, A. Vedaldi, and A. Zisserman, “Deep inside convolutional
     for a cultural, technological, and scholarly phenomenon,” Information,          networks: Visualising image classification models and saliency maps,”
     communication & society, vol. 15, no. 5, pp. 662–679, 2012.                     arXiv preprint arXiv:1312.6034, 2013.
[40] S. Bach, A. Binder, G. Montavon, F. Klauschen, K.-R. Müller, and           [61] I. T. Jolliffe, “Principal component analysis and factor analysis,” in
     W. Samek, “On pixel-wise explanations for non-linear classifier deci-            Principal component analysis. Springer, 1986, pp. 115–128.
     sions by layer-wise relevance propagation,” PloS one, vol. 10, no. 7, p.    [62] A. Hyvärinen and E. Oja, “Independent component analysis: algorithms
     e0130140, 2015.                                                                  and applications,” Neural networks, vol. 13, no. 4-5, pp. 411–430, 2000.
[41] A. Shrikumar, P. Greenside, and A. Kundaje, “Learning important             [63] M. W. Berry, M. Browne, A. N. Langville, V. P. Pauca, and R. J.
     features through propagating activation differences,” arXiv preprint             Plemmons, “Algorithms and applications for approximate nonnegative
     arXiv:1704.02685, 2017.                                                          matrix factorization,” Computational statistics & data analysis, vol. 52,
[42] B. Zhou, A. Khosla, A. Lapedriza, A. Oliva, and A. Torralba, “Learning           no. 1, pp. 155–173, 2007.
     deep features for discriminative localization,” in Computer Vision and      [64] D. P. Kingma and M. Welling, “Auto-encoding variational bayes,” arXiv
     Pattern Recognition (CVPR), 2016 IEEE Conference on. IEEE, 2016,                 preprint arXiv:1312.6114, 2013.
     pp. 2921–2929.                                                              [65] I. Higgins, L. Matthey, A. Pal, C. Burgess, X. Glorot, M. Botvinick,
[43] R. R. Selvaraju, M. Cogswell, A. Das, R. Vedantam, D. Parikh, and                S. Mohamed, and A. Lerchner, “beta-vae: Learning basic visual concepts
     D. Batra, “Grad-cam: Visual explanations from deep networks via                  with a constrained variational framework,” 2016.
     gradient-based localization,” See https://arxiv. org/abs/1610.02391 v3,     [66] X. Chen, Y. Duan, R. Houthooft, J. Schulman, I. Sutskever, and
     vol. 7, no. 8, 2016.                                                             P. Abbeel, “Infogan: Interpretable representation learning by informa-
[44] M. Sundararajan, A. Taly, and Q. Yan, “Axiomatic attribution for deep            tion maximizing generative adversarial nets,” in Advances in Neural
     networks,” arXiv preprint arXiv:1703.01365, 2017.                                Information Processing Systems, 2016, pp. 2172–2180.
[45] D. Smilkov, N. Thorat, B. Kim, F. B. Viégas, and                           [67] Q. Zhang, Y. N. Wu, and S.-C. Zhu, “Interpretable convolutional neural
     M. Wattenberg, “Smoothgrad: removing noise by adding                             networks,” 2018.
     noise,” CoRR, vol. abs/1706.03825, 2017. [Online]. Available:               [68] Q. Zhang, R. Cao, Y. N. Wu, and S.-C. Zhu, “Growing interpretable
     http://arxiv.org/abs/1706.03825                                                  part graphs on convnets via multi-shot learning.” 2017.
[46] M. Ancona, E. Ceolini, A. C. Öztireli, and M. H. Gross, “A                 [69] Q. Zhang, Y. Yang, Y. Liu, Y. N. Wu, and S.-C. Zhu, “Unsupervised
     unified view of gradient-based attribution methods for deep neural               learning of neural networks to explain neural networks,” arXiv preprint
     networks,” CoRR, vol. abs/1711.06104, 2017. [Online]. Available:                 arXiv:1805.07468, 2018.
     http://arxiv.org/abs/1711.06104                                             [70] S. Sabour, N. Frosst, and G. E. Hinton, “Dynamic routing between
                                                                                      capsules,” in Advances in Neural Information Processing Systems, 2017,
[47] A. S. Razavian, H. Azizpour, J. Sullivan, and S. Carlsson, “Cnn features
                                                                                      pp. 3859–3869.
     off-the-shelf: an astounding baseline for recognition,” in Computer
                                                                                 [71] S. Antol, A. Agrawal, J. Lu, M. Mitchell, D. Batra, C. Lawrence Zitnick,
     Vision and Pattern Recognition Workshops (CVPRW), 2014 IEEE Con-
                                                                                      and D. Parikh, “Vqa: Visual question answering,” in Proceedings of the
     ference on. IEEE, 2014, pp. 512–519.
                                                                                      IEEE International Conference on Computer Vision, 2015, pp. 2425–
[48] J. Yosinski, J. Clune, Y. Bengio, and H. Lipson, “How transferable are
                                                                                      2433.
     features in deep neural networks?” in Advances in neural information
                                                                                 [72] L. A. Hendricks, Z. Akata, M. Rohrbach, J. Donahue, B. Schiele, and
     processing systems, 2014, pp. 3320–3328.
                                                                                      T. Darrell, “Generating visual explanations,” in European Conference
[49] B. Zhou, A. Khosla, A. Lapedriza, A. Oliva, and A. Torralba, “Object             on Computer Vision. Springer, 2016, pp. 3–19.
     detectors emerge in deep scene cnns,” arXiv preprint arXiv:1412.6856,       [73] A. Fukui, D. H. Park, D. Yang, A. Rohrbach, T. Darrell, and
     2014.                                                                            M. Rohrbach, “Multimodal compact bilinear pooling for visual question
[50] A. Nguyen, A. Dosovitskiy, J. Yosinski, T. Brox, and J. Clune, “Syn-             answering and visual grounding,” arXiv preprint arXiv:1606.01847,
     thesizing the preferred inputs for neurons in neural networks via deep           2016.
     generator networks,” in Advances in Neural Information Processing           [74] F. Doshi-Velez and B. Kim, “Towards a rigorous science of
     Systems, 2016, pp. 3387–3395.                                                    interpretable machine learning,” arXiv, 2017. [Online]. Available:
[51] D. Bau, B. Zhou, A. Khosla, A. Oliva, and A. Torralba, “Network                  https://arxiv.org/abs/1702.08608
     dissection: Quantifying interpretability of deep visual representations,”   [75] A. Abdul, J. Vermeulen, D. Wang, B. Y. Lim, and M. Kankanhalli,
     in Computer Vision and Pattern Recognition, 2017.                                “Trends and trajectories for explainable, accountable and intelligible
[52] Q.-s. Zhang and S.-C. Zhu, “Visual interpretability for deep learning: a         systems: An hci research agenda,” in Proceedings of the 2018 CHI
     survey,” Frontiers of Information Technology & Electronic Engineering,           Conference on Human Factors in Computing Systems. ACM, 2018,
     vol. 19, no. 1, pp. 27–39, 2018.                                                 p. 582.
[53] J. Frankle and M. Carbin, “The lottery ticket hypothesis: Training          [76] R. Guidotti, A. Monreale, F. Turini, D. Pedreschi, and F. Giannotti, “A
     pruned neural networks,” CoRR, vol. abs/1803.03635, 2018. [Online].              survey of methods for explaining black box models,” arXiv preprint
     Available: http://arxiv.org/abs/1803.03635                                       arXiv:1802.01933, 2018.
[54] B. Kim, J. Gilmer, F. Viegas, U. Erlingsson, and M. Wattenberg,             [77] M.      Fox,    D.     Long,    and   D.     Magazzeni,     “Explainable
     “Tcav: Relative concept importance testing with linear concept activation        planning,” CoRR, vol. abs/1709.10256, 2017. [Online]. Available:
     vectors,” arXiv preprint arXiv:1711.11279, 2017.                                 http://arxiv.org/abs/1709.10256
[55] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez,     [78] H. A. Kautz, “Generalized plan recognition.”
     Ł. Kaiser, and I. Polosukhin, “Attention is all you need,” in Advances      [79] J. F. Reeves, “Computational morality: A process model of belief conflict
     in Neural Information Processing Systems, 2017, pp. 6000–6010.                   and resolution for story understanding,” 1991.
[56] T. Xiao, Y. Xu, K. Yang, J. Zhang, Y. Peng, and Z. Zhang, “The              [80] E. T. Mueller, “Story understanding,” Encyclopedia of Cognitive Science.
     application of two-level attention models in deep convolutional neural      [81] P. Winston and D. Holmes, “The genesis manifesto: Story understanding
     network for fine-grained image classification,” in Computer Vision and           and human intelligence,” 2017.
     Pattern Recognition (CVPR), 2015 IEEE Conference on. IEEE, 2015,            [82] S. Rosenthal, S. P. Selvaraj, and M. M. Veloso, “Verbalization: Narration
     pp. 842–850.                                                                     of autonomous robot experience.”
[57] J. Lu, J. Yang, D. Batra, and D. Parikh, “Hierarchical question-image       [83] D. B. Leake, “Focusing construction and selection of abductive hypothe-
     co-attention for visual question answering,” in Advances In Neural               ses,” 1993.
     Information Processing Systems, 2016, pp. 289–297.                          [84] H. T. Ng and R. J. Mooney, “The role of coherence in constructing
[58] A. Das, H. Agrawal, L. Zitnick, D. Parikh, and D. Batra, “Human                  and evaluating abductive explanations,” in Working Notes, AAAI Spring
     attention in visual question answering: Do humans and deep networks              Symposium on Automated Abduction, Stanford, California, 1990.
     look at the same regions?” Computer Vision and Image Understanding,         [85] R. W. Magid, M. Sheskin, and L. E. Schulz, “Imagination and the
     vol. 163, pp. 90–100, 2017.                                                      generation of new ideas,” Cognitive Development, vol. 34, pp. 99–110,
[59] D. H. Park, L. A. Hendricks, Z. Akata, A. Rohrbach, B. Schiele,                  2015.
     T. Darrell, and M. Rohrbach, “Multimodal explanations: Justifying           [86] J. Koster-Hale and R. Saxe, “Theory of mind: a neural prediction
     decisions and pointing to the evidence,” CoRR, vol. abs/1802.08129,              problem,” Neuron, vol. 79, no. 5, pp. 836–848, 2013.
     2018. [Online]. Available: http://arxiv.org/abs/1802.08129                  [87] Y. LeCun, “My take on ali rahimi’s test of time award talk at nips,”
[60] A. S. Ross, M. C. Hughes, and F. Doshi-Velez, “Right for the right rea-          2017.
     sons: Training differentiable models by constraining their explanations,”
     arXiv preprint arXiv:1703.03717, 2017.
