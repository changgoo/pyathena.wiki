### Python Installation

If you are new to `python`, consider installing `python2.7` using the [conda](https://www.anaconda.com) package. I recommend you to start with [miniconda](https://conda.io/miniconda.html). Following commands will enable you to install basic python packages.

    > wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
    > bash Miniconda2-latest-Linux-x86_64.sh

> **Princeton Specific**: If you are using _tigressdata_, consider installing python under `/tigress/username/`. (your home directory quota is small!)

### Dependency

This module depends on 

* `matplotlib`
* `numpy`
* [`pandas`](http://pandas.pydata.org)
* [`astropy`](http://www.astropy.org)
* [`yt`](http://yt-project.org) (only for `yt_analysis` module; to be integrated)
* [`healpy`](http://healpy.readthedocs.io/en/latest/install.html) (only for `synthetic_observation` module)

Recommended setup can be done by calling:

    > conda config --add channels conda-forge
    > conda install matplotlib numpy astropy pandas yt healpy xarray netCDF4

Also, `jupyter notebook` is a recommended tool for running python codes (see [[Notebooks]]). `conda` installs it easily

    > conda install jupyter

### Python modules

Basic python modules for TIGRESS simulations can be found under `python/pyathena`. More extended modules can be found from [Chang-Goo's pyathena repo](https://github.com/changgoo/pyathena).
