# Installation
Prerequisite
1. Make sure a Public IP is NAT'd to the Server
2. A DNS (A) record is assigned to that IP
3. Firewall/Iptable to allow SMTP (25,465,587)
4. Optional but advisable - enable **selinux** since server is in DMZ

Add EPEL repo. See link below.

[https://docs.fedoraproject.org/en-US/epel/](https://docs.fedoraproject.org/en-US/epel/)

```
$ dnf install exim s-nail

```

Add this in the default configuration (/etc/exim/exim.conf). 

Create a file which contains all allowed hosts "/etc/exim/allowed_hosts".

```
primary_hostname = hostname/fqdn
domainlist local_domains = @ : localhost : localhost.localdomain : hostname/fqdn
hostlist relay_from_hosts = /etc/exim/allowed_hosts

#tls_certificate = /etc/pki/tls/certs/exim.pem
#tls_pricatekey = /etc/pki/tls/pricate/exim.key

smarthost:
  driver = manualroute
  domains = amkor.com
  transport = smarthost_smtp
  route_data = #senstive data - look in exim server
  ignore_target_hosts = <; 0.0.0.0 ; 127.0.0.0/8 ; ::1
  no_more

.else
```

Start service 

```
$ systemctl enable --now exim
```

# Testing
To test install s-nail or sendmail

```
$ echo "test" | mail -s "Success" email@example.com
```

# Upgrade 
Package can be upgraded using dnf or yum.


# Debugging and Logging
All logs can be viewed in /var/log/exim.

If mail is not sending, please make sure the prerequisite is met. 


You can use this command to test if exim is sending email
```
$ exim -v email@example.com
From: sender@example.com
Subject: Test Exim
# Press Ctrl+D
```