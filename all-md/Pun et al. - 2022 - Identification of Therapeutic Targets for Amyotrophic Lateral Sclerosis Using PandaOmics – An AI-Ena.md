                                                                                                                                               ORIGINAL RESEARCH
                                                                                                                                               published: 28 June 2022
                                                                                                                                       doi: 10.3389/fnagi.2022.914017




                                            Identification of Therapeutic Targets
                                            for Amyotrophic Lateral Sclerosis
                                            Using PandaOmics – An AI-Enabled
                                            Biological Target Discovery Platform
                                            Frank W. Pun 1† , Bonnie Hei Man Liu 1† , Xi Long 1† , Hoi Wing Leung 1 ,
                         Edited by:         Geoffrey Ho Duen Leung 1 , Quinlan T. Mewborne 2 , Junli Gao 2 , Anastasia Shneyderman 1 ,
           Anastasia V. Shindyapina,        Ivan V. Ozerov 1 , Ju Wang 1 , Feng Ren 1 , Alexander Aliper 1 , Evelyne Bischof 3,4 ,
     Brigham and Women’s Hospital,
                                            Evgeny Izumchenko 5 , Xiaoming Guan 6 , Ke Zhang 2,7 , Bai Lu 8 , Jeffrey D. Rothstein 9,10 ,
        and Harvard Medical School,
                                            Merit E. Cudkowicz 11* and Alex Zhavoronkov 1,12*
                       United States
                                            1
                      Reviewed by:            Insilico Medicine Hong Kong Ltd., Hong Kong Science and Technology Park, Hong Kong, Hong Kong SAR, China,
                                            2
                   Jessica Mandrioli,         Department of Neuroscience, Mayo Clinic Florida, Jacksonville, FL, United States, 3 College of Clinical Medicine, Shanghai
    University of Modena and Reggio         University of Medicine and Health Sciences, Shanghai, China, 4 International Center for Multimorbidity and Complexity
                           Emilia, Italy    in Medicine (ICMC), Universität Zürich, Zurich, Switzerland, 5 Department of Medicine, Section of Hematology and Oncology,
                     Allison Schaser,       University of Chicago, Chicago, IL, United States, 6 4B Technologies Limited, Suzhou BioBay, Suzhou, China, 7 Neuroscience
     Purdue University, United States       Graduate Program, Mayo Clinic Graduate School of Biomedical Sciences, Jacksonville, FL, United States, 8 School
                                            of Pharmaceutical Sciences, IDG/McGovern Institute for Brain Research, Tsinghua University, Beijing, China, 9 Brain Science
               *Correspondence:
                                            Institute, Johns Hopkins University School of Medicine, Baltimore, MD, United States, 10 Department of Neurology, Johns
                 Merit E. Cudkowicz
                                            Hopkins University School of Medicine, Baltimore, MD, United States, 11 Healey & AMG Center for ALS, Massachusetts
  Cudkowicz.Merit@mgh.harvard.edu
                                            General Hospital, Harvard Medical School, Boston, MA, United States, 12 Buck Institute for Research on Aging, Novato, CA,
                  Alex Zhavoronkov
                                            United States
                  alex@insilico.com
     † These authors have contributed

                   equally to this work     Amyotrophic lateral sclerosis (ALS) is a severe neurodegenerative disease with ill-
                                            defined pathogenesis, calling for urgent developments of new therapeutic regimens.
                   Specialty section:
         This article was submitted to
                                            Herein, we applied PandaOmics, an AI-driven target discovery platform, to analyze
  Cellular and Molecular Mechanisms         the expression profiles of central nervous system (CNS) samples (237 cases; 91
                        of Brain-aging,
                                            controls) from public datasets, and direct iPSC-derived motor neurons (diMNs) (135
                a section of the journal
      Frontiers in Aging Neuroscience       cases; 31 controls) from Answer ALS. Seventeen high-confidence and eleven novel
             Received: 06 April 2022        therapeutic targets were identified and will be released onto ALS.AI (http://als.ai/).
             Accepted: 31 May 2022          Among the proposed targets screened in the c9ALS Drosophila model, we verified
            Published: 28 June 2022
                                            8 unreported genes (KCNB2, KCNS3, ADRA2B, NR3C1, P2RY14, PPP3CB, PTPRC,
                              Citation:
            Pun FW, Liu BHM, Long X,
                                            and RARA) whose suppression strongly rescues eye neurodegeneration. Dysregulated
               Leung HW, Leung GHD,         pathways identified from CNS and diMN data characterize different stages of disease
                 Mewborne QT, Gao J,
                                            development. Altogether, our study provides new insights into ALS pathophysiology
 Shneyderman A, Ozerov IV, Wang J,
             Ren F, Aliper A, Bischof E,    and demonstrates how AI speeds up the target discovery process, and opens up new
     Izumchenko E, Guan X, Zhang K,         opportunities for therapeutic interventions.
   Lu B, Rothstein JD, Cudkowicz ME
            and Zhavoronkov A (2022)        Keywords: target discovery, target novelty, artificial intelligence, time machine, multi-omics
  Identification of Therapeutic Targets
     for Amyotrophic Lateral Sclerosis
                                            Abbreviations: AD, Alzheimer’s disease; AI, Artificial intelligence; ALS, Amyotrophic lateral sclerosis; fALS, Familial ALS;
 Using PandaOmics – An AI-Enabled           sALS, Sporadic ALS; c9ALS, C9orf72-mediated ALS; CNS, Central nervous system; Cn, Calcineurin; diMN, Direct iPSC-
 Biological Target Discovery Platform.      derived motor neuron; ER, Endoplasmic reticulum; HRE, Hexanucleotide repeat expansion; iPSC, Induced pluripotent stem
   Front. Aging Neurosci. 14:914017.        cell; KOL, Key opinion leader; Kv, voltage-gated potassium channel; LFC, log2-transformed fold change; MN, Motor neuron;
      doi: 10.3389/fnagi.2022.914017        PD, Parkinson’s disease; RNA-seq, RNA sequencing; UPR, Unfolded protein response.



Frontiers in Aging Neuroscience | www.frontiersin.org                              1                                            June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                              AI-Identified Targets for ALS




INTRODUCTION                                                              (Riviere et al., 1998). Tiglutik, the oral suspension formulation
                                                                          of riluzole, was designed for ALS patients with difficulties in
Amyotrophic lateral sclerosis (ALS) is a rare neuromuscular               swallowing. Edaravone is a free radical scavenger against reactive
disease resulting from progressive degeneration of motor                  oxygen species-driven MN death and inflammation (Jami et al.,
neurons (MNs) in the brain and spinal cord. With involvement              2015; Watanabe et al., 2018). It was approved for marketing and
of celebrities, politicians, and athletes worldwide, the Ice Bucket       manufacturing in Japan in 2015, and received FDA-approval as
Challenge in 2014 successfully promoted the awareness of this             an ALS treatment in 2017. Clinically, edaravone demonstrates
devastating illness. It is the most common MN disease (Roman,             its potent antioxidant property by reducing peroxynitrite and
1996), with the incidence ranging from 0.6 to 3.8 per 100,000             its association with neurotoxin in cerebrospinal fluid (Yoshino
person-years (Longinetti and Fang, 2019). Approximately 16,500            and Kimura, 2006) and plasma (Nagase et al., 2016) of ALS
ALS cases were diagnosed in the United States in 2015                     patients, respectively. Although significant improvement in
(Mehta et al., 2018a). The onset of the disease typically                 ALS Functional Rating Scale-Revised (ALSFRS-R) score is
occurs in middle adulthood, with a mean survival time                     reported in edaravone-treated ALS patients (Writing Group and
hovering at 3-5 years post diagnosis (Chio et al., 2009).                 Edaravone (MCI-186) ALS 19 Study Group, 2017; Takahashi
Although the signs and symptoms of ALS vary due to the                    et al., 2017), its long-term efficacy remains questionable and
difference in the region of neurons being affected, patients              requires additional trials for confirmation. Nuedexta is an oral
usually experience painless progressive muscle weakness and               medication containing dextromethorphan and quinidine. Phase
paralysis. ALS is an age-related disease, with the prevalence             3 studies have demonstrated its efficacy in reducing the frequency
expected to increase with population aging (Mehta et al.,                 and severity of pseudobulbar affect in ALS patients (Brooks et al.,
2018b). It is reported that aging induces damaged protein                 2004; Pioro et al., 2010).
accumulation, oxidative stress, disrupted energy homeostasis,                 Thanks to the advancements in genomic profiling techniques,
and DNA damage, reducing the viability of the affected neurons            numerous genome-wide association studies have screened for
(Hou et al., 2019).                                                       common genetic variants in ALS and have identified novel
   ALS can be categorized based on its root causes - familial or          candidates as either genetic risk factors or biomarkers (e.g.,
sporadic (Grad et al., 2017). Familial ALS (fALS) contributes             ACSL5, KIF5A, ATXN2, and MOBP) (van Rheenen et al., 2016;
to 10% of the cases and involves mutations in specific genetic            Gibson et al., 2017; Nicolas et al., 2018; Nakamura et al., 2020).
loci that are inherited in an autosomal dominant manner                   Genomic profiling of central nervous system (CNS) tissues
(Alsultan et al., 2016). Over 20 genetic risk factors are                 and blood from ALS patients may also assist in uncovering
identified for fALS (Souza et al., 2015). Notably, SOD1,                  the differentially expressed genes that contribute to disease-
TARDBP, C9orf72, and FUS have been extensively characterized.             driving mechanisms (Dangond et al., 2004; Zhang et al., 2011;
According to a pooled summary of mutation frequency in                    Riva et al., 2016; Swindell et al., 2019). Furthermore, the
111 studies, those four major ALS-associated genes explain                utility of both cellular and animal models with ALS-linked
47.7% fALS and 5.2% sporadic ALS (sALS) cases (Zou                        gene variants helps to determine the potential interacting
et al., 2017), leaving a substantial fraction of the genetic              partners of those ALS-linked genes, providing multiple lines
basis of ALS undiscovered. Given the heterogeneous genetic                of evidence for uncovering disease pathology (Jeong et al.,
involvement in ALS, several pathophysiological mechanisms                 2011; Milanese et al., 2014; Fujisawa et al., 2016). Here, we
have been proposed, including aberrant proteostasis, altered              applied PandaOmics, an artificial intelligence (AI)-powered
RNA metabolism, nucleocytoplasmic transport defects,                      target discovery platform, to explore dysregulated expression of
mitochondrial dysfunction, DNA repair deficiency, axonal                  genes and altered pathways across various ALS-related datasets
transport defects, vesicle transport dysregulation, excitotoxicity,       with a goal to identify potential therapeutic targets. As illustrated
oligodendrocyte        dysfunction,     and    neuroinflammation          in Figure 1, we utilized post-mortem CNS tissues and direct iPSC
(Mejzini et al., 2019).                                                   (induced pluripotent stem cell)-differentiated motor neurons
   Presently, ALS remains an incurable disease due to an                  (diMN) derived from ALS patients to perform target discovery.
inadequate understanding of disease mechanisms. The                       Using over 20 AI and bioinformatics models, PandaOmics
United States Food and Drug Administration (FDA) has                      ranks targets based on their target-disease associations as
approved four drugs for the treatment of ALS, including                   well as information on druggability, developmental state and
Riluzole, Tiglutik, Edaravone, and Nuedexta. Riluzole - an                tissue specificity. By customizing different filter settings, 17
inhibitor of sodium channel α subunit - is the first FDA-                 high-confidence and 11 novel candidates (28 in total) were
approved neuroprotective agent for ALS and the only drug                  selected as potential ALS therapeutic targets. Proposed targets
that prolongs the survival of ALS patients. Beside blocking               will be released onto the platform ALS.AI1 . To evaluate the
the glutamatergic transmission, riluzole has a wide range                 utility of this approach, proposed candidates were validated
of neural effects, including inhibition of persistent and fast            in a Drosophila model mimicking C9orf72-mediated ALS
sodium currents, suppression of neurotransmitter release,                 (c9ALS), the most common fALS case. The aim of this
diminishment of voltage-gated calcium and potassium currents,             study is to demonstrate the utilization of the AI-driven target
and potentiation of calcium-dependent potassium current
(Doble, 1996; Bellingham, 2011). These are possible explanations
for the modest efficacy of riluzole in extending patients’ survival       1
                                                                              http://als.ai/



Frontiers in Aging Neuroscience | www.frontiersin.org                 2                                      June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                              AI-Identified Targets for ALS



discovery platform – PandaOmics – to identify therapeutic                    The non-Hispanic and non-Latino whites represented the
targets for ALS.                                                          largest ethnic group in the datasets from Answer ALS, amounting
                                                                          to over 85% of the total samples. In this regard, diMN samples
                                                                          belonging to this ethnic group with both transcriptomic and
MATERIALS AND METHODS                                                     proteomic data were selected for the current analysis. The
                                                                          samples were further divided into 25 fALS and 110 sALS
Data Sources and Availability                                             based on the presence or absence of the family history of ALS
Microarray and RNA sequencing (RNA-seq) datasets for ALS                  occurrence. As a result, two subtype-dependent comparisons
patients and control samples were retrieved from public                   were built using the diMN transcriptomic and proteomic data,
repositories and processed by PandaOmics for downstream                   respectively (Table 1).
analysis and target identification. Over 60 ALS-related datasets
of various tissue sources were available in PandaOmics
                                                                          Meta-Analysis
(Supplementary Figure 1), including datasets of post-mortem               To identify potential targets for ALS, all case-control
CNS tissues, iPSC-derived neurons, blood, etc. For each dataset,          comparisons belonging to the same comparison groups (two CNS
samples could be divided into subgroups based on their                    groups: five fALS and seven sALS transcriptomic comparisons;
clinical subtypes or other phenotypic attributes. In addition,            four diMN groups: fALS transcriptomic, sALS transcriptomic,
transcriptomic and proteomic data of the diMNs, generated                 fALS proteomic, and sALS proteomic comparisons) were pooled
from ALS patients and neurologically healthy subjects in Answer           into a single meta-analysis, yielding a total of six meta-analyses.
ALS (Baxi et al., 2022) were uploaded to PandaOmics and                   An illustration of the target identification process is available in
incorporated in our analyses.                                             Supplementary Figure 2.
   The raw transcriptomic data of CNS comparisons were
available in public repositories, which could be retrieved by
                                                                          PandaOmics Scores
their series identifiers. In addition, transcriptomic and proteomic       The advance of generative adversarial networks (GANs)
profiles of the diMN samples were available to investigators upon         accelerated the process of target discovery using transcriptomic
request and approval from Answer ALS.                                     data and de novo molecular design (Aliper et al., 2016; West et al.,
                                                                          2018; Vanhaelen et al., 2020). PandaOmics was a cloud-based
                                                                          target discovery platform that incorporated multiple scores
Answer ALS                                                                developed using transcriptomic and proteomic data, text data
At present, Answer ALS is the largest collaborative effort in             including grants, scientific literature, publications, patents,
ALS bringing together multiple research organizations and key             stock reports, molecular data, as well as multiple meta-data
opinion leaders (KOLs). Over eight hundred ALS patients                   repositories. It was accessible on a software-as-a-service (SaaS)
and one hundred healthy controls from eight neuromuscular                 basis at https://pandaomics.com. PandaOmics utilized advanced
clinics distributed across the United States were enrolled in             deep learning models and AI approaches to predict the target
this project. Blood sample was collected at the first visit of            genes associated with a given disease through a combination of
each participant. The iPSC lines were generated from peripheral           Omics AI scores, Text-based AI scores, Finance scores, and KOL
blood mononuclear cells extracted from whole blood via an                 scores (Supplementary Table 1). In addition, Druggability filters,
episomal iPSC reprogramming system. The iPSCs underwent                   Tissue specificity filters, Target family filters, and Development
three major stages of differentiation for 32 days to generate the         filters could be applied to further refine the list to meet the
mixture of mature motor neuron populations. Detailed protocol             user’s research goals. The AI and bioinformatic models were
for the diMN generation and standards of quality assurance were           validated with our “time machine” approach, enabling unique
described by Baxi et al. (2022). The consortium generated multi-          and flexible therapeutic target hunting workflows. During
omics data comprising genomic, epigenomic, transcriptomic,                the target identification process, our AI models dynamically
proteomic, laboratory test, medical records and other data. A data        assessed disease targets based on a variety of measures, such as
portal was established and open to both academia and industry.            novelty, accessibility by small molecules and biologics, safety and
                                                                          tissue expression specificity, to collectively generate hypotheses
Dataset and Comparison Selection                                          around their potential druggability profiles. Previous studies
Given that the degeneration of motor neurons in the brain                 demonstrated the effectiveness of PandaOmics to identify novel
and spinal cord underlay ALS pathogenesis, CNS tissue datasets            and repurposing therapeutic targets (Insilico Medicine, 2022;
were selected for analysis in the present study. Since the family         Pun et al., 2022; Vera et al., 2022).
history of ALS occurrence was not available for the CNS
datasets, patients were classified into different subtypes based          Validation of the Scoring Approach
on their genotypes. Samples carrying one of the four major                The “time machine” approach was applied for the validation
fALS-linked gene variations (SOD1, TARDBP, FUS, and C9orf72)              of the ability of a model to identify the truly novel targets
were classified as the fALS group, and those with other or                of the disease of interest. The data before a given year was
unspecified gene variations as the sALS group, yielding five              used as training data and the trained model was then evaluated
independent fALS as well as seven independent sALS case-                  based on the targets entering the clinical trial after the given
control comparisons (Table 1).                                            year (Supplementary Figure 3A). Two validation metrics were


Frontiers in Aging Neuroscience | www.frontiersin.org                 3                                      June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                 AI-Identified Targets for ALS




  FIGURE 1 | Flowchart for ALS target discovery and drug repurposing. Target identification was performed with the public CNS tissue-based datasets, and diMN
  data from Answer ALS on PandaOmics. Targets were divided into two categories: novel targets for further investigation and targets for drug repurposing. The targets
  will be released onto ALS.AI. Feedback on proposed targets will be collected from ALS KOLs to select the best candidates for further validation. The identified
  targets will be further validated using in vivo and in vitro models. The combined usage of PandaOmics and ALS.AI significantly reduces the time required for novel
  target discovery and drug investigation for ALS treatment, which points to a potential direction to search for the treatment of other human diseases.



used to validate the scoring approach. Log fold change of                               where hgcdf was a hypergeometric cumulative distribution
enrichment (ELFC) referred to the log-transformed fold change                           function. A score with higher values of ELFC and HGPV
of enrichment showing how much the top of the list was enriched                         corresponded to the higher predictive power of the target-disease
by known targets, and was calculated by formula (I):                                    association (Supplementary Figure 3B).

                                              targetsk · N
                  ELFC(score) = log 2 (                    )                  (I)
                                              k · targetsN                              Filter Setting for Target Identification
                                                                                        To find high-confidence targets, all Omics and Text-based scores
where targetsk was the number of known targets for this disease                         were employed, along with the Grant Funding score which
in top-k (or 0.1 if there were none), and targetsN was the                              was the most representative in the Financial category, and two
total number of known targets for this disease among the                                KOL scores (credible attention index and impact factor) that
genes that were available for a particular PandaOmics score.                            prioritized the targets based on literature evidence in high-quality
And hypergeometric p-value (HGPV) stood for the statistical                             journals. To make sure the identified targets were actionable,
significance of the effect and showed how likely the same level                         the Druggable Class filter was switched on. Simultaneously, we
of enrichment could be achieved from the random distribution                            customized the Druggability filters to screen targets already
and was calculated by formula (II):                                                     associated with small molecules and not considered as essential
                                                                                        genes in the Online GEne Essentiality database (Supplementary
                                                                                        Figure 4). A list of high-confidence druggable targets was ranked
  HGPV(score) = −log 10 (1 − hgcdf (targetsk , k, targetsN , N))                        in descending order based on their metascores, and the top-50
                                                              (II)                      targets were selected for further investigation.


Frontiers in Aging Neuroscience | www.frontiersin.org                               4                                          June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                          AI-Identified Targets for ALS



TABLE 1 | ALS case-control comparisons using CNS and diMN samples.

Subtype      Data series         Platform       Technology          Source               Mutant gene   # Case   # Control    Year           References

CNS comparisons
fALS     E-MTAB-1925          A-MEXP-2246        Microarray      Motor Cortex              C9orf72        3         3        2013      Donnelly et al., 2013
fALS       GSE67196            GPL11154          RNA-seq          Cerebellum               C9orf72        8         8        2015     Prudencio et al., 2015
fALS       GSE67196            GPL11154          RNA-seq         Frontal Cortex            C9orf72        8         9        2015     Prudencio et al., 2015
fALS       GSE68605             GPL570           Microarray      Motor Neurons             C9orf72        8         3        2015    Cooper-Knock et al., 2015
fALS       GSE20589             GPL570           Microarray      Motor Neurons              SOD1          3         7        2010       Kirby et al., 2011
sALS      GSE122649            GPL18573          RNA-seq         Motor Cortex                 –          26         12       2018        Tam et al., 2019
sALS      GSE124439            GPL16791          RNA-seq         Frontal Cortex               –          65          9       2018        Tam et al., 2019
sALS      GSE124439            GPL16791          RNA-seq         Motor Cortex                 –          80          8       2018        Tam et al., 2019
sALS       GSE19332             GPL570           Microarray      Motor Neurons                –           3          7       2009        Cox et al., 2010
sALS          GSE76220           GPL9115          RNA-seq     Spinal Motor Neurons            –          13         8        2015        Krach et al., 2018
sALS          GSE67196          GPL11154          RNA-seq         Cerebellum                  –          10         8        2015      Prudencio et al., 2015
sALS          GSE67196          GPL11154          RNA-seq        Frontal Cortex               –          10         9        2015      Prudencio et al., 2015
diMN transcriptomic comparisons
fALS         Answer ALS       Novaseq 6000        RNA-seq            diMN                     –          25         31       2022         Baxi et al., 2022
sALS         Answer ALS       Novaseq 6000        RNA-seq            diMN                     –          110        31       2022         Baxi et al., 2022
diMN proteomic comparisons
fALS         Answer ALS        SCIEX 6600        SWATH-MS            diMN                     –          25         31       2022         Baxi et al., 2022
sALS         Answer ALS        SCIEX 6600        SWATH-MS            diMN                     –          110        31       2022         Baxi et al., 2022


   Similarly, novel ALS targets were identified without prior                         where N stood for the total number of pathways defined in
knowledge by restricting the Druggability filter to a higher                          Reactome database, K represented the number of dysregulated
novelty level, selecting only the Omics scores, and disabling                         pathways in the interested biological process, n was the total
the Text-based, Financial, and KOL scores (Supplementary                              number of dysregulated pathways in a comparison group, and r
Figure 5). After recalculating the metascores with the new                            represented the number of pathways belonging to the interested
criteria, the top-50 ranked genes were selected as novel targets                      biological process. The p-values were adjusted by Bonferroni
for further analysis.                                                                 correction for multiple testing.

Pathway Analysis                                                                      Drosophila Genetics and Eye
The schematic representation of pathway analyses conducted                            Degeneration Scoring
in the present study is shown in Supplementary Figure 6.
                                                                                      All flies were raised at 25◦ C on the regular yeast-cornmeal-
The degree of pathway dysregulation was determined by the
                                                                                      molasses diet. Flies expressing expanded G4 C2 repeats were
PandaOmics proprietary iPANDA algorithm accounting for the
                                                                                      generated by injecting pUAST plasmids with 30 G4 C2 repeats
differential gene expression and the topological decomposition of
                                                                                      in a w1118 strain. Details were discussed in Xu et al. (2013).
pathways (Ozerov et al., 2016), which was adopted in pathway
                                                                                      For genetic screens, GMR-GAL4, UAS-(G4 C2 )30 /CyO, twi-GAL4,
activation scoring (Makarev et al., 2014; Zhu et al., 2015). We
                                                                                      UAS-GFP was crossed to UAS-RNAi against genes of interest.
analyzed all the CNS and diMN comparison groups for pathway
                                                                                      Non-CyO offspring were collected and aged for 15 days. Eye
dysregulation based on Version 73 of the Reactome database
                                                                                      degeneration was scored using a method described in Zhang
(Jassal et al., 2020). For each group, a pathway was considered as
                                                                                      et al. (2015) based on the disruption in the external morphology
dysregulated when 1) its alteration was unidirectional in greater
                                                                                      of the eye with positive or negative scores corresponding to an
