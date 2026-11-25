# PHP - ImageMagick

ImageMagick is a powerful library to manipulate images, a PHP extension needs
to be installed using [PIE](PHP-Pie.md). We need to install the package for
every installed PHP version, set the PHP version with the `--with-php-config`
option.

## Install ImageMagick extension

First install the brew ImageMagic package:

```shell
brew install imagemagick
```

Then install the php extension for every installed PHP version.
The installation will ask you what the ImageMagick location is, hit enter to let
the installer autodetect that location.

```
Please provide the prefix of Imagemagick installation [autodetect] : <enter>
```

Install ImageMagick for each installed PHP version:

```shell
pie install imagick/imagick --with-php-config=$(brew --prefix)/opt/php@8.4/bin/php-config
pie install imagick/imagick --with-php-config=$(brew --prefix)/opt/php@8.5/bin/php-config
pie install imagick/imagick --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
```

This will automatically add the extension to php.ini.

### PHP 8.6

Imagick 3.8.1 does not compile out of the box on PHP 8.6:

* The compilation fails with `error: use of undeclared identifier 'XtOffsetOf'`:
  PHP 8.6 no longer provides the `XtOffsetOf` macro, define it as `offsetof`.
* The linking fails with `ld: library 'ltdl' not found`: add the library path
  of the Homebrew libtool package.

```shell
CFLAGS="-DXtOffsetOf=offsetof" LDFLAGS="-L$(brew --prefix)/opt/libtool/lib" pie install imagick/imagick --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
```

> **Note** : The `CFLAGS` workaround should no longer be needed once a new
> Imagick version with PHP 8.6 support is released.

> [!WARNING]
> It is possible that the extension for PHP 8.6 (the default `php` formula of
> Homebrew) can not be loaded by default from the installed directory. You can
> fix this by altering the extension path in php.ini

```shell
vi $(brew --prefix)/etc/php/8.6/php.ini
```

The installation location of the zend extension is displayed on the screen after
the pecl package is compiled. Copy it and use it on top of php.ini:

```ini
extension="/opt/homebrew/Cellar/php/[php-version]/pecl/[php-api-version]/imagick.so"
```

For example (the exact path is shown after the compilation):

```ini
extension="/opt/homebrew/Cellar/php/8.6.0/pecl/[php-api-version]/imagick.so"
```

## Update ImageMagick extension

> These steps are only required when ImageMagick is updated with an existing PHP
> installation.

When ImageMagick is updated (through homebrew) PHP will start throwing errors
since its Imagick module is compiled against an older version of the
ImageMagick libraries:

```
Warning: PHP Startup: Unable to load dynamic library 'imagick' (...)
Library not loaded: /opt/homebrew/opt/imagemagick/lib/libMagickWand-7.Q16HDRI.11.dylib
```

First disable the extension for all PHP versions. Pie refuses to run while PHP
prints this startup warning (`The php binary ... does not appear to be a PHP
binary`).

Pie enables the extension in `conf.d/80-imagick.ini`, not in php.ini. Comment
out the `extension=imagick` line:

```shell
sed -i '' 's/^extension=imagick/;extension=imagick/' $(brew --prefix)/etc/php/8.4/conf.d/80-imagick.ini
sed -i '' 's/^extension=imagick/;extension=imagick/' $(brew --prefix)/etc/php/8.5/conf.d/80-imagick.ini
sed -i '' 's/^extension=imagick/;extension=imagick/' $(brew --prefix)/etc/php/8.6/conf.d/80-imagick.ini
```

> [!NOTE]
> Older installations can have the line `extension="imagick.so"` in php.ini
> instead. Remove it there:
> `vi $(brew --prefix)/etc/php/8.5/php.ini`

Reinstall ImageMagick for all PHP versions:

```shell
pie install imagick/imagick --force --with-php-config=$(brew --prefix)/opt/php@8.4/bin/php-config
pie install imagick/imagick --force --with-php-config=$(brew --prefix)/opt/php@8.5/bin/php-config
CFLAGS="-DXtOffsetOf=offsetof" LDFLAGS="-L$(brew --prefix)/opt/libtool/lib" pie install imagick/imagick --force --with-php-config=$(brew --prefix)/opt/php@8.6/bin/php-config
```

Restart the PHP-FPM services so they load the reinstalled extension:

```shell
hammp restart php 8.4
hammp restart php 8.5
hammp restart php 8.6
```

Pie adds a new `extension=imagick` line to `80-imagick.ini`. Remove the
commented out line so only one remains:

```shell
sed -i '' '/^;extension=imagick/d' $(brew --prefix)/etc/php/8.4/conf.d/80-imagick.ini
sed -i '' '/^;extension=imagick/d' $(brew --prefix)/etc/php/8.5/conf.d/80-imagick.ini
sed -i '' '/^;extension=imagick/d' $(brew --prefix)/etc/php/8.6/conf.d/80-imagick.ini
```

> [!TIP]
> Repeat these steps for any other installed PHP version (e.g. 8.3).

Check that the extension loads without warnings:

```shell
$(brew --prefix)/opt/php@8.4/bin/php -m | grep imagick
$(brew --prefix)/opt/php@8.5/bin/php -m | grep imagick
$(brew --prefix)/opt/php@8.6/bin/php -m | grep imagick
```

Restart Apache so it picks up the rebuilt extension:

```shell
sudo apachectl -k restart
```

---

* [Next : Xdebug](PHP-Xdebug.md)
* [Overview](../README.md)
