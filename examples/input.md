# Export visible rows includes closed tasks

Synthetic public bug report for the fictional Example Board web app.

## Reporter

I'm using Example Board 2.4.1. My board has 12 tasks, 3 open and 9 closed. When I select **Status → Open**, the table shows just the 3 open tasks.

I click **Export visible rows** and open the CSV. I expected only those 3 tasks. I count 12 data rows below the header, including all 9 closed task IDs. I tried twice and got the same result both times.

Maybe the export is reading a stale cache.
