## Installation

### Pre-requisites
* RAM
* CPU
* GPU

### Installation procedure
1. Make a virtual environment

```bash
$ conda create --name sequitr
$ source activate sequitr
$ pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.12.0-cp27-none-linux_x86_64.whl
$ pip install --upgrade pip
$ conda install -c conda-forge cvxopt
$ conda install h5py
$ conda install scipy
```

TODO(arl): requisites.txt file


2. Install BayesianTracker

3. Install Sequitr

4. Set up the server

5. Run a test job
