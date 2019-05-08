OpenDXL streaming client can be invoked from command line for testing or checking purposes. Executing it like a standard Java library with no arguments, it will output the help:

```
$ java -jar opendxlstreamingclient-java-sdk-0.0.1-SNAPSHOT.jar

ERROR: There are not options
Option (* = required)                  Description                           
---------------------                  -----------                           
--auth-url <String: auth-url>          The URL to authorization service.     
--cg <String: cg>                      The consumer group name.              
--config <String: config>              The consumer configuration.           
--consumer-id <String: consumer-id>    Consumer Id                           
--consumer-prefix <String: consumer-   Consumer path prefix. (default:       
  prefix>                                /databus/consumer-service/v1)       
--cookie <String: cookie>              Cookie value                          
--domain <String: domain>              Cookie domain value                   
--http-proxy <String: http-proxy>      Http Proxy settings. (default: )      
* --operation <String: operation>      Operations: login | create | subscribe
                                         | consume | commit | subscription   
--password <String: password>          The password to send to authorization 
                                         service.                            
--retry <String: retry>                Retry on fail. (default: true)        
--token <String: token>                The authorized token.                 
--topic <String: topic>                Comma-separated topic list to         
                                         subscribe to: topic1,topic2,...,    
                                         topicN.                             
--url <String: url>                    The URL to hit consumer service.      
--user <String: user>                  The user name to send to authorization
                                         service.                            
--verify-cert-bundle <String: verify-  The ca certificate. (default: )       
  cert-bundle>                
```

### Operations
#### Login

```
$ java -jar opendxlstreamingclient-java-sdk-0.0.1-SNAPSHOT.jar --operation login --auth-url https://localhost:8080/login --user <USER_NAME> --password <PASSWORD> --verify-cert-bundle cerf-file-name.crt

{"code":"200","result":"TOKEN3","options":{"password":["PASSWORD"],"auth-url":["https://localhost:8080/login"],"verify-cert-bundle":["cerf-file-name.crt"],"user":["USER_NAME"],"http-proxy":[""]}}
```