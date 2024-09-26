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

Imagine trying to design a key (the protein pocket) that fits perfectly into a lock (the ligand molecule). This is essentially what PocketGen does—it generates protein pockets that can bind specifically and tightly to a given ligand.

PocketGen is a computational tool that uses advanced machine learning techniques to tackle this complex task. The main challenge in designing protein pockets is accounting for the intricate ways in which proteins and ligands interact. Even small changes at the atomic level can significantly affect how well a protein binds to a ligand.

Here's how PocketGen approaches the problem:

- Simultaneous Sequence and Structure Generation: PocketGen doesn't just predict the sequence of amino acids in the protein pocket; it also predicts how these amino acids fold into a three-dimensional structure. This dual prediction ensures that the generated pocket is both chemically valid and structurally feasible.

- Multi-Level Interaction Modeling: It considers interactions at both the atom level and the amino acid residue level. This means it looks at how individual atoms interact and how larger groups of atoms (residues) influence each other and the ligand.

- Graph-Based Representation: PocketGen represents the protein-ligand complex as a graph, where nodes are atoms or residues, and edges represent the interactions between them. This allows it to handle the variability in atom counts across different molecules efficiently.

Our project, Flint, builds upon PocketGen by integrating it with AutoDock Vina, a tool that predicts how well a ligand fits into a protein pocket (i.e., the docking score). Flint uses the feedback from AutoDock Vina to refine the protein pockets generated by PocketGen, enhancing their binding specificity and strength.

## 3. Dive into the Model core
### 3.1. Features space

Notes ::--> dim(features) == 38 for all possible atoms including C*, C, Se ...
### 3.2. Scoring function
### 3.3. Gradient descent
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