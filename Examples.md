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

### 3. Install the Azure CLI

### 4. Install CmdbCloudConnector

### 5. Schedule CmdbCloudConnector export jobs

### 6. Configure CMDBuild import job 

### 7. Discover the data models in the CMDBuild





