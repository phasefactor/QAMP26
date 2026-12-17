## Installation

These instructions assume that `git` and Python version 3.14 are installed and, on Linux or macOS, that `python` is the Python 3.14 executable.  

On Linux or Mac:
```
git clone https://github.com/phasefactor/QAMP26.git
cd QAMP26
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows (PowerShell):
```
git clone https://github.com/phasefactor/QAMP26.git
cd QAMP26
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

### IBM Cloud Account
An IBM Cloud account is required to use the IBM Quantum Platform backends.  In order to configure this access follow these instructions from [*Install and authenticate*](https://quantum.cloud.ibm.com/docs/en/ibm-quantum-compute/hello-world#install-and-authenticate): 

> - Go to [IBM Quantum Platform](https://quantum.cloud.ibm.com/) to log in or create an account.
> - Generate your API key (also called an API token) on the [dashboard](https://quantum.cloud.ibm.com/), then copy it to a secure location.
> - Go to the [Instances](https://quantum.cloud.ibm.com/instances) page and find the instance you want to use. Hover over its CRN and click to copy it.

After obtaining an API token and instance CRN, use the JupyterLab web interface to open [setup.ipynb](setup.ipynb) and run the code there to configure the virtual environment.

