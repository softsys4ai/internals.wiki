# Some important tips
* Please always start the review with a paragraph saying something positive. This can almost always be something like "addresses an important problem/interesting topic".

* Try to phrase things in a constructive or encouraging way. Rather than "the writing is poor", consider "the paper could be improved regarding clarity".  Instead of "the research questions need to be revised and clarified" consider "clearer research questions would strengthen the paper". Maybe it's a style thing, but I prefer to avoid full-frontal criticism and I avoid commanding what to change in the paper. It can also be a good idea to close a paragraph with criticism with a concrete suggestion of how the paper could be improved, e.g., "the paper could be much stronger by comparing the results with state of the art tools".

* Avoid ever talking about “the authors”, instead talk about “the paper” or “the work” (this sometimes leads to awkward phrasing, but makes the criticism in reviews less personal). Never say “you”.

* Maybe just personal style, but I strongly prefer a narrative to a list of positives and negatives. The narrative still always starts with a paragraph about positives, followed by a few negatives. Always start a review out by saying something positive, preferably a full paragraph. In some cases, it might be hard to find something positive, but it’s still possible to comment on the importance of the problem or how useful the paper could have been if X or that the paper is well-formatted.

* I find it more effective to focus the review on a small number of important points of criticism that drive my evaluation, typically 2 or 3, which I then lay out in a paragraph each or so. These points are typically higher-level points aggregated from multiple specific issues in the paper, such as lack of validation. I prefer to then separate everything else in a list of minor comments. This is a personal style and is not prescriptive, but I find it helps to focus a review.

* I tend to not point out typos; I feel this is not my job and distracts from a higher-level evaluation of the paper. I may give examples of a larger complaint though if the writing is pretty distracting.

* I always prefer “It might be worth to do X” or “Consider X” over “Do X” or “You should do X”. Avoid condescending comments at all costs (“this is called self-contained...”). I don’t think the reviewer has the authority to command how to change a paper, but may state her/his opinion frankly and may make suggestions for improvement.

* Regarding +/- summaries - those are required by some PC chairs, but not by others. This can help to get a quick overview of many reviews. I don’t particularly like them and write them always as a summary at the very end.

* Use a spell checker also for reviews.

* Important to know that the style of review is also different from community to community. For example, in systems or security communities (such as OSDI or USENIX Security), the experimental details are important, while in AI/ML community, the math and theoretical proofs are important and should be highlighted in the reviews.