than or equal to 80% of all the comparisons of the ALS subtype,
                                                                                      increase or decrease in severity. A modification score ranging
and 2) the absolute iPANDA value reached the threshold of 0.01
                                                                                      from −4 to 2 was used to describe the relative severity of the
in at least one comparison of a subtype. Networks of dysregulated
                                                                                      morphology defect based on the following phenotypes: amount
pathways were constructed using EnrichmentMap (Merico et al.,
                                                                                      and orientation of supernumerary interommatidial bristles,
2010) in Cytoscape (Shannon et al., 2003). The hierarchical
                                                                                      necrotic patches, retinal collapse, size, ommatidial structure, and
level of pathways retrieved from the Reactome database was
                                                                                      degree of depigmentation.
employed as the basis for the annotation of pathway clusters in
the networks. The dysregulated pathways of each group were
further evaluated for their enrichment in each of the top-level
biological processes of Reactome hierarchy using hypergeometric                       RESULTS
tests by formula (III):
                                                                                      Potential Therapeutic Targets
                                          N−K 
                                r−1 K                                                 In the present study, 12 CNS-based comparisons and
                                X     i      n−i
                      p = 1−               N
                                                             (III)                   4 diMN-based comparisons (Table 1) of ALS patients
                                    i=0          n                                    and healthy controls were subjected to 6 corresponding


