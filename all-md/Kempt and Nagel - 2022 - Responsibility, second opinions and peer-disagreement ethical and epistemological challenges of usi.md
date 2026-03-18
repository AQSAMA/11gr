 Feature article

                                  Responsibility, second opinions and peer-­
                                  disagreement: ethical and epistemological challenges




                                                                                                                                                            J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
                                  of using AI in clinical diagnostic contexts
                                  Hendrik Kempt, Saskia K Nagel

Applied Ethics Group, RWTH        ABSTRACT                                                        needs to settle on a diagnosis based either on the
Aachen University, Aachen,        In this paper, we first classify different types of second      recommendation of the AI-­DSS they are not able
Germany
                                  opinions and evaluate the ethical and epistemological           to confirm, or reject the AI-­DSS-­recommendation
                                  implications of providing those in a clinical context.          without being able to sufficiently explain why. This
 Correspondence to
 Mr Hendrik Kempt, Applied        Second, we discuss the issue of how artificial intelligent      shifts the burden of proof towards the physician-­in-­
 Ethics Group, RWTH Aachen        (AI) could replace the human cognitive labour of                charge and raises problems regarding the attribu-
 University, 52056 Aachen,        providing such second opinion and find that several             tion of moral responsibility.
 Germany;                         AI reach the levels of accuracy and efficiency needed              Given this challenge, we weigh the arguments
​hendrik.​kempt@​humtec.​rwth-​
 aachen.​de                       to clarify their use an urgent ethical issue. Third, we         from accuracy, that is, the fact that AI-­  DSS will
                                  outline the normative conditions of how AI may be used          soon be equal or superior to the average physician,
Received 31 March 2021            as second opinion in clinical processes, weighing the           against the normative demand that clear attribut-
Accepted 29 November 2021         benefits of its efficiency against concerns of responsibility   ability of responsibility should be conserved.
Published Online First                                                                               In order to use the efficiency and accuracy of
                                  attribution. Fourth, we provide a ’rule of disagreement’
14 December 2021
                                  that fulfils these conditions while retaining some of           AI in diagnostic processes without undermining
                                  the benefits of expanding the use of AI-­based decision         the clear attribution of responsibility, we propose
                                  support systems (AI-­DSS) in clinical contexts. This is         the ‘rule of disagreement’. This rule permits AI as
                                  because the rule of disagreement proposes to use AI as          second opinion providers unless they deviate too
                                  much as possible, but retain the ability to use human           far from the initial opinions, in which case a second
                                  second opinions to resolve disagreements between                human opinion ought to be sought. If the AI-­DSS
                                  AI and physician-­in-­charge. Fifth, we discuss some            confirms the initial opinion, however, no further
                                  counterarguments.                                               steps need to be taken.


                                  INTRODUCTION                                                    COOPERATION IN DIAGNOSTIC SETTINGS




                                                                                                                                                                                  Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
                                  In this paper, we discuss the proposal to use artifi-           Cooperation among agents is ubiquitous in modern
                                  cial intelligent decision support systems (AI-­DSS) as          societies. The main feature of cooperation is the
                                  providers of second opinions in medical diagnostics             pursuit of a common purpose or goal by sharing
                                  from the epistemological and ethical perspectives               physical and cognitive tasks that often could not
                                  of peer-­disagreement, and provide a rule avoiding              be achieved through actions by any agent alone
                                  most of the raised challenges to such a proposal.               (or only at some considerably increased costs). The
                                     To improve the understanding of what it means                condition of a common purpose is what sets coop-
                                  to use AI as a source of second opinions, we first              eration apart from mere ‘coordination’, in which
                                  differentiate three different types of second opinion           agents communicate their own goals with each
                                  according to their clinical use—patient-­     initiated         other and adjust their actions so everyone can sepa-
                                  ones, physician-­  initiated ones and case-­  initiated         rately realise their respective goals (eg, in traffic).
                                  ones. We reconstruct second opinions as expert-­                   In the medical field, cooperation has been stan-
                                  opinions with equal epistemological weight as the               dard practice ever since the specialisation of the
                                  initial opinion. Under this view, then, any disagree-           medical profession began requiring a shared labour
                                  ment between initial and second opinion ought to                approach to diagnosis and treatment, and has been
                                  be understood as peer-­disagreement.                            increasingly so ever since (cf. Molleman et al2).
                                     We also introduce the different types of AI-­DSS,1           The shared goal—correctly diagnosing and prop-
                                  and in so doing make apparent that the ability                  erly treating patients—has become such an overly
                                  to provide diagnostic recommendations is not                    complex process that it can only be achieved by
                                  matched with the explanation of how these recom-                splitting the medical professions into specialisa-
                                  mendations are formed. The difference in evidence-­             tions. To perform a surgery, for example, different
                                  processing and lack of explainability renders an                specialised medical professions are required to
© Author(s) (or their             AI-­DSS largely accurate but unchallengeable.                   cooperate, from radiologists to anaesthesiologists,
employer(s)) 2022. No                Conflicts between human initial opinions and                 nurses and surgeons in the actual operation room.
commercial re-­use. See rights
                                  AI-­second opinions, therefore, may not qualify as              They all share responsibility for the success of the
and permissions. Published
by BMJ.                           peer-­disagreements, as its ‘reasoning’ is not reason-­         surgery, because their correct cooperative contri-
                                  based like an expert’s evaluation. Hence, we cannot             bution constitutes a necessary condition for the
 To cite: Kempt H, Nagel SK.      peer-­disagree with an AI-­  DSS, leaving a respon-             success of the surgery.
 J Med Ethics
 2022;48:222–229.                 sibility gap when trying to decide what to do in                   In the context of correctly diagnosing a patient’s
                                  case of a conflict. The physician-­in-­charge, then,            ailment, a certain amount of cognitive labour is
222                                     Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440
                                                                                                                               Feature article
shared, akin to the roles of anaesthesiologists and surgeons in                  through comparison, and possible incorporation, with the addi-
surgeries. And akin to the shared responsibility in the coopera-                 tional one.
tive physical labour of surgeries, the shared responsibility in the                 While this process is most often of informal nature, we can




                                                                                                                                                          J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
