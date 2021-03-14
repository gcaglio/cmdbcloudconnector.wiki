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
  In my walkthrought i will use _demouser_ as user with home directory _/home/demouser_ with sudo grant
* the linux have outbound internet connectivity (to reach cloud provider api managements endpoints)



### 1. Install CMDBuild
The first step is to install the CMDB where we create the data model (the classes).
I choose CMDBuild because it is very stable, configurable, and some very useful function to import-export data on a scheduled basis.
Of coure you could choose your preferred cmdb software, this is only an example to drive you throught the discovery of the complete data model, relations, and since it is free and open source, it allow you to implement your solution totally free.

a. go to the CMDBuild download page : [CMDBuild download](https://www.cmdbuild.org/en/download/latest-version?set_language=en)  and obtain the link to download the **.sh** file (this is full installer).
   ie : `https://downloads.sourceforge.net/project/cmdbuild/3.3.1/cmdbuild-3.3.1.sh?ts=1615745143&r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fcmdbuild%2Ffiles%2F3.3.1%2Fcmdbuild-3.3.1.sh%2Fdownload`
  
b. download the installer script directly on the linux host.
   `demouser@SRFBOOK2:~$ wget -O cmdbuild331.sh "https://downloads.sourceforge.net/project/cmdbuild/3.3.1/cmdbuild-3.3.1.sh?ts=1615745143&r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fcmdbuild%2Ffiles%2F3.3.1%2Fcmdbuild-3.3.1.sh%2Fdownload"`

c. install some prerequisite
   1) install zip/unzip utility : `demouser@SRFBOOK2:~$ sudo apt-get install unzip zip net-tool`
   2) follow instruction on `https://www.postgresql.org/download/linux/ubuntu/` to enable the postgresql repo for postgresql-10
   3) install PostgreSQL 10 : `demouser@SRFBOOK2:~$ sudo apt-get update; sudo apt-get install postgresql-10`
   4) install openjdk-11 : `demouser@SRFBOOK2:~$ sudo apt-get install openjdk-11-jre-headless`

d. start postgresql database
   `demouser@SRFBOOK2:~$ sudo service postgresql start
     * Starting PostgreSQL 10 database server                                                                                     [ OK ]`
 
e. create _cmdbuild_ user with password _cmdbuild01_
   _Since this is a demo we don't have to bother security and we can configure the user as "superuser". This is not reccomended for production installation._
   `demouser@SRFBOOK2:~$ sudo su - postgres
    postgres@SRFBOOK2:~$ createuser --interactive --pwprompt
    Enter name of role to add: cmdbuild
    Enter password for new role:
    Enter it again:
    Shall the new role be a superuser? (y/n) y`


f. make the installer executables and then run the text installer
   `demouser@SRFBOOK2:~$ chmod +x cmdbuild331.sh
    demouser@SRFBOOK2:~$ ./cmdbuild331.sh  install
    CMDBuild interactive install wizard - welcome!
    this wizard will guide you in the process of installing and configuring a new instance of CMDBuild!
    tomcat install location </home/demouser/cmdbuild_30> :  
    tomcat http port <8080>:
    tomcat shutdown port (offset already applied) <8005>:
    tomcat debug port (offset already applied) <8000>:

    postrgres db <localhost:5432> :
    postrgres admin account <postgres/postgres> : cmdbuild/cmdbuild01
    WARNING: server version 12.0.6 is not supported, you may encounter problems
    cmdbuild posrgres database name <cmdbuild_9c92> :
    database dump to load <demo> : empty

    we're ready to begin, this is your configuration:

         tomcat: /home/demouser/cmdbuild_30
         http port: 8080
         shutdown port: 8005
         debug port: 8000
         postgres database: localhost:5432/cmdbuild_9c92
         database dump: empty.dump.xz
   
   if everything is ok, press ENTER to begin installation
   <press enter to begin>
   BEGIN installation
   install tomcat...
   OK
   create database...
   create database cmdbuild_2eca empty.dump.xz
   apply patches
   adjust configs
   done
   OK

   cmdbuild successfully installed! you can find startup/shutdown scripts in dir /home/demouser/cmdbuild_30/bin
`
   The installer point you to two scripts to start and stop tomcat with the CMDBuild installation.
   Start script : `/home/demouser/cmdbuild_30/bin/startup.sh`
   Shutdown script : `/home/demouser/cmdbuild_30/bin/shutdown.sh`
   
g. Start the cmdbuild tomcat installation with the command
   `demouser@SRFBOOK2:~$ /home/demouser/cmdbuild_30/bin/startup.sh
    Using CATALINA_BASE:   /home/demouser/cmdbuild_30
    Using CATALINA_HOME:   /home/demouser/cmdbuild_30
    Using CATALINA_TMPDIR: /home/demouser/cmdbuild_30/temp
    Using JRE_HOME:        /usr
    Using CLASSPATH:       /home/demouser/cmdbuild_30/bin/bootstrap.jar:/home/demouser/cmdbuild_30/bin/tomcat-juli.jar
    Using CATALINA_PID:    /home/demouser/cmdbuild_30/bin/catalina.pid
    Tomcat started.
`
h.  Now you can access CMDBuild at the address  :  http://<linux_host_ipaddress>:8080/cmdbuild/ui/#login
    Default admin username : `admin`
    Default admin password : `admin`
    _Please consider changing the default credential, especially if the linux host is publicly (via internet) or widely accessible (in corporate LAN)_

### 3. Create the classes for the data model
In this step you will create the CMDB data structures for importing the discovered data (eg: virtual machines, subscriptions, databases, and so on).
**_Please refer to the 'datamodel' wiki page for the table descripting every single class._**

To create classes for the datamodel you need to switch to the "administration module" of the CMDB clicking on the "gear icon" in the top-right.
On the left menu, click **Classes>Standard** and then click the "+ Add class" button in the right panel to add a new class.
Please note that you need to create a class for every object in the 'datamodel' wiki page you're interested into (eg: if you want to discover and import Azure resources only, you have to create classes for the Azure datamodel only). 

Please pay attention creating the classes for the field names, type, and everything.


### 4. Install the Azure CLI
To discover Azure objects you need to install the Azure CLI, used by the _cmdbcloudconnector_ scripts.
You need to install the package and configure che login account.
1. install the package on the linux host with the command :
   `demouser@SRFBOOK2:~$ sudo apt-get install azure-cli`

2. configure account login of the Azure CLI with the command :
   `demouser@SRFBOOK2:~$ az login`   
   _You will be requested to open a browser to a specific URL and enter e machine identification code provided by the command line, than you need to login with your account or -better- with a service principal account_

3. test azure cli with a simple command to list all the subscriptions :
   `demouser@SRFBOOK2:~$ az subscriptions list`
   _If everything's ok, you will be prompted with a JSON list of all the subscription you or your service principal account is authorized to_

### 5. Install CmdbCloudConnector

### 6. Schedule CmdbCloudConnector export jobs

### 7. Configure CMDBuild import job 

### 8. Discover the data models in the CMDBuild





