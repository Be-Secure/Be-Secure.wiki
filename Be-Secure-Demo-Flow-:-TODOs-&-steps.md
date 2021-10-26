# Variable List

| Description                                                                                                                                                   | Host env var                     | Ansible var name             | BeSman script vars                   | Type                  | Default                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|------------------------------|--------------------------------------|-----------------------|------------------------------------------------|
|                                                                                                                                                               |                                  |                              |                                      | (Mandatory/optional)  |                                                |
| User with permission to launch oah environments                                                                                                               | OAH_USER                         | oah_user                     | BES_USER                             | M                     | Picks up current user or sets to vagrant       |
| Specifies OS type for the VM                                                                                                                                  | vagrant_box                      | vagrant_box                  | NA                                   | M                     | hashicorp/bionic64                             |
| The root user of the VM                                                                                                                                       | vagrant_user                     | vagrant_user                 | NA                                   | M                     | vagrant                                        |
| The name of the host vm                                                                                                                                       | vagrant_hostname                 | vagrant_hostname             | NA                                   | M                     | oah-bes-vm                                     |
| The web server software to use.                                                                                                                               | drupalvm_webserver               | oah_env_webserver            | BESMAN_ENV_WEBSERVER                 | O                     | Apache                                         |
| The database system to use.                                                                                                                                   | drupal_db_backend                | oah_env_db_backend           | BESMAN_ENV_DB_BACKENED               | O                     | mysql                                          |
| Setting this flag to true allows the user to install drupal using composer                                                                                    | drupal_build_composer            | oah_build_composer           | BESMAN_ENV_BUILD_COMPOSER            | O                     | false                                          |
| Path under which composer.json fie resides                                                                                                                    | drupal_composer_path             | oah_composer_path            | BESMAN_ENV_COMPOSER_PATH             | O                     | Inside the provisioned Drupal environment      |
| Version of drupal code base that composer downed.                                                                                                             |  drupal_composer_project_package | oah_composer_project_package |  BESMAN_ENV_COMPOSER_PROJECT_PACKAGE | o                     |  drupal/recommended-project:^9@dev             |
|                                                                                                                                                               |                                  |                              |                                      |                       |                                                |
| Setting path under which drupal get installed.                                                                                                                | drupal_composer_install_dir      | oah_composer_install_dir     |  BESMAN_ENV_COMPOSER_INSTALL_DIR     | O                     | /var/www/html/drupal                           |
| select the type of relase package(stable, dev etc. )                                                                                                          | drupal_composer_project_options  | oah_composer_project_options | BESMAN_ENV_COMPOSER_PROJECT_OPTIONS  | O                     | -prefer-dist --stability dev --no-interaction' |
|                                                                                                                                                               |                                  |                              |                                      |                       |                                                |
| Set this to 'false' if you don't need to install drupal (using the drupal_*    settings below), but instead copy down a database (e.g. using drush sql-sync). | drupal_install_site              | oah_install_site             | BESMAN_ENV_INSTALL_SITE              | O                     |  true                                          |
| Main Drupal data path                                                                                                                                         | drupal_core_path                 | oah_core_path                | BESMAN_ENV_CORE_PATH                 | M                     | /var/www/drupal/web                            |
| Drupal user with admin privilage                                                                                                                              | drupal_core_owner                | oah_core_owner               | BESMAN_ENV_CORE_OWNER                | M                     | vagrant                                        |
| data base username                                                                                                                                            | drupal_db_user                   | oah_db_user                  | BESMAN_ENV_DB_USER                   | M                     | drupal                                         |
| data base password                                                                                                                                            | drupal_db_password               | oah_db_password              | BESMAN_ENV_DB_PASSWORD               | M                     | drupal                                         |
| data base name of drupal app                                                                                                                                  | drupal_db_name                   | oah_db_name                  | BESMAN_ENV_DB_NAME                   | M                     | drupal                                         |
| host/hostname for drupal                                                                                                                                      | drupal_db_host                   | oah_db_host                  | BESMAN_ENV_DB_HOST                   | M                     | localhost                                      |
| Latest major version of Drupal application                                                                                                                    | drupal_major_version             | oah_major_version            | BESMAN_ENV_MAJOR_VERSION             | O                     | latest version (Currnet 9)                     |
| Domain name Drupal                                                                                                                                            | drupal_domain                    | oah_domain                   | BESMAN_ENV_DOMAIN                    | O                     | oah-bes-vm                                     |
| Drupal site name                                                                                                                                              | drupal_site_name                 | oah_site_name                | BESMAN_ENV_SITE_NAME                 | O                     | Drupal                                         |
| Provision for setting drupal profile while install                                                                                                            | drupal_install_profile           | oah_install_profile          | BESMAN_ENV_INSTALL_PROFILE           | O                     | standard                                       |
| List of module names to be work with drupal                                                                                                                   | drupal_enable_modules            | oah_enable_modules           | BESMAN_ENV_ENABLE_MODULES            | O                     | devel                                          |
| Drupal app account user name                                                                                                                                  | drupal_account_name              | oah_account_name             | BESMAN_ENV_ACCOUNT_NAME              | O                     | admin                                          |
| Drupal app account user password                                                                                                                              | drupal_account_pass              | oah_account_pass             | BESMAN_ENV_ACCOUNT_PASS              | O                     | admin                                          |

