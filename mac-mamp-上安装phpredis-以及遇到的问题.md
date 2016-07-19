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

  2.2.1 ***phpize 显示的版本***
    ![](http://o9dm67cfv.bkt.clouddn.com/phpize%E6%89%A7%E8%A1%8C%E6%98%BE%E7%A4%BA%E7%9A%84%E7%89%88%E6%9C%AC.png)
  2.2.2***pathinfo显示的版本***
     ![](http://o9dm67cfv.bkt.clouddn.com/phpinfo%20%E6%98%BE%E7%A4%BA%E7%89%88%E6%9C%AC.png)
 
 * phpize 执行后显示的php版本不同问题： 
 

