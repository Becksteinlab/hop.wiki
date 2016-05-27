# Automated testing 
We are working towards automated unit and integration tests (see issue [#2](https://github.com/Becksteinlab/hop/issues/2)) but we do not have any yet.

# Manual tests

(see [#11](https://github.com/Becksteinlab/hop/issues/11#issuecomment-222013633))

I ran the three scripts on relatively simple input, a [MD simulation of apo I-FABP](https://www.dropbox.com/sh/jp1n4zc7q5nxvzf/AABrM8iEypZE-g2gOFfOgahRa?dl=0 ), using [HOP_TESTRUN.sh](https://gist.github.com/orbeckst/5d1bf60a5b20f1cf14de4f631714c376):
```bash
#!/bin/bash

# get test data from https://www.dropbox.com/sh/jp1n4zc7q5nxvzf/AABrM8iEypZE-g2gOFfOgahRa?dl=0 
# see https://github.com/Becksteinlab/hop/wiki/Testing#manual-tests

TESTDIR=analysis

PSF=ifabp_water.psf
DCD=rmsfit_ifabp_water_1.dcd
CUTOFF=1.3
DELTA=2.0


rm -rf $TESTDIR

hop-generate-densities.py -s ${PSF} -f ${DCD} -A "name OH2" -D ${TESTDIR} \
			  --delta=$DELTA --threshold=$CUTOFF || exit 1
hop-generate-hoptraj.py -s ${PSF} -f ${DCD} -o ${TESTDIR}/hoptraj \
			  ${TESTDIR}/water.pickle || exit 1
hop-generate-hopgraph.py  -s ${TESTDIR}/hoptraj.psf -f ${TESTDIR}/hoptraj.dcd \
			  -o ${TESTDIR}/hopgraph ${TESTDIR}/water.pickle || exit 1

```

The test data are too big (75 MB) to be included in the repo but you can download them from https://www.dropbox.com/sh/jp1n4zc7q5nxvzf/AABrM8iEypZE-g2gOFfOgahRa?dl=0 (For proper tests we could just take the first few frames.)

The output generally looks ok (see image below) but we need to check the numerical values for the hopping rates (in `analysis/rates.txt`).

![1ifc_testrun_cut1.3](https://cloud.githubusercontent.com/assets/237980/15592177/897ab472-2356-11e6-8fb9-da4499ad47cc.jpg)

