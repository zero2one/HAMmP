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

The menu contains items to control the services, switch active PHP version, to
follow the error logs, to open the service config files and to edit the hosts 
file.

<img src="./media/management-hammp.png" width="537px">

The menu shows the status (running/stopped) of each service. MySQL or MariaDB,
Solr, Redis & Mailpit are detected automatically and only shown when they are
installed. When the [PHP versions run in parallel](../Optional/Vhost-on-different-php-version.md)
the menu also lists the PHP-FPM service, error log & php.ini of each PHP 
version.

When [Xdebug](PHP-Xdebug.md) is installed, the menu shows if it is enabled
(on/off) for each PHP version. Select the option (e.g. `855` for PHP 8.5) to
enable or disable it, `94` toggles it for the current command line PHP version.
See [Enable / disable Xdebug](PHP-Xdebug.md#enable--disable-xdebug).

### Navigation

| Key                     | Action                                     |
|-------------------------|--------------------------------------------|
| `←` `→` `Tab` `⇧Tab`    | Select the previous/next option            |
| `↑` `↓`                 | Select the option on the row above/below   |
| `Enter`                 | Run the selected option                    |
| `0`-`9` + `Enter`       | Type the code of an option and run it      |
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
