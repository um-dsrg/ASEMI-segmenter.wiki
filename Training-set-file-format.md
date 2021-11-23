Prior to training the model, the labelled data needs to be organised into
a format that can be used by the sklearn classifiers. In order to avoid
overloading the memory with all this data, an HDF file can be used to store
the data as an intermediate step before loading a sample of data for actual
use in training. The HDF file consists of the following structure:

* dataset(dtype=np.uint8, chunks=None) 'labels': A single vector that is long
enough to contain the labels of every voxel in the labelled slices minus
any voxels that were left unlabelled or that were labelled with multiple
different labels. The numbers used to represent the labels are in the order
of the text labels when sorted alphabetically such that 0 is used for the
first label, 1 for the second, and so on.
* dataset(dtype=np.float32, chunks=None) 'features': A matrix of feature
vectors with the same number of rows as there are labels in the 'labels'
dataset and columns as the feature vector size (which depends on the featuriser
parameters chosen in the train configuration file).
