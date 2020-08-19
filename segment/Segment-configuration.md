Segmenting involves identifying a label for each label in a volume or set of slices. A configuration file can be used to specify how this is to be indictated. See [Segmented volume format](segment/segmented-volume-format) for an explanation of the different output formats.

Here is an example of a segment configuration:

```json
{
    "soft_segmentation": false,
    "as_masks": true,
    "image_extension": "tiff",
    "bits": 8
}
```

# soft_segmentation

Can only be true when `as_masks` is true. It controls whether to output masks that are soft or hard.

# as_masks

Whether to output masks or multi-region of interest images.

# image_extension

The image extension to use. Can be png, tiff, or tif.

# bits

The number of bits per pixel to use in the images. Can be 8 or 16.
