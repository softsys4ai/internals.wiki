If you are asked to submit a revised version of a paper with marked changes. [Latexdiff](https://ctan.org/pkg/latexdiff?lang=en#:~:text=Latexdiff%20is%20a%20Perl%20script,X%20packages%20such%20as%20color.) is a great choice.

Here is a workable scenario to generate a PDF with changes being marked using Overleaf and latexdiff.

# 1. Backup the original version
Backup the version before you making any changes (say, `study_draft.tex`).

# 2. Make changes
Make whatever changes (say, in the `study.tex`).

# 3. Generate the diff file
When you get a revision, you can generate a diff tex file via either of the following scenarios.

## 3.1 Online latexdiff
1. Open this [link](https://3142.nl/latex-diff/) in your browser.
2. Follow the instruction to paste your old and new versions into the right places.
3. Click the `Generate LaTex document showing difference` button.
4. Copy and paste the outputs to the tex file (e.g., `study.tex`) you are revising on the overleaf.

## 3.2 local latexdiff
1. Follow this [guide](https://www.overleaf.com/learn/latex/Articles/Using_Latexdiff_For_Marking_Changes_To_Tex_Documents) to install `Perl` and `latexdiff` if you have not.
2. Put the draft and revision tex files in your local machine.
3. Run the following script to generate the diff tex file.
```
latexdiff <path_to_the_draft>/study_draft.tex <path_to_the_revision>/study.tex > <path_to_the_diff>/study_diff.tex
```
4. Copy whatever in the diff tex and paste them into the tex file (e.g., `study.tex`) you are revising on the overleaf.

# 4. Generate a PDF with marks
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