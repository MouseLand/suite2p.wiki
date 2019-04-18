Our spike deconvolution in the pipeline is based on the OASIS algorithm (see OASIS [paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005423)). We run it with only a non-negativity constraint - no L0/L1 constraints (see this [paper](http://www.jneurosci.org/content/38/37/7976) for more details on why).

We first baseline the traces using the rolling max of the rolling min. Here is an example of how the pipeline processes the traces (and how to run your own data separately if you want):

```
# force single threaded numpy (call before numpy/scipy/suite2p import)
import os
os.environ["MKL_NUM_THREADS"] = "1"
os.environ["OMP_NUM_THREADS"] = "1"
os.environ["OPENBLAS_NUM_THREADS"] = "1"

# compute deconvolution
from suite2p import dcnv
import numpy as np

tau = 1.0 # timescale of indicator
fs = 30.0 # sampling rate in Hz
# for computing and subtracting baseline
baseline = 'maximin' # take the running max of the running min after smoothing with gaussian
sig_baseline = 10.0 # in bins, standard deviation of gaussian with which to smooth
win_baseline = 60.0 # in seconds, window in which to compute max/min filters
neucoeff = 0.7 # neuropil coefficient 

ops = {'tau': tau, 'fs': fs, 'neucoeff': neucoeff, 
       'baseline': baseline, 'sig_baseline': sig_baseline, 'win_baseline': win_baseline}

# load traces and subtract neuropil
F = np.load('F.npy')
Fneu = np.load('Fneu.npy')
Fc = F - ops['neucoeff'] * Fneu

# baseline operation
Fc = dcnv.preprocess(Fc, ops)

# get spikes
spks = dcnv.oasis(Fc, ops)

```
