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

### Accessing OpenStack Virtual Machine from school server
<ol>
[cs17key.pem](uploads/f36983014beed7934c3d6faed65ed7a1/cs17key.pem)
<li>scp cs17key.pem GUID@ssh1.dcs.gla.ac.uk:/users/level3/GUID</li>
<li>ssh GUID@ssh1.dcs.gla.ac.uk</li>
<li>ssh -i cs17key.pem ubuntu@130.209.251.23</li>
</ol>

## Installing GitLab Runner In Virtual Machine (Ubuntu)
### Download Package
<ol>
<li>SSH into Virtual Machine by pasting `ssh -i cs17key.pem ubuntu@130.209.251.23`</li>
<li>Download package by pasting `curl -LJO "https://gitlab-runner-downloads.s3.amazonaws.com/latest/deb/gitlab-runner_<arch>.deb"`</li>
<li>Install the package by pasting `dpkg -i gitlab-runner_<arch>.deb`</li>
<li>Update the package by pasting `dpkg -i gitlab-runner_<arch>.deb`</li>
</ol>

### Register GitLab Runner
We can register as many Runners as we want
<ol>
<li>Register GitLab Runner by pasting `sudo gitlab-runner register`</li>
<li>Enter the URL by pasting `https://stgit.dcs.gla.ac.uk/`</li>
<li>Get the GitLab token in GitLab from `Settins -> CI/CD -> Runners -> Expand</li>
<li>Disable the Shared Runner and copy the token from specific runner and paste it</li>
<li>Write description for the specific Runner</li>
<li>Create a tag for runner which can be used in YAML file to specify which runner to use</li>
<li>Set up shell executor by pasting `Shell` </li>
</ol>

### Create a YAML file
In this case, we just have to test whether it works by echoing in the YAML file
<ol>
<li>Create a `.gitlab-ci.yml` file and push to the project</li>
<li>Write stages, and each stage as testing, building and deploying</li>
<li>Push to Repository to test whether it works</li>
</ol>
