*Note: It is best to use Odyssey on a system that has Singularity already installed. There are non-Singularity setup methods of setting up Odyssey, but doing so is not recommended. A detailed explanation of Odyssey setup can be found in 'Odyssey Installation Instructions' found within the Readme folder*

Download Odyssey via Github:
------------------------
1) On the Odyssey Github page navigate to the Github Release tab

	The release should have 3 files for download: OdysseyContainer.sif.gz + Source code (zip) + Source code (tar.gz)

2) Download and extract the Source code to your working directory

		cd /Directory/You/Want/To/Work/From
		unzip Odyssey-[#.#.#]
		
4) Download and extract the OdysseyContainer.sif.gz to the Singularity directory: 
		
		cd ./Odyssey-[#.#.#]/Configuration/Singularity 
		unzip OdysseyContainer.sif.gz
		
5) You’re done. Start using Odyssey


Setup Reference Data: 
--------------------------
Reference data to be used with phasing/imputation is installed by the workflow by default, but can be changed in Settings.conf so that you can use your own reference data. To do so, simply populate the Reference Data Folder with your preferred reference data. By default reference data is downloaded from the Minimac3 site under their reference data for "1,000 Genomes haplotypes -- Phase 3 integrated variant set release in NCBI build 37 (hg19) coordinates" (Updated 3 Aug 2015)
		
If you choose to use a custom reference dataset, then several adjustments may need to be made to the naming of the reference files (.legend, .map, and .hap) and also to the Settings.conf file. These adjustments are explained in greater detail in the Settings.conf file. Users should pay particular attention to make sure that custom reference data is sync'ed to the target data (i.e. don't try and use a Target dataset mapped to GRCH 37 to a reference dataset mapped to GRCH 38).

Setup Target Data: 
-----------------------
As an optional first step to cleanup your genomic data, hereafter referred to as "Target" data, the Plink formatted data (.bed/.bim/.fam) should be located in a folder with a name matching that of the **dataPath** in the *Settings.conf* file. For example,

* Settings.conf:     
   
          singularityBinPath="/path/to/singularityInstall"
          dataPath="/path/to/dataDirectory1"

* dataDirectory(s) :

         $ ls dataDirectory1
         dataDirectory1.bed   
         dataDirectory1.bim   
         dataDirectory1.fam   

         $ ls dataDirectory2
         dataDirectory2.bed   
         dataDirectory2.bim   
         dataDirectory2.fam   


Running the '0_DataPrepCleanup.sh' script from Odyssey's main directory will give you the option of fixing your target data to a GRCH 37 reference build and will remove positional duplicates if they exist. This step is not required, but highly recommended as positional duplicates will cause the pipeline to error out. 

Fixing the data to a reference genome also helps reduce the chances of encountering a workflow error caused by 'dirty' data. This optional step will deposit your data in a /TargetData/ folder under your original data folder (i.e. /path/to/dataDirectory1/).

Additional Note:
As data that will be imputed should match the genomic build of the reference dataset, it may be helpful to utilize the Remapping_Made_Easy_SubModule found within the 'SubModules' Directory.

It utilizes NCBI's Remap Service to semi-automate the remapping of your data to a build of your choice (that is supported by NCBI of course). More information on running this sub-module can be found within the Odyssey Tutorial.

The first required step of Odyssey creates the /TargetData/ directory within your data directory. 

Data placed here undergo basic quality control prior to phasing (e.g. filtering individuals and variants based on missingness, minor allele frequency, and Hardy-Weinbergy Equilibrium). 

The cutoffs are set by default to industry standards, however users may choose to adjust the thresholds in Settings.conf. 

In addition, at this step users may opt to interactively visualize their dataset exploring the quality control measures mentioned above, as well as evaluate sample relatedness via IBD.

Dataset QC plots (e.g. IBD, HWE, and Missingness) are saved automatically to a results folder within /TargetData/Dataset_QC-Visualization/ .


Fill out Settings.conf: 
-------------------------------------------
Settings.conf file is responsible for setting the variables that will be used to execute the scripts in the home directory.

Essentially, all the main scripts on the home directory "phone home" back to the Settings file to lookup their variables. 

Because of this, unless additional customization is needed, you should never have to modify any of the main scripts in the home directory (however, each script within Odyssey Modules and Submodules are heavily commented to allow for easy navigation when attempting more advanced customization not supported by the Settings file). 

Most of these variables are relating to toggling steps of Odyssey (to allow for more user control and to help with troubleshooting), specifying the home directory (i.e. './Odyssey/'), etc. 

Step-by-step instructions on how to setup Settings.conf variables can be found in the Settings file itself and a more detailed explanation can be found in the Odyssey Tutorial.

A Note on Odyssey File Organization:
--------------------------------------
Odyssey has an organization scheme to keep all imputation results separate from each other so the user does not have to "reset" the Odyssey folder after each imputation run. 

Odyssey does this by organizing files into 'Imputatation Projects'. Each project will create a folder that is identified by a BaseName, or a name that is specified in Settings.conf at the beginning of the analysis to identify the imputation run. This will allow for the creation of identifiable folders within the Target, Phase, Impute, GWAS, and QuickResults folders. 

For example, if I have a dataset of Homo sapien target DNA that I want imputed, I will setup an Imputation Project named "Human_Impute1" (the name must not contain whitespaces). 

Odyssey will then create a target folder (within the Target directory) specific to my imputation run and move my data into it. Odyssey will then deposit phased and imputated scripts, outputs, and results within the Phase and Impute folders respectively.

To impute a different set of data, simply change into that folder and run each individual bash script to create a new Imputation project (to separately house the target, phase, and impute data within each data folder).
