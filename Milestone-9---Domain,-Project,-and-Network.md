# Milestone 9

### Summary

### Enabling IP Forwarding

Use sysctl commands to enable ip forwarding on your Microstack instance

`sysctl -w net.ipv4.ip_forward=1`

Also, edit `/etc/sysctl.conf` to ensure the changes stick after a reboot. Just uncomment the line in the file that says `#sysctl -w net.ipv4.ip_forward=1` and that should fix it.