cooperative cognitive labour of the medical diagnostic process                   expect that both the requesting and assisting physician treat
applies to everyone involved, as any physicians’ incorrect contri-               this request with the same epistemic diligence as if they were
bution endangers the correctness of the overall diagnosis and                    providing the initial opinion. That means the requesting physi-
thereby the well-­being of the patient. In the following, we are                 cian is providing all evidence available to ensure the additional
first exploring the form of more or less formalised cognitive                    diagnosis is as precise as possible (and not holding anything
cooperation in diagnostic processes and assess how practices of                  back, to potentially receive the result desired). It also means
sharing responsibility work.                                                     the assisting physician treats the diagnosis with no less care
                                                                                 and attention than if they were providing the initial diagnosis.
                                                                                 In practice, this form of second opinion is often hard to distin-
                                                                                 guish from a mere consultation with another physician, as those
SHORT TAXONOMY OF SECOND OPINIONS                                                informal exchanges, between radiologists, for example, are part
The main term for institutionalised cooperative actions in the                   of everyday clinical life. It is important, however, to note that
diagnostic process is the ‘second opinion’. While we acknowl-                    any request to provide a diagnosis to a case ought to be treated
edge that several cooperative diagnoses do not fall under the                    with the same diligence as if the second opinion was an initial
practice that is commonly associated with the term, we use                       one.
‘second opinion’ as a catch-­all term for cooperative decision-­                    Finally, a third kind of second opinions can be identified.
making in diagnostic processes (a similar term may be ‘four eyes                 This can be understood as the legal or institutionalised second
principle’). Two reasons speak for this terminological choice:                   opinion. In this, we can identify two different versions of legal
first, the commonly associated meaning of the term indeed                        second opinion. One is the automatically triggered second
represents many instances of institutionalised cooperative deci-                 opinion of an expert to check the diagnosis of the first physician,
sion making. Second, these institutionalised associations distin-                for example, in cases of breast cancer screenings in Germany (cf.
guish the cooperative forms of diagnostic teamwork to the mere                   German Federal Ministry of Health7). This process is motivated
‘advising’ roles of diagnostic exchange that is very common (cf.                 by the relatively high deviance among doctors and the rather
Mamdani3).                                                                       impactful consequences of false positives, that is, cases in which
   From this cooperative perspective, we identify three different                a potential source of breast cancer is indicated while it is a false
types of second opinions that occur in clinical processes:                       diagnosis (like a biopsy or, possibly, an amputation), or false
   First, it appears that the most common type of diagnostic                     negatives (ie, a delayed cancer detection and potentially worse
opinion as ‘second opinion’ functions as a patient-­       initiated             course of disease and treatment).8
quality control (cf. Payne et al4). In this process, a physician-­                  The other version of those institutionalised second opin-
in-­charge proposes a diagnosis to a patient, which is based on                  ions occurs in diagnostic centres and ‘medical conferences’, in
the available evidence and the status of the physician as expert                 which an interdisciplinary group of physicians contributes their




                                                                                                                                                                                Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
of collecting and assessing this evidence. The patient may                       perspective and expertise to the best diagnosis for a patient.9
request a second diagnosis from a different physician to improve                 These are usually implemented for specific diseases, like
their own trust in the diagnosis5 or determine the adequacy or                   certain types of cancer, in which the diagnosis and treatment-­
necessity of a certain treatment plan. A second opinion, then,                   recommendations ought to be assessed by all relevant disciplines.
can either confirm the initial diagnosis based on the available                  The same ethical requirements of epistemic diligence apply to
evidence, disagree with the diagnosis based on the evidence, or                  any physician involved in these cooperative diagnostic processes
point toward the insufficient amount of evidence rendering a                     as if they were diagnosing them on their own, as failure of any
diagnosis insufficiently supported by evidence to propose as a                   physician involved will potentially have the same severe negative
solution with confidence.                                                        consequences.
   All three of these results of the second opinion towards the                     One emerging fact from reconstructing these types of
initial diagnosis will, theoretically, improve the overall or final              second opinion, even with the more informal ones, is that the
diagnosis: If the second opinion is concurring, the fact that two                shared cognitive labour contributes to the confidence levels of
experts conclude the same (or very similar) results with the                     the physician-­in-­charge in providing a certain final diagnosis
available evidence will bolster the initial diagnosis as the best                from which treatment is recommended. Without the input of
available diagnosis. If the second opinion points out a lack of                  diagnosis-­suggestions of other physicians, the confidence levels
supporting evidence, it can help to improve the initial diagnosis                would not change, as the physician-­in-­charge is left with their
by increased evidence collection and as an epistemological check                 own diagnosis. In all the mentioned forms, from patient-­initiated
to ground the diagnosis on sufficient evidence. And if the second                and physician-­initiated ones to case-­initiated or generally institu-
opinion disagrees with the initial result favouring an alterna-                  tionalised processes of cooperative diagnostic efforts, the shared
tive diagnosis, the resulting conflict of the peer-­disagreement                 cognitive labour and requirement for epistemic diligence is
suggests further rounds of discourse and evidence assessment                     indicative of a shared responsibility structure.
(see also the findings on how second opinions change the initial
diagnosis,6).
   Second, there is physician-­   initiated second opinion. This                 RESPONSIBILITY AND DISAGREEMENT
is a request for an opinion to assess the physician-­in-­charge’s                For most clinical purposes, the legal responsibility and liability
proposal, or by relying on the second physician’s special exper-                 remains with the physician-­in-­charge, even though the second
tise for a certain diagnostic issue. Often an informal process                   opinion may affect the final diagnosis in one way or another.
based on the physician’s confidence in their own diagnosis or                    The reason for such a concentrated role-­responsibility with the
diagnostic capacities, the goal of this second opinion is the                    physician-­in-­charge may lie in the practicality to create legal
increase of confidence levels by calibrating the original diagnosis              liability while still encouraging cooperative diagnostic procedures
Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440                                                                223
    Feature article
to take place (see Carrick10). The role of the physician-­in-­charge    make them known.16 They can provide reasons for the weighing
creates this responsibility, as the physician is not only the person    of evidence in their conclusions, based on the state of the art
to propose the initial diagnosis, but also the one to settle on the     research in their respective field and their experience in inferring




                                                                                                                                                        J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
final one from which treatment is recommended.                          correct conclusions from available evidence.
   Thus, many philosophical considerations have no imme-                  A disagreement between the initial and the second opinion can
