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

<img width="1142" height="341" alt="image" src="https://github.com/user-attachments/assets/16ca2660-8346-437b-9ceb-b34ad2f02685" />

<img width="1086" height="382" alt="image" src="https://github.com/user-attachments/assets/8271fda4-996e-4b1f-99ee-f24154acb1f4" />

<img width="1117" height="552" alt="image" src="https://github.com/user-attachments/assets/3d6fc0fb-0a2c-40f8-91ea-2ba679bc26e6" />

