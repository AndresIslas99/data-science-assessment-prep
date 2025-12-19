# 📋 Data Science Assessment Quick Reference

> Print this page for quick reference during study sessions!

---

## 📊 Module 1: Statistics & Probability

### Probability Rules

| Rule | Formula | When to Use |
|------|---------|-------------|
| **Addition (OR)** | P(A∪B) = P(A) + P(B) - P(A∩B) | Either A or B happens |
| **Multiplication (AND)** | P(A∩B) = P(A) × P(B\|A) | Both A and B happen |
| **Complement (NOT)** | P(A') = 1 - P(A) | A does NOT happen |
| **Independent Events** | P(A∩B) = P(A) × P(B) | Events don't affect each other |
| **Mutually Exclusive** | P(A∪B) = P(A) + P(B) | Events can't happen together |

### Bayes' Theorem

```
                P(B|A) × P(A)
P(A|B) = ─────────────────────
                  P(B)

Where:
• P(A|B) = Posterior (what we want)
• P(B|A) = Likelihood
• P(A)   = Prior
• P(B)   = Evidence = P(B|A)×P(A) + P(B|A')×P(A')
```

### Combinatorics

| Type | Formula | Order Matters? | Repetition? |
|------|---------|----------------|-------------|
| **Permutation** | P(n,r) = n!/(n-r)! | ✅ Yes | ❌ No |
| **Combination** | C(n,r) = n!/(r!(n-r)!) | ❌ No | ❌ No |

**Memory trick:** 
- **P**ermutation = **P**osition matters (arrangements)
- **C**ombination = **C**hoosing only (selections)

### Descriptive Statistics

```
Mean (μ) = Σx / n

Variance (σ²) = Σ(x - μ)² / n

Standard Deviation (σ) = √Variance

Confidence Interval = x̄ ± z × (σ/√n)
```

| Confidence Level | Z-Score |
|-----------------|---------|
| 90% | 1.645 |
| 95% | 1.96 |
| 99% | 2.576 |

---

## 🤖 Module 2: Machine Learning Concepts

### Confusion Matrix

```
                    PREDICTED
                 Positive  Negative
           ┌──────────┬──────────┐
  Positive │    TP    │    FN    │  ← Actual Positive
   ACTUAL  ├──────────┼──────────┤
  Negative │    FP    │    TN    │  ← Actual Negative
           └──────────┴──────────┘
```

### Classification Metrics

| Metric | Formula | Question Answered |
|--------|---------|-------------------|
| **Precision** | TP / (TP + FP) | Of predicted positive, how many correct? |
| **Recall** | TP / (TP + FN) | Of actual positive, how many found? |
| **Accuracy** | (TP + TN) / Total | Overall, how many correct? |
| **F1 Score** | 2×(P×R) / (P+R) | Harmonic mean of P and R |
| **Specificity** | TN / (TN + FP) | Of actual negative, how many correct? |

### When to Use Each Metric

| Scenario | Priority Metric | Why |
|----------|----------------|-----|
| **Spam Detection** | Precision | Don't want to block important emails |
| **Cancer Screening** | Recall | Don't want to miss any cancer cases |
| **Balanced Dataset** | Accuracy | Simple and interpretable |
| **Imbalanced Dataset** | F1 Score | Balances precision and recall |

### Overfitting vs Underfitting

| Problem | Training Error | Test Error | Solution |
|---------|---------------|------------|----------|
| **Underfitting** | High | High | More features, less regularization |
| **Good Fit** | Low | Low | Keep it! |
| **Overfitting** | Very Low | High | More data, regularization, simpler model |

### Regularization

| Type | Penalty | Effect | Use When |
|------|---------|--------|----------|
| **L1 (Lasso)** | Σ\|β\| | Feature selection (sparse) | Many irrelevant features |
| **L2 (Ridge)** | Σβ² | Shrinks coefficients | Multicollinearity |
| **ElasticNet** | L1 + L2 | Combination | Best of both |

### Cross-Validation

```
K-Fold CV (k=5):
┌─────┬─────┬─────┬─────┬─────┐
│ Val │Train│Train│Train│Train│  Fold 1
├─────┼─────┼─────┼─────┼─────┤
│Train│ Val │Train│Train│Train│  Fold 2
├─────┼─────┼─────┼─────┼─────┤
│Train│Train│ Val │Train│Train│  Fold 3
├─────┼─────┼─────┼─────┼─────┤
│Train│Train│Train│ Val │Train│  Fold 4
├─────┼─────┼─────┼─────┼─────┤
│Train│Train│Train│Train│ Val │  Fold 5
└─────┴─────┴─────┴─────┴─────┘

Final Score = Average of all folds
```

---

## 🐼 Module 3: Pandas & Coding

### Pandas Cheat Sheet

```python
# Selection
df['col']                    # Single column (Series)
df[['col1', 'col2']]        # Multiple columns (DataFrame)
df.loc[row, col]            # By label
df.iloc[row, col]           # By position

# Filtering
df[df['col'] > 5]           # Single condition
df[(df['a'] > 5) & (df['b'] < 10)]  # Multiple conditions

# GroupBy
df.groupby('col').agg({
    'sales': 'sum',
    'quantity': 'mean'
})

# Common Operations
df.isna().sum()             # Count missing values
df.dropna()                 # Drop missing values
df.fillna(0)                # Fill missing values
df.drop_duplicates()        # Remove duplicates
df.sort_values('col')       # Sort by column
df.merge(df2, on='key')     # Join DataFrames
```

### HashMap Pattern (Two Sum)

```python
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# Time: O(n), Space: O(n)
```

### Frequency Counter Pattern

```python
from collections import Counter

def most_common(arr):
    counts = Counter(arr)
    return counts.most_common(1)[0][0]

# Time: O(n), Space: O(n)
```

### Sliding Window Pattern

```python
def max_sum_subarray(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i-k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum

# Time: O(n), Space: O(1)
```

### Matrix Traversal

```python
# 4 directions (up, down, left, right)
directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

# 8 directions (including diagonals)
directions = [(0,1), (0,-1), (1,0), (-1,0), 
              (1,1), (1,-1), (-1,1), (-1,-1)]

# BFS Template
from collections import deque

def bfs(grid, start):
    rows, cols = len(grid), len(grid[0])
    queue = deque([start])
    visited = {start}
    
    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                if (nr, nc) not in visited:
                    visited.add((nr, nc))
                    queue.append((nr, nc))
```

---

## ⏱️ Time Management Strategy

| Module | Time | Strategy |
|--------|------|----------|
| **Statistics** | 15-20 min | ~2 min/question, skip and return |
| **ML Concepts** | 15-20 min | ~2 min/question, skip and return |
| **Coding** | 35-45 min | Easy questions first, then harder ones |

### During the Assessment

1. ✅ Read question completely before answering
2. ✅ Eliminate obviously wrong answers first
3. ✅ Show your work (partial credit possible)
4. ✅ Skip hard questions, return later
5. ✅ Double-check calculations before submitting

---

## 🎯 Common Mistakes to Avoid

| Topic | Common Mistake | Correct Approach |
|-------|---------------|------------------|
| **Bayes' Theorem** | Forgetting to calculate P(B) | Always calculate denominator |
| **Combinations** | Using permutation formula | Check if order matters |
| **Precision/Recall** | Confusing the two | P = Predicted+, R = Recall actual |
| **Overfitting** | Thinking low training error is good | Compare train vs test error |
| **Pandas groupby** | Forgetting to aggregate | Always add .agg() or .sum() etc. |
| **Two Sum** | Using nested loops (O(n²)) | Use HashMap (O(n)) |

---

**Good luck! You've got this! 🍀**
