# PHP - ImageMagick

ImageMagick is a powerful library to manipulate images, a PHP extension needs
to be installed using Pecl. We always need to switch to every PHP
version and install the package for that specific version.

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
sphp 8.4 && pie install imagick/imagick
sphp 8.5 && pie install imagick/imagick
```

This will automatically add the extension to php.ini.

> [!WARNING]
> It is possible that the extension for PHP 8.5 can not be loaded by default
> from the installed directory. You can fix this by altering the extension path
> in php.ini

```shell
vi $(brew --prefix)/etc/php/8.5/php.ini
```

The installation location of the zend extension is displayed on the screen after
the pecl package is compiled. Copy it and use it on top of php.ini:

```ini
extension="/opt/homebrew/Cellar/php/8.5.4/pecl/20240924/imagick.so"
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
```

> [!NOTE]
> Older installations can have the line `extension="imagick.so"` in php.ini
> instead. Remove it there:
> `vi $(brew --prefix)/etc/php/8.5/php.ini`

Reinstall ImageMagick for all PHP versions:

```shell
sphp 8.4 && pie install imagick/imagick --force
sphp 8.5 && pie install imagick/imagick --force
```

Pie adds a new `extension=imagick` line to `80-imagick.ini`. Remove the
commented out line so only one remains:

```shell
sed -i '' '/^;extension=imagick/d' $(brew --prefix)/etc/php/8.4/conf.d/80-imagick.ini
sed -i '' '/^;extension=imagick/d' $(brew --prefix)/etc/php/8.5/conf.d/80-imagick.ini
```

> [!TIP]
> Repeat these steps for any other installed PHP version (e.g. 8.3).

Check that the extension loads without warnings:

```shell
$(brew --prefix)/opt/php@8.4/bin/php -m | grep imagick
$(brew --prefix)/opt/php@8.5/bin/php -m | grep imagick
```

Restart Apache so it picks up the rebuilt extension:

```shell
sudo apachectl -k restart
```

---

* [Next : Xdebug](PHP-Xdebug.md)
* [Overview](../README.md)
