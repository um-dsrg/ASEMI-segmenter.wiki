This program has 3 main stages: preprocess, train, and segment. The main inputs and outputs of these commands are illustrated in the figure below:

![System overview diagram.](overview.png "System overview diagram.")

The volume to segment is generally available as a sequence of images called slices. These need to be converted into a volume file using the 'preprocess' command. Below is an example of slices taken from a tomograph of a terracotta jar containing a mummified bird.

![From slices to volume.](slices_to_volume.png "From slices to volume.")

Once a volume file is available, a subset of the slices can be copied into a separate directory called a subvolume and these slices be manually segmented for each label. Segmentation consists of blacking out anything that does not form part of the label. There should be a separate directory of slices for each label to segment, eahc of which with a copy of all slices which are blacked out in different places. Below is an example of 3 slices taken from the volume that were manually segmented into terracotta and air (by blacking out what is not part of the label).

![Train command dataset.](training_set.png "Train command dataset.")

The above figure illustrates what a training set looks like for the segmenter to learn what each label looks like using machine learning. This is what is used with the train command. The full volume (preprocessed) is also necessary in order to be able to extract 3D information from the subvolume slices.

Once a segmenter model is trained using the train command, it can then be used to automatically segment the whole volume (preprocessed) by outputting a directory of black and white slices for each label.

![Segmentation of volume.](slices_to_segments.png "Segmentation of volume.")

# Further information

*  [Log files](general/log-files)
*  [Installation instructions](general/installation-instructions)
*  [Checkpoint files](general/checkpoint-files) (technical)
*  [Code glossary](general/code-glossary) (technical)
