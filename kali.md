sudo apt-get install ttf-wqy-zenhei


apt-get install fcitx-googlepinyin;apt-get install fcitx-config-gtk2
apt-get install fcitx fcitx-table-wbpy



getconf LONG_BIT

```
刷新软件列表：
sudo apt-get update
安装中文字体 ：
sudo apt-get install ttf-wqy-zenhei


安装完成后输入sudo dpkg-reconfigure locales把下面的三个选择上（按空格键选择）其余取消选择en_US.UTF-8、zh_CN.GBK、zh_CN.UTF-8
table 键选择ok然后选择zh_CN.UTF-8
```