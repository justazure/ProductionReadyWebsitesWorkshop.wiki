###Logging Code###

1. Locate the HomeController.cs file in the Controllers folder

1. Add a using statement for System.Diagnostics
  ```
  using System.Diagnostics
  ```

1. Locate the Index action method

1. Add three trace statement with different trace levels

  ```csharp
  Trace.TraceInformation("This is an information level log statement");
  Trace.TraceWarning("This is a warning level log statement");
  Trace.TraceError("This is an error level log statement”);
  ```

1. Deploy changes

  ```dos
  git commit -am “add trace statements to index action”`
  git push staging-east master`
  git push staging-west master`
  azure site swap -q EastSimpleWebsiteNNN`
  azure site swap -q WestSimpleWebsiteNNN`
  ```

###View Log Output in Visual Studio###

For many developing on the Microsoft Stack the first instinct may be to look inside of Visual Studio. If you open server explorer and open the Azure node (this requires you to have set up access to your Azure account). Open the Websites node and locate EastWebsitesWorkshopUNIQIFIER. Inside of that folder you will see a Log Files folder, but if you expand it, the only entry is Git. This contains your deployment logs, but not your runtime trace logs. The reason for this is that storing log information is turned off by default. Lets go visit the portal and get that turned on.

1. Visit the configure tab of your website 

1. Scroll down the the section with the title of Application Diagnostics. What we were trying to view inside of Visual Studio was the output to a log file. The setting that correlates to that is Application Logging (File System). 

1. Set Application Logging (File System) to ON. Once that is enabled, you can set the logging level. Set that to information and hit the save button on the bottom of the page

  > With most things you do in the portal there is a quick command line alternative in this case it is
    ```dos
    azure site log set -a -o file -l error
    ```

1. Visit the home page or refresh if you still have it open in a browser

1. Go back to the Log Files folder inside of solution explorer and refresh

1. Open the subfolder titled Application. 

1. Double click on the file named with the pattern of guid.txt 

###View Log Output in Kudu Console###

1. Copy your url  EastWebsitesWorkshopUNIQUIFIER.azurewebsites.net paste in a new tab and change to https://EastWebsitesWorkshopUNIIQUIFIER.scm.azurewebsites.net 

1. Visit the menu item Debug console -> power shell. 

1. Click through the LogFiles item in the file system view. 
  > This should look familiar as this is the view of the file system that was being exposed in Visual Studio. Click through to Application and you will see the same guid.txt file that we viewed before. This user interface gives you options to download, edit, and delete this file. 

###View Log Output at the Command Line###

1. `azure site log tail`
  > This will show log messages as they occur. If you are looking for something specific you can provide a filter as well

1. Optionally you can set the error level you would like to see
  ```dos
  azure site log tail -f error
  ```

###Log History###

1. Go back to the portal and visit the configuration tab of your website

1. Note two additional entries in the application diagnostics area. There is an entry for Table Storage and another entry for Blob Storage. Blob storage will behave very much like the file storage option with the primary difference being that file storage is transient. The amount of file storage on Azure Websites is intentionally small. This means that some of your log files will be removed in order to make space for the most current data. When blob storage is enabled, the files are written to blobs and there is not a need to remove items to make space available.
The other option is Table Storage. With table storage, the will be on entry for each log event. This is more useful for querying data than the file/blob format.

1. Turn on the table storage item and set up storage.
  > You may need to create a storage account, there is not an option (currently) on this dialog for creating a storage account. Set the Windows Azure Table option to create new table. The table name field will be auto populated by prefixing your website name with “wawsapplogtable”. Most likely this has created an invalid table name. Containers in Windows Azure Storage are only permitted to have names with all lowercase letters. Go ahead and change the upper case letters to lower case and click the check box to continue. Once the dialog is dismissed hit the save button in the bottom of the portal.

Viewing data in the log table has many options as well. Once again, you can get a simplistic view of the data inside Visual Studio. That is enough for validation for the sake of working through the lab. Open the Azure Node in the Server Explorer. Open the Storage node. In this node you should see the storage account created earlier. Open the Tables node and you will see the table used for storing logs. Double click on that to see your data.

When working with storage items like this is where the 3rd party tools like Azure Management Studio really shine. They add a lot of capability to interacting with these logs. 