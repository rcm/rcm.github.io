---
title: "Beyond Fixed Architectures"
subtitle: "The Evolution of Neural Network Topologies and Weights"
author: "Research Seminar"
date: "2026"
theme: "Boadilla"
colortheme: "whale"
fonttheme: "professionalfonts"
aspectratio: 169
header-includes:
  - \usepackage{booktabs}
  - \usepackage{amsmath}
  - \usepackage{graphicx}
  - \setbeamertemplate{navigation symbols}{}
---

# Module 1: Motivation & Core Challenges

## Why Evolve Both Topology and Weights?
* **Standard Deep Learning:** Relies on fixed, human-engineered architectures optimized purely via gradient descent.
* **Biological Reality:** Brains evolved both their *wiring diagrams* (topology) and *synaptic strengths* (weights) simultaneously.
* **TWEANNs:** *Topology and Weight Evolving Artificial Neural Networks* automate architectural discovery alongside parameter tuning.

::: {.notes}
Welcome everyone. Today we explore how artificial neural networks can evolve both their structure and their weights simultaneously, moving beyond fixed human-designed architectures—and how newer grammar-based, coevolutionary, and multi-objective paradigms extend this vision.
:::

## The Taxonomy of Neuroevolution (Yao, 1999)
\begin{columns}
\begin{column}{0.55\textwidth}
\begin{itemize}
    \item \textbf{Fixed-Topology Evolution:} Evolves weights on a static graph (replaces backpropagation).
    \item \textbf{Neural Architecture Search (NAS):} Evolves topology, then trains weights from scratch via SGD.
    \item \textbf{TWEANNs:} Co-evolves structure and weights in a unified evolutionary loop.
\end{itemize}
\end{column}
\begin{column}{0.45\textwidth}
\centering
\includegraphics[width=\textwidth]{images/01_taxonomy.jpeg}
\end{column}
\end{columns}

## Three Fundamental Bottlenecks of TWEANNs
1. **The Competing Conventions (Permutation) Problem:**
   * Different network topologies can represent the exact same function.
   * Naive crossover between two distinct graphs destroys functional sub-networks.
2. **Protecting Structural Innovation:**
   * Adding a new node or connection initially introduces noise and degrades fitness.
   * Standard selection eliminates novel structures before their weights can optimize.
3. **Search Space Explosion:**
   * High-dimensional topological spaces are intractable without incremental growth.

## Visualizing the Permutation Problem
\centering
\includegraphics[width=0.85\textwidth]{images/02_permutation_problem.jpeg}

*Crossing two functionally identical networks with different hidden node orderings yields a broken offspring missing critical features.*

# Module 2: Direct Encoding & NEAT

## Early Attempts Without Crossover: GNARL (Angeline et al., 1994)
* **Approach:** *GeNeralized Acquisition of Recurrent Links* (GNARL).
* **Mechanism:** Used Evolutionary Programming—relying **exclusively on mutation** (parametric weight perturbation + structural node/link addition/deletion).
* **Limitation:** By abandoning crossover entirely to avoid the permutation problem, GNARL sacrificed the ability to recombine useful sub-structures from different parents.

## NEAT's Genotype-Phenotype Mapping (Stanley & Miikkulainen, 2002)
\begin{columns}
\begin{column}{0.5\textwidth}
\begin{itemize}
    \item \textbf{Direct Encoding:} Every node and connection in the phenotype maps 1-to-1 to a gene in the linear genome.
    \item \textbf{Node Genes:} Specify inputs, hidden units, and outputs.
    \item \textbf{Connection Genes:} Specify \texttt{In-Node}, \texttt{Out-Node}, \texttt{Weight}, \texttt{Enabled} bit, and a global \texttt{Innovation Number}.
\end{itemize}
\end{column}
\begin{column}{0.5\textwidth}
\centering
\includegraphics[width=\textwidth]{images/03_neat_mapping.jpeg}
\end{column}
\end{columns}

## Genetic Operators in NEAT
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Weight Mutation:} Each connection weight is either perturbed with Gaussian noise or replaced with a uniform random value.
    \item \textbf{Add Connection:} Links two previously unconnected nodes with a random weight and assigns a new innovation ID.
    \item \textbf{Add Node (Edge Split):} Disables an existing edge $u \xrightarrow{w} v$, inserts node $h$, and adds $u \xrightarrow{1.0} h$ and $h \xrightarrow{w} v$ to preserve initial function.
    \item \textbf{Aligned Crossover:} Matches genes by innovation ID; inherits disjoint/excess genes from the fitter parent.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/13_neat_operators.jpeg}
