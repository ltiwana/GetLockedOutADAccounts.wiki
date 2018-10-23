# A New Active Directory Account Lockout Tool!
## So why do you need this tool?
Have you ever encountered an AD (Active Directory) account that continually gets locked-out and you don't know which system is causing the lockout?

To give you a bit of a technical background, when an AD account is locked-out, it generates a security event on the Domain Controllers (DCs) which shows the affected user account, time of lockout and most important info, the system name or hostname that caused this lockout.

You can find tons of scripts to extract this information from the DCs, but there is a catch:

* Your user account needs read permissions to all DCs' security logs unless you are running the script as Domain Admin.
* Every time you add a new DC to your AD environment, you need to manually add read permissions to security logs or automated via GPOs or some other means.
* A lot of companies archive their security logs and based on how many events get generated per hour, you will only see a few hours of events.
* Most of the scripts available online use Get-WinEvent PowerShell cmdlet. I have found that the response could be slow if the DCs are in a remote data center location.
* Although there is a way to invoke PowerShell commands to run locally on DCs so that Get-WinEvent runs locally but for that to work, you need to give PowerShell invoke permissions.
* Every time you want to look up a locked-out event, the script needs to run repeatedly. Imagine if you have a team of 10 or more techs getting about 100 and more calls a day, it could take a toll on your AD server or network resources.
* The script response time is slow as it goes through thousands of security events on every single DC.

Below are few additional reasons why I went through the trouble of creating this tool:

* To equip our Helpdesk staff to get this information quickly so that as the first line of support, they can act promptly on locked-out AD account calls.
* No additional permissions required on DCs so improved security.
* This approach will be unaffected if new DCs are introduced or removed from the AD environment.

So how does the tool work? To simplify, I have a front-end of VB.Net that connects to CSV data files and at the back-end, a PowerShell script that stores lockout events in these CSV data files.

### [Back-End:](https://github.com/ltiwana/GetLockedOutADAccounts/wiki/How-to-install-a-Back-End-PowerShell)

* I have a PowerShell script that runs every 5 minutes and queries locked-out security events on all available DCs (through a scheduled task).
* Based on the returned information, the script then makes sure that there are no duplicates and sorts the events from new to old.
* The PowerShell script then exports this data to a CSV file, and it creates one file per day (think of these as database tables).
* Next, it looks for any events that do not belong to the current day and moves any events to CSV files relative to the date of the events. 
* The end goal is to have one CSV file per day that only contains locked-out events for that day. 

### [Front-End:](https://github.com/ltiwana/GetLockedOutADAccounts/wiki/How-to-setup-Front-End)

* The vb.net app gives you the option to enter a username and select a date to search event by date (default is the current date).
* There is also an option to show all events. It's useful especially if you want to see locked-out events for a specific user for the current date and all past days.
* The front-end app supports wildcard search so you can search locked-out records by just entering few letters of the username.
* Input is optional, and you can start searching by just pressing enter or clicking the search button. The program shows all events for the selected date (which is the current date by default).
* There is a Logoff option as well which is useful if the lock-out happened due to a disconnected RDP session. To use this option, you can right-click on a user record and select Logoff. The front-end program then runs another PowerShell script and supplies the username and client name values from the selected record. This script queries the server or workstation for any disconnected RDP session and attempts to log off that session. The only catch is that you need admin right to that remote system.

[Next Step](https://github.com/ltiwana/GetLockedOutADAccounts/wiki/How-to-install-a-Back-End-PowerShell).