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

#### SearchArticlesByID(id int64) ([]*WikiData, error)
#### SearchArticlesByTitle(title string) ([]*WikiData, error)
#### SearchArticlesByContent(str string, limit int) ([]*WikiData, error)
#### SearchArticlesNeighsByID(id int64, limit int) ([]*WikiData, error)
#### SearchArticlesHTMLByID(id int64) (string, error)
#### CheckRelsExistByIDs(relIDs [][2]int64) ([]bool, error)
#### RandomArticles(amount int) ([]*WikiData, error)
#### IncrementRel(vID, wID int64) error


----
### type CacheManager interface

#### SetLastQueryID(ip string, id int64) bool
#### LastQueryID(ip string) (int64, bool)
#### CheckRegDOSIP(ip string) (bool, error)

----
### type WikiData struct