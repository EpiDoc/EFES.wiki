## Before you start

EFES is designed to be easy to deploy by an epigraphist, papyrologist or historian with good working knowledge of EpiDoc and TEI XML, but no prior experience of computer programming, software development, or web design. For finer customisation some basic understanding of XSLT and XPath might be useful, although in reality the infrastructure of the platform has been laid in such a way that by copying and pasting preexisting code one can find their way around by only committing minor changes where relevant.

## If this is your first time installing EFES

* See [Installing EFES for the first time](https://github.com/EpiDoc/EFES/wiki/Installation)

## Prerequisites

There are a few assumptions on the basis of which EFES has been built. If you would like to use EFES "out of the box", you should take care that:
- your inscriptions are in valid XML files encoded according to the EpiDoc standards;
- you have one file per inscription;
- your authority files follow the structure of the ones provided;
- your images can be in any image format, but currently only jpeg files are processed into thumbnails;
- if you are running a multilingual project, your multilingual metadata is contained in repeated elements with _@xml:lang_.

In the case your project treats any of the aforementioned aspects differently, the sitemaps will need to be modified to reflect your methods.

## Quickstart
1. [Download](https://github.com/EpiDoc/EFES/archive/master.zip) or clone the EFES code from the GitHub repository.
1. Open a terminal window/command line and go to the directory where EFES is installed.
1. Run the command build.sh (Mac OS X/Linux) or build.bat (Windows), and leave the Terminal window open.
1. Open a browser and go to http://127.0.0.1:9999/. It should display a welcome page together with some very basic navigation.
1. Store project XML content (EpiDoc files) in the folder **/webapps/ROOT/content/xml/epidoc/**.
1. Index newly added files through the Admin panel on the site. 
1. View HTML versions of your XML files at http://127.0.0.1:9999/en/inscriptions/.

### To include the EpiDoc XSLT Stylesheets in your EFES instance:

1. If you have cloned EFES using GitHub Desktop
   - Do nothing. The stylesheets will already have been cloned into `webapps/ROOT/kiln/stylesheets/epidoc` for you from the submodule
2. If you have cloned EFES using Git from the commandline/terminal/bash:
   - Navigate to the EFES folder, and type the command `git submodule update --init` . This will clone the submodule for you as per (1) above.
3. If you have downloaded a static version of EFES as a ZIP from Github:
   - Download the ZIP of the EpiDoc Stylesheets from https://github.com/EpiDoc/Stylesheets/, extract the ZIP archive into a new folder, and copy the contents of this folder (c. 140 individual .xsl files etc.) into `webapps/ROOT/kiln/stylesheets/epidoc` in your EFES instance.

## Tutorial pages
The following tutorial pages are directed both towards people who have attended an EFES workshop and need to refresh their knowledge with a quick reference list, **and** towards those whose first encounter with EFES would be this user documentation, and therefore provide detailed step-by-step explanations with snippets of code blocks, and are designed to be sufficient for the inexperienced user. The user guide is under development, and suggestions for improvement are welcome. The guide currently covers the following topics:

 * [Installing EFES for the first time](https://github.com/EpiDoc/EFES/wiki/Installation)
 * [Using the Admin panel](https://github.com/EpiDoc/EFES/wiki/Using-the-Admin-panel) - indexing and harvesting, introspection
 * [Running EFES with your EpiDoc XML](https://github.com/EpiDoc/EFES/wiki/Running-EFES-with-your-EpiDoc-XML-files) - adding your files, configuring EpiDoc XML display, creating new edition structure templates
 * [Managing vocabularies and authority lists](https://github.com/EpiDoc/EFES/wiki/Authority-lists)
 * [Creating an RDF repository](https://github.com/EpiDoc/EFES/wiki/Creating-an-RDF-repository)
 * [Using the epigraphic indices](https://github.com/EpiDoc/EFES/wiki/Indices) - removing/creating indices
 * [Using the search interface and facets](https://github.com/EpiDoc/EFES/wiki/Search-interface)
 * [Adding images](https://github.com/EpiDoc/EFES/wiki/Images)
 * Managing multilingual sites
    * [Adding translations](https://github.com/EpiDoc/EFES/wiki/Multilingual-sites----adding-translations)
    * [Displaying multilingual metadata](https://github.com/EpiDoc/EFES/wiki/Multilingual-sites:-display-of-multilingual-metadata)
 * [Bibliographic concordance](https://github.com/EpiDoc/EFES/wiki/Bibliographic-concordance)
 * [Structure and description of EFES directories and files](https://github.com/EpiDoc/EFES/wiki/EFES-Structure-and-File-Layout)
 * [Components of EFES](https://github.com/EpiDoc/EFES/wiki/Components-of-EFES).

Since EFES is a derivative of Kiln, features that are more generic and not only EFES-specific are covered in the [Kiln documentation](http://kiln.readthedocs.io/en/latest/).

