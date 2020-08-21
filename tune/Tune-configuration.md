Tuning requires a set of ranges to use for each hyperparameter to tune. The ranges can be of different types, different distributions, and different minimum/maximum pairs. The tune command will randomly sample values from these ranges and test them. The greater the ranges, the more iterations need to be used to decently explore the search space.

Here is an example of a train configuration:

```json
{
    "variables": {
        "lbp_radius": {
            "type": "integer",
            "min": 2,
            "max": 32,
            "distribution": "uniform"
        },
        "lbp_scale": {
            "type": "integer",
            "min": 0,
            "max": 3,
            "distribution": "uniform"
        }
    },
    "featuriser": {
        "type": "composite",
        "params": {
            "featuriser_list": [
                {
                    "type": "voxel",
                    "params": {
                    }
                },
                {
                    "type": "histogram",
                    "params": {
                        "radius": {
                            "min": 2,
                            "max": 32,
                            "distribution": "uniform"
                        },
                        "scale": {
                            "min": 0,
                            "max": 3,
                            "distribution": "uniform"
                        },
                        "num_bins": {
                            "min": 2,
                            "max": 32,
                            "distribution": "log2"
                        }
                    }
                },
                {
                    "type": "lbp",
                    "params": {
                        "orientation": "front",
                        "radius": "lbp_radius",
                        "scale": "lbp_scale"
                    }
                },
                {
                    "type": "lbp",
                    "params": {
                        "orientation": "flat",
                        "radius": "lbp_radius",
                        "scale": "lbp_scale"
                    }
                }
            ]
        }
    },
    "classifier": {
        "type": "tensorflow_neural_network",
        "params": {
            "hidden_layer_sizes": [
                {
                    "min": 32,
                    "max": 256,
                    "distribution": "log2"
                },
                {
                    "min": 32,
                    "max": 256,
                    "distribution": "log2"
                }
            ],
            "dropout_rate": {
                "min": 0.0,
                "max": 0.5,
                "divisions": 6,
                "distribution": "uniform"
            },
            "init_stddev": {
                "min": 0.0001,
                "max": 1.0,
                "divisions": 5,
                "distribution": "log"
            },
            "batch_size": {
                "min": 4,
                "max": 32,
                "distribution": "log2"
            },
            "max_iter": 10000
        }
    },
    "training_set": {
        "sample_size_per_label": 50,
        "samples_to_skip_per_label": 0
    },
    "evaluation_set": {
        "sample_size_per_label": 50,
        "samples_to_skip_per_label": 0
    },
    "tuning": {
        "num_global_iterations": 20,
        "num_local_iterations": 20
    },
    "output": {
        "training_set": {
            "sample_size_per_label": -1,
            "samples_to_skip_per_label": 0
        }
    }
}
```

# General information

The tune configuration is similar to the train configuration with some extras. The first extra is that the hyperparameters can be ranges or variables instead of fixed values. Here are the different ways to define a value:

## Constant

A constant is just a straight number which does not changed during tuning. It can be a whole number or a fractional number, depending on what the parameter is expecting. In the above example, '"max_iter": 10000' is a constant value.

## Range

A range consists of a minimum and a maximum value (both inclusive) together with information about how to pick values in between. A range can be for whole numbers or fractional numbers.

A whole number range is specified as an object with the following fields:
*  `min`: The minimum value in the range to randomly sample from (inclusive).
*  `max`: The maximum value in the range to randomly sample from (inclusive).
*  `distribution`: The distribution to sample values. A distribution can either be 'uniform', meaning that all values can be selected with equal probability, or it can be 'log2', meaning that only powers of 2 between the two ranges can be selected (the minimum and maximum must be powers of two in this case) such as 1, 2, 4, 8, 16, and so on. Each power of 2 has an equal probability of being selected.

A fractional number range is specified as an object with the following fields:
*  `min`: The minimum value in the range to randomly sample from (inclusive).
*  `max`: The maximum value in the range to randomly sample from (inclusive).
*  `divisions`: The number of values to select from the range. If 1 is used then only the minimum value can be selected. If 2 is used then only the minimum and maximum values can be selected. If 3 is used then the minimum, maximum, and number exactly in the middle of the range can be selected. The number line between the minimum and maximum is evenly divided into this number of samples with the minimum and maximum being included. All samples are equally likely of being selected.
*  `distribution`: The distribution to sample values. A distribution can either be 'uniform', meaning that all values can be selected with equal probability, or it can be 'log10'. This is used for when you need to sample values between, say, 0.1 and 0.0001 and you want to make sure that 0.01 and 0.001 are sampled. A uniform sample would instead sample 0.0034 and 0.0067 as two numbers between 0.1 and 0.0001. 'log10' distribution is used to sample across powers of 10 so that there will be a variety of amounts of zeros after the decimal point.

## Variable

A variable is a sampled number (such as from a range) which is given a name. This name can then be used as a value elsewhere. This is used in order to reuse the same value in multiple parameters. A special section in the configuration file is used to define variables with their names and ranges. In the above example, 'lbp_radius' and 'lbp_scale' are two variables that are used as values for two LBP featurisers. This means that both featurisers will have the exact same parameters.

# variables

An object of variable names (can consist of letters and underscores) mapping to constants, ranges, or other variables. These variable names can then be used in the `featuriser` and `classifier` sections.

# featuriser

See the `featuriser` section of [Train configuration](train/train-configuration).

# classifier

See the `classifier` section of [Train configuration](train/train-configuration).

# training_set

Specifies the training set dataset. See the `training_set` section of [Train configuration](train/train-configuration).

# evaluation_set

Specifies the evaluation set dataset. See the `training_set` section of [Train configuration](train/train-configuration).

# tuning

Specifies the number of iterations to tune for. `num_global_iterations` is the number of iterations in the global phase whilst `num_local_iterations` is the number of iterations in the local phase.

# output

The tune command will create a train configuration file at the end which can be used as-is by the train command. This part of the configuration is to specify what to put in that configuration file. In particular, you can specify what the `training_set` section of the train configuration can be here. This is useful to tune on a sample of the training set but then train on the full training set.
