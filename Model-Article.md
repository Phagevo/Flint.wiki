## 0. Abstract

This paper introduces **Flint**, a computational tool  with one simple mission : generating mutants of protein receptors with enhanced binding specificity towards a target ligand. Built on **PocketGen** and integrated with **AutoDock Vina** for affinity evaluation, **Flint** allows precise optimization of receptor-ligand interactions by embedding the docking score directly into its learning transfer process. Our results? Better binding specificity, more stable interactions, and a clear path forward to make Flint even smarter.
## 1. Introduction
### 1.1. Modeling Objectives

**Flint** addresses a common problem in molecular biology : how can we design protein receptors that bind more specifically and tightly to a target molecule ? These interactions are crucial in many biological processes, including drug development. Traditionally, improving these interactions in the lab involves a lot of trial and error, which can be slow and inefficient. **Flint** should learn from the each mutant docking, optimizing the receptor’s structure through iterative changes. The goal is to generate receptors that binds significatively stronger to the ligand, without having to rely on physical experiments at every step.
## 1.2. Input Data Structure

**Flint** requires two key input files to operate: the 3D structure of the protein receptor in **PDB** format and the 3D structure of the ligand in **SDF** format.

- **PDB (Protein Data Bank) format** : describes the 3D coordinates of the protein's atoms, providing a detailed snapshot of its spatial configuration. This format is a standard, allowing chemical computing tools to access specific data about the receptor's geometry, active site, and flexibility for mutation generation.
  
- **SDF (Structure-Data File)** format : is used to describe the ligand, containing not only the 3D coordinates of the ligand’s atoms but also additional information such as bond types and stereochemistry. SDF is widely used for small molecules.

However, both of the input files are locally converted in the PDBQT format, specifically used in docking simulations like those run by AutoDock Vina. 

 - PDBQT (Protein Data Bank, Partial Charge, & Atom Type): a modified version of the PDB file format ; extending it by adding partial charges and docking-specific atom types.
## 2. First approach
### 2.1. State of the Art

The issue we're trying to adress is for sure a central challenge in computational biology, and indeed, since some years, science is already able to use molecular dynamics simulations and structure-based algorithms to design new proteins. Since the AI revolution, machine learning and deep learning techniques are also integrated in the process to do plenty of predictive tasks that could have been terrible to do otherwise, even with the cutting-edge bruteforce algorithms. Tools like AlphaFold have revolutionized protein structure prediction, while generative and diffusion models have begun to explore the vast space of possible protein mutations. However, this field lacks a tool that would effectively and simply combine a docking model and a mutation generator !


> [!NOTE]  
> Additionnal information needed about attempts, precursors and related projects

### 2.2. But what is a transformer ?
> Transformers are a class of deep learning models introduced in the field of natural language processing (NLP) but have since found applications across various domains. The core innovation of transformers is the self-attention mechanism, which allows the model to weigh the relevance of different parts of the input data when making predictions. This is particularly useful for capturing long-range dependencies in sequential data.

> In the context of protein modeling, transformers can process amino acid sequences and structural information to predict properties like folding patterns or binding sites. By treating protein sequences similarly to sentences in a language, transformers can learn complex patterns and relationships that govern protein behavior.

### 2.3. PocketGen Overview

PocketGen is a computational tool designed to create protein pockets that bind specifically to target ligand molecules. In simple terms, think of a protein pocket as a custom-made glove that fits a particular hand (the ligand) perfectly. Designing such a pocket is challenging because it involves predicting both the amino acid sequence and the three-dimensional structure of the protein region that interacts with the ligand.

PocketGen tackles this task by:

- Simultaneous Sequence and Structure Generation: It generates both the amino acid sequence and the atomic structure of the protein pocket at the same time. This ensures that the sequence can fold into the desired structure and interact effectively with the ligand.

- Multi-Level Interaction Modeling: PocketGen considers interactions at both the atomic level and the larger amino acid (residue) level. This means it looks at how individual atoms interact, as well as how groups of atoms (residues) influence each other and the ligand.

