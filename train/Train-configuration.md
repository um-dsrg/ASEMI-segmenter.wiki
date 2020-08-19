Training makes use of 3 functions: turning a voxel in the volume into a vector of numbers called a feature vector, using a machine learning technique to learn to classify the feature vector into a label, and selecting which labelled voxels to use for training. These 3 functions can be configured using either a JSON file or a Python dictionary (programmatically). Here is an example of a train configuration:

```json
{
    "featuriser": {
        "type": "composite",
        "params": {
            "featuriser_list": [
                {
                    "type": "voxel",
                    "params": {}
                },
                {
                    "type": "histogram",
                    "params": {
                        "radius": 1,
                        "scale": 0,
                        "num_bins": 32
                    }
                },
                {
                    "type": "lbp",
                    "params": {
                        "orientation": "front",
                        "radius": 3,
                        "scale": 1
                    }
                },
                {
                    "type": "lbp",
                    "params": {
                        "orientation": "flat",
                        "radius": 3,
                        "scale": 1
                    }
                }
            ]
        }
    },
    "classifier": {
        "type": "random_forest",
        "params": {
            "n_estimators": 32,
            "max_depth": 10,
            "min_samples_leaf": 1
        }
    },
    "training_set": {
        "sample_size_per_label": 100,
        "samples_to_skip_per_label": 0
    }
}
```

# featuriser

3D visual segmentation is a process of classifying each individual voxel in a volume. In order to be able to classify a voxel there needs to be some kind of information about the voxel available for use. This information comes in the form of a feature vector which is a list of numbers for each voxel. The following are the available featurisers:

| type | description | parameters |
| ------ | ------ | ------ |
| `voxel` | Whether to include the intensity of the voxel being classified in the feature vector (a single number). | N/A |
| `histogram` | Take a cube around the voxel being classified and produce a histogram of the different voxel intensities in said cube. | `radius` determines the size of cube such that the side of the cube is radius+1+radius long, `scale` is the scale of volume from which to compute the histogram (must be included in the preprocessed volume), and `num_bins` is the number of bins in the histogram. |
| `lbp` | Take a square around the voxel being classified in one of three orthogonal planes and produce the [Local Binary Pattern](https://en.wikipedia.org/wiki/Local_binary_patterns) feature vector from all the pixels in said square. | `orientation` is used to select which of the [three orthogonal planes](https://en.wikipedia.org/wiki/Anatomical_plane) to used and can be 'yz'/'right'/'saggital', 'xz'/'flat'/'transverse', or 'xy'/'front'/'coronal' (note that the x-y-z axis are z for depth, y for height, and x for width), `radius` determines the size of cube such that the side of the cube is radius+1+radius long, and `scale` is the scale of volume from which to compute the histogram (must be included in the preprocessed volume). |
| `composite` | Concatenate several of the features above together. | `featuriser_list` is a list of feature specifications. |

# classifier

In order to determine what label a voxel belongs to after extracting its feature vector, a machine learning model for classification is needed. The Python module `sklearn` is used as an implementation of these classifiers. The following are the available classifiers:

| type | description | parameters |
| ------ | ------ | ------ |
| `logistic_regression` | The sklearn [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html#sklearn.linear_model.LogisticRegression) preprocessed with zero mean unit variance, saga solver, multinomial, L1 penalty, and balanced class weight. | `C` and `max_iter` are as used in the sklearn API. |
| `neural_network` | The sklearn [MLPClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html#sklearn.neural_network.MLPClassifier) preprocessed with zero mean unit variance, ReLU activation, Adam solver, early stopping with 0.1 validation fraction, and tolerance of 1e-4. | `hidden_layer_sizes`, `alpha`, `batch_size`, and `max_iter` are as used in the sklearn API. |
| `decision_tree` | The sklearn [DecisionTreeClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html?highlight=decisiontreeclassifier#sklearn.tree.DecisionTreeClassifier). | `max_depth` and `min_samples_leaf` are as used in the sklearn API. |
| `random_forest` | The sklearn [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) with balanced class weight. | `n_estimators`, `max_depth`, and `min_samples_leaf` are as used in the sklearn API. |
| `tensorflow_neural_network` | A custom neural network implemented using Tensorflow which can make use of the GPU, preprocessed with zero mean unit variance, and early stopping with 0.1 validation fraction and patience of 3. The command argument `max_batch_memory` controls how much of the GPU VRAM to use during prediction of multiple input vectors at once. | `hidden_layer_sizes`, `batch_size`, and `max_iter` are as used in the sklearn API of MLPClassifier, `dropout_rate` is a fraction between 0.0 and 0.5 controlling how many neural units to randomly drop from each layer for each training item, and `init_stddev` is the standard deviation of the random normal number generator with mean 0.0 to use for initialising weights (biases are always initialised to 0.0).  |

# training_set

In order to train the classifier, the feature vectors and associated labels of every voxel in the manually labelled training set must be loaded into memory. Prior to this they can be stored on disk in an intermediate HDF file, but for the actual training to happen they must be loaded in memory. To use all the labelled data, `sample_size_per_label` should be set to -1. If a positive number is used, then a random sample of labelled data is selected from each label with the amount from each label being the number set to `sample_size_per_label`. If less than this amount of labelled voxels are available for a given label, that label will only consist of all that is available. Even if all the data fits in memory, this has the advantage of balancing out the amount of data for each label.

The way the random selection works is by first randomly shuffle all the labelled data for a given label and then the amount of voxels to select is taken from the beginning of the list. It is possible to start the selection from later in the list by setting `samples_to_skip_per_label` which is a zero-based index through the list of voxels (for a given label). This is used to rotate through the shuffled data in order to experiment with different subsets of the data.
