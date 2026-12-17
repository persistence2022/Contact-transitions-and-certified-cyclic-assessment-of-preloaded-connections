Contact transitions and certified cyclic assessment of preloaded connections

Start with Code_and_Data/run_research.m in MATLAB R2024b. The default command
run_research('verify') checks the supplied results against the mechanical
inputs. Code_and_Data/README.txt gives the environment settings, toolboxes
and commands for new calculations. Supplementary_Data_Guide.txt maps the
scientific quantities to the files and describes the numerical comparisons.

Code_and_Data/model_data contains prescribed inputs. Code_and_Data/models
contains the mechanical definitions and solvers. Reference histories and
derived numerical fields are separate in Code_and_Data/reference_data.
Data contains the tables used for secondary analyses. Results contains
the numerical comparisons. Publication_Figures contains the plotting arrays,
source programs, captions and mappings. Run reproduce_figures([], 'check')
from that folder to check the figure inputs. Graphical_Abstract_Data provides
the numerical and geometric inputs for the graphical abstract.

Additional comparisons

From this folder, add Analysis_Code to the MATLAB path. Run
  addpath('Analysis_Code')
  policy_sensitivity(fullfile(tempdir,'policy_outputs'))

Operator_Influence.csv aggregates matched residual and goal queries by operator
and over the complementary five operators. Cost_Crossover.csv compares the
three paired timing repeats. The extra time per equilibrium solve at parity
equals the difference in total times divided by the number of solves saved.
Calibration and fitting are included once per operator. Other costs stay fixed.

With Python 3.10 or later and NumPy installed, run from this folder
  python Analysis_Code/stress_enclosures.py
  python Analysis_Code/material_comparisons.py

The first command recomputes the dual residual radii for the reference and
predicted histories and compares stresses at every terminal site. Its optional
argument is an alternative Code_and_Data folder. The second command compares
unqueried finite-element states at the two resolutions, computes the separation
of the coarse and fine selections, and divides the bending range by the
thickness-mean range at each exterior controller. The output directory defaults
to material_comparisons and may be supplied as the first argument.

New calculations write to the selected output location. Set RESEARCH_OUTPUT_ROOT
to a separate working directory before running the unified entry. MATLAB
requires Signal Processing Toolbox. Python analysis uses NumPy and pandas,
and PDF output uses pypdf. New two-plate solutions and field extraction need
Abaqus/Standard 2025. The commercial programs are installed separately.

Peak uncertainty, site exchange and spatial recovery

From this directory in MATLAB R2024b, use run_assessment('verify') to
check the supplied comparisons. For a fresh directory of vector and editable
figures use out = run_assessment('figures'). Use a new output path for
out = run_assessment('recompute',outputPath) to repeat the complete
budget, exchange, mesh and strip calculations and generate the four figures.
run_assessment('scale',outputPath) runs only the pilot and timed strip study.
These commands complement Code_and_Data/run_research.m for the base models.
Use the Signal Processing Toolbox and Python with NumPy and pandas.
Set RESEARCH_PYTHON to the Python executable if it is not on PATH.
The mesh and budget analyses were tested with Python 3.12, NumPy 2.3.5
and pandas. Use python -m pip install numpy pandas in a Python environment.
Keep the supplied directory structure. Read Extensions/README.txt for
input locations, output definitions and timing conventions.
