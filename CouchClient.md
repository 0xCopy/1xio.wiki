### 1xio hosts gwt using 
 
 mvn war:exploded 

### sample output
 
jim@localhost /vol/big240/snap/jim/work/proj $ mvn war:exploded;cd target/proj-0.1.0.BUILD-SNAPSHOT;java -jar ~/work/1xio/target/1xio-1.0-SNAPSHOT.jar projdb
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[...]
[INFO] ------------------------------------------------------------------------
feedstring: /projdb/_changes?include_docs=true&feed=continuous&heartbeat=45000
** <<<<328  **
** <<<321  **
**==={"seq":5,"id":"config_default","changes":[{"rev":"5-0fa29cd07ba9d98104cbc1325d0d8944"}],"doc":{"_id":"config_default","_rev":"5-0fa29cd07ba9d98104cbc1325d0d8944","silly":null,"_attachments":{"cities.json":{"content_type":"application/json","revpos":4,"digest":"md5-dyM2LO1wxDrmmKzJvFireQ==","length":9722,"stub":true}}}}**
**+++config_default**  
[...] time passes
[longpoll heartbeat...n]