\end{column}
\end{columns}

## Solving Crossover via Historical Markings
* Whenever a new structural gene appears via mutation, a global **Innovation Number** increments and is assigned to that gene.
* During crossover, genes with matching innovation numbers are aligned as homologous pairs.
* Non-matching genes (**disjoint** or **excess**) are inherited from the fitter parent without guesswork.

## Protecting Innovation via Speciation
* **Compatibility Distance ($\delta$):** Measures structural and weight divergence between two genomes:
  $$\delta = \frac{c_1 E}{N} + \frac{c_2 D}{N} + c_3 \cdot \bar{W}$$
  *(where $E$ = excess genes, $D$ = disjoint genes, $\bar{W}$ = average weight difference, $N$ = genome size)*
* **Explicit Fitness Sharing:** Organisms only compete primarily within their own topological species, giving new structures time to optimize their weights.

## Complexification: Starting Minimally
\centering
\includegraphics[width=0.85\textwidth]{images/04_complexification.jpeg}

*NEAT begins with a population of minimal networks (zero hidden nodes) and incrementally adds structure only when it improves fitness.*

# Module 3: Indirect Encoding & Scaling

## The Limits of Direct Encoding
* In NEAT, a network with $10^6$ connections requires a genome of $10^6$ genes.
* **Biological Contrast:** The human brain has $\approx 10^{14}$ synapses encoded by only $\approx 20,000$ protein-coding genes.
* **Solution:** *Indirect (Developmental) Encoding*—evolving a compact generative rule that constructs the network phenotype.

## Cellular Encoding (Gruau, 1994)
* Inspired by biological embryogenesis and cell division.
* Uses Genetic Programming to evolve **grammar trees** of developmental instructions (e.g., *split sequential*, *split parallel*, *modify weight*).
* Starting from a single ancestor cell, executing the tree unfolds a modular, repeating neural network topology.

## HyperNEAT & CPPNs (Stanley et al., 2009)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item Evolves a \textbf{Compositional Pattern Producing Network (CPPN)} instead of the target network directly.
    \item CPPNs use diverse activation functions (Gaussian, sine, linear) to generate geometric patterns.
    \item Queries pairs of neuron coordinates $(x_1, y_1)$ and $(x_2, y_2)$ on a spatial substrate to output connection weights:
    $$w = \text{CPPN}(x_1, y_1, x_2, y_2)$$
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/05_hyperneat.jpeg}
\end{column}
\end{columns}

## Geometric Regularity in HyperNEAT
* Because CPPNs operate over geometric coordinates, they naturally discover:
  * **Symmetry** (via Gaussian/symmetric activations)
  * **Repetition** (via periodic sine activations)
  * **Locality** (via distance-based inputs)
* **Key Advantage:** A trained CPPN can be queried at higher substrate resolutions without re-evolving the genome.

# Module 4: Deep Neuroevolution & Paradigm Shifts

## Scaling to Deep Learning: Large-Scale Evolution & CoDeepNEAT
* **Large-Scale Evolution (Real et al., 2017):**
  * Evolved image classifier topologies using mutations (insert/remove convolutions, skip connections) paired with *weight inheritance* (network morphism) so children avoid training from scratch.
* **CoDeepNEAT (Miikkulainen et al., 2019):**
  * Co-evolves two populations: **Modules** (small deep-learning sub-graphs) and **Blueprints** (high-level graphs assembling modules), trained with SGD at each evaluation.

## Grammar-Based Deep Neuroevolution: DENSER (Assunção, Lourenço, Machado, & Ribeiro, 2019)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{DENSER} (\textit{Deep Evolutionary Network Structured Representation}) shifts from raw graph mutation to \textbf{context-free grammars}.
    \item \textbf{Two-Level Genotype:} Outer level defines macro-structure (layers, connectivity); inner level encodes parameters and training hyperparameters via Grammatical Evolution.
    \item \textbf{Fast-DENSER++:} Incrementally increases training epochs across generations, yielding deployment-ready deep networks.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/07_denser_grammar.jpeg}
