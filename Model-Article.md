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

The layers in a Graph Transformer consist of:

Node Embedding Layer: This layer transforms the raw features of each node (such as atom types, charges, etc.) into continuous vector representations suitable for processing by the model.
Edge Embedding Layer: Similarly, this layer processes the features of the edges (such as bond types or distances) into vector representations.
Graph Attention Layer: This is the core of the Graph Transformer, where the modified attention mechanism computes new representations for each node by attending to its neighbors, considering both node and edge features.
Feed-Forward Network: After the attention mechanism, this network applies non-linear transformations to each node's representation, enhancing the model's expressive power.

By stacking multiple layers of these components, the model can capture intricate patterns and relationships within the protein structure. Each layer allows the model to aggregate information from a broader neighborhood in the graph, enabling it to learn complex dependencies.
The parameters that define the model include:
Embedding Dimensions: The size of the vectors used to represent nodes and edges. For instance, each atom might be represented by a 38-dimensional vector capturing various chemical and physical properties.
Number of Layers: The depth of the model, which determines how many times information is propagated and transformed through the network.
Number of Attention Heads: The number of parallel attention mechanisms in each layer. Multiple heads allow the model to focus on different aspects of the data simultaneously.

By integrating these components and carefully tuning these parameters, transformers can effectively model the complex, non-linear relationships inherent in protein structures. This makes them powerful tools for tasks such as protein design and predicting how proteins interact with ligands.

In our project, we leverage this advanced architecture to enable Flint (but more on our model later),to learn from each mutant docking, optimizing the receptor's structure through iterative changes. By using a Graph Transformer, we can capture the subtle nuances of protein-ligand interactions, allowing us to generate receptors that bind significantly stronger to the ligand without relying on physical experiments at every step.


### 2.3. PocketGen Overview

PocketGen is a deep generative model designed for the full-atom generation of protein pockets that bind specifically to target ligand molecules. Unlike previous methods that focus solely on either protein sequence or structure generation, PocketGen co-designs both the amino acid sequences and the 3D structures of the protein pocket region. This integrated approach ensures sequence-structure consistency and effective ligand binding.

#### Conditional Generation Framework

PocketGen formulates the pocket generation task as a conditional generation problem. It aims to learn the conditional probability $P(B \mid A \setminus B, M)$, where $B$ represents the set of pocket residues to be generated, $A \setminus B$ denotes the protein scaffold (the rest of the protein excluding the pocket region), and $M$ is the target ligand molecule. By conditioning on the existing protein scaffold and the ligand, PocketGen generates pocket sequences and structures that are compatible with the protein and have a high affinity for the ligand.

#### Equivariant Bilevel Graph Transformer

At the core of PocketGen is the equivariant bilevel graph transformer, a specialized neural network designed to capture multi-granularity interactions in protein-ligand complexes. The transformer operates on a geometric graph representation of the protein-ligand complex, where each residue or ligand is represented as a block (a set of atoms). The network processes both atom-level and residue/ligand-level interactions.

The transformer consists of $L = 6$ layers, each comprising two main components. The first is the Bilevel Attention Module. This module computes attention at both the atom level and the residue/ligand level, allowing the model to focus on relevant interactions when generating new sequences and coordinates. Atom-level attention is computed for each pair of connected blocks $i$ and $j$. The model computes query ($Q_i$), key ($K_j$), and value ($V_j$) matrices using trainable weight matrices $W_Q$, $W_K$, $W_V \in \mathbb{R}^{d_h \times d_r}$, where $d_h = 128$ is the hidden dimension, and $d_r = 64$ is the reduced dimension.

The attention scores are calculated using the relative positions of atoms and their features: $Q_i = H_i W_Q$, $K_j = H_j W_K$, and $V_j = H_j W_V$. The attention mechanism incorporates geometric information, such as relative coordinates $X_{ij}$ and distances $D_{ij}$, to inform the interaction strength. Radial basis functions (RBF) are applied to the distances to embed them into a higher-dimensional space.

Residue/ligand-level attention is then aggregated from the atom-level attention scores to compute attention at the block level, capturing higher-level interactions between residues and ligands. The attention mechanism uses multi-head attention with $h = 4$ heads, enabling the model to capture different aspects of the interactions simultaneously.

