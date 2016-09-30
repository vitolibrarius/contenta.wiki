# contenta

## Apache Configuration

Create a file in your apache configuration directory with the following.  The file on my MAC is 
`/etc/apache2/extra/httpd-contenta.conf`

	LoadModule php5_module libexec/apache2/libphp5.so

	AliasMatch ^/contenta(?:/(?:de|en|es|fr|ja|ko|pt-br|ru|tr))?(/.*)?$ "/Volumes/Data/Development/vitoLibrarius/contenta$1"

	<Directory "/Volumes/Data/Development/vitoLibrarius/contenta">
		Options Indexes FollowSymLinks
		AllowOverride All
		Order allow,deny
		Allow from all
		Require all granted

		<IfModule dir_module>
			DirectoryIndex index.php
		</IfModule>

		php_value memory_limit 256M
		php_value post_max_size 512M
		php_value upload_max_filesize 512M
	</Directory>

As super user we now need to edit `/etc/apache2/httpd.conf`

Edit the line

	#LoadModule rewrite_module libexec/apache2/mod_rewrite.so

to remove the comment code so apache will load the rewrite engine

	LoadModule rewrite_module libexec/apache2/mod_rewrite.so

Then add the following somewhere near the bottom of the file

	# Contenta
	Include /private/etc/apache2/extra/httpd-contenta.conf

and finally ask apache to test your changes and then reload the configuration.  If you have done everything correctly it should look like

	bash-3.2# apachectl -t
	Syntax OK
	bash-3.2# apachectl -k restart

Now Contenta should be available on your computer at [http://localhost/contenta][localhost]

[localhost]: http://localhost/contenta