\end{column}
\end{columns}

## Coevolutionary GANs: COEGAN (Costa, Lourenço, Correia, & Machado, 2019)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Adversarial Coevolution:} Maintains two separate, competing populations—\textbf{Generators} and \textbf{Discriminators}—whose fitness depends on pairing against opponents.
    \item \textbf{Hybrid Optimization:} Applies NEAT-inspired structural mutations (adding/removing layers) alongside gradient-based weight updates and weight inheritance.
    \item \textbf{Stability \& Diversity:} Speciation protects novel generator architectures from premature extinction, mitigating mode collapse and vanishing gradients.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/14_coegan_detail.jpeg}
\end{column}
\end{columns}

## Energy-Aware Neuroevolution: ENERGIZE (Cortês, Lourenço, & Machado, 2024/2025)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Beyond Pure Accuracy:} Standard neuroevolution favors oversized, power-hungry architectures unsuitable for edge deployment.
    \item \textbf{Hardware \& Energy Profiling:} Evaluates candidate topologies on both predictive performance and actual energy consumption (Joules) / physical plausibility.
    \item \textbf{Multi-Objective Selection:} Uses Pareto-based evolutionary search to discover compact, green topologies along the accuracy–energy frontier.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/15_energize_detail.jpeg}
\end{column}
\end{columns}

## Weight Agnostic Neural Networks (Gaier & Ha, 2019)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Core Question:} How much of a task can be solved by \textit{topology alone}, without weight training?
    \item \textbf{Mechanism:} Uses NEAT-style topological search, but assigns a \textit{single shared weight} $w$ to every connection in the network.
    \item Evaluates each topology across a rollout of shared weights $w \in \{-2, -1, -0.5, +0.5, +1, +2\}$.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/06_wann.jpeg}
\end{column}
\end{columns}

## Summary Comparison Matrix
\begin{table}[]
\centering
\scriptsize
\begin{tabular}{@{}lllll@{}}
\toprule
\textbf{Method} & \textbf{Encoding} & \textbf{Weight Handling} & \textbf{Scale} & \textbf{Key Strength} \\ \midrule
\textbf{NEAT} & Direct graph & Evolved per link & Small--Med & Principled crossover \\
\textbf{HyperNEAT} & Indirect (CPPN) & Queried by geometry & Large & Symmetry \& repetition \\
\textbf{CoDeepNEAT} & Modular Direct & Gradient descent & Very Large & Deep CNN/RNN design \\
\textbf{DENSER} & Context-free Grammar & Gradient descent & Very Large & Flexible layers \& hyperparams \\
\textbf{COEGAN} & Coevolutionary Direct & Adversarial SGD + inherit & Medium & Stable GAN topology search \\
\textbf{ENERGIZE} & Multi-obj Grammar/Graph & Gradient descent & Medium--Large & Energy-efficient architectures \\
\textbf{WANNs} & Direct graph & Single shared weight & Small--Med & Pure topological bias \\ \bottomrule
\end{tabular}
\end{table}

# Module 5: New Directions in Neuroevolution

## Direction 1: Quality-Diversity & Open-Endedness (MAP-Elites & POET)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Beyond Single Optima:} Traditional evolution converges to one peak; Quality-Diversity (QD) illuminates a full archive of high-performing, structurally distinct networks.
    \item \textbf{MAP-Elites Mechanics:} Maps candidate topologies into behavioral/structural niches (e.g., parameter count vs. inference latency) and keeps the elite per cell.
    \item \textbf{Open-Ended Coevolution (POET):} Co-evolves environmental challenges alongside agent topologies so complexity grows endlessly.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/09_quality_diversity.jpeg}
\end{column}
\end{columns}

## Direction 2: Evolving Synaptic Plasticity & Self-Supervision
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Baldwin Effect \& Meta-Learning:} Instead of evolving static weights, genomes encode local \textit{Hebbian plasticity rules}:
    $$\Delta w_{ij} = \eta \cdot (A x_i y_j + B x_i + C y_j + D)$$
    \item \textbf{Lifetime Adaptation:} Networks start with random weights and self-organize during their lifetime without backpropagation.
    \item \textbf{Self-Supervised Neuroevolution:} Evolves architectures and augmentation pipelines using contrastive objectives, eliminating labeled data bottlenecks.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/10_plasticity_ssl.jpeg}
