# Preparing Environment

## Requirement

1. PHP7+
2. MySQL database
3. Apache/Nginx that integrates PHP

After preparing those thing, [download](https://github.com/maralproject/puzzleos/archive/master.zip) PuzzleOS from Github, then extract it to your webserver public directory. Make sure that your webserver points to `public/index.php`. You can rename the `public` if you don't have access to configure the webserver, like renaming it to `public_html`.

## Building Application

Building application is simple as this:
1. Create your app directory under `applications` folder.
2. Copy `applications/manifest.ini.sample` to your app directory, and edit this file as necessary.
3. Create `control.php` and `viewPage.php` under your app directory.
4. Happy developing! See Wiki for another info.

## Building Template

Building template is simple as this:
1. Create your app directory under `templates` folder.
2. Copy `templates/manifest.ini.sample` to your app directory, and edit this file as necessary.
3. Create your main file as specified in the `manifest.ini`.
4. Happy developing! See Wiki for another info.

## Integrating Your development with Git

To make development environment easier, you can put `git init` or `git clone` right on your webserver public directory by adding `.gitignore` to make sure that PuzzleOS stuff doesn't get committed to your git.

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
bootstrap
configs
public
storage
templates/blank
templates/niceadmin
templates/system
*.log
puzzleos
puzzleworker
*.sample
*.md
LICENSE
```