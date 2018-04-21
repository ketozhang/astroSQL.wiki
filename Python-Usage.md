## Typical Usage

Consider the the following SQL table (not real data) located at the database table `images.supernova`:

| image             | supernova | RA | DEC |
|:-------------------|:-----------|:----|:-----|
| sn1604_16041009   | sn1604    | 0  | 0   |
| sn2005ay_20050327 | sn2005    | 0  | 0   |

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
db.get_by_column(sn_table, 'supernova', 'sn1604') # args are get_by_column(table, column, query)
```