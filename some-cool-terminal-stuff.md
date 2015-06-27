- Replace some text in some file from terminal:

sed -i 's/find/replace/g' ./0.001/run.sh


- Torque usage check

pbsacct /var/spool/torque/server_priv/accounting/20130813   -> check for aug 13, 2013

pbsacct /var/spool/torque/server_priv/accounting/2013*   -> check for  2013

netstat -> for network usage

iotop -> for disk i/o

sar -> related to disk i/o

watch -n 1 "(ps aux | awk '\$8 ~ /D/  { print \$0 }')"   -> checking for waiting disk i/o jobs

showbf -> resources available for how long

checkjob  -> job realted info