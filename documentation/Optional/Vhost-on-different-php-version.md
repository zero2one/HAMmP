# Run vhosts on different PHP versions in parallel

By default all vhosts are served by one PHP-FPM service listening on port 9000,
and you switch the PHP version for all vhosts at once with `sphp`.

You can also run all installed PHP versions at the same time, each PHP-FPM
service on its own port, and let each vhost pick the PHP version it needs. No
more switching when you work on projects that require different PHP versions.

This describes how you can do this.

## Install the PHP versions

Install the required PHP versions as
[described in the PHP installation](../Installation/PHP.md) manual. Make sure
you also install ImageMagick & Xdebug for each version.

## Port convention

Each PHP version gets its own PHP-FPM port: `90` + the major and minor version
number.

| PHP version | PHP-FPM port |
|-------------|--------------|
| 8.3         | 9083         |
| 8.4         | 9084         |
| 8.5         | 9085         |
| 8.6         | 9086         |

> **Note** : Xdebug uses port 9003 on the client (IDE) side, this does not 
> conflict with the PHP-FPM ports.

## Alter the PHP-FPM port

Change the `listen = 127.0.0.1:9000` rule in the PHP-FPM config of each PHP
version:

```bash
sed -i '-default' -e 's|^listen = .*|listen = 127.0.0.1:9083|' $(brew --prefix)/etc/php/8.3/php-fpm.d/www.conf
sed -i '-default' -e 's|^listen = .*|listen = 127.0.0.1:9084|' $(brew --prefix)/etc/php/8.4/php-fpm.d/www.conf
sed -i '-default' -e 's|^listen = .*|listen = 127.0.0.1:9085|' $(brew --prefix)/etc/php/8.5/php-fpm.d/www.conf
sed -i '-default' -e 's|^listen = .*|listen = 127.0.0.1:9086|' $(brew --prefix)/etc/php/8.6/php-fpm.d/www.conf
```

Check the result:

```bash
grep -H '^listen =' $(brew --prefix)/etc/php/*/php-fpm.d/www.conf
```

