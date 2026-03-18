                                                                                                                                                                This is an open access article published under an ACS AuthorChoice License, which permits
                                                                                                                                                                copying and redistribution of the article or any adaptations for non-commercial purposes.




                                                                                                          pubs.acs.org/jcim                                                                                                                                        Article



                                                                                                          ZINC20A Free Ultralarge-Scale Chemical Database for Ligand
                                                                                                          Discovery
                                                                                                          John J. Irwin,* Khanh G. Tang, Jennifer Young, Chinzorig Dandarchuluun, Benjamin R. Wong,
                                                                                                          Munkhzul Khurelbaatar, Yurii S. Moroz, John Mayﬁeld, and Roger A. Sayle
                                                                                                                Cite This: J. Chem. Inf. Model. 2020, 60, 6065−6073                             Read Online


                                                                                                          ACCESS                        Metrics & More                            Article Recommendations                      *
                                                                                                                                                                                                                               sı Supporting Information




               Downloaded via 45.128.121.112 on March 16, 2026 at 03:08:00 (UTC).
                                                                                                          ABSTRACT: Identifying and purchasing new small molecules to test in
                                                                                                          biological assays are enabling for ligand discovery, but as purchasable chemical
                                                                                                          space continues to grow into the tens of billions based on inexpensive make-on-
                                                                                                          demand compounds, simply searching this space becomes a major challenge. We
                                                                                                          have therefore developed ZINC20, a new version of ZINC with two major new
                                                                                                          features: billions of new molecules and new methods to search them. As a fully
                                                                                                          enumerated database, ZINC can be searched precisely using explicit atomic-level
                                                                                                          graph-based methods, such as SmallWorld for similarity and Arthor for pattern
                                                                                                          and substructure search, as well as 3D methods such as docking. Analysis of the
                                                                                                          new make-on-demand compound sets by these and related tools reveals startling
                                                                                                          features. For instance, over 97% of the core Bemis−Murcko scaﬀolds in make-
                                                                                                          on-demand libraries are unavailable from “in-stock” collections. Correspond-
                                                                                                          ingly, the number of new Bemis−Murcko scaﬀolds is rising almost as a linear
                                                                                                          fraction of the elaborated molecules. Thus, an 88-fold increase in the number of
                                                                                                          molecules in the make-on-demand versus the in-stock sets is built upon a 16-fold increase in the number of Bemis−Murcko scaﬀolds.
                                                                                                          The make-on-demand library is also more structurally diverse than physical libraries, with a massive increase in disc- and sphere-like




See https://pubs.acs.org/sharingguidelines for options on how to legitimately share published articles.
                                                                                                          shaped molecules. The new system is freely available at zinc20.docking.org.


                                                                                                          ■    INTRODUCTION
                                                                                                          Commercially accessible libraries enable new research because
                                                                                                                                                                                           A key beneﬁt of make-on-demand libraries is that
                                                                                                                                                                                         compounds contained in them are both new to the planet
                                                                                                          they allow rapid and inexpensive exploration of chemical space.                and can be readily accessed. These never-been-made
                                                                                                          Unfortunately, as the libraries have grown into the billions of                compounds can usually be reliably synthesized because the
                                                                                                          molecules, traditional search and representation methods have                  building blocks are on the shelf, the parallel synthetic methods
                                                                                                          become unwieldy. For instance, a similarity search at ECFP4                    are robust, and the viability of synthesis has been predicted in
                                                                                                          Tanimoto 40% to ﬁnd analogs using precalculated and indexed                    advance based on data from analogous prior reactions. As a
                                                                                                          ECFP4 512-bit ﬁngerprints stored in a Postgres database took                   result, synthesis-on-demand compounds now make up over
                                                                                                          generally under 20 s to search 100 million molecules on our                    99.9% of the world’s catalog molecules. We have experienced
                                                                                                          64-core computer. The same calculation often took over 3 min                   synthesis fulﬁllment rates of over 85% from these libraries in
                                                                                                          for 1 billion molecules. A key problem of similarity search is                 over a dozen projects, which is about the same success rate as
                                                                                                          that to ﬁnd the most similar molecules, the entire database                    for supposedly in-stock compounds.1,2
                                                                                                                                                                                           ZINC is a publicly available database that aggregates
                                                                                                          must be consulted to be sure one has found the most similar.
                                                                                                                                                                                         commercially available and annotated compounds.3−5 ZINC
                                                                                                          An incomplete scan could provide misleading results if the
                                                                                                                                                                                         provides downloadable 2D and 3D versions as well as a website
                                                                                                          most similar molecules were near the end of the database.
                                                                                                                                                                                         that enables rapid molecule lookup and analog search. ZINC
                                                                                                          Whereas the number of in-stock compounds worldwidenow
                                                                                                                                                                                         has grown from fewer than 1 million compounds in 2005 to
                                                                                                          around 14 milliongrows only a few percent each year, make-
                                                                                                                                                                                         nearly 2 billion now. Its design has changed over time to
                                                                                                          on-demand libraries are growing almost exponentially and may
                                                                                                          be bounded only by our ability to construct and represent
                                                                                                          them computationally; even now, over 1010 are notionally                       Received: June 15, 2020
                                                                                                          available, with some private commercial collections larger still.              Published: October 29, 2020
                                                                                                          It is perhaps only a few years until the number of readily
                                                                                                          available commercial compounds will reach 1011 to 1012
                                                                                                          molecules. New approaches are urgently needed to search
                                                                                                          this space.

                                                                                                                                               © 2020 American Chemical Society                                                     https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                                                                                  6065                                                J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                           pubs.acs.org/jcim                                       Article

respond to the needs of the ﬁeld, the growth of purchasable
chemical space, and developments in software and hardware.
The ZINC website is used by thousands of investigators each
month, and many terabytes of data are downloaded each week
as can be seen from the usage statistics accessible via the
“About” menu followed by “usage” in the top right corner of
every ZINC page.
   In addition to its original focus on molecular docking,3 an
