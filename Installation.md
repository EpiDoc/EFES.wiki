1. Check that you have Java 7 or 8 and a Java Development Kit (JDK) on your machine (e.g. following both 'Option 1' and 'Option 2' procedures that are explained [here](https://phoenixnap.com/kb/check-java-version-on-mac-windows), including the final step related to javac). If not, download and install the JDK from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html.
1. Get the EFES software: either download the ZIP from https://github.com/EpiDoc/EFES/archive/master.zip or clone from Github if you have an account already.
1. If you downloaded the ZIP file, [unzip it](https://www.hostinger.com/tutorials/how-to-unzip-files) in a directory of your choosing (e.g. on your Desktop), changing the folder name from 'EFES-master' into 'EFES'.
1. Open up your Command prompt/Terminal.
1. Start the EFES build process:
    1. Windows: 
        1. in the search box in the Start menu type: cmd
        2. navigate to your EFES folder like so: **cd Desktop\EFES**
        3. type the command: **build.bat**<br>![](https://github.com/EpiDoc/EFES/blob/gh-pages/images/EFES_Windows_build.PNG)<br>
    
    1. GNU/Linux or Mac OS X: 
        1. in the search box type: terminal
        2. navigate to your EFES folder like so: **cd Desktop/EFES**
        3. run the command: **sh build.sh**<br>![](https://github.com/EpiDoc/EFES/blob/gh-pages/images/EFES_build_Mac.png) <br>
<br>This script will start Jetty, a lightweight web server that is pre-configured to run all of the EFES components.
1. In your file navigator navigate to /webapps/ROOT/content/xml/epidoc/. This is where you will put your EpiDoc XML files. When you first install EFES, this folder will contain 15 example EpiDoc files to help you start off.<br>
<br>![](https://github.com/EpiDoc/EFES/blob/gh-pages/images/EFES_folder_structure.png)<br>
1. Visit http://127.0.0.1:9999/ with your web browser. You’ll see a “Welcome to EFES” page.
1. Congratulations! EFES is now all set up. You can start filling in your content.

**Remember to keep Jetty running on your Terminal/Command Line while working on EFES.**

