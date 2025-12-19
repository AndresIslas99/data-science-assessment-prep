<div align="center">

# 🎯 Data Science Assessment Prep

### Comprehensive Study Guide for Technical Interviews & Coding Assessments

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

[📊 Statistics](#-module-1-statistics--probability) • [🤖 ML Concepts](#-module-2-machine-learning-concepts) • [🐼 Pandas & Coding](#-module-3-pandas--coding) • [🔥 Mock Exam](#-hard-mode-mock-exam) • [🚀 Quick Start](#-quick-start)

---

<img src="assets/banner.svg" alt="Data Science Assessment Prep" width="800">

</div>

## 📋 Overview

A comprehensive, open-source study guide for **Data Science technical assessments** commonly used by top consulting firms, tech companies, and startups in their hiring process.

Whether you're preparing for a CodeSignal GCA, HackerRank assessment, or any data science technical interview, this resource covers the core concepts you need to master.

### 🎯 Who Is This For?

- 📊 **Data Scientist** candidates
- 📈 **Data Analyst** candidates  
- 🤖 **ML Engineer** candidates
- 💼 **Business/Data Analytics** candidates
- 🎓 **Students** entering the data field

### ✨ Key Features

- 📝 **Interactive Jupyter Notebooks** with runnable examples
- 📊 **Visual explanations** of complex concepts
- 🧮 **Step-by-step solutions** with mathematical derivations
- 💡 **Pro tips** and common pitfalls to avoid
- ⏱️ **Timed mock exam** simulating real test conditions
- 🎯 **Practice problems** at multiple difficulty levels

---

## 📚 What's Covered

| Module | Topics | Typical Time | Questions |
|--------|--------|--------------|-----------|
| **Statistics & Probability** | Bayes' theorem, combinatorics, confidence intervals, distributions | 15-20 min | 7-10 |
| **Machine Learning Concepts** | Classification metrics, confusion matrix, cross-validation, regularization | 15-20 min | 7-10 |
| **Pandas & Coding** | Data manipulation, groupby, algorithms, optimization patterns | 35-45 min | 3-5 |

---

## 📁 Repository Structure

```
data-science-assessment-prep/
├── 📓 notebooks/
│   ├── 01_Statistics_Probability.ipynb   # Probability, Bayes, combinatorics
│   ├── 02_ML_Concepts.ipynb              # Classification, metrics, regularization
│   ├── 03_Pandas_Coding.ipynb            # Pandas, algorithms, patterns
│   └── 04_HARD_MODE_EXAM.ipynb           # Full timed mock exam
├── 📚 docs/
│   ├── INSTALLATION_GUIDE.md             # Detailed setup instructions
│   └── CHEATSHEET.md                     # Quick reference card
├── 🎨 assets/
│   └── banner.svg                        # Repository banner
├── 📋 requirements.txt                   # Python dependencies
├── 🐍 environment.yml                    # Conda environment
├── 📄 LICENSE                            # MIT License
├── 🤝 CONTRIBUTING.md                    # Contribution guidelines
└── 📖 README.md                          # You are here
```

---

## 🚀 Quick Start

### Option 1: Using Conda (Recommended)

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/data-science-assessment-prep.git
cd data-science-assessment-prep

# Create conda environment
conda env create -f environment.yml

# Activate environment
conda activate ds-prep

# Launch Jupyter
jupyter lab
```

### Option 2: Using pip

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/data-science-assessment-prep.git
cd data-science-assessment-prep

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter lab
```

### Option 3: Google Colab (No Installation)

Click the badges below to open notebooks directly in Google Colab:

| Notebook | Open in Colab |
|----------|---------------|
| 01 - Statistics & Probability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/data-science-assessment-prep/blob/main/notebooks/01_Statistics_Probability.ipynb) |
| 02 - ML Concepts | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/data-science-assessment-prep/blob/main/notebooks/02_ML_Concepts.ipynb) |
| 03 - Pandas & Coding | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/data-science-assessment-prep/blob/main/notebooks/03_Pandas_Coding.ipynb) |
| 04 - Mock Exam | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/data-science-assessment-prep/blob/main/notebooks/04_HARD_MODE_EXAM.ipynb) |

---

## 📊 Module 1: Statistics & Probability

**Time:** 15-20 minutes | **Questions:** 7-10

### Topics Covered

- ✅ **Probability Rules** - Addition, multiplication, complement
- ✅ **Conditional Probability** - P(A|B) calculations
- ✅ **Bayes' Theorem** - Prior, likelihood, posterior
- ✅ **Combinatorics** - Permutations, combinations
- ✅ **Descriptive Statistics** - Mean, median, mode, variance
- ✅ **Distributions** - Normal, binomial, Poisson
- ✅ **Confidence Intervals** - Z-scores, margin of error

### Key Formulas

```
Bayes' Theorem:     P(A|B) = P(B|A) × P(A) / P(B)
Combinations:       C(n,r) = n! / (r! × (n-r)!)
Confidence Interval: x̄ ± z × (σ/√n)
```

---

## 🤖 Module 2: Machine Learning Concepts

**Time:** 15-20 minutes | **Questions:** 7-10

### Topics Covered

- ✅ **Confusion Matrix** - TP, TN, FP, FN
- ✅ **Classification Metrics** - Precision, Recall, F1, Accuracy
- ✅ **ROC & AUC** - Threshold selection, curve interpretation
- ✅ **Overfitting/Underfitting** - Bias-variance tradeoff
- ✅ **Cross-Validation** - K-fold, stratified, LOOCV
- ✅ **Regularization** - L1 (Lasso), L2 (Ridge)
- ✅ **Ensemble Methods** - Bagging, Boosting, Random Forest

### Key Formulas

```
Precision = TP / (TP + FP)      "Of predicted positive, how many correct?"
Recall    = TP / (TP + FN)      "Of actual positive, how many found?"
F1 Score  = 2 × (P × R) / (P + R)
Accuracy  = (TP + TN) / Total
```

---

## 🐼 Module 3: Pandas & Coding

**Time:** 35-45 minutes | **Questions:** 3-5 (increasing difficulty)

### Topics Covered

- ✅ **Pandas Essentials** - Selection, filtering, indexing
- ✅ **GroupBy Operations** - Aggregations, transforms
- ✅ **Data Cleaning** - Missing values, duplicates
- ✅ **Feature Engineering** - Creating new columns
- ✅ **HashMap Patterns** - Two Sum, frequency counting
- ✅ **Matrix Operations** - Grid traversal, spiral order
- ✅ **Optimization** - Time/space complexity

### Common Patterns

```python
# GroupBy with multiple aggregations
df.groupby('category').agg({
    'sales': ['sum', 'mean'],
    'quantity': 'count'
})

# Two Sum (HashMap pattern) - O(n)
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
```

---

## 🔥 Hard Mode Mock Exam

A complete timed simulation designed to be **harder than most real assessments**:

- ⏱️ **Total Time:** 70 minutes (strict)
- 📊 **Module 1:** 15 minutes (8 questions)
- 🤖 **Module 2:** 15 minutes (8 questions)
- 💻 **Module 3:** 40 minutes (4 questions)
- 📈 **Passing Score:** 140/200 (70%)

### How to Use

1. Close all study materials
2. Set a timer for 70 minutes
3. Complete all sections without breaks
4. Check solutions only after finishing everything
5. Review mistakes and identify weak areas

---

## 📈 Study Plan

### Week 1: Foundations
- [ ] Day 1-2: Statistics & Probability notebook
- [ ] Day 3-4: ML Concepts notebook
- [ ] Day 5-7: Pandas & Coding notebook

### Week 2: Practice & Mastery
- [ ] Day 1-2: Review weak areas from Week 1
- [ ] Day 3: First mock exam attempt
- [ ] Day 4-5: Deep dive on missed topics
- [ ] Day 6: Second mock exam attempt
- [ ] Day 7: Final review & rest

### Day Before Assessment
- [ ] Light review of key formulas
- [ ] Get good sleep (8+ hours)
- [ ] Prepare your test environment

---

## 💡 Pro Tips

### General Strategy
1. **Read questions carefully** - Don't rush, understand what's asked
2. **Manage your time** - Skip hard questions, return later
3. **Use process of elimination** - On multiple choice questions
4. **Double-check calculations** - Simple math errors are common

### Module-Specific Tips

| Module | Tip |
|--------|-----|
| **Statistics** | Draw probability trees for complex problems |
| **ML Concepts** | Memorize the confusion matrix quadrants |
| **Pandas** | Know `groupby().agg()` and `apply()` patterns cold |
| **Algorithms** | HashMap solves most "find pair" problems in O(n) |

---

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ways to Contribute
- 🐛 Report bugs or errors in solutions
- 💡 Suggest new practice problems
- 📝 Improve explanations or add visualizations
- 🌐 Add translations to other languages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- The data science community for sharing knowledge
- All contributors who help improve this resource
- Everyone who stars ⭐ and shares this repo

---

<div align="center">

### ⭐ If this helped you, please star the repository!

**Good luck with your assessment!** 🍀

[Report Bug](https://github.com/YOUR_USERNAME/data-science-assessment-prep/issues) · [Request Feature](https://github.com/YOUR_USERNAME/data-science-assessment-prep/issues) · [Contribute](CONTRIBUTING.md)

---

*This is a community-driven, open-source educational resource. Not affiliated with any company or assessment platform.*

</div>