important application of ZINC is analog-by-catalog (ABC), a
pragmatic approach based on the molecular similarity
principle6,7 to identify similar compounds with which
structure−activity relationships can be explored. Many
investigators ﬁnd it helpful to search for analogs in real time,
where “what if” questions about compound availability may be
explored.
   Real-time and nonreal-time search are qualitatively diﬀerent,
although there is no clear single line that separates them.                Figure 1. Feature trees capture pharmacophores in a “fuzzy” fashion
Search in real time provides results rapidly enough that the               that cannot distinguish atomic-level details. By contrast, searches in
investigator remains focused on the question at hand, and thus             SmallWorld and Arthor are atomic and can match precise atom
a kind of conversation between the scientist and the database              patterns, allowing for ﬁner discrimination at scale.
can be said to take place. In nonreal-time search, the user
moves on to other things and must return and remember what                 Searching fully enumerated structures also allows interrogation
she was thinking when she asked the query. While individuals               of the entire molecule. Approaches such as feature trees do not
vary, our own experience is that searches that reliably return             allow substructure searches or pattern matching, as widely
results in under 1 min are real time and engaging while                    implemented in SMARTS,9 for instance. Explicitly enumerated
searches that take over 3 min tend to lose the immediate                   databases also allow each molecule to be interrogated for
attention of the investigator and are not real time. Calculations          synthetic accessibility because only accessible molecules are
that take between 1 and 3 min are borderline and will depend               enumerated, while in building block space there remains some
on the concentration of the scientist, so we call them near-real           doubt that all the implied molecules are accessible. Finally, for
time here. To be most useful, search should be in real time or             atomic resolution screens, as in molecular docking, the
occasionally near-real time. As the libraries have grown,                  molecules must be fully enumerated in three dimensions.
methods that could search 100 million molecules reliably for                  In this work, we focus on three distinct kinds of searches:
similarity in real time, generally under 20 s, became near-real            (A) whole-molecule search in which molecules that most
time taking from 1 to 3 min as ZINC grew toward a billion                  resemble the entire query are prioritized, (B) substructure
molecules and then became nonreal time, taking over 3 min, at              search in which the molecules that contain the entire query
the current size heading toward two billion molecules. For                 molecule are identiﬁed, and (C) pattern search in which
substructure and pattern searches, the problem was even                    molecules containing speciﬁed molecular pattern(s) are
worse. Even at 100 million molecules, substructure and pattern             selected. These represent the three most common atomic-
searches often failed to complete in under 3 min. The problem              level searches we are aware of. Substructure and pattern
became steadily worse as the database grew to and beyond one               searches have one big advantage over similarity searches: they
billion molecules.                                                         do not need to complete to give correct and useful results. For
   One approach to this problem avoids full database                       similarity, the question is almost always, what are the most
enumeration entirely by instead searching in building-block                similar molecules, and thus the entire database must be
space using feature trees.8 This approach scales well, searching           consulted. For substructure and pattern searches, this is not the
only the building blocks and not the enumerated compounds                  case. Molecules either have the substructure or match the
and approximating pharmacophores (“feature trees”) rather                  pattern, or they do not, so any subset of the database that can
than searching at the atomic level. While the searches are only            be screened provides useful and correct, if incomplete
near-real time, reportedly taking several minutes to search 1010           information. Pattern searches can be particularly useful on
implied molecules on a desktop computer, this approach                     building block databases to identify functional group
searches 10 times as many molecules as we could search using               combinations for library enumeration.
precomputed ﬁngerprints in the same time on our server.                       Fingerprint-based search methods vary in detail but scale
Moreover, because it scales with the number of building blocks             roughly linearly in the number of molecules. In our hands, all
and not with the size of the enumerated database, this                     ﬁngerprint-based methods are challenging to use for providing
approach is likely to remain competitive as the implied size of            real-time public search of over one billion molecules. Radical
purchasable chemical space grows to 1011, 1012, and beyond.8               new nonﬁngerprint-based approaches oﬀer the hope that real-
Notwithstanding these advantages of speed, fully enumerated                time search may remain viable for several more orders of
chemical databases retain important advantages. The mole-                  magnitude of library growth.
cules can be interrogated more precisely at the atomic level                  Here, we investigate how the growth of the ZINC library,
versus the more approximate pharmacophore represented by                   largely driven by the virtual make-on-demand libraries, has
feature trees. (Figure 1) For instance, searching building blocks          aﬀected the compounds, chemotypes, and Bemis−Murcko
at the atomic level for protein kinase hinge binders can match a           scaﬀolds (hereafter “scaﬀolds”) readily available to the
speciﬁc pattern of hydrogen bond acceptors and donors,                     community. We then turn to investigating how this large
whereas approximate feature-based methods often cannot.                    new chemical space may be eﬃciently searched, overcoming
                                                                    6066                                        https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                  J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                                pubs.acs.org/jcim                                        Article

the liabilities that have made traditional atom-resolution search
methods outdated for the growing libraries. Three distinct
types of searches are investigated: the whole-molecule
similarity search, substructure searches, and chemotype pattern
searches. We will argue that the advent of the “make-on-
demand” libraries has dramatically expanded not only the
number of new molecules readily accessible to the community,
but also the diversity of accessible compounds. The new tools
described here are made freely available via https://zinc20.
docking.org, https://sw.docking.org, https://arthor.docking.
org, and https://cartblanche.docking.org and their http
cognates.

■    RESULTS
   New Content of the ZINC Library. ZINC continues to
