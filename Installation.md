To install on Ubuntu server:

```bash

sudo apt-get install apache2 tomcat7 git libreoffice unzip ant openjdk-8-jdk

# dropbox
sudo apt-get install python-minimal
cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
# following command provides a nonce URI to connect up to a dropbox account via a browser,
# waits for connection
~/.dropbox-dist/dropboxd
cd ~ && wget --output-document=dropbox.py https://www.dropbox.com/download?dl=packages/dropbox.py && chmod a+x dropbox.py

# xmlcalabash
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
```