## Tiffs

Most tiffs should work out of the box. suite2p relies on two external tiff readers: [scanimage-tiff-reader]() and [sklearn.external.TiffFile](). The default is the scanimage one, but it will use the other one if it errors.

You can use single-page tiffs. These will work out of the box if they end in *.tif or *.tiff. If they have a different ending then use the flag `ops['all_files_are_tiffs'] = True` and the pipeline will assume any files in your folders are tiffs.

If you save a stack of tiffs using ImageJ, and it's larger than 4GB, then it won't run through suite2p anymore. A work-around is to save as an OME-TIFF in FIJI: "File->save as->OME-TIFF->compression type uncompressed" in FIJI (thanks @kylemxm! see issue [here](https://github.com/MouseLand/suite2p/issues/135#issuecomment-467244278)).

## Thorlabs raw files

Christoph S