- Graph-Based Representation: The protein-ligand complex is represented as a graph, where nodes represent atoms or residues, and edges represent the interactions between them. This flexible representation allows the model to handle different sizes and types of molecules efficiently.

- Sequence Refinement with Protein Language Models: To ensure that the generated amino acid sequence is compatible with the predicted structure, PocketGen uses a protein language model (pLM). This model refines the sequence predictions based on known patterns in protein sequences, improving the likelihood that the protein will fold correctly.

Our project, Flint, builds upon PocketGen by integrating it with AutoDock Vina, a tool that predicts how well a ligand binds to a protein (the docking score). Flint uses this docking score directly in the optimization process, refining the generated protein pockets to enhance their binding specificity and strength toward the target ligand.

## 3. Dive into the Model core

Let's explore how Flint works at its core. We'll break down the main components that enable Flint to generate and optimize protein pockets effectively.



### 3.1. Features space

The feature space is essentially the set of all the information that the model uses to understand and predict protein-ligand interactions.

**Atom Representation:**

- 38-Dimensional Feature Vectors: Each atom in the protein and the ligand is represented by a vector containing 38 different features. These features capture various chemical and physical properties necessary for accurate modeling.

**Key Features Include:**

- Atom Type: Identifies the element, such as carbon (C), nitrogen (N), oxygen (O), sulfur (S), selenium (Se), and special cases like modified carbons (C*).

- Chemical Environment: Information about how the atom is bonded to others, which affects its reactivity and interactions.

- Partial Charge: Slight positive or negative charges on atoms influence how they interact with other charged or polar atoms.

- Hybridization State: Describes the atom's electron configuration, affecting bond angles and molecular geometry.

- Hydrophobicity: Indicates whether the atom is part of a hydrophobic (water-repelling) or hydrophilic (water-attracting) group.

- Aromaticity: Identifies atoms in aromatic rings, important for certain types of interactions like stacking between ring structures.

- Spatial Coordinates: The three-dimensional positions (x, y, z) of the atoms, crucial for understanding the molecule's shape and how it fits with others.

These features are important because they give the model information about how well the ligand will fit into the protein.


Notes ::--> dim(features) == 38 for all possible atoms including C*, C, Se ...
### 3.2. Scoring function

The scoring function is Flint's way of evaluating how good a particular protein pocket design is. It combines several factors to give an overall score that guides the optimization process. 

**Components of the Scoring Function:**

1. Binding Affinity (Docking Score, the most important constraint):

- AutoDock Vina Score: This score predicts how well the ligand fits into the protein pocket. A lower score indicates a stronger, more favorable binding.

2. Structural Validity Penalties:

- Avoiding Steric Clashes: Ensures atoms aren't unrealistically close together, which would be physically impossible.

- Realistic Bond Lengths and Angles: Enforces that the chemical bonds and angles in the protein follow known chemical standards.

- Protein Stability: Maintains the overall structure necessary for the protein to function properly.

3. Regularization Terms:

- Promoting Diversity: Encourages the generation of varied protein designs to explore different possibilities.


### 3.3. Optimization process (previously called Gradient descent)

PocketGen uses an optimization process to iteratively improve protein pocket designs. This process involves making small changes to the protein (mutations) and evaluating their effects.

Steps in the Optimization Process:

1. Initialization:

- Start with an initial protein structure and sequence, possibly based on the original protein or a previous design.
Mutation Generation:

- The model proposes changes to the amino acid sequence and predicts how these changes affect the protein's structure.
2. Evaluation:

- Use the scoring function to assess the new design, focusing on binding affinity and structural validity.
3. Feedback and Adjustment:

- Based on the evaluation, the model adjusts its parameters to favor mutations that improve the score.
4. Iteration:

- Repeat the process, refining the protein pocket design over multiple cycles.


## 4. Current results
### 4.1. Descriptive Statistics
### 4.2. Flaws and perspectives
## 5. Introducing Flint
### 5.1. Learning transfer strategy
### 5.2. New scoring function
### 5.3. Model training
### 5.4. Outstanding remarks
## 6. Comparative results
### 6.1. Descriptive Statistics
### 6.2. Flaws and perspectives
## 7. Conclusion
## 8. Reference