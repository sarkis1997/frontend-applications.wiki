## What have I done today?
* Finished the query I needed.
* I have gained API/Fetching knowledge. I've never done it before, so it's pretty hard for me.
* I tried to fetch the data using my query, but I was encountering a problem. I've figured out that it was related to the lifecycle. In Svelte you need to use 'onMount' (async) or the script might run before component is rendered to the DOM. So for today I have figured out how to write a query in SPARQL and to fetch data into my Svelte app.

### Query
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?description ?objLabel ?img ?period WHERE {
  ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2647> .
  ?cho dc:title ?title .
    FILTER langMatches(lang(?title), "ned")
  OPTIONAL { ?cho dc:description ?description } .
  ?cho edm:object ?obj .
    VALUES ?type { "gereedschap en uitrusting" "slavenketens" }
  ?obj skos:prefLabel ?objLabel .
  ?cho edm:isShownBy ?img .
  ?cho dct:created ?period
}
```