diate practical consequences as the long-­     standing legal setup     thus be resolved by an exchange of reasons for and against certain
is covering some of the concerns presented here (including the          diagnostic conclusions. Thereby, the final diagnosis is ideally an
general uncertainty of diagnoses). However, this does not mean          amalgamation of the initial diagnosis, a second opinion, and, in
that these concerns ought not to be taken seriously, as they may        case they differ, the epistemic justification of why the final diag-
inform changes to the legal setup down the line. Our main ques-         nosis and the second opinion differ and why one of them should
tion of moral responsibility emerges in cases of disagreement           be favoured.
among the initial and the second opinion. Without a disagree-
ment, the physician-­  in-­
                          charge has no reason to assume they
could be mistaken, as all available evidence and the physician’s
own diagnosis are reaffirmed by the second opinion, indepen-            USING AI TO PROVIDE SECOND OPINIONS
dent of the correctness of said diagnosis. As far as responsibility     The emergence of semi-­       automatic diagnostic tools, and the
goes, physicians are epistemically justified in their diagnosis         progress made in the development of fully automated AI-­di-
if another physician comes to the same conclusions, barring             agnostic systems, create an ethical urgency to clarify and
unusual circumstance. A disagreement between initial and                justify their potential use. With their improvements potentially
second opinion, however, establishes the burden of proof as             surpassing human medical experts in diagnostic accuracy, it
falling on the physician-­in-­charge: as the bearer of responsibility   appears morally imperative to use their potential in medical
for the final decision, their disagreement with a peer-­opinion on      diagnostics, even when some questions of responsibility remain
the same diagnosis ought to be justified.11 12 i                        open. We acknowledge that most AI-­DSS still have consider-
   Independent of whether a second opinion is correct or not,           able hurdles to overcome in order to reach consistent levels
the physician-­in-­charge may not dismiss it without justification.     of both precision and reliability; yet, for our purposes of
As we have previously assumed that any diagnostic suggestion            discussing disagreements, the need for AI-­DSS to outperform
ought to be made with the diligence of an initial diagnosis, we         physicians is not as relevant, as disagreements can be antici-
can categorise these disagreements as peer-­disagreements13: epis-      pated nonetheless.
temic equals differ on a question of how to interpret evidence             The proposal we are concentrating on is to use diagnostic
and reach conclusions based on that evidence.14 In the discourse        systems as automated second opinions (eg, Luxton17). The core
of social epistemology, this position is called the ‘equal views        thesis of this proposal is that AI-­DSS could replace human doctors
principle’.15 This position is required to reconstruct peer-­           in providing additional diagnostic services, akin to a second
disagreements, as the views of two epistemically similar agents,        opinion. This proposal draws some attention as it fully incorpo-
based on the same evidence, ought to be considered equal in




                                                                                                                                                                              Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
                                                                        rates the potential of AI in the medical diagnostic context, which
weight and thereby diminish the confidence one has in their own         consists in its fast, reliable and precise diagnoses,18 its resource-­
opinion if one’s peer disagrees. As doctors providing diagnoses         efficient maintenance, and in some cases its utilisation of ever-­
are usually understood to be experts with equal standing, the           increasing and improving databases. Additionally, the institution
equal-­weight-­view explains why disagreements between doctors
                                                                        of ‘second opinion’ as a source of uncertainty-­reduction and
are peer-­disagreements.
                                                                        improved diagnosis is a well-­defined starting point for increas-
   While this view is agnostic on the conditions of who counts as
                                                                        ingly autonomous AI-­DSS to take hold.
an expert in general, the specific circumstances of clinical diag-
                                                                           Using AI-­  DSS this way, however, implies the replacement
nostics are not agnostic. Only specifically educated and licensed
                                                                        of human cognitive labour, that is, the labour of physicians
medical personnel (ie, physicians with full license to practice)
                                                                        providing a second opinion, while not completely replacing
may count as epistemic equals in diagnostic contexts, and diag-
                                                                        human cognitive labour and responsibility altogether, as the
nostics, as pointed out above, has been determined as a process
                                                                        physician-­in-­charge remains the decider of the final diagnosis,
of providing explanatory reasons for diagnoses.
   Therefore, a key feature of those diagnostic equal-­view peer-­      avoiding the ethical conundrums of outright automating the
disagreements is that they are based on reasons, and their reso-        diagnostic process altogether (see for an elaboration of the lack
lution on an exchange of those reasons. We expect medical               of ‘meaningful human control’ in Braun et al19).
experts to form their opinion on shareable reasons that can be             From this, a strong argument can be formed that concludes a
challenged by their peers—in these cases we can with Wein-              moral imperative to use AI in medical diagnostics, which is also
stein talk of ‘epistemic expertise’ (pp62–64).16 The reason why         guiding the proposal of using AI as second opinion or some other
we speak of ‘experts’ in the first place is not their privileged        sort of substituting diagnostic input. The anticipated superiority
mental access to evidence, but their skill to solve certain tasks by    of machines in several diagnoses such as melanoma20 or early
assessing evidence, forming conclusions based on that evidence,         breast cancer detection21 22 (for an overview of studies on how
and knowing the parameters that are unknown and how to                  physicians fare with AI diagnoses, see Topol1) suggest that if we
                                                                        rejected their use, we would prefer worse outcomes in diagnostic
i                                                                       precision merely because of a lack of justified procedural use of
 We thank a reviewer for suggesting to clarify that we only
consider a subsection of peer-­d isagreements: peer-­d isagreements     the technology. In fact, some hospitals have moved to replace
can occur on most any topic two experts have epistemically              the routine-­controls done by humans with AI, solidifying the
justified, different stances on. Our reconstruction of diagnoses        concrete urgency of clarifying ethical challenges to diagnostic
as peer-­ d isagreements, however, presupposes disagreements
                                                                        reality.23 To answer those issues, we provide rules governing the
about specific cases with practical consequences, rather than
mere theoretical disagreements. Hence, our conclusions are also         ethically justified use of AI in replacing human cognitive labour
limited to this understanding of particular peer-­d isagreements.       in diagnostic processes.
224                                                                Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440
                                                                                                                               Feature article
Levels of AI-DSS                                                                 mental pathways and synopses, but the evidence and theories
Before turning to the proposed use of AI in diagnostic systems,                  with which they inferred the best explanation of a patient’s
we first ought to distinguish the different forms of AI tools                    symptoms. We also do not accept an expert’s opinion merely




                                                                                                                                                          J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
