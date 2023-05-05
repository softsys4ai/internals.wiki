## Reproducibility
[Cheecklist](http://www.cs.mcgill.ca/~jpineau/ReproducibilityChecklist.pdf)

## LaTeX/BibTeX
If you do not know latex, you will have to eventually learn it. We write all papers in latex/pdftex.

I recommend creating and curating a single BibTeX file that you can use up to your thesis, look at mine [here](https://github.com/pooyanjamshidi/mybibliography) as an example. Whenever you add an entry to the BibTeX file, ensure its completeness and consistency (e.g., use a consistent style to name and abbreviate conference proceedings). I recommend using string constants for conference names and publishers. I also recommend providing consistent keys that you can remember or that follow specific patterns; I use ABC:CONF12 where ABC is the first letters of all last names of all authors, and CONF12 is the abbreviation for the conference/journal and year. I learned it from my advisor Christian Kaestner (CMU).

**Sublime Text** has a pretty decent editor for Mac and other platforms (look at instructions on how to use forward and backward navigation between Tex file and PDF). I would recommend using **Overleaf** to share the draft of your papers with me. 

When it comes to writing your thesis, you may want to look at resources [here](http://gradschool.sc.edu/students/latex.asp?page=acad&sub=etd), [here](https://github.com/Inventitech/phd-thesis-template), and [here](https://github.com/romain-jacob/doctoral-thesis/).

**Modular LaTeX projects**: [paper](https://en.wikibooks.org/wiki/LaTeX/Modular_Documents), [thesis](https://www.overleaf.com/learn/latex/How_to_Write_a_Thesis_in_LaTeX_(Part_1):_Basic_Structure)

Please structure your documents like this:
```
 ./main.tex
 ./mystyle.sty
 ./tex/
 ./img/
 ./data/
```
## LaTeX tools
* [arXiv LaTeX Cleaner](https://github.com/google-research/arxiv-latex-cleaner)
* [mathpix](https://mathpix.com/)
* [bayesnet](https://github.com/jluttine/tikz-bayesnet)

## Plots
* [altair](https://altair-viz.github.io/)

## Writing
Please read the following book:
* The Elements of Style
* Dreyer’s English: An Utterly Correct Guide to Clarity and Style

## Writing tips (read these!!)
Make sure you are aware of the current utilities I keep [here](https://github.com/pooyanjamshidi/texfiles).
* https://math.mit.edu/~poonen/papers/writing.pdf
* https://faculty.math.illinois.edu/~west/grammar.html
* Citing software: https://www.ctan.org/tex-archive/macros/latex/contrib/biblatex-contrib/biblatex-software
* https://kconrad.math.uconn.edu/blurbs/proofs/writingtips.pdf
* http://www.covingtoninnovations.com/mc/WriteThinkLearn.pdf
* https://math.mit.edu/~notlaw/piiUJM2.pdf
* https://arxiv.org/pdf/1612.04888.pdf
* https://entropiesschool.sciencesconf.org/data/How_to_Write_Mathematics.pdf
* https://www.robots.ox.ac.uk/~phst/Style/Ten_Rules.pdf

## Other tools

Be open to learning new programming languages (e.g., try functional programming).

Google Docs is great for drafts and collaborative editing.

## Project website
I would strongly suggest, for each of your projects, you should create a website, e.g., [Athena](https://softsys4ai.github.io/athena/). There are tools for this, such as Jekyll and templates:
* http://peterdesmet.com/petridish/

Here are some good examples:
* https://sites.google.com/view/space-project-page
* http://jbcordonnier.com/posts/attention-cnn/
* https://magenta.tensorflow.org/ddsp
* http://www.cs.toronto.edu/~tingwuwang/nervenet.html
* https://sites.google.com/view/optionsofinterest
* https://offline-rl.github.io/
* https://nv-tlabs.github.io/gameGAN/
* https://richzhang.github.io/PerceptualSimilarity/
* https://roeiherz.github.io/AG2Video/
* http://taskonomy.stanford.edu/

## Response letter (for journal revisions)
* [Template](https://fzenke.net/index.php/goodies/latex-rebuttal/)

## Rebuttal advise
* http://matt.might.net/articles/peer-review-rebuttals/
* https://cs.stanford.edu/~merrie/merrie_rebuttal_tips.pdf
* http://www.pl-enthusiast.net/2014/09/17/advice-writing-author-response/

## Tips (paper writing and polishing)
* https://github.com/lintool/guide/blob/master/writing-pet-peeves.md#polish
* https://dritchie.github.io/2017/10/12/three-phase-paper-writing.html
* For systems papers: https://counterfac.medium.com/how-to-write-good-systems-papers-b6ef3b7043ff
* Tips for doing research, including paper writing (highly recommend it): https://github.com/jbhuang0604/awesome-tips

## Homepage
All Ph.D. students should have a nice homepage, here are some useful templates:
* https://github.com/alshedivat/al-folio

## Grammar Checking
* Integration with Grammarly: https://github.com/robindijkhof/overleaf-textarea

# Latexdiff

If you are asked to submit a revised version of a paper with marked changes. [Latexdiff](https://ctan.org/pkg/latexdiff?lang=en#:~:text=Latexdiff%20is%20a%20Perl%20script,X%20packages%20such%20as%20color.) is a great choice.

Here is a workable scenario to generate a PDF with changes being marked using Overleaf and latexdiff.

## 1. Backup the original version
Backup the version before you are making any changes (say, `study_draft.tex`).

## 2. Make changes
Make whatever changes (say, in the `study.tex`).

## 3. Generate the diff file
When you get a revision, you can generate a diff TeX file via either of the following scenarios.

### 3.1 Online latexdiff
1. Open this [link](https://3142.nl/latex-diff/) in your browser.
2. Follow the instruction to paste your old and new versions into the right places.
3. Click the `Generate LaTex document showing difference` button.
4. Copy and paste the outputs to the tex file (e.g., `study.tex`) you are revising on the overleaf.

### 3.2 local latexdiff
1. Follow this [guide](https://www.overleaf.com/learn/latex/Articles/Using_Latexdiff_For_Marking_Changes_To_Tex_Documents) to install `Perl` and `latexdiff` if you have not.
2. Put the draft and revision tex files in your local machine.
3. Run the following script to generate the diff tex file.
```
latexdiff <path_to_the_draft>/study_draft.tex <path_to_the_revision>/study.tex > <path_to_the_diff>/study_diff.tex
```
4. Copy whatever in the diff tex and paste them into the tex file (e.g., `study.tex`) you are revising on the overleaf.

## 4. Generate a PDF with marks
## 4.1 Preamble for latexdiff
**!!Important!!** Copy and paste the following scripts in the preamble of your `main.tex` to avoid the `"Undefined control sequence."` errors when trying to generate a PDF.

```latex
%DIF PREAMBLE EXTENSION ADDED BY LATEXDIFF
%DIF UNDERLINE PREAMBLE %DIF PREAMBLE
\RequirePackage[normalem]{ulem} %DIF PREAMBLE
\RequirePackage{color}\definecolor{RED}{rgb}{1,0,0}\definecolor{BLUE}{rgb}{0,0,1} %DIF PREAMBLE
\providecommand{\DIFadd}[1]{{\protect\color{blue}\uwave{#1}}} %DIF PREAMBLE
\providecommand{\DIFdel}[1]{{\protect\color{red}\sout{#1}}}                      %DIF PREAMBLE
%DIF SAFE PREAMBLE %DIF PREAMBLE
\providecommand{\DIFaddbegin}{} %DIF PREAMBLE
\providecommand{\DIFaddend}{} %DIF PREAMBLE
\providecommand{\DIFdelbegin}{} %DIF PREAMBLE
\providecommand{\DIFdelend}{} %DIF PREAMBLE
%DIF FLOATSAFE PREAMBLE %DIF PREAMBLE
\providecommand{\DIFaddFL}[1]{\DIFadd{#1}} %DIF PREAMBLE
\providecommand{\DIFdelFL}[1]{\DIFdel{#1}} %DIF PREAMBLE
\providecommand{\DIFaddbeginFL}{} %DIF PREAMBLE
\providecommand{\DIFaddendFL}{} %DIF PREAMBLE
\providecommand{\DIFdelbeginFL}{} %DIF PREAMBLE
\providecommand{\DIFdelendFL}{} %DIF PREAMBLE
%DIF END PREAMBLE EXTENSION ADDED BY LATEXDIFF
```
## 4.2 Click the `Recompile` button
Then you will see the marked changes in the PDF preview.