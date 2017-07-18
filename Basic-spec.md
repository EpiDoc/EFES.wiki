The basic, highest-altitude spec for EFES...

* Default display of EpiDoc pages (using [Example XSLT](https://sourceforge.net/p/epidoc/wiki/Stylesheets/))
 * parameterized edition styles/leiden styles/etc.
* List all files by title/number
* [Basic EpiDoc indices](https://github.com/EpiDoc/EFES/wiki/Indices-spec) of all files (as applicable):
 * Greek/Latin words
    * lemmatization — word tags (IOSPE-style)
    * lemmatization — tokenize+morpheus (PN-style)
 * personal names
 * place names
 * people
 * material
 * find place
 * original place
 * object type
 * date
 * etc. etc.etc.
* all indices (except words) has a local vocabulary, which *may* refer to an external vocab (e.g. EAGLE)
* faceted browse interface on EpiDoc features (as above)
* search interface with philological features
* specific RDF export from some of these authority lists/indices in formats such as LAWD, Pelagios and SNAPDRGN;
* easy user customization options (form/xml template/xslt?)

--
Suggestions (EM)
* Foundation update (v6)
* Documentation of the changes mades with regard to Kiln
* Documentation and proposed workflow for easy updating of the components as new version come out
  * CSS Foundation
  * Tomcat
  * Cocoon
  * Solr
  * other ?
* Bootstrap version (in addition to foundation?)