Frontiers in Aging Neuroscience | www.frontiersin.org                             5                                      June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                      AI-Identified Targets for ALS



TABLE 2 | List of potential therapeutic targets.

Gene1                  fALS2                   sALS2                 Protein family                     Tissue enrichment3                   Proposed ALS mechanism

High-confidence (CNS)
ADRA2B                  80%                        50%                    GPCR                          Low tissue specificity                    Protein degradation
CYBB                    80%                        86%                 Ion channel                  Blood, lung, lymphoid tissue                    Oxidative stress
FLT1*                   80%                        57%               Receptor kinase                          Placenta                               Inflammation
MAP3K5*                 80%                        71%                Protein kinase                        Adrenal gland                              Apoptosis
MAPK1                   80%                        71%                CMGC kinase                               Brain                                  Apoptosis
NOS1                    80%                        86%               Oxidoreductase                   Brain and skeletal muscle                     Oxidative stress
NR3C1*                  80%                        86%              Nuclear receptor                    Low tissue specificity                Inflammation, excitotoxicity
PTK2*                   40%                        86%               Tyrosine kinase                    Low tissue specificity                    Protein aggregation
PTPRC                   80%                        86%           Receptor phosphatase                  Blood, lymphoid tissue                        Inflammation
RARA                    50%                        14%              Nuclear receptor                    Low tissue specificity                       Neurogenesis
Novel (CNS)
AHCYL1                 100%                        71%                   Enzyme                         Low tissue specificity                         Apoptosis
KCNB2                   60%                        83%                 Ion channel              Brain, lymphoid tissue, pituitary gland              Excitotoxicity
P2RY14                  40%                        14%                    GPCR                 Granulocytes, dendritic cells, placenta               Inflammation
SCYL1                   40%                        14%                Protein kinase                    Low tissue specificity                         Apoptosis
SLC25A10                20%                        29%                 Transporter                               Liver                              Oxidative stress
STUB1*                  20%                        14%               Acyltransferase                    Low tissue specificity                    Protein degradation
High-confidence (diMN)
DNMT3A            0.1324 (0.0346)         0.0773 (0.1172)           Methyltransferase                   Low tissue specificity                         Apoptosis
ERN1               0.2058 (0.003)         0.0699 (0.1644)             Protein kinase                    Low tissue specificity              Protein aggregation, apoptosis
G6PD#            −0.1416 (0.0487)        −0.0847 (0.1337)            Oxidoreductase                             Testis                              Oxidative stress
HSPD1*#           0.1363 (0.1365)         0.1916 (0.0083)               Isomerase                               Vagina                       FUS pathology, inflammation
PPIA*#            0.1728 (0.0338)         0.2361 (0.0003)               Isomerase                       Low tissue specificity              TDP-43 pathology, inflammation
RPS6KB1           0.1558 (0.0297)         0.1426 (0.0052)              AGC kinase                       Low tissue specificity                    Protein aggregation
VCP*#              0.0212 (0.637)         0.0776 (0.0411)               Hydrolase                       Low tissue specificity                 Mitochondrial dysfunction
Novel (diMN)
KCNS3             0.3886 (0.0995)         0.3338 (0.0282)              Ion channel                         Skeletal muscle                           Excitotoxicity
PPP3CB#          −0.3048 (0.0115)        −0.1371 (0.1725)                Esterase                          Skeletal muscle                  Protein aggregate degradation
PSMC6#           −0.2636 (0.0402)        −0.1502 (0.0926)               Hydrolase                       Low tissue specificity                        Proteostasis
METTL21A           0.196 (0.0012)         0.0827 (0.0432)           Methyltransferase                   Low tissue specificity                    Protein aggregation
TOPORS            0.2161 (0.0135)         0.1385 (0.0184)            Acyltransferase                    Low tissue specificity                         Apoptosis
1 Manually curated aging-associated genes (marked with *) based on clinical trials (https://clinicalTrials.gov/), publication, geroprotectors (http://geroprotectors.org) and

GenAge database (https://genomics.senescence.info/genes/index.html); for the diMN targets, targets identified using proteomic data are marked with #;
2 Shown for CNS targets are percentages of comparisons with up-regulated target (LFC > 0) out of five fALS or seven sALS comparisons; Shown for diMN targets are

LFC and p-value in parenthesis;
3 Tissue enrichment (RNA) retrieved from Human Protein Atlas (https://www.proteinatlas.org/) on November 15, 2021.




meta-analyses, generating 12 target lists with two levels of                               rescue of degenerations in the c9ALS Drosophila model are
novelty for detailed target evaluation. Potential therapeutic                              discussed below.
targets for ALS were selected based on their ranking
calculated by PandaOmics, consistency of the dysregulated                                  ADRA2B
expression across different comparisons, druggability, safety                              ADRA2B was upregulated in 80% of CNS transcriptomic fALS
assessment, and clinical trial status, yielding a list of 28                               comparisons. Our c9ALS fly model showed that RNAi against
potential candidates (Table 2). Seventeen high-confidence                                  Octα2R (fly ortholog of ADRA2B) ameliorated eye degeneration
and eleven novel therapeutic targets were identified from                                  (Score = −3, Figure 2C and Table 3) indicating that suppressing
post-mortem CNS tissue- and diMN-derived data. All                                         the expression of ADRA2B may offer beneficial effects to fALS
selected targets belonged to the druggable classes defined                                 patients. Our findings were in line with the study reporting
by PandaOmics, with supportive evidence on either ALS                                      that treatment with ADRA2B agonist (rilmenidine) worsened
or neurodegeneration, and ranked as the top-50 targets in                                  motor neuron degeneration in SOD1G93A mice (Perera et al.,
at least one of the meta-analyses. For CNS targets, they                                   2018). ADRA2B was connected with several available drugs.
were consistently upregulated or downregulated in at least                                 Both agonists and antagonists targeting ADRA2B were tested
80% of all comparisons for fALS, sALS or both. Selected                                    for multiple neurological diseases, such as bipolar disease,
promising targets whose suppression led to the most notable                                brain injury, and Parkinson’s disease (PD), but not ALS. As


Frontiers in Aging Neuroscience | www.frontiersin.org                                  6                                             June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                    AI-Identified Targets for ALS




  FIGURE 2 | Loss of seven unreported fly orthologs, corresponding to eight genes, strongly rescued (G4 C2 )30 -mediated neurodegeneration in a c9ALS Drosophila
  model. (A) A scale of magnitude of degeneration in fly eyes expressing (G4 C2 )30 scored from –4 to 2. The control flies (score 0), whose eyes expressing (G4 C2 )30 ,
  exhibited eye degeneration, as indicated by necrotic patches, loss of ommatidia, depigmentation, and retinal collapse. The degree of eye degeneration rescue by
  RNAi of the gene of interest (goi) ranged from –4 to 2, where score –4 represented the strongest degree of rescue and score 2 stood for the highest degree of
  enhancement. (B) Number of genes whose loss gave rise to different degrees of modifications. Strong rescue stood for a score ≤ –3, moderate (mod.) rescue or
  enhance for a score ≤ –2 or ≥ 2, mild rescue or enhance for a score ≤ –1 or ≥ 1, and no effect for a score > –1 and < 1. For a gene with multiple fly orthologs, the
  score corresponding to the strongest modification of eye degeneration was used to represent the effect of suppressing the gene. (C) Fly eyes expressing (G4 C2 )30
  with RNAi against (from left to right) Shab (fly ortholog of KCNB2 and KCNS3), Octα2R (fly ortholog of ADRA2B), ERR (fly ortholog of NR3C1), AstC-R1 (fly ortholog
  of P2RY14), Pp2B-14D (fly ortholog of PPP3CB), Ptp69D (fly ortholog of PTPRC), and Eip78C (fly ortholog of RARA).



such, our findings suggested ADRA2B as a potential drug                                 Current drugs targeting MAP3K5 were not tested in neurological
repurposing target for ALS.                                                             disease. RNAi against Ask1 (fly ortholog of MAP3K5) moderately
                                                                                        rescued eye degeneration (Score = −2, Table 3) in the c9ALS fly
NR3C1                                                                                   model, indicating MAP3K5 was a potential therapeutic target for
NR3C1 was found to be generally upregulated in both CNS                                 ALS. Notably, our findings aligned with previous study reporting
fALS (80%) and sALS (86%) comparisons. NR3C1 encodes a                                  that MAP3K5 inhibitors prolonged the survival of SOD1mut mice
glucocorticoid receptor with a dual role as a modulator of                              (Fujisawa et al., 2016), and were supported by accumulating
transcription factors and a transcription factor itself. Over 60                        evidence indicating that activation of MAP3K5 may contribute to
drugs are associated with NR3C1, including both agonists and                            neurodegeneration (Nishitoh et al., 2002; Kadowaki et al., 2005;
antagonists. NR3C1 agonist and its ligand, glucocorticoids, were                        Hu et al., 2011; Lee et al., 2012). Elevated levels of MAP3K5 were
widely adopted as the standard treatment for inflammatory                               also reported in lymphocytes from ALS patients (Mougeot et al.,
diseases (Escoter-Torres et al., 2019). However, none of the                            2011) and motor neurons of SOD1 transgenic mice (Holasek
ALS patients reached the pre-defined responder criteria with                            et al., 2005). Additionally, other studies revealed the linkage
the immunosuppression therapy involving two NR3C1 agonists,                             between SOD1 mutant and MAP3K5 activation in neuronal cell
viz. methylprednisolone and prednisone (Fournier et al., 2018).                         death (Nishitoh et al., 2008; Lee et al., 2014), further supporting
In contrast, an NR3C1 antagonist (CORT113176) reduced the                               our observations.
expression and origin of pro-inflammatory factors (Meyer et al.,
2020), as well as suppressed glial reactivity (Meyer et al.,                            ERN1
2018) in the ALS-mimic mouse model. Our RNAi experiment                                 ERN1, encoding IRE1, was upregulated in diMN transcriptomic
in the fly model also demonstrated that inhibition of ERR                               fALS samples (LFC = 0.2058, p = 0.003). The suppression of
(fly ortholog of NR3C1) strongly abolished eye degeneration                             Ire1 in flies impeded eye degeneration (Score = −2, Table 3),
(Score = −3, Figure 2C and Table 3), suggesting NR3C1 as an                             supporting ERN1 as another potential target for ALS. IRE1
actionable target for ALS.                                                              is one of the primary sensors for unfolded protein response
                                                                                        (UPR), which serves as a critical stress response that copes
MAP3K5                                                                                  with endoplasmic reticulum (ER) stress and maintains cell
Upregulation of MAP3K5 was observed in 80% of fALS                                      viability. IRE1 signaling was considered to be pathogenic in
comparisons and 71% of sALS comparisons in CNS tissue.                                  ALS (Montibeller and de Belleroche, 2018), Alzheimer’s disease


Frontiers in Aging Neuroscience | www.frontiersin.org                               7                                             June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                            AI-Identified Targets for ALS



TABLE 3 | Screen results using a c9ALS Drosophila model.

Human symbol                 Fly symbol                 Availability of fly model            Score               Interpretation                   References

KCNB2                            Shab                             Yes                         −3.5               Strong rescue                         –
KCNS3                            Shab                             Yes                         −3.5               Strong rescue                         –
VCP                             TER94                             Yes                         −3.5               Strong rescue                 Zhang et al., 2015
ADRA2B                         Octα2R                             Yes                          −3                Strong rescue                         –
NR3C1                            ERR                              Yes                          −3                Strong rescue                         –
P2RY14                         AstC-R1                            Yes                          −3                Strong rescue                         –
                               AstC-R2                            Yes                          −2              Moderate rescue                         –
PPP3CB                        Pp2B-14D                            Yes                          −3                Strong rescue                         –
                              CanA-14F                            Yes                          −2              Moderate rescue                         –
PTPRC                          Ptp69D                             Yes                          −3                Strong rescue                         –
RARA                           Eip78C                             Yes                          −3                Strong rescue                         –
                                 EcR                              Yes                         −2.5             Moderate rescue                         –
                                 Hr96                             Yes                          −2              Moderate rescue                         –
                               Eip75B                             Yes                         Lethal                     –                             –
PTK2                              Fak                             Yes                         −2.5             Moderate rescue                         –
AHCYL1                         AhcyL1                             Yes                          −2              Moderate rescue                         –
DNMT3A                          ADD1                              Yes                          −2              Moderate rescue                         –
                                  sba                             Yes                           0               No modification                        –
ERN1                              Ire1                            Yes                          −2              Moderate rescue                         –
MAP3K5                           Ask1                             Yes                          −2              Moderate rescue                         –
MAPK1                               rl                            Yes                          −2              Moderate rescue                         –
SCYL1                            yata                             Yes                          −2              Moderate rescue                         –
STUB1                          STUB1                              Yes                          −2              Moderate rescue                         –
TOPORS                          Topors                            Yes                          −2              Moderate rescue                         –
G6PD                               Zw                             Yes                          −1                  Mild rescue                         –
NOS1                             Nos                              Yes                          −1                  Mild rescue                         –
HSPD1                          Hsp60A                             Yes                         −0.5              No modification                        –
CYBB                             Duox                             Yes                           0               No modification                        –
PSMC6                            Rpt4                             Yes                           0               No modification                Zhang et al., 2015
PPIA                           CG7768                             Yes                          0.5              No modification                Neuro et al., 2021
                                 Cyp1                             Yes                          0.5              No modification                Neuro et al., 2021
FLT1                              Pvr                             Yes                           1              Mild enhancement                Neuro et al., 2021
RPS6KB1                          S6k                              Yes                           2            Moderate enhancement                      –
METTL21A                       CG5013                              No                           –                      –                                –
SLC25A10                         Dic1                              No                           –                      –                                –

Both KCNB2 and KCNS3 correspond to Shab in Drosophila. A score of −3.5 stood for the situation that some offspring flies were scored −4 and some were −3. The
same applies to the scores of −2.5, −0.5 and 0.5.



(AD) (Duran-Aniotz et al., 2017) and PD (Yan et al., 2019). In                          gains in ALS (Morello et al., 2018). KCNS3 was reported
SOD1G93A mice, IRE1 protein level was elevated with disease                             to be upregulated in early pathological stages of AD (Saura
progression (Chen et al., 2015). Moreover, administration of                            et al., 2015), and as a risk gene in PD (Perrone et al., 2021).
PPAR agonist exerted its protective effect on neurodegeneration                         Administration of 4-Aminopyridine, a non-selective blocker of
through suppression of IRE1-mediated ER stress response (Tong                           Kv channels, restored ion channel dynamics, rescued neuronal
et al., 2016), further backing our results.                                             activity, and relieved ER stress in ALS MNs (Naujock et al., 2016),
                                                                                        reinforcing our hypothesis.
KCNB2 and KCNS3
KCNB2 and KCNS3, two members of the voltage-gated                                       P2RY14
potassium channel (Kv) family, were upregulated in CNS sALS                             P2RY14 was downregulated in 86% (14% upregulated) of CNS
(83%) comparisons and diMN transcriptomic sALS samples                                  sALS comparisons. It encodes a purinergic receptor responding
(LFC = 0.3338, p = 0.0282), respectively. In agreement with                             to UDP-glucose and other UDP-sugars coupled to G-proteins,
our results, the inhibition of Shab (fly ortholog of KCNB2 and                          and provides a novel candidate for drug development. The
KCNS3) substantially hampered eye degeneration in the fly model                         role of P2RY14 in neurodegeneration remains unclear, as both
(Score = −3.5, Figure 2C and Table 3). Apart from playing                               neuroprotective and neurotoxic roles were reported. While it may
a key role in modulating neuronal excitability, Kv channels                             execute its neuroprotective function by inhibiting the expression
are also involved in cell cycle progression, proliferation, and                         of MMP9 in AD (Erb et al., 2015), increased P2RY14 expression
apoptosis (Bachmann et al., 2020). It was suggested that KCNB2                          was observed in rat primary LPS-mediated microglial activation
was one of the genes with the most significant copy number                              (Bianco et al., 2005), correlating with neuroinflammation. Our


Frontiers in Aging Neuroscience | www.frontiersin.org                               8                                      June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                   AI-Identified Targets for ALS




  FIGURE 3 | Network of dysregulated pathways in CNS comparisons. Each node represented a dysregulated pathway consisting of a set of genes. Nodes with
  similar gene contents (similarity coefficient > 0.35) were connected by edges, and the thickness of node-linking edges was proportional to the similarity between a
  pair of gene sets. Clusters of pathways were annotated based on the hierarchical level of pathways retrieved from the Reactome database. The constituent
  pathways of a cluster were colored in red or blue for activation or inactivation. Only clusters containing more than three pathways were shown.



results showed that suppressions of the two fly orthologs                              CanA-14F; Figure 2C and Table 3) on fly eye degeneration,
of P2RY14 (AstC-R1 and AstC-R2) by RNAis reduced eye                                   which indicated that perturbation of PPP3CB had functional
degeneration in the c9ALS Drosophila model (Score = −3 for                             correlations with neurodegeneration in ALS.
AstC-R1, Score = −2 for AstC-R2, Figure 2C and Table 3),
suggesting that further investigation of P2RY14 function in
neurodegeneration is warranted to confirm its relevance as                             Validation of AI-Based Target Discovery
potential target in ALS.                                                               in a c9ALS Drosophila Model
                                                                                       To validate whether the targets we have identified were relevant to
PPP3CB                                                                                 the disease, we used the c9ALS Drosophila model of ALS (Zhang
PPP3CB, encoding the β-isoform of the catalytic subunit of                             et al., 2015). This model is based on the over-expression of a
Calcineurin (Cn), was selected as a potential target for ALS.                          GGGGCC (G4 C2 ) hexanucleotide repeat expansion (HRE) in
Reduction of PPP3CB protein level was detected in diMN                                 C9orf72, the most common driver of ALS (DeJesus-Hernandez
fALS samples (LFC = −0.3048, p = 0.0115). Cn stability                                 et al., 2011; Renton et al., 2011). Previously, we showed
depended on its interaction with SOD1 (Neurath et al.,                                 that expression of 30 repeats of G4 C2 [(G4 C2 )30 ] using the
1992). Weakening of SOD1G93A -Cn interaction in SOD1G93A                               UAS/GAL4 system, under the control of GMR-GAL4 (Brand
mice decreased Cn stability, leading to the defect in TDP-43                           and Perrimon, 1993), induced progressive neurodegeneration
dephosphorylation and TDP-43 aggregation (Kim et al., 2019).                           in Drosophila eyes, as indicated by defects in the external
Activation of PPP3CB/Cn stimulated the activity of transcription                       eye morphology (Zhang et al., 2015). Using this model, we
factor EB, and eventually promoted autophagy to ameliorate                             have previously performed several RNAi screens (Zhang et al.,
neurodegeneration (Rusmini et al., 2019). RNAis against Pp2B-                          2015; Neuro et al., 2021), which identified many genes whose
14D and CanA-14F (two fly orthologs of PPP3CB) exerted                                 loss modifies (G4 C2 )30 -mediated eye degeneration. To validate
suppressive effects (Score = −3 for Pp2B-14D, Score = −2 for                           our findings, we compared the candidates identified by the


Frontiers in Aging Neuroscience | www.frontiersin.org                              9                                             June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                            AI-Identified Targets for ALS



PandaOmics analysis and our fly screening results. The severity          innate immune system, hemostasis, carbohydrates metabolism,
of eye degeneration was assessed using the scoring scale shown in        and ERBB4 signaling mainly contained activated pathways
Figure 2A. As summarized in Table 3, the 28 candidate human              identified in fALS but not the sALS; while the clusters of
genes correlated to 34 orthologs in the fly. No fly models were          FGFR signaling, RNA metabolism, and RNA polymerase III
available for SLC25A10 and METTL21A. Suppression of 18 of                transcription mainly contained inhibited pathways identified
these 26 targets using RNAi strongly or moderately rescued eye           in the sALS only.
degeneration (Table 3 and Figure 2B), suggesting that these                  The dysregulated pathways in the diMN ALS groups
genes may contribute to (G4 C2 )30 -mediated neurotoxicity. On           belonged to different biological processes when compared to
the other hand, depletion of S6k (fly ortholog of RPS6KB1)               the CNS groups. For the diMN transcriptomic comparisons,
moderately enhanced eye degeneration. Representative images of           pathways of the cap-dependent translation, and diseases of
fly eyes whose degenerations were strongly rescued by RNAi are           the neuronal system were found to be activated in ALS case
shown in Figure 2C.                                                      groups (Figure 4A). For the diMN proteomic comparisons, the
                                                                         RNA polymerase III transcription, GABA receptor, and GPCR
Clustering of Dysregulated Pathways                                      signaling pathways were found to be inhibited (Figure 4B). On
The Reactome database provides the hierarchical organization             the other hand, pathways of DNA homologous recombination
of signaling pathways grouped into broader domains of                    repair were activated. The pathways related to signal transduction
biological functions (Sidiropoulos et al., 2017). Therefore, all         and its related diseases, transmembrane transporter disorders,
the pathways in our analysis here were classified into 27                and transcriptional regulation by RUNX3 formed the largest
biological processes, each of which corresponded to one top-level        cluster due to their shared genes of the ubiquitin-proteasome
pathway according to the Reactome hierarchy. In CNS groups,              system, such as the ubiquitin genes (UBC, UBB and UBA52),
dysregulated pathways in ALS patients were overrepresented               the proteasome genes (SEM1, RPS27A, and PSM subunits), and
in the immune system process (fALS, adjusted p = 3.26E-7),               the ER-associated degradation genes (VCP, SEL1L, OS9, ERLEC1,
signal transduction process (sALS, adjusted p = 9.20E-5), and            and DERL2).
hemostasis (fALS, adjusted p = 0.0054). The diMN transcriptomic
groups were enriched for dysregulated pathways belonging to
the protein metabolism process (sALS, adjusted p = 0.0093).              DISCUSSION
The dysregulated pathways in the diMN proteomic groups were
overrepresented in the processes of disease (sALS, adjusted              After decades of research, the genetic and environmental
p = 3.38E-8), DNA repair (fALS, adjusted p = 0.0233), and                factors contributing to the etiology of ALS remain inadequately
developmental biology (fALS, adjusted p = 0.0255). The details of        defined. Integrative multi-omics approaches have been employed
dysregulated pathways in different biological processes are shown        to dissect the disease pathophysiology (Ruffini et al., 2020;
in Supplementary Table 2.                                                Volonte et al., 2020; Straub et al., 2021). PandaOmics is a
   Furthermore, pathways with similar gene contents were                 fully integrated AI-based platform with a wide range of omics
connected to form clusters. As shown in Figure 3, the                    and text data sources (Vera et al., 2022). Compared to other
most prominent cluster of the dysregulated pathways in                   existing tools for target discovery, PandaOmics has several
CNS ALS groups (relative to healthy cohort) was associated               unique advantages with respect to user experience, algorithms,
with the activated innate immune system, which consisted                 the comprehensive database, and the time machine validation
of activated pathways of the Toll-like receptor cascades,                approach (Zhavoronkov et al., 2019). In an easy to use manner,
cytokine signaling, and regulation of complement cascade.                this platform is able to define druggable targets using multiple
Several clusters of pathways known to be associated with ALS             advanced bioinformatics and AI models, accelerating the drug
pathogenesis were also identified, including activated pathways          discovery process (Insilico Medicine, 2022; Pun et al., 2022).
of programmed cell death, unfolded protein response, and                 Therefore, PandaOmics represents a unique and user-friendly
ERBB4 signaling. Other activated clusters included pathways              AI-driven target discovery platform for therapeutic target
of the extracellular matrix organization, MET signaling,                 exploration based on multi-omics data analysis, that requires no
hemostasis, oncogenic MAPK signaling, ABC transporter                    prior knowledge of computational biology.
disorders, interferon signaling, carbohydrate metabolism,                   With the advance of medical care and improved lifestyles,
and cell cycle pathways associated with G1-S DNA damage                  human life expectancy has been significantly lengthened, which
checkpoint. Whereas pathways related to FGFR signaling,                  in turn poses significant health-associated challenges, due to the
RNA metabolism, and RNA polymerase III transcription                     shift in demographic structure toward the aged. Despite multiple
were inhibited. In addition, pathways of RNA polymerase                  risk factors being proposed to contribute to ALS, aging remains
I and II transcription, mitochondrial protein import, and                one of the most prevalent risk factors and driving forces for
NCAM signaling for neurite out-growth were also suppressed               developing the disease (Pandya and Patani, 2020). Identifying
(Supplementary Table 3). Notably, there were only a few                  dual-purpose targets implicated in both aging and ALS is an
dysregulated pathways overlapping between fALS and sALS                  intriguing geroscience approach for extending healthspan and
groups (i.e., upregulated pathways of erythropoietin activated           delaying age-associated health issues (Melov, 2016). Among
PI3-kinase annotated as squares in Figure 3), and most clusters          the 28 shortlisted therapeutic targets identified in this study, 8
were specific to a sole ALS subtype. For example, clusters of            (28.6%, marked with asterisks in Table 2) were suggested to


Frontiers in Aging Neuroscience | www.frontiersin.org               10                                     June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                           AI-Identified Targets for ALS




     FIGURE 4 | Network of dysregulated pathways in diMN comparisons. Dysregulated pathways based on diMN (A) transcriptomic and (B) proteomic comparisons.
     Notations refer to Figure 3. Only clusters containing more than three pathways were shown.



be aging-associated based on the evidence from clinical trials2 ,                      We showed that several enriched pathway clusters were
publications, geroprotectors3 and GenAge database, indicating                       closely linked with ALS-driven mechanisms. For example,
the association between aging and ALS.                                              RNA metabolism was commonly dysregulated in our analysis
   As summarized in Figure 5, therapeutic targets identified                        regardless of tissue type. Altered RNA metabolism was indicated
in our work were mainly associated with the two fundamental                         as a key concern in ALS (Zaepfel and Rothstein, 2021). Several
cellular processes in the pathogenesis of ALS – proteostasis                        research groups have evaluated the relevance of ALS genes to
dysfunction and neuronal death. Twenty-six targets                                  RNA metabolism, revealing that mutations in TDP-43 (Tollervey
were validated in the c9ALS Drosophila model, of which                              et al., 2011; Barmada et al., 2015; Russo et al., 2017; Donde
eighteen demonstrated that their depletion has rescued                              et al., 2019; Coyne et al., 2021), FUS (Barmada et al., 2015) and
neurodegeneration, while the loss of RPS6KB1 resulted in                            C9orf72 (Donnelly et al., 2013; Lee et al., 2013) induce pathogenic
an opposite effect. This validation confirmed the power of                          RNA metabolic changes in ALS. It is noteworthy that there were
PandaOmics in identifying therapeutic targets with potential                        many discrepancies between CNS and diMN pathway networks.
roles in ALS neurodegeneration. Although some of the proposed                       Pathways controlling innate immune response and programmed
targets were not directly associated with neurodegeneration,                        cell death were found to be upregulated in our CNS comparisons.
all of them have been reported to participate in pathways                           The hemostasis and erythropoietin signaling pathways were also
that may contribute to ALS development. Some well-known                             upregulated, suggesting an activated neuro-immune hemostasis
ALS-associated genes, such as TARDBP, C9orf72 and FUS,                              network in response to the CNS tissue damages (De Luca et al.,
were not included in our target list, as they did not belong                        2018). These results are in agreement with the properties of post-
to any druggable classes and thus were filtered out. SOD1,                          mortem CNS tissues, consisting of miscellaneous cell types, such
ranked among top 10 in the high-confidence genes of diMN                            as neurons, glial cells, as well as CNS-resident and infiltrated
proteomic meta-analyses, was also not proposed in the present                       immune cells upon neuronal injury. Such that the observed
study, as its role in ALS pathology is well-established. Overall,                   inflammatory disturbance in the ALS CNS tissues reflected the
we demonstrated our AI-enabled target discovery approach                            late-stage phenotype in ALS or a general phenomenon in the
in accelerating the novel ALS target discovery process for new                      dying brain. Conversely, diMN ALS samples were solely derived
therapeutic regimen development.                                                    from motor neurons, without the influence of non-neuron cells
                                                                                    and the aging process. Such comparisons clearly reflected the
                                                                                    disease pathology in motor neurons. We also showed that
2
    https://clinicaltrials.gov/                                                     GABAergic signaling pathways were downregulated. This may
3
    http://geroprotectors.org                                                       lead to an increase in glutamate toxicity (Foerster et al., 2012;


Frontiers in Aging Neuroscience | www.frontiersin.org                          11                                         June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                AI-Identified Targets for ALS




  FIGURE 5 | Proposed targets in ALS-associated pathways. Several proposed targets, labeled in green, were presented in pathways related to ALS pathogenesis,
  including neuronal cell death, oxidative stress, neuroinflammation, and proteostasis dysfunction. Information of associated networks was retrieved from KEGG ALS
  pathway (map05014), Protein processing in endoplasmic reticulum (map04141), T cell receptor signaling pathway (map04660), Ubiquitin mediated proteolysis
  (map04120), and Pentose phosphate pathway (map00030).



Romano et al., 2021). Excitotoxicity, a pathophysiological                            development, maintenance and repair of the nervous system
condition caused by excessive glutamate stimulation, is suspected                     (Reuss and von Bohlen und Halbach, 2003; Maddaluno et al.,
as a mediator driving ALS development (Van Den Bosch                                  2017; Klimaschewski and Claus, 2021). The inhibition of
et al., 2006; Armada-Moreira et al., 2020). GABAergic signaling                       FGFR signaling indicates the reduction of neurogenetic effects
may function to counteract excessive neuronal excitability,                           underlying ALS etiology, which was confirmed in the CNS sALS
inducing a calming effect. Furthermore, pathways in homologous                        groups (Figure 3). However, it was not observed in the CNS
recombination, a DNA damage response, and cap-dependent                               fALS groups, which might stem from the lack of association
translation initialization, a component in the RNA metabolism,                        between FGF signaling and C9orf72 mutations that represent the
were dysregulated in diMN comparisons but not CNS. These                              dominant genotype in the fALS comparisons (Table 1).
processes are likely to contribute to ALS initiation (Sun et al.,                         The current study has a limited number of fALS samples
2020), indicating that the diMN comparisons revealed early-stage                      in both post-mortem and diMN comparisons due to the rarity
signatures of disease development. A recent study investigating                       of fALS incidence. Another limitation of our analysis is the
Alzheimer’s progression in the human brain highlighted the                            under-representation of racial groups other than the Caucasians.
importance of integrating human data with data generated using                        Future studies should include samples from more ethnically
cell lines and animal models, in order to better understand                           heterogeneous populations. ALS is a progressive disorder, driven
various stages of disease evolution (Penney et al., 2020). As such,                   by numerous interconnected mechanisms. While future studies
our usage of post-mortem CNS tissue as well as diMN samples                           are warranted to assess the pathogenic mechanisms underlying
provides a more detailed view of ALS pathogenesis.                                    every stage of disease development, data generated in the current
   It is not surprising that fewer pathways were uniformly                            analysis is likely representing two stages in ALS development -
altered in sALS relative to fALS comparisons given the complex                        the late-stage in post-mortem CNS tissue, and the early-stage
genetic bases and the large variability among sALS individuals                        reflected in diMN samples, harvested on Day 32. This time frame
(Figure 3). However, there were some pathway clusters that are                        is generally adopted as the maturation time point of diMNs
specific to sALS, such as the FGFR signaling axis. Fibroblast                         (Du et al., 2015; Guo et al., 2017; Solomon et al., 2021); therefore,
growth factors and their receptors play essential roles in the                        this study model might not well represent the aging effect



Frontiers in Aging Neuroscience | www.frontiersin.org                            12                                           June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                             AI-Identified Targets for ALS



on ALS disease progression. Including additional diMN time                                   AUTHOR CONTRIBUTIONS
points throughout the developmental stages of the disease might
enhance the comprehensiveness of the analysis and provide a                                  FP performed the data analysis, result interpretation, project
more detailed insight on ALS progression.                                                    administration, and writing the original draft. BLi and XL
    In conclusion, this study demonstrates the application of                                conducted the data analysis, visualization, result interpretation,
PandaOmics target discovery system to identify and prioritize                                and writing the original draft. HL performed the result
high-confidence and novel targets for ALS with our latest AI                                 interpretation and validation. GL conducted the result
models based on comprehensive omics data analysis. Several                                   interpretation and website design. QM performed the fly
well-characterized mechanisms in ALS pathology were found to                                 experiments and result interpretation, and wrote the manuscript.
be dysregulated, including the immune system, RNA metabolism,                                JG performed the fly experiments and result interpretation.
excitotoxicity, as well as programmed cell death. Seventeen                                  AS conducted the data curation and processing. IO performed
high-confidence and eleven novel therapeutic targets were                                    the data curation, methodology and software. JW, FR, and
identified from CNS and diMN samples. CNS data mainly                                        XG performed result interpretation. AA was responsible for
reflects the late-stage signatures of ALS, while results from diMN                           methodology and resources. EB and EI performed result
comparisons are more likely to be attributed to the early-stage                              interpretation and reviewed the manuscript. KZ provided
signatures. Combining the usage of diMN and post-mortem CNS                                  conceptualization, funding acquisition, supervision for the
samples could provide a comprehensive understanding of ALS                                   fly experiments, and wrote the manuscript. BLu performed
disease progression. The employment of the Drosophila model                                  result interpretation and reviewed the manuscript. JR and
exemplified a fast screen of AI-identified targets. Among the                                MC conducted the data acquisition, result interpretation and
26 proposed targets screened in the c9ALS Drosophila model,                                  reviewed the manuscript. AZ provided the conceptualization,
we were able to verify 8 unreported genes (KCNB2, KCNS3,                                     resources, and supervision. All authors have read and agreed to
ADRA2B, NR3C1, P2RY14, PPP3CB, PTPRC, and RARA) whose                                        the published version of the manuscript.
suppression strongly rescued eye neurodegeneration. Future
studies are warranted to further define their pathogenic role and
potential as therapeutic targets for c9- and other types of ALS
using diMNs or mammalian models. To accelerate novel target
                                                                                             FUNDING
discovery and drug investigation for ALS, targets identified in this                         Experiments performed in this work were supported by the
study will be disclosed on ALS.AI. Altogether, the present study                             Robert Packard Center for ALS Research, Target ALS consortia,
offers new insights on how AI speeds up the target discovery                                 and the Frick Foundation for ALS Research.
process from years to months.


DATA AVAILABILITY STATEMENT                                                                  ACKNOWLEDGMENTS
The original contributions presented in this study are included                              The authors thank Answer ALS for providing the diMN data.
in the article/Supplementary Material, further inquiries can be                              We also thank Ms Elizaveta Ekimova for helping design ALS.AI
directed to the corresponding author/s.                                                      (http://als.ai/).


ETHICS STATEMENT
                                                                                             SUPPLEMENTARY MATERIAL
Ethical review and approval were not required as only public
available human data and no animal experiments were involved                                 The Supplementary Material for this article can be found
in the study. ALS data were obtained with written consent from                               online at: https://www.frontiersin.org/articles/10.3389/fnagi.
every ALS and control patient.                                                               2022.914017/full#supplementary-material


REFERENCES                                                                                   Bachmann, M., Li, W., Edwards, M. J., Ahmad, S. A., Patel, S., Szabo, I., et al. (2020).
                                                                                                Voltage-Gated Potassium Channels as Regulators of Cell Death. Front Cell Dev.
Aliper, A., Plis, S., Artemov, A., Ulloa, A., Mamoshina, P., and Zhavoronkov, A.                Biol. 8:611853. doi: 10.3389/fcell.2020.611853
   (2016). Deep learning applications for predicting pharmacological properties              Barmada, S. J., Ju, S., Arjun, A., Batarse, A., Archbold, H. C., Peisach, D., et al.
   of drugs and drug repurposing using transcriptomic data. Mol. Pharm. 13,                     (2015). Amelioration of toxicity in neuronal models of amyotrophic lateral
   2524–2530. doi: 10.1021/acs.molpharmaceut.6b00248                                            sclerosis by hUPF1. Proc. Natl. Acad. Sci. U. S. A. 112, 7821–7826. doi: 10.1073/
Alsultan, A. A., Waller, R., Heath, P. R., and Kirby, J. (2016). The genetics of                pnas.1509744112
   amyotrophic lateral sclerosis: current insights. Degener. Neurol. Neuromuscul.            Baxi, E. G., Thompson, T., Li, J., Kaye, J. A., Lim, R. G., Wu, J., et al. (2022). Answer
   Dis. 6, 49–64. doi: 10.2147/DNND.S84956                                                      ALS, a large-scale resource for sporadic and familial ALS combining clinical
Armada-Moreira, A., Gomes, J. I., Pina, C. C., Savchak, O. K., Goncalves-Ribeiro,               and multi-omics data from induced pluripotent cell lines. Nat. Neurosci. 25,
   J., Rei, N., et al. (2020). Going the extra (synaptic) mile: excitotoxicity as the           226–237. doi: 10.1038/s41593-021-01006-0
   road toward neurodegenerative diseases. Front. Cell Neurosci. 14:90. doi: 10.             Bellingham, M. C. (2011). A review of the neural mechanisms of action and clinical
   3389/fncel.2020.00090                                                                        efficiency of riluzole in treating amyotrophic lateral sclerosis: what have we




Frontiers in Aging Neuroscience | www.frontiersin.org                                   13                                                 June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                              AI-Identified Targets for ALS



   learned in the last decade?. CNS Neurosci. Ther. 17, 4–31. doi: 10.1111/j.1755-            Fournier, C. N., Schoenfeld, D., Berry, J. D., Cudkowicz, M. E., Chan, J., Quinn, C.,
   5949.2009.00116.x                                                                              et al. (2018). An open label study of a novel immunosuppression intervention
Bianco, F., Fumagalli, M., Pravettoni, E., D’Ambrosi, N., Volonte, C., Matteoli,                  for the treatment of amyotrophic lateral sclerosis. Amyotroph. Lateral Scler.
   M., et al. (2005). Pathophysiological roles of extracellular nucleotides in glial              Frontotemporal Degener. 19, 242–249. doi: 10.1080/21678421.2017.1421666
   cells: differential expression of purinergic receptors in resting and activated            Fujisawa, T., Takahashi, M., Tsukamoto, Y., Yamaguchi, N., Nakoji, M., Endo, M.,
   microglia. Brain Res. Brain Res. Rev. 48, 144–156. doi: 10.1016/j.brainresrev.                 et al. (2016). The ASK1-specific inhibitors K811 and K812 prolong survival in
   2004.12.004                                                                                    a mouse model of amyotrophic lateral sclerosis. Hum. Mol. Genet. 25, 245–253.
Brand, A. H., and Perrimon, N. (1993). Targeted gene expression as a means                        doi: 10.1093/hmg/ddv467
   of altering cell fates and generating dominant phenotypes. Development 118,                Gibson, S. B., Downie, J. M., Tsetsou, S., Feusier, J. E., Figueroa, K. P., Bromberg,
   401–415. doi: 10.1242/dev.118.2.401                                                            M. B., et al. (2017). The evolving genetic risk for sporadic ALS. Neurology 89,
Brooks, B. R., Thisted, R. A., Appel, S. H., Bradley, W. G., Olney, R. K.,                        226–233. doi: 10.1212/WNL.0000000000004109
   Berg, J. E., et al. (2004). Treatment of pseudobulbar affect in ALS with                   Grad, L. I., Rouleau, G. A., Ravits, J., and Cashman, N. R. (2017). Clinical
   dextromethorphan/quinidine: a randomized trial. Neurology 63, 1364–1370.                       spectrum of amyotrophic lateral sclerosis (ALS). Cold Spring Harb. Perspect.
   doi: 10.1212/01.wnl.0000142042.50528.2f                                                        Med. 7:a024117. doi: 10.1101/cshperspect.a024117
Chen, D., Wang, Y., and Chin, E. R. (2015). Activation of the endoplasmic                     Guo, W., Fumagalli, L., Prior, R., and Van Den Bosch, L. (2017). Current advances
   reticulum stress response in skeletal muscle of G93A∗ SOD1 amyotrophic lateral                 and limitations in modeling ALS/FTD in a dish using induced pluripotent stem
   sclerosis mice. Front. Cell Neurosci. 9:170. doi: 10.3389/fncel.2015.00170                     cells. Front. Neurosci. 11:671. doi: 10.3389/fnins.2017.00671
Chio, A., Logroscino, G., Hardiman, O., Swingler, R., Mitchell, D., Beghi, E., et al.         Holasek, S. S., Wengenack, T. M., Kandimalla, K. K., Montano, C., Gregor, D. M.,
   (2009). Prognostic factors in ALS: a critical review. Amyotroph. Lateral Scler. 10,            Curran, G. L., et al. (2005). Activation of the stress-activated MAP kinase, p38,
   310–323. doi: 10.3109/17482960802566824                                                        but not JNK in cortical motor neurons during early presymptomatic stages
Cooper-Knock, J., Bury, J. J., Heath, P. R., Wyles, M., Higginbottom, A.,                         of amyotrophic lateral sclerosis in transgenic mice. Brain Res. 1045, 185–198.
   Gelsthorpe, C., et al. (2015). C9ORF72 GGGGCC expanded repeats produce                         doi: 10.1016/j.brainres.2005.03.037
   splicing dysregulation which correlates with disease severity in amyotrophic               Hou, Y., Dan, X., Babbar, M., Wei, Y., Hasselbalch, S. G., Croteau, D. L., et al.
   lateral sclerosis. PLoS One 10:e0127376. doi: 10.1371/journal.pone.0127376                     (2019). Ageing as a risk factor for neurodegenerative disease. Nat. Rev. Neurol.
Cox, L. E., Ferraiuolo, L., Goodall, E. F., Heath, P. R., Higginbottom, A., Mortiboys,            15, 565–581. doi: 10.1038/s41582-019-0244-7
   H., et al. (2010). Mutations in CHMP2B in lower motor neuron predominant                   Hu, X., Weng, Z., Chu, C. T., Zhang, L., Cao, G., Gao, Y., et al. (2011).
   amyotrophic lateral sclerosis (ALS). PLoS One 5:e9872. doi: 10.1371/journal.                   Peroxiredoxin-2 protects against 6-hydroxydopamine-induced dopaminergic
   pone.0009872                                                                                   neurodegeneration via attenuation of the apoptosis signal-regulating kinase
Coyne, A. N., Baskerville, V., Zaepfel, B. L., Dickson, D. W., Rigo, F., Bennett, F.,             (ASK1) signaling cascade. J. Neurosci. 31, 247–261. doi: 10.1523/JNEUROSCI.
   et al. (2021). Nuclear accumulation of CHMP7 initiates nuclear pore complex                    4589-10.2011
   injury and subsequent TDP-43 dysfunction in sporadic and familial ALS. Sci.                Insilico Medicine (2022). AI-Discovered Anti-Fibrotic Product Candidate Enters
   Transl. Med. 13:eabe1923. doi: 10.1126/scitranslmed.abe1923                                    Phase 1 Human Clinical Trial. Eurekalert. New York, NY: Insilico Medicine.
Dangond, F., Hwang, D., Camelo, S., Pasinelli, P., Frosch, M. P., Stephanopoulos,             Jami, M. S., Salehi-Najafabadi, Z., Ahmadinejad, F., Hoedt, E., Chaleshtori,
   G., et al. (2004). Molecular signature of late-stage human ALS revealed by                     M. H., Ghatrehsamani, M., et al. (2015). Edaravone leads to proteome
   expression profiling of postmortem spinal cord gray matter. Physiol. Genomics                  changes indicative of neuronal cell protection in response to oxidative stress.
   16, 229–239. doi: 10.1152/physiolgenomics.00087.2001                                           Neurochem. Int. 90, 134–141. doi: 10.1016/j.neuint.2015.07.024
De Luca, C., Colangelo, A. M., Alberghina, L., and Papa, M. (2018). Neuro-immune              Jassal, B., Matthews, L., Viteri, G., Gong, C., Lorente, P., Fabregat, A., et al. (2020).
   hemostasis: homeostasis and diseases in the central nervous system. Front. Cell                The reactome pathway knowledgebase. Nucleic Acids Res. 48, D498–D503. doi:
   Neurosci. 12:459. doi: 10.3389/fncel.2018.00459                                                10.1093/nar/gkz1031
DeJesus-Hernandez, M., Mackenzie, I. R., Boeve, B. F., Boxer, A. L., Baker, M.,               Jeong, G. B., Mojsilovic-Petrovic, J., Boccitto, M., and Kalb, R. (2011). Signaling
   Rutherford, N. J., et al. (2011). Expanded GGGGCC hexanucleotide repeat in                     events in axons and/or dendrites render motor neurons vulnerable to
   noncoding region of C9ORF72 causes chromosome 9p-linked FTD and ALS.                           mutant superoxide dismutase toxicity. J. Neurosci. 31, 295–299. doi: 10.1523/
   Neuron 72, 245–256. doi: 10.1016/j.neuron.2011.09.011                                          JNEUROSCI.4824-10.2011
Doble, A. (1996). The pharmacology and mechanism of action of riluzole.                       Kadowaki, H., Nishitoh, H., Urano, F., Sadamitsu, C., Matsuzawa, A., Takeda, K.,
   Neurology 47, S233–S241. doi: 10.1212/wnl.47.6_suppl_4.233s                                    et al. (2005). Amyloid beta induces neuronal cell death through ROS-mediated
Donde, A., Sun, M., Ling, J. P., Braunstein, K. E., Pang, B., Wen, X., et al. (2019).             ASK1 activation. Cell Death Differ. 12, 19–24. doi: 10.1038/sj.cdd.4401528
   Splicing repression is a major function of TDP-43 in motor neurons. Acta                   Kim, J. M., Billington, E., Reyes, A., Notarianni, T., Sage, J., Agbas, E., et al.
   Neuropathol. 138, 813–826. doi: 10.1007/s00401-019-02042-8                                     (2019). Impaired Cu-Zn superoxide dismutase (SOD1) and calcineurin (Cn)
Donnelly, C. J., Zhang, P. W., Pham, J. T., Haeusler, A. R., Mistry, N. A., Vidensky,             interaction in ALS: a presumed consequence for TDP-43 and zinc aggregation
   S., et al. (2013). RNA toxicity from the ALS/FTD C9ORF72 expansion is                          in Tg SOD1(G93A) rodent spinal cord tissue. Neurochem. Res. 44, 228–233.
   mitigated by antisense intervention. Neuron 80, 415–428. doi: 10.1016/j.neuron.                doi: 10.1007/s11064-017-2461-z
   2013.10.015                                                                                Kirby, J., Ning, K., Ferraiuolo, L., Heath, P. R., Ismail, A., Kuo, S. W., et al. (2011).
Du, Z. W., Chen, H., Liu, H., Lu, J., Qian, K., Huang, C. L., et al. (2015).                      Phosphatase and tensin homologue/protein kinase B pathway linked to motor
   Generation and expansion of highly pure motor neuron progenitors from                          neuron survival in human superoxide dismutase 1-related amyotrophic lateral
   human pluripotent stem cells. Nat. Commun. 6:6626. doi: 10.1038/ncomms7626                     sclerosis. Brain. 134, 506–517. doi: 10.1093/brain/awq345
Duran-Aniotz, C., Cornejo, V. H., Espinoza, S., Ardiles, A. O., Medinas, D. B.,               Klimaschewski, L., and Claus, P. (2021). Fibroblast growth factor signalling in the
   Salazar, C., et al. (2017). IRE1 signaling exacerbates Alzheimer’s disease                     diseased nervous system. Mol. Neurobiol. 58, 3884–3902. doi: 10.1007/s12035-
   pathogenesis. Acta Neuropathol. 134, 489–506. doi: 10.1007/s00401-017-1694-x                   021-02367-0
Erb, L., Cao, C., Ajit, D., and Weisman, G. A. (2015). P2Y receptors in Alzheimer’s           Krach, F., Batra, R., Wheeler, E. C., Vu, A. Q., Wang, R., Hutt, K., et al. (2018).
   disease. Biol. Cell 107, 1–21. doi: 10.1111/boc.201400043                                      Transcriptome-pathology correlation identifies interplay between TDP-43 and
Escoter-Torres, L., Caratti, G., Mechtidou, A., Tuckermann, J., Uhlenhaut, N. H.,                 the expression of its kinase CK1E in sporadic ALS. Acta Neuropathol. 136,
   and Vettorazzi, S. (2019). Fighting the fire: mechanisms of inflammatory gene                  405–423. doi: 10.1007/s00401-018-1870-7
   regulation by the glucocorticoid receptor. Front. Immunol. 10:1859. doi: 10.               Lee, J. K., Hwang, S. G., Shin, J. H., Shim, J., and Choi, E. J. (2014). CIIA prevents
   3389/fimmu.2019.01859                                                                          SOD1(G93A)-induced cytotoxicity by blocking ASK1-mediated signaling.
Foerster, B. R., Callaghan, B. C., Petrou, M., Edden, R. A., Chenevert, T. L., and                Front. Cell Neurosci. 8:179. doi: 10.3389/fncel.2014.00179
   Feldman, E. L. (2012). Decreased motor cortex gamma-aminobutyric acid in                   Lee, K. W., Zhao, X., Im, J. Y., Grosso, H., Jang, W. H., Chan, T. W., et al. (2012).
   amyotrophic lateral sclerosis. Neurology 78, 1596–1600. doi: 10.1212/WNL.                      Apoptosis signal-regulating kinase 1 mediates MPTP toxicity and regulates glial
   0b013e3182563b57                                                                               activation. PLoS One 7:e29935. doi: 10.1371/journal.pone.0029935




Frontiers in Aging Neuroscience | www.frontiersin.org                                    14                                                 June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                                 AI-Identified Targets for ALS



Lee, Y. B., Chen, H. J., Peres, J. N., Gomez-Deza, J., Attig, J., Stalekar, M., et al.          Neuro, L. C., Li, J., Lim, R. G., Kaye, J. A., Dardov, V., Coyne, A. N., et al. (2021). An
   (2013). Hexanucleotide repeats in ALS/FTD form length-dependent RNA foci,                       integrated multi-omic analysis of iPSC-derived motor neurons from C9ORF72
   sequester RNA binding proteins, and are neurotoxic. Cell Rep. 5, 1178–1186.                     ALS patients. iScience 24:103221. doi: 10.1016/j.isci.2021.103221
   doi: 10.1016/j.celrep.2013.10.049                                                            Nicolas, A., Kenna, K. P., Renton, A. E., Ticozzi, N., Faghri, F., Chia, R., et al.
Longinetti, E., and Fang, F. (2019). Epidemiology of amyotrophic lateral sclerosis:                (2018). Genome-wide analyses identify KIF5A as a novel ALS gene. Neuron 97,
   an update of recent literature. Curr. Opin. Neurol. 32, 771–776. doi: 10.1097/                  1268–1283.e6. doi: 10.1016/j.neuron.2018.02.027
   WCO.0000000000000730                                                                         Nishitoh, H., Kadowaki, H., Nagai, A., Maruyama, T., Yokota, T., Fukutomi, H.,
Maddaluno, L., Urwyler, C., and Werner, S. (2017). Fibroblast growth factors:                      et al. (2008). ALS-linked mutant SOD1 induces ER stress- and ASK1-dependent
   key players in regeneration and tissue repair. Development 144, 4047–4060.                      motor neuron death by targeting Derlin-1. Genes Dev. 22, 1451–1464. doi:
   doi: 10.1242/dev.152587                                                                         10.1101/gad.1640108
Makarev, E., Cantor, C., Zhavoronkov, A., Buzdin, A., Aliper, A., and Csoka,                    Nishitoh, H., Matsuzawa, A., Tobiume, K., Saegusa, K., Takeda, K., Inoue, K., et al.
   A. B. (2014). Pathway activation profiling reveals new insights into age-related                (2002). ASK1 is essential for endoplasmic reticulum stress-induced neuronal
   macular degeneration and provides avenues for therapeutic interventions.                        cell death triggered by expanded polyglutamine repeats. Genes Dev. 16, 1345–
   Aging 6, 1064–1075. doi: 10.18632/aging.100711                                                  1355. doi: 10.1101/gad.992302
Mehta, P., Kaye, W., Raymond, J., Punjani, R., Larson, T., Cohen, J., et al. (2018a).           Ozerov, I. V., Lezhnina, K. V., Izumchenko, E., Artemov, A. V., Medintsev,
   Prevalence of amyotrophic lateral sclerosis - United States, 2015. MMWR Morb.                   S., Vanhaelen, Q., et al. (2016). In silico Pathway Activation Network
   Mortal. Wkly. Rep. 67, 1285–1289. doi: 10.15585/mmwr.mm6746a1                                   Decomposition Analysis (iPANDA) as a method for biomarker development.
Mehta, P., Kaye, W., Raymond, J., Wu, R., Larson, T., Punjani, R., et al. (2018b).                 Nat. Commun. 7:13427. doi: 10.1038/ncomms13427
   Prevalence of amyotrophic lateral sclerosis - United States, 2014. MMWR Morb.                Pandya, V. A., and Patani, R. (2020). Decoding the relationship between ageing
   Mortal. Wkly. Rep. 67, 216–218. doi: 10.15585/mmwr.mm6707a3                                     and amyotrophic lateral sclerosis: a cellular perspective. Brain 143, 1057–1072.
Mejzini, R., Flynn, L. L., Pitout, I. L., Fletcher, S., Wilton, S. D., and Akkari, P. A.           doi: 10.1093/brain/awz360
   (2019). ALS genetics, mechanisms, and therapeutics: where are we now?. Front.                Penney, J., Ralvenius, W. T., and Tsai, L. H. (2020). Modeling Alzheimer’s disease
   Neurosci. 13:1310. doi: 10.3389/fnins.2019.01310                                                with iPSC-derived brain cells. Mol. Psychiatry 25, 148–167. doi: 10.1038/
Melov, S. (2016). Geroscience approaches to increase healthspan and slow aging.                    s41380-019-0468-3
   F1000Res. 5, F1000FacultyRev–785. doi: 10.12688/f1000research.7583.1                         Perera, N. D., Sheean, R. K., Lau, C. L., Shin, Y. S., Beart, P. M., Horne, M. K., et al.
Merico, D., Isserlin, R., Stueker, O., Emili, A., and Bader, G. D. (2010). Enrichment              (2018). Rilmenidine promotes MTOR-independent autophagy in the mutant
   map: a network-based method for gene-set enrichment visualization and                           SOD1 mouse model of amyotrophic lateral sclerosis without slowing disease
   interpretation. PLoS One 5:e13984. doi: 10.1371/journal.pone.0013984                            progression. Autophagy 14, 534–551. doi: 10.1080/15548627.2017.1385674
Meyer, M., Kruse, M. S., Garay, L., Lima, A., Roig, P., Hunt, H., et al. (2020). Long-          Perrone, F., Cacace, R., van der Zee, J., and Van Broeckhoven, C. (2021).
   term effects of the glucocorticoid receptor modulator CORT113176 in murine                      Emerging genetic complexity and rare genetic variants in neurodegenerative
   motoneuron degeneration. Brain Res. 1727:146551. doi: 10.1016/j.brainres.                       brain diseases. Genome Med. 13:59. doi: 10.1186/s13073-021-00878-y
   2019.146551                                                                                  Pioro, E. P., Brooks, B. R., Cummings, J., Schiffer, R., Thisted, R. A., Wynn, D., et al.
Meyer, M., Lara, A., Hunt, H., Belanoff, J., de Kloet, E. R., Gonzalez Deniselle,                  (2010). Dextromethorphan plus ultra low-dose quinidine reduces pseudobulbar
   M. C., et al. (2018). The selective glucocorticoid receptor modulator cort 113176               affect. Ann. Neurol. 68, 693–702. doi: 10.1002/ana.22093
   reduces neurodegeneration and neuroinflammation in wobbler mice spinal                       Prudencio, M., Belzil, V. V., Batra, R., Ross, C. A., Gendron, T. F., Pregent, L. J.,
   cord. Neuroscience 384, 384–396. doi: 10.1016/j.neuroscience.2018.05.042                        et al. (2015). Distinct brain transcriptome profiles in C9orf72-associated and
Milanese, M., Giribaldi, F., Melone, M., Bonifacino, T., Musante, I., Carminati,                   sporadic ALS. Nat. Neurosci. 18, 1175–1182. doi: 10.1038/nn.4065
   E., et al. (2014). Knocking down metabotropic glutamate receptor 1 improves                  Pun, F. W., Leung, G. H. D., Leung, H. W., Liu, B. H. M., Long, X., Ozerov, I. V.,
   survival and disease progression in the SOD1(G93A) mouse model of                               et al. (2022). Hallmarks of aging-based dual-purpose disease and age-associated
   amyotrophic lateral sclerosis. Neurobiol. Dis. 64, 48–59. doi: 10.1016/j.nbd.                   targets predicted using PandaOmics AI-powered discovery engine. Aging 14,
   2013.11.006                                                                                     2475–2506. doi: 10.18632/aging.203960
Montibeller, L., and de Belleroche, J. (2018). Amyotrophic lateral sclerosis (ALS)              Renton, A. E., Majounie, E., Waite, A., Simon-Sanchez, J., Rollinson, S., Gibbs,
   and Alzheimer’s disease (AD) are characterised by differential activation of ER                 J. R., et al. (2011). A hexanucleotide repeat expansion in C9ORF72 is the cause
   stress pathways: focus on UPR target genes. Cell Stress Chaperones 23, 897–912.                 of chromosome 9p21-linked ALS-FTD. Neuron 72, 257–268. doi: 10.1016/j.
   doi: 10.1007/s12192-018-0897-y                                                                  neuron.2011.09.010
Morello, G., Guarnaccia, M., Spampinato, A. G., La Cognata, V., D’Agata, V., and                Reuss, B., and von Bohlen und Halbach, O. (2003). Fibroblast growth factors and
   Cavallaro, S. (2018). Copy number variations in amyotrophic lateral sclerosis:                  their receptors in the central nervous system. Cell Tissue Res. 313, 139–157.
   piecing the mosaic tiles together through a systems biology approach. Mol.                      doi: 10.1007/s00441-003-0756-7
   Neurobiol. 55, 1299–1322. doi: 10.1007/s12035-017-0393-x                                     Riva, N., Clarelli, F., Domi, T., Cerri, F., Gallia, F., Trimarco, A., et al.
Mougeot, J. L., Li, Z., Price, A. E., Wright, F. A., and Brooks, B. R. (2011).                     (2016). Unraveling gene expression profiles in peripheral motor nerve from
   Microarray analysis of peripheral blood lymphocytes from ALS patients and                       amyotrophic lateral sclerosis patients: insights into pathogenesis. Sci. Rep.
   the SAFE detection of the KEGG ALS pathway. BMC Med. Genomics 4:74.                             6:39297. doi: 10.1038/srep39297
   doi: 10.1186/1755-8794-4-74                                                                  Riviere, M., Meininger, V., Zeisser, P., and Munsat, T. (1998). An analysis of
Nagase, M., Yamamoto, Y., Miyazaki, Y., and Yoshino, H. (2016). Increased                          extended survival in patients with amyotrophic lateral sclerosis treated with
   oxidative stress in patients with amyotrophic lateral sclerosis and the effect of               riluzole. Arch. Neurol. 55, 526–528. doi: 10.1001/archneur.55.4.526
   edaravone administration. Redox Rep. 21, 104–112. doi: 10.1179/1351000215Y.                  Roman, G. C. (1996). Neuroepidemiology of amyotrophic lateral sclerosis: clues
   0000000026                                                                                      to aetiology and pathogenesis. J. Neurol. Neurosurg. Psychiatry 61, 131–137.
Nakamura, R., Misawa, K., Tohnai, G., Nakatochi, M., Furuhashi, S., Atsuta, N.,                    doi: 10.1136/jnnp.61.2.131
   et al. (2020). A multi-ethnic meta-analysis identifies novel genes, including                Romano, G., Holodkov, N., Klima, R., and Feiguin, F. (2021). TDP-43 regulates
   ACSL5, associated with amyotrophic lateral sclerosis. Commun. Biol. 3:526.                      GAD1 mRNA splicing and GABA signaling in Drosophila CNS. Sci. Rep.
   doi: 10.1038/s42003-020-01251-2                                                                 11:18761. doi: 10.1038/s41598-021-98241-z
Naujock, M., Stanslowsky, N., Bufler, S., Naumann, M., Reinhardt, P., Sterneckert,              Ruffini, N., Klingenberg, S., Schweiger, S., and Gerber, S. (2020). Common factors
   J., et al. (2016). 4-Aminopyridine induced activity rescues hypoexcitable motor                 in neurodegeneration: a meta-study revealing shared patterns on a multi-omics
   neurons from amyotrophic lateral sclerosis patient-derived induced pluripotent                  scale. Cells 9:2642. doi: 10.3390/cells9122642
   stem cells. Stem Cells 34, 1563–1575. doi: 10.1002/stem.2354                                 Rusmini, P., Cortese, K., Crippa, V., Cristofani, R., Cicardi, M. E., Ferrari, V., et al.
Neurath, A. R., Strick, N., and Sproul, P. (1992). Search for hepatitis B virus cell               (2019). Trehalose induces autophagy via lysosomal-mediated TFEB activation
   receptors reveals binding sites for interleukin 6 on the virus envelope protein.                in models of motoneuron degeneration. Autophagy 15, 631–651. doi: 10.1080/
   J. Exp. Med. 175, 461–469. doi: 10.1084/jem.175.2.461                                           15548627.2018.1535292




Frontiers in Aging Neuroscience | www.frontiersin.org                                      15                                                 June 2022 | Volume 14 | Article 914017
Pun et al.                                                                                                                                                  AI-Identified Targets for ALS



Russo, A., Scardigli, R., La Regina, F., Murray, M. E., Romano, N., Dickson, D. W.,                Watanabe, K., Tanaka, M., Yuki, S., Hirai, M., and Yamamoto, Y. (2018). How
   et al. (2017). Increased cytoplasmic TDP-43 reduces global protein synthesis by                    is edaravone effective against acute ischemic stroke and amyotrophic lateral
   interacting with RACK1 on polyribosomes. Hum. Mol. Genet. 26, 1407–1418.                           sclerosis?. J. Clin. Biochem. Nutr. 62, 20–38. doi: 10.3164/jcbn.17-62
   doi: 10.1093/hmg/ddx035                                                                         West, M. D., Labat, I., Sternberg, H., Larocca, D., Nasonkin, I., Chapman, K. B.,
Saura, C. A., Parra-Damas, A., and Enriquez-Barreto, L. (2015). Gene expression                       et al. (2018). Use of deep neural network ensembles to identify embryonic-
   parallels synaptic excitability and plasticity changes in Alzheimer’s disease.                     fetal transition markers: repression of COX7A1 in embryonic and cancer cells.
   Front. Cell Neurosci. 9:318. doi: 10.3389/fncel.2015.00318                                         Oncotarget 9, 7796–7811. doi: 10.18632/oncotarget.23748
Shannon, P., Markiel, A., Ozier, O., Baliga, N. S., Wang, J. T., Ramage, D.,                       Writing Group, and Edaravone (MCI-186) ALS 19 Study Group (2017). Safety
   et al. (2003). Cytoscape: a software environment for integrated models of                          and efficacy of edaravone in well defined patients with amyotrophic lateral
   biomolecular interaction networks. Genome Res. 13, 2498–2504. doi: 10.1101/                        sclerosis: a randomised, double-blind, placebo-controlled trial. Lancet Neurol.
   gr.1239303                                                                                         16, 505–512. doi: 10.1016/S1474-4422(17)30115-1
Sidiropoulos, K., Viteri, G., Sevilla, C., Jupe, S., Webber, M., Orlic-Milacic, M.,                Xu, Z., Poidevin, M., Li, X., Li, Y., Shu, L., Nelson, D. L., et al. (2013).
   et al. (2017). Reactome enhanced pathway visualization. Bioinformatics 33,                         Expanded GGGGCC repeat RNA associated with amyotrophic lateral sclerosis
   3461–3467. doi: 10.1093/bioinformatics/btx441                                                      and frontotemporal dementia causes neurodegeneration. Proc. Natl. Acad. Sci.
Solomon, E., Davis-Anderson, K., Hovde, B., Micheva-Viteva, S., Harris, J. F.,                        U. S. A. 110, 7778–7783. doi: 10.1073/pnas.1219643110
   Twary, S., et al. (2021). Global transcriptome profile of the developmental                     Yan, C., Liu, J., Gao, J., Sun, Y., Zhang, L., Song, H., et al. (2019). IRE1
   principles of in vitro iPSC-to-motor neuron differentiation. BMC Mol. Cell Biol.                   promotes neurodegeneration through autophagy-dependent neuron death in
   22:13. doi: 10.1186/s12860-021-00343-z                                                             the Drosophila model of Parkinson’s disease. Cell Death Dis. 10:800. doi: 10.
Souza, P. V., Pinto, W. B., Chieia, M. A., and Oliveira, A. S. (2015). Clinical and                   1038/s41419-019-2039-6
   genetic basis of familial amyotrophic lateral sclerosis. Arq. Neuropsiquiatr. 73,               Yoshino, H., and Kimura, A. (2006). Investigation of the therapeutic effects of
   1026–1037. doi: 10.1590/0004-282X20150161                                                          edaravone, a free radical scavenger, on amyotrophic lateral sclerosis (Phase II
Straub, I. R., Weraarpachai, W., and Shoubridge, E. A. (2021). Multi-                                 study). Amyotroph. Lateral Scler. 7, 241–245. doi: 10.1080/17482960600881870
   OMICS study of a CHCHD10 variant causing ALS demonstrates metabolic                             Zaepfel, B. L., and Rothstein, J. D. (2021). RNA is a double-edged sword in ALS
   rewiring and activation of endoplasmic reticulum and mitochondrial unfolded                        pathogenesis. Front. Cell Neurosci. 15:708181. doi: 10.3389/fncel.2021.708181
   protein responses. Hum. Mol. Genet. 30, 687–705. doi: 10.1093/hmg/                              Zhang, K., Donnelly, C. J., Haeusler, A. R., Grima, J. C., Machamer, J. B., Steinwald,
   ddab078                                                                                            P., et al. (2015). The C9orf72 repeat expansion disrupts nucleocytoplasmic
Sun, Y., Curle, A. J., Haider, A. M., and Balmus, G. (2020). The role of DNA                          transport. Nature 525, 56–61. doi: 10.1038/nature14973
   damage response in amyotrophic lateral sclerosis. Essays Biochem. 64, 847–861.                  Zhang, R., Hadlock, K. G., Do, H., Yu, S., Honrada, R., Champion, S., et al.
   doi: 10.1042/EBC20200002                                                                           (2011). Gene expression profiling in peripheral blood mononuclear cells from
Swindell, W. R., Kruse, C. P. S., List, E. O., Berryman, D. E., and Kopchick,                         patients with sporadic amyotrophic lateral sclerosis (sALS). J. Neuroimmunol.
   J. J. (2019). ALS blood expression profiling identifies new biomarkers, patient                    230, 114–123. doi: 10.1016/j.jneuroim.2010.08.012
   subgroups, and evidence for neutrophilia and hypoxia. J. Transl. Med. 17:170.                   Zhavoronkov, A., Mamoshina, P., Vanhaelen, Q., Scheibye-Knudsen, M., Moskalev,
   doi: 10.1186/s12967-019-1909-0                                                                     A., and Aliper, A. (2019). Artificial intelligence for aging and longevity research:
Takahashi, F., Takei, K., Tsuda, K., and Palumbo, J. (2017). Post-hoc analysis                        recent advances and perspectives. Ageing Res. Rev. 49, 49–66. doi: 10.1016/j.arr.
   of MCI186-17, the extension study to MCI186-16, the confirmatory double-                           2018.11.003
   blind, parallel-group, placebo-controlled study of edaravone in amyotrophic                     Zhu, Q., Izumchenko, E., Aliper, A. M., Makarev, E., Paz, K., Buzdin, A. A.,
   lateral sclerosis. Amyotroph. Lateral Scler. Frontotemporal Degener. 18, 32–39.                    et al. (2015). Pathway activation strength is a novel independent prognostic
   doi: 10.1080/21678421.2017.1361442                                                                 biomarker for cetuximab sensitivity in colorectal cancer patients. Hum. Genome
Tam, O. H., Rozhkov, N. V., Shaw, R., Kim, D., Hubbard, I., Fennessey, S., et al.                     Var. 2:15009. doi: 10.1038/hgv.2015.9
   (2019). Postmortem cortex samples identify distinct molecular subtypes of ALS:                  Zou, Z. Y., Zhou, Z. R., Che, C. H., Liu, C. Y., He, R. L., and Huang, H. P. (2017).
   retrotransposon activation, oxidative stress, and activated glia. Cell Rep. 29,                    Genetic epidemiology of amyotrophic lateral sclerosis: a systematic review and
   1164–1177.e5. doi: 10.1016/j.celrep.2019.09.066                                                    meta-analysis. J. Neurol. Neurosurg. Psychiatry 88, 540–549. doi: 10.1136/jnnp-
Tollervey, J. R., Curk, T., Rogelj, B., Briese, M., Cereda, M., Kayikci, M., et al. (2011).           2016-315018
   Characterizing the RNA targets and position-dependent splicing regulation by
   TDP-43. Nat. Neurosci. 14, 452–458. doi: 10.1038/nn.2778                                        Conflict of Interest: FP, BLi, XL, HL, GL, AS, IO, JW, FR, AA, and AZ were
Tong, Q., Wu, L., Gao, Q., Ou, Z., Zhu, D., and Zhang, Y. (2016). PPARbeta/delta                   employed by Insilico Medicine Hong Kong Ltd. XG was employed by 4B
   agonist provides neuroprotection by suppression of IRE1alpha-caspase-12-                        Technologies Limited.
   mediated endoplasmic reticulum stress pathway in the rotenone rat model of
   Parkinson’s disease. Mol. Neurobiol. 53, 3822–3831. doi: 10.1007/s12035-015-                    The remaining authors declare that the research was conducted in the absence of
   9309-9                                                                                          any commercial or financial relationships that could be construed as a potential
Van Den Bosch, L., Van Damme, P., Bogaert, E., and Robberecht, W. (2006).                          conflict of interest.
   The role of excitotoxicity in the pathogenesis of amyotrophic lateral sclerosis.
   Biochim. Biophys. Acta 1762, 1068–1082. doi: 10.1016/j.bbadis.2006.05.                          The handling editor AS declared a shared parent affiliation with one the authors,
   002                                                                                             MC at the time of the review.
van Rheenen, W., Shatunov, A., Dekker, A. M., McLaughlin, R. L., Diekstra, F. P.,
   Pulit, S. L., et al. (2016). Genome-wide association analyses identify new risk                 Publisher’s Note: All claims expressed in this article are solely those of the authors
   variants and the genetic architecture of amyotrophic lateral sclerosis. Nat.                    and do not necessarily represent those of their affiliated organizations, or those of
   Genet. 48, 1043–1048. doi: 10.1038/ng.3622                                                      the publisher, the editors and the reviewers. Any product that may be evaluated in
Vanhaelen, Q., Lin, Y. C., and Zhavoronkov, A. (2020). The advent of generative                    this article, or claim that may be made by its manufacturer, is not guaranteed or
   chemistry. ACS Med. Chem. Lett. 11, 1496–1505. doi: 10.1021/acsmedchemlett.                     endorsed by the publisher.
   0c00088
Vera, C. D., Zhang, A., Pang, P. D., and Wu, J. C. (2022). Treating duchenne                       Copyright © 2022 Pun, Liu, Long, Leung, Leung, Mewborne, Gao, Shneyderman,
   muscular dystrophy: the promise of stem cells, artificial intelligence, and                     Ozerov, Wang, Ren, Aliper, Bischof, Izumchenko, Guan, Zhang, Lu, Rothstein,
   multi-omics. Front. Cardiovasc. Med. 9:851491. doi: 10.3389/fcvm.2022.                          Cudkowicz and Zhavoronkov. This is an open-access article distributed under the
   851491                                                                                          terms of the Creative Commons Attribution License (CC BY). The use, distribution
Volonte, C., Morello, G., Spampinato, A. G., Amadio, S., Apolloni, S., D’Agata,                    or reproduction in other forums is permitted, provided the original author(s) and
   V., et al. (2020). Omics-based exploration and functional validation of                         the copyright owner(s) are credited and that the original publication in this journal
   neurotrophic factors and histamine as therapeutic targets in ALS. Ageing Res.                   is cited, in accordance with accepted academic practice. No use, distribution or
   Rev. 62:101121. doi: 10.1016/j.arr.2020.101121                                                  reproduction is permitted which does not comply with these terms.



Frontiers in Aging Neuroscience | www.frontiersin.org                                         16                                                June 2022 | Volume 14 | Article 914017
