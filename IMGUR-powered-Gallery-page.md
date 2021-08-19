* Create a account: https://imgur.com/
* Register an application: https://api.imgur.com/oauth2/addclient
  * Pick option: `Anonymous usage without user authorization` without callback URL. 

![image](https://user-images.githubusercontent.com/1552144/102021177-405de100-3d7e-11eb-91b6-985e288c8b62.png)

* Submit these values in config.php to `$config['gallery']`

![image](https://user-images.githubusercontent.com/1552144/102025274-1c5ac980-3d97-11eb-8ae1-f05199e59298.png)

* If you forgot some details, you can look it up on: https://imgur.com/account/settings/apps

Your gallery page by default is on url yourotwebsite.com/gallery.php
The admin page is at yourotwebsite.com/admin_gallery.php