### 1.业务架构

![](https://github.com/gavinldc/displat/blob/master/RemoteSystemsTempFiles/Package%20Diagram.png)

      每个部分可以独立成单独的系统，逐渐发展成不同的部门，或者公司去做；
### 2.逻辑架构

![](https://github.com/gavinldc/displat/blob/master/RemoteSystemsTempFiles/MIS.png)

      1.平台采用微服务架构（比如现在流行的springcloud），服务与服务之间通过注入RESTFUL API或者其他RPC的方式调用；
      2.大的业务拆分可以通过多个网关来做，比如支付网关，平台网关，游戏网关，同一个业务拆分慎重，建议能合不拆，以免服务调用带来的各种问题；
      3.无限层级用户关系的存储可以实现定义好很节点，然后以根节点分表，每一张表就是一颗无限扩展的树，建议使用mongo，数据结构还是采用关系型数据库的方式来设计，mongo的每个文档有16M的限制（没办法）；

### 3.CI

![](https://github.com/gavinldc/displat/blob/master/RemoteSystemsTempFiles/%E7%B3%BB%E7%BB%9F%E7%89%A9%E7%90%86%E6%9E%B6%E6%9E%84%E5%9B%BE.png)    

### 详细方案请联系80647092@qq.com,承接棋牌，BC类解决方案
        