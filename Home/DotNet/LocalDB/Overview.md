# SQL Server 2016 LocalDB

A good starting point for research: [SQL Server 2016 Express LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-2016-express-localdb)

# Information

## What is LocalDB
- it's a SQL Server Express feature targeted to developers
- minimal set of files necessary to start the SQL Server Database Engine
- provides database implementation without the overhead of managing a full SQL Server instance

> ## Restrictions
>
> **LocalDB** cannot be a merge replication subscriber.
>
> **LocalDB** does not support FILESTREAM.
>
> **LocalDB** only allows local queues for Service Broker.
>
> An instance of **LocalDB** owned by the built-in accounts such as NT AUTHORITY\SYSTEM can have manageability issues due to windows file system redirection; Instead use a normal windows account as the owner.

## Automatic and Named Instances

Automatic instances
- public on the machine
- one instance per machine
- easy maintenance and connectivity (it's automatic)
- as long as any given machine has an automatic instance installed, an application designed to use it will be able to seamlessly connect on any of these machines
- special pattern for the instance name that belongs to a reserved namespace
Named instances
- private instances
- owned by a single app which is responsible for creating and maintaining the instance
- can be created via the LocaDB management API or via the app's app.config file

# Getting Started

## Installation

**FIRST:** Check whether it is already installed
- in CMD or PowerShell type `sqllocaldb versions` and see if the 2016 version is already installed (see example output below in the "Some helpful commands" section)
- it might already be installed due to having installed it along with some other SQL Server or Visual Studio software in the past

### Installation
- Get the installer file `SQLServer2016-SSEI-Expr.exe`
    - I found it here: [SQL Server Downloads](https://www.microsoft.com/en-us/sql-server/sql-server-downloads-free-trial)
- Run that file, choose "Download Media" > LocalDB
- Click Download
- Just run the installer which hardly takes any time
- Done!

## Some helpful commands

View the LocalDB man page
```
C:\>sqllocaldb
Microsoft (R) SQL Server Express LocalDB Command Line Tool
Version 11.0.2100.60
Copyright (c) Microsoft Corporation.  All rights reserved.

Usage: SqlLocalDB operation [parameters...]

# more output not included in this text snippet ...
```

View all installed LocalDB versions on the machine
```
C:\>sqllocaldb versions
Microsoft SQL Server 2012 (11.0.2100.60)
Microsoft SQL Server 2014 (12.0.2000.8)
Microsoft SQL Server 2016 (13.0.1601.5)
```

View all existing LocalDB instances on the machine
```
C:\>sqllocaldb info
MSSQLLocalDB
ProjectsV13
v11.0
```

View info on a specific instance
```
C:\>sqllocaldb info v11.0
Name:               v11.0
Version:            11.0.2100.60
Shared name:
Owner:              machine\user
Auto-create:        Yes
State:              Stopped
Last start time:    2/23/2018 6:05:18 PM
Instance pipe name:
```

When attempting to view info on one of my specific instances, I got this output
```
C:\>sqllocaldb info MSSQLLocalDB
The required LocalDB version "0.0" is not installed.
```

I ran tried starting the instance, and it successfully started, and then I was able to view info on that instance.
- I don't know why that fixed the issue, but [this](https://stackoverflow.com/a/35929400) is why I decided to try starting the instance

This is how to start an instance
```
C:\>sqllocaldb start MSSQLLocalDB
LocalDB instance "MSSQLLocalDB" started.
```

## LocalDB via SSMS

### Connecting

There is a pattern for designating a LocalDB instance:
```
(localdb)\<instance name>
```

So, to connect to a running instance, `MSSQLLocalDB` for example, via SSMS type this for the server name:
```
(localdb)\MSSQLLocalDB
```
And use Windows Authentication

### Creating a database

Creating a database in a LocalDB instance via SSMS is simple
- once connected to the LocalDB instance via SSMS, just use the SSMS GUI to create a database as always

... add tables etc.

once the database schema is prepared move forward ...

## Utilizing LocalDB in Visual Studio 2015

### Create a database project and Schema Compare (optional)

(this is not what allows an app to connect to LocalDB, this step is for getting the schema into the solution files for version control)

- Create a new SQL Server Database project
- Perform the schema compare
    - right-click on the database project
    - select schema compare 
    - **set source** as the recently created (localdb)\MSSQLLocalDB.MyNewDatabase database
    - **set target** as the database project
    - run the comparison, view the results verifying that the changes look correct (everything should be getting added since it's all new)
    - accept the updates

### Add connection info to app

... idk ...
- add `connectionStrings` element to the app.config file of the endpoint project?
- add code to get that connection string ... think that i can borrow from BI Portal for this
... idk ...

### Implement Code

add code to get data from database and use in code

## Installed Version Recognition Issue

![sqlserver-e-localdb-version-recognition-issue](Images/sqlserver-e-localdb-version-recognition-issue.png)

The above screenshot shows what happened when I called the `sqllocaldb versions` command 3 times while working through a version recognition issue with SQL Server Express 2016 LocalDB.
- After I first discovered the red underlined error, I uninstalled localdb 2016 to see if the error would occur still
- the first call in the above screenshot is after uninstalling localdb 2016
    - the the error did not occur after removing 2016
- then I reinstalled version 2016 and called `versions` the second time, seeing the error come back
    - this indicated that the 2016 version was an issue for some reason
- then I looked up the error and discovered [this Registry fix](https://social.msdn.microsoft.com/Forums/sqlserver/en-US/1257bf26-6ab0-416d-bf26-34f128f42248/sql-2016-sp1-sqllocaldb-versions-errors-with-quotwindows-api-call-quotreggetvaluewquot?forum=sqlexpress)
    - **based on this forum thread, it seems that the issue is related to recognizing the service pack version**
- after implementing that fix, the third `versions` call shows that all versions are retrieved successfully
