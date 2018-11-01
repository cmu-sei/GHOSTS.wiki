Use putty.exe to send tcp commands to individual machines on the port configured. The format of the command is the same as a timeline command with no returns. 

So to start a machine:

`{"HandlerType":"NpcSystem","Initial":"","UtcTimeOn":"00:00:00","UtcTimeOff":"24:00:00","Loop":"False","TimeLineEvents":[{"Command":"start","CommandArgs":[""],"DelayAfter":0,"DelayBefore":0}]}`

and to stop:

`{"HandlerType":"NpcSystem","Initial":"","UtcTimeOn":"00:00:00","UtcTimeOff":"24:00:00","Loop":"False","TimeLineEvents":[{"Command":"stop","CommandArgs":[""],"DelayAfter":0,"DelayBefore":0}]}`