The second component is the Equivariant Feed-Forward Networks, which update atom representations $H_i$ and coordinates $X_i$ while preserving E(3)-equivariance (equivariance to 3D Euclidean transformations such as rotation and translation). The feed-forward networks consider the centroids of atom features and coordinates within each block: $h_c = \text{centroid}(H_i)$, $x_c = \text{centroid}(X_i)$. The updates are computed using $H_i' = H_i + \sigma_h(H_i, h_c, r_p)$ and $X_i' = X_i + \Delta x_p \sigma_x(H_i, h_c, r_p)$, where $\sigma_h$ and $\sigma_x$ are multi-layer perceptrons (MLPs), $\Delta x_p = X_i - x_c$, and $r_p$ is the RBF embedding of $\Delta x_p$.

Layer normalization is applied at each layer to stabilize and accelerate training. The total number of trainable parameters in the transformer is approximately 7 million, accounting for the weights in the attention mechanisms and feed-forward networks across all layers.

#### Sequence Refinement Module with Protein Language Models

To ensure sequence-structure consistency and incorporate evolutionary knowledge, PocketGen integrates a sequence refinement module that leverages pretrained protein language models (pLMs) from the ESM family. Specifically, the ESM-2 model with 650 million parameters is used. However, to reduce computational overhead, only a lightweight structural adapter is fine-tuned during training. The structural adapter consists of Structure-Sequence Cross-Attention. This mechanism aligns the structural representations from the transformer with the sequence representations from the pLM. For each residue, the structural representation $h_i^{\text{struct}}$ is obtained by mean pooling over the atom features $H_i$. The sequence representation $h_i^{\text{seq}}$ is obtained from the pLM, where the pocket residues are initially masked.

The cross-attention computes: $Q = H^{\text{seq}} W_Q$, $K = H^{\text{struct}} W_K$, $V = H^{\text{struct}} W_V$. The attention output is: $\text{CrossAttention}(Q, K, V) = \text{Softmax} \left( \frac{Q K^\top}{\sqrt{d_r}} \right) V$, where $W_Q$, $W_K$, $W_V \in \mathbb{R}^{d_h \times d_r}$ are trainable weights.

Following the cross-attention, a Bottleneck Feed-Forward Network with an intermediate dimension of $d_r / 2 = 32$ is applied to introduce non-linearity and abstract representations. During training, only the adapter layers (which have approximately 0.9 million parameters) are fine-tuned, while the rest of the pLM remains frozen. This approach allows the model to benefit from the rich evolutionary information encoded in the pLM without the computational cost of training the entire language model.

#### Training and Generation Protocol

PocketGen is trained using a combination of losses: Sequence Loss (cross-entropy loss for pocket residue type prediction), Coordinate Loss (Huber loss for atom coordinate predictions, ensuring accurate geometry), and Structural Loss (Huber loss for bond lengths and angles, promoting realistic local structures). The model employs a recycling strategy during training, similar to techniques used in AlphaFold2, allowing for deeper networks without extra memory costs. The total number of training iterations is 5,000, using the Adam optimizer with a learning rate of 0.0001 and a batch size of 64.

In the generation phase, PocketGen initializes the pocket region with estimated coordinates based on linear interpolations and extrapolations from known residues. The sequences are initialized with uniform distributions over amino acid types. The model performs three rounds of iterative refinement to generate the final pocket sequences and structures.


> - Graph-Based Representation: The protein-ligand complex is represented as a graph, where nodes represent atoms or residues, and edges represent the interactions between them. This flexible representation allows the model to handle different sizes and types of molecules efficiently.

> - Sequence Refinement with Protein Language Models: To ensure that the generated amino acid sequence is compatible with the predicted structure, PocketGen uses a protein language model (pLM). This model refines the sequence predictions based on known patterns in protein sequences, improving the likelihood that the protein will fold correctly.

> [!NOTE]  
> Need to specify layers, parameters, etc... and verify the graph-based computing, DONE (to be verified by Matheo)

## 3. Dive into the Model core

> [!NOTE]  
> No introduction here + this chapter (3) should be about PocketGen only

Since our model is based on pocketgen we will now explain the pocketgen in greater detail. 

### 3.1. Feature space

In PocketGen, the feature space is meticulously crafted to capture all the essential chemical, physical, and geometric properties necessary for modeling protein-ligand interactions. This involves defining a comprehensive features dictionary and a featurizer function that mathematically maps raw molecular data into high-dimensional representations suitable for neural network processing.

