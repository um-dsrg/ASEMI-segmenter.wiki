# Description

Segment a volume using a train segmentation model.

# Overview diagram

![Segment command overview diagram](segment.png "Segment command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--model_fullfname` | full file name | Full file name (with path) to the model pickle file that was obtained from the train command (\*.pkl). | yes |
| `--preproc_volume_fullfname` | full file name | Full file name (with path) to the preprocessed volume data file (\*.hdf). | yes |
| `--soft_segmentation` | yes/no | Whether to output greyscale images as segmented slices showing a probability of each voxel belonging to the label (default) or to output a pure binary mask (darkest value meaning 'not part of label' and brightest being 'part of label'). | no (default=yes) |
| `--results_dir` | directory | Directory to contain results which will consist of a directory for each label. | yes |
| `--checkpoint_fullfname` | full file name | Full file name (with path) to the file that is used to let the command save its progress and continue from where it left off in case of interruption (\*.pkl). If left out then the command will run from beginning to end without saving any checkpoints. | no |
| `--restart_checkpoint` | yes/no | Whether to skip what has already been completed according to the saved checkpoint file or not. | no (default=no) |
| `--log_file_fullfname` | full file name | Full file name (with path) to the file that is used to store a log of what is displayed on screen (\*.txt). If left out then no log is kept. | no |
| `--max_processes` | whole number | Maximum number of parallel processes to use. If left out then the maximum amount of processes is used. | no |
| `--max_batch_memory` | fractional number | Maximum amount of gigabytes (1024^3 bytes) to allow for processing the volume in batches. If left out then the maximum amount of available memory is used. | no |

# Command line example

```shell
python bin/segment.py \
    --model_fullfname "model.pkl" \
    --preproc_volume_fullfname "full_volume.hdf" \
    --results_dir "segmentation" \
    --checkpoint_fullfname "checkpoint.pkl" \
    --log_file_fullfname "log.txt" \
    --max_processes 8 \
    --max_batch_memory 0.1
```

# Stages

| \# | Log message | Description | Checkpointable? |
| ------ | ------ | ------ | ------ |
| 1 | Loading inputs | Load input data, validate it, and initialise the checkpoint. | no |
| 2 | Segmenting | Segment each slice in the preprocessed volume. | yes (each iteration) |

# Further information

*  [Segmented volume format](segmented-volume-format)