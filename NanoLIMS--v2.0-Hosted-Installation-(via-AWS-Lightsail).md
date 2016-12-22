#Table of Contents

* [Sign-up for AWS Lightsail](#signup-aws-lightsail) 							
* [Choose From Pre-configured AMI](#ami)
* [Install LAMP Stack (optional)](#install-lamp)
* [Install NanoLIMS](#install-nanolims)
* [Back-up Instance](#backup-instance)
* [Restore Instance](#restore-instance)
* [Disclaimer](#disclaimer)

# Sign-up for AWS Lightsail 

* Go to https://amazonlightsail.com/   
* Click on Sign up button    
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

* Choose to either sign-up as a new user or use an existing amazon user (note: this can be any amazon account) and follow prompts for user registration if needed.    

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]


You should now be logged in and on the Amazon Lightsail homepage
* Click Create Instance

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]



# Choose From Pre-configured AMI

Amazon Lightsail comes with many preconfigured AMI's to choose from to help you quickly get set-up and running. We will only explore two different AMI's. 

* LAMP Stack (5.6.27) - pre-configured APPS + OS using Bitnami's LAMP stack configuration on Ubuntu 14.0

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]


* Ubuntu 16.04 LTS    - pre-configured OS using Ubuntu 16.04 LTS. Uses traditional Ubuntu filesystem. (You will need to install LAMP stack. Recommended to use NanoLIMS's lamp.sh script provided)

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

*Choose your instance plan
For demon purposes we recommend selecting the cheapest plan at $5/month which will give you a month free (or 750 hours, whichever comes first)

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

* Name your instance
Suggestion: Use default name.   
Currently Lightsail is only avaible in US regions. However, we did not see any performance issuses using in Singapore. 

* Click Create   

Once you click create you will wait as your instance is created for you. Once it is ready, instance will appear under 'Resources' and text saying that it is running

Click on vertical elipses to bring up the menu for your instance
Click on 'manage'

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

You are now brought to your instance main page where you will note your public IP (here is: 52.87.214.117). This will be used to access NanoLIMS in your web browser.

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

Ex: http://52.87.214.117/NanoLIMS/login.php

# Install Lamp Stack (optional)
If you selected to use the Ubuntu 16.04 LTS AMI, you must now install build a complete LAMP stack. 

*Connect to your instance through SSH by clicking the orange 'Connect using SSH' button. _(This will open a web GUI of your terminal connecting to your instance_

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

You are now brought to your Ubuntu instance inside the terminal GUI and signed in automatically as user 'Ubuntu'. You are currently in your home directory. We will be creating a file named lamp.sh and inputting the contents of the NanoLIMS file of the same name (lamp.sh). This installation is interactive.

*Create a file named lamp.sh

We will be creating a file using the text editor called vi   
_Note: Some basic vi commands can be found here (http://cc.iiti.ac.in/vicom.pdf)_

> lamp.sh    
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]    

*Type i to turn on insert-mode within the vi text editor   

The words --INSERT-- will appear at the bottom of the screen so you know you are now ready and able to insert text to the page    

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]    

Because Lightsail uses a GUI we must use special key commands to copy and paste text from your desktop to the lightsail terminal.    

*    Go to NanoLIMS website and download the lamp.sh file   

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

*    Open file and highlight and copy entire contents of file    
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]

*    Click inside Lightsail terminal     
*    Press ctrl key, shift key, and alt key at the same time to bring up Lightsail's copy paste window or clipboard    
*    Right click and select paste to paste contents of lamp.sh to clipboard area    
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]]
*    Press ctrl key, shift key, and alt key at the same time **again** to close Lightsail's clipboard    
*    Click inside terminal window (you should still be in insert mode)    
*    Right-click on mouse to paste contents into file. Use arrow keys on keyboard to scroll to top. To ensure that entire contents were pasted in, make sure top of file reads '#! /bin/bash/'  
*    Press Esc, then type wq and enter to save and quit  
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 
*    Type source lamp.sh and press enter

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

*    Answer questions what appear with a yes by typing y and pressing enter

*    Type in password for MySQL root user and press enter. You will be asked to confirm password by typing it again in a similar pink screen. (**Very Important To Remember**) 
[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

*    Enter password for user root: 

Type in the password you just entered in the pink screen and press enter. This will not appear on screen but will be invisible. Do not worry, the password is still being entered.

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

* Answer No for VALIDATE PASSWORD PLUGIN

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 


* Answer No for Change password for root?

(You will only answer no, because you just set this password on the initial set-up for mysql in pink)

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 


* Answer Y for Remove anonymous Users?

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

* Answer Y for Disallow root login remotely?

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

* Answer Y for Remove test database and access to it?

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

* Answer Y for Reload privilege tables now?

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 

* Answer Y for Do you want to continue? (for php installation)Y

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 


*    Installation Success!!

[[https://raw.githubusercontent.com/cheinle/NanoLIMS/master/images/wiki/admin/path_to_webroot.png]] 





# Install NanoLIMS

# Back-up Instance

# Restore Instance 

# Disclaimer
Limitations of using AWS Lightsail - Limitation of 



 
