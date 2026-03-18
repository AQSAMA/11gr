UC Berkeley
UC Berkeley Previously Published Works

Title
Dissecting racial bias in an algorithm used to manage the health of populations

Permalink
https://escholarship.org/uc/item/6h92v832

Journal
Science, 366(6464)

ISSN
0036-8075

Authors
Obermeyer, Ziad
Powers, Brian
Vogeli, Christine
et al.

Publication Date
2019-10-25

DOI
10.1126/science.aax2342

Peer reviewed




 eScholarship.org                              Powered by the California Digital Library
                                                               University of California
RES EARCH


                                                 ◥                                                                   that rely on past data to build a predictor of
    RESEARCH ARTICLE                                                                                                 future health care needs.
                                                                                                                        Our dataset describes one such typical algo-
ECONOMICS                                                                                                            rithm. It contains both the algorithm’s predic-
                                                                                                                     tions as well as the data needed to understand
Dissecting racial bias in an algorithm used to manage                                                                its inner workings: that is, the underlying in-
                                                                                                                     gredients used to form the algorithm (data,
the health of populations                                                                                            objective function, etc.) and links to a rich
                                                                                                                     set of outcome data. Because we have the
Ziad Obermeyer1,2*, Brian Powers3, Christine Vogeli4, Sendhil Mullainathan5*†                                        inputs, outputs, and eventual outcomes, our
                                                                                                                     data allow us a rare opportunity to quantify
Health systems rely on commercial prediction algorithms to identify and help patients with complex                   racial disparities in algorithms and isolate the
health needs. We show that a widely used algorithm, typical of this industry-wide approach and                       mechanisms by which they arise. It should be
affecting millions of patients, exhibits significant racial bias: At a given risk score, Black patients              emphasized that this algorithm is not unique.
are considerably sicker than White patients, as evidenced by signs of uncontrolled illnesses.                        Rather, it is emblematic of a generalized ap-
Remedying this disparity would increase the percentage of Black patients receiving additional                        proach to risk prediction in the health sec-
help from 17.7 to 46.5%. The bias arises because the algorithm predicts health care costs rather than                tor, widely adopted by a range of for- and
illness, but unequal access to care means that we spend less money caring for Black patients than                    non-profit medical centers and governmental
for White patients. Thus, despite health care cost appearing to be an effective proxy for health                     agencies (21).
by some measures of predictive accuracy, large racial biases arise. We suggest that the choice of                       Our analysis has implications beyond what




                                                                                                                                                                        Downloaded from http://science.sciencemag.org/ on February 12, 2020
convenient, seemingly effective proxies for ground truth can be an important source of algorithmic                   we learn about this particular algorithm. First,
bias in many contexts.                                                                                               the specific problem solved by this algorithm
                                                                                                                     has analogies in many other sectors: The pre-




T
                                                                                                                     dicted risk of some future outcome (in our
       here is growing concern that algorithms                   researcher-created algorithms (10–13). With-        case, health care needs) is widely used to tar-
       may reproduce racial and gender dis-                      out an algorithm’s training data, objective func-   get policy interventions under the assumption
       parities via the people building them or                  tion, and prediction methodology, we can only       that the treatment effect is monotonic in that
       through the data used to train them (1–3).                guess as to the actual mechanisms for the           risk, and the methods used to build the algo-
       Empirical work is increasingly lending                    important algorithmic disparities that arise.       rithm are standard. Mechanisms of bias un-
support to these concerns. For example, job                         In this study, we exploit a rich dataset that    covered in this study likely operate elsewhere.
search ads for highly paid positions are less                    provides insight into a live, scaled algorithm      Second, even beyond our particular finding,
likely to be presented to women (4), searches                    deployed nationwide today. It is one of the         we hope that this exercise illustrates the im-
for distinctively Black-sounding names are                       largest and most typical examples of a class        portance, and the large opportunity, of study-
more likely to trigger ads for arrest records                    of commercial risk-prediction tools that, by        ing algorithmic bias in health care, not just
(5), and image searches for professions such                     industry estimates, are applied to roughly          as a model system but also in its own right. By
as CEO produce fewer images of women (6).                        200 million people in the United States each        any standard—e.g., number of lives affected,
Facial recognition systems increasingly used                     year. Large health systems and payers rely on       life-and-death consequences of the decision—
in law enforcement perform worse on recog-                       this algorithm to target patients for “high-risk    health is one of the most important and wide-
nizing faces of women and Black individuals                      care management” programs. These programs           spread social sectors in which algorithms are
(7, 8), and natural language processing algo-                    seek to improve the care of patients with           already used at scale today, unbeknownst
rithms encode language in gendered ways (9).                     complex health needs by providing additional        to many.
   Empirical investigations of algorithmic bias,                 resources, including greater attention from
though, have been hindered by a key constraint:                  trained providers, to help ensure that care is      Data and analytic strategy
Algorithms deployed on large scales are typically                well coordinated. Most health systems use           Working with a large academic hospital, we
proprietary, making it difficult for indepen-                    these programs as the cornerstone of pop-           identified all primary care patients enrolled
dent researchers to dissect them. Instead, re-                   ulation health management efforts, and they         in risk-based contracts from 2013 to 2015. Our
searchers must work “from the outside,” often                    are widely considered effective at improving        primary interest was in studying differences
with great ingenuity, and resort to clever work-                 outcomes and satisfaction while reducing costs      between White and Black patients. We formed
arounds such as audit studies. Such efforts can                  (14–17). Because the programs are themselves        race categories by using hospital records, which
document disparities, but understanding how                      expensive—with costs going toward teams of          are based on patient self-reporting. Any patient
and why they arise—much less figuring out                        dedicated nurses, extra primary care appoint-       who identified as Black was considered to be
what to do about them—is difficult without                       ment slots, and other scarce resources—health       Black for the purpose of this analysis. Of the
greater access to the algorithms themselves.                     systems rely extensively on algorithms to iden-     remaining patients, those who self-identified
Our understanding of a mechanism therefore                       tify patients who will benefit the most (18, 19).   as races other than White (e.g., Hispanic) were
typically relies on theory or exercises with                        Identifying patients who will derive the         so considered (data on these patients are pre-
                                                                 greatest benefit from these programs is a           sented in table S1 and fig. S1 in the supplemen-
1
 School of Public Health, University of California, Berkeley,    challenging causal inference problem that           tary materials). We considered all remaining
Berkeley, CA, USA. 2Department of Emergency Medicine,            requires estimation of individual treatment ef-     patients to be White. This approach allowed
Brigham and Women’s Hospital, Boston, MA, USA.
3
  Department of Medicine, Brigham and Women’s Hospital,
                                                                 fects. To solve this problem, health systems        us to study one particular racial difference of
