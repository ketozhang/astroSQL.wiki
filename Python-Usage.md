## Typical Usage

```Python
from astrosql import AstroSQL
from astrosql.sqlconnector import connect

connection = connect() # reads from config.yml or you can manually input connect(DATABASE, USER, PASSWORD, HOST)
db = AstroSQL(connection) # API instance for the database you'll be working with

# Working with Tables
db.tables.keys() # returns a dict with keys as table names all accessible by db.get_table('table_name')
sn_table = db.get_table('supernova')

# Ways to query/get rows
db.get_by_radec(sn_table, 10, 10, 10) # first argument, table can be string 'supernova' as well
db.get_by_objname(sn_table, '2017ein')
```