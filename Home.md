## nginx 和 php-fpm的交互

nginx+php-fpm+mysql已经成为非常受欢迎的架构方式了，但是它们各自扮演的角色是怎样的呢？这里稍微讲解一下。
* nginx: 服务器，代理人—— 把客户端的http请求解析成php-fpm能够理解的命令，传递过去；同时把php-fpm返回的结果返回给客户端；另外，它负责维护在线客户端的tcp链接； 
* php-fpm: 接受nginx发过来的请求，解析，加载并执行相应的php脚本，期间可能会使用到各种数据存储介质如mysql, memcached, redis .....返回执行结果给nginx
* mysql:  数据持久化存储

一个示例请求如下： http://www.imawen.com/attack.php?a=1
请求从客户端发往nginx时，走的是http协议。这个大家都很熟悉：
```
           "GET./attack.php 
           HTTP/1.1
           
           User-Agent: curl/7.22.0.(x86_64-pc-linux-gnu) 
           Host: www.imawen.com
           Accept: */*"
```

当这个请求到达nginx之后，nginx将它进行解析，得到各个参数，然后使用fastcgi协议传递给php-fpm, 这里只展示了FCGI_PARAMS部分的协议内容，并且为了简化，只用键值对表示:
```
          “QUERY_STRING: a=1
          REQUEST_METHOD: GET
          CONTENT_TYPE:
          CONTENT_LENGTH: 360
          SCRIPT_FILENAME: /home/awen/attack.php
          REQUEST_URL: /attack.php 
          .....”
```
php-fpm收到上面的参数之后，就知道一个完整的请求来了：
1.  method 是 "GET"
1.  参数是 a=1
1.  指定执行的php脚本是 /home/awen/attack.php
.......
假设attack.php 里面的内容是这样的：
```
    <?php
            header("Cookie: 121");  echo "hello world";
   ?>
```
php-fpm执行完之后，仍然按照fastcgi协议，把结果返回给nginx，这里展示的是FCGI_STDOUT部分的内容：
```
        ”X-Powered-By: PHP/5.3.10-1ubuntu3.10 
        Cookie: 121
        Content-type:
        hello world"
```
根据fastcgi协议的定义，应用程序端(php-fpm)返回给服务器端(nginx)的协议内容里，并没有"header"这种变量（"header"它是属于http协议里的内容), 应用程序端返回结果的方式只有两种：FCGI_STDOUT, FCGI_STDERR，因此php-fpm势必要将 http header 和 http body 一起写入 FCGI_STDOUT ，http协议是 header 在前，body在后的，这就是为什么php的 header() 函数，一定要在 echo 函数之前调用的原因—— header() 先把请求头写入FCGI_STDOUT缓存之后，才能用echo写入http body.

nginx接到返回，加入http版本号，http状态码(200, 404, 502, ....) ，时间戳等等，组装成http协议内容，返回给客户端：
```
        "HTTP/1.1 200
         Server: nginx.1.1.19
         Date: Sun, 24.Aug.2014.02:40:31.GMT
         Transfer-Encoding: chunked
         Connection:.keep-alive
         X-Powered-By: PHP/5.3.10-1ubuntu3.10               /* 从这段开始，应该就全部是php-fpm返回的FCGI_STDOUT 内容了 */
         Cookie: 121 
         hello world "
```
所以http状态码是nginx返回给客户端的，与php-fpm无关；有时候nginx会报一个“502”网关错误，通常这个时候php-fpm进程已经crash掉了，或者php出现致命错误。这个时候，可以:
    1.  查看php-fpm.log:
             ps aux | grep "php-fpm" ， 可以看到主进程后面通常会有个配置文件参数，我的是(/etc/php5/fpm/php-fpm.conf)
             grep "error_log" /etc/php5/fpm/php-fpm.conf,   即可看到php-fpm的error log 所在路径了；如果没有设置，默认是在 /var/log/php5-fpm.log
        查看php-fpm的 slowlog:
             是的，php-fpm还可以查看slowlog，默认是不开启的。
             开启slowlog, 需要设置两个参数 ：
             request_slowlog_timeout = 9s  /* 自定义超时时间，s为秒, m为分钟, h为小时, d为天 */
             slowlog=/var/log/php-fpm.slow.log  /* 自定义路径 */
      

    1.  如果php-fpm crash掉了，重启：
             一般情况下，启动脚本的路径是： /etc/init.d/php-fpm ，这是个shell脚本，执行 /etc/init.d/php-fpm --help 可以查看启动方式
    1.  如果php-fpm 还在：
             ps aux | grep "php-fpm",  找到php-fpm的进程ID $p
             lsof -p $p | grep "TCP", 找到php-fpm监听的端口，通常是9000,这里需要root权限
             tcpdump -i lo "port 9000" -xX, 监听数据， 在浏览器里访问有问题的php请求： www.foo.com/im/dying?abc=1 .....

你就可以看到php-fpm返回给nginx的所有内容了。

关于fast-cgi协议的更详细描述，可以在[這裡](http://www.fastcgi.com/devkit/doc/fcgi-spec.html)找到.

这个描述详细到足够让你实现自己的fastcgi软件了。
      