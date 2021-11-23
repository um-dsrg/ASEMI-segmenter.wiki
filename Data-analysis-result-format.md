The analyse data command outputs a whole directory with the results of the analysis. The directory consists of the following:

# global_overlap_matrix.txt

An overlap matrix file is a tab separated utf-8 text file containing a symmetric matrix that say how many pixels of a given label were also labelled as another label in the dataset. Pixels that are labelled more than once will be treated as unlabelled and not used in the training set. This is useful to know how much of a problem this will be for a given label. Only counts are given rather than percentages in order to avoid division by zero errors. Below is an example of an overlap matrix file:

```
	air	bones	tissues
air	45915	0	0
bones	0	9649	19
tissues	0	19	52417
```

This is saying that 19 pixels that were labelled as tissues (or bones) were also labelled as bones (or tissues). The diagonal gives the number of pixels that were labelled only once, as they should be.

# legend.tiff

This is an image showing the different colours used to represent different labels (used in images in the evaluation output). The order of colours is always the same with the colour yellow always being used first and used to represent unlabelled pixels (pixels which were not labelled in the dataset).

# slice_\*/overlap_matrix.txt

This is an overlap matrix for the given slice only. See information for global_overlap_matrix.txt for more information.
used in the features of the segmenter are shown.

# slice_\*/sampled_labels.tiff

If `sample_size_per_label` was set to anything other than -1, then a sample of pixels will be chosen from each label. This image will show a small coloured box on every pixel that was selected in the sample. The colours indicate the label and match those in legend.tiff. The size of the boxes is controlled with the `--highlight_radius` argument.

# slice_\*/true_labels.tiff

This shows how the given slice is labelled according to the dataset. The colours match those in legend.tiff.
