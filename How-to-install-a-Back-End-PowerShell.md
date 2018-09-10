To give you an overview, we will create a scheduled task that will run the PowerShell script every 5 minutes or pick your own time and store the "**.CSV**" to a local or shared folder.

1. First, you need to make some edits in the PowerShell script. Open the script `Get-LockedOutUserAuto.ps1` and edit the following variables
```
    [string]$FilePath = "C:\LocalFolder",
    [string]$DomainName = "YourDomainName.com",
    [int]$CSVRetention = "-90",
```
Make sure to change filepath to where you would like to store the ".CSV" files, Domain to your internal AD domain and for how long you want to keep the ".CSV" files for. 
![Script Edit](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/6.png)

2. Next, you need to create a scheduled task and use an AD account (a Domain Admin would work) that has permissions to read event viewer logs for all of your DCs. I usually use below command line when running PowerShell scripts through scheduled tasks.
`Powershell.exe -NoProfile -NoLogo -NonInteractive -ExecutionPolicy bypass -File Get-LockedOutUserAuto.ps1`
https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/8.png
![Schtask1](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/1.png)
![Schtask2](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/2.png)
![Schtask3](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/3.png)

3. Run the PowerShell script manually to make sure there are no errors. If there are no errors, then run it through the scheduled task and check if ".CSV" files are getting created.
You should expect something like below:
![PSscript1](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/4.png)
![PSscript2](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/5.png)
![PSscript2](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/Media/Images/BackEnd/7.png)

4. If you are saving these files to a local drive, then you will need to create a share so the front-end app (.Net app) can read them.
5. One last step is to save the [GLU-LT-LogOff.ps1 PowerShell Script](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/BackEnd-Powershell/GLU-LT-LogOff.ps1) to the same location where ".CSV" files are stored.


**If you have any confusion about the instruction make sure to raise an issue.**

[Next Step.](https://github.com/ltiwana/GetLockedOutADAccounts/wiki/How-to-setup-Front-End)