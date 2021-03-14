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




### 3. Create the classes for the data model
In this step you will create the CMDB data structures for importing the discovered data (eg: virtual machines, subscriptions, databases, and so on).
**_Please refer to the 'datamodel' wiki page for the table descripting every single class._**

To create classes for the datamodel you need to switch to the "administration module" of the CMDB clicking on the "gear icon" in the top-right.
On the left menu, click **Classes>Standard** and then click the "+ Add class" button in the right panel to add a new class.
Please note that you need to create a class for every object in the 'datamodel' wiki page you're interested into (eg: if you want to discover and import Azure resources only, you have to create classes for the Azure datamodel only). 

Please pay attention creating the classes for the field names, type, and everything.



### 5. Install CmdbCloudConnector

### 6. Schedule CmdbCloudConnector export jobs

### 7. Configure CMDBuild import job 

### 8. Discover the data models in the CMDBuild





