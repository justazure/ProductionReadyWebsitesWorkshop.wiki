Your log information is just one category of information that you want to see from your running website. Logging is a good way to output information about what is going on in your application. Another category of information relates more to what is going on inside of your web server. 

1. Visit the configuration tab of you primary website

1. Scroll to the site diagnostics section

1. Turn on storage under the web server logging entry

   > The blob name will be populated with your website name prefixed with “wawssitelogblob”. Just like with table name earlier, this is probably invalid. Convert all of the upper case letters to lower case and hit the checkbox to continue.

###Viewing the log file###
Inside of the blob container you specified you will find blobs with the pattern of site name/year/month/day/hour/filename.log
  
> This is an iis log file in w3c log file format. 

1. Open the blob container in Visual Studio to view the file

1. Alternatively, and much more realistically, you will want to download these log files. Once downloaded the file can be opened in with Log Parser or Log Parser Studio. This will give you the option of loading up several log files and running some queries against the data.

  > Once again, 3rd party tools like Azure Management Studio provide functionality that will allow you to do things like filter the blobs to those that were created within a specified date range. When tracking down problems with higher volume of information, these tools will make you much more productive.


###Detailed error messages###

1. Visit the configuration tab of your primary website

1. Turn on the Detailed error message option

1. Select save at the bottom of the screen

1. Open up the about action on the home controller and add the following line.

  ```
  throw new InvalidOperationException(“You broke it!”);
  ```

1. Push your changes to production

  ```
  git commit -am “add a new exception”
  git push staging-east master
  git push staging-west master
  azure site swap -q EastSimpleWebsiteNNN
  azure site swap -q WestSimpleWebsiteNNN
  ```

1. Visit the website. Either the traffic manager url or by visiting the primary website directly.

1. Click the about link. You should see an error page

1. Visit the kudu console for the primary website

1. From the debug console window select PowerShell

1. Click on the LogFiles Directory

1. Click on the DetailedErrors Directory

1. Download the error page. It is in the format of ErrorPage.*.html

###Failed Request Logging###

1. Visit the configuration page for your primary website

1. Turn on the failed request tracing option in the site diagnostic section

1. Select save from the menu at the bottom of the screen

1. Navigate to the About page once more to generate the error

1. Return to the Kudu console for the primary website

1. From the debug console window select PowerShell

1. Click on the LogFiles Directory

1. There will be a folder starting with W3SVC. Click it.

1. Download the file fitting the pattern fr.*.xml

  >This should render the xml file using the xsl file in the same folder. (At least it works that way in chrome)
This error message goes deep into the lifecycle of the request as it passes through IIS
