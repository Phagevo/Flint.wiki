## 1. Introduction
### 1.1. Modeling Objectives

This paper introduces **Flint**, a computational tool  with one simple mission : generating mutants of protein receptors with enhanced binding specificity towards a target ligand. Built on **PocketGen** and integrated with **AutoDock Vina** for affinity evaluation, **Flint** allows precise optimization of receptor-ligand interactions by embedding the docking score directly into its learning transfer process. Our results? Better binding specificity, more stable interactions, and a clear path forward to make Flint even smarter. Our project addresses a common problem in molecular biology : how can we design protein receptors that bind more specifically and tightly to a target molecule ? These interactions are crucial in many biological processes, including drug development. Traditionally, improving these interactions in the lab involves a lot of trial and error, which can be slow and inefficient. **Flint** should learn from the each mutant docking, optimizing the receptor’s structure through iterative changes. The goal is to generate receptors that binds significantly stronger to the ligand, without having to rely on physical experiments at every step.
## 1.2. Input Data Structure

**Flint** requires two key input files to operate: the 3D structure of the protein receptor in **PDB** format and the 3D structure of the ligand in **SDF** format. The latter is widely used to describe a quite small molecule, containing not only the 3D coordinates of the ligand’s atoms but also additional information such as bond types and stereochemistry ; while the PDB format is useful to describe the 3D coordinates of the protein's atoms, providing a detailed snapshot of its spatial configuration. It is a standard way to allow computing tools to access specific data about the receptor's geometry, active site, and flexibility for mutation generation. However, both of the input files are locally converted in the PDBQT format, specifically used in docking simulations like those run by AutoDock Vina. 

## 2. First approach
### 2.1. State of the Art

The issue we're trying to adress is for sure a central challenge in computational biology, and indeed, since some years, science is already able to use molecular dynamics simulations and structure-based algorithms to design new proteins. Since the AI revolution, machine learning and deep learning techniques are also integrated in the process to do plenty of predictive tasks that could have been terrible to do otherwise, even with the cutting-edge bruteforce algorithms. Tools like **AlphaFold** have revolutionized protein structure prediction, while generative and diffusion models have begun to explore the enormous space of possible protein mutations. However, this field lacks a tool that would effectively and simply combine a docking model and a mutation generator !

Several attempts have been made to bridge this gap. **Rosetta**, a widely used software suite for macromolecular modeling and design, includes modules for both protein docking and sequence design. While powerful, integrating these functionalities requires significant expertise and computational resources, making it less accessible for iterative mutation and docking cycles. Another tool, **ProteinMPNN**, was developed for rapid sequence design and generates protein sequences that are compatible with a given backbone structure. It excels in designing stable proteins but does not inherently account for ligand binding or optimize for improved docking scores.

Techniques like **inverse folding** methods have also been explored, which predict amino acid sequences from a given protein structure. While they can generate sequences that fold into a desired structure, they often do not consider ligand interactions during the design process. **Generative Adversarial Networks** (GANs) have been employed to generate novel protein structures and sequences; however, these models typically require extensive training data and may not focus specifically on enhancing ligand binding affinity. Additionally, **DiffDock**, a recent diffusion-based docking model, predicts protein-ligand binding poses with high accuracy. While DiffDock improves docking predictions, it does not generate receptor mutations to enhance binding affinity iteratively.

### 2.2. But what is a transformer ?

Transformers are a class of deep learning models that have significantly advanced the field of artificial intelligence, particularly in natural language processing. Introduced by Vaswani et al. in 2017, in one of the most known IA article ever published (Attention is all you need), the core innovation of transformers lies in their ability to handle sequences of data by focusing on the relationships between all elements simultaneously, rather than processing them sequentially. This is achieved through a mechanism known as self-attention, which allows the model to weigh the importance of different parts of the input data relative to each other when making predictions. At the heart of the transformer architecture is the concept of encoding input data into continuous vector representations and then computing attention scores between these representations. Mathematically, for an input sequence of vectors, the model computes queries $Q$, keys $K$, and values $V$ using learnable weight matrices $W_Q$, $W_K$, and $W_V$. Then, it calculates a score that determines how much attention should be paid to each part of the input. This is done using the scaled dot-product attention formula, where $d_k$ is the dimension of the key vectors. The softmax function ensures that the attention weights sum up to one !

