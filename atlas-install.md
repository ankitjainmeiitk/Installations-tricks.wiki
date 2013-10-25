Main installation instructions link:
http://math-atlas.sourceforge.net/atlas_install/node4.html

make sure cpu throttling is off by:

sudo apt-get install cpufrequtils

sudo cpufreq-set -c 0 -g performance  (0 is the core number) (do this for all cpus)


also make sure you have: g++, gcc, gfortran, make installed.
Steps:

1. Download ATLAS from http://sourceforge.net/projects/math-atlas/files

2. Download LAPACK from http://www.netlib.org/lapack 

3. Extract ATLAS 

4. mv ATLAS ATLAS3.9.12.1

5. cd ATLAS3.9.12.1

6. mkdir obj64

7. cd obj64

8. ../configure -b 64 -D c -DPentiumCPS=2100 --shared --prefix=/home/path where you want atlas/atlas --with-netlib-lapack-tarfile=/home/path to lapacl .tgz/lapack.tgz

9. make

10. make check

11. make ptcheck

12. make time

13. make install

14. copy files from "include" and "lib" directories to whatever location you want

sudo mkdir -p /usr/local/include/atlas

sudo cp -r ./include/cblas.h /usr/local/include/atlas/

sudo cp -r ./include/clapack.h /usr/local/include/atlas/

sudo cp -r ./include/ /usr/local/include/atlas/

sudo cp -r ./lib/ /usr/local/include/atlas/ 

sudo cp -r ./lib/* /usr/local/lib/
