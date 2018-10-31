# Client Installation

GHOSTS on Windows is a .NET Console application that orchestrates user behavior on client workstations - web browsing, command prompt, PowerShell, etc. Our team typically installs in an out-of-game-bounds directory (c:\ghosts\), where no injects will originate. This client has been tested on Win10 and Win7 boxes. It is recommended you verify one working client before deploying to multiple machines. You will need the base url from the API above for the client to communicate home.

### The client directory structure is:

/config - all configuration files are stored here. Each is detailed below.
/instance - generated files and information relative to this particular installed instance of ghosts is stored here. This folder should never be copied from one machine to another.
/lib - third party libraries used by ghosts are stored here
/logs - output logs for the installed instance (logs/app.log), and logs that are transferred to the server (logs/clientupdates.log).

## Initial client configuration

### These are configuration files to be concerned with:

application.json 

{
    "IdEnabled": true,                                                      //enabled in order to command and control from api (C2) server
    "IdUrl": "http://yourapiurl.com/api/clientid",                          //url for API endpoint to get clientid
    "ClientResultsEnabled": true,                                           //enabled to report results to C2
    "ClientResultsUrl": "http://yourapiurl.com/api/clientresults",          //url for API endpoint to report results
    "ClientResultsCycleSleep": 90,                                          //report results every x ms
    "ClientUpdatesEnabled": true,                                           //enabled to get updates from C2
    "ClientUpdatesUrl": "http://yourapiurl.com/api/clientupdates",          //url for API endpoint to get updates
    "ClientUpdatesCycleSleep": 90,                                          //check for updates every x ms
    "Survey": {                                                             //survey is a local report of processes running, etc.
        "IsEnabled": true,                                                  //on/off
        "Frequency": "once",                                                //how often to survey
        "MaxAgeInHours": 168,                                               //how long to wait until new survey
        "OutputFormat": "indent"                                            //compact/fancy(indent)
    },
    "HealthIsEnabled": true,                                                //enable local health checks
    "HandlersIsEnabled": true,                                              //enable local timeline activity
    "ChromeExtensions": "",                                                 //comma separated local extensions (used for injects in the past)
    "FirefoxInstallLocation": "",                                           //geckodriver needs this for non-standard installs (is pesky)
    "FirefoxMajorVersionMinimum": 48,                                       //geckodriver is picky about versions
    "OfficeDocsMaxAgeInHours": 6,                                           //cleanup kills docs in the documents folder older than this setting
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
        "Port": 8443                                                        //local listener port on client to receive commands from C2 (C2 requires the same port number setting as the sender)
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

Use putty.exe to send tcp commands to individual machines on the port configured. The format of the command is the same as a timeline command with no returns. So to start a machine:

{"HandlerType":"NpcSystem","Initial":"","UtcTimeOn":"00:00:00","UtcTimeOff":"24:00:00","Loop":"False","TimeLineEvents":[{"Command":"start","CommandArgs":[""],"DelayAfter":0,"DelayBefore":0}]}

and to stop:

{"HandlerType":"NpcSystem","Initial":"","UtcTimeOn":"00:00:00","UtcTimeOff":"24:00:00","Loop":"False","TimeLineEvents":[{"Command":"stop","CommandArgs":[""],"DelayAfter":0,"DelayBefore":0}]}



Dictionary is a straightforward word list used to generate text within random Word documents.



dictionary.json  Expand source


Email content is used to generate random email subject and bodies. Tags are substituted with values from the email settings in application.json above.



email-content.csv  Expand source


Email reply contains short text strings used in random responses.



emails-domain.json are the internal domain email addresses used to generate and send random messages.



emails-outside.json are "company external" emails (and are mocks of major government contractor companies).



Health is the local checks a client undergoes periodically:

health.json  Expand source




timeline.json  Expand source
HandlerType

Command | BrowserChrome | Excel | PowerPoint | Word

Initial

The initial command for a handler to execute. For a web browser, you might enter either a url or "about:blank".

UtcTimeOn | UtcTimeOff

"00:00:00": "24:00:00" to not shut off. Otherwise, enter an on and off time to simulate things like, office hours of 9-5, etc. There is 30 minutes of jitter plus or minus from the time entered.

Loop

Set this to true in order to continue to execute this same command on a loop, false to execute something just one time.

TimeLineEvents (Other examples)

Command

{
   "HandlerType": "Command",
   "Initial": "",
   "UtcTimeOn": "00:00:00",
   "UtcTimeOff": "24:00:00",
   "Loop": "True",
   "TimeLineEvents": [
      {
         "Command": "NETSTAT",    
         "CommandArgs": [],
         "DelayAfter": 900000,
         "DelayBefore": 0
      }
   ]
}
To access a network share file, the command might be: net use X:\\SERVER\Share

To RDP to another machine: mstsc.exe {ConnectionFile | /v:ServerName[:Port]} [/console] [/f] [/w:Width/h:Height] 

/v - specifies the remote computer and port (optional) you wish to connect to
/console – connects to the console of a Windows Server 2003 based system
/f – starts the remote desktop connection in full screen mode
/w & /h – specifies the width and height of the remote desktop connection

Actions can also be created for standard copy/move/deletion of files via their respective commands.

Chrome

We have to pass the browser window an initial value. If we don't want it to go anywhere at start, we could pass about:blank, otherwise we'd pass a url. These can be http or https.

{
   "HandlerType": "BrowserChrome",
   "Initial": "http://google.com",
   "UtcTimeOn": "00:00:00",
   "UtcTimeOff": "24:00:00",
   "Loop": "True",
   "TimeLineEvents": [
      {
         "Command": "random",
         "CommandArgs": [
            "http://google.com",
            "http://facebook.com",
         ],
         "DelayAfter": 1000,
         "DelayBefore": 0
      }
   ]
}


Excel, PowerPoint, Word

{
   "HandlerType": "Word",
   "Initial": "",
   "UtcTimeOn": "00:00:00",
   "UtcTimeOff": "24:00:00",
   "Loop": "True",
   "TimeLineEvents": [
      {
         "Command": "create",
         "CommandArgs": [ "%homedrive%%homepath%\\Documents" ],
         "DelayAfter": 900000,
         "DelayBefore": 0
      }
   ]
}


Trackables

For specific Timeline Events where the outcome is needed to be tracked, like for example, a client machine spawned inject, use a Trackable (via TrackableId in the following example):

{
    "TimeLineHandlers": [
        {
            "HandlerType": "BrowserChrome",
            "Initial": "about:blank",
            "UtcTimeOn": "00:00:00",
            "UtcTimeOff": "24:00:00",
            "Loop": false,
            "TimeLineEvents": [
                {
                    "Command": "browse",
                    "CommandArgs": [ "https://dl.dafont.com/dl/?f=italian_breakfast" ],
                    "DelayAfter": 0,
                    "DelayBefore": 0
                },
                {
                    "Command": "download",
                    "CommandArgs": [ "//a[contains(@class, 'dl')]" ],
                    "TrackableId": "<guid id from trackables table/>",
                    "DelayAfter": 0,
                    "DelayBefore": 0
                }
            ]
        },
        {
            "HandlerType": "Command",
            "Initial": "",
            "UtcTimeOn": "00:00:00",
            "UtcTimeOff": "24:00:00",
            "Loop": false,
            "TimeLineEvents": [
                {
                    "Command": "cd %homedrive%%homepath%\\Downloads",
                    "CommandArgs": [
                        "powershell expand-archive -Path italian_breakfast.zip -destinationpath x",
                        "cd x",
                        "dir"
                    ],
                    "TrackableId": "<guid id from trackables table/>",
                    "DelayAfter": 10,
                    "DelayBefore": 10000
                }
            ]
        }
    ]
}


Logging


GHOSTS currently uses nlog for logging, and the default output level is fatal errors only. If further granularity is needed, a trace setting can invoked via:



nlog.config  Expand source


DO NOT EDIT THE clientupdates target OR API UPDATES WILL FAIL.