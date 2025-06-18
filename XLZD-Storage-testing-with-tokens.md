## Storage testing with tokens
You need to have registered a client with the XLZD IAM server at [XLZD@Boulby IAM](https://xlzd-iam.boulby.ac.uk/). For details, please see the section below.

To start the session, start the agent
```
eval $(oidc-agent)
oidc-add -l (just in case you've forgotten what you called your client, or have more than one)
oidc-add [client_config_name] 
```


Re-authenticating an existing client (not quite sure yet when this happens (refresh token expires?), but it will tell you): 
```
oidc-gen [client_config_name] --reauthenticate
```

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
eval $(oidc-agent)
```
Now you are ready to set up a client
```
oidc-gen
```
Below are example answers to the questions. There is no need to give your client config the same name as mine ;-)
 

## Exploring an existing client
```oidc-add -l``` lists all clients that are configured on a machine.

```oidc-add -p [client_config_name]``` lists all the details of a client. This can be helpful when trying to locate a matching client on the IAM server as it prints the client id. Client names on the server are not necessarily unambiguous.

```oidc-gen -d [client_config_name]``` will delete the configuration from your machine, but not necessarily from the server. To delete a client from the server requires admin privileges.

The client configs are stored either in ~/.config/oidc-agent or ~/.oidc-agent


