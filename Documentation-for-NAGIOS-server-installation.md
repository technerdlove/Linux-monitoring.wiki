## Step by step commands and configuration instructions for the Nagios server
(You must be root, so sudo su or add "sudo" in front of every command below to ascend to root status)
* yum -y install nagios
* systemctl enable nagios
* systemctl start nagios
* setenforce 0
* yum -y install httpd
* systemctl enable httpd
* systemctl start httpd
* yum -y install nrpe
* yum -y install nagios-plugins-all
* htpasswd -c /etc/nagios/passwd nagiosadmin  
* (if you used "sudo su" to ascend to root, here is where you enter the command "exit" to get out of sudo su.)
  
#### (The following links to an external site.)
[https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/monitoring-publicservices.html](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/monitoring-publicservices.html)

#### (verify)
/usr/sbin/nagios -v /etc/nagios/nagios.cfg

## Further resources

Nice presentation by the [Network Startup Resource Center](https://nsrc.org/about) from 2012, good for big picture overview of Nagios:
[https://nsrc.org/workshops/2012/apricot-nmm/materials/nagios.pdf](https://nsrc.org/workshops/2012/apricot-nmm/materials/nagios.pdf)

## A list of configuration files and their locations

### Located in /etc/nagios3/

**cgi.cfg**   Controls the web interface and security options.  
**commands.cfg**   The commands that Nagios uses for notifications.  
**nagios.cfg**   Main configuration file.  
conf.d/*     All other configuration goes here!  

### Under conf.d/*  
**contacts_nagios2.cfg**   users and groups  
**extinfo_nagios2.cfg**   make your UI pretty  
**generic-host_nagios2.cfg**   default host template‏  
**generic-service_nagios2.cfg**   default service template  
**host-gateway_nagios3.cfg**   host at default gw definition  
**hostgroups_nagios2.cfg**   groups of nodes  
**localhost_nagios2.cfg**   definition of nagios host  
**services_nagios2.cfg**   what services to check  
**timeperiods_nagios2.cfg**   when to check who to notify   

## Fun Fact
[From the history of Nagios:](https://www.nagios.org/about/history/)

2002

Due to trademark issues with the name “NetSaint” that could have a long term impact, Ethan Galstad (creator) decides to rename the project to “Nagios”, which was a recursive acronym for “Nagios Ain’t Gonna Insist On Sainthood”.  

##  What is Nagios?  

Nagios actively monitors the availability of devices and services.  

It's possibly the most used open source network monitoring software.  
* Has a web interface.  
* Uses CGIs written in C for faster response and scalability.  
* Can support up to thousands of devices and services.   

### Plugins are used to verify services and devices:
* Nagios architecture is simple enough that writing new plugins is fairly easy in the language of your choice.
* There are many, many plugins available (thousands). 

### Features  

#### Configuration done in text files, based on templates.
* Nagios reads its configuration from a directory. You determine how to divide your configuration files.
*  Uses parallel checking and forking for scalability.  

#### Utilizes topology to determine dependencies._   
Differentiates between what is down vs. what is unreachable. Avoids running unnecessary checks and sending redundant alarms  
#### Allows you to define how to send notifications based on combinations of:   
* Contacts and lists of contacts
* Devices and groups of devices
* Services and groups of services
* Defined hours by persons or groups.
* The state of a service. 