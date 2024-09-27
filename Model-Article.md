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

PocketGen is a generation model designed to create protein pockets that bind specifically to target ligand molecules, that tackles this task by generating simultaneously both the amino acid sequence and the atomic structure of the protein pocket. This ensures that the sequence can fold into the desired structure and interact effectively with the ligand.

> - Graph-Based Representation: The protein-ligand complex is represented as a graph, where nodes represent atoms or residues, and edges represent the interactions between them. This flexible representation allows the model to handle different sizes and types of molecules efficiently.

> - Sequence Refinement with Protein Language Models: To ensure that the generated amino acid sequence is compatible with the predicted structure, PocketGen uses a protein language model (pLM). This model refines the sequence predictions based on known patterns in protein sequences, improving the likelihood that the protein will fold correctly.

> [!NOTE]  
> Need to specify layers, parameters, etc... and verify the graph-based computing

## 3. Dive into the Model core

> [!NOTE]  
> No introduction here + this chapter (3) should be about PocketGen only

### 3.1. Features space

What we call "features" are essentially the set of all the information that the model uses to understand the world and make predictions ; and it's often modelized as a high-dimensional tensor of decimal numbers. In our case, each atom is represented by a vector containing 38 different features : in machine learning terms, we would have say that PocketGen's features dimension size is 38. These features capture various chemical and physical properties necessary for accurate modeling. First, it identifies the atom's element, such as (C), (N), (O), (S), (Se), and even detailed types like alpha-carbon (C*). Then, in-depth description of what is happening during the interaction is added : how the atom is bonded, its partial charge, hybridization state, hydrophobicity, aromaticity and spacial coordinates.

> [!NOTE]  
> Now this part needs to describe the features dictionary AND the featurizer function in maths terms

### 3.2. Loss function

> The scoring function is Flint's way of evaluating how good a particular protein pocket design is. It combines several factors to give an overall score that guides the optimization process. 

> **Components of the Scoring Function:**

> 1. Binding Affinity (Docking Score, the most important constraint):

> - AutoDock Vina Score: This score predicts how well the ligand fits into the protein pocket. A lower score indicates a stronger, more favorable binding.

> 2. Structural Validity Penalties:

> - Avoiding Steric Clashes: Ensures atoms aren't unrealistically close together, which would be physically impossible.

> - Realistic Bond Lengths and Angles: Enforces that the chemical bonds and angles in the protein follow known chemical standards.

> - Protein Stability: Maintains the overall structure necessary for the protein to function properly.

> 3. Regularization Terms:

> - Promoting Diversity: Encourages the generation of varied protein designs to explore different possibilities.

### 3.3. Gradient descent

> [!NOTE]  
> Need to talk here about how the gradient is calculated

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