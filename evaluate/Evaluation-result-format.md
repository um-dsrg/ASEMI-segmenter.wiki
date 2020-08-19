The evaluate command outputs a utf-8 text file containing the results of the evaluation. The results are given in the form of a tab delimited table that includes a header row as well, a row for every slice included in the evaluation dataset, and a concluding row at the bottom with global evaluation results. Below is an example of a results file:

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
