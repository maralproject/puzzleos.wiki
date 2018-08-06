# Create your first PuzzleOS application

To create your first application, you should create a new directory inside /applications. It can be any name (Example: /applications/your_first_app). Note that this directory name does not affect the actual application name.

Then create these files inside your application directory:

1. _manifest.ini_
2. _viewPage.php_
3. _control.php_

These files are optional and often useful for your applications:

1. _(table name).table.php_
2. _viewSmall.php_
3. *(language code).lang.php*

#### *1. manifest.ini*

Contains application manifest. You can get a sample of *manifest.ini* in /manifest.ini.sample .

```ini
rootname=
title=
description=
permission=
canBeDefault=
services=
menus=
```

- `rootname` is a unique identifier for your app. Spaces and symbol characters may not be used for `rootname`. This will be used to access your app directly (Example: *http://localhost/examplerootname*)

- `title` is your application title

- `description` contains your applicatoin description. This is optional

- `permission` sets permission on who can access your application based on *user group level*:

  - *Superuser*: `permission=0`
  - *Superuser* and *employee*: `permission=1`
  - *Superuser*, *employee*, and *registered user*: `permission=2`
  - Anyone including unregistered user or *guest*: `permission=3`

- `canBeDefault` tells whether an app can be used as a *default page* for a site. Note that if you open your app as default page on your site (e.g. "localhost/") `__getURI('action')` will be an empty string (this would be useful for routing. More on that later)

  - `canBeDefault=1`: an app can be set as *default page*

- `services` tells which files are used as a *service* for an application. Each files in `services` are seperated by commas. These files will be loaded everytime PuzzleOS launches, no matter which application is being run.

  Example: `services=background.php,run.php,manage.php`

- `menus` tells current default template to load *widget* files to set locations

  Example: 

  - *widget1.php* should be loaded on location *left*
  - *widget2.php* should be loaded on location *custom_template_position*
  - *widget3.php* should be loaded on location *somewhere*

  then: 

  `menus=widget1.php>left,widget2.php>custom_template_position,widget3.php>somewhere`

  Note that these locations are defined in template view. More on that later

#### 2. viewPage.php

File ini berisi tampilan utama dari sebuah aplikasi. File ini di-*load* oleh template dengan `$tmpl->navigation->loadMainView()`. Untuk membuat lebih dari satu *view* pada aplikasi, *view* dapat dipisah ke file yang berbeda, kemudian menggunakan `__getURI("action")` untuk mendapatkan nama *action* tertentu.

Contoh: 

**viewPage.php:**

```php+HTML
<?php
switch(__getURI("action")) {
    case "halaman1": include ("halaman1.php");
    break;
}
?>
```

**halaman1.php:**

```php+HTML
<h1>
    Selamat datang di halaman 1.
</h1>
```

Kemudian buka /(nama aplikasi)/halaman1



#### 3. control.php

File ini berisi PHP script yang akan dieksekusi sebelum aplikasi ditampilkan.

#### 4. (nama tabel).table.php

File ini berisi struktur tabel untuk digunakan oleh aplikasi. Tabel ini dapat diakses dengan nama "app\_(nama aplikasi)\_(nama tabel)". Untuk formatting tabel dan database dapat dilihat di dokumentasi [Database](Classes\:\-Database) (dokumentasi ini belum lengkap).

#### 5. (kode bahasa negara).lang.php

File ini berisi konfigurasi bahasa.





(dokumentasi ini belum lengkap)

# Using git inside PuzzleOS folder

Sometimes, developing apps or templates for PuzzleOS using git require a separated folder for the app's git directory and the development environment directory (in this case, webserver rootdir), and you have to use a merger program to make sure that your app folder on the webserver and your git directory in sync.

To make app development easier, you can put git directory right on your webserver by adding this `.gitignore` to make sure  that PuzzleOS stuff doesn't get committed to your git.

```
applications/accounts
applications/admin
applications/ajax_img
applications/bootstrap
applications/fa
applications/menus
applications/pg_control
applications/phpmailer
applications/search_box
applications/accounts
applications/tinymce
bootstrap/*
configs/*
public/*
storage/*
templates/blank
templates/niceadmin
templates/system
*.log
puzzleos
*.sample
```