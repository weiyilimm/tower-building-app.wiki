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
<li>Make sure the rules has configured as below</li>
![image](uploads/f90f1fcb1c7e18eb172e8740e88cf866/image.png)
</ol>

### Create A Virtual Machine
<ol>
<li>Go to `Compute -> Images`</li>
<li>Launch a virtual machine image, in this case `Ubuntu 16.04`</li>
<li>Follow all the steps to set up, e.g. ram, storage, name</li>
<li>Once finish, it can be seen in `Compute -> Instances` </li>
</ol>

## Installing GitLab Runner In Virtual Machine
### Download Package
<ol>
<li>SSH into Virtual Machine</li>
<li>Download package by pasting `curl -LJO "https://gitlab-runner-downloads.s3.amazonaws.com/latest/deb/gitlab-runner_<arch>.deb"`</li>
<li>Install the package by pasting `dpkg -i gitlab-runner_<arch>.deb`</li>
<li>Update the package by pasting `dpkg -i gitlab-runner_<arch>.deb`</li>
</ol>

### Register GitLab Runner
