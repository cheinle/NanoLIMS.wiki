#Table of Contents

* [Install Apache MySQL and PHP](#install-apache-mysql-and-php) 							
* [Download Files From Github](#download-files-from-github)
* [Security - Where To Store Passwords](#security---where-to-store-database-connection--permissions-)
* [Creating Admin User](#creating-admin-user)
* [Creating More Users](#creating-more-users)
* [How to Customize Colors and Homepage Picture](#how-to-customize-colors-and-homepage-picture)
* [Set-up Freezer Storage](#set-up-freezer-storage)
* [Set-up Sample Types](#set-up-sample-types)
* [Approve Project Names As Needed](#approve-project-names-as-needed)
* [Add Dropdown Options](#add-dropdown-options)
* [Update Dropdown Options](#update-dropdown-options)
* [Change Visibility](#change-visibility)
* [Create Custom Fields](#create-custom-fields)
* [Disclaimer](#disclaimer)

# Install Apache MySQL and PHP
NanoLIMS tested using XAMPP on Windows 7 & 8 and LAMPP stack on CentOS release 6.6 (Final)

Development: XAMPP v3.2.1 - Apache 2.4.10, MySQL 5.6.20, PHP 5.5.15, phpmyadmin 4.2.7.1  
Production: LAMPP - Apache 2.2.15 , MySQL 5.5.43, PHP 5.5.25, phpmyadmin 4.4.9  

_\*assumes mail feature is set up in php configurations (used for password reset, project name approval requests, and user registration)_

_\*\*for tutorial on installing LAMPP stacks for your specific OS, search for ‘install LAMP stack on [my os]’ in your web browser. Digital Ocean often has good step by step instructions_

# Download Files From Github  
Grab zip file of the NanoLIMS repository from Github  
Open your web browser and go to https://github.com/cheinle/NanoLIMS  

Click on the green ‘Clone or download’ button on the right hand side of the page and choose to ‘Download Zip’. You should now have a file called - ‘NanoLIMS-master.zip’. Move this file to an easily accessible place. For our example we will place on our desktop

Move zip file to remote server (if needed) and unzip file
Open your terminal and go to the directory in which you stored your ‘NanoLIMS-master.zip’ (xterminal on mac or can download and use putty’s psftp @ http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html on windows
> cd /Username/desktop/

_\*can use lcd if on psftp (lcd for local change directory)_

Login using sftp to your remote server 
> sftp username@remote_hostname_or_IP

Change directories on your remote server to your document root directory 
> cd  /path/to/my/document_root

This is the directory where your website files are stored. This can be different for different servers. If you are using CENTOS and are uncertain of your document root you can use the following command to find it:
> grep -i 'DocumentRoot' /etc/httpd/conf/httpd.conf

If you are using a hosted service, please check their documentation for which folder is your hosted folder. For our example our document root will be the folder ‘/var/www/html’

Use the put command to move the ‘NanoLIMS-master.zip’ file from your local computer  to the document root directory of your remote server
>  put NanoLIMS-master.zip

Unzip ‘NanoLIMS-master.zip’ and rename file to ‘nanolims’
> unzip NanoLIMS-master.zip
> mv NanoLIMS-master nanolims

### Set paths for NanoLIMS by telling it where you put your nanolims folder
If stored in a subdirectory of document root directory, set path to these files at the top of the page in variable $path_to_webroot in login.php near ‘Set Variable For Document Root Path’ and variable $logout_path in path.php. This will be the path from your document root directory to any subdirectory within it

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

> cd nanolims
> vi login.php

_If using vi editor, type 'i' to begin editing document. Change variable $path_in_webroot , save and exit using [esc] : wq [enter]_

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path.PNG]]

> vi path.php

_If using vi editor, type 'i' to begin editing document. Change variable $logout_path, save and exit using [esc] : wq [enter]_

Change $site_url in password_reset/forgot_passwordck.php to your domain name (www.example.com) or host ip address. This is used to create email to send to user for re-setting password.  
Ex: $site_url = “[domain name of my website or host ip address]/password_reset/”;

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/site_url.png]]

>  vi password_reset/forgot_passwordck.php

_If using vi editor, type 'i' to begin editing document. Change variable for $site_url save and exit using [esc] : wq [enter]_


### Separate ‘Important Accessories.zip’ from files and remove from webroot
Open nanolims directory (if not already inside)

Move ‘Important Accessories.zip’ out of webroot

Zip file contains four files: database_schema.pdf, nanolims_empty.sql, nanolims_demo.sql, and example_connection.txt
> sudo mv Important Accessories.zip ../../     Or    Ex: > mv Important Accessories.zip /var/www/

Unzip 
> sudo unzip ../../Important Accessories.zip

# Security - Where To Store Database Connection & Permissions \*
### Store connection to database in file above the document root folder so that it is not exposed to the web (Example of connection is in example_connection.txt)
If you are in your document root folder, change directories to one directory level outside of the document root directory
> cd ../
Ex: cd /var/www/

Then make a directory called nanolims_config
> sudo mkdir nanolims_config 

Make a file called connection.txt and copy the contents of ‘example_connection.txt’ (stored in the Important Accessories.zip file just unzipped) to it (we will edit this later). Do this by copying the 'example_connection.txt' file from the Important Accessories directory into your nanolims_config folder

> cd /var/www/Important Accessories/
> sudo cp example_connection.txt /var/www/nanolims_config/connection.txt

Change back to nanolims_config folder

> cd /var/www/nanolims_config/

Ensure read permissions for ‘other’ user on connection.txt
> sudo chmod o+r connection.txt

Find the path to to connection.txt and note it
>pwd
Ex: < /var/www/nanolims_config/
So full path is /var/www/nanolims_config/connection.txt 

Change back to nanolims folder and edit ‘database_connection.php’

Ex: > cd /var/www/html/nanolims/

Replace ‘include('/my/connection/path/example_connection.txt');’ to the path where your new connection.txt is stored and save
Ex: include('/var/www/nanolims_config/connection.txt');

### Ensure read and write access for the following files for user ‘other’:
(Each command assumes you are in nanolims directory and that you have the correct system privileges to edit file permissions)

* /sequencing/sequencing_sample_submission_forms/ , sequencing_form.xlsx, and document_name.xls

> cd sequencing/
> chmod o+rw sequencing_form.xlsx

* /query_samples/document_name.xls

> cd query_samples/
> chmod o+rw document_name.xls

* /labels/document_name.xls

> cd labels/
> chmod o+rw document_name.xls

# Upload Database Structure
## DEMO:Import nanolims_demo.sql to MYSQL
Sign into your sql database from your ‘Important Accessories’ directory using either your mysql root user or an admin user with full privileges (now located one directory outside of document root Ex: /var/www/Important Accessories)
> mysql -u [username] -p

Create a new database
> CREATE DATABASE nanolims_demo;

Import sql file found in the ‘Important Accessories.zip’ file
> USE nanolims_demo;  

> source nanolims_demo.sql;

Create a new user just for NanoLIMS  to use 
> CREATE USER 'nanolims'@'localhost' IDENTIFIED BY '[password]';

Grant permissions to user to the new database  
> GRANT INSERT ON nanolims_demo.* TO 'nanolims'@'localhost';  

> GRANT SELECT ON nanolims_demo.* TO 'nanolims'@'localhost';   

> GRANT UPDATE ON nanolims_demo.* TO 'nanolims'@'localhost';    

_Do to differences in copy/paste functions to MYSQL, ensure ‘ are all apostrophe or all single quotes (and not backticks)_

Reload all privileges
> FLUSH PRIVILEGES;  

Check Grants were successful 
> SHOW GRANTS FOR 'nanolims'@'localhost';  

Should see: 

mysql> SHOW GRANTS FOR 'nanolims'@'localhost';
+---------------------------------------------------------------------------+  
| Grants for nanolims@localhost                                             |  
+---------------------------------------------------------------------------+  
| GRANT USAGE ON *.* TO 'nanolims'@'localhost'                              |  
| GRANT INSERT,SELECT,UPDATE ON `nanolims_demo`.* TO 'nanolims'@'localhost' |  
+---------------------------------------------------------------------------+  


Exit MySQL
> exit

Update connection.txt previously mentioned in ‘Security - Where To Store Database Connection & Permissions’ portion of the manual with your newly created user, password, and database name

$dbc=@mysqli_connect('localhost','nanolims','[password]','nanolims_demo') or die ('Could not connect to the database because:'.mysqli_connect_error());

Go to http://[myipaddress]/[path from document root to nanolims folder]/nanolims/login.php  

Ex: http://localhost/nanolims/login.php 

Login page should now display

Continue onto Create Admin User portion of manual to login and view pre populated projects and samples 

## Live: Import nanolims_empty.sql to MYSQL
Sign into your sql database from your ‘Important Accessories’ directory using either your mysql root user or an admin user with full privileges (now located one directory outside of document root Ex: /var/www/Important Accessories)
> mysql -u [username] -p

Create a new database
> CREATE DATABASE nanolims;

Import sql file found in the ‘Important Accessories.zip’ file
> USE nanolims;  

> source nanolims_empty.sql;

Create a new user just for NanoLIMS  to use (only if not created for Demo) 
> CREATE USER 'nanolims'@'localhost' IDENTIFIED BY '[password]'  

Grant permissions to user to the new database  
> GRANT INSERT ON nanolims.* TO 'nanolims'@'localhost';  

> GRANT SELECT ON nanolims.* TO 'nanolims'@'localhost'; 

> GRANT UPDATE ON nanolims.* TO 'nanolims'@'localhost'; 

_Do to differences in copy/paste functions to MYSQL, ensure ‘ are all apostrophe or all single quotes (and not backticks)_


Reload all privileges
>FLUSH PRIVILEGES;

Check Grants were successful 
> SHOW GRANTS FOR 'nanolims'@'localhost';  

Should see: 

mysql> SHOW GRANTS FOR 'nanolims'@'localhost';
+---------------------------------------------------------------------------+  
| Grants for nanolims@localhost                                             |  
+---------------------------------------------------------------------------+  
| GRANT USAGE ON *.* TO 'nanolims'@'localhost'                              |  
| GRANT INSERT,SELECT,UPDATE ON `nanolims`.* TO 'nanolims'@'localhost'      |  
+---------------------------------------------------------------------------+  

Exit MySQL
> exit

Update connection.txt previously mentioned in ‘Security - Where To Store Database Connection & Permissions’ portion of the manual with your newly created user, password, and database name

$dbc=@mysqli_connect('localhost','nanolims','[password]','nanolims') or die ('Could not connect to the database because:'.mysqli_connect_error());

Go to http://[myipaddress]/[path from document root to nanolims folder]/nanolims/login.php  

Ex: http://localhost/nanolims/login.php 

Login page should now display

Continue onto Create Admin User portion of manual to login and view pre populated projects and samples 

# Creating Admin User	
In your web browser go to http://[myipaddress]/[path from document root to nanolims folder]/nanolims/login.php 
Ex: http://localhost/nanolims/login.php 

Select ‘Create an account’ 

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/create_an_account.png]]

Enter account details and check the checkbox ‘Sign-Up As System Admin’

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/signup.png]]


If you are the first user in the database you are now the system admin and also the only user. All other new users,including any new alternative system admin, will follow the same steps but an email approval will be sent to you to activate their accounts. 

Please check junk mail and spam filters for registration emails sent by server. For first user, email will not be sent. Please proceed to sign in. 

Alternatively, admins can create new users in the webUI using the ‘Add Users’ feature under ‘Admin Tools’

## Activating User Accounts:
Once you receive an email notification for adding a new user, login with your username and password and select ‘Admin Tools’ from the toolbar and then select ‘Change Visibility’  from the dropdown 

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/activate_user.png]]


Use ‘Option2: Make Visible’, to  activate your user. Select Table Name ‘user’ and then select the user’s email address from ‘Field Value Name’ dropdown. Select Yes or No if the user should be added as an admin in dropdown ‘Admin?’, granting them access to the Admin Tools. Manually send an email to user letting them know their account has been activated

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/activate_user2.png]]

# Creating More Users
Admins can create new users in the webUI using the ‘Add Users’ feature under ‘Admin Tools’

# How To Customize Colors and Homepage Picture
Colors can be edited in config/css.php

Homepage photo can be edited in body.homepage{} block of Home Page section. Place photo in images directory

Background color can be edited in body{} block of Home Page section

Navigation bar colors can be edited in Navigation Bar section

Login page background can be changed in aquired/assets/img/bg. Login rotates through 4 images. Upload image and rename to 1.jpg-4.jpg

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/css.png]]

# Set-up Freezer Storage
Select ‘Admin Tools’ from main toolbar
Select ‘Add Freezer/Drawer’ from dropdown

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/freezer.png]]

