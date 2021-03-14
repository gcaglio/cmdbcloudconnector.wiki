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
  In my walkthrought i will use _demouser_ as user with home directory _/home/demouser_ with sudo grant
* the linux have outbound internet connectivity (to reach cloud provider api managements endpoints)

