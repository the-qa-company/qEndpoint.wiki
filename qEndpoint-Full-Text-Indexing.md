In qEndpoint, you can configure into the repo_model.ttl file an index to enable full-text or GeoSPARQL indexing

[You have multiple example of model here](https://github.com/the-qa-company/qEndpoint/tree/master/hdt-qs-backend/src/test/resources/model), but we will describe how to add a simple node to handle this.

## Simple text indexing

You can describe a simple node do text indexing like this one:

```turtle
# Specify the main node
mdlc:main mdlc:node _:mainNode .
_:mainNode mdlc:type mdlc:luceneNode ;
            # Describe the location of the lucene directory, you can use mdlc:parsedString for template strings
            mdlc:dirLocation "${locationNative}lucene"^^mdlc:parsedString ;
            # Define the language(s) indexed by the Lucene index, here "fr" (French) and "es" (Spanish) (uncomment to add)
            # mdlc:luceneLang "es", "fr" ;
            # Define the reindex query for the lucene sail, the query should be ordered by ?s
            mdlc:luceneReindexQuery "SELECT * {?s ?p ?o} order by ?s" ;
            # Describe the evaluation mode of the queries, for native or endpointStore storage, use NATIVE
            mdlc:luceneEvalMode "NATIVE"^^mdlc:parsedString.
```

For location on disk, you can use the predefined options like `locationNative` for example, you can use all [the predefined options here](https://github.com/the-qa-company/qEndpoint/blob/master/hdt-qs-backend/src/main/java/com/the_qa_company/qendpoint/store/EndpointFiles.java)

You can then search with the search virtual properties in your SPARQL queries:

```SPARQL
PREFIX search: <http://www.openrdf.org/contrib/lucenesail#>

?subj search:matches [
	      search:query "search terms...";
	      search:property my:property;
	      search:score ?score;
	      search:snippet ?snippet ] .
```

## Multiple index with flux filtering

[You can find demo models here](https://github.com/the-qa-company/qEndpoint/tree/master/hdt-qs-backend/src/test/resources/model)

With qEndpoint, you can config multiple Full-text index to have specific rules to search over them.

In you `model.ttl`, you can create a Lucene node like explained in the [Simple text indexing](#simple-text-indexing) part, but you can also add filter to your node to only handle certain triples. This is done by using filters.

### Filters

Start by creating a filter node, here we will call it `_:filterNode` and it will filter the node `_:luceneNode`

```turtle

_:filterNode mdlc:type mdlc:filterNode ;
             mdlc:paramFilter [
                  mdlc:type mdlc:typeFilterLuceneExp
             ] ;
             mdlc:paramLink _:luceneNode .
```

You can describe the type of the node with the `mdlc:type` predicate, you have multiple type available:

- `mdlc:typeFilterLuceneExp` : Will only pass the SPARQL queries with a Lucene `search:matches` query.
  
  Example:
  ```turtle
  _:filterNode mdlc:type mdlc:filterNode ;
               mdlc:paramFilter [
                    mdlc:type mdlc:typeFilterLuceneExp
               ] ;
               mdlc:paramLink _:luceneNode .
  ```
- `mdlc:typeFilterLuceneGeoExp` : Will only pass the SPARQL queries with a Lucene GeoSPARQL query.
  
  Example:
  ```turtle
  _:filterNode mdlc:type mdlc:filterNode ;
               mdlc:paramFilter [
                    mdlc:type mdlc:typeFilterLuceneGeoExp
               ] ;
               mdlc:paramLink _:luceneNode .
  ```
- `mdlc:predicateFilter` : Will only pass during add/remove/get the triples with the described predicate(s)
  - Required param: `mdlc:typeFilterPredicate <predicates>`
  
  Example, here `my:text1`, `my:text2` and `my:text3` are the filtered predicates, but you can also specify only 1 or more than 3:
  ```turtle
  _:filterNode mdlc:type mdlc:filterNode ;
               mdlc:paramFilter [
                     mdlc:type mdlc:predicateFilter ;
                     # The filtered predicates
                     mdlc:typeFilterPredicate my:text1, my:text2, my:text3
               ] ;
               mdlc:paramLink _:luceneNode .
  ```
- `mdlc:languageFilter` : Will only pass during add/remove/get the triples with a literal of a particular language, **the `mdlc:luceneLang` parameter is faster for the Lucene nodes, it is mentionned here for custom implementations.**
  - Required param: `mdlc:languageFilterLang "langs"`: set the filtered languages
  - Optional param: `mdlc:acceptNoLanguageLiterals []`: allow to pass literals without languages
  
  Example, here `"es"`, `"fr"` and `"it"` are the filtered languages, but you can also specify only 1 or more than 3:
  ```turtle
  _:filterNode mdlc:type mdlc:filterNode ;
               mdlc:paramFilter [
                     mdlc:type mdlc:languageFilter ;
                     # The filtered languages
                     mdlc:languageFilterLang "es", "fr", "it" ;
                     # Do we accept literals without any language
                     # mdlc:acceptNoLanguageLiterals []
               ] ;
               mdlc:paramLink _:luceneNode .
  ```


```java

// TODO: Explain types of filter (wip)
//       + BOOLEAN op over filters

// TODO: Explain multi-filter

// TODO: Explain Reindex query

// TODO: Explain chains

```