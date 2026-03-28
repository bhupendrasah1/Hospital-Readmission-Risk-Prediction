# Contributing to Hospital Readmission Risk Prediction

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to our project.

## Code of Conduct

- Be respectful and inclusive
- Focus on collaborative problem-solving
- Welcome diverse perspectives and experiences

## How to Contribute

### Reporting Bugs

Found a bug? Please report it using GitHub Issues with:

1. **Clear title** describing the bug
2. **Detailed description** of the issue
3. **Steps to reproduce** the problem
4. **Expected vs actual behavior**
5. **Environment info** (OS, Python version, etc.)

**Example:**
```
Title: Data cleaning fails with missing email column

Description:
When running main.py, the pipeline crashes during data cleaning phase...

Steps to Reproduce:
1. Run python main.py
2. Pipeline reaches Phase 2: Data Cleaning
3. Error occurs

Error Message:
KeyError: 'email_column'

Environment:
- OS: Windows 10
- Python 3.9.5
- pandas 1.3.0
```

### Suggesting Enhancements

Have an idea? Submit a feature request with:

1. **Clear title** for the feature
2. **Detailed description** of the enhancement
3. **Why this feature** would be useful
4. **Possible implementation** approach (optional)

**Example:**
```
Title: Add cross-validation to model training

Description:
Currently using a single train/test split. Cross-validation would provide
more reliable model evaluation...

Benefits:
- Better model performance estimation
- Reduced variance in results
- Industry best practice

Possible Implementation:
Use sklearn's cross_val_score() function
```

### Code Contributions

#### Prerequisites
- Fork the repository
- Clone your fork: `git clone https://github.com/YOUR_USERNAME/repo.git`
- Create a feature branch: `git checkout -b feature/amazing-feature`
- Set up development environment (see SETUP.md)

#### Development Workflow

1. **Update Your Fork**
   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. **Make Changes**
   - Follow PEP 8 style guide
   - Write clear, documented code
   - Add type hints where possible

   **Example:**
   ```python
   def load_data(filepath: str) -> pd.DataFrame:
       """
       Load patient data from CSV file.
       
       Args:
           filepath: Path to CSV file
           
       Returns:
           DataFrame with patient data
           
       Raises:
           FileNotFoundError: If file doesn't exist
       """
       if not os.path.exists(filepath):
           raise FileNotFoundError(f"File not found: {filepath}")
       
       return pd.read_csv(filepath)
   ```

3. **Test Your Changes**
   ```bash
   python main.py
   python src/predict.py
   python -m pytest tests/  # if tests exist
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "Clear, descriptive commit message"
   ```
   
   Commit message format:
   - Use imperative mood ("Add feature" not "Added feature")
   - First line: brief summary (50 chars max)
   - Blank line
   - Detailed explanation (if needed)

   **Example:**
   ```
   Add cross-validation to model training

   - Replace train/test split with 5-fold cross-validation
   - Update evaluation metrics reporting
   - Add cross-validation results to final report
   - Improves model reliability by 15%
   ```

5. **Push to Your Fork**
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Create Pull Request**
   - Push to your fork on GitHub
   - Click "New Pull Request"
   - Provide clear title and description
   - Reference any related issues (#123)

#### Pull Request Checklist

- [ ] Code follows PEP 8 style guide
- [ ] Comments and docstrings added
- [ ] No unused imports or variables
- [ ] Changes tested locally
- [ ] No breaking changes (or documented)
- [ ] PR title and description are clear
- [ ] Related issues are referenced

### Code Style Guide

#### Python Style (PEP 8)

```python
# Good variable names
patient_readmission_rate = 0.25
model_accuracy_score = 0.89

# Bad variable names
prr = 0.25
mas = 0.89

# Function documentation
def encode_categorical_variables(df: pd.DataFrame) -> pd.DataFrame:
    """
    Encode categorical variables to numerical values.
    
    Args:
        df: Input DataFrame with categorical columns
        
    Returns:
        DataFrame with encoded categorical variables
    """
    pass

# Use meaningful comments
# Calculate average time in hospital by readmission status
avg_time = df.groupby('readmitted')['time_in_hospital'].mean()
```

#### Import Organization

```python
# Standard library imports
import os
import logging

# Third-party imports
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split

# Local imports
from src.ingestion import load_data
from src.cleaning import clean_data
```

### Documentation Contributions

Found a typo or unclear documentation?

1. Fork and clone the repository
2. Edit the documentation file
3. Commit with clear message: `Fix typo in README.md`
4. Create pull request

## Project Structure

```
src/
├── ingestion.py     # Data loading
├── cleaning.py      # Data preprocessing
├── analysis.py      # Statistical analysis
├── visualization.py # Plotting and dashboards
├── model.py         # ML model training
├── predict.py       # Predictions
└── report.py        # Report generation

tests/               # Unit tests (future)
data/                # Data files
docs/                # Documentation (future)
```

## Testing (Future)

When tests are implemented, run:

```bash
# Run all tests
python -m pytest

# Run specific test file
python -m pytest tests/test_cleaning.py

# Run with coverage
pip install pytest-cov
pytest --cov=src tests/
```

## Performance Considerations

When contributing code:

- Avoid unnecessary loops (use vectorized operations)
- Cache results for expensive computations
- Use generators for large datasets
- Profile code before optimizing

**Example:**
```python
# Bad - loops through entire DataFrame
for idx, row in df.iterrows():
    total += row['value']

# Good - vectorized operation
total = df['value'].sum()
```

## Version Control

### Branch Naming

- Feature: `feature/descriptive-name`
- Bug fix: `bugfix/issue-description`
- Documentation: `docs/topic`
- Refactoring: `refactor/area-name`

**Example:**
- `feature/add-cross-validation`
- `bugfix/data-cleaning-crash`
- `docs/update-setup-guide`

### Commit Messages

Follow conventional commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`

**Example:**
```
feat(model): add cross-validation for model evaluation

Implement 5-fold cross-validation to provide more reliable
model performance estimates.

Closes #42
```

## Questions?

- Check existing documentation (README.md, SETUP.md)
- Review existing issues and PRs
- Ask on GitHub Discussions
- Open a new issue with `question` label

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Project README
- Release notes

Thank you for contributing! 🎉

---

**Happy Contributing!**

Last Updated: March 2026
