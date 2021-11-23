When segmenting, the program produces one of the following, depending on
the configuration used:

* A stack of label masks: The output consists of a separate directory for
each label and a separate image for each slice in each directory. The images
are binary masks which can be either:
   * Hard masks: Images consist of black and white pixels only where white
   pixels indicate that the pixel is part of that label.
   * Soft masks: Images consist of greyscale values where the value gives the
   probability that the pixel is part of that label such that the brighter
   the pixel, the more likely it belongs to the label.
* A stack of multi-region of interests: The output consists of a single
directory with a single greyscale image for each slice. The labels are embedded
in the pixel values of the image such that 0 is for unlabelled pixels (not
used), 1 is for the first label, 2 for the second label, and so on.
