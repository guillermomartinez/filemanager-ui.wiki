## Installation of Filemanager UI

```
cd /var/www/html
mkdir -p filemanager/userfiles
cd filemanager
wget https://github.com/guillermomartinez/filemanager-ui/archive/master.zip
unzip master.zip
mkdir js
mv filemanager-ui-master js/filemanager-ui
```
Create file index.html
```
touch index.html
```
Content of the index.html
```
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Filemanager ui</title>
    <link rel="stylesheet" type="text/css" href="js/filemanager-ui/dist/css/filemanager-ui.min.css">
</head>
<body>
    <div id="filemanager1" class="filemanager"></div>   

    <script type="text/javascript" src="js/filemanager-ui/dist/js/filemanager-ui.min.js"></script> 
    <script type="text/javascript">
        $(function() {
            $("#filemanager1").filemanager({
                // Url absolute of file conector,
                url:'http://localhost/filemanager/conector.php',
                languaje: "ES",
                upload_max: 5,
                views:'thumbs',
                insertButton:true,
                token:'jashd4a5sd4sa'
            });
        });
    </script>
</body>
</html>
```
## Installation of Filemanager for PHP
```
cd /var/www/html/filemanager
composer require guillermomartinez/filemanager-php:0.1.*
```
Create file conector.php
```
touch conector.php
```
Content of the conector.php

:exclamation: **Please add your method of authentication.**
```
<?php
include("vendor/autoload.php");
use GuillermoMartinez\Filemanager\Filemanager;

// Add your own authentication method
//if(!isset($_SESSION['username']) || $_SESSION['username']!="")
//  exit();
$extra = array(
    // path after of root folder
    // if /var/www/public_html is your document root web server
    // then source= usefiles o filemanager/usefiles
    "source" => "filemanager/userfiles",
    // url domain
    // so that the files and show well http://php-filemanager.rhcloud.com/userfiles/imagen.jpg
    // o http://php-filemanager.rhcloud.com/filemanager/userfiles/imagen.jpg
    "url" => "http://localhost/"
    );
if(isset($_POST['typeFile']) && $_POST['typeFile']=='images'){
    $extra['type_file'] = 'images';
}
$f = new Filemanager($extra);
$f->run();
?>
```

### We enter to

http://localhost/filemanager/