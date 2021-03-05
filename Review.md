Example 1 (OSDI)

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