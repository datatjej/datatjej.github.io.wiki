## Regular commands
- `show dbs` - display all available databases
- `use <database>` - switch to specific database
- `show collections` - display all collections in a database
- `db.<collection_name>.find()` - show contents of specific collection (e.g. `db.calendar_doc.find()`)

## Mongodump
Run the following command independently from the mongo shell: <br>
- `mongodump --db <db_name> --collection <collection_name>` - make mongodump (e.g. `mongodump --db indexsvc --collection contacts_doc`) <br> <br>
This creates a bson file in a `dump/<db_name>/` folder. Bson (binary javascript object notation) is a binary-encoded serialization of JSON documents. <br><br>
To import the bson backup file to a new mongodb instance, run the following command:
- `mongorestore --db <db_name> <path_to_bson_file>`