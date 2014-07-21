sudo apt-get install openjdk-7-jdk openjdk-7-jre


Download latest copy from here http://www.eclipse.org/downloads/?osType=linux

sudo mv eclipse-SDK-4.2.2-linux-gtk.tar.gz /opt

sudo tar -xvf /opt/eclipse-SDK-4.2.2-linux-gtk.tar.gz

Create a new desktop file eclipse.desktop in /usr/share/applications/ and add the below lines




[Desktop Entry]
Name=Eclipse
Type=Application
Exec=/opt/eclipse/eclipse
Terminal=false
Icon=/opt/eclipse/icon.xpm
Comment=Integrated Development Environment
NoDisplay=false
Categories=Development;IDE
Name[en]=eclipse.desktop