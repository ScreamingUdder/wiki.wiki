```
yum install ntpdate
```
Then use ISIS NTP server
```
ntpdate <ntp_server_address>
```
You can find the address by running `w32tm /query /status` on an ISIS Windows machine.