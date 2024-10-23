As a language invented in 1980s, Python has a relatively immature tooling ecosystem, even when compared to younger siblings like Javascript or Rust. A lot of this is warranted, as Python was not taken seriously as a language until recently, thanks to the growing popularity of data science and machine learning. As more and more complex projects are built with Python, some of the more glaring weaknesses of the tooling ecosystem begin to surface, motivating recent inventions such as the pyproject.toml metadata. This article attempts to provide an overview on the historical development of the Python build system and introduce important entities in the Python package distribution system. 

## Build terminology 

## Virtual Environment

A virtual environment is an isolated package namespace created with `venv` or `virtualenv`. 

### pipx

Pipx is a python mirror of JS `npx` or Ubuntu `apt`. It allows users to download a Python package - usually a Python CLI tool - and use the CLI tool inside the system shell. It ensures isolation between installed packages by creating a virtual environment for each of them. For instance, suppose you want to install two packages, package A which requires numpy version 2.0 and package B which requires numpy version <=1.5. Installing with pip is a no-no because of clashing numpy versions. Pipx solves this problem by creating separate virtual environments for packages A and B, each with the respective numpy version. 

### Build distribution 

Build backends produce an artifact (a file or compressed directory) that can be uploaded to PyPi which can then be downloaded and unpacked with `pip install`. There are two types of build distributions that can be uploaded to PyPi

- Source distribution ([sdist](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#source-distributions)) - is the "pre-compiled" version of the python package. A source distribution of a package contains all information required for building the package, but an installation step - i.e. via `setup.py` or `setup.cfg` needs to be called prior to the package being usable.
- Wheel distribution ([wheel](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#wheels)) - is the "compiled" version of the python package, which is ready to be used once downloaded. 

Compile here has the literal sense of running a compilation step. This is common for packages that make use of a compiled 3rd party language like C or Rust. PyPa makes a distinction between pure Python Wheels, when the packaged project is written entirely in Python, and Platform Wheels, which are platform specific due to compiled extensions. 

When distributing to PyPi, a project developer can upload the sdist or wheel (or both) version(s) of the package. When installing a package from PyPi, a wheel distribution will be downloaded instead of an sdist distribution if both are available. 

### Case-Study: Wheel distributions for a python project that contains C code 

In this section, we are going to examine [msgspec](https://github.com/jcrist/msgspec), in which the core library is written in C (or rather Cython) in [this](https://github.com/jcrist/msgspec/blob/main/msgspec/_core.c) file. Let's first have a look at what is there at the official PyPi [repository](https://pypi.org/project/msgspec/0.6.0/#files). 

<img width="433" alt="image" src="https://github.com/user-attachments/assets/b31dd78c-706d-40b5-bc27-65d19f9f49fd">

The package provides both an sdist in the form of a `.tar.gz` file, and multiple platform `wheel` files for different operating system and Python versions. Let's try to install the package with pip. The command I use is `pip install msgspec -vvv > log.txt` which writes the loggin step to a log file. Pip first browses through the list of wheels and find the version that is compatible with the current platform in use. In my cases, I use python version 3.11 and and Ubuntu so it selects `msgspec-0.18.6-cp311-cp311-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` wheel, uncompresses the wheel and puts the uncompressed files in my `lib/site-packages/msgspec` folder, which completes the installation. The installed files contain a `.so` file which is the compiled version of the C source code. 

In contrast, let's have a look at `pystac-generator`, a pure Python repository. The wheel distribution is much simpler with just a single `anywhere` file. This is due to the pure python nature of the package. 

<img width="326" alt="image" src="https://github.com/user-attachments/assets/28923c0c-dc59-4aa6-a7bf-226ceda6a3c2">

## Build backend 

Build backend is a program that takes a source tree (a source code repository) and generates a build distribution. All build backends use the same interface specified in [PEP 517](https://peps.python.org/pep-0517/).

Popular build backends include `disutils` (deprecated in favor of `setuptools`), `setuptools` and `hatch`.

In the `pyproject.toml` file, the build backend metadata is specified under the `[build-sytem]` table with the key `build-backend`. See [specification](https://peps.python.org/pep-0517/#source-trees). If a `pyproject.toml` file is not provided, the build backend information is specified in the `setup.py` or `setup.cfg` file. See [specification]( 

## Build frontend 

Is a user interface (a CLI) for the build backend. i.e. the build distribution task is delegated to the build backend. Popular build frontends include `pip` and `build`. 

## Upload to PyPi or a [PEP 376](https://peps.python.org/pep-0376/) compatible distribution repository

Once a build distribution has been generated for a package, the artifact can be uploaded to PyPi. The tool to use for this task is [twine](https://twine.readthedocs.io/en/latest/). In the simplest sense, twine is a package that sends an HTTP request to the PyPi server with your authentication information and the distribution data as the body. 



