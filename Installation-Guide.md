### <a name="_c9pn5iltppb"></a>Installation Guide
#### <a name="_30j0zll"></a>Objective
This document details the installation of the Bebbo CMS framework in a new environment. It is a semi-automated process, where components and features will be included in the package by default and content/data has to be added manually through the Drupal interfaces.
#### <a name="_1fob9te"></a>Prerequisites

The CMS framework requires the following prerequisites:

1) OS with Lamp Stack
   1) For Windows users: [xampp](https://www.apachefriends.org/download.html) or [wamp](https://www.wampserver.com/en/download-wampserver-64bits/) 
   1) For Linux users: [lamp](https://bitnami.com/stack/lamp/installer) or [xampp](https://www.apachefriends.org/download.html) 
   1) Latest Tool used : [wsl](https://docs.lando.dev/guides/setup-lando-on-windows-with-wsl-2.html)
1) Composer
1) Drush 
1) Drupal
1) CKEDITOR library
1) Minimum 500 MB empty space is required.


This section details the installation of the prerequisites.

1. Download and install XAMPP from [ ](https://www.apachefriends.org/download.html)<https://www.apachefriends.org/download.html>. Recommended version for Windows is 7.4.28. Make sure to choose the XAMPP installer based on your operating system. 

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

   composer create-project drupal/recommended-project: 8.9.14 bebbo

   Click ‘y’ to continue installation. 

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 003](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/27e83140-7fde-46c6-9634-6db08be71322)

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 004](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/82e007f6-13fe-4046-86e7-1a519fa15dd1)

5. Install CKEDITOR: Download the CKEDITOR library from <https://github.com/ckeditor/ckeditor4.git>.

   Go to C:\xampp\htdocs\bebbo\web and make a “libraries” folder if it does not already exist. Unzip ckeditor library into libraries folder as ckeditor.

   ![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 005](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/a08dfce5-80f8-4574-94ef-e9f30062fa85)