---
title: Proxmox VE
description: Access your Proxmox VE instance in Home Assistant.
ha_category:
  - Binary sensor
ha_release: 0.103
ha_iot_class: Local Polling
ha_codeowners:
  - '@jhollowe'
  - '@Corbeno'
ha_domain: proxmoxve
ha_platforms:
  - binary_sensor
ha_integration_type: hub
ha_config_flow: true
ha_quality_scale: bronze
---

[Proxmox VE](https://www.proxmox.com/en/) is an open-source server virtualization environment. This integration allows you to poll various data from your Proxmox VE instance, including the status of virtual machines (VMs) and LXC containers.

{% include integrations/config_flow.md %}

## Configuration

During setup, you will need to provide:

- **Host**: The IP address or hostname of your Proxmox VE server
- **Port**: The port number (default: 8006)
- **Username**: Your Proxmox VE username (without the realm suffix)
- **Password**: Your Proxmox VE password
- **Realm**: The authentication realm (default: pam, use pve for Proxmox VE authentication server)
- **Verify SSL**: Whether to verify SSL certificates (disable for self-signed certificates)

After entering your credentials, you will be presented with a list of available virtual machines and containers from all nodes. Select the ones you want to monitor.

### Changing monitored VMs and containers

To add or remove monitored VMs and containers after initial setup:

1. Go to **Settings** > **Devices & services**
2. Find the **Proxmox VE** integration and select **Configure**
3. Select or deselect the VMs and containers you want to monitor
4. Select **Submit**

## Binary sensor

The integration automatically creates a binary sensor for each tracked virtual machine or container. The binary sensor is **on** when the VM or container is running, and **off** otherwise.

The created sensors follow the naming pattern `binary_sensor.<vm_or_container_name>_running`.

## Proxmox VE permissions

To retrieve the status of VMs and containers, the user used to connect must minimally have the `VM.Audit` privilege. Below is a guide to configure a new user with the minimum required permissions.

### Create Home Assistant group

Before creating the user, create a group for the user. Privileges can be applied to either groups or roles.

1. Select **Datacenter**
2. Open **Permissions** and select **Groups**
3. Select the **Create** button above all the existing groups
4. Name the new group (for example, `HomeAssistant`)
5. Select **Create**

### Add group permissions to all assets

For the group to access the VMs, grant it the auditor role:

1. Select **Datacenter**
2. Select **Permissions**
3. Open **Add** and select **Group Permission**
4. Select `/` for the path
5. Select your Home Assistant group (`HomeAssistant`)
6. Select the Auditor role (`PVEAuditor`)
7. Make sure **Propagate** is checked

### Create Home Assistant user

Creating a dedicated user for Home Assistant, limited to only the access just created, is the most secure method. These instructions use the `pve` realm for the user. This allows a connection but ensures that the user is not authenticated for SSH connections.

{% important %}
When using the `pve` realm, the Home Assistant user you create does not need to exist on the Linux system.
{% endimportant %}

1. Select **Datacenter**
2. Open **Permissions** and select **Users**
3. Select **Add**
4. Enter a username (for example, `hass`)
5. Set the realm to **Proxmox VE authentication server**
6. Enter a secure password
7. Select the group created earlier (`HomeAssistant`) to grant access to Proxmox
8. Ensure **Enabled** is checked and **Expire** is set to **never**
9. Select **Add**

When configuring the integration in Home Assistant, use `hass` for the username, your chosen password, and set the realm to `pve`.

## Removing the integration

This integration follows standard integration removal. No extra steps are required.

{% include integrations/remove_device_service.md %}
