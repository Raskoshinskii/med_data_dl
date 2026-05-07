### Task
Your task is to design and implement a clean, production-style ML research project for neural network experiments on tabular data.


### Goal
Create a complete experimental pipeline for training, validating, comparing and analyzing several neural network architectures for tabular classification tasks.

The project must focus on:
- Training and validating multiple neural network configurations
- Hyperparameter optimization for each model
- Comparing all trained models
- Selecting the best architecture
- Providing detailed explanations and conclusions in a notebook


### Models to Experiment
Use the following neural network model:
- TabNet: from pytorch_tabnet.tab_model import TabNetClassifier
- Other models will be defined later

You must test at least 3 different hyperparameter/architecture configurations for TabNet. Default set of hyperparameters has been already defined (see pipeline/utils.py)


### Required Deliverables
1. Notebook `experiments.ipynb`
All experiments MUST be performed inside the already existing notebook `experiments.ipynb`. The notebook must contain per model:
- training process
- hyperparameters search + configuration/architecture description
- validation results + metrics
- charts and plots if useful
- comparison table of all experiments
- final section with:
    - comparison table of all experiments
    - best model analysis
    - final conclusions + explanation why the best architecture performed better

ALL markdown text inside notebook MUST be written in Russian. A final comparison table must contain:
- model name
- experiment id
- hyperparameters
- metrics
- training time
- validation time
- number of parameters
- best epoch
- notes/comments

The notebook MUST end with a detailed Russian-language analysis that explains:
- which configuration performed best
- tradeoffs between architectures
- effect of hyperparameters
- overfitting/underfitting observations
- training speed vs quality
- recommendations for future improvements

The best solution must be described in a separate subsection with deep technical explanation.

2. Project Structure
All reusable logic MUST be moved outside notebook into the already existing directory - `pipeline/`. Notebook must only orchestrate experiments and display results.
Some modules with the code has been already define - use it as a starting point.


### Code Quality Requirements
Python Environment
- uv for dependency management
- virtual environment already initilized
- ruff for linting and formatting

You must:
- configure Ruff properly
- ensure code is formatted and lint-clean

Every function MUST:
- include type hints
- contain complete imports
- contain Russian-language docstrings
- follow NumPy docstring style


### Logging & Tracking
Implement:
- structured logging
- readable outputs
- tqdm progress bars


### Validation Metrics
The following metrics must be validated:
- "accuracy"
- "f1_micro"
- "f1_macro"
- "f1_weighted"
- "prec_micro"
- "rec_micro"
- "prec_macro"
- "rec_macro"


### Reproducibility
You MUST:
- set random seeds
- ensure deterministic behavior where possible


### Important Constraints
- Some project code already exists. Reuse and refactor it if needed
- Do NOT place large reusable functions inside notebook cells
- Keep notebook clean and research-oriented
- Follow production-quality engineering practices
- Use clean modular architecture
- Avoid duplicated logic


### Expected Output
You should generate:
- Clean project structure
- Modular pipeline code
- Complete notebook experiments
- Training utilities
- Validation utilities
- Hyperparameter experiment logic
- Final comparison table
- Final Russian-language analysis

Write high-quality, maintainable, senior-level code.