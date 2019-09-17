<img src="https://github.com/MouseLand/suite2p/blob/master/suite2p/logo/logo_unshaded.png" width="150" title="sweet two pea" alt="sweet two pea" align="right" vspace = "50">

THIS IS GOING TO BECOME OUTDATED - please refer to new page: http://mouseland.github.io/suite2p

Welcome to the suite2p wiki!

suite2p is an imaging processing pipeline written in Python 3 which includes the following modules: 

- Registration
- Cell detection
- Spike detection 
- Visualization GUI

For examples of how the output looks and how the GUI works, check out this twitter [**thread**](https://twitter.com/marius10p/status/1032804776633880583).

This code was written by Carsen Stringer and Marius Pachitariu. For support, please open an [issue](https://github.com/MouseLand/suite2p/issues).

The reference paper is [here](https://www.biorxiv.org/content/early/2017/07/20/061507). The deconvolution algorithm is based on [this paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005423), with settings based on [this paper](http://www.jneurosci.org/content/early/2018/08/06/JNEUROSCI.3339-17.2018).

We make pip installable releases of suite2p, here is the [pypi](https://pypi.org/project/suite2p/). You can install it as
`
pip install suite2p
`
and it will install along with it the following dependencies if you don't already have them:
- [rastermap](https://github.com/MouseLand/rastermap)
- [pyqtgraph](http://pyqtgraph.org/)
- [PyQt5](http://pyqt.sourceforge.net/Docs/PyQt5/)
- [numpy](http://www.numpy.org/) (>=1.13.0)
- [scipy](https://www.scipy.org/)
- [h5py](https://www.h5py.org/)
- [scikit-image](https://scikit-image.org/)
- [scikit-learn](http://scikit-learn.org/stable/)
- [scanimage-tiff-reader](http://scanimage.gitlab.io/ScanImageTiffReaderDocs/)
- [natsort](https://natsort.readthedocs.io/en/master/)
- [matplotlib](https://matplotlib.org/) (not for plotting (only using hsv_to_rgb and colormap function), should not conflict with PyQt5)
