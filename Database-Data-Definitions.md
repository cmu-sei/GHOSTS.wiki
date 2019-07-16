### Machines

| field           | type   | notes  |
|-----------------|--------|--------|
| id              | string | |
| name            | string | |
| fqdn            | string | |
| domain          | string | |
| host            | string | |
| resolvedhost    | string | |
| clientip        | string | ip from guest |
| ipaddress       | string | ip received from api PoV |
| currentusername | string | |

### HistoryTimeline

| field           | type   | notes  |
|-----------------|--------|--------|
| id         | int      | |
| createdutc | datetime | (without timezone) |
| type       | int      | |
| object     | text     | |
| machineid  | string   | machines.id |