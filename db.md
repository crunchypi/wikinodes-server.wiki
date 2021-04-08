## 1: Why?

This server uses a couple of databases and this pkg is a container for code related to that. Specifically, there are a couple of sub-packages ([neo4j](https://github.com/crunchypi/wikinodes-server/wiki/neo4j) and [redis](https://github.com/crunchypi/wikinodes-server/wiki/redis)), in addition to a couple of files containing interfaces(protocol.go) and a data carrier type (types.go)

----
## 2: Types & interfaces.
- [```type StoredWikiManager interface```](#type-storedwikimanager-interface) (specifies how main db should be accessed for wiki content)
- [```type CacheManager interface```](#type-cachemanager-interface) (specifies IP caching for API spam mitigation and article recommendation)
- [```type WikiData struct```](#type-wikidata-struct) (simple data carrier for default wiki article data)
----
## 3: Index.
- [```type StoredWikiManager interface```](#type-storedwikimanager-interface)
    - [```SearchArticlesByID(id int64) ([]*WikiData, error)```](#searcharticlesbyidid-int64-wikidata-error)
    - [```SearchArticlesByTitle(title string) ([]*WikiData, error)```](#searcharticlesbytitletitle-string-wikidata-error)
    - [```SearchArticlesByContent(str string, limit int) ([]*WikiData, error)```](#searcharticlesbycontentstr-string-limit-int-wikidata-error)
    - [```SearchArticlesNeighsByID(id int64, limit int) ([]*WikiData, error)```](#searcharticlesneighsbyidid-int64-limit-int-wikidata-error)
    - [```SearchArticlesHTMLByID(id int64) (string, error)```](#searcharticleshtmlbyidid-int64-string-error)
    - [```CheckRelsExistByIDs(relIDs [][2]int64) ([]bool, error)```](#checkrelsexistbyidsrelids-2int64-bool-error)
    - [```RandomArticles(amount int) ([]*WikiData, error)```](#randomarticlesamount-int-wikidata-error)
    - [```IncrementRel(vID, wID int64) error```](#incrementrelvid-wid-int64-error)

- [```type CacheManager interface```](#type-cachemanager-interface)
    - [```SetLastQueryID(ip string, id int64) bool```](#setlastqueryidip-string-id-int64-bool)
    - [```LastQueryID(ip string) (int64, bool)```](#lastqueryidip-string-int64-bool)
    - [```CheckRegDOSIP(ip string) (bool, error)```](#checkregdosipip-string-bool-error)

- [```type WikiData struct```](#type-wikidata-struct)

----
## 4: Details.

### type StoredWikiManager interface
StoredWikiManager specifies interface for interacting with a DB which keeps wikipedia articles.
<br><br>

#### SearchArticlesByID(id int64) ([]*WikiData, error)
SearchArticlesByID will search through articles by their IDs and return all matches.
<br><br>

#### SearchArticlesByTitle(title string) ([]*WikiData, error)
SearchArticlesByTitle will search through articles by their title and return all matches.
<br><br>

#### SearchArticlesByContent(str string, limit int) ([]*WikiData, error)
SearchArticlesByContent will do a full-text search through the database for content that contains the specified string. This will be a search on an index named 'ArticleContantIndex' so thah must be enabled with the following indexing:
```
// Cypher(neo4j) syntax:
CALL db.index.fulltext.createNodeIndex("ArticleContentIndex",["WikiNode"],["content"])
```
<br><br>

#### SearchArticlesNeighsByID(id int64, limit int) ([]*WikiData, error)
SearchArticlesNeightsByIDs will search for article 'A' by its ID and return articles that were linked from 'A'.
<br><br>

#### SearchArticlesHTMLByID(id int64) (string, error)
SearchArticlesHTMLByID will get the HTML from an article with the specified ID.
<br><br>

#### CheckRelsExistByIDs(relIDs [][2]int64) ([]bool, error)
CheckRelsExistsByIDs will check if there is a relationship between articles, i.e if one links another. The Expected argument should be an slice containing another two-element array where index 0 should have a 'from' id and index 0 should have a 'to' id. For example if there are two articles, where the first one has id 1 and links to another article with id 2, then the query `[[1,2]]` will field [true]. If there was no relationship, then the result is [false]. This applies to all nested slices.
<br><br>

#### RandomArticles(amount int) ([]*WikiData, error)
RandomArticles will return a specified amount of randomly picked articles.
<br><br>

#### IncrementRel(vID, wID int64) error
IncrementRel increments the relationship between two nodes with the given IDs. The incremented relationship is of type HYPERLINKS, where property is 'lookups'. This method is intended to be used for increments such for the purpose of treating the graph as a markov-chain (for article recommendation). Note, the 'lookups' property does not need to exist before using this method.
<br><br>



----
### type CacheManager interface
CacheManager specifies interface for using a cache for service improvements. Specifically, it is used for caching IPs as a mitigation against API spam & it is used to keep track graph paths (Wikipedia exploration) so article recommendation is possible.
<br><br>

#### SetLastQueryID(ip string, id int64) bool
SetLastQueryID tries to set a query id for an ip. Intended to be used for keeping track of which Wikipedia Articles a front-end client searches for, for the purpose of article recommendation.
<br><br>

#### LastQueryID(ip string) (int64, bool)
LastQueryID is the counterpart of SetLastQueryID, it simply tries to retrieve a Wikipedia Article for a given IP.
<br><br>

#### CheckRegDOSIP(ip string) (bool, error)
Used to prevent service spam. Calling this method will increment the counter for an IP and check if it has exceeded an allowance over a time period (see pkg vars dosguardAllowance & dosguardExpiration). If True is returned, then the IP is good for more requests.
<br><br>

----
### type WikiData struct
WikiData represents a packet of 'normal' data retrieved from the database for normal front-end operations. This does not include the html because that must be fetched separately, as that is relatively rare.