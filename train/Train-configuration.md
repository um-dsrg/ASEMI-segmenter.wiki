Training makes use of 3 functions: turning a voxel in the volume into a vector of numbers called a feature vector, using a machine learning technique to learn to classify the feature vector into a label, and selecting which labelled voxels to use for training. These 3 functions can be configured using either a JSON file or a Python dictionary (programmatically). Here is an example of a train configuration:

```json
{
    "featuriser": {
            "type": "histograms",
            "params": {
                    "use_voxel_value": "yes",
                    "histograms": [
                            { "radius": 1, "scale": 0, "num_bins": 32 },
                            { "radius": 20, "scale": 0, "num_bins": 32 }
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
            "sample_size_per_label": 10000
        }
}
```

# featuriser

3D visual segmentation is a process of classifying each individual voxel in a volume. In order to be able to classify a voxel there needs to be some kind of information about the voxel available for use. This information comes in the form of a feature vector which is a list of numbers for each voxel. The following are the available featurisers:

| type | description | parameters |
| ------ | ------ | ------ |
| `histograms` | Take cubes around each voxel and produce a histogram of the different intensities in said cubes. | `use_voxel_value` determines whether to include the intensity of the voxel being classified in the feature vector apart from the histogram. `histograms` is a list of different histograms to use, joined together in a single vector. Each item in `histograms` consists of a `radius`, which determines the size of cube such that the side of the cube is radius+1+radius long, `scale`, which is the scale of volume from which to compute the histogram (must be included in the preprocessed volume), and `num_bins`, which is the number of bins in the histogram (the range is between 0 and 65535). |

# classifier

In order to determine what label a voxel belongs to after extracting its feature vector, a machine learning model for classification is needed. The Python module `sklearn` is used as an implementation of these classifiers. The following are the available classifiers:

| type | description | parameters |
| ------ | ------ | ------ |
| `random_forest` | The sklearn [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html). | `n_estimators`, `max_depth`, and `min_samples_leaf` are as used in the sklearn API. |

# training_set

In order to train the classifier, the feature vectors and associated labels of every voxel in the manually labelled training set must be loaded into memory. Prior to this they can be stored on disk in an intermediate HDF file, but for the actual training to happen they must be loaded. To use all the labelled data, `sample_size_per_label` should be set to -1. If a positive number is used, then a random sample of labelled data is selected from each label with the amount from each label being the number set to `sample_size_per_label`. Even if all the data fits in memory, this has the advantage of balancing out the amount of data for each label.