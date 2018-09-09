To give you an overview, we will create a scheduled task that will run the PowerShell script every 5 minutes or pick your own time and store the "**.CSV**" to a local or shared folder.

1. First, you need to create a scheduled task and use an AD account (a Domain Admin would work) that has permissions to read event viewer logs for all of your DCs.
2. You need to specify a location local drive or shared folder where the script will store ".CSV" files. 