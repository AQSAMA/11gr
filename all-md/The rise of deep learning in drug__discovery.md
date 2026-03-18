Drug Discovery Today  Volume 23, Number 6  June 2018                                                                                                                                REVIEWS




                                                                                                                                                                                                   Reviews  INFORMATICS
The rise of deep learning in drug
discovery
Hongming Chen1, Ola Engkvist1, Yinhai Wang2, Marcus Olivecrona1 and
Thomas Blaschke1
1
 Hit Discovery, Discovery Sciences, Innovative Medicines and Early Development Biotech Unit, AstraZeneca R&D Gothenburg, Mölndal 43183, Sweden
2
 Quantitative Biology, Discovery Sciences, Innovative Medicines and Early Development Biotech Unit, AstraZeneca, Unit 310, Cambridge Science Park,
Milton Road, Cambridge CB4 0WG, UK


Over the past decade, deep learning has achieved remarkable success in various artificial intelligence
research areas. Evolved from the previous research on artificial neural networks, this technology has
shown superior performance to other machine learning algorithms in areas such as image and voice
recognition, natural language processing, among others. The first wave of applications of deep learning
in pharmaceutical research has emerged in recent years, and its utility has gone beyond bioactivity
predictions and has shown promise in addressing diverse problems in drug discovery. Examples will be
discussed covering bioactivity prediction, de novo molecular design, synthesis prediction and biological
image analysis.


Introduction                                                                                        problem for drug discovery. Larger data volumes in combination
Digital data, in all shapes and sizes, is growing exponentially.                                    with increased automation technology have promoted further use
According to the National Security Agency of the USA, the Internet                                  of machine learning. Besides established methods like support
is processing 1826 petabytes of data per day [1]. In 2011, digital                                  vector machines (SVM) [9], neural networks (NN) [10] and random
information grew nine times in volume in just five years [2]; and by                                forest (RF) [11], which have been utilized to develop QSAR models
2020 its amount in the world is expected to reach 35 trillion                                       for a long time, methods like matrix factorization [12] and DL have
gigabytes [3]. The high demand of exploring and analyzing big                                       started to be used. DL has taken advantage of the increased
data has encouraged the use of data-hungry machine learning                                         amounts of data and the continuous increase of available com-
algorithms like deep learning (DL). DL has gained huge success in                                   puter power. A difference between most other machine learning
a wide range of applications such as computer games, speech                                         methods and DL is the flexibility of the NN architecture in DL.
recognition, computer vision, natural language processing, self-                                    Architectures that will be discussed in this review are convolu-
driving cars, among others [4]. It is fair to say that DL is changing                               tional neural networks (CNNs), recurrent neural networks (RNNs)
our everyday life. In the Gartner-selected top ten technology                                       and fully connected feed-forward networks. Single-layer NNs have
trends of 2018, DL-represented AI technologies were ranked at                                       been used in QSAR modeling for a long time [10]; and with
the top position [5].                                                                               increasing data size and computational power have made it natu-
   Over the past decade, there has been a remarkable increase in                                    ral to apply multilayer feed-forward networks for bioactivity pre-
the amount of available compound activity and biomedical data                                       dictions. A somewhat surprising development has been the use of
[6,7] owing to the emergence of new experimental techniques                                         RNNs in de novo design which could not be foreseen a few years
such as HTS, parallel synthesis, among others [7,8]. How to effi-                                   ago. With the adoption of high-throughput imaging equipment,
ciently mine the large-scale chemistry data becomes a crucial                                       CNNs have gained remarkable success in computer vision and
                                                                                                    have become a natural choice for biological image processing.
Corresponding author: Chen, H. (hongming.chen@astrazeneca.com)                                      The field of applying DL in drug discovery is rapidly progressing


