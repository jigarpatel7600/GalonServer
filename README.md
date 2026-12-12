# GalonServer Pro

GalonServer Pro is a portable development environment that automates your workflow, runs
lightning-fast, and helps you maximize productivity anywhere.

Here is a features section for your README.

---------------------------------
Latest Release v1.11.0
=================================


## Linux CLI Documentation

| Guide | Description |
|-------|-------------|
| [Command Line Guide](cli_guide.md) | Install and use the `galonserv-pro` command line tool on Linux. |
| [Command Reference](cli_guide.md#4-command-reference) | Full list of commands, options, and exit codes. |
| [Running as a Service (systemd)](cli_guide.md#6-running-galonserv-as-a-service-systemd) | Start Galonserv automatically at boot. |
| [Ports and Domains](cli_guide.md#7-ports-and-domains) | Default ports, protected ports, and domain setup. |
| [Troubleshooting](cli_guide.md#11-troubleshooting) | Common error messages and how to fix them. |

## Quick Links

- [Install the CLI](cli_guide.md#2-installing-the-package)
- [Quick start on a server](cli_guide.md#3-quick-start-on-a-server)
- [Where files are stored](cli_guide.md#8-where-files-are-stored)




## ✨ Dashboard UI

<table>
  <tr>
    <td align="center">
      <img src="arts/dashboard-ui-mac.png" alt="Dashboard UI on macOS" width="400">
      <br><strong>macOS</strong>
    </td>
    <td align="center">
      <img src="arts/dashboard-ui-win.png" alt="Dashboard UI on Windows" width="400">
      <br><strong>Windows</strong>
    </td>
  </tr>
</table>

## Galonserv Pro Features

Galonserv Pro is a desktop control panel for local web development. It installs and runs servers,
languages and databases, manages your websites and HTTPS certificates, backs up your data, and
shares your local projects, all from one app.

| Area              | What you get                                                                                                                            |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Runtimes**      | Install Apache, Nginx, PHP, Node.js, Python, Go, Java, Ruby, Rust, MySQL, MariaDB, PostgreSQL, MongoDB and Redis from curated catalogs. |
| **Dashboard**     | Live CPU, memory, storage and network monitoring.                                                                                       |
| **Websites**      | Create sites from templates, edit domains, and open project folders in one click.                                                       |
| **HTTPS**         | A local certificate authority that browsers can trust, with a Test button for each site.                                                |
| **Backups**       | Scheduled zip backups of databases, websites and SSL, with automatic cleanup.                                                           |
| **Tools**         | One-click phpMyAdmin with automatic PHP version matching.                                                                               |
| **Sharing**       | Public tunnels and a built-in FTP server for your projects folder.                                                                      |
| **Email testing** | Mailpit for SMTP and POP3 testing, with PHP mail routed to it.                                                                          |
| **Interface**     | A translucent, macOS-style design with light and dark modes.                                                                            |

---

### Local Servers and Runtimes

Galonserv Pro installs the tools you need without manual downloads. Runtimes are grouped into
**Servers**, **Languages**, **Databases** and **Tools**, with filters and an "Installed only" switch
to keep the list clear.

- **Broad version support:** PHP from 5.3 to 8.6, Node.js from 12 to 26, Python from 2.7 to 3.15,
  and OpenJDK from 17 to 27.
- **Smart installs:** Downloads are verified and extracted automatically. If a download is blocked,
  you can use the **Manual** option to install from a zip you already have, even offline.
- **Set your defaults:** Choose a default web server, SQL server, and language version. The default
  goes first on your PATH in the Terminal and for Composer and project templates.
- **Service settings:** Apache, Nginx, MySQL, MariaDB, PostgreSQL, Redis and MongoDB each have a
  settings dialog for common options, plus a box for custom directives. PHP settings such as memory
  limit, upload sizes and execution time are also available.

### Websites - PHP and NodeJs, Angular etc. 

Create and run PHP sites with a single click, using built-in templates for popular frameworks.

- **Templates:** CodeIgniter 3, CodeIgniter 4 (via Composer), and Yii (via Composer). The `web/`
  folder is detected as the document root automatically.
- **Working PHP on every host:** Sites on `localhost` and `127.0.0.1` run PHP through the default
  version from your settings, so PHP files no longer display as plain text.
- **Easy editing:** Change a site's domain from the Edit dialog. Galonserv Pro checks the hostname,
  blocks duplicates, reissues the certificate and reloads the web server.
- **Open the folder:** Each site has a button that opens its folder in File Explorer, Finder or
  Files.

### HTTPS and Certificates

Galonserv Pro creates a local certificate authority and signs every site certificate with it, so
local HTTPS sites can be trusted by browsers.

- **Trust in one click:** The **Trust on this computer** button installs the authority on Windows,
  macOS or Linux (Chrome). It also runs automatically when you create or edit an HTTPS site.
- **Test each site:** The SSL page checks whether HTTPS responds and whether the certificate is
  trusted.
- **Automatic renewal:** Older certificates are regenerated without manual work.
- **Works without extra tools:** It uses mkcert if you have it and OpenSSL otherwise, and writes its
  own OpenSSL configuration, so it doesn't depend on files already present on your machine.

### Dashboard

The dashboard shows what your machine is doing, updating about every 1.5 seconds while open.

- **CPU:** A load gauge and a usage history chart.
- **Memory and storage:** Live gauges that turn amber and then red as usage climbs.
- **Network:** Download and upload speeds with a chart.

On Windows, figures come from native system calls. On macOS and Linux, they come from standard
system tools. Any value that can't be read shows "n/a" instead of a misleading number.

### Backups

Protect your work with scheduled backups saved as zip files.

- **Full coverage:** Back up one database or all of them (MySQL, MariaDB, MongoDB and PostgreSQL),
  plus websites and SSL.
- **One file per database:** An "all databases" backup produces a separate `<database>.sql` file for
  each user database, so you can restore a single database without unpacking everything.
- **Restore-ready dumps:** MySQL files include `CREATE DATABASE` and `USE`, and PostgreSQL files use
  `--create`, so each file restores on its own.
- **Set it and forget it:** Choose a folder, then run backups manually or on a daily, weekly or
  monthly schedule. Old backups are cleaned up automatically, and only zips created by Galonserv Pro
  are deleted.

### Multiple Phpmyadmin and Database

Galonserv Pro offers three phpMyAdmin versions, so you can match your PHP version.

- **5.2.3 (recommended):** Requires PHP 7.2 or newer.
- **4.9.11:** Works with PHP 5.5 to 7.4.
- **6.0 snapshot:** Requires PHP 8.2 or newer.

Click **Open** and Galonserv Pro picks a compatible installed PHP, preferring your default, then
points `phpmyadmin.localhost` at that version. If no suitable PHP is installed, it tells you which
one to install.

### Tunnels, FTP and Email Testing

Share and test your projects without leaving the app.

- **Public tunnels:** Expose local sites through ngrok, Cloudflare, Pinggy or LocalTunnel, with
  buttons to copy or open the public URL.
- **FTP server:** A built-in FTP server for your projects folder. It listens on localhost by
  default.
- **Mailpit:** Catch outgoing email with SMTP and POP3 servers, a web inbox and an SMTP relay. Turn
  on the switch to send PHP `mail()` to Mailpit. IMAP is not supported, and the page says so.

### Interface

Galonserv Pro's redesigned interface is built around a translucent, macOS-style look.

- **Organised sidebar:** Pages are grouped into **Develop**, **Connect** and **System**. The sidebar
  collapses to icons on narrow windows.
- **Glass design:** Frosted cards, system-blue accents, a soft colour backdrop, and new buttons,
  inputs and dialogs.
- **Light and dark modes:** The same theme applies to every page on every platform.
- **About page:** Shows the version, platform, architecture, mode and file paths, with a **Copy
  details** button for bug reports.

### Settings

- **Start on boot:** Launches at login using the Startup folder on Windows, a LaunchAgent on macOS,
  or an autostart file on Linux.
- **Start services on launch:** Option to start all services when the app opens.
- **Android:** The Android catalog is experimental. Most server software needs Termux, so it's not a
  full replacement for the desktop versions.

  
