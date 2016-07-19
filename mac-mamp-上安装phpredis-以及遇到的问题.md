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

##### 1.更改php.ini
```
 extenstion=redis.so
```
