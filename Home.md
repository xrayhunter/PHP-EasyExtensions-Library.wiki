# PHP-EasyExtensions-Library
## Why do use this?
This was developed to easily create extensions, instead of concerning yourself with multiple paths and complex file directory's.
## How to use this?
First you must do a `require_once` of where the init file is first, before doing any libraries.
```
    require_once "core/init.php";
```
Afterwards, you can call upon the static class `Extensionator` to add a new Extension.
```
    $extensionator = Extensionator::addExtension("test");
```
Finally you can start using the classes within the extensions directory of libraries to easily write other libraries and such. Example:
```
    $test = new Test();
```
## Code Doc
### Extensionator::addExtension
Adds a extension to the extension global.
```
    $extensionator = Extensionator::addExtension("test");
```
>> Parameters:
>*  string DIRECTORY - This is where the extension loader will look, if a class it cannot find in the libraries directory.
>> Returns => NOTHING(VOID)