grow in size with ZINC20 now including 1.4 billion
compounds, 1.3 billion of which are purchasable, sourced                       Figure 2. Scaﬀold diversity of “in-stock” and “on-demand” catalogs.
from 310 catalogs from 150 companies. Over 90% of catalogs                     Comparison of the number of scaﬀolds in bins of molecules per
are refreshed every 90 days, and over 90% of compounds have                    scaﬀold. Histogram tops shown. Log/log scale. Thus, there are 95 on-
been veriﬁed as purchasable within the last three months (our                  demand scaﬀolds having 10,000 examples in the database (bottom
90/90/90 rule). Additional databases of molecules not yet                      right) and about 4.7 million that have only a single representative (top
added to ZINC, totaling more than 1010 molecules, may also                     left).
be searched, as described below.
   As a resource for lead discovery, ZINC has in the past
prioritized screening compounds that follow the rule-of-4                      over 534,000 molecules that are found in unique scaﬀolds, and
(Ro4): thus, molecular weight less than 400 g/mol and                          by the time there are 10 molecules per scaﬀold, the number of
calculated logP less than 4. Recently, we have seen an                         scaﬀolds has dropped to 33,542, about a 16-fold drop (light
increasing number of targets for which Ro4 molecules are too                   green squares shown in Figure 2A). Indeed, the two libraries
small or insuﬃciently lipophilic, and correspondingly, we have                 are roughly proportional in the ratio of compounds to scaﬀolds
begun to load more Ro5 molecules. Of the 736 million lead-                     throughout their distributions with the ZINC “in stock” simply
like (Ro4) molecules in ZINC, 509 million are available for                    being 15-fold larger. This increase in size largely explains the
download in 3D ready for docking.                                              longer tail of the “in-stock” library, where a relatively small
   We wondered how the diversity of the make-on-demand                         number of scaﬀolds have several thousands of compounds
library compares to that of molecules in physical screening                    within them. For all three physical collections (“in-stock”,
decks. To investigate this, we compared the ZINC make-on-                      SMDC, and MLSMR), the rate of change of cluster sizes going
demand library, most of which is from the Enamine REAL                         from smallest to largest scaﬀolds is about the same.
collection,10 with several publicly available physical libraries,              Intriguingly, the distribution appears broader in the make-on-
including the Molecular Libraries Small Molecule Repository                    demand library. Despite being 100-fold larger than the ZINC
of the NIH (MLSMR),11 the Small Molecule Discovery Center                      “in-stock” collection, for instance, there are only 10-fold more
library UCSF (SMDC),12 an academic high throughput                             scaﬀolds that contain only 1 molecule, and by the time, one
screening center, and the “in-stock” Ro4 compounds in                          reaches 10 molecules per scaﬀold, the number of scaﬀolds has
ZINC5 (Table 1). To quantify the topological diversity of                      only fallen by 3.75-fold, not 19-fold. The slower rate of decline
                                                                               in scaﬀolds per number of molecules within them holds
Table 1. In-Stock and Make-on-Demand Catalogs                                  throughout the distribution, further extending the long tail.
                                                                               While it is certainly true that the rise of the number of scaﬀolds
  catalog name   physical?    Number                 website
                                                                               has not kept up with the rise of compounds and that the ratio
ZINC Ro4 in-       yes       6,060,000     https://zinc15.docking.org          of scaﬀolds to compounds in the physical libraries is higher
 stock
SMDC               yes       690,125       https://smdc.ucsf.edu
                                                                               than that in the “make-on-demand” library, the number of
MLSMR              yes       406,098       https://pubchem.ncbi.nlm.
                                                                               scaﬀolds in the “make-on-demand” library is surprisingly high.
                                             nih.gov/source/MLSMR              For instance, while the number of molecules is 88-fold higher
ZINC Ro4           no        515,000,000   https://zinc15.docking.org          in the “make-on-demand” than in the “in-stock” library (Table
 make-on-                                                                      1), the scaﬀolds in the former have also risen by 16-fold versus
 demand
                                                                               the latter. These numbers reﬂect on the frequent ability to ﬁnd
                                                                               analogs around a Bemis−Murcko scaﬀold within the “make-
the molecules within each library, we calculated Bemis−                        on-demand” library. This observation is consistent with the
Murcko scaﬀolds13 for all molecules and plotted the number of                  parallel chemistry used to generate the libraries. It is also
compounds within each scaﬀold (Figure 2). For instance, the                    consistent with the high relative diversity of the collection and
MLSMR contains just over 405,000 of which almost 53,000                        the lack of dominance of most scaﬀolds. The most over-
contain a unique scaﬀold, with no other analogs containing the                 represented scaﬀolds are generally also the small and simple
same scaﬀold (leftmost yellow dot shown in Figure 2C). By the                  ones, such as phenyl (3.5 M compounds), pyridine (2.8 M
time there are 10 molecules per scaﬀold, the number of                         compounds), and cyclohexyl (1.7 M compounds), reﬂecting a
scaﬀolds has fallen to 3504, a 15-fold drop. In the six million                weakness in using Bemis−Murcko scaﬀolds as a classiﬁer for
molecule ZINC “in-stock” collection, meanwhile, there are                      these ultrasmall scaﬀolds.
                                                                        6067                                          https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                        J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                              pubs.acs.org/jcim                                           Article




Figure 3. Molecular shape distribution. NPMI analysis. Two principle-component magnitude ratios are plotted, npr1 (x-axis) and npr2 (y-axis)
(see the Methods section). Rod-shaped molecules appear in the top left of graph, disc-shaped in the bottom middle, and sphere in the top right The
heatmaps are colored by the number of molecules in each of 500,000 pixels. (A) ZINC in-stock Ro4, (B) MLSMR, and (C) SMDC. (D) ZINC
Ro4 make-on-demand.

Table 2. Scaﬀolds in Physical and Make-on-Demand Libraries
              number of      number of Bemis−      number of scaﬀolds in library   number of scaﬀolds in library NOT          percent of scaﬀolds in on-
  library     molecules       Murcko scaﬀolds          AND on-demand                      IN on-demand (%)                     demand NOT in library