### To add Freezer Names  
Select ‘Add Freezers’ from dropdown  

Enter Freezer name in ‘New Freezer Name’ input  

Click ‘Submit Button

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/freezer2.png]]


### To add Drawer Names
Select ‘Add Drawers’ from dropdown  

Enter Drawer name in ‘New Drawer Name’ input  

Click ‘Submit Button

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/drawer.png]]

### To link Drawers to Freezers
Select ‘Connect Drawers To Freezers’ from dropdown  

Select a Freezer Name from ‘Pick A Freezer’ dropdown for which you would like to link specific drawers to  

Select a Drawer Name from ‘Pick A Freezer’ dropdown for which you would like to assiciate with the above named freezer  

Click Submit button. Repeat as needed

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/freezer_drawer.png]]

# Set-up Sample Types
Select ‘Add Sample Type’ from ‘Admin Tools’ on the main toolbar

Fill in form. Note that Sample Type ID will be used to build the unique sample names ([YYYY/MM/DD][Project Name][Sample Type][3-digit sample number]). This allows the user to quickly identify which sample type it is.  

For example:  
Sample Type Name: Fungal  
Sample Type ID: F  

Sample Name: 2015/10/21MyFirstProjectF001

_Note: Sample types P (pooling) and B (sterilization blank) come already populated. 
Blank-Sterilization sample types are currently are set to have no sampling duration regardless of what is input_

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/sample_type.png]]

