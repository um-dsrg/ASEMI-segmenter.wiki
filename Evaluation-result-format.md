The evaluate command outputs a whole directory with the results of the evaluation. The directory consists of the following:

# results.txt

The results file is a tab seaprated utf-8 text file containing the results of the evaluation. The results are given in the form of a table that includes a header row, a row for every slice included in the evaluation dataset, and a concluding row at the bottom with global evaluation results. Below is an example of a results file:

```
subvolume slice#	volume slice#	global iou	min iou	stddev iou	air iou	bones iou	tissues iou	featurisation duration (s)	prediction duration (s)	total duration (s)
1	97	92.117%	82.759%	1.397%	86.068%	82.759%	85.165%	0.9	0.1	1.0
2	187	92.819%	77.425%	4.967%	88.704%	77.425%	87.017%	0.4	0.1	0.5
-1	-1	92.468%	79.537%	3.410%	87.289%	79.537%	86.105%	0.7	0.1	0.8
```

The columns in the table are explained below:
*  The first column is the slice number in the subvolume.
*  The second column is the corresponding slice number in the full volume.
*  The third column is the global intersection-over-union measure (accuracy) of all the labels at once in the slice.
*  The fourth column is the minimum intersection-over-union measure of all the labels in the slice.
*  The fifth slice is the standard deviation (measure of difference) of all the intersection-over-union measures of the labels in the slice.
*  The sixth column up to three columns from the end is the intersection-over-union measure of each separate label, with any labels that were not in the slice being ommitted (nothing between tabs).
*  The third to last column is the duration of the featurisation process for the whole slice in seconds.
*  The second to last column is the duration of the classification process for the whole slice in seconds.
*  The last column is the duration of the whole slice's process.

Note that the last row uses -1 for slice numbers, the global score and label scores are with respect to the entire subvolume, minimum and standard deviation are for that particular row (not previous rows), and durations are the mean of the previous rows' durations.

# global_confusion_matrix.txt

A confusion matrix file is a tab separated utf-8 text file containing a confusion matrix of how many pixels of a given label (according to the labelled dataset) were instead labelled as a different label by the segmenter. Only counts are given rather than percentages in order to avoid division by zero errors but the totals are also given to make it easy to compute percentages. Each row has a row total at the end and each column has a column total at the bottom as well as a total number of pixels in the bottom right corner. Below is an example of a confusion matrix file:

```
	true air	true bones	true tissues	total
predicted air	20678	20	1305	22003
predicted bones	4	4194	475	4673
predicted tissues	1682	580	25047	27309
total	22364	4794	26827	53985
```

Note how the columns tell you how a given label was predicted. For example in the above example, there were 22364 pixels that belong to the air label in total (according to the dataset) and 20678 of them were correctly predicted as air but 4 of them were incorrectly predicted as bones whilst 1682 of them were incorrectly predicted as tissues. This lets you know which labels are being frequently confused.

# legend.tiff

This is an image showing the different colours used to represent different labels (used in images in the evaluation output). The order of colours is always the same with the colour yellow always being used first and used to represent unlabelled pixels (pixels which were not labelled in the dataset).

# slice_\*/confusion_map_\*.tiff

Each slice and label in the dataset gets a confusion map, which is an image showing where the mistakes made in a given slice are. The background of the image can either be a solid colour or the input slice itself, depending on the `--confusion_map_with_input_slice` argument of the evaluate command. These images use colours shown in legend.tiff to indicate that a given pixel in the slice was mislabelled as a particular label.

# slice_\*/confusion_matrix.txt

This is a confusion matrix for the given slice only. See information for global_confusion_matrix.txt for more information.

# slice_\*/input_slice_scale_\*.tiff

This shows the greyscale input slice at a given scale. Only scales which are actually used in the features of the segmenter are shown.

# slice_\*/predicted_labels.tiff

This shows how the given slice was segmented according to the segmenter output with colours matching those in legend.tiff.

# slice_\*/true_labels.tiff

This shows how the given slice should have been segmented according to the dataset with colours matching those in legend.tiff.
