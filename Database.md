## 数据库常见问题排错
**Q**: 提示QMySQL driver未加载 
**A**: 这是因为你的libmysqlclient.so版本不对。通常Qt的MySQL驱动仅仅支持版本18的库。如果你的版本与该版本不同，驱动就无法加载。  
为解决该问题，你可以安装这两个包，根据系统选用[RPM](https://pkgs.org/download/libmysqlclient.so.18) 或者 [DEB](https://launchpad.net/ubuntu/xenial/amd64/libmysqlclient18/5.6.25-0ubuntu1)，这样问题就应该解决啦！ 

其他问题，是bug的可能性比较大，请联系项目作者report:smile: