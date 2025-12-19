# Contributing to Data Science Assessment Prep

First off, thank you for considering contributing to this project! 🎉

This resource exists because of people like you who want to help others succeed in their data science interviews.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Style Guidelines](#style-guidelines)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)

---

## Code of Conduct

This project and everyone participating in it is governed by our commitment to providing a welcoming and inclusive environment. By participating, you are expected to:

- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what is best for the community
- Show empathy towards other community members

---

## How Can I Contribute?

### 🐛 Reporting Bugs

Found an error in a formula, code, or explanation? Please help us fix it!

1. **Check existing issues** to avoid duplicates
2. **Open a new issue** with:
   - Clear title describing the bug
   - Location (notebook name, cell number)
   - Expected vs actual behavior
   - Screenshots if applicable

### 💡 Suggesting Enhancements

Have an idea to improve the content?

1. **Open an issue** with the tag `enhancement`
2. Describe:
   - What you'd like to add/change
   - Why it would be helpful
   - Any examples or references

### 📝 Adding Content

Want to add practice problems or improve explanations?

#### Practice Problems
- Should be realistic to actual assessment questions
- Include clear problem statement
- Provide step-by-step solution
- Add difficulty level (Easy/Medium/Hard)

#### Explanations
- Use clear, simple language
- Include visual aids when helpful
- Add "Pro Tips" for common pitfalls
- Reference authoritative sources

### 🌐 Translations

Want to translate the content to another language?

1. Create a new folder: `notebooks/[language-code]/`
2. Translate all notebooks maintaining the same structure
3. Update README with language badge

---

## Style Guidelines

### Jupyter Notebooks

```python
# ✅ Good: Clear, well-commented code
def calculate_precision(tp, fp):
    """
    Calculate precision from confusion matrix values.
    
    Args:
        tp: True positives
        fp: False positives
    
    Returns:
        Precision score (float)
    """
    return tp / (tp + fp) if (tp + fp) > 0 else 0

# ❌ Bad: No comments, unclear variable names
def calc(a, b):
    return a / (a + b)
```

### Markdown Cells

- Use headers hierarchically (# → ## → ###)
- Include a table of contents for long notebooks
- Use tables for comparing options
- Add emojis sparingly for visual appeal
- Use code blocks with syntax highlighting

### Formulas

- Use LaTeX for mathematical formulas
- Explain each variable
- Show step-by-step derivations

```markdown
$$P(A|B) = \frac{P(B|A) \times P(A)}{P(B)}$$

Where:
- $P(A|B)$ = Posterior probability
- $P(B|A)$ = Likelihood
- $P(A)$ = Prior probability
- $P(B)$ = Evidence
```

---

## Commit Messages

Use clear, descriptive commit messages:

```
# Format
<type>(<scope>): <description>

# Types
feat:     New feature or content
fix:      Bug fix or correction
docs:     Documentation only
style:    Formatting, no code change
refactor: Code restructuring
test:     Adding tests
chore:    Maintenance tasks

# Examples
feat(stats): add binomial distribution section
fix(ml): correct F1 score formula
docs(readme): update installation instructions
```

---

## Pull Request Process

### Before Submitting

1. **Test your changes**
   - Run all notebook cells
   - Verify formulas and calculations
   - Check for typos

2. **Update documentation**
   - Add to table of contents if needed
   - Update README if adding new features

3. **Follow style guidelines**
   - Consistent formatting
   - Clear explanations
   - Proper code comments

### Submitting

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Commit with clear messages**
5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Open a Pull Request**
   - Use a clear title
   - Describe your changes
   - Reference any related issues
   - Add screenshots if visual changes

### Review Process

1. Maintainers will review your PR
2. Address any requested changes
3. Once approved, your PR will be merged

---

## 🏆 Recognition

Contributors will be:
- Listed in the README acknowledgments
- Credited in release notes
- Part of making data science more accessible!

---

## Questions?

Feel free to open an issue with the `question` tag or reach out to the maintainers.

**Thank you for contributing!** 🙏