and which ones are relevant to the issues of replacing human                     because they think they are correct without telling us why
second opinions with algorithmic ones. We will use the distinc-                  (besides an appeal to second-­order evidence, such as track-­
tion proposed by Topol.1 His proposal distinguishes diagnostic                   records, which is a global argument and does not apply to
AI tools in five levels according to their autonomous capacities.                specific disagreement-­cases). Similarly, then, an AI’s diagnosis
As we discussed in the rather informal second type of second                     cannot be ‘explained‘ in the same sense by basing the expla-
opinions, not every feedback from another physician is a second                  nation on the vast training data and the algorithm’s isolated,
opinion, as we defined second opinions as the provision of a                     largely unintelligible and—often for patent-­protection—clan-
second diagnosis or a criticism of the initial diagnosis based on                destine connections in the pattern-­         detection process. And
the evaluation of the available evidence.                                        without reasons, even the successful simulation or imitation of
   The levels that Topol discusses begin with providing basic                    diagnostic behaviour reduces the acceptability of its diagnoses.
supplemental information, empowering the physician to make                          If we could fully explain a machine’s workings, this issue
better informed diagnoses. The second level allows for auton-
                                                                                 would be less worrisome. Explainability is best under-
omous AI-­recommendations of previously identified subprob-
                                                                                 stood as a matter of degree. With that, several approaches
lems that may help form an overall diagnosis of a patient. The
                                                                                 to explaining machine learnt/deep learnt AI can illuminate
third level is called a conditionally automated system in which
                                                                                 some of their inner workings. The concept of ‘black box
complete diagnoses are automated but remain under supervision
                                                                                 algorithms’, in which decision-­        making processes are fully
and final decision by a physician. In the fourth level, highly auto-
                                                                                 unintelligible, thus has become somewhat misleading, as we
mated systems gather evidence and form diagnoses on their own,
while the decisions about treatment remain in human hands,                       are in fact able to interpret some decision-­making processes
while in level five, the fully automated system takes over the                   of AI and are not fully left in the dark about an AI’s pattern-­
complete diagnostic and treatment process of a patient.                          recognition. From simple strategies to change some input
   In order to speak of ‘AI as second opinion’, then, we have                    parameters to test for certain outcome-­changesii to elaborate
to assume that this AI is capable of instantiating certain auton-                strategies like LIME,24 the lack of full explainability is not
omous features that are comparable with the human cognitive                      to be equated with a lack of knowledge about the system
labour it is intended to replace. This dismisses mere decision-­                 altogether (for an overview of some ongoing debate, see Tjoa
support systems of Topol’s first and second level, in which,                     and Guan25).
comparable to another physician giving mere advice or addi-                         However, we have doubts on whether these explainability-­
tional information, the physician-­in-­charge is the only source of              efforts will reach levels sufficing as ‘reasoning’ that would
diagnoses altogether. In turn, however, level three and four of                  allow machines taking a physician’s place in providing second
Topol’s order suggest that those are at least capable of forming                 opinions: AI, other than, for example, simple causal decision
their own diagnosis if fed with the same evidence that the physi-                trees that are not applicable to complex diagnostic situa-




                                                                                                                                                                                Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
cian had available, or even more gather its own evidence neces-                  tions, do not provide causal explanations as the system is not
sary to form a conclusion.                                                       designed to find causal connections but rather correlations and
                                                                                 associations in the training data.26 The resulting ‘explanations’
AI-DSS as cooperation partners?                                                  rather enable clinicians to interpret the system’s output than
As the epistemological and ethical conditions of second opin-                    to provide complete explanations or causal reasoning of the
ions provided by humans have only partially been researched,                     diagnosis itself.27 28 Thus, making an AI-­DSS more explainable
it appears even more relevant to describe the changes to that                    usually merely means making it more interpretable.
process when introducing AI. We identify two main relevant                          This concern can be ameliorated through an increased effort
changes to the clinical processes if AI was implemented as                       in different interpretative models, as the previously mentioned
a second opinion: (A) the replacement of human cognitive                         LIME, in which statistical summaries of key features for an algo-
labour and (B) the emerging human–machine cooperation                            rithm are presented. These ‘key features’ come relatively close to
(from A) between the physician-­in-­charge and the AI diag-
                                                                                 what we might mean with ‘reasons’.
nostic system.
                                                                                    However, when asking a peer for their reasoning of how they
   In response to (A), replacing human cognitive labour is
                                                                                 arrived at a particular diagnostic proposition, physicians specifi-
not generally ethically worrisome. The use of computers has
                                                                                 cally ask for their weighted explanations of their reasoning. Using
arguably improved our lives by freeing up cognitive capacities
                                                                                 interpretable models of an AI, like LIME or similar, however,
we would have otherwise used on calculations. The differ-
ence between replacing cognitive labour in the general case                      requires the doctor’s assumptions about the results to play into
with computerised machines and the emerging technology of                        their interpretation of the machine’s results. An interpretable AI,
autonomous AI, however, lies in the latter’s capacity to not                     thus, is not providing reasons, but allows for the interpretation
only do mechanical calculations faster than any human ever                       of its inner workings as reasons for the physician-­in-­charge. This
could, but also to imitate the human ability to draw inferences.                 marks the fundamental difference in which explainability and
It is, thereby, capable of simulating an actual replacement of                   interpretability of a model (or rather, their results) differ on their
human inferential cognitive labour rather than mere mechan-                      ability as counting as part of a peer-­disagreement: an interpretation
ical calculations, with similar unexplainable ‘mental’ decision-­                is being done with assumptions from the interpreter, an explana-
making pathways as humans.                                                       tion is made on the grounds of the explanandum. Thus, an inter-
   The relevant difference between AI and experts in this                        pretable model may be especially useful as additional evidence, but
decision-­making process is, as pointed out before, that medical
explanations by experts are based on reasons. When medical
experts explain their diagnosis, they do not refer to their                      ii
                                                                                      We thank an anonymous reviewer for this suggestion.

Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440                                                                225
 Feature article
not as an independently accessible control-­institution to the initial       The structure of a physician–physician relationship and
opinion (ie, as second opinion). Rudin29 discusses these issues as        its proposed replacement as physician–machine relationship
(un-­)explainable AI is often not able to be combined with contex-        suggest these are similar, the ethical conditions of these struc-




                                                                                                                                                          J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
tual information outside the database, which diagnostics usually          tures suggest that they are not. Therefore, based on the require-
require.29                                                                ments of a second opinion as a part of a cognitive cooperation
   To B): First, we can ask whether machines and humans can, in           between two potential bearers of responsibility, we can reject
