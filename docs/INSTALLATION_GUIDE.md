# 🛠️ Installation Guide

Complete setup instructions for running the Data Science Assessment Prep notebooks.

## Quick Comparison

| Option | Disk Space | Best For | Includes |
|--------|-----------|----------|----------|
| **Miniconda** ⭐ | ~400 MB | Most users, flexibility | Conda + Python only |
| **Anaconda** | ~4.5 GB | Data science, beginners | 250+ packages pre-installed |
| **VS Code + Jupyter** | ~500 MB | Developers, coding | Editor + Jupyter extension |
| **pip install** | ~200 MB | Minimal, advanced users | Just Jupyter |
| **Google Colab** | 0 MB | No installation needed | Cloud-based |

**Recommendation:** **Miniconda** - Best balance of size, speed, and flexibility.

---

## Option 1: Miniconda (RECOMMENDED) ⭐

### Why Miniconda?
- ✅ Lightweight (~400 MB vs 4.5 GB for Anaconda)
- ✅ Fast installation
- ✅ Install only what you need
- ✅ Same conda package manager as Anaconda
- ✅ Easy environment management

### Installation Steps

#### Linux / macOS

```bash
# 1. Download Miniconda installer
cd ~/Downloads

# Linux:
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# macOS:
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh

# 2. Run installer
bash Miniconda3-latest-*.sh

# During installation:
# - Press ENTER to read license, then type 'yes'
# - Accept default location (~miniconda3) or customize
# - Type 'yes' to initialize conda

# 3. Restart terminal or run:
source ~/.bashrc  # Linux
source ~/.zshrc   # macOS

# 4. Verify installation
conda --version
```

#### Windows

1. Download: https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe
2. Run the installer
3. Check "Add to PATH" (optional but convenient)
4. Open Anaconda Prompt

### Setup Environment

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/data-science-assessment-prep.git
cd data-science-assessment-prep

# Create environment from file
conda env create -f environment.yml

# Activate environment
conda activate ds-prep

# Launch Jupyter
jupyter lab
```

### Daily Usage

```bash
# Activate environment
conda activate ds-prep

# Navigate to repository
cd data-science-assessment-prep

# Launch JupyterLab (modern) or Notebook (classic)
jupyter lab          # Modern interface (recommended)
jupyter notebook     # Classic interface

# Deactivate when done
conda deactivate
```

---

## Option 2: Anaconda (Full Distribution)

### Why Anaconda?
- ✅ Everything pre-installed (250+ packages)
- ✅ No need to install individual packages
- ✅ Anaconda Navigator GUI
- ❌ Large download (700 MB installer, 4.5 GB installed)
- ❌ Many packages you may never use

### Installation

1. Download from: https://www.anaconda.com/download
2. Run installer
3. Launch Jupyter from Anaconda Navigator or terminal

---

## Option 3: VS Code + Jupyter Extension

### Why VS Code?
- ✅ Great for coding + notebooks in one place
- ✅ Git integration
- ✅ IntelliSense autocompletion
- ✅ Variable explorer

### Installation

1. Install VS Code: https://code.visualstudio.com/
2. Install Python extension (Microsoft)
3. Install Jupyter extension (Microsoft)
4. Open any `.ipynb` file

---

## Option 4: pip Only (Minimal)

```bash
# Create virtual environment
python -m venv ds-prep-env
source ds-prep-env/bin/activate  # Linux/macOS
ds-prep-env\Scripts\activate     # Windows

# Install packages
pip install -r requirements.txt

# Launch
jupyter lab
```

---

## Option 5: Google Colab (No Installation)

The easiest option - just click the Colab badges in the README!

1. Click "Open in Colab" button for any notebook
2. Sign in with Google account
3. Run cells directly in browser

**Note:** Changes won't be saved unless you copy to your Drive.

---

## 🚀 Quick Start After Installation

```bash
# 1. Activate environment
conda activate ds-prep

# 2. Navigate to repository
cd data-science-assessment-prep

# 3. Launch JupyterLab
jupyter lab

# Browser opens automatically at http://localhost:8888
```

---

## 🔧 Useful Commands

### Conda Commands

```bash
# Environment management
conda create -n myenv python=3.11    # Create new environment
conda activate myenv                  # Activate
conda deactivate                      # Deactivate
conda env list                        # List all environments
conda env remove -n myenv            # Delete environment

# Package management
conda install package_name            # Install package
conda list                            # List installed packages
conda update --all                    # Update all packages

# Export/Import
conda env export > environment.yml    # Export environment
conda env create -f environment.yml   # Create from file
```

### JupyterLab Shortcuts

| Shortcut | Action |
|----------|--------|
| `Shift + Enter` | Run cell, move to next |
| `Ctrl + Enter` | Run cell, stay in place |
| `Alt + Enter` | Run cell, insert below |
| `A` | Insert cell above (command mode) |
| `B` | Insert cell below (command mode) |
| `DD` | Delete cell (command mode) |
| `M` | Change to Markdown |
| `Y` | Change to Code |
| `Esc` | Enter command mode |
| `Enter` | Enter edit mode |
| `Ctrl + S` | Save notebook |

---

## ❓ Troubleshooting

### "conda: command not found"
```bash
source ~/.bashrc  # or restart terminal
```

### "jupyter: command not found"
```bash
conda activate ds-prep  # Make sure environment is activated
```

### Port already in use
```bash
jupyter lab --port=8889
```

### Kernel not showing
```bash
conda activate ds-prep
python -m ipykernel install --user --name=ds-prep --display-name="DS Prep"
```

### Package import errors
```bash
conda activate ds-prep
pip install -r requirements.txt  # Reinstall dependencies
```

### Notebook won't open
```bash
# Try classic notebook instead
jupyter notebook
```

---

## 📁 Recommended Folder Structure

```
~/learning/
└── data-science-assessment-prep/
    ├── notebooks/           # Study notebooks
    ├── docs/               # Documentation
    ├── my-notes/           # Your personal notes
    └── practice/           # Extra practice problems
```

---

**Happy studying! 🎯**
