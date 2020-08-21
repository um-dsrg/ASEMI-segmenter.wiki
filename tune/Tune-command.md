# Description

Search for a train configuration that works well on a given dataset. Finding the right hyperparameters to use for training a segmenter is not easy and this command was created to assist with that.

The way this works is by repeatedly trying different configuration values, creating a segmenter model using those values, training the segmenter on a given training dataset, testing the trained segmenter on a given evaluation dataset, and recording the performance of the segmenter on the evaluation dataset. After a number of iterations, the values that resulted in the best performing segmenter are saved for use by the train command. Performance is measured as the global accuracy of the predicted segmentations.

The search consists of two phases: A global phase and a local phase.
*  The global phase samples completely random hyperparameter values. This is repeated for a number of iterations and each time a completely unique hyperparameter set is selected. If the program is unable to find a new hyperparameter set after a fixed amount of seconds then this phase ends at that point.
*  The local phase comes after the global phase and this will take the best hyperparameter set found up to now (from both those found in the global and local phase) and randomly changes a single value. This is to fine tune the hyperparameter set. Again, this is repeated for a number of iterations or if a new hyperparameter set is not found within a fixed amount of seconds.

# Overview diagram

![Tune command overview diagram](tune.png "Tune command overview diagram.")

# Command arguments

| Argument | Type | Description | Required? |
| ------ | ------ | ------ | ------ |
| `--preproc_volume_fullfname` | full file name | Full path to preprocessed volume data file (\*.hdf). | yes |
| `--train_subvolume_dir` | directory | Directory of train subvolume that was labelled. | yes |
| `--train_label_dirs` | list of directories | Directories of labels containing the slices in `train_subvolume_dir` with unlabelled regions blacked out. | yes |
| `--eval_subvolume_dir` | directory | Directory of eval subvolume that was labelled. | yes |
| `--eval_label_dirs` | list of directories | Directories of labels containing the slices in `eval_subvolume_dir` with unlabelled regions blacked out. | yes |
| `--config_fullfname` | full file name | Full path to configuration file specifying how to extract features and classify them (\*.json). | yes |
| `--search_results_fullfname` | full file name | Full path to result text file containing all the configurations tested by this process (\*.txt). | yes |
| `--best_result_fullfname` | full file name | Full path to result JSON file containing the best configuration found by this process (\*.json). | yes |
| `--parameter_selection_timeout` | whole number | The next set of parameters to try are randomly generated until a new set is found. This is the number of seconds to allow the command to randomly generate parameters before it times out and ends the search. | yes |
| `--use_features_table` | yes/no | Whether to use a lookup table for storing precomputed features to speed up thie process (default is no). | no |
| `--features_table_fullfname` | yes/no | Full path to HDF file to store precomputed features to speed up this process (\*.hdf). Used on both training and evaluation sets but only if they are sampled (sample_size_per_label is not -1). If left out, then features will be kept in memory. | yes |
| `--train_sample_seed` | whole number | Seed for the random number generator which samples training voxels. If left out then the random number generator will be non-deterministic. | no |
| `--eval_sample_seed` | whole number | Seed for the random number generator which samples evaluation voxels. If left out then the random number generator will be non-deterministic. | no |
| `--parameter_selection_seed` | whole number | Seed for the random number generator which samples parameters. If left out then the random number generator will be non-deterministic. | no |
| `--checkpoint_fullfname` | full file name | Full path to file that is used to let the process save its progress and continue from where it left off in case of interruption (\*.json). If left out then the process will run from beginning to end without saving any checkpoints. | no |
| `--checkpoint_namespace` | string | Unique name for the group of checkpoints used by this command. | no |
| `--reset_checkpoint` | yes/no | Whether to clear the checkpoints about this command from the checkpoint file and start afresh or not (default is no). | no |
| `--log_file_fullfname` | full file name | Full path to file that is used to store a log of what is displayed on screen (\*.txt). | no |
| `--max_processes_featuriser` | whole number | Maximum number of parallel processes to use concurrently whilst featurising (-1 to use maximum, default). | no |
| `--max_processes_classifier` | whole number | Maximum number of parallel processes to use concurrently whilst classifying (-1 to use maximum, default). | no |
| `--max_batch_memory` | fractional number | Maximum amount of GB to allow for processing the volume in batches (-1 to use maximum, default). | no |
| `--use_gpu` | yes/no | Whether to use the GPU for computing features (default is no). | no |
| `--print_output` | yes/no | Whether to output to the screen (default is yes). | no |
| `--debug_mode` | yes/no | Whether to give full error messages (default is no). | no |

# Command line example

```shell
python ASEMI-segmenter/Python/asemi_segmenter/bin/tune.py \
    --preproc_volume_fullfname "output/preprocess/volume.hdf" \
    --train_subvolume_dir "training_set/subvolume" \
    --train_label_dirs \
        "training_set/labels/air" \
        "training_set/labels/tissues" \
        "training_set/labels/bones" \
    --eval_subvolume_dir "validation_set/subvolume" \
    --eval_label_dirs \
        "validation_set/labels/air" \
        "validation_set/labels/tissues" \
        "validation_set/labels/bones" \
    --config_fullfname "configs/tune_config.json" \
    --search_results_fullfname "output/tune/results.txt" \
    --best_result_fullfname "output/tune/best_result.json" \
    --parameter_selection_timeout 2 \
    --use_features_table "yes" \
    --features_table_fullfname "output/tune/features.hdf" \
    --train_sample_seed 0 \
    --eval_sample_seed 0 \
    --parameter_selection_seed 0 \
    --checkpoint_fullfname "output/checkpoint.json" \
    --log_file_fullfname "output/log.txt" \
    --max_processes_featuriser 4 \
    --max_processes_classifier 4 \
    --max_batch_memory 1.0 \
    --use_gpu "no"
```

# Stages

| \# | Log message | Description |
| ------ | ------ | ------ |
| 1 | Loading data | Load input data, validate it, and initialise the checkpoint and hash function. |
| 2 | Hashing subvolume slices | Create hash vectors for each slice in the subvolume. |
| 3 | Hashing Evaluation subvolume slices | Create hash vectors for each slice in the subvolume. |
| 4 | Constructing labels dataset | Load the labels of all the slices in the training and evaluation set into memory. |
| 5 | Tuning | Tuning the hyperparameters of the segmenter. |
| 6 | Saving best config | Saving the best hyperparameters found. |

# Checkpoints

| \# | Checkpoint name | In stage | Description |
| ------ | ------ | ------ | ------ |
| 1 | create_results_file | 5 | Empty results file has been created. |
| 2 | create_features_table | 5 | Empty features table has been created. |
| 3 | global_tune | 5 | Global tuning has been completed. |
| 4 | global_tune_prog | 5 | The number of iterations completed in global tuning. |
| 5 | local_tune | 5 | Local tuning has been completed. |
| 6 | local_tune_prog | 5 | The number of iterations completed in local tuning. |
| 7 | overall | - | The process has been completed and does not need to be repeated. |

# Further information

*  [Features table file format](tune/features-table-file-format) (technical)
*  [Tune configuration](tune/tune-configuration)