$$
X = [x_1, x_2, \dots, x_n]
$$

$$
Q = X W_Q ; K = X W_K ; V = X W_V
$$

$$
\text{Attention}(Q, K, V) = \text{softmax} \left( \frac{Q K^\top}{\sqrt{d_k}} \right) V
$$

Transformers are built by stacking multiple layers, each consisting of a self-attention mechanism followed by a position-wise feed-forward network. The self-attention allows the model to consider the entire sequence at once, capturing dependencies regardless of their distance in the sequence. The feed-forward network, typically implemented as two linear transformations with a non-linear activation in between, further processes the data at each position independently. Besides, an essential component of transformers is the multi-head-paradigm, where the attention mechanism is replicated multiple times (a "head" is a replication) with different parameter sets. This allows the model to capture various types of relationships in the data. If there are $h$ heads, each head computes its own attention as described above, and the results are concatenated and linearly transformed to produce the final output of the attention layer.

In a Graph Transformer, the self-attention mechanism is modified to incorporate the graph's connectivity. The attention is computed not just over a sequence but over the nodes in the graph, taking into account their connections ; and it can be adjusted to only consider neighboring nodes or to weigh nodes differently based on their distance or type of connection. For a graph $G = (V, E)$, where $V$ is the set of nodes and $E$ is the set of edges, the attention mechanism can be easily modified (see the expression below). Here, $Q_i$ and $K_j$ are the query and key vectors for nodes $i$ and $j (respectively) ; $e_{ij}$ represents the edge features between nodes $i$ and $j$, and finally $\phi(e_{ij})$ is a function that maps these edge features to a scalar that influences the attention score.

$$
\text{Attention}(Q_i, K_j, e_{ij}) = \text{softmax} \left( \frac{Q_i K_j^\top + \phi(e_{ij})}{\sqrt{d_k}} \right)
$$

There's different types of layers in a Graph Transformer, and the point is that by stacking multiple of these, the model can capture intricate patterns and relationships within the protein structure. Each layer allows the model to aggregate information from a broader neighborhood in the graph, enabling it to learn complex dependencies.
 * Node Embedding Layers, transforms the raw features of each node (such as atom types, charges, etc.) into continuous vector representations suitable for processing by the model.
 * Edge Embedding Layer: Similarly, this layer processes the features of the edges (such as bond types or distances) into vector representations.
 * Graph Attention Layer: This is the core of the Graph Transformer, where the modified attention mechanism computes new representations for each node by attending to its neighbors, considering both node and edge features.
 * Feed-Forward Network: After the attention mechanism, this network applies non-linear transformations to each node's representation, enhancing the model's expressive power.


### 2.3. PocketGen Overview

PocketGen is a deep generative model designed for the full-atom generation of protein pockets that bind specifically to target ligand molecules. Unlike previous methods that focus solely on either protein sequence or structure generation, it co-designs both the amino acid sequences and the 3D structures of the protein pocket region. This integrated approach ensures sequence-structure consistency and effective ligand binding. PocketGen formulates the pocket generation task as a conditional generation problem : it aims to learn the conditional probability $P(B \mid A \setminus B, M)$, where $B$ represents the set of pocket residues to be generated, $A \setminus B$ denotes the protein scaffold (the rest of the protein excluding the pocket region), and $M$ is the target ligand. 

