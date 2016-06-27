![流程](https://www.rabbitmq.com/img/tutorials/intro/hello-world-example-routing.png)

* 消息先发送给交换机，
* 交换机发送给所有匹配的队列
* 队列的监听者处理队列消息。

| 交换机 | 作用 |
| ------------- | ------------- |
|Direct exchange（直连交换机）	|匹配与绑定的routing_key一致的消息队列
|Fanout exchange（扇型交换机）	|发送给所有队列
|Topic exchange（主题交换机）	|匹配与绑定的routing_key通配符一致的消息队列
|Headers exchange（头交换机）	|待查