Boston, MA, USA. 4Mongan Institute Health Policy Center,         make a key assumption: Those with the great-        social and historical interest between patients
Massachusetts General Hospital, Boston, MA, USA. 5Booth          est care needs will benefit the most from the       who self-identified as Black and patients who
School of Business, University of Chicago, Chicago, IL, USA.
                                                                 program. Under this assumption, the targeting       self-identified as White without another race
*These authors contributed equally to this work.
†Corresponding author. Email: sendhil.mullainathan@              problem becomes a pure prediction policy prob-      or ethnicity; it has the disadvantage of not
chicagobooth.edu                                                 lem (20). Developers then build algorithms          allowing for the study of intersectional racial

Obermeyer et al., Science 366, 447–453 (2019)            25 October 2019                                                                                       1 of 7
RES EARCH | R E S E A R C H A R T I C L E


and ethnic identities. Our main sample thus             Health disparities conditional on risk score                                                                      a very-high-risk group (e.g., patients at the
consisted of (i) 6079 patients who self-identified      We begin by calculating an overall measure of                                                                     97th percentile of risk score, at which patients
as Black and (ii) 43,539 patients who self-             health status, the number of active chronic                                                                       are auto-identified for program enrollment),
identified as White without another race or             conditions [or “comorbidity score,” a metric                                                                      where Blacks have 26.3% more chronic ill-
ethnicity, whom we observed over 11,929 and             used extensively in medical research (24) to                                                                      nesses than Whites (4.8 versus 3.8 distinct
88,080 patient-years, respectively (1 patient-          provide a comprehensive view of a patient’s                                                                       conditions; P < 0.001).
year represents data collected for an indivi-           health (25)] by race, conditional on algorith-                                                                      What do these prediction differences mean
dual patient in a calendar year). The sample            mic risk score. Fig. 1A shows that, at the same                                                                   for patients? Algorithm scores are a key input
was 71.2% enrolled in commercial insurance              level of algorithm-predicted risk, Blacks have                                                                    to decisions about future enrollment in a care
and 28.8% in Medicare; on average, 50.9 years           significantly more illness burden than Whites.                                                                    coordination program. So as we might expect,
old; and 63% female (Table 1).                          We can quantify these differences by choosing                                                                     with less-healthy Blacks scored at similar risk
   For these patients, we obtained algorith-            one point on the x axis that corresponds to                                                                       scores to more-healthy Whites, we find evidence
mic risk scores generated for each patient-
year. In the health system we studied, risk
scores are generated for each patient during
the enrollment period for the system’s care                Table 1. Descriptive statistics on our sample, by race. BP, blood pressure; LDL, low-density
management program. Patients above the                     lipoprotein.
97th percentile are automatically identified
for enrollment in the program. Those above
the 55th percentile are referred to their pri-                                                                                                                                              White                                                                  Black




                                                                                                                                                                                                                                                                                    Downloaded from http://science.sciencemag.org/ on February 12, 2020
mary care physician, who is provided with                  n (patient-years)                                                                                                                88,080                                                                 11,929
                                                           .....................................................................................................................................................................................................................
contextual data about the patients and asked               n.....................................................................................................................................................................................................................
                                                                (patients)                                                                                                                  43,539                                                                   6079
to consider whether they would benefit from                                                                                                             Demographics
                                                            .....................................................................................................................................................................................................................
program enrollment.                                         Age                                                                                                                                51.3                                                                  48.6
                                                            .....................................................................................................................................................................................................................
   Many existing metrics of algorithmic bias                Female           (%)                                                                                                                 62                                                                    69
                                                            .....................................................................................................................................................................................................................
may apply to this scenario. Some definitions                                                                                              Care       management                  program
                                                            .....................................................................................................................................................................................................................
focus on calibration [i.e., whether the realized            Algorithm             score (percentile)                                                                                             50                                                                    52
                                                            .....................................................................................................................................................................................................................
value of some variable of interest Y matches                Race        composition                of    program            (%)                                                                81.8                                                                   18.2
                                                            .....................................................................................................................................................................................................................
the risk score R (2, 22, 23)]; others on statis-                                                                                                       Care       utilization
                                                            .....................................................................................................................................................................................................................
tical parity of some decision D influenced by               Actual         cost                                                                                                              $7540                                                                 $8442
                                                            .....................................................................................................................................................................................................................
the algorithm (10); and still others on balance             Hospitalizations                                                                                                                   0.09                                                                   0.13
                                                            .....................................................................................................................................................................................................................
of average predictions, conditional on the real-            Hospital days                                                                                                                      0.50                                                                  0.78
                                                            .....................................................................................................................................................................................................................
ized outcome (22). Given this multiplicity and              Emergency                visits                                                                                                    0.19                                                                  0.35
                                                            .....................................................................................................................................................................................................................
the growing recognition that not all condi-                 Outpatient visits                                                                                                                  4.94                                                                   4.31
                                                            .....................................................................................................................................................................................................................
tions can be simultaneously satisfied (3, 10, 22),                                                                                            Mean biomarker values
                                                            .....................................................................................................................................................................................................................
we focus on metrics most relevant to the real-              HbA1c          (%)                                                                                                                  5.9                                                                    6.4
                                                            .....................................................................................................................................................................................................................
world use of the algorithm, which are related               Systolic BP (mmHg)                                                                                                                126.6                                                                 130.3
                                                            .....................................................................................................................................................................................................................
to calibration bias [formally, comparing Blacks             Diastolic          BP (mmHg)                                                                                                       75.5                                                                   75.7
                                                            .....................................................................................................................................................................................................................
B and Whites W, E½Y jR; W  ¼ E½Y jR; B indi-              Creatinine             (mg/dl)                                                                                                     0.89                                                                  0.98
                                                            .....................................................................................................................................................................................................................
cates the absence of bias (here, E is the ex-               Hematocrit               (%)                                                                                                       40.7                                                                  37.8
                                                            .....................................................................................................................................................................................................................
pectation operator)]. The algorithm’s stated                LDL       (mg/dl)                                                                                                                 103.4                                                                 103.0
                                                            .....................................................................................................................................................................................................................
goal is to predict complex health needs for the                                                                               Active chronic illnesses                          (comorbidities)
                                                            .....................................................................................................................................................................................................................
purpose of targeting an intervention that                   Total       number of active illnesses                                                                                             1.20                                                                   1.90
                                                            .....................................................................................................................................................................................................................
manages those needs. Thus, we compare the                   Hypertension                                                                                                                       0.29                                                                  0.44
                                                            .....................................................................................................................................................................................................................
algorithmic risk score for patient i in year t              Diabetes, uncomplicated                                                                                                            0.08                                                                  0.22
                                                            .....................................................................................................................................................................................................................
