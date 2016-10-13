# Test LAN speed

To test network speed with iperf I did the following.

## On CentOS machine

On CentOS we want the iperf3 package which is in the EPEL.
First add EPEL with
```
wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-8.noarch.rpm
rpm -ivh epel-release-7-8.noarch.rpm
```

Then install iperf3
```
yum --enablerepo=epel install iperf3
```
Start iperf server with
```
iperf3 -s
```

## On Ubuntu

Install iperf with
```
sudo apt-get install iperf3
```
and start a client with
```
iperf3 -c SERVER_ADDRESS
```
where `SERVER_ADDRESS` is the hostname of the CentOS machine.
