

```
cd /var/ww/html
mkdir filemanager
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