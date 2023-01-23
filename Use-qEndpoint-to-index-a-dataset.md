## Start the endpoint

To index a dataset, you need first to start the endpoint, as an example run you can download latest qEndpoint version jar ([latest](https://github.com/the-qa-company/qEndpoint/releases/latest/download/qendpoint.jar)) and run it with this command:

```bash
wget https://github.com/the-qa-company/qEndpoint/releases/latest/download/qendpoint.jar
java -Xmx10G -jar qendpoint.jar
```

10G is the amount of RAM used by the system, 10G is the minimum for the wikidata-all dataset, 6G is enough for the wikidata-truthy dataset. ([see the difference](https://m.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format#Truthy_statements))

## Upload your dataset

Once the endpoint is started, you need to send your dataset, we will use the Wikidata-latest dataset (all) as an example, but you can also use the truthy dataset if you don't want all the statements.

- [latest-all.nt.gz](https://dumps.wikimedia.org/wikidatawiki/entities/latest-all.nt.gz)
- [latest-truthy.nt.gz](https://dumps.wikimedia.org/wikidatawiki/entities/latest-all.nt.gz)

To send your dataset you can use this command

```bash
curl "http://127.0.0.1:1234/api/endpoint/load" -F "file=@latest-all.nt.gz"
```

qEndpoint supports a large amount of RDF file formats with gz, bz and xy compression. Here latest-all.nt.gz is our file and 127.0.0.1:1234 is the endpoint location.

You need to wait for your dataset to be indexed and you will have a full SPARQL endpoint done.
