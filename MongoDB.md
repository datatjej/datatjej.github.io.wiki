## Regular commands
- `show dbs` - display all available databases
- `use <database>` - switch to specific database
- `show collections` - display all collections in a database
- `db.<collection_name>.find()` - show contents of specific collection (e.g. `db.calendar_doc.find()`)

## Mongodump
Run the following command independently from the mongo shell: <br>
- `mongodump --db <database_name> --collection <collection_name>` - make mongodump (e.g. `mongodump --db indexsvc --collection contacts_doc`)