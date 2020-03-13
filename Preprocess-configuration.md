Preprocessing performs 3 functions: turning a stack of images into a 3D array, downscaling the array by half for a number of times, and producing a hash of each slice for searching. Producing the full sized 3D array is not configurable but the other functions are. Configuration consists of either a JSON file or a Python dictionary. Here is an example of a preprocess configuration:

```json
{
    "num_downsamples": 5,
    "downsample_filter": {
            "type": "gaussian",
            "params": {
                    "sigma": 1.4142135623730951
                }
        },
    "hash_function": {
            "type": "random_indexing",
            "params": {
                    "hash_size": 10
                }
        }
}
```

# num_downsamples

This is the number of times to downsample the volume by half, with each intermediate downsample being kept. For example, if your volume is 16x16x16 and `num_downsamples` is 2 then you would end up with 3 versions of the volume:
*  The original 16x16x16 array (scale 0)
*  The half sized 8x8x8 array (scale 1)
*  The quarter sized 4x4x4 array (scale 2)
All of these arrays are stored in the preprocessed volume file. If a side of a volume is not even, then the half of that side is rounded up. For example, if a volume is 7x6x9 then half the volume will be 4x3x5.

# downsample_filter

Resizing an image to half its size is not simply a matter of dropping every second pixel. The image needs to first be filtered so that each pixel is replaced by an average of the pixels around it. That way, after dropping every second pixel, the resulting will still have some information about the missing pixels. The same goes for 3D volumes. It is possible to say how the averaging is to be carried out in this configuration option by choosing a filter and setting its parameters. The following are the available filters:

| type | description | parameters |
| ------ | ------ | ------ |
| `gaussian` | Average calculated using a Gaussian distribution for weighting. | `sigma` is a floating point number controlling how wide the Gaussian bell curve should be. The wider it is, the more neighbouring voxels are averaged together which makes the whole process slower. |
| null | No filtering, just decimation. | None. |

# hash_function

The hash function is used to convert a whole image into an array consisting of a handful of numbers called a hash. Given two images, you can check how similar the two image are but comparing the numbers of their hashes. This allows one to find the most similar slice in a volume to a given query image by representing all the slices as hashes that can fit in memory and comparing the hash of the query image to the hashes in memory, which is fast. The comparison is made using Manhattan distance. It is possible to say what hash function to use in this configuration option by choosing a hash function and setting its parameters. The following are the available filters:

| type | description | parameters |
| ------ | ------ | ------ |
| `random_indexing` | Random indexing consists of flattening the image into a 1D vector which is then multiplied by a matrix, the result of which would be the hash. The matrix would be mostly zeros with a few 1s and -1s. | `hash_size` is an integer controlling the size of the hash vector. Larger hashes are more likely to work well but also require more memory and more time to compare vectors. |