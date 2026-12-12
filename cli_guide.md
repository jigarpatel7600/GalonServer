# Galonserv Pro Command Line Guide (Linux, version 1.11.0)

This guide explains how to use the `galonserv-pro` command line tool on Linux. You can use it on your own computer or on a server you reach over SSH, without opening a window.

---

## Contents

1. [What you get after installing](#1-what-you-get-after-installing)
2. [Installing the package](#2-installing-the-package)
3. [Quick start on a server](#3-quick-start-on-a-server)
4. [Command reference](#4-command-reference)
5. [The `up` command in detail](#5-the-up-command-in-detail)
6. [Running Galonserv as a service (systemd)](#6-running-galonserv-as-a-service-systemd)
7. [Ports and domains](#7-ports-and-domains)
8. [Where files are stored](#8-where-files-are-stored)
9. [Environment variables](#9-environment-variables)
10. [What the command line cannot do yet](#10-what-the-command-line-cannot-do-yet)
11. [Troubleshooting](#11-troubleshooting)
12. [Notes for package builders](#12-notes-for-package-builders)

---

## 1. What you get after installing

The Linux CLI packages (`.deb` and `.rpm`) install the command line tool. Version 1.11.0 uses these file names:

- `GalonservPro-1.11.0-linux-cli-x64.deb`
- `GalonservPro-1.11.0-linux-cli-x64.rpm`

The main command is `galonserv-pro`. Run it with a command name, such as `galonserv-pro list`.

Some useful details:

- Running `galonserv-pro` with **no arguments** opens the desktop app if a graphical session exists. Otherwise, it prints the help text.
- `galonserv-pro-gui` is a shortcut that opens the desktop app.
- The command line tool and the desktop app use the **same engine** and the **same data folder**. A runtime (for example PHP) that you install from the terminal shows up in the app, and the other way round.

> **Beginner tip:** A "runtime" is a program that Galonserv installs for you, such as a web server, PHP, or a database.

---

## 2. Installing the package

### 2.1 Install on Debian or Ubuntu

```bash
sudo apt install ./GalonservPro-1.11.0-linux-cli-x64.deb
```

### 2.2 Install on Fedora, RHEL, openSUSE, or Rocky Linux

```bash
sudo dnf install ./GalonservPro-1.11.0-linux-cli-x64.rpm
```

### 2.3 Check the installed version

```bash
galonserv-pro version
```

### 2.4 Headless server note

On a server without a screen, you do **not** need a display to use the command line tool. Run `galonserv-pro help` to see which commands your installed package supports.

> **Check before you rely on the desktop app:** If your package does not include the desktop app, the `galonserv-pro gui` and `galonserv-pro-gui` commands will not work. Use the command line on servers, or install the full desktop package on a workstation.

### 2.5 Install a compiler (only for Apache or Nginx)

Linux has no official ready-made binaries for Apache or Nginx. Galonserv compiles them from source. You need a compiler once.

**Debian or Ubuntu:**

```bash
sudo apt install build-essential libssl-dev libexpat1-dev
```

**Fedora:**

```bash
sudo dnf install gcc make openssl-devel expat-devel
```

The `.deb` package installs these as "recommended" packages, so they are usually installed for you.

---

## 3. Quick start on a server

Follow these steps in order. Each line is a command you type in the terminal.

### Step 1: See what you can install

```bash
galonserv-pro catalog php
```

This shows the runtimes available for a kind. Kinds include `apache`, `nginx`, `php`, `mysql`, `mariadb`, `postgresql`, `redis`, and more.

### Step 2: Install the runtimes you need

```bash
galonserv-pro install php-8.4
galonserv-pro install nginx-1.30
galonserv-pro install mariadb
```

- You can give the **full id** (for example `php-8.4.23`) or a **short prefix** (for example `php-8.4`).
- A prefix works as long as it matches only one item.
- The first install of Apache or Nginx **compiles** the program. This can take a few minutes.
- The result is a normal install inside the Galonserv data folder. Nothing is written to `/usr` or `/etc`.

### Step 3: Check what is installed

```bash
galonserv-pro list
```

### Step 4: Create a website

```bash
galonserv-pro site create blog --php 8.4 --server nginx
```

This creates a project folder and a virtual host (a configuration that tells the web server how to serve the site).

### Step 5: Start everything in the background

```bash
galonserv-pro up --detach
```

### Step 6: Check the status

```bash
galonserv-pro status
```

### Step 7: Stop everything

```bash
galonserv-pro down
```

> **Note:** Websites get the domain `<name>.localhost` unless you pass `--domain`. For example, `blog.localhost`. See [Section 7](#7-ports-and-domains).

---

## 4. Command reference

### 4.1 Full command list

```text
galonserv-pro help
galonserv-pro version
galonserv-pro paths                                  Show the data folder in use

galonserv-pro catalog [kind]                         List installable runtimes
                                                     ("all", apache, nginx, php, mysql, ...)
galonserv-pro list                                   List installed runtimes
galonserv-pro install <id>                           Download, verify, extract (and compile when needed)
galonserv-pro uninstall <id>                         Remove an installed runtime

galonserv-pro up [id|kind ...] [--detach]            Start services
galonserv-pro down                                   Stop what `up` started
galonserv-pro status                                 Show if running and which ports answer

galonserv-pro sites                                  List websites
galonserv-pro site create <name> [--php <version|none>] [--server apache|nginx]
                                 [--template <name>] [--domain <host>] [--ssl]
galonserv-pro site delete <domain|name> [--files]

galonserv-pro port                                   Show all service ports
galonserv-pro port <name> [number]                   Show or change one port (apache, nginx, mysql, ...)
```

### 4.2 Command descriptions

| Command | Beginner explanation |
|---------|----------------------|
| `help` | Shows all commands. |
| `version` | Shows the version of the tool. |
| `paths` | Shows the folder where Galonserv stores its files. |
| `catalog [kind]` | Lists what you can install. Add a kind (such as `php`) to filter the list, or use `all`. |
| `list` | Lists what is already installed. |
| `install <id>` | Installs a runtime. Galonserv downloads it, checks it, unpacks it, and compiles it if needed. |
| `uninstall <id>` | Removes an installed runtime. |
| `up` | Starts services. See [Section 5](#5-the-up-command-in-detail). |
| `down` | Stops the services that `up` started. |
| `status` | Tells you whether services are running and which ports respond. |
| `sites` | Lists your websites. |
| `site create` | Creates a website folder and a virtual host. |
| `site delete` | Deletes a website. Add `--files` to also delete its files. |
| `port` | Shows all service ports. |
| `port <name>` | Shows the port for one service. |
| `port <name> <number>` | Changes the port for one service. |

### 4.3 Using ids and prefixes

Ids are the names you see in `catalog` and `list`. Examples:

- `php-8.4.23`
- `apache-2.4.71`

You can use a **prefix** instead of the full id:

```bash
galonserv-pro install php-8.4
```

- A prefix is enough as long as it is **unique**.
- For runtimes that are already installed, the **highest matching version** wins.

### 4.4 Options for `site create`

| Option | Meaning | Example |
|--------|---------|---------|
| `--php <version or none>` | PHP version for the site. Use `none` for a site without PHP. | `--php 8.4` |
| `--server apache` or `--server nginx` | Which web server runs the site. | `--server nginx` |
| `--template <name>` | Starts the site from a template. | `--template wordpress` |
| `--domain <host>` | The domain name for the site. | `--domain example.com` |
| `--ssl` | Turns on SSL (secure HTTPS). | `--ssl` |

Full example:

```bash
galonserv-pro site create shop --php 8.4 --server nginx --domain shop.example.com --ssl
```

> **Important:** After you create or delete a site, restart the services so the web server reads the new virtual host:
>
> ```bash
> galonserv-pro down
> galonserv-pro up --detach
> ```

### 4.5 Options for `site delete`

```bash
galonserv-pro site delete blog            # removes the site, keeps the files
galonserv-pro site delete blog --files    # removes the site and its files
```

You can give the **domain** or the **name** of the site.

### 4.6 Changing a port

```bash
galonserv-pro port                 # show all ports
galonserv-pro port nginx           # show the nginx port
galonserv-pro port nginx 80        # change the nginx port to 80
```

Ports below 1024 need extra rights. See [Section 7](#7-ports-and-domains).

### 4.7 Exit codes

Exit codes tell scripts whether a command worked.

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error |
| `2` | Unknown command |
| `3` | `status` only: Galonserv is not running |

---

## 5. The `up` command in detail

`up` is a **supervisor**. This means it:

- starts the services,
- stays in the foreground (it keeps running in your terminal),
- prints a line when one of the services stops,
- stops all services when you press **Ctrl+C** or when it receives the **SIGTERM** signal.

Because of this, `up` works well with `tmux`, `screen`, and systemd.

### 5.1 Start everything installed

```bash
galonserv-pro up
```

With no arguments, it starts every installed database, Mailpit, PHP, and the default web server. This is the same as "Start all" in the desktop app.

### 5.2 Start only some services

```bash
galonserv-pro up apache-2.4.71 php-8.4 mysql
```

- `apache-2.4.71` and `php-8.4` are specific ids.
- `mysql` is a **kind name**. It means the **highest installed version** of MySQL.

### 5.3 Run in the background

```bash
galonserv-pro up --detach
```

To stop a background run, use:

```bash
galonserv-pro down
```

### 5.4 Use an environment variable as a default list

If you run `up` with no arguments, Galonserv checks the environment variable `GALONSERV_SERVICES`. If it is set, Galonserv starts those services.

Example:

```bash
export GALONSERV_SERVICES="apache-2.4.71 php-8.4.23 mysql-9.7.4"
galonserv-pro up
```

### 5.5 Run `up` in tmux (optional)

If you want the services to keep running after you close your SSH session, use `tmux`:

```bash
tmux new -s galonserv
galonserv-pro up
```

Press **Ctrl+B**, then **D** to leave the session running. To come back later, type `tmux attach -t galonserv`.

---

## 6. Running Galonserv as a service (systemd)

systemd is the service manager on most Linux systems. It can start Galonserv when the computer boots. There are two ways to set it up.

### 6.1 Option A: Per user (no root needed)

Use this if you want Galonserv to run under your own account.

**Step 1: Create the configuration folder and list the services.**

```bash
mkdir -p ~/.config/galonserv-pro
echo 'GALONSERV_SERVICES="nginx-1.30.8 php-8.4.23 mariadb-11.8.2"' > ~/.config/galonserv-pro/env
```

**Step 2: Enable and start the service.**

```bash
systemctl --user enable --now galonserv-pro
```

**Step 3: Keep it running after you log out and start it at boot.**

```bash
sudo loginctl enable-linger "$USER"
```

**Step 4: Read the logs.**

```bash
journalctl --user -u galonserv-pro -f
```

Press **Ctrl+C** to stop reading the logs. This does not stop the service.

### 6.2 Option B: System-wide, for a given user

Use this on a server when a system service should run for a specific user. The example below uses the user `alice`.

**Step 1: Create the configuration folder and list the services.**

```bash
sudo mkdir -p /etc/galonserv-pro
echo 'GALONSERV_SERVICES="nginx-1.30.8 php-8.4.23"' | sudo tee /etc/galonserv-pro/alice.env
```

**Step 2: Enable and start the service.**

```bash
sudo systemctl enable --now galonserv-pro@alice
```

The system unit gives the service permission to use ports 80 and 443 (`CAP_NET_BIND_SERVICE`). This means the user `alice` can use these ports without being root.

---

## 7. Ports and domains

### 7.1 Default ports on Linux

| Service | Default port |
|---------|--------------|
| Apache | 8080 |
| Nginx | 8081 |
| MySQL | 3306 |
| MariaDB | 3307 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| MongoDB | 27017 |
| Mailpit web interface | 8025 |
| Mailpit SMTP (mail sending) | 1025 |

To change a port, use the `port` command:

```bash
galonserv-pro port nginx 80
```

### 7.2 Ports below 1024

Ports below 1024 are protected. You have three options:

1. **Run as root** or give the program the `cap_net_bind_service` permission.
2. **Use the systemd system unit** from [Section 6.2](#62-option-b-system-wide-for-a-given-user), which already has this permission.
3. **Keep the default port** (8080 or 8081) and place a reverse proxy or an `iptables` redirect in front of it.

### 7.3 Security on a public server

- Services listen on **all network interfaces**. This means other computers can reach them if the firewall allows it.
- Open **only the ports you need** in your firewall.
- Keep **databases bound to localhost**. This is the default, so do not change it unless you have a reason.

### 7.4 Domain names

- `*.localhost` names point to the same machine in web browsers. They are useful for testing.
- For a real domain, point the DNS record of your domain to the server, then create the site with `--domain`:

```bash
galonserv-pro site create shop --domain example.com
```

You do **not** need to edit `/etc/hosts` on the server for this.

---

## 8. Where files are stored

Galonserv keeps its files in this folder:

```text
~/.local/share/com.galleonsoft.galonserv/GalonservPro/
    runtimes/   Installed runtimes (apache, nginx, php, mysql, ...)
    projects/   Website folders
    config/     Generated httpd.conf, nginx.conf, php.ini, my.cnf, and galonserv.db
    data/       Database files
    logs/       One log file per service, plus galonserv.log
    run/        galonserv.pid and services.txt (exist while `up` is running)
```

To see the folder in use on your system, run:

```bash
galonserv-pro paths
```

### 8.1 Change the location

Set the `GALONSERV_HOME` variable:

```bash
export GALONSERV_HOME=/srv/galonserv
```

### 8.2 Portable mode

If there is a file named `portable.flag` next to the program (for example in the portable zip), Galonserv uses portable mode instead.

### 8.3 Checking a broken service

If a service starts but nothing responds, read its log file:

```bash
cat ~/.local/share/com.galleonsoft.galonserv/GalonservPro/logs/<id>.log
```

Replace `<id>` with the service id, such as `nginx-1.30.8`.

---

## 9. Environment variables

| Variable | Purpose |
|----------|---------|
| `GALONSERV_HOME` | Sets the data folder location. |
| `GALONSERV_SERVICES` | A list of services that `up` starts when you give no arguments. |
| `GALONSERV_ASSETS` | The folder that holds `assets/manifests/catalog_linux.ini`. You only need this when you move the tool out of the package. |

---

## 10. What the command line cannot do yet

The desktop app has more features than the terminal. The following are **only** in the app:

- Tunnels (ngrok, Cloudflare, and similar)
- The FTP server
- Backups
- SSL certificates
- The hosts file editor

Use the app for these tasks, or run the app once on a workstation.

**Databases:** Galonserv installs and runs the database servers, but you manage the databases with their own tools, such as `mysql` or `psql`.

---

## 11. Troubleshooting

| Message | What it means | What to do |
|---------|---------------|------------|
| `The command line tool is not part of this package build` | The package was built without the command line tool. | Reinstall the CLI package or rebuild it with `package.sh ... <cli-bundle>`. |
| `Could not find the bundled catalog` | Galonserv cannot find its catalog file. | Set the `GALONSERV_ASSETS` variable. See [Section 9](#9-environment-variables). |
| `Port 80 needs administrator rights` | Ports below 1024 are protected. | Use a port above 1023, or use the systemd system unit from [Section 6.2](#62-option-b-system-wide-for-a-given-user). |
| `Apache is distributed as source code ... make was not found` | The compiler is missing. | Install the compiler packages from [Section 2.5](#25-install-a-compiler-only-for-apache-or-nginx). |
| `Already running (pid N)` | Galonserv is already running. | Run `galonserv-pro down` first. |
| A service "started but nothing answers" | The service failed after starting. | Read the log file in `logs/<id>.log`. See [Section 8.3](#83-checking-a-broken-service). |

---

## 12. Notes for package builders

This section is for people who build the packages. You do not need it to use Galonserv.

### 12.1 Build steps

```bash
# 1. Build the desktop bundle
flutter build linux --release
# Output: build/linux/<arch>/release/bundle

# 2. Build the headless command line tool (run on the same architecture)
packaging/linux/build-cli.sh out/cli

# 3. Build the packages
packaging/linux/package.sh x64 1.11.0 build/linux/x64/release/bundle out deb,rpm out/cli/bundle
```

### 12.2 Code layout

- The command line tool and the desktop app are in the **same project**.
- The command line entry point is `lib/cli/galonserv_cli.dart`.
- It uses the same `pubspec.yaml` and the same `lib/` code, imported as `package:galonserv/...`.
- It is a **second entry point**, not a second project.

### 12.3 Important rule

Nothing the command line tool imports may import Flutter (`package:flutter` or `dart:ui`). If it does, the tool cannot run without a display.

### 12.4 AppImage

The AppImage accepts the same bundle as a sixth argument. After that, it also understands this command:

```bash
./GalonservPro.AppImage <command>
```
