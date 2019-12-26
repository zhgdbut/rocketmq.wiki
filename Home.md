rocketMQ启动过程
1. 从GitHub clone到本地，并执行mvn -Prelease-all -DskipTests clean install -U.

2. 配置ROCKETMQ_HOME环境变量。如果是源码启动那么地址就是你当前项目根目录，如果是编译后使用脚本启动，那么你的地址需要填写xxx\distribution\target\rocketmq-4.6.0\rocketmq-4.6.0.

3. 脚本启动，要是用编译之后distribution\target\rocketmq-4.6.0\rocketmq-4.6.0中bin目录里面的脚本，启动的服务如下：
sh mqnamesrv &
sh mqbroker -n ip:port &
生产者，消费者启动

4. 如果是通过main方法启动，那么需要在启动namesrv和broker的时候配置启动参数ROCKETMQ_HOME。（参考第二点）

5. 通过main方法启动broker的时候需要指定nameAddr

6. 生产者，消费者需要指定nameAddr