(Ri,t), formed on the basis of claims data Xi,(t−1)         Arrythmia                                                                                                                          0.09                                                                  0.08
                                                            .....................................................................................................................................................................................................................
from the prior year, to data on patients’ real-             Hypothyroid                                                                                                                        0.09                                                                  0.05
                                                            .....................................................................................................................................................................................................................
ized health Hi,t, assessing how well the algo-              Obesity                                                                                                                            0.07                                                                   0.18
                                                            .....................................................................................................................................................................................................................
rithmic risk score is calibrated across race for            Pulmonary               disease                                                                                                    0.07                                                                   0.11
                                                            .....................................................................................................................................................................................................................
health outcomes Hi,t . We also ask how well the             Cancer                                                                                                                             0.07                                                                  0.06
                                                            .....................................................................................................................................................................................................................
algorithm is calibrated for costs Ci,t .                    Depression                                                                                                                         0.06                                                                  0.08
                                                            .....................................................................................................................................................................................................................
   To measure H, we link predictions to a wide              Anemia                                                                                                                             0.05                                                                   0.10
                                                            .....................................................................................................................................................................................................................
range of outcomes in electronic health record               Arthritis                                                                                                                          0.04                                                                  0.04
                                                            .....................................................................................................................................................................................................................
data, including all diagnoses (in the form of               Renal        failure                                                                                                               0.03                                                                  0.07
                                                            .....................................................................................................................................................................................................................
International Classification of Diseases codes)             Electrolyte disorder                                                                                                               0.03                                                                  0.05
                                                            .....................................................................................................................................................................................................................
as well as key quantitative laboratory studies              Heart        failure                                                                                                               0.03                                                                  0.05
                                                            .....................................................................................................................................................................................................................
and vital signs capturing the severity of chro-             Psychosis                                                                                                                          0.03                                                                  0.05
                                                            .....................................................................................................................................................................................................................
nic illnesses. To measure C, we link predictions            Valvular disease                                                                                                                   0.03                                                                  0.02
                                                            .....................................................................................................................................................................................................................
to insurance claims data on utilization, includ-            Stroke                                                                                                                             0.02                                                                  0.03
                                                            .....................................................................................................................................................................................................................
ing outpatient and emergency visits, hospital-              Peripheral vascular disease                                                                                                        0.02                                                                  0.02
                                                            .....................................................................................................................................................................................................................
izations, and health care costs. These data, and            Diabetes,            complicated                                                                                                   0.02                                                                  0.07
                                                            .....................................................................................................................................................................................................................
the rationale for the specific measures of H                Heart        attack                                                                                                                0.01                                                                  0.02
                                                            .....................................................................................................................................................................................................................
used in this study, are described in more detail            Liver disease                                                                                                                      0.01                                                                  0.02
                                                            .....................................................................................................................................................................................................................
in the supplementary materials.

Obermeyer et al., Science 366, 447–453 (2019)   25 October 2019                                                                                                                                                                                                           2 of 7
RES EARCH | R E S E A R C H A R T I C L E



A                                                                                                                 B

                                       Race
                                              Black                                                                                       Original                              Defaulted into program
                                              White                                                                                       Simulated
                                                         Referred for screen        Defaulted into program
                                                                                                                                   Referred for screen




 Number of active chronic conditions
                                                                                                                  Fraction Black




                                                                                                                                                                                                                  Downloaded from http://science.sciencemag.org/ on February 12, 2020
                                                      Percentile of Algorithm Risk Score                                                          Percentile of Algorithm Risk Score

