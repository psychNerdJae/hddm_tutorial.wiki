If you just want to play around with HDDM for the workshop, I'd ***strongly*** recommend using Google Colab. Getting HDDM to install locally has proven to be somewhat challenging in the past, but the mailing list has found great solutions to common problems.

1. Download and install [Anaconda](https://www.anaconda.com/products/individual).

2. If you're on macOS, install the command line tools. You can skip this step if you already have XCode installed.
  - Open Terminal and type: `xcode-select --install`
  - Use graphical installer to finish installation

3. Create a conda virtual environment.
  - On macOS or Linux, open the Terminal and type: `conda create -n pyHDDM python=3.6`
  - On Windows, you'll use **Anaconda Prompt**, which emulates a terminal window.

4. Learn some basic conda commands.
  - Activate: `conda activate pyHDDM`
  - Deactivate: `conda deactivate`
  - If you screw up your virtual environment, you can delete it and start over! `conda remove -n pyHDDM --all`

5. Install packages.
  - macOS: My exact install sequence is included below, [adapted closely from here](https://groups.google.com/g/hddm-users/c/bdQXewfUzLs/m/iVasvmW3BwAJ).
  - Windows 10: https://groups.google.com/g/hddm-users/c/RpS9O9O7Fwc/m/P8ZyCpiqAwAJ
  - I'm told that installation on Linux is not so difficult, but don't have any personal experience one way or another.

Jae's macOS install routine:
```
conda activate pyHDDM
conda install conda-build
conda install pymc=2.3.8 -c conda-forge
conda install pandas patsy
export MACOSX_DEPLOYMENT_TARGET=10.11
pip install cython
pip install hddm
conda install jupyter
```
