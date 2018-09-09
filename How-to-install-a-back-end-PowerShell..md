To give you an overview, we will create a scheduled task that will run the PowerShell script every 5 minutes or pick your own time and store the "**.CSV**" to a local or shared folder.

1. First, you need to create a scheduled task and use an AD account (a Domain Admin would work) that has permissions to read event viewer logs for all of your DCs. I usually use below command line when running PowerShell scripts through scheduled tasks.
`Powershell.exe -NoProfile -NoLogo -NonInteractive -ExecutionPolicy bypass -File Get-LockedOutUserAuto.ps1`
2. You need to specify a location either a local drive or shared folder where the script will store ".CSV" files and how far in the past you would like to keep these files. I recommend 90 days for performance reasons.
3. Run the PowerShell script manually to make sure there are no errors. If there are no errors, then run it through the scheduled task and check if ".CSV" files are getting created.
4. If you are saving these files to a local drive, then you will need to create a share so the front-end app (.Net app) can read them.
5. One last step is to save the [GLU-LT-LogOff.ps1 PowerShell Script](https://github.com/ltiwana/GetLockedOutADAccounts/blob/master/BackEnd-Powershell/GLU-LT-LogOff.ps1) to the same location where .CSV files are stored.

**If you have any confusion about the instruction make sure to raise an issue.**