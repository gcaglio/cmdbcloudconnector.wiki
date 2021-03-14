# Example
This page will help you install an open source CMDB and configure the _cmdbcloudconnector_ scripts to automate the import and the update of resources.

## My Choice
To implement the solution, i choosen these softwares :
* operating system : Ubuntu 20.04 LTS
* cmdb software : [CMDBuild](https://www.cmdbuild.org/en/homepage?set_language=en)
* azure cli : [Azure CLI](https://docs.microsoft.com/it-it/cli/azure/install-azure-cli-linux?pivots=apt)

## Step-by-Step guide
This guide does not cover installing the Ubuntu operating system. 
The following steps assume : 
* you have completed a clean install of Ubuntu 20.04 LTS operating system
* you have user access with sudo grant
* the linux have outbound internet connectivity (to reach cloud provider api managements endpoints)

### 1. Install CMDBuild
The first step is to install the CMDB where we create the data model (the classes).
I choose CMDBuild because it is very stable, configurable, and some very useful function to import-export data on a scheduled basis.
Of coure you could choose your preferred cmdb software, this is only an example to drive you throught the discovery of the complete data model, relations, and since it is free and open source, it allow you to implement your solution totally free.

### 3. Install the Azure CLI

### 4. Install CmdbCloudConnector

### 5. Schedule CmdbCloudConnector export jobs

### 6. Configure CMDBuild import job 

### 7. Discover the data models in the CMDBuild





