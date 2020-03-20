A checkpoint file is a Python pickle file that contains information to be able to skip already finished stages in a command's process in case of a restart due to interruption. The pickle file uses protocol 2 and consists of a dictionary with a structure like the one below:

```python
{
    'command name 1': {
        'checkpoint name 1': 0,
        'checkpoint name 2': 0,
        'checkpoint name 3': 243,
    },
    'command name 2': {
        'checkpoint name 1': 0,
        'checkpoint name 2': 0,
    }
}
```

The structure is two nested dictionaries with the first dictionary having command names as keys (preprocess, train, evaluate, and segment) and the second dictionary having checkpoint names as keys, where checkpoint names are unique names for different stages in a command that are skippable.

The value of the inner dictionary specifies the starting point in an iterative process in the checkpointed stage. For example, if the current stage requires to segment 100 slices and the process gets interrupted at slice 90, then the value associated with the checkpoint in the dictionary will be 91, since that is the next slice to be processed before it was interrupted. When the program is rerun, it will find that the next iteration is 91 and so will skip processing the previous 90 slices.

A checkpoint is used in the following way by the program:
1.  If the current stage has skippable iterations then
    1.  Skip to iteration checkpoints[command][checkpoint_name] (default 0)
    1.  For each remaining iteration
        1. Process iteration.
        1. checkpoints[command][checkpoint_name] += 1
        1. Save checkpoint pickle.
1.  Else
    1.  If checkpoint_name in checkpoint[command] then
        1.  Skip current stage.
    1.  Else
        1.  Process the current stage in the command.
        1.  Save in checkpoint pickle that command was completed.