fact, cooperate. As we stated in the beginning, a cooperation is a        the proposal of merely replacing human second opinions with
collective effort towards a shared goal. We can question whether          machines.
machines have goals, because the answer is not trivial: if they do
not have goals, humans and machines simply do not cooperate.
But if that is the case, then the nature of an AI ‘second opinion’        ACCURACY AND EXPLAINABILITY
changes from how we have characterised it above: it cannot be a           One central argument for using AI-­DSS without having fully
straight substitution, as second opinions are a result of human–          explainable reasoning behind its results (and thereby without
human cooperation, and replacing a human with a machine will              peer-­disagreement) is its presumed superior accuracy over (the
not lead to the same cooperation, but a less involved human–              average) physician.18 31 32
machine interaction. However, this is merely a conceptual                    This argument is supported by two reasons that we ought
concern of how to properly describe the interactions between              to briefly discuss here. The first one, brought up in Braun et
initial and second opinion.                                               al19 (pp6–7)), is concerned with the accuracy of human diag-
   Second, depending on the answer to the question of how a               noses. Most diagnoses exhibit a huge deal of uncertainty. Thus,
less involved human–machine interaction can replace human–                deviating diagnoses are most often not specific disagreements,
human cooperation, the normative question of shared respon-               but differ in weighing and evaluating options. Braun further
sibility in these contexts emerges. While the provider of the             contends, contra our conclusion in the previous section, that
second opinion ought to be able to be held to the same standards          automated diagnostic processes will not shift the burden of proof
of epistemological diligence, replacing a human with a machine            from the machine towards the physician, as the physician’s task
will have effects on how this epistemological diligence trans-            of balancing different confidence levels for certain diagnoses
lates to shared responsibility: if the machine is not capable of          and taking responsibility in the decision-­making of treatment
bearing any responsibility, does the responsibility distribute at         remains unchanged.19
all? This point appears to have been discussed on a wider basis              It is, on this view, much less an issue of replaced cognitive
in the proposals to replace humans with machines in diagnostic            labour, as we have reconstructed above, but one of risk assess-
settings,30 as it appears to be an urgent practical issue: how is the     ments in the light of uncertainty for the physician-­in-­charge, as
relationship between the physician-­in-­charge and the machine-­          they are balancing the input to fit their own diagnostic assump-
as-­second-­opinion to be understood, if before the physician was         tions. This view appears to differ in the conceptualisation of
in a professional relationship with a human colleague as provider         second opinions in general, because the same can be said about
of a second opinion on a similar case?                                    human second opinions.




                                                                                                                                                                                Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
                                                                             If second opinions are not understood as a collaborative
                                                                          effort but as mere additional evidence, then both a deviating
REQUIREMENTS OF PEER-DISAGREEMENTS                                        automated as well as a deviating human second opinion are not
The change of burden of proof for the physician-­in-­charge is            ‘disagreements’ in a peer-­disagreement sense, but merely contra-
significant: a physician having a disagreement with another               dictory evidence to the initial diagnosis, rendering the issue of
physician can enter an exchange of reasons, and potentially               peer-­disagreement mute. However, as the reconstruction of
resolve the issues, or conclude that they require more evidence           second opinions with the equal-­weight view has shown, both
for a resolution. A peer-­disagreement can thus be resolved by            in theory as well as in practice, second opinions are taken to be
convincing the other side (or being convinced by the other side)          peer-­assessments with the capacity to be compared as equal diag-
through the exchange of reasons. A physician having a disagree-           nosis with the initial one. And with the question being whether
ment with a machine can put forward all the reasons they want,            AI-­DSS may function as such peer-­assessment, reconstructing
the machine will not react to it on the basis of reason, but merely       these conflicts not as disagreements but as mere contradictory
on the basis of the data. The way the machine interprets the              evidence is inappropriate.
data, however, cannot be changed by the physician-­in-­charge                In the second argument, contrary to the first point, we may
(eg, through the manipulation of certain toggles or parameters):          argue that the precision and efficiency of such AI-­DSS, presum-
as this will only lead to a self-­confirming bias with the physician      ably on par with many expert skills of physicians, ought to
changing parameters for data interpretation until the machine             be considered practically equal to a second opinion (see, for
gives ‘sensible’ results to the physician, which already lie within       example, Kompa et al32). AI-­DSS must pass certain standards of
the range of assumptions of the physician in charge. The point            precision to be certified. In this sense, then, a certified AI-­DSS
of the proposal is, after all, to provide a check on the initial diag-    and a physician are not different in terms of qualifications, and
nosis, not merely confirm it.                                             with precision, speed, and efficiency being paramount reasons for
   And since the intention is to check the initial diagnosis, the         deploying AI-­DSS, the argument can be made that the presented
physician ought not to ignore the second opinion as misguided             normative concerns are overblown31 or at least outweighed by
or false; yet they also cannot overturn it in any meaningful way          the moral benefit. The proven accuracy of a machine can, in
based on an exchange of reasons, as the AI is not only non-­              this regard, count as a reason to reduce the responsibility of a
explainable as required, but also not receptive for diagnostic            physician as the certification standards can be sufficiently high
reasons. Thus, the burden of proof of the diagnostic process              to support their use. If a machine is wrong and the physician
moves from an epistemic equilibrium (in the equal weights view-­          follows its wrong diagnosis, then the physician is somewhat less
sense) between the initial and the second opinion, towards the            responsible for the misdiagnosis, as the accuracy of the machine
proponent of the initial opinion.                                         is reason to assume its better ‘judgment’ of the case.
226                                                                  Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440
                                                                                                                              Feature article
   Any potential responsibility gap emerging from this use of AI,                with a sufficiently high confidence level, a discourse around the
then, is merely a theoretical worry for which we have devel-                     reasoning of the second opinion is not required. If the machine
oped practical rules in similar cases (mainly for pharmaceuticals,               diagnosis is in conflict with the initial diagnosis, a second human




                                                                                                                                                       J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
in which the specific causes of effect are often only correlated,                opinion ought to be requested to resolve the issue. This human
while tolerating considerable risk of side effects)—the responsi-                second opinion functions as conflict-­      resolution to avoid the
bility dissipates into institutionalised rules of compensation or                problematic attribution of responsibility to machines in the
individualised risk-­responsibilities as we collectively agreed on a             case of misdiagnoses, as not only a machine, but two physicians
certain amount of uncertainty that we may fall victim to. If the                 confirmed the diagnosis.
distribution of responsibility is not an issue, it appears unreason-                An analogy to human second opinions might be helpful here:
able not to use AI as a second opinion in clinical contexts given                a physician in charge (P1) seeks a second opinion from colleague
their utility.                                                                   (P2). P2 provides a disagreeing second diagnosis, but dies due
   While proven accuracy is a practical reason for believing that                to some accident before they can enter a discourse to resolve