1359-6446/ã 2018 The Authors. Published by Elsevier Ltd. This is an open access article under the CC BY license (http://creativecommons.org/licenses/by/4.0/).
https://doi.org/10.1016/j.drudis.2018.01.039                                                                                                                   www.drugdiscoverytoday.com   1241
                        REVIEWS                                                                                                  Drug Discovery Today  Volume 23, Number 6  June 2018



                                                                            Hidden
                                                                                                                        a1            w11

                                                                                                                                  w12
                                                                                                                        a2                                   Y1
                                                         Input                                    Output
                                                                                                                                              b1
                                                                                                                        a3            w13




Reviews  INFORMATICS
                                                                                 (a)                                            (b)
                                                                                                                                            Drug Discovery Today


                        FIGURE 1
                        A simple illustration of neural networks (NNs). (a) A NN is composed of input, hidden and output layers. (b) The output values of a hidden unit are calculated from
                        input values via an activation function.


                        with new articles published almost every week. Recently, several                     difference between DL and traditional ANN is the scale and
                        reviews on DL applications in computational chemistry and life                       complexity of the NNs. DL uses larger numbers of hidden layers
                        sciences have been published [13–18]. Here, we focus more on DL                      whereas traditional ANNs normally can only afford one or two
                        applications in drug discovery particularly in the chemoinfor-                       hidden layers owing to the limitation of computer hardware in the
                        matics and biological image analysis domains and highlight DL                        early days. DL can afford to use many more nodes in each layer
                        architectures used so far within drug discovery.                                     owing to the appearance of more-powerful CPU and GPU hard-
                                                                                                             ware. There are also many algorithmic improvements in DL, for
                                                                                                             example using the dropout [21] and DropConnect [22] methods to
                        Principles of deep learning
                                                                                                             address the overfitting problem, applying rectified linear unit
                        DL is a class of machine learning algorithms that uses artificial
                                                                                                             (ReLU) [23] to avoid vanishing gradients and introducing con-
                        neural networks (ANNs) with many layers of nonlinear processing
                                                                                                             volutional and pooling layers as novel network architectures to
                        units for learning data representations. The earliest ANN can be
                                                                                                             enable the usage of large numbers of input variables. Most of the
                        traced back to 1943 [19], when Warren McCulloch and Walter Pitts
                                                                                                             DL software packages are open-sourced. TensorFlow [24], Caffe
                        developed a computational model for NNs based on mathematics
                                                                                                             [25], PyTorch [26], Keras [27] and Theano [28] are among the most
                        and algorithms called threshold logic. The basic structure of a
                                                                                                             popular DL packages used in the data science community. Here,
                        modern ANN is represented in Fig. 1 and is inspired by the
                                                                                                             we briefly introduce several popular NN architectures used in DL
                        structure of the human brain. There are three basic layers in an
                                                                                                             (Fig. 2). First is the fully connected deep neural network (DNN)
                        ANN: the input layer, hidden layer and output layer. Depending
                                                                                                             which contains multiple hidden layers and each layer comprises
                        on the type of ANN, the nodes, also called neurons, in neighboring
                                                                                                             hundreds of nonlinear process units (Fig. 2a). DNNs can take large
                        layers are either fully connected or partially connected. Input
                                                                                                             numbers of input features and the neurons in different layers of a
                        variables are taken by input nodes and the variables are trans-
                                                                                                             DNN can automatically extract features at different hierarchical
                        formed through hidden nodes, and in the end output values are
                                                                                                             levels [29].
                        calculated at output nodes. The interrelationship between input
                                                                                                                Another very popular NN is CNN, which is widely used for
                        and output values of a hidden unit can be exemplified in Fig. 1b.
                                                                                                             image recognition (Fig. 2b). It usually contains several convolu-
                        The output value Yi of the node i is calculated as shown in Eq. (1).
                                0          1                                                                 tion layers and subsampling layers. The convolution layer consists
                                  X                                                                          of a set of filters (or kernels) that have a small receptive field and
                        Y i ¼ g @ Wij  aj A                                             ð1Þ
                                                                                                             learnable parameters. During the forward pass, each filter is con-
                                   j
                                                                                                             voluted across the width and height of the input volume, com-
                        where aj refers to the input variables, Wij is the weight of input                   puting the dot product between the entries of the filter and its
                        node j on node i and function g is the activation function, which is                 receptive field in input volume and producing a 2D feature map of
                        normally a nonlinear function (e.g., sigmoid or Gaussian function)                   that filter. The subsampling layer is used to reduce the size of
                        to transform the linear combination of input signal from input                       feature maps. In the end, the feature maps are concatenated into
                        nodes to an output value. The training of an ANN is done by                          fully connected layers where neurons in neighboring layers are all
                        iterative modification of the weight values in the network to                        connected just like in a traditional ANN to give a final output
                        optimize the errors between predicted and true value typically                       value. Owing to sharing the same parameters for each filter, a CNN
                        through the back-propagation methods [20]. The modern ANN                            largely reduces the number of free parameters learned, thus low-
                        algorithm was developed during the 1960s to the 1980s and                            ering the consumed memory and increasing the learning speed.
                        applications have appeared since then. But the traditional ANN                       It has outperformed other types of machine learning algorithms in
                        method suffered from problems such as overfitting, diminishing                       image recognition [30].
                        gradients, among others, and was largely replaced by other ma-                          One additional variant of an ANN (Fig. 2c) is RNN. Unlike feed-
                        chine learning algorithms like SVM [9] and RF [11]. The recent                       forward NNs, it allows the connection among neurons in the same
                        development of DL has given ANN a renaissance. The major                             hidden layer to form a directed cycle. RNNs can take sequential

                        1242    www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 6  June 2018                                                                                              REVIEWS



                            Input layer        Hidden layer 1        Hidden layer 2            Hidden layer 3

                                                                                                                 Output layer




                                                                                                                                                               Reviews  INFORMATICS
                                                                               (a)




                                       Feature maps

                                                                                                                                  Output




                      Input
                                  Convolutions              Subsampling         Convolutions Subsampling               Fully connected

                                                                               (b)




                                                 h0                  h1                   h2                                ht
                         Output


                         Hidden                  A                   A                    A                                 A


                         Input                   X0                  X1                   X2               ...              Xt

                                                                               (c)




                                                   Output
                                                                                               Decode
                                                   Hidden
                                                                                               Encode
                                                   Input


                                                                                (d)
                                                                                                                          Drug Discovery Today


FIGURE 2
Architecture of several popular neural networks: (a) fully connected deep neural network (DNN), (b) convolutional neural network (CNN), (c) recurrent neural
network (RNN) and (d) autoencoder (AE).


                                                                                                                         www.drugdiscoverytoday.com     1243
                        REVIEWS                                                                                Drug Discovery Today  Volume 23, Number 6  June 2018



                        data as input features, which is very suitable for time-dependent     DNNs were found to statistically outperform (with P value
                        tasks like language modeling [31]. Using a technology called long     <0.01 based on the Wilcoxon’s statistical test) other machine
                        short term memory (LSTM) [32], RNNs can reduce the vanishing          learning methods. Lenselink et al. [41] reported another bench-
                        gradient problem.                                                     mark study for comparing DNN with conventional machine learn-
                           The fourth ANN architecture shown in Fig. 2d is called auto-       ing methods RF, SVM, naive Bayesian and logic regression
                        encoder (AE) [33]. An AE is a NN used for unsupervised learning.      methods taking protein descriptors into account [i.e., the proteo-
                        It contains an encoder part, which is a NN to transform the           chemometric (PCM) study]. They investigated performance of
                        information received from the input layer into a limited number       various classification models on a dataset comprising 314 767




Reviews  INFORMATICS
                        of hidden units, and then couples a decoder NN with the output        target–compound interactions. The DNN model turned out to
                        layer having the same number of nodes as the input layer. Instead     be the best model in terms of BEDROC (Boltzmann-enhanced
                        of predicting labels of input instances, the purpose of the decoder   discrimination of receiver operating characteristic), and multitask
                        NN is to reconstruct its own inputs from a fewer number of hidden     and PCM implementations were shown to improve performance
                        units. Typically, the purpose of AE is for nonlinear dimensionality   over single-task DNNs.
                        reduction. Recently, the AE concept has become more widely used          Besides the benchmark studies of DNN, Subramanian et al. [42]
                        for learning generative models from data [34]. Below, we illustrate   reported a study using DNN with 2D topological descriptors to
                        how these DL technologies are applied in drug discovery research.     build a predictive BACE activity model and achieved a classifica-
                                                                                              tion accuracy of 0.82 and standard error of pIC50 0.53 on the
                        Application of deep learning in compound property                     validation set. Aliper et al. [43] built DNN models for predicting
                        and activity prediction                                               pharmacological properties of drugs and for drug repurposing
                        Machine learning methods including ANN have been applied in           leveraging transcriptomic data from the LINCS project [44], as
                        compound activity prediction for a long time. Naturally, DL           well as the pathway information. It has been shown that, using
                        methods are adopted to address the activity prediction problems       pathway and gene-level information, DNN models achieved high
                        in the first place. When compounds are presented by the same          accuracy in predicting drug indications, hence they could be
                        number of molecular descriptors, the straight forward method is to    useful for drug repurposing.
                        use fully connected DNNs to build models. Dahl et al. [35] applied       Efforts have also been made in using representation learning
                        a DNN on the Merck Kaggle challenge dataset using a large number      (i.e., enabling NNs to learn directly from the molecular structure
                        of 2D topological descriptors; and the DNN showed slightly better     instead of using predefined molecular descriptors). This idea was
                        performance in 13 of the total 15 targets than the standard RF        first explored by Merkwirth et al. in 2005 [45]. Several years later,
                        method. Some of the key learnings from the study are: (i) DNNs        two different methods were developed to address the problem.
                        can handle thousands of descriptors without the need of feature       Lusci et al. [46] reported a method that employed a variant of RNN,
                        selection; (ii) dropout can avoid the notorious overfitting problem   called UGRNN, which first transforms molecular structures into
                        faced by a traditional ANN; (iii) hyper-parameter (number of          vectors of the same length as the molecular representation and
                        layers, number of nodes per layer, type of activation functions,      then passes them to a fully connected NN layer to build models.
                        etc.) optimization can maximize the DNN performance; (iv) mul-        Bit values in the vectors are learned from the dataset. The UGRNN
                        titask DNN models perform better than single-task models. Mayr        method was shown to be able to build predictive solubility models
                        et al. [36] reported their multitask DNN models that won the Tox21    that were comparable in accuracy to models built with molecular
                        challenge on a dataset comprising 12 000 compounds for 12 high-       descriptors. Xu et al. [47] applied the same method to model drug-
                        throughput toxicity assays. Similar to Dahl’s architecture [35,37],   induced liver injury (DILI). The DL models were built based on 475
                        dropout and ReLU activation function were used in the DNN, and        drugs and validated on an external dataset of 198 drugs. The best
                        model training was run in parallel on GPU machines. They used a       model achieved an AUC of 0.955 exceeding the accuracy of
                        large feature set with static descriptors (3D, 2D descriptors, pre-   previously reported DILI models.
                        defined toxicophores) as well as dynamically generated extended          Another type of method is called graph convolution models.
                        connectivity fingerprint descriptors (ECFP) to enable DNN to          The basic idea is similar to the UGRNN method, which employs
                        make self-feature deduction during training. More interestingly,      NNs to automatically generate a molecular description vector and
                        statistical association analysis was done for DNN models exclu-       vector values are learned by training NNs. Inspired by the Morgan
                        sively using ECFP, and substructures significantly associated with    circular fingerprint method [48], Duvenaud et al. [49] proposed the
                        known toxicophores in each hidden layer can be identified. These      neural fingerprint method as one of the first efforts in creating a
                        benchmark results demonstrate the advantages of a multitask           graph convolution model. The workflow of this method can be
                        DNN compared with a single-task DNN and conventional machine          seen in Fig. 3. First, the 2D molecular structure is read to form a
                        learning methods.                                                     state matrix, containing atom and bond information (based on
                           Recently, some other benchmark studies were published to           the bonds attached to the atom) for each atom. The state matrix
                        further support the conclusion. Ramsundar et al. carried out a        then goes through a convolution operation via a single-layer NN to
                        systematic study [38] to build multitask DNNs and compare their       generate a fixed length vector as the molecular representation.
                        performance with single-task DNN models. Their results show that      The convolution operation can be run at different levels by con-
                        multitask models constantly perform better than single-task and       sidering the contribution of neighboring atoms, which is equiva-
                        RF models. Koutsoukas et al. [39] compared a DNN model with           lent to the circular fingerprints at different neighboring levels.
                        some commonly used machine learning methods such as SVM, RF,          The vectors generated from different convolution operations first
                        among others, on seven datasets selected from ChEMBL [40].            go through a softmax transformation and then are summed up to

                        1244   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 6  June 2018                                                                                                REVIEWS




                                                                               Output



                                                                         Fully connected
                                                                         neural network




                                                                                                                                                                 Reviews  INFORMATICS
                          Summation


                                                 Softmax                        Softmax                       Softmax
                        Pooling layer            function                       function                      function




                 Convolution layer           Neural network                 Neural network                Neural network




                                                                                    O                              O
                                                      O



                                                                O                       N     O                        N      O
                                                          N




                                                  Level 1                       Level 2                      Level 3
                                                                                                                            Drug Discovery Today


FIGURE 3
Illustration of graph convolutional neural networks (CNNs) [49]. A molecular graph first goes through a convolution operation via a single layer NN to form a
vector of fixed length. The convolution operation can be run at different neighbor levels. The vectors generated from different convolution operations then go
through a softmax transformation and are summed up to form the neural fingerprints of the compound. The neural fingerprint is passed through another fully
connected NN layer to generate the final output. The bit values in the neural fingerprint are learned through training and are differentiable.



form the final vector for the compound, which is a neural finger-                 also explored. Bjerrum [57] used a SMILES string as the input to
print encoding molecular level information. The neural finger-                    LSTM RNNs to build predictive models without the need to
prints are passed through another fully connected NN layer to                     generate molecular descriptors. More interestingly, it was observed
generate the final output. The bit values in the neural fingerprint               that augmenting the dataset by using multiple SMILES strings to
are learned through training and are differentiable. In Duvenaud’s                represent the same compound achieved better results than using
three test cases, better results were obtained using neural finger-               canonical SMILES. Goh et al. [58] applied a CNN on images of 2D
prints than with Morgan fingerprints and, more importantly, the                   drawings of molecules and achieved surprisingly comparable
influential substructures in the graph convolution model can be                   results to DNN models trained on ECFP. Moreover [59], when
visualized to interpret the model. The advantage of the graph                     the images were augmented with some basic chemical informa-
convolution model is that descriptors are generated automatically                 tion, the model performance was further improved. The capability
during the training and do not need any predefined molecular                      of learning representations from structures directly without using
descriptor. Such a descriptor is not a general descriptor, but is task-           any predefined structure descriptor is an important feature distin-
specific and fully differentiable and hence can potentially provide               guishing DL from other machine learning methods and it basically
better prediction. Other molecular graph convolution methods                      makes the traditional feature selection and reduction procedures
were reported by Kearnes et al. [50], Xu et al. [51], Li et al. [52] and          unnecessary.
Coley et al. [53] to extend on Duvenaud’s method. Recently,
researchers from Google [54] reformulated several existing graph                  De novo design through deep learning
convolution algorithms [49,50,53,55,56] into a common frame-                      Another interesting application of DL in chemoinformatics is the
work known as a message passing neural network (MPNN) and                         generation of new chemical structures through NNs. Gómez-Bom-
used the MPNNs to predict quantum chemical properties.                            barelli et al. proposed a novel method [60] using variational
   Besides the graph-based representation learning methods, DL                    autoencoder (VAE) to generate chemical structures (Fig. 4). The
methods based on other types of molecular representation were                     first step is to use VAE to do unsupervised learning to map

                                                                                                                           www.drugdiscoverytoday.com     1245
                        REVIEWS                                                                                                Drug Discovery Today  Volume 23, Number 6  June 2018




                                                                                       σ
                                         HO              NH2                                                                                           HO            NH2

                                                                                                               Ζ
                                         HO                                                                                                            HO
                                                                                       μ

                                              Input                Encoder       Reparametrization         Latent space            Decoder              Reconstructed
                                              molecule          neural network     sample point        continuous numerical      neural network         molecule
                                                                                                          representation




Reviews  INFORMATICS
                                                                                                                                                     Drug Discovery Today


                        FIGURE 4
                        The illustration of a variational autoencoder (VAE) method. The encoder neural network (NN) converts a discrete molecule into Gaussian distribution
                        deterministically. After the latent variables are reparameterized against the gaussian distribution with given mean and variance, a new point is sampled and fed
                        into the decoder NN. In the generation mode, only the decoder is used to generate a new molecule from the sampled latent point.



                        chemical structures (SMILES strings) in the ZINC database into                     predicted to be active against the dopamine receptor type 2, the
                        latent space. Once the VAE training is done, the latent vector in                  model generated structures of which >95% were predicted to be
                        the latent space becomes a continuous representation of molecular                  active, including experimentally confirmed actives that have not
                        structure and can be reversibly transformed to a SMILES string                     been included in the generative model nor the activity prediction
                        through the trained VAE. Generation of a new structure with                        model.
                        desirable properties can be realized by searching optimal latent                      The methods described above have demonstrated potentials as
                        solutions in the continuous latent space via any optimization                      alternatives to the traditional rule-based approaches for de novo
                        method (e.g., Bayesian optimization) and then decoding the                         design. However, GANs and the reinforcement learning methods
                        searched latent solutions into SMILES. Following on from                           are known to be susceptible to mode collapse (i.e., the models only
                        Gómez-Bombarelli’s work, Kadurin et al. [61] used VAE as a                        generate a single solution or a small family of similar solutions).
                        molecular descriptor generator coupled with a generative adver-                    This has been highlighted in a recent survey [70] on de novo
                        sarial network (GAN) [62], a special NN architecture, to generate                  structure generation using DL tools. Considerable effort [71,72]
                        new structures that were claimed to have promising specific anti-                  has been spent to address this issue.
                        cancer properties. Blaschke et al. [63] utilized VAE to generate
                        novel structures with predicted activity against dopamine receptor                 Application of deep learning in predicting reactions
                        type 2.                                                                            and retrosynthetic analysis
                           RNNs have been very successful in the natural language proces-                  Synthesis predictions have a long history dating back to rule-based
                        sing area [31]. Segler et al. [64] and Yuan et al. [65] reported their             methods in the 1960s [73]. Very recently some promising results
                        studies using RNNs to generate novel chemical structures. After                    were reported in reaction prediction using DL methods. Although
                        training the RNN on a large number of SMILES strings, the RNN                      there has been no explicit comparison with other machine
                        method worked surprisingly well for generating new valid SMILES                    learning methods, the results indicated that DL can achieve per-
                        strings that were not included in the training set (Fig. 5). The RNN               formance on-par with, or superior to, the rule-based methods.
                        writes structurally valid SMILES by learning the underlying prob-                  Schematically, two types of problems can be addressed with ma-
                        ability distribution of characters in a SMILES string and, in this                 chine learning including DL in reaction informatics. One type is
                        case, RNN can be regarded as a generative model for molecule                       forward reaction prediction, where the products are predicted
                        structures. Segler et al. [64] also explored the possibility of using              given a set of reactants, and the other type is retrosynthetic
                        RNNs to generate target-specific libraries by first training a general             prediction, where given a final product the reaction steps that
                        prior model and then a fine-tuned focused model through transfer                   produce the product are predicted. Coley et al. [74] utilized NN to
                        learning on a small set of target-specific active compounds. In a                  rank the candidate products for a set of reactions based on a
                        retrospective analysis for testing on two antibioactive targets, their             training set of 15 000 reactions from US patents. The reactions
                        focused models were able to generate 18% unseen true actives for                   were classified into templates and the trained model correctly
                        Staphylococcus aureus and 28% for Plasmodium falciparum.                           assigned the major product rank 1 in 71.8%, rank 3 in 86.7%
                           Jaques et al. [66] applied a reinforcement learning technology,                 and rank 5 in 90.8% of cases. To overcome the coverage and
                        called Deep Q-learning, together with an RNN to generate SMILES                    efficiency issues faced with the template-based reaction prediction
                        with desirable molecular properties such as cLogP [67] and QED                     methods, a template-free approach was proposed [75] in a follow-
                        drug-likeness [68]. However, their method needed a reward func-                    up study by the same research group. They employed the
                        tion that incorporates handwritten rules to penalize undesirable                   Weisfeiler–Lehman difference network to score the generated
                        types of structures, which otherwise would lead to exploitation of                 candidate reactions and superior performance was achieved com-
                        the reward resulting in unrealistically simple molecules. To over-                 pared with reaction template-based methods. Segler et al. [76] used
                        come the drawback, Olivecrona et al. [69] proposed a policy-based                  3.5 million reactions as the training set for DNN. A top-ten
                        reinforcement learning approach to tune the pre-trained RNNs for                   accuracy of 97% for reaction prediction and 95% in retrosynthetic
                        generating molecules with given user-defined properties. In one                    analysis were achieved. In another study [77], they combined
                        test example for tuning the model toward generating compounds                      policy networks and Monte-Carlo tree search for retrosynthetic

                        1246   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 6  June 2018                                                                                                     REVIEWS




        Characters




                                         Sampled SMILES                                     loge P                                                                     Reviews  INFORMATICS




                                                                                                                                                      F
                                   Go               O             =               C                                                              F         F

                     Input          x1              x2             x3             x4

                                                                                                                      N


                     Hidden         h1             h2              h3             h4                              O                 N
                                                                                                                                                 N


                                                                                                                                                      O

                     Output         O               =             C               (
                                                                                                                                         Drug Discovery Today


FIGURE 5
Structure generation from recurrent neural networks (RNNs). The upper plot shows how the RNN model thinks when generating the structure on the bottom
right. The y axis lists all possible tokens that can be chosen at each step, the color represents the conditional probability for the character to be chosen at the
current step given the previously chosen characters, and the x axis shows the character that, in this instance, was sampled. The bottom left figure demonstrates
how the RNN actually works in the structure-generation mode. At each step a character was sampled based on the conditional probability distribution calculated
from the RNN model and the generated character will then be used as the input character for generation of the next character.



prediction utilizing a training set consisting of 12 million reactions                 AutoDock Vina [81] on the CSAR inter-target pose-prediction
from scientific literature. Their system can solve twice as many                       dataset [82], but performed worse for intra-target ranking of poses.
molecules’ retrosynthesis plans as the rule-based method. Liu et al.                   Other studies utilizing CNNs or DNNs have also been published
[78] used neural sequence-to-sequence models for retrosynthetic                        [83–85]. Although some encouraging results have been obtained
prediction. They used 50 000 reactions obtained from US patents                        with convolutional networks, it is not clear whether they will
to train the network and obtained similar accuracy to rule-based                       consistently improve results compared to currently used scoring
methods.                                                                               functions.

Application of convolutional neural networks to                                        Benchmark datasets within chemoinformatics
predict ligand–protein interactions                                                    The rapid advances made in the field of image recognition can be
Assessing the interaction between a protein and a ligand is the                        attributed to not only the emergence of novel algorithms but also
crucial part of the molecular docking program and a lot of scoring                     to the existence of canonical and large datasets. The standardized
functions were developed either based on forcefields or knowledge                      dataset would allow the community to conveniently benchmark
from existing protein–ligand complex structures [79]. Inspired by                      or evaluate developed machine learning methods. The yearly
the success of CNNs in image analysis, several studies have been                       ImageNet Large Scale Visual Recognition Competition (ILSVRC)
recently published in applying a CNN to score protein–ligand                           [86] has seen the birth of many influential CNN architectures.
interaction. A typical example is the investigation done by Ragoza                        Although several open-source chemoinformatics datasets
et al. [80]. The protein–ligand structures were discretized into a                     [87,88] are available, their impact on machine learning method
grid with a resolution of 0.5 Å. The grid was 24 Å on each side and                  development is still limited owing to the limited size of those
centered on the binding site. Each atom was described with a                           datasets, lack of diverse ways of splitting training and test-sets and,
function, and atom densities over the grid were generated to form                      more importantly, lack of a standard evaluation platform for
the input matrix. Multilayer CNN models were defined and trained                       proposed new algorithms. Inspired by WordNet [89] and ImageNet
using the Caffe DL framework. The CNN scoring outperformed                             [90], Wu et al. [91] introduced the MoleculeNet dataset by curating

                                                                                                                               www.drugdiscoverytoday.com       1247
                        REVIEWS                                                                                 Drug Discovery Today  Volume 23, Number 6  June 2018



                        a number of diverse collections including quantum mechanics,           sing. Furthermore, in the context of high-throughput imaging
                        physicochemical, biophysics and physiological datasets, and            screening, good-quality training sets are rare. Therefore, image
                        developing a suite of software implementing many known mole-           features trained from natural scenes and other datasets were
                        cule representations and machine learning algorithms. Molecule-        ‘borrowed’ to perform biological image segmentations and classi-
                        Net is built on the open source package DeepChem [92] and              fications, and robust performances were reported [101,113].
                        provides easy access to some popular DL algorithms existing in
                        DeepChem. This will largely facilitate comparison and develop-         Future development of deep learning in drug
                        ment of novel machine learning algorithms in the future.               discovery




Reviews  INFORMATICS
                                                                                               Machine learning methods and DL in particular generally need
                        Application of deep learning in biological imaging                     large datasets for training; however, the human brain has the
                        analysis                                                               capability of learning through only a few examples. How to learn
                        In the drug discovery process, biological imaging and image            with only a small amount of available data is therefore one of the
                        analysis are widely used at various stages from preclinical R&D        hottest topics in machine learning. A DL example of exploiting
                        to clinical trials. Imaging enables scientists to see the phenotypes   auxiliary data to improve a model with only a few data points is
                        and behaviors of hosts (human or animals), organs, tissues, cells      matching networks [114], which was proposed as a variant of one-
                        and subcellular components. Through digital image analysis, the        shot learning. Improved results were obtained when the auxiliary
                        hidden biology and pathology, as well as the drug mechanism of         data were included. Methods like one-shot learning are relevant to
                        action, are revealed. Examples of imaging modalities are fluores-      drug discovery, where medicinal chemists often work on novel
                        cently labeled or unlabeled microscopic images, computed tomog-        targets with limited data available. Altae-Tran et al. [115] utilized
                        raphy (CT), MRI, positron emission tomography (PET), tissue            the LSTM method on chemoinformatics datasets to build models
                        pathology imaging and mass-spectrometry imaging (MSI). DL              with a very small training set and promising results were reported.
                        has also made its way to successes in biological image analysis        Very recently, a new type of architecture has been used in DL:
                        and many studies reported a superior performance compared with         memory augmented neural networks. The first version was the
                        classical classifiers.                                                 neural Turing machine. This architecture was significantly im-
                           For microscopic images, CNNs have been used [93,94] for             proved with a differentiable neural computer (DNC) [116]. DNCs
                        segmenting and subtyping individual fluorescently labelled cells,      have been applied to several problems like question-answering
                        as well as unlabeled imageries from phase contract microscopy          systems and finding the shortest path in graphs. However, these
                        [95,96]. Other traditionally laborious tasks from preclinical set-     more-advanced architectures have not been applied so far in drug
                        tings, such as cell tracking [96] and colony counting [97], could      discovery.
                        also be automated using DL. Images from tissue pathology are
                        typically complex in nature compared with the fluorescently            Concluding remarks
                        labeled images owing to rich tissue morphology. Nevertheless,          Machine learning has been used since the late 1990s in drug
                        at the cellular level, the segmentation and classification of indi-    discovery and has established itself as a useful tool in drug discov-
                        vidual cells were achieved in breast and colon tissues stained with    ery. A recent extension of the machine learning toolbox is DL.
                        hematoxylin and eosin (H&E) staining [98,99]. At the tissue region     In comparison with other methods, DL has a much more flexible
                        level, the tumor regions from H&E-stained breast tissue were           architecture so it is possible to create a NN architecture tailor-made
                        identified through DL [100], whereas the extra categories of leu-      for a specific problem. A disadvantage is that DL in general needs
                        kocytes and fat tissue can also be recognized [101]. Beyond basic      very large training sets. A relevant question is: is DL is superior to
                        image segmentation, DL has already been used for the histopath-        other machine learning methods? We believe it is still too early to
                        ological diagnosis with H&E and the immunohistochemistry               draw any firm conclusion, the results so far indicate that DL is
                        stained tissue [102,103].                                              superior for certain tasks like image analysis and very useful for de
                           The application of DL was also applied for the analysis of CT       novo molecular design and reaction predictions. For tasks with
                        [104–106], MRI [107,108] and PET [108] imaging. Besides the            structured input descriptors, DL seems to perform at least on-par
                        popular application of the image segmentation [106,107] and            with other methods. The most relevant example is bioactivity
                        classifications [104,105], its utilities have also been shown in       prediction where DL seems to achieve better performance overall
                        content-based image retrieval [109] and it was reported that           through multitask learning. However, other machine learning
                        DL methods outperformed the popular ISOMAP and Elastic Net             methods are also improving. One example is the XGBoost [117]
                        methods.                                                               method, which has dominated Kaggle competitions for structured
                           For the emerging MSI, similar to the application of DL in tissue    input data [118] after its introduction. Thus, in practice the choice
                        pathology, tumor subtyping can be performed by high-resolution         of method used in bioactivity prediction might depend on which
                        matrix-assisted laser desorption/ionization (MALDI) MSI [110].         method the modeler is most familiar with. If different machine
                        Given that MSI can visualize the metabolic information of a tissue,    learning methods achieve roughly the same accuracy, the limit of
                        sub-regions of a tumor with metabolic heterogeneity from desorp-       what can be achieved with a machine learning model could
                        tion electrospray ionization (DESI) MSI can already be detected        depend on experimental uncertainty for the data and dataset size
                        through DL [111]. Finally, in an unusual imaging area: flow            rather than the specific algorithm used.
                        cytometry, DL enabled the cell classification in real-time for
                        high-throughput applications [112]. The training of DNNs for           Conflicts of interest
                        imaging is time-consuming and requires dedicated GPU proces-           The authors have no conflicts of interest to declare.

                        1248   www.drugdiscoverytoday.com
Drug Discovery Today  Volume 23, Number 6  June 2018                                                                                                                       REVIEWS



Acknowledgments                                                                                676434, ‘Big Data in Chemistry’ (BIGCHEM). The article reflects
The authors thank Christian Tyrchan, Lars Carlsson, Thierry Kogej                              only the authors’ views and neither the European Commission nor
and Clive Green for valuable discussion on deep learning and                                   the Research Executive Agency (RREA) are responsible for any use
machine learning in general. This research has received funding                                that could be made of the information it contains.
from the European Union’s Horizon 2020 research and innovation
program under the Marie Sklodowska-Curie grant agreement no.


References




                                                                                                                                                                                            Reviews  INFORMATICS
  1 National Security Agency statement. Available at: https://www.nsa.gov/                      32 Hochreiter, S. and Schmidhuber, J. (1997) Long short-term memory. Neural
    news-features/press-room/statements/2013-08-09-the-nsa-story.shtml                             Comput. 9, 1735–1780
  2 Gantz, J. and Reinsel, D. (2011) Extracting value from chaos. Available at: https://        33 Bengio, Y. (2009) Learning deep architectures for AI. Found. Trends Mach. Learn. 2,
    www.emc.com/collateral/analyst-reports/idc-extracting-value-from-chaos-ar.pdf                  1–127
  3 Gantz, J. and Reinsel, D. (2010) The digital universe decade – are you ready?               34 Kingma, D.P. and Welling, M. (2013) Auto-encoding variational bayes. ArXiv
    Available at: https://www.emc.com/collateral/analyst-reports/                                  1312.6114
    idc-digital-universe-are-you-ready.pdf                                                      35 Ma, J. et al. (2015) Deep neural nets as a method for quantitative structure–activity
  4 Howard, J. (2013) The business impact of deep learning. In Proceedings of the 19th             relationships. J. Chem. Inf. Model. 55, 263–274
    ACM SIGKDD International Conference on Knowledge Discovery and Data Mining                  36 Mayr, A. et al. (2016) DeepTox: toxicity prediction using deep learning. Front.
    pp. 1135                                                                                       Environ. Sci. http://dx.doi.org/10.3389/fenvs.2015.00080
  5 Top Strategic Technology Trends for 2018. Available at: http://www.gartner.com/             37 Dahl, G.E. et al. (2014) Multi-task neural networks for QSAR predictions. ArXiv
    technology/research/top-10-technology-trends/                                                  arXiv:1406.1231
  6 Papadatos, G. et al. (2015) Activity, assay and target data curation and quality in         38 Ramsundar, B. et al. (2017) Is multitask deep learning practical for pharma?
    the ChEMBL database. J. Comput. Aided Mol. Des. 29, 885–896                                    J. Chem. Inf. Model. 57, 2068–2076
  7 Kim, S. et al. (2016) PubChem substance and compound databases. Nucleic Acids               39 Koutsoukas, A. et al. (2017) Deep-learning: investigating deep neural networks
    Res. 44, D1202–D1213                                                                           hyper-parameters and comparison of performance to shallow methods for
  8 Gilson, M.K. et al. (2016) BindingDB in 2015: a public database for medicinal                  modeling bioactivity data. J. Cheminformatics 9, 42
    chemistry, computational chemistry and systems pharmacology. Nucleic Acids Res.             40 Gaulton, A. et al. (2012) ChEMBL: a large-scale bioactivity database for drug
    44, D1045–D1053                                                                                discovery. Nucleic Acids Res. 40, D1100–1107
  9 Cortes, C. and Vapnik, V. (1995) Support-vector networks. Mach. Learn. 20, 273–297          41 Lenselink, E.B. et al. (2017) Beyond the hype: deep neural networks outperform
 10 Salt, D.W. et al. (1992) The use of artificial neural networks in QSAR. Pestic. Sci. 36,       established methods using a ChEMBL bioactivity benchmark set. J.
    161–170                                                                                        Cheminformatics 9, 45
 11 Ho, T.K. (1998) The random subspace method for constructing decision forests.               42 Subramanian, G. et al. (2016) Computational modeling of beta-secretase 1 (BACE-
    IEEE Trans. Pattern Anal. Mach. Intell. 20, 832–844                                            1) inhibitors using ligand based approaches. J. Chem. Inf. Model. 56, 1936–1949
 12 Ammad-Ud-Din, M. et al. (2016) Drug response prediction by inferring pathway-               43 Aliper, A. et al. (2016) Deep learning applications for predicting pharmacological
    response associations with kernelized Bayesian matrix factorization. Bioinformatics            properties of drugs and drug repurposing using transcriptomic data. Mol. Pharm.
    32, i455–463                                                                                   13, 2524–2530
 13 Ching, T. et al. (2017) Opportunities and obstacles for deep learning in biology and        44 NIH LINCS program. Available at: http://www.lincsproject.org/LINCS/
    medicine. bioRxiv http://dx.doi.org/10.1101/142760                                          45 Merkwirth, C. and Lengauer, T. (2005) Automatic generation of complementary
 14 Goh, G.B. et al. (2017) Deep learning for computational chemistry. J. Comput.                  descriptors with molecular graph networks. J. Chem. Inf. Model. 45, 1159–1168
    Chem. 38, 1291–1307                                                                         46 Lusci, A. et al. (2013) Deep architectures and deep learning in chemoinformatics:
 15 Gawehn, E. et al. (2016) Deep learning in drug discovery. Mol. Inf. 35, 3–14                   the prediction of aqueous solubility for drug-like molecules. J. Chem. Inf. Model. 53,
 16 Mamoshina, P. et al. (2016) Applications of deep learning in biomedicine. Mol.                 1563–1575
    Pharm. 13, 1445–1454                                                                        47 Xu, Y. et al. (2015) Deep learning for drug-induced liver injury. J. Chem. Inf. Model.
 17 Ekins, S. (2016) The next era: deep learning in pharmaceutical research. Pharm. Res.           55, 2085–2093
    33, 2594–2603                                                                               48 Morgan, H.L. (1965) The generation of a unique machine description for chemical
 18 Baskin, I.I. et al. (2016) A renaissance of neural networks in drug discovery. Expert          structures—a technique developed at Chemical Abstracts Service. J. Chem. Doc. 5,
    Opin. Drug Discov. 11, 785–795                                                                 107–113
 19 McCulloch, W.S. and Pitts, W. (1943) A logical calculus of the ideas immanent in            49 Duvenaud, D. et al. (2015) Convolutional networks on graphs for learning
    nervous activity. Bull. Math. Biol. 52, 115–133                                                molecular fingerprints. In Proceedings of the 28th International Conference on Neural
 20 Dreyfus, S.E. (1973) The computational solution of optimal control problems with               Information Processing Systems, MIT Press. pp. 2224–2232
    time lag. IEEE Trans. Autom. Control 18, 383–385                                            50 Kearnes, S. et al. (2016) Molecular graph convolutions: moving beyond
 21 Srivastava, N. et al. (2014) Dropout: a simple way to prevent neural networks from             fingerprints. J. Comput. Aided Mol. Des. 30, 595–608
    overfitting. J. Mach. Learn. Res. 15, 1929–1958                                             51 Xu, Y. et al. (2017) Deep learning based regression and multiclass models for acute
 22 Wan, L. et al. (2013) Regularization of neural networks using DropConnect. In                  oral toxicity prediction with automatic chemical feature extraction. J. Chem. Inf.
    Proceedings of the 30th International Conference on Machine Learning, (Vol. 28)                Model. 57, 2672–2685
    (Sanjoy, D. and David, M., eds) In pp. 1058–1066, PMLR                                      52 Li, J. et al. (2017) Learning graph-level representation for drug discovery. ArXiv
 23 Nair, V. and Hinton, G.E. (2010) Rectified linear units improve restricted                     arXiv:1709.03741
    boltzmann machines. In Proceedings of the 27th International Conference on                  53 Coley, C.W. et al. (2017) Convolutional embedding of attributed molecular graphs
    International Conference on Machine Learning, Omnipress. pp. 807–814                           for physical property prediction. J. Chem. Inf. Model. 57, 1757–1772
 24 TensorFlowTM. Available at: https://www.tensorflow.org/                                     54 Gilmer, J. et al. (2017) Neural message passing for quantum chemistry. ArXiv
 25 Caffe. Available at: http://caffe.berkeleyvision.org/                                          arXiv:1704.01212
 26 PYTORCH. Available at: http://pytorch.org/                                                  55 Li, Y. et al. (2015) Gated graph sequence neural networks. ArXiv arXiv:1511.05493
 27 Keras. Available at: https://keras.io/                                                      56 Kipf, T.N. and Welling, M. (2016) Semi-supervised classification with graph
 28 Theano. Available at: http://deeplearning.net/software/theano/                                 convolutional networks. ArXiv arXiv:1609.02907
 29 Lee, H. et al. (2011) Unsupervised learning of hierarchical representations with            57 Bjerrum, E.J. (2017) SMILES enumeration as data augmentation for neural network
    convolutional deep belief networks. Commun. ACM 54, 95–103                                     modeling of molecules. ArXiv arXiv:1703.07076
 30 Szegedy, C. et al. (2015) Going deeper with convolutions. CVPR, IEEE Computer               58 Goh, G.B. et al. (2017) Chemception: a deep neural network with minimal
    Society pp. 1–9                                                                                chemistry knowledge matches the performance of expert-developed QSAR/QSPR
 31 Fernández, S. et al. (2007) An application of recurrent neural networks to                    models. ArXiv arXiv:1706.06689
    discriminative keyword spotting. In Proceedings of the 17th International Conference        59 Goh, G.B. et al. (2017) How much chemistry does a deep neural network need to
    on Artificial Neural Networks, Springer-Verlag. pp. 220–229                                    know to make accurate predictions? ArXiv arXiv:1710.02238



                                                                                                                                              www.drugdiscoverytoday.com          1249
                        REVIEWS                                                                                                           Drug Discovery Today  Volume 23, Number 6  June 2018


                        60 Gómez-Bombarelli, R. et al. (2016) Automatic chemical design using a data-driven         92 DeepChem package. Available at: https://deepchem.io/
                           continuous representation of molecules. ArXiv arXiv:1610.02415                            93 Angermueller, C. et al. (2016) Deep learning for computational biology. Mol. Syst.
                        61 Kadurin, A. et al. (2017) druGAN: an advanced generative adversarial autoencoder             Biol. 12, 878
                           model for de novo generation of new molecules with desired molecular properties           94 Kraus, O.Z. et al. (2015) Classifying and segmenting microscopy images using
                           in silico. Mol. Pharm. 14, 3098–3104                                                         convolutional multiple instance learning. ArXiv arXiv:1511.05286
                        62 Goodfellow, I.J. et al. (2014) Generative adversarial networks. ArXiv arXiv:              95 Ronneberger, O. et al. (2015) U-net: convolutional networks for biomedical image
                           1406.2661                                                                                    segmentation. International Conference on Medical Image Computing and Computer-
                        63 Blaschke, T. et al. (2017) Application of generative autoencoder in de novo                  Assisted Intervention, Springer. pp. 234–241
                           molecular design. Mol. Inf. http://dx.doi.org/10.1002/minf.201700123                      96 Ning, F. et al. (2005) Toward automatic phenotyping of developing embryos from
                        64 Segler, M.H.S. et al. (2018) Generating focussed molecule libraries for drug                 videos. IEEE Trans. Image Process. 14, 1360–1371
                           discovery with recurrent neural networks. ACS Cent. Sci. 4, 120–131                       97 Ferrari, A. et al. (2015) Bacterial colony counting by convolutional neural




Reviews  INFORMATICS
                        65 Yuan, W. et al. (2017) Chemical space mimicry for drug discovery. J. Chem. Inf.              networks. In Engineering in Medicine and Biology Society (EMBC). 2015 37th
                           Model. 57, 875–882                                                                           Annual International Conference of the IEEE, IEEE. pp. 7458–7461
                        66 Jaques, N. et al. (2016) Sequence Tutor: conservative fine-tuning of sequence             98 Cireşan, D.C. et al. (2013) Mitosis detection in breast cancer histology images with
                           generation models with KL-control. ArXiv arXiv:1611.02796                                    deep neural networks. International Conference on Medical Image Computing and
                        67 Leo, A. et al. (1971) Partition coefficients and their uses. Chem. Rev. 71, 525–616          Computer-assisted Intervention, Springer. pp. 411–418
                        68 Bickerton, G.R. et al. (2012) Quantifying the chemical beauty of drugs. Nat. Chem.        99 Sirinukunwattana, K. et al. (2016) Locality sensitive deep learning for detection
                           4, 90–98                                                                                     and classification of nuclei in routine colon cancer histology images. IEEE Trans.
                        69 Olivecrona, M. et al. (2017) Molecular de-novo design through deep reinforcement             Med. Imaging 35, 1196–1206
                           learning. J. Cheminformatics 9, 48                                                       100 Xu, Y. et al. (2014) Deep learning of feature representation with multiple instance
                        70 Benhenda, M. (2017) ChemGAN challenge for drug discovery: can AI reproduce                   learning for medical image analysis. Acoustics, Speech and Signal Processing (ICASSP),
                           natural chemical diversity? ArXiv arXiv:1708.08227                                           2014 IEEE International Conference, IEEE. pp. 1626–1630
                        71 Metz, L. et al. (2016) Unrolled generative adversarial networks. ArXiv                   101 Turkki, R. et al. (2016) Antibody-supervised deep learning for quantification of
                           arXiv:1611.02163                                                                             tumor-infiltrating immune cells in hematoxylin and eosin stained breast cancer
                        72 Unterthiner, T. et al. (2017) Coulomb GANs: provably optimal Nash equilibria via             samples. J. Pathol. Inf. 7, 38
                           potential fields. ArXiv arXiv:1708.08819                                                 102 Vandenberghe, M.E. et al. (2017) Relevance of deep learning to facilitate the
                        73 Corey, E.J. and Wipke, W.T. (1969) Computer-assisted design of complex organic               diagnosis of HER2 status in breast cancer. Sci. Rep. http://dx.doi.org/10.1038/
                           syntheses. Science 166, 178–192                                                              srep45938
                        74 Coley, C.W. et al. (2017) Prediction of organic reaction outcomes using machine          103 Litjens, G. et al. (2016) Deep learning as a tool for increased accuracy and efficiency
                           learning. ACS Cent. Sci. 3, 434–443                                                          of histopathological diagnosis. Sci. Rep. 6, 26286
                        75 Jin, W. et al. (2017) Predicting organic reaction outcomes with Weisfeiler–Lehman        104 Bar, Y. et al. (2015) Deep learning with non-medical training used for chest
                           network. ArXiv arXiv:1709.04555                                                              pathology identification. Proc. SPIE Vol. 9414 pp. 94140V
                        76 Segler, M.H.S. and Waller, M.P. (2017) Neural-symbolic machine learning for              105 Cheng, J.-Z. et al. (2016) Computer-aided diagnosis with deep learning
                           retrosynthesis and reaction prediction. Chemistry 23, 5966–5971                              architecture: applications to breast lesions in US images and pulmonary nodules in
                        77 Segler, M.H.S. et al. (2017) Learning to plan chemical syntheses. ArXiv                      CT scans. Sci. Rep. 6, 24454
                           arXiv:1708.04202                                                                         106 Cha, K.H. et al. (2016) Urinary bladder segmentation in CT urography using deep-
                        78 Liu, B. et al. (2017) Retrosynthetic reaction prediction using neural sequence-to-           learning convolutional neural network and level sets. Med. Phys. 43, 1882–1896
                           sequence models. ACS Central Science 3, 1103–1113                                        107 Avendi, M. et al. (2016) A combined deep-learning and deformable-model
                        79 Pagadala, N.S. et al. (2017) Software for molecular docking: a review. Biophys. Rev.         approach to fully automatic segmentation of the left ventricle in cardiac MRI. Med.
                           9, 91–102                                                                                    Image Anal. 30, 108–119
                        80 Ragoza, M. et al. (2017) Protein–ligand scoring with convolutional neural                108 Li, R. et al. (2014) Deep learning based imaging data completion for improved
                           networks. J. Chem. Inf. Model. 57, 942–957                                                   brain disease diagnosis. International Conference on Medical Image Computing and
                        81 Trott, O. and Olson, A.J. (2010) AutoDock Vina: improving the speed and accuracy             Computer-Assisted Intervention, Springer. pp. 305–312
                           of docking with a new scoring function, efficient optimization, and                      109 Liu, S. et al. (2014) High-level feature based PET image retrieval with deep learning
                           multithreading. J. Comput. Chem. 31, 455–461                                                 architecture. J. Nucl. Med. 55 (Suppl. 1), 2028
                        82 Dunbar, J.B., Jr et al. (2011) CSAR benchmark exercise of 2010: selection of the         110 Behrmann, J. et al. (2017) Deep learning for tumor classification in imaging mass
                           protein–ligand complexes. J. Chem. Inf. Model. 51, 2036–2046                                 spectrometry. ArXiv arXiv:1705.01015
                        83 Gomes, J. et al. (2017) Atomic convolutional networks for predicting protein–            111 Inglese, P. et al. (2017) Deep learning and 3D-DESI imaging reveal the hidden
                           ligand binding affinity. ArXiv arXiv:1703.10603                                              metabolic heterogeneity of cancer. Chem. Sci. 8, 3500–3511
                        84 Wallach, I. et al. (2015) AtomNet: a deep convolutional neural network for               112 Chen, C.L. et al. (2016) Deep learning in label-free cell classification. Sci. Rep. 6,
                           bioactivity prediction in structure-based drug discovery. ArXiv arXiv:1510.02855             21471
                        85 Pereira, J.C. et al. (2016) Boosting docking-based virtual screening with deep           113 Zhang, W. et al. (2016) Deep model based transfer and multi-task learning for
                           learning. J. Chem. Inf. Model. 56, 2495–2506                                                 biological image analysis. IEEE Trans. Big Data http://dx.doi.org/10.1109/
                        86 Russakovsky, O. et al. (2015) ImageNet large scale visual recognition challenge.             TBDATA.2016.2573280
                           Int. J. Comput. Vision 115, 211–252                                                      114 Vinyals, O. et al. (2016) Matching networks for one shot learning. ArXiv
                        87 Mysinger, M.M. et al. (2012) Directory of Useful Decoys, Enhanced (DUD-E): better            arXiv:1606.04080
                           ligands and decoys for better benchmarking. J. Med. Chem. 55, 6582–6594                  115 Altae-Tran, H. et al. (2017) Low data drug discovery with one-shot learning. ACS
                        88 Sun, J. et al. (2017) ExCAPE-DB: an integrated large scale dataset facilitating Big          Cent. Sci. 3, 283–293
                           Data analysis in chemogenomics. J. Cheminformatics 9, 17                                 116 Graves, A. et al. (2016) Hybrid computing using a neural network with dynamic
                        89 Miller, G.A. (1995) WordNet: a lexical database for English. Commun. ACM 38, 39–             external memory. Nature 538, 471–476
                           41                                                                                       117 Chen, T. and Guestrin, C. (2016) XGBoost: a scalable tree boosting system. ArXiv
                        90 Li, F.-F. et al. (2009) ImageNet: constructing a large-scale image database. J. Vision       1603 arXiv:1603.02754
                           9, 1037                                                                                  118 A Kaggle Master Explains Gradient Boosting. Available at: http://blog.kaggle.com/
                        91 Wu, Z. et al. (2017) MoleculeNet: a benchmark for molecular machine learning.                2017/01/23/a-kaggle-master-explains-gradient-boosting/
                           ArXiv arXiv:1703.00564




                        1250   www.drugdiscoverytoday.com
