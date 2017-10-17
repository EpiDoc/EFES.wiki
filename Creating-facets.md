Here are the steps you need to follow when creating a new facet.
1. **Decide on the facet you want to create and determine the XML markup that is used to identify the elements in that category.** Let's assume we want to create a new facet with the category of inscriptions. In our sample IOSPE files this information is in a _corresp_ attribute within a `<summary>` element.
1. **Schema.xml** — you need to change Solr's schema and create a new field for storing your data. This file lives in **webapps/solr/conf/** and the list of fields in it starts at approximately line 111. Make a copy of any existing field and change the values of the attributes if needed. (...) The field's name is arbitrary but it should, for your own convenience, be descriptive enough and contain as fewer words as possible. Note that you must be consistent in naming! The name you define for your field here will be referenced multiple times in other documents as a part of the process of creating a facet, so make sure you stick to your choice of underscores/hyphens. For the inscription category we will need to create the following field:
`<field name="inscription_category" required="false" indexed="false" multiValued="true" stored="true" type="string"/>` 
1. **RESTART EFES** — You can restart the server running EFES with Ctrl + C in your Command line / Terminal. This step is needed so that Solr receives its instructions regarding the new field we've created in the schema. Failing to do this will result in unsuccessful indexing.
1. **Tei-to-solr.xsl** — We now need to change the stylesheet that converts our EpiDoc TEI documents into Solr index documents. There are two files with this name - one lives in the kiln folder and therefore should never be modified. We need the file that is in **webapps/ROOT/stylesheets/solr** — this file imports the Kiln-core tei-to-solr stylesheet and allows us to safely customize it without risking to break any of EFES' functionality. Let's take a look at what this stylesheet contains. Right below the namespace declarations is the import of the Kiln-core stylesheet; then there's a description of what this file is; further down we have a template that is matching on the root of the document — we should leave this template as it is! Near the end, right under the comment, there is an empty template — `<xsl:template name="extra_fields" />`. This template is called in the core-kiln tei-to-solr.xml, so we need to open it and inside it call the templates responsible for all of our new facets. The three steps we need to follow here are **naming, matching and calling**.
    * **Name** your template under `<xsl:template name="extra_fields" />` and above the closing `</xsl:stylesheet>`. The naming pattern should represent the field you have already created in the schema.xml. In our case our new template has name="field_inscription_category". Inside we need to use xsl:apply-templates selecting the xpath to the markup containing the data we want to make a facet for. It is useful to add a mode attribute here (with an arbitrary name, reflecting that this is a facet of inscription categories, in our case) so that we avoid clashing templates. This is what we want to have in the end of this step:

        ```xml
        <xsl:template name="field_inscription_category">
          <xsl:apply-templates mode="facet_inscription_category" select="//tei:summary/@corresp"/>
        </xsl:template>
        ```

    * **Match** your new template below the template matching on / and above the comment. The match attribute should also contain the path to the markup containing your data. We can again take the precaution of using the _mode_ attribute. Inside we want to put the field with the name we've defined in the schema and in the field we want to get the information that will feeding the facet. This is what we should get:

        ```xml
        <xsl:template match="tei:summary/@corresp" mode="facet_inscription_category">
          <field name="inscription_category">
            <xsl:value-of select="."/>
          </field>
        </xsl:template>
        ```
    * **Call** your new template by opening the empty template named extra_fields and adding a call to it inside:
    `<xsl:template name="extra_fields" >
       <xsl:call-template name="field_inscription_category"/>
     </xsl:template>`
1. **Index through Admin** to collect the data for the facet.
1. **Facet_query.xml** — We've taken care of the indexing part of the process and Solr has received and stored the data that will feed the facet. We now need to fix the querying part and ask Solr to give us this data back in a respective facet field. The list of facet fields that display the results given from solr is in facet_query.xml that lives in **webapps/ROOT/assets/queries/solr**. Create a new `<facet.field>` element containing the name of the facet - `<facet.field>inscription_category</facet.field>`
1. **If you are using authority files, you also need to add a new lookup field in config.xmap** that lives in **webapps/ROOT/sitemaps/**. The list of fields is in the `<rdf-facet-lookup-fields>` element c. line 70. Add the name of the field separated from the rest with a comma and no white-space.
1. If that markup hasn’t been already harvested before, change authority-to-rdf.xsl to harvest the rdf from the authority lists.