MLSMR        406,098             108,178                     25,822                            82,356                                     99.9%
SMDC         690,125             136,862                     34,234                            102,628                                    99.8%
In-stock-    6,136,700           1,263,063                   495,474                           767,589                                    97.5%
  Ro4.0
In-stock-    3,546,040           744,796                     400,574                           344,222                                    97.9%
  Ro3.5
On-          531,645,834         19,590,914                                                                                               0%
  Demand

   Another approach to assess library diversity is to compare                 demand chemical space (Table 2). Overall, the number of
the shapes of molecules.14 This method uses normalized ratios                 molecules in the make-on-demand libraries is massive − about
of principle moments of inertia (NPMI) to classify shape with                 a thousand times bigger than the physical libraries MLSMR
extreme values characterized as a rod (1D, top left), disc (2D,               and SMDC and about 100 times bigger than all the molecules
bottom middle), and sphere (3D, top right). Our calculated                    in stock anywhere in the world. The physical libraries are
results show that the make-on-demand molecules cover                          expensive to create and can only grow slowly, while the make-
important areas of this space that are historically under-                    on-demand libraries are growing rapidly, further re-enforcing
represented in physical decks, such as the space in the direction             these trends.
of sphere-like (top right corner) (Figure 3). For reference,                     New Tools. ZINC is not only a repository for accessible
benzene is disc shaped (npr1 = 0.5, npr2 = 0.5), adamantane is                molecules and their physical representations (as are widely
sphere-like (npr1 = 1, npr2 = 1), and Gleevec is rod-like (npr1               used in docking, for instance) but also a suite of tools for
= 0, npr2 = 1).                                                               searching those molecules. An important use of ZINC tools is
   We can also ask how much of the make-on-demand library is                  to ﬁnd analogs of a biologically active molecule, perhaps found
not represented in the three diﬀerent physical libraries, by                  from a library screen. This is often called ABC and has the
determining the number of scaﬀolds of the make-on-demand                      advantage of rapid synthesis and testing at relatively low cost.
libraries missing in physical decks. Almost all of the make-on-               Previous methods for analog searching, based on stored
demand molecules have no representation in physical libraries                 ﬁngerprints in Postgres/RDKit,5 began to suﬀer in speed-of-
at the scaﬀold level demonstrating the novelty of the make-on-                search as ZINC grew, owing to the roughly linear scaling of
                                                                       6068                                            https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                         J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                              pubs.acs.org/jcim                                       Article




Figure 4. SmallWorld indexes the topological space of organic molecules into anonymous graphs. Extended ﬁgure legend. In this ideographic
representation (map) of chemical space, vertices of this graph are labeled with molecular graphs. Each graph is connected to its neighbors by
elementary steps in graph-edit-distance space, such as add a terminal atom (tup), delete a terminal atom (tdn), open a ring (rup), close a ring
(rdn), insert a linker atom (lup), and delete a linker atom (ldn).




Figure 5. SmallWorld for whole-molecule similarity in ZINC. Left, the ZINC interface that now routes similarity searches to SmallWorld. A new
popup selector now also allows the selection by the purchasability subset and/or building blocks. Right, the SmallWorld interface at sw.docking.org.
The subset of ZINC to search is selected from the DataSet popup (middle left).

enumerated ﬁngerprints. The speed declines further still when                 preindex anonymous graphs of all possible molecules that are
the ﬁngerprint indexes can no longer ﬁt in the computer                       speciﬁcally enumerated. Searching a database indexed in this
memory and often get swapped out to disk, which we                            way involves simply looking up the anonymized graph of the
estimated started becoming frequent after ZINC reached 1.2                    target molecule followed by taking small steps in graph-edit-
billion SMILES. To identify a method that could better scale
                                                                              distance space to traverse the preindexed map (Figure 4). As a
to the growing on-demand libraries, we implemented two fast-
search methods with diﬀerent search algorithms, SmallWorld                    result, SmallWorld search time grows in sublinear time, almost
and Arthor.                                                                   independent of the number of molecules searched, given a
   SmallWorld is a graph-edit distance and maximum common                     suﬃciently large and fast disk to hold the index. In a database
subgraph (MCS) method. One of its key innovations is to                       of 166 billion molecules, for instance, the most similar
                                                                       6069                                        https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                     J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                            pubs.acs.org/jcim                                     Article

Box 1                                                                        molecules are often found in under a second. For rarer, more
                                                                             speciﬁc patterns that occur up to a few thousand times, Arthor
