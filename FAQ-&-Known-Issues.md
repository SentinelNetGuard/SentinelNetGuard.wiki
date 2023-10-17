## Port already in use
If you get an error when starting a node saying that the port is already in use, it might be an issue where the previous node session was not fully closed upon stopping. Which means the port of your previous node host is still present. To resolve this issue all you need to to is locate the PID of the process, and kill it.
On most Linux distros you can do like such:
```
netstat -ltnup | grep ':59923'
```
(Replace with custom port if changed  --> 59923 is default)

If the output from the command above looks something like this:

tcp        0      0 192.168.1.263:59923     0.0.0.0:*               LISTEN      1695744/python3

Then you can simply just do:
```
kill <PID>
```
