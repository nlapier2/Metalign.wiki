# Download and Installation

## Overview

There are two different ways to use Metalign: the docker image, or the locally-installed repository. The docker image is **highly recommended** because setting up the libraries in the repository can be tricky, especially if you do not have root privileges. Also please note that Metalign has only been tested on Linux systems. 

With that being said, for either method, you first have to install the repository and download the database:

```
git clone https://github.com/nlapier2/Metalign.git
cd Metalign
./setup_data.sh
```

The last step will take a few hours. The exact time will depend on your internet connection.

The instructions below are specific to whether you are using docker or the local repo (you can do both if you want).


## Docker version

Simply run:

`docker pull nlapier2/metalign`



## Local repository version

Run the following from the repository directory:

`./setup_libraries.sh`

If you have issues with this, consider manually installing minimap2, KMC3, and CMash _in the Metalign repository_ using instructions from their respective repositories:

Minimap2: https://github.com/lh3/minimap2/

KMC: https://github.com/refresh-bio/KMC

CMash: https://github.com/dkoslicki/CMash

