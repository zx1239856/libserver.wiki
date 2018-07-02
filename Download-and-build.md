首先clone我们的项目。确保你已经装好了Qt 5.8以及以上，如果没有的话可以参照项目根目录中的.travis.yml安装Qt包。看[这里](https://launchpad.net/~beineri)也可以哦！利用apt-get就可以方便地安装好Qt。
然后安装Poppler库
```bash
sudo apt-get install libpoppler-dev libpoppler-qt5-dev
```
如果是CentOS，这个库没那么方便安装，但是我们提供了一键安装脚本：
```bash
cd libserver/scripts
chmod +x install_poppler_CentOS.sh
./install_poppler_CentOS.sh
```
然后用以下命令进行编译：
```bash
cd src
qmake CONFIG+=debug # for debug build
qmake CONFIG+=release # for release build
make
```
生成的文件在bin目录里面