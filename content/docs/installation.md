---
title: "Installation"
weight: 1
---

## Install Python

MassCube **1.2.23** supports Python **3.9–3.12**. Python 3.11 is recommended; you can start with [Python 3.11.7](https://www.python.org/downloads/release/python-3117/).

{{< callout emoji="❗" >}}
Add Python to PATH during installation: check the box ☑️ Add Python 3.X to PATH.
{{< /callout >}}

## Install _masscube_

_masscube_ is a Python package that can be installed using **pip**. Install the version covered by this documentation:

```console
python -m pip install "masscube==1.2.23"
```

To update an earlier installation to **1.2.23**, open terminal and run

```console
python -m pip install --upgrade "masscube==1.2.23"
```

To only install _masscube_ for the current user, add the `--user` flag. This is to avoid permission issues when installing packages globally (e.g. you are not an administrator).

```console
python -m pip install --user "masscube==1.2.23"
```

Dependencies will be automatically installed. Consider creating a [virtual environment](https://docs.python.org/3/library/venv.html) if you're working with Python on multiple projects.

Confirm the installed version:

```console
python -c "from importlib.metadata import version; print(version('masscube'))"
```

The output should be `1.2.23`.

{{% details title="Dependencies" closed="true"%}}

```
dependencies = [
    "numpy>=1.24,<2",
    "pandas>=2.2.1",
    "pyteomics==4.6.3",
    "scipy>=1.10.1",
    "tqdm>=4.66.1",
    "joblib>=1.3",
    "lxml>=4.9.3",
    "matplotlib>=3.8.2",
    "ms_entropy==1.3.4",
    "scikit-learn>=1.3.2",
    "statsmodels>=0.14.2",
    "umap-learn>=0.5.7",
    "IsoSpecPy>=2.2.3",
]
```

{{% /details %}}
