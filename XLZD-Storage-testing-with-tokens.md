## Storage testing with tokens
You need to have registered a client with the XLZD IAM server at [XLZD@Boulby IAM](https://xlzd-iam.boulby.ac.uk/). For details, please see the section below.

## Setting up a client
```
mkdir xlzd
cd xlzd
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```
Answer questions, make sure to stick miniforge somewhere out of the way.
```
[/home/hep/dbauer/miniforge3] >>> /home/hep/dbauer/xlzd/miniforge3
```
The answer to the last question is "no".
Activate conda and install oidc-agent:
```
eval "$(/home/hep/dbauer/xlzd/miniforge3/bin/conda shell.bash hook)"
conda install conda-forge::oidc-agent
```

