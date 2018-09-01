Once you've run the processing, you can open the output `stat.npy` file from the GUI. This allows you to explore the data in depth both spatially and in time. In addition you can classify ROIs as 'cells' or 'NOT cells' (left or right side of screen) and train a classifier to automatically identify the cells as one of these two classes. Note that these categories do not have to be 'cells' and 'NOT cells', they could be 'boutons' and 'NOT boutons', we just chose to say 'cells' because that's the most common ROI studied.

# Different views and colors

## Views

To turn off ROIs in views 2-4, uncheck *ROIs on*
1. *ROIs*: ROIs only are drawn
2. *mean img*: mean image is shown in background
3. *mean img (enhanced)*: mean image filtered with a min-max filter shown in background
4. *correlation map*: map of correlated pixels shown in background

## Colors

Randomly colored ROI view is the default view. The other color views color the cells based on their statistics. The values of those statistics are shown in the colorbar below the buttons:
![colorbar](https://github.com/MouseLand/suite2p/blob/master/gui_images/colorbar.PNG)

### Correlations

In correlation color view, the selected cell's activity (or the mean of the selected cells' activities) is correlated with the activity of all the other ROIs. The ROIs are colored according to these correlations. The bin in which to compute the correlations can be chosen (in units of frames). The default bin size is the number of frames per second (`ops['fs']`).

If a 1D external variable is loaded, then the *corr with 1D var* button is activated. The cells are then colored according to their correlation with the external variable. The bin size is determined by the box next to the *correlations* button.

# Buttons / shortcuts for cell selection

## Mouse control

- left click = select cell
- left click + CTRL = select multiple cells
- left click + drag = moves field of view
- double left click = returns to full view
- right click = flip selected cell(s) from left<->right,
    -- or if clicked in fluorescence trace view, will open up "export" option
- scroll wheel = zoom in

## Keyboard shortcuts

- Esc = returns to full view
- Delete = removes box from *draw selection* from window
For the letters, just press the letter (do not capitalize)
- O = turn of ROIs in non-ROI view
- Q = ROI view
- W = mean image
- E = enhanced mean image
- R = correlation map
- A-K = different color maps

## Multi-cell selection

You can select multiple cells by holding down CTRL while left-clicking on cells. If you are in 'cells' or 'NOT cells' view (not 'both' view), then several buttons for multi-cell selection activate.

![multi_select](https://github.com/MouseLand/suite2p/blob/master/gui_images/multi_select.PNG)

The *draw selection* button activates a box that you can drag and resize to select multiple cells. To delete the box, click the Delete key. *select top n* selects n=X top neurons from the current colormap. For instance, in 'skew' view, *select top n* will select the most skewed neurons. In 'correlation' view, it will choose the most correlated neurons with the currently selected neuron.

# Classifying cells

## Using the built in classifier

## Building your own classifier

# Visualizing activity
