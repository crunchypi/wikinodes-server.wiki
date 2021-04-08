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
#### func Start(db db.StoredWikiManager, cache db.CacheManager) error
#### func (h *handler) setRoutes()
#### func (h *handler) trySendWikiData(w http.ResponseWriter, data interface{}, fetcherr error)
#### func (h *handler) tryUnpackRequestOptions(w http.ResponseWriter, r *http.Request, targetOpt interface{}) bool
#### func (h *handler) searchArticlesByID(w http.ResponseWriter, r *http.Request)
#### func (h *handler) searchArticlesByTitle(w http.ResponseWriter, r *http.Request)
#### func (h *handler) searchArticlesByContent(w http.ResponseWriter, r *http.Request)
#### func (h *handler) searchArticlesByNeighs(w http.ResponseWriter, r *http.Request)
#### func (h *handler) searchHMLByID(w http.ResponseWriter, r *http.Request)
#### func (h *handler) checkRelsExist(w http.ResponseWriter, r *http.Request)
#### func (h *handler) randomArticles(w http.ResponseWriter, r *http.Request)
#### func (h *handler) midDOS(next http.Handler) http.Handler
#### func extractIP(r *http.Request) (string, bool)