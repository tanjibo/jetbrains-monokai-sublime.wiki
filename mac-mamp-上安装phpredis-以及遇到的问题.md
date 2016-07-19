### mac mamp 上安装phpredis 以及遇到的问题
---  
##### 1.使用homebrew 安装redis
```
 brew install redis
```
##### 2.下载phpredis
```
# cd /Applicatioins/MAMP/bin/php/php5.6.10/ 
# wget https://github.com/phpredis/phpredis
# cd phpredis
# sudo /Applicatioins/MAMP/bin/php/php5.6.10/bin/phpize
# sudo ./configure --width-php-config=/Applications/MAMP/bin/php/php5.6.10/bin/php-config
# sudo make
# sudo cp -p modules/redis.so /Applications/MAMP/bin/php/php5.6.10/lib/php/extenstions/no-debug-non-zts-20131226(根据版本不同数字可能不一样)

```

##### 2.更改php.ini
```
 extenstion=redis.so
```

##### 2.遇到的问题

 2.1 执行phpize的问题：
 > 默认的mac 下会有自带的`/usr/local/bin/phpize`,而基于mamp的安装执行的phpize命令   `/Applicatioins/MAMP/bin/php/php5.6.10/bin/phpize`    

 2.2 phpize 执行后显示的php版本不同问题：  
    >按照phpredis的帮助说明，并不能编译出一个能够给MAMP使用的扩展文件出来。因为如果我们敲入phpize命令，那调用的其实是mac系统自带的   php5.3的程序命令，这样编译出来的so文件是php5.3版本适用的，MAMP并不能加载成功。
  2.2.1 ***phpize 显示的版本***
    ![](http://o9dm67cfv.bkt.clouddn.com/phpize%E6%89%A7%E8%A1%8C%E6%98%BE%E7%A4%BA%E7%9A%84%E7%89%88%E6%9C%AC.png)
  2.2.2***pathinfo显示的版本***
     ![](http://o9dm67cfv.bkt.clouddn.com/phpinfo%20%E6%98%BE%E7%A4%BA%E7%89%88%E6%9C%AC.png)
 
 2.3 ./configure 编译的时候显示错误分析：
  >因为您下载的MAMP程序集并没有把php的头文件放在他所自带的php-config所指定的目录里面。解决办法就是手动去下载相对应的头文件来，我们可以到php官网上面下载一个php源代码包，版本要是5.6的，千万别下错了，子版本号可能不受影响，我的MAMP自带的是5.6.10的php，但是我下载的是5.6.27这个版本的源代码。下载好了之后放到这个目录，形成像下面那张图片所示的目录结构，图片中php目录下面就是直接的源代码了。
  ![](http://o9dm67cfv.bkt.clouddn.com/php5.6include%20php%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84.png)
  接下来执行,我们还需要运行下面这两行命令
  ```
   cd /Applications/MAMP/bin/php/php5.6.10/include/php
  ./configure
  ```
  然后重新进入phpredis 编译安装就可以了