Each atom $a_{i,j}$ in the protein-ligand complex is characterized by a feature vector $h_{i,j}$ that encapsulates various properties. The atom type encoding represents the elemental identity of the atom (e.g., carbon, nitrogen, oxygen) using a one-hot encoding or embedding vector. If there are $N_{\text{atom}}$ possible atom types, this feature occupies a vector space of dimension $N_{\text{atom}}$. For protein atoms, the residue or ligand type encoding captures the biochemical properties of the residue $a_i$, while ligand atoms receive an embedding representing the ligand molecule's identity and characteristics. To account for the position of each atom within its residue or ligand, a positional encoding $f_{\text{pos}}(j)$ is included, where $j$ indexes the atom within the block. This encoding helps the model recognize the structural role of each atom.

Scalar values representing the partial electric charge $q_{i,j}$ and the hybridization state $h_{i,j}$ of the atom are incorporated, providing information about the atom's electronic environment and bonding capabilities. Hydrophobicity and aromaticity features quantify the hydrophobic or hydrophilic nature ($\text{hydro}_{i,j}$) and aromatic character ($\text{arom}_{i,j}$) of the atom, which are critical for understanding non-covalent interactions.

The featurizer function $\phi$ mathematically maps each atom $a_{i,j}$ to its corresponding feature vector $h_{i,j}$ as follows:

$\phi(a_{i,j}) = h_{i,j} = \text{Concat}(f_{\text{atom}}(a_{i,j}), f_{\text{residue}}(a_i), f_{\text{pos}}(j), q_{i,j}, h_{i,j}, \text{hydro}_{i,j}, \text{arom}_{i,j})$

This concatenation results in a high-dimensional vector $h_{i,j} \in \mathbb{R}^{d_h}$, where $d_h$ is the total dimensionality of the features, set to 128 in PocketGen. The featurizer function ensures that all relevant atomic properties are encoded in a numerical format suitable for the neural network.

For each residue or ligand block $i$, the featurizer function aggregates the atom feature vectors into a matrix $H_i$:

$H_i = \begin{bmatrix} h_{i,1}^\top \\ h_{i,2}^\top \\ \vdots \\ h_{i,n_i}^\top \end{bmatrix} \in \mathbb{R}^{n_i \times d_h}$

where $n_i$ is the number of atoms in block $i$. The corresponding atom coordinates are compiled into a matrix $X_i \in \mathbb{R}^{n_i \times 3}$, capturing the 3D spatial positions.

To capture the interactions between atoms, PocketGen computes relative geometric features for pairs of connected blocks $(i, j)$. The relative position between atoms $p$ in block $i$ and $q$ in block $j$ is given by:

$\Delta X_{ij}[p,q] = x_{i,p} - x_{j,q}$

The Euclidean distance between these atoms is:

$D_{ij}[p,q] = \|\Delta X_{ij}[p,q]\|_2$

These distances are embedded using radial basis functions (RBF) to create a continuous and differentiable representation:

$\text{RBF}(D_{ij}[p,q]) = \left[ \exp\left(-\beta (D_{ij}[p,q] - \mu_k)^2\right) \right]_{k=1}^K$

where $\beta$ is a scaling parameter, $\mu_k$ are the centers of the RBFs, and $K$ is the number of kernels.

Edges between blocks are associated with features $e_{ij}$ that encapsulate information about the relationships between blocks, such as bond types and spatial orientations. The featurizer function for edges $\phi_e$ maps a pair of blocks to their edge feature vector:

$e_{ij} = \phi_e(i,j) = \text{Concat}(\text{RBF}(\|x_{C\alpha i} - x_{C\alpha j}\|_2), \text{BondType}(i,j), \text{Orientation}(i,j))$

This edge feature vector provides the model with information about the distances between $C_\alpha$ atoms, the type of chemical bonds, and the relative orientation of the blocks.

These features are integrated into the attention mechanisms and feed-forward networks of the equivariant bilevel graph transformer. The atom-level attention scores between blocks $i$ and $j$ are calculated using the query, key, and value matrices derived from the atom feature matrices $H_i$ and $H_j$:

$Q_i = H_i W_Q, \quad K_j = H_j W_K, \quad V_j = H_j W_V$

where $W_Q, W_K, W_V \in \mathbb{R}^{d_h \times d_r}$ are trainable weight matrices, and $d_r$ is the reduced dimension. The attention scores incorporate the RBF-embedded distances:

