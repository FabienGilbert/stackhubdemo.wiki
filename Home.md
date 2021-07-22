This repo contains scripts and templates to build a highly available AD-backed ADFS farm on Azure Stack Hub.

## Considerations

- This code is meant to be run in a disconnected environment. It can be downloaded and run locally. It does not depend on a storage account, linked templates, public repo or anything like that.
- There is no dependency on services unavailable on Stack, such as Automation or Log Analytics.

## Architecture

The diagram below depicts the architecture that gets deployed.

![ArchitectureDiagram](/media/architectureDiagram.PNG)
