## Description
 `scikit-rf` is an Object Oriented approach to RF/Microwave engineering implemented in the Python programming language. See the [introduction](http://packages.python.org/scikit-rf/tutorials/introduction.html) for a quick look at some of the features of `scikit-rf`. 

## Install 


### PyPI
You can download the latest distribution from PyPI here: http://pypi.python.org/pypi/scikit-rf

### Easy Install
Install the Easy Install tools. Afterwards you can install scikit-rf from the terminal by executing:

`sudo easy_install scikit-rf`

### Source
The development version of `scikir-rf` may be installed using:

    $ git clone git@github.com:scikit-rf/scikit-rf.git
    $ cd scikit-rf
    $ python setup.py install

## Documentation
* [Online Documentation](http://packages.python.org/scikit-rf/)

## Help/Feedback/BUGs

* Questions about usage, suggestions, feedback: [Google Group](http://groups.google.com/group/scikit-rf)

* Find a problem: Post an [issue](https://github.com/scikit-rf/scikit-rf/issues)

* Still need help: contact me at **arsenovic at virginia.edu**

## Contribute

* See the [Developing](http://packages.python.org/scikit-rf/tutorials/develop.html) page, or 
* Contact me at **arsenovic at virginia.edu**, or 
* Submit a pull request! 


## Features

* load touchstone (.s2p, s?p) files for data processing
* provides basic algebraic operations on networks' scattering parameters
* connect n-port networks
* de-embed 2-port networks
* plot network's scattering parameter data (dB, Phase (unwrapped), Smith chart)
* save plots in vector format for publication (a feature of matplotlib)
* 1-port calibration, given any number of standards (least squares)
* 2-port calibration with support for switch-terms.
* can be used with pyvisa for instrument control of some VNA's ( partial support for HP8510, HP8720, and R&S ZVA40 )
* circuit design
* provide basic TEM transmission line models, and some non-TEM transmission lines 

## Other Open-Source RF/Microwave Software

* [qucs](http://qucs.sourceforge.net/): circuit simulator (ADS-like)
* [dataplot](http://www.h-renrew.de/h/dataplot/dataplot.html): a graphical interface for making plots of touchstone files, among other common file formats
* [Pythics](http://code.google.com/p/pythics): instrument control with gui creation 
