# 一键搭建ss-panel后端节点
1. 安装

`yum install wget -y && wget -N --no-check-certificate https://raw.githubusercontent.com/addarmy/onekey-sh/master/node.sh && chmod +x node.sh && ./node.sh`

2. 如需修改配置

`vi /root/shadowsocks/userapiconfig.py`

每天5点自动重启

`crontab -e`

`0 5 * * * /sbin/reboot`

修改SSH端口

`vi /etc/ssh/sshd_config`

重启SSH服务

`service sshd restart `

修改网卡

`vi /etc/sysconfig/network-scripts/ifcfg-eth0`

修改时间

`yum -y install ntpdate ntp`

`cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime`

`ntpdate time.windows.com`