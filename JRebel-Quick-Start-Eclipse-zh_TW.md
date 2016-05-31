# Eclipse
JRebel 快速入門 for Eclipse

https://zeroturnaround.com/software/jrebel/quickstart/eclipse/

## 安裝
安裝 JRebel eclipse plugin

1. 在 Eclipse 上方選單選擇 **Help > Eclipse Marketplace…**
1. 用關鍵字搜尋 **JRebel**. 找到了嗎? 按下 **Install**.

> 如果安裝成功的話, Eclipse IDE 會重新啟動. <br>
 在重新啟動之後, JRebel 將會顯示提示訊息.

![](http://manuals.zeroturnaround.com/jrebel/_images/eclipse-marketplace-jrebel.png)

## Activation 開通(激活) JRebel
取得 license

1. 在 Eclipse 上方選單選擇 Help > JRebel Activation.
1. 輸入表單, 可以有 7 天免費試用期.
1. 按下 Activate JRebel.

> JRebel 將會用提示訊息通知你 license 已經被開通了. <br>
 你也可以從 Help > JRebel Configuration 看到你的 license 狀態 .

![](http://manuals.zeroturnaround.com/jrebel/_images/eclipse-activation-jrebel.png)

> 密技: 用 fb 或 twitter 帳號登入就可以免費使用 JRebel. <br>
 https://my.jrebel.com

```
What is myJRebel? The home of your JRebel.

JRebel has changed the way developers code in Java. Never again will you need to redeploy your application <br>
 to see the impact of code updates. Make changes and JRebel applies them instantly to your running application. <br>
 myJRebel brings these capabilities to you for free for personal, non-commercial use only. All you need to do <br>
 is allow sharing your usage statistics on a social network.
```

## Startup 設定
將 JRebel agent 加到你的 web server 或是獨立運作的 application

1. 在 Eclipse 上方選單選擇 Help > JRebel Configuration > Startup.
1. 勾選 Run via IDE.
1. 勾選 check-box next to 你的 web server or application. Doing this will automatically run it with the required JVM arguments.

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

![](http://manuals.zeroturnaround.com/jrebel/_images/eclipse-jrebel-server-config.png)

## Project configuration
Mapping your workspace to the deployed application

1. Open Help > JRebel Configuration > Projects.
1. Select the jrebel-ide-icon check-box next to your project. This will generate rebel.xml and keep it up to date.
1. Redeploy your application!

> When building your application, rebel.xml should be included within the application archive.
* In case of JAR files, rebel.xml should be included in the root folder.
* When working with WAR files, the rebel.xml should be located within the WEB-INF/classes folder.
* EAR files require a rebel.xml for each internal EAR module (that means JARs and WARs).

![](http://manuals.zeroturnaround.com/jrebel/_images/eclipse-jrebel-config-center-enable-nature.png)

## Reload your code
JRebel in action

1. 確定 Eclipse 的 Project > Build Automatically is enabled!
1. Restart your Java application.
1. Change something in the application code.
1. Refresh the application in the browser to see the changes!

> JRebel relies upon your IDE to do the compiling. Enabling Build Automatically <br>
 ensures that your .java files are compiled to .class files.

## 備註: 調整 Tomcat 設定
ref: https://asadbukhariblog.wordpress.com/2015/09/13/jrebel-eclipse/

> Launch Tomcat configurations and make following changes in Overview tab

![](https://asadbukhariblog.files.wordpress.com/2015/09/jrebel01_20150913161711_java-servers-tomcat-v7-0-server-at-localhost-server-eclipse.png)

.

> In Modules tab edit the modules by **un-checking Auto Reload**

![](https://asadbukhariblog.files.wordpress.com/2015/09/jrebel01_20150913092609_java-servers-tomcat-v7-0-server-at-localhost-server-eclipse.png)

.

> You have completed JRebel configurations. Make sure that Tomcat configurations include the pointed out string in VM arguments

![](https://asadbukhariblog.files.wordpress.com/2015/09/jrebel01_20150913162259_edit-configuration.png)