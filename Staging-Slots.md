###Upgrade the hosting plan###

1. Return to the portal and the dashboard for EastSimpleWebsiteNNN

1. Note the quick glance panel on the right side. Click the Add a new deployment slot option. 

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/ClickSetupDeployment.png)

1. You will be notified that you need upgrade from the free tier to perform this task. 

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/StandardModeRequired.png)

1. Click Upgrade in order to continue. 

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/UpgradeWebHostingPlan.png)

1. Select standard from the web hosting plan mode options. We will leave the other options at their default value at this point. It is worth noting that under the Basic and Standard tier, you are no longer sharing a VM with other users deployments. 

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/SelectStandardHostingPlan.png)

1. Click the save option in the footer indicated with the nostalgic floppy disk icon.

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/SaveHostingPlan.png)


###Adding the staging slot###

1. Return to the dashboard for the site

1. Select Add new deployment slot from the quick glance menu

1. Give the deployment slot a name of staging

1. Select the option to clone the configuration from the existing site. We do not currently have any configuration in this location, but is most cases this is the process you would follow.

1. You are returned to your list of websites. If you expand the website, you will see the new staging slot listed. Select the staging slot.

1. Select the option to integrate with source control. Yes, we did this before, but that was on the production slot. We are no longer going to deploy to production slot at this point. 

1. Just like before, select the local git repository option.

1. Copy the line that sets up the remote to the clipboard
  1. Paste this into a text editor
  1. Change the name of the remote from azure to staging-east
  > After your edits, you should have something like this:
  > git remote add staging-east https://dburtonaz@eastsimplewebsite-staging.scm.azurewebsites.net:443/EastSimpleWebsite.git
  1. Copy this new command to the clipboard

1. Return to the command line at the root of your repository (The SimpleSite solution root)

1. Paste in the command for the new remote and execute.

1. Deploy to the staging slot
  `git push staging-east master`

1. Return to the dashboard for your site

1. Select Swap from the menu at the bottom of the screen


###Cleanup - Optional###

Remove git repository from the production deployment slot

1. Select the EastSimpleSite from the menu on the left

  > verify that the dashboard does not show the staging slot

1. In the quick glance menu, select delete git repository

1. From a command prompt in your repository root, remove the Azure remote

  ```dos
  git remote remove azure
  ```







