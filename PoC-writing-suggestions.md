PoC是检测一个漏洞的灵魂，已经有很多前辈写了非常好的文章教大家如何编写一个“好”的PoC，何为“好”？，大概总结有以下几点：



### 准确性

​	`PoC` 要能够从响应数据包中通过唯一确定的标识来判断漏洞是否存在，还是以`thinkphp`RCE为例。

如下`payload`就比较容易产生误报。

#### `phpinfo()`的场景

```json
# ThinkPHP5 RCE PoC
http://ip:port/index.php?s=/Index/\think\app/invokefunction&function=call_user_func_array&vars[0]=phpinfo&vars[1][]=-1
```

​	如果对方页面本身就是一个`phpinfo.php`页面，那么我们`body`匹配啥都会有误报的可能

#### `echo`，`print(randStr)`的局限性

​	通过`echo`一段随机数，然后在`body`中匹配那段随机数存在误报场景，如下通过`httpbin.org`这个网站简单模拟一下误报场景。


![image-20210521111125949](https://user-images.githubusercontent.com/50955360/119108454-c92a2880-ba52-11eb-9165-94cfb7b9fa03.png)

### 通用性

​	PoC 中所使用的 Payload 或包含的检测代码应兼顾各个环境或平台，能够构造出通用的 Payload 就不要使用单一目标的检测代码，切勿只考虑漏洞复现的环境。



### 无害性

​	无害性主要包括：

​	-  确保编写的PoC不会对目标造成危害。包括但不限于，插入，删除，篡改，等等。

​	-  清理PoC测试中产生的`测试/shell`文件 可以参考: http://doc.bugscan.net/chapter3/3-3.html



### 随机性

​	`Payload` 中不要出现一些固定的字符或者有关个人、公司的信息，尽量使用一些随机字符来进行检测，例如一段随机字符串、一段随机字符串的 `Hash` 值等等，这样做的好处有，提高PoC检测的准确性，以及避免被安全设备特征识别。



### 其他建议

1. PoC检测优先级，有完美回显方案的坚决就不用DNSLOG等OOB技术来判断
2. 检测SQL注入尽量不用延迟注入来判断



### 参考

关于编写高质量PoC，前辈们已经总结得非常不错，可以参考以下几篇文章

- 《[xray PoC编写规范](https://docs.xray.cool/#/guide/high_quality_poc)》

- 《[漏洞检测的那些事儿](https://blog.knownsec.com/2016/06/how-to-scan-and-check-vulnerabilities)》

  