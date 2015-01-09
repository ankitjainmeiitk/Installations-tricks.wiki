(EPW works only with either normconserving PP or Vanderbilt ultrasoft PP)

1. - Run ald with fulldisp=disp and ielph=yes

2. - Run bands.cpp 

   - Run run.sh to create band

   - plotband.x to plot band and get the idea about nbands and stuff

3. - Run kpoint.x to create qpoints.dat file

4. - Run epw.cpp

   - Run run.sh to do epw calculations

5. - Copy phonon_width.elph file into input directory of ald

   - Run ald with fulldisp=full 
