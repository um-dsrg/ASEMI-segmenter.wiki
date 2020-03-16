ASEMI Segmenter is a program for automatically segmenting different materials in a 3D tomograph such as bones, textiles, air, and so on. It works by learning what each different material looks like from a few manually segmented slices in the volume, followed by automatically applying what was learned from the manually segmented slices on the rest of the volume.

This wiki provides information about the program together with user guides. The program can be either used as a stand alone command line program or as a Python library.

# User guides

The following links take you to explanations of the different commands and input formats of the program:

*  [The basics](the-basics): General introduction to segmentation and how this program works.
   *  [Checkpoint files](checkpoint-files): How commands can continue from where they left off in case of interruption.
   *  [Log files](log-files): How commands keep a log of their activity in a text file.
*  [Preprocess command](preprocess-command): Preprocess the tomograph volume into a format that can be used by the other commands.
   *  [Volume format](volume-format): What this command expects to see as a volume.
   *  [Preprocess configuration](preprocess-configuration): How to configure the preprocess command.
   *  [Preprocessed volume format](preprocessed-volume-format): What the resulting output file consists of.
*  [Train command](train-command): Train the segmenter using examples of manually labelled slices from the volume.
   *  [Dataset format](dataset-format): What this command expects to see in manually labelled slices.
   *  [Train configuration](train-configuration): How to configure the train command.
   *  [Trained model format](trained-model-format): What the resulting output model file consists of.
*  [Evaluate command](evaluate-command): Evaluate the trained segmenter using manually labelled slices as reference.
   *  [Evaluation result format](evaluation-result-format): What the results consist of.
*  [Segment command](segment-command): Segment a volume using a trained segmentation model.
   *  [Segmented volume format](segmented-volume-format): What the resulting segmentation consists of.

# About the program

The Automated SEgmentation of Microtomography Imaging (ASEMI) project is a collaborative research project between the [University of Malta](https://www.um.edu.mt/) and the [European Synchrotron Radiation Facility](http://www.esrf.eu/) (ESRF). The project has [received funding](https://attract-eu.com/selected-projects/automated-segmentation-of-microtomography-imaging-asemi/) from the ATTRACT project funded by the EC under Grant Agreement 777222.
