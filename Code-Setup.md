## Code Setup

MCMTest package can be used via creating a Python 3 virtual environment via python, as follows:
```
ENVNAME="mcmtestenv"
python -m venv ${ENVNAME}
```
Once the environment is setup, `activate` script can be sourced to activate the virtual environment:
```
source mcmtestenv/bin/activate
```
To deactivate the environment from any directory, just execute `deactivate`. 

After the environment is set up, `mcmtest` package can be installed in editable mode using pip:
```
pip install -e mcmtest
```
This will install the latest version of `mcmtest` and all required packages. Once this installation is complete, `mcmtest` is ready to go!

