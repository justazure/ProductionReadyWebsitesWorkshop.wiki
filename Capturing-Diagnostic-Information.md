Your log information is just one category of information that you want to see from your running website. Logging is a good way to output information about what is going on in your application. Another category of information relates more to what is going on inside of your web server. 


site diagnostics section
web server logging
turn on storage
blob name will be populated with your website name prefixed with “wawssitelogblob”. Just like with table name earlier, this is probably invalid. Convert all of the upper case letters to lower case and hit the checkbox to continue.

Inside of the blob container you specified you will find blobs with the pattern of site name/year/month/day/hour/filename.log
This is an iis log file in w3c log file format. You can use a tool like log parser studio you can query multiple log files. Again tools like Azure Management Studio are helpful when working with many files in blob storage like this.


Detailed error messages.
First turn on this feature. The output from this option is only stored on file file system. We will dig into that in just a bit.
Next we need to make the site fail. So paste in a co-workers code….no, no, not that way. Open up the about action on the home controller and add the following line.
`throw new InvalidOperationException(“You broke it!”);`

git commit -am “add a new exception”
git push staging-east master
git push staging-west master
azure site swap -q EastSimpleWebsiteNNN
azure site swap -q WestSimpleWebsiteNNN


Visit the configuration page of your primary website.
Turn on the detailed error messages in the site diagnostic section of configuration.
Select save at the bottom of the screen
Visit the website. Either the traffic manager url or by visiting the primary website directly.
Click the about link. You should see an error page
Visit the kudu console for the primary website
From the debug console window select PowerShell
Click on the LogFiles Directory
Click on the DetailedErrors Directory
You should see and ErrorPage.....html
Click the download link next to the ErrorPage
> Note that this will give you a bit more information about the error, but not the full stack trace you might be looking for. We will configure that now

Visit the configuration page for your primary website
Turn on the failed request tracing option in the site diagnostic section
Select save from the menu at the bottom of the screen
Navigate to the About page once more to generate the error
Return to the Kudu console for the primary website
From the debug console window select PowerShell
Click on the LogFiles Directory
There will be a folder starting with W3SVC. Click it.
Download the file fitting the pattern fr.*.xml
This should render the xml file using the xsl file in the same folder. (At least it works that way in chrome)
This error message goes deep into the lifecycle of the request as it passes through IIS





