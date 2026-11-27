# Build the slides and the notes. Requires pdflatex + bibtex.
LATEX = pdflatex -interaction=nonstopmode -halt-on-error

.PHONY: all slides notes exercises clean
all: slides notes exercises

slides:
	cd slides && $(LATEX) slides.tex && $(LATEX) slides.tex

notes:
	cd notes && $(LATEX) notes.tex && bibtex notes && $(LATEX) notes.tex && $(LATEX) notes.tex

exercises: notes
	cd exercises && $(LATEX) exercises.tex && $(LATEX) exercises.tex

clean:
	cd slides && rm -f *.aux *.log *.nav *.out *.snm *.toc *.vrb
	cd notes  && rm -f *.aux *.log *.out *.toc *.bbl *.blg
	cd exercises && rm -f *.aux *.log *.out *.toc
