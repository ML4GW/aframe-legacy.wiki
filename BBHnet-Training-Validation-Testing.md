# Primarily Addressing [#27](../issues/27)

## Summary

- The current O3 Replay segment pipelines are using for benchmarking: [1262304000, 1265760000] 

- If I recall correctly, we proposed to use the prior month for algorithm 'development:' ~ [1258848000, 1262304000] 
- By 'development', I mean training and validation. Eric brought up a good point that the O3 Replay should be left alone in the training + validation process. We ultimately wan't to use this as our testing set to benchmark against other pipelines. 

## First pass at training the model

The goal here is to get a model that converges. Once the workflow is built and we have a functioning model,
ironing out the details and testing new ideas will be much faster. Get it working, then get it working right.


### Glitches

* **Training**: We decided to gather glitches from the first 2 days (for ease, Im referring to a 'day' as 100,000 seconds) of this development segment: [1258848000, 1259048000] 

* **Validation**: We decided to gather glitches from the 3rd day in this segment: [1259048000, 1259148000] 
* To Do 
   * Decide SNR threshold to use
   *  Determine how many glitches are in these segments at given SNR thresh
   *  Adjust lengths of segments to ensure we gather enough glitches

### Background
* **Training**: Alec mentioned starting with ~10,0000 seconds of background. Maybe we use the first 10,000 seconds of the first day: [1258848000, 1258858000] 

* **Validation**: Maybe we use the first 10,000 seconds of the 3rd day [1259048000, 1259058000] 

### Signals
* **Training**: We will be injecting into the segment of background used for training [1258848000, 1258858000] 

* **Validation**:  We will be injecting into the segment of background used for validation [1259048000, 1259058000

### To Do

#### Short Term
1. Decide the relative fraction of glitches, background, signals in both training and validation sets.
   * For training, I propose (20, 40, 40). Open for discussion
   * For validation .... ?
2. Decide what validation metric to use
   * To get going quickly, we can simply start with whatever loss function we use for training (e.g. BCE)

####
Long Term
1. Think about a possible training + retraining scheme/ cadence. 

