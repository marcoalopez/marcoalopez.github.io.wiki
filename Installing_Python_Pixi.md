# Installing Python for Scientific Research Using Pixi

This tutorial will walk you through installing Python using Pixi (https://pixi.sh/dev/), a new free **fast, modern, and reproducible** Python package management introducing a workspace-centric approach rather than focusing on environments like Conda. 


## 1. Why Pixi?

`Conda` focuses on managing scientific-oriented Python environments. This is...==TODO==. By contrast, Pixi focuses on scientific-oriented workspaces, where the entire project, along with all its associated Python libraries and scripts, is stored in a single folder on your system. Think of it as a local development environment rather than a general one, such as Conda. This workspace-centric approach enables easy sharing and collaboration. The workspace folder contains all the information needed to recreate the environment and is specifically designed for developers — people who use Python to develop tools and modules rather than just for data analysis.

| Scenario                            | Use Global                  | Use Local                                      |
| ----------------------------------- | --------------------------- | ---------------------------------------------- |
| Reuse across multiple projects      | ✅ Ideal                     | 🚫 Not ideal                                    |
| One-off experiments or notebooks    | ✅ Convenient                | ✅ Convenient                                     |
| Research project with collaborators | 🚫 No (too machine-specific) | ✅ Best (reproducible)                          |
| Long-lived development project      | 🚫                           | ✅ So you can pin versions                      |
| Sharing environments (via Git)      | 🚫                           | ✅ Pixi uses `pixi.toml` like `environment.yml` |

## 2. Installing Pixi

Go to the [Pixi installation page](https://pixi.sh/latest/installation/) and follow the instructions.

## 3. Setting up a Pixi workspace 

> [!IMPORTANT]
> Although Pixi can install global environments in a Conda-style manner, this is not its primary purpose. This means that this aspect of Pixi is more limited than Conda. The good news is that Conda and Pixi, and thus global environments and workspaces, can coexist. In my experience, it is best to install both and use Pixi solely for working with local environments or workspaces. **This tutorial will only cover setting up local environments**.

**Local environments or workspaces** are ideal for projects that require reproducibility and version control. These workspaces offer:

- Each project has its own `pixi.toml` and `pixi.loc` files for reproducible version control.
- You can run `pixi install`, and Pixi will install the exact dependencies specified.
- You can pin versions using `pixi pin` or lock the environment with `pixi lock`.

TODO

### Step 1: Creating a Workspace

Open Terminal and navigate to the folder in which you would like to create and install a local environment. Once you are in the folder, type:

```bash
pixi init myproject
```

This creates a new folder named ``myproject`` with the basic structure of the workspace.  At this point, the folder has the following structure:

```bash
myproject/
├── pixi.toml
└── .gitignore
└── .gitattributes
```

containing an environment manifest file (``pixi.toml``) that describes the environment features, and two git-related files (`.gitignore`and `.gitattributes`). Ignore these file from now.

### Step 2: Activate the workspace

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

### Step 3: Install Scientific Libraries (Python packages)

Once you are in the Pixi shell, you can install Python libraries either one by one or, more conveniently, all at once using the following method:

```bash
# install some Python libraries
pixi add python numpy scipy pandas matplotlib jupyterlab
```

Pixi will resolve dependencies automatically, creating a folder named `.pixi` and install all the packages there. It will also update the ``pixi.toml`` file describing your current environment, and create a lockfile named ``pixi.lock`` that describes the exact dependencies of the environment. At this point, your Pixi workspace structure will look like this:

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

a ``pixi.lock`` lock-file , two git-related files (`.gitignore`and `.gitattributes`), and a ``.pixi`` folder that contains the local Python environment.

You can now start creating and running Python files and Jupyter notebooks as usual. For example, open a terminal and run the command 'jupyterlab' to start working.

### Step 4: Add VS Code integration (if needed) 

If you use Visual Studio Code (VS Code) and want it to remember the Pixi environment used in a given project folder, you should do the following::

1. **Create a `.vscode/` folder inside the project directory** (if it doesn’t exist).
2. **Create or edit the file** `.vscode/settings.json`.
3. **Specify the interpreter path** adding the following lines:

```json
{
  "python.defaultInterpreterPath": ".pixi/envs/default/python"
}
```

On Windows, it is better to use double backslashes, like this:

```json
{
  "python.defaultInterpreterPath": ".pixi\\envs\\default\\python.exe"
}
```

This tells VS Code: “*When opening a Python-related file within this folder, use this interpreter.*”  This means that VS Code will automatically activate the local environment if you access the project folder from VS Code Explorer itself and run Python files or Jupyter notebooks contained in that project.  Then to start vscode from terminal when you are in a pixi workspace write ``code .`` as follows:

```bash
(myproject) C:\Users\marco\myproject>code .
```

and vscode will open in the workspace.

### Final folder structure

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
> Whenever you update, remove or install packages, Pixi will automatically update the `pixi.toml` and `pixi.lock` files. This ensures that your workspace remains consistent and reproducible at all times.

- **`.gitignore`**
  - Tells Git which files or folders to ignore when doing version control (committing).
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

```bash
# list all Python packages and the versions installed in a specific environment:
pixi list # try also: pixi tree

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

## 5. Switching from Conda

see https://pixi.sh/dev/switching_from/conda/

| Task                        | Conda/Mamba                                        | Pixi                                                         |
| --------------------------- | -------------------------------------------------- | ------------------------------------------------------------ |
| Creating an Environment     | `conda create -n myenv -c conda-forge python=3.12` | `pixi init myenv` followed by `pixi add python=3.12`         |
| Activating an Environment   | `conda activate myenv`                             | `pixi shell` within the project directory                    |
| Deactivating an Environment | `conda deactivate`                                 | `exit` from the `pixi shell`                                 |
| Running a Task              | `conda run -n myenv python my_program.py`          | `pixi run python my_program.py` (See [run](https://pixi.sh/dev/reference/cli/pixi/run/)) |
| Installing a Package        | `conda install numpy`                              | `pixi add numpy`                                             |
| Uninstalling a Package      | `conda remove numpy`                               | `pixi remove numpy`                                          |
