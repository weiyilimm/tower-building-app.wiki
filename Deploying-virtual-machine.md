# Deploying virtual machine 
The objective of deploying a virtual machine is to install a GitLab runner and run continuous integration for this Unity project.

## Setting up virtual machine on OpenStack cluster 

### Login OpenStack cluster
<ol>
<li>Turn on off-campus VPN</li>
<li>Go to http://l3cloud-01.dcs.gla.ac.uk/dashboard/auth/login/</li>
<li>Key in `default` in domain, `GUID` in username, `capitalize first name` in password </li>
</ol>

### Set Up Virtual Machine Access
To allow us to ssh into Virtual Machine
<ol>
<li>Go to `Network -> Security Group</li>
<li>For default, press manage rules</li>
<li>Key in `default` in domain, `GUID` in username, `capitalize first name` in password </li>
![image](uploads/f90f1fcb1c7e18eb172e8740e88cf866/image.png)
</ol>