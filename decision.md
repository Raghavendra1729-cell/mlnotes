# Decision Trees – Notes

## Core Idea
- A **decision tree** works like a binary tree.
- At each node:
  - Pick a feature and threshold (`Age > 30`).
  - Split data into **left** (false) and **right** (true).
- Goal: reduce **impurity** → make subsets more homogeneous in class labels.

---

## Impurity Measures

### 1. Entropy
- From information theory.
- Binary case:
  \[
  H(p) = -p \log_2 p - (1-p)\log_2(1-p)
  \]
- Multi-class:
  \[
  H = -\sum_{i=1}^{k} p_i \log_2 p_i
  \]
- Range:
  - 0 → Pure (all samples one class).
  - 1 → Maximum uncertainty (binary 50–50).

### 2. Gini Index
- Formula:
  \[
  G = 1 - \sum_{i=1}^{k} p_i^2
  \]
- For binary:
  \[
  G = 2p(1-p)
  \]
- Range:
  - 0 → Pure.
  - 0.5 → Maximum uncertainty (binary balanced).

---

## How Splits Are Chosen
1. For each feature and threshold:
   - Split dataset into subsets.
   - Compute **weighted impurity** of subsets.

   Example (Entropy):
   \[
   IG = H(parent) - \sum_{j} \frac{N_j}{N} H(child_j)
   \]

   Example (Gini):
   \[
   \Delta G = G(parent) - \sum_{j} \frac{N_j}{N} G(child_j)
   \]

   where:
   - \(N_j\): number of samples in child node.
   - \(N\): number of samples in parent.

2. Choose the split with **maximum impurity reduction**.

3. Repeat recursively for each child node.

4. Stop when:
   - Node is pure.
   - Max depth reached.
   - Too few samples.

---

## Example Walkthrough

Dataset (binary classification: `Play = Yes/No`):

| Age | Income | Play |
|-----|--------|------|
| 25  | High   | No   |
| 32  | Low    | Yes  |
| 47  | Low    | Yes  |
| 51  | High   | No   |
| 23  | Low    | Yes  |

### Step 1: Root Node
- Try split `Age < 30`.

**Left (Age < 30):**  
- Samples = { (25,High,No), (23,Low,Yes) }  
- Class distribution = {Yes:1, No:1}  
- Entropy = 1.0  

**Right (Age ≥ 30):**  
- Samples = { (32,Low,Yes), (47,Low,Yes), (51,High,No) }  
- Class distribution = {Yes:2, No:1}  
- Entropy ≈ 0.918  

**Parent entropy:**  
- 3 Yes, 2 No → \( H = -\frac{3}{5}\log_2\frac{3}{5} - \frac{2}{5}\log_2\frac{2}{5} ≈ 0.971 \)

**Weighted child entropy:**  
\[
\frac{2}{5}(1.0) + \frac{3}{5}(0.918) = 0.951
\]

**Information Gain:**  
\[
0.971 - 0.951 = 0.020
\]

- If another feature yields higher IG, that becomes the root.
- Otherwise, `Age < 30` is selected.

---

## Key Points
- **Tree = binary splits** based on features.
- **Impurity = Entropy or Gini.**
- **Rule:** pick split with highest impurity reduction.
- Recursive process continues until stopping condition.

---
