# Setting up and using your Dev environment
This page will cover how to set up your developer environment. 
I will be demonstrating it with my preferred tools - you are free to use any of your own as long as you can solve your own issues.

* [Installing Eclipse IDE](#installing-eclipse-ide)
* [Installing Tomcat webserver with Eclipse](#installing-tomcat-webserver-with-eclipse)
* [Connecting to Git repository with EGit](#connecting-to-git-repository-with-egit)
* [Running the web app on Tomcat](#running-the-web-app-on-tomcat)
* [Pushing changes to Git](#pushing-changes-to-git)
* [Installing MySQL database, and MySQL Connector](#installing-mysql-database-and-mysql-connector)

***

### Installing Eclipse IDE
First we'll install the Java Development Kit (JDK) which lets you develop Java applications.

1. Go to [oracle.com](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and download "Java SE JDK" (8u25)
2. Install your JDK and follow the instructions.

We'll then grab the Eclipse IDE.

1. Go to [eclipse.org](https://www.eclipse.org/downloads/) and download "Eclipse IDE for JEE Developers" (Luna 4.4.1)
2. Unzip the package. Since Eclipse doesn't have an installer it should work out-of-the-box, provided you have successfully installed a JRE or JDK (if Eclipse still doesn't see the JDK, you might need to set your operating system's PATH Environment Variable).
3. Open Eclipse. If this is your first time, it should prompt you to make a workspace otherwise go to "File > Switch Workspace > Other..."
4. Name your workspace something like "C:\Users\mirrormind\workspaces\mo-test-eam" and hit OK.

***

### Installing Tomcat webserver with Eclipse
1. Go to [tomcat.apache.org](https://tomcat.apache.org/) and download "Tomcat 8.0.15"
2. Unzip it preferably near your Eclipse folder.
3. Open Eclipse.
4. Go to the Servers window, right click the empty white space and click "New > Server"
5. Select the server type "Tomcat v8.0 Server" and ensure the server runtime environment is "Apache Tomcat v8.0". Hit Finish.

***

### Connecting to Git repository with EGit
For this section, we'll install the EGit plugin which lets you use Git directly from Eclipse. Alternatively you can install the official Git application suite if you'd prefer the dedicated experience.

1. Open Eclipse.
2. Go to "Help > Eclipse Marketplace..." and search for "EGit". "EGit - Git Team Provider 3.6.0" by Eclipse.org should be the first result returned.
3. Click install and follow the prompts.

Next, we'll connect to the repository using EGit.

1. With Eclipse opened, go to "File > Import" and select "Projects from Git"
2. Choose "Clone URI" as the repository source and hit Next
3. Enter "https://github.com/mirrormind/mo-test-eam.git" as the URI and hit Next.
4. For now, select the "RandomTests" branch and hit Next twice (you may select other branches but don't pick  master - we want to absolutely make sure our good backup is not overridden by mistake!).
5. For now, select the "mo-test-eam" project and hit Finish.

***

### Running the web app on Tomcat
After following the steps to install Tomcat, Eclipse and download our project from Git, you should be able to run our application straight away on your local webserver.

1. Start your local web server by going to the Server window, right click "Tomcat v8.0" and click Start.
2. Open the web page file by going to Project Explorer window and navigate to "mo-test-eam > WebContent > TestPage.html". Double click the HTML file to open it.
3. Finally, click the play button in the toolbar (Alt + Shift + X + R) to run the file on the server. It should open up in Eclipse's own browser.

Note that when you have made a code change, you will need to refresh the browser page as it is cached. In some rare instances, you may need to publish or restart the server (Server window > right click the Tomcat server > Publish/Restart).

***

### Pushing changes to Git
To be authenticated to push changes to the online repository, you will need to add my SSH key - please ask me directly to give you the SSH key and passphrase. However, if you just want to view the code without making changes then the following steps are not necessary.

1. With Eclipse opened, go to "Help > Preferences" and search for "SSH2".
2. Click "Add Private Key" and select the file that I gave you.
3. Click OK.

Next we'll push the changes to the online repository (not commit, which sends your changes to the offline, local repo on your machine). In these steps, **MAKE SURE you send it to the right stream/branch**. We don't want to override our working branch in favor for the latest and greatest but broken code.

1. Right click "mo-test-eam" project > Team > Push to upstream". In the next dialogue, make sure you set the branch to your designated branch (ie. not master)!
2. Enter a comment explaining what you have added or removed. Make sure you do this so we can easily track changes in case something goes wrong and we need to back it out.
3. Check the files that you want to upload.
4. Hit Finish. It will process and upload your changes, then show a summary page when it's done.

***

### Installing MySQL database, and MySQL Connector
We'll be storing some of our data in a MySQL database server which you will install on your local PC. We will also install MySQL Connector so that we can use Eclipse to manage and communicate with the database.

1. Download [MySQL](https://dev.mysql.com/downloads/installer/) and follow the prompts to install MySQL Server (version 5.6.22) with default options (server only, as a developer machine). 
2. Before you finish with MySQL, ensure that you set a password to the root user of the server and also have the server running. We will need this password when connecting to the database via Eclipse.

Note: 
* To start your server, run "E:\MySQL\MySQL Server 5.6\bin\mysqld"
* To stop  your server, run "E:\MySQL\MySQL Server 5.6\bin\mysqladmin -u root shutdown" (add -p if you set a password on the root account and it'll prompt you to enter one)

Now we'll import the MySQL Connector library to Eclipse so that Eclipse can communicate with the database.

1. Download [MySQL Connector](https://dev.mysql.com/downloads/connector/j/) and unzip it to a safe place.
2. Open Eclipse and go to Window > Show View > Data Source Explorer.
3. In that window, right click on Database Connections > New.
4. Select "MySQL" and give it a name like "MySQL DB". Hit Next.
5. Click on the icon next to the dropdown menu which says "New Driver Definition".
6. In Name/Type tab, select MySQL JDBC Driver version 5.1.
7. In Jar List tab, clear all drivers and then add "mysql-connector-java-5.1.34-bin.jar" which can be found in the zip you downloaded in step 1.
8. In Properties tab, set the Connection URL to "jdbc:mysql://localhost:3306/test" ("test" is the name of your database) and the Password field to the one you entered when installing MySQL. Hit Finish.
9. You should now be able to successfully ping the database via Eclipse's Data Source Explorer window.

Finally, you should enable multiple line queries in a single script file. (Note that multi-line queries may be depreciated in code since it's generally not platform portable)

1. Go to "Data Source Explorer window > Database Connections"
2. Right click your database and select Properties.
3. Go to "Driver Properties > Operational tab".
4. Add this additional property: "allowMultipleQueries=true"
5. Hit OK and restart your connection to the database.