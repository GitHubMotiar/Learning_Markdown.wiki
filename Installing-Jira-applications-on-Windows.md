# Table of Contents
1. [Installing Jira application on Windows](#Installing-Jira-application-on-Windows)
2. [Before you begin](#Before-you-begin)
3. [Install Jira Application](#Install-Jira-Application)
 
# Installing Jira applications on Windows
In this guide, we'll run you through installing a Jira application in a production environment, with an external database, using the windows installer.
This is the most straightforward way to get your production site up and running on a windows server.
<p> I really like Markdown </p>

![Server_Windows](https://confluence.atlassian.com/adminjiraserver/files/938846835/938846836/1/1507215978106/Install_Icon_scaled+cropped.png)
##### Other ways to install Jira:
* [Evaluation](https://confluence.atlassian.com/adminjiraserver/install-a-jira-data-center-trial-1044784650.html)-Get your free trial up and running in no time
* [Zip](https://confluence.atlassian.com/adminjiraserver/installing-jira-applications-on-windows-from-zip-file-938846839.html)-Install Jira manually from zip file
* [Linux](https://confluence.atlassian.com/adminjiraserver/installing-jira-applications-on-linux-938846841.html)-Install Jira on a Linux operating system

> The Windows and Linux installer already includes the bundled JRE.
>
> If you decide to install Jira with the tar.gz archive file, you should also install the JRE or the JDK. Learn more about the supported versions:
>
> - Bundled Tomcat and Java Versions
> - [Supported Oracle JRE/JDK and Eclipse Temurin versions](https://confluence.atlassian.com/adminjiraserver/supported-platforms-938846830.html#Supportedplatforms-java)
> - [How to install Java](https://confluence.atlassian.com/adminjiraserver/installing-java-938846828.html)
> - [How to change the Java version used in Jira](https://confluence.atlassian.com/jirakb/how-to-change-the-java-version-used-by-jira-765594330.html)
## Before you begin

Before you install Jira, there's a few questions you need to answer.
| Are you using a supported operating system?     | [Tell me more](https://confluence.atlassian.com/adminjiraserver/installing-jira-applications-on-windows-938846835.html#) |
| ----------- | ----------- |
| **Do you want to run Jira as a Windows Service?**      | [**Tell me more**](https://confluence.atlassian.com/adminjiraserver/installing-jira-applications-on-windows-938846835.html#)      |
| **Is your database set up and ready to use?**   | [**Tell me more**](https://confluence.atlassian.com/adminjiraserver/installing-jira-applications-on-windows-938846835.html#)        |
## Install a Jira Application
1. ### Download Jira
   Download the installer for your operating system.
  * Jira Core at https://www.atlassian.com/software/jira/core/download
  * Jira Software at https://www.atlassian.com/software/jira/download
  * Jira Service Management at https://www.atlassian.com/software/jira/service-desk/download
2. ### Run the Installer
* Run the Installer. We recommend using a Windows administrator account.
* Follow the prompts to install Jira. You'll be asked for the following info:
  * **Destination directory** – this is where Jira will be installed.
  * **Home Directory** -this is where Jira data like logs, search indexes and files will be stored.
  * **TCP Parts** -these are the HTTP connector port and control port Jira will run on. Stick with the default unless you're running another application on the same port. 
* Jira will start up on your browser once installation is complete.

## Set up your application

3. ### Choose the set up method
   Choose **I'll set up myself**
4. ### Connect to your database
   * If you've not already done so, it's time to create your database. See the 'Before you begin' section of this page for details.
   * Choose **my own database**
   * Choose your database type then enter the details for your database. 
5. ### Set Application properties
   * Give your Jira site a name
   * Choose whether your site should be private or anyone can sign up. You can change this later.
   * Enter your base URL - this is the address people will use to access your Jira site

