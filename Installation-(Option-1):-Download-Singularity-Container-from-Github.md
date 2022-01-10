## Option 1 (Fastest method – Recommended): Download Singularity Container from Github

**Note: Singularity must be installed on the system for this option to work. Installing Singularity on the system requires root access, but using it does not require root access. In this way you may either install singularity (if you are a local Admin) if it doesn’t exist, or request for it to be installed (if you are not a local Admin – e.g. on a High Performance Cluster).**

### If Singularity is installed on the system:

1.) Download Odyssey via git to your working directory folder
      
  a. **Note: The Odyssey git contains all the necessary folders, scripts, and importantly, the Odyssey Dependency container (OdysseyDependencies.sif). The container is a self-enclosed environment that has all of Odyssey’s dependency programs packaged inside. Using Singularity, we can call into the container and run the necessary programs without having to install anything on the host system.**

    cd /Directory/You/Want/To/Work/From
    git clone git@github.com:Orion1618/Odyssey.git
 
2.) You’re done. Start using Odyssey

###  If Singularity is NOT installed on the system BUT you are a local ADMIN (for PC and MacOS users follow Option 2 Steps 1-3 prior to performing the following steps):

1.) Download Odyssey via git to your working directory folder
        
a. **Note: The Odyssey git contains all the necessary folders, scripts, and importantly, the Odyssey Dependency container (.sif). The container is a self-enclosed environment that has all of Odyssey’s dependency programs packaged inside. Using Singularity we can call into the container and run the necessary program**

    cd /Directory/You/Want/To/Work/From
    git fetch remotenameURL
    
2.) Install Singularity (requires root/admin access)
    
a. Download singularity (version 2.5.2 NOT version 3.x.x) to the downloads folder from: https://singularity.lbl.gov/release-2-5-2 
b. Move the download from the Linux download folder to your home directory

            mv ~/Downloads/singularity-2.5.2.tar.gz ~/singularity-2.5.2.tar.gz
        
c. Unzip the zipped file
            
            tar -xzf singularity-2.5.2.tar.gz
        
d. Change into the Singularity directory
            
            cd singularity-2.5.2.tar.gz
        
e. Install a couple of Linux dependencies:
    
    apt -y install make gcc python libarchive-dev
    
f. Configure Singularity
    
    ./configure --prefix=/usr/local
    make
    sudo make install
    
g.You’re done. Start using Odyssey

### If Singularity is NOT installed on the system AND you are NOT a local ADMIN:
 
1.) Either request your system admin to install Singularity for you **OR**
2.) Install/configure Odyssey dependencies locally using Option 3