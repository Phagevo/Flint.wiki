## 0. Abstract

This paper introduces **Flint**, a computational tool  with one simple mission : generating mutants of protein receptors with enhanced binding specificity towards a target ligand. Built on **PocketGen** and integrated with **AutoDock Vina** for affinity evaluation, **Flint** allows precise optimization of receptor-ligand interactions by embedding the docking score directly into its learning transfer process. Our results? Better binding specificity, more stable interactions, and a clear path forward to make Flint even smarter.
## 1. Introduction
### 1.1. Modeling Objectives

**Flint** addresses a common problem in molecular biology : how can we design protein receptors that bind more specifically and tightly to a target molecule ? These interactions are crucial in many biological processes, including drug development. Traditionally, improving these interactions in the lab involves a lot of trial and error, which can be slow and inefficient. **Flint** should learn from the each mutant docking, optimizing the receptor’s structure through iterative changes. The goal is to generate receptors that binds significantly stronger to the ligand, without having to rely on physical experiments at every step.
## 1.2. Input Data Structure

**Flint** requires two key input files to operate: the 3D structure of the protein receptor in **PDB** format and the 3D structure of the ligand in **SDF** format.

- **PDB (Protein Data Bank) format** : describes the 3D coordinates of the protein's atoms, providing a detailed snapshot of its spatial configuration. This format is a standard, allowing chemical computing tools to access specific data about the receptor's geometry, active site, and flexibility for mutation generation.
  
- **SDF (Structure-Data File)** format : is used to describe the ligand, containing not only the 3D coordinates of the ligand’s atoms but also additional information such as bond types and stereochemistry. SDF is widely used for small molecules.

However, both of the input files are locally converted in the PDBQT format, specifically used in docking simulations like those run by AutoDock Vina. 

 - PDBQT (Protein Data Bank, Partial Charge, & Atom Type): a modified version of the PDB file format ; extending it by adding partial charges and docking-specific atom types.
## 2. First approach
### 2.1. State of the Art

The issue we're trying to adress is for sure a central challenge in computational biology, and indeed, since some years, science is already able to use molecular dynamics simulations and structure-based algorithms to design new proteins. Since the AI revolution, machine learning and deep learning techniques are also integrated in the process to do plenty of predictive tasks that could have been terrible to do otherwise, even with the cutting-edge bruteforce algorithms. Tools like **AlphaFold** have revolutionized protein structure prediction, while generative and diffusion models have begun to explore the enormous space of possible protein mutations. However, this field lacks a tool that would effectively and simply combine a docking model and a mutation generator !

Several attempts have been made to bridge this gap. **Rosetta**, a widely used software suite for macromolecular modeling and design, includes modules for both protein docking and sequence design. While powerful, integrating these functionalities requires significant expertise and computational resources, making it less accessible for iterative mutation and docking cycles. Another tool, **ProteinMPNN**, was developed for rapid sequence design and generates protein sequences that are compatible with a given backbone structure. It excels in designing stable proteins but does not inherently account for ligand binding or optimize for improved docking scores.

Techniques like **inverse folding** methods have also been explored, which predict amino acid sequences from a given protein structure. While they can generate sequences that fold into a desired structure, they often do not consider ligand interactions during the design process. **Generative Adversarial Networks** (GANs) have been employed to generate novel protein structures and sequences; however, these models typically require extensive training data and may not focus specifically on enhancing ligand binding affinity. Additionally, **DiffDock**, a recent diffusion-based docking model, predicts protein-ligand binding poses with high accuracy. While DiffDock improves docking predictions, it does not generate receptor mutations to enhance binding affinity iteratively.

Despite these advancements, there is still a need for an integrated tool that combines the capabilities of docking simulations with intelligent mutation generation. Such a tool would allow researchers to iteratively optimize protein receptors for stronger ligand binding without relying on physical experiments at every step.

> [!NOTE]
>Version moins formelle, écrite par IA:

Enhancing the binding affinity of proteins to specific molecules remains a significant challenge in biology. Considerable progress has been made through computer simulations and advanced algorithms for designing new proteins, and artificial intelligence has greatly accelerated these efforts. For instance, AlphaFold has revolutionized the prediction of protein structures, and we now have sophisticated models capable of generating a wide array of protein modifications.