AI-­DSS may provide accurate diagnoses, resolving disagree-                      the disagreement. Assuming that P1 asked P2 due to P2’s track
ments requires explanations as reasons—otherwise a disagree-                     record of precision, we would not allow P1 to take on P2’s diag-
ment is not resolved but merely decided in favour of one side,                   nosis, as P2 cannot be a bearer of responsibility anymore.
and AI-­DSS may not provide explanations in the required sense.                     In cases of a confirming diagnosis, AI-­DSS can thus be treated
The issue of explainability is widely discussed in the general field             as confirming evidence, replacing the need for a confirming
of AI ethics,27 28 because the explanation for a certain behaviour               human second opinion, without having to treat the AI-­DSS as
intuitively requires more than probabilistic assumptions about                   a participant in a discourse, as would be required in a case of
certain connections within the neural network of the AI. Even                    peer-­disagreement. This pragmatic rule of disagreement enables
authors like Grote and Berens12 accept that explainable AI can                   physicians and patients alike to not have to trust a machine but
be a bigger issue than imprecise AI for the ethical justification                expect reliability, just as they would with any other tool. At the
of their use in clinical diagnostics (p3). Thus the success-­rate of             same time, the autonomy, potential self-­learning and improving
the AI-­DSS and subsequent risk-­assessments of their use is not                 capacities, and potential responsibility-­      issues are avoided
the only defining ethical problem, but also the lack of any inde-                by keeping physicians in the loop and as exclusive bearers of
pendent explanation for the specific diagnostic predictions—                     responsibility.
and in cases of disagreements, as shown above, the limits on
explainability can outweigh risk-­    considerations based on the
requirements of attribution of responsibility. Ultimately, AI-­DSS               APPLYING THE RULE OF DISAGREEMENTS
do not act, but behave. And precise behaviour is insufficient for                Turning back to the three types of second opinion, we can
attributing responsibility, as only actions, not behaviour, can be               now assess how the proposed principle of disagreement fits in
explained with reasons. The acceptance that a machine may be                     the described contexts of providing second opinions and why,
statistically more likely to diagnose correctly and claim this to be             despite rejecting the role of AI-­DSS as full second opinions, they
the case32 does not absolve the physician-­in-­charge from making                can still vastly improve the precision and quality of the diag-




                                                                                                                                                                             Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
a diagnosis themselves, as otherwise nobody could be made                        nostic process.
responsible for any mistake in the diagnostic process.                              First, patient-­
                                                                                                   initiated second opinions are often a sign of
   Without explanatory reasons for certain conclusions, a                        distrust in the doctor’s diagnosis in a low-­stakes environment.
disagreement between a physician and a machine may not be                        Having an AI-­DSS review the evidence and confirm the initial
resolved responsibly. It does, however, move the burden of proof                 diagnosis can provide some trust in the initial diagnosis as well,
towards the physician-­in-­charge, as they have to incorporate                   while avoiding the misconception of AI as a miracle machine (a
AI-­DSS as evidence, but cannot reject the evidence even if they                 concern some authors have worried about33). Without a conflict
think it is wrong.                                                               between the doctor and the (potentially independently oper-
                                                                                 ating) AI-­DSS-­second opinion service, no further action needs
                                                                                 to be taken, while saving resources from physicians having to
RULE OF DISAGREEMENT                                                             provide a second opinion to a patient. With a conflict, however,
The main issues we have worked out so far are that the antici-                   the anticipated benefit of the AI-­DSS is lost and a second human
pated use of AI-­DSS as second opinion replaces human cognitive                  physician is required to provide a second opinion.
labour and, at the same time, requires human–machine coopera-                       The use of AI-­DSS as the second type of second opinions may
tion with problematic distributions of responsibility.                           work similarly. If a physician approaches an AI-­DSS for a second
   We propose a rule for using AI-­DSS that would harvest the                    opinion or as an evaluation of their initial opinion, the confir-
positive reasons without encountering the question of attrib-                    mation can be considered an increase in the confidence levels of
uting responsibility in cases of misdiagnoses, and avoids the issue              the diagnosis, while a conflict ought the physician turn towards
of peer-­disagreement in case of conflict:                                       another human physician for further evaluation. As this type of
                                                                                 second opinion is mainly informal, it does not encounter the
  The rule of disagreement: If a diagnosis provided by an                        issue of peer-­disagreement, even though the issues of resolving
  autonomous AI diagnostic system contradicts the initial diagnosis              any conflict between the suggested initial diagnosis and the
  of the physician-­in-­charge, it shall count as disagreement requiring         second opinion remain.
  a second opinion of another physician.                                            Finally, for the third type our proposal works as well: in the
                                                                                 institutionalised version of second opinions triggered by certain
   This proposed rule resolves the previously encountered issues.                cases, using AI-­ DSS to evaluate the initial diagnosis appears
As we have encountered in the case of the legally required second                unproblematic with the proposed principle of disagreement. In
opinion in breast cancer screening, issues only arise if the second              breast cancer screenings this approach appears beneficial34 as it
opinion is in conflict with the initial one. If the second opinion               does as a check on the recommendations of a diagnostic council,
is concurring or offering the same answer as the initial diagnosis               even though it is questionable whether AI-­       DSS will be an
Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440                                                              227
 Feature article
addition to those councils in the foreseeable future. If an AI-­DSS           dynamic idea of AI-­DSS. We argued for an implementation of
is in fact disagreeing with the proposed solution, consulting a               AI-­DSS in the diagnostic process that keeps the role of physicians
physician to resolve the issue is required.                                   virtually unchanged as the first proponent of a diagnosis that, if




                                                                                                                                                                               J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
                                                                              challenged by an AI-­DSS, will have to be resolved by another
                                                                              physician. However, the development of AI-­DSS is dynamic and
