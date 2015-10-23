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

```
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

## Examples 

```
input {
  file {
    path => "/home/richard/apps/logstash-2.0.0-beta3/testXml.log"
    start_position => "beginning"
     codec => multiline {
       pattern => "^<PhysicalAssetMessage(.*)>"
       negate => true
       what => previous
     }
  }
}

filter {
#  mutate {
#    strip => "message"
#  }

  xml {
    source => message
    target => physicalasset

    # remove ns schema from PhysicalAssetMessage
    remove_namespaces => false

    # remove any redundant fields left
    #remove_field => [ "@version", "@timestamp", "tags", "host", "path", "type", "message" ]
  }
}

output{
  stdout{

  }
    elasticsearch {
      index => "physicalasset"
    }
}
```
## Links and Reference 
* cood from a [Logstash cookbook](https://github.com/jamtur01/logstashbook-code)

## Alternatives 
Elastic seem to have two alternative shippers in the works 
* [filebeat](https://github.com/elastic/filebeat)
* [packetbeat](https://github.com/elastic/packetbeat)

### Filebeat 
* [gettting started](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-getting-started.html) guide 

File beat is a go binary that can be downloaded as per the getting started curl or ```go get github.com/elastic/filebeat```

Filebeat command line is used to start, stop, provide a config file 
*Note:* filebeat will by default grab it's config file from elastic search

```console
sudo /etc/init.d/filebeat start
```