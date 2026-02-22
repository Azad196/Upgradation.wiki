## I want to upgrade:

* Source DB (12cR1 / 12.2) → zoho
* Target Version (19c) → prod home

* 19c ORACLE_HOME → /u01/app/oracle/product/19.0.0/dbhome_1
* 12c ORACLE_HOME → /u02/app/oracle/product/12.2.0/dbhome_1

### I will use `AutoUpgrade` (recommended by Oracle).

# Overview of Upgrade Method

We will use:

## `Oracle Database 19c AutoUpgrade utility`

AutoUpgrade:

* Pre-checks automatically
* Fixes issues
* Upgrades database
* Handles restart
* Handles timezone upgrade
* Creates restore point

# 1: Environment Preparation

## Check current database version (12c)

<img width="1052" height="230" alt="image" src="https://github.com/user-attachments/assets/18f1acc7-41a7-4bae-b616-437c9dc67181" />

## Make sure 19c home is properly installed

<img width="1013" height="193" alt="image" src="https://github.com/user-attachments/assets/703aa757-1abf-4564-8069-9df6460d3647" />

# 2: Check for AutoUpgrade Tool (if not present, we need to download)

<img width="991" height="77" alt="image" src="https://github.com/user-attachments/assets/f539c1b9-fca5-4cf7-ba7f-699bdf81983c" />

# 3. Lets make a table in u1 schema as we will check the table exists after upgradation.

<img width="938" height="137" alt="image" src="https://github.com/user-attachments/assets/e337612b-57b9-42c5-9690-bdffcee2a1e3" />

<img width="1441" height="106" alt="image" src="https://github.com/user-attachments/assets/72bb1496-941e-4384-9833-359b6316bfdd" />

<img width="877" height="103" alt="image" src="https://github.com/user-attachments/assets/ec1de65d-b198-4ace-8983-a73f074af9c5" />

<img width="927" height="135" alt="image" src="https://github.com/user-attachments/assets/eb1c66a8-4321-4b85-a848-839f717377b3" />

# 4. It is best practice to recompile invalid objects.

<img width="950" height="541" alt="image" src="https://github.com/user-attachments/assets/fc1c4b53-196e-4351-bcaf-d5adb6966953" />

<img width="1032" height="802" alt="image" src="https://github.com/user-attachments/assets/11bf2b62-a82d-47b2-8918-50d1c7103605" />

<img width="995" height="425" alt="image" src="https://github.com/user-attachments/assets/e9c9a112-cd07-40ec-997b-56492bf9ee34" />

# 5. Make sure recyclebin is empty if not then purge recyclebin:

<img width="930" height="137" alt="image" src="https://github.com/user-attachments/assets/b7c8b042-7b41-4cbd-a74e-13d4648e14f6" />

<img width="967" height="102" alt="image" src="https://github.com/user-attachments/assets/971c57ca-5608-4438-993c-fa2b90d308b1" />

# 6. Archive log must be ENABLED

<img width="911" height="176" alt="image" src="https://github.com/user-attachments/assets/d8ccc62d-f559-430b-a485-6aa187515b44" />

# 7. For upgradation to 19c, we must have Linux version greater than 7.7

<img width="1013" height="457" alt="image" src="https://github.com/user-attachments/assets/9bf93a42-a1c3-4a3c-a2a1-7202d148ef5b" />

# 8. Let us make one directory called ‘/u02/upgrade_to_19c/’ which will hold all the config files, log files during this upgrade.

<img width="932" height="125" alt="image" src="https://github.com/user-attachments/assets/539e1007-59a8-4231-a35a-48464852d278" />

# 9. Check the `java version`, it must be greater than `1.8`

<img width="1022" height="96" alt="image" src="https://github.com/user-attachments/assets/ec8debe8-f324-4c36-82a5-c5ba3cf92f77" />

# 10. Edit the sample config file as per situation.

<img width="1685" height="55" alt="image" src="https://github.com/user-attachments/assets/b98eded0-8c2c-49c2-8f73-ea552f1cc1ee" />

<img width="952" height="101" alt="image" src="https://github.com/user-attachments/assets/a6d7ed10-391f-4449-babc-0181e191a068" />

<img width="905" height="77" alt="image" src="https://github.com/user-attachments/assets/52562a96-e780-43c5-9e5c-87785c9330a4" />

### Where database name, source_home and target_home, sid is to be provided. Log locations to be provided as desired

