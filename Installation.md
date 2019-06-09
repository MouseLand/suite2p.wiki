**How to install**

### 1) make an environment

Install an [Anaconda](https://www.anaconda.com/download/) distribution of Python -- Choose **Python 3.x** and your operating system.You might need to use an anaconda prompt if you did not add anaconda to the path.

We have created an [environment.yml](environment.yml) file for suite2p. You will need to download this file from the github (or clone the repository and run from in there). Once in a folder which contains **environment.yml**, run the following:
~~~~
conda env create -n suite2p
conda activate suite2p
~~~~

This creates an environment - you will always have to run **conda activate suite2p** before you run suite2p. We will only support users using conda going forward - conda ensures mkl_fft and numba run correctly and quickly on your machine.

### 2) pip install suite2p

Next install suite2p:
~~~~
pip install suite2p
~~~~

If this fails, there might be some interaction between pre-installed dependencies and the ones Suite2p needs. First thing to try is
~~~~
pip install --upgrade pip
~~~~
And try `pip install suite2p` again.

To upgrade suite2p (package [here](https://pypi.org/project/suite2p/)), run:
~~~~
pip install suite2p --upgrade
~~~~

If when running `python -m suite2p`, you receive the error: `No module named PyQt5.sip`, then try uninstalling and reinstalling pyqt5
~~~~
pip uninstall pyqt5 pyqt5-tools
pip install pyqt5 pyqt5-tools pyqt5.sip
~~~~

If when running `python -m suite2p`, you receive an error associated with **matplotlib**, try upgrading it:
~~~~
pip install matplotlib --upgrade
~~~~

To export views in the GUI, you can right-click. Exporting to 'svg' will work with the latest release of pyqtgraph. However, to export to different file types (like png or tiff, see [issue](https://github.com/MouseLand/suite2p/issues/44)), you will need to install the development version of pyqtgraph yourself by
~~~~
pip install git+https://github.com/pyqtgraph/pyqtgraph
~~~~

If you are on Yosemite Mac OS, PyQt doesn't work, and you won't be able to install suite2p. More recent versions of Mac OS are fine.

The software has been heavily tested on Windows 10 and Ubuntu 18.04, and less well tested on Mac OS. Please post an issue if you have installation problems. The registration step runs faster on Ubuntu than Windows, so if you have a choice we recommend using the Ubuntu OS.

Here's an issue for **Mac** users with some more [info](https://github.com/MouseLand/suite2p/issues/119).

### Use package from github

You can run the "pip" installed package from any folder. You can run the github version (and its various branches) without "pip" installation, but you have to be in the repository folder to run suite2p. The github version will not mess with your "pip" installed version, it will just be a different folder on your computer. To be able to checkout different branches of suite2p you will need **git** installed. Once you have git installed, clone the repository using "git clone https://github.com/MouseLand/suite2p.git", and run "python -m suite2p". NOTE we have merged the changes from `sparse_mode` into the main branch, this is just an example.

If you want to use a different branch then say the following:
```
git fetch --all
git checkout sparse_mode
``` 
Here are more detailed instructions [here](https://www.atlassian.com/git/tutorials/using-branches/git-checkout) under **git checkout a remote branch**

Now you're in a specific branch and can run "python -m suite2p" again, and you'll be running this branch's code.