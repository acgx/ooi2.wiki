OOI2的master分支提供了最基本的功能，同时另一个redis分支提供了多CDN的特性，同时修复了2015年10月9日官方更新后在游戏页面刷新即不能正常使用需要重新登录的问题。

首先按照 [在VPS上安装配置OOI系统](https://github.com/kitakamiooi/ooi2/wiki/%E5%9C%A8VPS%E4%B8%8A%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AEOOI%E7%B3%BB%E7%BB%9F) 中的步骤安装配置OOI系统，能够正常运行后再安装Redis服务：

    apt-get install redis-server

然后将代码切换到redis分支：

    cd /srv/ooi2
    git pull
    git checkout redis

安装Python的Redis库：

    source /srv/ooi2/bin/activate
    pip install redis
    deactivate

此时可根据需要重新配置/etc/supervisor/conf.d/ooi2.conf文件，有几个新的环境变量可以设置：

* OOI_REDIS_HOST：Redis服务的主机，默认为127.0.0.1；
* OOI_REDIS_PORT：Redis服务的端口，默认为6379；
* OOI_REDIS_DB：Redis服务的数据库，默认为0；
* OOI_REDIS_PASSWORD：Redis服务的密码，默认为空。

如果你的Redis是按照本文的提示安装的话，那么/etc/supervisor/conf.d/ooi2.conf文件不需要额外的配置。

新建文件/srv/_kcs/api_start2.json，将 [这个页面](https://gist.githubusercontent.com/kitakamiooi/a566732b777ec50782b2/raw/f04b01f83fc65e70d24a53698d9d1c3f2ef9cef6/api_start2.json) 返回的所有内容输入进去，然后保存。这段内容即为舰娘API中api_start2请求返回的结果，2015年10月9日舰娘服务器更新后进入游戏10分钟后再重复请求该API后将导致token失效，所以我们这里将该请求返回的结果缓存起来不再联系服务器即可回避token失效的问题。