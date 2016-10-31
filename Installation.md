# Installation instructions

This page contains instructions for installing and setting up YodaQA and all required libraries.<br/>
All work done for the RoboTutor project lives in the ``dutch`` branch.

Six installations need to be carried out:
* [YodaQA](#yodaqa)
* [Apache Solr](#apache-solr)
* [Apache Jena Fuseki](#apache-jena-fuseki)
* [Label lookup service](#label-lookup-service)
* [Open Dutch Wordnet](#open-dutch-wordnet)
* [Alpino](#alpino-parser)

## [YodaQA](#yodaqa)
* Clone the repository and switch to the ``dutch`` branch:<br/>
```
git clone https://github.com/RoboTutor/yodaqa.git
git checkout dutch
```
* Follow the [installation instructions](https://github.com/RoboTutor/yodaqa#installation-instructions) in the original repository.

## [Apache Solr](#solr)
Download and process the Wikipedia articles:
* Download a Dutch Wikipedia dump from [nlwiki](https://dumps.wikimedia.org/nlwiki/) (the version used in this project is 20160501).<br/>
The dump named ``nlwiki-*-pages.articles.xml.bz2`` should be used.
* Follow the remaining [instructions](https://github.com/brmson/yodaqa/tree/master/data/enwiki#plaintext-wikipedia) in the original repository.

Set up Solr:
* Download and extract [Solr](http://archive.apache.org/dist/lucene/solr/) (the version used in this project is 6.0.0).
* Follow the remaining [instructions](https://github.com/brmson/yodaqa/tree/master/data/enwiki#solr-import) in the original repository, **BUT**:
  * Replace any ``enwiki``'s with ``nlwiki``.
  * When starting the server, execute the following command from within the ``solr`` subdirectory:<br/>
``bin/solr start -s example/nlwiki -m 2g`` (the last option indicates the maximum amount of memory (2GB in this case) to allocate to the process).
  * For the importing, open [http://localhost:8983/solr/](http://localhost:8983/solr/), select the ``nlwiki`` core, go to the ``Dataimport`` tab, select ``doc`` from the ``Entity`` dropdown menu, and click ``Execute``.

## [Apache Jena Fuseki](#jena-fuseki)
* Download the DBpedia dumps according to these [instructions](https://github.com/brmson/yodaqa/tree/d/seznam/data/dbpedia#download-data-files) (the dump version used in this project is **2016-04**), taking care to:
  * replace the ``2015-10`` with the desired version, and
  * replace ``cs`` in the URLs with ``nl``.
* Set up Jena as the RDF database by following the next set of [instructions](https://github.com/brmson/yodaqa/tree/d/seznam/data/dbpedia#set-up-rdf-database).<br/>
The versions used in this project are Apache Jena 3.1.0 and Apache Jena Fuseki 2.4.0.<br/>
The original instructions still hold true for these versions, apart from a small change when starting the Fuseki server:
  * When starting the server, the path to the ``db`` folder (created when setting up the Jena database) needs to be specified for the ``--loc`` option.
The command, when executed within the Jena Fuseki folder, therefore becomes:<br/>
``./fuseki-server --port 3031 --loc ../apache-jena-3.1.0/bin/db/ dbpedia``.

## [Label lookup service](#label-lookup)
For checking whether DBpedia entries exist for a given label.

* Follow the [instructions](https://github.com/brmson/label-lookup#setup) in the original repository, but change the input data indicated in the **Data Preprocessing** section according to the DBpedia dump used to set up Jena.

## [Open Dutch Wordnet](#odwn)
For word similarity checking.

* Clone the [OpenDutchWordnet](https://github.com/cltl/OpenDutchWordnet) repository.
* Extract the ``odwn_orbn_gwg-LMF_1.3.xml.gz`` file in the ``resources/odwn`` directory.
* Create an environment variable ``ODWN_RESOURCES`` containing the path to the extracted XML file.<br/>
If you extracted it to the same folder as the archive, for example, add the following to your ``.bashrc`` file:<br/>
```
export ODWN_RESOURCES="/path/to/OpenDutchWordnet/resources/odwn/"
```

## [Alpino parser](#alpino)
For analyzing Dutch sentences.

* Download and extract the [Alpino parser](http://www.let.rug.nl/vannoord/alp/Alpino/versions/binary/).
* Create an environment variable ``ALPINO_HOME`` containing the path to the Alpino folder in your ``.bashrc`` file.
For example:<br/>
```
export ALPINO_HOME="/path/to/Alpino"
```