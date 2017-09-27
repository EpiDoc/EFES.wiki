If we want to add an index that is not already included in EFES we need to create a new div in epidoc.xml in webapps/ROOT/content/xml/indices. We then have to create a stylesheet in webapps/ROOT/stylesheets/solr that will give instructions to Solr for its indexing; this stylesheet must be named following the pattern epidoc-*id of the index*-index-to-solr.xsl. Since these stylesheets import from other stylesheets associated with indexing, we can make a copy of an already existing one, change the name accordingly and change the bits in the XSLT that select the relevant bits of markup.

Now we need  to take care of the templates that deal with the display of our new index. For this purpose we create a new template in webapps/ROOT/assets/templates that we name index-epidoc-*id of index*.xsl which is basically an identical copy of an existing one. We don’t normally need to change anything in it - this template imports other ones that import xsl-s etc.

Sometimes extra fields are required -- notice how the index of symbols is different from the one that lists numerals. The information that makes up the index of symbols is stored in two columns, that is - two fields: the item name and the instances of it in the files. For numerals we need one more column as we would like to be able to display the numeric value of the numeral too. This is why if we compare the two stylesheets responsible for the respective indices we can see that epidoc-numeral-index-to-solr.xsl has one extra field in its template - index_numeral_value. Doing this is telling the stylesheet where to get the information from in the markup, but we also need to configure solr and let it know that we now have an extra field to store information into. We define this in schema.xml in webapps/solr/conf. Changing schema.xml is changing the instructions that we give to Solr, so it requires us to restart EFES so that the new information gets received and applied accordingly. After creating a new template named index-epidoc-*name of the index*.xml we need to change the indices.xsl too in order to complete it with the information that will be inherited by that template. 

In the end we need to reindex our inscriptions in order to extract and store the information that will feed our new index.

Here’s the whole process step by step:

1. Epidoc.xml - create a new `<div>` with an id for the index. Its child should be a ```<div type=”headings”>``` containing a list of <item> elements - the headings of our columns.
2. Create a stylesheet epidoc-*-index-to-solr.xsl in webapps/ROOT/stylesheets/solr by copying an existing one and changing the relevant bits.
If it requires extra fields, we define them in webapps/solr/conf/schema.xml
If you’ve changed anything in schema.xml - Restart EFES!!!
3. Create a new template in webapps/ROOT/assets/templates and name it index-epidoc-*.xml. This should be an identical copy of an existing one.
If we have added extra fields in the schema.xml, we need to enrich indices.xsl 
4. Reindex through Admin. 

<br/>It is important to remember that sometimes caching causes problems. We can check whether our indexing has gone fine by supplying the url in the browser with “?cocoon-view=content”. This will show us whether we are getting the information that we’ve indexed from solr. If so, probably there is a problem with the displaying part. We can go around this by changing the timestamp on the imported stylesheet indices-epidoc.xsl - add and remove a space and save it again and this should resolve the problem.
