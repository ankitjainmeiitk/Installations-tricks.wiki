- Replace some text in some file from terminal:

perl -pi -e 's/find/replace/g' ./0.001/run.sh


- for loop in terminal

for i in {1..100}

do

echo 'me'

done



- Torque usage check

pbsacct /var/spool/torque/server_priv/accounting/20130813   -> check for aug 13, 2013

pbsacct /var/spool/torque/server_priv/accounting/2013*   -> check for  2013