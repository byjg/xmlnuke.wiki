## Installing

XMLNuke requires PHP 5.3 or higher. If you need run in a previous PHP version you need to download the "php50" branch. 

### Composer: Project level installation

Composer can download XMLNuke and create a empty XMLNuke project at the same time. 

To do this you have to create a empty folder and put the following `composer.json` file:

```json
{
    "require": {
        "byjg/xmlnuke": "dev-master"
    },
    "minimum-stability": "dev",
    "scripts": {
        "post-install-cmd": [
             "Xmlnuke\\Util\\Composer::postInstallCmd"
        ],
	"post-update-cmd" : [
             "Xmlnuke\\Util\\Composer::postInstallCmd"
        ]
    }
}
```

and execute the command:

```bash
composer install
```

This procedure is valid for existing XMLNuke projects also. 

### Composer: Global installation

You can install XMLNuke globally using composer. To do this execute the command:

```bash
# use dev-master for stable version
# use dev-develop for unstable/develop versions
# use the version number for specific version
composer global require "byjg/xmlnuke=dev-master"
```

Make sure that the folder `~/.composer` can be accessible by your web server.

Put the folder `~/.composer/vendor/bin` in the PATH of server:

```bash
export PATH=~/.composer/vendor/bin:$PATH
```

### Command Line for *nix Systems (Linux/BSD/Mac) 

0) You have to install and configure your web server (Apache2, Lighttd, nginx, ...) to run PHP 5.3 or higher. XMLNuke requires for PHP at minimum the packages XSL, DOM, JSON. Optionals are GD, some database using PDO like MySQL. The command line for Debian/Ubuntu is:

    apt-get install php5-xsl php5-json
    
1) Download the XMLNuke package. You can download from:
- Zip package (https://github.com/byjg/xmlnuke/archive/master.zip) or 
- Git repository from http://github.com/byjg/xmlnuke. 

2) Extract the package in any folder, e.g. /opt/xmlnuke.   
**Remember**: The XMLNuke folder cannot to be accessible from you Web Browser. 

3) Run at your terminal:

    cd /opt/xmlnuke
    ./copy-dist-files.sh link yes

4) Choose and create a folder for your project. This folder must be accessible through your web broswer. 

    mkdir /var/www/my-project
    php /opt/xmlnuke/create-php5-project.php /var/www/my-project default myproject en-us pt-br
    ln -s /opt/xmlnuke/xmlnuke-common /var/www/my-project/common
    
5) Now, just test it:

    http://yourserver/my-project
    

### Windows

You have to install your web server (Xampp, Wampp, Apache2, IIS, ...) and configure it to run PHP5 scripts. Make sure that the XSL, DOM and JSON extensions are installed. 

Download the XMLNuke package. You can download from:
- the Zip package (https://github.com/byjg/xmlnuke/archive/master.zip) or 
- from repository by using the Git or SVN. 

Extract the package in any folder, e.g. D:\data\xmlnuke.   
**Remember**: The XMLNuke folder cannot to be accessible from you Web Browser. 

Using the Windows Explorer find your XMLNuke folder and double click in the file "copy-dist-files.vbs". Follow the instructions. 

Choose and create a folder for your project (e.g. c:\InetPub\wwwroot\my-project). This folder must be accessible through your web broswer. Using the Windows Explorer find your XMLNuke Folder and double click in the file "create-php5-project.vbs" and follow the instructions. 

Now, just test it:

    http://yourserver/my-project
    
