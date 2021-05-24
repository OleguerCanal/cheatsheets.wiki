### Model
1. SCP the model from shared memory to `projects/thesis_results/trained_models/`

`scp_easf`

2. Check the file `analysis/analyse_model.py` to create either a `metrics summary` or `trajectory log`

3. Run `analysis/box_plot.py` selecting the summary files to include to create the box plot.

### Logs

1. Copy the tensorboard logs:

`copylogsf`


### Pos reacher env

`SuccessorFeatures/plots.py`