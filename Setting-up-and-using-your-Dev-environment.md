# Setting up and using your Dev environment
This page will cover how to set up your developer environment with a repository. 
I will be demonstrating it with my preferred tools - you are free to use any of your own as long as you can solve your own issues.

***


### Installing Eclipse IDE
1. Go to [eclipse.org](https://www.eclipse.org/downloads/) and download "Eclipse IDE for JEE Developers" (Luna 4.4.1)
2. Unzip and install the package.
3. Go to [oracle.com](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and download "Java SE JDK" (8u25)
4. Install your JDK and follow the instructions.
5. Open Eclipse. If this is your first time, it should prompt you to make a workspace otherwise go to "File > Switch Workspace > Other..."
6. Name your workspace something like "C:\Users\mirrormind\workspaces\mo-test-eam" and hit OK.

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
4. For now, select the "master" branch and hit Next twice.
5. For now, select the "mo-test-eam" project and hit Finish.

***

### Running the web app on Tomcat
After following the steps to install Tomcat, Eclipse and download our project from Git, you should be able to run our application straight away on your local webserver.

1. Start your local web server by going to the Server window, right click "Tomcat v8.0" and click Start.
2. Open the web page file by going to Project Explorer window and navigate to "mo-test-eam > WebContent > TestPage.html". Double click the HTML file to open it.
3. Finally, click the play button in the toolbar (or hit Alt + Shift + X + R) to run the file on the server. It should open up in Eclipse's own browser.

Note that sometimes you may need to restart the server if changes to a file hasn't appeared (Server window > right click the Tomcat server > Restart). Also remember to refresh the browser as it is cached.

***

### Pushing changes to Git
To be authenticated to push changes to the online repository, you will need to add my SSH key - please ask me directly to give you the SSH key and passphrase. However, if you just want to view the code without making changes then the following steps are not necessary.

1. With Eclipse opened, go to "Help > Preferences" and search for "SSH2".
2. Click "Add Private Key" and select the file that I gave you.
3. Click OK.

Next we'll push the changes.

1. Ask Bryant