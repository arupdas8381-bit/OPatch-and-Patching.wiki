# Introduction
#### So whenever we connect to the server or setting environment we get a note like -
<img width="1051" height="462" alt="image" src="https://github.com/user-attachments/assets/b0a44546-95cf-4946-9c45-4f686b7614bd" />

#### So what is the difference between 19.0.0.0 and 19.3.0.0 ? Here 19.0.0.0 is the version of oracle while 19.3.0.0 is the production version or the release updated version of 19.0.0.0.

#### To check the version of oracle the command we use -
#### * SQL > desc V$version
#### * select BANNER_FULL from V$version;
<img width="1346" height="475" alt="image" src="https://github.com/user-attachments/assets/854aeb1a-cf8a-4309-a949-04d2c2e4eb4a" />

#### There are some terms we should be familiar with like-
* Patch
* Bug
* OPatch
* opatch
* Lsinventory
* lspatches 
* Patching
***

# BUG
#### Any issues or problems we are facing in database is called BUG. like security issues, processing issue, shutting down immediately, etc.
# Patch & patching
#### The solution of any bug in database is called patch. Patch is nothing but the fix of Bug. Like someone is facing security issue so R&D team work on it and provide a patch number (2636489) and we apply in database to fix that or if someone facing processing issue R&D team provide another patch number (6352726) to fix that, so for every individual bugs there are individual patches to fix them. and the process to applying the patch is called **patching**. 
#### To know when all the patches have applied what kind of patch have been applied any patch related queries we get to know from the command-
* ./opatch lsinventory ( we apply this command inside of /u01/app/oracle/product/19.0.0.0/dbhome_1/OPatch )
<img width="1867" height="726" alt="image" src="https://github.com/user-attachments/assets/b234d428-0c25-4018-8593-1e9e420e9f62" />
<img width="1897" height="812" alt="image" src="https://github.com/user-attachments/assets/08a2cc18-6437-4704-ad97-92845638d12c" />

#### This 19.3 RU (Release Update) patch release on 9th april 2019, Oracle provide or update the new release version every quarterly like 19.3 RU released on april so 19.4 released on july an so on. The releasing months are **January**, **April**, **July** and **October**.
#### Another command to know the details of patch is -
* /u01/app/oracle/database/19.0.0/dbhome_1/OPatch/opatch lsinv | grep desc
<img width="1902" height="300" alt="image" src="https://github.com/user-attachments/assets/7ce00a41-5997-4f77-b06f-9955aa1a2f56" />

#### In the previous picture the number ' **190416** ' is the release date of the patch 16th April 2019 the format is "**YYMMDD**" 
# lsinventory
#### So lsinventory is the command line interface where we get to know about the details of the patches. Like ./opatch lsinventory.
# OPatch & opatch
#### OPatch is the utility tool with the help of that we can apply patches inside production DB. and opatch is the actual patch.
#### link of the key binaries for patching
*  https://drive.google.com/file/d/1tN7caVbQ0mVZyx_M-IhM54k8XtiTBctV/view?usp=drive_link
*  https://drive.google.com/file/d/1ZWgoWljq2bipPFjM1J1kN_BNRJhXw2ts/view?usp=drive_link
# How to start patching?
#### There are 4 steps of patching
1. Prerequisites:
* current patching status
* Download 19.30 RU patch
* Download OPATCH utility tool & place in server
* Unzip patch
* Unzip opatch utility tool.
* Ownership to respective directories 
2. patching
3. postpatching
4. issues


 