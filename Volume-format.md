A tomograph is a stack of images which when put together form a 3D volume. ASEMI Segmenter takes these images and preprocesses them into an HDF5 file, which is a file format for storing large multidimensional arrays.

The images are expected to meet the following requirements:
*  The images must all be in the same directory.
*  The images must all have the same width and height.
*  The images must all be greyscale images (single channel), preferably 16-bit.
*  The file names of the images must be in such a way that, when sorted by name in alphabetical order, the images will be in the correct order to form the volume.
*  The images can have one of the following file name extensions:
   *  .png
   *  .tiff/.tif
   *  .jp2
