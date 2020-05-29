## Installing Kubernetes on Master node
### (Centos 7.8.2003 - 3.10.0-1127.8.2.el7.x86_64 kernel)

Prepare the node

`sudo setenforce 0`

`sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config`