$R_{ij} = \frac{1}{d_r} (Q_i K_j^\top + \sigma_D(\text{RBF}(D_{ij})))$

with $\sigma_D$ being a learnable function applied to the distance embeddings. The attention weights $\alpha_{ij}$ are then computed using a softmax function over $R_{ij}$.

The feed-forward networks update the atom features and coordinates while preserving E(3)-equivariance. The updates consider the centroids of atom features and coordinates within each block, ensuring that the transformations are consistent under rotations and translations.

By defining a rich feature space and a precise featurizer function, PocketGen equips the neural network with comprehensive information about each atom's chemical identity, physical properties, and spatial relationships. This detailed representation is crucial for modeling the intricate interactions within protein-ligand complexes and enables the model to generate accurate, biologically plausible protein pockets capable of binding specific ligand molecules effectively. This mathematical formulation of the feature space and featurizer function ensures that PocketGen can capture the complex patterns necessary for successful protein pocket design, balancing the need for rigorous modeling with computational efficiency.


> What we call "features" are essentially the set of all the information that the model uses to understand the world and make predictions ; and it's often modelized as a high-dimensional tensor of decimal numbers. In our case, each atom is represented by a vector containing 38 different features : in machine learning terms, we would have say that PocketGen's features dimension size is 38. These features capture various chemical and physical properties necessary for accurate modeling. First, it identifies the atom's element, such as (C), (N), (O), (S), (Se), and even detailed types like alpha-carbon (C*). Then, in-depth description of what is happening during the interaction is added : how the atom is bonded, its partial charge, hybridization state, hydrophobicity, aromaticity and spacial coordinates.

> [!NOTE]  
> Now this part needs to describe the features dictionary AND the featurizer function in maths terms, DONE (to be verified)

### 3.2. Loss function

### 3.2. Loss Function

In PocketGen, the loss function is meticulously designed to guide the model in generating protein pockets that are both structurally accurate and effective in binding target ligands. It balances three critical components:

$L = L_{\text{seq}} + \lambda_{\text{coord}} L_{\text{coord}} + \lambda_{\text{struct}} L_{\text{struct}},$

where $L_{\text{seq}}$ is the sequence prediction loss, $L_{\text{coord}}$ is the coordinate prediction loss, and $L_{\text{struct}}$ is the structural regularization loss. The terms $\lambda_{\text{coord}}$ and $\lambda_{\text{struct}}$ are weighting factors that balance the contributions of each loss term.

#### Sequence Prediction Loss ($L_{\text{seq}}$)

This term encourages the model to predict the correct amino acid sequences for the pocket residues using cross-entropy loss:

$L_{\text{seq}} = -\frac{1}{N} \sum_{i=1}^{N} p_i \log \hat{p}_i,$

where $N$ is the number of residues, $p_i$ is the true amino acid (one-hot encoded), and $\hat{p}_i$ is the predicted probability distribution over amino acids.

#### Coordinate Prediction Loss ($L_{\text{coord}}$)

To ensure that the predicted atomic positions are accurate, the model employs the Huber loss function:

$L_{\text{coord}} = \frac{1}{M} \sum_{j=1}^{M} \ell_\delta (\hat{X}_j, X_j),$

where $M$ is the total number of atoms, $\hat{X}_j$ are the predicted coordinates, $X_j$ are the true coordinates, and $\ell_\delta(a,b)$ is the Huber loss defined as:

$\ell_\delta(a, b) = \begin{cases} \frac{1}{2} (a - b)^2 & \text{if } |a - b| \leq \delta, \\ \delta |a - b| - \frac{1}{2} \delta^2 & \text{otherwise.} \end{cases}$

#### Structural Regularization Loss ($L_{\text{struct}}$)

This loss maintains chemical plausibility by penalizing deviations in bond lengths and angles from standard values:

$L_{\text{struct}} = \sum_{\text{bonds}} \ell_\delta (\text{Predicted Length}, \text{Standard Length}) + \sum_{\text{angles}} \ell_\delta (\text{Predicted Angle}, \text{Standard Angle}).$

By integrating these components, PocketGen effectively generates protein pockets that are sequence-accurate, structurally sound, and capable of binding target ligands. This balanced approach ensures that the designed proteins are both scientifically valid and practical for real-world applications.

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