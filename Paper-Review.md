# Some important tips

*  A recent feedback to students and postdocs who did some review. `As I mentioned before, it is fundamental and crucial to learning how to write high-quality reviews, something that you expect to see when you submit your papers. First, this is a service to the community, and scientific advancement is impossible without peer review. Second, it helps you to write better papers. I want to highlight the quality review that Jianhai wrote! I did not change the review much because it was very good! I highlighted this because I observed this pattern from reviews written by Jianhai. Over time, the quality of his reviews has improved massively, thanks to Jianhai for paying attention to quality reviews. Jianhai himself can tell you more about what helped him improve his writing skills, but from my view, the review he is writing now is not comparable to the first few reviews he wrote. I would also like to highlight the review that Hammed wrote. Even though it was his first assignment, it is evident that he read the tips, guidelines, and examples in our internal repository. I want to ask all of you to read the submitted review and very carefully compare it with your review and write down your takeaway from the diff between the two and discuss them with me at some point. Thanks.`

* First and foremost, read the reviewing criteria and preferably categorize your comments based on the criteria.

* Please always start the review with a paragraph saying something positive. This can almost always be something like "addresses an important problem/interesting topic."

* Try to phrase things constructively or encouragingly. For example, rather than "the writing is poor," consider "the paper could be improved regarding clarity."  Instead of "the research questions need to be revised and clarified," consider "clearer research questions would strengthen the paper." Maybe it's a style thing, but I prefer to avoid full-frontal criticism and avoid commanding what to change in the paper. It can also be good to close a paragraph with criticism with a concrete suggestion of how the paper could be improved, e.g., "the paper could be much stronger by comparing the results with state of the art tools."

* Avoid ever talking about "the authors" instead of talking about "the paper" or "the work" (this sometimes leads to awkward phrasing but makes the criticism in reviews less personal). Likewise, never say "you."

* Maybe just personal style, but I strongly prefer a narrative to a list of positives and negatives. The narrative still always starts with a paragraph about positives, followed by a few negatives. Always start a review out by saying something positive, preferably a full paragraph. In some cases, it might be hard to find something positive, but it's still possible to comment on the importance of the problem or how useful the paper could have been if X or that the paper is well-formatted.

* I find it more effective to focus the review on a few important points of criticism that drive my evaluation, typically 2 or 3, which I then lay out in a paragraph each or so. These points are generally higher-level points aggregated from multiple specific issues in the paper, such as lack of validation. I prefer then to separate everything else in a list of minor comments. This is a personal style and is not prescriptive, but I find it helps to focus on a review.

* I tend not to point out typos; I feel this is not my job and distracts from a higher-level evaluation of the paper. I may give examples of a more prominent complaint, though, if the writing is pretty distracting.

* I always prefer "It might be worth to do X" or "Consider X" over "Do X" or "You should do X." Avoid condescending comments at all costs ("this is called self-contained..."). I don't think the reviewer has the authority to command how to change a paper but may state their opinion frankly and make suggestions for improvement.

* Regarding +/- summaries, some PC chairs require those, but not by others. This can help to get a quick overview of many reviews. I don't particularly like them and write them always as a summary at the very end.

* Use a spell checker also for reviews.

* Please use unformatted text, simply as a `.txt` file.

* Important to know that the style of review is also different from community to community. For example, the experimental details are important in systems or security communities (such as OSDI or USENIX Security). In contrast, in AI/ML community, the math and theoretical proofs are important and should be highlighted in the reviews.

