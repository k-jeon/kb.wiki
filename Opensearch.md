Ref: https://opensearch.org/docs/latest/#docker-quickstart

## Quickstart

1. Run the following commands: they will set up a two-node cluster of OpenSearch and OpenSearch Dashboards.

```
docker pull opensearchproject/opensearch:2.3.0
docker run -p 9200:9200 -p 9600:9600 -e "discovery.type=single-node" opensearchproject/opensearch:2.3.0
```

2. In a new terminal session, run to see it works correctly:

```
curl -XGET  --insecure -u 'admin:admin' 'https://localhost:9200'
```

3. Create your first index:

```
curl -XPUT --insecure -u 'admin:admin' 'https://localhost:9200/my-first-index'
```

4. Add some data to your newly created index:

```
curl -XPUT --insecure -u 'admin:admin' \
    'https://localhost:9200/my-first-index/_doc/1' \
    -H 'Content-Type: application/json' \
    -d '{"Description": "To be or not to be, that is the question."}'
```

5. Retrieve the data

```
curl -XGET --insecure -u 'admin:admin' \
    'https://localhost:9200/my-first-index/_doc/1'
```

6. You can delete the data:

```
curl -XDELETE --insecure -u 'admin:admin' \
    'https://localhost:9200/my-first-index/_doc/1'
```

7. Finally, you can delete the index, too:

```
curl -XDELETE --insecure -u 'admin:admin' \
    'https://localhost:9200/my-first-index/'
```

