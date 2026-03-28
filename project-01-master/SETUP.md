# Setup Guide

Quick setup instructions for the Hospital Patient Readmission Risk Prediction Pipeline.

## Quick Start (5 minutes)

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/hospital-readmission-prediction.git
cd hospital-readmission-prediction/project-01-master
```

### Step 2: Create Virtual Environment
```bash
python -m venv venv
```

### Step 3: Activate Virtual Environment

**Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 5: Run the Pipeline
```bash
python main.py
```

---

## Detailed Setup Instructions

### Prerequisites
- Python 3.7+ installed
- pip (comes with Python)
- About 500MB disk space for dependencies

### Verify Python Installation
```bash
python --version
pip --version
```

### Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/hospital-readmission-prediction.git
cd hospital-readmission-prediction/project-01-master
```

#### 2. Create Virtual Environment (Recommended)
Creating a virtual environment isolates project dependencies:

```bash
python -m venv venv
```

This creates a `venv/` folder with a Python installation.

#### 3. Activate Virtual Environment

**For Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

If you get an execution policy error, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**For Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**For macOS/Linux:**
```bash
source venv/bin/activate
```

You should see `(venv)` prefix in your terminal when activated.

#### 4. Upgrade pip
```bash
pip install --upgrade pip
```

#### 5. Install Project Dependencies
```bash
pip install -r requirements.txt
```

This installs all required packages listed in `requirements.txt`.

#### 6. Verify Installation
```bash
pip list
```

You should see packages like pandas, numpy, scikit-learn, etc.

---

## Running the Project

### Full Pipeline Execution
```bash
python main.py
```

**Output:**
- `logs/pipeline.log` - Detailed execution logs
- `data/processed/cleaned_data.csv` - Cleaned dataset
- `data/processed/summary_statistics.csv` - Statistical summary
- `reports/dashboard.html` - Interactive dashboard
- `hospital_readmission_model.pkl` - Trained model

### Expected Execution Time
Approximately 2-5 minutes depending on dataset size and system performance.

### Generate Sample Data
```bash
python data_generation.py
```

---

## Troubleshooting

### Issue: "Python not found"
**Solution:** 
- Install Python from [python.org](https://www.python.org)
- Add Python to PATH during installation

### Issue: "pip command not found"
**Solution:**
```bash
python -m pip install --upgrade pip
```

### Issue: "No module named pandas"
**Solution:** Reinstall dependencies
```bash
pip install --upgrade -r requirements.txt
```

### Issue: Activation script not found
**Solution:** Ensure you're in the project root directory
```bash
cd path/to/hospital-readmission-prediction/project-01-master
```

### Issue: Permission denied (Linux/Mac)
**Solution:**
```bash
chmod +x venv/bin/activate
source venv/bin/activate
```

---

## Deactivating Virtual Environment

When finished, deactivate the virtual environment:

```bash
deactivate
```

---

## Project Structure After Setup

```
project-01-master/
├── venv/                    # Virtual environment (created)
├── data/
│   ├── raw/                 # Input data
│   └── processed/           # Output data
├── src/                     # Source modules
├── logs/                    # Log files
├── reports/                 # Generated reports
├── main.py                  # Main script
├── requirements.txt         # Dependencies
├── README.md               # Project documentation
└── SETUP.md                # This file
```

---

## Next Steps

1. ✅ Complete setup following this guide
2. 📊 Run `python main.py` to execute the pipeline
3. 📈 Check `reports/` folder for generated reports
4. 📝 Review `logs/pipeline.log` for execution details
5. 🤖 Explore the model predictions in `src/predict.py`

---

## Additional Resources

- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [pandas Documentation](https://pandas.pydata.org/)
- [scikit-learn Documentation](https://scikit-learn.org/)
- [Jupyter Notebooks Setup](https://jupyter.org/install)

---

**Need Help?** Open an issue on GitHub or check the main README.md file.
