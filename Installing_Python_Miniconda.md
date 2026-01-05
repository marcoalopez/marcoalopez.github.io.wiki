# Installing Python for Scientific Research Using Miniconda

This tutorial will walk you through installing Python using Miniconda, a lightweight Python installer that is free for non-commercial purposes.


## 1. Why Miniconda?

Python is widely used in scientific research. The Conda ecosystem, which includes Anaconda and Miniconda, is a package and environment manager that simplifies the installation and management of Python libraries. It ensures compatibility between packages and allows you to create isolated environments for different projects. This prevents conflicts and keeps your system clean. **Miniconda** is a minimal installer for Conda. It includes the Conda package manager and Python but leaves out the hundreds of scientific libraries that come bundled with the Anaconda distribution. This makes Miniconda more lightweight and customizable, as it forces you to install only the scientific libraries you need.

## 2. Installing Miniconda

1. Go to the [Miniconda installation page](https://www.anaconda.com/docs/getting-started/miniconda/main) (you will need to enter an email) or directly to the Miniconda repository at https://repo.anaconda.com/miniconda/
2. Download the installer for your operating system (Windows, macOS, or Linux).

### Installing on Windows

Run the downloaded `.exe` file and follow the on-screen instructions.

### Installing on Linux

If you have downloaded the `.sh` file, open a terminal window in the same directory and run the following command:

```bash
# e.g. Linux x86
bash Miniconda3-latest-Linux-x86_64.sh
```

Follow the prompts on the installer screens. Close and then re-open your terminal window to make the changes take effect.

### Installing on macOS

If you downloaded the `.pkg` file (Graphical installer only on macOS) run the file and follow the on-screen instructions.

Alternatively you can open the terminal window and run the following commands:

```bash
# for macOS Apple silicon
mkdir -p ~/miniconda3
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh -o ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh

# for macOS Intel
mkdir -p ~/miniconda3
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
```

More details on installing Miniconda here: https://www.anaconda.com/docs/getting-started/miniconda/install



## 3. Setting up a Conda environment

After installing Miniconda, open the *Anaconda Prompt*, if you are using Windows, or the terminal, if you are using macOS or Linux, and enter the command `conda activate`. You should then see something like this (the path may vary depending on your operating system's file system and your username):

```
(base) C:\Users\Marco>
```

The `(base)` prefix indicates that the base environment is active. Avoid installing scientific packages in the `base` environment at all costs. Instead, **I recommend creating a dedicated Python environment for scientific research**. I usually call this one `main` as it is the environment I use most often and to differentiate it from the other ad hoc environments I have for particular purposes. Call it whatever you like, though.

### Step 1: Update Conda

Before proceeding, update Conda using:

```
conda update conda
```

> [!TIP]
> Run this command regularly to keep Conda up to date.

### Step 2: Create a new Conda Environment

Create a new environment with the latest version of Python in the Conda repository:

```bash
conda create --name main
```

Once created, list all environments:

```bash
conda env list
```

You should see both `base` and `main` listed. The asterisk `*` indicates the currently active environment.

### Step 3: Activate the Environment

Activate the `main` environment:

```bash
conda activate main
```

The prompt will now show `(main)` instead of `(base)`.

### Step 5: Install Scientific Libraries (Python packages)

To install scientific or other Python libraries, you can either install them one by one, or more conveniently, all at once using the following method:

```bash
# in this example I install numpy, scipy, pandas, and matplotlib
conda install numpy scipy pandas matplotlib
```

Conda will resolve dependencies and install the packages.

> [!TIP]
> **Which data science dependencies do I usually install as a minimum?**
>
> - **Numpy**: This is a core package for scientific computing in Python and the standard representation for numerical data in Python. 
> - **SciPy**: Meaning Scientific Python, this library provides some fundamental algorithms for common scientific tasks such as optimization, signal processing, statistics, and more.
> - **Pandas**: This is Python's default library for manipulating tabular-like data.
> - **Matplotlib**: This is the standard data visualisation tool in Python. It allows the creation of static, animated and interactive visualisations. 
> - **Jupyter lab**: This is the web-based interactive development environment for Jupyter notebooks.
> - **openpyxl**: a Python library to read/write Excel xlsx/xlsm/xltx/xltm files.
> 
> So that by default I use: `conda install numpy scipy pandas matplotlib jupyterlab openpyxl`

## 4. Managing Conda Environments

### 4.1 Listing, installing, removing and updating packages

```bash
# list all Python packages and the versions installed in a specific environment:
conda list

# install a new package in a specific environment:
conda install <name of the package-s>

# uninstall a package
conda remove <name of the package>

# update a specific package
conda update <name of the package>

# update all packages in the environment ensuring compatibility
conda update --all

# clean all outdated packages (by default Conda does not delete
# previous versions of packages/libraries when updating).
conda clean --all
```

### 4.2 Managing environments

Conda environments let you isolate different sets of packages and Python versions. This is useful for testing, reproducibility, and avoiding conflicts. For example, you can use them to test a script on different versions of Python, or to maintain separate scientific libraries that may be compatible with different versions of Python.

```bash
# Create a new environment with the latest Python version
conda create --name myenv python

# Create an environment with a specific Python version
conda create --name myenv python=3.11

# Create an environment with specific packages
conda create --name scienv numpy scipy matplotlib jupyterlab

# List all environments
conda env list

# Remove an environment (make sure you are not in the environment you want to remove)
conda env remove --name myenv
```

> [!TIP]
> You can use `-n` instead of `--name` for brevity.

More info: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html

### 4.3 Using Packages from Other Channels

At some point, you will most likely encounter a library, whether scientific or otherwise, that is not in the default Conda repository. The two most common Python repositories are `pip`, which is the general **P**ython’s **i**nstaller **p**ackage and the `conda-forge` repository, a community-maintained collection of Conda packages. 

#### Case 1: using pip (Python’s package installer)

Let's imagine we want to install the the Python library ``pywerami``. According to the instructions on the developer's website https://github.com/ondrolexa/pywerami, this program must be installed using the pip command: ``pip install pywerami[pyqt6]``. Let's take a look at how to do this step by step: 

```bash
# Create a new environment
# According to the developer's instructions, it will
# be necessary to install the following dependencies first
# python, pyqt, numpy, matplotlib, scipy, and pip.
conda create --name pywerami python pyqt numpy matplotlib scipy pip

# activate the environment
conda activate pywerami

# Install pywerami using
pip install pywerami

# run the program
pywerami
```

> [!CAUTION]
> You should never use `pip` to install packages into the Python environments that you use for general purposes, as the parallel use of conda and pip may cause compatibility issues between different versions of the environment. **Use `pip` only in isolated environments to avoid compatibility issues**.

#### Case 2: using Conda-forge (community-maintained repository)

To install packages from the _conda-forge_ community repository, you must first activate it:

```bash
# Append conda-forge to the list of channels (recommended way)
conda config --append channels conda-forge
```

The process will then be the same as for installing a package from the official Conda repository. With the above instruction, if a library or package cannot be found in the official Conda repository, it will be searched for in the Conda-forge repository.

> [!WARNING]
> Most online tutorials will include the following line to enable the _conda-forge_ channel:
>
> ``conda config --add channels conda-forge``
>
> **I recommend not to do this**. Using `-add` gives `conda-forge` higher priority to the conda-forge channel over the default conda, which can lead to unexpected upgrades and conflicts in other environments. **Better use** ``--append``.

To check and reset channel priorities:

```bash
# Show current channels
conda config --show channels

# Describe channel priority
conda config --describe channel_priority

# Remove conda-forge if needed
conda config --remove channels conda-forge

# Re-add it safely
conda config --append channels conda-forge
```


### 4.4 Sharing and Reproducing Environments with `environment.yml`

A Conda environment can be saved and shared using an `environment.yml` file. This file lists all packages and their versions, making it easy to share it with collaborators and recreate the same environment on another machine. A YALM (.yml) file is simply a plain text file that looks like this:

![image-20221215134600921](https://github.com/marcoalopez/Python_course/blob/main/img/image-20221215134600921.png?raw=true)

#### Creating an `environment.yml` File

```bash
# Activate the environment you want to export
conda activate myenv

# Export the environment to a file
conda env export > environment.yml
```

This creates a file named `environment.yml` in your current directory.

#### Creating an Environment from a YAML File

To recreate an environment from an `environment.yml` file:

```bash
# Run this command in the directory containing the file
conda env create -f environment.yml
```

This will create a new environment with the name and packages specified in the file.

> [!TIP]
> Sharing `environment.yml` files with your code helps ensure that others can reproduce your results exactly. This is a best practice in scientific computing.



## 5. List of common Conda commands

| Task                                                       | Command                                 |
| ---------------------------------------------------------- | --------------------------------------- |
| Create a new environment                                   | `conda create -name myenv python=3.11`  |
| Activate an environment                                    | `conda activate myenv`                  |
| List all environments                                      | `conda env list`                        |
| Install packages                                           | `conda install numpy matplotlib pandas` |
| List all the packages and their versions in an environment | `conda list`                            |
| Update all the packages in the environment                 | `conda update --all`                    |
| Obtain general information about an environment            | `conda info`                            |
