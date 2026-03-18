                                                                                                                        Comment




Artificial intelligence for diabetic retinopathy screening
in Africa
Blindness from diabetic retinopathy has become another        their diabetic retinopathy status without waiting for          See Articles page e35

addition to the myriad of demands on eye health systems       feedback from reading centres, which often necessitates
in low-resource countries. This is driven by the rising       an extra journey for them. The Article describes a tested
number of people living with diabetes all over the world,     methodology using convolutional neural networks and
with the largest increases projected in Asia and Africa.1     its effectiveness in reading images from African patients.
   Despite screening for diabetic retinopathy in the          Although Bellemo and colleagues’ final ensemble model
population with diabetes having been shown to be              had not been previously trained on African retinas,7
an effective public health intervention in reducing           which are more pigmented than Asian or white retinas,8
progression to vision loss, low-resource settings often       the results they report are promising, showing the AI
lack the infrastructure and trained personnel to set up       model and human graders to have similar outcomes in
diabetic retinopathy screening programmes.2 Often, the        detection of referable diabetic retinopathy and systemic
same individual will be expected to screen, follow up,        risk factor associations. The area under the curve of the
and treat patients with diabetic retinopathy as well as       AI system for referable diabetic retinopathy was 0·973
run other eye services.                                       (95% CI 0·969–0·978), with corresponding sensitivity
   Although tele-ophthalmology has been attempted             of 92·25% (90·10–94·12) and specificity of 89·04%
in Africa, the images taken still needed to be sent to        (87·85–90·28). These results are in keeping with the only
a reading centre, meaning patients had to be recalled         other published work involving African populations and
at a later date to receive their results.3 Other screening    AI for diabetic retinopathy, which was done in Nakuru,
programmes that provide patients with instant                 Kenya.9 Bellemo and colleagues’ Article helps to fill the
feedback have involved taking an individual who               gaps in reporting and application of AI, not just in health
normally provides key services at eye departments and         but also in other scientific fields in Africa. Additionally,
training them to become a grader either by dilating           there is a need to develop AI products that have been
pupils and doing fundoscopy or by reading digital             adequately tested and trained on African populations
images when cameras are available.4 Taking such a             to ensure discrimination is not built into AI models for
skilled individual from a setup already struggling with       diabetic retinopathy screening, which would bias how
shortages of trained eye workers adds further strain to       the algorithms respond to retinal fundus images from
the system.5 Such screening programmes are therefore          an African population.10 This Article should stimulate
often sporadic, either because the screener cannot be         further evidence generation not just to test the accuracy
available to provide continuous service or because often      of AI models but also to encourage operational research
the one available camera has to be moved between the          on the practical applications of this technology, such as
screening site and the base hospital.                         the cost of cameras, availability of wireless connectivity,
   In The Lancet Digital Health, Vallentina Bellemo and       and the cost of AI software packages and how to make
colleagues describe the use of artificial intelligence (AI)   them widely available across Africa.
as a possible solution to mitigate these screening issues        The Article points out the need for standardisation
and reduce blindness from diabetic retinopathy.6 Using        of diabetic retinopathy classification systems. Indeed,
AI for digital retinopathy screening will allow non-          use of AI could also stimulate clarity on what should
clinicians to be trained on retinal imaging, obtaining        be classified as referable diabetic retinopathy and what
interpretation of the images within minutes and thus          is considered a good response to treatment. It might
giving patients instant feedback. In Africa, this task        also lead to standardisation of cameras. In any case,
shifting to non-clinical staff will spare ophthalmologists    this Article confirms that AI solutions can be used to
valuable time and also allow patients, who often              grade diabetic retinopathy in Africa. Thought must
travel for long distances to screening centres, to return     now be given to the development of AI expertise in
home or progress to eye clinics with an answer on             Africa, including the development of legal frameworks

www.thelancet.com/digital-health Vol 1 May 2019                                                                                                      e6
     Comment




               covering issues such as data protection. Even more                                  3    Matimba A, Woodward R, Tambo E, Ramsay M, Gwanzura L, Guramatunhu S.
                                                                                                        Tele-ophthalmology: opportunities for improving diabetes eye care in
               important is to ensure that post-screening services for                                  resource- and specialist-limited Sub-Saharan African countries.
               those found positive for diabetic retinopathy attract                                    J Telemed Telecare 2016; 22: 311
                                                                                                   4    Webb EM, Rheeder P, Roux P. Screening in primary care for diabetic
               the necessary investment because treatments such as                                      retinopathy, maculopathy and visual loss in South Africa. Ophthalmologica
                                                                                                        2016; 235: 141–49.
               photocoagulation and antivascular endothelial growth
                                                                                                   5    Burgess PI, Msukwa G, Beare NA. Diabetic retinopathy in sub-Saharan Africa:
               factor injections are either unavailable or unaffordable                                 meeting the challenges of an emerging epidemic. BMC Med 2013; 11: 157.
                                                                                                   6    Bellemo V, Lim SW, Lim G, et al. Artificial intelligence using deep learning to
               in many parts of Africa.                                                                 screen for referable and vision-threatening diabetic retinopathy in Africa:
                                                                                                        a validation study. Lancet Digital Health 2019; 1: e35–44.
                                                                                                   7    Ting DSW, Cheung CY-L, Lim G, et al. Development and validation of a deep
               Wanjiku Ciku Mathenge                                                                    learning system for diabetic retinopathy and related eye diseases using
               Rwanda International Institute of Ophthalmology, 0312 Kigali,                            retinal images from multiethnic populations with diabetes. JAMA 2017;
               Rwanda                                                                                   318: 2211–23.
                                                                                                   8    Bourne RR. Ethnicity and ocular imaging. Eye (Lond) 2011; 25: 297–300.
               ciku@email.com
                                                                                                   9    Hansen MB, Abràmoff MD, Folk JC, Mathenge W, Bastawrous A, Peto T.
               I declare no competing interests.                                                        Results of automated retinal image analysis for detection of diabetic
                                                                                                        retinopathy from the Nakuru study, Kenya. PLoS One 2015; 10: e0139148.
               Copyright © 2019 The Author(s). Published by Elsevier Ltd. This is an Open
                                                                                                   10   Bellamy RKE, Dey K, Hind M, et al. AI Fairness 360: an extensible toolkit for
               Access article under the CC BY 4.0 license.
                                                                                                        detecting, understanding, and mitigating unwanted algorithmic bias. arXiv
               1    Flinders P, Alexander M, Patel JV. Diabetes in sub-Saharan Africa:                  2018; published online Oct 3. 1810.01943v1 (preprint).
                    an economic and public health emergency. Int J Clin Pract 2013; 67: 1074–75.
               2    Poore S, Foster A, Zondervan M, Blanchet, K. Planning and developing
                    services for diabetic retinopathy in sub-Saharan Africa.
                    Int J Health Policy Manag 2015; 4: 19–28.




e7                                                                                                                           www.thelancet.com/digital-health Vol 1 May 2019
