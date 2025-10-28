## Storage testing with tokens
You need to have registered a client with the XLZD IAM server at [XLZD@Boulby IAM](https://xlzd-iam.boulby.ac.uk/). For details, please see the section below. 

To start the session, start the agent
```
cd /home/hep/dbauer/xlzd/
eval "$(/home/hep/dbauer/xlzd/miniforge3/bin/conda shell.bash hook)"
eval $(oidc-agent)
oidc-add -l (just in case you've forgotten what you called your client, or have more than one)
oidc-add [client_config_name] 
```
(To see which scopes you are requesting do ```oidc-add -p [client config name]```)

Now you can get a token. This token is valid for 1 hour. And no, we haven't quite worked out yet why that is (it's the default on the server) and how you are meant to handle longer sessions. This is still very much "doing while learning".
```
oidc-token xlzd-storage-test  > $XDG_RUNTIME_DIR/bt_u$(id -u)
chmod 600 $XDG_RUNTIME_DIR/bt_u97790 (otherwise the xrootd tools get a bit upset)
```
If you do not have xrootd tools installed natively on your machine you can get them from cvmfs:
```
source /cvmfs/grid.cern.ch/alma9-ui-current/etc/profile.d/setup-alma9-test.sh
```

Sometimes you need to re-authenticate an existing client (not quite sure yet when this happens (refresh token expires?), but it will tell you): 
```
oidc-gen [client_config_name] --reauthenticate
```

And don't forget to shutdown your agent when you are done, otherwise they accumulate: ```oidc-agent -k```

### XLZD on the Imperial College storage element (dCache)
**Using xrootd commands**  
list: ```xrdfs  gfe02.grid.hep.ph.ic.ac.uk ls /pnfs/hep.ph.ic.ac.uk/data/xlzd/```  
copy in: ```xrdcp  testfile_ic.txt root://gfe02.grid.hep.ph.ic.ac.uk//pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic.txt```  
copy out: ```xrdcp root://gfe02.grid.hep.ph.ic.ac.uk//pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic.txt welcome_back_ic.txt```  
checksum: ```xrdfs  gfe02.grid.hep.ph.ic.ac.uk query checksum /pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic.txt```  
move: ```xrdfs gfe02.grid.hep.ph.ic.ac.uk mv /pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic.txt /pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_moved.txt```  
delete: ```xrdfs gfe02.grid.hep.ph.ic.ac.uk rm /pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_moved.txt```  

**raw davix**  
(Note, this is more of a debug option, rather than to be used in earnest.)   
Do this once: Install davix in a clean setup, it.e. after running ```eval "$(/home/hep/dbauer/xlzd/miniforge3/bin/conda shell.bash hook)"```
but before running anything else: ```conda install davix```  

Store your token in a environment variable: ```MYTOKEN=`cat $XDG_RUNTIME_DIR/bt_u$(id -u)`  ```

```
davix-put --capath /cvmfs/grid.cern.ch/etc/grid-security/certificates/ -H "Authorization: Bearer ${MYTOKEN}" testfile_ic.txt https://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_davs.txt

davix-get --capath /cvmfs/grid.cern.ch/etc/grid-security/certificates/ -H "Authorization: Bearer ${MYTOKEN}" https://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_davs.txt testfile_ic_davs_back.txt 
```

**gfal**  
gfal + webdav want your token to be in the BEARER_TOKEN enviroment variable: 
```
export BEARER_TOKEN=`cat $XDG_RUNTIME_DIR/bt_u$(id -u)`
```

```
gfal-ls root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/
gfal-ls davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/
gfal-copy testfile_ic.txt root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_root.txt
gfal-copy testfile_ic.txt davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_davs.txt
gfal-copy root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_root.txt testfile_ic_gfal_root.txt
gfal-copy davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_davs.txt testfile_ic_gfal_davs.txt
gfal-rename root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_root.txt root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_root_new.txt
gfal-rename davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_davs.txt davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_davs_new.txt 
gfal-rm root://gfe02.grid.hep.ph.ic.ac.uk:1094/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_root_new.txt
gfal-rm davs://gfe02.grid.hep.ph.ic.ac.uk:2880/pnfs/hep.ph.ic.ac.uk/data/xlzd/data/daniela/testfile_ic_gfal_davs_new.txt
```


### XLZD on the Boulby storage element (xrootd + CEPH)  
**Using xrootd commands**  
Note that this server has both xroot & webdav on the default port (1094), so the commands do not contain the port number.  
```
xrdfs xlzd-data.boulby.ac.uk  ls /data
xrdcp testfile xroot://xlzd-data.boulby.ac.uk/data/daniela/testfile-170625.txt
xrdfs xlzd-data.boulby.ac.uk  rm /data/daniela/testfile-170625.txt

```
etc (it's Friday afternoon and I want to leave ...)

## Setting up a client
You need to be registered at the XLZD IAM server at [XLZD@Boulby IAM](https://xlzd-iam.boulby.ac.uk/). User approval is a manual process, please allow 24 h for it. If you are still unregistered after 24 h, please contact Daniela B and/or Scott W on Slack.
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
Now you are ready to set up a client. Use oidc-gen and answer the questions as they come up. 
```
oidc-gen
```
Below are example answers to the questions. There is no need to give your client config the same name as mine ;-)
```
xlzd-storage-test
https://xlzd-iam.boulby.ac.uk/ (note the trailing slash)
max (At the moment we just get all scopes. Once we have worked out which scopes we actually need, we will stick to those.)
```
* go to webpage indicated and type in code
* make up a password and note it

Congratulations, you have now an oidc-agent and a matching client that is registered on the XMZD IAM server.
If you are done for the day, you can shut down the oidc-agent:
```
oidc-agent -k
```

## Exploring an existing client
```oidc-add -l``` lists all clients that are configured on a machine.

```oidc-add -p [client_config_name]``` lists all the details of a client. This can be helpful when trying to locate a matching client on the IAM server as it prints the client id. Client names on the server are not necessarily unambiguous.

```oidc-gen -d [client_config_name]``` will delete the configuration from your machine, but not necessarily from the server. To delete a client from the server requires admin privileges.

The client configs are stored either in ~/.config/oidc-agent or ~/.oidc-agent

## Places tokens can go
[https://osg-htc.org/docs/security/tokens/using-tokens/#using-tokens](https://osg-htc.org/docs/security/tokens/using-tokens/#using-tokens) says xrootd is looking in the following places for a token:
1.  Environment Variables:  
$BEARER_TOKEN:  
 If the token content is directly set in this environment variable, XRootD will use it.  
$BEARER_TOKEN_FILE:  
 If the token is stored in a file, the path to that file can be specified in this environment variable.   
2. Specific File Paths:  
$XDG_RUNTIME_DIR/bt_u$UID:  
 XRootD will check for a token file in this location, where $UID represents the user's ID.  
/tmp/bt_u$UID:  
 As a fallback, XRootD will also look for a token file in the /tmp directory, using a similar naming convention.   

## Decoding a token
Look for the dots:
* A token file will have two dots in the string. 
* You need the middle bit between the two dots (without said dots).
* Adding == at the end of the string tells the decoder it’s finished, so it won’t print a dubious error at the end of the converted string.
```
base64 --decode <<< (string you found between the two dots)
```

