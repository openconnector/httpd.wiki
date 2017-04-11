httpd是一个http协议的抓包工具，运行环境是linux平台。

**注意：必须拥有机器sudo权限，否则无法打开对应的网络接口套接字，程序无法运行**

目前支持get和post方式的请求调用。
使用方法及其简单
1. 下载源码
2. 在源码目录下执行 sudo ./make命令，将生成httpd可执行文件
3. sudo ./httpd -h ip执行抓包操作，其中ip是运行httpd的本机ip
其他参数使用说明
-h          当前主机ip,该参数为必选项,以下其他参数为可选项

-p          要过滤的端口号

-url        想要抓取的url,注意：此url不包含域名

-vurl       想要过滤掉的url,注意：此url不包含域名

-f          抓取内容保存的文件目录

例如：sudo ./httpd -h 192.168.1.1 -p 80 -url /test/api/t -f ./info.log -vurl /test/p
