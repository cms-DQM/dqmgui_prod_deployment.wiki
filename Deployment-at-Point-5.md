TODO

# 1. Download an installation package

From a computer outside P5, download an installation package from the [`Releases` page](https://github.com/cms-DQM/dqmgui_prod_deployment/releases).

Each of the releases contains an installation package under `Assets` (look for the `deployment...tar.gz` file). Select the release that you prefer, and download it to a machine which can access GitHub (e.g. your personal machine you're reading this page from!).

You can also download the release with `curl`, e.g. for [this release](https://github.com/cms-DQM/dqmgui_prod_deployment/releases/tag/deployment_debug_dqmgui_python3_backup_root_v6-28-10):

```bash
curl -L https://github.com/cms-DQM/dqmgui_prod_deployment/releases/download/deployment_debug_dqmgui_python3_backup_root_v6-28-10/dqmgui_installation_package.tar.gz --output /tmp/dqmgui_installation_package.tar.gz
```