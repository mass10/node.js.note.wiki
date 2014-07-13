##はじめに

インストールの記録

作成: 2014-07-12

##環境

- CentOS 6.5
- Node.js v0.10.29

##インストール

https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager にあるとおり。GCC/C++ とか OpenSSL など含めて 60MB くらいか。

```
# rpm --import https://fedoraproject.org/static/0608B895.txt
# rpm -Uvh http://download-i2.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
# sudo yum install nodejs npm --enablerepo=epel
```


