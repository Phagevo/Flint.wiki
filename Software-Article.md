# 1. Introduction

In the realm of synthetic biology and protein engineering, the quest to create optimized biological systems often comes down to refining the tools we use. This joint article introduces two such tools—Flint and ADCD—each born out of a need for more precise, accessible, and effective computational models. Developed through a combination of hard work, creativity, and collaboration, these tools seek to enhance protein receptor design and codon modification, offering practical solutions to complex biological problems.

Flint is the direct evolution of a project initially conceived during a hackathon, where the team successfully tweaked existing models to generate promising protein receptor mutants. Building on this, Flint now provides a more sophisticated and user-friendly platform for improving receptor-ligand interactions. But more on that later ...

Meanwhile, ADCD offers a unique exploration into codon modifications, designed to showcase the theoretical underpinnings of PhageVO by allowing users to manipulate DNA sequences and observe potential changes. Together, these tools form a powerful duo, aiming to streamline and simplify key processes in synthetic biology, from receptor design to genetic modification.


# 2. AD / CD
## The why ? 
At ADCD, we’re working on a tool that showcases the potential of PhageVO by allowing users to explore codon changes that would happen theoretically. The idea is straightforward: input a DNA sequence, and our tool will provide possible codon modifications using CD or AD, in forward or reverse orientations, either individually or in combination. This project aims to illustrate the theoretical applications of PhageVO, offering insights into codon adjustments in a user-friendly and accessible way. We’re focused on delivering a clear demonstration of how these modifications can work in practice, while keeping things practical and informative.

## The how ? 

The ADCD project is written in JavaScript.
The code implements several core functions that allow users to paste a DNA sequence, apply specific changes (such as CD or AD in forward or reverse orientations), and see the results. Below is a brief overview of the main functions:

- translate_codon(codon): This function takes a codon (a three-nucleotide sequence) as input and returns its corresponding amino acid based on the genetic code. If the codon is not recognized, it returns "???" to indicate an error.

- apply_changes(codon, changes): This function applies specified changes (CD or AD in forward or reverse directions) to the codon. It replaces nucleotides based on the direction and type of the change. The modified codon is then returned in uppercase format.

- process_sequence(sequence, changes): This function processes an entire DNA sequence by breaking it down into individual codons. It applies the given changes to each codon using the apply_changes() function and stores the results for output.

- getCodons(sequence): This function extracts the codons from the input DNA sequence. It ensures that the sequence is properly formatted and split into groups of three nucleotides, which represent the codons.

- seqAn(): This is the main function that runs the analysis. It retrieves the user's input, processes the sequence with the selected changes, and then updates the page with the resulting sequences and changes.


These functions work together to enable the ADCD tool to analyze DNA sequences, apply modifications, and present the results in a clear and interactive format.

## Usage

To use the ADCD tool, simply paste your DNA sequence into the provided input box on the webpage. After selecting the desired codon modification (CD or AD in forward or reverse orientation), press the button to apply the changes. The tool will display the modified DNA sequence alongside the original one, showing the differences in codon sequences and the corresponding amino acid changes in a side-by-side comparison on the webpage. The altered codons will be highlighted, helping you easily identify the specific transformations.


# Flint
## Hackaton

Once upon a time, even before the team's regristration at iGem, some curious developers from our college started an ambitious project : the rewriting and fine-tuning of a protein receptor design deep learning model. At this time, they had less than a week to build and present their idea. After a lot of research, hard-work, pizzas and sleepless nights, a first release was born ! Some parameters of the original model had been tweaked in order to enhance the inference results ; and it worked ! The model outputted successfully its first significatively different mutant receptor. These results conduced the team to conceive what has now became Phagevo, our team for iGem competition. After being ordered and tested by the wet lab, the mutants revealed a mid-level effectiveness, but still promising...

## New implementation
A few months later, building on the success of our early efforts at the hackathon, Flint is the next step in refining our protein receptor design model. With the lessons learned from the initial release, we’ve reimagined the approach, incorporating more sophisticated predictions for allosteric effects and designing a modular user interface to provide greater flexibility in mutation and docking settings. Flint isn’t just a continuation—it’s a more precise and user-friendly tool aimed at producing mutants with enhanced ligand binding specificity. While the initial hackathon results were promising, Flint now takes the project further, providing deeper insight and greater control for researchers working with complex protein interactions.


## Usage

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