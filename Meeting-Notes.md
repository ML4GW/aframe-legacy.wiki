# BBHNet weekly sync meeting notes
Documenting progress and issues from each week and planning tasks for the following week

### Quick reference
#### 2023
[03/02/2023](#03-02-2023)

[03/09/2023](#03-09-2023)

[03/16/2023](#03-16-2023)

[03/23/2023](#03-23-2023)

# Full Notes
## 03-23-2023
### Summary of last week's activities
Will ran another hyperparameter sweep successfully, produced roughly 2x SV compared to original parameters.
- Still well short of SV from existing pipelines, but planned training augmentations should help to improve performance
- Would like to compare to other BBH paper, but need to evaluate against their mass distribution, which is U(7, 50)
- HP search showed that even our best models will perform worse than random guessing according to validation AUROC. This is because we evaluate on a lot of SNR events we don't expect to be able to recover. We should start doing SNR rejection on at least our validation waveform dataset, if not our training waveform dataset as well.

Alec working on finishing distributed inference PR.
- Have implementation working, required reimplementing dataloading to get true asynchronous behavior
- Ran with 8 GPUs, saw linear 4x improvement over 2 GPU throughput (1h20m down to 20m for 8-10 days worth of background)
- Writing tests to verify everything is correct
- Trying to run with Will's best performing HP search model to verify that the predictions come out sane, but having trouble getting condor jobs scheduled at LHO. Will re-run at LLO
- Ethan made a [PR to this branch](https://github.com/alecgunny/BBHNet/pull/5) to pull testing segments during background generation that Alec needs to merge. Then with tests this PR should be done.

Noted discrepancy in how pipelines report their performance in the catalog paper: real events are reported with the FAR for the corresponding decision statistic, but VTs are calculated using the threshold `p_astro > 0.5`, for which a corresponding FAR is not provided. Ethan thinks he can re-run the pipeline VT estimates using FAR thresholds to get a better comparison with our pipeline.

### Plans for next week
- Fix waveform data used during validation to get more meaningful estimate of performance
- Re-compute pipeline VT estimates using FAR thresholds
- Implement SNR scheduling and injection augmentations to improve robustness to glitches and lower SNR events
- Implement U(7, 50) mass distribution and the relevant log normal `(m1, m2)` pairs from the catalogue paper as pre-computed FAR-vs-SV curves in the vizapp, showing other pipelines' performance as individual points
- Finish testing distributed inference PR to get it merged

### TODOs
- [ ] Alec - Get Rafia access to `deepclean` boxes at detector sites

## 03-16-2023
### Summary of last week's activities

Not much progress to report, competing projects and LVK meeting getting in the way. Most important changes are fixes to AUROC calculation, background data loading, sensitivity calculation, and visualization app contained in [#318](../../pull/318) and [Will's PR against that branch](https://github.com/alecgunny/BBHNet/pull/3/files).

- New inference API now working, just need to integrate with Ethan's condor code to distribute.
- Will ran existing pipeline using old SNR sampling scheme and model was able to achieve sensitive volume of around 1700 Mpc on current smaller test set, which is really impressive, beating results from [this paper](https://arxiv.org/abs/2211.01520) presented at LVK this week. (though obviously at lower confidence given the amount of background used).
- Will has also begun adding a lot of text to the paper, which folks should take a look at when they have a chance.

### Plans for next week
Current status of path to publication:
- Merge fixes to training pipeline/sensitive volume calculation
- Re-run HP search with LogNormal distribution, get sensitive volume measurement on current smaller test set
    - Run inference with a couple different HP settings to evaluate correlation with validation AUROC
    - If not great, implement new timeslide-based AUROC
- Finish distributed inference PR
    - Do a full run w/ month-year of background
    - Use this as a higher confidence result that we can use to start seriously putting paper together
- Once paper writing is underway, look at possible additional training improvements
    - SNR scheduling following the example of the LVK paper reference above. Start with higher SNR distribution to get the network in a good area of parameter space, then temper to "true" distribution through the course of training
    - Injection augmentation: in order to get the network to learn that signals in both IFOs must be both coincident and coherent, randomly zero-out the projected waveform of one IFO pre-injection (looks like a BBH but isn't coincident), and randomly swap one IFO from some pairs of injected waveforms (coincident things that like BBHs, but aren't coherent). Mark these augmented waveforms as 0s.

Alec will be called away to work primarily on DeepClean for the next week or two, but will get infer PR in before pausing heavy dev work.

### TODOs
- [ ] Alec - Get Rafia access to `deepclean` boxes at detector sites

## 03-09-2023
### Summary of last week's activities
Issues with Hanford cluster slowed down some progress this week.

#### Will
- Ran hyperparameter sweep using 64 iterations of the training pipeline in serial. Results described [here](https://github.com/ML4GW/BBHNet/issues/36#issuecomment-1462914712)
    - Ran inference using top performing models, but they just output constant values. Turns out there was an issue with the AUROC calculation for the case when all the outputs are identical that was causing the performance to look perfect
    - Real result of the sweep is that it seems the model had trouble learning new data distribution

#### Alec
- Getting scaled up inference code together
    - Integrated new injection API into timeslide waveform generation code, updated inference code to expect that all shifts live in the same file
    - Local unit tests passing, but issues with Hanford cluster made running the pipeline difficult
        - Replicated environment at Livingston, but had issues with connecting to data services
        - Will pointed out that this is due to [this issue](https://git.ligo.org/computing/gwdatafind/server/-/issues/20), solution is to set environment variable `GWDATAFIND_SERVER=ldrslave.ldas.ligo-la.caltech.edu:80`

### Plans for next week
- Ethan will be attending LVK meeting at Northwestern, represent our work and keep tabs on similar work by others.

#### Training
- Fix AUROC calculation by shuffling samples before sorting, that way constant values come out poor
- Diagnose training difficulties
    - Run current pipeline with louder SNR distribution
    - Run current pipeline with old `nonspin_bbh` waveform dataset but current SNR sampling scheme
    - Possible solution might eventually be to start with high SNRs then temper to lower ones through the course of training

#### Inference
- Test scaled up inference pipeline with data generated by updated waveform generation script
- Integrate with Ethan's condor code

#### Visualization
- Integrate new inference API into vizapp
- Add a tab for data visualization
    - Train/test signal parameter distributions
    - Pie chart showing relative fractions of background/waveforms/glitches and combinations of the two during training
    - Show full config

#### Other work
- Autoencoders for BNS detection
    - Use latent timeseries as input to regular BBHNet framework, include encoder as part of preprocessor
    - Major benefit of doing this way rather than training end-to-end is the ease with which you can supply external information in the autoencoder problem that gets thrown away in the binary detection problem, e.g. masses of the signals
        - One idea is to regress from an injected signal to the raw waveform
        - Benefit might be that including this information, and learning the ability to encode it, might make it easier to pick out these longer duration, lower SNR signals

## 03-02-2023
### Summary of last week's activities
#### Ethan
- Heroically slogging through finding the disparities between the redshift and M1 distributions of our injections, Reed's injections, and the Rates and Pop's teams injections. See [#305](../../pull/305) and [#313](../../pull/313) for more details.
    - Still some slight disparities, but we're close enough and existing code isn't reproducible enough for us to keep spending time on this.
    - We'll merge changes as-is and run the pipeline with them
- Saving glitch timestamps so that we can separate out glitches from the validation period during training (see [here](../../pull/310) and [here](../../issues/302)
#### Will
- Working through bilby solutions to prior issues. Settled on reverting to conditional priors [#313](../../pull/313)
- Using Ethan's glitch timestamps to handle splitting at train time (../../pull/312)
    - Issues with rebasing his branch on `main`. Think solution will be to:
        - Ethan rebase his branch on `main`
        - Will fetch Ethan's branch, rebase his on top
        - Push to his remote, open PR against branch on Ethan's remote
        - Ethan merge his changes
        - Merge Ethan's updated branch to `main`
#### Rafia
- Finishing feature additions to visualization app for easy comparison with existing pipelines [#294](../../pull/294)
- Prepared toy example of autoencoder training for longer duration waveforms, ready to apply it to real LIGO data
#### Alec
- Building more robust API for new inference implementation to better handle chunked data loading from `mldatafind` and doing simultaneous background/foreground inference [#308](../../pull/308)

### Plans for next week
#### Training
- Glitch timestamp fixes and finalized injection parameter distributions should settle the data generation issues once and for all (Ethan + Will)
- Once these are merged, Will should be good to run a serial hyperparameter search

#### Inference
- Few tests remaining for new inference implementation, then need to integrate with Ethan's condorized code for small-scale distributed run good for O(months) background in 1-2 hours (Alec)