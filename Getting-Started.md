Kiln is a tool for building and deploying websites whose source content is primarily in XML.

# Requirements
Java 1.5+, untested with Java 1.7

# Quickstart
1. Clone or download Kiln
1. On a Terminal window go to the directory where Kiln is installed,
   from here on KILN_HOME
1. Run the command build.sh or build.bat, and leave the Terminal window
   open
1. Open a browser and go to http://localhost:9999/
  * If all is well it should display a "Resource not found" error!
1. Store project XML (TEI) content in the folder
   KILN_HOME/webapps/root/content/xml/tei. By default there should be
   an index.xml (TEI) file in that folder.
1. Reload the browser
  * It should now display the contents of the index file, together with
    some very basic navigation.

# Project structure
* build.bat - Ant startup script for Windows.
* build.sh - Ant startup script for Mac OS X/Linux.
* buildfiles - Ant core build files. This should not need to be
  modified.
* local.build.properties - Local Ant properties file.
* local.build.xml - Local Ant build file to override core functionality.
* sw - Software used in building and running Kiln.
* webapps
  * root - Project webapp.
    * assets
      * images
      * menu - Navigation menu.
      * schema
        * menu - Kiln schema, do not change.
        * tei - Schema for TEI files.
      * scripts - JavaScript files and libraries.
      * styles - CSS files and libraries.
      * templates - Templates for content display.
    * content
      * images - Project images.
      * xml
        * tei - TEI content files.
    * kiln - Kiln core files, should not need to be modified.
    * mount-table.xml - Cocoon's sitemap mount table (do not modify).
    * not-found.xml - Default file to display when a resource is not
      found.
    * resources - Cocoon resources (do not modify).
    * sitemap.xmap - Cocoon default sitemap (do not modify).
    * sitemaps - Project's sitemaps
      * config.xmap - Project's Cocoon configuration sitemap.
      * main.xmap - Project's Cocoon sitemap.
      * private.xmap - Project's private pipelines not accessible to the
        general public.
    * stylesheets - Project's XSLT stylesheets
      * default.xsl - Defaults stylesheet, defines default globals and
        reads parameters from the sitemaps.
      * private - Stylesheets related to private pipelines.
      * schematron - Stylesheets related to Schematron output.
      * solr - Stylesheets related to searching and indexing.
      * system - Cocoon stylesheets (do not modify).
      * tei - Stylesheets related to TEI display.
    * WEB-INF - Webapp configuration.
  * sesame and sesame-workbench - Linked data framework
  * solr - Searching framework.
