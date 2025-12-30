# Installing Python for Scientific Research Using Pixi

This tutorial will walk you through installing Python using Pixi, a new free **fast, modern, and reproducible** Python package management introducing a workspace-centric approach rather than focusing on environments. 

[TOC]

## 1. Why Pixi?

Pixi, https://pixi.sh/dev/, ==TODO== While `Conda` focus on managing environments, `pixi` emphasizes projects. This workspace-centric approach allows for easy sharing and collaboration, as the workspace folder contains all the necessary information to recreate the environment. This workspace-centric approach is specifically designed for developers, rather than casual Python users, i.e. people who use Python to develop tools and modules, rather than just for data analysis.

## 2. Installing Pixi

Go to the [Pixi installation page](https://pixi.sh/latest/installation/) and follow the instructions.

## 3. Setting up Pixi environments

There are two options here. You can either install Conda-style global environments or create local environments, i.e. Python workspaces, specific to a particular location and Python project. Both options have their pros and cons. For example, if you use VSCode, global environments are automatically recognised by VSCode as Python interpreters, whereas local ones are not by default (unless you work with Python files inside the project folder, see below). Local workspaces, on the other hand, allow you to...==TODO==. The good news is that global environments and workspaces can coexist. Also, both Conda and Pixi can be installed on the same computer and will coexist without any problems.

| Scenario                            | Use Global                  | Use Local                                      |
| ----------------------------------- | --------------------------- | ---------------------------------------------- |
| Reuse across multiple projects      | ✅ Ideal                     | 🚫 Not ideal                                    |
| One-off experiments or notebooks    | ✅ Convenient                | ✅ Also fine                                    |
| Research project with collaborators | 🚫 No (too machine-specific) | ✅ Best (reproducible)                          |
| Long-lived development project      | 🚫                           | ✅ So you can pin versions                      |
| Sharing environments (via Git)      | 🚫                           | ✅ Pixi uses `pixi.toml` like `environment.yml` |

### 3.1 Conda-style global environment setup

Pixi supports global installation, letting you define reusable environments and make them available system-wide across your machine. This means that VS Code can automatically detect them in a similar way to Conda environments. For this, ensure you have installed the pixi vscode extension.

> [!IMPORTANT]
> Although Pixi can install global environments, this is not its primary purpose. This means that this aspect of Pixi is more limited than Conda. In my experience, it is best to install both Conda and Pixi and use Pixi only to work with local environments or workspaces.

#### Step 1: Creating a global environment

Open Terminal and type:

```bash
# I will create and environment named main with common scientific libraries
pixi global install --environment main python numpy pandas scipy matplotlib jupyterlab
```

This command will create an environment in your `.pixi/env` folder and will update the global manifest file located in `.pixi/manifests/pixi-global.toml`. You can install as many global environments as you need.

#### Step 2: List, update, install and remove packages

```bash
# update all dependencies in a global environment
pixi global update --environment main

# update specific packages
pixi global update --environment main pandas numpy

# install a new package
pixi global install --environment main seaborn statmodels

# remove specific packages
pixi global remove --environment main scipy

# list current packages
pixi global list --environment main
```

Note that always use this structure:

```bash
pixi global <action> --environment <env_name> <package_name(s)>
```

If you need to run a Python file from command line

```bash
pixi run --environment main python myscript.py
```

### 3.2 Local Python workspace setup

**Local environments** are ideal for reproducible and version-controlled projects. For a collaborative research project or long-lived development project use local workspaces where:

- Each project has its own `pixi.toml` and `pixi.loc` to reproducible version control.
- You can run `pixi install`, and Pixi will install the exact dependencies specified.
- You can pin versions using `pixi pin` or lock the environment with `pixi lock`.

#### Step 1: Creating a Workspace

Open Terminal and navigate to the folder in which you would like to create and install a workspace. Once you are inside the folder, type:

```bash
pixi init myproject
```

This creates the basic structure of the workspace in a folder named ``myproject``.  At this point, the folder has the following structure:

```bash
myproject/
├── pixi.toml
└── .gitignore
└── .gitattributes
```

containing an environment manifest file (``pixi.toml``) that describes the environment, and two git-related files (`.gitignore`and `.gitattributes`). Ignore these file from now.

#### Step 2: Activate the workspace

In the terminal, go to the newly created folder ``cd myproject`` and write

```bash
pixi shell
```

You should see something like (the path may vary depending on your operating and file system):

```bash
(myproject) C:\Users\marco\myproject>
```

> [!TIP]
> If you want to leave the pixi shell, simply type `exit` and click Enter.

#### Step 3: Install Scientific Libraries (Python packages)

Once you are in the Pixi shell, you can install Python libraries either one by one or, more conveniently, all at once using the following method:

```bash
# install some Python libraries
pixi add python numpy scipy pandas matplotlib jupyterlab
```

Pixi will resolve dependencies automatically, create a folder named `.pixi` and install all the packages there, update the ``pixi.toml`` file describing your environment, and create a lockfile named ``pixi.lock`` that describes the exact dependencies of the environment. At this point, your Pixi workspace structure will look like:

```bash
myproject/
├── .pixi/                     # The local environment files
│   └── envs/
│       └── default/
│           └── python
├── pixi.toml                  # Your environment specification
└── pixi.lock                  # locked version info
└── .gitignore
└── .gitattributes
```

a ``pixi.lock`` lock-file , two git-related files (`.gitignore`and `.gitattributes`), and a ``.pixi`` folder that contains the Python environment.

#### Step 4: Add VS Code integration (if needed) 

If you want VS Code to remember the Pixi environment used in a given project folder, you should:

1. **Create a `.vscode/` folder inside the project directory** (if it doesn’t exist).
2. **Create or edit the file** `.vscode/settings.json`.
3. **Specify the interpreter path** adding the following lines:

```json
{
  "python.defaultInterpreterPath": ".pixi/envs/default/python"
}
```

On Windows, better use:

```json
{
  "python.defaultInterpreterPath": ".pixi\\envs\\default\\python.exe"
}
```

This tells VS Code: “*When opening a Python-related file from this folder, use this interpreter.*”  This means that VS Code will automatically activate the environment if you access the project folder from VS Code Explorer itself and run Python files or Jupyter notebooks contained in that project.  Then to start vscode from terminal when you are in a pixi workspace write ``code .`` as follows:

```bash
(myproject) C:\Users\marco\myproject>code .
```

and vscode will open in the workspace.

#### Final folder structure

Your project should now look like this:

```bash
myproject/
├── .pixi/                     # The local environment files
│   └── envs/
│       └── default/
│           └── python
├── pixi.toml                  # Your workspace specification
└── pixi.lock                  # locked version info
└── .gitignore
└── .gitattributes
└── .vscode/
    └── settings.json          # Points to local interpreter for vscode
└── # your scripts go here (python files, jupyter notebooks, etc)
```

Here’s a summary of the purpose of each file in a **Pixi workspace**:

- **`pixi.toml`**
  - Main configuration file for the Pixi workspace.
  - Defines the project’s name, dependencies, channels, and optional scripts.
  - Editable by the user—this is where you declare what your environment should look like.
- **`pixi.lock`**
  - Automatically generated lock file.
  - Pins exact package versions and their sources, ensuring reproducibility across machines.
  - Should not be edited manually, but is usually committed to version control

> [!NOTE]
>
> Whenever you update, remove or install a package, Pixi will automatically update the `pixi.toml` and `pixi.lock` files. This ensures that your workspace/environment remains consistent and reproducible at all times.

- **`.gitignore`**
  - Tells Git which files or folders to ignore when committing.
  - Typically used to exclude build artifacts, cache directories, virtual environments, or other local-only files. By default, pixi create a custom gitignore that ignores all the stuff that is located in the ``.pixi`` folder (Python and module binaries, etc.) so that you only commit what you are actually developing and the workspace specification.
- **`.gitattributes`**
  - Provides Git with extra instructions on handling specific files.
  - Common uses: enforce consistent line endings across platforms, mark binary files to avoid merge conflicts, or specify export rules.

👉 In short:

- `pixi.toml` = **what you want**
- `pixi.lock` = **what you actually get**
- `.gitignore` = **what Git should ignore**
- `.gitattributes` = **how Git should treat files**



## 4. Managing Pixi Environments

### 4.1 Listing, installing, removing and updating packages

```markdown
# list all Python packages and the versions installed in a specific environment:
pixi list (see also: pixi tree)

# install a new package in a specific environment:
pixi add <name of the package-s>

# uninstall a package
pixi remove <name of the package>

# update a specific package
pixi upgrade <name of the package>

# update all packages in the environment ensuring compatibility
pixi upgrade

TODO
```

==TODO==

### Switching from Conda/Mamba

see https://pixi.sh/dev/switching_from/conda/

| Task                        | Conda/Mamba                                        | Pixi                                                         |
| --------------------------- | -------------------------------------------------- | ------------------------------------------------------------ |
| Creating an Environment     | `conda create -n myenv -c conda-forge python=3.12` | `pixi init myenv` followed by `pixi add python=3.12`         |
| Activating an Environment   | `conda activate myenv`                             | `pixi shell` within the project directory                    |
| Deactivating an Environment | `conda deactivate`                                 | `exit` from the `pixi shell`                                 |
| Running a Task              | `conda run -n myenv python my_program.py`          | `pixi run python my_program.py` (See [run](https://pixi.sh/dev/reference/cli/pixi/run/)) |
| Installing a Package        | `conda install numpy`                              | `pixi add numpy`                                             |
| Uninstalling a Package      | `conda remove numpy`                               | `pixi remove numpy`                                          |
