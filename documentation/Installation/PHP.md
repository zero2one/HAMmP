# PHP

## Install multiple PHP version

We want an environment where we can switch between the current active PHP 
versions. These are 8.4.x, 8.5.x and 8.6.x

> **Note** : PHP 8.6 is now the default PHP version of Homebrew: the `php`
> formula installs PHP 8.6 and `php@8.6` is an alias of it. Older versions are
> installed with their versioned formula (`php@8.5`, `php@8.4`, ...). See
> [Homebrew changes the default PHP version](#homebrew-changes-the-default-php-version)
> when you already have PHP installed.

This describes how to setup Apache with multiple PHP versions.

Homebrew had all available PHP versions handled by the Homebrew/php tab, this is
no handled by the Homebrew/core tab but is has no longer all available versions.

Add the php tap from @shivammahtur as there are many versions (including the
latest PHP) pre-built.

```shell
brew tap shivammathur/php
```

Homebrew refuses to load formulae from third party taps that are not trusted.
Trust the tap once:

```shell
brew trust shivammathur/php
```

> **Note** : Without this, installing or upgrading fails with
> `Error: Refusing to load formula shivammathur/php/php@8.5 from untrusted tap shivammathur/php.`

Now we can install whatever version we need, all the way back to 7.0:

```bash
brew install shivammathur/php/php@8.4
brew install shivammathur/php/php@8.5
brew install shivammathur/php/php@8.6
```

## Configure PHP

Set timezone and change other PHP settings to be more developer-friendly, and
add a PHP error log (without this, you may get Internal Server Errors if PHP has errors to 
write and no logs to write to):

We update:

* `date.timezone` : to the timezone defined in your laptop.
* `memory_limit` : 512MB
* `post_max_size` : 200M (needed for large uploads)
* `upload_max_filesize` : 100M (needed for large uploads)
* `default_socket_timeout` : 600
* `max_execution_time` : 30
* `max_input_time` : 600
* `error_log` : /Volumes/webdev/www/_apache/log/php-error_log

We need to update the config for each PHP version:

#### PHP 8.4

```bash
sed -i '-default' -e 's|^;\(date\.timezone[[:space:]]*=\).*|\1 \"'$(readlink /etc/localtime | sed 's|.*/zoneinfo/||')'\"|; s|^\(memory_limit[[:space:]]*=\).*|\1 512M|; s|^\(post_max_size[[:space:]]*=\).*|\1 200M|; s|^\(upload_max_filesize[[:space:]]*=\).*|\1 100M|; s|^\(default_socket_timeout[[:space:]]*=\).*|\1 600|; s|^\(max_execution_time[[:space:]]*=\).*|\1 30|; s|^\(max_input_time[[:space:]]*=\).*|\1 600|; $a\'$'\n''\'$'\n''; PHP Error log\'$'\n''error_log = /Volumes/webdev/www/_apache/log/php@8.4-error.log'$'\n' $(brew --prefix)/etc/php/8.4/php.ini
```

#### PHP 8.5

```bash
sed -i '-default' -e 's|^;\(date\.timezone[[:space:]]*=\).*|\1 \"'$(readlink /etc/localtime | sed 's|.*/zoneinfo/||')'\"|; s|^\(memory_limit[[:space:]]*=\).*|\1 512M|; s|^\(post_max_size[[:space:]]*=\).*|\1 200M|; s|^\(upload_max_filesize[[:space:]]*=\).*|\1 100M|; s|^\(default_socket_timeout[[:space:]]*=\).*|\1 600|; s|^\(max_execution_time[[:space:]]*=\).*|\1 30|; s|^\(max_input_time[[:space:]]*=\).*|\1 600|; $a\'$'\n''\'$'\n''; PHP Error log\'$'\n''error_log = /Volumes/webdev/www/_apache/log/php@8.5-error.log'$'\n' $(brew --prefix)/etc/php/8.5/php.ini
```

#### PHP 8.6

```bash
sed -i '-default' -e 's|^;\(date\.timezone[[:space:]]*=\).*|\1 \"'$(readlink /etc/localtime | sed 's|.*/zoneinfo/||')'\"|; s|^\(memory_limit[[:space:]]*=\).*|\1 512M|; s|^\(post_max_size[[:space:]]*=\).*|\1 200M|; s|^\(upload_max_filesize[[:space:]]*=\).*|\1 100M|; s|^\(default_socket_timeout[[:space:]]*=\).*|\1 600|; s|^\(max_execution_time[[:space:]]*=\).*|\1 30|; s|^\(max_input_time[[:space:]]*=\).*|\1 600|; $a\'$'\n''\'$'\n''; PHP Error log\'$'\n''error_log = /Volumes/webdev/www/_apache/log/php@8.6-error.log'$'\n' $(brew --prefix)/etc/php/8.6/php.ini
```

### Fix segmentation fault

There is a segmentation fault when you use the gettext library to load
translation files. This can be fixed by adding following settings to the php-fpm
configuration:

```
;Signal 11 workaround
;See https://github.com/Homebrew/homebrew-core/issues/137431#issuecomment-1763383159
env['PGGSSENCMODE'] = disable
env['LC_ALL'] = C
```

Add this to all PHP versions in use:

```bash
vi $(brew --prefix)/etc/php/8.4/php-fpm.d/www.conf
vi $(brew --prefix)/etc/php/8.5/php-fpm.d/www.conf
vi $(brew --prefix)/etc/php/8.6/php-fpm.d/www.conf
```

## Switch back to PHP 8.4

Switch pack to PHP 8.4 (or the lowest version you have installed).

```bash
brew unlink php@8.6 && brew link --force --overwrite php@8.4
```

Close all terminal windows and open a new one. This will open a new session with
all the new paths and will use the newly installed PHP versions.

Check if you have the correct version:

```bash
php -v
```

This should show you the version you just switched back to.

```
PHP 8.4.15 (cli) (built: Nov 18 2025 17:26:05) (NTS)
...
```

## Restart Apache

Finaly we can restart Apache:

```bash
brew services restart httpd
```

## Start PHP-FPM

The Apache configuration files that are included in this repository (and you
clone locally during the Apache installation) contains already the configuration
to serve PHP scripts using PHP-FPM. We only need to start the PHP-FPM service: 

```bash
brew services start php@8.4
```

The config is located at `/Volumes/webdev/www/_apache/conf.d/php-fpm.conf`.

## Test

You should now be able to run PHP scripts:

* http: `http://localhost/phpinfo.php`
* https: `https://localhost/phpinfo.php`

## Switch between PHP versions

The `/Volumes/webdev/www/_apache/bin` directory of the HAMmP repository contains
a helper script to switch between the different PHP versions.

Run the command with the PHP version you want to enable:

```
sphp 8.4
sphp 8.5
sphp 8.6
```

> **Tip** : You can also run all PHP versions in parallel and set the PHP 
> version per vhost and per project, see
> [Run vhosts on different PHP versions in parallel](../Optional/Vhost-on-different-php-version.md).

## Certificate files

If you want to access URI (eg. services) trough PHP that are hosted on self 
signed ssl domains, you can trust those certificates by adding them to the MacOS
keychain.

You need to add the keychain ca files to the PHP configuration:

Edit the ini file of the proper PHP version:

```bash
vi $(brew --prefix)/etc/php/8.4/php.ini
vi $(brew --prefix)/etc/php/8.5/php.ini
vi $(brew --prefix)/etc/php/8.6/php.ini
```

Uncomment and fill in the keychain paths:

```
[openssl]
; The location of a Certificate Authority (CA) file on the local filesystem
; to use when verifying the identity of SSL/TLS peers. Most users should
; not specify a value for this directive as PHP will attempt to use the
; OS-managed cert stores in its absence. If specified, this value may still
; be overridden on a per-stream basis via the "cafile" SSL stream context
; option.
openssl.cafile = "/opt/homebrew/etc/openssl@3/cert.pem"

; If openssl.cafile is not specified or if the CA file is not found, the
; directory pointed to by openssl.capath is searched for a suitable
; certificate. This value must be a correctly hashed certificate directory.
; Most users should not specify a value for this directive as PHP will
; attempt to use the OS-managed cert stores in its absence. If specified,
; this value may still be overridden on a per-stream basis via the "capath"
; SSL stream context option.
openssl.capath = "/opt/homebrew/etc/openssl@3/certs"
```

## Homebrew changes the default PHP version

Homebrew moves the `php` formula to the newest PHP version when it is released
(e.g. from 8.5 to 8.6). If you installed the previous default version, it was
installed as the `php` formula (`php@8.5` was an alias of `php`). A
`brew upgrade` would then replace your PHP 8.5 by PHP 8.6.

Check which version the `php` formula has installed:

```bash
ls $(brew --prefix)/Cellar/php
```

If this shows the previous version (8.5.x), install that version with its own
versioned formula **before** you upgrade:

```bash
brew install shivammathur/php/php@8.5
```

Stop the PHP-FPM service of the `php` formula, it will become PHP 8.6:

```bash
brew services stop php
```

Upgrade the `php` formula to PHP 8.6:

```bash
brew upgrade shivammathur/php/php
```

The PHP 8.5 configuration in `$(brew --prefix)/etc/php/8.5` is kept. PHP 8.6
gets a new, default configuration in `$(brew --prefix)/etc/php/8.6`. Configure
PHP 8.6 as described above:

* [Configure PHP](#configure-php) (php.ini settings & error log).
* [Fix segmentation fault](#fix-segmentation-fault).
* [Certificate files](#certificate-files).
* Install the extensions you use for PHP 8.6
  ([ImageMagick](PHP-ImageMagick.md), [Xdebug](PHP-Xdebug.md),
  [Redis](../Optional/Redis.md), ...).
* When you [run the PHP versions in parallel](../Optional/Vhost-on-different-php-version.md),
  set the PHP-FPM port of PHP 8.6 to 9086 and add the 9086 proxy to Apache.

Check that `php@8.5` now refers to its own installation (`Cellar/php@8.5`) and
no longer to `Cellar/php`:

```bash
ls -l $(brew --prefix)/opt/php@8.5
```

Start the PHP-FPM service(s) again and restart Apache:

```bash
brew services start php@8.5
brew services restart httpd
```

Or, when running the PHP versions in parallel, start both:

```bash
brew services start php@8.5
brew services start php@8.6
brew services restart httpd
```

## Sources

This PHP install guide is based on the
[Grav guide](https://getgrav.org/blog/macos-sierra-apache-multiple-php-versions)
to install multiple PHP versions on one OSX installation. The main difference is
that this guide uses PHP-FPM for easy PHP version switching where the Grav guide
used Apache mod-php.

---

* [Next : Pie](PHP-Pie.md)
* [Overview](../README.md)