At the core of PocketGen is the equivariant bilevel graph transformer, a specialized neural network designed to capture multi-granularity interactions in protein-ligand complexes. The transformer operates on a geometric graph representation of the protein-ligand complex, where each residue or ligand is represented as a block (a set of atoms). The network consists of $L = 6$ layers, each comprising two main components (it's why we call it a "Bilevel" transformer). The first module is designed to compute attention at the atom-level and residue/ligand-level ; the second component is the Equivariant Feed-Forward Networks. They update atom representations and coordinates while preserving equivariance to 3D Euclidean transformations (such as rotation and translation). The total number of trainable parameters in the transformer is approximately 7 million, accounting for the weights in the attention mechanisms and feed-forward networks across all layers. Moreover, layer normalization is applied at each layer to stabilize and accelerate training.

To ensure sequence-structure consistency and incorporate evolutionary knowledge, PocketGen integrates a sequence refinement module that leverages pretrained protein language models (pLMs) from the ESM family. Specifically, the ESM-2 model with 650 million parameters is used. However, to reduce computational overhead, only a lightweight structural adapter is fine-tuned during training. The structural adapter consists of Structure-Sequence Cross-Attention. This mechanism aligns the structural representations from the transformer with the sequence representations from the pLM. For each residue, the structural representation is obtained by mean pooling over the atom features. The sequence representation is obtained from ESM, where the pocket residues are initially masked.

## 3. Dive into the Model core
### 3.1. Feature space

What we call "features" are essentially the set of all the information that the model uses to understand the world and make predictions ; and it's often modelized as a high-dimensional tensor of decimal numbers. In our case, each atom is represented by a vector containing 38 different features : in machine learning terms, we would have say that PocketGen's features dimension size is 38. These features capture various chemical and physical properties necessary for accurate modeling. First, it identifies the atom's element, such as (C), (N), (O), (S), (Se), and even detailed types like alpha-carbon (C*). All of that is described using a one-hot encoding (embedding vector). Then, in-depth description of what is happening during the interaction is added : how the atom is bonded, its partial charge, hybridization state, hydrophobicity, aromaticity, etc. For example, ligand atoms receive an embedding representing the ligand molecule's identity and characteristics. To account for the position of each atom within its residue or ligand, a positional encoding is included, that indexes the atom within the block. 

The featurizer function $\phi$ mathematically maps each atom $a_{i,j}$ to its corresponding feature vector $h_{i,j}$ as follows (see below). This concatenation results in a high-dimensional vector $h_{i,j} \in \mathbb{R}^{d_h}$, where $d_h$ is the total dimensionality of the features, set to 128 in PocketGen. The featurizer function ensures that all relevant atomic properties are encoded in a numerical format suitable for the neural network. For each residue or ligand block $i$, it aggregates the atom feature vectors into a matrix $H_i$, and the corresponding atom coordinates are compiled into a matrix $X_i \in \mathbb{R}^{n_i \times 3}$, therefore capturing the 3D spatial positions.

$$
\phi(a_{i,j}) = h_{i,j} = \text{Concat}(f_{\text{atom}}(a_{i,j}), f_{\text{residue}}(a_i), f_{\text{pos}}(j), q_{i,j}, h_{i,j}, \text{hydro}_{i,j}, \text{arom}_{i,j}) 
$$

![image](https://github.com/user-attachments/assets/8a7a1208-d432-49db-a9fd-892e0dadf02e)

To describe the interactions between atoms, PocketGen computes relative geometric features for pairs of connected blocks $(i, j)$. Basically, distance and euclidian distance are computed and then embedded using radial basis function (RBF) to create a continuous and differentiable representation. Here, $\beta$ is a scaling parameter, $\mu_k$ are the centers of the RBFs, and $K$ is the number of kernels :

$$
\text{RBF}(D_{ij}[p,q]) = \left[ \exp\left(-\beta (D_{ij}[p,q] - \mu_k)^2\right) \right]_{k=1}^K
$$

### 3.2. Loss function

Loss functions play a key role in machine learning because they measure how far off a model's predictions are from the actual results. They provide a clear way to assess how well or poorly the model is doing. By calculating the error in predictions, the loss function gives a number that the model uses to improve itself.

The main purpose of a loss function is to guide the model during training. As the model learns, it adjusts its internal settings to try and minimize the loss, which leads to better predictions. Without loss functions, there would be no systematic way for the model to improve its accuracy. Here is the loss function for our model:

$$
L = L_{\text{seq}} + \lambda_{\text{coord}} L_{\text{coord}} + \lambda_{\text{struct}} L_{\text{struct}}
$$

$$
L = -\frac{1}{n} \sum_{\text{residues}}^{n} P \log \hat{P} + \lambda_{\text{coord}}(\frac{1}{m} \sum_{\text{atoms}}^{m} \ell_\delta (\hat{X}, X)) + \lambda_{\text{struct}}(\sum_{\text{bonds}} \ell_\delta(\hat{B}, B) + \sum_{\text{angles}} \ell_\delta (\hat{A}, A))
$$

Let's try to understand it by expliciting these terms : $$L_{\text{seq}}$$ is the sequence prediction loss, which encourages the model to predict the correct amino acid sequences for the pocket residues using cross-entropy loss ; where $$P$$ is the true amino acid (one-hot encoded), and $$\hat{P}$$ is the predicted probability distribution over amino acids. $$L_{\text{coord}}$$ is the coordinate prediction loss, that ensures the predicted atomic positions are accurate, by applying the Huber  loss function (defined below) to the predicted ($$\hat{X}$$) and true ($$X$$) coordinates. Then, $$L_{\text{struct}}$$ is the structural regularization loss, added to maintain chemical plausibility by penalizing deviations in bond lengths and angles from standard values. It is calculated using the same principle as $$L_\text{coord}$$ for predicted bonds angles and lengths. Finally, $$\lambda$$ factors act like weights that balance the contributions of each term.

$$
\ell_\delta(a, b) = \begin{cases} \frac{1}{2} (a - b)^2 & \text{if } |a - b| \leq \delta, \\ \delta |a - b| - \frac{1}{2} \delta^2 & \text{otherwise.} \end{cases}
$$

### 3.3. Gradient descent

In machine learning, one of the core objectives is to build models that make accurate predictions, ie. reduce de loss function. However, building a good model isn't straightforward—it involves finding the optimal parameters (weights) that minimize errors, or in technical terms, minimize the "loss" of the model, that was defined previously. We cannot try all of the weights, since to find which one gives us the lowest loss function, we need another method to arrive at the minimum.

Gradient descent is one of the most used method in machine learning used to minimize the loss function, in order to  improve model's accuracy. It's an iterative optimization technique that helps find the best values for the model's parameters by reducing the loss step by step.

In practice, gradient descent works by calculating the gradient (or slope) of the loss function at a given point, indicating how much the loss would change if the parameters were adjusted. The model then updates its parameters in the opposite direction of this gradient, taking small steps to reduce the loss, ie improve the model. By repeating this process over many iterations, the model moves closer to the optimal solution where the loss is minimized.

The loss doesn't need to be minimal, in fact is it often avoided, since it means that the model is too adjusted to the data, which means that we are overfitting.

Consider a function $f(\theta)$, where $\theta$ represents the model's parameters. The goal is to minimize $f(\theta)$, which in machine learning represents the loss function.

Mathematically, gradient descent updates the parameters $\theta$ as follows:

$$
\theta := \theta - \alpha \nabla_{\theta} f(\theta)
$$

- $\theta$ are the parameters of the model.
- $\alpha$ is the learning rate, a small positive scalar determining the size of the steps taken during the update. It it one of the most important parameters. It is not necessarily constant: As the model becomes more accurate it doesn't need to change as much.
- $\nabla_{\theta} f(\theta)$ is the gradient of the function $f$ with respect to the parameters $\theta$.

The gradient $\nabla_{\theta} f(\theta)$ is a vector of partial derivatives of the function with respect to each parameter. The direction of the gradient points toward the steepest increase of the function, so moving in the opposite direction reduces the function's value. This process is repeated iteratively until convergence, meaning that the parameters $\theta$ reach a point where further updates produce negligible changes in the function's value.

**Algorithmic implementation:**
1. **Initialization**: Start with an initial guess for the parameters $\theta$.
2. **Compute the Gradient**: Calculate the gradient of the function $f$ with respect to $\theta$.
3. **Update the Parameters**: Adjust the parameters according to the update rule $\theta := \theta - \alpha \nabla_{\theta} f(\theta)$.
4. **Repeat**: Continue updating the parameters until the gradient is close to zero or another stopping criterion is met (e.g., a predefined number of iterations).

By following these steps, the algorithm gradually converges toward the values of $\theta$ that minimize the loss function, leading to an improved model.


## 4. Current results
### 4.1. Descriptive Statistics

You will find here a summary of one of the runs for the protein XylS Wild Type, and the ligand PA:
| ID         | delta_G  | Kd              | mutations (AA) |
|------------|----------|-----------------|----------------|
| original   | -12.0660 | 7.19e+08        | 0              |
| mutant_0   | -6.7186  | 1.12e+05        | 4              |
| mutant_1   | -6.5560  | 3.17e+05        | 4              |
| mutant_2   | -6.1796  | 3.46e+04        | 4              |
| mutant_3   | -13.0210 | 4.25e+09        | 5              |
| mutant_4   | -7.6204  | 5.16e+07        | 2              |
| mutant_5   | -12.0160 | 3.70e+07        | 4              |
| mutant_6   | -10.1612 | 1.28e+09        | 3              |
| mutant_7   | -6.5194  | 7.16e+08        | 4              |

Most mutants have poorer affinity than the original protein, but some have equal (see mutant_5) or even better affinity (see mutant_3).


### 4.2. Flaws

PocketGen has been useful in generating protein pocket mutants to improve ligand binding specificity, but its limitations are significant. Here is a non-exhaustive list of some of the issues the model faces: 

**Allosteric Effects**
PocketGen’s primary flaw is its failure to predict allosteric effects: the nonlocal interactions between distant protein regions that can dramatically alter ligand binding. This is not trivial. Allosteric regulation influences protein function in complex systems and can be essential for improving ligand binding beyond obvious proximal residue mutations. PocketGen is fine at direct-contact mutation but remains blind to non-obvious, long-range interactions that could result in better binding through indirect pathways, rendering it suboptimal in more complex scenarios.

The problem here, conceptually, is that PocketGen treats proteins as modular entities, each component somewhat independent, when in reality, proteins are not neatly divisible. Binding affinities are not simply additive from the sum of parts; there is emergent behavior resulting from allosteric effects, which requires modeling on a whole-protein level rather than focusing on merely local interactions.

**Sequence-Structure Consistency**
PocketGen faces challenges in ensuring that its co-designed sequences actually fold into the intended 3D structures. This is a classic problem: sequence design and structural prediction are often treated as distinct problems, but they are coupled—errors in sequence prediction can propagate into structural failures, especially with large, flexible pockets. This compromises stability and undermines confidence in predictions. Sequence-structure consistency is, at the core, a generalization issue—predictive accuracy deteriorates as the complexity or flexibility of the target increases, and current methods are insufficiently robust.


**Generalization to Novel Proteins**
PocketGen does well with the familiar, but with new proteins or less characterized ligands, performance drops off. This happens because the model has a baked-in bias from its training set, overfitting to well-understood, highly characterized proteins, which makes sense—this is where the bulk of biological data lies. However, this bias limits its ability to generalize beyond that set. When confronting novel proteins or unfamiliar sequences, it reverts to learned heuristics that may not apply. This is problematic for practical use, as real-world biological research often focuses precisely on these uncharacterized outliers.


**User Interface Constraints**
One of the more mundane yet impactful limitations of PocketGen is its user interface. The UI lacks flexibility, preventing advanced users from fully controlling mutation parameters or docking configurations. This is a familiar tale in bioinformatics: software that excels technically yet frustrates users because of a clunky, opaque interface. For iterative workflows—especially in mutation design and docking—the ability to customize, visualize, and manipulate processes in real-time is critical but largely absent here.


**Docking Accuracy and Computational Cost**
PocketGen's reliance on docking algorithms like AutoDock Vina reveals another, but rather minor flaw: its performance on proteins with dynamic binding sites or highly flexible ligands can degrade substantially. Coupled with the computational cost of iterative mutation and docking cycles, particularly for larger proteins, this limits its utility in practical research settings. These weaknesses manifest as a drag on both time and accuracy, forcing researchers into trade-offs between speed and precision—trade-offs that are not acceptable when dealing with high-stakes biological research.

## From Hackathon Success to Ongoing Refinement

During the D4Gen Hackathon Genopole 2024, we successfully implemented PocketGen, yielding promising results. Of the 10 proteins generated by the model and sent to the lab, one was confirmed to bind effectively after thorough laboratory analysis. This success demonstrated PocketGen’s ability to produce functional mutants that enhance protein-ligand interactions, validating the model’s underlying methodology.

Encouraged by these results, we set out to refine PocketGen to make it even better for the iGEM 2024 competition. The improvements were aimed at several areas, in which the model was lacking:
- Docking Box Calculation: We adjusted how the docking box was computed to improve accuracy and precision in directing the ligand toward the correct binding pocket.
- Code Readability and Usability: Object-oriented programming (OOP) principles were implemented, making the code cleaner and easier to use.
- Automatic Performance Checks: We integrated automated systems to evaluate the mutants generated, including metrics like stability, free energy ($\Delta G$), and the number of mutations. This helped streamline our process by ensuring that each mutant’s performance could be assessed without manual intervention.

Theoretically, these changes resulted in a stronger model than the one used during the hackathon. The new approach not only performed better on paper but also provided us with more efficient mutant generation and docking simulations. We are currently awaiting the laboratory results to validate these theoretical gains.

In the meantime, however, we decided to visualize and cross-check the results produced by PocketGen. During this analysis, we noticed a critical issue: the ligand was not docking properly into the correct pocket, despite the theoretical improvements. This docking failure was traced back to a miscalculation in how the docking box was being set.

We are now in the process of fixing this issue and refining the docking calculations to ensure that future ligands bind correctly. We expect to have this resolved by the Great Jamboree, where we will also have the lab results to fully validate the improvements made.

Looking forward, these fixes will be instrumental in shaping Flint, our next-generation tool, which will build upon PocketGen's foundation. Flint will address not only docking accuracy but also explore further avenues such as better sequence-structure consistency, improved handling of allosteric effects, and broader generalization across novel protein families.



## Ongoing Refinement and the Road to Flint

The corrected version of Flint would serve as an interface for a modified PocketGen, and would add two major improvements:

#### Enhanced Allosteric Effect Prediction
One of the key objectives for Flint will be addressing PocketGen’s limitation with allosteric effects. Flint will explore the use of graph-based neural networks (GNNs) to model protein interactions on a larger scale. These networks treat proteins as interconnected systems, allowing for predictions about how distant mutations might influence ligand binding indirectly through structural rearrangements. The aim is to incorporate data on known allosteric sites and use this to improve the model’s ability to predict how nonlocal changes can impact the protein’s functionality. Another method that we will use, will be to incorporate more datasets that have high allosteric effect, ie. the protein structure changes a lot when modifying the pocket. Also the loss function could be modified, to penalize changes in conformation. This option could be achieved through the alpha fold api, that would predict how much the global protein structure has changed, but it would be very costly.

#### User Interface Redesign
Flint will also attempt to address the current limitations of PocketGen’s user interface. The plan is to introduce a more modular and customizable UI, enabling researchers to have greater control over mutation parameters and docking settings. Flint will focus on providing real-time visual feedback, potentially incorporating tools like PyMOL for dynamic 3D visualization of protein-ligand interactions. This will allow users to iteratively refine their models with immediate feedback, potentially streamlining the research process.



## Conclusion

In summary, Flint emerges from some of the limitations of PocketGen, designed with a pragmatic focus on addressing some of the challenges in protein-ligand docking. By integrating more modeling of allosteric effects using graph-based neural networks and refining the user interface for greater flexibility, Flint seeks to correct the practical shortcomings encountered with PocketGen. The emphasis is on incremental, data-driven improvements that should help the tool generalize better to novel proteins, enhance sequence-structure consistency, and streamline the docking process. As the next iteration in this ongoing effort, Flint is not an endpoint but a step toward more effective protein engineering methodologies, potentially useful in a range of applied contexts.


---
## 5. Introducing Flint
### 5.1. Learning transfer strategy
### 5.2. New scoring function
### 5.3. Model training
## 6. Comparative results
### 6.1. Descriptive Statistics
### 6.2. Flaws and perspectives
## 7. Conclusion
## 8. Reference