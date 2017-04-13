## Step by step commands and configuration instructions for the Nagios server
(You must be root, so sudo su or however you want to ascend to root status)
* yum install nagios
* systemctl enable nagios
* systemctl start nagios
* setenforce 0
* yum install httpd
* systemctl enable httpd
* systemctl start httpd
* yum install nrpe
* yum install nagios-plugins-all
* htpasswd -c /etc/nagios/passwd nagiosadmin


## Further resources

Nice presentation by the [Network Startup Resource Center](https://nsrc.org/about) from 2012, good for big picture overview of Nagios:
[https://nsrc.org/workshops/2012/apricot-nmm/materials/nagios.pdf](https://nsrc.org/workshops/2012/apricot-nmm/materials/nagios.pdf)

## A list of configuration files and their locations


## Fun Fact
[From the history of Nagios:](https://www.nagios.org/about/history/)

2002

Due to trademark issues with the name “NetSaint” that could have a long term impact, Ethan Galstad (creator) decides to rename the project to “Nagios”, which was a recursive acronym for “Nagios Ain’t Gonna Insist On Sainthood”. 