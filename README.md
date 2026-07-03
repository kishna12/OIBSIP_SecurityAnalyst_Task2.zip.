# OIBSIP :-Security Analyst Internship

## Task 2 - Basic Firewall Configuration with UFW

### Objective

The objective of this task is to configure and manage firewall rules using UFW (Uncomplicated Firewall) on a Linux system.

### Tools Used

* ParrotOS Linux
* UFW (Uncomplicated Firewall)
* VirtualBox

### Commands Executed

Check UFW Version:

ufw --version

Check Firewall Status:

sudo ufw status

Allow SSH:

sudo ufw allow ssh

Deny HTTP:

sudo ufw deny http

Enable Firewall:

sudo ufw enable

Verify Rules:

sudo ufw status

### Configuration Performed

* Allowed SSH connections on port 22.
* Blocked HTTP traffic on port 80.
* Enabled the firewall.
* Verified firewall rules and status.

### Results

The firewall was successfully configured using UFW.

Rules Applied:

* 22/tcp : ALLOW
* 80/tcp : DENY

Firewall Status:

* Active

### Conclusion

This task demonstrated the basic configuration of a Linux firewall using UFW. Proper firewall configuration helps secure systems by controlling incoming and outgoing network traffic.

### Files Included

* README.md
* ufw_configuration.sh
* screenshots

### DONE BY:-

Kishna Hingu

Oasis Infobyte Security Analyst Internship
