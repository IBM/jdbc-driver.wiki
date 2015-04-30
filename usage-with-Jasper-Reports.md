## Overview

This page will outline using the JAQL jdbc based driver for Jasper Studio (5.6.1), to create Jasper Reports ased on Ariel data.

## PRE-REQUISITES

JasperStudio 5.6.1+
[Download JasperStudio](https://community.jaspersoft.com/project/jaspersoft-studio/releases)

### Simple Report

#### Create Data Adapter

1. Launch JasperStudio
2. Change view to "Repository Explorer"
3. highlight "Data Adapters"
4. Rick Click > "Create Data Adapter"
5. choose "Database JDBC Connection"

[[images/JASPER/setup1.png]]
[[images/JASPER/setup2.png]]

6. "Test" to check connectivity to the Ariel instance

#### Build a simple report

1. If successful, change view to the "Project" view, highlight root element in tree view, e.g. "MyReports", and click New > Jasper Report

2. choose Blank layout

[[images/JASPER/report1.png]]

+ Name report

[[images/JASPER/report2.png]]

+ choose Data Adapter Source and Build Query

[[images/JASPER/report3.png]]

+ Choose display fields

[[images/JASPER/report4.png]]

+ Choose grouping fields, and complete wizard

[[images/JASPER/report5.png]]

+ Report layout
+ In the Design, Outline view, remove all sections apart from: Title, Column Header, Detail
+ Put a static text field into the Title section "Simple Report"
+ Put 2 adjacent Static Text elements into the Column Headers Section
+ Put 2 adjacent Text Fields elements into the Details Section, under each heading, and use the Expression Editor to target the appropriate query field setup in 13.

[[images/JASPER/report6.png]]


15. Preview report to see running data !

[[images/JASPER/report-results.png]]

16. Done.




