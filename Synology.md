# Synology Issues

* php needs to access the media directory
	open_basedir=/path/to/Repository

[Wed Feb 04 21:18:31 2015] [error] [client 192.168.0.25] FastCGI: server "/php-fpm-handler" stderr: PHP message: PHP Warning:  Unknown: open_basedir restriction in effect. File(/var/log/httpd/php-scripts.log) is not within the allowed path(s): (/var/services/tmp:/etc.defaults:/usr/bin/php:/usr/syno/synoman:/etc:/var/run:/volume1/@tmp/php:/var/services/web:/var/services/photo:/var/services/blog:/var/services/homes:/opt/share/pear:/volume2/mediaServer:/volume2/Contenta) in Unknown on line 0