Fig. 1. Number of chronic illnesses versus algorithm-predicted risk,                                                  replaced with less healthy Blacks below the threshold, until the marginal patient
by race. (A) Mean number of chronic conditions by race, plotted against                                               is equally healthy). The × symbols show risk percentiles by race; circles
algorithm risk score. (B) Fraction of Black patients at or above a given risk                                         show risk deciles with 95% confidence intervals clustered by patient. The
score for the original algorithm (“original”) and for a simulated scenario                                            dashed vertical lines show the auto-identification threshold (the black
that removes algorithmic bias (“simulated”: at each threshold of risk, defined                                        line, which denotes the 97th percentile) and the screening threshold (the gray
at a given percentile on the x axis, healthier Whites above the threshold are                                         line, which denotes the 55th percentile).




of substantial disparities in program screening.                                       diabetes who are at risk of catastrophic com-                     as well as its objective function, providing us
We quantify this by simulating a counterfactual                                        plications if they do not lower their blood sugar                 a unique window into the mechanisms by
world with no gap in health conditional on                                             (18, 26). (The materials and methods section                      which bias arises. In our setting, the algorithm
risk. Specifically, at some risk threshold a, we                                       describes several experiments to rule out a large                 takes in a large set of raw insurance claims
identify the supramarginal White patient (i)                                           effect of the program on these health measures                    data Xi,t−1 (features) over the year t − 1: demo-
with Ri > a and compare this patient’s health                                          in year t; had there been such an effect, we                      graphics (e.g., age, sex), insurance type, diag-
to that of the inframarginal Black patient ( j )                                       could not easily use the measures to assess the                   nosis and procedure codes, medications, and
with Rj < a. If Hi > Hj , as measured by number                                        accuracy of the algorithm’s predictions on health,                detailed costs. Notably, the algorithm specifi-
of chronic medical conditions, we replace the                                          because the program is allocated as a function                    cally excludes race.
(healthier, but supramarginal) White patient                                           of algorithm score.) Across all of these impor-                      The algorithm uses these data to predict Yi,t
with the (sicker, but inframarginal) Black patient.                                    tant markers of health needs—severity of diabe-                   (i.e., the label). In this instance, the algorithm
We repeat this procedure until Hi = Hj, to                                             tes, high blood pressure, renal failure, cholesterol,             takes total medical expenditures (for simplic-
simulate an algorithm with no predictive gap                                           and anemia—we find that Blacks are substan-                       ity, we denote “costs” Ct) in year t as the label.
between Blacks and Whites. Fig. 1B shows the                                           tially less healthy than Whites at any level of                   Thus, the algorithm’s prediction on health
results: At all risk thresholds a above the 50th                                       algorithm predictions, as shown in Fig. 2. Blacks                 needs is, in fact, a prediction on health costs.
percentile, this procedure would increase the                                          have more-severe hypertension, diabetes, renal                       As a first check on this potential mechanism
fraction of Black patients. For example, at a =                                        failure, and anemia, and higher cholesterol.                      of bias, we calculate the distribution of real-
97th percentile, among those auto-identified                                           The magnitudes of these differences are large:                    ized costs C versus predicted costs R. By this
for the program, the fraction of Black patients                                        For example, differences in severity of hyper-                    metric, one could call the algorithm unbiased.
would rise from 17.7 to 46.5%.                                                         tension (systolic pressure: 5.7 mmHg) and                         Fig. 3A shows that, at every level of algorithm-
   We then turn to a more multidimensional pic-                                        diabetes [glycated hemoglobin (HbA1c): 0.6%]                      predicted risk, Blacks and Whites have (rough-
ture of the complexity and severity of patients’                                       imply differences in all-cause mortality of 7.6%                  ly) the same costs the following year. In other
health status, as measured by biomarkers that                                          (27) and 30% (28), respectively, calculated using                 words, the algorithm’s predictions are well cal-
index the severity of the most common chro-                                            data from clinical trials and longitudinal studies.               ibrated across races. For example, at the med-
nic illnesses in our sample (as shown in Table 1).                                                                                                       ian risk score, Black patients had costs of $5147
This allows us to identify patients who might                                          Mechanism of bias                                                 versus $4995 for Whites (U.S. dollars); in the
derive a great deal of benefit from care man-                                          An unusual aspect of our dataset is that we                       top 5% of algorithm-predicted risk, costs were
agement programs—e.g., patients with severe                                            observe the algorithm’s inputs and outputs                        $35,541 for Blacks versus $34,059 for Whites.

Obermeyer et al., Science 366, 447–453 (2019)                                  25 October 2019                                                                                                           3 of 7
RES EARCH | R E S E A R C H A R T I C L E


Because these programs are used to target               literature in psychology has documented phys-                                                                                                              patients, conditional on need—a finding that has
patients with high costs, these results are large-      icians’ differential perceptions of Black patients,                                                                                                        been appreciated for at least two decades (37).
ly inconsistent with algorithmic bias, as mea-          in terms of intelligence, affiliation (35), or pain
sured by calibration: Conditional on risk score,        tolerance (36). Thus, whether it is communi-                                                                                                               Problem formulation
predictions do not favor Whites or Blacks any-          cation, trust, or bias, something about the inter-                                                                                                         Our findings highlight the importance of the
where in the risk distribution.                         actions of Black patients with the health care                                                                                                             choice of the label on which the algorithm is
   To summarize, we find substantial disparities        system itself leads to reduced use of health care.                                                                                                         trained. On the one hand, the algorithm man-
in health conditional on risk but little disparity      The collective effect of these many channels is                                                                                                            ufacturer’s choice to predict future costs is rea-
in costs. On the one hand, this is surprising:          to lower health spending substantially for Black                                                                                                           sonable: The program’s goal, at least in part, is
Health care costs and health needs are highly
correlated, as sicker patients need and receive
                                                                                                                                                                  Race           Black                                         White
more care, on average. On the other hand, there
are many opportunities for a wedge to creep in                                                              A Hypertension: Fraction clinic visits with SBP >139 mmHg                                                    B Diabetes severity: HbA1c
between needing health care and receiving                                                                                       Referred for screen   Defaulted into program                                       7.5
                                                                                                                                                                                                                                           Referred for screen Defaulted into program
health care—and crucially, we find that wedge




                                                          Fraction with uncontrolled blood pressure
to be correlated with race, as shown in Fig. 3B.
At a given level of health (again measured by                                                         0.3                                                                                                          7.0


number of chronic illnesses), Blacks generate



                                                                                                                                                                                          Mean HbA1c (%)
lower costs than Whites—on average, $1801 less
per year, holding constant the number of chron-                                                                                                                                                                    6.5




                                                                                                                                                                                                                                                                                               Downloaded from http://science.sciencemag.org/ on February 12, 2020
                                                                                                      0.2
ic illnesses (or $1144 less, if we instead hold
constant the specific individual illnesses that
contribute to the sum). Table S2 also shows                                                                                                                                                                        6.0



that Black patients generate very different                                                           0.1


kinds of costs: for example, fewer inpatient
                                                                                                                                                                                                                   5.5
surgical and outpatient specialist costs, and
more costs related to emergency visits and                                                            0.0

dialysis. These results suggest that the driv-                                                               0        10    20      30    40    50     60    70     80   90    100                                        0    10     20       30    40   50    60    70   80    90      100

                                                                                                                           Percentile of Algorithm Risk Score                                                                       Percentile of Algorithm Risk Score
ing force behind the bias we detect is that
Black patients generate lesser medical ex-                                                                  C Bad cholesterol: LDL                                                                                        D Renal failure: creatinine (log)
penses, conditional on health, even when we                                                                                     Referred for screen Defaulted into program                                          0.2
                                                                                                                                                                                                                                           Referred for screen Defaulted into program
account for specific comorbidities. As a re-
sult, accurate prediction of costs necessarily
means being racially biased on health.




                                                                                                                                                                                     Mean creatinine (log mg/dL)
                                                                                                      110



   How might these disparities in cost arise?



                                                         Mean LDL (mg/dL)
                                                                                                                                                                                                                    0.1

The literature broadly suggests two main po-
tential channels. First, poor patients face sub-
stantial barriers to accessing health care, even                                                      100


when enrolled in insurance plans. Although
                                                                                                                                                                                                                    0.0
the population we study is entirely insured,
there are many other mechanisms by which
poverty can lead to disparities in use of health
                                                                                                       90
care: geography and differential access to trans-
portation, competing demands from jobs or                                                                                                                                                                          −0.1



child care, or knowledge of reasons to seek care                                                                 10        20     30     40    50     60    70     80    90    100                                         0   10     20       30    40   50    60    70   80    90      100
                                                                                                                           Percentile of Algorithm Risk Score                                                                       Percentile of Algorithm Risk Score
(29–31). To the extent that race and socioeco-
nomic status are correlated, these factors will
differentially affect Black patients. Second, race                                                                                                                                                                        E Anemia severity: hematocrit
                                                                                                                                                                                                                                            Referred for screen Defaulted into program
could affect costs directly via several channels:       Fig. 2. Biomarkers of health versus                                                                                                                        45.0



direct (“taste-based”) discrimination, changes          algorithm-predicted risk, by race. (A to
to the doctor–patient relationship, or others. A        E) Racial differences in a range of biological
                                                                                                                                                                                                                   42.5

recent trial randomly assigned Black patients           measures of disease severity, conditional




                                                                                                                                                                                       Mean Hematocrit (%)
to a Black or White primary care provider and           on algorithm risk score, for the most common
found significantly higher uptake of recom-             diseases in the population studied. The ×                                                                                                                  40.0


mended preventive care when the provider was            symbols show risk percentiles by race, except
Black (32). This is perhaps the most rigorous           in (C) where they show risk ventiles; circles
                                                                                                                                                                                                                   37.5
demonstration of this effect, and it fits with a        show risk quintiles with 95% confidence
larger literature on potential mechanisms by            intervals clustered by patient. The y axis in
which race can affect health care directly. For         (D) has been trimmed for readability, so the                                                                                                               35.0

example, it has long been documented that               highest percentiles of values for Black patients
Black patients have reduced trust in the health         are not shown. The dashed vertical lines
care system (33), a fact that some studies trace        show the auto-identification threshold (black                                                                                                              32.5

                                                                                                                                                                                                                           0    10     20       30   40   50    60    70    80   90      100
to the revelations of the Tuskegee study and            line: 97th percentile) and the screening
                                                                                                                                                                                                                                    Percentile of Algorithm Risk Score
other adverse experiences (34). A substantial           threshold (gray line: 55th percentile).


Obermeyer et al., Science 366, 447–453 (2019)   25 October 2019                                                                                                                                                                                                                       4 of 7
RES EARCH | R E S E A R C H A R T I C L E


to reduce costs, and it stands to reason that                                              talizations, could be a useful label to predict.                                               Experiments on label choice
patients with the greatest future costs could                                              Alternatively, rather than predicting costs                                                    Through a series of experiments with our data-
have the greatest benefit from the program.                                                at all, we could simply predict a measure of                                                   set, we can gain some insight into how label
As noted in the supplementary materials,                                                   health; e.g., the number of active chronic health                                              choice affects both predictive performance and
the manufacturer is not alone. Although the                                                conditions. Because the program ultimately                                                     racial bias. We develop three new predictive
details of individual algorithms vary, the cost                                            operates to improve the management of these                                                    algorithms, all trained in the same way, to
label reflects the industry-wide approach. For                                             conditions, patients with the most encoun-                                                     predict the following outcomes: total cost in
example, the Society of Actuaries’s compre-                                                ters related to them could also be a promis-                                                   year t (this tailors cost predictions to our own
hensive evaluation of the 10 most widely                                                   ing group on which to deploy preventative                                                      dataset rather than the national training set),
used algorithms, including the particular al-                                              interventions.                                                                                 avoidable cost in year t (due to emergency
gorithm we study, used cost prediction as its                                                 The dilemma of which label to choose re-                                                    visits and hospitalizations), and health in year
accuracy metric (21). As noted in the report,                                              lates to a growing literature on “problem formu-                                               t (measured by the number of chronic condi-
the enthusiasm for cost prediction is not                                                  lation” in data science: the task of turning an                                                tions that flare up in that year). We train all
restricted to industry: Similar algorithms are                                             often amorphous concept we wish to predict                                                     models in a random ⅔ training set and show
developed and used by non-profit hospitals,                                                into a concrete variable that can be predicted                                                 all results only from the ⅓ holdout set. Fur-
academic groups, and governmental agen-                                                    in a given dataset (38). Problems in health                                                    thermore, as with the original algorithm, we
cies, and are often described in academic                                                  seem particularly challenging: Health is, by                                                   exclude race from the feature set (more details
literature on targeting population health                                                  nature, holistic and multidimensional, and                                                     are in the materials and methods).
interventions (18, 19).                                                                    there is no single, precise way to measure it.                                                    Table 2 shows the results of these experi-
   On the other hand, future cost is by no                                                 Health care costs, though well measured and                                                    ments. The first finding is that all algorithms




                                                                                                                                                                                                                                             Downloaded from http://science.sciencemag.org/ on February 12, 2020
means the only reasonable choice. For exam-                                                readily available in insurance claims data,                                                    perform reasonably well for predicting not
ple, the evidence on care management prog-                                                 are also the result of a complex aggregation                                                   only the outcome on which they were trained
rams shows that they do not operate to reduce                                              process with a number of distortions due to                                                    but also the other outcomes: The concentra-
costs globally. Rather, these programs primar-                                             structural inequality, incentives, and ineffi-                                                 tion of realized outcomes in those at or above
ily work to prevent acute health decompensa-                                               ciency. So although the choice of label is                                                     the 97th percentile is notably similar for all
tions that lead to catastrophic health care                                                perhaps the single most important decision                                                     algorithms across all outcomes. The largest
utilization (indeed, they actually work to in-                                             made in the development of a prediction al-                                                    difference in performance across algorithms
crease other categories of costs, such as pri-                                             gorithm, in our setting and in many others,                                                    is seen for cost prediction: Of all costs in the
mary care and home health assistance; see                                                  there is often a confusingly large array of                                                    holdout set, the fraction generated by those
table S2). Thus avoidable future costs, i.e.,                                              different options, each with its own profile                                                   at or above the 97th percentile is 16.5% for the
those related to emergency visits and hospi-                                               of costs and benefits.                                                                         cost predictor versus 12.1% for the predictor



A                                                                                                                         B
                                 60,000   Race                                                                                                             60,000   Race
                                                      Black
                                                       Black    Referred for screen        Defaulted into program                                                               Black
                                                                                                                                                                                  Black
                                                      White
                                                       White                                                                                                                    White
                                                                                                                                                                                  White




Mean Total Medical Expenditure                                                                                            Mean Total Medical Expenditure
                                 20,000                                                                                                                    20,000




                                  8,000                                                                                                                     8,000




                                  3,000                                                                                                                     3,000




                                  1,000                                                                                                                     1,000

                                          0      10   20       30     40     50       60   70       80    90        100                                             0      10    20       30    40     50    60      70   80   90    100

                                                                Percentile of Algorithm Risk Score                                                                                               Chronic Illnesses

Fig. 3. Costs versus algorithm-predicted risk, and costs versus health, by race. (A) Total medical expenditures by race, conditional on algorithm risk score.
The dashed vertical lines show the auto-identification threshold (black line: 97th percentile) and the screening threshold (gray line: 55th percentile). (B) Total medical
expenditures by race, conditional on number of chronic conditions. The × symbols show risk percentiles; circles show risk deciles with 95% confidence intervals
clustered by patient. The y axis uses a log scale.


Obermeyer et al., Science 366, 447–453 (2019)                                     25 October 2019                                                                                                                                   5 of 7
RES EARCH | R E S E A R C H A R T I C L E


of chronic conditions. We then test for label                                                                     patients. Specifically, for patients at or above                                                                       dicted risk bins and randomly sample patients
choice bias, defined analogously to calibra-                                                                      a certain level of predicted risk (the 55th per-                                                                       in each bin for enrollment. This simulation,
tion bias above: For two algorithms trained to                                                                    centile), doctors are presented with contex-                                                                           which mimics “race-blind” enrollment condi-
predict Y and Y ', and using a threshold t                                                                        tual information from patients’ electronic health                                                                      tional on algorithm score, would yield an en-
indexing a (similarly sized) high-risk group,                                                                     records and insurance claims and are promp-                                                                            rolled population that is 18.3% Black (versus
we would test p½BjR > t ¼ p½BjR′ > t (here,                                                                     ted to consider enrolling them in the prog-                                                                            19.2% observed; P = 0.8348). Second, rather
p denotes probability and B represents Black                                                                      ram. Thus, realized enrollment decisions largely                                                                       than randomly sampling, we sample those with
patients).                                                                                                        reflect how doctors respond to algorithmic                                                                             the highest predicted number of active chronic
   We find that the racial composition of this                                                                    predictions, along with other administrative                                                                           conditions within a risk bin (using our ex-
highest-risk group varies far more across algo-                                                                   factors related to eligibility (for instance, pri-                                                                     perimental algorithm described above); this
rithms: The fraction of Black patients at or                                                                      mary care practice site, residence outside of                                                                          would yield a population that is 26.9% Black.
above these risk levels ranges from 14.1% for                                                                     a nursing home, and continual enrollment in                                                                            Finally, we compare this to simply assigning
the cost predictor to 26.7% for the predictor                                                                     an insurance plan).                                                                                                    those with the highest predicted costs, or the
of chronic conditions. Thus, although there                                                                          Table 3 shows statistics on those enrolled in                                                                       highest number of active chronic conditions,
could be many reasonable choices of label—                                                                        the program, accounting for 1.3% of observa-                                                                           to the program (also using our own algorithms
all predictions are highly correlated, and any                                                                    tions in our sample: The enrolled individuals                                                                          detailed above), which would yield 17.2 and
could be justified as a measure of patients’                                                                      are 19.2% Black (versus 11.9% Black in our en-                                                                         29.2% Black patients, respectively. Thus, al-
likely benefit from the program—they have                                                                         tire sample) and account for 2.9% of all costs                                                                         though doctors do redress a small part of the
markedly different implications in terms of                                                                       and 3.3% of all active chronic conditions in the                                                                       algorithm’s bias, they do so far less than an
bias, with nearly twofold variation in composi-                                                                   population as a whole. We then perform four                                                                            algorithm trained on a different label.




                                                                                                                                                                                                                                                                                                                                                  Downloaded from http://science.sciencemag.org/ on February 12, 2020
tion of Black patients in the highest-risk groups.                                                                counterfactual simulations to put these num-
                                                                                                                  bers in context; naturally, these simulations                                                                          Discussion
Relation to human judgment                                                                                        use only observable factors, not the many un-                                                                          Bias attributable to label choice—the difference
As noted above, the algorithm is not used for                                                                     observed administrative and human factors                                                                              between some unobserved optimal prediction
program enrollment decisions in isolation.                                                                        that also affect enrollment. First, we calculate                                                                       and the prediction of an algorithm trained on an
Rather, it is used as a screening tool, in part                                                                   the realized program enrollment rate within                                                                            observed label—is a useful framework through
to alert primary care doctors to high-risk                                                                        each percentile of the original algorithm’s pre-                                                                       which to understand bias in algorithms, both




   Table 2. Performance of predictors trained on alternative labels. For each new algorithm, we show the label on which it was trained (rows) and the
   concentration of a given outcome of interest (columns) at or above the 97th percentile of predicted risk. We also show the fraction of Black patients
   in each group.


   Algorithm training                                                                                         Concentration in highest-risk patients (SE)                                                                                                                 Fraction of Black patients in
     label                                                                   Total costs                                        Avoidable costs                                           Active chronic conditions                                                       group with highest risk (SE)

   Total       costs                                                  0.165                    (0.003)                       0.187                      (0.003)                             0.105                                 (0.002)                                     0.141                                    (0.003)
   ............................................................................................................................................................................................................................................................................................................................................
   Avoidable             costs                                        0.142                    (0.003)                       0.215                      (0.003)                             0.130                                 (0.003)                                     0.210                                    (0.003)
   ............................................................................................................................................................................................................................................................................................................................................
   Active        chronic conditions                                   0.121                    (0.003)                       0.182                      (0.003)                              0.148                                (0.003)                                     0.267                                    (0.003)
   ............................................................................................................................................................................................................................................................................................................................................
   Best-to-worst difference                                          0.044                                                   0.033                                                          0.043                                                                             0.126
   ............................................................................................................................................................................................................................................................................................................................................




   Table 3. Doctors’ decisions versus algorithmic predictions. For those                                                                                                     enrollment rate within each percentile bin of predicted risk from the original
   enrolled in the high-risk care management program (1.3% of our sample),                                                                                                   algorithm and either (i) randomly sample patients or (ii) sample those
   we first show the fraction of the population that is Black, as well as                                                                                                    with the highest predicted number of active chronic conditions within a bin
   the fraction of all costs and chronic conditions accounted for by these                                                                                                   and assign them to the program. The resultant values are then compared
   observations. We also show these quantities for four alternative program                                                                                                  with values obtained by simply assigning the aforementioned 1.3% of
   enrollment rules, which we simulate in our dataset (using the holdout                                                                                                     our sample with (iii) the highest predicted cost or (iv) the highest number
   set when we use our experimental predictors). We first calculate the program                                                                                              of active chronic conditions to the program.


   Population                                                                                        Fraction Black (SE)                                         Fraction of all costs (SE)                                              Fraction of all active chronic conditions (SE)
   Observed program enrollment (1.3%)                                                         0.192                       (0.003)                             0.029                              (0.001)                                          0.033                                                    (0.001)
   ...........................................................................................................................................................................................................................................................................................................................................
                                                                                                                                 Simulated alternative enrollment rules
   ...........................................................................................................................................................................................................................................................................................................................................
   Random, in predicted-cost bin                                                              0.183                       (0.003)                             0.044                             (0.002)                                           0.034                                                    (0.001)
   ...........................................................................................................................................................................................................................................................................................................................................
   Predicted             health, in predicted-cost bin                                        0.269                       (0.003)                             0.044                             (0.002)                                           0.064                                                   (0.002)
   ...........................................................................................................................................................................................................................................................................................................................................
   Highest          predicted cost                                                            0.172                       (0.003)                             0.100                             (0.002)                                           0.047                                                   (0.002)
   ...........................................................................................................................................................................................................................................................................................................................................
   Worst predicted health                                                                     0.292                       (0.004)                             0.067                             (0.002)                                           0.076                                                   (0.002)
   ...........................................................................................................................................................................................................................................................................................................................................




Obermeyer et al., Science 366, 447–453 (2019)                                                   25 October 2019                                                                                                                                                                                                                         6 of 7
RES EARCH | R E S E A R C H A R T I C L E


in the health sector and further afield. This is        tors with race or other similar solutions) is                              23. A. Chouldechova, Big Data 5, 153–163 (2017).
because labels are often measured with errors           not required. Rather, we must change the data                              24. V. de Groot, H. Beckerman, G. J. Lankhorst, L. M. Bouter,
                                                                                                                                       J. Clin. Epidemiol. 56, 221–229 (2003).
