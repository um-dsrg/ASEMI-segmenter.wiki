The analyse data command is made to be compatible with the train command's dataset specification. This is achieved using a configuration file which specifies how to select a subset of pixels from a subvolume. Here is an example of a data analysis configuration:

```json
{
    "dataset": {
        "sample_size_per_label": 50,
        "samples_to_skip_per_label": 0
    }
}
```

See the training_set section of [Train configuration](train/train-configuration) for more information.
