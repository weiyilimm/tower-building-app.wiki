# Setting up a Unity Project in GitLab

Unity stores a lot of meta data and some packages, within Unity, contain GitLab runners which take advantage of the CI/CD pipeline. Both of these cause issues with version control and GitLab's project pipeline

When I originally created the project I didn't gitignore any of these files and this caused some issues with the CI/CD. After some research I discovered that most version control such as GitLab and GitHub offer .gitignore templates. To avoid any issues when using version control with unity you have to utilise the Unity .gitignore template.

![image](uploads/3fe9fea72b39e65cbef54a32755d7d3f/image.png)

The Unity .gitignore template ignores many Unity auto generated log files and meta data, as well as visual studio cache and Unity builds.

## Make Unity Project Portable to Android

Modifying your project to run on Android is very straightforward. If you open the project > file > build settings and click on Android.

![image](uploads/cc6d326de17ce2f5f76c0f8ccbd0dc2f/image.png) ![image](uploads/f0c0d1a3df5aef17b25cb548bd0dfce1/image.png)

If the platform files are not installed, you will be taken to Unity Hub to install them. 

![image](uploads/454adf09a31ba96bca39a1c230fa36bd/image.png)

When the platform files are installed you will be able to switch the project platform and then you can build and run the project when you want. 

![image](uploads/97a5d1c1db31c967a9d1c7c62cb5cfc2/image.png)

If you plug in an android phone before clicking build and run, an APK will be copied to your phone and you will be able to run the app whenever you choose.