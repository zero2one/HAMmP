# Management

The HAMmP repository comes with a bash menu to manage the different service of
the HAMmP setup.

The script is located at `/Volumes/webdev/www/_apache/bin/hammp`. The 
`/Volumes/webdev/www/_apache/bin` directory is added to the bash `$PATH`
variable (see [Apache installation](./Apache.md)).

We can open the CLI menu from anywhere in the terminal:

```bash
hammp
```

The menu contains items to control the services, to follow the error logs, to
open the service config files and to edit the hosts file. Each installed PHP
version has its own submenu to control PHP-FPM, enable/disable Xdebug, switch
the command line PHP version and edit its php.ini.

<img src="./media/management-hammp.png" width="537px">

The menu shows the status (running/stopped) of each service. MySQL or MariaDB,
Solr, Redis & Mailpit are detected automatically and only shown when they are
installed.

### PHP versions

The main menu lists the installed PHP versions, the command line (CLI) version
is marked with `*`. The code is green when the PHP-FPM service of that version
is running and red when it is stopped.

Select a PHP version (e.g. `85`) to open its submenu:

<img src="./media/management-hammp-sub.png" width="539px">

| Code           | Action                                                   |
|----------------|----------------------------------------------------------|
| `851`-`853`    | Start, stop or restart PHP-FPM 8.5                       |
| `854`          | Follow the PHP 8.5 error log                             |
| `855`          | Enable/disable [Xdebug](PHP-Xdebug.md#enable--disable-xdebug) for PHP 8.5 |
| `850`          | Use PHP 8.5 as command line version                      |
| `859`          | Edit the php.ini of PHP 8.5                              |
| `0` or `Esc`   | Back to the main menu                                    |

The PHP-FPM service controls are only available for all versions when the
[PHP versions run in parallel](../Optional/Vhost-on-different-php-version.md),
otherwise only for the command line version.

The codes also work from the main menu (e.g. type `855` + `Enter`). `94`
toggles Xdebug for the command line PHP version.

### Navigation

| Key                     | Action                                     |
|-------------------------|--------------------------------------------|
| `←` `→` `Tab` `⇧Tab`    | Select the previous/next option            |
| `↑` `↓`                 | Select the option on the row above/below   |
| `Enter`                 | Run the selected option                    |
| `0`-`9` + `Enter`       | Type the code of an option and run it      |
| `Esc` / `0`             | Back to the main menu (from a PHP page)    |
| `r`                     | Refresh the status of the services         |
| `q`                     | Quit                                       |

Apache is only (re)started when its configuration test (`httpd -t`) passes.
Otherwise the error is shown.

The config files are opened with the editor set in `$EDITOR` (defaults to `vi`).

## Command line

The options can also be run without the menu:

```bash
hammp 13                  # Run menu option 13 (restart Apache).
hammp status              # Show the status of all services.
hammp restart apache
hammp restart php 8.3     # Restart PHP-FPM 8.3.
hammp log php 8.3         # Follow the PHP 8.3 error log (Ctrl-C to stop).
hammp config php 8.4      # Edit the php.ini of PHP 8.4.
hammp switch 8.4          # Switch the command line PHP version.
hammp xdebug              # Show if Xdebug is enabled for each PHP version.
hammp xdebug off 8.5      # Disable Xdebug for PHP 8.5 (on, off or toggle).
hammp help                # Show all commands.
```

Services: `apache`, `db` (MySQL/MariaDB), `solr`, `redis`, `mailpit` and 
`php [version]`. The PHP version defaults to the current command line version.

---

* [Overview](../README.md)
