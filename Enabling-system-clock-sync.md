Install `ntpdate` to initially set the time and then `ntp` to keep it updated.
```
yum install ntpdate
yum install ntp
```
Then use ISIS NTP server to set the time
```
ntpdate time.rl.ac.uk
```
Then keep updated with
```
systemctl enable ntpd
systemctl start ntpd
```