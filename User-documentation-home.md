This site is the home of user documentation of the EFES platform.

## Before you start...

EFES is designed to be easy to deploy by an epigraphist, papyrologist or historian with good working knowledge of EpiDoc and TEI XML, but no prior experience of computer programming, software development, or web design. For finer customization some basic understanding of XSLT and XPath might be useful, although in reality the infrastructure of the platform has been laid in such a way that by copying and pasting preexisting code one can find their way around by only committing minor changes where relevant.

## Presumptions

There are a few presumptions on the basis of which EFES has been built:
- your inscriptions should be in valid XML files encoded according to the EpiDoc standards
- you should have one file per inscription
- your authority files should follow the structure of the ones provided
- your images can be in any image format, but currently only jpeg files are processed into thumbnails
- your multilingual metadata is contained in repeated elements with _@xml:lang_.

In case your project treats any of the aforementioned aspects differently, the sitemaps need to modified to reflect your methods.

## Tutorial pages
The following tutorial pages are directed both towards people who have attended an EFES workshop and need to refresh their knowledge with a quick reference list, **and** towards those whose first encounter with EFES would be this user documentation, and therefore provide detailed step-by-step explanations with snip-its of code blocks and are designed to be sufficient for the inexperienced user. We will be continuously improving and enriching the user guide which currently covers the following topics:

 * [Installing EFES for the first time](https://github.com/EpiDoc/EFES/wiki/Installation)
 * [File layout and structure](https://github.com/EpiDoc/EFES/wiki/EFES-Structure-and-File-Layout)
 * [Components of EFES](https://github.com/EpiDoc/EFES/wiki/Components-of-EFES)
 * [Configuring EpiDoc XML display](https://github.com/EpiDoc/EFES/wiki/Configuring-EpiDoc-XML-display)
 * [Using the epigraphic indices](https://github.com/EpiDoc/EFES/wiki/Indices)
 * [Using the search interface and facets](https://github.com/EpiDoc/EFES/wiki/Search-interface)
 * Managing multilingual sites
    * [Adding translations](https://github.com/EpiDoc/EFES/wiki/Multilingual-sites----adding-translations)
    * [Displaying multilingual metadata](https://github.com/EpiDoc/EFES/wiki/Multilingual-sites:-display-of-multilingual-metadata)
 * [Adding images](https://github.com/EpiDoc/EFES/wiki/Images)
 * [Creating an RDF repository](https://github.com/EpiDoc/EFES/wiki/Creating-an-RDF-repository)
 * [Creating a new edition structure template](https://github.com/EpiDoc/EFES/wiki/Creating-a-new-edition-structure-template)
 * [Creating a parallel display for interpretive and diplomatic editions](https://github.com/EpiDoc/EFES/wiki/Interpretive-and-diplomatic-editions:-parallel-display)
 * [Managing vocabularies and authority lists](https://github.com/EpiDoc/EFES/wiki/Authority-lists).

Since EFES is as a derivative of Kiln, features that are more generic and not only EFES-specific are covered in the [Kiln documentation](http://kiln.readthedocs.io/en/latest/).

## Adding your EpiDoc XML files to EFES

 * From the command line, run the build.bat file (if you are using a Windows operated machine) or the build.sh script (if you are running Mac OS X or GNU/Linux). This will start Jetty - a webserver that can support all the components of EFES in the beginning of your project (for more detailed instructions see [Installation](https://github.com/EpiDoc/EFES/wiki/Installation) )
 * In your file explorer navigate to **webapps/ROOT/content/xml/epidoc/** (create that directory if necessary) and place your XML files (with .xml extension) there. 
 * In the browser index the files with the **Index all (search)** button from the [Admin page](http://127.0.0.1:9999/admin/) (note that if the server is not already running you will not be able to connect)
 * You should now be able to see a list of your XML files when you open the [Inscriptions](http://127.0.0.1:9999/en/inscriptions/) page.
