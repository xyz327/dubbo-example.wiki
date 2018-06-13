ServiceBean.doExport  ->  proxyFactory.getInvoker  -> protocol.export ->protocol.createServer -> Exchanger.connect -> Transporter.connect.

Transporter默认为NettyTransporter，在NettyTransporter里面开了一个NettyServer，NettyServer里面使用NettyCodecAdapter进行消息编码
在NettyCodecAdapter中使用Serialization进行数据序列化
Codec2里面有Serialization