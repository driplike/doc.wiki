
# ubuntu升级到ubuntu18.04版本

https://jingyan.baidu.com/article/7e4409530787212fc0e2ef99.html

``sudo  apt-get update  ##进行资源的update``

``sudo  apt-get upgrade ##对软件进行升级``

``sudo  update-manager -c  -d ##检查最新可以升级的系统版本``

弹出窗口，提示ubuntu18.04现在可以安装，我们直接点击“升级”。


# 升级到ubuntu18.04版本之后

https://blog.csdn.net/haeasringnar/article/details/81809040

### 1、更新源，使用软件更新器选择中国的服务器aliyun即可自动更新缓存，以及各种软件

``sudo apt update`` 
``sudo apt upgrade``

### 2、安装vim、wget、curl

``sudo apt install -y vim curl wget``

配置十字光标：用户目录下

`` vim .vimrc``

然后输入一下内容：
<pre>
set tabstop=4
set cuc
set cul
</pre>
如果出现依赖错误，那么就输入sudo apt install -f 解决依赖错误问题即可


### 3、安装搜狗输入法

[搜狗输入法Linux64位下载地址](http://cdn2.ime.sogou.com/dl/index/1524572264/sogoupinyin_2.2.0.0108_amd64.deb?st=3lH-P_6gAW4OrLs2tsrG8w&e=1534577837&fn=sogoupinyin_2.2.0.0108_amd64.deb)

`sudo apt-get install fcitx-bin      #安装fcitx-bin`

`sudo apt-get update --fix-missing   #修复fcitx-bin安装失败的情况`

`sudo apt-get install fcitx-bin      #重新安装fcitx-bin`

`sudo apt-get install fcitx-table    #安装fcitx-table`

然后去搜狗官网下载好给予linux的搜狗输入法deb安装包

`sudo dpkg -i sogoupinyin*.deb       #安装搜狗拼音`

`sudo apt-get install -f             #修复搜狗拼音安装的错误`

`sudo dpkg -i sogoupinyin*.deb       #重新安装搜狗拼音`

输入法安装成功后要重新进入系统生效，重新登录或重启。

### 4、安装wps
[wps-linux下载地址](http://community.wps.cn/download/)

`sudo dpkg -i libpng12-0*.deb  ##安装依赖`

`sudo dpkg -i wps*.deb  ##安装wps`

然后处理字体问题
字体下载解压之后放到系统的字体库里面，新建一个用来放wps的字体

`sudo mkdir /usr/share/fonts/WPS-Fonts       #新建wps字体存储文件夹`

将字体文件夹放到 WPS-Fonts

然后：

`sudo mkfontscale    #生成字体索引`

`sudo mkfontdir      #生成字体索引`

`sudo fc-cache       #更新字体缓存`

然后重启wps，就可以发现字体问题解决啦！
顺便卸载掉系统自带的office

`sudo apt-get remove libreoffice-common`


### 5、安装基于Python3.6的pip

`sudo apt install -y python3-pip`

然后配置pip3使用豆瓣源
在$HOME/.config/pip/pip.conf里面输入（如果没有就自己创建一个)

`mkdir pip`

`vim ./pip/pip.conf`

<pre>
[global]

timeout = 60

index-url = https://pypi.doubanio.com/simple
</pre>
或者在使用pip下载第三方包时：

`pip  install  包名 -i  https://pypi.doubanio.com/simple/`

配置虚拟环境：

`pip install virtualenv virtualenvwrapper`

修改~/.bashrc或其它环境变量相关文件(如 .bashrc 或用 ZSH 之后的 .zshrc)，添加以下语句

`export WORKON_HOME=$HOME/.virtualenvs`

`source /usr/local/bin/virtualenvwrapper.sh`

修改后使之立即生效(也可以重启终端使之生效)：

`source ~/.bashrc`

如果在重启的时候报错‘’没有定义那么更改语句为

<pre>
export WORKON_HOME=$HOME/.virtualenvs

export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3

source /usr/local/bin/virtualenvwrapper.sh
</pre>


### 6、安装链接服务器的ssh服务器

`sudo apt install openssh-server ##首先在服务器上安装SSH的服务器端。`

`/etc/init.d/ssh restart ##启动ssh-server`

`netstat -tlp ##确认ssh-server是否正常工作`

<pre>
tcp6 0 0 :ssh :* LISTEN -
</pre>
上面这一行就说明ssh-server已经在运行了。

`ssh -l name 113.112.23.124  ##在Ubuntu客户端通过SSH登录服务器。假设服务器的IP地址是113.112.23.124，登录的用户名是name。`

最后提示你输入密码，就说明连上远程服务器了。

### 7、使用ssh-key登录服务器

仅需通过3个步骤的简单设置而无需输入密码就能登录远程Linux主机。
ssh-keygen 创建公钥和密钥。
ssh-copy-id 把本地主机的公钥复制到远程主机的authorized_keys文件上。

1: 用 ssh-key-gen 在本地主机上创建公钥和密钥

`ssh-keygen -t rsa -C "youremail@example.com"`

在你的用户目录下就会有一个.ssh的目录，里面的id_rsa是你的秘钥 id_rsa.pub是你的公钥

2: 用 ssh-copy-id 把公钥复制到远程主机上

`ssh-copy-id -i ~/.ssh/id_rsa.pub  root@111.111.111.111 #用的ip替换`

注意：这一步需要输入服务器密码
注意：ssh-copy-id 把密钥追加到远程主机的 .ssh/authorized_key 上
3: 直接登录远程主机

`ssh root@111.111.111.111`

### 8、安装网络工具

`sudo apt install net-tools`

安装之后就可以使用ifconfig ping等命令

### 9、安装git并配置git

第一步：安装git。打开终端输入命令

`sudo apt-get install git`

第二步：

配置本机git的两个重要信息，user.name和user.email,中终端输入如下命令即可设置

`git config --global user.name "Your Name"`

`git config --global user.email "email@example.com"`

然后我们可通过命令 git config --list,查看是否设置成功。

第三步：

查看home目录下是否有.ssh目录，一般情况是没有的，需要我们敲命令生成这个目录，在终端输入

`ssh-keygen -t rsa -C "youremail@example.com"`

邮箱就是刚刚第二步设置的。然后一路按回车，其实就是不设置密码。然后你就会看到home目录下
多了.ssh目录。

第四步：
进入.ssh目录你会看到两个文件id_rsa和id_rsa.pub,id_rsa是私钥，id_rsa.pub自然就是
公钥啦。然后我们需要做的就是把id_rsa.pub文件中的内容拷贝一下。


第五步：
进入你自己的github，进入Settings->SSH and GPG keys->New SSH key,然后在Key那
栏下面将第四步拷贝的东西粘贴进去就可以了，最后点击 Add SSH key按钮添加。


### 10、安装mysql5.7

第一步安装

`sudo apt-get install mysql-server  ##安装mysql服务`

`sudo apt install mysql-client  ##安装客户端`

`sudo apt install libmysqlclient-dev ##安装依赖`

`sudo netstat -tap | grep mysql  ##检查状态`

`mysql -V ##注意查看mysql版本使用`


第二步 更新root密码

查看MySQL5.7默认账号和密码：

`sudo cat /etc/mysql/debian.cnf`

得到如下信息
<pre>
 Automatically generated for Debian scripts. DO NOT TOUCH!
[client]
host     = localhost
user     = debian-sys-maint
password = gMGURWsErYRRfuVc
socket   = /var/run/mysqld/mysqld.sock
[mysql_upgrade]
host     = localhost
user     = debian-sys-maint
password = gMGURWsErYRRfuVc
socket   = /var/run/mysqld/mysqld.sock

</pre>


`mysql -udebian-sys-maint -pgMGURWsErYRRfuVc  ##连接数据库`

`select user, plugin from mysql.user； `

<pre>
±-----------------±----------------------+
| user | plugin |`sudo apt install filezilla`

±-----------------±----------------------+
| root | auth_socket |
| mysql.session | mysql_native_password |
| mysql.sys | mysql_native_password |
| debian-sys-maint | mysql_native_password |
±-----------------±----------------------+
</pre>

` update mysql.user set authentication_string=PASSWORD('123456'), plugin='mysql_native_password' where user='root';`

`flush privileges;`

`exit`


第三步 进入mysql服务，执行授权命令：
`mysql -uroot -p`

`grant all on *.* to root@'%' identified by '123456' with grant option;`

`flush privileges;`

`exit`

`sudo /etc/init.d/mysql restart`


但有些时候你装错了，想删了重新安装：那么
彻底删除MySQL

1.删除 mysql:

`sudo apt-get autoremove --purge mysql-server-*`

`sudo apt-get remove mysql-server`

`sudo apt-get autoremove mysql-server`

`sudo apt-get remove mysql-common`

2.清理残留数据

`dpkg -l |grep ^rc|awk '{print }' |sudo xargs dpkg -P`

### 11、安装mysql可视化，Linux上比较好的一款mysql-workbench

`sudo apt-get install mysql-workbench`

出现依赖包无法下载错误时

`sudo apt-get update --fix-missing`

然后再次执行

`sudo apt-get install mysql-workbench`

### 12、安装靠谱又简介的markdown编辑器typora

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BA300B7755AFCFAE`

`sudo add-apt-repository 'deb https://typora.io/linux ./'`

`sudo apt-get update`

`sudo apt-get install typora`


### 13、安装chrome浏览器

[chrome-linux下载地址](https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb)
然后：

`sudo dpkg -i google-chrome-stable_current_amd64.deb   `

如果出现依赖问题没有安装成功：

`sudo apt-get install -f`

然后：

`sudo dpkg -i google-chrome-stable_current_amd64.deb  `

### 14、安装Opera浏览器

[Opera-linux下载地址](https://www.opera.com/download/get/?partner=www&opsys=Linux)
到官网网站下载deb包，然后安装，安装方式和chrome一致


### 15、安装sublime3

[sublime下载地址](https://www.sublimetext.com/3)



### 16、安装postman

[postman下载地址](https://app.getpostman.com/app/download/linux64?_ga=2.158203258.1592665176.1534576582-1352487625.1532249817)


### 17、安装FileZilla客户端

FileZilla是用来方便的向你的服务器上传文件的工具，在源里面已经存在了直接安装使用即可

`sudo apt install filezilla`

### 18、安装xmind

https://www.xmind.net/download/xmind8/

解压,移动到/opt目录

`sudo unzip xmind-8*.zip -d xmind8`

`sudo mv xmind8 /opt/xmind8`

安装,修改权限

`sudo /opt/xmind8/setup.sh`

`cd /opt/xmind8/XMind_amd64 `

`sudo chmod -R 777 /opt/xmind8/*`

启动

./XMind

注意以上方式不可用（严重依赖jdk版本），应当采用如下方式

***

[下载 XMind-ZEN](https://www.xmind.cn/zen/)

`sudo dpkg -i XMind-ZEN-for-Linux-64bit.deb`

### 19、安装go

Step 1 load

`sudo apt-get update`

`sudo apt-get -y upgrade`

`cd /tmp`

`wget https://dl.google.com/go/go1.11.linux-amd64.tar.gz`

`sudo tar -xvf go1.11.linux-amd64.tar.gz`

`sudo mv go /usr/local`

Step 2 .bashrc

<pre>
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
</pre>


`source ~/.profile`

Step 3— Verify Installation

`go version`

<pre>// go version go1.11 linux/amd64</pre>


`go env`

### 20、安装terminator
终端分屏
sudo apt-get install terminator

