There are many specialized tests in SWObjects, coming from different authorities.

* [SPARQL 1.0](#SPARQL1.0)
* [SPARQL 1.1](#SPARQL1.1)
* [Direct Mapping](#DM)

## <a id="SPARQL1.0">SPARQL 1.0</a>

## <a id="SPARQL1.1">SPARQL 1.1</a>

## <a id="DM">Direct Mapping</a>
Check out the tests with subversion:

    hg -q clone https://dvcs.w3.org/hg/rdb2rdf-tests tests/rdb2rdf-tests

The Direct Mapping tests invoke ''bin/dm-materialize'' on any of these databases:
* [MySQL](#MySQL)
* [Postgres](#Postgres)
* [Oracle](#Oracle)

### <a id="MySQL">MySQL</a>
Create a user DM (presuming administrative access by the user "root"):

    mysqladmin -u root --default-character-set utf8 create DM
    mysql -u root DM -e "CREATE USER 'DM'@'localhost' IDENTIFIED BY 'DM';"
    mysql -u root DM -e "GRANT SELECT ON db_base.* TO db_user@'localhost' IDENTIFIED BY 'db_passwd';"

### <a id="Postgres">Postgres</a>

### <a id="Oracle">Oracle</a>
You can't imagine what awaits you.