Here is a summary of all the parameters that the pipeline takes, and its default value.

### Main settings

These are the essential settings that are dataset-specific.

- **nplanes**: (*int, default: 1*) each tiff has this many planes in sequence

- **nchannels**: (*int, default: 1*) each tiff has this many channels per plane

- **functional_chan**: (*int, default: 1*) this channel is used to extract functional ROIs (1-based, so 1 means first channel, and 2 means second channel)

- **diameter**: (*float, default: 12.0*) this is the main parameter for cell detection, 2-dimensional if Y and X are different (e.g. [6,12]). This is the expected cell size in pixels. In the GUI, to input two numbers, enter them separated by a comma (NO brackets).

- **tau**: (*float, default: 1.0*) The timescale of the sensor (in seconds), used for deconvolution kernel. The kernel is fixed to have this decay and is not fit to the data.

- **fs**: (*float, default: 10.0*) Sampling rate (per plane). For instance, if you have a 10 plane recording acquired at 30Hz, then the sampling rate per plane is 3Hz, so set ops['fs'] = 3.

### Parallel settings

- **num_workers**: (*int, default: 0*) How many CPU workers to use during registration. *0* means use all the cores on the computer,  *-1* disables parallelism, and *N* means use N cores.

- **num_workers_roi**: (*int, default: -1*) How many planes to process in parallel (across CPU cores) during ROI detection. This will use significant memory, so only use if you have a decent amount of RAM available. The default of *-1* means only one plane will be processed (no parallelism), *0* means all planes will be processed in parallel, *N* means N planes will be processed in parallel.

### Output settings

- **save_mat**: (*bool, default: False*) whether to save the results in matlab format in file "Fall.mat". NOTE the cells you click in the GUI will NOT change "Fall.mat".

- **combined**: (*bool, default: True*) combine results across planes in separate folder "combined" at end of processing. This folder will allow all planes to be loaded into the GUI simultaneously.

### Registration

- **do_registration**: (*bool, default: True*) whether or not to run registration

- **align_by_chan**: (*int, default: 1*) which channel to use for alignment (1-based, so 1 means 1st channel and 2 means 2nd channel). If you have a non-functional channel with something like td-Tomato expression, you may want to use this channel for alignment rather than the functional channel.

- **nimg_init**: (*int, default: 200*) how many frames to use to compute reference image for registration.

- **batch_size**: (*int, default: 200*) how many frames to register simultaneously in each batch. This depends on memory constraints - it will be faster to run if the batch is larger, but it will require more RAM.

- **maxregshift**: (*float, default: 0.1*) the maximum shift as a fraction of the frame size. If the frame is Ly pixels x Lx pixels, then the maximum pixel shift in pixels will be max(Ly,Lx) * ops['maxregshift'].

- **smooth_sigma**: (*float, default: 1.15*) standard deviation in pixels of the gaussian used to smooth the phase correlation between the reference image and the frame which is being registered. A value of *>4* is recommended for one-photon recordings (with a 512x512 pixel FOV).

- **keep_movie_raw**: (*bool, default: True*) whether or not to keep the binary file of the non-registered frames. You can view the registered and non-registered binaries together in the GUI in the "View registered binaries" view if you set this to *True*.

- **reg_tif**: (*bool, default: False*) whether or not to write the registered binary to tiff files

- **reg_tif_chan2**: (*bool, default: False*) whether or not to write the registered binary of the non-functional channel to tiff files

**Non-rigid registration**

- **nonrigid**: (*bool, default: True*) whether or not to perform non-rigid registration, which splits the field of view into blocks and computes registration offsets in each block separately.

- **block_size**: (*two ints, default: [128,128]*) size of blocks for non-rigid registration, in pixels.

- **snr_thresh**: (*float, default: 1.2*) how big the phase correlation peak has to be relative to the noise in the phase correlation map for the block shift to be accepted. In low SNR recordings like one-photon, I'd recommend a larger value like *1.5*, so that block shifts are only accepted if there is significant SNR in the phase correlation.

- **maxregshiftNR**: (*float, default: 5.0*) maximum shift in pixels of a block relative to the rigid shift

### ROI detection

- **connected**: (*bool, default: True*) whether or not to require ROIs to be fully connected (set to *0* for dendrites/boutons)

- **max_overlap**: (*float, default: 0.75*) we allow overlapping ROIs during cell detection. After detection, ROIs with more than ops['max_overlap'] fraction of their pixels overlapping with other cells will be discarded.

- **threshold_scaling**: (*float, default: 1.0*) this controls the threshold at which to detect ROIs (how much the ROIs have to stand out from the noise to be detected). if you set this higher, then fewer ROIs will be detected, and if you set it lower, fewer ROIs will be detected.

