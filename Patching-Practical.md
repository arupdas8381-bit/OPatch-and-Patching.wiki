# Part 1. Download OPatch utility & patch file which you will apply & prerequisites of validation.
## Download Link:
1. Oracle 19c OPatch
   https://drive.google.com/file/d/1tN7caVbQ0mVZyx_M-IhM54k8XtiTBctV/view?usp=drive_link


2. Oracle 19c Patch
   https://drive.google.com/file/d/1ZWgoWljq2bipPFjM1J1kN_BNRJhXw2ts/view?usp=drive_link

## So we have oracle release version 19.3.0.0 we are going to update it to 19.15.0.0
<img width="1252" height="327" alt="image" src="https://github.com/user-attachments/assets/49e73fb0-3b72-4678-a051-1c0a726cb891" />

## so before start to applying patch we have to validate the previous patch update 
*  $ /u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch lsinv|grep desc
<img width="1412" height="187" alt="image" src="https://github.com/user-attachments/assets/2ffc50f5-d65a-4831-8fee-d545436aeeb1" />

## There are some prerequisites to validate the details let's check on those commands---
* select instance_NAME, host_name, version, version_full, status from v$instance;
<img width="1810" height="687" alt="image" src="https://github.com/user-attachments/assets/c47596c7-253f-4490-9371-b2ece7f2b384" />

## 2nd prerequisites is ---
* SQL> select name, db_unique_name, open_mode, database_role, log_mode, flashback_on from v$database;
<img width="1506" height="217" alt="image" src="https://github.com/user-attachments/assets/e0f45173-9708-406e-ad38-a7a58db5b27d" />

## 3rd prerequisites is ---
* SQL> select instance_name, status, database_status, startup_time from v$instance;
<img width="1192" height="207" alt="image" src="https://github.com/user-attachments/assets/bb9393f0-6046-4ea2-aca1-5d9a7097d516" />

## 4th prerequisites is to have count of INVALIDE objects
* select count(*) as invalid_objects from dba_objects where status = 'INVALID';
<img width="1252" height="202" alt="image" src="https://github.com/user-attachments/assets/9eab4a07-02cc-40fb-820d-8e27e286b2a0" />

* to revalidate the objects there are a command
1. $ find /u01 -name utlrp.sql
2. sqlplus / as sysdba
3. SQL> @/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/utlrp.sql
<img width="1472" height="767" alt="image" src="https://github.com/user-attachments/assets/42bad0bc-f2de-419f-903b-0a4355d4f97e" />
<img width="1917" height="771" alt="image" src="https://github.com/user-attachments/assets/37195fc4-8267-4f50-93f2-9fb191546e74" />
<img width="1222" height="772" alt="image" src="https://github.com/user-attachments/assets/c64545dc-248a-420d-9602-a82a8d4822b7" />

# Utility version & upgrade the OPatch utility
* know the utility version as per the instruction 'You must use the OPatch utility version 12.2.0.1.29 or later to apply this patch.'  
1. cd $ORACLE_HOME/OPatch
2. ./opatch version
<img width="1222" height="197" alt="image" src="https://github.com/user-attachments/assets/9495741e-0ae7-4e0b-b533-8eb49d5afb1b" />

* As the version is 12.2.0.1.17 we need to upgrade it 1st let's unzip the utility file for that open root on another terminal.
1. unzip -q -o p6880880_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1
2. to validate use command ls -ltrh|grep OPatch
3. change the ownership " chown -R oracle:oinstall OPatch/ "
<img width="1782" height="287" alt="image" src="https://github.com/user-attachments/assets/178e802e-16e9-44a4-a838-1beee918c60f" />
<img width="972" height="113" alt="image" src="https://github.com/user-attachments/assets/bd2fd243-6790-47e8-ba64-6aed2185dc7c" />
<img width="1257" height="90" alt="image" src="https://github.com/user-attachments/assets/559857be-05df-4635-9bd2-fd8c408ee8fd" />
<img width="837" height="162" alt="image" src="https://github.com/user-attachments/assets/b9a91fad-8577-4b07-93ff-79beded90249" />

# Another prerequisite to validate of oracle inventory to know weather all softwares are in sync or not
1. $ <ORACLE_HOME>/OPatch/opatch lsinventory -detail -oh <ORACLE_HOME>
<img width="1900" height="692" alt="image" src="https://github.com/user-attachments/assets/25e21b31-87d0-43f6-9716-2c05abe32cde" />
<img width="1828" height="767" alt="image" src="https://github.com/user-attachments/assets/f137b5b2-d1cc-4ed2-b973-10bb226500d3" />

