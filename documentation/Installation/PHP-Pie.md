# Pie

PIE is the official installer for PHP extensions, which replaces PECL (which is
now deprecated). PIE is distributed as a PHAR, just like Composer, and works in
a similar way to Composer, but it installs PHP extensions (PHP Modules or Zend
Extensions) to your PHP installation, rather than pulling PHP packages into your
project or library.

## Installation

Install Pie:

```shell
brew install pie
```

## Install an extension for a specific PHP version

PIE installs the extension for the PHP version it runs on, **not** for the PHP
version you switched to with `sphp`. The `pie` command of Homebrew always runs
on the PHP version that was the default Homebrew PHP version when PIE was
installed. Check which one:

```shell
head -1 $(readlink -f $(which pie))
```

```
#!/opt/homebrew/opt/php@8.5/bin/php
```

Always set the target PHP version with the `--with-php-config` option, pointing
to the `php-config` binary of that PHP version:

```shell
pie install [vendor/package] --with-php-config=$(brew --prefix)/opt/php@8.4/bin/php-config
pie install [vendor/package] --with-php-config=$(brew --prefix)/opt/php@8.5/bin/php-config
pie install [vendor/package] --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
```

PIE shows the target PHP version at the start of the installation:

```
Target PHP installation: 8.6.0 nts, on Linux/OSX/etc arm64 (from /opt/homebrew/Cellar/php/8.6.0/bin/php)
```

Restart the PHP-FPM service of that PHP version afterwards so it loads the new
extension (e.g. `hammp restart php 8.6`).

## More information

* [See official documentation](https://github.com/php/pie)

---

* [Next : ImageMagick](PHP-ImageMagick.md)
* [Overview](../README.md)