Purchasability in ZINC                                                       easily searches 1.4 billion molecules in a second or two. It is
                                                                             molecules or patterns of intermediate frequency that present a
        ZINC organizes catalogs and the compounds they                       challenge to a real-time service. In our hands, Arthor generally
        contain into six purchasability levels, three in stock, one          completes searching 1.4 billion or hits the 10,000-molecule cap
        make-on-demand, one boutique, and one “annotated”,                   within at most 10−20 s in the worst cases. This has allowed us
        that is, not for sale.                                               to support a freely accessible public interface to Arthor, both
        Premier − these are compounds from the most                          standalone and via ZINC. We intend to oﬀer a comprehensive
        responsive and most reliable vendors. Most of these                  asynchronous search feature of larger databases, which allows
        compounds are also well priced at around $100 or less.               more results in the near future. For now, those who are
        In-stock − These are compounds where prices are often                interested in how many of the 1.4 billion molecules of ZINC
        higher than premier or are unknown.                                  contain a phenyl ring should download the database to their
        Agent − These are compounds available via resellers                  home computer and search it there.
        that do not make the compounds.                                         To investigate SmallWorld analog searches of the make-on-
        On-demand. These are compounds that are often well                   demand library, we exported molecules as SMILES for both
        priced often near $100, generally less than $200 each.               building blocks and screening compounds, organized by
        Compounds are not in stock but are synthesized on                    purchasability (see Box 1). We found that analogs of molecules
        request, generally requiring around six weeks from                   having thousands of analogs among the 515 million (and also
        order to delivery and with − in our experience − an                  bigger multibillion-size datasets) were fast, with ﬁrst results
        85% delivery success rate.                                           typically appearing within seconds. Thousands of analogs −
        Boutique − These are compounds that are advertised                   essentially all analogs we would usually be interested in −
        for sale. Absent further information, we either have little          would usually appear within 15 s and often much faster. This is
        experience with the vendor, or suspect that the                      a radical and profound improvement over any ﬁngerprint-
        compounds are expensive, or both. We generally do                    based methods we are aware of. Conversely, using the older
        not dock boutique compounds, but we will consider                    ECFP4-ﬁngerprint method, where the ﬁngerprint is stored and
        them during analog searches.                                         indexed inside Postgres, searching for the most similar 100
        Annotated (Not-for-sale) − These are compounds                       analogs almost always takes more than 3 min to search 1.4
        such as in ChEMBL, DrugBank, or other annotated                      billion molecules. In analog searches for over 1000 molecules,
        collections, where the compounds are reported to have                each with over 100 analogs, SmallWorld searches on average
        biological activity but do not exist in any current                  took 2 s to ﬁnd the ﬁrst 100 analogs.
        commercial catalog according to information available                   Accordingly, we built a software interface to perform
        to us.                                                               similarity searches using SmallWorld from ZINC (Figure 5).
        We assign purchasability based on our own purchasing                 From https://zinc20.docking.org, the user selects “Substances”
        experience, prices when available, and based on tips                 from the menu bar at the top of the page (Figure 5, left panel).
        from helpful colleagues. Compounds are assigned the                  On the left-hand side of the page, the bait molecules may be
        highest purchasability based on their current catalog                drawn or SMILES pasted into the “Search using one” ﬁeld.
        membership. We revise purchasability continually based               The results are displayed as previously in ZINC15.5
        on information we receive. Please contact us if you have             Alternatively, the user can go directly to https://sw.docking.
        information to share that will help us improve ZINC.                 org and search from there (Figure 5, right panel). Here, the
                                                                             subsets of ZINC to search are selected from the DataSet
                                                                             popup, which includes some datasets such as WuXi GalaXi and
molecules were identiﬁed consistently within one or 2 s on our               Mcule Ultimate that are not yet fully loaded into ZINC.
computers.                                                                   Dataset names contain the date they were prepared and the
  A second approach, Arthor,15 uses a compact persistent                     approximate number of molecules. Other parameters for
binary representation of molecules and a customized pattern                  controlling the search are available (left in the panel). Two
matcher based on the SMARTS language to operate on it.                       Tanimoto similarities based on legacy ﬁngerprints, ECFP4, and
Given a minimum of 128 GB of computer memory, Arthor can                     Daylight are calculated and displayed for historical comparison
search over 1 billion molecules for substructure or chemotype                to graph-edit distances and may be used to sort the results.
patterns in around one or 2 s on modern commodity                               Two widely used variations of analog searching are
computers (see the Supporting information). Unlike Small-                    substructure searches and chemotype pattern matching,
World, Arthor remains roughly linear in performance with                     which allow investigators to specify “wildcard” atom types,
database growth, but it is the fastest method we have yet found              functional group combinations, and much more. As with
for atom-level substructure and pattern searches. Arthor can be              ﬁngerprint-based analog searches, substructure and chemotype
scaled over an array of several computers using the                          pattern searches in ZINC15/RDKit became increasingly
RoundTable algorithm to allow rapid search of billions and                   challenging with the advent of the ultralarge libraries.
even tens of billions of molecules. Whereas Arthor does                         Substructure and pattern searches do not need to complete
support whole-molecule similarity search, we have chosen to                  to produce useful and correct, if incomplete, results, because
use SmallWorld for whole-molecule similarity because of its                  both search types are answering yes/no questions to whether
speed, relying on Arthor for substructure and pattern searches               molecules contain the substructure or pattern. Accordingly, we
where it excels. To make the public search pragmatic, we cap                 have limited Arthor results to the ﬁrst 10,000 molecules. Our
Arthor searches at 10,000 molecules. For common patterns,                    public version of Arthor is capable of ﬁnding molecules
such as phenyl and cyclohexyl, for instance, the ﬁrst 10,000                 containing a given substructure or pattern, but if there are
                                                                      6070                                     https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                 J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling                                          pubs.acs.org/jcim                                      Article




Figure 6. Arthor for substructure and SMARTS chemotype pattern matching in ZINC. Left, substructure search. Right, SMARTS search for
aliphatic boronic acid or ester plus an aromatic carboxylate in the same molecule.

more than 10,000 matches in the database the results will be               while registration enables additional beneﬁts such as multiple
incomplete. When we have more computers online dedicated                   and persistent shopping carts. Additionally, there are databases
for Arthor we may revise this limit upward. Our goal is to                 that cannot be made public because of fears of contaminating
provide a useful public service in a pragmatic fashion.                    chemical space for patenting. Access to these additional
   To integrate Arthor natively into ZINC searches, indexes                resources is available on request to chemistry4biology@gmail.
were created on statically exported subsets of ZINC as well as             com, including the Enamine REAL Space On-Demand 13.5
databases of Enamine, Mcule, and WuXi that have not yet been               Billion molecule set. Cartblanche and these bigger libraries are
incorporated into ZINC. New software was written to combine                continuing to evolve and are being made available now as is in
the results of an Arthor search with other search constraints in           the hope that they will be useful.

                                                                           ■
