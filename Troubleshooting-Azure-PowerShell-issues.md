This page will list common issues faced by users of Azure PowerShell task and troubleshooting tips.

# Private Agent setup

1. (Applicable for older AzureRM/Azure modules) Typically, we see that when users install more than one version on their private agent, they may some issues when the task tries to import AzureRM modules. In such scenarios, removing all Azure PowerShell modules and reinstalling only a single Azure PowerShell version ( the one that the user wants ) generally solves the problem.