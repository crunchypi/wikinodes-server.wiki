## 1: Why?

This repo contains code for serving content over the network so having server code is reasonable. Note, most endpoints simply extend queries defined in the [neo4j](https://github.com/crunchypi/wikinodes-server/wiki/neo4j) pkg.


----
## 2: Types & interfaces.
- [```type handler struct```]() (just keeps db-interacting pointers/interfaces covered in the [db](https://github.com/crunchypi/wikinodes-server/wiki/db/_edit) page)

----
## 3: Index.
- [```func Start(db db.StoredWikiManager, cache db.CacheManager) error```](#func-startdb-dbstoredwikimanager-cache-dbcachemanager-error)
- [```type handler struct```](#type-handler-struct)
    - [```func (h *handler) setRoutes()```](#func-h-handler-setroutes)
    - [```func (h *handler) trySendWikiData(w http.ResponseWriter, data interface{}, fetcherr error)```](#func-h-handler-trysendwikidataw-httpresponsewriter-data-interface-fetcherr-error)
    - [```func (h *handler) tryUnpackRequestOptions(w http.ResponseWriter, r *http.Request, targetOpt interface{}) bool```](#func-h-handler-tryunpackrequestoptionsw-httpresponsewriter-r-httprequest-targetopt-interface-bool)
    - [```func (h *handler) searchArticlesByID(w http.ResponseWriter, r *http.Request)```](#func-h-handler-searcharticlesbyidw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) searchArticlesByTitle(w http.ResponseWriter, r *http.Request)```](#func-h-handler-searcharticlesbytitlew-httpresponsewriter-r-httprequest)
    - [```func (h *handler) searchArticlesByContent(w http.ResponseWriter, r *http.Request)```](#func-h-handler-searcharticlesbycontentw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) searchArticlesByNeighs(w http.ResponseWriter, r *http.Request)```](#func-h-handler-searcharticlesbyneighsw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) searchHMLByID(w http.ResponseWriter, r *http.Request)```](#func-h-handler-searchhmlbyidw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) checkRelsExist(w http.ResponseWriter, r *http.Request)```](#func-h-handler-checkrelsexistw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) randomArticles(w http.ResponseWriter, r *http.Request)```](#func-h-handler-randomarticlesw-httpresponsewriter-r-httprequest)
    - [```func (h *handler) midDOS(next http.Handler) http.Handler```](#func-h-handler-middosnext-httphandler-httphandler)
- [```func extractIP(r *http.Request) (string, bool)```](#func-extractipr-httprequest-string-bool)
----
## 4: Details.


### type handler struct
handler serves as a bridge between the app and other packages, mainly db. Also keeps methods in one place.
<br><br>

#### func Start(db db.StoredWikiManager, cache db.CacheManager) error
Start starts the app.
<br><br>

#### func (h *handler) setRoutes()
setRoutes sets up routes for this API.
<br><br>

#### func (h *handler) trySendWikiData(w http.ResponseWriter, data interface{}, fetcherr error)
trySendWikiDataAny takes any <data>, then tries to marshal- and send it to a client. Here, this is meant to send any WikiData.
<br><br>

#### func (h *handler) tryUnpackRequestOptions(w http.ResponseWriter, r *http.Request, targetOpt interface{}) bool
tryUnpackRequestOptions will try to unmarshal the request body into <targetOpt>. If the task fails, then an automatic bad request response is sent to the requester and false is returned. Else, nothing is written to the requester and the return is true.
<br><br>

#### func (h *handler) searchArticlesByID(w http.ResponseWriter, r *http.Request)
searchArticlesByID endpoint accepts a JSON option {id:int}, where the id is used to search a database for an article with that id.
```
# Curl example:
curl http://ip:port/data/search/articles/byid -d "{\"id\":4279}"
```
<br><br>

#### func (h *handler) searchArticlesByTitle(w http.ResponseWriter, r *http.Request)
searchArticlesByTitle endpoint accepts a JSON option {title:string}, where the title is used to search a database for an article with that title.
```
# Curl example:
curl http://ip:port/data/search/articles/bytitle -d "{\"title\":\"Art\"}"
```
<br><br>

#### func (h *handler) searchArticlesByContent(w http.ResponseWriter, r *http.Request)
searchArticlesByContent endpoint accepts a JOSN option {str:string, limit:int}, where str is used to search a database for articles that have that string inside the bulk content (general search) -- the limit option limits the response.
```
# Curl example:
curl http://ip:port/data/search/articles/bycontent -d "{\"str\":\"the\", \"limit\":1}"
```
<br><br>

#### func (h *handler) searchArticlesByNeighs(w http.ResponseWriter, r *http.Request)
searchArticlesByNeighs endpoint accepts a JSON option {id:int, limit:int}, where id searches for a database for an article 'A' with that id, then returns all neighbours of 'A' (hyperlinked from 'A') -- the limit option limits the result.
```
# Curl example:
curl http://ip:port/data/search/articles/byneigh -d "{\"id\":4394, \"limit\":1}"
```
<br><br>

#### func (h *handler) searchHMLByID(w http.ResponseWriter, r *http.Request)
searchHTMLByID endpoint accepts a JSON option {id:int}, where the id is used to search a database for an article. Then, the HTML content of that article is returned.
```
# Curl example:
curl http://ip:port/data/search/html/byid -d "{\"id\":4394}"
```
<br><br>

#### func (h *handler) checkRelsExist(w http.ResponseWriter, r *http.Request)
checkRelsExist endpoint is used to check if article relationships exist and accepts a JSON with the form {rels:[][2]int} . The accepted data is a list of lists where index [0] represents a 'from' article id and index [0] represents a 'to' article id. In other words, if there are two articles in the database where the former has id 8, the latter has id 9, and the former has a link to the latter, then the query `{rels:[[8,9]]}` will return a list with a single true.
```
# Curl example:
curl http://ip:port/data/check/relsexist -d "{\"rels\":[[4394, 4395]]}"
```
<br><br>

#### func (h *handler) randomArticles(w http.ResponseWriter, r *http.Request)
randomArticles endpoint accepts a JSON with form {limit:int}, where the limit specifies how many random articles to return.
```
# Curl example:
curl http://ip:port/data/random/articles -d "{\"limit\":1}"
```
<br><br>

#### func (h *handler) midDOS(next http.Handler) http.Handler
Middleware for automatically rejecting request that have exceeded their allowance. 
<br><br>

#### func extractIP(r *http.Request) (string, bool)
Simply tries to extract the IP from a request.
<br><br>
