A volume is provided as separate slice images which need to be preprocessed into a single HDF file in order to be usable for training and segmentation. The HDF file consists of the following structure:

*  attribute 'config': JSON encoding of the preprocess configuration that was used for the preprocessing command.
*  group 'volume': Group containing the volume at different scales.
   *  dataset(dtype=np.uint16, chunks=None) 'scale_0': Volume at scale 0 (full size).
      * attribute 'scale': The scale of the volume as an integer (0).
   *  dataset(dtype=np.uint16, chunks=None) 'scale_1': Volume at scale 1 (half size).
      * attribute 'scale': The scale of the volume as an integer (1).
   *  dataset(dtype=np.uint16, chunks=None) 'scale_2': Volume at scale 2 (quarter size).
      * attribute 'scale': The scale of the volume as an integer (2).
   *  ... and so on until 'scale_n' where 'n' is the number of downsamples specified in the preprocess configuration.
*  dataset(dtype=np.float32, chunks=None) 'hashes': A matrix of hash vectors for every slice in the full sized volume. Has as many rows as the depth of the volume and as many columns as the hash size specified in preprocess configuration.