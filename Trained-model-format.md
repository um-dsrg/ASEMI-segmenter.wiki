Once the segmenter model is trained, a file is saved that can be used for
segmenting volumes (although it is not recommended to use a trained model
on a different model from the one from which the training subvolume was
extracted). This saved model is a Python pickle which contains information
about the sklearn trained model, the label names, and the training
configuration. The pickle file uses protocol 2 and consists of a dictionary
with a structure like the one below:

```python
{
    'sklearn_model': The trained sklearn classifier model,
    'labels': [ 'label1', 'label2' ],
    'config': Train configuration dictionary
}
```

The order of the labels is sorted and the index of each label is the same
as the output of the sklearn model when using the 'predict' method.
