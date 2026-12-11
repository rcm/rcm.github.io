# Compilation Instructions & Image Generation Prompts

## 1. How to Compile the Presentation with Pandoc

1. Save the Beamer Markdown file as `neuroevolution_presentation.md`.
2. Create a folder named `images/` in the same directory and save the generated figures using the exact filenames listed below.
3. Run the following command in your terminal (requires a LaTeX distribution such as TeX Live or MiKTeX and `pandoc`):

```bash
pandoc neuroevolution_presentation.md -t beamer -o neuroevolution_presentation.pdf --pdf-engine=pdflatex
```

## 2. Image Generation Prompts (For AI Image Generators or Vector Tools)

*Style note for consistency across all slides:* Use a clean, flat academic vector diagram style on a pure white background (`#FFFFFF`), high-contrast navy blue (`#1B365D`), teal (`#008080`), and warm amber (`#D97706`) accents, crisp sans-serif labels, and zero decorative clutter.

### Image 1: `images/01_taxonomy.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background comparing three paradigms of neuroevolution in three horizontal rows. Row 1 labeled "Fixed-Topology": static neural network graph with arrows showing evolving edge weights only. Row 2 labeled "NAS": evolving network graph structure followed by a separate gradient descent training block. Row 3 labeled "TWEANNs": unified evolutionary loop simultaneously mutating both nodes/connections and edge weights. Minimalist scientific illustration style, navy blue, teal, and amber palette, crisp sans-serif text, high resolution.

### Image 2: `images/02_permutation_problem.png`
> **Prompt:** Clean flat scientific diagram on a pure white background illustrating the competing conventions permutation problem in neural networks. Top left shows Parent A: a 3-layer neural network with hidden nodes ordered [A, B, C]. Top right shows Parent B: an identical functional network with hidden nodes ordered [C, B, A]. An "X" crossover symbol combines them into a bottom offspring network labeled "Broken Offspring" that has duplicate node [A] and missing node [C], marked with a red warning icon. Crisp vector lines, navy blue, teal, and coral red accents, minimalist textbook diagram style.

### Image 3: `images/03_neat_mapping.png`
> **Prompt:** Clean flat academic diagram on a pure white background illustrating NEAT genotype-to-phenotype mapping. Left side labeled "Genotype (Linear Genome)" shows a horizontal sequence of rectangular gene blocks with innovation numbers 1 to 5, listing In-Node, Out-Node, Weight, and Enabled status. Arrows point right to "Phenotype (Network Graph)", showing a small directed neural network with numbered input, hidden, and output nodes and weighted edges. Minimalist scientific vector illustration, navy blue and teal color scheme, crisp typography.

### Image 4: `images/04_complexification.png`
> **Prompt:** Clean flat scientific progression diagram on a pure white background showing NEAT complexification from left to right across four stages connected by arrows. Stage 1 ("Generation 1"): minimal neural network with 3 input nodes directly connected to 1 output node, zero hidden nodes. Stage 2 ("Add Node Mutation"): 1 hidden node splits a connection. Stage 3 ("Add Connection"): additional diagonal link added. Stage 4 ("Complex Topology"): multi-hidden-node graph with skip connections. Minimalist vector graphics, navy blue and amber highlights, crisp labels.

### Image 5: `images/05_hyperneat.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating HyperNEAT. Left side shows a small network labeled "CPPN" containing nodes with internal mathematical icons (sine wave, Gaussian bell curve, linear line) taking coordinates (x1, y1, x2, y2) as input and outputting weight w. An arrow points right to a 2D grid of neurons labeled "Spatial Substrate", where symmetric geometric connection patterns are painted across the grid based on neuron coordinates. Minimalist scientific diagram, navy blue, teal, and gold palette.

### Image 6: `images/06_wann.png`
> **Prompt:** Clean flat scientific diagram on a pure white background illustrating Weight Agnostic Neural Networks (WANNs). Center shows a sparse, sleek neural network topology where every edge is colored identically to represent a single shared weight parameter "w". Around it, three mini evaluation panels show the exact same network tested with shared weights w = -1.0, w = +0.5, and w = +2.0, all producing valid control outputs. Minimalist academic vector style, navy blue, teal, and warm orange accents.