# Approve Project Names As Needed
Once a user has requested a project name to be added to the database, the admin will be sent an email with this information

Login and select ‘Admin Tools’ and then select ‘Add Project Name’

Fill out information using the information in the email sent to you. Email user separately, before entering any information, if there are any questions. An email will automatically be generated to notify the user that their project name has been approved and entered, once you submit the form

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/add_project_admin.png]]

# Add Dropdown Options
Admins can quickly add options to any dropdown option used for sample entry

Select ‘Admin Tools’ and then select ‘Add Dropdown Options’ from the dropdown

Choose desired table to add to from the Table Name dropdown (ex: Media Type)

Enter in the name of the media

Press the Add button

_Note : Users can also add a to limited amount of fields on their own under ‘Update Sample Fields’_

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/add_dropdown.png]]

# Update Dropdown Options
Admins can update options to any dropdown option used for sample entry. This option would most likely be used to correct typing errors. Updates will update all old entries in the database automatically 

Select ‘Admin Tools’ and then select ‘Add Dropdown Options’ from the dropdown

Choose desired table to update from the Table Name dropdown (ex: Media Type)

Select the entry that you would like to update from the ‘Entry To Update’ dropdown

Correct the entry in the ‘Edit Entry Here’ Box

Press the Update button

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/update_dropdown.png]]

