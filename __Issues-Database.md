>[Back to Projects](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Projects)
>>[About](https://github.com/CIMDBORG/CIMMigrationProject/wiki/__Issues-Database-About)
>>
>>[Change History](https://github.com/CIMDBORG/CIMMigrationProject/wiki/__Issues-Database-Change-History)
>>
>>[SQL Tables](https://github.com/CIMDBORG/CIMMigrationProject/wiki/__Issues-Database-SQL-Database)
>>
>>[Development Timeline](https://github.com/CIMDBORG/CIMMigrationProject/wiki/__Issues-Database-Development-Timeline)
>
>[Home](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Home)
***


**Migration of the Issues Database to SQL Server**
* 	 Jan-Marie Perales
* 	 Pawel Kusiak
* 	 Johnny Rivas
* 	 Michael Figueroa
* 	 Anthony Depinho (Intern)


**Deliverables:**
1.   Migrate all Issues Database back-end tables to SQL Server.
2.   Connect the Issues Database front-end to the tables on SQL Server and test connectivity.
3.   Verify existing queries are still functional and update accordingly in SQL Server if needed.
4.   Improve Issues Database back-end table structure and relationships.
5.   Move current queries over to SQL Server and improve those accordingly based on Step 4 above.
6.   Begin new front-end design sessions.
7.   Schedule meetings with management and users for input.
8.   Schedule sessions with the team to demo the new front-end. 
9.   Permanently connect the Issues Database existing front-end to SQL Server
10. Fully migrate everyone over to the new front-end.
11. Create and enhance existing reports that are still relevant.

**Change History**

| Change Name | Changes Made | Where Change Occurred | Old -> New Version # | Date Changed | Changed By | Approved By |
|-------------|--------------|-----------------------|----------------------|--------------|------------|-------------|
|             |              |                       |                      |              |            |             |

**SQL Server Tables**

**[History]**

| Column Name      | Type           | Allow Null?            |
|------------------|----------------|------------------------|
| [ID]             | [int]          | IDENTITY(1,1) NOT NULL |
| [TaskNum]        | [int]          | NULL,                  |
| [EntryDate]      | [date]         | NULL,                  |
| [Status]         | [varchar](160) | NULL,                  |
| [New_StatusNote] | [varchar](100) | NULL,                  |
| [Timestamp]      | [date]         | NULL                   |

**[New_Contacts]**

| Column Name  | Type           | Allow Null? |
|--------------|----------------|-------------|
| [ADID]       | [varchar](50)  | NOT NULL,   |
| [Password]   | [varchar](100) | NULL,       |
| [First_Name] | [varchar](50)  | NULL,       |
| [Last_Name]  | [varchar](50)  | NULL,       |
| [Manager]    | [varchar](50)  | NULL,       |
| [Director]   | [varchar](50)  | NULL,       |
| [Group]      | [varchar](50)  | NULL,       |

**[New_Issues]**

| Column Name           | Type           | Allow Null?             |
|-----------------------|----------------|-------------------------|
| [ID]                  | [int]          | IDENTITY(1,1) NOT NULL, |
| [Title]               | [varchar](255) | NOT NULL,               |
| [Assigned_To]         | [varchar](255) | NULL,                   |
| [Req_Dept]            | [varchar](30)  | NOT NULL,               |
| [Req_Name]            | [varchar](50)  | NOT NULL,               |
| [Opened_Date]         | [date]         | NOT NULL,               |
| [Due_Date]            | [date]         | NULL,                   |
| [Completed_Date]      | [date]         | NULL,                   |
| [Status]              | [varchar](50)  | NOT NULL,               |
| [Category]            | [varchar](50)  | NOT NULL,               |
| [TFS_BC_HDFS_Num]     | [int]          | NULL,                   |
| [Sys_Impact]          | [varchar](15)  | NOT NULL,               |
| [Priority_Number]     | [int]          | NOT NULL,               |
| [Supporting_Details]  | [varchar](255) | NULL,                   |
| [Internal_Notes]      | [varchar](160) | NULL,                   |
| [Deliverables]        | [varchar](255) | NULL,                   |
| [Hot_Topic_Priority]  | [int]          | NULL,                   |
| [BC_Approved]         | [bit]          | NULL,                   |
| [Hot_Topic]           | [bit]          | NULL,                   |
| [Verified]            | [bit]          | NULL,                   |
| [FollowUp]            | [bit]          | NULL,                   |
| [Control]             | [bit]          | NULL,                   |
| [Proc_Imp]            | [bit]          | NULL,                   |
| [Impact]              | [varchar](50)  | NULL,                   |
| [Cim_Val]             | [bit]          | NULL,                   |
| [Bus_Impact]          | [varchar](255) | NOT NULL,               |
| [OneTimeBenefit]      | [int]          | NULL,                   |
| [AnnualBenefit]       | [int]          | NULL,                   |
| [ManagerReview]       | [bit]          | NULL,                   |
| [WeeklyReview]        | [bit]          | NULL,                   |
| [CIM_Know]            | [bit]          | NULL,                   |
| [Manager_Update]      | [varchar](255) | NULL,                   |
| [Manager_Update_Bit]  | [bit]          | NULL,                   |
| [Mgr_Notes]           | [varchar](160) | NULL,                   |
| [User_Update]         | [varchar](255) | NULL,                   |
| [User_Update_Bit]     | [bit]          | NULL,                   |
| [User_Update_Count]   | [int]          | NULL,                   |
| [Original_Title]      | [varchar](255) | NULL,                   |
| [Original_Sup_Dtls]   | [varchar](255) | NULL,                   |
| [Original_Bus_Imp]    | [varchar](255) | NULL,                   |
| [New_Title]           | [varchar](255) | NULL,                   |
| [New_Sup_Dtls]        | [varchar](255) | NULL,                   |
| [New_Bus_Imp]         | [varchar](255) | NULL,                   |
| [Hours]               | [int]          | NULL,                   |
| [Benefits]            | [varchar](255) | NULL,                   |
| [Annual_Cost_Savings] | [int]          | NULL,                   |
| [Resolution]          | [varchar](255) | NULL,                   |
| [HP]                  | [bit]          | NULL,                   |
| [BCSub]               | [bit]          | NULL,                   |
| [Presented]           | [bit]          | NULL,                   |
| [Imp]                 | [bit]          | NULL,                   |
| [ManagerMeeting]      | [bit]          | NULL,                   |
| [Team_Members]      | [varchar(255)]          | NULL,                  |
**Timeline of Development**

| Task Name                                                                                                                       | Duration | Start        | Finish       |
|---------------------------------------------------------------------------------------------------------------------------------|----------|--------------|--------------|
| New Production Support Database                                                                                                 | 479 days | Thu 3/1/18   | Tue 12/31/19 |
|    Planning Phase                                                                                                               | 479 days | Thu 3/1/18   | Tue 12/31/19 |
|        Software Evaluation & Database Study                                                                                     | 22 days  | Thu 3/1/18   | Fri 3/30/18  |
|        Review Results                                                                                                           | 2 days   | Fri 4/27/18  | Mon 4/30/18  |
|        Define Roles and Responsibilities                                                                                        | 22 days  | Wed 5/2/18   | Thu 5/31/18  |
|        Develop Design Deliverable Status Templates                                                                              | 12 days  | Fri 6/1/18   | Mon 6/18/18  |
|    Requirement Definition & Design                                                                                              | 436 days | Tue 5/1/18   | Tue 12/31/19 |
|        Function Design                                                                                                          | 99 days? | Tue 4/3/18   | Fri 8/17/18  |
|          Define Feature List of Design Components                                                                               | 3 days   | Mon 6/11/18  | Wed 6/13/18  |
|          Detailed Function Design - Tables - OneNote                                                                            |          |              |              |
|          Detailed Function Design - Queries - OneNote                                                                           | 20 days  | Tue 4/3/18   | Mon 4/30/18  |
|          Detailed Function Design - Screens - OneNote                                                                           | 10 days  | Mon 6/18/18  | Fri 6/29/18  |
|          Detailed Function Design - Reporting - OneNote                                                                         | 10 days  | Mon 6/25/18  | Fri 7/6/18   |
|          Detailed Function Design - Validation - OneNote                                                                        | 13 days  | Wed 8/1/18   | Fri 8/17/18  |
|          Finalize FD Doc & Development Project Plan - Production Support SQL Migration Project Plan                             |          |              |              |
|           FD Review & Sign-off                                                                                                  |          |              |              |
|        Table Definition                                                                                                         | 28 days  | Mon 6/24/19  | Wed 7/31/19  |
|           Database Design on SQL Server                                                                                         | 28 days  | Mon 6/24/19  | Wed 7/31/19  |
|           Convert Access Queries to SQL Stored Procedures                                                                       | 28 days  | Mon 6/24/19  | Wed 7/31/19  |
|        Screen Architecture                                                                                                      | 315 days | Mon 6/19/17  | Fri 8/31/18  |
|           Login Mock-ups                                                                                                        | 5 days   | Mon 6/19/17  | Fri 6/23/17  |
|           Issues Mock-ups                                                                                                       | 5 days   | Mon 6/19/17  | Fri 6/23/17  |
|           Manager Mock-ups                                                                                                      | 29 days  | Mon 7/24/17  | Thu 8/31/17  |
|           Report Mock-Ups                                                                                                       | 10 days  | Mon 6/12/17  | Fri 6/23/17  |
|       Screen Validation                                                                                                         | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|          Login Menu - ID based                                                                                                  | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|             Main Menu display driven by role                                                                                    |          |              |              |
|          New Issues, BC, Defect, Inquiries, Key Entry Form - New Entries                                                        | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|             Pre-populated Static Data                                                                                           | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                System - pre-populated based on User login                                                                       | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                   Selection for users with more than System                                                                     |          |              |              |
|                Number of Days - # days an item has been opened to date                                                          |          |              |              |
|                Owner - pre-populated based on User login                                                                        |          |              |              |
|                Manager - pre-populated based on User login                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                   Need to account for Supes with Systems that fall under more than one manager                                  |          |              |              |
|             Pre-populated Data - Editable                                                                                       | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                Status drop-down menu - default to Pending for new items                                                         | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|                Opened Date - Defaults to current date - Editable                                                                |          |              |              |
|             Title, Supporting Details, Business Impacts - 255 Characters                                                        |          |              |              |
|             Manager Only                                                                                                        | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                Hot Topic checkbox - enabled for Manager only                                                                    |          |              |              |
|                Manager Update Notes - enabled for Manager only                                                                  |          |              |              |
|                Manager Review checkbox - enabled for Manager only                                                               |          |              |              |
|                Updates Required checkbox - enabled for Manager only                                                             | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                   Enable only when comments are entered in Manager Update Notes                                                 |          |              |              |
|             User Only                                                                                                           | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                Updates Completed checkbox - enabled for User only                                                               | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                   Enable only when User updates the item (Title, Supporting Details, Business Impacts)                          |          |              |              |
|    Build                                                                                                                        | 637 days | Mon 7/24/17  | Tue 12/31/19 |
|        Screens                                                                                                                  | 402 days | Mon 6/18/18  | Tue 12/31/19 |
|          New Login Screen                                                                                                       | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|             Based on ADID - flagged as either Manager or User                                                                   |          |              |              |
|           New Main Menu                                                                                                         | 5 days   | Mon 6/18/18  | Fri 6/22/18  |
|              New Issues, BC, Defect, Inquiries Key Entry Form                                                                   | 5 days   | Mon 6/18/18  | Fri 6/22/18  |
|              New Prioritization by System Grid View                                                                             | 29 days  | Mon 7/24/17  | Thu 8/31/17  |
|              Search                                                                                                             | 6 days   | Mon 8/27/18  | Mon 9/3/18   |
|              Managers                                                                                                           |          |              |              |
|                                                                                                                                 | 6 days   | Mon 8/27/18  | Mon 9/3/18   |
|           New Weekly Tasks Menu                                                                                                 | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|              Weekly System Priority Review                                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                New Issues, BC, Defect, Inquiries, Key Entry Form - display all items for User's system                          |          |              |              |
|                Selection for users with more than System                                                                        |          |              |              |
|                ** Select system to review?                                                                                      |          |              |              |
|              Weekly Priority Supervisor Review                                                                                  | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                New items entered in that have not been reviewed                                                                 |          |              |              |
|              Weekly Review of Closed Items                                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                Items that have been closed which have not been reviewed                                                         |          |              |              |
|          New Managers Menu                                                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|             Manager Review of New Items                                                                                         | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|             Manager - Hot Topic Review                                                                                          | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                New Issues, BC, Defect, Inquiries, Key Entry Form display all items for each System - Hot Topic checkbox enabled |          |              |              |
|             Manager - Director's Review                                                                                         | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                New Issues, BC, Defect, Inquiries, Key Entry Form display all items for selected Director                        |          |              |              |
|             Business Cases                                                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|                BC - Submitted Review                                                                                            |          |              |              |
|                BC - Pending Review                                                                                              |          |              |              |
|             Execute Weekly Aging Report                                                                                         |          |              |              |
|             Execute My Talent End of Year Results                                                                               |          |              |              |
|          New Reports Menu                                                                                                       | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|              Aging Items                                                                                                        |          |              |              |
|              Application Priority Report - PDF                                                                                  |          |              |              |
|              Region Priority Reports                                                                                            | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|                 Region Priority Report of Open Items PDF                                                                        |          |              |              |
|                 Region Priority Report of Open Items Excel                                                                      |          |              |              |
|                 Region Priority Report of Closed Items Excel                                                                    |          |              |              |
|             * Not Needed *  Director's Reports                                                                                  | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|                 Director's Report - All Items PDF                                                                               |          |              |              |
|                 Director's Report - Closed Items PDF                                                                            |          |              |              |
|               Hot Topic Report                                                                                                  | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|                 Manager Hot Topic Report PDF                                                                                    |          |              |              |
|               Business Cases Reports                                                                                            | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|                 Business Cases - Submitted for Approvals PDF                                                                    |          |              |              |
|                 Business Cases - Pending Final Approval PDF                                                                     |          |              |              |
|              Process Improvement/Value Added                                                                                    | 1 day    | Tue 12/31/19 | Tue 12/31/19 |
|          New Search Screen                                                                                                      | 1 day?   | Tue 12/31/19 | Tue 12/31/19 |
|             Search by User, System, BC/Issue/Defect/HDFS #                                                                      |          |              |              |
