- Install JAVA JDK

1. Download java jdk from oracle website suitable to your system.
2. tar -xvf jdk-7*
3. sudo mkdir /usr/lib/jvm
4. sudo mv ./jdk1.7* /usr/lib/jvm/jdk1.7.0
5 .sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk1.7.0/bin/java" 1
6. sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk1.7.0/bin/javac" 1
7. sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/lib/jvm/jdk1.7.0/bin/javaws" 1
8. sudo chmod a+x /usr/bin/java
9. sudo chmod a+x /usr/bin/javac
10. sudo chmod a+x /usr/bin/javaws

11. sudo apt-get install ia32-libs
        test it by sdvc$: java -version




- Android SDK

1. Download android SDK from http://developer.android.com/sdk/index.html#download
2. sudo tar -zxvf ./android_sdk* ./android_app
3. sudo mv ./android_app /opt/
4. export PATH=/opt/android_app:$PATH
5. Launch eclipse by typing eclipse from terminal.
4. DONE