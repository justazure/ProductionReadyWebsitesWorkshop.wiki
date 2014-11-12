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


