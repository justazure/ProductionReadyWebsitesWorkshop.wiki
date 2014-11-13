The focus of this workshop is going to be on implementing features available to Azure Websites and not the authoring of web applications themselves. This will allow you to focus on exactly what impact these feature have on your project. This also allows us to start very simply with the website created through File->New Project for the purposes of these exercises.

1. Open Visual Studio 2013

1. Select Open the FILE(or File) menu and select New Project 
![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/FileNewProject.png)

1. Select the C# version of the ASP.NET Web Application project template
![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/NewWebApplication.png)

1. Name the website SimpleWebsite 
![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/NewProjectName.png)
> Technically the name is not required to be SimpleWebsite, but the instructions will line up better if you leave the name as SimpleWebsite

1. Default should be set to MVC project with the other options turned off. If your defaults have changed based on your usage or settings, update your dialog to look like the one below. Press OK when complete.
![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/NewMVCProject.png)
> I know you are tempted to hook up the Azure integration right now inside of Visual Studio, please do not do that right now. We will be leveraging capabilities not exposed through Visual Studio (in the current version).

1. Save All to save the files in the project as well as the solution settings (Ctrl-Shift-S) 

1. Create a local repository.
  1. Open a command prompt
  1. Navigate to the SimpleWebsite directory
  1. `git init`
  1. Before adding the files from the project, set up a reasonable .gitignore file
    1. In a browser, visit gitignore.io
    1. Add Visual Studio to the list of options
       ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/gitignoreio.png)
    1. Click Generate
    1. Copy the contents of that window to a file called .gitignore in the SimpleWebsite directory
  1. `git add .`  (you should see 76 files added)
  1. `git commit -m "initial repository"`



[Next -> Deployment](https://github.com/justazure/ProductionReadyWebsitesWorkshop/wiki/Deployment)