ZINC. A new interface was written to allow investigators to
access the Arthor tool from ZINC, selecting the substructure                    DISCUSSION
or the SMARTS patterns options from the popup (Figure 6,
left panel). To search by substructure or SMARTS patterns,                 Four themes emerge from this work. First, purchasable
investigators browse to https://zinc20.docking.org and click               chemical space and the ZINC database that organizes it has
on the “Substance” in the menu bar at the top. To search by                become so big that new technologies are needed for real-time
substructure, a substructure is entered in the drawing tool                search. As purchasable chemical space continues to grow in the
(Figure 6, left). To search by a chemotype pattern, a SMARTS               coming years, this engineering challenge will continue. Second,
pattern is typed in the input ﬁeld. Optionally, investigators can          ZINC contains many new scaﬀolds and many molecules that
select the subsets to search from the second popup (Figure 6,              are new to the planet, far exceeding what is available in physical
left, bottom panel). Some results should appear within a                   public libraries. The scale and diversity of what can simply be
minute. ZINC may also be searched using the Arthor tool                    searched and purchased are an opportunity for research. Third,
directly at https://arthor.docking.org (Figure 6). To search               because it is fully enumerated, ZINC can be searched precisely
using substructure (left panel), the user selects Substructure,            using explicit atomic-level graph-based methods, such as
selects the database subset to use, and then draws the molecule            SmallWorld, pattern, and substructure methods such as Arthor
or pastes in the SMILES. To search using chemotype patterns,               as well as 3D methods such as docking. The new tools
the user selects SMARTS and enters the SMARTS pattern. In                  presented here allow ZINC to be searched rapidly, often in real
each case, results appear on the right. Clicking on the ZINC               time. The whole-molecule search in SmallWorld should
number in the right panel opens the ZINC database for that                 continue to work in real time for several further orders of
molecule is a separate browser window. Clicking on the                     magnitude of library growth, albeit with considerable eﬀort to
download button (top right of the page) downloads results in a             curate and support the service. Finally, ZINC and the other
spreadsheet-compatible format. Both the SmallWorld and the                 tools described here are freely available to everyone via zinc20.
Arthor standalone interfaces were developed by NextMove                    docking.org and other docking.org websites.
Software. Arthor is also capable of running similarity searches,             Purchasable chemical space has grown so much and so
but we do not currently use this feature because SmallWorld is             rapidly that public tools that could easily handle all of the
always faster and complete for the closest analogs.                        purchasable chemical space ﬁve years ago are no longer fast
   Looking to the future, we have also created a new interface,            enough to support real-time search. This growth is an exciting
Cartblanche.docking.org, that combines SmallWorld and                      opportunity for investigators seeking chemical novelty, but a
Arthor searches into a single interface. Cartblanche is designed           big challenge for those implementing tools that are easy to use.
to make ﬁnding and purchasing molecules easier - a lightweight             Fortunately, radically new technology in the form of
yet powerful chemical search tool. Cartblanche uses a shopping             SmallWorld and Arthor with the Roundtable algorithm has
cart metaphor to allow the user to save molecules, curate lists            provided us with a mechanism to continue to oﬀer free public
(“carts”), assign estimated prices, and prepare an order for               search of public chemical libraries using fully enumerated
sending to vendors. Cartblanche may be used anonymously                    databases.
                                                                    6071                                      https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling

                                                                            ■
                                                                                       pubs.acs.org/jcim                                    Article

   As chemical space has grown so has its scaﬀold and shape                     METHODS
diversity. For 88 times as many compounds as those in the
                                                                            We used RDKit version 2018_03, OpenBabel version 2.3.2,
make-on-demand library as those molecules that are in stock,
                                                                            and Molinspiration version 2015. We use Postgres 12.0 for the
the number of Bemis−Murcko scaﬀolds in the libraries has
                                                                            database to host ZINC and Centos7 operating systems.
grown 16-fold. The novelty of the screening compounds is
                                                                               Our public SmallWorld (version 4.0.1) is hosted on a
largely because of the novelty of the building blocks that have
                                                                            computer with 16 Intel Xeon E5-2623 v4 running at 2.60 GHz
simply not been previously accessible for enumerating libraries.
The structural diversity is also broadly based, as quantiﬁed by             and 64 GB of RAM. The anonymous index is stored on a 114
the inertial ratios shown in the rod/disk/sphere plots. The                 TB SSD disk array formatted with ZFS z2. Indexes are
coverage of this space by make-on-demand compounds is far                   prepared and stored on a second 114 TB disk array formatted
denser and broader. There is far more chemical matter in the                in the same way. The private SmallWorld instance is currently
region tending toward sphere-like than is available in any                  hosted on the same computer.
physical decks, which are notoriously biased toward ﬁrst rod-                  Smallworld uses a map of anonymous graphs for indexing,
like and secondarily disc-like. Together, the chemical diversity,           which is currently 42 TB, dated March 2020. It should be
scaﬀold diversity, and shape diversity of the make-on-demand                stored on as fast disk as can be aﬀorded (we currently use
libraries have a diversity that far exceeds public physical                 SSD). The database indexes are 13−14 million molecules per
libraries, and likely private ones as well as 97% of scaﬀolds in            GB. Thus 13.5 TB takes about 1 TB. The database can be
make-on-demand libraries have no representative in physical                 prepared in chunks of 500 M molecules each and then merged
libraries.                                                                  and sorted to build the ﬁnal index.
   Purchasable chemical space can be searched quickly and                      Our public Arthor server (Version 3.3) is hosted on a
