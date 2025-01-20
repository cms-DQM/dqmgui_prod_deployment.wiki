> [!NOTE]
> This section is for DQM repository maintainers only

This page describes how to create a new [release](https://github.com/cms-DQM/dqmgui_prod_deployment/releases) for the [Legacy] DQMGUI installation package. 

First, decide which versions of the following packages you would like to include in the installation:
* [`dmwm/deployment`](https://github.com/dmwm/deployment/tags) This is where the DQMGUI layouts are. You will probably need the latest tag. Example: `HG2401b`
* [DQMGUI](https://github.com/cms-DQM/dqmgui_prod/releases) This is the actual DQMGUI source code. You will also probably need the latest release. Example: `10.0.0`
* [ROOT](https://github.com/root-project/root/tags). As of writing (2024/02), version `v6-28-10` is working fine. Any `v6-28-X` version should also work.

Then check that the installation package you want to create does not already exist in the [releases](https://github.com/cms-DQM/dqmgui_prod_deployment/releases) page. All releases are named with the following convention: 

python\_`Python version`\_deployment\_`DMWM_GIT_TAG`\_dqmgui\_`DQMGUI_GIT_TAG`\_root\_`ROOT_GIT_TAG`. 

> [!TIP]
> Python version is not currently configurable. Installation packages are generated only for both python 3.6 and 3.8.

If the exact version does not exist:
1. Go to [Actions secrets and variables](https://github.com/cms-DQM/dqmgui_prod_deployment/settings/variables/actions).
2. Edit the `Repository variables` to reflect the versions of the packages you noted before. For example, if you want to use DQMGUI [`10.0.0`](https://github.com/cms-DQM/dqmgui_prod/releases/tag/10.0.0), change `DQMGUI_GIT_TAG` to `10.0.0`.
3. Trigger the `build_installation_package` action [here](https://github.com/cms-DQM/dqmgui_prod_deployment/actions/workflows/build_installation_package.yaml): 
   1. Click the topmost row of the "workflow runs" table:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/48bfac10-e6e1-40df-9fed-74223a99eca9)
   
   2. In the new page that opens, click `Re-run all jobs`:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/4f61978e-3b0d-4d54-a672-30de47791f37)

4. After ~2minutes, the new release will be found in the [releases page](https://github.com/cms-DQM/dqmgui_prod_deployment/releases).

> [!NOTE]
> If the `Re-run all jobs` button is not available, go to the [`Labels` page](https://github.com/cms-DQM/dqmgui_prod_deployment/labels) and create a new one. This will also trigger the workflow to create the deployment package.