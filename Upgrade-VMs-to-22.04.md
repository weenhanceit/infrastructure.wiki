1. Build the machine (a-22-04) :heavy_check_mark: 
1. Copy my credentials -- you can push them to the new one, but not pull them from the old one, because the old one needs the credentials. Maybe I could have used the `-A` flag to forward authentication to my desktop. :heavy_check_mark: 
1. Make `carrillo`. :heavy_check_mark: 
1. Copy carrillo's credentials. :heavy_check_mark: 
1. Disable SSH with password. :heavy_check_mark: 
1. Download and run `build.sh`. :heavy_check_mark: 
1. Upgrade outages to Rails 6 at least, because Rails 5 doesn't support Ruby 3. :heavy_check_mark: 
1. Upgrade Rails apps to 22.04 version of Ruby (3.0.2p107).
    * chapina. :heavy_check_mark: 
    * outages. :heavy_check_mark: 
    * acedashboard. :heavy_check_mark: 
1. Create apps on new server (Nginx configs, systemd stuff, directories for apps). :heavy_check_mark: 
1. Deploy apps on 22.04.
    * chapina. :heavy_check_mark: 
    * outages. :heavy_check_mark: 
    * acedashboard. :heavy_check_mark: 
    * infragua. :heavy_check_mark: 
1. Upgrade lots of gems that are causing dependabot warnings.
1. Install Lime Survey on the new server. https://manual.limesurvey.org/Transferring_an_installation. :heavy_check_mark: 
    1. Install PHP. (This adds Apache. WTF? Apache fucks up Nginx. `apt purge apache2 apache2-bin`) :heavy_check_mark: Do `sudo apt install php-fpm php-cli php-mbstring`.
    1. Update whatever needs to be updated? This was mostly installing some PHP pre-requisites. :heavy_check_mark: 
    1. `tar` the `html` directory and then un`tar` it on the new machine as root, to set the user and permissions correctly.
    1. Update the Nginx `sites-available` for limesurvey to the version of PHP on the new machine.
1. [When we're ready to move] Copy letsencrypt directory (do when moving so a renewal doesn't get lost). https://ivanderevianko.com/2019/03/migrate-letsencrypt-certificates-certbot-to-new-server. These instructions are not up-to-date. :heavy_check_mark: 
1. Make sure the a-22-04 VM starts automatically on reboot. :heavy_check_mark: 
1. Change the router's forwarding and test all five sites. :heavy_check_mark: 
1. Upgrade Lime Survey. https://manual.limesurvey.org/Upgrading_from_a_previous_version. :heavy_check_mark: 
1. Make a new Postgres server (`postgres-b`).
1. Figure out how to migrate data and keep it up-to-date. :heavy_check_mark: 
1. Make a `postgres` CNAME. This may require finally installing dd-wrt on my router.
1. Migrate all apps/services to use the `postgres` CNAME.

## Moving Lime Survey

The instructions are good, but missing some pre-requisites:

```
sudo apt install php-fpm php-cli php-pgsql php-xml php-mbstring # This might not work. Trying to avoid Apache.
# Maybe:
php -v
sudo systemctl status php8.1-fpm.service
```

Also, make sure you un-pack as `sudo`, because some files/directories need specific permissions and owners.

## Upgrading Lime Survey

The instructions are pretty crappy. No wonder they keep saying, "do a backup." People probably fuck it up all the time.

```
wget https://download.limesurvey.org/latest-master/limesurvey6.6.2+240827.zip # Get the URL for the latest version.
sudo systemctl stop php8.1-fpm.service # The PHP version will change with the O/S version.
cd /var/www/limesurvey.verapax.org/
cp -ar html html.bak
cd html
sudo rm -rf limesurvey # Some files in tmp are created by the web server and can't be deleted by the ordinary user.
mkdir -p limesurvey/application/config
cp -a ../html.bak/limesurvey/application/config/security.php ../html.bak/limesurvey/application/config/config.php limesurvey/application/config
cp -ar ../html.bak/limesurvey/upload limesurvey
unzip ~/limesurvey6.6.2+240827.zip
sudo chown -R :www-data limesurvey/
sudo chmod -R g+w limesurvey/tmp
sudo chmod -R g+w limesurvey/upload/
sudo chmod -R g+w limesurvey/application/config
```