- **high_pass**: (*int, default: 100*) running mean subtraction across time with window of size 'high_pass'. Values of less than 10 are recommended for 1P data where there are often large full-field changes in brightness.

- **smooth_masks**: (*bool, default: True*) whether to smooth masks in final pass of cell detection. This is useful especially if you are in a high noise regime.

- **max_iterations**: (*int, default: 20*) how many iterations over which to extract cells - at most ops['max_iterations'], but usually stops before due to ops['threshold_scaling'] criterion.

- **navg_frames_svd**: (*int, default: 5000*) maximum number of binned frames to use for the SVD.

- **nsvd_for_roi**: (*int, default: 1000*) maximum number of SVD components to keep for ROI detection.

- **ratio_neuropil**: (*float, default: 6.0) during ROI extraction, the neuropil is estimated using Fourier mode basis functions up to spatial scale of ops['ratio_neuropil'] * ops['diameter'].

### Signal extraction

- **allow_overlap**: (*bool, default: False*) whether or not to extract signals from pixels which belong to two ROIs. By default, any pixels which belong to two ROIs (overlapping pixels) are excluded from the computation of the ROI trace. 

- **ratio_neuropil_to_cell**: (*float, default: 3*) neuropil for each ROI should have at least as many pixels as ops['ratio_neuropil'] x ROI radius (note neuropil will exclude pixels in other ROIs)

- **min_neuropil_pixels**: (*int, default: 350*) minimum number of pixels used to compute neuropil for each cell

- **inner_neuropil_radius**: (*int, default: 2*) number of pixels to keep between ROI and neuropil donut

- **outer_neuropil_radius**: (*int, default: np.inf*) maximum neuropil radius - this is by default set to infinity, and in that case *ratio_neuropil_to_cell* and *min_neuropil_pixels* are used.

### Spike deconvolution


['win_baseline','sig_baseline','prctile_baseline','neucoeff']]
        keys = [tifkeys, outkeys, regkeys, nrkeys, cellkeys, neudeconvkeys]
        labels = ['Main settings',['Output settings','Parallel'],'Registration','Nonrigid','ROI detection',['Extraction/Neuropil','Deconvolution']]


        tooltips = ['',
                    '',
                    'this channel is used to extract functional ROIs (1-based)',
                    'approximate diameter of ROIs in pixels (can input two numbers separated by a comma for elongated ROIs)',
                    'timescale of sensor in deconvolution (in seconds)',
                    'sampling rate (per plane)',
                    'if 1, binary file is deleted after processing is complete',
                    'save output also as mat file "Fall.mat"',
                    'combine results across planes in separate folder "combined" at end of processing',
                    '0 to select num_cores, -1 to disable parallelism, N to enforce value',
                    'ROI detection parallelism: 0 to select number of planes, -1 to disable parallelism, N to enforce value',
                    'if 1, registration is performed',
                    'when multi-channel, you can align by non-functional channel (1-based)',
                    '# of subsampled frames for finding reference image',
                    'number of frames per batch',
                    'max allowed registration shift, as a fraction of frame max(width and height)',
                    '1.15 good for 2P recordings, recommend >5 for 1P recordings',
                    'if 1, unregistered binary is kept in a separate file data_raw.bin',
                    'if 1, registered tiffs are saved',
                    'if 1, registered tiffs of channel 2 (non-functional channel) are saved',
                    'whether to use nonrigid registration (splits FOV into blocks of size block_size)',
                    'block size in number of pixels in Y and X (two numbers separated by a comma)',
                    'if any nonrigid block is below this threshold, it gets smoothed until above this threshold. 1.0 results in no smoothing',
                    'maximum *pixel* shift allowed for nonrigid, relative to rigid',
                    'whether or not to require ROIs to be fully connected (set to 0 for dendrites/boutons)',
                    'ROIs with greater than this overlap as a fraction of total pixels will be discarded',
                    'adjust the automatically determined threshold by this scalar multiplier',
                    'whether to smooth masks in final pass of cell detection',
                    'maximum number of iterations for ROI detection',
                    'max number of binned frames for the SVD',
                    'max number of SVD components to keep for ROI detection',
                    'ratio between neuropil basis size and cell radius',
                    'running mean subtraction with window of size "high_pass" (use low values for 1P)',
                    'allow shared pixels to be used for fluorescence extraction from overlapping ROIs (otherwise excluded from both ROIs)',
                    'number of pixels between ROI and neuropil donut',
                    'minimum number of pixels in the neuropil',
                    'window for maximin',
                    'smoothing constant for gaussian filter',
                    'smoothing constant for gaussian filter',
                    'neuropil coefficient']
