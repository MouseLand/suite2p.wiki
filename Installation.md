If you are on Yosemite Mac OS, PyQt doesn't work, and you won't be able to install suite2p. More recent versions of Mac OS are fine.

The software has been heavily tested on Windows 10 and Ubuntu 18.04, and less well tested on Mac OS. Please post an issue if you have installation problems. The registration step runs faster on Ubuntu than Windows, so if you have a choice we recommend using the Ubuntu OS.

Here's an issue for **Mac** users with some more [info](https://github.com/MouseLand/suite2p/issues/119).

### developers/superusers: use package from github

You can run the "pip" installed package from any folder. You can run the github version (and its various branches) without "pip" installation, but you have to be in the repository folder to run suite2p. The github version will not mess with your "pip" installed version, it will just be a different folder on your computer. To be able to checkout different branches of suite2p you will need **git** installed. Once you have git installed, clone the repository using "git clone https://github.com/MouseLand/suite2p.git", and run "python -m suite2p". 

If you want to use a different branch or create your own branch, then say the following:
```
git fetch --all
git checkout my_branch
``` 
Here are more detailed instructions [here](https://www.atlassian.com/git/tutorials/using-branches/git-checkout) under **git checkout a remote branch**

Now you're in a specific branch and can run "python -m suite2p" again, and you'll be running this branch's code.