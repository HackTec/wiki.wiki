# 如何构建 GitBook

## 安装

>gitbook 是用 nodejs 写的命令行程序， 安装需要使用 npm 工具，运行需要 nodejs，各平台安装方法不一一赘述，下面介绍 Ubuntu Linux下的安装方法，有些平台将 nodejs 和其包管理 npm 集合在一起，仅需要安装 nodejs即可。

    $ sudo aptitude install -y nodejs npm
    $ sudo update-alternatives --install /usr/bin/node node /usr/bin/nodejs 10
    $ sudo aptitude install -y calibre
    $ sudo npm install gitbook-cli -g

## 下载

    $ git clone git@github.com:HackTec/Effective-Python.git && cd zh/

## 构建 GitBook

    $ gitbook build // make
    $ gitbook pdf   // make pdf

## 构建电子书
    
    $ gitbook epub	// make epub
    $ gitbook mobi	// make mobi