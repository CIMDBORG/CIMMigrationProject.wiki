>>
>[Back to Projects](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Projects)

[Home](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Home)


# Current Process
1. The first step includes running a query in DWH to secure the raw data that will be used to derive the CAW. 
2. Update the DWH query in the 'year' and 'month' section of the where clause. Also include the ASD data by bringing in the following columns from the 'VnR Table'  -> VnR billing - Information source code, and information source description
3. Save the results as a .csv file. 
4. Open the file in excel and filter on source code = '3' and information code ='10' to isolate ASDs which will be deleted from the file. 
5. Delete those records from the file, after doing so - delete the columns added in step two - information source code, and description
6. Save this file as a .csv again but name the file 'Corp Avg Weight' and save it in the D drive ( CAW -> Corp Avg Weight) - will need access to this folder
7. Go to the file path F:\Production\CAW and open CAW 2016
8. Run the step q _add_caw_data - this will warn you about apending the data, after clicking it is fine - you should see the number to be appended - to be in the high 400s. 
9. After the appending - go and run the q_caw_model_output query. You will be asked to enter the year followed by the month - enter the year, and month that you just ran the data for.
10. You are now be shown of the monthly CAW per country, and service. 
11. Now, go to the Mainframe and into tsochar - grab the current corporate average weight - the CAW can be found in the file named ' N260.CLB.N2609CAW.TCLPCTL.RPT '
12. Now compare the results from 'q_caw_model_output' and the current CAW to see if the average for any of the services per country for the month ran has a higher average 'KG or LB' weight than the current CAW. 
13. When looking to compare any average weight to the current CAW file, round up the weight for any number which is not a whole number. ( example 9.000001 KG = 10KG ) you than see if you will compare the average KG or average LB to the CAW numbers, you will tell by seeing the UOM(unit of measurement) under the CAW table. 
14. Once all has been compared and the list has been created verify no mistakes has occurred by reverifying.

***

### Main reason/reasons for request 
* Save Hours of manual work (mainly when checking record for record for differences)
* peace of mind, once implemented - will garantee accurate data

***


## Proposal of the NEW process
High Level:
Leverage SSIS(Sql server inigrition services to execute the whole process to automate all of the manual steps required in the current steps. 

Details :
* Use SSIS to make the call to DWH, grab the data, minuplate the data and tender it to the needed type required by the process, and push it to the access database. 
*  Use SSIS to grab updated CAW table and use it against the monthly rate to see if changes need to occur.
* Create results into a excel spreadsheet containing the records to be updated in the CAW table.  

***