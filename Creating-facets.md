Here are the steps you need to follow when creating a new facet.
1. Decide on the category you want to create.
1. Determine the XML markup that is used to identify the elements in that category.
1. **Schema.xml** — let solr know you need a field for your data and call it in a way that is relevant to your markup;
1. RESTART EFES!!!!
1. **Tei-to-solr.xsl** — in webapps/ROOT/stylesheets/solr (NOT kiln core), open the empty `<extra_field>` and we put there all the `<xsl:call-template>`s you need. Inside extra fields is call template; outside is the name template which applies templates in a mode; above that is a template that matches on the markup in that mode and within it there’s a field with the name of the facet and value of select.
1. Index through admin!
1. **Facet_query.xml** in ROOT/assets/queries/solr — ask to fetch the data in the specified facet field.
1. If you are using authority files add the field name to config.xmap in the `<rdf-facet-lookup-fields>` (c. line 70)
1. If that markup hasn’t been already harvested before, change authority-to-rdf.xsl to harvest the rdf from the authority lists.
