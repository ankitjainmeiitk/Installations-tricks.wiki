1. 1. Download spglib from:

http://spglib.sourceforge.net/

2. tar xvfz spglib-1.0.5.tar.gz

3. cd spglib-1.0.5  (cd to spglib directory)

4. ./configure

5. make

6. sudo mkdir -p /usr/local/include/spglib

7. sudo cp ./src/.libs/libsymspg.a /usr/local/lib

8. sudo cp ./src/*.h /usr/local/include/spglib



ALTERNATE INSTALL ON SOME MACHINES




1. Download spglib from:

http://spglib.sourceforge.net/

2. tar xvfz spglib-1.0.5.tar.gz

3. cd spglib-1.0.5  (cd to spglib directory)

4. ./configure

5. make

6. sudo make install

7. cd /usr/local/lib/

8. sudo rm libsymspg*

9. cd to spglib directory

10. make distclean

11. make clean

12. make uninstall

13. delete spglib directory

14. untar zip file again to get spglib directory

15. cd to spglib directory

16. ./configure

17. make

18 sudo sp ./src/.libs/libsymspg.a /usr/local/lib/

19 DONE....delete spglib directory