that reflect structural inequalities (39). Within       we feed the algorithm—specifically, the labels                             25. J. J. Gagne, R. J. Glynn, J. Avorn, R. Levin, S. Schneeweiss,
the health sector, using mortality or readmis-          we give it. Producing new labels requires deep                                 J. Clin. Epidemiol. 64, 749–759 (2011).
sion rates to measure hospital performance              understanding of the domain, the ability to                                26. A. K. Parekh, M. B. Barton, JAMA 303, 1303–1304
penalizes those serving poor or non-White pop-          identify and extract relevant data elements,                                   (2010).
                                                                                                                                   27. D. Ettehad et al., Lancet 387, 957–967 (2016).
ulations (40, 41). Outside of the health arena,         and the capacity to iterate and experiment.                                28. K.-T. Khaw et al., BMJ 322, 15 (2001).
credit-scoring algorithms predict outcomes re-          But there is precedent for all of these func-                              29. K. Fiscella, P. Franks, M. R. Gold, C. M. Clancy, JAMA 283,
lated to income, thus incorporating disparities         tions in the literature and, more concretely,                                  2579–2584 (2000).
in employment and salary (2). Policing algo-            in the private companies that invest heavily                               30. N. E. Adler, K. Newman, Health Aff. 21, 60–76 (2002).
                                                                                                                                   31. N. E. Adler, W. T. Boyce, M. A. Chesney, S. Folkman, S. L. Syme,
