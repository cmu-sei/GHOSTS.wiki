## Installation and setup

Grafana will be running (if containerized) at :3000, and we can access it via <ip>:3000 in a web browser.

Default login is admin/admin.

First step is to setup a datasource named "ghosts" to the ghosts postgres database.

Now import your choice of the `[grafana json files](https://github.com/cmu-sei/GHOSTS/tree/master/configuration/grafana)` in this repository. It creates the default GHOSTS dashboard.

## What is the reporting tracking?

#### Single Stats

```sql
-- NPCs : 
select count(*) from machines;
-- NPC Activities: 
select count(*) from historytimeline;
-- NPC Polling: 
select count(*) from historymachine;
-- NPC Health Checks: 
select count(*) from historyhealth;
```
#### Last 24 Hours

```sql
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
```

#### Timeline Activity

```sql
select handler as "Handler", count(*) as "Executions", date_trunc('minute', createdutc) as "time"
from historytimeline
where $__timefilter(createdutc)
group by handler, date_trunc('minute', createdutc) 
order by date_trunc('minute', createdutc) ;
```

#### Timeline Totals
(as table, not time)

```sql
select handler as "Handler", count(*) as "Executions" from historytimeline group by handler;
```

#### Last Reporting
(as table, not time)

```sql
select name as "Machine", 'UP' as "Status", lastreportedutc as "Time"
from machines 
order by lastreportedutc desc limit 8;
```