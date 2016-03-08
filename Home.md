Welcome to the Solr-Search wiki!

# Solr Query
## Parameters:
List of available parameters and the purpose.
* **qt** -- Query handler for the request. Standard query handler is used if not specified. 
* **q** -- It is used to specify the query event.
* **fq** -- Used to specify filter queries.
* **sort** -- Used to sort the results in ascending or descending order.
* **start, rows** -- Start specifies the starting number of the result set. By default it is zero. rows specify the number of records to return.
* **fl** -- Used to return selective fields.
* **wt** -- Specifies the response format. Default is XML.
* **indent** -- Setting to true makes the response more readable.
* **debugQuery** -- Setting the parameter to true gives the debugging information as part of response.
* **facet** -- Setting to true enables the faceting.
* **spellcheck** -- Setting to true help in searching similar terms.

## Score:
` q=keywords:(word1 OR word2 OR word3 OR ...) `  
Solr gives a higher score to documents that match more keywords so they will be the first 
results. The assigned score can be shown in result by appending `fl=*,score` to the query. 
The ( ) causes the search to be insensitive to the order of the words. 

# Schema 
The default search field can be defined in the schema:
~~~xml
<defaultSearchField>keywords</defaultSearchField> 
~~~
it avoids the emphasis  
# Solr Stemming

**How to enable stemming for a field?**  
Add the following XML node to the schema(.xml) file.  
~~~xml
<field name="content" type="text_stem" indexed="true" stored="true" multiValued="true"/>
~~~
then define the fieldType for "text_stem" as follows:  
~~~xml
<fieldType name="text_stem">
<analyzer>
<tokenizer class="solr.WhitespaceTokenizerFactory"/>
<filter class="solr.LowerCaseFilterFactory"/>
<filter class="solr.SnowballPorterFilterFactory"/>
</analyzer>
</fieldType>
~~~


# Questions and Notes

