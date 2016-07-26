###2016年7月25日晚之惊悚事件

+ 当晚,正在研究BDD,由于要加入guard需要ruby版本需要ruby>=2.3.0支持,所以没办法只能从ruby 2.2.0升级到2.3.0,根据terminal的提示2.3.0有很多bug,所以升级到2.3.1(目前最新版),又提示rvm的版本太旧(1.26.0),所以就索性一块儿重装(忽略了一个重大的情况,我公司项目的环境正在这一版本的rvm上呢)然后悲剧了.

+ 当我用新版本的rvm安装ruby 1.9.3-p551时在编译的时候一直报错
  ![error img](http://i.imgur.com/auWK1mx.png) 

+ 根据错误提示,就去日志里面去看,发现第一个编译错误发生在这里(2016年7月26日早上后知,前面晚上折腾到晚上2:30)

  ````
   ossl_ssl.c:114:27: 错误：‘SSLv3_server_method’未声明(不在函数内)
   OSSL_SSL_METHOD_ENTRY(SSLv3_server)

  ````
+ 于是去google上各种查于是查到了这个帖子(还是google大法好)
  >
   [Undefined symbol:SSL_method...openssl.so](http://stackoverflow.com/questions/37361891/undefined-symbol-sslv3-method-openssl-so-with-ruby-and-archlinux)这里详细的解释了这个问题是由于:The problem is caused by the ArchLinux OpenSSL package being built without SSLv3 support, as of this commit. I believe that a similar thing has been done in other distros such as Ubuntu.

+ 然后尝试

  ````
    $ curl https://github.com/ruby/ruby/commit/801e1fe46d83c856844ba18ae4751478c59af0d1.diff > openssl.patch
    $ rvm install --patch ./openssl.patch 1.9.3-P551
  ````

+ 至此,大坑终于填完

+ 然而高版本的ruby并没有这个问题,甚至ruby-2.0.0-p648都没这个问题

+ 总结: 版本太低还是不行的,赶紧升级吧!