# Guidelines
* [Writing reviews for systems conferences](https://people.inf.ethz.ch/troscoe/pubs/review-writing.pdf)
* [The Task of the Referee](https://www.cs.utexas.edu/users/mckinley/notes/reviewing-smith.pdf)


# Examples of a good review

Here I share some examples of good reviews.

## OSDI (Systems)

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

## ICSE (Software Engineering)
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

## ICSE (Software Engineering)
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

## ICSE (Software Engineering)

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

## ICSE (Software Engineering)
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

## EuroSys (Systems)
```
EuroSys 2021 Paper #656 Reviews and Comments
===========================================================================
Paper #656 A Causal Approach to Mitigate Non-Functional Faults Resulting
from Misconfigurations


Review #656A
===========================================================================

Paper summary
-------------
Cauper is a technique for diagnosing root-causes of performance problems in configurable software systems.  It is based on causal analysis of configurable parameters and observable system state.  By using causal analysis, Cauper is able to identify root causes of performance problems much faster than other techniques.

Strengths
---------
* Interesting solution
* Thorough evaluation

Significant Weaknesses
----------------------
* Limitations of approach unclear

Comments for author
-------------------
Thank you for submitting to Eurosys.  I enjoyed reading the paper and found both the approach and the results to be compelling.  Most of my comments revolve around the presentation in the paper.

Cauper combines a handful of off-the-shelf algorithms into a pipeline that carefully selects which configurations to explore.  It was hard to get an intuition for how robust the resulting pipeline would be.  For example, how well do the techniques work on very limited data; what the effect would be of making poor inferences; whether there are assumptions about e.g. linearity in relationships; if it's possible that the technique may never converge; how robust it is to lots of unobserved confounders, and so on.  The evaluation was reasonably robust, and the technique proved to be good in practice.  So my interest here is primarily with respect to the presentation, discussion, and rationale for using the above techniques.

Of the above, I was particularly interested in convergence.  Are you certain that the technique will converge?  The text says "estimations of causal effect will become more accurate".  But how many unobserved confounders do you need before convergence becomes intractable?  How much does CAUPER rely on perfectly identifying all relevant factors?

In the presentation of Cauper's pipeline, in some parts it was difficult to distinguish whether the text was describing details of the off-the-shelf technique used, or additional details added by Cauper (e.g. the description of NOTEARS).

It wasn't clear to me if there's any special treatment of continuous vs. discrete variables.  Also, concretely, I couldn't wrap my head around how the approach would handle boolean configuration (ie, A -> B only when C is enabled, otherwise there is no relationship), non-linearity, and non-convexity.  Would Cauper just get stuck in some local maxima?

In the paper's introduction, Cauper is distinguished from prior work as being developer-guided.  Despite the description in the text, I still didn't quite grasp whether this materially changes the problem (especially, for example, how the evaluation can directly compare to numerous prior techniques).  I would appreciate more directly pointing out how this affects the solution (ie, why can't Cauper be used to just optimize latency in general?).

In section 6.2, under "data collection", could you clarify the experiments you ran here?  With 28 different configuration options, this seems like an enormous number of different configurations to exhaustively test (at least 2^28?).  I think I'm missing something here.

The overall metric that seems to matter in the evaluation is Gain, for which Cauper does well.  Accuracy, precision, and recall did not make sense to me in this setting, since there is surely no ground-truth for non-functional faults?  Do you measure this with respect to, perhaps, some global optimum?  Please clarify.

In 7.2, "Cauper never deteriorates any non-functional property".  This is an important point but it wasn't obvious to me that it was a design goal earlier in the paper (maybe I missed it reading the text) nor was it clear how the design enforces this.  Please elaborate.

Lastly, while the evaluation is nice, my overall impression of ML applications is that they are a convenient target for work like this.  That is, they offer a simple, deterministic, stateless, easy-to-measure workload.  This is a good thing for a robust evaluation, though it does lead me to wonder how well Cauper (and the other techniques) would do as the systems get larger and more configurable.

Nit:
* The "$5 trillion" citation in the introduction is a bunch of marketing claptrap, please remove it.

Novelty
-------
3. New contribution

Writing quality
---------------
4. Well-written

Experimental methodology
------------------------
4. Good

Overall merit
-------------
3. Weak accept (OK paper, but I am not enthusiastic)



Review #656B
===========================================================================

Paper summary
-------------
Modern computing platforms (e.g., GPU nodes) are highly-configurable. This paper considers the problem of how to detect erroneous configurations that can cause non-functional faults such as heat dissipation, latency or energy consumption. Current configuration optimization techniques use a search process that samples the configuration space exhaustively to find an optimal or sub-optimal configuration, but can take long time to converge. ML-based approaches can also take significant time and require lots of data. The proposed solution, Cauper, uses causal models to represent the complex interactions between the configuration variables and the performance objectives. It also uses incremental learning where it incrementally updates the internal causal model with new observations to infer a candidate configuration that fixes the fault.

Strengths
---------
+ Useful background
+ Well-written paper
+ Technically-sound solution
+ Extensive evaluation

Significant Weaknesses
----------------------
- Rather complex system
- Some technical details are missing
- Not clear how to configure the system

Comments for author
-------------------
The paper presents an elegant and detailed solution to the problem of identifying the root-cause of non-functional faults and finding a configuration fix. The intuition of why causal models can work better than an ML approach or other optimization techniques is clear, however, some details of the proposed approach are missing. It also wasn't clear to me how a developer can use Cauper and how easy it is to configure it. More details follow.

Reference 36 at line 94 seems inappropriate. The article linked by reference 36 talks about data breaches caused by cloud misconfigurations and specifically 33 billion records that have been exposed because inappropriate security measures. Instead, this paper is focusing on non-functional faults such as latency, energy consumption or heat dissipation. The article also refers to public cloud environments, while this paper seems to refer more to private computing scenarios, or at least the developer stories mentioned at line 97-102 seems to imply so.

The developer example described in the Intro and throughout the paper uses the term latency but "performance" (frames/sec in the example) would be more appropriate. Moreover, in the Introduction the authors should define what "GPU growth" means. I had to read later sections to understand what this meant.

What are the "prescribed edge orientation rules" (line 455) used to produce a partial ancestral graph? Of course, a reader could go and read the 6 papers linked in the footnote, but giving an intuition on whether these rules are manually or automatically inferred and which kind of observations they rely on seems necessary. I also would like to understand why these edge orientation rules can orient some of the edges but not all. How does the number of partially directed edges depend on the observations provided? What's the trade-off? With more observations would it be possible to have zero partially directed edges and skip the NOTEARS phase? Or viceversa, could NOTEARS be used for all edges without relying on orientation rules?

In the use case presented in Figure 4, how does one select the configuration options to choose from? 

In general, I would have liked to learn more about Cauper as a developer tool, such as what the system's inputs/outputs are, how one should specify search queries, what can be configured and what is fixed. More importantly, I would like to understand how one can discover and specify which configuration variables to consider. This seems a critical aspect to guarantee good performance. In the evaluation, the authors use 28 configurations, but they acknowledge that modern systems may have thousands interacting configurations (line 10, 1300) so I'm wondering how a user would deal with this complexity. It is also not clear how one can define which system events to model. 

line 483: there are two possible approaches to orient edges in a PAG, but what is the trade-off? The first one is a manual approach: would this guarantee higher accuracy?

line 925: what does "accuracy (Jaccard similarity)" mean in this context?

The evaluation is extensive and the comparison with all different approaches is very much appreciated. However, the paper does not really evaluate the correctness of the causal models the system internally builds. It would be good to provide more insights on how often the models can be inaccurate and how much they can affect performance.

The paper contains many typos.

Nits:
- Line 435: table 3a-> figure 3a
- Line 862: Please clarify that BERT does not perform sentiment analysis. BERT can be fine-tuned with an external dataset to perform sentiment analysis.

Novelty
-------
3. New contribution

Writing quality
---------------
3. Adequate

Experimental methodology
------------------------
3. Average

Overall merit
-------------
3. Weak accept (OK paper, but I am not enthusiastic)



Review #656C
===========================================================================

Paper summary
-------------
The paper proposes CAUPER, a diagnostic tool for identifying the source of non-functional faults in computer systems. CAUPER is based on a causal inference approach: it constructs a causal model graph based on observations, which it can then use for counterfactual reasoning to identify hardware faults. Experimentally, CAUPER compares well with both ML-based and search-based diagnostic and optimization approaches, both in the sense that it generally produces more accurate explanations for faults and that it runs faster.

Strengths
---------
The task of automatically identifying faults in software is certainly a compelling one, as the presence of many fault reports on NVIDIA's forum shows.

The idea of applying causal inference to this task, in order to support counterfactual reasoning about what would happen if parameters were changed (based on measured performance data) is quite natural and is well-motivated. This approach is particularly well-suited to non-functional faults in which some performance data _is_ still available about the system even when the fault is present (compare faults that cause the machine or program to crash, where there is only one bit of information available: the fact the program failed).

The experimental results do seem very broad and convincing, showing the benefits of CAUPER over previous approaches. However, as I am not very familiar with this space, my impression here could be off-base.

Significant Weaknesses
----------------------
The construction of the causality graph seems a bit _ad hoc_, with many components pulled from previous work and explained in a somewhat hasty manner. For example, the entirety of page 5 of the paper seems to be explaining how FCI and NOTEARS work, but I don't have an intuition of why these were chosen in comparison to other possible approaches (indeed I don't even know what the other approaches are). Is FCI + NOTEARS just the standard method used for this sort of causal inference?

Not much detail is given about the query engine CAUPER uses. Section 4.3 is vague about this: for example, it is not exactly clear how CAUPER gets from the text "How to improve my latency?" to the counterfactual statement described in (5).

Novelty
-------
3. New contribution

Writing quality
---------------
4. Well-written

Experimental methodology
------------------------
4. Good

Overall merit
-------------
3. Weak accept (OK paper, but I am not enthusiastic)



Review #656D
===========================================================================
* Updated: 14 Jan 2021 6:56:36pm GMT

Paper summary
-------------
This paper applies Causal Bayesian Network to diagnose and repair non-functional
faults (such as prolonged latency, thermal faults and energy consumption issues)
of SOM (System on Module). 

The diagnostic procedure can be summarized as three
steps: first, the FCI (fast Causal Inference) is applied algorithm to learn a 
general PAG (Partial Ancestral Graph) from observational data; second, NOTEARS 
is applied to reduce the general PAG to a specific causal DAG (Directed Acyclic Graph)
that describes the causal relationship between any two measured variables;
third, top causal paths that rank high for ATE (Average Treatment Effect) averaged
over all variables residing the path are selected as "causal explanations". 

The repairing suggestion procedure is straightforward: permute all possible configurations
on a selected causal path and suggest as a repair the configuration that increases the probability 
of improving latency/energy/thermal most, i.e., the configuration that
has highest ITE (Individual Treatment Effect). 


The system is prototyped and verified with Nvidia's Jetson
platforms for workloads including CNN image recognition, BERT sentiment analysis, 
Deep Speech voice recognition, SQLite DBMS and X264 encoding/decoding.
The performance of proposed method, i.e., effectiveness of repairing non-functional faults 
and the speed of repair search, is validated to outperform simple baseline techniques such as CBI, BUGDoc.

Strengths
---------
(1) The authors extract all posts pertaining to NVIDIA Jetson Platforms
after 2017, identify 47 performance related issues and identify 
three major categories of non-functional faults. It is nice the 
filtered posts are also released in the paper. 

(2) Applying causal learning and inference to diagnose and recover
system issues is an important and active research topic.

(3) The experimental studies are solid and extensive. It covers three
different SOMs (TX1, TX2 and Xavier) and five workloads. The applicability
of the diagnostic and repairing procedure is well evaluated.

Significant Weaknesses
----------------------
I am concerned about the causal methods used in this paper.

(1) The causal learning method is an "ensemble" of two different structural learning
techniques. The technique used to resolve the conflicts between the two different 
methods is not rigorous at all and the validity is doubtful. 

(2) Drawing causal conclusions with counterfactual inference methods, in general, 
requires many hefty assumptions/conditions, such as identifiability, faithfulness and 
unmeasured/unobserved hidden confounders. These assumptions and conditions may not hold in real system settings 
and it is not easy to bridge the gap. It is important that for system applications, these conditions and assumptions 
are well taken care of . I did not see this paper discusses enough or contributes to reduce the gap.

(3) This paper selects a few top-ranked paths (default: top three paths) in the learned DAG, 
and then maps these few paths to causal explanations of performance issues. This is
also not strict though. Will the top paths well cover the causal knowledge? 
If a large number of paths are needed to well cover the causal knowledge, selecting only a few top paths seem problematic.

(4) Another typical challenges of applying causal inference to system applications is scalability. 
The paper also admits that a technical challenge is that the configuration
space is combinatorially large. But I only see about 13 variables in the experiment part. 
More importantly, the major structural learning method applied in the paper (i.e., FCI) 
also does not scale up to high dimensional settings (RFCI improves the efficiency of FCI a lot for high-dimensional structural learning). 
Will the problem scales up to more configurable variables in real systems? Many systems nowadays are micro-service architectured, 
each micro-service has its own configurables but jointly/interactively
impact overall system performance. In this setting, the total number of variables largely exceeds 13.

Comments for author
-------------------
(1) In Section 4.1. The study is not truly observational study. The data is collected 
with controllable experiments where configuration variables are manually set to 
randomly chosen values. If you have controls over all the variables, why not doing randomized 
experiments to infer causal effects? Truly randomized experiments will also indirectly eliminate 
all the unmeasured hidden confounders. Your data is not like traditional observational data while some variables, 
such as human age, are imbalanced between the treatment and control group in observational data, but you have no controls over it. 

(2) In Section 4.1, the hybrid method of FCI and NOTEARS seems problematic. 

a) You use a hybrid of FCI and NOTEARS for DAG learning. For some edges in the DAG,
you choose the result to be in accordance with NOTEARS, while the others, you choose
to go accordance of FCI. An example is that for bidirectional edges, the result goes in accordance 
with FCI while for partially directed edges, the result goes in accordance
with NOTEARS. What if both of them are incorrect? What if only one of them is correct while you chose the wrong one?

b) If there is a unmeasured confounder and it is implicitly represented by a 
partial directed edge (solid arrow with circle at tail) in the FCI PAG. If it corresponds
to a directed edge (plain solid arrow) in the NOTEARS DAG, you choose to replace
the partial directed edge to a directed edge (in accordance with NOTEARS), will this
just eliminate the unmeasured confounders? How do you deal with hidden confounding bias?

c) You claim that it is very important to capture intrinsic non-linear interactions between options. 
But NOTEARS is in fact a continuous optimization technique for learning only linear SEMs (Structural Equation Model). Is this valid?


(3)In Section 4.2,  you select the top k paths (default: k=3) in the learned DAG. Will the top paths 
well cover the causal knowledge? How do you know k is large enough? If k is very large and you extract 
a great number of paths, how could you interpret that into causal constitutions? Besides, if the averaged ATE 
of causal paths are evenly distributed (long tailed ATE distribution over paths), selecting only the top ones 
while filtering the rest is obviously problematic.

(4)In Section 4.3, the repairing procedure is basically exhaustive search for highest 
ITE over all possible configurations (in the repair set). Though the top selected causal paths will 
reduce the the size of the repair set a lot, but it is still exhaustive search and may fail to scale. 
When there are many selected paths and all the paths include a large number of decision variables, 
exhaustive search and frequent inference over the large DAG is computationally prohibitive. 

(5)In Section 7.2, you claim that your approach is much faster than Bayesian Optimization (i.e., PESMO). 
The speed of Bayesian optimization is largely dependent on the complexity of learning step, the complexity of the "argmax" 
step and the intensity of exploration. Did you try different Bayesian optimization models ore PESMO with different hypeparameter 
settings? In general, my understanding is that causal inference is for analysis but not for control and black box optimization 
techniques are more suitable for finding optimal repair.

Novelty
-------
2. Incremental improvement

Writing quality
---------------
4. Well-written

Experimental methodology
------------------------
4. Good

Overall merit
-------------
2. Weak reject (This paper should be rejected, but I'll not fight strongly)



Review #656E
===========================================================================

Paper summary
-------------
Cauper is a system for automatically inferring causal dependencies between configuration parameters and observed performance metrics, and for reasoning about ways to repair non-functional faults (like poor performance or energy consumption).  It draws on a substantial amount of work on probabilistic graphical models and other areas of statistics.  

Several 'textbook' techniques are combined to build a system that is able to bootstrap a model of internal dependencies from a small number of randomly generated configurations, and use that to drive an automated exploration of possible 'repairs'.  

The system is evaluated using a real-world bug database from several Nvidia ML embedded systems and compared against 5 previous works on automated diagnosis (based on ML and search/optimization).  It is shown to find good quality configuration changes in less time that the other methods.

Strengths
---------
+ Draws on considerable knowledge and expertise in the probabilistic models domain.
+ Provides an interesting overview of the capabilities of such techniques.
+ Applied to some real world configuration problems with reasonable success.
+ Compared against relevant alternatives using an impressive and apparently very time consuming study.

Significant Weaknesses
----------------------
- Arguably the wrong venue to be reviewing this work - though it is applied to systems problems, this pretty much only changes the names of the variables in the diagrams.
- The limitations of the described techniques are not well explored.
- Very unclear how well Cauper would scale to larger and more complex scenarios (with many more variables and more complex configuration spaces) - both in terms of the diagnosis quality and whether the search could be parallelized
- Requires online trials for diagnosis - which is not always feasible.

Comments for author
-------------------
Thankyou for submitting your work to Eurosys21. Over my career I have been exposed to a variety of probabilistic methods and inference techniques, and it's always interesting to come across some new ones and see how well they can be applied to systems problems.  Both FCI and NOTEARS were new to me and I needed to go and read up about them.

I have seen various papers like this in systems conferences that aimed to do root cause diagnosis from observable performance counters. They often include have a nice working example that exhibits strong correlation and the systems reader will think "er, yes... those two counters basically measure the same thing".  In this paper, that wasn't the case - but mainly because I have no idea what 'GPU growth' might mean! ;-)

But this brings me to a more substantial point - while it is interesting for a systems audience to read about some new techniques, they are not best placed to peer review the contributions which are clearly in the statistical learning field.  

I appreciate the huge amount of work that was involved in the evaluation of this system on a real world dataset, and Cauper seems to produce better automated diagnosis results that the other ML/search techniques you compare against.  However, I did not get a lot of insight about the systems aspects of your techniques, e.g. How easy would it be to apply in other scenarios?  How scalable/parallelizable is it?  What are the ways in which this could go wrong or be misapplied?  

# Lower level comments

Figure 1... this would perhaps be easier to understand if the term "GPU growth" (and other variables) meant anything to the reader. This appears to be the name of some performance counter specific to a piece of NVidia hardware, but might as well be X, Y or Z.  There is no helpful systems intuition here (at least for me).

Similarly, on p7, "swap memory" being a probable root cause comes across as borderline gibberish.

Design 

Your work builds on several previously published techniques - that I'm assuming are commonly known in your field (at least many of the references come from textbooks by Judea Pearl!) The two main parts also seem to fall into that category:

Fact Causal Inference (FCI)

NOTEARS[102]

You provide a high level description of these algorithms but I don't come away with an idea of how expensive they are, e.g.

> To generate a DAG, NOTEARS learns an adjacency matrix
from the observational data.

The description of NOTEARS is quite abstract and doesn't appear to mention how the data is used in updating the adjacency matrix (which it surely must be)

I'm also not 100% clear if there were new techniques you needed to invent for this work, or whether it was a case of plugging together some well known and tastefully chosen algorithms?

4.4 Incremental learning

> we generate a new configuration using the
recommended repairs from Eq. (8). We reconfigured system
with the new configuration and we observe the system behavior.
If the new configuration addresses the non-functional
fault, we return the recommended repairs to the developer

How expensive is this in your case?  Presumably to run one of your 5 workloads long enough to get some statistically significant observations of thermal load/energy takes a while?  Was this time chosen by hand?

5 Case Study

> Cauper could diagnose the root-cause of the misconfiguration
and recommends a fix within 24 minutes.

I'm not sure how to interpret this statistic...  How much of this time is spend in reconfiguring/building/deploying and measuring configurations?  How many configurations needed to be explored?  How would this time scale with a larger number of variables or configuration options?  (what's the inherent complexity - or does it depend on how 'obvious' the causal relationships are in the observed variables)

6 Experimental setup

In places it is unclear which parts of this section are *required* to train/use Cauper and which are purely part of building a labeled test dataset, e.g.

> Data Collection.We exhaustively set each of configuration
option to all permitted values. Note, for configuration options
that were continuous we choose 10 equally spaced values
between the minimum and maximum permissible values

> We create a ground-truth data by inspecting
each configuration labeled faulty in Fig. 5 and identifying
their root-causes manually. 

Is this tractable?  What happens with values that are unbounded and where sensible configuration values may not be uniformly distributed.  What do you do with inconsistent/illegal parameter combinations? (these presumably will get 'learned' but if 99.999% of configurations are invalid/nonsensical this may take a while)
 
Repair quality metric:

This metric seems to assume a lot about the distribution of the variables that you are measuring.  It can obviously be used to compare two repairs (i.e. it's a metric) - but your abstract quoted '14% better' as though this meant something.

7 Evaluation

> This section compares Cauper with four state of-the-art ML-based methods for fault diagnostics, namely...

I am impressed that you compared against these schemes given the huge amount of time this would clearly need to collect data and evaluate results.  

However, I don't have a good idea as to what it means to apply these methods.  Is this a matter of running some existing library code (or R program) against a spreadsheet of values?  Or is this a more procedural/algorithmic process that involves automating trial experiments to measure potentially novel and unseen configurations?

Gain - this metric seems arbitrarily non-linear.  How does it weight the various 'target metrics' or does it just consider the one that was 'faulty'?   

What happens when there are a very large number of target variables that should not be adversely affected when 'fixing' the problem variable(s)?   (I see that Sec7.2 describes a problem like this for SMAC - but is Cauper immune to such unwanted repair side-effects?)

Wallclock Time:

It would be good to break down what this includes.  How much is automated?  How much requires user intervention? How much is parallelizable?  

> Since Cauper uses incremental
learning with only 25 initial samples, it is much faster. On
average, Cauper is 7× faster than ML-based methods.

This seems a strong conclusion to make from a limited number of datapoints.


Nits:

> There believe there are two reason for this

Novelty
-------
2. Incremental improvement

Writing quality
---------------
4. Well-written

Experimental methodology
------------------------
4. Good

Overall merit
-------------
2. Weak reject (This paper should be rejected, but I'll not fight strongly)



Review #656F
===========================================================================

Paper summary
-------------
The paper presents CAUPER, a causal performance debugging that enables users to identify, explain, and fix the root cause of non-function faults early.  The paper uses GPU performance issues a a showcase.

Strengths
---------
- Answers what if questions.  e.g. "What would be the effect of changing another configuration X"?  "What is the effect of CPU growth on latency if the available swap memory was 2GB?"
- Use novel causal models to express complex interactions between the configurations and the performance objectives with a rich graphical representation. Specially, the use of causal structural discovery algorithms [86, 102]. 
- The paper has study 1000 posts on NVIDIA platforms, and found 47 performance issues.
- Compare with the state of the art such as delta debugging, CBI, BugDoc, EnCore.
- Evaluation dataset is robust.

Significant Weaknesses
----------------------
- The "mathematical" model is unclear if it's scalable and how general.
- A lot of "we do ..." (seems to be a lot of manual effort) as opposed to more "the model does ..." (which is a more automated way if ML models are used).
- Depends on some observational data.

Comments for author
-------------------
Great work! I enjoyed reading it.  I have some questions, doubts, etc. but overall I think this paper warrants an acceptance.  As listed above, there are more pros than cons.

"We gather a few dozen samples of observational data" -- I think this is as you state, a limitation of the techniques that you kind of need to have good samples.  While if you use ML, you can just dump as much data to the model.

"We build a dense graph by connecting all pairs .." -- Here is where I got worried about the overall approach.  Who is "we" here? If "we" is a human, then how general/scalable is the problem?  How much effort one must put into to get a reasonable graph that accurately depicts a complex system?  If "we" is not human but rather your analytical modeling, then please change all the "we do ..." to the right subject.

This is counterintuitive to what you mentioned in the introduction where you said ML will have issues when there are many configurations. To me, that's where ML will impress us, we just dump a lot of configurations, values, and observable data, and ML can help us connect the dots.   ML is more scalable, but yes, I agree with you, it will be less accurate.

Ranking causal paths "For further analysis, we use paths with the highest causal effect." -- This also worries me a bit. It seems you're assuming there is one dominant factor.  But definitely there are performance-configuration relationships that are multi dimensional.

"Table 3a" -- where?

Some user study would be interesting.  e.g. give a bad command line to compile the system or run the system, and ask the users why the performance is bad, and ask them to run CAUPER and uses the recommendations.

I like how you can quantify things in the evaluation.  I think your dataset is valuable and other people can use the same dataset and build better models/solutions without going through the hassles buying the devices, etc.

I recommend the authors to find a better title that can bite more audience :)  I think what is cool in this paper is the use of GPU performance faults, which matters a lot for many people these days.  While configuration debugging is important, it's an almost overcrowded field.  But if you put something like "Causal Performance Diagnosis (or Debugging) of GPU Non-Functional Faults", it might attract more audience.  In other words, I might be interested in watching a Youtube video of "How I make my Tesla 2x faster" than just "How I make my car 2x faster" :)

Novelty
-------
3. New contribution

Writing quality
---------------
4. Well-written

Experimental methodology
------------------------
5. Excellent

Overall merit
-------------
4. Accept (Good paper, I will advocate for it)



R-AuthResp Response by Rahul Krishna <i.m.ralk@gmail.com>
---------------------------------------------------------------------------
Dear Reviewers, 

Thanks for the constructive feedback! We'll incorporate all the content-/presentation-issues in the next revision.

#656A;#656D;#656E---Scalability
---

CAUPER was tested with 28 options which can have $\approx5-25$ Million valid configurations. On larger configuration spaces, our approach can be extended as follows:

**Building:** Causal discovery algorithms can be modified for thousands (even millions) of variables with small sample size (<1000) with high precision and recall, e.g., ParallelPC and FGEC. As our target systems had $\approx30$ configuration-options (dimensions), we chose simpler discovery algorithms 
(FCI+NOTEARS). We may incorporate sophisticated causal structure discovery for high dimensional systems. 

**Path discovery:** The causal graph G=(V,E) for many real-world problems has shown to be sparse (Kalisch2007;Colombo2014). The  average degree of each vertex is usually $\leq3$ (generally |E| = O(|V|)) ([bnlearn](https://www.bnlearn.com/bnrepository)). Our experiments also confirm this (our avg. degree=2). Thus, when CAUPER scales to 100+ configurations, useful causal paths will grow linearly (not exponentially). 

**Counterfactual repair:**  An exhaustive search over the paths (even on top-k paths alone) may be a bottleneck. In practice, this wasn't limiting because: (a) the search happens on a subset of all the configuration options (i.e, those in the path); (b) no additional time is spent measuring every candidate repair on the real-system, instead, the outcome is estimated offline from the existing model. Therefore, exhaustive search was relatively fast ($\approx5$ seconds per-evaluation on average). For larger configuration spaces, we may use better search strategies.

#656B; #656C#; 656D,#656E---Causal-Discovery Algos, Orientation, and Correctness.
---
**Choice:** The task of learning correct causal structures is NP-hard (Chickering2004) guaranteeing asymptotic correctness at best.  In practice, it's best to use expert judgment to validate the correctness of causal graphs, but such expertise can be impossible to have as the number of configuration options increases. Thus, we use a hybrid of two off-the-shelf discovery paradigms chosen based on two complementary assumptions---FCI is a statistical method that can handle hidden confounders, and NOTEARS (an optimization approach) can offer confidence scores for edge direction by relaxing the assumption of hidden confounders.  

**Orientation:** Generally, we choose FCI over NOTEARS since FCI highlights hidden confounders (bidirected edges). Partially directed edges (e.g, o--->) may appear in FCI indicating weak _statistical_ evidence for directionality (due to insufficient data/latent confounders), only there we use NOTEARS relaxing the assumption of latent confounders. If NOTEARS produces an edge with this relaxed assumption we keep the directed edge.  

**Correctness:** The resulting causal graph may be approximate and incomplete. Instead of a (non-automated) manual refinement of the causal model, a greedy refinement strategy is used to incrementally update the causal graph with more samples. We use experimental metrics (gain) as a heuristic to determine if the causal model is approximately correct to detect and repair the faults.

#656A; #656E---Data Collection and Ground Truth
---

We chose configuration options based on NVIDIA/Tensorflow's guides and tutorials. For evaluation, we randomly sample permitted values using a uniform distribution (we'll explore other sampling strategies in future work). For each sample, latency, energy, and heat is measured 5 times and averaged. Our collection budget is 24 hours per software/hardware. For 5 software, 3 hardware, data collection took 15 days. From this data, we find the non-functional faults and we manually find the fix that achieves the best performance. These fixes are our ground truth. If CAUPER recommends fixes to the same options as our manual fixes, then the accuracy, precision, and recall will be high.

**Note:** We discard all invalid configurations (during data collection and iterative learning) to prevent learning incorrect relationships.

#656B;#656C;#656F---Design Considerations
---

**Configurations:** We use the default software and hardware configurations options and refer to system documentation (of NVIDIA/Tensorflow) to include additional performance-related configuration options. The user may include additional configurations, but as the number of chosen configuration options grows, they'll need larger numbers of samples, which can be expensive.

**System Events:** Common system-events reported by `iperf` can be used. Depending on the task, additional system events can help enrich the causal graph. But this may incur instrumentation cost.

**Counterfactual-Queries:** Current work manually generates counterfactual expressions (eq. 5) for common user queries: improve performance (e.g., latency), keeping everything else unchanged. In the future, we hope to develop a more principled domain-specific-language (DSL) to convert any arbitrary user query to a counterfactual expression in a fully fledged framework.


-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-


**DETAILED RESPONSES**
---

# **Review #656A**

**Q1.1 Convergence and Local Optima?**

Causal discovery methods can only offer asymptotic convergence guarantees (Spirtes1999). Thus, our approach uses a greedy heuristic where we terminate once the causal graph can provide a suitable repair to fix the non-functional fault. Since CAUPER is not an optimization technique we do not seek a global optimum.


**Q1.4 How CAUPER prevents non-deterioration?**

We account for non-deterioration of other variables by formulating the counterfactual expression (eq.5) to ensure that fixes to any one target variable (eg, latency) don’t negatively affect other target variables (eg, energy/heat).

# **Review #656B**

**Q2.1 Why can't orientation direct all edges.**

Edge orientation is an automated process that depends on the amount of available data. Sometimes, there may not be enough data to determine the orientation of some edges resulting in partial edges.

**Q2.2 No. of observations vs. no. of partially directed edges.**

The number of partially directed edges should in theory reduce with the number of observations provided. While the theoretical upper bound is hard to establish, we will include a sensitivity analysis to offer empirical evidence. 

**Q2.3 How can one discover and specify which configuration variables to consider and which system events to model?**

Discovering which configuration variables to consider requires some domain expertise. In addition to frequently used defaults, we can choose configuration options based on software and hardware documentations/guides, tutorials.  For systems events, we may use the events reported by  off-the-shelf profiling tools like iperf, or NVIDIA perfworks.  We'll clarify these in our next draft.

**Q2.4 Edge orientation manual vs. ensemble trade-off.**

Manual orientation is generally the most accurate, but they require a lot of domain expertise, and become intractable where the number of configuration options are high. 

# **Review #656C**

**Q3.1 Is FCI + NOTEARS just a standard?**

There are several other methods (statistical and optimization methods) for causal discovery that make different assumptions (e.g., discrete/continuous values, etc). We'll provide a detailed explanation of when and how to use other methods in our next draft.

**Q3.2 How does CAUPER get from  "how to improve my latency?" to the counterfactual statement.**

In the current work, we manually convert the above textual query to the probabilistic expression on eq. 5 by assuming that the user wants to reduce their latency, given everything else stays the same. In the future, we plan to develop a more principled domain-specific-language to convert any user query to a counterfactual expression.

# **Review #656D**

**Q4.1 FCI+NOTEARS Hybrid--Edge orientation correctness.**

For most edges, we choose FCI over NOTEARS since FCI indicates hidden confounders with bidirected edges. Sometimes, partially directed edges (o---o and o--->) appear indicating weak and partial statistical evidence for directionality (because the latent confounders), only in such cases we use NOTEARS relaxing the condition (by assuming no latent confounders) to detect an edge. If NOTEARS produces an edge with this relaxed assumption we keep the directed edge (assuming no latent confounder).  

We acknowledge the incompleteness of this approach. To address this, we refine the causal graph with incremental learning to address the inconsistencies with more samples. Since it is hard to determine the true causal graph -- we use experimental metrics (gain) to determine if the causal model is approximately correct to discover a fix to address the non-functional fault. 

**Q4.2 Causal sufficiency, identifiability, faithfulness assumptions, and unmeasured confounders.**

We implicitly ensure our counterfactual query is identifiable. We ignore non-identifiable paths and queries. 
Unmeasured confounders are accounted for by FCI (indicated with bidirected edges), and this is accounted for during counterfactual query evaluations. Faithfulness is a necessary assumption to be made inorder to build a causal graph, however it is not an easily-testable assumption in practice. Violations could result in incorrect/sub-par repairs. We'll discuss these in detail (with empirical evidence) in our next draft.

**Q4.3 Why not do random interventions? Data is not like traditional observational data where some variables are not intervenable.**

We avoid inferring causal relationships with random interventions because each intervention must be measured by deploying the system and this can take very long to run and validate.  Further, like traditional data, many of our measured variables are in fact non-intervenable (e.g., system events like cache miss ratio, major faults, minor faults, etc.).

**Q4.4 Choosing top-k paths**

k is a tunable hyperparameter. Time/budget permitting, we may increase k further. But if we increase k to a large number, counterfactual repair generation may take too long and this is an important trade-off to consider. In general, the distribution of ACE scores was skewed (top-k paths had considerably larger ACE than the rest). For our use case, empirical evidence (which we shall add to our draft) showed k=3 performed as well as k >3. 

**Q4.5 Repair generation is exhaustive, even if there are only k paths.**

We acknowledge that there may be a bottleneck with an exhaustive search over the paths (even if it's only on top-k paths). In practice, this wasn't very limiting because the search uses counterfactual reasoning over existing data. We spend no additional time measuring each repair on the real-system, the outcome is estimated from the existing model (and it is done offline), therefore, measuring large combinations was still relatively fast (it takes roughly 5 seconds to evaluate all repairs to find the best candidate).

**Q4.6 Different BPO's or hyperparameters.**

BPO hyperparameters were chosen after extensive tuning. We used the hyperparemeters that gave us the best models. PESMO, for multi-objective optimization, was used with GP as the surrogate model. And, we used the Matern covariance function for the GPs. The acquisition function is minimized using L-BFGS. The gradients of the acquisition function are approximated by the differences as suggested by the original implementation of PESMO.  For single-objective optimization, we used SMAC for minimization with GP with a number of restarts to be 20. We set the maximum iteration to 200. 

# **Review #656E**

**Q5.1  How expensive is incremental learning, reconfiguring/building/deploying for a fix?**

The wallclock time reported includes _only the total time to discover a fix_ for all misconfigurations. Additional time to setup, build, and deploy a new system is subjective depending on factors such as workload size and the hardware. This additional time applies to all methods.
 In our setup, each step of incremental learning takes avg. 2 minutes and involves: (1) counterfactual query evaluation (15--20sec avg.), (2) reconfiguring/building/deploying recommended fix (avg. 70-75sec), and (3) updating causal model (avg. 30s)


**Q5.2 How did you compare with other ML methods?**

We implemented the other approaches and procedurally compared the repairs offered by each method with CAUPER. We have made our implementations available in our replication package with detailed instructions on how to use them. 

**Q5.3 What happens when there are a very large number of target variables that should not be adversely affected when 'fixing' the problem variable(s)?**

CAUPER is specifically designed for multi-objective problems where multiple variables are involved. Users of CAUPER incorporate this into the counterfactual question to ensure fixes don't affect them. We enforced this as an implicit constraint in CAUPER for the 3 target variables studied here. For example, when reducing latency, we enforce (in eq.5) that the heat and energy-consumption must remain the same.

**Q5.4 Learning from 25 samples is limited for conclusion.**

We agree, we use 25 samples (this could be varied depending on the dimensionality, i.e., size of the configuration space) as our initial sample set but we _incrementally increase the sample size_ and update our causal model until we find a repair. The final sample size was at most 100 samples (a small fraction of what other methods need).

# **Review #656F**

**Q6.1 Who is "we"?**

Apologies, "we" refers to analytical modeling, not the human. We'll change the subject.

**Q6.2 Aren't performance-configuration relationships that are multi dimensional?**

Each causal path is a _unique_ combination of configuration options leading to the performance. By choosing the top-k paths, we account for various combinations of performance-configuration relationships.

**Q6.3 User study**

This is our immediate next step-- we're in contact with NVIDIA developers to get their feedback on using CAUPER. 

**Q6.4 Better Title**

Thank you! We'll try to change the title along these lines.

REFERENCES
---

**[Kalisch2007]** M. Kalisch and P. Buhlmann. Estimating high-dimensional directed acyclic graphs with
the PC-algorithm. J. Mach. Learn. Res., 8:613-636, 2007.

**[Colombo2014]** D. Colombo, M. H. Maathuis, M. Kalisch, and T. Richardson. Learning high-dimensional directed acyclic graphs with latent and selection variables. Annals of Statistics, 40(1):294–321, 2012.

**[Chickering2004]** Chickering, D. M., Heckerman, D., and Meek, C. (2004). Large-sample learning of Bayesian networks is NP-hard. The Journal of Machine Learning Research, 5,
1287–1330. 

**[Spirtes1999]** P. Spirtes, T. RIchardson, and C. Meek. Causal discovery in the presence of latent variables andselection bias. In G. Cooper and C. Glymour, editors, Computation, Causality, and Discovery,pages 211–252. AAAI Press, 1999.



Comment @A1 by Reviewer D
---------------------------------------------------------------------------
This paper was discussed at the meeting. While the reviewers appreciated the importance of the problem, everyone agreed that: (a) it is not clear what the main technical challenge in crafting the solution was (what was non trivial about combining the two techniques?) (b) it is not clear when the approach would not work, and (c) what scalability challenges the approach faces.
```

## Usenix Security (Security)
```
USENIX Security '21 Fall Paper #52 Reviews and Comments
===========================================================================
Paper #52 Ensembles of Many Diverse Weak Defenses can be Strong: Defending
Deep Neural Networks Against Adversarial Attacks


Review #52A
===========================================================================

Review recommendation
---------------------
2. Reject and resubmit

Reviewer expertise
------------------
3. Knowledgeable

Overall merit
-------------
3. Top 25% but not top 10% of submitted papers

Writing quality
---------------
4. Well-written

Paper summary
-------------
The work presented designs a generic defensive framework for using an ensemble of models trained on diverse training data transformed prior to input. The combination of these different transformation reduces the error rate when adversarial examples are provided in zero-knowledge, black-box, and white-box attacks. Thorough evaluation is provided and future work for additional experimentation.

Strengths
---------
* Very detailed and thorough evaluation both in terms of security, as well as performance impact
* Generic and model-agnostic design creates a trade-space for performance and security
* Well-written and detailed theoretical and empirical analysis
* Well thought-out research questions and interesting leads for future work

Weaknesses
----------
* Due to paper's information density and length, some graphs were difficult to read, e.g. Figure 4, is the performance hit on clean samples ~2-5% or ~10-15%? 
* Evaluation focused primarily on extant attacks not designed for this type of defensive model
* Weak link between the transforms to diversity, would have been nice to use the metric of diversity defined to drive the selection of transforms for evaluation (i.e., are some subsets of transforms better and could use fewer WDs?)
* Insufficient details on claims that a white-box attacker attacking ATHENA itself would be blocked
* Insufficient discussion on how this is different from adversarial training either a single model, or an ensemble from the set of all transformed inputs.
* A very mixed bag of evaluation increase difficulty in making apples to apples comparison (various model types, differing attacks in different experiments, [seemingly] arbitrary values chosen for WD #s based on test suite (MNIST or CIFAR)

Comments for author
-------------------
Great work, and well detailed! I am pleased to see such significant evaluation and detailed analyses. Overall, I think the ATHENA framework is a nice improvement, but I think the paper could be strengthened by comparing ATHENA to other similar approaches, and working to determine where the remaining attack surface is. Many of these adversarial AI papers turn into a cat and mouse game, and I think better understanding how this framework changes that would help it stand out.

It may help to mention more explicitly the research questions section in the Introduction, I think they are the most interesting abstract contribution (obviously the framework is useful) and they felt a bit buried.

There were a few typos, these are the ones I caught, but a detailed edit pass may catch more:
* Nit: Last paragraph before Sec. V typo: "...ATHENA can even blocks..."
* Nit: RQ1 type: "Fiversity..."

One final nit: it seems like almost every defensive paper is titled ATHENA, it may help stand out if you use a different name.

Requested Changes
-----------------
Starting from the title, there is a claim that diversity breeds robustness, but the metric for diversity is buried at the end of the paper, and it did not appear to influence the design of ATHENA. I would like to see an analysis of the transformations and the diversity therein, and how that diversity leads to better/worse performance/security. Does the inclusion of some transformations versus others impact performance?

I'd like to see an evaluation of how ATHENA compares with similar designs, viz., adversarial training of a single model using the transformed training data as a larger training set, and training the models in an ensemble against a "slice" of the transformed training data. By having $k$ WDs, you are essentially multiplying the training data set by $k$, I am curious how using that larger set in different ways impacts performance.

Finally, I think more detail is needed on the selection, generation, etc. of the transforms listed in Table V. I've seen other work where random pixels were ignored/blacked out as part of a robustness transformation, and I didn't see that in the list. Going back to first principles and using the diversity metric to build the set of transformations will help better understand the true efficacy of the design versus the random selection of some chosen transforms.

Questions for authors' response
-------------------------------
How does this work differ from that highlighted by the other reviewer? Please ensure the novelty is clear.



Review #52B
===========================================================================
* Updated: 17 Jan 2021 12:58:26am PST

Review recommendation
---------------------
1. Reject

Reviewer expertise
------------------
4. Expert

Overall merit
-------------
1. Bottom 50% of submitted papers

Writing quality
---------------
4. Well-written

Paper summary
-------------
This paper makes a bold claim, and aims to contradict the claims of
the paper "ensembles of weak defenses are not strong" by introducing
an ensemble of many weak defenses (to adversarial examples) that
together is strong.

Strengths
---------
+ Challenging pre-existing ideas is good! Especially for ideas that
  are "old" (ML-time) and we might now be able to understand better.

+ Defenses to adversarial examples are hard and interesting

Weaknesses
----------
- Misses extremely similar prior work (CVPR 2019), and thus the novel
  contributions are very limited.

- Poor evaluation focuses mostly on attacks that are uninteresting.

Comments for author
-------------------
There are two high-level concerns with this paper.

First, the idea of using many weak defenses to obtain robustness has
already been done last year at CVPR (Raff et al. 2019):

https://openaccess.thecvf.com/content_CVPR_2019/papers/Raff_Barrage_of_Random_Transforms_for_Adversarially_Robust_Defense_CVPR_2019_paper.pdf

does almost exactly what this paper does, down to applying random
transformations before a classification neural network. Both papers
get strong results, and so this papers contributions are very limited.

This is made worse by the fact that this paper does not cite Raff
et al. 2019. There may be some important difference the authors
can point to, but without a comparison the contributions of this
paper look small.


Second, the evaluation has some serious problems.

After reading the introduction I am extremely worried about how
this paper is going to go. Currently, it looks like there is going
to be a "zero-box" attack and a black-box (query) attack for most
of the results, and then "white-box" is going to study FGSM.

Then, getting to IV.A.C the paper makes the argument that

"It is important to verify this weak model, because failing this
test implies that the stronger tests under adaptive attackers will
also fail [5]."

This misunderstands the critical piece of security papers: an
attack paper can break something zero-box and t's interesting,
because that shows a defense is weak. Defense papers should not
do the same. This paper cites, of all things, "On evaluating
adversarial robustness" for why this is an interesting threat
model. However this paper explicitly says

    Along the same lines, there is no justification to study a “zero-knowledge” (Biggio et al.,
    2013) threat model where the attacker is not aware of the defense. “Defending” against such
    an adversary is an absolute bare-minimum that in no way suggests a defense will be effective
    to further attacks. Carlini & Wagner (2017a) considered this scenario only to demonstrate
    that some defenses were completely ineffective even against this very weak threat model.
    The authors of that work now regret not making this explicit and discourage future work
    from citing this paper in support of the zero-knowledge threat model.

As a result I am not going to evaluate the results of the zero-box
evaluation in this paper, because I do not believe they provide
any meaningful insight.

Turning to the adaptive, white-box evaluation. The first half of
this evaluation uses FGSM, an extremely weak attack. Again citing [8]

    The Fast Gradient Sign (FGS) attack is a simple approach to generating adversarial examples that
    was proposed to demonstrate the linearity of neural networks (Goodfellow et al., 2014). It was
    never intended to be a strong attack for evaluating the robustness of a neural network, and should
    not be used as one

What remains is 1 column of useful white-box evaluation. While this
is well done, this is insufficient to actually convince me that the
results stated in this paper are justified.


More minor comments:

If one is going to make Figure 1 appear on the first page, it will be
the first thing people look at after the abstract, and should be
understandable after reading the abstract. If not, put it on the
second page. As it currently is, I can not understand anything
that's going on in this figure on the first pass of the paper.
What is shift? What is rotate? Why are they interesting? I assume
"Diverse" is the proposed technique?

Similarly, the first time that terms are used it helps to define
them. For example, I happen to know what CW means without a reference
or definition, but other readers may not. Similarly, the first use
of the acronym AE is used without definition. FGSM is used without
definition the first time, as well.

Finally, are the authors *sure* that they mean CIFAR-100? The 100-class
dataset subset of tiny images? Or do they mean CIFAR-10 (with dog/airplane/
cat/boat/etc). To the best of my knowledge adversarial training does not
work well on CIFAR-100, and the claims are far too good for this paper
to be talking about CIFAR-100. If wrong, this is a critical oversight.

Reviewer feedback on authors' response and online discussion
------------------------------------------------------------
This paper proposes an interesting idea, however the response does not convince me that the proposal is technically correct. The defense would be well served by (1) a comparison to prior work that ensembles together many components, even if less efficient , and (2) a strong adaptive attack evaluation that uses something more powerful than FGSM.



Review #52C
===========================================================================
* Updated: 13 Jan 2021 9:17:21am PST

Review recommendation
---------------------
2. Reject and resubmit

Reviewer expertise
------------------
3. Knowledgeable

Overall merit
-------------
4. Top 10% but not top 5% of submitted papers

Writing quality
---------------
4. Well-written

Paper summary
-------------
The paper proposes a flexible and extensible framework for building generic and effective defenses against adversarial attacks through the use of ensembles of many weak defenses.  Experiments included studying the effectiveness of 72 transformations for MNIST and 22 transformations for CIFAR-100 evaluated against 4 classes of threat models.  The paper motivates the understanding of why weak defenses work and why diversity is important. Finally, the paper includes an understanding of the overhead required for such an approach.

Strengths
---------
+ Very relevant research questions that span the adversarial space and addressing the overhead of such a system.
+ Demonstrates the generalizability of the framework to different types of models and ensembling techniques.
+ Includes differing adversial training results, including FGSM, PGD, CW, etc...

Weaknesses
----------
- The paper talks in-depth about the applicability across models and different types of attacks, however, doesn't show an example of how this framework would be used or how it would be extended for different domains.
- The paper isn't necessarily novel in that ensembling WDs has been shown previously (and several of these approaches are included in the references), what might be better would be to include ideas towards decreasing the compute costs and memory of n-ensembles.

Comments for author
-------------------
The paper proposes a flexible and extensible framework for building generic and effective defenses against adversarial attacks through the use of ensembles of many weak defenses. I especially liked the completeness in the evaluation across the many different forms of attack. 

It would be interesting to show how this approach could be used or extended to different domains from the image processing examples shown.

Requested Changes
-----------------
The paper talks in-depth about the applicability across models and different types of attacks, however, doesn't show an example of how this framework would be used or how it would be extended for different domains. It would be good to include this and in particular to show how diversity leads to better security within these domains.

Including ideas towards decreasing the compute costs and memory of n-ensembles is an important area that is overlooked within the paper. Comparing this with other approaches and showing impact on performance and ways to mitigate.



Review #52D
===========================================================================

Review recommendation
---------------------
2. Reject and resubmit

Reviewer expertise
------------------
4. Expert

Overall merit
-------------
2. Top 50% but not top 25% of submitted papers

Writing quality
---------------
3. Adequate

Paper summary
-------------
The paper presents Athena, a flexible and extensible framework for building generic yet effective defences. Authors tackle a very hard problem, and even more so because they decided to evaluate their performance on CIFAR-100. Authors evaluated performance of their system in four different setups, differing by adversary.

Strengths
---------
Ensemble learning is an interesting avenue against adversarial examples

Evaluation captures both black-box and white-box attacks

Evaluation includes CIFAR100

Weaknesses
----------
Lack of detailed comparison with related work 

Missing justification for the transformations included in the framework

Certain choices in the experimental setup are not well understood

White box evaluation performed with single-step gradient descent (FGSM) rather than multistep (BIM, PGD)

Empirical evidence does not support the claims made in the introduction

Incorrect claims about inference time

Comments for author
-------------------
The paper makes an intersting observation that diversity in ensemble learning promotes generalization (average case guarantee), so it is interesting to study how it can help with robustness (that is a worst case guarantee). The robustness guarantee provided here is not a formal one, but empirical. For this reason most of my review focuses on the experimental setup and in particular the ways it can be strengthened to provide sufficient evidence for the claims of robustness.

Before I comment on the experiments, I also wanted to come back on the intuition put forward with respect to estimating the gradient's direction. It is correct that adding more non-linearities (here achieved by increasing the size of the ensemble) will make optimisation harder and therefore the adversary will have to spend more compute to find adversarial examples. However, this does not necessarily mean they will have to introduce a larger perturbation (in terms of the norm of the perturbation itself). 

To quantifying how much harder (in terms of perturbation norm) it is to attack ATHENA, based on this intuition, the HSJA results are a step in the right direction. However results from Fig 8 raise several questions. Is an undefended model the best baseline to compare against? Why not compare against an adversarially trained model or another defended model? What happens if instead of 12 models, 1 / 3 / 5 are present in the ensemble? Is the use of the soft ensemble important here? The attack stagnates despite the increasing budget: do the results include random start / restarts. Is the query budget sufficiently large? Even smaller systems (e.g., MagNet) required orders of magnitude larger query budgets when attacked under the white-box threat model (where the adversary has more information than in Fig 8 here). Answering these questions should help strengthen the comparison made here and the intuition for why the ensemble is more robust if it is.

Note that the framework is presented as generic but some of the transformations would not apply to all datasets. First, the transformations are largely vision-based. Second, if we consider a rotation of 180 degrees, one would not expect MNIST to be invariant to such a transformation (a rotated digit is not the same digit anymore). This may explain the large variance of results on MNIST.


The results present several limitations: 

* Fig 1: no improvement is observed on MNIST, despite the values chosen for epsilon being relatively small (typically results are reported for eps ~ 0.25 under the l_inf norm). Same for CIFAR100, what motivates the choice of epsilon here? 

* Fig 1: it is odd that the error rate for rotate is always 100%. Is the underlying prediction always wrong even for legitimate test data?

* Fig 1 does not report the legitimate test accuracy, which will introduce a trade-off with the error rate on adversarial examples. Is this trade-off advantageous as the number of weak defenses in the ensemble increases? 


Additional surprising choices in the experimental setup:

* CW may not be configured properly given that in Fig 26 it performs worse them FGSM / BIM etc

* CW in Fig 29 doesn’t really correlate with diversity, is it fair to say that those two are related? 

* Fig 29 shows 2 model ensemble, how does that work? Why is FGSM at an epsilon of 0.3 not pushing the error down to zero whereas in Fig 26 it pushed all others into it. 

* What is 1.2 epsilon in BIM? (table 2 in appendix)

The comparison against prior work can also be improved. For instance, when comparing with adversarial training. The following claim is being made: ’When constructed using 4 or more WDs, all ensembles achieved competitive performance or even outperformed PGD adversarial training (PGD-ADT)’. However, the paper that is referred to to make this claim does not evaluate on CIFAR100. Furthermore, the present submission notes that the WRN was trained to 75% accuracy, when in 2016 WRN had achieved 81% on CIFAR100. In Fig 30, the test accuracy is in fact above 80 conflicting with the previous number reported. More importantly, looking at the results of the PGD-ADT network it becomes apparent that adversarial training did not converge properly: the results report >75 accuracy on clean data, whereas recent adversarial training of CIFAR100 reported between 59-69 accuracy (https://arxiv.org/pdf/1904.12843.pdf). What explains the significant increase in the results reproduced here? In addition, why does adversarial training fail quickly with increasing epsilons? I would recommend double-checking the experimental setup here to ensure a fair comparison with adversarial training. 

On the comparison to prior work: the related work also does not discuss in depth the literature on ensemble-based defenses to adversarial examples (e.g., feature squeezing to note one example). Findings reported in the present submission conflict with prior results (that ensembles do not provide significant robustness improvements) so this submission should clearly compare to prior studies of ensembles as a defense against adversarial examples. In the current submission, there is only one sentence describing robustness evaluations for ensemble-based defenses. The following pointer may also help to parse the literature: https://arxiv.org/abs/2009.13033  


Additional feedback:

The term adversarial attack is a bit of a tautology given that any attack is by definition adversarial. The term adversarial example seems more precise in this context.

The following claim ‘inference time is only limited by the slowest WD in the ensemble.’ is only true if one can fit all activations in memory, 12 WRN can be problematic in that regard.



Review #52E
===========================================================================

Review recommendation
---------------------
3. Major revision

Reviewer expertise
------------------
3. Knowledgeable

Overall merit
-------------
2. Top 50% but not top 25% of submitted papers

Writing quality
---------------
4. Well-written

Paper summary
-------------
The paper describes a framework to flexibly and generically defend against adversarial attacks, agnostic to the underlying learning model and architecture. To this end, the authors propose to use ensembles of classifiers (of different kinds), each operating on data modified by a different transformation. The results of these are aggregated, for instance, using majority voting. It is shown that the error rate can be effectively kept down for zero-knowledge and black-box settings. For white-box attacks and adaptive attackers, in turn, the method is stretched to its limits. Next to evaluating these different settings, the paper discusses 1) the ensembles' diversity, 2) the generality of the approach, and 3) the computational overhead.

Strengths
---------
- Well written. The paper is well structured, provides good background information for readers unfamiliar with adversarial examples, and is easy to follow.

- Generic framework. The proposed defense is a generic and extensible framework that is applicable to different transformations and learners. Researching a generic defense to attacks on ML is worthwhile.

- Variety of experiments. The authors inspect different datasets, various attacks, and distinct learners/architectures for all common threat models, providing a good overview of the method's capabilities.

Weaknesses
----------
- Practicability. The defense is shown to work for ZK and BB threats but performs significantly worse for WB attacks. This is in line with (He at al., WOOT 2017). Moreover, the promoted computational overhead for generating AEs is small.

- Analysis of ensembles. The research questions presented in Section V-VIII, imo, are the parts most interesting to the community. Nevertheless, these analyses, unfortunately, lack depth.

- Evaluation Details. The authors select specific numbers (and instances) of weak defenses per experiment w/o justification. Moreover, related work is neglected when evaluating the approach's generality.

- Application in other domains. While the authors discuss different transformations for images, it is not discussed how these may look like for other domains, such as tasks from system security.

Comments for author
-------------------
Beyond doubt, fighting adversarial examples is a timely topic and worthwhile to be researched. I like the idea of addressing the problem on a more abstract level, agnostic to the underlying algorithm. Moreover, the authors do a good job discussing background information and structure their paper well. The multitude of different and diligently executed experiments lead up to a defense against white-box attacks and significantly raise expectations which, unfortunately, cannot be fully met.
Subsequently, I would like to discuss a few points that offer room for improvement of the paper.


1a) Practicability: Attack capabilities

The authors have invested much work in conducting experiments with different attacks and threat scenarios. For zero-knowledge attacks, "battle lines" are clear, but for black-box, gray-box, and white-box attacks, one must think in the attacker's shoes. In the paper, this has only succeeded partly:

* Black-box attacks. The authors argue that ATHENA's randomness would "propagate to the training process of substitute models, and hence result in lower accuracy." I am not entirely sure if this is truly the case or whether it might even help the attacker to generate more general attacks. Either way, I think this is interesting to be evaluated.  
Moreover, the fact that this is mentioned only at the very end suggests that the black-box attacks are conducted against the unmodified model (UM). This skews the results, and I want to motivate the authors to outline the experiments in more detail in this regard.

As a sidenote: Section II ("Background and Definitions") discusses black-box attack only *very* briefly such that it appears to be out of place rather than a significant part of the evaluation.


* White-box attacks. For the first attack, the authors implement a naive greedy approach that does not work very well and can be defended against well. The optimization-based approach (Athalye et al., ICML 2018) for synthesizing adversarial examples is rather effective. This is in line with (He at al., WOOT 2017), who already addresses (certain) ensembles and shows that these are not effective against attacks. Section 3.2 of the mentioned article talks about combining different feature squeezing approaches similar to the proposed filters. Of course, this is not the same as having individual detectors, but it still is very closely related.


1b) Practicability: Computational complexity

The authors stress the point that the proposed defense increases the computational effort of the attack significantly. For the greedy attack in the white-box scenario, the generation of an adversarial example takes 170-310 times longer than in the zero-knowledge case. As generating a single attack is rather fast, the slowdown results in an attack duration of 34 and 62 seconds. I think the authors would be well-advised to clearly argue why an attacker needs to be faster than that (real-time capabilities, large amounts of examples, ...?).

For the optimization-based approach from related work, things are even less clear. On CIFAR-100, the most expensive (100% -> white-box) is maybe 2.5x slower than the attack against an unmodified model: 0.7 seconds rather than 0.25 seconds. In comparison to the additional computation costs of the ensembles, this does not carry any weight.


2) Analysis of ensembles

With the chosen title, I would have expected that the authors actively address and extend the findings by He et al. (WOOT 2017). However, this is not the case. Focusing more effort in this direction could be worthwhile to improve the paper.  
He et al. already hint that ensembles do not provide the hoped-for security, and the results in this paper seem to underline this. The mentioned research questions are interesting, though. Consequently, I have expected the analysis of the ensembles (diversity, generality, and overhead) to be the paper's main contribution, which, however, fell short.

For instance, the diversity is measured based on a single custom metric, and the results paragraph refers to future work for a "comprehensive study of the impact of diversity." Also, ATHENA's computational overhead is only very briefly discussed, although this, imo, is a crucial (and obvious) shortcoming of the defense that needs to be evaluated in-depth. The generality is looked upon in more depth, although it is difficult to judge whether the selection of learners (ResNet, ResNet-Shake, and SVMs) is representative.

I want to encourage the authors to broaden their analysis of ensembles and relate to the results from He et al. This probably would drive the paper away from presenting a new, well-performing defense towards a systematic analysis of the capabilities of using ensembles for defending against adversarial examples. In such a setting, it moreover is easier to discuss and elaborate on potential downsides.

Finally, I would like to state that the influence of the individual transformation/weak defenses on performance, runtime, and robustness may also be of interest.


3) Evaluation

The authors make a great effort in designing and conducting experiments. The decision to restrict the number of weak defenses (WDs) due to computational reasons is relatable. However, choosing different numbers per experiment without a discussion on which have been chosen and how they have been chosen feels wrong: The experiments use either 12 (BB CIFAR-100), 22 (ZK,WB CIFAR-100), or 72 (* MNIST) weak defenses. For the evaluation of ATHENA's generality, only 71 linear SVMs are used, raising the question of what happened to the 72nd?  
I would thus like to suggest to discuss which WDs are discarded for the individual experiments and why the others remained.

Moreover, a few things are not presented well throughout the paper. For instance, Figure 13 has different ranges on the x-axis (the right one for the error rate), which gives a wrong impression when comparing subfigures. Also, Figure 14 does not mention "Randomized Smoothing"
(RS) and "PGD Adversarial Training" (PGD-ADT) anymore. While RS has been constant and can thus be ignored, the lack of results from PGD-ADT is less clear to me. I assume this to be mere oversight, and I would suggest adding these results to have a clear comparison to Figure 4.


4) Application in other domains

The authors argue that the approach is agnostic to machine learning models, architectures, and transformations. The latter is fascinating as it means that it is equally applicable to other tasks in computer security, for instance, malware detection.

I think the reader would appreciate a discussion on how transformations in different domains would look like. For images, we are operating on the raw input data, which is much more difficult in other domains. However, this might not be necessary as one may also modify the feature vector directly, although the relation of the original feature vector to transformation would probably be closer.

Requested Changes
-----------------
1) Practicability
  * Evaluate the influence of randomness on substitute model
    (Show results of BB attacks against the randomized model)
  * Implement and evaluate attacks as discussed by He et al. 2017
  * Discuss the impact of slowing down attacks and explain why this is desirable

2) Analysis of ensembles
  * Analyze the limits of ensemble based on the preliminary findings of He at al. 2017
  * detail the experiments on diversity, generality, and overhead as described above
 
3) Evaluation
  * Provide an analysis on the influence of chosen WDs
  * Adjust x-axis in Fig 13
  * Add results for RS and PGD-ADT to Fig 14

4) Application in other domains
  * Discuss how the presented approach can be used in other domains
  * Ideal provide an exemplarily experiment on another application



Review #52F
===========================================================================

Review recommendation
---------------------
2. Reject and resubmit

Reviewer expertise
------------------
3. Knowledgeable

Overall merit
-------------
2. Top 50% but not top 25% of submitted papers

Writing quality
---------------
3. Adequate

Paper summary
-------------
This paper considers how to construct more powerful defense against adversarial examples by combining many weak classifers into ensemble.
The authors propose a framework called ATHENA based on the idea of using many weak models in an ensemble. To validate the approach, the authors provide an extremely comprehensive experimental analysis where the results show that ATHENA works very well and manages to outperform various alternative defense strategies.

Strengths
---------
- Simple yet effective idea
- Very detailed experimental analysis that considers a lot of different settings

Weaknesses
----------
- It is not really clear how to build the ATHENA framework
- The idea is not very novel: there are many works considering ensembles, here, the authors just use more weak models
- I am not sure the framework would work against an adaptive white-box attacker

Comments for author
-------------------
In this paper, the authors consider how to use ensembles of many weak models to defend against adversarial examples. This idea is not novel, the authors also mention ensemble approaches in related works. What is different here is that the framework uses a lot of weak models. Yet, I am unsure how novel can we consider this. I would like to see some more discussion from authors justifying the novelty of the idea.

Next, I must confess that I am unsure how one would actually use the framework as there are no concrete steps to follow to construct good (against many attacks) framework.
Indeed, how would one decide on the number of weak models to use? The more the better? Can we reach the situation that there are too many weak models and because of it, the performance becomes worse. I could imagine situation where the attacker builds examples in a way to confuse many of the weak models and then, the ensemble would not work.
Further, how to decide on the transformation levels?
I think these questions are extremely important and yet, not answered in the paper, especially as the authors imply already in the abstract that they aim for an ensemble that works across various domains.

What would happen if the threat model includes adaptive white-box attacker?

I am somewhat confused by various number of weak models for various settings. I do not see strong reasons how to decide on a proper number (beyond that some models are more computationally expensive).

Why for white/grey box model the authors consider only FGSM attack? There are more powerful attacks that one can consider.

"3DEEPFOOL, ONE-PIXEL, and MIM were implemented on MNIST only."-> Why?

Why only AVEP for black-box?

For different scenarios, the authors present different settings. From one side, this is good as it shows that the approach works over a wide number of scenarios. But from the other side, I would like to see some motivation on why to show/conduct exactly those experiments for those settings. 

There are many figures in the paper, but for several, almost no discussion?

In general, I find section VI (RQ1) to be rather weak. In the abstract, it is promised that the authors explain why diversity matters and this is somewhat fulfilled. Yet, I do not consider that the authors provided much more than what is common knowledge. Maybe add some more discussion?



Finally, from the editorial side, the paper is written well. There are some minor grammar/style errors
but nothing substantial. The huge number of experiments makes it somewhat difficult to follow the paper.

"By disturbing its input, a transformation changes the adversarial optimized perturbations and therefore making the perturbations less effective."-> makes

"For a given a budget, B, the set, Dbb, for training the substitute model is composed of B samples selected from the training set, which can be correctly classified by the target model."-> FOr a given budget

"...to create AEs with much fewer budget..."-> smaller budget

"...defense mechanism under under a weaker..."

"...show that ATHENA can even blocks adversarial attacks..."-> block

"Previous research shown that deterministic SVMs are not robust against adversarial attacks [9], there is potential for investigating the connection between robust decision boundary formed by randomized SVMs [9] in connection with ensemble defenses such as ATHENA."-> Text before and after comma feels not well connected.

Requested Changes
-----------------
Discuss how to select the number of weak models that are necessary.
Discuss whether there can be too many weak models.
Discuss how to decide on the levels of transformation.
Discuss adaptive white-box attacker.



Review #52G
===========================================================================

Review recommendation
---------------------
1. Reject

Reviewer expertise
------------------
4. Expert

Overall merit
-------------
1. Bottom 50% of submitted papers

Writing quality
---------------
3. Adequate

Paper summary
-------------
The paper develops a universal defense against adversarial attacks using ensembles of perturbed classifiers. Each classifier is trained on the same data after applying some fixed transformation to it. The final classification result is obtained by merging predictions of individual classifiers in some meaningful way, e.g., by averaging.

Strengths
---------
- The idea of developing a universal defense against adversarial example is interesting.
- Improvement against existing defenses is experimentally shown.

Weaknesses
----------
- Huge overhead: for n different transformations, n different classifiers must be trained. Given that training a deep network is a computational challenge as such, simply multiplying this cost by a factor of n is very wasteful.
- Degradation of baseline performance.

Comments for author
-------------------
The proposed method is quite straightforward and seems to provide some improvement against related defense but at a hardly justifiable cost. Overall tradeoff is therefore, at least in this form, not convincing. Worse yet, the key limitations of the proposed method are not well discussed. Is there a way to avoid such computational penalties? For example, Random Forests are also an ensemble method which blindly multiplies classification effort in order to "disperse" the errors of individual trees. Would an ensemble of transformed classifiers trained on strongly subsampled datasets be a feasible alternative? In this case, the training effort of individual classifiers could be strongly reduced even though the effort multiplication within an ensemble is unavoidable. 

I would also suggest not to use the terms "zero-knowledge", "black-box" and "white-box" in the taxonomy of Section IV.C. These terms are traditionally applied to attacker's knowledge of the classifier. In this paper, their meaning is related to attacker's knowledge of the defense. In terms of the classifier, the method is still a white-box attack. 

The question stated in the third paragraph of the introduction is poorly formulated.



Response by Ying Meng <ymeng@email.sc.edu>
---------------------------------------------------------------------------
We thank the reviewers for the time and expertise they have invested in these reviews.

In this work, we proposed a methodology of building a defense based on N independent weak defenses (WDs). Each WD is trained on a dataset transformed prior to input. ATHENA is flexible in (1) composing WDs trained on different architectures and/or subsampled datasets, (2) scaling and updates. The flexibility allows us to update ATHENA with little work. In the testing phase, we can optimize it by updating the pool of WDs and the strategy.

[R2, novelty; BaRT by Raff et al. 2019] BaRT trains a single model that creates a random pipeline of k random transformations from a pool. BaRT can achieve an ensembling effect via a "self-ensembling" technique that averages multiple predictions from the same model given an input, causing overhead for prediction. Such overhead limits its scalability. While the testing overhead of an ATHENA-based ensemble can be reduced by deploying the WDs parallelly. The randomness in BaRT reduces the capability of the attackers. However, by applying a pipeline of transformations on an input, BaRT introduces a large aggregated perturbation to the input and thus harms the accuracy on benign samples (BS). As seen in the BaRT paper, adding 0 to 10 transformations drops the accuracy from 85% to 62%. In contrast, we provided empirical evidence about ensemble-based defenses at a large scale, showing the importance of the ensemble diversity and size to the effectiveness of an ensemble built with arbitrary WDs. Beyond proposing the ATHENA framework, the insights provided by this large-scale empirical study show promise for several future directions, for example, ensemble-based defenses that can be constructed dynamically using search algorithms and heuristics such as diversity. 

[R2, R4, R5, and R7, He et al. 2017; adaptive attack] We performed two adaptive whitebox attacks, an EOT-based approach, and a greedy approach. We adjusted EOT for ensemble and expected it to be strong by calculating the adversarial loss via expectation over the distribution of transformed inputs. The results show that with full knowledge of the ensemble, 38% of the generated AEs successfully fool the ensemble (Fig. 12 (1) the bar of 100%). This attack can be further improved by (1) computing the expected loss over the distribution of the corresponding transformation to each WD, and (2) computing the ensemble loss using a variety of methods: maximum, average, and accumulate the losses. The extended experiment and results will be reported in the revised version. While the greedy approach is expected to be a  strong attack since it generates an AE by fooling as many WDs as possible. Considering the computational cost, we used FGSM to generate AE iteratively, wherein each iteration a WD is removed from the target candidate set only if it mis-classifies the current perturbed image (lines 13--18, Algorithm 1). 

[all, analysis of diversity] We performed a postmortem analysis on the transformations and the diversity, where we examined the diversity using a variety of metrics from the literature [Wu et al., 2020]. The results show a statistically positive correlation between ensemble diversity and its performance, motivating us to pursue search mechanisms, as future work, to select an optimal subset (how many and which transformations should be selected) from the pool.

[R4, Fig. 8 HSJA attack] The number of WDs might affect the gap slightly, it does not change the observations. We have performed a few other ensemble sizes and we can update the results in the revised version showing that repeats the conclusion we reported in the paper. 

[R7, overhead] The overhead in the training phase can be large if each WD is trained using the same complicated network architecture and dataset. Benefited from the flexibility in construction (as shown in Section VII), we can reduce the training cost by resuming an already trained model for WDs that are similar to a current transformation or re-training on pre-trained models.

[R2 and R4, PGD adversarial trained model] We implemented PGD adversarial training for CIFAR 100. In this paper, we reported the error rate of models: (# of misclassified AEs / # of correctly classified BS).

Reference:
Wu et al., Promoting High Diversity Ensemble Learning with EnsembleBench, arXiv 2020.
```
