# Let's use the Mathematical Theory of Communication as the starting point
Derivations of a set of metrics based on Shannon’s communication theory, grounded on Herrsmink’s metrics.

# Entropy Analysis of Two Test Sentences Using Shannon Information Theory

This document explains **how and under which assumptions** entropy-related measures can be computed for the following two sentences:

- **A**: *“Heavier bodies fall faster.”*  
- **B**: *“All bodies fall at the same speed.”*

The goal is **not** to assess truth or meaning directly, but to clarify what is **formally measurable** using Shannon’s information theory.

---

## 1. Fundamental Clarification

In the sense of **Claude Shannon**, **a single sentence does not have entropy by itself**.

Entropy is defined over a **random variable with an associated probability distribution**, not over an isolated message.

<img width="132" height="31" alt="image" src="https://github.com/user-attachments/assets/1b82263d-2e9b-416d-b1c8-287af07c411a" />


Therefore, before computing entropy, one must define **what random variable the sentences are samples from**.

---

## 2. Valid Modeling Approaches

Below are three legitimate and distinct ways to formalize the problem, each answering a different analytical question.

## 2.1 Token-Level Entropy (Language Model Perspective)

### Assumption
Each sentence is generated token by token by a language model with conditional probabilities.

<img width="91" height="30" alt="image" src="https://github.com/user-attachments/assets/837489a5-ff9a-4239-9799-188b0811540d" />

### Computation
For a sentence with \(N\) tokens

<img width="141" height="39" alt="image" src="https://github.com/user-attachments/assets/a938f929-1e23-42a3-b7c5-6a0b7ff19b23" />


### Interpretation
- **Lower entropy** → more predictable or conventional phrasing  
- **Higher entropy** → less expected wording  

### Expected qualitative outcome
- **Sentence B** aligns with modern physics and common knowledge → lower entropy  
- **Sentence A** reflects a historically common but incorrect belief → slightly higher entropy  

> This measures linguistic predictability, **not semantic truth**.


## 2.2 Semantic Entropy Over a Hypothesis Space

### Assumption
Define a latent random variable:

**H = underlying physical theory of motion**

Example hypothesis space:
- \(h_1\): Aristotelian physics  
- \(h_2\): Galilean / Newtonian physics  
- \(h_3\): vague or incorrect theory  

Each sentence induces a posterior distribution \(p(h \mid \text{sentence})\).

### Computation

<img width="85" height="26" alt="image" src="https://github.com/user-attachments/assets/bc277b8f-ae51-4169-9cc8-a1bad3aaa1b9" />


### Interpretation
- **Sentence A** is compatible with multiple interpretations → higher entropy  
- **Sentence B** strongly constrains the hypothesis space → lower entropy  

Here, **Sentence B is more informative**.


## 2.3 Information Gain (Recommended for Comparison)

Instead of absolute entropy, compute **information gain**:

<img width="198" height="25" alt="image" src="https://github.com/user-attachments/assets/91e48785-dcba-43c7-bbd1-da9bec7fda14" />


### Interpretation
- Measures how much uncertainty about the hypothesis space is reduced.
- **Sentence B** yields higher information gain.
- **Sentence A** may reduce little uncertainty or even increase it.

---

## 3. Common Conceptual Errors

Avoid the following mistakes:

- ❌ Assigning entropy directly to an isolated sentence  
- ❌ Equating entropy with truth or correctness  
- ❌ Interpreting high entropy as creativity or intelligence  
- ❌ Treating Shannon entropy as a measure of meaning  

---

## 4. Summary Table

| Approach | Well-defined? | What it measures |
|--------|---------------|------------------|
| Token-level entropy | Yes | Linguistic predictability |
| Semantic hypothesis entropy | Yes (with assumptions) | Uncertainty over interpretations |
| Information gain | Yes | Reduction of uncertainty |
| Sentence alone | ❌ No | Not defined in Shannon theory |

---

## 5. Final Remarks

- From a **strict Shannon perspective**, sentences A and B do not have entropy by themselves.
- From a **language model perspective**, Sentence B is expected to have lower entropy.
- From a **semantic-information perspective**, Sentence B conveys more information.

Any stronger claim requires **explicit modeling assumptions**.

---

## Next Steps

- Compute token-level entropy using logits from a concrete LLM.
- Define a Bayesian semantic model to estimate information gain.
- Compare results across models or corpora.

At that point, the analysis becomes empirical rather than speculative.

