## Installation and setup

Grafana will be running (if containerized) at :3000, and we can access it via <ip>:3000 in a web browser.

Default login is admin/admin.

First step is to setup a datasource named "ghosts" to the ghosts postgres database.

Now import the grafana json file in this repository. It creates the default GHOSTS dashboard.

## What is the reporting tracking?

SINGLE STATS

```sql
//NPCs : 
select count(*) from machines;
//NPC Activities: 
select count(*) from historytimeline;
//NPC Polling: 
select count(*) from historymachine;
//NPC Health Checks: 
select count(*) from historyhealth;
```


LAST 24 HOURS

select date_trunc('hour', createdutc) as "time", count(*) as timeline 
from historytimeline where createdutc > now() - Interval '24 hour' 
group by date_trunc('hour', createdutc) 
order by date_trunc('hour', createdutc);

select date_trunc('hour', createdutc) as "time", count(*) as health 
from historyhealth where createdutc > now() - Interval '24 hour' 
group by date_trunc('hour', createdutc) 
order by date_trunc('hour', createdutc);

select date_trunc('hour', createdutc) as "time", count(*) as polls 
from historymachine where createdutc > now() - Interval '24 hour' 
group by date_trunc('hour', createdutc) 
order by date_trunc('hour', createdutc);



TIMELINE ACTIVITY

select handler as "Handler", count(*) as "Executions", date_trunc('minute', createdutc) as "time"
from historytimeline
where $__timefilter(createdutc)
group by handler, date_trunc('minute', createdutc) 
order by date_trunc('minute', createdutc) ;



TIMELINE TOTALS
(as table, not time)

select handler as "Handler", count(*) as "Executions" from historytimeline group by handler;



LAST REPORTING
(as table, not time)

select name as "Machine", 'UP' as "Status", lastreportedutc as "Time"
from machines 
order by lastreportedutc desc limit 8;