# Guidelines
* [Writing reviews for systems conferences](https://people.inf.ethz.ch/troscoe/pubs/review-writing.pdf)
* [The Task of the Referee](https://www.cs.utexas.edu/users/mckinley/notes/reviewing-smith.pdf)


# Examples of a good review

Here I share some examples of good reviews.

* OSDI (Systems)

```
OSDI '18 Paper #163 Reviews and Comments
===========================================================================
Paper #163 Finding Crash-Consistency Bugs with Bounded Black-Box Crash
Testing


Review #163A
===========================================================================

Overall merit
-------------
4. Accept (Good paper, it belongs in the conference)

Novelty
-------
2. Incremental improvement

Experimental methodology
------------------------
4. Good

Writing quality
---------------
4. Well-written

Reviewer expertise
------------------
3. Knowledgeable (I am knowledgeable about the problems and solutions in
   the area)

Paper summary
-------------
This paper presents a tool that generates a series of small file
system unit tests.  The paper also presents a test harness for Linux
that simulates crashes and compares the results of the crashed file
system to an uncrashed file system, to discover crash consistency
bugs.  The tool is able to find 26/28 known bugs in 3 file systems,
and 10 new bugs.

Strengths
---------
+ Useful tool, should be simple for developers to use, and generalizable
+ Finds new bugs in an area that is known to be hard to test.

Areas for improvement
---------------------
- A little too focused on operations known to cause bugs; paper feels
  a little over-focused on a few operations, and it should be easy to
  generalize further.
- Writing belabors the power of a few simple tests a little too much, and
  could better use some space for additional details.

Comments for author
-------------------
Thank you for submitting your work to OSDI!  I support this paper in
no small part because I want this tool (or at least, a more fleshed
out version of it).  Testing crash consistency of a file system is a
nuisance, but important. It seems that this tool would be likely
effective and easy for a graduate student to pick up.  I am also pleased
that the tool finds new bugs.

My primary complaint is that, at times, the paper seemed to "overfit"
for the known bugs, or select features to look at by "backing in" from
the desired result.  I can imagine a number of operations being likely
to create problems, such as link, fallocate, extended attributes, or
copy with reflink --- these are not explored by the tool.  The authors
even acknowledge that one issue is caused by dropcaches, but they
don't test this operation.  If "shallow" tests are this powerful, as
the paper argues, I wonder why not generate 1 or 2 item tests for a
wider range of metadata updates?
* Calling this set of operations "exhaustive" in the text is slightly
  misleading, and the language should be moderated.
* I suspect part of the answer is that you needed 3 operations to cover some of
  the 28 cases.  This is, in part, what I mean by over-fitting.  I'd
  be ok with the point that, say 70% are in the 1--2 range, and you have
  to go through more steps to find the "tail".
**  I also felt the paper was a bit heavy-handed on the point that a few tests
    are enough.  I buy that you can cover a lot of important ground, but it
    is hard to say how many bugs are deeper and require a more elaborate
    test to reproduce.  I also suspect that some bugs are hard to report
    if you can't reproduce them, creating a chicken-and-egg situation.
* Similarly, I don't see a good reason it should not be easy to add
  file-system specific operations (e.g., cp --reflink, dropcaches or idiosyncratic ioctls).
  In fact, I suspect these are even _more_ likely to be buggy and poorly tested,
  and this would significantly improve the utility of the tool.
* I like that these tests are "prefix optimal", in that they tend to find
  easier bugs faster.
* I rather liked the measurement of how long these tests took (and the cost),
  but I would be ok with a larger figure for more exhaustive tests.  I'd be interested
  to see the power of the tool to find more bugs, even if 1 or 2 step tests took longer
  to run more operations.

Detailed comments:

The introduction discusses xfstests to some degree, but the paper would be
strengthened to go into more depth, perhaps in Section 2, about the nature of 
the tests currently present, and the deficiencies.

I liked the point about differentiating internal inconsistencies from data loss.
* I think some of the discussion in Sections 1 and 2 of what qualifies as crash
  consistency and what doesn't is somewhat debatable or a limitation of the tools.
  Just be careful not to put words in anyone's mouth.

The paper would also be strengthened to articulate the expected crash consistency
guarantees of the file systems tested.

On the resource exhaustion issue, I wonder if this is not simulatable with a smaller
partition and VM.

Please copy edit the last sentence on p3, under "Why crash-consistency bugs occur" for
clarify.

p6, bullet 3: Are there 2, 3, or 4 types of writes?

The discussion of running fsck or not is somewhat confusing.  Is it really that
slow on a 100 MB image?  The paper says at some points this is not run,
and, later, that crash recovery is run.  I suspect the difference is replaying
the journal vs. running a more exhaustive check.  Around p5, I would
just crisply state what is and isn't run per-FS under test.

5.1: Can you get false positives if things are persisted needlessly in
the reference image?  I suspect that having minimal tests minimizes this
risk.

The introduction of 5.1 could be clearer about the point of the dummy block device.
I believe that it is a more general and succinct way to represent the image state
than just saving a copy of the image, and makes it easier to replay/test the image state
and compare to a non-crashed reference.  At first, I thought perhaps this was going
to be analyzed or used for replay.



Review #163B
===========================================================================

Overall merit
-------------
3. Weak accept (OK paper, but I'm not enthusiastic)

Novelty
-------
2. Incremental improvement

Experimental methodology
------------------------
4. Good

Writing quality
---------------
5. Outstanding

Reviewer expertise
------------------
3. Knowledgeable (I am knowledgeable about the problems and solutions in
   the area)

Paper summary
-------------
This paper presents a technique, bounded black-box crash testing, for generating
file-system workloads and testing if the file system persists the workload
correctly. The insight for attempting such a technique is a study of persistence
bugs in Linux file systems that finds that (1) there are many bugs where a crash
loses data or breaks the file system, and (2) many bugs can be triggered with
very small test cases by checking the file system image after every `fsync` and
`fdatasync`. With some careful engineering, the authors are able to exhaustively
test workloads with three or fewer operations, catching 24 out of 26 existing
bugs studied and finding 10 new bugs in btrfs and f2fs.

Strengths
---------
This paper identifies a class of bugs which can be tested with short workloads,
simple checks, and that come up in practice in file systems. I found this class
surprising - in particular, Ace does not trigger crashes in the middle of system
calls - and yet it finds real bugs, eg, calls to `fsync` that fail to persist
data or break internal consistency of the file system.

The system and its evaluation show promise for finding bugs. The authors are
able to run a large-scale test that exhaustively checks workloads, to the extent
that their tests catch bugs in the workloads.

The tools are positioned to be useful to file-system developers: they test
properties file-system developers would agree are important, and could be run
regularly. It seems realistic that these techniques could be incorporated as
part of continuous regression testing.

Areas for improvement
---------------------
The intro to the paper took several facets of the system for granted when it
should have been more explicit about how Ace and CrashTester work. In
particular, it was a few pages into the paper that it became clear that all of
the bugs were between system calls, that workloads consisted of some core
operations that were augmented with setup and persistence operations, and that
the tools were built specifically for each file system (taking into account its
durability guarantees and extended APIs).

There were some omissions that were surprising. XFS is mentioned once, but turns
out to have no bugs. F2FS is a very new file system (I had not heard of it till
very recently) but hardly has bugs. Anecdotally, ext4 developers are concerned
about crash consistency and at least test fsck thoroughly. It would be nice to
address these file systems in more detail, especially given how much the results
focus on btrfs.

Comments for author
-------------------
The comparison to BOB is three sentences. The point seems to be that BOB wasn't
applied to file-system persistence guarantees, but it seems like ALICE and BOB
could be applied to file systems as easily as they were to applications - what's
new in this paper that couldn't be done with those techniques? What are the hard
techniques not found in that paper?

This paper seems ncremental over existing work. While nothing has specifically
tackled these problems, the techniques aren't novel (tracking I/O and running
consistency checks), and it's hard to argue that applying them to file systems
is particularly hard. The authors acknowledge that they don't find all bugs, but
there's a real danger that they only find the bugs they're looking for, limiting
the usefulness of the work.



Review #163C
===========================================================================

Overall merit
-------------
4. Accept (Good paper, it belongs in the conference)

Novelty
-------
3. New contribution

Experimental methodology
------------------------
3. Average

Writing quality
---------------
3. Adequate

Reviewer expertise
------------------
3. Knowledgeable (I am knowledgeable about the problems and solutions in
   the area)

Paper summary
-------------
This paper demonstrates that many crash consistency bugs in file systems can be discovered by testing small sequences of between one and three file system operations, simulating a crash, and then validating the state of the specific files and directories that those operations relate to.

Strengths
---------
There isn't a lot of new stuff here, or a lot of subtle complexity.  However, the system is a really nice demonstration of how some clear and practical thinking can go a long way to solving a relevant class of problems.  I like the assumptions around starting from a fresh files system and fuzzing a short series of operations is high impact, and i liked the brute-force manner in which you explored it.

Areas for improvement
---------------------
The writing needs a whole bunch of work.

Comments for author
-------------------
I like this paper because I can think of at least three different systems that I've worked on in which investing in this approach would have been valuable and probably saved me a bunch of time.  You make a one-sentence point toward the start of this paper that more comprehensive techniques like static analysis end up not being practical enough for developers to use.  You should make a bigger deal out of that point because it's absolutely true: in a production environment, even in enterprise storage or cloud companies, it's a pretty hard sell to take on completely new tools and techniques like static analysis, which are largely perceived as "research".  Similarly though, automated system-level fuzzing is also the kind of thing that can require enormous resources, results in ambiguous failures and potentially huge amounts of false positives to sift through.

So the really neat part of this paper is in drawing some reasonable bounds around a fuzzable envelope, both in terms of the calls to use and the sequence length to run for, and in providing a fast and simple-to-evaluate mechanism for identifying failure cases.  The fact that you get success at seq-3 or less is fantastic.

The description of the system is compelling enough that I would encourage product teams to consider an approach like this in practice.  That seems like a nice result from the work on it's own. 

The paper needs to be restructured and made much more clear.  You could reduce a lot of the crash consistency history at the front to gain space, you should get crisper on the stages of building test cases early, and you should be MUCH more clear on how the snapshot, remount, and test phases work.  I've read the paper twice and still don't think I understand what you are doing here in terms of mechanism.  Am I mounting a cleanly unmounted file system (I don't think we are) and assuming we aren't, what happens when that uncleanly crashed file system is remounted, prior to your tests?

You should bring the chamelion cloud experience forward in the paper and explicitly mention the <$1000 number as a way of scoping the automated test effort.

Are there other optimizations that you could do that would make the system run faster, possibly in terms of snapshotting the test VMs?

The description of Crashtester on page 2 is not very clear.  Are you recording the trace and then materializing a file system snapshot for every write operation that occurs with the trace and running mount from there?  Later in the paper, it becomes evident that you are not doing this, but rather using crash points based on calls like fsync, but at this point the text is pretty confusing.

Regarding "Crash points" in 4:  it sounds like you are allowing the fsync (or related sync operation) to run to completion before looking for bugs.  It's a nice observation that you aren't interested in testing crashes with a partially-completed fsync, because you don't have clear semantics as to what the resulting state _should_ be, however, it would be interesting to read discussion on whether you think that exploring those intermediate crash points might expose other bugs (e.g. irrecoverable bugs in metadata or journal interactions).

Figure 3 was very helpful.  It would have made things a lot clearer to have it earlier in the paper.

6.2: "Interesting bug: breaking rename atomicity." You mention that finding this bug required an fsync to an unrelated sibling file.  How did your fsync call, which is being inserted to flush a dependent update, able to decide to work with an unrelated sibling?  This is a neat example, so it would be good to explicitly show the sequence of operations that were being tested to reproduce the bug.

6.3: "storage subsystem has processed the writes, and that we can un-mount the file system. These delays account for 84% of the time spent profiling."  The writing in the paper is really unclear, throughout, as to what you are doing to generate the "crashed" state and whe you are doing to mount it.  In this text, is sounds like you are actually allowing the filesystem to do a clean unmount to generate the crash state, whereas earlier you discussed using the block wrapper driver to take snapshots.  Similarly, you say that you are not running fsck on the crashed image, and that you are just mounting it to check relevant state.  You say that this mount operation takes a second, but there is no discussion of the fact that this is presumably an unclean mount and that some file systems will insist on running fsck to repair.



Review #163D
===========================================================================

Overall merit
-------------
4. Accept (Good paper, it belongs in the conference)

Novelty
-------
3. New contribution

Experimental methodology
------------------------
4. Good

Writing quality
---------------
4. Well-written

Reviewer expertise
------------------
3. Knowledgeable (I am knowledgeable about the problems and solutions in
   the area)

Paper summary
-------------
The authors conduct a study of real-world crash consistency bugs in Linux file systems, and use their findings to guide the design of a strategy for bounding the space of file system workloads that are likely to expose crash consistency bugs, generating an exhaustive set of workloads within this bounded space, and systematically testing each workload to report crash consistency bugs that they expose. This technique enables the authors to automatically find most (24/26) of the known Linux crash consistency bugs, as well as 10 previously unknown crash consistency bugs with 48 hours of testing on a 65-node cluster running 780 virtual machines.

Strengths
---------
+ Well-motivated approach that solves a real problem.
+ Surprising demonstration of how even simple 1 to 3 operation workloads can expose a large number of crash consistency bugs.
+ Found 10 new crash consistency bugs confirmed by file system developers.

Areas for improvement
---------------------
- Needs more detail on the CrashTester (e.g., constructing crash states) and the ACE (e.g., language used for workloads, rules for identifying symmetric workloads) components.
- Separation between conceptual strategy (B^3) and its implementation (ACE and CrashTester) is not always clean.

Comments for author
-------------------
This is a very nice piece of work. The authors have done an exemplary job of identifying a real problem, studying the characteristics of reported crash consistency bugs to motivate the B^3 approach, verifying the intended file system crash consistency behavior with the developers, and evaluating their approach with a large scale application of it to testing Linux file systems. In bug-finding research, finding previously unreported bugs is the gold standard and the authors have succeeded in finding 10 such new bugs in two different file systems, including both long-lived bugs (since 2014) and pretty new ones (2018). What's more, the effectiveness of the approach is surprising, since the infeasibility of exhaustive testing is accepted wisdom. By limiting the search space to operations that are known to be challenging for crash consistency, they are able to make the problem tractable with workloads of only 1, 2 or 3 main file system operations. Of course, the approach will not find all crash consistency bugs, but the authors are refreshingly up-front about the limitations of their work. 

I don't have a lot of criticisms for this paper, but all writing can be improved, so here are a few things worth mentioning:

- In Section 3 
  - Table 1, does the kernel version represent the version where the bug first appeared? The version in which it was reported or patched?
  - "btrfs has the most bugs, which we attribute to its increasing complexity over time."  First, starting a sentence with a lower-case never looks right, even if you have chosen not to capitalize the names of the file systems consistency. You could reword to "The most bugs are found in btrfs," for example, to avoid this issue. However, I don't think the speculation on the causes of more bugs reported in btrfs is necessary at all. Perhaps it is because it is less mature than ext4 (so bugs haven't all been ironed out) and more popular than f2fs (so bugs are actually found and reported by users). For this study, it doesn't really matter *why* it has more bugs.
  - Basing your testing approach on reported bugs has obviously worked well, but it would be good to acknowledge the limitations of this specific strategy. For example, more complex crash consistency bugs (those that require a specific file system image state, or a more complex sequence of operations, etc.) may be much less likely to be reported because they happen rarely and users are not able to construct a working demonstration of the issue to create a useful bug report. Similarly, crash consistency bugs may involve cases where state is partially persisted by background threads (instead of an explicit operation) but these are hard to reproduce and report. The authors do note that B^3 won't find all bugs, but there is a subtle suggestion that because it finds nearly all the ones reported, it is finding all the most common or serious ones. 

- Section 4.2 "Bounds used by B^3" is mixing the concept of black-box bounded testing with the specific bounds given to ACE for generating workloads used in the evaluation. It doesn't belong here. The section also mixes that list of specific bounds together with the discussion of the fine-grained correctness checking, which doesn't belong under the same section heading. Suggest keeping 'Fine-grained correctness checking' as Section 4.2 and moving the list of bounds used into the section on ACE. 
  - item 3 in the numbered list says "B^3 defines three types of writes: appends to the end of a file, overwrites to the start/middle/end of the file." To me, that looks like either two types (appends + overwrites) or four types (append + overwrite start + overwrite middle + overwrite end). 

- In Section 5, the first sentence has a stray space between CrashTester and the period. 

- In Section 5.1, you need to expand on the "Constructing crash states" paragraph (and maybe reword things in the Overview and Profiling paragraphs). From the Overview, I was puzzling over how replaying the same sequence of I/O requests as in the original workload was going to result in a crash state. I believe the I/O requests referred to here are not the system calls made by the workload, but the block-level I/O requests seen by the wrapper device, but that can be made more clear in the Overview. Next, in the Profiling paragraph, provide some detail on how the block-level write request information recorded by the wrapper device is matched up with the file system operations provided by user-level wrapper functions. Or else explain why they don't need to be matched up. In the Crash states paragraph, explain the special 'checkpoint' I/O request that is injected. How is this "injected"? Is it the wrapper function making an additional call just after the fsync()/sync()/fdatasync() call returns? And how do you replay the recorded I/O requests? Do you just dd the recorded data onto the block device using the recorded sector number and size? 

- In Section 5.2, Phase 2 briefly mentions that ACE exploits the semantics of file system operations to avoid generating symmetical workloads. Phase 4 mentions that ACE uses its own high-level language that is then compiled into a C++ program.  I would like more detail on both of these.
  - last sentence of 5.2 says "...add file system new operations"  which should be "...add new file system operations"

- In Section 6.2, the seq-1 workload uses 17 of the 18 operations that ACE supports, while seq-2 uses 14 of the 18. Please specify which operations were omitted and why.
  - Last sentence of "Interesting bug" paragraph, "for a develop to find" should be "for a developer to find"
  - Given the great results finding actual bugs in btrfs and f2fs, the final paragraph on finding an artificially injected bug in xfs is not terribly interesting. Did you run the other seq-1, seq-2 and seq-3 exhaustive tests on xfs and not find any crash consistency bugs at all? Or did you not have enough time to exhaustively test xfs and included this experiment as a demonstration that the tools work on xfs as well? If you need space to expand on other explanations, this paragraph could be cut without doing the paper any harm.
- Table 4, caption, "bugs founded by ACE" should be "bugs found by ACE"



Review #163E
===========================================================================

Overall merit
-------------
4. Accept (Good paper, it belongs in the conference)

Novelty
-------
3. New contribution

Experimental methodology
------------------------
3. Average

Writing quality
---------------
4. Well-written

Reviewer expertise
------------------
2. Some familiarity (I have read a few papers on the topic)

Paper summary
-------------
The paper describes B3, a system that exhaustively tests a limited set of file
system workloads looking for crash consistency bugs.  The provide some analysis
of real consitency bugs and use it to motivate the design of their tool.  They
demonstrate that B3 can find almost all the bugs they studied and that the
technique is viable.

Strengths
---------
Their approach is interesting and it's surprising that it works as well as it
does.  THe analysis of bugs is valuable and the implementation is interesting.

Areas for improvement
---------------------
There is a real missed opportunity to push the limits of their system to see
what other kinds of bugs they could identify.

Comments for author
-------------------
I liked this paper pretty well, especially the first half.  I think the systems
has real promise to be practically useful.  I found myself thinking about how
to apply it's ideas to my own work.

My main comment about the paper is that it misses the opportunity to go further
than it did.  You do a good job of discussing the limitations of the approach
and it is surprsing that the technique can catch so many bugs.  I'm left
wondering how many bugs remain uncaught by both your technique and the broader
community.  The limitations you put on B3 to make search tractable are
motivated by the the bugs the developers have found.  That might mean that you
have, by construction, built a tool that is not so much better than the
developers.  The question then becomes: are those harder-to-find bugs
important?  Are they reported because they don't occur, can't be diagnosed, or
something else?  Ultimately, the number of workloads you run is not that large
(especially given the availability of massive compute in cloud), and as you
point out the cost of testing is essentially $0 for a big company.  What would
happen if you increased the bounds on B3?  It's easy to imagine running 1000x
more tests.  How many more bugs would you find?


small things:

The resource consumption discussion of crashtester is a little long.  You don't need that much data and words demonstrate that the tool is feasible.

"B3 defines three types of writes: appends to the end of the file, over- writes to the start/middle/end of the file."  Where is the 3rd?

The paper is repetitive on some points.  You mentioned the 3000 links many, many times.



Response by Vijay Chidambaram <vijayc@utexas.edu>
---------------------------------------------------------------------------
We thank the reviewers for their constructive and detailed feedback (4273 words total!). In particular, we thank Reviewers C and D for their detailed feedback on writing.
 
Our paper has three main contributions. (1) A study of reported crash-consistency bugs (2) Using the insights from the study to put reasonable bounds on systematic testing to make the approach feasible (3) Infrastructure for large-scale automatic and efficient crash-consistency testing (Ace and CrashTester).
 
Due to space constraints, we weren’t able to provide as much detail as we’d like about Ace and CrashTester. We plan to provide additional details using the extra space in the final version if accepted.
 
**Generalizing and expanding the tool (A,E)**: One of the benefits of the B3 approach is that it finds crash-consistency bugs on a limited computational budget. We can definitely increase the operations and workloads tested; the limiting factor is the computation time, and thoughtful selection of bounds such that the number of workloads doesn’t explode. We plan on testing file-system specific operations in the future. Our seq-1 and seq-2 workloads include operations like link, fallocate, and extended attributes. 
 
**Overfit (A)**: We selected bounds for testing based on our study and our computational budget. While the bounds for Ace do derive directly from the bugs we studied, we generalized our bounds as much as our computational budget would allow. The generality of our bounds is reflected in the 10 unreported bugs found by Ace. 
 
**Difference from ALICE and BOB (B)**: ALICE and BOB are similar to CrashTester in our work. ALICE requires developers manually write workloads and a checker for each workload. Our work automates many aspects of this: we automatically generate workloads, and we automatically check for crash-consistency for each workload. Furthermore, our work utilizes our study of crash-consistency bugs to find reasonable bounds for systematic testing; this is lacking in ALICE and BOB.
 
**Operations in workload (A, D, E)**: We support append, overwrite to file start, overwrite to file end, and overwrites that extend the file.  seq-2 workloads do not include mknod, sync_file_range, and symlink. We do not test these operations since their semantics are undefined or not supported on all file systems (e.g., symlink even with fsync doesn't have crash guarantees)
 
 **How CrashTester replays workloads (D)**: CrashTester records all block IOs corresponding to the workload execution. It then replays onto the initial file-system image a prefix of the block IOs (corresponding to crash after fsync/sync). CrashTester remounts this crash image, allows the file system to do recovery (such as journal-based recovery), and then tests for consistency. 
 
**When is fsck run? (A, D)**: File systems provide fsck to check and repair a file-system image. Fsck does not detect data loss, and thus we do not depend on it to test crash consistency. When CrashTester remounts the crashed image, it allows the file system to do recovery. The file systems we tested did not run fsck; instead they ran lighter recovery mechanisms like journal recovery. We run fsck if the image is unmountable after the file system performs recovery. 
 
**Testing partial fsync (C)**: The semantics of what should be recovered after a crash in the middle of fsync are not clear, and thus it is hard to automatically test this. When we manually tested such crashes, we did not find bugs in the core consistency mechanisms of our target file systems; file-system developers are reluctant to accept bugs not involving fsync unless the bug causes significant data loss.
 
**Checkpoint IO (D)**: CrashTester needs to correlate when fsync() completes with the low-level block IO stream. CrashTester does this by injecting an IO request with special flags (the checkpoint IO) right after fsync/sync. By replaying block IO requests until the checkpoint IO is reached, CrashTester creates a crash image. 
 
**Kernel-version in Table-1 (D)**: The table presents the version in which the bug was reported. If the report did not include a version, it presents the latest kernel version in which we were able to reproduce the bug.
 
**Fsync on un-related files (C)**: Ace generates workloads which fsync every file in our target set of files, not just the file that was modified in the workload. This is motivated by one of the bugs in our study, which would only manifest on fsync of another file in the same directory.   
 
**fsck performance on 100MB image? (A)**: Depending on the file system type, an *empty* file system takes between 30 ms and 200 ms to check. Our consistency checks finish in 20 ms (1.5-10x faster). File systems with more data will take longer to fsck. 
 
**False positives (A)**: Ace tracks which files are persisted with fsync/sync in the workload, and only checks those files after the crash. Thus, Ace does not have false positives. 
 
**Block Device Purpose (A)**: The copy-on-write block device allows us to efficiently take a snapshot of file-system state. Only modified pages are part of the snapshot. We use the snapshots as the oracle to compare with the crash state.



Comment @A1 by Reviewer D
---------------------------------------------------------------------------
DISCUSSION SUMMARY

Reviewers continue to be concerned that CrashTester finds only the "easy" bugs in file systems and will not be able to find a large class of challenging bugs. The final version of the paper needs to clearly articulate the limitations of the approach in the introduction, and highlight the tradeoff between simplified testing and the complexity of the bugs that can be discovered. A more thorough discussion of the differences compared to ALICE and BOB is also needed.
```

* ICSE 1
```
Paper 1


+ realworld problem and promising solution
+ clever encoding with existing techniques
+ reasonable evaluation
- little details; no implementation; "believe me!"
- strong but questionable claims about soundness without support

The paper proposes a approach that synthesizes a repair using configuration languages and the shell in harmony. The approach is implemented by a tool that allow admins to fix configuration errors automatically based on their interactions with the OS shell of interest. The approach is evaluated in public Puppet manifests under 42 repair scenarios. The appropriateness of the ranking suggested by the tool is compared with human subject selection. Also, the scalability with respect to benchmark as well as update size is demonstrated.


Configuration languages have become popular recently when new development paradigms such as DevOps gained attentions. Configuration languages are extensively used in delivery pipelines for different underlying platforms. As a result, error regarding configuration bugs become prevalent in such situations. In consequent, tools that offer automated repair for such bugs are very practical and relevant for avoiding configuration drifts. 

The paper is well written and generally easy to follow. I liked the extensive number of real examples from configuration bugs, all the way down to the specification language, and repair examples. Although the approach does not support all types of updates in manifests, repairing resources are very important for fixing configuration bugs. 

At the same time, the paper is vague in many critical places, which makes it difficult to assess confidently:

The paper is fairly sparse on details of how the repair actually works. Instead it repeats multiple times what can be repaired. For example, Page 5 seemingly redundantly repeates a lengthy list of features, but does not explain how it works. Key parts of the approach such as optimizing update synthesis and ranking repairs are sketched at most and hardly clear enough to reproduce the approach (an implementation seems not to be available).

The paper makes strong claims about soundness but is fairly vague on limitations and scope. It first claims to be sound for all command-line changes and in the next sentence contradicts this with saying that only resource changes are supported. Later is says that the user has to use standard commands only for certain tasks such as installing packages. It also needs to evaluate whether it ranks "correct" patches highly -- only to reiterate two paragraphs later that all patches are sound. Also it is unclear what exact subset of Puppet is supported (which has many nontrivial and nondeclarative corner cases as recent research on Puppet semantics has shown).

The evaluation is also at most sketched. It reports numbers but there is essentially no information to understand the research process and data collection or even to reproduce the evaluation. The paper essentially asks "believe me, it works". 

Further comments:

The paper could be more explicit about the scope of configuration languages early on. This paper is about a subset of Puppet and it is not necessarily obvious that it would generalize. It might be worth reflecting this in the title.

It was claimed in the paper that the developed tool is independent of Puppet, but it was not shown in the evaluation whether it can really work with manifests from other system configuration languages like Chef.

Puppet is only partially declarative. See for example the mPuppet paper at ECOOP this year. It might be worth being more explicit what exact language features are supported. I assume classes and inheritance are at most partially supported?

A typical concern in repair approaches is whether the resulting repairs are still readable and maintainable to human developers. This might be worth addressing earlier.

The font size of many listings, including in-text listings is unreasonably small and makes the paper hard to read.

Why is Delta-P (an imperative language) a good match for repair?

The section on primitive resources is hard to follow. Does this refer to Puppet types or Delta-P? The text seems to claim that there are both 32 and 4 attributes? What is the "reduction" here?

What exactly is the strongest postcondition here; for example when deleting and recreating a file?

Threats to validity just repeats what was done but does not actually reflect on the threats to the validity of the study.

It was not mentioned whether the tool supports situations where admin interact with the shell in multiple sessions or multiple admins interact with the shell to fix the configuration errors. How the issued shell commands in this situation can be intercepted and transfered into constraints. 

In the evaluation, the scalability with respect to the modularity levels (number of user defined types) was not evaluated. Also, when the scalability with respect to the number of shell commands was shown, it was not mention how large was the manifest itself. I would expect to see the scalability where manifest size and update size increases both together, I think this is the most realistic scenario that might happen in practice.

Please discuss how exceptional situation are handled: e.g., what if a variable is not declared as repairable, while it is needed to construct a repair?

Is there any situation where previous repairs regarding similar manifest could be reused for constructing a new repair for the manifest of interest? This is aligned to transfer learning of repairs solutions for fixing similar configuration manifest bugs.

Table 10, in the Total row, I think the number of resources and the number of scenarios should be changed to an average rather than sum of all benchmarks.

Line numbers in the 3 bullet points in the middle of first column of Page 5 are incorrect.

"48 of this writing"?
```

* ICSE 2
```
Paper 2

+ reasonably well conducted interview study
+ interesting peek into a different facet of static analysis tools and a different community
- fairly superficial findings and superficial integration in state of the art
- narrow scope
- many biases
- no validation


The paper describes results from an interview study with 15 JavaScript developers about the use of ESLint, a simple static analysis tool that detects problem patterns in Javascript, in open-source projects. The study is conducted using Grounded Theory aiming at understanding why and how linters are used by developers in practice. The paper observes the main reasons for developers using the tool, investigates configuration strategies, and discusses some challenges. Based on the results, the paper suggests strategies for developers and tool developers and researchers to improve their use and development.
 

The study focuses on a specific linter for JavaScript, a dynamic language that has been increasingly adopted over the past years, and could be used to inform both toolmakers and developers about needs and challenges around the use of static analysis tools in practice. The research methods used in the study are properly described and the interview study seemed to be well conducted. Extensive details are promised for an extended appendix but were not available for review and could thus not be considered for this review. The paper is generally well written and easy to follow. Several insights are quite interesting. Even if many results may seem quite obvious, there is merit in confirming prior beliefs with some evidence from an empirical study.

At the same time, I'm disappointed. This paper may meet the minimum bar for publication, but the paper could have been much better: The scope is narrow, many results seem shallow but are explained verbosely, there are lots of biases in how the study was conducted, the integration with the state of the art in the field is superficial, and there is no form of validation.

Specifics:

Framing and scope: The paper studies a single tool (ESLint) in a single community. The state of the art of adopted "static analysis" tools in the Javascript community is far behind static analysis developed in the research community for Java and for other languages. While there are some parallels to tools like Findbugs, essentially all rules of broadly used Javascript linters are simple forms of local pattern matching which at most analyze the scope of variables, but usually without any data flow analysis. Of course there will be fewer false positives when one checks very obvious syntactic patterns instead of trying to proof deeper properties as absence of null-pointer exceptions or absence of race conditions. The paper almost entirely ignores the impressive advances of Javascript analyses in recent years. These differences are only mentioned superficially in the paper. The paper could be much stronger by pointing out the different nature and then comparing how this different nature of analysis tools leads to different tradeoffs. Ideally, it would have asked about these issues in the interviews (beyond the vague notion of "missing dynamic features"). In this context the claim "but in that case anyone can
try to write a custom plugin to ESLint that can check for those specific things" is fairly ridiculous, as this is clearly not the tool to assure sophisticated information flow properties or similar. This would be a great opportunity to compare the results in the Javascript community with what we know about other static analysis tools in other communities and explore in more depth what might cause these differences. At least the paper could be much more explicit about studying only a single tool and the nature of that tool (e.g. the focus on ESLint is not mentioned until page 3; it is not mentioned in the abstract).

Bias in study setup: The paper describes the selection of interviewees well. However, interviews were only conducted with active users of ESLint in popular projects. It might have been interesting also to see why developers might NOT use the tools or have stopped to use the tools. The reasons for using ESLint might be very different for small than for large projects and could have lead to different insights. The requirement of custom configuration will naturally lead to a different discussion of why people customize or not customize their configurations. These biases should at least be discussed explicitly.

No validation: The paper reports no attempt at validating the results. There are many possible strategies, such as checking fit with interviewees (e.g., see Dagenais FSE'10 as a good example) or conducting a survey of a larger population (e.g., see Greiler ICSE'12 as an example). BTW: The paper also claims saturation after 8 interviews but actually reports a number of findings that are purely based on later interviews, making such claims seem fishy. The paper would be stronger if it attempted at least a minimal validation of its results.

Research method: The paper does not justify why grounded theory is the appropriate research method to answer the research question and why it is the only one. There were many opportunity where the paper could have been strengthened with additional simple forms of data collection, such as identifying how many Javascript projects on Github use ESLint or other tools to establish how frequently linters are used generally. Several findings could have easily been validated by mining repositories or other forms of data collection, such as commonly used rules or that most developers prefer errors over warnings. In addition, grounded theory suggests to start with a clean slate and perform a literature survey later; it is not clear why this would be appropriate here when we already know so much about why and how and why not developers use various developer tools. In this context one could even ask whether an exploratory study is the right research method at all. The paper could be improved by at least justifying the used research method.

Shallow findings reported verbosely: The paper reports many findings, but many seem quite obvious. For example, that developers use ESLint to find errors is not surprising; the fact that it is the key purpose might be. The reporting of the findings feels really verbose with low information density. Long quotes and multiple paragraphs are used to make obvious points (e.g., over half a page to support "developers use ESLint to prevent errors"). The implications section seems to largely just repeat the previous findings in a slightly differently grouped way. It might be worth to streamline the text to make space for additional discussions of context and validation.

Related work: Differences to some other insights about static analyses are discussed sometimes throughout the paper, but a more focused and in-depth discussion would make this a stronger paper. For example, we know from Ebay (Jaspan OOPSLA Comp. 2007) the importance of customization to reduce false positives (which aligns well with the findings of this paper); we know from Google the importance of integration into the process (Tricorder paper ICSE'15); we know from Coverity about mechanisms to encourage people to use these tools (Bessey, Comm. ACM, 53.2, 2010). At the same time, there are much more substantial static analysis tools for Javascript (e.g., Livshits spent half his life on this but generally there is work on information flow analysis and type analysis; there are even formal semantics such as KJS that allow one to derive model checkers and symbolic execution engines); they may not all be accessible or scalable enough to be used in practice, but it would be worth discussing them as well. Only 2 such paper are cited and only in passing in the introduction.


Other hints for improvement:

I'd strongly suggest to remove Table 1 or at least talk to your institutional review board or the participants. The table will likely deanonymize most participants.

"Automatic static analysis tools, which for dynamic languages are also commonly referred to as linters," -- In a research context I would be careful to equate static analysis with linters without quantification. While technically correct, most researchers will associate static analysis with data-flow or information-flow analysis. The later claims around code smell detection are similarly misleading. 

I'd suggest to explain in Sec 2 what ESLint does and how. Give an example of a rule.

Would you expect different results for different Javascript linters? (Differences to Findbugs or even sound static analysis tools are to be expected due to their different nature)

It is no wonder that participants state that linters are great for finding errors or augmenting test suites. But that can easily be attributed to a bias in sampling; after all only active users of the tool were interviewed.

Aren't there any users that do NOT configure linters? (the question in part B seems fairly narrow). Again this is likely caused by a sampling bias and the specific mechanisms in ESLint that may hardly transfer to other static analysis tools.

What exactly is the theory here?

The entire discussion of dynamic features is vague and confusing. What is considered a dynamic feature? A number of issues are seemingly more type checking issues?

"The sample size is not large and it thus may not represent all OSS development." -- I would argue that this is even highly unlikely due to sampling bias induced by the selection criteria.

The study focus on a small subset of static analysis tools (linters) and the need for the study on linters is not well motivated. The research questions are reasonable for an exploratory study but are not broad enough, which potentially reduces the impact of the study.  For example, it is not new that developers use analysis tools to prevent error, augment test suites, and to reduce time with code review. Why is this study needed? What important characteristics linters have that other static analysis tools studied before do not have? Why should developers, toolmakers, or researchers focus specifically on linters? Trying to answer these questions earlier on in the text would make the paper stronger.
 
Overall, the implications discussed in Sec .V are either not novel and have been discussed before in related work mentioned in the text [1, 3, 11] or are not clearly connected with the results discussed in Sec IV. For example, the implications below are too speculative or too vague, making it really hard for a reader to really know what and how something could be done. That is, the implications are little actionable.
```

* ICSE 3

```
Paper 3

+ study on iOS apps, less researched field
+ study at scale
+ several interesting automated techniques combined with massive manual effort
- speculations and overclaims throughout (e.g., about developer intentions)
- small phenomenon studied affecting <0.02% of apps
- results actually based on data rather shallow
- vagueness in research method


The paper reports on a study conducted to explore what obfuscation techniques are used in iOS apps. To that end, the paper downloaded a corpus of free apps and applied a heuristic to identify obfuscation by symbol renaming in those apps. The identified apps were manually and semiautomatically analyzed for traces of four different obfuscation strategies. The resulting statistics are reported and analyzed with regards to different criteria, including the use of libraries and the category in which the app was published. The paper draws a number of conclusions from this dataset.

The paper addresses an important problem and does so on a much less studied dataset of iOS. The study was performed at scale and with impressive manual effort. The use of NLP techniques as heuristics is clever. The other detection mechanisms and heuristics also seem fairly well tailored. The paper was generally interesting to read.

Unfortunately, the paper has several issues: It is full of overclaims and speculation, many of the results seem shallow, and there is insufficient information to assess reliability. Especially the overclaims and speculation should not be published in the current form.

While the paper is fairly explicit about its data gathering methods, it draws many conclusions that seem poorly justified by the data. Specifically, the paper often speculates about developer intentions without any form of validation. For example "we learned various factors motivating mobile developers to obfuscate their products" seems implausible given the used research method. Also all claims about "employing obfuscation for protecting mobile software are often inappropriate" would require understanding intentions and seem invalid given the data. Many findings including A3, B2, B4 and C1 seem largely speculative. In general, the many overclaims need to be removed before the paper can be published. Also the paper would be much stronger if it would reach out to developers of obfuscated apps or perform any other forms of crossvalidation to validate some of the findings. 

Additionally, the paper seems to study a relatively small phenomenon. Out of 1.1 million analyzed apps only 195 were actively obfuscated, that's 0.02%. Only relative numbers are provided, but I assume that even in the finance category far fewer than 1% of apps are obfuscated. Are we really studying a relevant phenomenon here? How well do the observations generalize? Are the distributions in Fig 5 reliable on such small samples?  It might be worth to address such questions explicitly.

The paper proposes an exploratory research method, but then only studies 4 specific kinds of obfuscation techniques. The method to identify those 4 techniques (and no others) is described only vaguely. Why is it relevant which techniques are supported by multiple tools or service providers? It is unclear whether an independent researcher would identify the same 4 techniques with the described research process. Later the paper often discusses results as if developers would manually apply obfuscation strategies, rather than just applying tools; in such case looking at the capabilities of tools seems even less obvious. The paper could be stronger by either reducing all claims to these four obfuscation techniques or by describing a research process more clearly that would result in those four methods. The paper is similarly vague with research methods in other places leading to doubts about reproducibility; for example, it does not describe how the 6600 apps identified by the heuristic were reduced to 601 intentionally obfuscated ones.

The insights that are actually based on data seem rather shallow. For example, it does not seem particularly surprising that finance apps are more likely to be obfuscated than books or sports apps. Statements like "It may be worthwhile for obfuscation service providers to take the demands of these developers into special consideration if they aim to further popularize their techniques." seem naive -- it would be surprising if the vendors were not already aware of their market.

In threats to validity key limitations of the study (not actually talked to developers, speculation, no crossvalidation) that limits many claims in the paper are not discussed.


Other suggestions:

The writing makes excessive use of unnecessary and unsupported superlatives ("huge underground community", "important research questions", "extremely difficult", "elaborate protocols", ...) and is fairly dismissive of any research related to Android apps. A more neutral tone might be appropriate.

Why is library detection a "unique" challenge on iOS? How is this different in other software, including Android where it was repeatedly studied.

It might be worth to apply some of the obfuscation tools to unobfuscated apps to understand how standard tools work. This could avoid much of the speculation in the paper and inform a number of judgements.

Finding A1 does not in fact describe a factor with "potential impact" on developer decisions.

Can the results in Fig 5 be biased by manual selection?

Fig 5: "actively and passively obfuscated" -- why does it matter that passive and active obfuscation are used together? Is really "and" meant here?

Many numbers are given to two decimal points of accuracy which seems not very meaningful for percentages when based on less than 200 observations.

How is the degree of obfuscation ("heavy") measured? Just the number of techniques combined independent of whether they are applied on few or many parts of the code?

"We have reason to believe" -- please provide the reason.

None of the statements about the "publisher review process" seem validated in any form.

Was the detected abuse in the library reported? This case is actually not a benign case and should likely be excluded from the paper, since the paper's goal is to study obfuscation of benign cases.

"we first present an overview on the obfuscation patterns extracted from the samples" -- this is confusing. Weren't the patterns predefined before performing the study instead of explored from the corpus?

"Interestingly, all 5 third-party libraries that do not scramble their symbols" -- it is really surprising to read claims based on false positives. This seems meaningless, given that there are 1.1 million other apps in the corpus that also do not scramble their symbols.

"a large portion of mobile developers may rely on automated tools to obfuscate their code." -- was there any assumption otherwise going in?

"The popularity of obfuscation method families decreases as the implementation and performance cost grows." -- this seems not particularly deep given that only 4 obfuscation methods were studied. The entire section B2 seems to be based largely on speculation.

The cost of obfuscation methods is explained but only vaguely. It is not clear what overheads are to be expected in practice. The paper would stronger by providing concrete examples and insights from specific obfuscation tools.

Finding C1 assumes that obfuscation was done with very specific goals in mind -- which are not necessarily obvious. The paper makes judgements about "appropriate" obfuscation with "comprehensive" protection without knowing the developers intention (which is especially surprising in a study with an exploratory nature).

"Our investigation suggests a strong correlation between mobile developer attitudes towards..." -- No, attitudes have never been assessed.

"also seems to be affected by the mandatory distributor reviews" -- speculation

"developers are deeply concerned by the implementation and performance cost of obfuscation techniques" -- speculation

"It can be alleviated by investing more manpower..." -- but wasn't and the study is not transparent enough that other could perform this. In such cases it is better to just state the threat and why it is acceptable in the context of the study design.
```

* ICSE 4
```
Paper 4

+ interesting problem, plausible solution
- seems incremental
- evaluation purely on technical artifact (small programs) despite motivation in terms of usefulnes for a number of scenarios
- very technical writing, not very accessible, not self-contained; implementation not available
 
Summary
-------------
 
When a program is patched with bug fixes, regression testing is often used to ensure the quality of patches. However, generating test cases to execute in regression testing remains challenging because not all test cases are able to expose the differences between an old and new version of a program. This paper presents a new technique to generate test cases that can effectively reveal differences between two program versions. The new technique combines dynamic symbolic execution and shared execution. Dynamic symbolic execution is used for collecting constraints and generating test cases, while shared execution is applied to speed up dynamic symbolic execution and reduce memory usage. Regarding differences between two program versions, this work considers both control differences and data differences. In addition to generating new test cases, it also uses control and data differences to classify patches. The approach is evaluated by two case studies: SIR benchmark and CoREBench. CoREBench is used to evaluate the ability of exposing control and data differences, and SIR benchmark is used to evaluate the usefulness of patch classification.
 
Evaluation
--------------
 
This paper addresses an interesting problem in practice. I can imagine that revealing the control and data differences between two program versions is useful for regression testing, although some evidences showing how severe the problem is in practice would make the motivation of this paper stronger. The idea of combining shared execution and dynamic symbolic execution is novel and seems to be promising. If the tool is open-source, it would be a useful foundation for future research in this direction.
 
However, this paper has a few non-trivial drawbacks.
 
First, the conceptual contributions are unclear and incremental when compared with shadow symbolic execution ([16]). This paper claims two improvements over shadow symbolic execution: (1) the idea of unifying and splitting executions, and (2) exploiting data divergence. Regarding improvement (1), the novelty is buried deeply in the description. The execution model (section 2) is described in a way that insight is difficult to find. For instance, the design decisions of mode switching (Figure 1) is missing, and thus it is difficult to judge how novel this idea is when compared to other shared execution techniques. Moreover, the discussion of optimistic merge points is superficial. The goal of finding optimistic merge points is to speed up execution, but how effective they are remains unknown. In other word, it is not clear what guarantees those optimistic merge points could give. Regarding improvement (2), although the paper claims that exploiting data divergence is new, the motivation of studying data divergence is missing. The paper starts with a claim that observing both control and data divergence is imperative, but without any citations or examples to support this claim. Later in the evaluation, the discussion of data divergence is unfortunately superficial and even vague. So overall it is hard to judge how good or effective the idea of studying data divergence is.
 
Second, little knowledge can be learned from the implementation of USE. In its current form, it looks like the tool is implemented by modifying the STORE instruction, which sounds trivial. Since the tool is not open-source, researchers would have a hard time reproducing the idea of USE based on this short description, and thus limit the impact of this work.

Third, the evaluation of USE is very limited. Regarding RQ1, the goal of unifying and splitting execution is to speed up the process and reduce memory usage, but neither of these metrics is measured. Furthermore, I doubt that comparing USE with KLEE is useful (Table 2). Shadow symbolic execution would be a more reasonable target to compare if the paper wants to show the effectiveness of pruning paths. At a minimum, a dynamic symbolic execution technique should be used for comparison. Otherwise, it is not convincing from the data that unifying and splitting execution is effective in this context. Regarding RQ2, I’m not sure how to interpret the results (Table 3). Similar to RQ1, without a fair comparison with shadow symbolic execution, the data is less useful. Moreover, the shadow symbolic execution paper uses the same benchmark, but it reports more rows than this paper. I would like to see a justification for this difference. Besides, there is one data point that looks suspicious but I couldn’t find any explanation. In Table 3 row ID 11, data divergences with control divergences is 194 but control divergences itself is only 33. From the description, it looks like the former should be a subset of the latter. Finally, regarding RQ3, I am not convinced by the way this paper evaluates the patch classification. The case studies were conducted by the authors of this paper, so the results could be biased. It would be less subjective if the paper could show more concrete details and analysis of the case studies or invite other developers to evaluate the usefulness.
 
Fourth, this paper is not self-contained. There are a few important concepts that are used throughout this paper but I could not see the definitions or description. For example, this paper starts with a discussion of behavior divergence, but behavior is not explained in this paper. Moreover, “change()” annotation and shadow expressions play central role in this paper, but neither of them is explained in detail and thus hinder understanding of this paper. All of these concepts are explained clearly in the shadow execution paper.

Fifth, all research questions of the evaluation are inward looking, focusing on technical measures of the approach. The paper would be stronger in performing some evaluation in the context of solving a real problem, e.g., establishing that the tool is useful for practitioners facing a certain class of problems. The word "useful" is used throughout the evaluation, but only handwaived.
 
Finally, clarity is a big concern of accepting this paper. The following are a few examples where detailed descriptions would be useful:
 
-   	Section 2.1 and afterward, what does it mean to find a bug? What is considered a bug in this context?
-   	First paragraph of section 2.2, the paper mentions function pointers, but what programming languages are we talking about?
-   	Figure 1 is very difficult to parse, especially the annotations on edges. For example, what does “(O1>)N1” mean?
-   	This paper often shows a figure/algorithm/table, and then repeat the same information in the text. It would be much more useful if the text could reveal more insight than just repeating.
-   	In Line 13 of Algorithm 1, it looks like exitRE is a set, but in Line 344, it looks like exitRE is an array. It would be less confusing if the paper could use consistent notations.
-   	The term “exit node”, “end node” and “return node” are used throughout the paper, but they are not defined and thus it is not clear how to distinguish them.
-   	The example in the end of section 2 is confusing. For example, what does “path 1 combining with path 2” mean? Moreover, Algorithm 2 shows that all edges start from start_new node, but n_1 is included in the example.
-   	The ID column of Table 2 is confusing without explanation, but the description of ID column appears completely after the discussion of Table 2.
-   	There is a nontrivial amount of typos and grammar mistakes throughout this paper, for example, “no dada” in Line 851 and “How doxes” in citation [32].
-   	Coverage of related work seems inadequate. For example, citations are missing in the first paragraph of introduction to support the claim that new patches are problematic in practice. Moreover, I’m surprised that this paper does not cite any dynamic symbolic execution papers even though it is the core of the approach. 

Further hints for improvement:

There are many different forms of multi-execution that seem relevant here (admittedly often not used for test generation but for detecting divergences at runtime). A deeper discussion would be appreciated. Citations of 8 and 15 in related work seem fairly out of context. 8 (like several other papers in this line of work) explores a single exection by sharing internals; many multi-execution techniques exist that compare two executions without sharing as well.

Please check all references for completeness and accuracy. Their formatting seems rather of poor quality.

The evaluation provides very little evidence to justify the claim "helpful".

4.4.2: Description fairly hard to follow. Patches are implicit in the test suite? Is there any form of ground truth? What can we learn from the examples and numbers?

Consider reducing the number of abbreviations to make the paper more readable. Similarly, text not sprinkled with variable names is usually much more accessible.

Consider writing the paper in a more top-down fashion, movating and outlining the overall design before diving into technical details. The current version provides only a very brief and vague overview and then forces the reader to infer the overall story from technical algorithm details. Also substructure would help.
```