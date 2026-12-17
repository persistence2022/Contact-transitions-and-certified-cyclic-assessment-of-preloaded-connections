PUBLICATION FIGURE SOURCES AND DATA

Figure 1 is the editable PowerPoint drawing in
source/methodology/Figure_1_Methodology.pptx. Its numerical source arrays are
in data/methodology. The complete delivery provides its PDF and EMF exports
in ../../Figure_1_Methodology_final and ../../Figures_Final/Main_Manuscript/Figure_01.
The ../../Figures directory retains the other 19 main and twelve supplementary
native MATLAB figures and PDFs. ../../Figures_Final provides all 33 figures,
including the graphical abstract, with native sources, PDFs and EMFs.

This directory contains plotting programs, arrays, captions and physical
coordinate mappings. Dependencies.json identifies native and numerical sources.

In MATLAB R2024b, add this directory to the path and call:
  reproduce_figures([], 'check')
  reproduce_figures('path/to/new_output', 'all')

Choose a new output directory. Numerical groups are certificate, mechanism,
parameter, decision, engineering and continuum. The all group rebuilds those
quantitative figures. Edit and export Figure 1 separately in Microsoft PowerPoint.
Computation and plotting inputs are read without changing supplied results.
MATLAB Signal Processing Toolbox supplies rainflow counting. Windows is required
for EMF export. Vector PDF export uses Python 3 and pypdf through RESEARCH_PYTHON.
Fonts are Times New Roman, with Office equations using the mathematical font.

The analysis entry and complete scientific inputs remain in ../Code_and_Data.
The graphical abstract source arrays and path instructions are in
../Graphical_Abstract_Data. Relative references to ../../Figures and
../../Figures_Final describe the complete submission folder. They are not
required to rebuild the numerical figures from a standalone Data and Code archive.

Use reproduce_figures('path/to/output','assessment') for Figures 19, 20,
S11 and S12. The source is ../Extensions/plot_assessment.m. The input
CSV files are in the adjacent Budgets, Exchange, Mesh and Scale folders
under Extensions. These figures are included in the all group.
