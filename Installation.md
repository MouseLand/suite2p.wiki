# With pip

From a command line terminal, type:
~~~~
pip install suite2p
~~~~
If this fails, you might not have Python 3 (or pip, or a recent enough version of pip). You'll need to install a distribution of Python like [Anaconda](https://www.anaconda.com/download/). Choose **Python 3.x** for your operating system. You might need to use an anaconda prompt if you did not add anaconda to the path. Try "pip install suite2p" again. If it still fails, there might be some interaction between pre-installed dependencies and the ones Suite2p needs. First thing to try is 
~~~~
python -m pip install --upgrade pip
~~~~
And try "pip install suite2p" again. If it still fails, install Anaconda, and use the Anaconda command prompt to have a clean environment. Alternatively, if you already have Anaconda, create a new conda environment just for suite2p with 
~~~~
conda create --name suite2p
(source) activate suite2p 
pip install suite2p
~~~~
If you choose this path, you will need to "(source) activate suite2p" every time you use suite2p. Omit the "source" on Windows.

To upgrade a current install of suite2p to the latest version (package page [here](https://pypi.org/project/suite2p/)), run the following command:
~~~~
pip install suite2p --upgrade
~~~~

If you are on Yosemite Mac OS, PyQt doesn't work, and you won't be able to install suite2p. More recent versions of Mac OS work. 

# Use package from github

You can run the "pip" installed package from any folder. You can run the github version (and its various branches) without "pip" installation, but you have to be in the repository folder to run suite2p. The github version will not mess with your "pip" installed version, it will just be a different folder on your computer. To be able to checkout different branches of suite2p you will need **git** installed. Once you have git installed, clone the repository using "git clone https://github.com/MouseLand/suite2p.git", and run "python -m suite2p". It may have some dependencies that are missing ("pip install scanimage-tiff-reader" might be necessary).

If you want to use a different branch then say the following:
```
git fetch --all
git checkout sparse_mode
``` 
Here are more detailed instructions [here](https://www.atlassian.com/git/tutorials/using-branches/git-checkout) under **git checkout a remote branch**

Now you're in a specific branch and can run "python -m suite2p" again, and you'll be running this branch's code.