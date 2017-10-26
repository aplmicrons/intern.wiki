A current way of creating your own local store is using DICED (Diced is Cloud Enabled DVID). DICED allows for random data access of numpy arrays stored in the local database. This is useful if the user needs to store data locally and access it in chunks for annotation. Once the data has been processed then it can be transferred to either DVID or the BOSS. 

### Running condo from within docker container
DICED+DVID uses conda to create a virtual environment with python 2.7 and the diced package.  We can evade the conda installation by running miniconda from a docker container.:

```
% docker pull continuumio/miniconda
% docker run –rm –it –p 8000:8000 –i –t continuumio/miniconda /bin/bash 
```

This will ensure that when we create the conda environment and the DICED+DVID server, it can be accessed under IP: 0.0.0.0:8000. 

###Creating a virtual environment for diced
Once inside the conda root you can execute the following commands to create the DICED+DVID store:

```
% conda create –n <NAME> -c flyem diced
```

This will prompt you to accept all the packages that will be installed to your diced environment. After all packages have been installed, you must switch to your created conda virtual environment. You can switch in and out of the environment using:

```
% source activate <NAME>
% source deactivate <NAME>
```

### Creating the DICED+DVID Server
Within the created conda environment you may run Python 2.7, which is necessary to create the DICED server. 

```
>> from diced import DicedStore, ArrayDtype
>> store = DicedStore("~/myrepo.diced") # location of diced repo
>> repo = store.create_repo("firstrepo", "My first repo")
```

NOTICE: You can travel to t IP: 0.0.0.0:8000 to see all made repositories and data stored within the repositories. 

### Disclosure:
Our team has not currently included a way to upload and download data to the DICED repository, thus all data access must occur with DICED specific commands. We hope to create an intern remote extension that allows you to access DICED from intern in a format similar to the DvidRemote and BossRemote. 