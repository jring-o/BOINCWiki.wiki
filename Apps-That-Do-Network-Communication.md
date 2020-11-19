# Apps that do network communication[](https://boinc.berkeley.edu/trac/wiki/NetworkApps#Appsthatdonetworkcommunication "Link to this section")

## Getting proxy info[](https://boinc.berkeley.edu/trac/wiki/NetworkApps#Gettingproxyinfo "Link to this section")

If this host is using a proxy you must use that info. You can get it using  [get_init_data()](https://boinc.berkeley.edu/trac/wiki/StatusApi).

## Honoring "don't use network" requests[](https://boinc.berkeley.edu/trac/wiki/NetworkApps#Honoringdontusenetworkrequests "Link to this section")

The user may ask that network communication not be done based on time of day (user preferences) or the "Suspend Network" GUI command. When this is the case,  **BOINC_STATUS::network_suspended**  will be set in the status. You can get this using  [boinc_get_status()](https://boinc.berkeley.edu/trac/wiki/StatusApi).

## Requesting network connection[](https://boinc.berkeley.edu/trac/wiki/NetworkApps#network "Link to this section")

If your application needs to do network communication and it appears that there is no physical network connection (e.g.  `gethostbyname()`  fails for a valid name) then:

-   Call  `boinc_need_network()`. This will alert the user that a network connection is needed.
-   Periodically call  `boinc_network_poll()`  until it returns zero.
-   Do whatever communication is needed.
-   When done, call  `boinc_network_done()`. This enables the hangup of a modem connection, if needed.
```
void boinc_need_network();
int boinc_network_poll();
void boinc_network_done();
```
## Reporting network usage[](https://boinc.berkeley.edu/trac/wiki/NetworkApps#Reportingnetworkusage "Link to this section")

If your app does significant network I/O, it should periodically call
```
void boinc_network_usage(double sent, double received);
```
This reports the cumulative number of bytes sent and received in the current run of the program (not since the beginning of the job).

If you don't call this, volunteers' "Transfer at more X MB per Y days" preferences will not be enforced properly.