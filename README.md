# futur-tech-synology-autoblock

Loads public IP blocklists into the auto-block database of a Synology NAS (`/etc/synoautoblock.db`).

## Should I install it?

**Only on a NAS that can be reached from the internet.**

- **LAN-only NAS:** do not install it.
- **Site with pfSense:** do not install it. Put the same lists in pfBlockerNG instead.

## What it does

On each run, the script:

1. Downloads the lists set in the config file and adds your own extra IPs.
2. Renews the expiry of listed IPs that are already blocked.
3. Deletes expired blocks and shrinks the database (`VACUUM`).
4. Blocks the new IPs.
5. Logs a warning if the database is over 20 MB or has more than 200,000 rows.

A block expires after 3 times `Update_Freq` plus 10 minutes, unless a later run renews it.

Permanent blocks and the allow list are never changed. Temporary blocks made by DSM itself look the same as
the script's own: they are renewed if the IP is on a list, and deleted once they have expired.

Log file: `/var/log/futur-tech-synology-autoblock.log`

## Install

Git is required. As root:

    mkdir -p /usr/local/src && cd /usr/local/src
    git clone https://github.com/Futur-Tech/futur-tech-synology-autoblock.git
    cd futur-tech-synology-autoblock
    ./deploy.sh

Then create a scheduled task that runs as root, at the same interval as `Update_Freq`:

    /usr/local/bin/futur-tech-synology-autoblock/autoblocksynology.sh

- **DSM:** use Control Panel > Task Scheduler.
- **SRM (router):** the script still has a router mode, but it has not been tested on a router. `deploy.sh` and the
  logger need bash.

To remove every non-permanent block first (including those made by DSM itself) and then reload the lists, run the
script with the `reset` argument.

## Update

    cd /usr/local/src/futur-tech-synology-autoblock
    ./deploy-update.sh -b main

**New config defaults only apply to fresh installs.** An update keeps the values already set on the NAS. To use the new
defaults there, edit the config file by hand.

## Config

File: `/usr/local/etc/autoblocksynology.conf`

| Option | Default | Meaning |
| --- | --- | --- |
| `Update_Freq` | `6` | Hours between two runs. It sets how long blocks last. It does not schedule the task. |
| `List_Urls` | blocklist.de, cinsarmy, nidhogg | List URLs, separated by spaces. Only the hosts `lists.blocklist.de`, `cinsarmy.com`, `raw.githubusercontent.com` and `blocklist.greensnow.co` are supported. |
| `BlocklistDE_choice` | `ssh bruteforcelogin strongips` | Which blocklist.de lists to load, separated by spaces. The choices are in the config file. |

Extra IPs to block go in `/usr/local/etc/autoblocksynology-extra-ip.txt`, one per line.

## Credits

Based on a tutorial by Superthx on [NAS-Forum](https://www.nas-forum.com), with thanks to PPJP.
