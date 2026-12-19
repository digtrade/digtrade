
The Trading Consequences database contains the text mining output for the last round of processing completed for the project in December 2013 and is the back-end to all of the [online visualisations](http://tradingconsequences.blogs.edina.ac.uk/access-the-data/) to make it more accessible to historians and other users.  We provide a download of the database for anyone who would like to work with it directly.

**Download**

The download that used to be at tcqdev.edina.ac.uk is no longer online. The database is now archived on Zenodo:

[https://doi.org/10.5281/zenodo.25345247](https://doi.org/10.5281/zenodo.25345247)

The dump, `trading_consequences_database_2013.sql.gz`, is approx. 9GB in size (approx. 50GB uncompressed). It is a plain SQL dump of the text mining tables (those named `api_*`). Because of its size it is split into ten parts (`.part00` to `.part09`). Download all ten and rejoin them in order:

```
cat trading_consequences_database_2013.sql.gz.part* > trading_consequences_database_2013.sql.gz
md5sum trading_consequences_database_2013.sql.gz   # f9d89780c26eeee121f65737bb35e558
```

On Windows, use `copy /b` with the parts listed in order. Checksums for the individual parts are in `parts.md5`.


**Restoring the Database**

Create a new PostgreSQL database, install the PostGIS extension <http://postgis.net> in it, and load the dump with ``psql``:

```
createdb <dbname>
psql -d <dbname> -c "CREATE EXTENSION postgis"
gunzip -c trading_consequences_database_2013.sql.gz | psql -d <dbname>
```

Once restored and the indexes have finished building the database is approx. 65GB in size. It was last restored on PostgreSQL 16 with PostGIS 3.


**Database Content**

The database contains the text mining output obtained from processing over 200,000 historical documents. The datasets which were processed are listed [here](http://tradingconsequences.blogs.edina.ac.uk/about/the-corpus/).  The database contains the following tables:

*Documents* contains information about the 200,871 mined documents including document title, author, publication year, collection, and a URL to the original digitised document.

*Commodity Mentions* contains all mentions of each commodity (currently 28,595,550) reproducing exactly the spelling of the commodity in the text. Each commodity mention is linked to the corresponding document, the page identifier, the sentence snippet from which it was extracted, and the corresponding DBpedia concepts and categories. The latter helps to categorize, for example, commodity mentions that refer to the same commodity but are spelled differently.

*Location Mentions* contains all location mentions along with their corresponding document, page identifier, and sentence snippet. Furthermore, we store their latitude/longitude coordinates and GeoNames identifier. There are currently 74,744,515 location mentions stored in the database, corresponding to 2,275,186 unique locations identified in the corpus.

*Commodity-Location Relations* contains the commodity-location relations identified by text mining component (13,969,659 in total) across the entire document corpus which are stored in this additional table.  Each commodity-location pair is linked to the corresponding commodity/location mentions tables via identifiers to enrich them with additional information such as the corresponding document, sentence snippet, commodity concept, and latitude and longitude.

**Publications**

If you are using this database for your research, please cite the Trading Consequences white paper:

Ewan Klein, Beatrice Alex, Claire Grover, Richard Tobin, Colin Coates, Jim Clifford, Aaron Quigley, Uta Hinrichs, James Reid, Nicola Osborne and Ian Fieldhouse. Digging Into Data White Paper: Trading Consequences, March 2014. ([pdf](http://tradingconsequences.blogs.edina.ac.uk/files/2014/03/DiggingintoDataWhitePaper-final.pdf)]

**Disclaimer**

The information stored in the database is the text mining output for over 200,000 historical documents.  The mined information has been extracted automatically and contains errors.  When working with the database and intrepreting the results we therefore recommend some level of checking the context of the information in the original documents via close reading.