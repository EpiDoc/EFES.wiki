## Adding your EpiDoc XML files to EFES

 * From the command line, run:
     * Windows: build.bat file 
     * Mac OS X or GNU/Linux: build.sh script 

This will start Jetty - a webserver that can support all the components of EFES in the beginning of your project (for more detailed instructions see [Installation](https://github.com/EpiDoc/EFES/wiki/Installation) )
 * In your file explorer navigate to **webapps/ROOT/content/xml/epidoc/** (create that directory if necessary) and place your XML files (with .xml extension) there. 
 * In the browser index the files with the **Index all (search)** button from the [Admin page](http://127.0.0.1:9999/admin/) (note that if the server is not already running you will not be able to connect)<br>
<br>![](https://github.com/EpiDoc/EFES/blob/gh-pages/images/EFES_Admin_location.png)<br>
<br>Where you can find the Indexing:<br>
<br>![](https://github.com/EpiDoc/EFES/blob/gh-pages/images/EFES-Index_all.png)
 * You should now be able to see a list of your XML files when you open the [Inscriptions](http://127.0.0.1:9999/en/inscriptions/) page.