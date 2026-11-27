# Xdebug

Xdebug is an extension for PHP to assist with debugging and development. It
contains a single step debugger to use with IDEs; it upgrades PHP's var_dump()
function; it adds stack traces for Notices, Warnings, Errors and Exceptions; it
features functionality for recording every function call and variable assignment
to disk; it contains a profiler; and it provides code coverage functionality for
use with PHPUnit.

More info see the [Xdebug website](https://xdebug.org/).

## Install Xdebug

```shell
pie install xdebug/xdebug --with-php-config=$(brew --prefix)/opt/php@8.4/bin/php-config
pie install xdebug/xdebug --with-php-config=$(brew --prefix)/opt/php@8.5/bin/php-config
pie install xdebug/xdebug --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
```

> **Note** : There is no stable Xdebug release for PHP 8.6 yet (Xdebug 3.5
> supports up to PHP 8.5). Install the 3.6 pre-release instead:
>
> ```shell
> pie install 'xdebug/xdebug:^3.6@alpha' --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
> ```
>
> Once a stable 3.6 is released, reinstall with `pie install xdebug/xdebug --force --with-php-config=...`.

> **Note** : PIE installs for the PHP version it runs on, not for the version
> set with `sphp`. The `--with-php-config` option sets the target PHP version,
> see [PIE](PHP-Pie.md#install-an-extension-for-a-specific-php-version).

This will automatically add the extension to php.ini.

##	Configure Xdebug

Xdebug is by default not setup to allow debugging. We need to add it to the 
configuration:

> **Note**: This configuration is for **Xdebug 3.x**!

```shell
cat >> $(brew --prefix)/etc/php/[php-version]/conf.d/ext-xdebug.ini <<EOF

xdebug.mode=coverage,debug,develop
xdebug.client_port=10000
xdebug.client_host="localhost"
xdebug.idekey=PHPSTORM
xdebug.file_link_format="phpstorm://open?file=%f&line=%l"
xdebug.remote_handler="dbgp"

EOF
```

Instead of [php-version] use one of the: 8.4, 8.5 or 8.6 depending on your
installed versions.

> Note : we change the default port 9000 to 10000 since 9000 is already in use
> by PHP-FPM.

## Restart PHP-FPM

Restart the PHP-FPM service so it loads the changed configuration.

```shell
sphp 8.6
```

## Test

You should also check [http://localhost/phpinfo.php](http://localhost/phpinfo.php) 
to ensure that Xdebug information is displayed.

![PHP Info](./media/Xdebug-1-phpinfo.png)

## Enable / disable Xdebug

Xdebug slows down PHP (page loads, Composer, Drush, ...). Disable it when you
are not debugging and enable it again when you need it.

In the [hammp menu](Management.md), open the PHP version (e.g. `85`), it shows
the Xdebug status (on/off). Select `855` to enable/disable it for PHP 8.5, or
use `94` to toggle it for the current command line PHP version.

Or from the command line:

```shell
hammp xdebug              # Show the Xdebug status of each PHP version.
hammp xdebug off          # Disable Xdebug for the current PHP version.
hammp xdebug on 8.5       # Enable Xdebug for PHP 8.5.
hammp xdebug toggle 8.5   # Switch Xdebug on/off for PHP 8.5.
```

This (un)comments the `zend_extension=xdebug` line (in
`conf.d/90-xdebug.ini`), the Xdebug configuration is kept. The PHP-FPM service
of that version is restarted automatically, the command line uses the change
immediately.

## Configure PhpStorm

PhpStorm is by default configured to listen on port 9000. That port is already 
in use by PHP-FPM. We configured Xdebug to use port 10000. 

We need to update PhpStorm configuration for this:

* PhpStorm > Preferences
* Languages & Frameworks > PHP > Debug

Change the Xdebug configuration:

* Debug Port : 10000
* Can accept external connections : enable

![PhpStorm config](./media/Xdebug-2-phpstorm.png)

> *Note* : This needs to be configured for each project separately (it's not a 
> global PhpStorm setting).


## Debug in command line (cli)

Sometimes you want to debug php scripts in PHPStorm while running in command 
line (drush, Symfony command, ...).

You can enable & disable debugging using bash aliases.

###	Add CLI aliases

Add 2 aliases: one to enable and one to disable PHP debugging for Bash Scripts
using Xdebug and PhpStorm:

_Multiline command, copy all at once:_

```shell
cat >> ~/.bash_profile <<EOF

# PHP CLI XDEBUG -------------------------------------
alias phpdebug-on="export XDEBUG_CONFIG='idekey=PHPSTORM'"
alias phpdebug-off="unset XDEBUG_CONFIG"

EOF
```

Resource bash profile file to be able to use it immediately without restarting 
terminal.

```shell
source ~/.bash_profile
```

### Usage

Enable the remote debugger listener in PHPStorm.

Open a terminal screen and run:

```shell
phpdebug-on
```

Run the PHP script in the CLI, PHPStorm debug window will open.

###	Stop debugging

Close the CLI window or run:

```shell
phpdebug-off
```

> *Note* : You need to start the debugging for each new terminal window, the 
> debug status is kept per terminal session.

## Install Chrome extension

Install the
[xdebug-helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc)
Chrome extension to start/stop debugging sessions from within the browser.

Configure the extension so it uses the proper IDE:

* Right click the browser icon and click on the Options item
* Or open chrome-extension://eadndfjplgieldjbigjakmdgkmoaaaoc/options.html
* Set the IDE key to `PHPSTORM`

![Chrome Xdebug helper](./media/Xdebug-3-xdebug-helper.png)

## Extensions for other browsers

* [See extensions for other browsers](https://confluence.jetbrains.com/display/PhpStorm/Browser+Debugging+Extensions).

---

* [Next : Composer](PHP-Composer.md)
* [Overview](../README.md)
