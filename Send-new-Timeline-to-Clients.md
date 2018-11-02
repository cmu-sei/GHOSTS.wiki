## This is a temporary workaround until formally handled by the API

#### First, we'll need to give our update an ID (this will be automated in the formal fix)

In this example, we'll choose `99b5ea4a-a84a-4950-954e-fb00fc70b602` as our Update ID. We quickly generated a new guid from [here](https://www.guidgenerator.com)

#### Second, we need to place our update on the server:

To create this update we ran the following commands:

```bash
cd App_Data
mkdir updates/<our guid>
touch updates/<our guid>/timeline.json
```
and then we placed our appropriate json payload in the timeline.json file. This is the update that will be pushed to the clients we enter in the database record.

#### Third, we need to insert a record in the `machineupdates` database table 

There are two tables in the database to handle client updates:

1. We'll reference the `machines` table to get the guid for the machine for which we want to update
2. The table to handle the details of the update – `machineupdates`

`machineupdates` has the following fields:

|field   |?   |
|:---|:---|
|id   |The unique id for this client update (generated)   |
|machineid   |The id of the machine to update   |
|type   |0 = timeline, 1 = health   |
|key   |The unique id of the update payload (matches the directory created on the server above   |
|activeutc   |When this update should be delivered   |
|createdutc   |When this record was created   |
|status   |0 = active, anything else is inactive for now   |

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
VALUES 
(0, '<our guid>', now(), now(), 0, '<machineid>');
```

If we want to push this update to all our machines, we would run the following SQL:

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
SELECT 0, '<our guid>', now(), now(), 0, id from machines;
```

If we only wanted to run on certain machines, we can modify this statement a bit to filter those machines appropriately, in this example, we're only doing machines who's name begins with the letter "a":

```sql
INSERT INTO machineupdates (type, key, activeutc, createdutc, status, machineid) 
SELECT 0, '<our guid>', now(), now(), 0, id from machines WHERE name LIKE 'a%';
```
