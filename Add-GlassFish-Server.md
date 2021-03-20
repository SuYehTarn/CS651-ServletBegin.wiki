## Requirements

### Eclipse JEE 2020-12

You can also try on the newer version.

### [Eclipse GlassFish Tools](https://projects.eclipse.org/projects/webtools.glassfish-tools/downloads)

Install the package in Eclipse IDE. Select **Help -> Install New Software ... -> Add** and enter **https://projects.eclipse.org/projects/webtools.glassfish-tools/downloads**.

Remember to meet the prerequisites listed in the downloads page first.

### [Java SE Development Kit 8](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)

Install Java SDK 8 and remember the installation path.

### [GlassFish](https://javaee.github.io/glassfish/download)

Unpack and place the GlassFish folder at proper path for later reference.

## Steps

Select `Eclipse->Preference`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/01.png)

Check `Runtime Environment`. Click `Add...`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/02.png)

Select `GlassFish/GlassFish`. Click `Next`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/03.png)

Click on the button for **GlassFish location**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/04.png)

Select the root of GlassFish.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/05.png)

Set Java SDK location according to the local environment.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/06.png)

Click **Apply and Close**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/07.png)

Create a new server.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/08.png)

Select `GlassFish/GlassFish`. Click **Next**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/09.png)

Select **Use JAR archives for deployment**. Click **Next**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/10.png)

Click **Finish**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/11.png)

A GlassFish server is created. It is currently stopped.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/12.png)

The server is started.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/13.png)

Right click on the server. Select `GlassFish->View Admin Console`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/14.png)

The console is starting.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/15.png)

The console is started.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/add_glassfish_to_eclipse/15.png)