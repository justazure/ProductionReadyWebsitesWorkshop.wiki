
The first place we are going to start is getting access to the trace log information that you provide inside of your code. From the code perspective, we will need to add some trace statements in our application. Since this a simple application, we will add these statements to the Home Controller inside the Index action. This will allow us to trigger these trace statements easily.

First add the code.

- locate the HomeController.cs file in the Controllers folder
- add a using statement for System.Diagnostics
- locate the Index action method
- Add three trace statement with different trace levels
  `Trace.TraceInformation("This is an information level log statement");`
  `Trace.TraceWarning("This is a warning level log statement");`
  `Trace.TraceError("This is an error level log statement”);`

Trace statements are nothing new, they have been with us since the first versions of asp.net. You can reason about them as if they were firing a trace event and some listeners need to be in place to see these events. If you are debugging inside Visual Studio, VS will become a listener and show trace information in the output window. Since this series is about “production ready”, we are not going to endorse attaching VS to your production instances to get information. Yes that has been made possible with recent releases, but (in the author’s opinion) that should be an absolute last resort. There is an listener that has been created to work inside the Azure environment. In the VM or Cloud Services environment, you would need to configure this listener in your web.config. This would look something like:


  <system.diagnostics>
    <trace>
      <listeners>
        <add type="Microsoft.WindowsAzure.Diagnostics.DiagnosticMonitorTraceListener, Microsoft.WindowsAzure.Diagnostics, Version=2.4.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35"
          name="AzureDiagnostics">
          <filter type="" />
        </add>
      </listeners>
    </trace>
  </system.diagnostics> 

The websites team has the advantage of knowing that you are deploying a website and you are deploying in Azure. So, this trace listener has been added at the machine.config level so that you do not have to worry about setting this up. It is there out of the box.

Show me the data.
First we need to deploy the updates with the trace statements inside of our action method.
git add .
git commit -m “add trace statements to index action”
git push staging-east master
git push staging-west master
azure site swap -q EastSimpleWebsiteNNN
azure site swap -q WestSimpleWebsiteNNN

There are many ways to get to this log information. We will go through several of them below:

For many developing on the Microsoft Stack the first instinct may be to look inside of Visual Studio. If you open server explorer and open the Azure node (this requires you to have set up access to your Azure account). Open the Websites node and locate EastWebsitesWorkshopUNIQIFIER. Inside of that folder you will see a Log Files folder, but if you expand it, the only entry is Git. This contains your deployment logs, but not your runtime trace logs. The reason for this is that storing log information is turned off by default. Lets go visit the portal and get that turned on.

Visit the configure tab of your website. Scroll down the the section with the title of Application Diagnostics. What we were trying to view inside of Visual Studio was the output to a log file. The setting that correlates to that is Application Logging (File System). Set that to ON. Once that is enabled, you can set the logging level. Set that to error and hit the save button on the bottom of the page

The command line alternative:
azure site log set -a -o file -l error

Once the status indicates that the setting change has taken effect, visit the home page or refresh if you still have it open in a browser

command line:
azure site browse  -yep there is one of those too

Now if you go back to that Log Files folder inside of solution explorer and refresh, you will see a subfolder titled Application. The file will be named with the pattern of guid.txt double click on this file and it will open inside of vs. VS is giving you a view into the filesystem of your website and allowing you to download that file for viewing. 

There are other ways to view your files on an Azure Website. Now we are going to visit the Kudu Console and see the files from that view. copy your url  EastWebsitesWorkshopUNIQUIFIER.azurewebsites.net paste in a new tab and change to https://EastWebsitesWorkshopUNIIQUIFIER.scm.azurewebsites.net 
Once that console appears, visit the menu item Debug console -> power shell. What you will see is a tree view showing a file system structure and a console window. Click through the LogFiles item in the file system view. This should look familiar as this is the view of the file system that was being exposed in Visual Studio. Click through to Application and you will see the same guid.txt file that we viewed before. This user interface gives you options to download, edit, and delete this file. 

Another way to get a live view of this log information is from the command line
azure site log tail
This will show log messages as they occur. If you are looking for something specific you can provide a filter as well
azure site log tail -f error

That is ok in the short term, but what about historical log events?
Go back to the portal and visit the configuration tab of your website. Note that there are two additional entries in the application diagnostics area. There is an entry for Table Storage and another entry for Blob Storage. Blob storage will behave very much like the file storage option with the primary difference being that file storage is transient. The amount of file storage on Azure Websites is intentionally small. This means that some of your log files will be removed in order to make space for the most current data. When blob storage is enabled, the files are written to blobs and there is not a need to remove items to make space available.

The other option is Table Storage. With table storage, the will be on entry for each log event. This is more useful for querying data than the file/blob format.

Turn on the table storage item and set up storage.
You may need to create a storage account, there is not an option (currently) on this dialog for creating a storage account. Set the Windows Azure Table option to create new table. The table name field will be auto populated by prefixing your website name with “wawsapplogtable”. Most likely this has created an invalid table name. Containers in Windows Azure Storage are only permitted to have names with all lowercase letters. Go ahead and change the upper case letters to lower case and click the check box to continue. Once the dialog is dismissed hit the save button in the bottom of the portal.

Viewing data in the log table has many options as well. Once again, you can get a simplistic view of the data inside Visual Studio. That is enough for validation for the sake of working through the lab. Open the Azure Node in the Server Explorer. Open the Storage node. In this node you should see the storage account created earlier. Open the Tables node and you will see the table used for storing logs. Double click on that to see your data.

When working with storage items like this is where the 3rd party tools like Azure Management Studio really shine. They add a lot of capability to interacting with these logs. 