\end{column}
\end{columns}

## Direction 3: Hardware-Aware & Neuromorphic Neuroevolution
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Closing the Sim-to-Silicon Gap:} Evaluates candidate topologies directly on target hardware (FPGAs, edge MCUs, neuromorphic chips) or surrogate energy models.
    \item \textbf{Spiking Neural Networks (EONS):} Evolves sparse, event-driven topologies, synaptic delays, and firing thresholds where gradient descent struggles due to non-differentiable spikes.
    \item \textbf{Multi-Objective Selection:} Uses NSGA-II / Pareto ranking to balance accuracy, Joules per inference, and memory footprint.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/11_neuromorphic_hw.jpeg}
\end{column}
\end{columns}

## Direction 4: Adversarial Robustness & Scientific Discovery (NERO-Net & Evo-PINNs)
\begin{columns}
\begin{column}{0.52\textwidth}
\begin{itemize}
    \item \textbf{Intrinsic Adversarial Robustness (NERO-Net):} Evolves flexible CNN connectivity and multi-scale blocks while co-optimizing clean and adversarial accuracy simultaneously.
    \item \textbf{Physics-Informed Neuroevolution (Evo-PINNs):} Evolves network topologies and custom activation functions to solve partial differential equations (PDEs) where standard architectures suffer spectral bias.
    \item \textbf{Why Evolution Excels Here:} Non-differentiable constraints (adversarial attacks, PDE boundary residuals) act directly as fitness signals.
\end{itemize}
\end{column}
\begin{column}{0.48\textwidth}
\centering
\includegraphics[width=\textwidth]{images/12_robust_pinn.jpeg}
\end{column}
\end{columns}

# Module 6: Conclusion & Synthesis

## Key Takeaways
1. **Topology is Inductive Bias:** Architecture actively shapes computation, whether via pure structure (WANNs), grammar-constrained deep blocks (DENSER), or spiking delays (EONS).
2. **Representation Determines Scalability:** Moving from direct graphs (NEAT) to geometric CPPNs (HyperNEAT) and context-free grammars (DENSER) unlocks deep architectures.
3. **From Accuracy to Multi-Objective Adaptation:** Modern neuroevolution excels where gradients falter—optimizing energy efficiency (ENERGIZE), behavioral diversity (MAP-Elites), lifetime plasticity, and adversarial robustness.

## References & Further Reading
\tiny
* Angeline, P. J., Saunders, G. M., & Pollack, J. B. (1994). An evolutionary algorithm that constructs recurrent neural networks. *IEEE Trans. Neural Networks*, 5(1), 54–65.
* Assunção, F., Lourenço, N., Machado, P., & Ribeiro, B. (2019). DENSER: Deep evolutionary network structured representation. *Genetic Programming and Evolvable Machines*, 20(1), 5–35.
* Cortês, G., Lourenço, N., & Machado, P. (2025). ENERGIZE: A neuroevolution framework for energy-efficient machine learning. *IEEE Trans. Evolutionary Computation*.
* Costa, V., Lourenço, N., Correia, J., & Machado, P. (2019). COEGAN: Evaluating the coevolution effect in generative adversarial networks. *GECCO*, 374–382.
* Gaier, A., & Ha, D. (2019). Weight agnostic neural networks. *NeurIPS*, 32.
* Miikkulainen, R., et al. (2019). Evolving deep neural networks. In *AI in the Age of Neural Networks and Brain Computing* (pp. 293–312).
* Mouret, J.-B., & Clune, J. (2015). Illuminating search spaces by mapping elites. *arXiv:1504.04909*.
* Risi, S., Tang, Y., Ha, D., & Miikkulainen, R. (2025). *Neuroevolution: Harnessing Creativity in AI Agent Design*. MIT Press.
* Soltoggio, A., Stanley, K. O., & Risi, S. (2018). Born to learn: The inspiration, progress, and future of evolved plastic artificial neural networks. *Neural Networks*, 108, 48–67.
* Stanley, K. O., & Miikkulainen, R. (2002). Evolving neural networks through augmenting topologies. *Evolutionary Computation*, 10(2), 99–127.
* Stanley, K. O., Clune, J., Lehman, J., & Miikkulainen, R. (2019). Designing neural networks through neuroevolution. *Nature Machine Intelligence*, 1(1), 24–35.
