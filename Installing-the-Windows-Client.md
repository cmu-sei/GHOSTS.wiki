GHOSTS on Windows is a .NET Console application that orchestrates user behavior on client workstations - web browsing, command prompt, PowerShell, etc. Our team typically installs in an out-of-game-bounds directory (`c:\ghosts\`), where no injects will originate. This client has been tested on Win10 and Win7 boxes. It is recommended you verify one working client before deploying to multiple machines. You will need the base url from the API above for the client to communicate home.

## The client directory structure is:

`/config` - all configuration files are stored here. Each is detailed below.
`/instance` - generated files and information relative to this particular installed instance of ghosts is stored here. This folder should never be copied from one machine to another.
`/lib` - third party libraries used by ghosts are stored here
`/logs` - output logs for the installed instance (logs/app.log), and logs that are transferred to the server (`logs/clientupdates.log`).

## Initial client configuration

### These are configuration files to be concerned with:

`application.json`

```javascript
{
    "IdEnabled": true, //enabled in order to command and control from api (C2) server
    "IdUrl": "http://yourapiurl.com/api/clientid", //url for API endpoint to get clientid
    "ClientResultsEnabled": true, //enabled to report results to C2
    "ClientResultsUrl": "http://yourapiurl.com/api/clientresults", //url for API endpoint to report results
    "ClientResultsCycleSleep": 90, //report results every x ms
    "ClientUpdatesEnabled": true, //enabled to get updates from C2
    "ClientUpdatesUrl": "http://yourapiurl.com/api/clientupdates", //url for API endpoint to get updates
    "ClientUpdatesCycleSleep": 90, //check for updates every x ms
    "Survey": { //survey is a local report of processes running, etc.
        "IsEnabled": true, //on/off
        "Frequency": "once", //how often to survey
        "MaxAgeInHours": 168, //how long to wait until new survey
        "OutputFormat": "indent" //compact/fancy(indent)
    },
    "HealthIsEnabled": true, //enable local health checks
    "HandlersIsEnabled": true, //enable local timeline activity
    "ChromeExtensions": "", //comma separated local extensions (used for injects in the past)
    "FirefoxInstallLocation": "", //geckodriver needs this for non-standard installs (is pesky)
    "FirefoxMajorVersionMinimum": 48, //geckodriver is picky about versions
    "OfficeDocsMaxAgeInHours": 6, //cleanup kills docs in the documents folder older than this setting
    "Email": {
        "RecipientsToMin": 1,
        "RecipientsToMax": 3,
        "RecipientsCcMin": 0,
        "RecipientsCcMax": 2,
        "RecipientsBccMin": 2,
        "RecipientsBccMax": 2,
        "RecipientsOutsideMin": 0,
        "RecipientsOutsideMax": 1,
        "SetAccountFromConfig": false,
        "SetAccountFromLocal": false,
        "SetForcedSendReceive": false,
        "SaveToOutbox": false,
        "EmailDomainSearchString": "Get-ADUser -filter * -searchbase \"CN=USERS,DC=JRSS,DC=GOV\" -properties UserPrincipalName | select -expand UserPrincipalName"
    },
    "Listener": {
        "Port": 8443 //local listener port on client to receive commands from C2 (C2 requires the same port number setting as the sender)
    },
    "EmailContent": {
        "conflict_1_capital": "",
        "conflict_1_name": "",
        "conflict_1_peoples": "",
        "conflict_1_president": "",
        "localized_flashpoint_locale": "",
        "friendly_nation_leader_lastname": "",
        "friendly_nation_leader_name": "",
        "friendly_nation_name": "",
        "friendly_nation_peoples": "",
        "commander_title": "",
        "commander_name": "",
        "commander_initials": "",
        "commander_lastname": "",
        "commander_email": "",
        "commander_sub1": "",
        "commander_sub2": "",
        "us_president": "",
        "iraq": "",
        "iraqi": "",
        "iran": "",
        "iranian": "",
        "china": "",
        "chinese": "",
        "russia": "",
        "azerbaijan": "",
        "turkish": "",
        "turkey": "",
        "pakistani": "",
        "pakistan": "",
        "palestinian": "",
        "palestine": "",
        "gaza": "",
        "korea": ""
    }
}
```

## Logging

GHOSTS currently uses nlog for logging, and the default output level is fatal errors only. If further granularity is needed, a trace setting can invoked via:

### `nlog.config`

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <targets>
    <target name="logfile" xsi:type="File" fileName="logs/app.log" layout="${Date}|${callsite}|${message}" archiveAboveSize ="5000000" maxArchiveFiles="2" />
    <target name="clientupdates" xsi:type="File" fileName="logs/clientupdates.log" layout="${message}" archiveAboveSize ="5000000" maxArchiveFiles="2" />
  </targets>
  <rules>
    <logger name="*" minlevel="Info" writeTo="logfile">
      <filters>
        <when condition="starts-with('${message}','HEALTH')" action="Ignore" />
        <when condition="starts-with('${message}','TIMELINE')" action="Ignore" />
      </filters>
    </logger>
    <logger name="HEALTH" minlevel="Trace" writeTo="clientupdates" />
    <logger name="TIMELINE" minlevel="Trace" writeTo="clientupdates" />
  </rules>`
</nlog>
```

Please DO NOT EDIT the clientupdates target or API updates will fail.