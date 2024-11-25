The following is a mirror of [a Slack post](https://magmacore.slack.com/archives/C01Q1T14YJ2/p1732189582525479) by Tapas Mishra on Nov 25 2024. 

* A similar wiki page is [Deploying the 1.8 Orchestrator](https://github.com/magma/magma/wiki/Deploying-the-v1.8-Orchestrator). 

> Jim Blakely posted this relevant comment: 

> This is, of course, for deployment of the non-containerized version. That is good but we should have similar for (and encourage the use of) the containerized version. I have a proposal in for putting the deployment docs and recipes into the magma-deployer project. https://github.com/magma/magma/issues/15575

# Magma 1.9.0 AGW Deployment on Ubuntu 20.04

## Prerequisites

Ensure you have Ubuntu 20.04 installed.

You need root access to the system.

## Steps to Deploy Magma AGW

1. Switch to the Root User

`sudo su -`

2.  Download the Installation Script

`wget https://raw.githubusercontent.com/magma/magma/refs/heads/v1.9/lte/gateway/deploy/agw_install_ubuntu.sh`

3. Add Execution Permission to the Script

`chmod +x agw_install_ubuntu.sh`

4. Modify the Script

`Edit the script at lines 115-116 to match your eth1 IP information.`

5. Execute the Script to Start the Deployment

`./agw_install_ubuntu.sh`

6. System Reboot

The system will reboot after a few minutes. Log in again after the reboot. The deployment process may take 5-10 minutes or longer, depending on your internet speed.

7. Monitor the Deployment Process

To see the deployment process, run:
`journalctl -fu agw_installation`

8. Final Reboot and Check Magmad Status

The system will reboot automatically again. After logging in, check the status of the Magmad process: bash service 'magma@*' status
