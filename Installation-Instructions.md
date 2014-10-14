This section is cloned straight from the original torrentwatch-x project on Google Code. It will be changed over time:

***

# Dependencies
* A web server with php support
* php5 with json enabled
* php-curl (highly recommended)
* php-iconv (highly recommended)
* Transmission (Tested with 1.7x, 1.8x, 1.9x and 2.xx)
* Versions reported not to work: 1.34, 1.51
* Working MTA if you wan't to get warnings and errors by mail.
# Introduction
Copy all files to a directory where you web server can read them.

copy $docroot/web/php/config.php.dist to $docroot/web/php/config.php and open it.

Configure your web server so it points to $docroot/web/.

Create a directory '/etc/torrentwatch-xa' and make sure the web server can write there. Or edit config.php and change the location to your wishes, beware to keep the config file out of the webroot as it holds the torrent clients password.

Make sure the web server can write to the following files and directories:

$docroot/rss_cache/

$docroot/tvdb_cache/ (TW-X 0.8 and up)

If you will be using the "deep directories" option the default download directory should be writable as well.

Create a cron-entry for the user running the web server for periodically checking for new torrents. Every 15 minutes is a good starting point since rss cache is marked old every 15 minutes minus 10 seconds.
Example:

*/15 * * * * www-data /usr/bin/php-cgi -q /var/www/torrentwatch-xa/rss_dl.php -D >/dev/null 2>&1

When using Transmission, please make sure that you have enabled remote management (web server).

You're done! now go to the url corresponding with your webserver/vhost config.

***

Debian 7.5 Installation Instructions


Assuming you have your NIC working with DHCP and IPv4, install Debian from netinstall ISO with just Web Server and Standard System Utilities selected. Optional: install File Server and SSH Server for easier access.

sudo -s
apt-get install transmission-daemon

apt-get install php5
service apache2 restart

Unpack tarball into /var/www

chown www-data:www-data [path to config files]
chown www-data:www-data rss_cache
chown www-data:www-data tvdb_cache

Copy config.php.dist to config.php and edit the config files location


Transmission daemon is running at localhost:9091 with default username and password.

username: transmission
password: transmission

Default download path for Debian is /var/lib/transmission-daemon/downloads

Configure transmission-daemon to allow web access

service transmission-daemon stop

vi /var/lib/transmission-daemon/info/settings.json
Change the line

"rpc-whitelist-enabled": true,

to

"rpc-whitelist-enabled": false,

or set rpc-whitelist to the IPs that you will allow to access the Transmission web interface.

service transmission-daemon start
