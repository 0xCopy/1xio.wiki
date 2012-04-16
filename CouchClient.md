
### 1xio hosts gwt using 
 
 mvn war:exploded 

### sample output
 
jim@localhost /vol/big240/snap/jim/work/reverseOn $ mvn war:exploded;cd target/reverseOn-0.1.0.BUILD-SNAPSHOT;java -jar ~/work/1xio/target/1xio-1.0-SNAPSHOT.jar roscreen
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building reverseOn 0.1.0.BUILD-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-war-plugin:2.1.1:exploded (default-cli) @ reverseOn ---
[INFO] Exploding webapp
[INFO] Assembling webapp [reverseOn] in [/vol/big240/snap/jim/work/reverseOn/target/reverseOn-0.1.0.BUILD-SNAPSHOT]
[INFO] Processing war project
[INFO] Copying webapp resources [/vol/big240/snap/jim/work/reverseOn/src/main/webapp]
[INFO] Webapp assembled in [116 msecs]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.370s
[INFO] Finished at: Sun Apr 15 20:00:16 PDT 2012
[INFO] Final Memory: 5M/179M
[INFO] ------------------------------------------------------------------------
feedstring: /roscreen/_changes?include_docs=true&feed=continuous&heartbeat=45000
<<<<328
<<<321
**==={"seq":5,"id":"config_default","changes":[{"rev":"5-0fa29cd07ba9d98104cbc1325d0d8944"}],"doc":{"_id":"config_default","_rev":"5-0fa29cd07ba9d98104cbc1325d0d8944","silly":null,"_attachments":{"cities.json":{"content_type":"application/json","revpos":4,"digest":"md5-dyM2LO1wxDrmmKzJvFireQ==","length":9722,"stub":true}}}}**
**+++config_default**  


[...] time passes

longpoll heartbeat

<<<<6
<<<1
===
