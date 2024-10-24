As a language invented in 1980s, Python has a relatively immature tooling ecosystem, even when compared to younger siblings like Javascript or Rust. A lot of this is warranted, as Python was not taken seriously as a language until recently, thanks to the growing popularity of data science and machine learning. As more and more complex projects are built with Python, some of the more glaring weaknesses of the tooling ecosystem begin to surface, motivating recent inventions such as the pyproject.toml metadata. This article attempts to provide an overview on the historical development of the Python build system and introduce important entities in the Python package distribution system. 

## Animals in the build system zoo

### Virtual Environment

A virtual environment is an isolated package namespace created with `venv` or `virtualenv`. 

#### pipx

[Pipx](https://pipx.pypa.io/stable/) is a python mirror of JS `npx` or Ubuntu `apt`. It allows users to download a Python package - usually a Python CLI tool - and use the CLI tool inside the system shell. It ensures isolation between installed packages by creating a virtual environment for each of them. For instance, suppose you want to install two packages, package A which requires numpy version 2.0 and package B which requires numpy version <=1.5. Installing with pip is a no-no because of clashing numpy versions. Pipx solves this problem by creating separate virtual environments for packages A and B, each with the respective numpy version. 

### Build metadata 

Build metadata contains project metadata that gets populated to PyPi. The official [specification](https://packaging.python.org/en/latest/specifications/core-metadata/) is listed under [PyPa](https://peps.python.org/pep-0609/), with the most recent comprehensive PEP being [PEP 566](https://peps.python.org/pep-0566/). The metadata is traditionally declared inside the `setup.py` or `setup.cfg` file. The current official guideline is to use `pyproject.toml` to store package metadata (See [PEP 621](https://peps.python.org/pep-0621/)). The official [setuptool](https://setuptools.pypa.io/en/latest/userguide/quickstart.html#basic-use) documentation provides a great example on the parallel between declaring metadata in `pyproject.toml`, `setup.cfg` and `setup.py`. 

When packaged up, the metadata is stored under `METADATA` in a wheel distribution (usually found under `<package-name>.dist-info`).

#### Case Study: package metadata for `msgspec` and `pystac-generator`

For instance, the following is the PyPi metadata for the package [msgspec](https://github.com/jcrist/msgspec)

<img width="266" alt="image" src="https://github.com/user-attachments/assets/4bb1fa83-645c-4514-bc4e-589989e84573">

Note how the project metadata is specified in the [setup.py](https://github.com/jcrist/msgspec/blob/main/setup.py) file in msgspec.

Now contrast this with the metadata of `pystac-generator`

<img width="229" alt="image" src="https://github.com/user-attachments/assets/37f12a56-2ebe-4f81-8d9f-038c8905abeb">

And see how the fields are populated using [pyproject.toml](https://github.com/aus-plant-phenomics-network/stac-generator/blob/hoang/stac-generator-point/pyproject.toml) (the fields under `[project]` table). 

### Build distribution 

Build backends produce an artifact (a file or compressed directory) that can be uploaded to PyPi which can then be downloaded and unpacked with `pip install`. There are two types of build distributions that can be uploaded to PyPi

- Source distribution ([sdist](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#source-distributions)) - is the "pre-compiled" version of the python package. A source distribution of a package contains all information required for building the package, but an installation step - i.e. via `setup.py` or `setup.cfg` needs to be called prior to the package being usable.
- Wheel distribution ([wheel](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#wheels)) - is the "compiled" version of the python package, which is ready to be used once downloaded. 

Compile here has the literal sense of running a compilation step. This is common for packages that make use of a compiled 3rd party language like C or Rust. PyPa makes a distinction between pure Python Wheels, when the packaged project is written entirely in Python, and Platform Wheels, which are platform specific due to compiled extensions. 

When distributing to PyPi, a project developer can upload the sdist or wheel (or both) version(s) of the package. When installing a package from PyPi, a wheel distribution will be downloaded instead of an sdist distribution if both are available. 

#### Case-Study: Wheel distributions for a python project that contains C code 

In this section, we are going to examine [msgspec](https://github.com/jcrist/msgspec), in which the core library is written in C (or rather Cython) in [this](https://github.com/jcrist/msgspec/blob/main/msgspec/_core.c) file. Let's first have a look at what is there at the official PyPi [repository](https://pypi.org/project/msgspec/0.6.0/#files). 

<img width="433" alt="image" src="https://github.com/user-attachments/assets/b31dd78c-706d-40b5-bc27-65d19f9f49fd">

The package provides both an sdist in the form of a `.tar.gz` file, and multiple platform `wheel` files for different operating system and Python versions. Let's try to install the package with pip. The command I use is `pip install msgspec -vvv > log.txt` which writes the loggin step to a log file. Pip first browses through the list of wheels and find the version that is compatible with the current platform in use. In my cases, I use python version 3.11 and and Ubuntu so it selects `msgspec-0.18.6-cp311-cp311-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` wheel, uncompresses the wheel and puts the uncompressed files in my `lib/site-packages/msgspec` folder, which completes the installation. The installed files contain a `.so` file which is the compiled version of the C source code. 

In contrast, let's have a look at `pystac-generator`, a pure Python repository. The wheel distribution is much simpler with just a single `anywhere` file. This is due to the pure python nature of the package. 

<img width="326" alt="image" src="https://github.com/user-attachments/assets/28923c0c-dc59-4aa6-a7bf-226ceda6a3c2">

## Build backend 

Build backend is a program that takes a source tree (a source code repository) and generates a build distribution. All build backends use the same interface specified in [PEP 517](https://peps.python.org/pep-0517/).

Popular build backends include `disutils` (deprecated in favor of `setuptools`), `setuptools` and `hatch`.

In the `pyproject.toml` file, the build backend metadata is specified under the `[build-sytem]` table with the key `build-backend`. See [specification](https://peps.python.org/pep-0517/#source-trees). If a `pyproject.toml` file is not provided, the build backend is obtained by invoking `setup.py` (See issues surrounding setup.py).


## Build frontend 

Is a user interface (a CLI) for the build backend. i.e it accepts build parameters from the users and delegate the actual build process to the backend. It may also fulfill the task of a build frontend integration tool, which creates a build environment for the build backend and downloads the required dependencies distributions. Popular build frontends include `pip` and `build`. 

## Twine

[Twine](https://twine.readthedocs.io/en/latest/) does not fit into the frontend-backend framework specified under PEP 517. However, it is currently the tool for interacting with the repository API (specified under [PEP 503](https://peps.python.org/pep-0503/)). It also provides cryptographic services for signing published packages for verification. 

Once a build distribution has been generated for a package, the artifact can be uploaded to PyPi or any [PEP 376](https://peps.python.org/pep-0376/) compatible distribution repository using Twine. In the simplest sense, twine is a package that sends an HTTP request to the PyPi server with your authentication information and the distribution data as the body. 

# Python packaging and development workflow 

The following diagram describes the general publication workflow and the relevance of each element in the build ecosystem. 

![PythonPublishingWorkflow](https://github.com/user-attachments/assets/ffe55c55-e801-4e29-884a-19d19b09f5dd)

# Motivations for the `pyproject.toml`

## Issues with `setup.py`

`setup.py` has been the defacto tool for publishing python packages, used by `distutils` and `setuptools`. However, the biggest issue with `setup.py` has been the lack of transparency regarding package metadata: you cannot know in advance the required dependencies and other project metadata unless the file is actually run. The motivation is beautifully describe in [PEP 518](https://peps.python.org/pep-0518/#rationale). As a result of this lack of transparency, `setuptools` is required for previous versions of `pip`, as previously, `pip` has no way of resolving dependencies unless `setup()` is called on `setup.py`. 

The use of `setup.py` also violates the DRY principle. Users will have to list the project dependencies in two places - the `requirements.txt` file and inside `setup.py`. See this historical Stackoverflow [post](https://stackoverflow.com/questions/14399534/reference-requirements-txt-for-the-install-requires-kwarg-in-setuptools-setup-py). At the time, this is accepted as a solution for the reason no other than it is what it is. 

So `pyproject.toml` is a natural evolution, as developers can now provide a static declaration of all metadata in one place. In the simplest case, it is the combination of `requirements.txt` and `setup.py`. The transition from `setup.py` to `pyproject.toml` means that installer now can parse the requirements and other metadata statically without having to run `setup.py`. As the result, `setuptools` is no longer a requirement of pip in [py3.12](https://docs.python.org/3/whatsnew/3.12.html#ensurepip)

## Issues with `requirements.txt`

Using `requirements.txt` in combination with `setup.py` violates the DRY principle as describe previously. Aside from dependency version requirements, there is no standard for naming and structuring requirement files. For example, test dependencies can be named `requirements.test.txt` or `test-requirements.txt`; the file could be store in the root of the source tree or inside any folder. The limitation of `requirement.txt` is described in [PEP 735](https://peps.python.org/pep-0735/#limitations-of-requirements-txt-files). 

## Why not `setup.cfg` 

[PEP 518](https://peps.python.org/pep-0518/#other-file-formats) specifies the use of `.toml` as the file format. The committee chooses toml over json, yaml, and cfg for its cognitive simplicity, being both human-readable and machine-readble, conciseness, having a clear specification, and being used successfully in the Rust community. 

# PDM 

Tools like `pdm` and `poetry` fit into the build ecosystem by being a one-stop-shop for all steps in the distribution process. They provide features for environment creation and selection, managing dependencies with `pyproject.toml`, and building and deploying distribution to PyPi. This makes it attractive to new users, as package developer now only need to know either `pdm` or `poetry` instead of the whole ecosystem. 

## Why PDM instead of pyenv, venv with `requirements.txt`

Aside from the issues mentioned in [Issues with requirements.txt](#Issues with `requirements.txt`), PDM serves as a fullstack tool in the whole distribution process, whereas using of venv with requirements.txt only takes care of the development process and not deployment/publication. 

## Why PDM over Poetry 

One simple reason : conformant. PDM conforms to PEP standards where Poetry may not. In a sense, Poetry suffers from its own success, being the older package manager. The PEP standards were made following the success of Poetry, but do not follow exactly the way Poetry work. In turn, this makes it difficult for Poetry to be conformant without alienating their entire user base, who may not be up-to-date with all the PEP standards. 
