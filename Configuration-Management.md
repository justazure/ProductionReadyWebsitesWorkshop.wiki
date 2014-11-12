Here we are going to use Azure's configuration features to validate that traffic manager is working for us.

Initially we want to have some setting that will work for local development. Here we are using a simple appsetting, but the same features are available to connection strings as well

1. Add an appsetting to the webconfig to indicate location
`<add key="location" value="development"/>
> This will be our default value for this setting

Make the location available to the view

1. Add `using System.Configuration` to your HomeController.cs file

1. Edit the Index action to include

`ViewBag.Location = ConfigurationManager.AppSettings["location"];`

1. Edit the Index.cshtml file in the Views/Home directory. Add the following line just below the `<h1>` containing ASP.NET.

`<p> Location: @ViewBag.Location </p>`

1. Validate by running locally
  1. You should see Location: development in the hero box at the top of the page

Endpoint deployment
_____
1. `git st` should indicate there are 3 files changed. Web.config, HomeController.cs, and Index.cshtml should all show a modified status

1. `git commit -a -m "add location configuration setting"

1. Deploy to both staging slots
  1. `git push staging-east master`
  1. `git push staging-west master`

1. Swap the staging slots into production
  1. `azure site swap -q EastSimpleWebsiteNNN
  1. `azure site swap -q WestSimpleWebstieNNN
> These last couple steps make good candidates to add to your list of scripts used to make your job easier. 


> This would be a good point to create a script that executes this operation
