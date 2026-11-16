# AMPL Course Materials

Hands-on Jupyter notebooks for the AMPL optimization course, one per module. Each notebook runs the module's models in AMPL with the open-source HiGHS solver and checks the results the module describes.

## Open a notebook

Click **Open in Colab** next to a module. The first cell installs `amplpy` and HiGHS and starts AMPL, so nothing needs to be installed beforehand. Then run the cells in order (Shift+Enter), or use **Runtime → Run all**.

| Module | Notebook | Colab |
|---|---|---|
| 1 | [Optimization Foundations – Three Problem Types in AMPL](module1/module1_optimization_foundations.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module1/module1_optimization_foundations.ipynb) |
| 2 | [The AMPL Language and Solvers](module2/module2_ampl_language_and_solvers.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module2/module2_ampl_language_and_solvers.ipynb) |
| 3 | [Production Optimization – Building the Core LP](module3/module3_production_optimization_lp.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module3/module3_production_optimization_lp.ipynb) |
| 4 | [Soft Constraints, Sensitivity, Shadow Prices, and Duality](module4/module4_soft_constraints_sensitivity_duality.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module4/module4_soft_constraints_sensitivity_duality.ipynb) |
| 5 | [From Production to Network Optimization](module5/module5_network_optimization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module5/module5_network_optimization.ipynb) |
| 6 | [Modeling Techniques I – Slack, Min/Max, Linearization](module6/module6_slack_minmax_linearization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module6/module6_slack_minmax_linearization.ipynb) |
| 7 | [When Continuous Isn't Enough – Integers and Logic](module7/module7_integers_and_logic.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module7/module7_integers_and_logic.ipynb) |
| 8 | [Unit Commitment I – Formulating the MIP](module8/module8_unit_commitment_formulation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module8/module8_unit_commitment_formulation.ipynb) |
| 9 | [Unit Commitment II – Solving, Diagnosing, Tuning](module9/module9_unit_commitment_solving.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module9/module9_unit_commitment_solving.ipynb) |
| 10 | [End-to-End Applied Project – Unit Commitment with Transmission Switching](module10/module10_unit_commitment_transmission_switching.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ampl/ampl-course-materials/blob/main/module10/module10_unit_commitment_transmission_switching.ipynb) |

## Running locally

```bash
pip install amplpy pandas matplotlib
python -m amplpy.modules install highs
```

Then open a notebook in Jupyter. Outside Colab, the setup cell's `ampl_notebook(...)` call asks for a license UUID; without one, AMPL runs with size limits that are enough for every model in these notebooks.
