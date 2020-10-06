To install on Ubuntu server:

```bash

# TODO could use a later tomcat and jdk
sudo apt-get install apache2 tomcat7 git libreoffice unzip ant openjdk-8-jdk

# dropbox
# TODO check that this still works since it's a few years old
sudo apt-get install python-minimal
cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
# following command provides a nonce URI to connect up to a dropbox account via a browser,
# waits for connection
~/.dropbox-dist/dropboxd
cd ~ && wget --output-document=dropbox.py https://www.dropbox.com/download?dl=packages/dropbox.py && chmod a+x dropbox.py

# xmlcalabash
# TODO use latest Calabash
wget --output-document=xmlcalabash.zip https://github.com/ndw/xmlcalabash1/releases/download/1.1.15-97/xmlcalabash-1.1.15-97.zip
sudo unzip xmlcalabash.zip -d /usr/share/
# test 
java -jar /usr/share/xmlcalabash-1.1.15-97/xmlcalabash-1.1.15-97.jar




sudo mkdir /usr/src/VMCP-upconversion
sudo chown tomcat7:tomcat7 /usr/src/VMCP-upconversion/
sudo -u tomcat7 git clone https://github.com/Conal-Tuohy/VMCP-upconversion.git /usr/src/VMCP-upconversion
sudo mkdir /usr/src/xtf
sudo chown tomcat7:tomcat7 /usr/src/xtf/
sudo -u tomcat7 git clone https://github.com/Conal-Tuohy/xtf.git /usr/src/xtf
cd /usr/src/xtf/WEB-INF
sudo -u tomcat7 ant

sudo a2enmod proxy_http
```

edit /etc/apache2/sites-enabled/000-default.conf
TODO set the ServerName below to an appropriate domain name
```
<VirtualHost *:80>
        ServerName vmcp.conaltuohy.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        #Include conf-available/serve-cgi-bin.conf
<LocationMatch "^/+$">
    Options -Indexes
    ErrorDocument 403 /error/noindex.html
</LocationMatch>
Alias "/tei" "/usr/src/xtf/data/tei"
Alias "/odt" "/usr/src/VMCP-upconversion/odt"
<Location "/tei">
        Options +Indexes
        IndexOptions XHTML
</Location>
<Location "/odt">
        Options +Indexes
</Location>
ProxyPass "/xtf/" "http://localhost:8080/xtf/"
ProxyPassReverse "/xtf/" "http://localhost:8080/xtf/"
</VirtualHost>

```

Script for nightly updates:

```bash
echo `date`: Conversion starting ...
python ./dropbox.py start
echo `date`: Waiting for Dropbox sync to complete ...
until [ "$status" = "Up to date" ]; do 
	status=`python ./dropbox.py status`
	if [ "$status" != "$lastStatus" ]; then
		echo $status
		lastStatus=$status
	fi
done
echo `date`: Dropbox sync has finished.
python ./dropbox.py stop
echo `date`: Listing Word documents ...
# generate conversion script
sudo java -jar /usr/share/xmlcalabash-1.1.15-97/xmlcalabash-1.1.15-97.jar /usr/src/VMCP-upconversion/xproc/convert.xpl input-root-folder="/home/ubuntu/Dropbox/Rod shared/Mueller letters" output-root-folder=/usr/src/VMCP-upconversion/odt output-shell-script=/home/ubuntu/convert-all.sh
sudo chmod a+x convert-all.sh
sudo ./convert-all.sh
#rm convert-all.sh
echo `date`: Purging existing TEI documents
sudo rm -r -f /usr/src/xtf/data/tei
echo `date`: Converting OpenDocument files to TEI format ...
# TODO update the path below to reflect the version of calabash in use
sudo java -jar /usr/share/xmlcalabash-1.1.15-97/xmlcalabash-1.1.15-97.jar /usr/src/VMCP-upconversion/xproc/upconvert.xpl input-directory=/usr/src/VMCP-upconversion/odt output-directory=/usr/src/xtf/data/tei
echo `date`: Rebuilding XTF index ...
sudo -u tomcat7 /usr/src/xtf/bin/textIndexer -clean -index default
echo `date`: Restarting Tomcat webserver ...
sudo service tomcat7 restart
service tomcat7 status
echo `date`: Conversion finished.
```

This script is run with the following crontab:
```
  0 18    *   *   *   sudo /home/ubuntu/convert.sh > /var/www/html/conversion-log.txt 2>&1
```
