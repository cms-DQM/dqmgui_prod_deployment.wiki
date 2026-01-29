These instructions are a combination of the official CERN docs, [here](https://clouddocs.web.cern.ch/) (which will probably be more up-to-date), augmented with instructions for DQMGUI. Make sure you check the official CERN OpenStack documentation as well.

If you already have a Cloud Infrastructure subscription for your CERN account, skip to [Step 3](#3-create-an-openstack-virtual-machine).

# 1. Enable your Cloud Infrastructure subscription.

Click [here](https://resources.web.cern.ch/resources/Manage/ListServices.aspx) and enable the `Cloud Infrastructure` service:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/be7a68ca-fda7-4ba5-b33d-692cc11bdac7)

# 2. Create an SSH key-pair and upload it to OpenStack

Instructions [here](https://clouddocs.web.cern.ch/tutorial/create_your_openstack_profile.html#create-your-openstack-keypair).

# 3. Create an OpenStack Virtual Machine

Go to [CERN's OpenStack](https://openstack.cern.ch/).

Make sure you're under your personal project:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/0a32ce59-cafa-4670-83af-f9fa3a4629ef)

Go to `Project`->`Compute`->`Instances`:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/5f09dfed-f991-46ae-8849-6e9f04985c7f)

Click on `Launch Instance`:

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/10e3f112-222f-496a-aa86-8f1a01bed8eb)

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/5a0c93ed-7923-437a-b195-303b1737a641)

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/728be1b5-64c4-4efc-b596-f8e951f1e809)

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/e52581f9-8273-4f8c-bf9e-c3203dc57bd9)

![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/bc3aa2ad-efa4-4e69-90c4-e52265b9d27d)

Create the instance:
![image](https://github.com/cms-DQM/dqmgui_prod_deployment/assets/8612771/73f2f2f2-5280-4a56-aaa1-140b4056eec3)

# 4. Wait for the machine to be accessible

It takes some time for the machine to start up and be accessible through `ssh`.

# 5. Connect via `ssh` into the machine.

```bash
ssh root@<your VM name>.cern.ch
```

> [!TIP]
> You will need to either be inside CERN network, or to tunnel through `lxtunnel.cern.ch` with `ssh`'s `-J` flag.
> For example, from outside CERN:
>
> ```bash
> ssh -J <cern-username>@lxtunnel.cern.ch root@<your VM name>.cern.ch
> ```
>
> Replace `<your VM name>` with the name of the Virtual Machine that you created, e.g. `dev-vm`.

# 6. Install the required packages.

Run:

```bash
sudo yum install -y $(curl -L https://raw.githubusercontent.com/cms-DQM/dqmgui_prod_deployment/main/os_packages.txt)
sudo alternatives --set python3 /usr/bin/python3.8
```

# 7. Create the necessary directories, users and permissions

```bash
adduser dqm
sudo mkdir -p /data/srv
sudo chown -R dqm /data/srv


# If deploying an `online` flavor, create the following directories as well:
sudo mkdir -p /dqmdata/dqm
sudo chown -R dqm /dqmdata

# Change to the dqm user for the rest of the guide
sudo su dqm
```


>>> [!NOTE]
The rest of the steps of the guide should be run as user `dqm`. 
>>>

# 8. Get an installation package

Download the installation package you would like to deploy from [here](https://github.com/cms-DQM/dqmgui_prod_deployment/releases).

> [!TIP]
> It's preferable to get the latest release for python3.8

For example, for version [python_3.8_deployment_HG2402b_dqmgui_10.0.1_root_v6-28-10](https://github.com/cms-DQM/dqmgui_prod_deployment/releases/tag/python_3.8_deployment_HG2402b_dqmgui_10.0.1_root_v6-28-10):

```bash
cd ~
curl -L https://github.com/cms-DQM/dqmgui_prod_deployment/releases/download/python_3.8_deployment_HG2402b_dqmgui_10.0.1_root_v6-28-10/dqmgui_python_3.8_deployment_HG2402b_dqmgui_10.0.1_root_v6-28-10.tar.gz -O
```

> [!NOTE]
> For advanced users, you can build your own custom package by following the instructions [here](./Acquiring-an-installation-package#advanced-option-2-creating-a-custom-installation-package)

# 9. Start the deployment (`dev` flavor)

> [!NOTE]
> In order for the URL shortening functionality to work, make sure you have an `.env` file in the directory where you're running the following commands from (e.g. in your home directory).
> The `.env` file should contain the following two environment variables: `CERN_SSO_CLIENT_ID` and `CERN_SSO_CLIENT_SECRET`. Those values can be acquired by [creating an application registration.](./Creating-an-application-registration.md).
> The `.env` file should look like this:
>
> ```bash
> CERN_SSO_CLIENT_SECRET=<client id>
> CERN_SSO_CLIENT_SECRET=<client secret>
> ```

```bash
mkdir -p dqmgui_deployment
tar -xf dqmgui_python_3.8_deployment_HG2402b_dqmgui_10.0.1_root_v6-28-10.tar.gz -C dqmgui_deployment

# Start the deployment script, it will take some time to finish
./dqmgui_deployment/deploy_dqmgui.sh

# Start all the services
/data/srv/current/config/dqmgui/manage -f dev start "I did read documentation"
```

> [!TIP]
> You can specify a different flavor of the DQMGUI if needed, e.g. `online`.

> [!TIP]
> The deployment will take a long time, the first time you run it, due to having to build ROOT. For 2 CPU cores and 4GB RAM, it might take up to 1.5 hours.

# 10. Open the VM's firewall ports

If you're still user `dqm`, change back to the `root` user:

```bash
logout
```

and run:

```bash
firewall-cmd --list-all-zones
firewall-cmd --zone=public --add-port=8060/tcp # For the dev flavor
firewall-cmd --zone=public --add-port=8070/tcp # For the online-dev flavor
firewall-cmd --zone=public --add-port=8080/tcp # For the offline flavor
firewall-cmd --zone=public --add-port=8081/tcp # For the relval flavor

```

# 11. Access the DQMGUI

The DQMGUI should now be available at `http://<your VM name>.cern.ch:8060/dqm/dev`.

> [!TIP]
> If you started the `online` flavor, use port `8070` instead.

> [!TIP]
> If you are outside of CERN's network, you will need to forward the VM's port to your computer. This can
> be done either:
>
> - By using `ssh`: `ssh -L 8060:root@<your VM name>.cern.ch:8060 -J <cern-username>@lxtunnel.cern.ch root@<your VM name>.cern.ch`, or
> - From within your browser, look for "Proxy" in the settings.
