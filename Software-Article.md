# 1. Introduction

# 2. AD / CD
## 2.1 Sandbox
## 2.2 Usage

# 3. Flint
## 3.1 Hackaton

Once upon a time, even before the team's regristration at iGem, some curious developers from our college started an ambitious project : the rewriting and fine-tuning of a protein receptor design deep learning model. At this time, they had less than a week to build and present their idea. After a lot of research, hard-work, pizzas and sleepless nights, a first release was born ! Some parameters of the original model had been tweaked in order to enhance the inference results ; and it worked ! The model outputted successfully its first significatively different mutant receptor. These results conduced the team to conceive what has now became Phagevo, our team for iGem competition. After being ordered and tested by the wet lab, the mutants revealed a mid-level effectiveness, but still promising.

## 3.2 New implementation
A few months later, 
## 3.3 Usage

Flint is designed to be run from the command line, allowing for easy integration into protein modeling pipelines. Below is a step-by-step guide to executing Flint and generating receptor mutations with improved ligand binding affinity.

### Command Line Execution

To run Flint, use the following command:

```bash
python main.py --receptor <receptor.pdb> --ligand <ligand.sdf> --output <output_directory>
```

with:
- <receptor.pdb>: The file path to the input protein receptor in PDB format.
- <ligand.sdf>: The file path to the input ligand in SDF format.
- <output_directory>: Specify the directory where the mutated receptor structures, along with their docking scores and interaction summaries, will be saved.

### Example
Assuming you have already set up the environment and downloaded all necessary dependencies, here's an example of how to use Flint:

```bash
python main.py --receptor example_receptor.pdb --ligand example_ligand.sdf --output results/
```

This will generate a series of mutated receptor proteins, score them based on their affinity with the ligand, and output the results in the results/ directory.

### Output
Upon completion, Flint will produce:

- Mutant receptor structures in PDB format.
- A summary file detailing the docking score, affinity constants, ranks, and additional receptor-ligand interaction information for each mutant.
- The mutation sequence that led to the generation of each receptor.