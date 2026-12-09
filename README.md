# Give Your Python Project Some Space

**A hands-on introduction to Python environments and dependencies**

A 90-minute online workshop by Maria Kalimeri for **PyLadies Amsterdam**, scheduled for **26 January 2027**.

_TODO (before publication) Workshop materials — draft for organizer review, December 2026._

## About the workshop

Have you ever installed a Python package, only to find that your code still cannot import it?

Your computer may have multiple Python installations or environments, and the Python running your code is not always the one where your packages are installed.

In this beginner-friendly, hands-on workshop, we will investigate how Python environments work, how to manage project dependencies, and how to diagnose common interpreter and package mismatches.

By the end, you will be able to:

- Identify which Python interpreter is running your code.
- Create an isolated virtual environment and install dependencies.
- Recreate an environment from a dependency file.
- Investigate and recover from common environment problems.
- Select the correct interpreter in VS Code and Jupyter.
- Explore how uv can simplify environment and dependency management.

The guiding questions are:

**Which Python is running my code? Where are its packages installed?**

## Before the workshop

You will need:

- Python 3.10 or newer (Python 3.12 recommended).
- Visual Studio Code with the Python and Jupyter extensions.
- An external terminal (Terminal on macOS/Linux or PowerShell on Windows).
- uv, for the final exercise.
- An internet connection to install packages.

Please follow the **[pre-workshop setup instructions](workshop/setup.md)** before attending.

You do not need to install the workshop application dependencies in advance.

## Get the workshop files

Clone the repository _TODO (before publication) placeholder link_:

```bash
git clone https://github.com/mkalimeri/python-environments-workshop.git
cd python-environments-workshop
```

Alternatively, use **Code → Download ZIP** on GitHub and extract the files.

We will use the files in the `workshop/` directory. Do not create the exercise virtual environments before the workshop.

## Workshop materials

The workshop combines short explanations, independent exercises and group checkpoints.

| Part | Materials                                                                      | What you will practice                                          |
| ---- | ------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| 1    | [Find and isolate your Python](workshop/01-venv-basics/01-find-and-isolate.md) | Identify Python, create `.venv`, install packages               |
| 2    | [Recreate and recover](workshop/01-venv-basics/02-recreate-and-recover.md)     | Record dependencies, recreate an environment, diagnose problems |
| 3    | [VS Code and Jupyter](workshop/01-venv-basics/03-vscode-and-jupyter.md)        | Select interpreters and notebook kernels                        |
| 4    | [Managing environments with uv](workshop/02-uv/README.md)                      | Synchronize, run and recreate a project environment             |

Start with the [Exercise 1 overview](workshop/01-venv-basics/README.md).

Each part contains step-by-step instructions and a **STOP HERE** checkpoint. During the workshop, wait for the instructor before proceeding to the next part.

### Presentation and solutions

_TODO (before publication) temporary, replace this with presentation without notes_

- [Workshop presentation](workshop/PyLadies_Give_Your_Python_Project_Some_Space.pptx)
- [Exercise solutions](solutions/solutions.md)

The solutions provide expected observations and explanations. Try the exercises yourself before consulting them.

## Workshop resources and feedback

The workshop materials are being prepared for review by the PyLadies Amsterdam organizers.

The exercises have been tested on macOS with Python 3.12. Windows/Linux validation and additional beginner testing are still planned.

## Credits

Workshop developed and presented by [Maria Kalimeri](https://github.com/mkalimeri), in collaboration with [PyLadies Amsterdam](https://github.com/pyladiesams).

Thank you to the PyLadies Amsterdam organizers for their guidance and support.
