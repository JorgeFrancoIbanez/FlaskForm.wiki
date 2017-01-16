In this section, I explain to setup your remote server using Ansible and some of the configurations used.

1. I Deploy my server with Apache server, Mysql and UFW (Uncomplicated Firewall). 

#How  I made it

##Services 

###Apache
Some configurations files were called and copied into the server.

###Mysql
A backup of the local database was imported(including the storage procedure needed by the Flask Application).

user: root (By default)
passwd: MySQL_root_pass 
database_name: form
table: data

###UFW
The only two port available are:
   
    + Port 22 -> SSH 
    + Port 80 -> TCP 


##Ansible Folder Structure

    |
    |-- yaml/
    |---- deploy.yml
    |---- install.yml
    |---- apache.yml
    |---- mysql.yml
    |---- pip.yml
    |---- gitclone.yml
    |---- ufw.yml
    |conf/ 
    |---- virthost.conf
    |---- form.sql
    |---- flask.wsgi
    |---- dir.conf
    |---- php
    |------ index.php
    |---- roles/ 
    |------ ...
    |------ ...
    |

The **yaml/** contains all the playbook used to deploy the server configurations. 

+ **deploy.yml**    : is the main playbook, has the variablel declaration and more.
+ **install.yml**    :  install all the requerid packages and libaries.
+ **apache.yml**   : enable all the modules needed by apache, copy the virtual host file into "**/etc/apache2/sites-available/"**, enable the new virtual host and restart the Apache service.
+ **mysql.yml**   : configure the mysql services and create a replica of the project database.
+ **pip.yml**    : get the last version of pip.
+ **gitclone.yml**    : clone the project repo into "**/var/www/html/FlaskForm**".
+ **ufw.yml**    : set the firewall.

The **conf/** folder has files needed to deploy **this** application (Some can be used as a template).

+ **virthost.conf** : 
+ **form.sql**
+ **flask.wsgi**
+ **dir.conf**

**Note:** the **roles/** is only there for future works(as a reminder to make some changes).

##Deploy the server

To deploy your server you need to set the server IP into "**/etc/ansible/hosts**" as:

 "**/etc/ansible/hosts**" :

    [web]
    IP_of_host ansible_ssh_private_key_file=~/path/to/private_key  ansible_user=user_of_host_server

Change the IP inside "**../ansible/conf/virthost.conf**" for your own 

    <VirtualHost *:80>
	    	    ServerName **IP_of_host**
                    ServerAdmin admin@mywebsite.com
    .........


Finally call the deploy playbook: 

    ansible-playbook ../ansible/yaml/deploy.yml


If there are problems with the private key (no permissions) a possible solution is changing the key private permissions:
    $ sudo chmod 600
