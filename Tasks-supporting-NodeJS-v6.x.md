# Tasks supporting NodeJS v6.x

## In Progress / Nearly finished

- [ ] AppCenterDistributeV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - Lukas Cenovsky not tested, lack of resources  (update 13.07) https://msmobilecenter.visualstudio.com/Mobile-Center/_workitems/edit/93920 (should be done 18-22 of Jul)
- [ ] AppCenterDistributeV2 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - same as above (update 13.07)
- [ ] AppCenterDistributeV3 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15643). - same as above (update 13.07)
- [x] AppCenterTestV1 - ~~[PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16597). - Sergey Fedorov (v-sefed@microsoft.com) done (update 18.07.2022)~~
- [ ] ContainerStructureTestV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15968). - Review+Testing, NO OWNERS (update 27.06)
- [x] DownloadGitHubNpmPackageV1 - ~~[PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16019).  DONE v-nmursapall@microsoft.com tested, merged (update 15.07)~~
- [ ] NpmAuthenticateV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15900). - Reviewed, check if tested by phil.hodgson@microsoft.com (update 29.06)
- [ ] NuGetInstallerV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/16495). - Still in progress, need review and testing by phil.hodgson@microsoft.com (update 29.06)
- [ ] NuGetRestoreV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15855). - **Has conflicts** / Was tested / Waiting for code owners to review
- [ ] NuGetToolInstallerV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15822). - **Has conflicts** / Was tested / Waiting for code owners to review
- [ ] NuGetToolInstallerV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15824). - **Has conflicts** / Was tested / Waiting for code owners to review
- [ ] PublishTestResultsV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15907). - Ready to merge / Tested / Waits for @mmrazik review
- [ ] TwineAuthenticateV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15924). -  **Has conflicts** / Was tested / Waiting for code owners to review
- [ ] TwineAuthenticateV1 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15924). - same as above
- [ ] VsTestV2 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15798). - Tested / Requires review

## Deprecated

### List of tasks

- [ ] AzureMonitorAlertsV0 - [PR](https://github.com/microsoft/azure-pipelines-tasks/pull/15701). - Required testing / Deprecated / Waiting for code owners to review
- [x] PyPIPublisherV0
- [x] NuGetPublisherV0 
- [x] NuGetV0
- [x] XamarinTestCloudV1

### Deprecation status

| Task               | `deprecated` property state in task.josn | Documentation (docs.microsoft.com)                                                                                                               |
| ------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| PyPIPublisherV0    | Not set                                  | There is a deprecation warning  - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/pypi-publisher?view=azure-devops) |
| XamarinTestCloudV1 | `true`                                   | There is a deprecation warning - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/test/xamarin-test-cloud?view=azure-devops)                 |
| Nuget              | `true`                                   | [Documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/nuget?view=azure-devops) now leads to `NuGetCommand` task  |
| NuGetPublisher     | `true`                                   | [Documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/nuget?view=azure-devops) now leads to `NuGetCommand` task  |
| AzureMonitorAlerts | Not set                                  | There is no deprecation warning - [Page](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/deploy/azure-monitor-alerts?view=azure-devops)             |

#### Notes
**AzureMonitorAlerts** - Task friendly name set as `Azure Monitor alerts (Deprecated)` and have a message about [deprecation](https://github.com/microsoft/azure-pipelines-tasks/blob/84f27ef83b2853ff3419978b30be7d2bc26ec37b/Tasks/AzureMonitorAlertsV0/task.json#L139)

## Not started
- [ ] DownloadGitHubReleaseV0 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16250).
- [ ] NuGetCommandV2 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/15186).
- [ ] OpenPolicyAgentInstallerV0 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16259). 
- [ ] PublishCodeCoverageResultsV2 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/15183).
- [ ] VsTestPlatformToolInstallerV1 - [Ticket](https://github.com/microsoft/azure-pipelines-tasks/issues/16267).
