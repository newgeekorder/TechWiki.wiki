Logstash is run form a config (conf) file and consist of 3 basic options 
* input
* output 
* and filter 


## Input 

e.g input from file 
```
 file {
    type => "mule-ee_log"
    path => [ "/home/mule/mule-enterprise-standalone-3.4.0/logs/mule_ee.log*" ]
    sincedb_path => [ "/home/logstash" ]
  }
```

## Output 

## Filters 

Managing multi-line strings like an xml file 
```
 multiline {
              type => "mule-ee_log"
              pattern => "%{DATESTAMP}"
              negate => true
              what => "previous"
    }
```

### Grok
```
 grok {
         pattern => "%{LOGLEVEL:loglevel}"
         }
    grok {
         pattern => "%{DATESTAMP:logdate}"
         }
    grok {
         pattern => "%{JAVACLASS:javaclass}"
         }
    grok {
         pattern => "(?<CorrelationID>(?<CorrelationID>)(\d*?)(?=</CorrelationID>))"
         }
    grok {
         pattern => "(?<MessageID>(?<MessageID>)(\d*?)(?=</MessageID>))"
         }
    grok {
         pattern => "(?<MessageType>(?<=MessageType>)(.*?)(?=</MessageType>))"
         }
```

Note filters can be conditional 

```json
filter {
  if ([message] =~ /<ROOT/) {
    grok {
      match => [ "message", 
        'number="(?<number>\d+)" number2="(?<number1>\d+)"'
      ] 
    }
  } else if ([message] =~ /<EVENT /) {
    grok { 
      match => [ "message", 'name="(?<name>[^"]+)"']
    }
  }
```

## Links and References 
* testing grok http://grokconstructor.appspot.com/do/match
* https://www.elastic.co/guide/en/logstash/current/plugins-filters-grok.html
