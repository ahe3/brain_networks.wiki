**Goal:** Build a sparse network for each module to compare the selection of influential genes with the previous selection

## Build Lasso Networks with QUIC at Various Lambdas
Run `lasso/lasso_job.sh` to submit batch jobs of creating and saving QUIC networks


## Build StARS and StARS+gcd Networks at Various Lambdas
Run `lasso/quic_STARS_job.sh` to submit batch jobs of creating and saving StARS networks
* Refer here for StARS method: [https://github.com/zdk123/pulsar](https://github.com/zdk123/pulsar)