## Overview

This page will outline using the JAQL jdbc based driver for Crystal Reports 2011, a basic report based on Ariel data.

## PRE-REQUISITES

Crystal Reports 20011 Client, with valid license

[Download Crystal Reports](http://www.crystalreports.com/)

### Simple Report

#### Create Data Adapter

1. Launch Crystal reports 
2. File > New > Blank report
3. Database > Database Export
4. Database Export Dialog > Create New Connections > JDBC (JNDI)
5. JDC JNDI Dialog >

    ```
    connection url: jdbc:qradar://<<console>>/
    Database Classname: com.ibm.si.jaql.Driver
    Connection Name: <<ariel_test>>
    ```

6. .. > Next 
7. Connection Information Dialog:
    
    ```
    Database: ariel
    User Id: <<admin_account>>
    Password: <<admin_account_password>
    ```

8. ... > Finish

9. Expand Jdbc (JNDI) > 

    ```
     jdbc:qradar://<<console>>/
    ```
 

10. Choose Add Command

11. Add Command Dialog:
    ```
    insert aql statement, e.g. select * from events
    ```

12 > OK >

13. Back on Report Design view,:

14. View > "Field Explorer" view

15. Field Explorer panel, expand "Database Fields"

16. drag and drop fields onto report "Details" section

17. choose "Preview" tab (or F5) to view the report data