rithms predict measured crime, which also re-           in developing new and improved labels to                                       JAMA 269, 3140–3145 (1993).
flects increased scrutiny of some groups (42).          predict factors such as consumer behavior                                  32. M. Alsan, O. Garrick, G. C. Graziani, “Does diversity matter
Hiring algorithms predict employment deci-              (45). In addition, although health—as well                                     for health? Experimental evidence from Oakland” (National
                                                                                                                                       Bureau of Economic Research, 2018).
sions or supervisory ratings, which are affec-          as criminal justice, employment, and other
                                                                                                                                   33. K. Armstrong, K. L. Ravenell, S. McMurphy, M. Putt,
ted by race and gender biases (43). Even retail         socially important areas—presents substan-                                     Am. J. Public Health 97, 1283–1289 (2007).
algorithms, which set pricing for goods at the          tial challenges to measurement, the impor-                                 34. M. Alsan, M. Wanamaker, Q. J. Econ. 133, 407–455
national level, penalize poorer households,             tance of these sectors emphasizes the value                                    (2018).
                                                                                                                                   35. M. van Ryn, J. Burke, Soc. Sci. Med. 50, 813–828
which are subjected to increased prices as a            of investing in such research. Because labels                                  (2000).
result (44).                                            are the key determinant of both predictive                                 36. K. M. Hoffman, S. Trawalter, J. R. Axt, M. N. Oliver, Proc. Natl.
   This mechanism of bias is particularly perni-        quality and predictive bias, careful choice                                    Acad. Sci. U.S.A. 113, 4296–4301 (2016).




                                                                                                                                                                                                           Downloaded from http://science.sciencemag.org/ on February 12, 2020
                                                                                                                                   37. J. J. Escarce, F. W. Puffer, in Racial and Ethnic Differences
