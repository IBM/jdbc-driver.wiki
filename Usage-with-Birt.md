## Overview

This page will outline using the JAQL jdbc based driver for Birt Eclipse (Luna 4.4.0), to create Birt Reports based on Ariel data.

## PRE-REQUISITES

Birt Eclipse 4.4+
[Download Birt](http://www.eclipse.org/birt/)

### Simple Report

#### Create Data Adapter

1. Launch Birt Eclipse
2. Change view to "Report Design Explorer"
3. File > New > Project > "Business Intelligence and Reporting Tools" > "Report Project" > Project Name = "MyFirstBirtProject"

[[images/BIRT/report0.png]]

4. Navigator tab > highlight "MyFirstBirtProject" > File > New > Report > File Name = "first_report.rptdesign" > Blank Report

[[images/BIRT/report2.png]]

5. Data Explorer tab > highlight "data sources" > right click > "New data source" > select "JDBC Data Source" > Data Source Name = "Ariel Data Source"

[[images/BIRT/report3.png]]

6. Data source details:

[[images/BIRT/report4.png]]

7. Data source jar: Manage Drivers > add jaql jar location

[[images/BIRT/report5.png]]


7. "Test connection" to check connectivity to the Ariel instance


#### Build a Data Set

8. Data Explorer tab > highlight "Data Sets" > rightclick "New Data Set" > Data set Name = "last_24hrs_events_summary"

[[images/BIRT/report6.png]]

9. Build query : Query text window and output columns:

[[images/BIRT/report7.png]] 

[[images/BIRT/report8.png]]

10. Preview the data: 

[[images/BIRT/report9.png]]


#### Build a Report

Some errors may occur when running the internal eclipse browser, if so:
Windows > Preferences > Report Design > Preview > check "Always use external browser"
Windows > Preferences > General > Web browser > check your preferred external browser

11. Data Explorer tab > highlight "Data Sets" > highlight "last_24hrs_events_summary" > rightclick > "Insert into  Layout"

12. Bind the query's select columns for report display

[[images/BIRT/report10.png]]

13. Layout should default to:

[[images/BIRT/report11.png]]

14. Run > View Report > "In web viewer" (or select preferred output)

[[images/BIRT/report12.png]]

15. You can use the same dataset, to insert charts, using the chart wizard to plot series of data

[[images/BIRT/report13.png]]