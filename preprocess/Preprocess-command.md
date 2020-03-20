# Description

Preprocess a directory of slice images into a single volume file that can be used by the other commands.

# Overview diagram

![Preprocess command overview diagram](preprocess.png "Preprocess command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--volume_dir` | directory | Directory of full volume of image slices. | yes |
| `--config_fullfname` | full file name | Full file name (with path) to the configuration file specifying how to preprocess the volume (\*.json). | yes |
| `--result_data_fullfname` | full file name | Full file name (with path) of the data file to store the preprocessed volume. | yes |
| `--checkpoint_fullfname` | full file name | Full file name (with path) to the file that is used to let the command save its progress and continue from where it left off in case of interruption (\*.pkl). If left out then the command will run from beginning to end without saving any checkpoints. | no |
| `--restart_checkpoint` | yes/no | Whether to skip what has already been completed according to the saved checkpoint file or not. | no (default=no) |
| `--log_file_fullfname` | full file name | Full file name (with path) to the file that is used to store a log of what is displayed on screen (\*.txt). If left out then no log is kept. | no |
| `--max_processes` | whole number | Maximum number of parallel processes to use. If left out then the maximum amount of processes is used. | no |
| `--max_batch_memory` | fractional number | Maximum amount of gigabytes (1024^3 bytes) to allow for processing the volume in batches. If left out then the maximum amount of available memory is used. | no |

# Command line example

```shell
python bin/preprocess.py \
    --volume_dir "/opt/local/volume" \
    --config_fullfname "preprocess_config.json" \
    --result_data_fullfname "full_volume.hdf" \
    --checkpoint_fullfname "checkpoint.pkl" \
    --log_file_fullfname "log.txt" \
    --max_processes 8 \
    --max_batch_memory 0.1
```

# Stages

| \# | Log message | Description | Checkpointable? |
| ------ | ------ | ------ | ------ |
| 1 | Loading inputs | Load input data, validate it, and initialise the checkpoint and hash function. | no |
| 2 | Creating empty data file | Create an empty HDF file (empty in terms of data, not bytes) to reserve the disk space needed be able to store the preprocessed volume. | yes |
| 3 | Dumping slices into data file | Create a copy of the original volume slices. | yes |
| 4 | Downscaling volume | Create all the resized versions of the original volume. | yes (each downscale) |
| 5 | Hashing volume slices | Create hash vectors for each slice in the original volume. | yes |

# Further information

*  [Volume format](volume-format)
*  [Preprocess configuration](preprocess-configuration)
*  [Preprocessed volume format](preprocessed-volume-format) (technical)