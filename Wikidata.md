Wikidata is a central data repository for the websites under Wikimedia. It is not the main data source for these websites. It just collects data from them and enables access to all data from a single source with a structural way.

Data on Wikidata can be queried by using a query language, SPARQL, which stands for "SPARQL Protocol and RDF Query Language" (a traditional recursive abbreviation, yay!). It also provides a Query Builder for people not so proficient in SPARQL.

SPARQL is a bit hard to understand at first. Query Builder really helps by designing the query first in query builder and see the actual corresponding SPARQL query afterwards. For example, a query which retrieves 100 human actresses with blond hair and also Australian citizenship:

```sparql
SELECT DISTINCT ?item ?itemLabel WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P31 ?statement0.
      ?statement0 (ps:P31/(wdt:P279*)) wd:Q5.
      ?item p:P1884 ?statement1.
      ?statement1 (ps:P1884/(wdt:P279*)) wd:Q202466.
      ?item p:P27 ?statement2.
      ?statement2 (ps:P27/(wdt:P279*)) wd:Q408.
      ?item p:P21 ?statement3.
      ?statement3 (ps:P21/(wdt:P279*)) wd:Q6581072.
      ?item p:P106 ?statement4.
      ?statement4 (ps:P106/(wdt:P279*)) wd:Q33999.
    }
    LIMIT 100
  }
}
```

There are a lot of bizarre letters and numbers in there. These are identifiers of actual objects. It can be thought like the row IDs in a relational database. Everything in Wikidata is like an object and everything has a unique identifier like this. Identifiers starts with P are properties (such as occupation, hair color, etc.) and identifiers starts with Q are actual objects or values (such as actress, blond hair, etc.).