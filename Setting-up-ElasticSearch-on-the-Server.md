Install java on server

```sudo apt-get install default-jre```

```sudo apt-get install default-jdk```

Download the elasticsearch Archive

```wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.90.7.tar.gz```

Extract the tar file

```tar -xf elasticsearch-0.90.7.tar.gz```

Navigate to elasticsearch at /etc/

```cd /etc```

Bin run the elasticsearch server

``` ./bin/elasticsearch ```

Navigate to the loadPodcastsElastic.js and node run the file

```node loadPodcastsElastic.js```