There are many specialized tests in SWObjects, coming from different authorities.

* [SPARQL 1.0](#SPARQL1.0)
* [SPARQL 1.1](#SPARQL1.1)
* [Direct Mapping](#DM)

## <a id="SPARQL1.0">SPARQL 1.0</a>

## <a id="SPARQL1.1">SPARQL 1.1</a>

## <a id="DM">Direct Mapping</a>
The Direct Mapping tests invoke ''bin/dm-materialize'' on any of these databases:
* [MySQL](#MySQL)
* [Postgres](#Postgres)
* [Oracle](#Oracle)

### <a id="MySQL">MySQL</a>
Presuming administrative access by the user "root":

    mysqladmin -u root create DM
    mysql -u root DM -e "CREATE USER 'DM'@'localhost' IDENTIFIED BY 'DM';"

### <a id="Postgres">Postgres</a>

### <a id="Oracle">Oracle</a>