FURTHER CONSIDERATIONS                                                        points towards an increased skillset able to potentially replace
With any automation of previously high-­          skilled human tasks         physicians in several contexts.
comes the risk of de-­skilling and over-­reliance of the remaining               Some authors have started using the term ‘partnership’ (cf.
workforce. In the case of de-­skilling, this does not seem to be              Patel et al37) to stress that not only the technology has to fit
the case in diagnostic contexts if the principle of disagreement              our established norms of diagnostic decision making, but that
is applied properly. The education and experience of radiolo-                 those norms also have to incorporate the ever-­growing skills of
gists and other physicians remain unaffected as their skills will             the AI-­DSS. This approach aims to both guide the development
be required to fulfil the tasks of proposing the initial diagnosis or         of AI-­DSS to fit the diagnostic process, but also to reimagine
function as a human second opinion to resolve potential conflicts             the role of physicians to use the AI’s full potential in aiding the
between an initial diagnosis and an AI-­diagnosis.                            diagnostic process.
   However, the risk of over-­reliance is more imminent. The more                The necessary conversation about changing self-­
autonomous technologies become that imitate human tasks, the                  conceptualisations of physicians in the diagnostic process,
more people may be inclined to rely on the technology to take                 however, can only be pointed towards here. Such a conversation
over similar tasks it is not intended to take over. Cases of misuses          is well underway within the respective professional associations38
of the autopilot-­function in stage three or four self-­driving cars          and may provide a path towards a development of AI-­DSS that is
is an example having cost lives in the last few years.35 In these             not focused on merely replacing human cognitive labour, but to
cases, it was not the technology that failed (as it was not certified         aid the cooperative nature of diagnostics processes even further.
to be fully autonomous), but the drivers that mistreated the tech-               As we have shown here, however, there are ways of providing
nology by misusing the technology for tasks it is not certified for.          space for AI-­  DSS that allows for an incorporation of rela-
A similar over-­reliance may be encountered in providing physi-               tively autonomous AI-­DSS without encountering questions of
cians with a quasi-­autonomous AI-­DSS that may only be used                  responsibility.
after the physician has done their own diagnostic work.
   The joint statement of the radiological societies in the USA,              Twitter Hendrik Kempt @hkem
Canada and Europe, reiterated that any AI-­DSS ought to keep                  Acknowledgements We thank Fabian Kiessling, Horst Hahn, Helen Heinrichs,
physicians in the loop.36 The professional ethics of physicians               Mathias Neugebauer and Bianca Hoffmann for discussions of an early draft. We
demand to be able to take responsibility of the final diagnosis and           thank Peter Königs and Jan-­Christoph Heilinger for comments, and especially Niël
                                                                              Conradie for valuable feedback on a late draft. Nils Freyer provided valuable support
the accordingly administered treatment. This includes the ability to          for administrative tasks.
justify one’s own diagnosis which, in turn, would require the physi-
                                                                              Contributors HK is the main author and guarantor of the paper. SN commented
cian not to turn to the AI-­DSS for an initial diagnosis, as AI-­DSS still




                                                                                                                                                                                                     Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.
                                                                              on all parts of the paper.
do not provide reasons for their results. The fact that some physi-
                                                                              Funding This research has been funded by Bundesministerium für Bildung und
cian may use the AI-­DSS against the proposed rule of disagreement,           Forschung (BMBF) (German Federal Ministry of Education and Research), Funding
however, does not invalidate the rule but rather requires accompa-            Number 01GP1910.
nying extensions of the professional ethics.                                  Competing interests None declared.
   Finally, keeping physicians in the loop of diagnostic processes
                                                                              Patient consent for publication Not applicable.
means to decrease some of the anticipated advantages of
such autonomous technology. The resource-­           efficiency of fast       Ethics approval This study does not involve human participants.
and precise analysis within a few seconds will not materialise                Provenance and peer review Not commissioned; externally peer reviewed.
if AI-­DSS will only be used in the second instance. Similarly,
ameliorating expert-­scarcity will not occur if those systems are
not to be used as providing an initial (and possibly sole) diag-              REFERENCES
                                                                               1 Topol EJ. High-­Performance medicine: the convergence of human and artificial
nosis. It appears that if no doctor is present, the progress of this             intelligence. Nat Med 2019;25(1):44–56.
technology remains unavailable, potentially furthering the divide              2 Molleman E, Broekhuis M, Stoffels R, et al. How health care complexity leads to
between well-­supplied communities and desolate ones.                            cooperation and affects the autonomy of health care professionals. Health Care Anal
                                                                                 2008;16(4):329–41.
   However, the proposed principle operates under the assumption               3 Mamdani M. Second opinion: is it desirable? Issues Med Ethics 1997;5(3):75–7.
of the presence of experts and is motivated by problems of respon-             4 Payne VL, Singh H, Meyer AN. Patientinitiated second opinions: systematic review
sibility in cases of misdiagnoses and disagreements. If AI-­DSS were             of characteristics and impact on diagnosis, treatment, and satisfaction. . Elsevier,
                                                                                 2014: 89. 687–96.
to be developed that in fact are usable diagnostic tools for laypeople
                                                                               5 Shmueli L, Davidovitch N, Pliskin JS, et al. Seeking a second medical opinion:
in areas where doctors are not available, the imperative to provide              composition, reasons and perceived outcomes in Israel. Isr J Health Policy Res
medical care outweighs the concerns for potential harm of misdi-                 2017;6(1):1–11.
agnoses in such medical care. Thereby, the limiting effect of this             6 Van Such M, Lohr R, Beckman T, et al. Extent of diagnostic agreement among medical
                                                                                 referrals. J Eval Clin Pract 2017;23(4):870–4.
principle for the general availability of AI-­DSS only applies to areas        7 German Federal Ministry of Health. Info-­Blatt 315-­02.
where the careful distribution of responsibility outweighs the neces-            Krebsfrüherkennungsuntersuchung in derDer gesetzlichen Krankenversicherung
sity for a diagnosis in the first place.                                         (§ 25 Abs. 2 SGB V) / Mammographie. Available: https://www.bundesgesundheit​
                                                                                 sministerium.de/fileadmin/Dateien/3_Downloads/M/Mammografie/Infoblatt_​
                                                                                 Krebsfrueherkennung_Mammographie.pdf [Accessed 23 Feb 2021].
                                                                               8 Puliti D, Duffy SW, Miccinesi G, et al. Overdiagnosis in mammographic screening for
