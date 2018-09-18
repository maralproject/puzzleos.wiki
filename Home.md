# PuzzleOS

Another awesome platform to create your own modular web based PHP applications

## Getting started

### Requirements
1. ZipArchive
2. MySQLi Engine
3. MIME Parser
4. Locale Processor
5. Parse INI Files
6. PHP JPEG GD Support

### Installing PuzzleOS

Download this repository and put them in root directory, then open your site on a browser. Follow the installation wizard. To set up database, you have to first create a database that will be used by PuzzleOS, then fill the installer form accordingly.

### Basics

There are two main directories that you will often be using on PuzzleOS: _application_ and _template_. _application_ directory contains all applications that can be executed by PuzzleOS. _template_ directory contains all templates available for applications view in PuzzleOS. For more information about applications and templates in PuzzleOS, visit **Basics: Applications** dan **Basics: Templates**. The beauty of using PuzzleOS is that it's modular -- you can put any combinations of apps and templates that you make or from third parties -- like puzzles -- and run them on your site

## Production Deployment
You need to install `PHP7`, `MySQL` version **5.7 above**, and `Apache2` or `nginx`. For PHP modules, follow the instruction at installation page. 

#### For Apache
Make sure your Apache2 have `AllowOverride` enabled. Next, point your root index directory to `/public/index.php`

#### For Nginx
We need to edit on the site configuration files, since nginx does not support `.htaccess`
```conf
server{
	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

	error_page 404 /index.php/404_app;
	charset utf-8;

	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/run/php/php7.2-fpm.sock;
	}

	location ~ /\.ht {
		deny all;
	}
}
```

(this documentation is not complete and open for contribution)