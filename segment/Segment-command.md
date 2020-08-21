# Description

Segment a volume using a train segmentation model.

# Overview diagram

![Segment command overview diagram](segment.png "Segment command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--segmenter_fullfname` | full file name | Full file name (with path) to the model pickle file that was obtained from the train command (\*.pkl). | yes |
| `--preproc_volume_fullfname` | full file name | Full file name (with path) to the preprocessed volume data file (\*.hdf). | yes |
| `--config_fullfname` | full file name | Full path to configuration file specifying how to segment the volume (\*.json). | yes |
| `--results_dir` | directory | Directory to contain results which will consist of a directory for each label. | yes |
| `--label_names_fullfname` | full file name | Full path to text file to create with names of labels (*.txt). If left out then no file will be created. | no |
| `--slice_indexes` | space separated numbers | The individual slice indexes (1-based) to segment in the volume. If this is used then `--slice_range` cannot be used. | no |
| `--slice_range` | two space separated numbers | The range of slice indexes (1-based) to segment in the volume (both inclusive). If this is used then `--slice_indexes` cannot be used. | no |
| `--checkpoint_fullfname` | full file name | Full path to file that is used to let the process save its progress and continue from where it left off in case of interruption (\*.json). If left out then the process will run from beginning to end without saving any checkpoints. | no |
| `--checkpoint_namespace` | string | Unique name for the group of checkpoints used by this command. | no |
| `--reset_checkpoint` | yes/no | Whether to clear the checkpoints about this command from the checkpoint file and start afresh or not (default is no). | no |
| `--log_file_fullfname` | full file name | Full path to file that is used to store a log of what is displayed on screen (\*.txt). | no |
| `--max_processes_featuriser` | whole number | Maximum number of parallel processes to use concurrently whilst featurising (-1 to use maximum, default). | no |
| `--max_processes_classifier` | whole number | Maximum number of parallel processes to use concurrently whilst classifying (-1 to use maximum, default). | no |
| `--max_batch_memory` | fractional number | Maximum amount of GB to allow for processing the volume in batches (-1 to use maximum, default). | no |
| `--num_simultaneous_slices` | whole number | The number of adjacent slices to process together (default is 1). | no |
| `--use_gpu` | yes/no | Whether to use the GPU for computing features (default is no). | no |
| `--print_output` | yes/no | Whether to output to the screen (default is yes). | no |
| `--debug_mode` | yes/no | Whether to give full error messages (default is no). | no |

# Command line example

```shell
python ASEMI-segmenter/Python/asemi_segmenter/bin/segment.py \
    --segmenter_fullfname "output/train/segmenter.pkl" \
    --preproc_volume_fullfname "output/preprocess/volume.hdf" \
    --config_fullfname "configs/segment_config.json" \
    --results_dir "output/segment" \
    --label_names_fullfname "output/segment/labels.txt" \
    --checkpoint_fullfname "output/checkpoint.json" \
    --log_file_fullfname "output/log.txt" \
    --max_processes_featuriser 4 \
    --max_processes_classifier 4 \
    --max_batch_memory 1.0 \
    --num_simultaneous_slices 6 \
    --use_gpu "no"
```

# Stages

| \# | Log message | Description |
| ------ | ------ | ------ |
| 1 | Loading data | Load input data, validate it, and initialise the checkpoint. |
| 2 | Segmenting | Segment each slice in the preprocessed volume or the specified slices if given. |

# Checkpoints

| \# | Checkpoint name | In stage | Description |
| ------ | ------ | ------ | ------ |
| 1 | segment | 2 | All slices were segmented. |
| 2 | segment_prog | 2 | The number of slices which were segmented. |
| 3 | overall | 2 | The process has been completed and does not need to be repeated.  |

# Further information

*  [Segment configuration](segment/segment-configuration)
*  [Segmented volume format](segment/segmented-volume-format)