cious because it can arise from reasonable              can allow us to enjoy the benefits of algo-                                    in the Health of Older Americans (National Academies
choices: Using traditional metrics of overall           rithmic predictions while minimizing their                                     Press, 1997), chap. 6; www.ncbi.nlm.nih.gov/books/
prediction quality, cost seemed to be an effec-         risks.                                                                         NBK109841/.
                                                                                                                                   38. S. Passi, S. Barocas, arXiv:1901.02547 [cs.CY]
tive proxy for health yet still produced large                                                                                         (8 January 2019).
                                                        RE FERENCES AND NOTES
biases. After completing the analyses described                                                                                    39. S. Mullainathan, Z. Obermeyer, Am. Econ. Rev. 107, 476–480
                                                        1. J. Angwin, J. Larson, S. Mattu, L. Kirchner, “Machine Bias,”                (2017).
above, we contacted the algorithm manufac-
                                                            ProPublica (23 May 2016); www.propublica.org/article/                  40. K. E. Joynt Maddox et al., Health Serv. Res. 54, 327–336
turer for an initial discussion of our results. In          machine-bias-risk-assessments-in-criminal-sentencing.                      (2019).
response, the manufacturer independently rep-           2. S. Barocas, A. D. Selbst, Calif. Law Rev. 104, 671 (2016).              41. K. E. Joynt Maddox, M. Reidhead, A. C. Qi, D. R. Nerenz,
licated our analyses on its national dataset of         3. A. Chouldechova, A. Roth, arXiv:1810.08810 [cs.LG]                          JAMA Intern. Med. 179, 769–776 (2019).
                                                            (20 October 2018).                                                     42. K. Lum, W. Isaac, Significance 13, 14–19 (2016).
3,695,943 commercially insured patients. This           4. A. Datta, M. C. Tschantz, A. Datta, Proc. Privacy Enhancing             43. I. Ajunwa, “The Paradox of Automation as Anti-Bias
effort confirmed our results—by one measure                 Technol. 2015, 92–112 (2015).                                              Intervention,” available at SSRN (2016); https://ssrn.com/
of predictive bias calculated in their dataset,         5. L. Sweeney, Queue 11, 1–19 (2013).                                          abstract=2746078.
Black patients had 48,772 more active chronic           6. M. Kay, C. Matuszek, S. A. Munson, in Proceedings of the 33rd           44. S. DellaVigna, M. Gentzkow, “Uniform pricing in US retail
                                                            Annual ACM Conference on Human Factors in Computing                        chains” (National Bureau of Economic Research, 2017).
conditions than White patients, conditional on              Systems (ACM, 2015), pp. 3819–3828.                                    45. C. A. Gomez-Uribe, N. Hunt, ACM Trans. Manag. Inf. Syst. 6, 13
risk score—illustrating how biases can indeed           7. B. F. Klare, M. J. Burge, J. C. Klontz, R. W. Vorder Bruegge,               (2016).
arise inadvertently.                                        A. K. Jain, IEEE Trans. Inf. Forensics Security 7, 1789–1801
                                                            (2012).                                                                AC KNOWLED GME NTS
   To resolve the issue, we began to experiment
                                                        8. J. Buolamwini, T. Gebru, in Proceedings of the Conference               We thank S. Lakhtakia, Z. Li, K. Lin, and R. Mahadeshwar for
with solutions together. As a first step, we sug-           on Fairness, Accountability and Transparency (PMLR, 2018),             research assistance and D. Buefort and E. Maher for data science
gested using the existing model infrastructure—             pp. 77–91.                                                             expertise. Funding: This work was supported by a grant from
sample, predictors (excluding race, as before),         9. A. Caliskan, J. J. Bryson, A. Narayanan, Science 356, 183–186           the National Institute for Health Care Management Foundation.
                                                            (2017).                                                                Author contributions: Z.O. and S.M. designed the study, obtained
