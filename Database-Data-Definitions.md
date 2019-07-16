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

### Handler Types

| handler           | id   | notes  |
|-----------------|--------|--------|
| BrowserIE | 0 | |
| BrowserFirefox  |  1 |  |
| BrowserChrome  |  2 |  |
| Command  |  3 |  |
| Notepad  |  4 |  |
| Outlook  |  5 |  |
| Word  |  6 |  |
| Excel  |  7 |  |
| PowerPoint  |  8 |  |
| NpcSystem  |  9 |  |
| Reboot  |  10 |  |
| Curl  |  11 |  |
| Clicks  |  12 |  |
| Watcher  |  19 | aka filesystemwatcher |
| LightWord  |  31 |  |
| LightExcel  |  32 |  |
| LightPowerPoint  |  33 |  |