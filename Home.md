Documentation is for version 0.71.

ASEMI Segmenter is a program for automatically segmenting different materials in a 3D tomograph such as bones, textiles, air, and so on. It works by learning what each different material looks like from a few manually segmented slices in the volume, followed by automatically applying what was learned from the manually segmented slices on the rest of the volume.

This wiki provides information about the program together with user guides. The program can be either used as a stand alone command line program or as a Python library.

# User guides

For a general introduction to segmentation and how this program works you can see the [general information](general/general-information) page. For instructions on how to install the program you can see the [installation instructions](general/installation-instructions) page.

The following links take you to explanations of the different commands and input formats of the program:

*  [Preprocess command](preprocess/preprocess-command): Preprocess the tomograph volume into a format that can be used by the other commands.
   *  [Volume format](preprocess/volume-format): What this command expects to see as a volume.
   *  [Preprocess configuration](preprocess/preprocess-configuration): How to configure the preprocess command.
*  [Analyse data command](analyse-data/analyse-data-command): Get information about a data set.
   *  [Data analysis result format](analyse-data/data-analysis-result-format): What results consist of.
   *  [Data analysis configuration](analyse-data/data-analysis-configuration): How to configure the data analysis command.
*  [Tune command](tune/tune-command): Search for a train configuration that works on a particular dataset.
   *  [Tune configuration](tune/tune-configuration): How to configure the tune command.
*  [Train command](train/train-command): Train the segmenter using examples of manually labelled slices from the volume.
   *  [Dataset format](train/dataset-format): What this command expects to see in manually labelled slices.
   *  [Train configuration](train/train-configuration): How to configure the train command.
*  [Evaluate command](evaluate/evaluate-command): Evaluate the trained segmenter using manually labelled slices as reference.
   *  [Evaluation result format](evaluate/evaluation-result-format): What the results consist of.
*  [Segment command](segment/segment-command): Segment a volume using a trained segmentation model.
   *  [Segment configuration](segment/segment-configuration): How to configure the segment command.
   *  [Segmented volume format](segment/segmented-volume-format): What the resulting segmentation consists of.

The following links conern all commands:

*  [Log files](general/log-files): How commands keep a log of their activity in a text file.

# Technical documentation

*  [Checkpoint files](general/checkpoint-files): How commands can continue from where they left off in case of interruption.
*  [Preprocessed volume format](preprocess/preprocessed-volume-format): What the resulting output file consists of.
*  [Training set file format](train/training-set-file-format): The intermediate file containing information for training the segmenter model.
*  [Trained model format](train/trained-model-format): What the resulting output model file consists of.
*  [Features table file format](tune/features-table-file-format): What the feature cache table consists of.

# About the program

The Automated SEgmentation of Microtomography Imaging (ASEMI) project is a collaborative research project between the [University of Malta](https://www.um.edu.mt/) and the [European Synchrotron Radiation Facility](http://www.esrf.eu/) (ESRF). The project has [received funding](https://attract-eu.com/selected-projects/automated-segmentation-of-microtomography-imaging-asemi/) from the ATTRACT project funded by the EC under Grant Agreement 777222.