precisely at the atomic level. Of the three distinct types of               heterogeneous set of eight computers, each with a minimum of
search, whole-molecular similarity has the greatest ability to              128 GB of memory, a minimum of 7.6 TB of SSD disk, and
scale, owing to the SmallWorld algorithm. Chemotype pattern                 between 80 and 128 cores. Arthor works best with lots of
searches are particularly useful for building blocks, where the             memory, because the indexes are best accessed when memory
presence of distinct functional groups and scaﬀolds can be used             cached.
to ﬁnd reagents for library building or synthesis, including for               Arthor uses two kinds of index, one for similarity search,
DNA encoded libraries. At the scale of current building block               which we do not support here, and the other for both
collections, even the most complex Arthor searches take only a              substructure and pattern (SMARTS) searches. The sub-
few seconds.                                                                structure/pattern indexes index seven−nine million molecules
   Several caveats merit mention. All of these databases are                per GB. Thus, 1.7 TB of disk is required to index 13.5 billion
moving targets. Every month, over 20,000 make-on-demand                     molecules. For larger databases (> two billion molecules) we
compounds become in stock, that is, they are synthesized, and               create Arthor indexes of 500 million molecules each and split
perhaps a quarter as many in stock become depleted − sold                   them across as many computers as possible, each with as much
out. Make-on-demand libraries grow and shrink far more                      memory as possible but never less than 128 GB.
rapidly. We have seen 109 new molecules appear in a single                     ZINC20 is hosted on an array of computers. The database
month, and it is common to see hundreds of millions of make-                itself is on a computer with 32 Intel Xeon Gold 5222 CPUs
on-demand compounds reclassiﬁed as unavailable at modest                    running at 3.80GHz. The Postgres database resides on a 114
parallel synthesis prices as vendors gain experience and learn
                                                                            TB SSD disk array formatted with ZFS z2. This machine has
they are not as easy to make as once believed. The new tools,
                                                                            1.5 TB of RAM expandable to 3.0 TB.
inevitably, also have limitations. For all of its advantages, the
                                                                               The web server runs on two computers each with 80 cores of
search time with Arthor scales roughly linearly with the
                                                                            Intel Xeon Gold 6138 CPUs at 2.00GHz. One of these has 400
database size for substructure and chemotype pattern searches.
Eventually the almost unbounded growth in accessible                        GB of RAM, the other 128 GB of RAM. Database curation and
chemical space will pose a problem, as an order of magnitude                loading are performed on our private cluster of approximately
more molecules will require an order of magnitude more                      1000 cores.
memory and/or cpus, and that will rapidly become limiting. A                   The public version of the Small Molecule Discovery Center
SmallWorld-like algorithm for substructure and pattern                      collection was sourced as SMILES by request. The MLSMR
matching with sublinear scaling would be hugely enabling for                was downloaded from PubChem on September 1, 2019. The
the ﬁeld. The hardware needed to run the services described in              Enamine collection and the WuXi GalaXi and Mcule Ultimate
this work cost hundreds of thousands of dollars and require                 collections were made available by agreement with the
hundreds of person-hours monthly simply to maintain with                    suppliers.
current information.                                                           The NPMI for the rod/disc/sphere plots were calculated
   Notwithstanding these caveats, new free tools are available              using RDKit using the following commands.
now. ZINC supports whole-molecule similarity search with                       mol = C.AddHs(mol).
SmallWorld using graph-edit-distance search, annotated with                    AllChem.EmbedMolecule(mol, useExpTorsionAnglePrefs =
traditional ECFP4 and Daylight Tanimoto similarity values                   True, useBasicKnowledge = True).
calculated. Substructure search is supported by Arthor, as is full             npr1 = round(CD.CalcNPR1(mol), 4).
chemotype pattern search using SMARTS. These new tools                         npr2 = round(CD.CalcNPR2(mol), 4).
may be suﬃcient to allow molecular searches to scale with the                  Bemis−Murcko scaﬀolds were calculated using the mib
explosion of compounds in ZINC, at least for the next several               toolkit by Molinspiration (molinspiration.com). Histograms
years. As ZINC grows beyond 10 billion molecules toward 100                 were prepared using python scripts, Jupyter notebooks, and
billion and beyond, newer approaches may be considered.                     Microsoft Excel.
                                                                     6072                                    https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                               J. Chem. Inf. Model. 2020, 60, 6065−6073
Journal of Chemical Information and Modeling

■
                                                                                          pubs.acs.org/jcim                                         Article

    ASSOCIATED CONTENT                                                       lab of J-L Reymond for access to GDB17 which helped us test
*
sı Supporting Information                                                    SmallWorld at the 166 billion-molecule scale. We thank
The Supporting Information is available free of charge at                    members of the Shoichet Lab for testing the software and for
https://pubs.acs.org/doi/10.1021/acs.jcim.0c00675.                           timely feedback. We thank Tia Tummino and Elissa Fink for
                                                                             reading the manuscript. We thank the thoughtful reviewers at
      The performance section from the Arthor 3.2 User                       JCIM for kind feedback that helped improve the manuscript in
      Manual benchmarking Arthor performance on a variety                    many ways.

                                                                             ■
      of hardware. These are all available in the supporting
      information at ACS.org free of charge in a tar.gz ﬁle and                   REFERENCES
      on our wiki, wiki.docking.org/index.php/ZINC20                           (1) Lyu, J.; Wang, S.; Balius, T. E.; Singh, I.; Levit, A.; Moroz, Y. S.;
      (PDF).                                                                 O’Meara, M. J.; Che, T.; Algaa, E.; Tolmachova, K.; Tolmachev, A. A.;

■   AUTHOR INFORMATION
Corresponding Author
                                                                             Shoichet, B. K.; Roth, B. L.; Irwin, J. J. Ultra-Large Library Docking
                                                                             for Discovering New Chemotypes. Nature 2019, 566, 224−229.
                                                                               (2) Stein, R. M.; Kang, H. J.; McCorvy, J. D.; Glatfelter, G. C.; Jones,
                                                                             A. J.; Che, T.; Slocum, S.; Huang, X. P.; Savych, O.; Moroz, Y. S.;
  John J. Irwin − Byers Hall, Department of Pharmaceutical                   Stauch, B.; Johansson, L. C.; Cherezov, V.; Kenakin, T.; Irwin, J. J.;
    Chemistry, University of California San Francisco, San                   Shoichet, B. K.; Roth, B. L.; Dubocovich, M. L. Virtual Discovery of
    Francisco, California 94158-2330, United States; orcid.org/              Melatonin Receptor Ligands to Modulate Circadian Rhythms. Nature
    0000-0002-1195-6417; Email: jir322@gmail.com                             2020, 579, 609−614.
                                                                               (3) Irwin, J. J.; Shoichet, B. K. Zinc–a Free Database of
