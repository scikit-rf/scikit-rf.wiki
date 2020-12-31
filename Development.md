NOTE: if the instructions on this page are too complicated for you, but you still would like to contribute,  email us on the [scikit-rf mailing list](https://groups.google.com/forum/#!forum/scikit-rf) or join us in the [scikit-rf Slack channel](http://scikit-rf.slack.com/).

## Contributing Code

**skrf** uses the Fork + Pull collaborative development model. If this new to you, see github’s articles on  [forking](https://help.github.com/articles/fork-a-repo) and [pull requests](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). 

Basically, you will:
 1. [fork](https://help.github.com/articles/fork-a-repo) the scikit-rf repo, 
 2. make your modification. 
    Tips: When making your modification locally, you may need to work into a dedicated development environment in order to not interfere with the scikit-rf package that you have [already installed](https://scikit-rf.readthedocs.io/en/latest/tutorials/Installation.html). You can use for example [anaconda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html). In order for the anaconda environment to find your local scikit-rf repo, use the convenient [conda-develop](https://docs.conda.io/projects/conda-build/en/latest/resources/commands/conda-develop.html) command. 
 3. then send a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) for your additions to be merged into the main scikit-rf repository.

The basic git command line workflow is:

```
# create your own fork of scikit-rf in the github interface, say ME/scikit-rf

# clone your new fork locally using either:
git clone ME@github.com:ME/scikit-rf.git 

# if you have ssh keys setup, or if not. then
git clone https://github.com/scikit-rf/scikit-rf.git 

# ... make your changes...

# commit changes locally
git commit -a 

# push changes to your repo
git push origin 

# create a pull request on github.com 
```

To keep your local version synchronized with the scikit-rf repository,  [add a `remote` branch (call it `upstream`)](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork). From this branch you can [`fetch` and `merge` the main repo's changes into your local repo](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork).

```
git remote add upstream https://github.com/scikit-rf/scikit-rf.git

# Fetch any new changes from the original repo
git fetch upstream

# Merges any changes fetched into your working files
git merge upstream/master

```


## Tests

The structure of the testing generally follows the conventions of [numpy/scipy](https://github.com/numpy/numpy/blob/master/doc/TESTS.rst.txt). Test cases live in the module, or submodule, which they are testing, and are located in a directory called `tests`. So, the tests of the media module are located at `skrf/media/tests/`. 
Tests can be run most easily with [nosetest](http://nose.readthedocs.org/en/latest/). 

You probably *don't* want to run the tests for the virtual instruments `skrf.vi` with the rest of the tests, so to prevent this, first install [nose-exclude](https://pypi.python.org/pypi/nose-exclude) via pip (`pip install nose-exclude`) or conda. 

To run all the tests (except the virtual instruments)
```bash
cd scikit-rf
nosetests skrf -c nose.cfg
```
Or, to run test a single module or single test, 
```bash
nosetests media/
# ...
nosetests tests/test_network.py
# ...
```

## Documentation
### Examples 
Usage examples of skrf are welcomed, especially when adding new features. We are using [jupyter notebooks](https://jupyter.org/) to write the examples, which  live in `scikit-rf/docs/source/examples/`. The tutorials and examples are located in the directory `doc/source/tutorials` and `doc/source/examples`. These notebooks are then converted into webpage automatically after a new contribution with the sphinx extension called 
[http://nbsphinx.readthedocs.io/](nbsphinx). The docs are automatically built and [served by readthedocs](https://scikit-rf.readthedocs.io/en/latest/) when a Pull Request is accepted. The python package requirements to build the docs are kept in `scikit-rf/requirements.txt`. 

Important: Before pushing to your repo and making a pull request, at a minimum you will need to clear the notebook outputs using the "Clear All Output" command in the notebook (or install [nbstripout](
https://pypi.python.org/pypi/nbstripout)) so that the output is not tracked in git (or the repo size would grow infinitely). 

### Reference (API)
The documentation source can be found in `doc/source/`. 

The reference documentation for the functions, classes, and submodules are documented in docstrings following the conventions put forth by [Numpy/Scipy](https://numpydoc.readthedocs.io/en/latest/format.html#docstring-standard). The documentation as a whole is generated using sphinx, and  written using reStructed Text. 

### Building the documentation locally
Before making a pull request concerning the documentation, it is a good idea to test locally if your changes lead to the desired html output (sometimes some problems can arise during the conversion to html). The documentation is built by:

```bash
cd doc
make html
```

The built docs then reside in `doc/build/html`. 