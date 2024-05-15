#### <a name="_30j0zll"></a>Objective
This document details the installation of the Bebbo CMS framework in a new environment. It is a semi-automated process, where components and features will be included in the package by default and content/data has to be added manually through the Drupal interfaces.
#### <a name="_1fob9te"></a>Prerequisites

The CMS framework requires the following prerequisites:

1) OS with Lamp Stack
   1) For Windows users: [xampp](https://www.apachefriends.org/download.html) or [wamp](https://www.wampserver.com/en/download-wampserver-64bits/) 
   1) For Linux users: [lamp](https://bitnami.com/stack/lamp/installer) or [xampp](https://www.apachefriends.org/download.html) 
   1) Latest Tool used : [wsl](https://docs.lando.dev/guides/setup-lando-on-windows-with-wsl-2.html)
1) Composer v2.5.8
1) Drush v10.6.2
1) Drupal 10.1.2
1) CKEDITOR library
1) Minimum 500 MB empty space is required.


This section details the installation of the prerequisites.

1. Download and install XAMPP from [ ](https://www.apachefriends.org/download.html)<https://www.apachefriends.org/download.html>. Recommended version for Windows is 8.1.17. Make sure to choose the XAMPP installer based on your operating system. 

   Click OK to the below warning message: 

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 001](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/90c0fddf-4903-4a0b-ace2-c2d5a1b7f8f9)

   Let’s assume you install it on a C drive.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 002](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/5cdb4af0-9f8c-4eae-836c-cfe611a5bc0b)

   [Please enable the PHP OPCODE CACHING module](https://odan.github.io/2017/02/05/xampp-how-to-enable-php-opcache.html). (Paste zend\_extension=php\_opcache.dll below [opcache])

   Click on Config button in XAMPP control panel and open my.ini file. Set the max\_allowed\_packet to 100M. 

2. Install Composer:  Follow the instructions mentioned in the below link 
   1. For Windows:  https://getcomposer.org/doc/00-intro.md#installation-windows  (Here is more detailed info: <https://thecodedeveloper.com/install-composer-windows-xampp/>)
   1. For Linux: <https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx>
   1. Optional - global composer installation from <https://getcomposer.org/doc/00-intro.md#globally>. If you face any issues or global installation fails, you may need to replace `composer` with `php composer.phar` for your setup.

3. Install Drush: execute the following command in terminal: composer global require drush/drush

4. Install Drupal: To Download Drupal through composer execute the following command in terminal: 

   composer create-project drupal/recommended-project:{version} {folder name}.

   For example go to C:\xampp\htdocs and run below command in CMD: 

   composer create-project drupal/recommended-project: 10.1.2 bebbo

   Click ‘y’ to continue installation. 

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 003](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/27e83140-7fde-46c6-9634-6db08be71322)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 004](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/82e007f6-13fe-4046-86e7-1a519fa15dd1)

5. Install CKEDITOR: Download the CKEDITOR library from <https://github.com/ckeditor/ckeditor5.git>.

   Go to C:\xampp\htdocs\bebbo\web and make a “libraries” folder if it does not already exist. Unzip ckeditor library into libraries folder as ckeditor.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 005](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/a08dfce5-80f8-4574-94ef-e9f30062fa85)

#### <a name="_tyjcwt"></a>Install Bebbo CMS

The procedures below describe the steps involved in installing the framework following Drupal.

Download Bebo App profile from [drive link ](https://drive.google.com/drive/folders/1nwyIAqjW3k7dtmtc_q12DDJx9blVEgzu)

1. Unzip bebbo\_app\_profile into “profiles” folder as shown below:

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 006](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/1aa2cc60-6076-4897-ac09-154aab5b03cd)

2. Make sure both Apache and MySQL are started in the XAMPP tool. Click the Admin button of MySQL as shown below. 

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 007](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/4f333da1-c0bd-4a10-9c7b-b7c164fb7de7)

3. It should open <http://localhost/phpmyadmin> page. Create new database called bebbo.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 008](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/eaab2d0b-3ca2-4a88-8df8-c57c2223cabb)

4. Please go to <http://localhost/bebbo/web>.

   Select the  'Bebbo App Framework V1.0' from the installation screen.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 009](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/b0d3e645-c314-4008-8ee4-f416438953eb)

5. Enter the database configuration details and then click on the 'Save and continue' button.

   In our example: Database name: bebbo, username: root, password is empty.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 010](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/612ffb8f-ca73-4dfd-8fed-0c89b0f3fb72)

6. Then Provide the basic site details like site name , time zone and admin credentials

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 011](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/d30c0e8d-b8bc-440c-bef1-dafe8a19f520)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 012](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/6aa129d1-6701-4ed3-ad73-31c67b641f96)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 013](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/c6dd73ed-c93e-48b4-b3ba-fcdfed34c246)

7. After successful installation, users will be redirected to the home page of the new installation.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 014](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/d771e2ea-86f2-438b-b878-f099753ed896)

#### <a name="_pg4rz98mp2o6"></a>How to add menu
After the profile installation, the menu mentioned in the below table has to be added.

1. Login as admin and click ‘Structure’ and select the “Menus” option

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 015](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/293d0793-9207-4eed-ac58-c7927b248339)

2. Select the “Editorial Menu“ Edit button

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 016](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/7ac65f07-47a8-4dba-a631-e8c0c48447d0)

3. Title denotes the Menu Name and Administrative summary denotes the menu description.

   Click on the Add Link button and add required menu items as mentioned below.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 017](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/ed441b5c-a612-48fb-8008-0b3177a0e5c0)

4. Enter the Menu details and click on the save button.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 018](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/e3e6f773-6113-470d-a3be-1a5442aa0c44)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 019](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/67fd49bf-7f67-4efb-9466-5351c0835774)

#### <a name="_ofg06d9palsc"></a>How to add global admin
Steps to create a new Global Admin user: 

1. Click on the “People” and select the “Add user” option.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 020](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/df6cdfdf-2125-4b2f-bbe6-c53951f6898c)

2. Enter the user email address, user name, password, role and assign all the language permissions to the global admin role then click on the “Create account” button.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 021](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/4a8c200a-b662-4a72-8864-ea9a8b427ed4)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 022](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/b227d5c2-509d-4b72-91fc-dbd81b8d3eda)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 023](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/ab90c752-d947-4d18-9cf7-476a7835f248)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 024](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/80553d34-a143-4c3c-b0e0-341896fd58cb)

   Note: For Global Admin, please select all languages. 

   The following content can be added by the Global Admin

   1) All Taxonomy Terms 
   1) Add Languages
   1) Add Country
   1) Add Country User: Country Admin, Sr. Editor, Editor and SME.