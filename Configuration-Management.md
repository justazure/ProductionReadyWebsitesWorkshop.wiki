Here we are going to use Azure's configuration features to validate that traffic manager is working for us.

Initially we want to have some setting that will work for local development. Here we are using a simple appsetting, but the same features are available to connection strings as well

####Add a location configuration variable####
1. Add an appsetting to the webconfig to indicate location
  
  ```xml
  <add key="location" value="development"/>
  ```
  
  > This will be our default value for this setting. We will have overrides for each environment

####Make the location available to the view####
1. Add `using System.Configuration` to your `HomeController.cs` file

1. Edit the Index action to include

  ```csharp
  ViewBag.Location = ConfigurationManager.AppSettings["location"];
  ```

1. Edit the `Index.cshtml` file in the `Views/Home` directory. Add the following line just below the `<h1>` containing ASP.NET.

  ```html
  <p> Location: @ViewBag.Location </p>
  ```

####Local Validation####
1. Run the site

1. Visit the home page

1. You should see Location: development in the hero box at the top of the page

####Endpoint deployment####
1. `git st` should indicate there are 3 files changed. `Web.config`, `HomeController.cs`, and `Index.cshtml` should all show a modified status

1. `git commit -am "add location configuration setting"`

1. Deploy to both staging slots
  1. `git push staging-east master`
  1. `git push staging-west master`

1. Swap the staging slots into production
  1. `azure site swap -q EastSimpleWebsiteNNN`
  1. `azure site swap -q WestSimpleWebstieNNN`

  > These last couple steps make good candidates to add to your list of scripts used to make your job easier. Make sure to check for error conditions in the scripting language of your choice

####Configuration by Environment####

Now the problem is that when you visit either of your endpoints, the location will be listed as development. Azure websites includes an awesome feature that will override entries in either appsettings or connectionstrings with values from the portal.

> An important side effect of this is that your web.config files should contain only connection strings needed for local development. Only the portal and those with access to the portal need to know production credentials. Many aspects of web.config transforms are not needed with this feature. Unfortunately, the portal cannot handle things like custom config sections, so the need is not eliminated entirely

1. Visit each of the endpoints as well as their staging slot and enter the configure tab on menu

1. Scroll down to the app settings area

1. Add an entry with key of location and a value that lets you know where the code is running
  1. East
  1. West

  > Note that we are not populating staging and production differently. This is because when configuring through the portal the entire site is swapped including the configuration. There is an option to make configuration sticky to the environment from the command line. This is left as an exercise for the reader.

1. Hit the save button on the bottom toolbar

####Validating Traffic Manager####
1. Select your primary endpoint from the list of websites. I chose EastSimpleWebsiteNNN as my primary.

1. Select Stop from the toolbar at the bottom of the screen

1. Once the site has been stopped, visit your traffic manager link (SimpleWebsiteNNN.trafficmanager.net)

1. Verify that the secondary location is being served

1. Select your primary endpoint from the list of websites

1. Select Start from the toolbar at the bottom of the screen

1. You will need to wait for the TTL timeout configured in traffic manager to test that the primary location is served again. If you left the defaults in place, this will be set at 300 seconds.
