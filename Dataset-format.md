In order to train a segmenter, you need to provide it with a dataset
of manually segmented slices from the volume. This consists of several
directories of images as follows:

* Subvolume directory: This is a directory that contains a subset of the
  images in the full volume. These should be selected in such a way that all
  labels are covered among at least one of the subvolume slices. The more
  diversity among the slices, the better. The file names of these slices are
  not important as the corresponding slice in the full volume will be found
  based on the content of the image (using a hash function).
* Label directory: This is a directory that represents a particular label
  to be segmented. There will be as many of these directories as there are
  labels and there cannot be more than 254 labels in total. Each of these
  directories contains all the images in the subvolume directory, but with any
  part of the image that does not form part of the label being blacked out. The
  images only need to act as a binary mask, that is, the darkest shade of grey
  is only used for the parts of the image that do not form part of the label
  whilst all other shades of grey are used for parts of the image that do form
  part. These shades of grey need not correspond to any shades in the original
  subvolume image and it is even possible to use pure blacks and whites only
  (white being used for the parts of the image that form part of the label).
