# Introduction:
It is a simple android library that can take back up of SQLite database and save it in local storage and also restore database. This removes the fear of losing your database.

# How to use it:

## Step 1:
Import library as a module. See screenshot below for help.

 [[images/Pic1.png]]

## Step 2:
In the next step go and select the module and give it a name.

 [[images/Pic2.png]]

## Step 3:
Now go to project structure using Ctrl+Alt+Shift+S and select your app, navigate to dependencies tab and click on plus icon and add module dependency (See Screenshot below). In the next screen just click on a module you just added, that’s it. Now when the gradle sync completed you can use this library. 

 [[images/Pic3.png]]

## Step 4 (for Backup):
Params is a model class for parameters you have to create its object first and set its parameters and pass this object to setup Service method. Params have seven properties you must have to set them before passing it to setup service method. See the table below:

|Name|	Type|	Description|
|---|---|---|
|dbName	|(String)|	Your database name.|
|storagePath|	(String)  |	Where to save your backup.|
|schedule	|(Schedule)|	Enumerator having values DAILY, WEEKLY, and MONTHLY for scheduling.|
|noOfExpiryDays	|(int)	|How many days to keep backup.|
|keepMonthlyBackup	|(Booelan)	|In case you want to take backup at the end of every month.|
|encryptDB|	(Booelan)|	If you want to encrypt your backup.|
|Password|	(String)|	In case for encrypted backup.|

`Params params = new Params();`

`params.setDbName("Practice");`

`params.setStoragePath("//DCIM");`

`params.setNoOfExpiryDays(expiryDays);`

`params.setSchedule(Params.Schedule.DAILY);`

`params.setKeepMonthlyBackup(true);`

`params.setEncryptDB(true);`

`params.setPassword(Password);`

Now create object of Backup Class and call the method setupService.

`Backup backup = new Backup (Context);      `

`backup.setupService(params);`

## Step 5 (for Restore):

For Restoring database Create object of backup class and call the method importDB. It takes two parameters of type String, first one is your selected file path and the second one is your database name, see the code snippet below for help.

`Backup backup = new Backup(MainActivity.this);`

`backup.importDB(FilePath, DB_NAME);`