<img width="952" height="786" alt="image" src="https://github.com/user-attachments/assets/88a3fd9a-47b2-46e4-8105-b225c4fcf977" />

# 11. Make sure database should be up and running, then run the analyze mode from upgrade_to_19c directory location:

<img width="1732" height="556" alt="image" src="https://github.com/user-attachments/assets/712dd24c-89bf-403b-94c4-361c71f5027a" />

# 12. Run Fixups (Optional but Recommended)

<img width="1740" height="338" alt="image" src="https://github.com/user-attachments/assets/ac43bf77-c1d4-4449-b54c-2adeedc3ec3e" />

<img width="1103" height="550" alt="image" src="https://github.com/user-attachments/assets/1774a8f8-1046-43af-ad43-2156f32f5575" />

# 13. Let us go for upgrade in deploy mode

<img width="1726" height="336" alt="image" src="https://github.com/user-attachments/assets/9e8e7844-66cc-4b55-92c7-94647ac8de1a" />

<img width="1098" height="182" alt="image" src="https://github.com/user-attachments/assets/9b9e0c07-b2d6-401d-b8ba-6253e7adfbb3" />

<img width="1062" height="512" alt="image" src="https://github.com/user-attachments/assets/47e1ebf9-81ad-4ed6-9864-518bb5f55ae1" />

<img width="1081" height="173" alt="image" src="https://github.com/user-attachments/assets/2893df6d-3785-4a23-a2d1-4018c6e8239e" />

<img width="1117" height="552" alt="image" src="https://github.com/user-attachments/assets/3d6fc0fb-0a2c-40f8-91ea-2ba679bc26e6" />

<img width="1106" height="211" alt="image" src="https://github.com/user-attachments/assets/79ba1f0c-80a3-4f4b-946e-b04d3e6a3f7e" />

<img width="1113" height="362" alt="image" src="https://github.com/user-attachments/assets/df3d6e2f-7e79-4f55-89f6-ae470eee96ed" />

### As we can see job for upgradation has been finished. Now let us do some port upgrade checks and jobs.

# 14. Let us do the post upgrade invalid object compilation and gather dictionary stats:

<img width="957" height="532" alt="image" src="https://github.com/user-attachments/assets/e0247855-51df-4aab-9106-7eac957ce63e" />

<img width="891" height="686" alt="image" src="https://github.com/user-attachments/assets/776115e9-8cc3-4c3f-9c3c-0982266207ef" />

<img width="997" height="103" alt="image" src="https://github.com/user-attachments/assets/56889814-e731-4f10-b13c-d33461ff5a3e" />

# 15. Let us check the timezone:

### In our case the current timezone and latest timezone is same so we need not to do anything. If it is found different then the current timezone need to be updated.

<img width="865" height="136" alt="image" src="https://github.com/user-attachments/assets/12666627-f3c6-4ecf-b1e4-a7afcf0e3075" />

<img width="977" height="198" alt="image" src="https://github.com/user-attachments/assets/c92c7f75-7542-4250-a308-2a0cbf8f9e13" />

# 16. Now check the database version and mode:

<img width="1016" height="433" alt="image" src="https://github.com/user-attachments/assets/1814a0e5-3d2f-4d38-9e0e-f8735d75a76f" />

# 17. As we can see our database has been upgraded to 19c but it is still compatible to 12.1.0.2.0 as we need confirmation from all application team for full compatibility and we still have a restrore point incase anything goes wrong with upgradation and we can always get back to backward with restore point.

<img width="1217" height="367" alt="image" src="https://github.com/user-attachments/assets/58a0f415-ce65-428a-8194-6facdd6f0147" />

# 18. If we get permission from client to set new compatibility of 19.0.0 we need to delete the restore point first and set the compatibility parameter to spfile and bounce the database to set compatibility:

<img width="1000" height="201" alt="image" src="https://github.com/user-attachments/assets/fde31ba8-1f47-48f7-94ef-751edc153b13" />

<img width="981" height="156" alt="image" src="https://github.com/user-attachments/assets/c510200f-53b8-44e6-b6ab-372a3463cd9d" />

<img width="868" height="100" alt="image" src="https://github.com/user-attachments/assets/2fb81d57-e445-48fc-8650-b20c15d125fa" />

<img width="1060" height="506" alt="image" src="https://github.com/user-attachments/assets/af0536c8-5496-45a0-815e-f3d5368283ca" />

### Finally our database is fully upgraded to 19c.