CONCLUSION                                                                       breast cancer in Europe: a literature review. J Med Screen 2012;19 Suppl 1:42–56.
Finally, the discussion about finding rules to incorporate AI-­DSS             9 Sharma V, Stranieri A, Burstein F, et al. Group decision making in health care: a case
                                                                                 study of multidisciplinary meetings. J Decis Syst 2016;25(sup1):476–85.
as second opinions in the diagnostic process may suffer from                  10 Carrick P. The Physician’s Moral Responsibility. In: Medical ethics in antiquity. Springer,
a mismatch in the static idea of the role of physicians, and the                 1995: 151–9.

228                                                                      Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440
                                                                                                                                                              Feature article
11 Bjerring JC, Busch J. Artificial intelligence and patient-­centered decision-­making.       25 Tjoa E, Guan C. A survey on explainable artificial intelligence (XaI): toward medical
   Philos Technol 2021;34(2):349–71.                                                              XaI. IEEE transactions on neural networks and learning systems, 2020. Available:
12 Grote T, Berens P. On the ethics of algorithmic decision-­making in healthcare. J Med          https://ieeexplore.ieee.org/abstract/document/9233366




                                                                                                                                                                                                J Med Ethics: first published as 10.1136/medethics-2021-107440 on 14 December 2021. Downloaded from http://jme.bmj.com/ on March 15, 2026 by guest.
   Ethics 2020;46(3):205–11.                                                                   26 Lipton ZC. The Mythos of model Interpretability: in machine learning, the concept of
13 Frances B. Disagreement. Stanford encyclopedia of philosophy, 2018. Available:                 Interpretability is both important and slippery. Queue 2018;16:31–57.
   https://plato.stanford.edu/entries/disagreement/ [Accessed 11 Nov 2020].                    27 Mittelstadt B, Russell C, Wachter S. Explaining explanations in AI. Proceedings of the
14 Gelfert A, Romanian Academy - Iasi Branch. Who is an Epistemic peer? Logos                     conference on fairness, accountability, and transparency, 2019:279–88.
   Episteme 2011;2(4):507–14.                                                                  28 Doran D, Schulz S, Besold TR. What does explainable AI really mean? a new
15 Kelly T. Peer Disagreement and Higher Order Evidence. In: Social Epistemology:                 conceptualization of perspectives. arXiv 2017;171000794.
   essential readings, 2011: 183–270.                                                          29 Rudin C. Stop explaining black box machine learning models for high stakes decisions
16 Weinstein BD. What is an expert? Theor Med 1993;14(1):57–73.                                   and use interpretable models instead. Nat Mach Intell 2019;1(5):206–15.
17 Luxton DD. Should Watson be consulted for a second opinion? AMA J Ethics                    30 Wang J, Molina MD, Sundar SS. When expert recommendation contradicts peer
   2019;21(2):131–7.                                                                              opinion: relative social influence of valence, group identity and artificial intelligence.
18 Castaneda C, Nalley K, Mannion C, et al. Clinical decision support systems                     Comput Human Behav 2020;107(1):106278.
   for improving diagnostic accuracy and achieving precision medicine. J Clin                  31 London AJ. Artificial intelligence and black-­box medical decisions: accuracy versus
   Bioinforma 2015;5(1):1–16.                                                                     explainability. Hastings Cent Rep 2019;49(1):15–21.
                                                                                               32 Kompa B, Snoek J, Beam AL. Second opinion needed: communicating uncertainty in
19 Braun M, Hummel P, Beck S, et al. Primer on an ethics of AI-­based decision support
                                                                                                  medical machine learning. NPJ Digit Med 2021;4(1):1–6.
   systems in the clinic. J Med Ethics 2021;47(12):e3.
                                                                                               33 Cascella L. Artificial intelligence risks: patient expectations. Med-­Pro, 2020. Available:
20 Haenssle HA, Fink C, Schneiderbauer R, et al. Man against machine: diagnostic
                                                                                                  https://www.medpro.com/artificial-intelligence-risks-patientexpectations [Accessed
   performance of a deep learning convolutional neural network for dermoscopic                    11 Nov 2020].
   melanoma recognition in comparison to 58 dermatologists. Ann Oncol                          34 Weigel S, Kerschke L, Rodriguez-­Ruiz A. Künstliche Intelligenz in Ergänzung
   2018;29(8):1836–42.                                                                            Zur menschlichen Bewertung mammographischer Auffälligkeiten. Geburtshilfe
21 Liu Y, Kohlberger T, Norouzi M, et al. Artificial Intelligence-­Based breast cancer nodal      Frauenheilkd 2020;80(06):129.
   metastasis detection: insights into the black box for pathologists. Arch Pathol Lab         35 Hawkins A. The world’s first robot car death was the result of human error — and it
   Med 2019;143(7):859–68.                                                                        can happen again. The Verge, 2019. Available: https://www.theverge.com/2019/11/20/​
22 Steiner DF, MacDonald R, Liu Y, et al. Impact of deep learning assistance on the               20973971/uber-self-driving-car-crash-investigation-human-error-results [Accessed 24 Feb
   histopathologic review of lymph nodes for metastatic breast cancer. Am J Surg Pathol           2021].
   2018;42(12):1636–46.                                                                        36 Geis JR, Brady AP, Wu CC, et al. Ethics of artificial intelligence in radiology: summary
23 Natividad E. Artificial intelligence to give Toronto doctors a 2nd opinion, 2019.              of the joint European and North American multisociety statement. Can Assoc Radiol J
   Available: https://toronto.citynews.ca/2019/11/04/artificial-intelligence-second-​             2019;70(4):329–34.
   opinion/ [Accessed 11 Nov 2020].                                                            37 Patel BN, Rosenberg L, Willcox G. Human–machine partnership with artificial
24 Ribeiro MT, Singh S, Guestrin C. "Why should i trust you?" Explaining the predictions          intelligence for chest radiograph diagnosis. NPJ digital medicine 2019;2(1):1–10.
   of any classifier. Proceedings of the 22nd ACM SIGKDD international conference on           38 Celi LA, Fine B, Stone DJ. An awakening in medicine: the partnership of humanity and
   knowledge discovery and data mining, 2016:1135–44.                                             intelligent machines. Lancet Digit Health 2019;1(6):e255–7.




                                                                                                                                                                                                                      Protected by copyright, including for uses related to text and data mining, AI training, and similar technologies.




Kempt H, Nagel SK. J Med Ethics 2022;48:222–229. doi:10.1136/medethics-2021-107440                                                                                                       229
