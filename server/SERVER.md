# Server

Resources for serverside setup are going to be located in this folder.

## Email Daemon

Enter a destination email and a threshold in days for notification.

A `.env` file will be necessary to complete the reads from the SQL table. The `.env` will need to be structured like this:

```shell
DATABASE="active_status"
USER="read_only"
PASSWORD="{read only user's password}"
HOST="{IP address for PostgreSQL server}"
PORT=5432
```

**Place the `.env` in the same directory as the executable unless otherwise prompted.**

SMTP server credentials are necessary to the performance of the daemon, so they will be entered when the GUI is launched -- do this by doubleclicking on the exe (the GUI will also launch via the command line and if a config file doesn't exist).

Launch a database scan with the settings specified in the config file with:

```powershell
python.exe .\server_daemon.py --db_check
```

Or similarly with the compiled executable.

The daemon expects explicit TLS, so a TLS port should be specified for the SMTP server. It is recommended to set up 2FA or MFA on whichever SMTP account is used, given the method of credential storage (this can be improved in the future).

## Installation

### Windows

In order for the email daemon to function properly, a PostgreSQL server will need to be set up to store client transmission data. Client daemons periodically send a heartbeat to the SQL server with their activation countdown and the email daemon will read from there daily, at the predetermined schedule, to send out an email via the set SMTP server.

PostgreSQL can be [downloaded from their page here](https://www.postgresql.org/download/).

**Powershell setup script to come**

### Fedora

It is strongly recommended to use Fedora with a desktop environment (DE) for the following. While the script doesn't require a DE after setting up the SMTP server settings, future edits are made far easier by having the GUI. Active Status has been tested and works for Fedora versions 44 and 45.

```bash
#Set up SQL
sudo chmod +x ./fedora/setup-sql/fedora.sh
./fedora/setup-sql/fedora.sh
```

The database name is set to `active_status` in the above script. Passwords are set for all three necessary users as well, but *they are weak passwords and should be changed* (see the SQL tips below). It is recommended to do this automatically, previous to dispersing the `.env` files.

```bash
#Set up the email daemon server
sudo chmod +x ./fedora/install-email-serv/install-email-serv.sh
./fedora/install-email-serv/install-email-serv.sh
```

The server email daemon doesn't necessarily need to be on the same machine (it can even run on a Windows machine if preferred) to give users the flexibility to centralize their SQL setup. If running both the email daemon and the SQL server on the same machine, the localhost address may not work for the `.env` file -- switch it to the LAN-accessible address of the machine instead.

The installation script will set up a cronjob for email blasts. Confirm it set up properly with:

```bash
crontab -e
```

The crontab editor will open. Add the following job all the way at the bottom:

```bash
0 17 * * * cd {/absolute/path/to/folder/for/dist} && ./active-status-daemon --db_check  >> /home/{current-user}/active-status-cron.log 2>&1
```

If any errors are thrown when performing a cronjob, check the `active-status-cron.log` file.

<details>

<summary>Tips for the Active Status SQL Table</summary>

#### Check the heartbeats for the current day

```bash
sudo -u postgres psql -d active_status 
```

Then from the SQL shell:

```SQL
SELECT * FROM servers WHERE date = CURRENT_DATE;
```

#### Change user passwords

```bash
sudo -u postgres psql -d active_status
```

Then from the SQL shell:

```SQL
--List all users
\du

--Change default passwords
\password {username}
```

When changing the default passwords, do the above for read_only, write_only, and as_admin.

</details>

## Compile

The file `active-status-daemon.spec` is used to properly link the dlls required by the `psycopg2` library.

```powershell
pyinstaller.exe active-status-daemon.spec
```

If compiling for a Fedora system, first install the following development libraries to properly build the `psycopg2` library from source:

```bash
sudo dnf install libpq-devel python3-devel gcc
pyinstaller active-status-daemon.spec
```

Test an email by running the script once to set up SMTP, then running again with the --db_check flag:

```bash
sudo ./active-status-daemon
sudo ./active-status-daemon --db_check
```
