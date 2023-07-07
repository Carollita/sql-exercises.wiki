## SQL Server and .Net Framework Download

[Microsoft® SQL Server® 2014 Express](https://www.microsoft.com/pt-br/download/details.aspx?id=42299)

[Microsoft .NET Framework 3.5 Service Pack 1](https://www.microsoft.com/pt-br/download/confirmation.aspx?id=25150)

Install Microsoft .NET Framework 3.5 Service Pack 1 is necessary if occours the error:
![net_error](https://github.com/Carollita/sql-exercises/assets/76400227/a0a5585b-a0dc-4029-9688-8aa262c943a4)

Change ```NT Service\MSSQL$SQLEXPRESS``` to ```NT AUTHORITY\NETWORK SERVICE``` in account name.

![change_account_name](https://github.com/Carollita/sql-exercises/assets/76400227/36ebd9f5-c0fb-44b6-9f3b-f992da67ebf0)


**Authentication mode**

**[Integrated Windows Authentication](https://www.visualsvn.com/support/topic/00180/)**

When the Integrated Windows Authentication check box is selected, users are automatically authenticated using their current Windows credentials. Therefore, users are not requested to enter their username and password. 

**[Mixed Mode (SQL Authentication Mode)](https://trbonet.com/kb/enable-mixed-mode-authentication-for-sql-server/)**

![authentication](https://github.com/Carollita/sql-exercises/assets/76400227/d23bf6d7-7850-4353-8496-35013698048e)

Mixed Mode (SQL Authentication Mode) provides a System Administrator (SA) account using a separate user name (e.g. SA) and password that can also be used to connect to the SQL server in addition to the Windows account.

![authentication](https://github.com/Carollita/sql-exercises/assets/76400227/4e369fb9-1ead-4787-8887-bdf36113bc1e)

