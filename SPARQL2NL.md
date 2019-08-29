### About
SPARQL2NL allows for converting SPARQL queries into natural language.
### Example
### Setup
#### From Source
To install Triple2NL you need to download it via [Git](http://en.wikipedia.org/wiki/Git_(software)) and install it via [Maven](http://maven.apache.org/).
```bash
git clone https://github.com/dice-group/LD2NL.git
cd LD2NL
mvn clean install
```
Afterwards, you have to add the dependency to your pom.xml
```xml
<dependency>
  <groupId>org.dice-research</groupId>
  <artifactId>sparql2nl</artifactId>
  <version>0.2.0-SNAPSHOT</version>
</dependency>
```
#### Using Maven Release
<span>1</span>. Add AKSW Maven repository to your pom.xml
```xml
<repository>
  <id>maven.aksw.internal</id>
  <name>University Leipzig, AKSW Maven2 Repository</name>
  <url>http://maven.aksw.org/archiva/repository/snapshots</url>
</repository>

<repository>
  <id>maven.aksw.internal</id>
  <name>University Leipzig, AKSW Maven2 Internal Repository</name>
  <url>http://maven.aksw.org/archiva/repository/internal</url>
</repository>
```
 <span>2</span>. Add dependency to your pom.xml
```xml
<dependency>
  <groupId>org.dice-research</groupId>
  <artifactId>sparql2nl</artifactId>
  <version>0.2.0-SNAPSHOT</version>
</dependency>
```

### Usage
``` java
// this string represents the SPARQL query
String queryString = "..." ;

// create the SPARQL query we want to convert by using JENA API
Query q = QueryFactory.create(queryString);

// We declare the knowledge base that contains the entities of the query.
// This can be useful during the verbalization process, e.g. the KB could contain labels for entities.
// Here, we use the DBpedia SPARQL endpoint.
SparqlEndpoint endpoint = SparqlEndpoint.getEndpointDBpedia();

// create the SPARQL query converter
SimpleNLGwithPostprocessing converter = new SimpleNLGwithPostprocessing(endpoint);

// convert the SPARQL query into natural language
String text = converter.getNLR(q);
```

### Limitations
Currently, we only support SELECT and ASK queries.