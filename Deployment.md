Deployment instructions

1. Click New in the lower left corner. Select Compute, Website, and Quick Create.
![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/CreateNewWebsite.png)

1. Give the website a name of EastSimpleWebsiteNNN. If you do not have a Free tier hosting plan in East US, select create new web hosting plan and make one during the creation process.
  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/WebSiteName.png)
  > NNN represents something that makes your url different from everyone else working through this workshop.

  > We are just starting out on the free tier for now, we will need to bump that up for some of the features we will be adding later in the workshop.

1. Click on the web site name on the left side. 
  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/RunningWebsite.png)

1. Click Dashboard from the menu.

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/ClickDashboard.png)

1. Note the quick glance panel on the right side. Select Setup deployment from source control from this menu.

  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/ClickSetupDeployment.png)

1. Change the select to Local Git Repository.
  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/SelectLocalGitRepository.png)

1. Once the repository is setup on the Azure site, copy the command to add the remote to your local repository. The earlier steps described on this page have already been performed on your machine. We just need to add the remote.
  ![](https://github.com/justazure/ProductionReadyWebsitesWorkshop/blob/master/images/CopyAddRemoteCommand.png)

1. `git push azure master`


[Next -> Staging Slots](https://github.com/justazure/ProductionReadyWebsitesWorkshop/wiki/Staging-Slots)