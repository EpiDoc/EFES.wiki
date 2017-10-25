This site will be the home of user documentation of the EFES platform.

EFES is designed to be easy to deploy by an epigraphist, papyrologist or historian with good working knowledge of EpiDoc and TEI XML, but no prior experience of computer programming, software development, or web design. We will add documentation and tutorials to this site, including:

 * [Installing EFES for the first time](https://github.com/EpiDoc/EFES/wiki/Installation)
 * [Using the epigraphic indices](https://github.com/EpiDoc/EFES/wiki/Indices)
 * [Using the search interface and facets](https://github.com/EpiDoc/EFES/wiki/Facets)
 * [Managing multilingual sites](https://github.com/EpiDoc/EFES/wiki/Multilingual-sites----adding-translations)
 * [Adding images](https://github.com/EpiDoc/EFES/wiki/Images)
 * [Creating an RDF repository](https://github.com/EpiDoc/EFES/wiki/Creating-an-RDF-repository)
 * [Creating a new edition structure template](https://github.com/EpiDoc/EFES/wiki/Creating-a-new-edition-structure-template)
 * Managing vocabularies and authority lists (to be added).

## Adding your EpiDoc XML files to EFES

Simply place the XML files (with .xml extension) in webapps/ROOT/content/xml/epidoc/ (creating that directory if necessary).

## Configuring EpiDoc XML display

EFES uses the Epidoc example XSLT for HTML display, which can be configured using the epidoc-* global variables in webapps/ROOT/sitemaps/config.xmap.