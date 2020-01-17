# Install the software
Installing all the requirments for QuakeMigrate you can create a new conda environment using the command:
```
conda create -n qmigrate python=3.6 pandas=0.19 numpy obspy scikit-fmm
```
and then activating the environment by running
```
source activate qmigrate
```

The user then needs to clone the git repository and then installing:
```
git clone https://github.com/Ulvetanna/QuakeMigrate.git
python setup.py install
```