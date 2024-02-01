## Why does the installation script take so long to run? The older one was faster.

The older installation script relied on precompiled libraries and tools being available for downloading to the target operating system, including ROOT. Since those precompiled packages are not maintained anymore, this build procedure is done by the script, which adds a considerable amount of extra time to its execution time.

## Is there an installation package available for Python X.Y or ROOT X.Y.Z or DMQM/Deployment `HGXXYYz`?

We only support the versions you can see under [`Releases`](https://github.com/cms-DQM/dqmgui_prod_deployment/releases/). If you need any other version of any package or Python, please [consider creating a custom installation package](./Acquiring-an-installation-package#option-2-creating-a-custom-installation-package) or contact `cms-dqm-CoreTeam@cern.ch`.

## Will ROOT need to be re-built every time I reinstall DQMGUI?

No, if you already built ROOT, and you're reinstalling DQMGUI in the same directory, you will not have to build ROOT again, and the installation script will skip this step automatically (by checking the existence of the `thisroot.sh` file in the location `$INSTALLATION_DIR/root`, by default: `/data/srv/root/bin/thisroot.sh`).

A ROOT rebuild is required for the following cases:
- You're deploying DQMGUI with a different Python version than the one used to build ROOT the first time.
- You're deploying a new version of ROOT. 
