# Lab info
M. Bert Storey Engineering And Innovation Center, room# 2212

# Group info
### Pooyan

web: https://pooyanjamshidi.github.io/

github: pooyanjamshidi

Skype: pooyan.jamshidi

Office: 2207

Emergency Phone number: +1 (412) 519-8405

### Yang
### Edward
### Rick
### Shahriar

## Tools and misc

### Web pages and CV

I recommend that you create your own web page and tell me the link. Whether you use an external domain or a CMU directory (static pages only) is up to you.

It is worth tracking certain events for your web page or CV. This does not have to be public, but you will need it at some point anyway. It's easier to collect this information while it is happening instead of reconstructing it later. This may include:

 * Any accepted or published papers, preferably with full information as DIO, pages, publisher, acceptance rate, etc
 * Any reviewing you performed (invited by somebody or as a PC member)
 * Any talks you have given, especially invited talks
 * Teaching: TAing, guest lectures etc
 * Awards
 * Maybe courses that you took, conferences you visited etc

At some point you may want to generate the information in a consistent format instead of manually editing it in multiple places. You may want to look into things like bibtex2html or fiddle with an own generator. Mine is probably overengineered but available here: https://github.com/ckaestne/cv

Having a blog or twitter account or similar visible on your web page does not hurt.


### internal server
feature.isri.cmu.edu

This is a virtual machine running Linux. Every group member can get access with root rights (ask me if needed). Can be used to automate tasks etc. Be careful with running externally accessible services (eg web server). Server may be rebooted without warning, let me know when important things are running.


### jenkins continuous integration server
feature.isri.cmu.edu:8080 (contact me if you need an account)

runs builds and tests of various projects. feel free to use. consider also travis-ci.org and coveralls as alternative.

### github

I recommend hosting projects on github (with an education account also private repositories are possible). In addition to the function as collaboration tool, this serves as a log and backup. Please learn how to use git fluently (branches, forking, merging, stashing etc).

I recommend using the github features like issue tracking and wikis where appropriate.

### latex/bibtex
If you do not know latex, you will have to eventually learn it. We write all papers in latex/pdftex.

I recommend creating and curating a single bibtex file that you can use up to your thesis. Whenever you add an entry to the bibtex file, ensure its completeness and consistency (e.g., use a consistent style to name and abbreviate conference proceedings). I recommend to use string constants for conference names and publishers. My own bibtex file is uploaded to this repository. I also recommend to provide consistent keys that you can remember or that follow specific patterns; I use ABC:CONF12 where ABC are the first letters of all last names of all authors, and CONF12 is the abbreviation for the conference/journal and year.

Under Windows Texnicenter+SumatraPDF work very well. Sublime Text has a pretty decent editor for other platforms as well (look at instructions how to use forward and backward navigation between Tex file and pdf).

Useful packages to learn: booktabs, listings, paralist, natbib, microtype

I prefer a single .tex file per paper to one with separate files per section.

### other tools

I recommend that you get familiar with a build tool as `sbt`, `gradle`, `make` or similar. I recommend investing into unit testing, eg. JUnit, Scalatest etc and explore things like differential testing.
Try static analysis tools as Findbugs. Be open to learn new programming languages (e.g. try functional programming).

Google docs is great for drafts and collaborative editing