However, there is still a lack of a straightforward tool that combines docking (determining how molecules fit together) with the generation of beneficial mutations. While attempts have been made to bridge this gap, existing solutions have limitations. Rosetta, for example, excels in protein modeling and can perform both docking and design tasks. The drawback is that it requires substantial technical expertise and significant computational resources. Similarly, ProteinMPNN efficiently designs protein sequences that fit a given backbone and is adept at creating stable proteins, but it does not consider how well these proteins will bind to other molecules.

Researchers have explored alternative approaches as well. Some have attempted inverse design—starting with a protein shape and predicting the sequence that would fold into that structure. Although innovative, this method often neglects potential interactions between the protein and other molecules. Others have utilized Generative Adversarial Networks (GANs), a type of artificial intelligence, to generate new protein structures and sequences. The downside is that these models require extensive training data and are not specifically focused on enhancing protein binding affinity. Additionally, a new tool called DiffDock excels at predicting how proteins and small molecules will interact, but it does not suggest modifications to strengthen binding.

Therefore, despite all this progress, a tool that can both simulate molecular docking and propose intelligent mutations to improve binding is still missing. Developing such a tool would be transformative, allowing researchers to fine-tune proteins for better binding without the need for experimental validation at every step. This could significantly accelerate various fields, from designing new drugs to engineering improved proteins for a wide range of applications.

> [!NOTE]  
> Additionnal information needed about attempts, precursors and related projects, DONE (à vérifier par Mathéo)

### 2.2. But what is a transformer ?

Transformers are a class of deep learning models that have significantly advanced the field of artificial intelligence, particularly in natural language processing. Introduced by Vaswani et al. in 2017, in one of the most known IA article ever published (Attention is all you need), the core innovation of transformers lies in their ability to handle sequences of data by focusing on the relationships between all elements simultaneously, rather than processing them sequentially. This is achieved through a mechanism known as self-attention, which allows the model to weigh the importance of different parts of the input data relative to each other when making predictions.

At the heart of the transformer architecture is the concept of encoding input data into continuous vector representations and then computing attention scores between these representations. Mathematically, for an input sequence of vectors

$X = [x_1, x_2, \dots, x_n]$

the model computes queries $Q$, keys $K$, and values $V$ using learnable weight matrices $W_Q$, $W_K$, and $W_V$:

$Q = X W_Q$, $K = X W_K$, $V = X W_V$

The attention mechanism calculates a score that determines how much attention should be paid to each part of the input. This is done using the scaled dot-product attention formula:

$\text{Attention}(Q, K, V) = \text{softmax} \left( \frac{Q K^\top}{\sqrt{d_k}} \right) V$

where $d_k$ is the dimension of the key vectors, and the softmax function ensures that the attention weights sum up to one.

Transformers are built by stacking multiple layers, each consisting of a self-attention mechanism followed by a position-wise feed-forward network. The self-attention allows the model to consider the entire sequence at once, capturing dependencies regardless of their distance in the sequence. The feed-forward network, typically implemented as two linear transformations with a non-linear activation in between, further processes the data at each position independently.

An essential component of transformers is the use of multi-head attention, where the attention mechanism is replicated multiple times (each replication is called a "head") with different parameter sets. This allows the model to capture various types of relationships in the data. If there are $h$ heads, each head computes its own attention as described above, and the results are concatenated and linearly transformed to produce the final output of the attention layer.

In the context of protein modeling, transformers can be adapted to handle the complex structures of proteins. Proteins can be represented as graphs, where nodes represent atoms or amino acids, and edges represent the bonds or spatial proximities between them. To process such graph-structured data, the transformer architecture is extended to a Graph Transformer.

In a Graph Transformer, the self-attention mechanism is modified to incorporate the graph's connectivity. The attention is computed not just over a sequence but over the nodes in the graph, taking into account their connections. The attention scores can be adjusted to only consider neighboring nodes or to weigh nodes differently based on their distance or type of connection.

For a graph $G = (V, E)$, where $V$ is the set of nodes and $E$ is the set of edges, the attention mechanism can be modified as:

$\text{Attention}(Q_i, K_j, e_{ij}) = \text{softmax} \left( \frac{Q_i K_j^\top + \phi(e_{ij})}{\sqrt{d_k}} \right)$

Here, $Q_i$ and $K_j$ are the query and key vectors for nodes $i$ and $j$, respectively, $e_{ij}$ represents the edge features between nodes $i$ and $j$, and $\phi(e_{ij})$ is a function that maps these edge features to a scalar that influences the attention score.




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