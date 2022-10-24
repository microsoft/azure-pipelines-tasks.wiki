# Tasks supporting NodeJS v6.x

## In Progress / Nearly finished

- [ ] VsTestV2 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15798). - Tested / Requires review
- [ ] ContainerStructureTestV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15968). - Review+Testing, NO OWNERS (update 27.06)
- [x] DownloadGitHubReleaseV0 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16250) [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16736)
- [x] AppCenterDistributeV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - Lukas Cenovsky not tested, lack of resources  (update 13.07) https://msmobilecenter.visualstudio.com/Mobile-Center/_workitems/edit/93920 [Upd.19/8] done
- [x] AppCenterDistributeV2 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - same as above (update 13.07)
- [x] AppCenterDistributeV3 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - same as above (update 13.07)
- [x] AppCenterTestV1 - ~~[PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16597). - Sergey Fedorov (v-sefed@microsoft.com) done (update 18.07.2022)~~
- [x] DownloadGitHubNpmPackageV1 - ~~[PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16019).  DONE v-nmursapall@microsoft.com tested, merged (update 15.07)~~
- [x] NpmAuthenticateV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16650).
- [x] NuGetInstallerV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16495). DONE (update 26.07)
- [x] NuGetRestoreV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15855). DONE (update 03.08)
- [x] NuGetToolInstallerV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15822). DONE (update 03.08)
- [x] NuGetToolInstallerV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15824). DONE (update 03.08)
- [x] PublishTestResultsV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16664)
- [x] TwineAuthenticateV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15924). DONE (update 03.08)
- [x] TwineAuthenticateV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15924). DONE (update 03.08)

## Deprecated

### List of tasks

- [ ] AzureMonitorAlertsV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15701). - Required testing / Deprecated / Waiting for code owners to review
- [x] PyPIPublisherV0
- [x] NuGetPublisherV0 
- [x] NuGetV0
- [x] XamarinTestCloudV1
- [ ] DeployVisualStudioTestAgentV2

### Deprecation status

| Task               | `deprecated` property state in task.josn | Documentation (docs.microsoft.com)                                                                                                               |
| ------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| PyPIPublisherV0    | Not set                                  | There is a deprecation warning  - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/pypi-publisher?view=azure-devops) |
| XamarinTestCloudV1 | `true`                                   | There is a deprecation warning - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/test/xamarin-test-cloud?view=azure-devops)                 |
| Nuget              | `true`                                   | [Documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/nuget?view=azure-devops) now leads to `NuGetCommand` task  |
| NuGetPublisher     | `true`                                   | [Documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/nuget?view=azure-devops) now leads to `NuGetCommand` task  |
| AzureMonitorAlerts | Not set                                  | There is no deprecation warning - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/deploy/azure-monitor-alerts?view=azure-devops)             |
| DeployVisualStudioTestAgentV2 | `true` | [First paragraph](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/test/visual-studio-test-agent-deployment?view=azure-devops)
#### Notes
**AzureMonitorAlerts** - Task friendly name set as `Azure Monitor alerts (Deprecated)` and have a message about [deprecation](https://github.com/microsoft/azure-pipelines-tasks/blob/84f27ef83b2853ff3419978b30be7d2bc26ec37b/Tasks/AzureMonitorAlertsV0/task.json#L139)

## Not started
- [ ] NuGetCommandV2 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/15186).
- [ ] OpenPolicyAgentInstallerV0 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16259). 
- [ ] PublishCodeCoverageResultsV2 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/15183).
- [ ] VsTestPlatformToolInstallerV1 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16267).
