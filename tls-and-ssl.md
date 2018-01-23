查看支持的tls版本？
openssl ciphers -v | awk '{print $2}' | sort | uniq

ssl与tls的关系网上搜一下。

判定使用哪种tls版本，主要还是程序上用的方法：
程序上区别主要是：
meth = SSLv3_client_method();  //ssl3
meth = TLSv1_2_client_method();  //tls1.2
这边要使用的是第二个。

当然也有其他的版本，比如：
//      meth = SSLv23_client_method();
//  meth = TLSv1_client_method();