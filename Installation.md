# Installation instructions

This page contains instructions for installing and setting up YodaQA and all required libraries.<br/>
All work done for the RoboTutor project lives in the ``dutch`` branch.

## YodaQA
See the [installation instructions](https://github.com/RoboTutor/yodaqa#installation-instructions) in the original repository.
## Apache Solr
Download and process the Wikipedia articles:
* Download a Dutch Wikipedia dump from [nlwiki](https://dumps.wikimedia.org/nlwiki/) (the version used in this project is 20160501).<br/>
The dump named ``nlwiki-*-pages.articles.xml.bz2`` should be used.
* Follow the remaining [instructions](https://github.com/brmson/yodaqa/tree/master/data/enwiki#plaintext-wikipedia) in the original repository.

Set up Solr:
* Download and extract [Solr](http://archive.apache.org/dist/lucene/solr/) (the version used in the project is 6.0.0).
* Follow the remaining [instructions](https://github.com/brmson/yodaqa/tree/master/data/enwiki#solr-import) in the original repository, **BUT**:
  * Replace any ``enwiki``'s with ``nlwiki``.
  * When starting the server, execute the following command from within the ``solr`` subdirectory:<br/>
``bin/solr start -s example/nlwiki -m 2g`` (the last option indicates the maximum amount of memory (2GB in this case) to allocate to the process).
  * For the importing, open [http://localhost:8983/solr/](http://localhost:8983/solr/), select the ``nlwiki`` core, go to the ``Dataimport`` tab, select ``doc`` from the ``Entity`` dropdown menu, and click ``Execute``.

## Apache Jena Fuseki
For DBpedia entries.
## Label lookup service
For checking whether DBpedia entries exist for a given label.

* Follow the [instructions](https://github.com/brmson/label-lookup#setup) in the original repository, but change the input data indicated there according to the DBpedia dump used to set up Jena.

## Open Dutch Wordnet
For word similarity checking.

* Clone the [OpenDutchWordnet](https://github.com/cltl/OpenDutchWordnet) repository.

## Alpino parser
For analyzing Dutch sentences.

* Download the [Alpino parser](http://www.let.rug.nl/vannoord/alp/Alpino/versions/binary/).