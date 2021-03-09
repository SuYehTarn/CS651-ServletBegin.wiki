
Create a **Dynamic Web Project**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/01.png)

Set the project name. Using **dynamic web module version 3.0**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/02.png)

Click **Next**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/03.png)

Select **Generate web.mxl deployment descriptor**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/04.png)

Create a Java Class file under folder `src`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/05.png)

Set the servlet name. Click **Finish**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/06.png)

Type codes for the servlet.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/07.png)

Set the JRE library properties.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/08.png)

Set **JavaSE-1.8**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/09.png)

Configure the build path.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/10.png)

Click **Add External JRAs...**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/11.png)

Select the JAR file in GlassFish files.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/12.png)

The path is `<GlassFish root>/glassfish/modules/javax.servlet-api.jar`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/13.png)

Click **Apply and Close**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/14.png)

Right click on the project. Select **Properties**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/15.png)

Check **Project Facets**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/16.png)

Set **Java** as version **1.8**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/17.png)

Check `web.xml` file.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/18.png)

Using design mode.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/19.png)

Set `servlet` and `servlet-mapping`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/20.png)

Right click on the servlet file. Select **Run As->Run on Server`.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/21.png)

Select GlassFish server. Click **Next**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/22.png)

Click **Finish**.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/23.png)

We see the response from the servlet.
![](https://github.com/SuYehTarn/CS651-ServletBegin/blob/main/GenericServlet_run_on_Glassfish/24.png)