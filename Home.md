# Creating a dials CMake distribution

These instructions use conda to get all the binary dependencies. Firstly, create the conda environment and install everything we need:

```bash
conda create -yn dials_conda
conda activate dials_conda

# Install the binary dependencies
conda install -y qt=4 pyqt=4 python=2.7 six future hdf5 h5py wxpython eigen 'cmake>3.8' libtiff
conda install -yc conda-forge boost==1.63

# Install the python dependencies via pip for more flexibility
python -mpip install tqdm==4.23.4 scikit_learn\[alldeps\] scipy procrunner\>=0.6 Jinja2 pytest\>=3.1,\<3.10 orderedset mock\>=2 tabulate mrcfile matplotlib pillow
```
Moving to a new directory, 
```bash
mkdir -p dist && cd dist
```
We need to get the dials/cctbx sources. There are two ways; the easiest is to use the new cmake tooling as this doesn't download packages that are provided externally (e.g. boost, eigen):
```bash
# Clone the CMake utility module
git clone https://github.com/ndevenish/tbxcmake.git modules/cmake
( cd modules
  bash cmake/prepare_modules.sh )
```
If this fails, you can fetch sources the normal bootstrap way. See the section at the end of this article for a reminder/the pasted code.

Since the module `CMakeLists.txt` files are live-generated, we need the utility to do this. Install the tbxtools module into your python installation directly, and then run the converter:
```bash
python -mpip install git+https://github.com/ndevenish/tbxtools.git
tbx2cmake modules
```
We're now ready to create the CMake out-of-source build:
```
mkdir build_cmake && cd build_cmake
cmake ../modules -DCMAKE_PREFIX_PATH=${CONDA_PREFIX}
make
```
Where all the normal CMake options e.g. using [ninja](https://ninja-build.org/) instead of CMake apply.

## tl;dr copypasta plz

```bash
conda create -yn dials_conda
conda activate dials_conda

# Install the binary dependencies
conda install -y qt=4 pyqt=4 python=2.7 six future hdf5 h5py wxpython eigen 'cmake>3.8' libtiff
conda install -yc conda-forge boost==1.63

# Install the python dependencies via pip for more flexibility
python -mpip install tqdm==4.23.4 scikit_learn\[alldeps\] scipy procrunner\>=0.6 Jinja2 pytest\>=3.1,\<3.10 orderedset mock\>=2 tabulate mrcfile matplotlib pillow

mkdir -p dist && cd dist
git clone https://github.com/ndevenish/tbxcmake.git modules/cmake
( cd modules
  bash cmake/prepare_modules.sh )
python -mpip install git+https://github.com/ndevenish/tbxtools.git
tbx2cmake modules

mkdir build_cmake && cd build_cmake
cmake ../modules -DCMAKE_PREFIX_PATH=${CONDA_PREFIX}
```
then `make`.

## Get Dials/CCTBX the old bootstrap way

```bash
git clone git@github.com:cctbx/cctbx_project.git modules/cctbx_project
ln -s modules/cctbx_project/libtbx/auto_build/bootstrap.py .
python bootstrap.py --builder=dials hot update
# And then make sure we have the new CMake infrastructure
git clone https://github.com/ndevenish/tbxcmake.git modules/cmake
( cd modules && ln -s cmake/CMakeLists.txt )
```