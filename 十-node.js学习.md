#requirement
http://www.npmjs.com

gcc4.2 or newer
g++ 4.2
python 2.6 or 2.7

查看发行版本 ： cat /etc/redhat-release

查看 gcc rpm -q gcc rpm -q gcc-c++ 
安装 gcct等： yum -y install gcc gcc-c++ kernel-devel
查看python : python -V

最省力的方法用包工具安装： yum -y update
             yum -y groupinstall "Development Tools"


## 源码安装
###下源码
cd /usr/local/src
wget https://nodejs.org/dist/v4.2.4/node-v4.2.4-linux-x64.tar.gz

tar zxvf node-xx.tar.gz
./configure;make;make install
node -v


