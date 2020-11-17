

# 					一：安装虚拟机教程

## 1：解决联网问题：

  cd  /etc/sysconfig/network-scripts/ifcfg-enp0s3    将 ONBOOT=no 改为 ONBOOT=yes，就OK

service network restart  /  systemctl restart network   重启网卡

2:安装虚拟机出现  no default .......:  是镜像不能用   重新选择下载一个新的镜像 

3: dhclient -v   可以使虚拟机显示Ipv4的ip的地址

4：安装yum包：yum install net-tools

5：配置固定ip:

vi   /etc/sysconfig/network-scripts/ ifcfg-ens33

添加：IPADDR=192.168.1.107
​NETMASK=255.255.255.0
​GATEWAY=192.168.1.1
ONBOOT=yes
BOOTPROTO=static  把dhcp改为static
DNS1=8.8.8.8
DNS2=8.8.8.4
DNS3=114.114.114.114

6：安装yum

1：安装net-tools，因为该包中包含ifconfig命令：

sudo yum install net-tools

yum search ifconfig

这样就可以用xshell 

2:安装yum

1、在线下手动下载下载yum,下载后传输到虚拟机(http://yum.baseurl.org/download/3.4/)

wget http://yum.baseurl.org/download/3.4/yum-3.4.3.tar.gz

2、解压文件

tar zxvf yum-3.4.3.tar.gz

3、创建配置文件(必须)，如果不创建yum.conf的话，下面运行./yummain.py install yum的话会报错

touch /etc/yum.conf

4、切换目录并安装

cd yum-3.4.3

./yummain.py install yum

出现以上提示就证明yum已经安装成功了。

5、查看版本

rpm -qa|grep yum

6、更新

yum check-update
yum -y update

yum clean all

7、更新说明！！！：

Linux升级命令有两个分别是yum upgrade和yum update, 这个两个命令是有区别的:
代码如下:
yum -y update
升级所有包同时也升级软件和系统内核（慎用）

代码如下:
yum -y upgrade
只升级所有包，不升级软件和系统内核
实验分别测试 yum -y upgrade和yum -y update

9:yum安装rz、sz

yum install -y lrzsz

# 二：安装tomcat

tomcat下载官方地址（建议下载8以下）：

下载完之后配置 tomcat 帐号密码权限（登陆使用Web管理界面）
修改tomcat下的配置文件 tomcat-users.xml
[root@localhost ~]# vi /usr/local/tomcat/apache-tomcat-7.0.77/conf/tomcat-users.xml
在前添加以下代码：

```xml
<role rolename="tomcat"/>
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<role rolename="manager-script"/>
<role rolename="admin-script"/>

## <user username="tomcat" password="tomcat" roles="tomcat,manager-gui,admin-gui,admin-script,manager-script"/>
```

需要注意开放8080端口： iptables  -I  INPUT  -p  tcp  --dport  8080  -j  ACCEPT  

还有就是把防火墙关闭(这里提供两种方法):

  service iptables stop --停止

  需要启动时可以输入下面命令：

  service iptables start --启动** 

补充（CentOS7以下有专门的防火墙操作命令）：

开启防火墙的命令：systemctl start firewalld.service

关闭防火墙的命令： systemctl stop firewalld.service

开机自动启动： systemctl enable firewalld.service

关闭开机自动启动： systemctl disable firewalld.service

查看防火墙状态：systemctl status firewalld



# 三：安装zookeeper

①进入安装包目录

```
cd zookeeper-3.4.13/
```
![](https://yqfile.alicdn.com/4e5126d6b487a40224015e2faa32a62efbe9630f.png)![image](![](https://yqfile.alicdn.com/4e5126d6b487a40224015e2faa32a62efbe9630f.png))
②创建data文件夹(名称没有要求)

```
mkdir data
```

![image](https://yqfile.alicdn.com/8bd9ab343bc19e88418dd2a8a60fc344da1a658a.png)
③进入conf文件夹

```
cd conf/
```

![image](https://yqfile.alicdn.com/8b7e99a267f399e70c5fbbef934c43855538bf5a.png)
④将zoo_sample.cfg复制一份并重命名为zoo.cfg

```
cp zoo_sample.cfg zoo.cfg
```

![image](https://yqfile.alicdn.com/71891b00518c8dfe57434610b948fe2fa31aaf7b.png)
⑤修改zoo.cfg中dataDir路径为刚刚创建的data
![image](https://yqfile.alicdn.com/ea43eafedd0f0b5370effb2556bd66880036c8dc.png)
⑥退出编辑并保存，进入bin目录
![image](https://yqfile.alicdn.com/f52ae218c7bac22bda95f1d1f42a910197abce8d.png)
⑦启动zkServer.sh

安装dubbo:

1> 将dubbo-admin-2.5.4.war 包放在解压好的Tomcat的webapps 文件下

　　![img](https://images2018.cnblogs.com/blog/1157447/201805/1157447-20180526161828915-376405507.png)

　　2>加入成功后，启动tomcat 便可被tomcat解析出dubbo-admin-2.5.4文件

　　此时我们便可以进行访问dubbo的管理平台，注意在访问前需要关闭我们Linux服务器的防火墙;

service iptables stop   这是临时关闭的

chkconfig iptables off  永久关闭

6、打开浏览器访问localhost:8080/dubbo-admin-2.5.4

　　登录密码与账户均为 root

# 四：windows 命令

windows环境查看端口：netstat -ano |findstr 

taskkill /f /pid 13352

## 

# 五：docker 命令   

## 一、安装docker

```shell
 yum update
 #安装需要的软件包， yum-util 提供yum-config-manager功能，另外两个是devicemapper驱动依赖的
 yum install -y yum-utils device-mapper-persistent-data lvm2
 #设置yum源
 yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
 # 安装docker
 sudo yum install docker-ce docker-ce-cli containerd.io
 # 查看docker版本
docker --version
# 开机启动
systemctl enable --now docker
```

yum install docker-io  安装

docker -h  查看

service docker start /sudo systemctl start docker    启动docker

service docker stop     停止docker

## 二：镜像，容器命令

docer pull               #从镜像仓库拉取镜像命令
docker push           #将镜像推送到镜像仓库
docker images        #查看镜像
docker run              #运行容器
docker ps               #查看容器的进程
docker build           #通过dockfile构建镜像
docker exec            #对容器执行命令（ctrl d 退出容器）

docker login           #登入镜像仓库
docker  stop            #停止容器
docker rm               #删除容器
docker logs             #查看容器日志
docker history         #查看一个镜像的构建历史
docker save             #保存镜像成tar包
docker import          #导入
docker system         #容器使用系统的资源相关命令

docker run --name newname -d(后台运行)   镜像名称 --port  123

​		-p:端口映射

​		-v: 将主机目录挂载到容器目录（比如）

```bash
docker exec -it redis-A /bin/bash    #进入镜像容器中运行
```

安装docker命令补全工具

```shell
yum install -y bash-completion
```

设置docker开机自启动

```shell
systemctl enable docker
```

故障状况

 启动后无法远程到kubernets的dashbaord，后进行如下命令报错。

```
# kubectl get nodes
The connection to the server <master>:6443 was refused - did you specify the right host or port?
```

故障处理：

1.检查环境变量情况（正常）

```
# env | grep -i kub
```

![img](https://oscimg.oschina.net/oscnet/up-bc83fee7c37582a4bea52c48e592967cbd6.png)

2.检查docker服务（正常）

```
# systemctl status docker.service
```

![img](https://oscimg.oschina.net/oscnet/up-5fec37d383306d263df1d973ad3de124cc8.png)

3.检查kubelet服务（表面正常）

```
# systemctl status kubelet.service
```

![img](https://oscimg.oschina.net/oscnet/up-d599c233d43e4a145318fca88cadbda7269.png)

4.查看端口是是否被监听（没有监听）

```
# netstat -pnlt | grep 6443
```

5.检查防火墙状态（正常）

```
# systemctl status firewalld.service
```

![img](https://oscimg.oschina.net/oscnet/up-ad2bbe0fcc8626589340c685113dae06b96.png)

6.查看日志

```
# journalctl -xeu kubelet
```

![img](https://oscimg.oschina.net/oscnet/up-2d3ad1688c4e25d450d027623b18a635dfe.png)

这里分析，应该是镜像的问题。

6.1 重新导入一下API镜像即可。

```
# docker load -i kube-apiserver-amd64_v1.9.0.tar
```

6.2 重启docker和kubelet服务

```
# systemctl restart docker.service

# systemctl restart kubelet.service
```

6.3 检查服务（此时正常）

```
# kubectl get nodes
```

![img](https://oscimg.oschina.net/oscnet/up-7264fe7ce9a1a3d252e4ad854b95680b632.png)

6.4 通过docker logs命令可以查看容器的日志。

docker logs -f -t --tail 100 datacenter

**命令格式：**

```
$ docker logs [OPTIONS] CONTAINER
  Options:
        --details        显示更多的信息
    -f, --follow         跟踪实时日志
        --since string   显示自某个timestamp之后的日志，或相对时间，如42m（即42分钟）
        --tail string    从日志末尾显示多少行日志， 默认是all
    -t, --timestamps     显示时间戳
        --until string   显示自某个timestamp之前的日志，或相对时间，如42m（即42分钟）
```

**例子：**

查看指定时间后的日志，只显示最后100行：

```
$ docker logs -f -t --since="2018-02-08" --tail=100 CONTAINER_ID
```

查看最近30分钟的日志:

```
$ docker logs --since 30m CONTAINER_ID
```

查看某时间之后的日志：

```
$ docker logs -t --since="2018-02-08T13:23:37" CONTAINER_ID
```

查看某时间段日志：

```
$ docker logs -t --since="2018-02-08T13:23:37" --until "2018-02-09T12:23:37" CONTAINER_ID
```

k8s集群有两个段，一个k8s-service服务IP段，容器IP段，这两个的地址段均可在文件中查询得到：分别对应为：`{"k8s-service IP段":"net-conf.json","容器IP段":"kube-apiserver.yaml"}`

## Dockerfile指令：

1、FROM
格式：FROM <image>或 FROM <image>:<tag>
第一条指令必须为FROM指令，并且，如果在同一个Dockerfile中创建多个镜像时，可以使用多个FROM指令（每个镜像一次）
2、MAINTAINET
格式：MAINTAINET <name>    指定维护者的信息
3、RUN
格式：RUN <command> 或 RUN ["", "", ""]
每条指令将在当前镜像基础上执行，并提交为新的镜像。（可以用“\”换行）
4、CMD
格式：CMD ["","",""] 指定启动容器时执行的命令，每个Dockerfile只能有一条CMD指令，如果指定了多条指令，则最后一条执行。（会被启动时指定的命令覆盖）
5、EXPOSE
格式：EXPOSE <port>  [ <port> ...]
告诉Docker服务端暴露端口，在容器启动时需要通过 -p 做端口映射
6、ENV
格式：ENV <key> <value>
指定环境变量，会被RUN指令使用，并在容器运行时保存







# 六：Kubernetes 命令

## 一. Docker 及相关设置(所有服务器都需要)

```shell
#下载安装

# 安装docker所需的工具
yum install -y yum-utils device-mapper-persistent-data lvm2
# 配置阿里云的docker源
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
# 指定安装这个版本的docker-ce
yum install -y docker-ce-18.09.9-3.el7
# 启动docker
systemctl enable docker && systemctl start docker

# 关闭防火墙
systemctl disable firewalld
systemctl stop firewalld

# 关闭selinux
# 临时禁用selinux
setenforce 0
# 永久关闭 修改/etc/sysconfig/selinux文件设置
sed -i 's/SELINUX=permissive/SELINUX=disabled/' /etc/sysconfig/selinux
sed -i "s/SELINUX=enforcing/SELINUX=disabled/g" /etc/selinux/config

# 禁用交换分区
swapoff -a
# 永久禁用，打开/etc/fstab注释掉swap那一行。
sed -i 's/.*swap.*/#&/' /etc/fstab

# 修改内核参数
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
```

## 二. master安装

### 1:安装kubeadm、kubelet、kubectl

```shell
# 执行配置k8s阿里云源
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF

# 安装kubeadm、kubectl、kubelet
yum install -y kubectl-1.17.0-0 kubeadm-1.17.0-0 kubelet-1.17.0-0

# 启动kubelet服务
systemctl enable kubelet && systemctl start kubelet
#查看版本（）
kkubelet --version
systemctl info kubeadm，
#查看kubelet 状态，注意此时kubelet是未开启状态会有一个异常
#卸载kubelet：
yum -y remove kubelet
```

### 2: 初始化k8s

```shell
#里的--apiserver-advertise-address使用的是master和node间能互相ping通的ip，我这里是192.168.1.108，大概需要2分钟，请耐心等待
kubeadm init --image-repository registry.aliyuncs.com/google_containers --kubernetes-version v1.17.0 --apiserver-advertise-address 192.168.1.108 --pod-network-cidr=10.244.0.0/16 --service-cidr=10.96.0.0/12 --token-ttl 0
```

上面安装完后，会提示你输入如下命令，复制粘贴过来，执行即可。

```shell
# 上面安装完成后，k8s会提示你输入如下命令，执行
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

注意：此时可以用以下命令

```shell
#查看各组件状态
kubectl get componentstatus
#忘记master init 成功生成的join 命令
kubeadm token create --print-join-command
#重启docker,kubelet
systemctl restart docker
systemctl restart kubelet
systemctl daemon-reload
#日志：
journalctl -xeu kubelet
cat /var/log/messages
#动态日志:
journalctl -xefu kubelet

```

### 3:master安装flannel

1：网上的教学

```shell
#前提你能下载下来
wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
sed -i 's@quay.io@quay.azk8s.cn@g' kube-flannel.yml
kubectl apply -f kube-flannel.yml
#如果你下载不下来，访问页面https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml 把文字复制下来，然后新建一个文件比如kube-flannel.yml,先下载镜像，然后执行apply命令
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-amd64
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-amd64
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-arm64
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-arm
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-ppc64le
docker pull registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-s390x
#修改tag
docker tag registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-amd64 quay.io/coreos/flannel:v0.12.0-amd64
docker tag registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-arm64 quay.io/coreos/flannel:v0.12.0-arm64
docker tag registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-arm quay.io/coreos/flannel:v0.12.0-arm
docker tag registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-ppc64le quay.io/coreos/flannel:v0.12.0-ppc64le
docker tag registry.cn-shanghai.aliyuncs.com/leozhanggg/flannel:v0.12.0-s390x quay.io/coreos/flannel:v0.12.0-s390x
#执行创建后看到很多created 说明创建成功
kubectl apply -f kube-flannel.yml

```



### 4:节点加入

```shell
#节点安装完kubelet之后是未启动状态，查看日志会有异常failed to load Kubelet config file /var/lib/kubelet/config.yaml,需要kubeadm join 之后才会启动就正常了，我在这纠结了好久
#节点加入
kubeadm join 192.168.1.108:6443 --token lhwtqv.kbn0ogrzoric1wrt --discovery-token-ca-cert-hash sha256:a4ff6dc6c0cf00d0594ce0bfaa0a4c6fe1f861fc9d354e9a4bec9f49c7ec224f
#可能会报错/proc/sys/net/ipv4/ip_forward contents are not set to 1
#解决方案：echo 1 > /proc/sys/net/ipv4/ip_forward
```

### 4：常用命令参考

```shell
#查看镜像
docker image ls

```

### 5：常见异常解决方案（主要是我遇到的）



# 七：常用linux命令

## 1：nc 链接 redis

nc -nv 10.59.72.68 6379

连接数据库：mysql -h p1-proxysql.a.pa.com -u dcloud_manage_user -p       w8j0YMJJK

## 2：统计网络流量，计算平均值：

```shell
sar -n DEV 1 10
```

## 3：查看IP连接数：

```shell
netstat
netstat -an | grep tcp | sed 's/::ffff://g' | awk '{split($5,a,":");print a[1]}' | sort | uniq -c | sort -n
netstat -n | awk '/^tcp/ {++state[$NF]} END {for(key in state) print key,"\t",state[key]}'
netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
ss -lntup|grep 端口号
```

开机进入文本模式：

```shell
vi /etc/inittab
\# Default runlevel. The runlevels used by RHS are:
\# 0 - halt (Do NOT set initdefault to this)
\# 1 - Single user mode
\# 2 - Multiuser, without NFS (The same as 3, if you do not have networking)
\# 3 - Full multiuser mode
\# 4 - unused
\# 5 - X11
\# 6 - reboot (Do NOT set initdefault to this)
\#
id:3:initdefault:
```

## 4：挂载光驱：

```shell
mkdir /mnt/cdrom
mount -o ro /dev/cdrom /mnt/cdrom 
```

## 5：查看当前目录下所有文件大小

```shell
find . -type f -exec stat -c %s {} \; |tr '\n' + |sed 's/+$/\n/' |bc
```

## 6：查找删除(10天前)

```shell
find /usr/local/backups -mtime +10 -name "*.*" -exec rm -rf {} \;
```

## 7：最近1小时网络流量统计

```shell
sar -n DEV -s `date -d "1 hour ago" +%H:%M:%S`
```

## 8：最近1小时cpu使用统计

```shell
sar -u -s `date -d "1 hour ago" +%H:%M:%S`
```

## 9：最近1小时磁盘IO统计

```shell
sar -b -s `date -d "1 hour ago" +%H:%M:%S`
```

## 10：最近1小时进程队列和平均负载统计

```shell
sar -q -s `date -d "1 hour ago" +%H:%M:%S`
```

## 11：最近1小时内存和交换空间的统计统计

```
sar -r -s `date -d "1 hour ago" +%H:%M:%S`
```

## 12：查看linux是centos还是ubuntu的方法

cat /etc/redhat-release （存在就是centos）&& cat /etc/lsb-release（存在就是unbuntu)

cat /etc/issue    有Ubuntu字样为ubuntu，没有则是centos

## 13：配置免密登录

vim /etc/hosts

个个主机都添加一下内容：

```
192.168.xxx.xxx node01
192.168.xxx.xxx node02
192.168.xxx.xxx node03
```

### 3.1 生成密匙

在每台主机上使用 `ssh-keygen` 命令生成公钥私钥对：

```shell
ssh-keygen
```

### 3.2 免密登录

将 `hadoop001` 的公钥写到本机和远程机器的 `~/ .ssh/authorized_key` 文件中：

```shell
ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop001
ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop002
ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop003
```

### 3.3 验证免密登录

```shell
#登录
ssh hadoop002
#登出
logout
```



## 14:通过进程号查看端口

lsof -i | grep pid

netstat -nap | grep pid

## 15：关闭防火墙

 查看防火墙是否关闭：firewall -cmd --state / service iptables status

关闭：systemctl stop firewalld.service

禁止firewall开机启动：systemctl disable firewalld.service 

1.查看防火墙状态

　　　　service iptables status

     　　2. 永久性生效

　　　　开启：chkconfig iptables on

　　　　关闭：chkconfig iptables off

     　　3. 即时生效，重启后失效

　　　　开启：service iptables start

　　　　关闭：service iptables stop

## 16：top 命令

top [-] [d] [p] [q] [c] [C] [S] [s]  [n]
参数说明

```
d 指定每两次屏幕信息刷新之间的时间间隔。当然用户可以使用s交互命令来改变之。 
p 通过指定监控进程ID来仅仅监控某个进程的状态。 
q 该选项将使top没有任何延迟的进行刷新。如果调用程序有超级用户权限，那么top将以尽可能高的优先级运行。 
S 指定累计模式 
s 使top命令在安全模式中运行。这将去除交互命令所带来的潜在危险。 
i 使top不显示任何闲置或者僵死进程。 
c 显示整个命令行而不只是显示命令名 
```

```
top - 01:06:48 up  1:22,  1 user,  load average: 0.06, 0.60, 0.48
Tasks:  29 total,   1 running,  28 sleeping,   0 stopped,   0 zombie
Cpu(s):  0.3% us,  1.0% sy,  0.0% ni, 98.7% id,  0.0% wa,  0.0% hi,  0.0% si
Mem:    191272k total,   173656k used,    17616k free,    22052k buffers
Swap:   192772k total,        0k used,   192772k free,   123988k cached

PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND
root      16   0  7976 2456 1980 S  0.7  1.3   0:11.03 sshd
root      16   0  2128  980  796 R  0.7  0.5   0:02.72 top
root      16   0  1992  632  544 S  0.0  0.3   0:00.90 init
root      34  19     0    0    0 S  0.0  0.0   0:00.00 ksoftirqd/0
root      RT   0     0    0    0 S  0.0  0.0   0:00.00 watchdog/0
```

```
01:06:48    当前时间
up 1:22    系统运行时间，格式为时:分
1 user    当前登录用户数
load average: 0.06, 0.60, 0.48    系统负载，即任务队列的平均长度。三个数值分别为 1分钟、5分钟、15分钟前到现在的平均值。
total 进程总数
running 正在运行的进程数
sleeping 睡眠的进程数
stopped 停止的进程数
zombie 僵尸进程数
Cpu(s): 
0.3% us 用户空间占用CPU百分比
1.0% sy 内核空间占用CPU百分比
0.0% ni 用户进程空间内改变过优先级的进程占用CPU百分比
98.7% id 空闲CPU百分比
0.0% wa 等待输入输出的CPU时间百分比
0.0%hi：硬件CPU中断占用百分比
0.0%si：软中断占用百分比
0.0%st：虚拟机占用百分比
```

最后两行为内存信息。内容如下：

```
Mem:
191272k total    物理内存总量
173656k used    使用的物理内存总量
17616k free    空闲内存总量
22052k buffers    用作内核缓存的内存量
Swap: 
192772k total    交换区总量
0k used    使用的交换区总量
192772k free    空闲交换区总量
123988k cached    缓冲的交换区总量,内存中的内容被换出到交换区，而后又被换入到内存，但使用过的交换区尚未被覆盖，该数值即为这些内容已存在于内存中的交换区的大小,相应的内存再次被换出时可不必再对交换区写入。
```

进程信息区统计信息区域的下方显示了各个进程的详细信息。首先来认识一下各列的含义。

```
序号  列名    含义
a    PID     进程id
b    PPID    父进程id
c    RUSER   Real user name
d    UID     进程所有者的用户id
e    USER    进程所有者的用户名
f    GROUP   进程所有者的组名
g    TTY     启动进程的终端名。不是从终端启动的进程则显示为 ?
h    PR      优先级
i    NI      nice值。负值表示高优先级，正值表示低优先级
j    P       最后使用的CPU，仅在多CPU环境下有意义
k    %CPU    上次更新到现在的CPU时间占用百分比
l    TIME    进程使用的CPU时间总计，单位秒
m    TIME+   进程使用的CPU时间总计，单位1/100秒
n    %MEM    进程使用的物理内存百分比
o    VIRT    进程使用的虚拟内存总量，单位kb。VIRT=SWAP+RES
p    SWAP    进程使用的虚拟内存中，被换出的大小，单位kb。
q    RES     进程使用的、未被换出的物理内存大小，单位kb。RES=CODE+DATA
r    CODE    可执行代码占用的物理内存大小，单位kb
s    DATA    可执行代码以外的部分(数据段+栈)占用的物理内存大小，单位kb
t    SHR     共享内存大小，单位kb
u    nFLT    页面错误次数
v    nDRT    最后一次写入到现在，被修改过的页面数。
w    S       进程状态(D=不可中断的睡眠状态,R=运行,S=睡眠,T=跟踪/停止,Z=僵尸进程)
x    COMMAND 命令名/命令行
y    WCHAN   若该进程在睡眠，则显示睡眠中的系统函数名
z    Flags   任务标志，参考 sched.h
```

17：ss （Socket Statistics ）获取 socket 统计信息，它显示的内容和 netstat 类似

和netstat 命令比较：ss 的优势在于它能够显示更多更详细的有关 TCP 和连接状态的信息，而且比 netstat 更快。当服务器的 socket 连接数量变得非常大时，无论是使用 netstat 命令还是直接 cat /proc/net/tcp，执行速度都会很慢。ss 命令利用到了 TCP 协议栈中 tcp_diag。tcp_diag 是一个用于分析统计的模块，可以获得 Linux 内核中第一手的信息

常用命令：



# 八：安装mysql

下载完镜像运行（docker run -itd --name mysql-test -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456 mysql）后发现

用navicat for mysql连接mysql发现报错：Client does not support authentication protocol requested by server。。。

（或者MySQL 连接出现 Authentication plugin 'caching_sha2_password' cannot be loaded](https://www.cnblogs.com/zhurong/p/9898675.html)）

进入容器：

```
docker exec -it 62349aa31687 /bin/bash
```

进入mysql：

```
mysql -uroot -p
```

授权：

```
mysql> GRANT ALL ON *.* TO 'root'@'%';
```

刷新权限：

```
mysql> flush privileges;
```

更新加密规则：

```
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'password' PASSWORD EXPIRE NEVER;
```

更新root用户密码：

```
mysql> ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
```

刷新权限：

```
mysql> flush privileges;
```







# 九：安装nginx

1:http://nginx.org/download/

1 :  wget下载: http://nginx.org/download/nginx-1.4.2.tar.gz 

2 : 进行安装： tar -zxvf nginx-1.6.2.tar.gz

3 :  下载锁需要的依赖库文件：

​	yum install pcre

​	yum install pcre-devel

​	yum install zlib

​	yum install zlib-devel

4 : 进行configure配置：cd nginx-1.6.2 && ./configure --prefix=/usr/local/nginx  查看是否报错

5 : 编译安装 make && make install 

6 : 启动Nginx：

cd /usr/local/nginx目录下： 看到如下4个目录

 ....conf 配置文件 

 ... html 网页文件

 ...logs 日志文件 

 ...sbin 主要二进制程序

启动命令：/usr/local/nginx/sbin/nginx -s start 关闭（stop）重启（reload）

成功：查看是否启动（netstat -ano | grep 80）

失败：可能为80端口被占用等。

最终：浏览器访问地址：http://192.168.1.172:80 （看到欢迎页面即可）

