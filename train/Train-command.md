# Description

Train a new segmentation model.

# Overview diagram

![Train command overview diagram](train.png "Train command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--preproc_volume_fullfname` | full file name | Full file name (with path) to the preprocessed volume data file (\*.hdf). | yes |
| `--subvolume_dir` | directory | Directory of the subvolume that was labelled. | yes |
| `--label_dirs` | list of directories | Space separated list of directories, each of which represents a label and contains the slices in `subvolume_dir` with the regions that are not part of the label being blacked out. | yes |
| `--config_fullfname` | full file name | Full file name (with path) to the configuration file specifying how to extract features and classify them (\*.json). | yes |
| `--result_data_fullfname` | full file name | Full file name (with path) to the model pickle file to be created by this command (\*.pkl). | yes |
| `--trainingset_file_fullfname` | full file name | Full file name (with path) to the file that is used to store the training set (\*.hdf). Note that if this is left out then the whole training set is built in memory and the command cannot be checkpointed. | no |
| `--checkpoint_fullfname` | full file name | Full file name (with path) to the file that is used to let the command save its progress and continue from where it left off in case of interruption (\*.pkl). If left out then the command will run from beginning to end without saving any checkpoints. | no |
| `--restart_checkpoint` | yes/no | Whether to skip what has already been completed according to the saved checkpoint file or not. | no (default=no) |
| `--log_file_fullfname` | full file name | Full file name (with path) to the file that is used to store a log of what is displayed on screen (\*.txt). If left out then no log is kept. | no |
| `--max_processes` | whole number | Maximum number of parallel processes to use. If left out then the maximum amount of processes is used. | no |
| `--max_batch_memory` | fractional number | Maximum amount of gigabytes (1024^3 bytes) to allow for processing the volume in batches. If left out then the maximum amount of available memory is used. | no |

# Command line example

```shell
python bin/train.py \
    --preproc_volume_fullfname "full_volume.hdf" \
    --subvolume_dir "/opt/local/train/subvolume" \
    --label_dirs \
        "/opt/local/train/bones" \
        "/opt/local/train/soft-part" \
        "/opt/local/train/teeth" \
        "/opt/local/train/textiles" \
        "/opt/local/train/vegetal" \
        "/opt/local/train/air" \
    --config_fullfname "train_config.json" \
    --result_model_fullfname "model.pkl" \
    --trainingset_file_fullfname "training_set.hdf" \
    --checkpoint_fullfname "checkpoint.pkl" \
    --log_file_fullfname "log.txt" \
    --max_processes 8 \
    --max_batch_memory 0.1
```

# Stages

| \# | Log message | Description | Checkpointable? |
| ------ | ------ | ------ | ------ |
| 1 | Loading inputs | Load input data, validate it, and initialise the checkpoint and hash function. | no |
| 2 | Reserving training set space | Create an empty HDF file (empty in terms of data, not bytes) to reserve the disk space needed be able to store the preprocessed volume (or, if `trainingset_file_fullfname` was not set, reserve memory space). | yes if `trainingset_file_fullfname` is included |
| 3 | Hashing subvolume slices | Create hash vectors for each slice in the subvolume. | no |
| 4 | Constructing training set | Create an intermediate training set HDF file or arrays in memory. | yes (each iteration), if `trainingset_file_fullfname` is included |
| 5 | Training segmenter | Train the segmentation model. | no |
| 6 | Saving model | Save the segmentation model. | no |

# Further information

*  [Dataset format](dataset-format)
*  [Train configuration](train-configuration)
*  [Training set file format](training-set-file-format) (technical)
*  [Trained model format](trained-model-format) (technical)