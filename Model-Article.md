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
Designing protein receptors with enhanced binding specificity is a central challenge in computational biology and drug discovery. Traditional methods often involve labor-intensive processes like directed evolution and high-throughput screening, which are time-consuming and costly. Computational approaches have sought to streamline this process by predicting protein-ligand interactions using molecular dynamics simulations and structure-based drug design.

Recent advances leverage machine learning and deep learning techniques to predict binding affinities and generate novel protein structures. Tools like AlphaFold have revolutionized protein structure prediction, while generative models have begun to explore the vast space of possible protein mutations. However, integrating these models with docking simulations to directly optimize binding specificity remains an emerging area of research.

### 2.2. But what is a transformer ?
Transformers are a class of deep learning models introduced in the field of natural language processing (NLP) but have since found applications across various domains. The core innovation of transformers is the self-attention mechanism, which allows the model to weigh the relevance of different parts of the input data when making predictions. This is particularly useful for capturing long-range dependencies in sequential data.

In the context of protein modeling, transformers can process amino acid sequences and structural information to predict properties like folding patterns or binding sites. By treating protein sequences similarly to sentences in a language, transformers can learn complex patterns and relationships that govern protein behavior.
### 2.3. PocketGen Overview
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