## Specifying project metadata 

The following command creates a `pyproject.toml` file if it does not exist, and add very basic project metadata including package name, description, author and so on to the `pyproject.toml` file. AFAIK, if you want to add more project [information](https://packaging.python.org/en/latest/specifications/core-metadata/), you must write them inside the `pyproject.toml` file yourself.

```bash
pdm init 
```

## Working with virtual environment 

### Selecting python version 

PDM provides a python version selection and download similar to `pyenv`. To download a Python distribution, you can use 

```bash
pdm python install <python-distribution>
```

To list the currently installed Python distributions: 

```bash
pdm python list 
```

To remove an installed Python distribution: 

```bash
pdm python remove <python-distribution>
```

If the `pyproject.toml` file has a `requires-python` field, PDM will use the best matching interpreter. By default, the highest cPython interpreter will be installed. A Python version can also be specified with `pdm use` for selecting a Python version. For instance, 

```bash 
pdm use 3.11
```
will look for a 3.11 interpreter and try to download one if not found (pdm version 2.19.3)

### Creating python virtual environment 

### Selecting active virtual environment 

## Managing packages and dependencies 

### Adding Package 

For the most basic use: 

```bash
pdm add <package-name>
```

Users can also specify the version as described in [PEP 508](https://peps.python.org/pep-0508/)

Users can also add dependencies into developer groups as specified in [PEP 735](https://peps.python.org/pep-0735/). Note that PDM does not currently implement this standard and instead use their own [structure](https://pdm-project.org/latest/usage/dependency/#add-development-only-dependencies) in `pyproject.toml`.

### Removing Package

### Exporting requirements.txt for dockerbuild 

## Project entry-point 

## Configuring PDM 

## Publishing 

## Useful pdm plugins 

### pdm-bump 


