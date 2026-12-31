Simple OpenNMS/Minion Environment using Vagrant
====

This lab starts two VMs, one with OpenNMS and PostgreSQL, and another with Minion. This is meant for VMs based on ARM architecture.

Both VMs are based on Rocky Linux 9 and use OpenJDK 21, but this can be changed.

For simplicity, it is using ActiveMQ as the broker solution for Sink and RPC communication.

| VM        | Hostname       | IP                | CPU | Memory | Runs                                    |
|-----------|----------------|-------------------|-----|--------|-----------------------------------------|
| `opennms` | `onms.local`   | `192.168.205.100` | 2   | 4 GB   | OpenNMS Horizon, PostgreSQL 16, ActiveMQ |
| `minion`  | `minion.local` | `192.168.205.101` | 1   | 2 GB   | OpenNMS Minion                          |

> **For lab use only.** The VMs use default passwords, PostgreSQL trusts local connections, and JMX has no authentication. Don't expose them to an untrusted network.

## Requirements

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (7.1 or later on Apple Silicon)
* [Vagrant](https://developer.hashicorp.com/vagrant/install)
* About 6 GB of free memory to run both VMs, or 4 GB for OpenNMS alone
* Internet access, to download the base box and packages
* Have a network in VirtualBox using 192.168.205.0/24. If you want to use another one, make sure to update the IP addresses in the `Vagrantfile` file. On macOS with VirtualBox 7 or later, the `Vagrantfile` creates this network for you.

## Quick start

```bash
git clone https://github.com/garcia-sr/onms_vagrant.git
cd onms_vagrant
vagrant up
```

The first run takes a while because it downloads the box and installs everything. When it finishes, give OpenNMS a few minutes to start, then [log in to the web UI](#log-in-to-the-web-ui).

## Commands

Run these from the project directory. Most accept a VM name (`opennms` or `minion`); without one, they apply to both.

### Start

```bash
vagrant up            # both VMs
vagrant up opennms    # only OpenNMS
vagrant up minion     # only Minion (needs OpenNMS running to connect)
```

### Check status

```bash
vagrant status
```

### Access OpenNMS

```bash
vagrant ssh opennms
```

### Access Minion

```bash
vagrant ssh minion
```

### Run a single command without logging in

```bash
vagrant ssh opennms -c "sudo systemctl status opennms --no-pager"
```

### Restart VMs

```bash
vagrant reload
```

This also applies CPU and memory changes made in the `Vagrantfile`.

### Re-run the setup scripts

```bash
vagrant provision
```

Useful if the first `vagrant up` was interrupted. Rocky Linux packages are updated, but OpenNMS and Minion stay on their installed version.

### Stop VMs

```bash
vagrant halt
```

Your data is kept. Run `vagrant up` to start again.

### Terminate Lab

```bash
vagrant destroy -f
```

The above will remove the VMs from your system, including all of their data. To rebuild only one VM:

```bash
vagrant destroy -f minion && vagrant up minion
```

## Configuration

Settings are in the `opennms_cfg` and `minion_cfg` blocks at the top of the `Vagrantfile`.

| Setting         | Default            | Notes                                                               |
|-----------------|--------------------|---------------------------------------------------------------------|
| `:ip`           | see table above    | See [Use a different network](#use-a-different-network)             |
| `:mem`, `:cpu`  | see table above    | Memory is in MB. OpenNMS gets half of its VM's memory as Java heap  |
| `:timezone`     | `America/New_York` | Any name from `/usr/share/zoneinfo`                                 |
| `:rocky`        | `9`                | `9` or `10`                                                         |
| `:java`         | `21`               | `17` or `21`. Horizon 36 requires `21`                              |
| `:repo`         | `stable`           | OpenNMS package repository                                          |
| `:version`      | `-latest-`         | `-latest-` or a version such as `36.0.6`. Normally the same for both VMs |
| `:postgres`     | `16`               | OpenNMS VM only. Horizon 36 supports 14 to 18                       |
| `:location`     | `wherever`         | Minion VM only. The monitoring location the Minion reports          |

Set these before the first `vagrant up`. On an existing VM, `:mem` and `:cpu` only need `vagrant reload`; for most other settings, destroy and recreate the VM.

## How-to

The screenshots are from Horizon 36.0.6. Other versions may look slightly different.

### Log in to the web UI

Open <http://192.168.205.100:8980/opennms> and log in with `admin` / `admin`.

![OpenNMS login page](docs/images/login.png)

OpenNMS then asks you to change the default password. Choose **Skip** for now: the Minion uses this account too, so changing it here disconnects the Minion. To change it safely, see [Change the admin password without breaking the Minion](#change-the-admin-password-without-breaking-the-minion).

![Prompt to change the default admin password, with a Skip button](docs/images/change-password-prompt.png)

### Check that OpenNMS is running

```bash
vagrant ssh opennms -c "sudo /opt/opennms/bin/opennms -v status"
```

Every service should be listed as `running`. You can also check the REST API from your computer:

```bash
curl -u admin:admin http://192.168.205.100:8980/opennms/rest/info
```

### Check that the Minion is connected

In the web UI, go to **Distributed Monitoring > Manage Minions**. The Minion should be listed with the status `up` and the same version as OpenNMS.

![Manage Minions page showing minion.local with status up](docs/images/manage-minions.png)

For a more detailed check, log in to the Minion and open its Karaf shell (password `admin`):

```bash
vagrant ssh minion
ssh -p 8201 admin@localhost
```

At the Karaf prompt, run:

```
opennms:health-check
```

A healthy Minion ends with `Everything is awesome`. If not, see [Troubleshooting](#troubleshooting).

`Echo RPC (passive)` can show `Unknown` or `Failure` when OpenNMS hasn't polled the Minion recently, such as just after a restart. If it's the only failing line, wait a few minutes and try again.

### Add a node

OpenNMS adds itself (`localhost`) and the Minion (`minion.local`) automatically. To add another device:

1. Go to **Manage Inventory > Provisioning Requisitions**, select **Add Requisition**, and give it a name such as `Lab`. A requisition is a group of nodes.
2. Select **Quick Add Node**.
3. Choose your requisition, then enter the device's IP address, a label, and its SNMP community string.
4. Submit the form. The node appears under **Inventory > Nodes** after it has been scanned.

![Quick-Add Node form with an example IP address and label](docs/images/quick-add-node.png)

### Send a test SNMP trap through the Minion

The Minion listens for SNMP traps on UDP port 162 and syslog on UDP port 514. Send it a trap from the OpenNMS VM:

```bash
vagrant ssh opennms -c "snmptrap -v2c -c public 192.168.205.101 '' .1.3.6.1.6.3.1.1.5.1"
```

A few seconds later, a `coldStart` event appears under **Monitoring > Events**.

![Event details for the coldStart trap](docs/images/trap-event.png)

### Change the Minion's location

If the Minion doesn't exist yet, just edit `:location` in `minion_cfg` before running `vagrant up`. For an existing Minion:

1. Edit `:location` in `minion_cfg`, then apply it:

   ```bash
   vagrant provision minion
   vagrant ssh minion -c "sudo systemctl restart minion"
   ```

2. OpenNMS keeps the Minion's node in its old location, so update that too. Replace `NEW_LOCATION` with the same value:

   ```bash
   curl -u admin:admin -X PUT -d "location=NEW_LOCATION" http://192.168.205.100:8980/opennms/rest/requisitions/Minions/nodes/minion.local
   curl -u admin:admin -X PUT http://192.168.205.100:8980/opennms/rest/requisitions/Minions/import
   ```

The Minion may show as `down` for several minutes, until OpenNMS polls it again.

### Change the admin password without breaking the Minion

The Minion logs in as `admin` / `admin` by default, so it loses its connection if you change that password. Give it its own account first:

1. In the web UI, go to **User Management > Manage Users**, add a user named `minion`, and assign it the `ROLE_MINION` role.

   ![New User form with the user ID minion](docs/images/add-minion-user.png)

2. In the Minion's Karaf shell, store the credentials:

   ```
   opennms:scv-set opennms.http minion YOUR_PASSWORD
   opennms:scv-set opennms.broker minion YOUR_PASSWORD
   ```

3. Restart the Minion with `sudo systemctl restart minion` and check that it's still connected.
4. Change the `admin` password.

### Install a specific OpenNMS version

Set `:version` in both `opennms_cfg` and `minion_cfg` to a release from the [OpenNMS vault](https://vault.opennms.com/horizon/), for example:

```ruby
:version  => "36.0.6",
```

With `-latest-`, the scripts use the regular OpenNMS repository, which only carries the newest release. With any other value, they also add the vault repository for that version. Downloads from the vault can be slow. Check that `:java` and `:postgres` suit the version you choose.

Then recreate the lab. This deletes its data:

```bash
vagrant destroy -f && vagrant up
```

The two VMs can run different versions, which is useful for troubleshooting, but matching versions are recommended.

To add a Minion to an OpenNMS VM you already have, set only the Minion's `:version` to match it and run `vagrant up minion`.

### Save and restore a snapshot

Take a snapshot before experimenting so you can go back without reinstalling:

```bash
vagrant snapshot save fresh-install
vagrant snapshot restore fresh-install
vagrant snapshot list
```

### Use a different network

1. Change `:ip` in both `opennms_cfg` and `minion_cfg`. Stay within `192.168.x.x`, because `bootstrap-opennms.sh` looks for an address in that range.
2. Replace `192.168.205.0/24` in `bootstrap-common.sh` so SNMP accepts requests from the new network.
3. Recreate the lab with `vagrant destroy -f && vagrant up`.

### Find the logs

| What           | Where                                                    |
|----------------|----------------------------------------------------------|
| OpenNMS        | `/opt/opennms/logs/` (start with `manager.log`)          |
| Minion         | `/var/log/minion/minion.log`                             |
| Service output | `sudo journalctl -u opennms` or `sudo journalctl -u minion` |

## Troubleshooting

**The web UI doesn't load.** OpenNMS can take several minutes to start. Check it with the status command above, then look in `/opt/opennms/logs/`.

**The Minion shows as `down` after a rebuild or restart.** After a longer outage, OpenNMS only checks every 5 minutes, so wait for the next check. If it stays down, make sure its node has the [same location](#change-the-minions-location) as the Minion.

**The Minion doesn't appear in OpenNMS.** Give it a minute or two after it starts, then check `/var/log/minion/minion.log`. VMs built with an older version of this project have two known problems:

* The OpenNMS VM's firewall blocks the message broker. Open the port:

  ```bash
  vagrant ssh opennms -c "sudo firewall-cmd --permanent --add-port=61616/tcp && sudo firewall-cmd --reload"
  ```

* The log contains `No matching features for hawtio-offline`. Rebuild the Minion with `vagrant destroy -f minion && vagrant up minion`.

**`vmnet_start_interface returned 1001` on macOS.** The VirtualBox network has an invalid address range. The `Vagrantfile` repairs this on `vagrant up` and `vagrant reload`, so make sure you have the latest version of this project.

**`vagrant up` failed partway through.** Run `vagrant provision` to retry. If that doesn't help, destroy and recreate the VM.

## Project files

| File                   | Purpose                                                  |
|------------------------|----------------------------------------------------------|
| `Vagrantfile`          | VM definitions and settings                              |
| `bootstrap-common.sh`  | Base packages, Java, timezone, and SNMP for both VMs     |
| `bootstrap-opennms.sh` | PostgreSQL and OpenNMS                                   |
| `bootstrap-minion.sh`  | Minion                                                   |

## More information

* [OpenNMS Horizon documentation](https://docs.opennms.com/horizon/latest/)
* [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs)

## Credits

Originally written by Alejandro Galue. Updated and maintained by Sergio Garcia.
