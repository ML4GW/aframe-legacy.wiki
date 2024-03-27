# Update March 27th, 2024: Re-analysis

After discovering the PSD calculation and validation bugs, new training runs were launched with seeds 21, 168, 336, 672, 1344, 2688, 5376, 10752, and 21504. These models can be found on LHO in `/home/william.benoit/aframe/methods-paper-reseeded-{seed}/`. The model in `/home/william.benoit/aframe/methods-paper-reseeded-10752/` was used for all further analyses.

For testing all of these runs, the data on LHO in `/home/ethan.marx/aframe/methods-paper-data/` was used. This data was generated with `global_seed` set to 42.

For the longevity analysis, the data on LHO in `/home/ethan.marx/aframe/methods-paper-intervals` was used. The inference outputs are on LHO in `/home/william.benoit/aframe/methods-paper-10752-intervals`.

For the inference rate analysis, the data on LLO in `/home/william.benoit/aframe/methods-paper-two-month-dataset` was used. The inference outputs are on LLO in `/home/william.benoit/aframe/methods-paper-10752-inference-rates`.

The zero-lag analysis was run using data from `/home/ethan.marx/aframe/methods-paper-data/` on LHO. The outputs of this run are on LHO in `/home/william.benoit/aframe/methods-paper-10752-zero-lag`.


# Analyses for `aframe` Methods Paper

Note: all of these analyses should be launched from the [`paper`](https://github.com/ML4GW/aframe/tree/paper) branch. 

~~**TODO**: Does this need to be rebased on main before we launch?~~ Done

### **Task 1**
COMPLETE

* A full end to end run of the pipeline. 
* This will be used to create performance plot comparing w/ MF pipelines


```
global_seed: 42
cluster: LHO dgx1
datadir: /home/ethan.marx/aframe/methods-paper-data/
rundir: /home/ethan.marx/aframe/methods-paper-main-run/
```

### **Task 2** 
COMPLETE
* Another end to end run, only difference being the [`global_seed`](https://github.com/ML4GW/aframe/blob/main/projects/sandbox/pyproject.toml#L22) set in the config. 
* Will be used to illustrate robustness/reproducibility of pipeline w.r.t seeding

```
global_seed: 84
cluster: LHO dgx1
datadir: /home/ethan.marx/aframe/methods-paper-data/
rundir: /home/ethan.marx/aframe/methods-paper-main-run-reseeded/
```

### **Task 3**
COMPLETE
* Launched via `pinto run` inside the [`longevity`](https://github.com/ML4GW/aframe/tree/paper/projects/longevity) project.
* This will:
    1. Create testing and training datasets at various intervals throughout the run
    2. Train and evaluate a new model at each interval 
    3. Evaluate model from Task **1** above on interval testing set

* IMPORTANT: Ensure that the [`original_model_repo_dir`](https://github.com/ML4GW/aframe/blob/paper/projects/longevity/pyproject.toml#L138) configuration variable for the inference job points to the `model_repo` produced by the training run of [Task 1](Task-1) above.

```
cluster: LHO
rundir/datadir: /home/ethan.marx/aframe/methods-paper-intervals
```


### **Task 4**
COMPLETE

TODO: ~review and merge https://github.com/ML4GW/aframe/pull/435~ Done
* Using model from [Task 1](#Task-1), re-run inference changing only the `inference_sampling_rate` parameter

```
global seed: 42
cluster: LLO
datadir: /home/william.benoit/aframe/methods-paper-two-month-dataset
rundir: /home/william.benoit/aframe/methods-paper-inference-rates
```

### **Task 5**
TODO: Train and Test using MDC prior and testing set

```
global_seed:
cluster: 
datadir: 
rundir: 
```

### **Task 6**
COMPLETE
Launch run with median hyperparameters

```
global_seed: 42
cluster: LHO
datadir: /home/ethan.marx/aframe/methods-paper-data/
rundir: /home/william.benoit/aframe/methods-paper-median-run/
```

### **Task 7**
Launch run with worst non-nan hyperparameters

```
global_seed:
cluster: 
datadir: 
rundir: 
```