# installer Documentation

## Table of Contents
- [Overview](#overview)
- [Dependencies](#dependencies)
- [Functions](#functions)
- [Usage](#usage)
- [Notes](#notes)

## Overview
Module `installer` is designed for easy installation of needed packages and programs that will be required for program to function. It requires `requirements.txt` in same directory of the module with all needed packages written in it.

## Dependencies
* built in module `os`

_No need to install any external library for this module. This module only uses built in libraries._

## Functions
* `upgrade_pip() -> None` Upgrades Preferred Installer Program (pip)
* `pip_install_requirements() -> None` Installs required packages from `requirements.txt` file.
* `run_installation()` Runs the installation. Automatically installs all needed packages.

## Usage
All you need is to import this module and call `run_installation()` function.
Here is example:
```python
import installer
installer.run_installation()
```

## Notes
This module installs all libraries automatically no any other parametrs required.
When using new library please configure `requirements.txt` by adding there library name and specified version.