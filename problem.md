## 问题(problem)

1. MySQL

   1. 在1.10版本/usr/bin/目录下的mysql_init文件，如果传入密码参数过于简
单，会导致mysql_init脚本运行异常，mysql_init脚本的作用是初始化MySQL使用
方法见1.10版本wiki；

   1. 在1.10-nosql版本/usr/bin/目录下的mysql_init文件，如果传入密码参数
过于简单，会导致mysql_init脚本运行异常，mysql_init脚本的作用是初始化MySQL
使用方法见1.10版本wiki；

   1. 在1.11版本/usr/bin/目录下的mysql_init文件不接受传入参数，它的作用是
将MySQL初始化并将密码设置为：ASDFqwer1234####，如果你运行了mysql_init脚
本，请务必再修改一次密码；

   1. 在1.11-nosql版本/usr/bin/目录下的mysql_init文件不接受传入参数，它
的作用是将MySQL初始化并将密码设置为：ASDFqwer1234####，如果你运行了
mysql_init脚本，请务必再修改一次密码；

1. Redis

   1. 在所有nosql版本中，redis服务的配置文件均未设置redis密码，并且bind配
置未开启，这意味着你可以从任何位置对redis进行访问(如果你将容器内redis的端口
向宿主机进行了映射)；
