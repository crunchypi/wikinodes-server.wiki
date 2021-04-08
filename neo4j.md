## 1: Why?

This server uses Neo4j for storage of Wikipedia content and this pkg is written for interacting with that database. It is a sub-pkg of [db](https://github.com/crunchypi/wikinodes-server/wiki/db)

----
## 2: Types & interfaces.
- [```type executeParams struct```](type-executeparams-struct) (helper for executing CQL)
- [```type Neo4jManager struct```](type-neo4jmanager-struct) (implements StoredWikiManager interface from [db](https://github.com/crunchypi/wikinodes-server/wiki/db) pkg)
----
## 3: Index.
- [```type executeParams struct```](type-executeparams-struct)
- [```func New(uri, usr, pwd string) (*Neo4jManager, error)```](#func-newuri-usr-pwd-string-neo4jmanager-error)
- [```type Neo4jManager struct```](type-neo4jmanager-struct)
    - [```func (n *Neo4jManager) execute(x executeParams) error```](#func-n-neo4jmanager-executex-executeparams-error)
    - [```func (n *Neo4jManager) SearchArticlesByID(id int64) ([]*WikiData, error)```](#func-n-neo4jmanager-searcharticlesbyidid-int64-wikidata-error)
    - [```func (n *Neo4jManager) SearchArticlesByTitle(title string) ([]*WikiData, error)```](#func-n-neo4jmanager-searcharticlesbytitletitle-string-wikidata-error)
    - [```func (n *Neo4jManager) SearchArticlesByContent(str string, limit int) ([]*WikiData, error)```](#func-n-neo4jmanager-searcharticlesbycontentstr-string-limit-int-wikidata-error)
    - [```func (n *Neo4jManager) SearchArticlesNeighsByID(id int64, limit int) ([]*WikiData, error)```](#func-n-neo4jmanager-searcharticlesneighsbyidid-int64-limit-int-wikidata-error)
    - [```func (n *Neo4jManager) SearchArticlesHTMLByID(id int64) (string, error)```](#func-n-neo4jmanager-searcharticleshtmlbyidid-int64-string-error)
    - [```func (n *Neo4jManager) CheckRelsExistByIDs(relIDs [][2]int64) ([]bool, error)```](#func-n-neo4jmanager-checkrelsexistbyidsrelids-2int64-bool-error)
    - [```func (n *Neo4jManager) RandomArticles(amount int) ([]*WikiData, error)```](#func-n-neo4jmanager-randomarticlesamount-int-wikidata-error)
    - [```func (n *Neo4jManager) unpackInt64(r neo4j.Result, alias string) (int64, bool)```](#func-n-neo4jmanager-unpackint64r-neo4jresult-alias-string-int64-bool)
    - [```func (n *Neo4jManager) unpackString(r neo4j.Result, alias string) (string, bool)```](#func-n-neo4jmanager-unpackstringr-neo4jresult-alias-string-string-bool)
    - [```func (n *Neo4jManager) unpackWikiData(r neo4j.Result, aliasID, aliasTitle string) (*db.WikiData, bool)```](#func-n-neo4jmanager-unpackwikidatar-neo4jresult-aliasid-aliastitle-string-dbwikidata-bool)
----
## 4: Details.

### type executeParams struct
Exclusively used for Neo4jManager.execute(). Defined as a struct mainly for briefer method signatures.
<br><br>

### type Neo4jManager struct
Neo4jManager -- manages neo4j connection and friends.
<br><br>

#### func New(uri, usr, pwd string) (*Neo4jManager, error)
New attempts to return Neo4jManager with an active Neo4j driver.
<br><br>

#### func (n *Neo4jManager) execute(x executeParams) error
General async-safe executor, expects T executeParams as arg, see type def in this pkg.
<br><br>

#### func (n *Neo4jManager) SearchArticlesByID(id int64) ([]*WikiData, error)
SearchArticlesByID will search through articles by their IDs and return all matches.
<br><br>

#### func (n *Neo4jManager) SearchArticlesByTitle(title string) ([]*WikiData, error)
SearchArticlesByTitle will search through articles by their title and return all matches.
<br><br>

#### func (n *Neo4jManager) SearchArticlesByContent(str string, limit int) ([]*WikiData, error)
SearchArticlesByContent will do a full-text search through the database for content that contains the specified string. This will be a search on an index named 'ArticleContantIndex' so thah must be enabled with the following indexing:
```
// Cypher(neo4j) syntax:
CALL db.index.fulltext.createNodeIndex("ArticleContentIndex",["WikiNode"],["content"])
```
<br><br>

#### func (n *Neo4jManager) SearchArticlesNeighsByID(id int64, limit int) ([]*WikiData, error)
SearchArticlesNeightsByIDs will search for article 'A' by its ID and return articles that were linked from 'A'.
<br><br>

#### func (n *Neo4jManager) SearchArticlesHTMLByID(id int64) (string, error)
SearchArticlesHTMLByID will get the HTML from an article with the specified ID.
<br><br>

#### func (n *Neo4jManager) CheckRelsExistByIDs(relIDs [][2]int64) ([]bool, error)
CheckRelsExistsByIDs will check if there is a relationship between articles, i.e if one links another. The Expected argument should be an slice containing another two-element array where index 0 should have a 'from' id and index 0 should have a 'to' id. For example if there are two articles, where the first one has id 1 and links to another article with id 2, then the query `[[1,2]]` will field [true]. If there was no relationship, then the result is [false]. This applies to all nested slices.
<br><br>

#### func (n *Neo4jManager) RandomArticles(amount int) ([]*WikiData, error)
RandomArticles will return a specified amount of randomly picked articles.
<br><br>

#### func (n *Neo4jManager) IncrementRel(vID, wID int64) error
IncrementRel increments the relationship between two nodes with the given IDs. The incremented relationship is of type HYPERLINKS, where property is 'lookups'. This method is intended to be used for increments such for the purpose of treating the graph as a markov-chain (for article recommendation). Note, the 'lookups' property does not need to exist before using this method.
<br><br>

#### func (n *Neo4jManager) unpackInt64(r neo4j.Result, alias string) (int64, bool)
Unpack into int64, using the alias specified in CQL.
<br><br>

#### func (n *Neo4jManager) unpackString(r neo4j.Result, alias string) (string, bool)
Unpack into string, using the alias specified in CQL.
<br><br>

#### func (n *Neo4jManager) unpackWikiData(r neo4j.Result, aliasID, aliasTitle string) (*db.WikiData, bool)
Unpack neo4j result into db.WikiDataBrief. Aliases are the string aliases used in the CQL.
<br><br>