Authors                                                                      Commercially Available Compounds for Virtual Screening. J. Chem.
   Khanh G. Tang − Byers Hall, Department of Pharmaceutical                  Inf. Model. 2005, 45, 177−182.
     Chemistry, University of California San Francisco, San                    (4) Irwin, J. J.; Sterling, T.; Mysinger, M. M.; Bolstad, E. S.;
     Francisco, California 94158-2330, United States                         Coleman, R. G. Zinc: A Free Tool to Discover Chemistry for Biology.
   Jennifer Young − Byers Hall, Department of Pharmaceutical                 J. Chem. Inf. Model. 2012, 52, 1757−1768.
     Chemistry, University of California San Francisco, San                    (5) Sterling, T.; Irwin, J. J. Zinc 15- Ligand Discovery for Everyone.
     Francisco, California 94158-2330, United States                         J. Chem. Inf. Model. 2015, 55, 2324−2337.
   Chinzorig Dandarchuluun − Byers Hall, Department of                         (6) Muchmore, S. W.; Debe, D. A.; Metz, J. T.; Brown, S. P.; Martin,
                                                                             Y. C.; Hajduk, P. J. Application of Belief Theory to Similarity Data
     Pharmaceutical Chemistry, University of California San
                                                                             Fusion for Use in Analog Searching and Lead Hopping. J. Chem. Inf.
     Francisco, San Francisco, California 94158-2330, United States          Model. 2008, 48, 941−948.
   Benjamin R. Wong − Byers Hall, Department of                                (7) Martin, Y. C.; Kofron, J. L.; Traphagen, L. M. Do Structurally
     Pharmaceutical Chemistry, University of California San                  Similar Molecules Have Similar Biological Activity? J. Med. Chem.
     Francisco, San Francisco, California 94158-2330, United States          2002, 45, 4350−4358.
   Munkhzul Khurelbaatar − Byers Hall, Department of                           (8) Klingler, F.-M.; Gastreich, M.; Grygorenko, O.; Savych, O.;
     Pharmaceutical Chemistry, University of California San                  Borysko, P.; Griniukova, A.; Gubina, K.; Lemmen, C.; Moroz, Y. Sar
     Francisco, San Francisco, California 94158-2330, United States          by Space: Enriching Hit Sets from the Chemical Space. Molecules
   Yurii S. Moroz − Chemspace LLC, Kyiv 02094, Ukraine; Taras                2019, 24, 3096.
     Shevchenko National University of Kyiv, Kyiv 01601, Ukraine               (9) Daylight Smarts - a Language for Describing Molecular Patterns.
                                                                             (Feb 1, 2020).
   John Mayﬁeld − NextMove Software Ltd, Innovation Centre,
                                                                               (10) Enamine Real Database. https://enamine.net/library-
     Cambridge CB4 0WG, United Kingdom; orcid.org/0000-                      synthesis/real-compound.
     0001-7730-2646                                                            (11) PubChem Molecular Libraries Small Molecule Repository.
   Roger A. Sayle − NextMove Software Ltd, Innovation Centre,                http://pubchem.ncbi.nlm.nih.gov (Jan 1, 2020).
     Cambridge CB4 0WG, United Kingdom                                         (12) Arkin, M.; Ang, K.; Chen, S.; Davies, J.; Merron, C.; Tang, Y.;
Complete contact information is available at:                                Wilson, C.; Renslo, A. Ucsf Small Molecule Discovery Center:
                                                                             Innovation, Collaboration and Chemical Biology in the Bay Area.
https://pubs.acs.org/10.1021/acs.jcim.0c00675
                                                                             Comb. Chem. High Throughput Screen. 2014, 17, 333−342.
                                                                               (13) Bemis, G. W.; Murcko, M. A. The Properties of Known Drugs.
Notes                                                                        1. Molecular Frameworks. J. Med. Chem. 1996, 39, 2887−2893.
The authors declare the following competing ﬁnancial                           (14) Sauer, W. H. B.; Schwarz, M. K. Molecular Shape Diversity of
interest(s): R.A.S. owns NextMove software, and J.M. is an                   Combinatorial Libraries: A Prerequisite for Broad Bioactivity. J. Chem.
employee. J.J.I. is a scientiﬁc advisor to Life Science Data                 Inf. Comput. Sci. 2003, 43, 987−1003.
Systems, a company that provides chemical catalog related                      (15) NextMove Software, I. Arthor 3.0, NextMove Software, Inc.:
services in the pharmaceutical sector. Y.S.M. is an employee of              Cambridge, England, 2020.
ChemSpace, a company that markets ﬁne chemicals.

■     ACKNOWLEDGMENTS
This work was supported by the NIH grant GM71896 (To
J.J.I.). We thank OpenEye Scientiﬁc Software for an academic
license for Omega, OEChem, and other tools and thank
ChemAxon for an academic license for JChem, Marvin, and
other software. We thank Molinspiration (molinspiration.com)
for a license. We thank the providers of public databases and
free software that ZINC has beneﬁtted from: RDKit,
DrugBank, HMDB, ChEBI, and ChEMBL as well as other
databases and resources cited in the text. We are grateful to the
                                                                      6073                                           https://dx.doi.org/10.1021/acs.jcim.0c00675
                                                                                                                       J. Chem. Inf. Model. 2020, 60, 6065−6073
