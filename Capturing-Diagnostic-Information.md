Your log information is just one category of information that you want to see from your running website. Logging is a good way to output information about what is going on in your application. Another category of information relates more to what is going on inside of your web server. 


site diagnostics section
web server logging
turn on storage
blob name will be populated with your website name prefixed with “wawssitelogblob”. Just like with table name earlier, this is probably invalid. Convert all of the upper case letters to lower case and hit the checkbox to continue.

Inside of the blob container you specified you will find blobs with the pattern of site name/year/month/day/hour/filename.log
This is an iis log file in w3c log file format. You can use a tool like log parser studio you can query multiple log files. Again tools like Azure Management Studio are helpful when working with many files in blob storage like this.


Detailed error messages.
First turn on this feature. The output from this option is only stored on file file system. We will did into that in just a bit.
Next we need to make the site fail. So paste in a co-workers code….no, no, not that way. Open up that index action on the home controller and add the following line after the three trace statements that you added earlier.
throw new InvalidOperationException(“You broke it!”);

push that code
git add .
git ci -m “add a new exception”
git push azure master