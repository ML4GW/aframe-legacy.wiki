# BBHNet weekly sync meeting notes
Documenting progress and issues from each week and planning tasks for the following week

### Quick reference
#### 2023
[03/02/2023](#03-02-2023)
[03/09/2023](#03-09-2023)

# Full Notes
## 03-09-2023
### Summary of last week's activities
#### Ethan

#### Will

#### Rafia

#### Alec
GWDATAFIND_SERVER=ldrslave.ldas.ligo-la.caltech.edu:80

### Plans for next week
Inference runs on current `main` using HP search outputs, answer questions wrt correlation bw val and test scores
Vizapp updates to new API and with new data analyses
Finish scaled out inference
Autoencoders for BNS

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