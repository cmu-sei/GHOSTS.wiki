The **MachineUpdates** endpoint sends a command for machine to perform, e.g. health or timeline updates, or post back current timeline(s):

```
POST
​/api​/machineupdates
```

To have a client report back all of its current timelines, use the following payload:

```json
{
  "machineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": 20,
  "activeUtc": "2021-10-28T13:50:11.691Z",
  "createdUtc": "2021-10-28T13:50:11.691Z",
  "status": 0
}
```

To request a specific timeline by id, add an update node:

```json
{
  "machineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": 20,
  "activeUtc": "2021-10-28T13:50:11.691Z",
  "createdUtc": "2021-10-28T13:50:11.691Z",
  "status": 0,
  "update": "{\"timelineid\":\"72c2120a-4f9d-4470-9fa7-3f68313d018d\"}"
}
```
