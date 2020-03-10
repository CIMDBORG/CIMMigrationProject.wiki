## Billing/EDI DB– Backup/Restore Procedure & Guidelines 
1.	Open SSMS – Connect to Server (server name) 
2.	Right Click Database (Johnny_DB)<br/>
a.	Select Tasks<br/>
i.	Select Backup<br/>
3.	Opens the Backup Wizard -> Under ‘General’ tab ensure..<br/>
a.	Database = ‘Johnny_DB’<br/>
b.	Backup Type = ‘Full’<br/>
c.	Backup To = ‘Disk’<br/>
d.	Select Filepath -> Click ‘Add’<br/>
       i.	Under File Name Select options (…)<br/>
      ii.	Rename File as ( Johnny_DB_(Todays Date ‘0301’).bak
e.	Click ‘OK’ -> highlight other file path & ‘REMOVE’
f.	Click ‘OK’ to finalize backup<br/>
***
## Billing/EDI DB–Step By Step Restore Procedure <br/>
1.	Open SSMS – Connect to Server (server name)
2.	Right Click Database ( Johnny_DB )<br/>
a.	Select Tasks<br/>
b.	Select Restore
3.	Opens the Restore Wizard -> Under ‘General’ tab ensure .. <br/>
a.	Source Database = ‘Johnny_DB’<br/>
b.	Destination Database = ‘Johnny_DB’<br/>
c.	Restore To… Default is most recent Backup. If another backup is needed<br/>
1.	Click ‘Timeline’
2.	Click ‘Specific Date & Time’
3.	Use Specific Date & Time to find the proper restore point
4.	The Red Line indicates the backup selected to restore
5.	Click ‘ OK ‘ after selecting correct backup<br/>
a.	Return to Backup Wizard and click ‘ OK ‘ to finalize the restore.

***
>[Home](https://github.com/CIMDBORG/CIMMigrationProject/wiki)