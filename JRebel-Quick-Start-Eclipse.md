# Eclipse

https://zeroturnaround.com/software/jrebel/quickstart/eclipse/

## Installation
Installing the JRebel plugin

1. Open **Help > Eclipse Marketplace…**
1. Search for **JRebel**. Found it? Press **Install**.

> If the installation was a success, your IDE will restart. <br>
 After the restart, JRebel will alert you via a notification.

## Activation
Getting a license

1. Open Help > JRebel Activation.
1. Fill out the form.
1. Press Activate JRebel.

> JRebel will let you know that your license is activated via a notification. <br>
 You can also see your license status from Help > JRebel Configuration.


## Startup configuration
Adding JRebel agent to your server or standalone application

1. Open Help > JRebel Configuration > Startup.
1. Select Run via IDE.
1. Select the check-box next to your server or application. Doing this will automatically run it with the required JVM arguments.

> When successful, you will see the JRebel banner in the console right <br>
 at server startup. This is what the JRebel banner should look like:

```
2016-04-25 13:48:25 JRebel:  #####################################################
2016-04-25 13:48:25 JRebel:
2016-04-25 13:48:25 JRebel:  JRebel Legacy Agent 6.4.3 (201604210950)
2016-04-25 13:48:25 JRebel:  (c) Copyright ZeroTurnaround AS, Estonia, Tartu.
2016-04-25 13:48:25 JRebel:
2016-04-25 13:48:25 JRebel:  Over the last 1 days JRebel prevented
2016-04-25 13:48:25 JRebel:  at least 1 redeploys/restarts saving you
2016-04-25 13:48:25 JRebel:  about 0 hours.
2016-04-25 13:48:25 JRebel:
2016-04-25 13:48:25 JRebel:  #####################################################
```


## Project configuration
Mapping your workspace to the deployed application

1. Open Help > JRebel Configuration > Projects.
1. Select the jrebel-ide-icon check-box next to your project. This will generate rebel.xml and keep it up to date.
1. Redeploy your application!

> When building your application, rebel.xml should be included within the application archive.
* In case of JAR files, rebel.xml should be included in the root folder.
* When working with WAR files, the rebel.xml should be located within the WEB-INF/classes folder.
* EAR files require a rebel.xml for each internal EAR module (that means JARs and WARs).



## Reload your code
JRebel in action

1. Make sure Project > Build Automatically is enabled!
1. Restart your Java application.
1. Change something in the application code.
1. Refresh the application in the browser to see the changes!

> JRebel relies upon your IDE to do the compiling. Enabling Build Automatically <br>
 ensures that your .java files are compiled to .class files.


