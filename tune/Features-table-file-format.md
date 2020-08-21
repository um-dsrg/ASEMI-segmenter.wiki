Generation of features takes time. In order to speed up the tuning process, the program can cache features as they get computed. If composite features are used (features consisting of several subfeatures concatenated together), the the components of the features are cached separately to increase the cache hit rate. The cached features are stored in a feature table which can be either stored in memory or an HDF file, depending on the tune command arguments used.

The HDF file consists of a three level tree structure of groups.

*  The first level group is the featuriser ID, which is a string which is unique to each feature type. These are:
   *  voxel
   *  histogram
   *  lbp
*  The second level group is the featuriser parameters, which is a string consisting of a tuple of numbers defining the hyperparameters of the featuriser. These are converted to a JSON encoded string and used as a group name.
*  The third level group is the name of the dataset, that is, the name of the group of voxels being featurised such as training set or evaluation set. This is used so that the same featuriser with the same parameters can featuriser different things separately, all of which can be cached.

The leaf of the above three nested groups would be the following dataset:

*  dataset(dtype=np.float32, chunks=None): A matrix of floats where every row is a feature vector of a single item in the dataset. Number of rows and columns varies depending on the number of items in the dataset and the number of elements in the feature vector (according to the featuriser parameters).
