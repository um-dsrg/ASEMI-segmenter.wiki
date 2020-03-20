# Description

Evaluate the performance of a trained segmentation model using the intersection-over-union metric.

# Overview diagram

![Evaluate command overview diagram](evaluate.png "Evaluate command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--model_fullfname` | full file name | Full file name (with path) to the model pickle file that was obtained from the train command (\*.pkl). | yes |
| `--preproc_volume_fullfname` | full file name | Full file name (with path) to the preprocessed volume data file (\*.hdf). | yes |
| `--result_data_fullfname` | full file name | Full file name (with path) of the data file to store the preprocessed volume. | yes |
| `--subvolume_dir` | directory | Directory of the subvolume that was labelled. | yes |
| `--label_dirs` | list of directories | Space separated list of directories, each of which represents a label and contains the slices in `subvolume_dir` with the regions that are not part of the label being blacked out. | yes |
| `--results_fullfname` | full file name | Full file name (with path) to the results text file to be created by this command (\*.txt). If left out then results will just be displayed. | no |
| `--checkpoint_fullfname` | full file name | Full file name (with path) to the file that is used to let the command save its progress and continue from where it left off in case of interruption (\*.pkl). If left out then the command will run from beginning to end without saving any checkpoints. | no |
| `--restart_checkpoint` | yes/no | Whether to skip what has already been completed according to the saved checkpoint file or not. | no (default=no) |
| `--log_file_fullfname` | full file name | Full file name (with path) to the file that is used to store a log of what is displayed on screen (\*.txt). If left out then no log is kept. | no |
| `--max_processes` | whole number | Maximum number of parallel processes to use. If left out then the maximum amount of processes is used. | no |
| `--max_batch_memory` | fractional number | Maximum amount of gigabytes (1024^3 bytes) to allow for processing the volume in batches. If left out then the maximum amount of available memory is used. | no |

# Command line example

```shell
python bin/evaluate.py \
    --model_fullfname "model.pkl" \
    --preproc_volume_fullfname "full_volume.hdf" \
    --subvolume_dir "/opt/local/test/subvolume" \
    --label_dirs \
        "/opt/local/test/bones" \
        "/opt/local/test/soft-part" \
        "/opt/local/test/teeth" \
        "/opt/local/test/textiles" \
        "/opt/local/test/vegetal" \
        "/opt/local/test/air" \
    --results_fullfname "results.txt" \
    --max_processes 8 \
    --max_batch_memory 0.1
```

# Stages

| \# | Log message | Description | Checkpointable? |
| ------ | ------ | ------ | ------ |
| 1 | Loading inputs | Load input data, validate it, and initialise the checkpoint and hash function. | no |
| 2 | Hashing subvolume slices | Create hash vectors for each subvolume slice. | no |
| 3 | Constructing labels dataset | Load all the labels from the given dataset. | no |
| 4 | Evaluating | Create the results file and evaluate each slice in the dataset. | yes (each slice) |

# Further information

*  [Evaluation result format](evaluation-result-format)