![demo flow](./demo_flow.png)

`Steps 1.1 - 1.3 are done for 15 projects. `

## 1.4.  List BeSman environments

* We will list out the available BeSman environments for the selected project. 
* The environments can be classified into RT & BT environments.
* These lists can be made as a link to the README file of oah-bes-vm which contains the steps to bring up the VM.
* TODO
    * Create a table to list down 
        * The available BeSman environments with infos - Name of the environment, Type of the environment & Version of the project we are using
        * available patches for the exploits.
            * Should contain details like - Vulnerability, Details of exploit, Date of patch created etc.
        * Write a code snippet to automatically fetch and display the details of available BeSman environments for each project.
            * Should also fetch details like - Name of the environment, Type & Version of the project used.
        * Write a code snippet to automatically fetch and display the details of available BeSman environment patches for each project.

**Expected Output**

| Environment Name | Environment Type | Version of project used | Vulnerability exploited  | Details of the exploit | Availability of patches | Date of patch published |
|------------------|------------------|-------------------------|--------------------------|------------------------|-------------------------|-------------------------|
|                  |                  |                         |                          |                        |                         |                         |

## 2) Red Teaming

 

### 2.1) Launch OAH-BeS-VM/OAH-BeS-Cluster

 

* Launch oah-bes-vm with BeSman installed in it. 
* TODO
    * List ansible roles you will include in the vm. - (Need to identify ansible roles other than - role for 1) BeSman, 2) IDE, 3) ubuntu desktop, 4) Jupyter)
    * Have an ansible role to install Jupyter notebooks https://jupyter.org/install
    * ​Modify the vagrant file for oah-bes-vm to spin up two environments.
    * Create an ansible role for installing Jupyter notebooks.
 
**Expected Input**:  Vagrant user, IP, Version of application, VM home path and mentioned roles. 
**Expected Output**:  Spin up one or two VMs with Ansible roles installed which include Jupyter, besman, Desktop, docker etc. 

### 2.2) List BeSman env

 

User runs _$bes list_ command to list out the available RT/BT environments. 

Expected Outputs ->

bes-drupal-RT-env 0.0.1

bes-drupal-BT-env 0.0.1

* TODO
    * ​Modify the code for $ bes list command to differentiate the output, from rest of the environments, for BeSman RT/BT environments while displaying it.

**Expected Input**
Repository which  contains the environment details. 

**Expected Output**:
List of available environments. 
 

### 2.3) Launches the selected env

 

* User runs a command to launch the attacking app and target app. 
* These can be brought up on multiple ports inside the same VM or on a cluster of VMs. 
* Need to identify firewalls/proxy software tools. (We are not clear on how to configure the same.)
* ​Need to identify how to establish communication link b/w attacking application and target sapplication.
* ​TODOs,
    * list the bes command to be executed in each bes shell.
    * Command to setting up and configure the target app.
    * Command to setting up and configure the attacking app.
    * Identify the firewalls/proxy software tools.
    * understand is the working and set up.
    * setting of firewalls/proxy
    * enable communication between attacking and target apps.
 



**Expected Input**:

Application name, version, port 



**Expected Output**:
Spin up the applications



### 2.4) List available playbooks 

 

After the user runs the command on step 2.3, he also gets a list of the available playbooks for each vulnerability.(Assumption - We won't have any available playbooks).
TODO

* develop command to check and list playbooks.
    **Expected input**: repository  which contains published playbook 
* develop command to onboard new playbooks.
    **Expected input**: CVE id and Vulnerability type (eg. sql-injection, XSS etc.)
* Modify the Help command/switch for in-shell info about listing/onboard cmd.

**Expected Output**:
List of playbooks for each vulnerability exploited (initial output will blank)
 

### 2.5) Create new RT playbook to demonstrate exploit.

We can create a new RT playbook with a set of scripts to demonstrate the known exploit of the target application brought up on step 2.3. (Dependency - This can only be done through a command-line else create a diagram to depict the steps used for the exploit as the playbook)



Todos
* Identify and create a list of the vulnerabilities existing in the project.
* identify the possible ways to use the vulnerability as exploit.
* simulate a manual exploit process with the vulnerability.
* develop script/playbook based on this manual process.
* test and fine tune the playbook
* integrate with Jupiter notebook

**Expected input**:  Selected Play book

**Expected output**: Exploit details.


 

### 2.6) Publish new RT playbooks

Runs a bes command to publish the RT playbook created on step 2.5 to the list of RT playbooks.
Replace the current version with a newer version of the target application to demonstrate the incapability of the created RT playbook.(This can be done for the demo)
.              

How can a person utilize a non-codified playbook if we are listing it in step 2.4. 
This can be part of a Jupyter notebook. https://jupyter.org/


**Expected input**:  Name and version of playbook, and repo details.

**Expected output**: Same as Expected output of 1.4
