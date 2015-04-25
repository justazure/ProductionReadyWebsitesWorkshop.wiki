Now we want to add some failover to our site. You will find that much of the process is that same since setting up the failover site is pretty much the same as setting up the primary site. After we get the second site setup up, we will set up the primary domain and add some changes that allow us to see which site we are hitting.

###Creating the Failover Site###

1. Visit the portal

1. Click New, Compute, Website, Quick Create

1. Create the new website
  1. Set the site name to WestSimpleWebsiteNNN
  1. Add this website to a standard hosting plan in the West US Location. (You can set it up as a free hosting plan. In the next step we will be adding the staging slot which will require the standard hosting plan. )
  
    > This is the same process we followed to create EastSimpleWebsiteNNN

1. Once the website is created, click on the website name in the list of websites

1. Click on the dashboard tab for the website

1. Select Add a new deployment slot from the quick glance menu
  1. Name the slot staging
  
1. Expand the WestSimplesiteNNN to expose the staging slot

1. Select the staging slot

1. Select the dashboard for the staging slot

1. Select setup deployment from source control from the quick glance menu and choose local git repository
  1. Copy the git command for adding the remote to the clipboard
  1. Paste into an editor and change the remote name to staging-west

    ```
    git remote add staging-west https://dburtonaz@westsimplewebsite-staging.scm.azurewebsites.net:443/WestSimpleWebsite.git
    ```

    > You will also want to set up source control deployment for the production slot. If you do not set this up you will not be able to deploy once the slots are swapped.

1. Deploy to staging
  1. Return to the command line in the directory that is the root of the repository. (This should also be the folder that contains the .sln file)
  1. Execute `git push staging-west master`

1. Select WestSimpleWebsiteNNN from the list of websites

1. Select swap from the menu at the bottom to push the staging deployment to production

###Setup Traffic Manager###

1. Select Traffic manager from the list of Azure services on the left

1. Select Create a Traffic Manager Profile

1. Set the DNS prefix to SimpleWebsiteNNN and change the Load Balancing Method to Failover

1. Select the profile SimpleWebsiteNNN from the list of profiles

1. Select the Endpoints menu item

1. Select Add Endpoint
  1. Change the Service type to Website
  1. Select eastsimplewebsiteNNN and westsimplewebsiteNNN from the list

1. Select Configure menu item
  1. Ensure that the order is set correctly in the load balancing settings
  1. Setup a monitoring endpoint
    Change the Relative path and file name to be `/home/index`

    > This endpoint monitoring is simply looking for a success status to be returned from the configured endpoint. The default value here is `/`. If The data center goes down this endpoint will work just fine. However, if you take the site offline through the portal, the a maintenance page will be served up by Azure Websites. Since the maintenance page will be returned with a 200 status, this will appear to be an available endpoint to traffic manager. Since you are not likely to consider the maintenance page to indicate your site is available, we need to change this value to something that will return an error code when the site is under maintenance.

1. Note the domain name indicated at the top of the configuration page. This is the domain that you will need to provide a CNAME map to for setting up a custom domain.

  > SimpleWebsiteNNN.trafficmanager.net
