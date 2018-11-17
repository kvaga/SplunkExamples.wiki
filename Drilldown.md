### Time range: Earliest Latest 
* Select 'Edit drilldown'
* click on the 'Custom' tab
* Fill the 'Search string' with the following
```bash
earliest=$earliest$ latest=$latest$ index="_internal" $click.name2$ | timechart count by status
```
* and pick up 'Global' value from the drop down list 'Time range'
