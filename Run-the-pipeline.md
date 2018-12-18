There are multiple ways to run the pipeline. In each case, if you have data with multiple planes and/or multiple channels, suite2p expects the frames to be interleaved, e.g.
- frame0 = time0_plane0_channel1
- frame1 = time0_plane0_channel2
- frame2 = time0_plane1_channel1
- frame3 = time0_plane1_channel2
- frame4 = time1_plane0_channel1
- frame5 = time1_plane0_channel2
- ...

channels are ones-based (channel 1 and 2 NOT 0 and 1).

* Note the pipeline allows you to restart it, for instance to run with different cell detection parameters, but **ONLY** if you allow the tiffs/h5 to be completely written to the binary files. If you stop the pipeline before the binary writing completes, then delete the 'suite2p' folder in your 'fast_disk' path containing your binaries. Otherwise, the pipeline will fail.

* To **re-run the pipeline with different cell detection parameters** but the same registration, you need to not move the 'suite2p' folder, and specify the same data, save, and fast_disk paths in the GUI. If you click run with these specified, the pipeline should find the registered binary file and process from that. If it finds the binary but decides to run registration, you can force registration off with 'do_registration'=0.

## From the GUI

You can run suite2p from the GUI. To open the GUI, run from an Anaconda prompt or the command line (depending on your install/operating system)
~~~
python -m suite2p
~~~

then in the File window, click run, and a window with options will pop up. 
![run_in_gui](https://github.com/MouseLand/suite2p/blob/master/gui_images/run_in_GUI.PNG)

You can choose folders with tiffs (*Add directory to data_path* button, choose them one at a time). If the option `'look_one_level_down' = 1`, then the tiffs will be taken from the specified folders' subfolders. 

OR you can choose an h5 file with a key that contains the data using the *OR add h5 file path* button. The string for the data key will be asked for when you choose an h5 file. The h5 file format is expected to be time x pixels x pixels.

Each of the run options has a tooltip: if you hold your mouse over the word, you'll get information about the option.

You can change these options and save them as the default settings, so that next time you open the GUI your settings are already loaded. The default options file saves in the code directory as 'suite2p/ops/ops.npy'.

## Without the GUI

### Jupyter notebook

We have written a jupyter notebook from which you can run suite2p, it's located in the github [here](https://github.com/MouseLand/suite2p/blob/master/jupyter/run_pipeline_batch.ipynb).

It shows you how to create ops and db, which are python dict's.

### Command line

Instead of running through the GUI, you can save your options and db files as *.npy files 
~~~python
import numpy as np
np.save('ops.npy',ops)
np.save('db.npy',db)
~~~

and then pass them to the pipeline from the command line (NOT from python) as
~~~
python -m suite2p --ops ops.npy --db db.npy
~~~

## Default options

For more in-depth description of parameters, see page associated with that step of the pipeline.

~~~~python
 ops = {
        # file paths
	'look_one_level_down': False, # whether to look in all subfolders when searching for tiffs
	'fast_disk': [], # used to store temporary binary file, defaults to save_path0
        'delete_bin': False, # whether to delete binary file after processing
        'h5py_key': 'data', # key in h5 where data array is stored (data should be time x pixels x pixels)
        # main settings
        'nplanes' : 1, # each tiff has these many planes in sequence
        'nchannels' : 1, # each tiff has these many channels per plane
        'functional_chan' : 1, # this channel is used to extract functional ROIs (1-based)
        'diameter':12, # this is the main parameter for cell detection, 2-dimensional if Y and X are different (e.g. [6 12])
        'tau':  1., # this is the main parameter for deconvolution
        'fs': 10.,  # sampling rate (total across planes)
        # output settings
        'save_mat': False, # whether to save output as matlab files
        'combined': True, # combine multiple planes into a single result /single canvas for GUI
        # parallel settings
        'num_workers': 0, # 0 to select num_cores, -1 to disable parallelism, N to enforce value
        'num_workers_roi': -1, # 0 to select number of planes, -1 to disable parallelism, N to enforce value
        # registration settings
        'do_registration': True, # whether to register data
        'nimg_init': 200, # subsampled frames for finding reference image
        'batch_size': 200, # number of frames per batch
        'maxregshift': 0.1, # max allowed registration shift, as a fraction of frame max(width and height)
        'align_by_chan' : 1, # when multi-channel, you can align by non-functional channel (1-based)
        'reg_tif': False, # whether to save registered tiffs
        'subpixel' : 10, # precision of subpixel registration (1/subpixel steps)
        # cell detection settings
        'connected': True, # whether or not to keep ROIs fully connected (set to 0 for dendrites)
        'navg_frames_svd': 5000, # max number of binned frames for the SVD
        'nsvd_for_roi': 1000, # max number of SVD components to keep for ROI detection
        'max_iterations': 20, # maximum number of iterations to do cell detection
        'ratio_neuropil': 6., # ratio between neuropil basis size and cell radius
        'ratio_neuropil_to_cell': 3, # minimum ratio between neuropil radius and cell radius
        'tile_factor': 1., # use finer (>1) or coarser (<1) tiles for neuropil estimation during cell detection
        'threshold_scaling': 1., # adjust the automatically determined threshold by this scalar multiplier
        'max_overlap': 0.75, # cells with more overlap than this get removed during triage, before refinement
        'inner_neuropil_radius': 2, # number of pixels to keep between ROI and neuropil donut
        'outer_neuropil_radius': np.inf, # maximum neuropil radius
        'min_neuropil_pixels': 350, # minimum number of pixels in the neuropil
        # deconvolution settings
        'baseline': 'maximin', # baselining mode
        'win_baseline': 60., # window for maximin
        'sig_baseline': 10., # smoothing constant for gaussian filter
        'prctile_baseline': 8.,# optional (whether to use a percentile baseline)
        'neucoeff': .7,  # neuropil coefficient
        'allow_overlap': False,
        'xrange': np.array([0, 0]),
        'yrange': np.array([0, 0]),
      }
~~~~

