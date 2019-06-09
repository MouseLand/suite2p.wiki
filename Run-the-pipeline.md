There are multiple ways to run the pipeline. In each case, if you have data with multiple planes and/or multiple channels, suite2p expects the frames to be interleaved, e.g.
- frame0 = time0_plane0_channel1
- frame1 = time0_plane0_channel2
- frame2 = time0_plane1_channel1
- frame3 = time0_plane1_channel2
- frame4 = time1_plane0_channel1
- frame5 = time1_plane0_channel2
- ...

channels are ones-based (channel 1 and 2 NOT 0 and 1).

### Choosing save paths

By default, all the outputs of suite2p are saved in the same folder as `ops['data_path'][0]`. You can choose where the output of suite2p is saved with `ops['save_path0']`. This will also be where the binary file 'data.bin' is saved. You can alternatively choose a different path for the binary file 'data.bin' - this is recommended to be an SSD because it will be faster to process this way. NOTE that the folder created will be called 'suite2p'. If you want to keep different experiments in different save paths you need to say for instance:
```
ops['data_path'] = ['/home/carsen/dm11/data/EXP/GT1/2019-02-15/'] # this is on a remote server
ops['save_path0'] = '/media/carsen/SSD/BIN/GT1/2019-02-15' # this is a specific folder for the expt
```
suite2p will make the folders for you if they don't exist.

* Note the pipeline allows you to restart it, for instance to run with different cell detection parameters, but **ONLY** if you allow the tiffs/h5 to be completely written to the binary files. If you stop the pipeline before the binary writing completes, then delete the 'suite2p' folder in your 'fast_disk' path containing your binaries. Otherwise, the pipeline will fail.

* To **re-run the pipeline with different cell detection parameters** but the same registration, you need to not move the 'suite2p' folder, and specify the same data, save, and fast_disk paths in the GUI. If you click run with these specified, the pipeline should find the registered binary file and process from that. If it finds the binary but decides to run registration, you can force registration off with 'do_registration'=0.

## Run from the GUI

You can run suite2p from the GUI. To open the GUI, run from an Anaconda prompt or the command line (depending on your install/operating system)
~~~
python -m suite2p
~~~

then in the File window, click run, and a window with options will pop up. 
![run_in_gui](https://github.com/MouseLand/suite2p/blob/master/gui_images/run_in_GUI.PNG)

You can choose folders with tiffs (*Add directory to data_path* button, choose them one at a time). If the option `'look_one_level_down' = 1`, then the tiffs will be taken from the specified folders' subfolders. 

OR you can choose an h5 file with a key that contains the data using the *OR add h5 file path* button. The string for the data key will be asked for when you choose an h5 file. The h5 file format is expected to be time x pixels x pixels.

Each of the run options has a tooltip: if you hold your mouse over the word, you'll get information about the option.

You can change these options and save them as the default settings, so that next time you open the GUI your settings are already loaded. The default options file saves in the code directory as 'suite2p/ops/ops_user.npy'. The built-in defaults are saved at 'suite2p/ops/ops.npy'.

## Run without the GUI

### Jupyter notebook

We have written a jupyter notebook from which you can run suite2p, it's located in the github [here](https://github.com/MouseLand/suite2p/blob/master/jupyter/run_pipeline_tiffs_or_batch.ipynb).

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
