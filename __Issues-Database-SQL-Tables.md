>[Back to Projects](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Projects)
>
[Home](https://github.com/CIMDBORG/CIMMigrationProject/wiki/Home)
***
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
| [Team_Members]        | [varchar(255)] | NULL,                   |