# Change Visibility
Admins can delete options to any dropdown option used for sample entry by changing their visibility in the database. This option may be used if an option is no longer being used and should not be chosen. Updates to visibility will remove the option from being chosen but does not change any sample entries which have been entered with the option that is being removed. 
_Note: Any option that is ‘deleted’ can be made visible again if needed by selecting ‘Option 2: Make Visible’_

Select ‘Admin Tools’ and then select ‘Change Visibility’’ from the dropdown  

Choose desired table to update from the Table Name dropdown (ex: Media Type)  

Select the entry that you would like to delete  

Press the Delete button  

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/change_visibility.png]]

# Create Custom Fields 
Admins can add custom fields to record custom information about their samples

NanoLIMS currently allows admins to add up to 10 custom numeric entries and 10 custom text entries (free text or dropdown). All numeric entries are of the form 999.99 and are checked for this format

To create a custom field:    

Enter a Label Name (include units if needed)  

Select Field Type (Numeric Input, Text Input, or Text Dropdown)  

If Text Dropdown, enter dropdown options seperated by semi-colon in ‘Enter Dropdown Options’  

Select if the new field is to be required input for each sample. 

_**Created Fields can be edited and visibility changed using the ‘Update Dropdown Options’ and ‘Change Visibility’ functions as noted above_

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/add_custom.png]]

# Disclaimer
All NanoLIMS users are responsible for their own data security. Please take any necessary extra precautions to reduce the inherent risk involved with database exposure to the internet such as SQLi and xxs attacks. NanoLIMS utilizes prepared statements and htmlspecialchars to help protect against these attacks. However, NanoLIMS has been created for a closed internet connection and has not been rigorously tested against these types of attacks Please backup all database information as needed