training process, and so forth—but changing             10. S. Corbett-Davies, S. Goel, arXiv:1808.00023 [cs.CY]                   funding, and conducted the analyses. All authors contributed to
the label: Rather than future cost, we created              (31 July 2018).                                                        reviewing findings and writing the manuscript. Competing
an index variable that combined health pre-             11. M. De-Arteaga et al., arXiv:1901.09451 [cs.IR] (27 January 2019).      interests: The analysis was completely independent: None of the
                                                        12. M. Feldman, S. A. Friedler, J. Moeller, C. Scheidegger,                authors had any contact with the algorithm’s manufacturer
diction with cost prediction. This approach                                                                                        until after it was complete. No authors received compensation,
                                                            S. Venkatasubramanian, in Proceedings of the 21st ACM
reduced the number of excess active chronic                 SIGKDD International Conference on Knowledge Discovery and             in any form, from the manufacturer or have any commercial
conditions in Blacks, conditional on risk score,            Data Mining (ACM, 2015), pp. 259–268.                                  interests in the manufacturer or competing entities or products.
                                                        13. J. Kleinberg, H. Lakkaraju, J. Leskovec, J. Ludwig, S. Mullainathan,   There were no confidentiality agreements that limited reporting
to 7758, an 84% reduction in bias. Building on                                                                                     of the work or its results, no material transfer agreements,
                                                            Q. J. Econ. 133, 237–293 (2018).
these results, we are establishing an ongoing           14. C. S. Hong, A. L. Siegel, T. G. Ferris, Issue Brief (Commonwealth      no oversight in the preparation of this article (besides ethical
(unpaid) collaboration to convert the results of            Fund) 19, 1–19 (2014).                                                 oversight from the approving IRB, which was based at a
                                                        15. N. McCall, J. Cromwell, C. Urato, “Evaluation of Medicare Care         non-profit academic health system), and no formal relationship
Table 3 into a better, scaled predictor of multi-
                                                            Management for High Cost Beneficiaries (CMHCB)                         of any kind between any of the authors and the manufacturer.
dimensional health measures, with the goal of                                                                                      Data and materials availability: Because the data used
                                                            Demonstration: Massachusetts General Hospital and
rolling these improvements out in a future                  Massachusetts General Physicians Organization (MGH)”                   in this analysis are protected health information, they cannot
round of algorithm development. Of course,                  (RTI International, 2010).                                             be made publicly available. We provide instead a synthetic
                                                                                                                                   dataset (using the R package synthpop) and all code necessary
our experience may not be typical of all algo-          16. J. Hsu et al., Health Aff. 36, 876–884 (2017).
                                                                                                                                   to reproduce our analyses at https://gitlab.com/labsysmed/
                                                        17. L. Nelson, “Lessons from Medicare’s demonstration projects
rithm developers in this sector. But because                on disease management and care coordination” (Working
                                                                                                                                   dissecting-bias.
the manufacturer of the algorithm we study is               Paper 2012-01, Congressional Budget Office, 2012).
widely viewed as an industry leader in data             18. C. Vogeli et al., J. Gen. Intern. Med. 22 (suppl. 3), 391–395
                                                                                                                                   SUPPLEMENTARY MATERIALS
and analytics, we are hopeful that this en-                 (2007).
                                                        19. D. W. Bates, S. Saria, L. Ohno-Machado, A. Shah, G. Escobar,           science.sciencemag.org/content/366/6464/447/suppl/DC1
deavor will prompt other manufacturers to                   Health Aff. 33, 1123–1131 (2014).                                      Materials and Methods
implement similar fixes.                                20. J. Kleinberg, J. Ludwig, S. Mullainathan, Z. Obermeyer,                Figs. S1 to S5
                                                            Am. Econ. Rev. 105, 491–495 (2015).                                    Tables S1 to S4
   These results suggest that label biases are                                                                                     References (46–51)
                                                        21. G. Hileman, S. Steele, “Accuracy of claims-based risk scoring
fixable. Changing the procedures by which
                                                            models” (Society of Actuaries, 2016).
we fit algorithms (for instance, by using a new         22. J. Kleinberg, S. Mullainathan, M. Raghavan, arXiv:1609.05807           8 March 2019; accepted 4 October 2019
statistical technique for decorrelating predic-             [cs.LG] (19 September 2016).                                           10.1126/science.aax2342



Obermeyer et al., Science 366, 447–453 (2019)   25 October 2019                                                                                                                                7 of 7
Dissecting racial bias in an algorithm used to manage the health of populations
Ziad Obermeyer, Brian Powers, Christine Vogeli and Sendhil Mullainathan



Science 366 (6464), 447-453.
DOI: 10.1126/science.aax2342



     Racial bias in health algorithms
             The U.S. health care system uses commercial algorithms to guide health decisions. Obermeyer et al. find
     evidence of racial bias in one widely used algorithm, such that Black patients assigned the same level of risk by the
     algorithm are sicker than White patients (see the Perspective by Benjamin). The authors estimated that this racial bias
     reduces the number of Black patients identified for extra care by more than half. Bias occurs because the algorithm uses




                                                                                                                                  Downloaded from http://science.sciencemag.org/ on February 12, 2020
     health costs as a proxy for health needs. Less money is spent on Black patients who have the same level of need, and
     the algorithm thus falsely concludes that Black patients are healthier than equally sick White patients. Reformulating the
     algorithm so that it no longer uses costs as a proxy for needs eliminates the racial bias in predicting who needs extra
     care.
             Science, this issue p. 447; see also p. 421




  ARTICLE TOOLS                   http://science.sciencemag.org/content/366/6464/447



  SUPPLEMENTARY                   http://science.sciencemag.org/content/suppl/2019/10/23/366.6464.447.DC1
  MATERIALS




  RELATED                         http://science.sciencemag.org/content/sci/366/6464/421.full
  CONTENT
                                  file:/content


  REFERENCES                      This article cites 34 articles, 7 of which you can access for free
                                  http://science.sciencemag.org/content/366/6464/447#BIBL


  PERMISSIONS                     http://www.sciencemag.org/help/reprints-and-permissions




Use of this article is subject to the Terms of Service


Science (print ISSN 0036-8075; online ISSN 1095-9203) is published by the American Association for the Advancement of
Science, 1200 New York Avenue NW, Washington, DC 20005. The title Science is a registered trademark of AAAS.
Copyright © 2019 The Authors, some rights reserved; exclusive licensee American Association for the Advancement of
Science. No claim to original U.S. Government Works
