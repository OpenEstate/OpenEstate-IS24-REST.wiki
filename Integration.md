Integration
===========

The following page describes, how to integrate the library into your Java application. If you're using [Maven](http://maven.apache.org/), please follow the advices for [[Integration with Maven]].


Download binary package
-----------------------

Together with each [release](https://github.com/OpenEstate/OpenEstate-IS24-REST/releases) we're providing a binary package, that contains all necessary files to work with *OpenEstate-IS24-REST*. 

After you've extracted the binary package, you can find the following files and folders:

* `core` - the core files
    * `core/*.jar` - compiled core files
    * `core/lib/*` - dependencies for the core files
* `addon-hc42` - additional files for [Apache HttpComponents 4.2](http://hc.apache.org/httpcomponents-client-4.2.x/)
    * `addon-hc42/*.jar` - compiled addon files
    * `addon-hc42/lib/*` - dependencies for the addon files
* `addon-hc43` - additional files for [Apache HttpComponents 4.3](http://hc.apache.org/httpcomponents-client-4.3.x/)
    * `addon-hc43/*.jar` - compiled addon files
    * `addon-hc43/lib/*` - dependencies for the addon files
* `docs` - documentations from the [project wiki](https://github.com/OpenEstate/OpenEstate-IS24-REST/wiki)
* `javadoc` - generated javadoc for `core`, `addon-hc42` and `addon-hc43`
* `LICENSE.txt` - license text
* `README.md` - project readme
* `TERMS-IS24.md` - a copy of the [terms of use by IS24](http://www.immobilienscout24.de/de/popup/produktinformationen/api-nutzungsbedigungen/)


Happy coding
------------

From now on you can use *OpenEstate-IS24-REST* within your application. Have a look at the [[usage page|Usage]] for some example code.