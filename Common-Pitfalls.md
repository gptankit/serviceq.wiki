Describing some common pitfalls and resolutions to ensure smooth ServiceQ usage - 

### Limited open file descriptors

After passing concurrent requests to ServiceQ, if you see an error like '<i>**socket: too many open files**</i>' or **DOWNSTREAM_TIMED_OUT** (in serviceq_error.log) or **503 Request Buffered** response, then it is possible that your system's open file descriptor limit has been reached. You can check this limit by running _**ulimit -Sn**_. The number shows soft limit for open files allowed by the system and can be changed by running below (for linux) - 

`sudo ulimit -n 16384`

This will change the setting for current session.

If you want to persist it across reboots, edit _/etc/security/limits.conf_, uncomment below line and update the number as required - 

`* soft nofile 16384`

You might need a reboot after making the changes.

For mac, refer https://wilsonmar.github.io/maximum-limits/

### Large timeout value on outgoing requests

While sending request to downstream nodes, ServiceQ considers **OUTGOING_REQUEST_TIMEOUT** (present in _sq.properties_) value as timeout. Default is set to 5s. If you are seeing latency or repeated timeouts, it is possible that this value is not set according to your cluster setup and it needs to be modified in line with average response time of the downstream nodes. Having lower value is preferable to allow ServiceQ to quickly retry the request on another node and improving overall turnaround time. 

As an example, if average response time is 1s, timeout can be configured as 1s or max 2s for best performance.