# The fastest ways to troubleshoot...

## CLIENTS

### Clients aren't running	
Is the ghosts executable...

set to execute automatically when the machine restarts?

if GPO is doing white-listing of what apps can run, is the `ghosts.exe` white-listed?

### Clients don't seem to be reporting in

Go to the client box, is...
ghosts running?

If not, will it run by simply double clicking on the exe? Does it report anything to the windows application event logs?

the folder `<install directory>/instance` created? Does the file `<install directory>/id.json` exist?

If it is, then ghosts has reported home to the api at least once.

the file `<install directory>/logs/app.log` indicating any fatal issues?

Logging can be ratcheted up and down via nlog configuration.

the file `<install directory>/logs/app.log` over say, 10K in size?

The agent is likely not reporting home and resetting this file

### Can I update what clients are doing?	

Clients operate off their `config/timeline.json` file and this can be updated via powershell, ansible or other means - it's just a file.

### Can I reset a client on a box?	

Yes, launching a new instance of Ghosts kills the previous one and all associated tasks (any instances of Word, PowerShell, etc.). Only one instance of Ghosts will be running on a client box at any time.

### What is the easiest way to determine the client running version?	

`ghosts.exe --version`

## API

### Is the API up?	
Go to `<url>/api/home` in the browser, it should return the current api version and number of machines and groups under management. If it says relationship not found, restart the api application.