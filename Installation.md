To install on Ubuntu server:

```bash
sudo apt-get install apache2 tomcat7 git libreoffice
sudo mkdir /usr/src/VMCP-upconversion
sudo chown tomcat7:tomcat7 /usr/src/VMCP-upconversion/
sudo -u tomcat7 git clone https://github.com/Conal-Tuohy/VMCP-upconversion.git /usr/src/VMCP-upconversion
sudo mkdir /usr/src/xtf
sudo chown tomcat7:tomcat7 /usr/src/xtf/
sudo -u tomcat git clone https://github.com/Conal-Tuohy/xtf.git /usr/src/xtf
```