# Unzip the patch and move it into a directory
1. unzip <the patch zip file> -d /p15/
3. chown -R oracle:oinstall 33859214/
<img width="1395" height="342" alt="image" src="https://github.com/user-attachments/assets/77373683-2d42-40a4-b92a-fa00b9bfbaee" />
<img width="886" height="417" alt="image" src="https://github.com/user-attachments/assets/d7a22284-836d-4240-b09b-c59f385175be" />

#  Run OPatch Conflict Check
1. As the Grid home user:
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33806152
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815596
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815607
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33911149
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33575402
2. For Oracle home, as home user:
* Set the $ORACLE_HOME veriable
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33806152
* $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815596
<img width="1908" height="632" alt="image" src="https://github.com/user-attachments/assets/efac04b1-d738-4670-929f-7fafc94000e2" />
<img width="1847" height="512" alt="image" src="https://github.com/user-attachments/assets/79d9ecc5-4d02-4eef-9e28-5212b34ea532" />

# Run OPatch System Space Check
* For patching activity minimum space required 8 GB
* if this prereq run properly then you have sufficient space for patching activity
*  For Grid Infrastructure home, as home user:
1. Create file /tmp/patch_list_gihome.txt with the following content:
* cat /tmp/patch_list_gihome.txt
* <UNZIPPED_PATCH_LOCATION>/33803476/33806152
* <UNZIPPED_PATCH_LOCATION>/33803476/33815596
* <UNZIPPED_PATCH_LOCATION>/33803476/33815607
* <UNZIPPED_PATCH_LOCATION>/33803476/33911149
* <UNZIPPED_PATCH_LOCATION>/33803476/33575402
2. Run the OPatch command to check if enough free space is available in the Grid Infrastructure home:
* $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_gihome.txt
* For Oracle home, as home user:
1. Create file /tmp/patch_list_dbhome.txt with the following content:
* cat /tmp/patch_list_dbhome.txt
* <UNZIPPED_PATCH_LOCATION>/33803476/33806152
* <UNZIPPED_PATCH_LOCATION>/33803476/33815596
2. Run OPatch command to check if enough free space is available in the Oracle home:
* $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
<img width="1437" height="101" alt="image" src="https://github.com/user-attachments/assets/9e15a1cc-b74c-47d7-a371-1045f0c46980" />
<img width="905" height="752" alt="image" src="https://github.com/user-attachments/assets/d6a52c2b-791a-4feb-ad4f-ee14b992e637" />
<img width="1895" height="507" alt="image" src="https://github.com/user-attachments/assets/f447d30b-30ac-4c66-93dc-d1388132404f" />

# To make any activities without any interruption and process it very smoothly we use screen session
* $ su root
* # yum install screen
* $ screen -ls 
* you can see there is no screen attached now if you run ' $ screen -S <any random name>' a screen will create for particular activity so you don't have to worry if any interruption happens. 
<img width="1897" height="686" alt="image" src="https://github.com/user-attachments/assets/3d16ac6b-c35a-400f-847a-40614a188a04" />
<img width="1907" height="477" alt="image" src="https://github.com/user-attachments/assets/8b773d54-01e7-438c-9f5e-9f96a355958c" />
<img width="1882" height="162" alt="image" src="https://github.com/user-attachments/assets/46d72533-13de-4024-bba0-1319f4f723b5" />
<img width="1508" height="302" alt="image" src="https://github.com/user-attachments/assets/d0c773eb-6aee-4729-8118-53d1f8a9dad1" />

#  Patch Installation
* cd <UNZIPPED_PATCH_LOCATION>/33803476/33806152
* <opatch location>/opatch apply
<img width="1917" height="161" alt="image" src="https://github.com/user-attachments/assets/ed479c7d-703e-48bf-9044-8f0deb7b7fc4" />
<img width="1867" height="467" alt="image" src="https://github.com/user-attachments/assets/779af690-1885-4330-8b1a-c2a1b1bb0529" />
<img width="1918" height="567" alt="image" src="https://github.com/user-attachments/assets/065b03a0-7db7-485a-a568-791fd07a9e09" />
<img width="1895" height="761" alt="image" src="https://github.com/user-attachments/assets/78f96a28-924f-4c87-9dd9-8b47c41e30a1" />