> **Note** : Check the port again after a `brew upgrade` of a PHP version. 
> A new PHP version (e.g. when Homebrew moves the default `php` formula to
> 8.6) gets a new config file with the default port 9000, set its port as
> well. See
> [Homebrew changes the default PHP version](../Installation/PHP.md#homebrew-changes-the-default-php-version).

## Start all PHP-FPM services

Start (or restart) the PHP-FPM service of each PHP version:

```bash
brew services restart php@8.3
brew services restart php@8.4
brew services restart php@8.5
brew services restart php@8.6
```

There should now be a PHP-FPM process listening on each port:

```bash
sudo lsof -nP -iTCP -sTCP:LISTEN | grep php-fpm
```

```
php-fpm   2304  ... TCP 127.0.0.1:9083 (LISTEN)
php-fpm   2305  ... TCP 127.0.0.1:9084 (LISTEN)
php-fpm   2306  ... TCP 127.0.0.1:9085 (LISTEN)
php-fpm   2307  ... TCP 127.0.0.1:9086 (LISTEN)
...
```

## Configure Apache

Edit the PHP-FPM configuration of Apache:

```bash
vi /Volumes/webdev/www/_apache/conf.d/php-fpm.conf
```

Replace the default port 9000 proxy & handler by a proxy for each PHP version 
and set the default PHP version (used by all vhosts that do not set a specific
version):

```apacheconf
# PHP 8.3 proxy.
<Proxy "fcgi://localhost:9083/">
  ProxySet timeout=900
</Proxy>

# PHP 8.4 proxy.
<Proxy "fcgi://localhost:9084/">
  ProxySet timeout=900
</Proxy>

# PHP 8.5 proxy.
<Proxy "fcgi://localhost:9085/">
  ProxySet timeout=900
</Proxy>

# PHP 8.6 proxy.
<Proxy "fcgi://localhost:9086/">
  ProxySet timeout=900
</Proxy>

# Default PHP version.
<FilesMatch \.php$>
  SetHandler proxy:fcgi://localhost:9086
</FilesMatch>
```

Restart Apache:

```bash
brew services restart httpd
```

## Vhost configuration

Add following lines inside the `<VirtualHost>` block of each vhost that needs a
PHP version other than the default. Refer to the proper PHP-FPM port:

```apacheconf
  # Use PHP 8.3 for this vhost.
  <FilesMatch \.php$>
    SetHandler proxy:fcgi://localhost:9083
  </FilesMatch>
```

This works the same for http and https vhosts. The
[vhost templates](../HowTo/Add-Apache-Vhost.md) contain this block commented
out.

Restart Apache, you now should have the specific PHP version for this vhost:

```bash
brew services restart httpd
```

### Using .htaccess

The vhosts are configured with `AllowOverride All`, so you can also add the
`<FilesMatch>` block to the `.htaccess` file in the document root of the 
project. This requires no Apache restart.

> **Note** : The `web/.htaccess` file of a Drupal project is managed by the
> Drupal core scaffolding and will be overwritten. Use the vhost configuration
> instead.

### Check

Create a `phpinfo.php` file in the document root of the vhost:

```bash
echo '<?php phpinfo();' > /Volumes/webdev/www/NAME-OF-THE-PROJECT/web/phpinfo.php
```

Open `http://LOCAL-DOMAIN-FOR-YOUR-PROJECT/phpinfo.php` and check the PHP 
version. Remove the file afterwards.

## Command line

The `sphp` command still sets the global PHP version used on the command line.

`sphp` detects the parallel setup: when the PHP-FPM service of the version you
switch to does not listen on the default port 9000, it only switches the
command line version and keeps all PHP-FPM services running.

### Per project version with a .php-version file

Similar to the `.nvmrc` file for Node.js, you can set the PHP version of a 
project in a `.php-version` file in the project root. The `.php-version` file is
a common standard, also used by tools like phpenv and the Symfony CLI.

We use [direnv](https://direnv.net) to switch the command line PHP version 
automatically when you enter the project directory.

Install direnv:

```bash
brew install direnv
```

Hook direnv into the shell:

_Multiline command, copy all at once:_

```bash
cat >> ~/.zshrc <<'EOF'

# direnv ----------------------------------------------
eval "$(direnv hook zsh)"

EOF
```

Add a `use php` helper to direnv that reads the `.php-version` file and adds
the matching Homebrew PHP version to the `$PATH`:

_Multiline command, copy all at once:_

```bash
mkdir -p ~/.config/direnv && cat >> ~/.config/direnv/direnvrc <<'EOF'

# Use the Homebrew PHP version from the .php-version file (or the argument).
use_php() {
  local version="${1:-$(tr -d '[:space:]' < .php-version)}"
  local prefix="$(brew --prefix)/opt/php@${version}"

  if [[ ! -d "$prefix" ]]; then
    log_error "PHP $version is not installed."
    return 1
  fi

  PATH_add "$prefix/sbin"
  PATH_add "$prefix/bin"
}

EOF
```

Close all terminal windows and open a new one.

Set the PHP version in the project root:

```bash
cd /Volumes/webdev/www/NAME-OF-THE-PROJECT
echo '8.3' > .php-version
echo 'use php' > .envrc
direnv allow
```

The `php` command now uses PHP 8.3 within the project directory (and its 
sub directories). Composer & Drush follow, as they run with the `php` found in
the `$PATH`:

```bash
php -v
```

Outside the project, the PHP version set by `sphp` is used.

> **Note** : direnv asks to run `direnv allow` again each time the `.envrc` 
> file changes.

> **Note** : The `.php-version` file only sets the command line version. Keep
> the PHP-FPM port in the vhost in sync with it.

> **Alternative** : The [Symfony CLI](https://symfony.com/download) reads the
> `.php-version` file natively and finds the Homebrew PHP versions, but only
> when commands are prefixed: `symfony php ...`, `symfony composer ...`.

### Composer platform

Set the PHP version the project runs on in its `composer.json`, so Composer
resolves the dependencies for that version, whatever PHP version runs Composer:

```bash
composer config platform.php 8.3
```

### Aliases

It can also be handy to have aliases for a specific PHP version:

```bash
alias php83="$(brew --prefix)/opt/php@8.3/bin/php"
alias composer83="php83 $(brew --prefix)/bin/composer"
alias drush83="php83 ~/.composer/vendor/bin/drush"
```

## Sources

* https://kevdees.com/install-nginx-multiple-php-versions-on-macos-13-ventura/
* https://direnv.net/man/direnv-stdlib.1.html