### Image 7: `images/07_denser_grammar.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating Penousal Machado's DENSER framework. Left box labeled "Context-Free Grammar" shows production rules for CNN layers (Conv, Pool, FC) and hyperparameters. Middle box labeled "Two-Level Genotype" shows an outer array of layer modules and inner integer codons mapped via Grammatical Evolution. Arrow points right to "Phenotype (Deep CNN)" showing a multi-layer convolutional neural network ready for SGD training. Crisp scientific vector illustration, navy blue, teal, and amber palette.

### Image 8: `images/09_quality_diversity.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating Quality-Diversity (MAP-Elites) neuroevolution. Left shows an evolutionary mutation pool generating candidate neural networks. Arrows map candidates into a 2D grid archive on the right with axes "Network Size (Parameters)" and "Inference Latency (ms)". Colored cells in the grid contain distinct mini neural network topologies representing the highest-fitness elite for each niche, rather than a single global optimum. Minimalist scientific vector style, navy blue, teal, and amber palette.

### Image 9: `images/10_plasticity_ssl.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating Evolving Synaptic Plasticity. Top box labeled "Evolved Genome" contains Hebbian learning rule coefficients (A, B, C, D) rather than fixed weights. An arrow points down to a neural network labeled "Lifetime Adaptation", where synapse thickness dynamically strengthens and weakens in response to pre- and post-synaptic neuron firing signals during task interaction without backpropagation. Minimalist scientific illustration, navy blue, teal, and warm amber highlights.

### Image 10: `images/11_neuromorphic_hw.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating Hardware-Aware and Neuromorphic Neuroevolution. Left shows a sparse Spiking Neural Network (SNN) with discrete spike pulse icons and synaptic delay tags. Center arrow feeds the network into a hardware chip icon labeled "Target Silicon / Energy Profiler", outputting metrics for Accuracy, Joules, and Latency back into an evolutionary Pareto selection loop. Minimalist scientific diagram, navy blue, teal, and amber palette.

### Image 11: `images/12_robust_pinn.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background split into two panels. Left panel labeled "Adversarial Neuroevolution (NERO-Net)" shows an evolved multi-branch CNN evaluated simultaneously on clean images and perturbed adversarial images to maximize joint robustness. Right panel labeled "Evo-PINNs" shows an evolved neural network with custom mathematical activation functions (sine, tanh, Gaussian) solving a physics wave equation governed by PDE residual fitness. Minimalist textbook vector style, navy blue and teal colors.

### Image 12: `images/13_neat_operators.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating the four genetic operators in NEAT arranged in a 2x2 grid. Top-left ("Weight Mutation"): edge weights perturbed from w=0.5 to w=0.7. Top-right ("Add Connection"): dashed teal arrow adding a new link between two unconnected nodes. Bottom-left ("Add Node"): an existing edge w is disabled (dashed X) and split by a new amber hidden node with incoming weight 1.0 and outgoing weight w. Bottom-right ("Aligned Crossover"): two linear gene sequences aligned by matching innovation numbers 1 to 4, with disjoint genes inherited from the fitter parent. Crisp vector graphics, navy blue, teal, and amber palette.

### Image 13: `images/14_coegan_detail.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating COEGAN (Coevolutionary Generative Adversarial Networks). Left side shows a population of Generator neural networks grouped into species clusters (teal). Right side shows a competing population of Discriminator neural networks grouped into species clusters (navy blue). Bidirectional adversarial evaluation arrows connect Generators and Discriminators in the center, while bottom feedback arrows show structural mutations (adding/removing layers) plus gradient-based weight inheritance per generation. Minimalist textbook vector style.

### Image 14: `images/15_energize_detail.png`
> **Prompt:** Clean flat academic vector diagram on a pure white background illustrating the ENERGIZE neuroevolution framework. Left side shows candidate neural network topologies evaluated simultaneously by two modules: a "Task Accuracy Evaluator" and an "Energy & Hardware Profiler" (measuring Joules and FLOPs). Arrows lead right to a 2D Pareto frontier scatter plot with "Energy Consumption (Joules)" on the x-axis and "Classification Accuracy" on the y-axis, highlighting Pareto-optimal compact networks in amber and teal. Minimalist scientific vector illustration.