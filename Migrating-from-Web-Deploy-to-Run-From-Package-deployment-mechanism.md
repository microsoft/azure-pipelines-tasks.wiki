Azure App Service Deploy, Azure Web App Deploy and Azure Functions Deploy task supports [Run From Package](https://docs.microsoft.com/en-in/azure/azure-functions/run-functions-from-deployment-package) as default deployment mechanism, as it has many [benefits](https://docs.microsoft.com/en-in/azure/azure-functions/run-functions-from-deployment-package#benefits-of-running-from-a-package-file) compared to MSDeploy (Web Deploy).

But, Web packages created using MSBuild task (with default arguments) has a nested folder structure that can only be deployed correctly by Web Deploy. If Run From Package is used for the above packages, the web package would be copied without honoring the nested folder structure and can cause runtime issues.

To convert the packaging structure, follow the below steps:
- In **Build Solution** task, change the **MSBuild Arguments** to `/p:DeployOnBuild=true /p:DeployDefaultTarget=WebPublish   /p:WebPublishMethod=FileSystem  /p:DeleteExistingFiles=True /p:publishUrl="$(System.DefaultWorkingDirectory)\\WebAppContent"`
![image](https://user-images.githubusercontent.com/20121508/43206337-1b405636-9043-11e8-98b2-b86e7d26e9d5.png)

- Add **Archive Task** and change the inputs as follows:
    - Change `Root folder or file to archive` to `$(System.DefaultWorkingDirectory)\\WebAppContent`
    - Disable `Prepend root folder name to archive paths` option
    
![image](https://user-images.githubusercontent.com/20121508/43207057-c564c380-9044-11e8-900c-dc06086fbd09.png)
