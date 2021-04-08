## 1: Why?

This service uses Redis as a nice-to-have component for two features; IP caching for API spam prevention + DB (Neo4j) query caching for article recommendation. Article recommendation essentially works with a markov-chain-like structure in the database (graph) and so relationships between nodes need some weight property increment. This could, for instance, be done by exposing an API endpoint dedicated for weight increments -- but this opens for exploits that are difficult to control. Instead, Redis is used from an endpoint (mentioned in the [db](https://github.com/crunchypi/wikinodes-server/wiki/db/) page) to keep track of which paths in the Wikipedia graph a user takes, and uses that info to increment the aforementioned weights.  


----
## 2: Types & interfaces.
- [```type RedisManager struct```](type-redismanager-struct) (keeps methods and driver)
----
## 3: Index.
- [```func New(ip, port, pwd string, db int) *RedisManager```](#func-newip-port-pwd-string-db-int-redismanager)
- [```type RedisManager struct```](type-redismanager-struct)
    - [```func (r *RedisManager) SetLastQueryID(ip string, id int64) bool```](#func-r-redismanager-setlastqueryidip-string-id-int64-bool)
    - [```func (r *RedisManager) LastQueryID(ip string) (int64, bool)```](#func-r-redismanager-lastqueryidip-string-int64-bool)
    - [```func (r *RedisManager) CheckRegDOSIP(ip string) (bool, error)```](#func-r-redismanager-checkregdosipip-string-bool-error)

----
## 4: Details.

### type RedisManager struct
Keeps methods and Redis driver
<br><br>

#### func New(ip, port, pwd string, db int) *RedisManager
New sets up- and returns a RedisManager with a Redis client
<br><br>

#### func (r *RedisManager) SetLastQueryID(ip string, id int64) bool
SetLastQueryID tries to set a query id for an ip. Intended to be used for keeping track of which Wikipedia Articles a front-end client searches for, for the purpose of article recommendation.
<br><br>

#### func (r *RedisManager) LastQueryID(ip string) (int64, bool)
LastQueryID is the counterpart of SetLastQueryID, it simply tries to retrieve a Wikipedia Article for a given IP.
<br><br>

#### func (r *RedisManager) CheckRegDOSIP(ip string) (bool, error)
Used to prevent service spam. Calling this method will increment the counter for an IP and check if it has exceeded an allowance over a time period (see pkg vars dosguardAllowance & dosguardExpiration). If True is returned, then the IP is good for more requests.
<br><br>

