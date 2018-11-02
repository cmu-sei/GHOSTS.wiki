# Updating client timelines via the API

## <span style="color:red">This is a temporary workaround until formally handled by the API</span>

### First, we'll need to give our update an ID (this will be automated in the formal fix)

In this example, we'll choose `99` as our Update ID

### Second, we need to place our update on the server:

To create this update we ran the following commands:

```bash
cd App_Data
mkdir updates/99
touch updates/99/timeline.json
```
and then we placed our appropriate json payload in the timeline.json file. This is the update that will be pushed to the clients we enter in the database record.

### Third, we need to insert a record in the `machineupdates` database table 

There are two tables in the database to handle client updates:

1. A table to handle the details of the update – `machineupdates`
2. We'll reference the `machines` table to get the guid for the machine for which we want to update

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
VALUES 
(0, '/App_Data/updates/99/timeline.json', now(), now(), 0, '<machineid>');
```

If we want to push this update to all our machines, we would run the following SQL:

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
SELECT 0, '/App_Data/updates/99/timeline.json', now(), now(), 0, id from machines;
```

If we only wanted to run on certain machines, we can modify this statement a bit to filter those machines appropriately, in this example, we're only doing machines who's name begins with the letter "a":

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
SELECT 0, '/App_Data/updates/99/timeline.json', now(), now(), 0, id from machines WHERE name LIKE 'a%';
```
