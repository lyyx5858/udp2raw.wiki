# 背景
你的宿主机通过直接插网线PPPOE号上，或者公司的网络不允许桥接，那么你将无法使用桥接模式的虚拟机。

这里提供一种解决办法。思路是用虚拟机提供的host-only网路，然后自己手动在Mac/Windows上设置NAT，把网络分享给虚拟机。

(注：不可以用虚拟机自带的NAT功能。无论是Vmware还是virtual Box, 都没有实现真正的NAT，虚拟机自带的NAT功能会导致很多网络工具无法使用，包括udp2raw)
# Macos + Virtual Box

### 虚拟机网络配置
在VirtualBox的全局设置里，新建一个host-only网络,名称为vboxnet0,使用默认设置(确保dhcp是开启的)
把虚拟机的网络设置成刚才创建的host-only网路

### mac上开启ipforward nat
在mac上运行：
```
sudo su # 先切换到root账号
sysctl -w net.inet.ip.forwarding=1  
sysctl -w net.inet.ip.fw.enable=1  ##这两条的命令是开启ip_forward

echo 'nat on en0 from 192.168.56.0/24 to any -> (en0)'  >1.tmp.rule   #新建一个文件, en0是的mac上网的网卡。 192.168.56.0/24是mac和虚拟机间hostonly网络的子网
pfctl -d
pfctl -F all
pfctl -f 1.tmp.rule -e  #以上4条命令是为了开启nat
```
### 给虚拟机配置网关和dns

在虚拟机中运行：
```
ip route default via 192.168.56.1 dev eth0  #添加网关
echo `nameserver 8.8.8.8` >>/etc/resolv.conf #添加dns
```

