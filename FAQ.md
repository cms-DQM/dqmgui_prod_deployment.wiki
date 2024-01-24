## Why does the installation script take so long to run? The older one was faster.

The older installation script relied on precompiled libraries and tools being available for downloading to the target operating system, including ROOT. Since those precompiled packages are not maintained anymore, this build procedure is done by the script, which adds a considerable amount of extra time to its execution time.

## Is there an installation package available for Python X.Y or ROOT X.Y.Z or DMQM/Deployment `HGXXy`?

We only support the versions you can see under [`Releases`](https://github.com/cms-DQM/dqmgui_prod_deployment/releases/). If you need any other version of any package or Python, please [consider creating a custom installation package](./Acquiring-an-installation-package#option-2-creating-a-custom-installation-package) or contact `cms-dqm-CoreTeam@cern.ch`.